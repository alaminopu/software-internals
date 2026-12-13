# The BEAM: the Erlang/Elixir virtual machine

Source read: `erlang/otp` at `90f850a` (`master`, 2026-11-03, `OTP_VERSION` says `30.0-rc0`).
This is a blobless sparse checkout of `erts/emulator/beam/` (with `emu/` for the interpreter and
`jit/` for BeamAsm), `erts/emulator/internal_doc/` (the VM team's own design notes) and
`erts/doc/`.
Experiments: Debian bookworm's **`erlang-base` 1:25.2.3** (OTP 25, ERTS 13.1.5, banner
`[smp:1:1] [ds:1:1:10] [async-threads:1] [jit:ns]`), **Node v26.12.1** for the event-loop
comparison, on this VM (1 CPU, ~2 GB RAM, shared with other workloads). I did not install Elixir:
it runs on the same VM, so nothing below would change. The binary I ran is five major releases
older than the source I read. The parts measured here (reduction budget, GC, copying, code
loading) have the same constants in both, but some names changed. The biggest rename: OTP 25
calls an off-heap binary a "refc binary" (`ProcBin`), and the current source calls the handle a
`BinRef` (`erl_bits.h:135`). Timings on a shared single CPU are noisy, so I give several runs
or percentiles.

## What it is

The BEAM is the virtual machine that runs Erlang and Elixir (and Gleam, LFE). It was built at
Ericsson for telephone switches. A switch handles many thousands of independent calls at once,
must not stop when one of them goes wrong, and must be upgraded while it runs. Every design
choice below follows from that:

- A program is many tiny **processes** (not OS processes; think goroutines). Each process has
  **its own private heap**. Processes share nothing; they talk only by **sending messages**,
  and a message is **copied** into the receiver's memory.
- Because nothing is shared, each process is **garbage-collected on its own**. There is no
  moment when the whole VM stops for GC.
- The VM runs one **scheduler thread per CPU core**. Each scheduler **preempts** processes
  after a fixed budget of work (**4000 reductions**, about 4000 function calls), so one busy
  process cannot starve the others.
- Errors are handled by **letting the process crash**. Other processes are linked to it or
  monitor it, get a signal, and a **supervisor** restarts it in a clean state.
- A module can exist in **two versions at once**, so new code can be loaded into a running
  system.
- The same message passing works **across machines** (distribution).

Analogy: an office building where every worker has a private desk and an inbox. Nobody touches
another worker's desk. To pass work along you photocopy the papers and drop them in the other
inbox. Big documents (binaries) go to a shared archive room, and you only pass a slip with the
shelf number. A floor manager (scheduler) gives each worker a short turn at the shared
typewriter. If a worker has a breakdown, their supervisor replaces them with a fresh worker and
nobody else notices.

Compared with the runtimes in earlier notes:

| | BEAM | Go ([09-go-runtime.md](09-go-runtime.md)) | Node/V8 ([05-v8.md](05-v8.md)) |
|---|---|---|---|
| Unit of concurrency | process, private heap | goroutine, shared heap | one thread, callbacks/promises |
| Communication | copy message into mailbox | channels or shared memory | shared memory (one thread) |
| Preemption | reduction counter, 4000 per slice | 10 ms time slice, signal-based async preemption | none: a busy callback blocks everything |
| GC | per process, copying, generational | one concurrent mark-sweep for the whole heap | one generational heap, mostly-concurrent marking |
| Memory per idle unit (measured) | ~2.6 KB, ~0.86 KB hibernated | ~2.7 KB | n/a |
| Failure model | crash + restart by supervisor | panic kills the program unless recovered | exception kills the program unless caught |

```mermaid
flowchart TD
    os["One OS process: beam.smp"] --> s1["Scheduler thread 1<br/>run queue 1"]
    os --> s2["Scheduler thread 2<br/>run queue 2"]
    os --> dirty["Dirty CPU and dirty IO schedulers<br/>long GCs, slow NIFs, file IO"]
    s1 --> p1["process: heap + stack + mailbox"]
    s1 --> p2["process: heap + stack + mailbox"]
    s2 --> p3["process: heap + stack + mailbox"]
    p1 -. "message is copied" .-> p3
    p1 -. "pointer + refcount" .-> bin[("shared binary area<br/>binaries over 64 bytes")]
    p3 -. "pointer + refcount" .-> bin
    os --> code[("shared, outside any process:<br/>code (current and old version per module),<br/>literals, atom table, ETS tables")]
```

## 1. Processes: private heaps, copied messages, shared big binaries

**The idea.** A process is a C `struct process` (`erl_process.h:1043`) plus one memory block
that holds both its **heap and stack, growing toward each other**. The fields are what you'd
expect from that picture: `htop` ("Heap top"), `stop` ("Stack top"), `heap`, `hend`,
`fcalls` ("Number of reductions left to execute"), `heap_sz`, `min_heap_size`, plus a second
block for the **old generation** (`old_heap`, `old_htop`, `old_hend`, `high_water`) and
`bin_vheap_sz`, the "Virtual heap block size for binaries". The GC design note
(`internal_doc/GarbageCollection.md`) says it plainly: "Each Erlang process has its own stack
and heap which are allocated in the same memory block and grow towards each other. When the
stack and the heap meet, the garbage collector is triggered".

The default initial size is tiny: `#define H_DEFAULT_SIZE 233 /* default (heap + stack) min
size */` (`erl_vm.h:60`), in 8-byte words, so 1,864 bytes.

**Sending copies.** `erts_send_message` (`erl_message.c:698`) does three steps: compute the
size (`msize = size_object_litopt(message, &litarea);`), allocate that much in or for the
receiver (`erts_alloc_message_heap_state`), then copy (`copy_struct_litopt(message, msize,
&hp, ohp, &litarea)`). Two exceptions skip the copy: **literals** (constants compiled into a
module live in a separate area and are not copied, hence `_litopt`) and **off-heap binaries**.

**Binaries over 64 bytes are shared.** `#define ERL_ONHEAP_BINARY_LIMIT 64` (`erl_bits.h:167`).
Smaller binaries live on the process heap and are copied like any term. Larger ones live in a
global area with a reference count, and the process heap holds only a small handle, the
`BinRef` (`erl_bits.h:135`): "A handle to an off-heap binary". When `copy.c` copies a term
that contains one, it does not copy the bytes. It bumps the count:
`erts_refc_inc(&(from_br->val)->intern.refc, 2);` (`copy.c:1666`). The GC note calls this
area "a large object space for binary terms that are greater than 64 bytes".

```mermaid
flowchart TD
    subgraph P["One process"]
        pcb["struct process: htop, stop, fcalls,<br/>sig_qs (mailbox), off_heap list"]
        young["young heap and stack, one block<br/>heap grows up, stack grows down"]
        old["old heap: survivors of earlier GCs"]
        frag["heap fragments: messages that<br/>arrived while the process ran"]
    end
    young -- "BinRef handle" --> b[("refc binary, 1 MB<br/>refcount = 2")]
    other["another process holding the same binary"] -- "BinRef handle" --> b
    pcb --> young
    pcb --> old
    pcb --> frag
```

### Experiment: memory and spawn time per process

`spawn_mem.erl` spawns N processes that wait in `receive`, and reads `erlang:memory(processes)`
before and after, plus `process_info/2` of one of them. `hib` means each process called
`erlang:hibernate/3`, which throws away the stack and shrinks the heap to the live data.

| N | Mode | Spawn time each | `erlang:memory(processes)` per process | One process: `memory`, `heap_size` |
|---|---|---|---|---|
| 10,000 | waiting | 1.50 µs | 2,672 B | 2,640 B, 233 words |
| 100,000 | waiting | 1.52 µs (152 ms total) | 2,666 B | 2,640 B, 233 words |
| 100,000 | hibernated | 1.20 µs | 858 B | 808 B, 4 words |
| 300,000 | hibernated | 1.25 µs | 862 B | 808 B, 4 words |

The numbers add up: 233 words × 8 = 1,864 B of heap, and 2,640 − 1,864 = **776 B** for the
process struct and its bookkeeping. A hibernated process is that same ~776 B plus a 4-word heap
(808 B). This is my arithmetic, not a `sizeof` I printed. 100,000 waiting processes raised the
OS RSS to 312 MB (`/usr/bin/time`), so **1,000,000 would need about 2.7 GB** and did not fit
in this VM's 2 GB. I stopped at 100k waiting and 300k hibernated (RSS 316 MB). By the per-process
numbers, 1M hibernated processes would need about 860 MB. That is an extrapolation.

Against Go ([09-go-runtime.md](09-go-runtime.md), same VM): a parked goroutine was about 2.7 KB
and took 5.6–6.5 µs to start at 100k. A BEAM process is about the same size and started faster
here (1.5 µs). Unlike a goroutine, it can hibernate to under 1 KB.

### Experiment: copying vs sharing

`msg.erl` sends a payload to a fresh echo process and waits for a small `ok` reply, so each
number is one copy plus a round trip. "bytes" is the binary size. The list and tuple carry the
same number of 8-byte integers, so the list is 2 words per element (2× the bytes) and the tuple
1 word per element.

| Payload | binary | tuple (bytes/8 elements) | list (bytes/8 elements) |
|---|---|---|---|
| (atom `hello`, baseline) | 0.66–0.74 µs | | |
| 64 B | 0.68–0.72 µs | 0.71–0.81 µs | 0.70–0.73 µs |
| 1 KB | 0.67–0.70 µs | 0.81–1.03 µs | 1.15–1.35 µs |
| 64 KB | 0.94–0.96 µs | 12.9–17.5 µs | 43–51 µs |
| 1 MB | **1.6–2.8 µs** | **306–330 µs** | **1,015–1,067 µs** |

(Three runs each.) A 1 MB binary costs about the same as sending an atom. A 1 MB tuple or a
2 MB list costs 300–1,000 µs because every word is copied, and the receiver later has to GC it.
The same run also shows both processes holding **one** binary:

```
sender binary info: {binary,[{140208687267880,1048576,2}]}
sink binary info:   {binary,[{140208687267880,1048576,2}]}
```

Same address, size 1,048,576, refcount 2.

Copying also **loses sharing**. `{L, L, L}` with a 1,000-element `L` is 2,004 words on the
sender (one `L`, three pointers), but the receiver got 6,004 words:
`sender size 2004 words (flat 6004); receiver size 6004 words`. The source has a
sharing-preserving copier (`copy_shared_perform`), but `global.h:1055` only enables it
`#ifdef SHCOPY`, and in this build it is clearly off.

A trap I hit: my first version showed the 1 MB binary costing 52–122 µs. The sender had just
built the 2 MB list and 1 MB tuple, so its own next GC had to copy those (still live in the
function), and that GC landed inside the timed loop of 20 sends. Timing the binary before
building the big terms gave the 1.6 µs above. So "cheap to send" depends on the **sender's**
heap as well.

## 2. Mailboxes and selective receive

**The idea.** Every process has a signal queue. Messages, link and monitor signals, and exit
signals all go through it. `erl_message.h:383` shows the message part:
`ErtsMessage *first; ErtsMessage **last; ErtsMessage **save; Sint mq_len;`. Other processes
append to an outer, lock-protected queue; the owner moves them into its private queue with
`erts_proc_sig_fetch` (`erl_proc_sig_queue.h:1997`) when it needs them.

A `receive` with patterns is **selective**: it scans from the oldest message and takes the
first one that matches *any* clause. Non-matching messages stay where they are, in order. The
**save pointer** remembers how far the scan got. The interpreter's version
(`emu/msg_instrs.tab:243`) is very short:

```c
loop_rec_end(Dest) {
    /*
     * Advance the save pointer to the next message (the current
     * message didn't match), then jump to the loop_rec instruction.
     */
    ...
    erts_msgq_set_save_next(c_p);
    FCALLS--;
    goto loop_rec__;
}
```

Note `FCALLS--`: skipping a message costs a reduction, so even a long scan gets preempted.

The danger is that a receive for a specific reply scans the whole mailbox every time. The fix
is the **receive marker**. When the pattern contains a reference that was created just before
(the usual `Ref = make_ref(), Pid ! {Ref, Req}, receive {Ref, Reply} -> ...` of a
`gen_server:call`), the compiler emits `recv_marker_reserve` / `recv_marker_bind` /
`recv_marker_use` (`emu/msg_instrs.tab:24-40`). Any message older than the reference can't
contain it, so the scan starts at the marker. `erlc -S` on my test shows it:

```
    {recv_marker_reserve,{y,0}}.
    {call_ext,0,{extfunc,erlang,make_ref,0}}.
    ...
    {recv_marker_bind,{y,0},{x,0}}.
    ...
    send.
    {recv_marker_use,{y,0}}.
  {label,25}.
    {loop_rec,{f,27},{x,0}}.
    ...
    {test,is_eq_exact,{f,26},[{x,1},{tr,{y,0},reference}]}.
    ...
    {loop_rec_end,{f,25}}.
  {label,27}.
    {wait,{f,25}}.
```

### Experiment: the cost of a crowded mailbox

`selrecv.erl` fills a process's own mailbox with N junk messages, then 1,000 times sends itself
one wanted message and receives it.

| Junk messages in the queue | plain `receive {wanted, I}` | `receive {Ref, I}` with a fresh ref |
|---|---|---|
| 0 | 99 ns | 128 ns |
| 100 | 386 ns | 140 ns |
| 1,000 | 3,519 ns | 220 ns |
| 10,000 | 33,395 ns | 161 ns |
| 100,000 | 361,066 ns | 167 ns |

```mermaid
xychart-beta
    title "ns per receive: plain pattern (bars), ref pattern (line)"
    x-axis "messages already in the mailbox" ["0", "100", "1k", "10k", "100k"]
    y-axis "ns per receive" 0 --> 370000
    bar [99, 386, 3519, 33395, 361066]
    line [128, 140, 220, 161, 167]
```

(The ref-pattern line is the flat line along the bottom.) A plain selective receive is **linear in the mailbox length**, about 3.6 ns per skipped message
here. With the ref trick it stays at ~160 ns. This is why an overloaded `gen_server` with a
long mailbox gets slower and slower if it does selective receives that the marker can't help.

## 3. Schedulers, run queues, and migration

**The idea.** The VM starts one scheduler thread per core (`+S`). Each has **its own run
queue**, with priority levels max, high, normal, low (`erl_process.c:101-104`; low shares the
normal queue and is picked less often, `:3962`). The main loop is `erts_schedule`
(`erl_process.c:9607`). Each time a scheduler picks a process it gives it a budget:
`context_reds = CONTEXT_REDS;` (`:9637`).

Load is balanced in two ways:

- **Periodic balancing.** Every `ERTS_RUNQ_CHECK_BALANCE_REDS_PER_SCHED (2000*CONTEXT_REDS)`
  reductions (`erl_process.c:63`, so every few million reductions; the call threshold is half
  of it, `:64`) one scheduler runs `check_balance` (`:4894`). It looks at queue lengths and
  computes **migration paths**: which queues should push work and which should pull. The other
  schedulers follow those paths in `immigrate` (`:4115`) during `erts_schedule`
  (`if (mp->flags & ERTS_RUNQ_FLGS_IMMIGRATE_QMASK) immigrate(rq, mp);`, `:9821`).
- **Work stealing.** A scheduler whose queue is empty calls `try_steal_task` (`:4640`) before
  going to sleep (`:9907`).
- `evacuate_run_queue` (`:4305`) empties a queue when a scheduler is taken offline.

Long-running C code and big GCs go to separate **dirty schedulers** (dirty CPU and dirty IO),
so they don't hold up a normal scheduler. Section 5 shows a GC landing there.

### Experiment: 8 spinners spawned onto one queue

On a 1-CPU VM the VM starts one scheduler, so I forced four with `erl +S 4:4` (four threads
time-sliced by Linux on one CPU, which is fine for watching the queues). `migrate.erl` spawns
8 busy-looping processes from one process; they all start in that scheduler's queue. Output of
`erlang:statistics(run_queue_lengths)`: four normal queues, then the dirty CPU queue (per the
`erlang:statistics/1` docs):

```
run queue lengths right after spawn: [9,0,0,0,0]
every 25 ms:
  [2,1,1,1,0]
  [3,1,1,1,0]
  [2,1,1,1,0]
  [0,5,0,0,0]
  [4,0,1,0,0]
  ...
  [0,1,3,1,0]
schedulers each spinner ran on in 300 ms: [[1,2,3,4],[1,2,3,4],[1,2,3,4],[1,2,3,4],
                                           [1,2,3,4],[1,2,3,4],[1,2,3,4],[1,2,3,4]]
```

Within 25 ms the work was spread out, and in 300 ms **every spinner ran on all four
schedulers** (from `erlang:trace(P, true, [running, scheduler_id])`). That is far more movement
than you'd see with 4 real cores. My guess, not verified: with only one real CPU, schedulers
keep going idle and stealing from each other. With plain `+S 4` the VM honours the single
logical CPU, keeps one scheduler online, and the queue stays `[8,0,0,0,0]`.

Go's scheduler ([09-go-runtime.md](09-go-runtime.md)) has the same shape: per-P local run queues
plus stealing. The BEAM adds the periodic, global `check_balance` with migration paths, and
priorities.

## 4. Preemption by counting reductions

**The idea.** A **reduction** is roughly one function call. Every process gets
`#define CONTEXT_REDS 4000 /* Swap process out after this number */` (`erl_vm.h:47`). The
counter is decremented at every function entry and return, and when it runs out the process
yields at that point. No signal or timer is needed, because Erlang has no loops: every loop is
a recursive call, so every loop passes a check.

In the JIT the counter lives in a fixed CPU register. `internal_doc/BeamAsm.md`:
`r14: Remaining reductions` (and `jit/x86/beam_asm.hpp:133`:
`const x86::Gp FCALLS = x86::r14d;`). The prologue of every function
(`emit_i_test_yield`, `jit/x86/instr_common.cpp:3234`) is two instructions:

```c
    a.dec(FCALLS);
    a.long_().jle(resolve_fragment(ga->get_i_test_yield_shared()));
```

and `emit_return_do` (`jit/x86/instr_call.cpp:68-71`) does the same on return:
"The reduction test is kept in module code because moving it to a shared fragment caused major
performance regressions in dialyzer." BIFs charge more than one reduction for big inputs, and
GC and message copying charge reductions too.

```mermaid
stateDiagram-v2
    [*] --> runnable: spawn or message arrives
    runnable --> running: erts_schedule picks it, fcalls = 4000
    running --> runnable: r14 reaches 0, yield to back of run queue
    running --> waiting: receive finds no matching message
    waiting --> runnable: message or exit signal or timeout
    running --> exiting: crash or exit
    exiting --> [*]: links and monitors get signals
    note right of running
        every call and return:
        r14 = r14 - 1
    end note
```

### Experiment: a spinning process does not block others

`preempt.erl`, one scheduler. A probe process repeatedly does `receive after 10`, and measures
how late it wakes up. Then three processes running `spin(N) -> spin(N + 1).` forever are added.
A `running` trace on one spinner counts how often it is switched out.

```
schedulers online: 1
idle                         timer overshoot us: p50=981 p99=2678 max=38607
ping-pong RTT idle: 0.79 us
3 busy spinners              timer overshoot us: p50=1000 p99=3554 max=19104
ping-pong RTT w/ 3 spinners: 15.31 us
spinner: 466776000 reductions in ~1 s, scheduled out 116693 times -> 4000 reductions per slice
```

- The spinner was switched out every **exactly 4000 reductions**.
- With three infinite loops on the only scheduler, the probe's timer lateness did not change
  (p50 ≈ 1 ms both times; Erlang timers have millisecond resolution, so ~1 ms of overshoot is
  the baseline. The max values are noise from other jobs on this VM.)
- Message round trip went from 0.79 µs to 15 µs. The echo process now waits behind three
  spinners for its turn, and each slice is a few µs (116,693 slices of one spinner in a second
  shared by four processes).

The same test in Node (`block.js`): a 10 ms `setInterval` probe, then a 2-second CPU-bound loop
in a `setTimeout` callback.

```
busy loop done after 2000 ms
ticks 145 timer overshoot ms: p50 0.18 p99 1996.03 max 1996.0
```

One callback blocked the event loop, so the timer fired **two seconds late**. JavaScript has no
preemption inside a callback. The answer in Node is to move the work to a worker thread or cut
it into chunks by hand. Go preempts after 10 ms with a signal (its tight-loop test gave 13–24 ms
lateness, see [09-go-runtime.md](09-go-runtime.md)). The BEAM switches every 4000 reductions,
which here is microseconds.

```mermaid
xychart-beta
    title "Max timer lateness (ms) during CPU-bound work"
    x-axis ["Node: 2 s busy callback", "BEAM: 3 endless spinners"]
    y-axis "max lateness, ms" 0 --> 2100
    bar [1996, 19]
```

The cost: the BEAM pays a decrement and a branch on every call and return, and it can't
preempt inside a long C function. That is why NIFs that run longer than about a millisecond are
supposed to yield or run on a dirty scheduler (from the `erl_nif` docs, which I did not re-read
for this note).

## 5. Garbage collection: per process, copying, generational

**The idea.** From `internal_doc/GarbageCollection.md`: "a per process generational semi-space
copying collector using Cheney's copy collection algorithm together with a global large object
space". Per process means:

- GC happens when *this* process's heap and stack meet (the JIT's `emit_gc_test`,
  `jit/x86/instr_common.cpp:153`). Only this process stops. Every other process keeps running.
- The work is proportional to **this process's live data**, which is usually small.
- No write barriers and no old-to-young pointers: data is immutable, so an old term can never
  be changed to point at a younger one. The doc: "no term on the old heap may refer to a term
  on the young heap ... Fortunately, this comes naturally for Erlang because the terms are
  immutable".

Minor or major? `garbage_collect` (`erl_gc.c:766`) does a **minor** collection (young heap
only; survivors below the high-water mark move to the old heap) unless
`GEN_GCS(p) >= MAX_GEN_GCS(p)` or `F_NEED_FULLSWEEP` is set (`erl_gc.c:839`), and then a
**major** one ("fullsweep") copies young and old into a fresh heap. The limit is
`fullsweep_after`, 65535 by default (read back with `process_info/2` below; set in
`erl_init.c:843`, overridable with `ERL_FULLSWEEP_AFTER`).

Heap sizes follow a table built in `erl_gc.c:262-290`: "Growth stage 1 - Fibonacci + 1"
(`heap_sizes[i] = heap_sizes[i-1] + heap_sizes[i-2] + 1;` starting from 12 and 38, which
"will hit size 233"), then "Growth stage 2 - 20% growth"
(`heap_sizes[i-1] + heap_sizes[i-1]/5`).

Off-heap binaries are freed when the last handle dies: after a GC, `sweep_off_heap`
(`erl_gc.c:3004`) walks the process's off-heap list and decrements the counts of handles that
weren't copied. Because a handle is small, a process can hold gigabytes of dead binaries
without feeling GC pressure. The **virtual binary heap** (`bin_vheap_sz`) counts their sizes
and triggers a GC early.

Big GCs move off the normal scheduler. `check_for_possibly_long_gc` (`erl_gc.c:696`) marks the
process for a dirty GC when the heap is at least
`ERTS_POTENTIALLY_LONG_GC_HSIZE (128*1024) /* Words */` (`erl_gc.h:26`, 1 MB) and calls
`erts_schedule_dirty_sys_execution(p)`.

```mermaid
flowchart TD
    a["process allocates: htop meets stop"] --> big{"heap over 128k words?"}
    big -- "no" --> b{"gen_gcs >= fullsweep_after<br/>or F_NEED_FULLSWEEP?"}
    big -- "yes" --> d["continue on a dirty CPU scheduler"]
    d --> b
    b -- "no" --> m["minor GC: copy live young terms<br/>below high water to old heap, rest to new young heap"]
    b -- "yes" --> M["major GC: copy young and old live terms<br/>into one new heap"]
    m --> sw["sweep_off_heap: drop refcounts of<br/>binaries nobody points to any more"]
    M --> sw
    sw --> sz["pick next heap size<br/>Fibonacci steps, then plus 20 percent"]
```

### Experiment: tracing GC events

`process_info(P, garbage_collection)` for a process holding a 50,000-element list:

```
{garbage_collection,[{max_heap_size,#{error_logger => true,kill => true, size => 0}},
                     {min_bin_vheap_size,46422},
                     {min_heap_size,233},
                     {fullsweep_after,65535},
                     {minor_gcs,1}]}
[{heap_size,75113},{total_heap_size,196649},{memory,1573968}]
```

`gc.erl` keeps a list of `{I, 2*I}` tuples alive and churns 3,000,000 short-lived lists, with
`erlang:trace(W, true, [garbage_collection, monotonic_timestamp])`. The pause is the time
between `gc_minor_start`/`gc_major_start` and the matching end event:

| Live tuples | Wall time | Minor GCs | Minor pause p50 | Major GCs | Total GC time |
|---|---|---|---|---|---|
| 1,000 | 296 ms | 13,997 | **1 µs** | 4 | 64 ms |
| 100,000 | 295 ms | 210 | 8 µs | 9 | 25 ms |
| 1,000,000 | 929 ms | 74 | 16 µs | 11 | 477 ms (max single pause 75 ms) |

Heap block sizes seen in the trace (words), exactly the table from `erl_gc.c`:
`233, 610, 1598, 4185, 10958, 28690, 75113, 196650, 514838, 833026, 999631, 1199557, 1439468,
...` The steps up to 833,026 are Fibonacci-like. After that each step is ×1.2
(833,026 + 833,026/5 = 999,631).

With a small live set, a GC is about **1 µs**, and there are thousands of them. With a large
one, the cost grows with the live data. `gcsize.erl` forces full GCs on processes of different
sizes (best of 5):

| Live tuples | Heap | Full GC pause |
|---|---|---|
| 1,000 | 0.1 MB | 9 µs |
| 10,000 | 0.6 MB | 86 µs |
| 100,000 | 3.9 MB | 923 µs |
| 1,000,000 | 27.3 MB | 5,780 µs |

```mermaid
xychart-beta
    title "Full GC pause of ONE process (us) vs its heap size: grows with live data"
    x-axis "process heap" ["0.1 MB", "0.6 MB", "3.9 MB", "27.3 MB"]
    y-axis "pause, us" 0 --> 6000
    bar [9, 86, 923, 5780]
```

During that run, `erlang:statistics(scheduler_wall_time_all)` showed scheduler 1 (normal) active
66 ms and **scheduler 2, the dirty CPU scheduler, active 177 ms**. The big GCs ran there. On a
real multi-core machine the normal schedulers would keep running other processes meanwhile. On
this 1-CPU VM the two threads share the CPU, so the latency probe in `gc.erl` still saw
p99 17 ms and max 33 ms of lateness during the 1M-tuple run. I can't separate GC from noise from other workloads
here.

Compare Go ([09-go-runtime.md](09-go-runtime.md)) and V8 ([05-v8.md](05-v8.md)): one shared
heap, concurrent marking, write barriers, and short stop-the-world phases for the whole
program. The BEAM needs none of that machinery. It pays instead with copying on every message
send, and with memory, since a process with a big heap has a big pause (only for itself).

## 6. Links, monitors, supervisors: "let it crash"

**The idea.** A **link** is two-way: if either process dies abnormally, the other gets an exit
signal and dies too, unless it **traps exits**, in which case the signal becomes an
`{'EXIT', Pid, Reason}` message. A **monitor** is one-way and never kills: the watcher gets a
`{'DOWN', Ref, process, Pid, Reason}` message. A **supervisor** is an ordinary Erlang process
(`supervisor.erl` in stdlib) that traps exits, links to its children, and restarts them
according to a strategy (`one_for_one`, `one_for_all`, `rest_for_one`) with a limit:
`intensity` restarts within `period` seconds, after which the supervisor itself gives up and
dies, so the problem goes up to *its* supervisor.

The exit-signal decision is in `handle_exit_signal` (`erl_proc_sig_queue.c:4633`):

```c
        if ((op != ERTS_SIG_Q_OP_EXIT || reason != am_kill)
            && (c_p->flags & F_TRAP_EXIT)) {
            ... convert_prepared_sig_to_msg(...)       /* becomes an 'EXIT' message */
        }
        else if (reason == am_normal && ...) {
            /* Ignore it... */
        }
        else {
            /* Terminate... */
            ...
            if (op == ERTS_SIG_Q_OP_EXIT && reason == am_kill)
                reason = am_killed;
```

So `kill` can't be trapped, `normal` from a link is ignored, and everything else kills or
becomes a message. Links and monitors are not shared locked data: `erl_monitor_link.h` says each
side keeps its own half in a red-black tree or list, and "One should absolutely *not* acquire
the lock of the other involved process/port ... send signals to the other involved process/port
so it can modify its own monitor tree/list by itself". Everything is a signal in a queue,
which is also what makes the same mechanism work across machines (section 8).

```mermaid
sequenceDiagram
    participant S as supervisor (traps exits)
    participant W as worker v1
    participant W2 as worker (new)
    S->>W: start_worker, spawn_link
    Note over W: bad input, 1/0 raises badarith
    W--xS: exit signal, reason badarith
    Note over S: trap_exit turns it into an EXIT message<br/>intensity check: 5 restarts in 10 s allowed
    S->>W2: start_worker again, about 10 us later
    Note over S: 6th crash within 10 s<br/>supervisor exits with reason shutdown
```

### Experiment: restarts, with timing

`sup_demo.erl`. First the raw primitives:

```
link + trap_exit: got {'EXIT', <0.78.0>, boom}
monitor: got {'DOWN', ..., normal}
```

Then a `one_for_one` supervisor with one worker that crashes on `1 / (N - N)`. I timed from
the moment the worker sends "crashing" to the moment the new worker's first line runs:

| Setup | Crash → new worker running |
|---|---|
| 200 restarts, logger off (3 runs) | p50 **10 / 21 / 14 µs**, p90 14 / 60 / 19 µs, min 7–9 µs |
| 5 restarts, logger on (crash report printed each time) | 192, 310, 2381, 342, 645 µs; second run 135, 58, 81, 46, 45 µs |
| intensity 5, period 10, sixth crash | `6th crash: supervisor exited with shutdown` |

A restart costs tens of microseconds: an exit signal, a message to the supervisor, and a
`spawn_link`. Formatting the crash report costs more than the restart. The worker comes back
with a fresh heap and its initial state. That is the point of "let it crash": no defensive code
for rare states, just get back to a known-good state quickly, with the crash report as a log.

## 7. The BeamAsm JIT and hot code loading

### BeamAsm

On x86-64 and ARM64 the default emulator is a JIT (since OTP 24, per the release notes; I did not check this in the source). From `internal_doc/BeamAsm.md`:
"BeamAsm provides load-time conversion of Erlang BEAM instructions into native code ... This
allows the loader to eliminate any instruction dispatching overhead and also specialize each
instruction on their argument types. BeamAsm does hardly any cross instruction optimizations
and the `x` and `y` register arrays work the same as when interpreting BEAM instructions."

So it is a **template JIT at load time**. It has no profiling, tiers or deoptimization, unlike V8
([05-v8.md](05-v8.md)). Each BEAM instruction has a C++ emitter in `jit/x86/instr_*.cpp`
using asmjit. Process state sits in callee-saved registers: `rbx` scheduler registers, `r12`
active code index, `r13` current process, `r14` reductions, `r15` heap top, so C calls never
need to spill them. The interpreter (`emu/beam_emu.c`, `process_main` at `:274`) still exists
for other platforms.

Check on the installed VM (`jit.erl`):

```
emu_flavor=jit emu_type=opt
fib(30)=832040 in 20 ms; fib(25) cost 485571 reductions
```

The banner says `[jit:ns]`. `erl_bif_info.c:118` prints `jit:ns` when `NATIVE_ERLANG_STACK` is
defined, which means Erlang frames use the machine stack (`rsp`). `fib(25)` makes 242,785 calls
and cost 485,571 reductions, about 2 per call: one at entry, one at return, matching the two
`dec FCALLS` sites above. With `erl +JPperf map` the VM writes `/tmp/perf-<pid>.map` for Linux
`perf`. In my run it had 16,565 entries, including `$jit:fib/1` with `0xf8` = 248 bytes of
native code.

### Hot code loading: two versions of a module

The VM keeps **two versions** of each module: `struct erl_module_instance curr;` and
`struct erl_module_instance old;` (`module.h:50-51`). Loading a new version makes the current
one "old", in one atomic step. From `internal_doc/CodeLoading.md`: "Erlang processes may continue
executing undisturbed in parallel during the entire load operation ... The load operation is
completed by making the loaded code visible to all processes in a consistent way with one single
atomic instruction."

Which version runs depends on the **call**:

- a **local call** (`loop()`) stays in the version it is already running;
- a **fully qualified call** (`?MODULE:loop()`) always goes to the **current** version.

To load a third version the old one must be **purged**. Purging first checks every process
with `check_process_code` (`beam_bif_load.c:1149`, it compares stack return addresses against
`modp->old.code_hdr`). Processes still in old code are **killed** (hard purge) or the purge is
refused (`code:soft_purge`).

```mermaid
flowchart TD
    v1["load v1: curr = v1"] --> start["start L (local loop) and R (remote loop)"]
    start --> v2["load v2: old = v1, curr = v2"]
    v2 --> asks["L replies v1, keeps looping in v1<br/>R replies v1 once, then calls hot:remote_loop, now in v2"]
    asks --> soft["code:soft_purge: false, L still runs v1"]
    soft --> v3["load v3: code server purges v1 first,<br/>L is killed, old = v2, curr = v3"]
```

Experiment (`hotdemo.erl`; v1, v2, v3 differ only in `vsn() -> vN`):

```
load v1: module in 137 us
after v1:                    local=v1 remote=v1 old_code_exists=false local_uses_old=false
load v2: module in 9546 us
(first ask after load runs the old remote_loop once more)
after loading v2:            local=v1 remote=v1 old_code_exists=true local_uses_old=true
ask again:                   local=v1 remote=v2 old_code_exists=true local_uses_old=true
soft_purge while L runs old code -> false
load v3: module in 3387 us
L alive after v3 load? false
after loading v3:            local=dead remote=v2 old_code_exists=true local_uses_old=false
```

Both versions really were live at once: L answered `v1` while R answered `v2`. After the v3 load,
R answered `v2` once more: it was waiting inside v2's `receive`, which is now the old version, and
moved to v3 at its next qualified call. This is the basis of OTP release upgrades, where
`gen_server` processes are suspended, get a `code_change/3` callback, and continue in the new
code.

## 8. Distribution: the same messages between machines

**The idea.** Start the VM with a node name (`-name a@host`) and it becomes a **node**. Pids
carry their node, so `Pid ! Msg`, `link`, `monitor` and `spawn(Node, Fun)` work across nodes. A
small daemon, **epmd** (port 4369), maps node names to ports. Nodes connect over TCP with a
cookie-based challenge handshake ("The digest is generated with the MD5 message digest
algorithm", `erts/doc/guides/erl_dist_protocol.md:448`), and by default every node connects to
every other one.

On the wire every packet is `Length | DistributionHeader | ControlMessage | Message`
(`erl_dist_protocol.md:847`). The control message is a tuple like `{SEND, ...}` or `{LINK, ...}`
(`dist.h:143-182`: `DOP_LINK = 1`, `DOP_SEND = 2`, `DOP_REG_SEND = 6`, `DOP_MONITOR_P = 19`,
...), and the message is in the **external term format** (`term_to_binary`). Inside the VM a
remote send goes through `erts_dsig_send_msg` (`dist.c:1592`), and links and monitors through
`erts_dsig_send_link` (`:1454`) and `erts_dsig_send_monitor` (`:1528`). When a connection drops,
every link over it fires with reason `noconnection`.

### Experiment: two nodes on one machine

`epmd -daemon`, then node `b@127.0.0.1` and node `a@127.0.0.1` running `dist.erl` (three runs):

```
connect (epmd lookup + handshake): 132021 us; nodes() = ['b@127.0.0.1']
remote pid <8538.87.0> lives on 'b@127.0.0.1'
RTT small msg: local 2.36 us, remote 31.00 us
RTT 10k-int list (49242 bytes external format): local 430.41 us, remote 756.35 us
linked remote process, other node halted: {'EXIT', _, noconnection}
```

| | run 1 | run 2 | run 3 |
|---|---|---|---|
| connect (epmd + handshake) | 132 ms | 100 ms | 91 ms |
| small message RTT, local / remote | 2.4 / 31 µs | 2.0 / 23 µs | 1.4 / 24 µs |
| 10k-integer list RTT, local / remote | 430 / 756 µs | 330 / 688 µs | 312 / 518 µs |

A remote message costs about 10–20× a local one here: encoding to external format, a TCP
round trip through the kernel, and decoding. Both VMs share the one CPU. The local RTT is also
higher than in section 1 (0.7 µs), probably because the distribution machinery was running too;
I did not check that. The last line shows the failure model carried over the network: a link to
a process on a node that disappears delivers `noconnection`, so a supervisor can react to a lost
machine like a crashed process.

## Things that make the BEAM special

- **Isolation as the base.** Private heaps and copied messages mean a crash, a GC, or a memory
  blow-up stays inside one process. Measured: 2.6 KB per process (0.86 KB hibernated), 1.5 µs
  to spawn, 0.7 µs message round trip.
- **Fair preemption without signals.** A counter in `r14`, decremented on every call and
  return, gives exactly 4000 reductions per slice (measured). A CPU-bound process cannot stall
  others. Node's event loop was stalled for 2 s by one busy callback.
- **No global GC pause.** Each process is collected alone with a Cheney copy, typically in
  about 1 µs. Pauses grow only with that one process's live data (9 µs at 0.1 MB, 5.8 ms at
  27 MB), and big ones move to a dirty scheduler.
- **Copying, with two escape hatches.** Literals and binaries over 64 bytes are shared. A 1 MB
  binary sent in 1.6 µs, a 1 MB tuple in 300 µs. Sharing inside a copied term is lost (2,004 →
  6,004 words).
- **Selective receive with a compiler-assisted shortcut.** Plain selective receive is linear in
  mailbox length (361 µs at 100k queued). The receive-marker trick for fresh refs keeps it at
  ~160 ns.
- **Errors as a design tool.** Links, monitors and supervisors make "restart in a clean state"
  the default recovery, about 10–20 µs per restart, with intensity limits that escalate up a
  tree.
- **Code as data that can change.** Two versions per module, local versus qualified calls
  decide which one runs, and purge kills stragglers. All while other processes keep running.
- **Location transparency.** The same `!`, `link` and `monitor` work across nodes, with
  `noconnection` as the network failure signal.

## Where to start reading

1. `erts/emulator/internal_doc/GarbageCollection.md`, `BeamAsm.md`, `CodeLoading.md`: the
   VM team's own explanations, short and clear.
2. `erts/emulator/beam/erl_vm.h` (`CONTEXT_REDS`, `H_DEFAULT_SIZE`) and `erl_process.h`
   (`struct process`, `:1043`).
3. `erl_process.c`: `erts_schedule` (`:9607`), `check_balance` (`:4894`), `immigrate`
   (`:4115`), `try_steal_task` (`:4640`).
4. `erl_message.c`: `erts_send_message` (`:698`); `copy.c` for `size_object` / `copy_struct`.
5. `erl_gc.c`: `garbage_collect` (`:766`), heap size table (`:262`), `do_minor` (`:1647`),
   `major_collection` (`:1863`), `sweep_off_heap` (`:3004`).
6. `erl_proc_sig_queue.c`: `handle_exit_signal` (`:4633`); `erl_monitor_link.h` header comment.
7. `emu/msg_instrs.tab` (receive in the interpreter), `jit/x86/instr_common.cpp`
   (`emit_i_test_yield`, `:3234`), `jit/x86/instr_msg.cpp`.
8. `beam_bif_load.c` (`check_process_code`, `:1149`), `module.h`; `dist.c` and
   `erts/doc/guides/erl_dist_protocol.md`.
9. Try it:
   ```bash
   sudo apt-get install erlang-base
   erl -noshell -eval 'io:format("~p~n",[erlang:system_info(emu_flavor)]), halt().'
   erlc -S mymod.erl        # BEAM assembly: look for recv_marker_*, test_heap, call_last
   erl +JPperf map          # writes /tmp/perf-PID.map with JIT-compiled functions
   erl +S 4:4               # force four schedulers, then erlang:statistics(run_queue_lengths)
   ```
   In the shell: `process_info(self(), [reductions, heap_size, garbage_collection])`,
   `erlang:trace(Pid, true, [garbage_collection, running])`, `erts_debug:size(Term)`.

---

[← 29. JVM HotSpot](29-jvm-hotspot.md) · [Index](README.md) · [31. WebAssembly and Wasmtime →](31-wasmtime.md)

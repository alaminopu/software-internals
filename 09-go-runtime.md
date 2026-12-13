# The Go runtime: goroutines, stacks, GC and the allocator

Source read: `golang/go` at `732499f` (`master`, 2026-11-03). This is a blobless sparse checkout of
`src/runtime/` plus `src/internal/runtime/gc/` (the size-class tables moved there) and
`src/internal/buildcfg/` (default experiment flags).
Experiments: the official **go1.27.3 linux/amd64** tarball from go.dev/dl (SHA-256 checked),
on this VM (1 CPU, ~2 GB RAM, shared with other workloads). I wrote small programs and ran them
with `GODEBUG=schedtrace=...,gctrace=1` and `runtime.ReadMemStats`. Line numbers refer to
`master`. The 1.27 release is close to it but not identical.

## What it is

When you build a Go program, the compiler links in a few hundred files of Go and assembly
called **the runtime**. There is no separate VM process. The runtime lives inside your binary,
and it does the jobs an operating system or a JVM would otherwise do:

| Job | Where | One-line summary |
|---|---|---|
| Run goroutines | `proc.go` | Puts millions of goroutines onto a few OS threads (the "GMP" scheduler) |
| Give each goroutine a stack | `stack.go` | Starts at 2 KiB and doubles by copying when it runs out |
| Allocate memory | `malloc.go`, `mcache.go`, `mcentral.go`, `mheap.go` | tcmalloc-style: per-CPU caches of 68 size classes |
| Free memory | `mgc.go`, `mgcmark*.go`, `mgcsweep.go` | Concurrent tri-color mark-sweep with a write barrier |
| Decide *when* to collect | `mgcpacer.go` | The "pacer", controlled by `GOGC` and `GOMEMLIMIT` |
| Channels, select | `chan.go`, `select.go` | A locked ring buffer plus queues of parked goroutines |

Analogy: an OS kernel schedules threads onto CPUs. The Go runtime is a small kernel *inside
one process* that schedules goroutines onto threads. Goroutines are cheap because the runtime
can see them all: it knows their stacks, where they hold pointers, and when they block, so it
can park them without asking the OS.

```mermaid
flowchart TD
    code["Your Go code<br/>go f(), make, &lt;-ch, new(T)"] --> compiler["Compiler inserts calls:<br/>newproc, mallocgc, chansend,<br/>stack checks, write barriers"]
    compiler --> rt["Runtime (linked into the binary)"]
    rt --> sched["Scheduler<br/>proc.go"]
    rt --> mem["Allocator<br/>malloc.go"]
    rt --> gc["Garbage collector<br/>mgc.go + pacer"]
    sched --> os["OS threads (M)"]
    mem --> osmem["OS memory<br/>mmap, 64 MiB arenas"]
    gc -. "reads stacks, frees spans" .-> mem
```

## 1. The GMP scheduler

Three structures, each defined in `runtime2.go`:

- **G**, a goroutine: its stack bounds, saved registers, and status. `runtime.g` is
  **456 bytes** (I read the size from the DWARF info of a compiled binary).
- **M**, an OS thread ("machine"). It runs Go code only while it holds a P.
- **P**, a "processor": a permission token to run Go code, plus per-CPU caches. There are
  exactly `GOMAXPROCS` of them. Each P has a **local run queue of 256 Gs**
  (`runq [256]guintptr`, `runtime2.go:807`) and a one-slot `runnext` (`:820`).

The design idea: most scheduling decisions touch only the current P's queue, without locks.
The global queue (`sched.runq`, protected by `sched.lock`) is the overflow and fairness path.

```mermaid
flowchart TD
    gq[("Global run queue<br/>sched.runq, needs sched.lock")]
    subgraph P0["P0"]
        rn0["runnext (1 G)"]
        lq0["local runq<br/>ring of 256 Gs"]
    end
    subgraph P1["P1"]
        rn1["runnext"]
        lq1["local runq"]
    end
    M0["M0 (thread)<br/>running G7"] --- P0
    M1["M1 (thread)<br/>running G9"] --- P1
    M2["M2: in a syscall<br/>(has no P)"]
    lq0 -- "full: move half" --> gq
    gq -- "every 61st tick<br/>or when local is empty" --> lq1
    lq0 -. "P1 idle: steals half of P0 queue" .-> lq1
```

### schedule() and findRunnable()

Every time a goroutine blocks, yields or is preempted, its M calls `schedule()`
(`proc.go:4156`), which calls `findRunnable()` (`:3408`) and then `execute()`.
`findRunnable` checks sources in a fixed order:

```mermaid
flowchart TD
    start["findRunnable(): try each source in order.<br/>The first one that has a G wins."] --> s1
    s1["1. GC mark worker needed on this P?"] -- "no" --> s2
    s2["2. Every 61st schedtick: 1 G from the global queue"] -- "no" --> s3
    s3["3. runnext, then the local runq<br/>(runnext inherits the time slice)"] -- "empty" --> s4
    s4["4. Global runq: take a batch of up to 128<br/>into the local queue"] -- "empty" --> s5
    s5["5. Network poller: Gs whose I/O is ready"] -- "none" --> s6
    s6["6. stealWork(): 4 passes over all Ps<br/>in random order, grab half a queue"] -- "nothing" --> s7
    s7["7. Release the P, the M sleeps (stopm)"]
    s1 & s2 & s3 & s4 & s5 & s6 -- "found" --> run(["execute(G)"])
```

The "every 61st tick" check is a fairness rule, quoted from `proc.go:3459`-`3461`: *"Otherwise two
goroutines can completely occupy the local runqueue by constantly respawning each other."*

### runqput, runqget and stealing

- `runqput` (`proc.go:7549`) with `next=true` puts the new G in `runnext` and moves the old
  `runnext` to the tail of the queue. `go f()` uses this, so a freshly spawned goroutine
  runs soon and its data is still in cache.
- When the 256-slot ring is full, `runqputslow` (`:7595`) moves **half the queue (128 Gs)
  plus the new one** to the global queue in one locked operation.
- `runqget` (`:7669`) reads `runnext` first, then the head of the ring. The ring needs no
  lock: only the owner P writes the tail, and thieves move the head with a CAS
  (`atomic.CasRel(&pp.runqhead, h, h+1)`).
- `runqgrab` (`:7733`) steals `n = n - n/2`, half rounded up, from a victim.
  `stealWork` (`:3847`) makes `stealTries = 4` passes. Only on the last pass does it steal
  timers and the victim's `runnext`. Before taking `runnext` it sleeps about 3 µs, because
  the victim P is probably about to run that G itself.

### Experiment: watching the queues

**100,000 goroutines from one loop, GOMAXPROCS=1** (the VM has one CPU). The first
schedtrace line:

```
SCHED 0ms: gomaxprocs=1 idleprocs=0 threads=3 ... runqueue=2452 [ 228 ] schedticks=[ 9 ]
```

The local queue (`[ 228 ]`) never goes above 256. Everything else overflowed to the global
queue (`runqueue=2452`) in batches through `runqputslow`.

**Work stealing, GOMAXPROCS=4, 40 CPU-bound goroutines all spawned by `main`:**

```
SCHED 0ms:   gomaxprocs=4 idleprocs=1 ... runqueue=0  [ 19 0 0 19 ] schedticks=[ 4 0 0 1 ]
SCHED 201ms: gomaxprocs=4 idleprocs=0 ... runqueue=25 [ 0 0 0 11 ]  schedticks=[ 13 10 9 9 ]
SCHED 409ms: gomaxprocs=4 idleprocs=0 ... runqueue=21 [ 6 3 4 2 ]   schedticks=[ 21 18 19 18 ]
```

At 0 ms, 38 goroutines are split **exactly 19/19** between two Ps: an idle P woke up and took
half of `main`'s queue. Later the queued Gs move to the **global** queue. That is because a
goroutine preempted after its time slice goes to the global queue, not back to its own P
(`goschedImpl`, `proc.go:4328`, calls `globrunqput` at `:4357`). After 400 ms all four Ps
have similar `schedticks`. (There are four Ps but one real CPU here, so the threads take
turns on it. The queue movements are real, but this setup cannot show any speedup.)

### sysmon and preemption

`sysmon` (`proc.go:6549`) is a thread that runs **without a P**. It sleeps 20 µs, and after
1 ms of finding nothing to do, it doubles the sleep up to 10 ms (`:6561`-`6569`). On each
wake-up, `retake` (`:6693`) checks every P:

- If a P has run the same G for more than `forcePreemptNS = 10ms` (`:6691`), it calls
  `preemptone` (`:6929`). That function does two things:
    1. **Cooperative:** it sets `gp.stackguard0 = stackPreempt` (`:6949`). The next function
       call fails its stack check (section 2) and enters the scheduler instead of growing the
       stack.
    2. **Asynchronous** (added in Go 1.14, per the release notes): `preemptM` sends the thread **SIGURG**
       (`sigPreempt = _SIGURG`, `signal_unix.go:74`). The signal handler changes the saved
       registers so the goroutine "calls" `asyncPreempt`, even inside a loop that makes
       no function calls.
- If a P is stuck in a system call, sysmon **takes the P away** and gives it to another M,
  so a blocking syscall doesn't stop other goroutines.

### Experiment: a tight loop with no function calls

```go
runtime.GOMAXPROCS(1)
go func() { for { x++ } }()   // no function calls, so no stack-check preemption point
time.Sleep(time.Millisecond)  // how long until main runs again?
```

| Setting | `time.Sleep(1ms)` actually took |
|---|---|
| default | 13.6, 19.0, 24.3, 20.8, 17.3 ms |
| `GODEBUG=asyncpreemptoff=1` | never: killed by `timeout 3` (exit 124) |

13-24 ms matches the 10 ms time slice plus up to 10 ms of sysmon sleep. With async
preemption off, the spinning goroutine never reaches a safe point, so on one P `main`
**starves forever**. This is how Go behaved before 1.14 (release notes).

## 2. Goroutine stacks: start at 2 KiB and grow by copying

Every goroutine starts with `stackMin = 2048` bytes (`stack.go:78`). The compiler adds a
check at the start of almost every function. This is the prologue of my recursive test
function (from `go build -gcflags=-S`):

```
TEXT  main.recurse(SB), ABIInternal, $128-8
CMPQ  SP, 16(R14)              ; R14 = current g; 16(R14) = g.stackguard0
JLS   172                      ; SP below the guard? go grow the stack
...
172: CALL runtime.morestack_noctxt(SB)
```

`morestack` (`asm_amd64.s:586`) switches to the thread's scheduler stack (`g0`) and calls
`newstack` (`stack.go:1055`). Then:

1. If `stackguard0 == stackPreempt`, this is really a **preemption request**, not a full
   stack (section 1). The G goes back to the scheduler.
2. Otherwise `newsize := oldsize * 2` (`:1179`), doubled again if the frame needs more.
3. `copystack` (`:929`) allocates the new stack, copies the used part, and **fixes every
   pointer into the old stack** (`adjustframe`/`adjustpointers`, `:701`, `:652`). The
   compiler records exactly which stack slots hold pointers, so the runtime can do this.
4. The function restarts with the bigger stack.

More than 1 GB on 64-bit (`maxstacksize = 1000000000`, `proc.go:163`) is a fatal
`stack overflow`. During GC, `shrinkstack` (`stack.go:1286`) halves a stack if it uses less
than a quarter (`used >= avail/4` returns early, `:1326`).

```mermaid
sequenceDiagram
    participant F as func f (on G's stack)
    participant MS as morestack (asm)
    participant NS as newstack (on g0)
    participant CS as copystack
    F->>F: CMPQ SP, g.stackguard0
    F->>MS: SP too low → CALL morestack
    MS->>NS: save f's state, switch to g0 stack
    alt stackguard0 == stackPreempt
        NS-->>NS: not a real overflow: reschedule G
    else stack is really full
        NS->>CS: newsize = oldsize * 2
        CS->>CS: alloc new, memmove used part,<br/>adjust pointers in every frame
        CS-->>F: resume f from its start, on the new stack
    end
```

This replaced "segmented stacks" in Go 1.3 (release notes, not this code). Copying means a hot loop at a stack boundary
doesn't keep allocating and freeing segments (the "hot split" problem). The cost is that
nothing outside Go (for example C code through cgo) may keep a pointer into a goroutine stack.

### Experiment: memory per goroutine

100,000 goroutines, each blocked on `<-block`, measured with `runtime.ReadMemStats`:

| Goroutines | Spawn time (each) | StackInuse per G | HeapAlloc per G | Sys per G |
|---|---|---|---|---|
| 1,000 | 1.1 µs | 2,032 B | 522 B | 4,456 B |
| 10,000 | 2.2 µs | 2,058 B | 611 B | 2,576 B |
| 100,000 | 5.6-6.5 µs (2 runs) | **2,048 B** | 636-639 B | 2,759 B |

So a parked goroutine costs about **2.7 KB**: a 2 KiB stack plus about 640 B of heap. My
accounting of the heap part (an inference from the struct sizes, not measured one by one):
`g` is 456 B, which rounds to the 480 B size class; each blocked G has a `sudog` (104 B,
rounded to 112); the closure is 24 B; and `allgs` gets one more 8-byte slot. That adds up
to 624 B. 100,000 goroutines used 283 MB of `Sys` in total. The same number of OS threads
would each reserve a fixed-size stack, often 8 MiB of virtual memory.

### Experiment: stack growth through recursion

One goroutine recursing with a 136-byte frame (`$128` locals plus the return address),
called twice at each depth. `StackInuse` is for the whole process:

| Depth | Total StackInuse | First call | Second call |
|---|---|---|---|
| 100 | 294,912 B (unchanged) | 21 µs | 0.4 µs |
| 1,000 | 524,288 B | 168 µs | 4.0 µs |
| 10,000 | 2.25 MiB | 5.4 ms | 47 µs |
| 100,000 | 16.25 MiB | 19 ms | 1.9 ms |
| 1,000,000 | 256.25 MiB | 283 ms | 30 ms |

The stack grows in powers of two: 1,000,000 × 136 B = 136 MB needs a **256 MiB** stack.
The first call at each depth is about 10-100× slower, because it pays for every doubling and copy
(and, I assume, for the page faults on new memory). The second call reuses the grown stack,
because GC has not shrunk it yet. Timings vary about 2× between runs on this shared CPU.

With `debug.SetMaxStack(1<<20)`, unbounded recursion dies with the message from
`stack.go:1202`:

```
runtime: goroutine stack exceeds 1048576-byte limit
runtime: sp=0x1d7d21c60348 stack=[0x1d7d21c60000, 0x1d7d21d60000]
fatal error: stack overflow
```

## 3. The garbage collector: concurrent tri-color mark-sweep

The big comment at the top of `mgc.go` (lines 5-118) is the best overview. It describes the
collector as *"a concurrent mark and sweep that uses a write barrier. It is
non-generational and non-compacting"* (`:8`). Objects never move. Everything except two
short stop-the-world (STW) pauses runs at the same time as your code.

```mermaid
stateDiagram-v2
    [*] --> GCoff
    GCoff --> SweepTerm: heap reaches trigger<br/>(gcStart, mgc.go:733)
    SweepTerm --> Mark: STW #1: finish sweep,<br/>turn on write barrier
    Mark --> MarkTerm: no grey objects left<br/>(gcMarkDone, :997)
    MarkTerm --> GCoff: STW #2: turn off barrier,<br/>start concurrent sweep
    note right of Mark
        World is running.
        25% of Ps mark in the background,
        allocating Gs help (assists),
        new objects are allocated black.
    end note
```

**Tri-color** is a way to describe progress:

- **White**: not seen yet. Whatever is still white at the end is garbage.
- **Grey**: known to be reachable, but its pointers have not been scanned yet (on a work queue).
- **Black**: reachable and scanned.

Marking starts with the roots (stacks, globals) grey and repeats "scan a grey object, shade
what it points to" until no grey objects remain (`gcDrain`, `mgcmark.go:1253`). Then
everything still white is freed by the **sweeper**, lazily, span by span, when the
allocator needs a span or from a background goroutine.

### The write barrier

While marking runs, your code keeps changing pointers. Without help, it could hide an object
from the collector: move the only pointer to a white object into an object that is already
black, then delete the original pointer. The collector would never see that object and
would free memory that is still in use.

Go uses a **hybrid barrier** (`mbarrier.go:24`):

```
writePointer(slot, ptr):
    shade(*slot)          // Yuasa deletion barrier: the old target
    if current stack is grey:
        shade(ptr)        // Dijkstra insertion barrier: the new target
    *slot = ptr
```

Because of this barrier, the collector does not need to rescan stacks at the end, which is
what made sub-millisecond pauses possible (proposal 17503, linked from the comment). The
compiled code for `a.next = b`:

```
CMPL  runtime.writeBarrier(SB), $0   ; is GC marking right now?
JEQ   36                             ; no: just store
MOVQ  (AX), CX                       ; CX = old value of a.next
CALL  runtime.gcWriteBarrier2(SB)    ; reserve 2 slots in this P's barrier buffer → R11
MOVQ  BX, (R11)                      ; record new pointer
MOVQ  CX, 8(R11)                     ; record old pointer
36: MOVQ BX, (AX)                    ; the actual store
```

Outside a GC cycle the cost is one compare and a branch. During marking, the barrier only
**appends both pointers to a per-P buffer**. The buffer is shaded in bulk later
(`wbBufFlush`, `mwbbuf.go:166`), so the barrier itself stays a few instructions.

```mermaid
flowchart TD
    roots["Roots: stacks, globals<br/>(shaded grey first)"] --> queue[("Grey work queue")]
    wb["Write barrier during mark:<br/>old and new pointer → per-P buffer"] --> queue
    queue -- "pop" --> scan["Take a grey object X"]
    scan --> slot{"Next pointer slot of X:<br/>points to a white object?"}
    slot -- "yes" --> grey["Mark it, push it on the queue (grey)"]
    grey --> slot
    slot -- "no, next slot" --> slot
    slot -- "no slots left" --> black["X is now black"]
    black --> queue
    queue -- "empty on every P" --> sweep["Mark termination, then sweep:<br/>everything still white is freed"]
```

### Green Tea: the default marker in 1.27

`mgcmark_greenteagc.go` is built when `goexperiment.greenteagc` is set, and
`GreenTeaGC: true` is in the default flag set (`internal/buildcfg/exp.go:86`). It is on in
both `master` and the go1.27.3 tarball I used. The idea, from the file's header comment:
*"delaying scanning so that we can accumulate objects to scan within the same span, then
scan the objects that have accumulated on the span all together."* Small objects get two
bitmaps stored in the span itself ("marks" and "scans"). The work queue holds whole
**spans** in FIFO order instead of single objects in LIFO order, which gives the marker
better memory locality. The tri-color model above stays the same. Only the order in which
objects are scanned changes.

## 4. The pacer: GOGC and GOMEMLIMIT

The pacer (`mgcpacer.go`) decides when the next cycle starts. The heap goal is computed in
`commit` (`:1295`):

```
goal = heapMarked + (heapMarked + stackScan + globalsScan) * GOGC / 100
```

`heapMarked` is the heap that survived the last cycle. With `GOGC=100`, the heap can grow to
about twice the live data before the next GC. There is a floor: `defaultHeapMinimum` is
**4 MiB** (`:59`; 512 KiB only with an experiment flag). That is why `gc 1` in every trace
below has a `4 MB goal`.

The pacer does not wait until the heap reaches the goal. It **starts earlier**, at the
*trigger* (`trigger()`, `:1188`), so marking can finish just as the goal is reached. The
trigger is placed between 45/64 (about 0.7) and 61/64 (about 0.95) of the way from the live
heap to the goal (`:1168`-`1178`). The aim is for background marking to use
`gcBackgroundUtilization = 0.25` of the CPUs (`:39`). If a goroutine allocates faster than
marking can keep up, it has to do some marking itself before its allocation returns
(**mark assist**, `gcAssistAlloc`, `mgcmark.go:499`).

**GOMEMLIMIT** (added in Go 1.19, per the release notes) adds a second goal (`memoryLimitHeapGoal`, `:1046`):
`limit − (non-heap memory) − headroom`, with headroom of 3% and at least 1 MiB
(`:70`, `:75`). The pacer uses whichever goal is lower. With `GOGC=off`, the limit is the
only thing that triggers a GC.

### Experiment: the same program at different GOGC values

20 MiB of live data that stays reachable, plus 800 MiB of short-lived 1 KiB garbage. I ran
each setting 3 times with `gctrace=1` and took the median over the cycles of each run:

| GOGC | GCs (3 runs) | Median heap goal | Median live after mark | GC CPU fraction |
|---|---|---|---|---|
| 25 | 141 / 123 / 129 | 27 MB | 22 MB | 0.24-0.28 |
| 50 | 73 / 72 / 74 | 36 MB | 24 MB | 0.18-0.19 |
| 100 | 31 / 28 / 31 | 58 MB | 29 MB | 0.08-0.12 |
| 200 | 12 / 12 / 13 | 77-130 MB | 29-43 MB | 0.02-0.06 |
| 400 | 5 / 4 / 5 | 175-178 MB | 60 MB | 0.01-0.05 |
| off | 0 | — | — | 0 (heap peaked at 818 MiB) |
| off + `GOMEMLIMIT=40MiB` | 77 | 34 MB | 23 MB | 0.25 |
| 100 + `GOMEMLIMIT=30MiB` | 271 | 24 MB | — | 0.40 |

```mermaid
xychart-beta
    title "GC cycles for 800 MiB of garbage (median of 3 runs)"
    x-axis "GOGC" ["25", "50", "100", "200", "400"]
    y-axis "Number of GCs" 0 --> 140
    bar [129, 73, 31, 12, 5]
```

What the numbers show:

- **Goal ≈ live × (1 + GOGC/100)**: 22 × 1.25 = 27.5, 24 × 1.5 = 36, 29 × 2 = 58. Halving
  GOGC roughly doubles the number of cycles. This is the CPU-versus-memory trade-off.
- The "live after mark" number is above the real 20 MiB and grows with GOGC. My
  interpretation: objects allocated *during* marking are black (`mgc.go:44`), so the garbage
  allocated during a long mark survives one extra cycle.
- A typical trace line at GOGC=100 is
  `gc 6 @0.064s 5%: 0.011+3.2+0.002 ms clock, ... 48->57->28 MB, 57 MB goal, ... 1 P`. The
  three clock numbers are STW #1, concurrent mark and STW #2. The **pauses are about 10 µs
  and 2 µs**, while marking takes milliseconds. `48->57->28` means the heap was 48 MB at
  the start, 57 MB at the end, and 28 MB marked live.
- The limit works as a hard cap: `GOGC=off GOMEMLIMIT=40MiB` holds the goal at 34 MB on
  every cycle (`31->34->23 MB, 34 MB goal`). A limit that is too tight makes the program
  collect constantly: 271 cycles and 40% CPU at 30 MiB.
- On this shared single CPU, some cycles overshoot. For example, at GOGC=25 there was
  `8->82->82 MB, 9 MB goal` with 20 ms of wall-clock mark time but only 0.2 ms of CPU.
  Probably the GC worker thread was not scheduled while the allocating thread kept
  running. The medians filter these out.

## 5. The allocator: size classes, mcache, mcentral, mheap

`malloc.go` starts with *"This was originally based on tcmalloc, but has diverged quite a
bit."* Objects up to 32 KiB are rounded up to one of **67 size classes** (68 entries with
class 0, `NumSizeClasses = 68`, `internal/runtime/gc/sizeclasses.go`). Each class gets
spans: runs of 8 KiB pages that are cut into equal slots. Each class exists twice, once for
objects with pointers ("scan") and once for objects without ("noscan"), so
`numSpanClasses = 136` (`mheap.go:576`). The GC never has to look inside noscan spans.

```mermaid
flowchart TD
    req["mallocgc(size, type)<br/>malloc.go:1086"] --> sz{"size?"}
    sz -- "&lt; 16 B, no pointers" --> tiny["Tiny allocator: pack several<br/>into one 16 B block"]
    sz -- "≤ 32 KiB" --> mc["P's mcache: span for this class<br/>nextFreeFast: find a free bit, no lock"]
    sz -- "&gt; 32 KiB" --> large["mallocgcLarge: whole pages<br/>straight from mheap"]
    tiny --> mc
    mc -- "span full" --> cen["mcentral for this class (lock)<br/>partial / full span sets"]
    cen -- "no partial span" --> heap["mheap.allocSpan (lock)<br/>page allocator, radix tree"]
    large --> heap
    heap -- "no free pages" --> os["mheap.grow → mmap<br/>64 MiB arenas"]
```

Why this is fast:

- The common path is **lock-free and per-P**. `nextFreeFast` (`malloc.go:988`) takes
  `TrailingZeros64(s.allocCache)` on a 64-bit cache of the span's free bitmap: a single
  instruction finds the next free slot.
- Only when the span is full does `mcache.refill` (`mcache.go:160`) take a whole span from
  `mcentral.cacheSpan` (`mcentral.go:82`), so the lock is paid once per span, not once per
  object.
- `mcentral` keeps `partial` and `full` span sets, each split in two by sweep generation
  (`mcentral.go:22`). Allocation can sweep a span right before using it.
- The `mheap` hands out page runs and gets memory from the OS in 64 MiB arenas
  (`heapArenaBytes`, `malloc.go:259`).
- On `master`, `mallocgc` first jumps through tables of **functions specialized per size**
  (`mallocNoScanTable[size]`, `malloc.go:1101`), so each size gets its own allocation code.

### Experiment: size-class rounding

10,000 live `make([]byte, n)` for each n, measured as `HeapAlloc` delta / 10,000, plus
`cap(append([]byte(nil), make([]byte, n)...))`, which rounds up with the same table
(`roundupsize`, `msize.go:16`):

| Request | Bytes used per object | `cap` after append | Size class |
|---|---|---|---|
| 1 | 1.0 | 8 | tiny (16 B blocks hold 16 of them) |
| 5 | 5.3 | 8 | tiny (3 fit in a 16 B block) |
| 9 | 16 | 16 | class 2 |
| 17 | 24 | 24 | class 3 |
| 25 | 32 | 32 | class 4 |
| 33 | **48** | 48 | class 5 (31% wasted) |
| 100 | 112 | 112 | class 9 |
| 1,025 | **1,152** | 1,152 | class 33 |
| 5,000 | 5,376 | 5,376 | class 46 |
| 32,768 | 32,768 | 32,768 | class 67, the largest |
| 32,769 | **40,960** | 40,960 | large: 5 whole pages |

The generated table explains the gaps. Its header shows the trade-off: up to 8 KiB of
"tail waste" per span, up to 87.5% worst-case waste in class 1, and about 12% for most
larger classes:

```
// class  bytes/obj  bytes/span  objects  tail waste  max waste
//     5         48        8192      170          32     31.52%
//    33       1152        8192        7         128     12.41%
//    67      32768       32768        1           0     12.50%
```

A practical result: `append` growth goes 33 → 48, not 33 → 66, because Go rounds the new
capacity up to a size class. Ask for one byte more than a class and you pay for the next
class.

## 6. Channels

A channel is an `hchan` (`chan.go:34`, **112 bytes**): a lock, a ring buffer (`buf`,
`sendx`, `recvx`, `qcount`), and two queues of parked goroutines (`recvq`, `sendq`). Each
parked goroutine is represented by a `sudog`. `makechan` (`:75`) puts the buffer in the same
allocation when the element type has no pointers. I measured `make(chan int64, 10)` at
**192 bytes**: 112 + 80 = 192, exactly a size class.

`chansend` (`:168`) has three cases, in this order:

```mermaid
flowchart TD
    s["ch &lt;- v (chansend, chan.go:168)"] --> c0
    c0["Non-blocking and obviously full?<br/>Checked without the lock"] -- "no" --> c1
    c0 -- "yes" --> r0["return false<br/>(select default)"]
    c1["lock(&c.lock). Channel closed?"] -- "no" --> c2
    c1 -- "yes" --> r1["panic: send on closed channel"]
    c2["A receiver waiting in recvq?"] -- "no" --> c3
    c2 -- "yes" --> r2["sendDirect: copy v onto the<br/>receiver's stack, goready(it)"]
    c3["Room in the buffer?<br/>qcount &lt; dataqsiz"] -- "no" --> c4
    c3 -- "yes" --> r3["copy v into buf[sendx], sendx++"]
    c4["Enqueue a sudog on sendq, gopark.<br/>A receiver will finish the send."]
```

Two details:

- **Direct send** (`send`, `:310`; `sendDirect`, `:384`): when a receiver is already
  waiting, the value skips the buffer and is written **into the other goroutine's stack**.
  This is the one place where one goroutine writes another's stack, which is why
  `copystack` has to synchronize with channel locks (`gp.activeStackChans`, `stack.go:959`).
- Waking the receiver is `goready` → `runqput(pp, gp, next=true)`, so the receiver goes into
  `runnext` and runs next on the same P. A ping-pong between two goroutines therefore stays
  on one P, with its data still in cache.

### Experiment: ping-pong cost

1,000,000 sends from `main` to a receiving goroutine (best of 3):

| Buffer | GOMAXPROCS=1 | GOMAXPROCS=2 (one real CPU) |
|---|---|---|
| 0 (unbuffered) | 154 ns | 148 ns |
| 1 | 113 ns | 114 ns |
| 128 | **33 ns** | 45 ns |

With a buffer of 128 the sender fills it without switching goroutines, so most operations
are just lock, copy, unlock. Unbuffered, every value needs a park and a wake-up: two
goroutine switches, each a trip through `schedule()`, which costs about 150 ns here.

## Things that make the Go runtime special

- **The compiler and runtime are designed together.** The compiler emits stack checks,
  write barriers, pointer maps for every stack frame, and size-specialized malloc calls.
  Growable stacks, precise GC and async preemption all depend on that metadata.
- **M:N scheduling with per-P queues.** Most scheduling decisions take no lock. Stealing
  and the "1 in 61" global check keep the load balanced and fair.
- **Low latency instead of throughput.** Objects are never moved, the GC has no
  generations, the two pauses last microseconds, and the GC gets about 25% of CPU while it
  runs. Memory use is controlled with one setting (GOGC) plus one limit (GOMEMLIMIT),
  instead of the many tuning options a JVM has.
- **About 2.7 KB per parked goroutine** (measured), so 100,000 goroutines are routine.
- **Everything is in Go.** Apart from small assembly stubs (`asm_amd64.s`), the scheduler,
  GC and allocator are ordinary Go code you can read. They follow special rules, such as
  `//go:nosplit` and no allocation in some paths.

## Where to start reading

1. `src/runtime/HACKING.md` in the Go tree: the rules of runtime code (g0, systemstack,
   nosplit, write barriers).
2. `proc.go`: the "Goroutine scheduler" comment at `:24`, then `schedule` (`:4156`), `findRunnable`
   (`:3408`), `runqput`/`runqget` (`:7549`, `:7669`), `sysmon` (`:6549`).
3. `stack.go`: the layout comment at the top, `newstack` (`:1055`), `copystack` (`:929`).
4. `mgc.go` lines 5-118 and `mbarrier.go` lines 24-64: the GC algorithm and the barrier
   proof sketch. Then `mgcpacer.go` `commit` (`:1274`).
5. `malloc.go` lines 5-100 and the table at the top of `internal/runtime/gc/sizeclasses.go`.
6. `chan.go`: `chansend` and `chanrecv`, about 300 lines in total.
7. Try it:
   - `GODEBUG=schedtrace=1000,scheddetail=1 ./prog` shows per-P and per-G scheduler state.
   - `GODEBUG=gctrace=1 GOGC=50 ./prog` prints one line per GC cycle.
   - `GODEBUG=asyncpreemptoff=1` shows the behavior before Go 1.14.
   - `go build -gcflags=-S` shows the stack checks and write barriers the compiler inserts.
   - `go tool trace` gives a timeline of goroutines, Ps and GC.

---

[← 08. LSM trees](08-lsm-trees.md) · [Index](README.md) · [10. Prometheus TSDB →](10-prometheus-tsdb.md)

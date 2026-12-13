# The Linux kernel: system calls, the scheduler, the page cache and io_uring

Source read: `torvalds/linux` at `6628e7d` (Linux 7.4-rc1, 2026-11-01), a sparse checkout of
`arch/x86/entry/`, `kernel/entry/`, `kernel/sched/`, `mm/filemap.c`, `mm/readahead.c`,
`mm/page-writeback.c`, `mm/memory.c`, `fs/fs-writeback.c`, `io_uring/` and the matching headers.
Experiments: the VM's kernel, **Linux 6.1.158** (1 vCPU, Intel Xeon @ 2.60 GHz under KVM,
`CONFIG_HZ=250`, ext4 on a virtio disk), with small C programs built with gcc, `perf 6.1.190`,
`strace` and `liburing 2.3` (all from apt). Line numbers refer to 7.4-rc1. **The 6.1 kernel is
older than the source**, and that matters most for the scheduler: 6.1 still runs CFS, and
EEVDF arrived in 6.6. Other workloads share the CPU, so every timing below is a small-sample
measurement on a noisy machine.

## What it is

The kernel is the one program that can touch the hardware. Everything else asks it for
help through a narrow door, the **system call**. This file follows four paths through the
kernel that every program uses all the time:

| Path | Question it answers | Where |
|---|---|---|
| System calls | How does a program enter the kernel, and what does that cost? | `arch/x86/entry/` |
| The scheduler | With 1 CPU and many runnable threads, who runs next, and for how long? | `kernel/sched/fair.c` |
| The page cache | Why is the second read of a file so much faster than the first? | `mm/filemap.c`, `mm/readahead.c` |
| io_uring | Can a program do I/O without making a system call for each operation? | `io_uring/` |

Analogy: the kernel is a bank. A system call is walking up to the counter (slow, with a
security check every time). The page cache is the bank's vault of copies, so most requests
never go to the archive (the disk). The scheduler decides which customer is served next.
io_uring is a drop box: you leave a stack of requests and collect the answers later, without
queueing at the counter for each one.

```mermaid
flowchart TD
    app["User program"] -->|"syscall instruction"| entry["entry_SYSCALL_64<br/>arch/x86/entry/entry_64.S"]
    app -->|"plain function call"| vdso["vDSO<br/>clock_gettime in user space"]
    app -->|"writes to shared memory"| sq["io_uring SQ ring"]
    entry --> table["x64_sys_call()<br/>switch on syscall number"]
    table --> vfs["read / write / mmap ..."]
    sq --> uring["io_uring core<br/>io_submit_sqes()"]
    uring --> vfs
    vfs --> pc[("Page cache<br/>xarray of folios per file")]
    pc -->|"miss"| ra["Readahead +<br/>block I/O"]
    pc -->|"dirty pages"| wb["Writeback<br/>flusher kworkers"]
    table -->|"block or time up"| sched["Scheduler<br/>EEVDF pick + context switch"]
```

## 1. The system call entry path on x86-64

At boot, the kernel writes the address of its entry code into a CPU register (an MSR):
`wrmsrq(MSR_LSTAR, (unsigned long)entry_SYSCALL_64);` (`arch/x86/kernel/cpu/common.c:2271`).
From then on, the `syscall` instruction jumps there in ring 0, with the return address saved
in `rcx` and the flags in `r11`. The CPU switches nothing else, not even the stack, so the
first instructions are hand-written assembly (`arch/x86/entry/entry_64.S:87`):

```asm
SYM_CODE_START(entry_SYSCALL_64)
	swapgs                                       ; GS now points to this CPU's kernel data
	movq	%rsp, PER_CPU_VAR(cpu_tss_rw + TSS_sp2) ; stash the user stack pointer
	SWITCH_TO_KERNEL_CR3 scratch_reg=%rsp        ; page-table switch (only with PTI on)
	movq	PER_CPU_VAR(cpu_current_top_of_stack), %rsp ; now on the kernel stack
	pushq	$__USER_DS ... pushq %rcx            ; build struct pt_regs
	PUSH_AND_CLEAR_REGS rax=$-ENOSYS             ; save + zero all registers (Spectre hygiene)
	IBRS_ENTER / UNTRAIN_RET / CLEAR_BRANCH_HISTORY
	call	do_syscall_64
```

`do_syscall_64` (`arch/x86/entry/syscall_64.c:79`) range-checks the number with
`array_index_nospec` and calls `x64_sys_call`, which is now **a `switch` statement**
generated from the syscall table, not an array of function pointers (`:37`):
`#define __SYSCALL(nr, sym) case nr: return __x64_##sym(regs);`. A `switch` avoids an
indirect call, which is expensive under Spectre mitigations (my reading of why. The comment
only says it "creates denser code"). The table has 386 `common`/`64` entries, ending at
`472 fchroot` (`arch/x86/entry/syscalls/syscall_64.tbl`).

On the way out, `syscall_exit_to_user_mode` runs a loop of pending work
(`kernel/entry/common.c:42`): if `_TIF_NEED_RESCHED` is set it calls `schedule()` (`:55`),
and if a signal is pending it delivers it. **This is where most preemption of user code
happens:** the scheduler sets a flag, and the task gives up the CPU on its next way back to
user space. Then `do_syscall_64` decides between the fast `sysret` and the slow `iret`.
`sysret` is allowed only if `rcx == rip`, `r11 == flags`, and the address is canonical
(`syscall_64.c:101-127`). Intel CPUs have a known bug with non-canonical `sysret`.

```mermaid
flowchart TD
    u["user: syscall instruction<br/>rax = number, rcx = return rip"] --> e1["entry_SYSCALL_64: swapgs, kernel stack,<br/>push pt_regs, clear regs, Spectre mitigations"]
    e1 --> d["do_syscall_64 → x64_sys_call(nr)<br/>switch → __x64_sys_getpid ..."]
    d --> w{"exit work pending?<br/>NEED_RESCHED, signal"}
    w -- "yes" --> s["schedule() or<br/>deliver signal"] --> w
    w -- "no" --> chk{"sysret-safe?<br/>rcx == rip, r11 == flags"}
    chk -- "yes" --> sysret["sysret (fast)"]
    chk -- "no" --> iret["iret (slow)"]
```

What is active in this VM:
`/sys/devices/system/cpu/vulnerabilities/meltdown` says `Not affected`, so page-table
isolation is off at run time and `SWITCH_TO_KERNEL_CR3` costs nothing. `spectre_v2` says
`Enhanced / Automatic IBRS ... BHI: SW loop`, so `CLEAR_BRANCH_HISTORY` really runs
`clear_bhb_loop` (`entry_64.S:1538`) on **every** system call.

### The vDSO: system calls that aren't

Some calls only *read* kernel data. For those, the kernel maps a small shared library, the
**vDSO**, into every process, together with a read-only page of time data.
`clock_gettime` is implemented there (`arch/x86/entry/vdso/common/vclock_gettime.c:38`,
which includes the generic `lib/vdso/gettimeofday.c`). It reads the clocksource and the
kernel's time values in user space, so there is no `syscall` instruction at all.

### Experiment: what a system call costs

A loop of 2,000,000 calls each (`gcc -O2`, `syscall(SYS_getpid)` so glibc can't cache it):

| Operation | Run 1 | Run 2 | Run 3 |
|---|---|---|---|
| `getpid` (real syscall) | 108.7 ns | 83.4 ns | 84.7 ns |
| `clock_gettime` via vDSO | 28.0 ns | 22.6 ns | 30.3 ns |
| `clock_gettime` forced as a syscall | 153.9 ns | 157.3 ns | 143.3 ns |
| empty loop iteration | 2.2 ns | 1.8 ns | 2.2 ns |

`strace -c` proves the vDSO never enters the kernel. The program called `clock_gettime`
4,000,005 times (2 M in the vDSO loop, 2 M forced, 5 for timing), and strace saw
**2,000,000** of them, exactly the forced ones. `getpid` does almost no work, so my
reading is that most of its extra ~60 ns over a vDSO call is the entry and exit path above.

Two side lessons:

- **Under strace, `getpid` took 4,306 ns**, about 50 times slower, because ptrace stops the
  process twice per call. Never benchmark under strace.
- `perf record -e cpu-clock` on a `getpid` loop put **60% of samples in
  `syscall_enter_from_user_mode`** and almost none in `entry_SYSCALL_64`. That isn't where
  the time goes. The entry assembly runs with interrupts off, so the sampling timer's
  interrupt can only land once they are turned back on, which happens in that function. The
  VM exposes no hardware counters (`cycles <not supported>`), so perf has only this
  timer-based sampling.

## 2. The scheduler: runqueues, vruntime and EEVDF

Every CPU has a **runqueue**, `struct rq` (`kernel/sched/sched.h:1178`), holding one
sub-queue per **scheduling class**: `struct cfs_rq cfs; struct rt_rq rt; struct dl_rq dl;
struct scx_rq scx;` (`:1230`). Classes are tried in strict order: stop, deadline, realtime,
fair (or sched_ext, the eBPF-programmable class), idle. `__pick_next_task`
(`kernel/sched/core.c:6203`) has a fast path for the common case where every runnable
task is in the fair class: `if (... rq->nr_running == rq->cfs.h_nr_queued)` call
`pick_task_fair` directly.

The fair class (normal processes) is still in `fair.c`, whose header still reads
`Completely Fair Scheduling (CFS) Class` (`fair.c:3`). The data structures are the same as
in CFS. The **pick rule** changed.

### vruntime: CPU time scaled by weight

Each task has a `sched_entity` (`include/linux/sched.h:573`) with `vruntime`, `deadline`,
`vlag` and `slice`. When it runs for `delta_exec` nanoseconds, `update_curr`
(`fair.c:2166`) does:

```c
curr->vruntime += calc_delta_fair(delta_exec, curr);   /* fair.c:2193 */
/* calc_delta_fair: delta * NICE_0_LOAD / weight  ("delta /= w", fair.c:303) */
```

The weight comes from the nice value (`sched_prio_to_weight[40]`, `core.c:10604`):
nice 0 → 1024, nice 5 → 335, nice 10 → 110, nice -20 → 88761. Each nice step is about
1.25×, which the table's comment describes as "10% more or less CPU per step". A heavy
task's vruntime grows slowly, so it is allowed to run longer for the same vruntime.

### CFS: run the task with the smallest vruntime

CFS kept runnable tasks in a red-black tree sorted by vruntime and always ran the leftmost
one. That is fair over time, but it has no notion of **latency**: a task that wants to
run for 0.1 ms right now gets no help, and CFS needed heuristics (sleeper credit, wakeup
granularity, "buddies") to make interactive tasks feel responsive.

### EEVDF: eligible first, then earliest deadline

EEVDF (Earliest Eligible Virtual Deadline First, a 1995 paper) adds two ideas. The fair.c
comment states the math (`fair.c:594`):

```
lag_i = S - s_i = w_i * (V - v_i)        "Fair schedulers conserve lag: \Sum lag_i = 0"
V = \Sum v_i * w_i / \Sum w_i             the weighted average vruntime
```

- **Lag**: how much CPU a task is *owed*. `V` is the weighted average vruntime of the queue
  (`avg_vruntime`, `fair.c:749`, kept incrementally as `sum_w_vruntime / sum_weight`
  relative to `zero_vruntime` so the products don't overflow). A task is **eligible** if
  its lag is ≥ 0, that is `v_i <= V` (`vruntime_eligible`, `fair.c:916`, which compares with
  128-bit multiplication instead of dividing, "inaccurate due to the loss in precision").
- **Virtual deadline**: each time a task's slice is used up, it gets a new deadline
  `se->deadline = se->vruntime + calc_delta_fair(se->slice, se);` with the comment
  `EEVDF: vd_i = ve_i + r_i / w_i` (`update_deadline`, `fair.c:1232`, `:1248`). The default
  slice ("request size") is `sysctl_sched_base_slice = 700000ULL` (0.7 ms) times
  `1 + ilog2(ncpus)` (`fair.c:85`). A task can ask for a shorter slice with
  `sched_setattr()`, and a shorter slice gives an earlier deadline.

`pick_eevdf` (`fair.c:1130`) chooses "the task must be eligible" and then "the one with
the earliest virtual deadline". The tree is now sorted by **deadline** and augmented with
`min_vruntime` per subtree, so whole subtrees with no eligible task can be skipped in
O(log n):

| Step in `pick_eevdf` | If true, run |
|---|---|
| Only one task queued (`h_nr_queued == 1`) | that task |
| The "next buddy" is set and eligible (`PICK_BUDDY`) | the buddy |
| The current task is eligible and still inside its protected slice (`RUN_TO_PARITY`, `vprot`) | the current task |
| The leftmost node (earliest deadline) is eligible | the leftmost task |
| Otherwise walk down: go left if that subtree's `min_vruntime` is eligible, else check this node, else go right | the first eligible node, which has the earliest eligible deadline |

A hand-made example (not kernel output) of where EEVDF and CFS disagree. Three nice-0
tasks, times in ms of vruntime:

| Task | vruntime | slice | deadline | lag = V − v (V = 10.0) | Eligible? |
|---|---|---|---|---|---|
| A, batch job | 9.6 | 0.7 | 10.3 | +0.4 | yes |
| B, audio thread with a 0.1 ms slice | 9.9 | 0.1 | 10.0 | +0.1 | yes |
| C | 10.5 | 0.7 | 11.2 | −0.5 | no |

CFS runs A (smallest vruntime). EEVDF runs **B**: it is owed time and its deadline comes
first. A short slice buys *latency*, not extra *CPU share*. B will just get shorter, more
frequent turns.

### Sleeping, waking and lag

What happens to lag while a task sleeps was the hard part. In 7.4-rc1:

- On dequeue, `update_entity_lag` (`fair.c:883`) saves `vlag = V - vruntime`, clamped by
  `entity_lag` (`:856`) to about one slice plus a tick.
- On wakeup, `place_entity` (`fair.c:6329`) puts the task back at `V - vlag`, after
  inflating the lag so that adding the task doesn't dilute it (the long derivation
  `vl_i = (W + w_i)*vl'_i / W` in the comment). This is `PLACE_LAG` (`features.h:7`).
  Sleeping no longer earns a large bonus, as it could under CFS.
- **Delayed dequeue** (`DELAY_DEQUEUE`, `features.h:58`): a task with *negative* lag that goes
  to sleep stays in the tree, marked `sched_delayed`, until its lag decays to zero. Without
  this, a task could escape its debt with a short sleep. `Documentation/scheduler/sched-eevdf.rst`
  describes the same thing.

History, from the docs rather than the code: the rst says Linux "began transitioning to
EEVDF in version 6.6", replacing CFS's pick logic with Peter Zijlstra's 2023 patch set (LWN
articles 925371 and 969062 are cited there). The VM's 6.1 kernel predates it.

### Experiment: nice weights on 1 CPU (CFS in 6.1)

With one CPU, two CPU-bound processes *must* share it. That is the clean case for testing
weights, since there's no load balancing to muddy the result. I forked two spinners with
different nice values, stopped them after 4 s and read their CPU time from `/proc/<pid>/stat`:

| Pair | CPU time (s) | Measured share of the higher-weight task | Weight math |
|---|---|---|---|
| nice 0 vs nice 0 | 1.16 / 1.16 | 50.0% | 50% |
| nice 0 vs nice 5 (run 1) | 1.58 / 0.51 | 75.6% | 1024 / (1024+335) = 75.4% |
| nice 0 vs nice 5 (run 2) | 1.92 / 0.63 | 75.3% | 75.4% |
| nice 0 vs nice 10 (run 1) | 1.77 / 0.19 | 90.3% | 1024 / (1024+110) = 90.3% |
| nice 0 vs nice 10 (run 2) | 1.47 / 0.16 | 90.2% | 90.3% |

The *ratio* matches the weight table to within 0.3%. Both tasks together got only 1.6–2.6 s
of the 4 s: other workloads were taking the rest. The weights are the same in
EEVDF, so I expect the same shares on 6.6+. That is an inference: I couldn't run EEVDF here.
What I **can't** measure on this VM is anything EEVDF-specific (lag, deadlines,
`sched_setattr` slices). That needs a 6.6+ kernel and `/sys/kernel/debug/sched/`, and here
debugfs is not readable and `/proc/<pid>/sched` doesn't exist (no `CONFIG_SCHED_DEBUG`).
Load balancing between CPUs isn't covered at all.

## 3. Context switches

When `schedule()` picks a different task, `context_switch` (`kernel/sched/core.c:5524`)
does two things:

1. **Switch the address space**: `switch_mm_irqs_off(prev->active_mm, next->mm, next)`
   (`:5562`), which loads the new page-table root into CR3 (and with PCID can keep TLB
   entries tagged). If `next` is a kernel thread (`!next->mm`), it *borrows* the previous
   mm instead ("lazy TLB", `:5545`), because kernel threads never touch user addresses.
2. **Switch the registers and the stack**: `switch_to(prev, next, prev)` (`:5583`) →
   `__switch_to_asm` (`arch/x86/entry/entry_64.S:177`). It pushes the 6 callee-saved
   registers, does `movq %rsp, TASK_threadsp(%rdi)` / `movq TASK_threadsp(%rsi), %rsp`,
   refills the return stack buffer against Spectre, pops the other task's registers, and
   jumps to `__switch_to` (`arch/x86/kernel/process_64.c:610`) for FPU state, FS/GS bases
   and TLS.

The trick is that `switch_to` "returns" in a different task. The `call` happened on the old
task's stack, and the `ret` comes off the new task's stack, from wherever *that* task called
`switch_to` the last time it was switched out.

```mermaid
sequenceDiagram
    participant A as Process A (parent)
    participant K as Kernel on the CPU
    participant B as Process B (child)
    A->>K: write(pipe1): wake B (sched_wakeup)
    A->>K: read(pipe2): nothing yet, sleep
    K->>K: schedule() → pick_next_task → B
    K->>K: context_switch: switch_mm (CR3), switch_to (stack + regs)
    K-->>B: B returns from its earlier read()
    B->>K: write(pipe2): wake A
    B->>K: read(pipe1): sleep
    K->>K: schedule() → A, context_switch
    K-->>A: A's read() returns: one round trip done
```

### Experiment: pipe ping-pong

Two processes pass one byte back and forth over two pipes, 200,000 round trips. As a
baseline, one process writes and reads its *own* pipe, which never blocks:

| | Run 1 | Run 2 | Run 3 |
|---|---|---|---|
| 1 process, write + read (no switch) | 284 ns | 278 ns | 328 ns |
| 2 processes, one round trip | 1,884 ns | 2,235 ns | 2,089 ns |

`perf stat` on one run: **400,111 context switches** and **0 CPU migrations** for 200,000
round trips, so exactly 2 switches per round trip, plus 392,631 `sched:sched_wakeup` events.
A round trip is 4 pipe syscalls plus 2 switches. Subtracting 4 pipe operations (about
2 × 284 ns) from 2,089 ns leaves **about 760 ns per switch**, including the wakeup, the
pick and the page-table switch. That is my arithmetic, not a direct measurement.

The 1 CPU matters here. With two or more CPUs, the woken process would usually run on
*another* CPU, and this test would mostly measure the cross-CPU wakeup (an IPI and an idle
exit) rather than a switch. On this VM, every wakeup has to be followed by a real switch on
the same CPU. That makes the number cleaner, but it isn't what a multi-core server sees.

## 4. The page cache and readahead

Every file's cached data lives in its `struct address_space`, an **xarray** (a radix tree)
from file page index to **folio** (one or more contiguous pages). `read()` on a normal file
ends up in `filemap_read` (`mm/filemap.c:2805`):

1. `filemap_get_pages` (`:2704`) → `filemap_get_read_batch` (`:2487`) walks
   `mapping->i_pages` under RCU, so a cache hit takes no lock.
2. If nothing is there: `page_cache_sync_ra` (`:2732`) starts readahead and allocates folios,
   then waits for the I/O.
3. If the last folio found has the **`PG_readahead`** flag, it calls `filemap_readahead` →
   `page_cache_async_ra`, which starts the *next* window in the background.
4. `copy_folio_to_iter` (`:2893`) copies into your buffer and `folio_mark_accessed` feeds
   the LRU that decides what to evict later.

Readahead is described in the big comment at `mm/readahead.c:419`. The window is sized by
`get_init_ra_size` (`:390`: "1-2 page = 16k, 3-4 page 32k, 5-8 page = 64k, > 8 page = 128k
initial") and grows 4× and then 2× per hit (`get_next_ra_size`, `:408`) up to
`read_ahead_kb` (128 KiB on this disk). A marker page `async_size` pages before the end
triggers the next window, so I/O overlaps with the application's processing ("readahead
pipelining").

```mermaid
flowchart TD
    r["read(fd, buf, 4096)"] --> fr["filemap_read()"]
    fr --> look["xarray lookup under RCU<br/>filemap_get_read_batch"]
    look -->|"hit"| mark{"folio has<br/>PG_readahead?"}
    look -->|"miss"| sync["page_cache_sync_ra()<br/>allocate folios, submit bios"]
    sync --> waitio["wait for this folio's I/O"]
    waitio --> copy
    mark -- "yes" --> async["page_cache_async_ra()<br/>start next window, don't wait"]
    async --> copy
    mark -- "no" --> copy["copy_folio_to_iter()<br/>kernel → user buffer"]
    copy --> acc["folio_mark_accessed()<br/>LRU aging"]
```

### Experiment: cold versus warm, and readahead on and off

A 128 MiB file of random bytes, read sequentially with 4 KiB `read()` calls:

```
Cached: 1226236 kB   fincore: 32223 pages cached   (before)
$ sync; echo 3 | sudo tee /proc/sys/vm/drop_caches
Cached:  244256 kB   fincore:     0 pages cached   (whole machine's page cache dropped)
cold read: 128 MiB in 32768 reads: 0.137 s =  932 MiB/s
Cached:  379984 kB   fincore: 32768 pages cached   (+135,728 kB: the file plus my binaries)
warm read: 128 MiB in 32768 reads: 0.034 s = 3815 MiB/s
warm read: 128 MiB in 32768 reads: 0.029 s = 4376 MiB/s
```

`drop_caches` is a one-time action, not a setting. There's nothing to revert, and the cache
refills on its own. For the repeated runs I evicted *only my file* with
`posix_fadvise(POSIX_FADV_DONTNEED)`, so other workloads' caches weren't disturbed. Then I
compared normal readahead with `POSIX_FADV_RANDOM`, which turns readahead off for that file,
and diffed `/sys/block/vda/stat` around each run:

| Cold read, 4 KiB `read()`s | MiB/s (4 runs) | Disk requests | Requests in flight on average |
|---|---|---|---|
| Readahead on | 1108, 1073, 869, 1168 | 28,102 | 3,758 ms of I/O time in 0.110 s ≈ **34** |
| Readahead off (`FADV_RANDOM`) | 48, 50, 54, 50 | 32,776 | 2,192 ms in 2.545 s ≈ **0.9** |
| Warm (in cache) | 3815, 4376 | 0 | – |

A **22× difference** from readahead alone. Not the result I expected: readahead did *not*
make the disk requests much bigger (28,102 requests for 128 MiB is still about 4.7 KiB each,
with 0 merges), because this virtio disk reports `max_segments = 1`, so physically scattered
pages can't be combined into one request. The win came from **parallelism**: readahead puts
dozens of requests in flight at once, while a reader without readahead waits for each 4 KiB,
one at a time, at about 78 µs each. The virtual disk is probably backed by the host's page
cache, which is why "cold" is still 1 GiB/s. A real SSD or HDD would be slower and would show
a bigger gap.

## 5. Dirty pages and writeback

`write()` to a file normally just copies into page-cache folios and marks them dirty
(`filemap_dirty_folio`, `mm/page-writeback.c:2703`). The data reaches the disk later:

- **Periodic**: the flusher wakes every `dirty_writeback_interval = 5 * 100` centiseconds
  (`page-writeback.c:102`) and writes inodes dirtied more than
  `dirty_expire_interval = 30 * 100` ago (`:109`). See `wb_check_old_data_flush`
  (`fs/fs-writeback.c:2383`), `.reason = WB_REASON_PERIODIC`.
- **Background**: once dirty memory passes `dirty_background_ratio = 10` (% of dirtyable
  memory, `:74`), the flusher starts writing right away (`wb_check_background_flush`, `:2365`).
- **Throttling**: above `vm_dirty_ratio = 20` (`:91`), `balance_dirty_pages` (`:1791`) makes
  the *writing task itself* sleep, so a fast writer can't fill RAM with dirty pages.
- **`fsync`** forces it now. Memory reclaim (`reason=vmscan`) can force it too.

```mermaid
stateDiagram-v2
    [*] --> NotCached
    NotCached --> Clean: read() miss,<br/>readahead fills folio
    Clean --> Dirty: write() or store<br/>to MAP_SHARED mmap
    Dirty --> Writeback: flusher or fsync
    Writeback --> Clean: I/O completes
    Clean --> NotCached: reclaim, FADV_DONTNEED,<br/>drop_caches
```

### Experiment: watching Dirty in /proc/meminfo

`dd` of 64 MiB, then `/proc/meminfo` sampled every 2 s:

```
write() of 64 MiB returned after .038 s        (≈1.7 GB/s: a memory copy, not a disk write)
t=0s  Dirty: 65508 kB
t=4s  Dirty: 66328 kB
t=6s  Dirty: 33564 kB      ← about half written
t=12s Dirty:   384 kB      ← the rest written
```

The file was written after 6–12 s, not after the 30 s expiry. The global background threshold
was `nr_dirty_background_threshold 31918` pages (about 125 MiB), above my 64 MiB. A second
run with `perf record -a -e writeback:writeback_start` showed `reason=background` events
tagged with a `cgroup_ino`. My explanation (an inference): this VM's processes run in
`workload.slice` with `memory.max = 1610612736` (1.5 GiB), and cgroup v2 writeback
applies dirty limits **per memory cgroup**. With other workloads using that cgroup's memory,
its own background threshold is lower than the global one. Across that 38 s, system wide,
the trace counted 58 `periodic`, 32 `background`, 31 `vmscan` and 1 `foreign_flush`
writeback starts.

And `fsync` cost: 64 × 1 MiB `write()` took 28–34 ms, and the `fsync()` after it took
56–61 ms (3 runs). The "fast write, slow durability" split is why databases care so much about
fsync (see [`02-sqlite.md`](02-sqlite.md)).

## 6. mmap and the page cache

A file `mmap` with `MAP_SHARED` maps **the same page-cache folios** into your page tables.
There is no second copy. Reading the mapping triggers page faults instead of system calls:

- `filemap_fault` (`mm/filemap.c:3573`) looks up the folio. On a miss,
  `do_sync_mmap_readahead` (`:3347`) does **read-around**:
  `ra->start = vmf->pgoff - ra->ra_pages / 2; ra->size = ra->ra_pages;` (`:3453`),
  that is, half before and half after the fault, because mmap access is often not sequential.
  It gives up after too many misses (`mmap_miss > MMAP_LOTSAMISS`).
- **Fault-around**: on a fault for a page that *is* cached, `filemap_map_pages` (`:3917`)
  maps the neighbours that are already cached too. The window is
  `fault_around_pages = 65536 >> PAGE_SHIFT`, 16 pages (`mm/memory.c:5943`).

### Experiment: counting page faults

I mapped the 128 MiB file (32,768 pages), touched one byte per page, and read the fault
counts from `getrusage`:

| | Minor faults | Major faults | Time |
|---|---|---|---|
| Cold (evicted first) | 1,027 | **1,025** | 82.7 ms |
| Warm, run 1 | **2,051** | 0 | 4.8 ms |
| Warm, run 2 | 2,051 | 0 | 3.3 ms |

Both numbers match the source. Warm: 32,768 pages / 16 (fault-around) = 2,048, plus 3 for
the program's own pages. Cold: about 1,025 major faults, so each one brought in about 32 pages
(128 KiB, the read-around window). With the data in the cache, mmap touched each page for
about 0.1 µs (3.3 ms / 32,768), while `read()` with 4 KiB calls took about 0.9 µs per page
(29–34 ms above). mmap avoids the per-call syscall and the copy into a user buffer.

## 7. io_uring: system calls without the system calls

`read()` costs a syscall per operation, and while it waits it blocks the thread. io_uring
(Linux 5.1, by Jens Axboe) replaces this with **two ring buffers in memory shared between the
program and the kernel**:

- **SQ (submission queue)**: the program writes 64-byte `struct io_uring_sqe` entries
  (`include/uapi/linux/io_uring.h:32`: opcode, fd, offset, buffer address, `user_data`...)
  and advances `sq.tail`.
- **CQ (completion queue)**: the kernel writes 16-byte `struct io_uring_cqe`s
  (`:501`: `user_data`, `res`, `flags`) and advances `cq.tail`.

The header comment in `include/linux/io_uring_types.h:194` gives the ownership rule: "The
kernel controls head of the sq ring and the tail of the cq ring, and the application controls
tail of the sq ring and the head of the cq ring." Each side writes only its own index, so
**no locks are needed**, only memory barriers. The kernel reads the tail with
`smp_load_acquire(&rings->sq.tail)` (`io_uring/io_uring.h:486`) and publishes completions with
`smp_store_release(&ctx->rings->cq.tail, ...)` (`io_commit_cqring`, `:425`). The program maps
the rings with `mmap` at the fixed offsets `IORING_OFF_SQ_RING 0`, `IORING_OFF_CQ_RING
0x8000000` and `IORING_OFF_SQES 0x10000000` (`io_uring.h:552-554`).

```mermaid
flowchart TD
    prod["Application: fill SQEs,<br/>store-release sq.tail"] --> sq[("Shared: SQ ring + SQE array<br/>64 B per SQE")]
    sq --> sub["Kernel: load-acquire sq.tail,<br/>io_submit_sqes()"]
    sub --> io["Kernel: do the I/O<br/>(page cache, block layer, network)"]
    io --> cq[("Shared: CQ ring<br/>16 B per CQE")]
    cq --> cons["Application: read CQEs,<br/>advance cq.head"]
    cons -. "next batch" .-> prod
```

What the rings look like from user space (6.1, liburing 2.3, a 64-entry ring):

```
sizeof sqe=64 cqe=16; sq_entries=64 cq_entries=128 features=0x1fff (SINGLE_MMAP=1)
sq_off: head=0 tail=64 flags=276 array=2368   cq_off: head=128 tail=192 cqes=320
7f20b0a7b000-7f20b0a7c000 rw-s 10000000 00:0d 297953   anon_inode:[io_uring]   ← SQEs
7f20b0a7c000-7f20b0a7d000 rw-s 00000000 00:0d 297953   anon_inode:[io_uring]   ← SQ + CQ rings
```

Two shared (`rw-s`) mappings of the same anonymous inode. The CQ is twice the SQ by default,
and on 6.1 the heads and tails are each on their own 64-byte cache line (0, 64, 128, 192), so
the two sides don't fight over a line. In 7.4-rc1, `struct io_uring` is a plain
`{ u32 head; u32 tail; }` (`io_uring_types.h:182`) with no alignment, so I expect different
offsets there. I didn't look up the commit that changed it.

### Three ways to talk to the kernel

1. **Batched `io_uring_enter`** (`io_uring/io_uring.c:2849`): one syscall submits
   `to_submit` SQEs (`io_submit_sqes`) and, with `IORING_ENTER_GETEVENTS`, waits for
   `min_complete` CQEs. N operations cost 1 syscall.
2. **SQPOLL** (`IORING_SETUP_SQPOLL`): a kernel thread named `iou-sqp-<pid>`
   (`io_uring/sqpoll.c:302`) polls the SQ tail. Submitting becomes **a memory write with no
   syscall at all**. When it has been idle for `sq_thread_idle`, it sets
   `IORING_SQ_NEED_WAKEUP` in the shared flags (`:391`) and calls `schedule()` (`:420`).
   The program then has to make one `io_uring_enter(IORING_ENTER_SQ_WAKEUP)` to wake it.
3. **Completions without blocking a thread**: a buffered read whose page isn't cached is not
   given to a worker thread. `io_rw_should_retry` (`io_uring/rw.c:779`) registers a callback on
   the folio's wait queue (`IOCB_WAITQ`). When the disk I/O unlocks the folio, the callback
   queues a retry as task work, which then copies from the now-filled cache.

```mermaid
sequenceDiagram
    participant App as Application
    participant SQ as SQ ring (shared)
    participant T as iou-sqp kernel thread
    participant CQ as CQ ring (shared)
    App->>SQ: write 64 SQEs, store-release sq.tail
    Note over App,SQ: no syscall
    T->>SQ: load-acquire tail, fetch SQEs
    T->>T: issue reads (page cache / block layer)
    T->>CQ: write CQEs, store-release cq.tail
    App->>CQ: poll cq.tail, consume, advance cq.head
    Note over T: idle longer than sq_thread_idle
    T->>SQ: set IORING_SQ_NEED_WAKEUP, sleep
    App->>T: io_uring_enter(SQ_WAKEUP): the only syscall
```

### Experiment 1: warm 4 KiB reads, syscalls counted

All 32,768 blocks of the cached 128 MiB file, read with `pread()` in a loop and with io_uring
in batches. Syscalls counted with `strace -f -c` and `perf stat -e raw_syscalls:sys_enter`:

| Method | Total syscalls | Of which pread64 / io_uring_enter | ns per read (median of 5, range) |
|---|---|---|---|
| `pread()` loop | 32,814 | 32,770 pread64 | 641 (520–778) |
| io_uring, batch 1 | – | – | 723 (614–1230) |
| io_uring, batch 8 | – | – | 588 (547–744) |
| io_uring, batch 64 | **564** | 512 io_uring_enter | 572 (528–709) |
| io_uring, batch 256 | – | – | 647 (624–1050) |
| SQPOLL + `submit_and_wait` | 564 | 512 io_uring_enter | 587 (501–691) |
| SQPOLL + spin on the CQ in user space | **52** | **0** io_uring_enter | **157,096–174,187** |

- **The syscall count drops 64-fold**, exactly `32,768 / 64 = 512`. The remaining 52 are
  program startup.
- **The time hardly changes**: about 10% at best, within this machine's noise. A cached 4 KiB
  read is mostly the xarray lookup and a 4 KiB copy, and the syscall itself is about 85 ns of
  roughly 600. io_uring removes the part that was already small.
- **SQPOLL with no syscalls at all was about 250× slower on this VM.** The program spun
  waiting for the CQ while the `iou-sqp` thread needed *the same single CPU* to do the work.
  `perf stat` counted 1,582 context switches in 5.7 s, one every about 3.6 ms, close to the
  4 ms tick (`HZ=250`). Each handoff waited for the timer to preempt the spinner. SQPOLL
  only makes sense if the poll thread has its own CPU (`sq_thread_cpu`). With the normal
  `submit_and_wait` (a sleeping wait), SQPOLL behaved like plain batching.

### Experiment 2: cold random reads, where io_uring wins

4,096 random 4 KiB blocks of the *evicted* file, with readahead off (`FADV_RANDOM`):

| Method | Run 1 | Run 2 | Run 3 | Disk busy time (ms) |
|---|---|---|---|---|
| `pread()` loop | 333.7 ms | 284.2 ms | 330.0 ms | 298 / 253 / 289 |
| io_uring, batch 1 | 329.1 ms | 330.8 ms | 360.5 ms | 285 / 291 / 285 |
| io_uring, batch 64 | **19.2 ms** | **19.8 ms** | **24.7 ms** | 838 / 845 / 894 |

```mermaid
xychart-beta
    title "4096 cold random 4 KiB reads, ms (lower is better, run 1)"
    x-axis ["pread loop", "io_uring batch 1", "io_uring batch 64"]
    y-axis "milliseconds" 0 --> 350
    bar [333.7, 329.1, 19.2]
```

**About 15× faster**, and the disk statistics show why: 838 ms of summed request time in
19.2 ms of wall time means about 44 reads were in flight at once, while the `pread()` loop and
batch 1 keep about 0.9 in flight. Same lesson as readahead: the win is having many I/Os
**outstanding** from a single thread. Doing that with `read()` would need dozens of threads.
`perf stat` showed 0 `io_uring:io_uring_queue_async_work` events, so no io-wq worker threads
were used. The waitqueue-callback path above did the work. It took 118 syscalls in total
(64 `io_uring_enter`) for 4,096 reads.

## Things that make the Linux kernel special

- **The fast path is engineered down to the instruction.** A system call is about 85 ns here,
  and part of that is Spectre/BHI mitigation (`clear_bhb_loop` on every entry). The vDSO
  removes the kernel entirely for time reads (about 25 ns), and the syscall table is a
  `switch` to avoid an indirect call.
- **Preemption mostly happens at the edges.** The scheduler sets `NEED_RESCHED`, and the
  switch happens on the next return to user space or at an explicit `schedule()`. The
  scheduler mostly *decides*. The entry/exit code and `context_switch` *act*.
- **EEVDF replaced heuristics with a model.** Lag says *who* is owed CPU, deadline says *who
  needs it soonest*, and weights still decide the long-run share (75.4% / 24.6% for nice 0/5,
  matched to 0.3% on 1 CPU).
- **The page cache is the file system.** read, write, and mmap all go through the same folios.
  `write()` returns at memory speed, and durability is a separate step (`fsync`). Readahead's
  value here was parallelism (34 requests in flight against 0.9), worth 22×.
- **io_uring moves the boundary into shared memory.** Two lock-free rings, each index written
  by only one side, turn N syscalls into 1 or 0. It shines when operations would block (15×
  on cold random reads) and matters little when they don't (about 10% on cached reads).

## Where to start reading

1. `arch/x86/entry/entry_64.S`: `entry_SYSCALL_64` (`:87`) and `__switch_to_asm` (`:177`).
   Then `arch/x86/entry/syscall_64.c` (`do_syscall_64`, `:79`) and `kernel/entry/common.c`
   (the exit-work loop, `:42`).
2. `kernel/sched/fair.c`: the lag comment at `:591`, `avg_vruntime` (`:749`), `pick_eevdf`
   (`:1130`), `update_deadline` (`:1232`), `place_entity` (`:6329`). `features.h` lists the
   tunable behaviours with one-line explanations. `Documentation/scheduler/sched-eevdf.rst` is
   short.
3. `kernel/sched/core.c`: `__schedule` (`:7207`), `__pick_next_task` (`:6203`), `context_switch`
   (`:5524`), the weight table (`:10604`).
4. `mm/filemap.c`: `filemap_read` (`:2805`) and `filemap_fault` (`:3573`). `mm/readahead.c`: the
   design comment at `:419`. `mm/page-writeback.c` and `fs/fs-writeback.c` for the flusher.
5. `include/uapi/linux/io_uring.h` (the SQE/CQE layout), `io_uring/io_uring.c` (`io_uring_enter`,
   `:2849`; `io_get_sqe`, `:2145`), `io_uring/sqpoll.c` (`io_sq_thread`, `:302`), `io_uring/rw.c`
   (`io_rw_should_retry`, `:779`).
6. Try it:
   - `strace -c ./prog` counts syscalls, but never trust its timings.
   - `sudo perf stat -e context-switches,cpu-migrations,sched:sched_switch,raw_syscalls:sys_enter ./prog`.
   - `grep -E '^(Cached|Dirty|Writeback):' /proc/meminfo` and `fincore FILE` for the page cache.
     Use `posix_fadvise(fd,0,0,POSIX_FADV_DONTNEED)` to evict one file instead of `drop_caches`.
   - `diff` two snapshots of `/sys/block/<dev>/stat`: field 1 is reads and field 4 is ms spent,
     and their ratio over wall time is the average number of I/Os in flight.
   - `sudo perf record -a -e writeback:writeback_start` shows *why* writeback started (`reason=`).
   - `nice -n 5 ./spin & ./spin` on one CPU, then compare CPU times with the weight table.

---

[← 13. Compilers](13-compilers-llvm-rust.md) · [Index](README.md) · [15. Containers →](15-containers.md)

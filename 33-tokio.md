# Tokio and Rust async: futures, wakers, work stealing, epoll and a timer wheel

Source read: `tokio-rs/tokio` at `f674449` (2026-11-03; `tokio/Cargo.toml` says version
**1.54.1**), `tokio-rs/mio` at `1993e99` (2026-11-03, version 1.2.4), and the Rust standard
library files `library/core/src/future/future.rs`, `task/wake.rs`, `task/poll.rs` and `pin.rs`,
downloaded at the `1.99.1` tag from the `rust-lang/rust` GitHub repo.
Experiments: **rustc 1.99.1 / cargo 1.99.1**, installed with rustup (minimal profile) into
`/tmp`. I built small release-mode programs against the **same tokio checkout** as a path
dependency, so the code I read is the code I ran (features `rt`, `rt-multi-thread`, `macros`,
`time`, `net`, `sync`, `io-util`; cargo resolved mio 1.2.4, the version I read). The tokio build
took 28 s with `-j1` and peaked at 424 MB RSS. Also used: `strace 6.1`, `rustc --emit=mir`,
Python 3.11 as a TCP client. The VM has 1 CPU shared with other workloads, so the
nanosecond timings drift by ±30% between runs. I show several runs where it matters.

## What it is

Rust has `async fn` and `.await` in the language, but **no runtime**. The compiler turns
an `async fn` into a value (a *future*) that knows how to make progress when someone calls its
`poll` method. Something still has to call `poll`, find out when a socket becomes readable,
keep track of timers, and spread work over threads. That something is an **executor** (also
called a runtime), and **Tokio** is the most used one.

Tokio is a library with these parts:

| Part | Where | What it does |
|---|---|---|
| Task system | `runtime/task/` | Puts each spawned future in one heap cell, with a header, a state word and a waker |
| Schedulers | `runtime/scheduler/multi_thread/`, `current_thread/` | Decides which task to poll next: N worker threads with work stealing, or one thread |
| I/O driver | `runtime/io/`, plus the `mio` crate | Registers sockets with epoll and wakes the task waiting on a socket when it becomes ready |
| Time driver | `runtime/time/` | A hierarchical timer wheel with 1 ms resolution: `sleep`, `timeout`, `interval` |
| Blocking pool | `runtime/blocking/` | Extra OS threads (up to 512) for code that blocks: file I/O, DNS, CPU-heavy work |
| Sync primitives | `sync/` | Async `Mutex`, `mpsc`, `oneshot`, `Notify` ... that park tasks, not threads |
| Coop budget | `task/coop/` | Makes a busy task yield after 128 operations on Tokio resources |

Analogy: a restaurant with a few waiters (worker threads) and many tables (tasks). A waiter
never stands at a table waiting for a customer to decide. He takes what is ready, leaves a
bell (the **waker**) on the table, and goes to the next one. When the customer rings, the table
goes back in the waiter's queue. A waiter with an empty queue takes tables from another waiter's
queue (**work stealing**). The kitchen buzzer (epoll) and the clock on the wall (timer wheel)
ring the bells for things outside the restaurant.

Compared with the other runtimes in these notes:

| | Tokio | Go ([09-go-runtime.md](09-go-runtime.md)) | BEAM ([30-beam.md](30-beam.md)) | nginx ([18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md)) |
|---|---|---|---|---|
| Unit of work | task = a future (state machine), no stack of its own | goroutine with its own growable stack | process with its own heap and stack | a connection's state plus callbacks |
| Memory per idle unit (measured) | **~256 B heap, ~465 B RSS** | ~2.7 KB | ~2.7 KB (858 B hibernated) | not measured |
| Who decides when to switch | the task, at `.await` returning `Pending` | runtime: 10 ms time slice, async preemption by signal | VM: every 4000 reductions | the callback returns |
| A busy loop in user code | blocks its worker thread | preempted | preempted | blocks the worker process |
| I/O | epoll, edge-triggered, via mio | netpoller (epoll) | its own poll set | epoll, edge-triggered |
| Timers | 6-level wheel, 1 ms ticks | per-P heap | per-scheduler wheel | red-black tree |

The Go netpoller and BEAM timer columns come from what I know of those runtimes, not from this
session's reading. nginx's red-black tree is `ngx_event_timer_rbtree` (`src/event/ngx_event_timer.c:13`).

```mermaid
flowchart TD
    user["async fn main, tokio::spawn(fut)"] --> cell["Task cell on the heap<br/>Header + Core(future) + Trailer<br/>runtime/task/core.rs"]
    cell --> sched["Scheduler<br/>multi_thread: per-worker queue of 256 + LIFO slot<br/>plus one global inject queue"]
    sched -- "poll the future" --> fut["Future::poll<br/>returns Ready or Pending"]
    fut -- "Pending: a Waker is stored<br/>in the resource" --> res["Resources<br/>TcpStream, Sleep, mpsc, Notify"]
    res --> io["I/O driver<br/>mio, epoll_wait, ScheduledIo"]
    res --> tm["Time driver<br/>timer wheel, 6 levels x 64 slots"]
    io -- "socket ready: waker.wake()" --> sched
    tm -- "deadline passed: waker.wake()" --> sched
    fut -- "blocking work" --> bp["spawn_blocking pool<br/>up to 512 OS threads"]
```

## 1. `async fn` is a state machine: `Future`, `poll`, `Pin`, `Waker`

**The idea.** The whole interface between a future and an executor is one trait with one
method (`library/core/src/future/future.rs:37` and `:113`):

```rust
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

`Poll` is an enum with two variants, `Ready(T)` and `Pending` (`task/poll.rs:14`). The rule
is written in the docs on `poll`: if it returns `Pending`, the future must arrange for
`cx.waker()` to be woken when it can make progress. The executor never polls in a loop. It
waits for a wake.

- **`Context`** carries a reference to a **`Waker`** (`task/wake.rs:218`, field `waker: &'a Waker`).
- **`Waker`** is a hand-made trait object: `RawWaker { data: *const (), vtable: &'static
  RawWakerVTable }` (`wake.rs:22`), and the vtable has four functions, `clone`, `wake`,
  `wake_by_ref` and `drop` (`wake.rs:109`-`:139`). The executor decides what `data` points to.
  Tokio points it at the task's header (section 2).
- **`Pin<&mut Self>`** (`pin.rs:1091`, a wrapper around a pointer) promises that the future
  will not move in memory again once polled. This matters because a compiled `async fn` can hold
  references into **itself**: a local `buf` and a borrow of `buf` held across an `.await` both live
  inside the same struct. Moving the struct would leave the borrow dangling. A `Pin` can only be
  made safely for types that don't care (`Unpin`) or by putting the value on the heap
  (`Box::pin`) or on a stack frame that is never moved (`pin!`). Tokio puts every task's future
  in a heap cell, so it never moves.

The compiler turns an `async fn` into a **coroutine**: an enum with one variant per `.await`
point (a "suspend point"), plus `Unresumed` (created, never polled), `Returned` and `Panicked`.
Each variant holds the locals that are **still alive across that `.await`**. `poll` is a
`match` on the current variant. This was compiled to MIR with `rustc --emit=mir` (stable):

```rust
pub async fn add(a: u64) -> u64 { let buf = [a; 4]; YieldOnce(false).await; buf[0] + buf[3] }
```

```rust
fn add::{closure#0}(_1: Pin<&mut {async fn body of add()}>, _2: &mut Context<'_>) -> Poll<u64> {
    coroutine layout {
        field _s0: [u64; 4];
        field _s1: YieldOnce;
        variant_fields = {
            Unresumed(0): [],
            Returned (1): [],
            Panicked (2): [],
            Suspend0 (3): [_s0, _s1],
        }
    ...
        _15 = discriminant((*_16));
        switchInt(move _15) -> [0: bb16, 1: bb15, 2: bb14, 3: bb13, otherwise: bb5];
    ...
        _0 = Poll::<u64>::Pending;
        discriminant((*_16)) = 3;          // remember: we are parked at Suspend0
    ...
        _0 = Poll::<u64>::Ready(move _14);
        discriminant((*_16)) = 1;          // Returned
```

`buf` is stored in the state because it is used after the `.await`. `a` is kept as a captured
argument (`debug a => ((*_16).0: u64)`). The future measured **48 bytes**: 8 (`a`) + 32
(`buf`) + 1 (`YieldOnce`) + 1 (the discriminant), rounded up to 8-byte alignment.

Calling `add(1)` runs **no code** from the body. It only builds the `Unresumed` struct. That
is why "futures are lazy" in Rust, and why a future that is never polled (or is dropped) simply
never runs. Section 7 builds on this.

```mermaid
sequenceDiagram
    participant E as Executor (Tokio worker)
    participant F as Task future
    participant R as Resource (socket, timer, channel)
    E->>F: poll(cx) with the task's Waker
    F->>R: try the operation
    R-->>F: not ready, keeps a clone of the Waker
    F-->>E: Poll::Pending (state saved in the enum)
    Note over E,F: E polls other tasks<br/>F costs nothing while parked
    R->>E: waker.wake() puts the task back in a run queue
    E->>F: poll(cx) again, resumes at the saved variant
    F-->>E: Poll::Ready(value)
```

### Experiment: how big are futures?

`std::mem::size_of_val(&f())` for a set of `async fn`s (`leaf()` is a `yield_now().await`;
release build, numbers are bytes):

| async fn | size | Why |
|---|---|---|
| `async fn empty() {}` | **1** | only the state discriminant |
| `leaf()`: `yield_now().await; 1` | 24 | the `YieldNow` future it awaits |
| `one_await()`: `leaf().await` | 32 | contains `leaf`'s 24 bytes + its own tag |
| `holds_small()`: `let x: u64`, await, return `x` | 40 | +8 for `x` held across the await |
| `holds_1k()`: `let buf = [1u8; 1024]`, await, use `buf` | **1056** | the whole array lives in the future |
| `drops_before_await()`: `buf` used only before the await | **32** | `buf` is dead at the await, not stored |
| `two_awaits_disjoint()`: two 1 KiB buffers, each in its own block with its own await | 1056 | the two blocks share one slot (the layout overlaps them) |
| `two_awaits_both_live()`: both 1 KiB buffers alive at the second await | **2080** | both stored |
| `boxed_1k()`: `Box::new([1u8; 1024])` across await | 40 | only the 8-byte pointer |
| `nested()`: `holds_1k().await + holds_1k().await` | 1064 | the child futures run one after another, so they share space |
| `lock_held(&Mutex)`: `m.lock().await` then another await with the guard | 144 | the `Lock` future (semaphore waiter) |
| `sleeper()`: `tokio::time::sleep(1ms).await` | 120 | a `Sleep` holds its timer entry inline |

```mermaid
xychart-beta
    title "size_of_val of each async fn future, bytes (rows of the table above)"
    x-axis ["empty", "await", "u64", "1K dead", "1K", "2K disj", "2K live", "Box", "sleep", "lock"]
    y-axis "bytes" 0 --> 2200
    bar [1, 32, 40, 32, 1056, 1056, 2080, 40, 120, 144]
```

So a future's size is the **largest set of locals alive at any one `.await`**, summed through
every nested future it awaits. This is the "stack" of an async task, computed at compile time.
(Chart labels: "1K dead" = `drops_before_await`, "2K disj"/"2K live" = the two
`two_awaits_*` rows, "lock" = `lock_held`.) A goroutine instead starts with 2 KiB and grows at run time ([09-go-runtime.md](09-go-runtime.md)).
Rust's version has a cost: deep chains of `async fn`s that hold big buffers produce big futures,
and moving those around before they are pinned costs `memcpy`. A `Box` breaks the chain
(`boxed_1k` is 40 bytes). Recursion needs a `Box`, because the type would otherwise contain
itself.

## 2. Tasks: one heap cell with a header, a state word and a waker

**The idea.** `tokio::spawn(fut)` allocates **one** block of memory, the `Cell`, that holds
everything about the task. A `RawTask` is a pointer to it, and every handle (the `JoinHandle`,
the run-queue entry, each `Waker`) is that same pointer plus a reference count.

`runtime/task/core.rs:125`:

```rust
#[repr(C)]
pub(super) struct Cell<T: Future, S> {
    pub(super) header: Header,     // Hot task state data
    pub(super) core: Core<T, S>,   // Either the future or output, depending on the execution stage.
    pub(super) trailer: Trailer,   // Cold data
}
```

- On x86_64 the cell is `repr(align(128))` (`core.rs:68`). The comment says "Starting from
  Intel's Sandy Bridge, spatial prefetcher is now pulling pairs of 64-byte cache lines at a
  time, so we have to align to 128 bytes rather than 64." Two tasks never share a prefetch pair,
  so two threads touching two tasks don't slow each other down (false sharing).
- `Header` (`core.rs:167`): `state: State` (one `AtomicUsize`), `queue_next` (an intrusive
  link, so the global inject queue is a linked list through the tasks themselves and needs no
  extra allocation), `vtable: &'static Vtable` (the type-erased `poll`/`dealloc`/... functions
  for this `T`), and `owner_id`.
- `Core` (`core.rs:147`): the scheduler handle, the task id, and
  `stage: Stage<T>` = `Running(T)` / `Finished(Result<T::Output>)` / `Consumed`
  (`core.rs:223`). The future and its output share the same bytes.
- `Trailer` (`core.rs:203`): the `owned` list pointers (all tasks of a runtime are in one
  intrusive list, so shutdown can cancel them), and the `JoinHandle`'s waker.

**The state word.** All synchronization on a task is CAS loops on one `usize`
(`runtime/task/state.rs:17`-`:61`):

| Bits | Name | Meaning |
|---|---|---|
| 0 | `RUNNING` | a thread is polling the future right now |
| 1 | `COMPLETE` | the future finished (never cleared) |
| 2 | `NOTIFIED` | the task is in a run queue (or will be put back by its poller) |
| 3 | `JOIN_INTEREST` | a `JoinHandle` still exists |
| 4 | `JOIN_WAKER` | the `JoinHandle` stored a waker in the trailer |
| 5 | `CANCELLED` | `abort()` or shutdown asked the task to stop |
| 6-63 | ref count | `REF_ONE = 1 << REF_COUNT_SHIFT`, so the count starts at bit 6 |

`const INITIAL_STATE: usize = (REF_ONE * 3) | JOIN_INTEREST | NOTIFIED;` (`state.rs:61`): a new
task starts with **3 references**, "stored in an `OwnedTasks`", "sent to the scheduler as an
ordinary notification" and "for the `JoinHandle`".

The `NOTIFIED` bit is what makes waking cheap and idempotent. `transition_to_notified_by_val`
(`state.rs:215`) has three cases:

- task is **running**: set `NOTIFIED` and do nothing else. The thread polling it will see the
  bit when `poll` returns and put it back in the queue (`transition_to_idle`, `:151`, returns
  `OkNotified`);
- already **notified or complete**: just drop the reference;
- **idle**: set `NOTIFIED`, add a reference, and **submit** it to the scheduler.

So a task woken 1,000 times while it waits is queued once. Tokio's `Waker` vtable
(`runtime/task/waker.rs:115`):
`RawWakerVTable::new(clone_waker, wake_by_val, wake_by_ref, drop_waker)`. `clone_waker` is
`state.ref_inc()` (`:77`), and `data` is the `Header` pointer. Making a `Waker` allocates
nothing.

```mermaid
stateDiagram-v2
    [*] --> Notified: spawn, refs = 3
    Notified --> Running: worker pops it, transition_to_running
    Running --> Idle: poll returned Pending, transition_to_idle
    Running --> Notified: woken while running, OkNotified, requeued
    Idle --> Notified: waker.wake() sets NOTIFIED, pushes to a queue
    Running --> Complete: poll returned Ready, output stored in Stage
    Idle --> Complete: abort() or runtime shutdown drops the future
    Complete --> [*]: last reference dropped, dealloc
```

### Experiment: memory and time per task

`spawn.rs` installs a counting global allocator, spawns N tasks that each do
`STARTED += 1; notify.notified().await`, waits until all have run once, then calls
`notify_waiters()` and awaits all `JoinHandle`s. The task body future is **80 bytes**
(`size_of_val`). Two runs each on the `current_thread` runtime, one run on `multi_thread` with 2
workers:

| Runtime | N | spawn | first poll of all | heap bytes/task (allocs/task) | RSS/task | wake + join |
|---|---|---|---|---|---|---|
| current_thread | 10,000 | 705 / 288 ns | 66 / 509 ns | 269 (1.00) | 588 / 570 B | 396 / 345 ns |
| current_thread | 100,000 | 714 / 575 ns | 154 / 202 ns | 266 (1.00) | 478 / 477 B | 727 / 594 ns |
| current_thread | 1,000,000 | 795 / 590 ns | 176 / 178 ns | 264 (1.00) | 465 / 465 B | 898 / 886 ns |
| multi_thread (2 workers) | 100,000 | 2,065 ns | (raced) | **256** (1.00) | 469 B | 1,390 ns |
| multi_thread (2 workers) | 1,000,000 | 2,637 ns | (raced) | 256 (1.00) | 457 B | 1,224 ns |

What the numbers say:

- **One allocation per task, 256 bytes.** An 80-byte future + header + core + trailer, rounded up
  to the 128-byte alignment, is two 128-byte units. The extra 8–13 B on current_thread is the
  growth of its `VecDeque` run queue. multi_thread spawns from `block_on` go to the intrusive inject
  queue, which needs nothing extra. RSS per task is about **465 B**: glibc's overhead for 128-byte
  aligned blocks, plus the run queue, plus the 8-byte `JoinHandle` in my `Vec` (inferred split,
  I didn't measure the malloc overhead alone).
- **Spawn takes 0.3–0.8 µs** on one thread. With `multi_thread`, spawning from outside a
  worker takes 2–2.6 µs: every task goes through the mutex-protected inject queue and may unpark a
  worker (and on this 1-CPU VM the worker threads compete with the spawner).
- On multi_thread "first poll" printed 0–116 ns because the workers had already polled
  most tasks while the spawn loop was still running, so it is not a real measurement.

Against the same experiment in the other notes:

| Runtime | Memory per parked unit | Spawn time at 100k |
|---|---|---|
| Tokio task (this note) | 256 B heap, ~465 B RSS | 0.6–0.7 µs (current_thread), 2.1 µs (multi_thread) |
| Go goroutine ([09-go-runtime.md](09-go-runtime.md)) | ~2,759 B (`Sys`), 2 KiB stack + ~640 B | 5.6–6.5 µs |
| BEAM process ([30-beam.md](30-beam.md)) | 2,666 B (858 B hibernated) | 1.5 µs |

```mermaid
xychart-beta
    title "Bytes per idle task at 100k (Tokio, BEAM, Go)"
    x-axis ["Tokio heap", "Tokio RSS", "BEAM hibernated", "BEAM process", "Go goroutine"]
    y-axis "bytes per unit" 0 --> 3000
    bar [256, 477, 858, 2666, 2759]
```

A Tokio task is **5–6× smaller** than a goroutine or a BEAM process. It has no stack. Its "stack"
is the future, and its size is known at compile time. The price is that Rust needs `Pin`, futures
can't be preempted, and "colored" functions: you can only `.await` inside `async`.

## 3. The multi-thread scheduler: local queues, the LIFO slot, the inject queue, stealing

**The idea.** The default runtime (`#[tokio::main]`) starts one worker thread per CPU. Each
worker owns a **`Core`**: a fixed-size local run queue, a one-task **LIFO slot**, and some
counters. There is one shared **inject queue** for tasks that come from outside a worker. The
design is close to Go's GMP: a worker's `Core` plays the role of a P with its `runq` and
`runnext` ([09-go-runtime.md](09-go-runtime.md), section 1).

Evidence:

- **Local queue: 256 slots.** `const LOCAL_QUEUE_CAPACITY: usize = 256;`
  (`scheduler/multi_thread/queue.rs:63`). It is a ring buffer with one producer (the owner) and
  many consumers (stealers). The `head` is a `u64` holding **two** `u32` indices: the real
  head and the start of an in-progress steal ("When both `UnsignedShort` values are the same,
  there is no active stealer", `queue.rs:36`-`:50`). The indices are wider than 8 bits "to
  provide ABA mitigation".
- **Overflow moves half to the inject queue.** When the local queue is full,
  `push_overflow` takes `NUM_TASKS_TAKEN = LOCAL_QUEUE_CAPACITY / 2` = 128 tasks (`queue.rs:265`)
  plus the new one and pushes them as one linked batch to the inject queue. The comment explains
  why it is the **second** half (`:301`): tasks taken from the inject queue always go into the
  first half, so a task can't bounce between the two queues.
- **The LIFO slot.** `schedule_local` (`worker.rs:1379`): when a task running on a worker wakes
  another task (for example sends it a message), the woken task goes into `lifo_slot`, and the
  task that was there moves to the back of the local queue (`:1392`-`:1400`). After the current
  task's poll returns, `run_task` runs the LIFO task **at once**, in the same coop budget
  (`:694`-`:787`). This is the "message passing" fast path: the receiver runs while the message
  is still in the CPU cache. It is capped: `const MAX_LIFO_POLLS_PER_TICK: usize = 3;`
  (`worker.rs:270`, "Value picked out of thin-air"), because two tasks pinging each other would
  otherwise starve everything else. The LIFO slot **cannot be stolen** ("Except for the task in
  the lifo_slot, all tasks can be stolen", `worker.rs:480`).
- **Which queue next.** `next_task` (`worker.rs:1084`): every `global_queue_interval` ticks it
  checks the inject queue first, so remote tasks aren't starved. Otherwise it takes the LIFO slot,
  then the local queue. If both are empty, it moves a batch from the inject queue: `inject.len() /
  num_workers + 1` tasks, at most half the local capacity (`:1104`-`:1140`).
  The interval is **self-tuning**: an EWMA of task poll time aims for one global check per
  200 µs (`TARGET_GLOBAL_QUEUE_INTERVAL`, `stats.rs:34`), clamped to 2..127 tasks (`:67`).
  The old fixed default was 61 (`stats.rs:40`, "This is the previous default"). current_thread
  still uses a fixed 31 (`current_thread/mod.rs:136`).
- **Stealing.** `steal_work` (`worker.rs:1161`) starts at a random worker and calls
  `steal_into` on each, which takes **half** of the victim's queue (`let n = n - n / 2;`,
  `queue.rs:488`). If nothing is found, it tries the inject queue.
- **Searching workers.** Only half the workers may hunt for work at once:
  `if 2 * state.num_searching() >= self.num_workers { return false; }` (`idle.rs:110`). "Limiting
  searchers is only an optimization to prevent too much contention." A searching worker that finds
  a task leaves the searching state, and if it was the last searcher it wakes another parked worker
  (`transition_from_searching`, `worker.rs:1199`). Work spreads out one wakeup at a time and
  never wakes the whole herd. Go does the same with its "spinning M" count (inferred from
  the shape of the code, I did not compare the two line by line).
- **Parking and the drivers.** A worker with nothing to do parks. Only **one** of them gets the
  I/O + time driver: `driver: TryLock<Driver>` (`multi_thread/park.rs:53`), and
  `if let Some(mut driver) = self.shared.driver.try_lock()` (`:143`). That one sleeps in
  `epoll_wait`. The others sleep on a condvar. Every `event_interval` = 61 ticks
  (`builder.rs:295`, `Builder::new(Kind::MultiThread, 61)`) a busy worker does maintenance and
  polls the driver without blocking, so I/O events are noticed even when no one is idle.

```mermaid
flowchart TD
    start["Worker loop: Context::run<br/>worker.rs:571"] --> tick["tick += 1, maintenance every 61 ticks<br/>poll I/O and timers without blocking"]
    tick --> g{"tick % global_queue_interval == 0?<br/>(tuned to about 200 us)"}
    g -- "yes" --> inj1["take one task from the inject queue,<br/>else from the LIFO slot or local queue"]
    g -- "no" --> lifo["LIFO slot, then local queue of 256"]
    lifo -- "empty" --> inj2["take a batch from the inject queue<br/>len / workers + 1, at most 128"]
    inj1 --> run["run_task: poll inside coop budget of 128<br/>then up to 3 LIFO-slot tasks"]
    lifo -- "found" --> run
    inj2 -- "found" --> run
    inj2 -- "empty" --> steal{"fewer than half the<br/>workers searching?"}
    steal -- "yes" --> st["steal half of a random worker's queue,<br/>then the inject queue"]
    steal -- "no" --> park["park: one worker gets the driver and blocks in epoll_wait,<br/>the others wait on a condvar"]
    st -- "found" --> run
    st -- "nothing" --> park
    run --> tick
    park --> tick
```

**current_thread** is the simple version: one `VecDeque` (`current_thread/mod.rs:66`) and no
stealing. `block_on` polls the main future, then runs up to `event_interval` tasks, then polls
the driver (`:845`). Both schedulers poll futures the same way, inside `coop::budget`.

### Experiment: a task that blocks the thread

`block.rs`: a "ticker" task loops on `sleep(1ms)` for 800 ms and records how long each sleep
really took. A second task sleeps 200 ms and then calls `std::thread::sleep(300ms)`, a
blocking call inside async code. Variants: on `current_thread`, on `multi_thread` with 2
workers, and the same two with the blocking call moved into `spawn_blocking`.

| Runtime, variant | Runs | ticks done in 800 ms | worst sleep(1ms) |
|---|---|---|---|
| current_thread, `thread::sleep` inside the task | 5 | 192–210 | **300.5–301.9 ms** in all 5 |
| current_thread, `spawn_blocking(thread::sleep)` | 2 | 304, 327 | 32.5 ms, 5.7 ms |
| multi_thread 2 workers, `thread::sleep` inside the task | 10 | 193–334 | **~301.7 ms in 5 of 10**, 5–10 ms in the others |
| multi_thread 2 workers, `spawn_blocking` | 2 | 334, 327 | 3.6 ms, 5.5 ms |

- On current_thread the outcome is certain: the one thread is asleep, so nothing else runs,
  and timers don't fire either. 300 ms of nothing, about 120 lost ticks.
- On multi_thread it is **a coin toss**. The other worker can save the ticker, but only if the
  ticker is not stuck on the blocked worker. In half the runs it was stuck. Both timers fired in the
  same driver turn at t≈200 ms and woke both tasks onto the worker that ran the driver. That
  worker then started the blocker and parked the ticker in its non-stealable LIFO slot or its queue
  with no one searching (my inference from the code above. I didn't instrument which case it was).
  Go would have preempted the blocker; here the "preemption" is the other worker stealing, and
  that only works for tasks still in a stealable queue.
- `spawn_blocking` fixes both: the async task awaits a `JoinHandle` and returns `Pending`, and
  the 300 ms sleep happens on a separate pool thread.

## 4. The I/O driver: mio, edge-triggered epoll, `ScheduledIo`

**The idea.** A `TcpStream` is a non-blocking socket registered **once** with epoll, in
edge-triggered mode, for both read and write. Each registration has a `ScheduledIo` record that
remembers "readable / writable seen since last cleared" and holds the wakers of the tasks waiting
on it. A read first checks the cached readiness. If it is set, it calls `read()`. If that gives
`WouldBlock`, it clears the readiness and returns `Pending`. The driver's job is to call
`epoll_wait`, set readiness bits and fire wakers. This is the same split as nginx: one
edge-triggered epoll set, and handlers that must read until `EAGAIN` ([18](18-proxies-nginx-envoy-quic.md),
section 1). The difference is that nginx's handler is a callback, while Tokio's is a woken task
that retries its read.

Evidence:

- mio's epoll selector: `let mut kind = EPOLLET;` then `EPOLLIN | EPOLLRDHUP` for readable and
  `EPOLLOUT` for writable (`mio/src/sys/unix/selector/epoll.rs:130`). `epoll_wait` gets the
  timeout in ms, **rounded up** ("`Duration::as_millis` truncates, so round up", `:48`).
- Tokio's driver: `events: mio::Events::with_capacity(nevents)` with `nevents: 1024`
  (`runtime/io/driver.rs:130`, `builder.rs:311`). `turn()` (`driver.rs:185`) calls
  `self.poll.poll(events, max_wait)`. For each event, `Token(0)` is the cross-thread wakeup
  (`TOKEN_WAKEUP`, `:108`, an eventfd), `Token(1)` is signals, and anything else is a
  `ScheduledIo` **pointer used as the token**: `dispatch_event` does
  `EXPOSE_IO.from_exposed_addr(token.0)`, then `io.set_readiness(Tick::Set, |curr| curr | ready);
  io.wake(ready);` (`driver.rs:353`-`:361`). No hash-map lookup from fd to task.
- `ScheduledIo` (`runtime/io/scheduled_io.rs:101`) is `readiness: AtomicUsize` plus
  `waiters: Mutex<Waiters>` (one `reader` waker, one `writer` waker, plus a list for other
  interests). The atomic packs **16 bits of readiness, a 15-bit tick and 1 shutdown bit**
  (`:168`-`:172`). The tick counts driver events. `clear_readiness` only clears if the tick is
  still the one the reader saw, so a "not ready" can't erase a newer "ready" that arrived during
  the read (`set_readiness`, `:218`, compares ticks).
- The read path: `poll_ready` → `coop::poll_proceed` (budget, section 6) →
  `shared.poll_readiness`. In `poll_io`, `WouldBlock` → `self.clear_readiness(ev)`
  (`runtime/io/registration.rs:155`-`:192`).
- A trick to save a syscall: "When mio is using the epoll or kqueue selector, reading a partially
  full buffer is sufficient to show that the socket buffer has been drained"
  (`io/poll_evented.rs:182`). If `read` returned fewer bytes than asked, Tokio clears readiness
  without a second `read` that would return `EAGAIN`.

```mermaid
sequenceDiagram
    participant T as Task (echo loop)
    participant S as ScheduledIo for fd 7
    participant D as I/O driver (parked worker)
    participant K as Kernel epoll
    T->>S: poll_read: readiness has READABLE?
    S-->>T: no, store reader Waker, Pending
    D->>K: epoll_wait(timeout = next timer or -1)
    K-->>D: fd 7 EPOLLIN, data = ScheduledIo address
    D->>S: set_readiness(tick+1, READABLE), wake reader
    S->>T: waker.wake() puts the task in a run queue
    T->>K: recvfrom(7) returns 5 bytes, fewer than 4096
    Note over T,S: short read means drained<br/>clear READABLE, skip the EAGAIN read
    T->>K: sendto(7) returns 5
```

### Experiment: strace of an echo server

`echo.rs` is a Tokio echo server on 127.0.0.1:18333 that spawns one task per connection. First a
Python client made 10 connections, each sending `hello` twice. `strace -f -tt` on the
current_thread server (trimmed, one connection):

```
epoll_create1(EPOLL_CLOEXEC) = 3
eventfd2(0, EFD_CLOEXEC|EFD_NONBLOCK) = 4                                   # the cross-thread waker
epoll_ctl(3, EPOLL_CTL_ADD, 4, {events=EPOLLIN|EPOLLRDHUP|EPOLLET, data={u64=0}}) = 0   # Token(0)
epoll_ctl(5, EPOLL_CTL_ADD, 6, {events=EPOLLIN|EPOLLOUT|EPOLLRDHUP|EPOLLET, data={u64=94101319250560}}) = 0  # listener
epoll_wait(3, [{events=EPOLLIN, data={u64=94101319250560}}], 1024, -1) = 1  # -1: no timers pending
accept4(6, {... sin_port=htons(51314) ...}, SOCK_CLOEXEC|SOCK_NONBLOCK) = 7
epoll_ctl(5, EPOLL_CTL_ADD, 7, {events=EPOLLIN|EPOLLOUT|EPOLLRDHUP|EPOLLET, data={u64=94101319251072}}) = 0
accept4(6, ...) = -1 EAGAIN                                                 # accept loop drains until EAGAIN
recvfrom(7, ..., 4096, 0, NULL, NULL) = -1 EAGAIN                           # new task: optimistic first read
epoll_wait(3, [{events=EPOLLOUT, data={u64=94101319251072}}], 1024, -1) = 1
epoll_wait(3, [{events=EPOLLIN|EPOLLOUT, data={u64=94101319251072}}], 1024, -1) = 1
recvfrom(7, "hello", 4096, 0, NULL, NULL) = 5
sendto(7, "hello", 5, MSG_NOSIGNAL, NULL, 0) = 5
epoll_wait(3, [{events=EPOLLIN|EPOLLOUT, ...}], 1024, -1) = 1               # no recvfrom -> EAGAIN in between
recvfrom(7, "hello", 4096, 0, NULL, NULL) = 5
sendto(7, "hello", 5, MSG_NOSIGNAL, NULL, 0) = 5
epoll_wait(3, [{events=EPOLLIN|EPOLLOUT|EPOLLRDHUP, ...}], 1024, -1) = 1
recvfrom(7, "", 4096, 0, NULL, NULL) = 0                                     # EOF
epoll_ctl(5, EPOLL_CTL_DEL, 7, NULL) = 0
close(7) = 0
```

What to see: one `EPOLL_CTL_ADD` per socket for **both** directions, never an `EPOLL_CTL_MOD` (so
no syscall to switch between reading and writing); the epoll `data` is a heap address (the
`ScheduledIo`); `epoll_wait` gets `1024` slots and timeout `-1`. `epoll_ctl` uses fd 5 and
`epoll_wait` fd 3. fd 5 is most likely a `dup` of the epoll fd made for mio's `Registry`
(inferred, I didn't trace the `dup` call). After the first read, the short-read trick means
there is **no `recvfrom` that returns EAGAIN** before the next `epoll_wait`.

Then `strace -f -c` while a Rust client did 10 connections × 1,000 round trips of 64 bytes:

| syscall | current_thread | multi_thread, 2 workers |
|---|---|---|
| `sendto` | 10,000 | 10,000 |
| `recvfrom` | 10,011 (1 error) | 10,011 (1 error) |
| `epoll_wait` | 1,284 | 1,454 |
| `epoll_ctl` | 23 | 23 |
| `accept4` | 19 (9 EAGAIN) | 19 (9 EAGAIN) |
| `futex` | 1 | **1,793** (179 errors), 50% of syscall time |

`recvfrom` count = data reads + 10 EOFs + 1 EAGAIN: almost **one read per message**, not two.
`epoll_wait` ran 1,284 times for 20,000 events: with 10 connections active, one `epoll_wait`
usually returns several ready sockets (up to 1024). `epoll_ctl` = 10 adds + 10 deletes + the
listener + the eventfd + 1. multi_thread adds about 1,800 `futex` calls. Those are workers
parking on and waking from condvars as tasks are handed between them, which a single-thread
runtime avoids. On 1 CPU this was pure overhead (the wall times were 243 vs 227 ms, within noise).

## 5. The timer wheel: 6 levels × 64 slots, 1 ms ticks

**The idea.** Thousands of timeouts are created and almost all cancelled (a request finishes
before its timeout). A sorted structure (heap, red-black tree) costs O(log n) per insert and
delete. A **hierarchical timing wheel** costs O(1): a timer goes into a slot chosen by its
deadline's bits, cancelling unlinks it from a doubly-linked list, and the clock only looks at
slots as time reaches them.

`runtime/time/wheel/mod.rs:22`-`:50`:

```rust
pub(crate) struct Wheel {
    /// The number of milliseconds elapsed since the wheel started.
    elapsed: u64,
    /// * 1 ms slots / 64 ms range
    /// * 64 ms slots / ~ 4 sec range
    /// * ~ 4 sec slots / ~ 4 min range
    /// * ~ 4 min slots / ~ 4 hr range
    /// * ~ 4 hr slots / ~ 12 day range
    /// * ~ 12 day slots / ~ 2 yr range
    levels: Box<[Level; NUM_LEVELS]>,
    pending: LinkedList<TimerShared>,
}
const NUM_LEVELS: usize = 6;
const BITS_PER_LEVEL: usize = 6;
const MAX_DURATION: u64 = 1 << (BITS_PER_LEVEL * NUM_LEVELS);
```

| Level | Slot width | Range of the level |
|---|---|---|
| 0 | 1 ms | 64 ms |
| 1 | 64 ms | 4.1 s |
| 2 | 4.1 s | 4.4 min |
| 3 | 4.4 min | 4.7 h |
| 4 | 4.7 h | 12.4 days |
| 5 | 12.4 days | 2.2 years (2^36 ms) |

- **Choosing the level** is two instructions on the deadline's bits (`wheel/mod.rs:286`):
  `let masked = elapsed ^ when | SLOT_MASK;` then `masked.ilog2() as usize / BITS_PER_LEVEL`.
  The highest bit where "now" and "deadline" differ picks the level. Example: at elapsed 0, a
  deadline of 100 ms gives `100 | 63 = 127`, `ilog2 = 6`, level 1. The slot within a level is
  `(when >> (level * 6)) % 64` (`level.rs:185`).
- **Finding the next timer** uses a 64-bit `occupied` bitmap per level (`level.rs:17`): rotate it
  to "now" and count trailing zeros (`next_occupied_slot`, `:109`-`:125`).
- **Cascading.** When a slot of level ≥ 1 comes due, `process_expiration` (`wheel/mod.rs:219`)
  takes all its entries and either fires them (if their exact deadline has passed) or re-inserts
  them at a lower level: "for each in that population either queue it for notification (in the
  case of the last level) or tier it down to the next level". A timer moves down at most 5 times.
- **Rounding.** `deadline_to_tick` rounds **up** to whole ms: `self.instant_to_tick(t +
  Duration::from_nanos(999_999))` ("Round up to the end of a ms", `time/source.rs:17`). Parking
  then computes the time to the next expiration in whole ms (`time/mod.rs:213`-`:250`, "we
  effectively round up to 1ms here"), and mio rounds the `epoll_wait` timeout up again. A sleep
  can fire late, never early. The time driver's deadline becomes the `epoll_wait`
  timeout, the same pattern as nginx's "nearest timer" ([18](18-proxies-nginx-envoy-quic.md)).
- The tree also has `runtime/time_alt/`, an alternative per-worker timer wheel behind
  `tokio_unstable` (`TimerFlavor::Alternative` in `worker.rs`). I did not read or test it.

```mermaid
flowchart TD
    s["sleep(d): deadline = now + d,<br/>rounded up to the next whole ms"] --> lv["level = ilog2((elapsed XOR when) OR 63) / 6<br/>slot = (when >> 6*level) % 64"]
    lv --> ins["link into levels[level].slot[slot],<br/>set bit in the occupied bitmap"]
    ins --> park["driver parks: epoll_wait timeout =<br/>next occupied slot's deadline, in whole ms"]
    park --> due{"slot due"}
    due -- "level 0 or exact deadline passed" --> fire["move to pending list,<br/>wake the task"]
    due -- "higher level, not yet" --> down["re-insert one or more levels lower"]
    down --> park
    drop["Sleep dropped before firing"] -. "unlink: O(1)" .-> ins
```

### Experiment: how accurate are sleeps?

`timers.rs` on current_thread. First 100 sequential sleeps of each length:

| requested | min | p50 | p90 | p99 / max |
|---|---|---|---|---|
| 100 µs | 1,070 µs | **1,329 µs** | 1,337 µs | 2,574 µs |
| 1 ms | 2,037 µs | **2,463 µs** | 2,578 µs | 2,585 µs |
| 1.5 ms | 2,043 µs | 3,204 µs | 3,817 µs | 6,194 µs |
| 10 ms | 10,579 µs | 11,478 µs | 11,846 µs | 15,382 µs |

```mermaid
xychart-beta
    title "sleep: requested (line) vs median actual (bars), ms"
    x-axis ["sleep 0.1 ms", "sleep 1 ms", "sleep 1.5 ms", "sleep 10 ms"]
    y-axis "milliseconds" 0 --> 12
    bar [1.33, 2.46, 3.20, 11.48]
    line [0.1, 1, 1.5, 10]
```

A `sleep(1ms)` takes about **2.5 ms**, and nothing is shorter than ~1 ms. That fits the double
round-up: the deadline goes to the end of the next ms tick, then the park time is rounded to whole
ms again (my reading of the code above. I did not trace a single timer through it). The ~0.3–0.5 ms
on top is the kernel's timer slack and the wakeup on this shared VM (inferred). For sub-ms
waits Tokio is the wrong tool. The [09](09-go-runtime.md) note measured Go's `time.Sleep(1ms)`
under a spinning goroutine. That is a different test, so I don't compare the two numbers.

Then **10,000 concurrent sleeps**, with deadlines spread at µs granularity over 1–200 ms:
lateness min 38 µs, **p50 1,172 µs**, p90 1,847 µs, p99 4,100 µs, max 6,727 µs, and all
10,000 wakes happened in only **152 distinct milliseconds**. That is the wheel batching: every
timer in the same 1 ms slot fires in one driver turn.

## 6. Cooperative budgeting, blocking, and `spawn_blocking`

**The idea.** Tokio cannot preempt a task. A task gives up the thread only when its `poll` returns.
That is fine for code that waits, but a loop over a source that is **always ready** never
returns `Pending`: a channel with a backlog, a socket with a full buffer. So Tokio gives
each task poll a **budget of 128 operations**. Every Tokio resource charges one unit before doing
work. When the budget is gone, the resource returns `Pending` even though it is ready, and
schedules an immediate wakeup, so the task goes to the back of the queue.

`task/coop/mod.rs:115`:

```rust
    /// The value itself is chosen somewhat arbitrarily. It needs to be high
    /// enough to amortize wakeup and scheduling costs, but low enough that we
    /// do not starve other tasks for too long. ...
    const fn initial() -> Budget {
        Budget(Some(128))
    }
```

- `coop::budget(|| task.run())` wraps every poll (`worker.rs:694`, `current_thread/mod.rs:392`).
- `poll_proceed` (`coop/mod.rs:343`) decrements, or calls `register_waker(cx)` and returns
  `Pending`. In a runtime, `register_waker` is `context::defer(cx.waker())` (`:397`): the wake
  is deferred until the scheduler is about to park, so the task really goes behind the others.
  `yield_now` uses the same `defer` (`task/yield_now.rs:55`).
- Charged by: `mpsc` recv/send (`sync/mpsc/chan.rs:311`, `:371`), every socket readiness check
  (`runtime/io/registration.rs:162`, `:233`), `Sleep` (`time/sleep.rs:402`), and more.
  `RestoreOnPending` refunds the unit if the operation then returns `Pending` anyway, and
  `made_progress()` keeps it spent.
- The LIFO slot shares the parent's budget: a LIFO task runs only `if
  coop::has_budget_remaining()`, else it goes to the queue (`worker.rs:734`).
- Opt out with `task::unconstrained(fut)`.

This is the same idea as the BEAM's **4,000 reductions** ([30-beam.md](30-beam.md), section 4),
with one big difference: the BEAM counts **every function call** in the VM, so all code is
preemptible. Tokio counts only calls into **Tokio resources**. A loop of pure computation, or a
blocking syscall, charges nothing. Go's answer to the same problem is a 10 ms time slice
enforced by a signal ([09](09-go-runtime.md)).

### Experiment: a tight loop over an always-ready channel

`coop.rs` (current_thread): fill an unbounded `mpsc` with 1,000,000 messages, then spawn a
receiver task `while let Some(_) = rx.recv().await { count += 1 }` and an "other" task that loops
`record(count); yield_now().await`. The receiver is wrapped in a `poll_fn` that counts its polls.

```
receiver polled 7813 times;
unconstrained=false: 1000000 recvs in 80.551592ms (80.6 ns/recv); other task ran 7813 times;
   recvs between its runs (value: count, largest 4) [(256, 3905), (192, 1), (0, 3906)]
receiver polled 1 times;
unconstrained=true:  1000000 recvs in 66.528098ms (66.5 ns/recv); other task ran 1 times
```

- The receiver was polled **7,813 = ⌈1,000,000 / 128⌉** times: exactly **128 receives per
  poll**, then a forced `Pending` although 999,000 messages were waiting.
- The other task also ran 7,813 times. It saw the counter grow by 256 and then by 0, in turns (not
  128 each time). That is the order in which the deferred wakers ran, where the receiver
  sometimes got two polls in a row. The total still averages 128 (inferred from the
  counts; I did not trace the defer list).
- With `unconstrained`, the receiver was polled **once** and drained all 1M messages, and the
  other task ran only after it had finished: total starvation for 66 ms.
- The cost of the budget: in three paired runs, 40.9 vs 34.1, 35.4 vs 29.9 and 80.6 vs 66.5
  ns/recv (constrained vs unconstrained, the last pair with the poll counter). That is roughly
  15–20% on this micro-benchmark, mostly from 7,812 extra trips through the scheduler.

**Why blocking is bad**, in one line from section 3's experiment: a 300 ms
`std::thread::sleep` in a task made a 1 ms timer take **300.5–301.9 ms** on current_thread
(5 of 5 runs) and on multi_thread in 5 of 10 runs. The budget can't help, because the task never
returns to Tokio. A tight CPU loop, `std::sync::Mutex` contention, a synchronous DNS lookup or
file read do the same.

**`spawn_blocking`.** The answer is to move blocking work to another pool of threads:

- `spawn_blocking(f)` (`task/blocking.rs:222` → `runtime/blocking/pool.rs:359`) wraps `f` in a
  task whose `poll` runs the closure to completion, and pushes it on a queue served by plain OS
  threads. The async side gets a normal `JoinHandle` and awaits it.
- The pool grows on demand: if no thread is idle and fewer than `thread_cap` exist, it spawns one
  (`pool.rs:462`-`:505`). The cap is `max_blocking_threads: 512` (`builder.rs:324`). Idle threads
  exit after `KEEP_ALIVE = 10 s` (`pool.rs:231`). The queue is one `Mutex<VecDeque>` + `Condvar`
  (`LockedImpl`, `pool.rs:113`), with an optional sharded variant (`blocking/sharded.rs`).
- `tokio::fs` is built on `spawn_blocking`, because Linux file reads can't be made non-blocking
  with epoll (from the tokio docs, not checked here).
- `block_in_place` (multi_thread only) is the other tool: the current worker hands its `Core`
  (queues included) to a new thread and becomes a blocking thread itself. Before giving the core
  away it moves the LIFO-slot task to the queue so it can be stolen (`worker.rs:476`-`:485`).

## 7. Cancellation is `drop`

**The idea.** A future does nothing unless polled. So to cancel an operation you **stop
polling and drop it**. Dropping the state machine runs the destructors of the locals stored in
its current variant: the `Sleep` unlinks its timer entry, a socket read's waker is removed, a
`MutexGuard` is released. There is no cancellation token to check and no exception to throw.
Every `.await` is a possible exit point.

- `timeout(d, fut)` and `select!` poll several futures and drop the losers.
- `JoinHandle::abort()` (`runtime/task/join.rs:227`) sets `CANCELLED` and `NOTIFIED`
  (`transition_to_notified_and_cancel`, `state.rs:303`) and schedules the task. On its next
  "poll" the harness sees the bit and calls `cancel_task`, which runs
  `core.drop_future_or_output()` inside `catch_unwind` (`harness.rs:502`-`:505`) and stores a
  `JoinError::Cancelled` as the output.
- Dropping a **`JoinHandle` does not cancel**: "A `JoinHandle` *detaches* the associated task
  when it is dropped" (`join.rs:18`). It only clears `JOIN_INTEREST`.

### Experiment: watching the destructors

`cancel.rs`, a `Guard` that prints when it is dropped, held across an `.await` in each case:

```
1) timeout(10ms) around a 1s sleep:
  drop future-local after 11.608789ms
  result is_err=true
2) select!: the losing branch is dropped:
  drop slow branch after 6.644936ms
  fast branch won
3) dropping a JoinHandle detaches, abort() cancels:
  drop aborted task after 6.35426ms
  aborted join result: true
  detached task finished
  drop detached task after 20.981322ms
```

The 1-second sleeps never completed. Their locals were destroyed at the moment of cancellation
(11.6 ms for a 10 ms timeout, which includes the ~1–2 ms timer rounding from section 5). The
detached task ran to the end. The flip side is the well-known pitfall: code after an `.await`
may **never run**. A function that does `write_header().await; write_body().await` and is
cancelled between the two leaves half a message behind. That is why the Tokio docs mark each
method as "cancel safe" or not (the comment on `JoinHandle`, `join.rs:31`, is one example).

## Things that make Tokio special

- **No stack per task.** The compiler sizes each task's "stack" exactly: the largest set of locals
  alive at any `.await`. Measured: 1 byte for an empty `async fn`, 1,056 B with a 1 KiB buffer
  held across an await, 32 B if the buffer dies first. A spawned task is **one 256-byte
  allocation** (about 465 B RSS), 5–6× smaller than a goroutine or a BEAM process.
- **Wakers instead of a scheduler that polls.** `Waker` is a pointer plus a vtable, and in Tokio
  the pointer is the task header. Clone is a ref-count increment. The `NOTIFIED` bit makes
  waking idempotent, so a task is queued once however many times it is woken.
- **All task state in one atomic word**: 6 flag bits + a ref count, changed by CAS. The cell is
  aligned to 128 bytes against false sharing.
- **A Go-like work-stealing scheduler** with 256-slot local queues, steal-half, at most half the
  workers searching, and a 3-use LIFO slot for message-passing locality. The global queue check
  interval tunes itself to about one check per 200 µs.
- **One epoll registration per socket**, edge-triggered for both directions, with the
  `ScheduledIo` address as the epoll token and a tick that protects readiness from races.
  Measured: about 1 `recvfrom` per message and 1 `epoll_wait` per ~15 events.
- **A 6×64 timer wheel** with 1 ms ticks: O(1) insert and cancel, bit tricks for level and
  next slot. Sleeps are always rounded up: `sleep(1ms)` took ~2.5 ms.
- **Cooperation, not preemption.** 128 budget units per poll, charged only by Tokio
  resources. Measured: exactly 128 receives per poll on a ready channel. A blocking call
  still freezes its worker, which is why `spawn_blocking` (up to 512 threads) exists.
- **Cancellation by drop**, which is free and immediate but makes every `.await` a place where
  the function may stop for good.

## Where to start reading

1. `library/core/src/future/future.rs` (`Future`, 135 lines) and `task/wake.rs` (`RawWaker` `:22`,
   `RawWakerVTable` `:109`, `Context` `:218`, `Waker` `:407`). Then the long comment at the top of
   `pin.rs`.
2. `tokio/src/runtime/task/mod.rs` (the big comment on task handles and ref counts),
   `core.rs` (`Cell` `:125`, `Header` `:167`, `Stage` `:223`), `state.rs` (bits `:17`-`:61`,
   `transition_to_notified_by_val` `:215`), `waker.rs` (`:70`-`:116`), `harness.rs`
   (`poll_inner` `:193`, `cancel_task` `:502`).
3. `runtime/scheduler/multi_thread/worker.rs`: `Context::run` `:571`, `run_task` `:648`,
   `next_task` `:1084`, `steal_work` `:1161`, `schedule_local` `:1379`. Then `queue.rs`
   (`push_overflow` `:253`, `steal_into2` `:472`) and `idle.rs` (`:108`).
4. `runtime/io/driver.rs` (`turn` `:185`, `dispatch_event` `:353`), `scheduled_io.rs`,
   `registration.rs` (`poll_ready` `:155`), and mio's `src/sys/unix/selector/epoll.rs`.
5. `runtime/time/wheel/mod.rs` (`level_for` `:286`, `process_expiration` `:219`) and
   `wheel/level.rs` (`next_occupied_slot` `:109`).
6. `task/coop/mod.rs` (`Budget::initial` `:115`, `poll_proceed` `:343`) and
   `runtime/blocking/pool.rs` (`spawn_task` `:462`).
7. Try it:
   ```bash
   # see the state machine
   echo 'pub async fn f(a: u64) -> u64 { let b = [a; 4]; std::future::ready(()).await; b[3] }' > sm.rs
   rustc --edition 2021 --crate-type lib -O --emit=mir sm.rs -o sm.mir && grep -A12 'coroutine layout' sm.mir
   # sizes: println!("{}", std::mem::size_of_val(&my_async_fn()));
   # syscalls of any tokio server
   strace -f -c ./server            # look at epoll_wait vs recvfrom vs futex
   strace -f -e trace=epoll_ctl,epoll_wait ./server
   # watch tasks live: tokio-console (needs RUSTFLAGS="--cfg tokio_unstable")
   ```

---

[← 32. LuaJIT](32-luajit.md) · [Index](README.md) · [34. The CPU →](34-cpu.md)

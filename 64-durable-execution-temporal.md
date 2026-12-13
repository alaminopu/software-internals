# Durable execution: how Temporal makes ordinary code survive crashes

Sources read: `temporalio/temporal` at `d167000` (2026-11-04, "Add relative timestamp query
support"), a blobless sparse clone. Files read: `docs/architecture/{README,history-service,
matching-service,speculative-workflow-task}.md`, `service/history/history_engine.go`,
`service/history/workflow/{mutable_state_impl.go, context.go, task_generator.go,
timer_sequence.go}`, `service/history/shard/{controller_impl.go, context_impl.go,
task_key_generator.go}`, `service/history/{transfer,timer}_queue_active_task_executor.go`,
`service/history/queues/queue_scheduled.go`, `service/history/api/respondworkflowtaskcompleted/`,
`service/matching/{pri_matcher.go, task_queue_partition_manager.go, matching_engine.go}`,
`common/persistence/sql/{execution.go, execution_util.go, shard.go}`,
`common/persistence/cassandra/{mutable_state_store.go, execution_store.go}`,
`schema/sqlite/v3/temporal/schema.sql`, `common/dynamicconfig/constants.go`, `common/util.go`,
and the persistence protos under `proto/internal/`. SDKs: `temporalio/sdk-go` at `2f27218`
(2026-11-03): `internal/internal_workflow.go` (the coroutine dispatcher),
`internal/internal_event_handlers.go`, `internal/internal_task_handlers.go` (replay matching).
`temporalio/sdk-python` at `1845f25` (2026-11-03): `temporalio/worker/_workflow_instance.py` and
`workflow_sandbox/`. Docs cited: Temporal docs (docs.temporal.io: "Events and Event History",
"Workflow Execution limits", "Self-hosted defaults"), Maxim Fateev's talks "Introduction to
Cadence" (Uber, 2019) and "Designing a Workflow Engine from First Principles" (Temporal blog,
2021), the DBOS architecture docs and the Restate architecture docs. Claims about Restate, DBOS
and AWS Step Functions come from their docs, not from their code.
Experiments: Temporal CLI **1.10.0** (it embeds **Server 1.32.2**, UI 2.56.1), run as
`temporal server start-dev --db-filename dev.db` (one process, SQLite, **1 history shard**,
130-180 MB RSS). Workers use the Python SDK **temporalio 1.35.0** (Python 3.11.6). I read the Go
SDK but did not run it. Note: the server source I read is a few weeks newer than the 1.32.2
binary I ran. The line numbers are from `main`, and the behaviour matched in every case I
checked. Machine: a test VM, 1 vCPU, 2 GB RAM, shared with other workloads. The load average went
from 2 to 7 while I worked, so latency numbers are medians of 3 runs, or pairs of runs taken
back to back, and I also report CPU time.

## What it is

Many business processes take several steps across several services: charge the card, reserve
stock, ship, email. Any process doing this can crash between two steps. A network call can time
out after the other side already did the work. A step may need to wait three days for a human.
The usual fix is a pile of machinery: a job queue, a `status` column, a cron job that looks for
stuck rows, retry counters, idempotency keys, and a state machine spread across five handlers.

**Durable execution** moves that machinery into a platform. You write the process as one
ordinary function:

```python
@workflow.defn
class ThreeStep:
    @workflow.run
    async def run(self, slow: float) -> list:
        a = await workflow.execute_activity(step, args=["charge", 0.2], **opts)
        await workflow.sleep(timedelta(seconds=2))
        b = await workflow.execute_activity(step, args=["reserve", slow], **opts)
        c = await workflow.execute_activity(step, args=["ship", 0.2], **opts)
        return [a, b, c]
```

If the process running the function dies at any line, another process picks it up and the
function carries on from that line. Local variables and the call stack come back. Each step
that already finished does not run again. The trick is **event sourcing plus deterministic
replay**:

- The function is split into the **workflow** (the orchestration code above, which must be
  deterministic) and **activities** (`step`: the code with side effects, which may fail and is
  retried).
- The server records an append-only **event history** for each run: "started", "activity
  scheduled", "activity completed with result X", "timer fired", "signal received"...
- To rebuild a crashed function, a worker **re-runs the workflow code from the top** against
  the history. Calls whose results are already in the history return those results at once,
  without running the activity again. When the code gets past the end of the history, it is
  live again.

Analogy: a cook following a recipe writes down each finished step in a logbook. If the cook
faints, a new cook reads the recipe from the top. For every step already in the logbook, the
new cook only nods and takes the result from the shelf. The recipe must not say "add a random
spice". If it did, the new cook would choose a different spice from the one in the logbook, and
the two would no longer agree.

Temporal is a fork (2019) of **Cadence**, which Maxim Fateev and Samar Abbas built at Uber.
According to the Temporal blog, Fateev had earlier led AWS Simple Workflow (SWF), and Abbas had
built Microsoft's Durable Task Framework, which became Azure Durable Functions. The server is Go.
Workers are user processes that use an SDK (Go, Java, TypeScript, Python, .NET, Ruby, PHP). The
TypeScript, Python, .NET and Ruby SDKs share a Rust core (`sdk-core`) that owns the replay
state machines. Go and Java implement replay themselves.

```mermaid
flowchart TD
    subgraph user["User side: your processes"]
        app["client app<br/>start, signal, query, update"]
        wk["worker process<br/>workflow code + activity code<br/>SDK: replay engine"]
    end
    subgraph server["Temporal server"]
        fe["frontend<br/>gRPC API, routing, rate limits"]
        hs["history service<br/>shards own workflow runs<br/>mutable state + event history"]
        qp["per-shard queues<br/>transfer, timer, visibility"]
        ms["matching service<br/>task queues, partitions<br/>long polls, sync match"]
    end
    db[("persistence<br/>Cassandra, PostgreSQL,<br/>MySQL or SQLite")]
    app --> fe
    wk -- "long poll for tasks" --> fe
    wk -- "task completed: commands or result" --> fe
    fe --> hs
    fe --> ms
    hs -- "one transaction: events, state, tasks" --> db
    hs --> qp
    qp -- "add workflow or activity task" --> ms
    qp -- "timer due: append TimerFired" --> hs
    ms -- "record task started" --> hs
    ms --- db
```

## 1. The event history: what the server writes down

Workers never tell the server "set variable x". They send **commands**: `ScheduleActivityTask`,
`StartTimer`, `CompleteWorkflowExecution`, `RecordMarker`... The server turns each command, and
each outside input (an activity result, a timer firing, a signal), into **history events**. The
history alone is enough to rebuild everything else (`docs/architecture/history-service.md`: "the
sequence of History Events alone ... is sufficient to recover all other relevant information").

A **workflow task** is one turn of the workflow code. The server puts a task on a queue. A
worker takes it, runs the workflow code until every coroutine is blocked, and answers with a
list of commands. Each workflow task leaves three events in the history: `WorkflowTaskScheduled`,
`WorkflowTaskStarted` and `WorkflowTaskCompleted`. An **activity task** is one attempt to run an
activity function.

**Experiment: three activities and a timer, with the worker killed in the middle.** I ran the
`ThreeStep` workflow above with `slow=8.0`, so the `reserve` activity runs for 8 s and
heartbeats every 0.5 s. Its options are `heartbeat_timeout=3s`, `start_to_close_timeout=60s` and
`RetryPolicy(initial_interval=1s, backoff=2, maximum_attempts=5)`. Two seconds into `reserve`,
my script ran `kill -9` on the worker. Six seconds later it started a new worker. Then I ran
`temporal workflow show --output json` and printed it with a 20-line script:

| # | t (s) | Event | What it means |
|---|---|---|---|
| 1 | 0.000 | `WorkflowExecutionStarted` | input `8.0`, task queue `notes-tq`, written by the CLI |
| 2 | 0.000 | `WorkflowTaskScheduled` | "someone must run the workflow code", in the same transaction as 1 |
| 3 | 0.017 | `WorkflowTaskStarted` | worker A (pid 1530192) took it |
| 4 | 0.045 | `WorkflowTaskCompleted` | worker A ran the code up to the first `await` |
| 5 | 0.046 | `ActivityTaskScheduled` | the command it sent: run `step("charge")` |
| 6 | 0.046 | `ActivityTaskStarted` | attempt 1 (time is the start, but the event is written at the end, see section 3) |
| 7 | 0.557 | `ActivityTaskCompleted` | result `"charge-done"` is now durable |
| 8-10 | 0.557-0.570 | WT scheduled / started / completed | the code resumes and reaches `workflow.sleep` |
| 11 | 0.570 | `TimerStarted` | `startToFireTimeout=2s`, timer id 1 |
| 12 | 2.572 | `TimerFired` | written by the server's timer queue, not by a worker |
| 13-15 | 2.572-2.588 | WT scheduled / started / completed | the code reaches the `reserve` call |
| 16 | 2.588 | `ActivityTaskScheduled` | `step("reserve", 8.0)` |
| — | ~4.7 | *(worker A killed)* | no event: attempt 1 just stops heartbeating |
| — | ~7.7 (inferred: last heartbeat + 3 s) | *(heartbeat timeout, retry)* | no event: retries are kept in mutable state only |
| 17 | 11.795 | `ActivityTaskStarted` | **attempt=2**, worker B (pid 1530357), `lastFailure="activity Heartbeat timeout"` |
| 18 | 19.827 | `ActivityTaskCompleted` | `"reserve-done"` |
| 19-21 | 19.83-19.86 | WT scheduled / started / completed | worker B **replays** events 1-18, then runs on |
| 22-24 | 19.86-20.37 | activity `ship` scheduled / started / completed | |
| 25-27 | 20.37-20.38 | WT scheduled / started / completed | the code returns |
| 28 | 20.379 | `WorkflowExecutionCompleted` | result `["charge-done","reserve-done","ship-done"]` |

`temporal workflow describe` reported `HistoryLength 28`, `HistorySize 3099` (protobuf bytes),
and `StateTransitionCount 28`. The JSON from `show` is 11,856 bytes. While no worker was running
(at +10.8 s), `describe` already showed the retry in the pending activity:
`Attempt 2, MaximumAttempts 5, LastFailure {"message":"activity Heartbeat timeout","source":"Server"}`.

What each process printed. `print` inside the workflow is allowed by the Python sandbox, and
`workflow.unsafe.is_replaying()` tells you whether the line is running from history or live:

| Worker | Lines it printed, in order |
|---|---|
| A (killed) | `WORKFLOW start replaying=False`, `ACTIVITY charge attempt=1`, `WORKFLOW after-a replaying=False`, `WORKFLOW after-timer replaying=False`, `ACTIVITY reserve attempt=1` |
| B (fresh) | `ACTIVITY reserve attempt=2`, `WORKFLOW start replaying=True`, `WORKFLOW after-a replaying=True`, `WORKFLOW after-timer replaying=True`, `WORKFLOW after-b replaying=False`, `ACTIVITY ship attempt=1`, `WORKFLOW end replaying=False` |

Totals: the workflow function body ran **twice** from the top (once live on A, once on B by
replay). `charge` ran **once**, `reserve` **twice** (as the retry policy says), and `ship` once.
Worker B never ran `charge` again. It read `"charge-done"` from event 7.

```mermaid
sequenceDiagram
    participant C as CLI
    participant H as History shard
    participant M as Matching
    participant W as Worker
    C->>H: StartWorkflowExecution
    Note over H: write events 1-2 and a transfer task in one transaction
    H->>M: AddWorkflowTask
    W->>M: PollWorkflowTaskQueue (long poll)
    M->>H: RecordWorkflowTaskStarted (event 3)
    M-->>W: task with history
    W->>W: run workflow code until blocked
    W->>H: RespondWorkflowTaskCompleted [ScheduleActivityTask]
    Note over H: events 4-5, activity task handed back eagerly
    W->>W: run activity charge
    W->>H: RespondActivityTaskCompleted (events 6-8)
    W->>H: RespondWorkflowTaskCompleted [StartTimer 2s]
    Note over H: event 11, timer task due at now+2s
    H->>H: timer queue fires, TimerFired (event 12), new workflow task
```

## 2. Replay: rebuilding a function from its history

### The worker side

On every workflow task, the SDK feeds history events into the workflow code and collects the
commands the code produces. The Go SDK does this with its own coroutine scheduler.
`internal_workflow.go:1283` `ExecuteUntilAllBlocked` runs each workflow "goroutine" in turn. Each
one is a real goroutine, but only one runs at a time. `coroutineState.call` (`:1158`) hands
control over on an `unblock` channel and waits until the coroutine reports `aboutToBlock` (on
`Future.Get`, `Sleep`, a channel receive...). If a coroutine does not yield within
`defaultDeadlockDetectionTimeout` (1 s, `internal_worker.go:73`), the task fails with
`[TMPRL1101] Potential deadlock detected`. So the order of execution is fixed by the dispatcher,
never by the Go runtime's scheduler.

The Python SDK does the same with asyncio. `_WorkflowInstanceImpl`
(`_workflow_instance.py:274`) **is** an `asyncio.AbstractEventLoop`. `_run_once` (`:2796`) runs
ready callbacks until none are left. `time()` (`:3133`) returns the time of the current workflow
task, not the wall clock. `call_later` (`:3104`) turns `asyncio.sleep` into a timer command. Each
activation (a batch of "jobs", such as *resolve activity 1* or *fire timer 1*) comes from the Rust
`sdk-core`, which owns the per-command state machines and compares commands against history.
The workflow code also runs inside a **sandbox**: each run re-imports the workflow module and
proxies restricted modules. My first try failed because the log helper called `os.getpid()`:
`RestrictedWorkflowAccessError: Cannot access os.getpid.__call__ from inside a workflow`.

The comparison itself, from the Go SDK (`internal_task_handlers.go:1646` `isCommandMatchEvent`):

```go
case enumspb.COMMAND_TYPE_SCHEDULE_ACTIVITY_TASK:
    if e.GetEventType() != enumspb.EVENT_TYPE_ACTIVITY_TASK_SCHEDULED { return false }
    ...
    if eventAttributes.GetActivityId() != commandAttributes.GetActivityId() ||
        lastPartOfName(eventAttributes.ActivityType.GetName()) != lastPartOfName(commandAttributes.ActivityType.GetName()) {
        return false
    }
    return true
```

Only the command *kind*, the sequence id and the activity *type name* are compared. The
**arguments are not compared**. `matchReplayWithHistory` (`:1585`) walks the two lists side by
side and returns `[TMPRL1100] nondeterministic workflow: missing replay command / extra replay
command / history event is X, replay command is Y`.

```mermaid
flowchart TD
    start["workflow task arrives<br/>with new events"] --> cached{"run still in<br/>worker cache?"}
    cached -- "yes (sticky queue)" --> apply["apply only the new events<br/>resolve futures, fire timers"]
    cached -- "no (restart, eviction)" --> fresh["new instance, run the function<br/>from the top with full history"]
    fresh --> replayloop["each await: is the result in history?<br/>yes: return it at once"]
    replayloop --> cmp{"commands match<br/>events in order?"}
    cmp -- "no" --> nde["TMPRL1100 nondeterminism<br/>workflow task fails and retries"]
    cmp -- "yes" --> apply
    apply --> run["run until every coroutine blocks"]
    run --> send["send new commands<br/>RespondWorkflowTaskCompleted"]
```

### Sticky queues: replay is the slow path

A worker keeps recently used workflow runs in memory (Python default `max_cached_workflows=1000`).
The server sends that run's next workflow task to a per-worker **sticky queue**. In the event
JSON, `WorkflowTaskScheduled` shows `"kind": "TASK_QUEUE_KIND_STICKY"` with a name such as
`1530192@e2b.local-5ab99...`. A cached run only needs the new events. A full replay happens
only after a crash, an eviction, or a restart.

**Experiment: how often does workflow code run?** `ThreeStep` (3 activities + 1 timer = 5
workflow tasks), with the worker cache on, and then with `max_cached_workflows=0`:

| Worker cache | Times the first line of `run()` executed | Workflow log lines | Lines with `replaying=True` | Activity executions |
|---|---|---|---|---|
| 1000 (default) | 1 | 5 | 0 | 3 |
| 0 | 5 | 15 (= 1+2+3+4+5) | 10 | 3 |

With no cache, each workflow task replays everything before it, so the cost grows with the
square of the history length. Section 7 measures this: 100 sequential activities took 4.4 s with
the cache and 35.7 s without it.

## 3. The determinism contract, and how to change running code

The contract: given the same history, workflow code must produce the same commands in the same
order. Anything that can differ between the first run and the replay is forbidden inside a
workflow: wall-clock time, random numbers, threads, I/O, iterating over a hash map whose order
can change, or reading a global that changed. The SDKs provide deterministic versions:
`workflow.now()` (Go `workflow.Now` returns `currentReplayTime`, which is the timestamp of the
workflow task event, `internal_event_handlers.go:913`), `workflow.random()` (seeded from history),
`workflow.uuid4()`, side effects, and local activities. Determinism is the same discipline that
TigerBeetle's simulator needs ([04-tigerbeetle-dst.md](04-tigerbeetle-dst.md)) and that
FoundationDB's `sim2` enforces ([24-foundationdb.md](24-foundationdb.md)). There it makes bugs
reproducible. Here it makes a process's memory reproducible.

**Experiment: real randomness inside a workflow.** `RandomBad` flips a coin with `os.urandom`,
deliberately escaping the sandbox. On heads it schedules an activity. On tails it sleeps 1 s.
I ran it with `max_cached_workflows=0`, so every task replays:

| Run | `WorkflowTaskFailed` in history | Final status |
|---|---|---|
| rb-1 | 2 | Completed |
| rb-2 | 1 | Completed |
| rb-3 | 1 | Completed |
| rb-4 | 1 | Completed |

The worker logged 5 failures: 4 of `Nondeterminism error: Timer machine does not handle this
event: HistoryEvent(id: 5, ActivityTaskScheduled)` (live run got heads, the replay got tails) and
1 of `Activity machine does not handle this event: HistoryEvent(id: 5, TimerStarted)`. All 4 runs
still **completed**. A failed workflow task is retried, and each retry has a 50% chance of
flipping the same coin as the first run. That is worse than a clean failure: nondeterminism
shows up as random, flaky stalls.

**Experiment: deploying changed code under a running workflow.** `Order` v1 runs `charge`,
sleeps 30 s, then runs `ship`. I started it on a v1 worker, stopped that worker during the
sleep, and started v2, which adds a `fraud` activity before `charge`:

1. When the timer fired, v2 replayed the history and failed:
   `[TMPRL1100] Nondeterminism error: Activity machine does not handle this event:
   HistoryEvent(id: 11, TimerStarted)`. History got one `WorkflowTaskFailed` (event 15). The
   workflow then sat there, neither failed nor progressing, for the 40 s I waited.
   Notice *where* it failed. v2's new first call, `fraud`, **matched** the old `charge` event
   (both use activity type `step` with sequence id 1, and arguments are not compared). The
   mismatch was only noticed at the next command.
2. v3 wraps the change in a patch:
   ```python
   if workflow.patched("fraud-check"):
       await workflow.execute_activity(step, args=["fraud", 0], **o)
   ```
   For the stuck v1 run, `patched()` returns False during replay because no marker exists in
   its history (`workflow_patch`, `_workflow_instance.py:1473`: `use_patch = not
   self._is_replaying or id in self._patches_notified`). The run continued and only `ship` ran:
   it completed with 25 events. A new run on v3 got a `MarkerRecorded` event
   (`markerName: "core_patch"`, data `{"id":"fraud-check","deprecated":false}`) and an
   `UpsertWorkflowSearchAttributes` event (so you can search for runs by patch) before its
   first activity. It ran `fraud`, `charge` and `ship`, with 30 events.

The Go SDK has the same mechanism as `workflow.GetVersion(changeID, min, max)`
(`internal_event_handlers.go:967`). On first execution it records a version marker. On replay
without a marker it returns `DefaultVersion` (-1). The usual lifecycle is: add the patch, wait
until no old run is open, call `deprecate_patch`, then delete the old branch. The other option
is **worker versioning**: pin each run to the build that started it, so old runs only ever see
old code.

**Experiment: a crash in workflow code is not a workflow failure.** The `os.getpid()` mistake
above raised inside the workflow on its first task. History recorded `WorkflowTaskFailed` once
(event 4), and the worker then retried the same task 7 times in about 80 s. The history stayed at
4 events: after the first failure, attempts are "transient" and are not written as events. The
run waits for a code fix. Termination is the other way out, which is what I did.

## 4. Activities: retries, heartbeats, timeouts

Activities are where side effects live, so they run **at least once**. A worker can finish the
work and die before it reports success. Activities must be idempotent, or accept that they may
run twice (see the DBOS comparison in section 8). The server owns the retry loop:

- **Timeouts.** `schedule_to_start` (waiting in the queue), `start_to_close` (one attempt),
  `schedule_to_close` (all attempts together), and `heartbeat` (the gap between heartbeats). A
  heartbeat timeout is how a dead worker is detected within seconds, rather than when a
  60-second attempt timeout runs out.
- **Retries leave no events.** `MutableStateImpl.RetryActivity`
  (`mutable_state_impl.go:6988`) bumps `Attempt` in the activity's row in mutable state and
  creates an `ACTIVITY_RETRY_TIMER` task. The docs say: "activity retries do not contribute
  events to Workflow History". So `ActivityTaskStarted` is written only when the attempt ends,
  and only for activities with a retry policy, which is now the default
  (`mutable_state_impl.go:4599`):

    ```go
    if !ai.HasRetryPolicy {
        event := ms.hBuilder.AddActivityTaskStartedEvent(...)   // old style: write now
        ...
    }
    // This is a transient start so no events is being created for it.
    ```

    That is why event 17 in section 1 carries `attempt=2` and `lastFailure`, and attempt 1 left no
    event at all. A flapping activity that retries 1,000 times costs 3 events, not 3,000.

- **Eager dispatch.** When a worker completes a workflow task that schedules an activity, it
  can ask for the activity task in the same response. History then skips matching entirely
  (`system.enableActivityEagerExecution` defaults to true). The server's
  `activity_eager_execution` counter read **813** after my runs, and matching saw **zero**
  activity polls. Every activity in my experiments was eager.
- **Local activities** run inside the worker during the workflow task and record only a
  `MarkerRecorded` event with the result. They are cheaper, but they have no server-side
  timeout or queue, and a long one holds the workflow task open.

**Experiment: per-activity cost with and without eager dispatch.** `Chain(200)`, 200
sequential activities that each return `i+1`, two runs each, taken one after the other.
I computed the gaps between events from the history:

| Mode | Wall time, 2 runs | Per activity | Median: WT scheduled→started | Median: WT started→completed | Median: activity scheduled→completed |
|---|---|---|---|---|---|
| eager (default) | 10.36 s, 9.23 s | ~49 ms | 11.6 ms | 16.3 ms | 11.1 ms |
| `disable_eager_activity_execution=True` | 19.14 s, 19.18 s | ~96 ms | 45.5 ms | 8.4 ms | 45.8 ms |

Going through matching costs about 35 ms per dispatch on this single, shared, loaded vCPU. My
inference is that this is mostly the worker's poll round trip on a contended CPU, not anything
inherent in matching. The comparison is the point: without eager dispatch, each activity makes
two trips through a task queue.

## 5. Durable timers, signals, queries, updates

### Timers are rows, not sleeping threads

`await workflow.sleep(timedelta(hours=1))` sends a `StartTimer` command. History appends
`TimerStarted`, puts a `TimerInfo` into mutable state, and creates **one** timer task for the
earliest pending user timer (`timer_sequence.go:78` `CreateNextUserTimer`). The worker forgets
the run once it is evicted. Nothing in any process sleeps.

**Experiment: a 1-hour timer on disk.** I started `LongTimer` and stopped the worker 2 s later.
Then I read the dev server's SQLite file with `sqlite3 -readonly`, plus a 30-line protobuf
wire-format decoder for the `data` blobs (field numbers taken from `TimerTaskInfo` in
`proto/internal/.../executions.proto:527`):

| Table | Row for this run | Notes |
|---|---|---|
| `executions` | `next_event_id=6`, `data` 762 B, `state` 182 B | the mutable state row |
| `timer_info_maps` | `timer_id='1'`, 25 B | one row per pending user timer |
| `timer_tasks` | `visibility_timestamp=2026-11-04 11:30:00.736`, `task_id=1060037`, 108 B, decoded `task_type=14` (`USER_TIMER`), `event_id=5` | fires 1 h after `TimerStarted` |
| `timer_tasks` | `10:30:10.65`, `WORKFLOW_TASK_TIMEOUT`, `event_id=2` | the 10 s start-to-close guard for the first workflow task |
| `history_node` | 3 batches, 5 events, `HistorySize` 516 B | |

All the timer tasks in the file at that point, by decoded type: 44 `DELETE_HISTORY_EVENT` (one
per closed run, due 24 h later, when the dev namespace's retention runs out), 2
`WORKFLOW_BACKOFF_TIMER` (type 18, from system workflows), 1 `WORKFLOW_RUN_TIMEOUT`, 1
`WORKFLOW_TASK_TIMEOUT`, 1 `USER_TIMER`. `transfer_tasks` was empty, because processed tasks are
deleted. Then I stopped the server and started it again on the same file. `describe` still
showed the run as Running with 5 events. Nothing about the timer lived in memory.

How the timer queue wakes up (`queues/queue_scheduled.go:227` `lookAheadTask`): it reads **one**
task past the window it has loaded (`BatchSize: 1`) and sets an in-memory `timerGate` to that
task's fire time. When the gate fires it loads the due range. A task created in the near future
also notifies the queue directly. The executor treats the task only as a hint:
`executeUserTimerTimeoutTask` (`timer_queue_active_task_executor.go:144`) loads mutable state,
walks the sorted user timers, and appends `TimerFired` only for timers that are really expired
and still pending. A stale or duplicate task does nothing.

**Experiment: 30 days in 80 ms.** Tests should not wait 30 days. The Python SDK's
`WorkflowEnvironment.start_time_skipping()` downloads a separate test server (81 MB on disk). It
moves time forward whenever every workflow is blocked on a timer:

```
test server up in 0.2s
slept 30 days, 0:00:00.042000 wall 0.08s
```

The workflow saw `workflow.now()` advance by exactly 30 days. This is not the real server, so it
says nothing about the timer queue above.

### Signals, queries, updates

| Message | Direction | Recorded in history? | Needs a running worker? |
|---|---|---|---|
| **Signal** | fire-and-forget into the workflow | yes, `WorkflowExecutionSignaled` | no, it is stored and delivered later |
| **Query** | read-only call into workflow state | no | yes, because the worker must load the state (by replay if needed) |
| **Update** | synchronous call that may change state and returns a result | `UpdateAccepted` + `UpdateCompleted` if accepted, **nothing** if the validator rejects it | yes |

**Experiment: a cart.** The `Cart` workflow waits for a `checkout` signal. It has an `add`
signal, a `count` query, and a `remove` update with a validator:

```
signal add apple, add pear, add plum   -> "Signal workflow succeeded" x3   (events 5, 9, 13)
query count                            -> 3
update remove "pear"                   -> Result 2                      (events 20-21)
update remove "kiwi"                   -> Error: no kiwi in cart (ValueError)   no events
-- kill worker --
signal add fig                         -> succeeded                     (event 22)
query count                            -> blocks; I cut it off after 8 s
-- start a new worker --
query count                            -> 3
signal checkout; result                -> ["apple","plum","fig"]   32 events
```

Two details show the machinery. First, the rejected update left no trace. Updates run in a
**speculative workflow task** that is written to history only if the update is accepted
(`docs/architecture/speculative-workflow-task.md`). Second, after the kill, the workflow task for
the `fig` signal was scheduled on the dead worker's **sticky** queue (event 23). It timed out
10 s later with `TIMEOUT_TYPE_SCHEDULE_TO_START` (event 24) and was rescheduled on the normal
queue `notes-tq` (event 25). That is how a run escapes a dead worker's cache.

```mermaid
stateDiagram-v2
    [*] --> Scheduled: TimerStarted + 2 rows
    Scheduled --> Scheduled: restart, rows survive
    Scheduled --> Due: timerGate fires
    Due --> Fired: still pending, append TimerFired
    Due --> Dropped: stale task, ignored
    Scheduled --> Canceled: CancelTimer
    Fired --> [*]: new workflow task
    Dropped --> [*]
    Canceled --> [*]
```

## 6. The server: shards, mutable state, and a transactional outbox

### Shards own workflows

The history service splits all runs into a fixed number of **history shards** (set when the
cluster is created and never changed). A run's shard is a hash (`common/util.go:420`):

```go
idBytes := []byte(namespaceID + "_" + workflowID)
hash := farm.Fingerprint32(idBytes)
return int32(hash%uint32(numberOfShards)) + 1 // ShardID starts with 1
```

Each history host owns some shards. Membership comes from Ringpop, a consistent-hash ring
([45-dynamo-cassandra-scylla.md](45-dynamo-cassandra-scylla.md) explains rings). Exactly one
host handles all reads, writes and background tasks for a run, so a run needs no distributed
locking: just a per-run lock in memory. Production clusters are configured with hundreds to
thousands of shards. That is from the docs and talks; I did not measure it. The dev server uses
**1** (my `shards` table had one row).

Ownership is fenced with a **range ID**. When a host acquires a shard, `renewRangeLocked`
(`shard/context_impl.go:1272`) increments `range_id` with a conditional write on the previous
value. Every later write checks that value. A host that lost the shard gets
`ShardOwnershipLostError` instead of corrupting the shard. Task IDs come from the range ID
(`task_key_generator.go:152`):

```go
a.nextTaskID = rangeID << a.rangeSizeBits          // rangeSizeBits = 20
a.exclusiveMaxTaskID = (rangeID + 1) << a.rangeSizeBits
```

**Experiment: the fence in the data.** Event `taskId`s in my first server run were 1,048,xxx
(1<<20 = 1,048,576). After one restart they were 2,097,xxx (2<<20 = 2,097,152). The
`shards.range_id` column went 1, 2, ..., 8 over eight server starts. Every start, including a
`kill -9`, takes the shard again and gets a fresh block of 2^20 task IDs.

### Mutable state

Replaying the whole history for every request would be too slow, so history keeps a
**mutable state** per run: a summary of what is pending. `MutableStateImpl`
(`mutable_state_impl.go:135`) has maps keyed by event ID for pending activities, user timers,
child workflows, signals and cancel requests, plus `executionInfo` and `executionState`. It also
keeps "updated" and "deleted" sets, so a write only touches rows that changed. It is persisted
as the `executions` row plus one row per pending item in `activity_info_maps`,
`timer_info_maps`, and so on. An in-memory LRU (`history.hostLevelCacheMaxSize`, 128,000 entries
by default) keeps hot runs loaded. For `three-2` the row was 774 B of info plus 181 B of state,
with `next_event_id=29`.

### One transaction: state + tasks, with events written first

Every state change (a worker response, a client RPC, a fired timer) goes through the same path,
`GetAndUpdateWorkflowWithNew` (`api/update_workflow_util.go:14`). In memory it appends events,
updates mutable state and creates *history tasks*. Then `UpdateWorkflowExecutionAsActive`
(`workflow/context.go:729`) persists them. In the SQL store (`sql/execution.go:334`):

```go
// first append history
for _, req := range request.UpdateWorkflowNewEvents {
    if err := m.AppendHistoryNodes(ctx, req); err != nil { return err }
}
// then update mutable state
return m.txExecuteShardLocked(ctx, "UpdateWorkflowExecution", request.ShardID, request.RangeID,
    func(tx sqlplugin.Tx) error { return m.updateWorkflowExecutionTx(ctx, tx, request) })
```

`txExecuteShardLocked` takes a read lock on the `shards` row and checks `range_id`. Inside the
transaction, `lockAndCheckExecution` (`execution_util.go:606`) compares the run's
`db_record_version` (an optimistic version check). Then the mutable state rows and the new
transfer and timer task rows are written. History events go into `history_node` **before** the
transaction, and they count only once mutable state's `next_event_id` points past them. A crash
between the two steps leaves orphan event batches that nothing references.
(`history_node.txn_id` is stored negated, so the newest version of a node sorts first.)

On **Cassandra**, all of a shard lives in **one partition** of one `executions` table, with a
`type` column that separates shard, execution, transfer task and timer task rows
(`cassandra/execution_store.go:23-41`). A write is a single-partition `LOGGED BATCH` whose
lightweight transaction checks `IF range_id = ?` (`mutable_state_store.go:22`). That is
Cassandra's per-partition Paxos ([45-dynamo-cassandra-scylla.md](45-dynamo-cassandra-scylla.md),
section 7), and it is why history shards map 1:1 to Cassandra partitions. The relational
backends ([23-postgresql.md](23-postgresql.md), MySQL, SQLite) use ordinary transactions over
separate tables.

### Transfer and timer queues: the outbox

A **transfer task** ("put a workflow task on queue X", "put an activity task on queue Y") is
written in the same transaction as the state change that requires it. A per-shard queue
processor reads tasks in `task_id` order, calls matching, and advances a persisted ack level.
This is the **transactional outbox** pattern, named that way in the docs. Matching can never
hold a task that history does not know about, and a committed task is never lost. At worst it is
delivered twice. Duplicates are cheap because every executor rechecks mutable state first.
`processActivityTask` (`transfer_queue_active_task_executor.go:234`) drops the task when
`ai.Stamp != task.Stamp`, when the run is closed, or when the activity is gone.

```mermaid
flowchart TD
    input["input: worker response,<br/>client RPC or timer due"] --> lock["lock run in memory<br/>load mutable state from cache or DB"]
    lock --> mem["in memory: new events,<br/>mutable state changes,<br/>new transfer and timer tasks"]
    mem --> hist["append event batch<br/>history_node row"]
    hist --> tx["transaction<br/>check shards.range_id<br/>check db_record_version<br/>write executions + *_info_maps<br/>insert transfer_tasks, timer_tasks"]
    tx -- "conflict or lost shard" --> reload["drop cached state, reload, retry<br/>orphan events ignored"]
    tx -- "commit" --> notify["notify queue processors"]
    notify --> tq["transfer queue: AddWorkflowTask<br/>or AddActivityTask to matching"]
    notify --> tmq["timer queue: timerGate<br/>at visibility_timestamp"]
    tmq --> input
```

**Experiment: `kill -9` the server in the middle of a workflow.** `Chain(300)` ran while my
script killed the server with `kill -9` 3 s after the start, at 518 events. It restarted the
server 5 s later on the same SQLite file and left the worker running:

| Measure | Value |
|---|---|
| events before the kill | 518 |
| largest gap between events | 5.64 s, at event 523 `ActivityTaskCompleted` |
| `ActivityTaskStarted` attempts | 300 × `attempt=1`, no retries |
| final result / events | `300` / 1805 |
| total time | 20.2 s |

The activity that was running at the kill finished on the worker. The worker's SDK kept
retrying `RespondActivityTaskCompleted` until the server came back, and the server took the
result. Nothing ran twice, and the workflow never noticed.

## 7. Matching: task queues, partitions, sync match

A **task queue** is a name that workers poll, such as `notes-tq`. It has no fixed membership
and needs no setup. Matching splits each queue into **partitions** (4 by default; my metrics
showed partitions 0-3 for `notes_tq` activity tasks). Each partition is owned by one matching
host. Empty partitions forward polls, and unpolled partitions forward tasks, up a tree to the
root (`docs/architecture/matching-service.md`).

Workers **long-poll** (`PollWorkflowTaskQueue`, `matching_engine.go:782`). The request blocks
for up to `matching.longPollExpirationInterval` (1 minute) until a task shows up. When history
adds a task, `taskQueuePartitionManagerImpl.AddTask` (`task_queue_partition_manager.go:440`)
first tries a **sync match** (`TrySyncMatch`, then `priTaskMatcher.Offer`, `pri_matcher.go:417`).
If a poller is waiting, the task goes straight to it and is never written to the database. Only
when no poller is waiting is the task spooled to the `tasks` table and read back later. Before
handing a task to a worker, matching calls history's `RecordWorkflowTaskStarted` /
`RecordActivityTaskStarted`. That call is the moment `WorkflowTaskStarted` is written, and it
guarantees that only one poller gets the task.

**Experiment: the dev server's counters after the runs above** (Prometheus endpoint printed at
start-up):

| Metric | Labels | Value |
|---|---|---|
| `poll_success_sync` | workflow, `partition="__sticky__"` | 813 |
| `poll_success_sync` | workflow, normal partition 0 | 5 |
| `poll_success` | same two | 813, 5 (all were sync matches) |
| `activity_eager_execution` | history, `RespondWorkflowTaskCompleted` | 813 |
| rows in `tasks` / `tasks_v2` | | 0 / 0 |

Every workflow task in this run went to a waiting poller (99% to sticky queues), and every
activity was handed back eagerly. With workers keeping up, matching is a rendezvous point, not
a durable queue. The durable copy of every task already sits in history's outbox.

## 8. Costs, limits, and the alternatives

### Cost per step

**Experiment: N sequential trivial activities** (`Chain(N)`, a Python client timing
`execute_workflow` start to result, 3 runs each, median):

| Workflow | N=1 | N=10 | N=100 | Events (N=1/10/100) | History bytes, N=100 |
|---|---|---|---|---|---|
| activities, cache on | 167 ms | 516 ms | 4,409 ms | 11 / 65 / 605 | 65,291 |
| activities, cache 0 | 108 ms | 785 ms | 35,661 ms | 11 / 65 / 605 | 60,093 |
| local activities, cache on | 104 ms | 199 ms | 1,069 ms | 6 / 15 / 105 | 36,480 |
| local activities, cache 0 | 78 ms | 114 ms | 837 ms | 6 / 15 / 105 | 36,471 |

Per-activity marginal cost, (N=100 − N=10) / 90: **43 ms** with the cache, **387 ms** without it
(quadratic replay), **9.6 ms** for local activities. The three N=100 runs without the cache
ranged from 20.8 to 38.6 s, so the CPU was contended. The no-cache histories are about 8% smaller
because they carry no sticky queue names. Local activities are cheap in my test only because all
100 fit in **one** workflow task: 100 `MarkerRecorded` events, 1 WT triple.

```mermaid
xychart-beta horizontal
    title "Chain(N): ms per activity"
    x-axis ["cache N=1", "cache N=10", "cache N=100", "no cache N=1", "no cache N=10", "no cache N=100", "local N=1", "local N=10", "local N=100"]
    y-axis "ms per activity (median wall / N)" 0 --> 400
    bar [167, 52, 44, 108, 79, 357, 104, 20, 11]
```

(Median wall time divided by N. With the cache on, the fixed start-up cost is spread over more
activities as N grows. Without the cache, the cost per activity grows with N, because every
task replays the whole history before it.)

**Experiment: CPU per activity** (`Chain(300)`, utime+stime from `/proc/<pid>/stat` before and
after, 2 runs):

| Workflow | Wall | Server CPU | Worker CPU | Per step: wall / server / worker |
|---|---|---|---|---|
| activities | 14.2 s, 14.4 s | 4.12 s, 3.81 s | 0.89 s, 0.89 s | 48 ms / 13 ms / 3.0 ms |
| local activities | 2.23 s, 2.47 s | 0.07 s, 0.09 s | 0.56 s, 0.64 s | 7.8 ms / 0.3 ms / 2.0 ms |

Each regular activity costs the server two state transitions (activity completed, workflow task
completed), and each is a database transaction. History grows by **6 events and about 660 bytes
per activity**: 1805 events and 197,767 bytes for 300. Wall time is about three times the CPU
time. The gap is round trips, SQLite commits and contention on the one vCPU.

```mermaid
xychart-beta
    title "Per step, Chain(300)"
    x-axis ["wall", "server CPU", "worker CPU"]
    y-axis "milliseconds" 0 --> 50
    bar [48, 13, 3.0]
    line [7.8, 0.3, 2.0]
```

(Bars: regular activities. Line: local activities.)

### Hard limits

The server terminates any run whose history passes **51,200 events** or **50 MB**. It warns at
10,240 events or 10 MB (`common/dynamicconfig/constants.go:475-499`, the Temporal limits docs).
Other limits: a single payload may be 2 MB (512 KB warns), at most 2,000 activities may be
pending, and mutable state is capped at 8 MB. The check is `maxHistoryCountExceeded`
(`workflow/context.go:1550`): `historyCount := int(c.MutableState.GetNextEventID() - 1)`.
Long-lived workflows (subscriptions, entity actors) must call **continue-as-new**, which closes
the run and starts a fresh one with an empty history and new input.

**Experiment: hit the limit.** I restarted the dev server with
`--dynamic-config-value limit.historyCount.error=300 --dynamic-config-value limit.historyCount.warn=100`
and ran `Chain(100)`, which needs 605 events. The server logged `history count exceeds warn
limit. wf-event-count=101` and kept logging on each later write. Event **300** was
`WorkflowExecutionTerminated`, with `reason: "Workflow history count exceeds limit."` and
`identity: "history-service"`. The termination happens on the server, so the workflow code gets
no chance to clean up.

### The alternatives

| Approach | Where progress is recorded | How a crash resumes | Determinism rule | Comments |
|---|---|---|---|---|
| Job queue + status column (Sidekiq, Celery, SQS) | a row per job, your own state columns | a retried job starts from the top of the handler | none, but you write the state machine by hand | each step is a separate job, and timers and fan-in are your problem |
| Saga (choreographed or orchestrated) | events between services, compensations | each service reacts to the next event | none | a *pattern* (Garcia-Molina and Salem, 1987). Temporal runs sagas as code with `try/except` plus compensating activities |
| **Temporal / Cadence** | server-side event history + mutable state, sharded | worker replays the history, server re-dispatches tasks | strict, checked command by command | separate cluster, 6 events per activity, replays, versioning discipline |
| **DBOS** (library) | `workflow_status` + `operation_outputs` rows in *your* Postgres | the library calls the function again and returns checkpointed step outputs | needed: "finds a checkpoint for step X" error if code diverges | no server. One write per step. A step can commit together with app data in one transaction |
| **Restate** | per-partition replicated log (Bifrost), state in RocksDB, snapshots to S3 | the server re-invokes the handler with its journal | needed on replay | single binary, handlers as RPC services, journal pushed over a bidirectional stream |
| **AWS Step Functions** | managed execution history | the service drives the next state | not applicable: the workflow is JSON (Amazon States Language), not code | Standard runs up to 1 year with 25,000 history events. Express is at-least-once, up to 5 min (AWS docs) |

**Experiment: the DBOS idea in 30 lines.** `toy_dbos.py` keeps a SQLite table
`outputs(wf, step, out)` (WAL, `synchronous=full`). `step()` first looks for a checkpoint and
returns it. Otherwise it runs the function and inserts the result. Results:

| Run | Steps executed | Wall | Per step |
|---|---|---|---|
| 3 fresh runs of 100 steps | 100 each | 59, 50, 77 ms | 0.50-0.77 ms |
| `CRASH_AT=42`: process exits after checkpointing step 42 | 43 | — | — |
| same workflow id, re-run | **57** (steps 43-99), result 100 | 27 ms | |

It is roughly 60 times cheaper per step than Temporal on the same machine, because it is one
local commit with no network hops. In exchange, the toy has no timers, no signals, no fencing
between two processes resuming the same workflow, no retry scheduling, no matching, and no
cross-machine scale. Those are the parts that need a server.

```mermaid
flowchart LR
    subgraph lib["library style: DBOS"]
        a1["app process<br/>runs workflow + steps"] -- "1 row per step" --> pg[("your Postgres")]
    end
    subgraph srv["server style: Temporal, Restate"]
        w2["worker or handler"] -- "commands, results" --> s2["engine<br/>history or journal"]
        s2 -- "tasks, journal replay" --> w2
        s2 --> st[("its own store<br/>Cassandra, SQL, or log + RocksDB")]
    end
    subgraph dsl["declarative: Step Functions"]
        j3["JSON state machine"] --> sf["managed service"]
        sf -- "invoke" --> l3["Lambda or AWS API"]
    end
```

## Things that make Temporal special

- **The workflow is the state machine.** A plain function with local variables and loops is
  the durable state. The history makes it rebuildable, and the SDK hides the replay. Rust's
  `async fn` becomes a state machine at compile time ([33-tokio.md](33-tokio.md), section 1).
  Temporal gets a similar result at run time by recording the inputs and replaying the code.
- **Determinism is checked, not trusted.** Every replayed command is compared with the recorded
  event. Changed code fails loudly as `TMPRL1100` and the run waits for a fix. My experiment
  also shows the limit of the check: arguments are not compared, so a reordered call of the same
  activity type slipped past for one step.
- **Retries are free in history.** Activity retries and transient workflow task failures stay
  in mutable state. 3 events cover any number of attempts.
- **A transactional outbox per shard.** Events go in first, then state and tasks in one
  transaction fenced by `range_id`. Queue processors deliver at least once, and executors
  recheck state, so duplicates do nothing. `kill -9` of the server mid-run cost 5.6 s and
  nothing else.
- **Timers are database rows.** A 1-hour or 30-day sleep is a `timer_tasks` row plus a gate
  that loads one task ahead. No process has to stay alive.
- **The common path skips queues.** Sticky queues keep runs cached on one worker. Sync match
  avoids writing tasks to the database. Eager activities skip matching. In my runs: 813 of 818
  workflow tasks were sticky, and 0 tasks were spooled.

## Where to start reading

1. `docs/architecture/README.md` and `history-service.md` in `temporalio/temporal`. They are
   short, with sequence diagrams and code links. Then `workflow-lifecycle.md` and
   `speculative-workflow-task.md`.
2. `schema/sqlite/v3/temporal/schema.sql`: `shards`, `executions`, `*_info_maps`,
   `transfer_tasks`, `timer_tasks`, `history_node`, `tasks`. Then
   `schema/cassandra/temporal/schema.cql` to see the same data in one partition per shard.
3. `service/history/api/update_workflow_util.go` (`GetAndUpdateWorkflowWithNew`), then
   `workflow/context.go:729` (`UpdateWorkflowExecutionAsActive`) and
   `common/persistence/sql/execution.go:334`.
4. `service/history/workflow/mutable_state_impl.go`: the struct at `:135`,
   `AddActivityTaskStartedEvent` (`:4554`), `RetryActivity` (`:6988`); and
   `task_generator.go` / `timer_sequence.go`.
5. `service/history/transfer_queue_active_task_executor.go:234` and
   `timer_queue_active_task_executor.go:144`, then `queues/queue_scheduled.go`.
6. `service/matching/task_queue_partition_manager.go:440` (`AddTask`) and
   `pri_matcher.go:417` (`Offer`).
7. SDK side: Go `internal/internal_workflow.go:1283` (`ExecuteUntilAllBlocked`),
   `internal_task_handlers.go:1585-1700` (`matchReplayWithHistory`, `isCommandMatchEvent`),
   `internal_event_handlers.go:967` (`GetVersion`); Python
   `temporalio/worker/_workflow_instance.py` (`activate`, `_run_once`, `workflow_patch`).
8. Try it (about 2 minutes):
   ```bash
   curl -sL -o t.tgz "https://temporal.download/cli/archive/latest?platform=linux&arch=amd64"
   tar xzf t.tgz && ./temporal server start-dev --db-filename dev.db --headless &
   python3 -m venv v && v/bin/pip install temporalio
   # write a workflow + worker, start it, then:
   ./temporal workflow show -w <id> --output json | jq '.events[].eventType'
   sqlite3 -readonly dev.db 'select visibility_timestamp, length(data) from timer_tasks'
   ```

---

[← 63. Flink](63-stream-processing-flink.md) · [Index](README.md) · [65. gRPC, HTTP/2, protobuf →](65-grpc-http2-protobuf.md)

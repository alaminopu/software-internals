# Stream processing with Apache Flink: watermarks, barrier snapshots and backpressure

Source read: `apache/flink` at `4cdc6d8` (2026-11-04, "[FLINK-41281][table] Allow CAST from a
VARIANT timestamp to the other temporal types"). This is a blobless sparse clone of the `master` branch. That
is newer than the binary I ran (2.3.0), so all line numbers below refer to master. Files read:
`flink-runtime/.../runtime/checkpoint/{CheckpointCoordinator, PendingCheckpoint}.java`,
`.../streaming/runtime/io/checkpointing/{SingleCheckpointBarrierHandler,
AbstractAlignedBarrierHandlerState, AlternatingWaitingForFirstBarrierUnaligned, ChannelState,
CheckpointBarrierTracker, InputProcessorUtil}.java`,
`.../streaming/runtime/tasks/SubtaskCheckpointCoordinatorImpl.java`,
`.../runtime/io/network/netty/{CreditBasedSequenceNumberingViewReader,
CreditBasedPartitionRequestClientHandler, PartitionRequestServerHandler}.java`,
`.../io/network/partition/consumer/{RemoteInputChannel, SingleInputGateFactory}.java`,
`.../runtime/throughput/BufferDebloater.java`,
`.../runtime/taskmanager/NettyShuffleEnvironmentConfiguration.java`,
`.../streaming/runtime/watermarkstatus/StatusWatermarkValve.java`,
`flink-core/.../api/common/eventtime/{WatermarkStrategy, BoundedOutOfOrdernessWatermarks}.java`,
`.../streaming/runtime/operators/windowing/WindowOperator.java`,
`.../runtime/state/{KeyGroupRangeAssignment, heap/HeapKeyedStateBackend,
heap/CopyOnWriteStateMap}.java`, `flink-state-backends/flink-statebackend-rocksdb/.../
{EmbeddedRocksDBStateBackend, snapshot/RocksDBSnapshotStrategyBase}.java`,
`flink-statebackend-forst/.../ForStStateBackend.java`,
`.../streaming/api/graph/StreamingJobGraphGenerator.java`,
`.../streaming/runtime/operators/sink/{SinkWriterOperator, CommitterOperator}.java`,
`flink-core/.../api/connector/sink2/{SupportsCommitter, Committer, CommittingSinkWriter}.java`, and
`flink-streaming-java/.../sink/legacy/TwoPhaseCommitSinkFunction.java`.
Papers cited: Carbone et al., *Lightweight Asynchronous Snapshots for Distributed Dataflows*
(arXiv 1506.08603, 2015), referred to here as **ABS**. Carbone et al., *State Management in Apache Flink* (PVLDB
10(12), 2017). Akidau et al., *The Dataflow Model* (PVLDB 8(12), 2015). Chandy and Lamport,
*Distributed Snapshots* (ACM TOCS, 1985). The parts about FLIP numbers, Kafka Streams and
Materialize come from those projects' docs and from my memory. They are marked where they appear.
Experiments: I used the **Flink 2.3.0** binary distribution (`flink-2.3.0-bin-scala_2.12.tgz` from
dlcdn.apache.org). I kept only `lib/` and `conf/`, and `lib/flink-dist-2.3.0.jar` alone is 209 MB.
I wrote one Java program (`Exp.java`, 483 lines, plus a 23-line `KG.java`) and compiled it with `javac` 17.0.21 against
those jars. It runs every job in an in-JVM **MiniCluster** (`StreamExecutionEnvironment` with a
`Configuration`), with `-Xmx256m -XX:MaxDirectMemorySize=160m -XX:+UseSerialGC`, 48 MB managed
memory and 32 MB network memory. Metrics came from the MiniCluster REST API on port 18081, polled
every 0.5 s, and from `CheckpointCoordinator` INFO log lines. A 111-line Python script (`cl_sim.py`)
simulates barrier alignment. The test machine is a VM: 1 vCPU and 2 GB RAM, shared with other
workloads. The load average was 0.5–8 during the runs, and I give it next to the timing tables. Peak RSS of
the Flink JVM was 209–350 MB. Timings are single runs unless I say otherwise, so treat
milliseconds as rough. The counts (records, late events, duplicates) are exact.

## What it is

A **stream processor** runs a program over data that never ends: clicks, payments or sensor
readings. It updates results as each record arrives, instead of running a batch job over a
finished file. Three things make this hard:

1. **Unbounded input.** You can never wait for "all the data". To get an answer, such as
   "clicks per minute", you must decide *when* a minute is finished.
2. **Out-of-order events.** A record carries the time it happened (**event time**). It
   arrives at some later **processing time**, and network or phone delays mix up the order.
   The 12:00:59 click can arrive after the 12:01:03 click.
3. **Failures in a long-running job.** A job runs for months on many machines and keeps
   state, such as counts per user. When a machine dies, you need that state back, and no input
   record may be counted twice or lost.

**Apache Flink** answers each one with a mechanism:

| Problem | Flink mechanism | Section |
|---|---|---|
| when is a time window done? | **watermarks**: in-band markers that say "no more events older than T" | 2 |
| per-key memory that survives crashes | **keyed state** in a state backend (heap or RocksDB), sharded into **key groups** | 3 |
| a consistent copy of all state | **checkpoint barriers**: a Chandy–Lamport-style snapshot that flows with the data | 4 |
| no duplicates after a crash | restore state + **rewind sources**, and **two-phase-commit sinks** | 5 |
| a slow operator | **credit-based flow control** and **buffer debloating** | 6 |
| checkpoints stuck behind a backlog | **unaligned checkpoints** | 7 |
| upgrades and rescaling | **savepoints**, which are restored by key group | 8 |

A Flink program is a **dataflow graph** of operators: sources, `map`, `keyBy`, windows and sinks.
The client turns it into a `StreamGraph` and then a `JobGraph`. In that step, operators that can
run in the same thread are fused into **chains**. The **JobManager** schedules each parallel
instance (**subtask**) into a slot on a **TaskManager**. It also runs the
`CheckpointCoordinator`. Subtasks exchange records in 32 KB network buffers.

```mermaid
flowchart TB
  CC[JobManager: CheckpointCoordinator<br/>triggers checkpoints, collects acks]
  subgraph TM1[TaskManager 1]
    S1[Source 1 -> map<br/>chained, one thread]
    W1[count or window<br/>keyed state]
    K1[Sink writer -> Committer]
  end
  subgraph TM2[TaskManager 2]
    S2[Source 2 -> map<br/>chained, one thread]
    W2[count or window<br/>keyed state]
    K2[Sink writer -> Committer]
  end
  CC -. trigger .-> S1
  CC -. trigger .-> S2
  S1 ==> W1
  S1 ==> W2
  S2 ==> W1
  S2 ==> W2
  W1 --> K1
  W2 --> K2
  W1 <--> SB1[(heap or RocksDB)]
  W2 <--> SB2[(heap or RocksDB)]
  SB1 -. async snapshot .-> CS[(checkpoint storage<br/>file system or S3)]
  SB2 -. async snapshot .-> CS
```

(Thick arrows: the `keyBy` shuffle over 32 KB network buffers. Each source subtask sends to
every downstream subtask.)

Size of the main parts I read (`wc -l`, master):

| File | Lines | Role |
|---|---|---|
| `CheckpointCoordinator.java` | 2,482 | triggers checkpoints, collects acks, restores |
| `PendingCheckpoint.java` | 701 | one in-progress checkpoint and its missing acks |
| `SubtaskCheckpointCoordinatorImpl.java` | 924 | what each task does on a barrier |
| `SingleCheckpointBarrierHandler.java` | 530 | barrier alignment, aligned or unaligned |
| `StatusWatermarkValve.java` | 430 | min watermark over inputs, idleness |
| `WindowOperator.java` | 1,019 | windows, triggers, allowed lateness |
| `RemoteInputChannel.java` | 1,290 | receiver side of credit-based flow control |
| `HeapKeyedStateBackend.java` | 647 | keyed state on the JVM heap |
| `rocksdb/EmbeddedRocksDBStateBackend.java` | 1,041 | keyed state in RocksDB |
| `TwoPhaseCommitSinkFunction.java` | 964 | legacy 2PC sink, now in a `legacy` package |

Flink is a JVM program. Heap state lives in the garbage-collected heap, so GC choice matters
(see [29-jvm-hotspot.md](29-jvm-hotspot.md)). The RocksDB backend is an LSM tree (see
[08-lsm-trees.md](08-lsm-trees.md)). The usual source and sink is Kafka (see
[17-kafka.md](17-kafka.md)).

## 1. The dataflow graph and operator chaining

The DataStream API builds a `StreamGraph`, which has one node per operator.
`StreamingJobGraphGenerator` then merges chainable neighbours into one `JobVertex`. A chain runs
in one thread and passes records between operators as plain Java method calls, with no
serialization and no buffers. The rule is `isChainableInput` (`StreamingJobGraphGenerator.java:1756`).
An edge can be chained only if all of these hold:

- chaining is enabled (`pipeline.operator-chaining.enabled`),
- both ends are in the same slot-sharing group,
- the downstream operator has exactly one input (`isChainable`, `:1734-1739`),
- the operators' chaining strategies allow it (`areOperatorsChainable`, `:1802`),
- the partitioner is `forward` (same parallelism, no shuffle) (`arePartitionerAndExchangeModeChainable`).

A `keyBy` or `rebalance` always breaks a chain, because records must be routed to other subtasks.

**Experiment.** The REST API reports what the generator produced. In my checkpoint job
(section 5), seven logical operators became two vertices:

```
[('Source: seq -> maybe-slow', 3),
 ('count -> (plain-sink: Writer, 2pc-sink: Writer -> 2pc-sink: Committer)', 3)]
```

The backpressure job (section 6) has a `rebalance()` and a `keyBy()`, so it has three
vertices: `Source: fast-source`, `map`, and `slow-sink-map -> discard: Writer`.

To see what chaining saves, I ran `fromSequence(0, 20M) -> map -> filter -> map -> sink` at
parallelism 1, with chaining on and off. The runs were interleaved, 3 each. `netRuntime` is
Flink's own job time:

```
./run.sh chain true 20000000      # pipeline.operator-chaining.enabled=true
./run.sh chain false 20000000
```

| chaining | netRuntime (ms), 3 runs | JVM CPU time (user, s) |
|---|---|---|
| on | 1,556 / 1,670 / 2,694 | 4.67 / 5.08 / 4.72 |
| off | 4,753 / 6,834 / 5,413 | 7.76 / 9.54 / 8.74 |

Without chaining, the job has four tasks. Each record is serialized into a buffer, handed to
another thread and deserialized again, three times. On one vCPU this costs about 3x the job
time and +4 s of CPU for 20 M records. This is why Flink chains by default, and why
`disableChaining()` is a debugging tool.

## 2. Event time, watermarks and windows

### Event time vs processing time

**Processing time** is the machine's clock when an operator sees a record. It is cheap, but the
results depend on delays: replaying yesterday's data gives different answers. **Event time** is
a timestamp inside the record. The results depend only on the data, but the system must
somehow know when it has seen "enough" of a time range. The Dataflow Model paper (Akidau et al.
2015) frames this as two separate questions. *Where* in event time are results computed? That
is answered by windows. *When* in processing time are they emitted? That is answered by
triggers, driven by watermarks. Flink adopted this model.

### Watermarks

A **watermark** with timestamp `T` is a special element in the stream. It asserts that no more
records with timestamp ≤ `T` will follow. Sources create watermarks with a `WatermarkStrategy`.
The common one is `forBoundedOutOfOrderness(B)`, whose generator is just a running maximum
(`BoundedOutOfOrdernessWatermarks.java:63-71`):

```java
public void onEvent(T event, long eventTimestamp, WatermarkOutput output) {
    maxTimestamp = Math.max(maxTimestamp, eventTimestamp);
}
public void onPeriodicEmit(WatermarkOutput output) {
    output.emitWatermark(new Watermark(maxTimestamp - outOfOrdernessMillis - 1));
}
```

`onPeriodicEmit` runs every `pipeline.auto-watermark-interval`, which defaults to 200 ms of
wall-clock time (`PipelineOptions.java:92-94`). Between two emissions the watermark stands still.

An operator with several inputs gets a watermark from each one. It may only advance to the
**minimum** of them, because the slowest input could still deliver old records. This is
`StatusWatermarkValve`. It keeps the last watermark of every input channel in a heap ordered by
watermark. It emits a new one only when the heap's minimum rises above what it already emitted
(`findAndOutputNewMinWatermarkAcrossAlignedSubpartitions`, `:281-293`).

A source partition with no data would hold the minimum back forever. To avoid that, a source
can declare itself **idle** (`WatermarkStrategy.withIdleness`). It does this by sending a
`WatermarkStatus.IDLE` element. The valve then drops that channel from the minimum
(`inputWatermarkStatus`, `:212-279`). If *every* input is idle, the valve forwards the
**maximum** watermark and then goes idle itself (`:236-246`). When the channel wakes up, it only
rejoins the minimum once its own watermark has caught up with the output (`:254-262`). That rule
keeps the watermark from ever going backwards.

```mermaid
flowchart LR
  A[Source A<br/>max ts 12:05<br/>B = 2 s] -->|WM 12:04:58| V
  B[Source B<br/>max ts 12:03<br/>B = 2 s] -->|WM 12:02:58| V
  C[Source C<br/>no data] -->|IDLE status| V
  V{StatusWatermarkValve<br/>min over active inputs} -->|WM 12:02:58| W[Window operator<br/>fires windows ending<br/>at or before 12:02:58]
  W -->|forwards the same WM| D[downstream]
```

### Windows and lateness

`WindowOperator` assigns each record to windows. **Tumbling** windows are fixed and do not overlap.
**Sliding** windows overlap, so one record falls into size/slide of them. **Session** windows
are separated by gaps of inactivity, and windows that come within the gap of each other are
merged. A window's contents are kept as keyed state. An event-time timer is set for
`window.maxTimestamp()`. When the watermark passes the timer, the trigger fires and the window
function runs.

A record is **late** when its window has already been cleaned up:
`isElementLate` checks `element.getTimestamp() + allowedLateness <= currentWatermark`
(`WindowOperator.java:623-626`). Late records go to the side output if you asked for one,
otherwise they are counted in `numLateRecordsDropped` and dropped (`:443-448`). With
`allowedLateness(L)`, the window's state is kept until `maxTimestamp + L`
(`cleanupTime`, `:673`). Each late record within that time **re-fires** the window with an
updated result.

**Experiment.** I generated 30,000 events. Event `i` has timestamp `i × 10 ms`, which spans
300 s of event time. Each one gets an arrival delay: 80% are uniform 0–200 ms and 20% are
exponential with a 1 s mean, capped at 4 s (seeded `java.util.Random(42)`). The events are
emitted in arrival order by a `DataGeneratorSource` limited to 5,000 events/s. A
`keyBy(e -> 0).window(TumblingEventTimeWindows.of(5 s))` counts each window, so the ground truth
is exactly 500 per window and 60 windows. Late records go to a side output that I count. "Ideal"
is the number of late records you would get if the watermark advanced after every single
record, computed in the same program.

```
./run.sh wm <bound_ms> <allowed_lateness_ms> 5000 "5 ms"   # watermark interval 5 ms
```

| watermark interval | bound B | allowed lateness | late records | windows exactly 500 | window firings | ideal late |
|---|---|---|---|---|---|---|
| 200 ms (default) | 0 | 0 | **23** | 45 / 60 | 60 | 1,320 |
| 5 ms | 0 | 0 | 933 | 1 / 60 | 60 | 1,320 |
| 5 ms | 500 ms | 0 | 548 | 1 / 60 | 60 | 637 |
| 5 ms | 2 s | 0 | 111 | 18 / 60 | 60 | 133 |
| 5 ms | 5 s | 0 | **0** | **60 / 60** | 60 | 1 |
| 5 ms | 0 | 2 s | 118 | 14 / 60 | **921** (59 windows updated) | 133 |

In every run, the sum of the final window counts plus the late records was 30,000.

```mermaid
xychart-beta
    title "Late records vs out-of-orderness bound"
    x-axis ["B = 0", "B = 0.5 s", "B = 2 s", "B = 5 s"]
    y-axis "late records of 30000" 0 --> 1400
    bar [933, 548, 111, 0]
    line [1320, 637, 133, 1]
```

(Bars: measured with a 5 ms watermark interval. Line: the ideal per-record watermark.)

What the numbers show:

- **The bound is a trade-off between completeness and latency.** B = 5 s gave perfect results,
  but each window fires at least 5 s (event time) after it ends. B = 0 fires right away and
  drops 3% of the data.
- **The periodic interval acts as a hidden extra bound.** With the default 200 ms interval and
  5,000 events/s, about 1,000 events, which is **10 s of event time**, arrive between two
  watermarks. So B = 0 dropped only 23 records. In this replay, event time runs 50x faster
  than wall time, which makes the effect large. In a live stream, where event time roughly
  follows wall time, the interval adds about 200 ms. The measured counts are always at or below
  "ideal", because a periodic watermark always lags a per-record one.
- **Allowed lateness changes the output contract, not the cutoff.** With B = 0 and L = 2 s,
  about as many records were too late (118) as with B = 2 s (111). But the windows fired early
  and then 861 more times, so a downstream consumer must handle updated results (upserts or
  retractions). In exchange, every window's first result came out without waiting for the 2 s bound.

## 3. Keyed state, state backends and key groups

After `keyBy`, each operator instance sees only some of the keys. Inside the operator,
`ValueState`, `ListState`, `MapState` and similar are scoped to the current record's key and,
for windows, to a **namespace** (the window). The **state backend** decides where these
values live.

**Heap (`hashmap`).** `HeapKeyedStateBackend` stores state in `CopyOnWriteStateMap`. This is a
hash map from (key, namespace) to the state object, based on Android's `HashMap`
(`CopyOnWriteStateMap.java:60-110`). Reads and writes are Java object accesses, which is fast.
State size is limited by the heap, and a large heap means long GC pauses (see
[29-jvm-hotspot.md](29-jvm-hotspot.md)). The trick that makes snapshots cheap is that each map
entry carries a `stateVersion`. A snapshot bumps `stateMapVersion` and takes a shallow copy of
the bucket array. That is the synchronous part, which is short. Any later write to an entry
older than `highestRequiredSnapshotVersion` copies the entry first (`:177-180`, `:328-351`).
The asynchronous part then serializes the frozen copy while processing continues.

**RocksDB (`rocksdb`).** `EmbeddedRocksDBStateBackend` stores each state as a RocksDB column
family. The key is serialized (key group, key, namespace), so every access pays for
serialization and a JNI call. In return, state can be much larger than RAM and lives off-heap
in managed memory. A snapshot uses RocksDB's own `Checkpoint.create(db).createCheckpoint(dir)`
(`RocksDBSnapshotStrategyBase.java:172-175`). That flushes the memtable and **hard-links** the
immutable SST files into a directory. The asynchronous part uploads them. For SSTs and
compaction, see [08-lsm-trees.md](08-lsm-trees.md).

With `execution.checkpointing.incremental: true` (default `false`, `CheckpointingOptions.java:133-135`),
only SST files that were not in the previous checkpoint are uploaded. The older files are
referenced and shared. This works because SSTs are immutable.

**ForSt (`forst`).** Flink 2.x adds `ForStStateBackend`, marked `@Experimental`. Its class comment
says it "can store very large state that exceeds memory even disk and spills to remote storage".
It is a RocksDB fork whose primary storage can be a remote file system, used together with the
async state API. This is the "disaggregated state" direction of Flink 2.0 (FLIP-423, from the
docs). I read only the class and option names. I did not run it.

### Key groups

State must be redistributed when parallelism changes. Flink does not hash keys straight to
subtasks. It hashes them into a fixed number of **key groups**, equal to the job's
**max parallelism**, and gives each subtask a *contiguous range* of key groups
(`KeyGroupRangeAssignment.java`):

```java
computeKeyGroupForKeyHash(keyHash, maxP)   = murmurHash(keyHash) % maxP          // :75
computeOperatorIndexForKeyGroup(maxP, p, kg) = kg * p / maxP                      // :124
computeDefaultMaxParallelism(p) = min(max(roundUpToPowerOfTwo(p * 1.5), 128), 32768) // :137
```

A snapshot is written grouped by key group, with an offset per group. After rescaling, each new
subtask reads only the byte ranges of its new key groups. It never has to scan and re-hash every
key (Carbone et al. 2017, section 3.3). The max parallelism is fixed for the life of the state:
you can rescale up to it, but never beyond it.

```mermaid
flowchart LR
  subgraph old[p = 2]
    o0[subtask 0<br/>key groups 0-63]
    o1[subtask 1<br/>key groups 64-127]
  end
  subgraph new[p = 3]
    n0[subtask 0<br/>key groups 0-42]
    n1[subtask 1<br/>key groups 43-85]
    n2[subtask 2<br/>key groups 86-127]
  end
  o0 -->|kg 0-42| n0
  o0 -->|kg 43-63| n1
  o1 -->|kg 64-85| n1
  o1 -->|kg 86-127| n2
```

**Experiment: key groups.** `KG.java` calls Flink's own `KeyGroupRangeAssignment` for keys
0..49,999 with max parallelism 128:

| rescale | keys that change subtask, key groups | same with `murmur % p` |
|---|---|---|
| 2 → 3 | 48.9% | 66.5% |
| 3 → 4 | 50.2% | 74.7% |
| 4 → 8 | 87.2% | 50.3% |

`computeDefaultMaxParallelism` returned 128 for p = 2 and 512 for p = 300.

Key groups do **not** minimize the number of keys that move: 4 → 8 moves 87% of them, because
the subtask numbers shift. What they buy is that every new subtask reads one or two contiguous
key-group ranges from at most two old subtasks' files, as the diagram shows. That is sequential
I/O, not a per-key shuffle. This is my reading of the code and the 2017 paper. I did not
benchmark restore I/O.

**Experiment: heap vs RocksDB snapshots.** The job is
`DataGeneratorSource(0..199,999, 20,000/s, p = 2) -> keyBy(v % 50,000) -> KeyedProcessFunction`
with two `ValueState<Long>` (count and sum) -> two sinks. The checkpoint interval is 1 s and
checkpoint storage is the local file system. The phase timings come from the REST checkpoint
details endpoint (`/jobs/:id/checkpoints/details/:ck/subtasks/:vertex`), taking the max over the
two `count` subtasks.

```
./run.sh ckpt rocksdb eo -1 50000 200000 20000      # backend, mode, failAt, keys, N, rate
./run.sh ckpt hashmap eo -1 50000 200000 20000
INCR=1 ./run.sh ckpt rocksdb eo -1 50000 200000 20000
```

| backend (load avg) | final checkpoint size | checkpoint duration median (min–max), all checkpoints | sync / async phase, `count` op, sample checkpoints |
|---|---|---|---|
| hashmap (6.4) | 1,707,418 B | 65 ms (37–393), n = 11 | 9 / 95, 6 / 57, 7 / 38 ms |
| rocksdb full (7.5) | 1,317,691 B | 109 ms (38–748), n = 10 | 96 / 13, 39 / 9 ms |
| rocksdb incremental (2.6) | 1,355,078 B total | 141 ms (51–916), n = 10 | uploaded 302 KB of 1.15 MB (ck 4), 305 KB of 1.54 MB (ck 7) |

The phases split the way the code says. **Heap does little synchronous work** (a version bump and
an array copy). Its time goes to the asynchronous serialization. **RocksDB does more synchronous
work** (a memtable flush and the hard links), and the asynchronous upload of a few local SSTs is
cheap. RocksDB's files are about 23% smaller than the heap's serialized form. I infer this is
block compression, but did not check the options. Incremental checkpoints uploaded only about 20–26% of the
state each time. Its "total size" grows and then shrinks (1.79 MB at ck 8, then 1.18 MB at ck 9), as compaction
replaces SSTs. With this little state, durations are dominated by this shared VM's scheduling,
not by the backend. Do not read the medians as a backend speed comparison.

## 4. Checkpoints: asynchronous barrier snapshots

The goal is a **consistent global snapshot**: the state of every operator, plus the position of
every source, such that the snapshot is exactly what the job would have if it had processed some
prefix of each input and nothing else. Chandy and Lamport (1985) showed how to get one in a running
distributed system. Each process records its state when it receives the first **marker**,
forwards markers on all its outputs, and records the messages that arrive on each other input
until that input's marker arrives. Flink's **Asynchronous Barrier Snapshotting** (ABS, Carbone et
al. 2015) adapts it to dataflows:

- The markers are **checkpoint barriers**, stamped with a checkpoint id and injected by the sources.
  They flow in-band, in FIFO order with the records.
- For an acyclic graph, ABS does not record channel messages at all. Instead, an operator with
  several inputs **aligns**. After a barrier arrives on one input, it **blocks** that input until
  the barrier has arrived on every input. Records that came before the barriers are in the
  state, and records that come after them are not, so the channels hold nothing that needs
  saving (ABS section 3.2). For cycles, ABS logs only the records on back-edges.
- The state copy is **asynchronous**. The operator takes a cheap synchronous snapshot (section 3)
  and keeps processing while a background thread writes it out.

The protocol in the code:

1. `CheckpointCoordinator.startTriggeringCheckpoint` (`:632`) computes a `CheckpointPlan`. It
   gets a new id from `checkpointIdCounter` and creates a `PendingCheckpoint` whose
   `notYetAcknowledgedTasks` is every running task (`PendingCheckpoint.java:160-164`). In HA
   mode, both the counter and the pointer to the latest completed checkpoint live in ZooKeeper
   or in Kubernetes ConfigMaps (from the HA docs). Those are backed by a consensus store (ZAB,
   or etcd's Raft, see [16-raft-etcd.md](16-raft-etcd.md)), so a new JobManager leader finds the same latest
   checkpoint. The code calls this out: the counter call "communicates with external services
   (in HA mode) and may block" (`:655-657`).
2. `triggerTasks` (`:834-861`) sends `triggerCheckpoint(id, timestamp, options)` RPCs **only to the
   source tasks** (`getTasksToTrigger()`).
3. In each task, `SubtaskCheckpointCoordinatorImpl.checkpointState` (`:289`) runs numbered steps.
   (1) `prepareSnapshotPreBarrier`, where sink writers flush and emit committables. (2)
   `operatorChain.broadcastEvent(checkpointBarrier)` sends the barrier downstream. (3) Register the
   aligned-checkpoint timeout. (4) Finish the channel-state output for unaligned checkpoints. (5)
   Take the state snapshot, "largely asynchronous" (`:349-377`). The asynchronous part runs on
   `asyncOperationsThreadPool` (`:734`) and ends with an `acknowledgeCheckpoint` RPC carrying the
   state handles.
4. Downstream tasks receive barriers in `CheckpointedInputGate`. They pass them to
   `SingleCheckpointBarrierHandler.processBarrier` (`:225`), which drives a small state machine,
   shown below. In aligned mode, `barrierReceived` calls `state.blockChannel(channelInfo)`
   (`AbstractAlignedBarrierHandlerState.java:53-69`, `ChannelState.java:74`). When
   `allBarriersReceived()`, it triggers the task's checkpoint, which is the same step 3 as a
   source, and unblocks every channel.
5. `receiveAcknowledgeMessage` (`:1208`) moves the task out of `notYetAcknowledgedTasks`. When
   `isFullyAcknowledged()` (`PendingCheckpoint.java:238-253`), `completePendingCheckpoint` (`:1363`)
   writes the `_metadata` file and adds the checkpoint to the `CompletedCheckpointStore`. It then
   sends `notifyCheckpointComplete` to all tasks (`sendAcknowledgeMessages`, `:1574`).

```mermaid
sequenceDiagram
  participant CC as CheckpointCoordinator
  participant S1 as Source 1
  participant S2 as Source 2
  participant C as Keyed operator (2 inputs)
  participant K as Sink
  CC->>S1: triggerCheckpoint(42)
  CC->>S2: triggerCheckpoint(42)
  S1->>S1: snapshot offset
  S1->>C: barrier 42 (after its records)
  S1-->>CC: ack(42, offset)
  Note over C: barrier on input 1 - block input 1,<br/>keep reading input 2
  S2->>S2: snapshot offset
  S2->>C: barrier 42
  S2-->>CC: ack(42, offset)
  Note over C: all barriers in - sync snapshot,<br/>unblock, async upload
  C->>K: barrier 42
  C-->>CC: ack(42, state handle)
  K-->>CC: ack(42, committables)
  CC->>CC: all acked - write _metadata
  CC->>K: notifyCheckpointComplete(42)
```

The barrier handler states (`streaming/runtime/io/checkpointing/`). Every end state returns to
`WaitingForFirstBarrier`:

```mermaid
flowchart LR
  W([WaitingForFirstBarrier]) -->|first aligned barrier| C([CollectingBarriers<br/>block each channel<br/>that delivered its barrier])
  C -->|last barrier| T[trigger snapshot<br/>unblock all channels]
  C -->|abort or cancel marker| A[unblock all channels]
  W -->|unaligned barrier<br/>or alignment timeout| U([AlternatingCollecting<br/>BarriersUnaligned<br/>snapshot now, spill<br/>arriving buffers])
  U -->|last barrier| E[stop spilling]
```

`InputProcessorUtil.createCheckpointBarrierHandler` (`:106-150`) chooses the handler. For
`EXACTLY_ONCE` it uses `SingleCheckpointBarrierHandler`, which is aligned, unaligned or
"alternating". For **`AT_LEAST_ONCE`** it uses `CheckpointBarrierTracker`, which only *counts*
barriers. It never blocks a channel, and it snapshots when the last barrier arrives. Records
that arrive after the first barrier, on inputs that already delivered theirs, then end up in the
snapshot. After a restore their sources replay them, so they are counted twice. Section 5
measures this.

**Experiment: a Python simulation of the three policies.** `cl_sim.py` builds S1 and S2 →
C (a counter with two inputs). Each source emits 40 records, plus a barrier at a random
position. S1 sends at probability 0.9 per step, and S2 at 0.5, so S2 lags. C reads up to two items
per step from unblocked inputs. After the run, it "restores": snapshot state, plus persisted
channel records, plus a replay of each source from its barrier offset. The result is compared
with the truth (80). There are 1,000 random schedules per policy:

```
python3 -I cl_sim.py
policy      runs  wrong  mean dup  max dup  mean stall  mean inflight
aligned     1000      0      0.00        0       22.07           0.00
tracker     1000    968     14.32       35        0.00           0.00
unaligned   1000      0      0.00        0        0.00          11.89
```

One trace (seed 7):

```
--- aligned: final=80 truth=80 stall=43
    t= 16 C gets barrier on ch1: BLOCK ch1, wait for the other
    t= 60 C gets barrier on ch2: aligned, SNAPSHOT count=50, unblock
--- tracker: final=105 truth=80
    t= 16 C gets barrier on ch1: keep processing both inputs
    t= 58 C gets last barrier on ch2: SNAPSHOT count=75      <- includes 25 post-barrier ch1 records
--- unaligned: final=80 truth=80 stall=0 inflight=27
    t= 16 C gets barrier on ch1: SNAPSHOT NOW count=23, start persisting ch2 records until its barrier
    t= 58 C gets barrier on ch2: done, 27 records persisted as channel state
```

Alignment costs **stall** time: ch1 sat blocked for 43 steps. Not aligning costs **correctness**:
97% of runs over-counted. The unaligned version (section 7) pays in **stored in-flight data**
instead. The simulation simplifies one thing: in Flink, all sources are triggered at about the same
time, so the barrier on the slow input is usually already queued, not yet to be emitted.

**Experiment: alignment in the real job.** The real job is the section 3 job with a skew: subtask 1 of the chained
source→map sleeps 300 ms after every 1,000 records. Its barriers therefore reach `count` late.
REST checkpoint details for the `count` vertex, max over subtasks:

| checkpoint | alignment duration | bytes processed during alignment | start delay | sync / async |
|---|---|---|---|---|
| 2 | 145 ms | 18,816 | 3 ms | 12 / 72 ms |
| 5 | 133 ms | 14,280 | 5 ms | 10 / 77 ms |
| 6 | 20 ms | 12,723 | 6 ms | 6 / 42 ms |

(This is the `AT_LEAST_ONCE` run, which still measures alignment. In this mode "processed during
alignment" means post-barrier bytes that went *into* the snapshot.)

## 5. Recovery and exactly-once, end to end

**Recovery** is short. `restoreLatestCheckpointedStateInternal` (`CheckpointCoordinator.java:1752`)
takes the latest completed checkpoint and gives each task its state handles. Every source
**rewinds** to the offset stored in the checkpoint (a Kafka partition offset, or a split
position). Everything after the snapshot is reprocessed. Because the snapshot was a consistent
cut, the reprocessing rebuilds exactly the state the job would have had. That is **exactly-once
state**: each record affects operator state once.

Effects that leave the job are a different matter. A sink that writes each record to a database
immediately will write the replayed records again. End-to-end exactly-once needs one of two things:

- an **idempotent** sink, for example an upsert by primary key, where replaying gives the same
  final value, or
- a **transactional** sink that makes its output visible only for checkpoints that completed.
  That is a **two-phase commit**, where the checkpoint coordinator acts as the coordinator.

The legacy `TwoPhaseCommitSinkFunction` (now in
`flink-streaming-java/.../sink/legacy/`) shows the contract as abstract methods
(`:168-208`):

- `beginTransaction`,
- `invoke(txn, value)`,
- `preCommit(txn)`, called at the checkpoint (`:343`). The data must be durable but invisible.
  A new transaction then starts (`:350`).
- `commit(txn)`, called in `notifyCheckpointComplete`,
- `abort(txn)`,
- and `recoverAndCommit` / `recoverAndAbort` for restarts.

The checkpoint *is* the vote. Once every task has acknowledged checkpoint *n*, all pre-commits
for *n* are durable, and the coordinator's "complete" message is the commit decision.

The current API is **Sink V2**. A `Sink` that also `SupportsCommitter<CommT>` gets two operators. The first is
`SinkWriterOperator`. Its `prepareSnapshotPreBarrier` (`:188-195`) calls `flush` and
`prepareCommit()`, then emits the **committables** downstream *before* the barrier. The second is
`CommitterOperator`. It stores committables in its own checkpointed state and calls
`Committer.commit(...)` from `notifyCheckpointComplete` (`:159-161`) and at `endInput` (`:151-154`).
After a failure, committables restored from state are committed again, so `commit` must be
idempotent. Kafka's exactly-once sink follows this pattern with Kafka transactions: `prepareCommit`
flushes a transactional producer, and `commit` calls `commitTransaction`. I describe it from the
connector docs. The connector lives in a separate repository, which I did not read. For
offsets and producer idempotence, see [17-kafka.md](17-kafka.md). Kafka consumers must use
`isolation.level=read_committed`, or they will see the pre-committed data.

```mermaid
sequenceDiagram
  participant W as SinkWriter
  participant CO as CommitterOperator
  participant CC as CheckpointCoordinator
  participant X as External system
  W->>X: write records into open txn 7 (invisible)
  Note over W: barrier n arrives -> prepareSnapshotPreBarrier
  W->>X: flush / pre-commit txn 7 (durable)
  W->>CO: committable(txn 7) before barrier n
  W->>W: open txn 8 for new records
  CO->>CO: snapshot keeps txn 7 in state
  CO-->>CC: ack(n)
  CC->>CO: notifyCheckpointComplete(n)
  CO->>X: commit txn 7 (now visible)
  Note over CO,X: crash before commit -> restore n,<br/>commit txn 7 again (idempotent)
```

**Experiment: kill the job and count.** This is the same job as in section 3. A failure is
injected once: `count` throws when it sees value X. The restart strategy is `fixed-delay`, 3
attempts, 1 s apart. There are two sinks. **Plain** applies every record at once (`PLAIN_LAST.put(key, count)`
and a total counter). **2PC** is my own `Sink` + `SupportsCommitter<String>`. Its writer buffers
records and, in `prepareCommit`, writes them to a file named after the subtask, the attempt and a
sequence number, and returns that path. Its committer reads the file into the "visible" result only once
per path. The ground truth is N, the sum over keys of the final count.

```
./run.sh ckpt hashmap eo 120000 50000 200000 20000            # fail at value 120000
./run.sh ckpt hashmap alo 70000 50000 100000 20000 skew       # AT_LEAST_ONCE, skewed source
```

| backend, mode | N | restored from | plain sink records | final state count sum | 2PC committed records |
|---|---|---|---|---|---|
| hashmap, exactly-once | 200,000 | checkpoint 2 | 218,960 | **200,000** | **200,000** |
| hashmap, at-least-once (no skew) | 200,000 | checkpoint 2 | 215,647 | 200,000 | 200,000 |
| hashmap, exactly-once, skew | 100,000 | checkpoint 7 | 101,375 | **100,000** | **100,000** |
| hashmap, **at-least-once, skew** | 100,000 | checkpoint 2 | 110,813 | **100,895** | 100,895 |
| rocksdb, exactly-once, skew | 100,000 | checkpoint 6 | 101,474 | **100,000** | **100,000** |

The time from the injected exception to the "Restoring job ... from Checkpoint" log line was
1.07–1.11 s in all five runs. Of that, 1 s is the configured restart delay.

What this shows:

- **Exactly-once state is real.** In every exactly-once run, the restored state ended with exactly
  N. That held after a crash, for both backends.
- **A non-transactional sink still sees duplicates.** The plain sink got 1,375 to 18,960 extra
  records: everything processed between the restored checkpoint and the crash was emitted twice.
  The 2PC sink's visible output was exact, because records from the failed attempt were in
  pre-committed files that were never committed.
- **At-least-once is only "usually exactly-once".** Without skew, the result happened to be
  exact. I infer that the barriers from both sources arrived almost together, so no records were
  processed between them in checkpoint 2.
  With one slow source, checkpoint 2 included post-barrier records (145 ms of alignment, 18.8 KB).
  After the restore, 895 records were **counted twice in state**. The 2PC sink then committed
  those wrong counts faithfully. A transactional sink cannot fix state that is already wrong.
- **Transaction ids must be unique per job.** In my first rescale run (section 8) the 2PC sink
  lost 44,605 records. My file names (subtask, attempt, sequence) repeated in the second job, so
  new transactions overwrote old ones and the idempotence check skipped them. Adding a per-job
  prefix fixed it. Kafka's `transactional.id` prefix has the same requirement, from the docs.

## 6. Backpressure: credit-based flow control and buffer debloating

When a sink is slower than its source, something has to give. Flink's answer is to slow the
source down naturally, by letting buffers run out. Data moves in network buffers (memory
segments, `taskmanager.memory.segment-size` = 32 KB, `TaskManagerOptions.java:201-203`). The
default is **2 exclusive buffers per input channel plus 8 floating buffers per input gate**
(`NettyShuffleEnvironmentConfiguration.java:325-326`).

All channels between two TaskManagers share one TCP connection. Before Flink 1.5, one blocked
receiver could fill the socket and stall every other channel on it. **Credit-based flow control**
(FLINK-7282, Flink 1.5; this history is from the release notes and blog, not from the code) fixes
that with credits:

- **Receiver** (`RemoteInputChannel`). At setup it requests its exclusive buffers
  (`requestExclusiveBuffers(initialCredit)`, `:266`). Every free buffer is one **credit**. When
  buffers free up, `notifyBufferAvailable` (`:640-645`) adds to `unannouncedCredit`. The Netty
  client sends an `AddCredit` message for the channel when that goes from 0 to positive. Each data
  buffer from the sender carries the sender's **backlog** (buffers still queued). The receiver
  answers with `onSenderBacklog` (`:774-776`), which asks the floating pool for
  `backlog + initialCredit` buffers, so a busy channel can borrow from the shared pool.
- **Sender** (`CreditBasedSequenceNumberingViewReader`). It keeps `numCreditsAvailable`
  (`:81`), which `addCredit` increases (`:154-156`). The server handler applies it when an
  `AddCredit` message arrives (`PartitionRequestServerHandler.java:115-118`). The reader is
  "available" only if it has a credit *and* data, or the next item is an event (`:218`).
  `getNextBuffer` decrements the credit for each data buffer (`:263`).

So a sender never puts data on the wire that the receiver has no memory for. A slow channel stops
receiving data, while the other channels on the same TCP connection keep flowing. Backpressure then
spreads upstream one hop at a time. The sender's output buffers fill up and its buffer pool runs
dry. Its task stops taking input, so its own input channels stop releasing credits. In the end
the source's `pollNext` is not called and it stops reading from Kafka. As I read it, the mailbox
loop checks whether the output is available before it processes the next input. That shows up as
"soft" backpressure. A record that needs a buffer in the middle of a write blocks in
`requestBufferBuilderBlocking` (`BufferWritingResultPartition`), which is "hard" backpressure. The
`softBackPressuredTimeMsPerSecond` and `hardBackPressuredTimeMsPerSecond` metrics are named after
these two cases. I did not trace which one dominated in my runs.

```mermaid
sequenceDiagram
  participant U as Upstream task
  participant Q as Subpartition queue (sender)
  participant N as Netty
  participant R as RemoteInputChannel (receiver)
  participant D as Slow downstream task
  R->>N: AddCredit(2) - 2 exclusive buffers free
  U->>Q: buffer 1, buffer 2, buffer 3
  N->>R: buffer 1 (backlog 2)
  N->>R: buffer 2 (backlog 1)
  R->>R: onSenderBacklog - ask floating pool for more
  Note over N,R: credits = 0 - buffer 3 waits in Q
  D->>R: consumed buffer 1, recycle
  R->>N: AddCredit(1)
  N->>R: buffer 3 (backlog 0)
  Note over U,Q: when Q has no free buffers, U blocks -><br/>its own inputs stop granting credit
```

**Buffer debloating** (FLIP-183, from the docs) attacks a side effect. With full 32 KB buffers
and a slow consumer, the in-flight data can be many seconds' worth. Every aligned barrier has to
wait behind it. `BufferDebloater.recalculateBufferSize` (`:99`) computes
`desiredTotal = throughput × target` (`taskmanager.network.memory.buffer-debloat.target` = 1 s,
recalculated every 200 ms, `TaskManagerOptions.java:463-484`). It divides that by the buffers in
use, smooths it with an exponential moving average, and tells the upstream to send **smaller
buffers**. The number of buffers does not change, only how full each one gets.

**Experiment.** The job is an unbounded `DataGeneratorSource` (p = 2) → `rebalance` → `map` →
`keyBy` → `slow-sink-map`, which calls `Thread.sleep(10)` every 50 records, so it is capped near
5,000 records/s per subtask → discard. The checkpoint interval is 1 s. Each run lasts 40 s, then
the job is cancelled. I used `minicluster.number-of-taskmanagers=2` with 1 slot each, so that half of the
channels are real Netty `RemoteInputChannel`s. In my first runs with one TaskManager, every
channel was a `LocalInputChannel`, the credit metrics stayed at 0, and backpressure only showed
on the sender side. The values are medians of the 0.5 s REST samples after the first 10 s (max
over subtasks):

```
./run.sh bp aligned-2tm 50 40000
./run.sh bp aligned-debloat-2tm 50 40000
./run.sh bp unaligned-2tm 50 40000
```

| metric | aligned | aligned + debloat | unaligned |
|---|---|---|---|
| source `backPressuredTimeMsPerSecond` | 996 | 1,000 | 1,000 |
| slow sink `busyTimeMsPerSecond` | 997 | 998 | 988 |
| slow sink `inputExclusiveBuffersUsage` / `inputFloatingBuffersUsage` | 1.0 / 1.0 | 1.0 / 0.75 | 1.0 / 1.0 |
| slow sink `inputQueueSize` (bytes) | 196,608 | 39,147 | 229,420 |
| map `outputQueueSize` (bytes) | 311,338 | 66,479 | 223,080 |
| slow sink `debloatedBufferSize` | – | 19,030 | – |
| slow sink `numRecordsInPerSecond` (sum over subtasks) | 3,220 | 3,450 | 3,565 |
| load average at start | 0.97 | 1.19 | 1.45 |

The source is backpressured 99.6–100% of the time, and the slow task is busy about 99.8%. That
is the textbook picture: the busy task is the bottleneck, and every task upstream of it reports
"backpressured". All exclusive and floating credits of the slow task were in use. Its input queue
held 196 KB, about 6 full 32 KB buffers, and the `map` output queue held another 311 KB. Debloating
cut both by about 5x (to 39 KB and 66 KB), with a buffer size of about 19 KB. Throughput did not
change measurably (3.2–3.6 k records/s; the run-to-run noise on this VM is larger than the gap).

## 7. Unaligned checkpoints

Under backpressure, an aligned barrier must wait behind every buffer in front of it, on every
hop. In the run above, that was about 0.5 MB of records draining at about 3,300 records/s. **Unaligned
checkpoints** (FLIP-76, Flink 1.11, from the docs) go back to the full Chandy–Lamport idea of
*recording channel state*. When the first barrier reaches an input, it **overtakes** the queued
buffers. It is turned into a priority event (`convertToPriorityEvent`,
`AlternatingWaitingForFirstBarrierUnaligned.java:52-55`). The task snapshots *immediately*,
forwards the barrier to the head of its output queues, and persists the overtaken buffers:

- the output buffers it just jumped over (`channelStateWriter.finishOutput`,
  `SubtaskCheckpointCoordinatorImpl.java:367-370`),
- and, on every input that has not yet delivered its barrier, every buffer that arrives until it
  does (`barrierReceived`, `:59-83`, `channelState.onCheckpointStartedForAllInputs`).

Recovery restores the operator state *and* replays the persisted buffers before any new input.
The price is checkpoints that are bigger by the in-flight data, plus I/O that grows with the
backpressure. Setting `execution.checkpointing.aligned-checkpoint-timeout` > 0 (default 0,
`CheckpointingOptions.java:589-591`) gives the **alternating** mode. A checkpoint starts aligned
and switches to unaligned only if alignment takes longer than the timeout.

**Experiment.** These are the same three runs as in section 6, with checkpoint durations from the
coordinator's `Completed checkpoint N (... bytes, checkpointDuration=... ms)` log line:

| mode | checkpoints in 40 s | duration, checkpoints 1-12 (ms) | median after #2 | checkpoint size |
|---|---|---|---|---|
| aligned | 4 | 629, 11232, 11339, 11878 | **11,608 ms** | 546 B |
| aligned + debloat | 21 | 381, 515, 806, 1215, 1560, 1889, 1945, 2064, 2096, 2081, 2073, 2071 | **2,064 ms** | 546 B |
| unaligned | 41 | 340, 27, 42, 27, 23, 24, 26, 23, 32, 26, 23, 28 | **22 ms** | 1.6–2.5 MB |

```mermaid
xychart-beta
    title "Checkpoint duration under backpressure"
    x-axis ["aligned", "aligned + debloat", "unaligned"]
    y-axis "median duration (s)" 0 --> 12
    bar [11.6, 2.06, 0.022]
```

The task metrics break the aligned time down. On the slow sink, `checkpointStartDelayNanos`
(trigger → first barrier) was **11.3 s** and `checkpointAlignmentTime` (first → last barrier) was
**1.25 s**. Almost all the time is the barrier waiting in queues, not alignment as such. In the
debloat run, the duration grew from 0.38 s to about 2.1 s as the queues filled. It then stayed
near 2 × the 1 s target, which matches two backpressured hops of about 1 s each (my
interpretation). The unaligned checkpoints finished in about 22 ms, but `persisted_data` was
1.3–1.5 MB per checkpoint. The real state here is 546 B (two source split positions). The rest is
in-flight records written into the checkpoint. With a single TaskManager (local channels) the
picture was the same: aligned about 7 s, debloat about 1.6 s, unaligned 20 ms median.

Interval matters too. With 11.6 s checkpoints and a 1 s interval, only 4 checkpoints completed in 40 s.
Recovery would replay up to about 12 s of input. Unaligned checkpoints completed 41.

## 8. Savepoints and rescaling

A **savepoint** is a checkpoint that the user triggers and owns. It is written in a "canonical"
format, or optionally the backend's native format, and is never deleted by Flink. It is used for
upgrades, migrations and changes of parallelism. Checkpoints belong to Flink: old ones are
subsumed and deleted (`dropSubsumedCheckpoints`, `CheckpointCoordinator.java:1634`). State is
matched to operators by **uid**. With no explicit `.uid("...")`, the id is a hash of the
topology, so a changed graph loses its state. On restore with different parallelism, operator
state is redistributed and keyed state is reassigned by key-group range (section 3).
`stop-with-savepoint` is a *synchronous* savepoint
(`triggerSynchronousSavepoint`, `:527`). Sources stop after the barrier, so no records are
processed after the snapshot. Sinks get `notifyCheckpointComplete` and commit before the job
ends.

**Experiment: stop at p = 2, resume at p = 3.** I ran the same counting job (N = 200,000, 50,000 keys),
with uids on every operator. After 4 s I called `jobClient.stopWithSavepoint(false, dir, CANONICAL)`.
Then I started a new job in the same JVM with `execution.state-recovery.path=<savepoint>` and
`setParallelism(3)`:

```
./run.sh rescale hashmap
SAVEPOINT file:/tmp/flink-exp/out/savepoints/savepoint-7a5dff-3ce7c1c3229f took 162 ms;
          plainRecords so far=79974 txRecords so far=79974
INFO CheckpointCoordinator - Restoring job 5ff0... from Savepoint 5 ... savepoint-7a5dff-3ce7c1c3229f.
RESULT ... truth=200000 plainRecords=200000 plainFinalCountSum=200000
           txRecords=200000 txFinalCountSum=200000
```

| | value |
|---|---|
| stop-with-savepoint time | 162 ms |
| savepoint on disk | 2.1 MB: `_metadata` + 2 state files |
| records committed before stop (plain = 2PC) | 79,974 = 79,974 |
| plain sink records after resume at p = 3 | 200,000 (no duplicates) |
| final count sum / 2PC committed | 200,000 / 200,000 |

Because the stop was synchronous, the plain non-transactional sink saw no duplicates either: no
record was processed after the savepoint. The data-generator source's two splits were handed out
again among 3 readers, and `count`'s 128 key groups were re-split into three ranges.

## Other designs: Kafka Streams and differential dataflow

This section is based on the projects' documentation and my memory. I did not read their source
or run them for this note.

- **Kafka Streams** is a library inside your application, not a cluster. Parallelism comes from
  Kafka partitions. Each **stream task** owns one partition of each input topic. Instead of
  barrier snapshots, every local state store (RocksDB by default) is backed by a compacted
  **changelog topic** in Kafka. Every state update is also sent there. Recovery replays the
  changelog into a fresh store, so recovery time grows with the changelog size. Standby replicas
  can keep warm copies. Exactly-once (`processing.guarantee=exactly_once_v2`) uses Kafka
  transactions. One transaction atomically covers the output records, the changelog updates and
  the consumer offset commit (KIP-98, KIP-129, KIP-447). This works only because input, state
  and output all live in Kafka. Time is handled with stream time (the max timestamp seen per
  task) and a per-window grace period, not with watermarks that flow between operators.
  Rescaling means moving partitions between instances with the group rebalance protocol.
- **Differential dataflow** (McSherry et al., CIDR 2013, built on Naiad's timely dataflow, SOSP 2013)
  is what **Materialize** is built on. Every collection is a stream of `(data, time, diff)`
  updates. Operators compute on *changes*, and **arrangements** are shared, indexed, multiversioned
  state. Progress is tracked with **frontiers**: sets of timestamps that may still appear. They
  play the role of watermarks, but are exact rather than heuristic and work with partially ordered
  times, including nested loops. Results are exactly correct at every closed timestamp, so a SQL
  view behaves like a database view. Durability comes from writing inputs and outputs to an
  external log or blob store (Materialize "persist") and rebuilding the dataflow, not from
  snapshotting operator state.

| | Flink | Kafka Streams | Differential (Materialize) |
|---|---|---|---|
| deployment | cluster (JobManager + TaskManagers) | library in your app | cluster of compute replicas |
| progress | watermarks (heuristic, min over inputs) | stream time + grace | frontiers (exact, partially ordered) |
| fault tolerance | barrier snapshots of state + source offsets | changelog topics per store | replay from durable log, recompute |
| exactly-once output | 2PC sinks | Kafka transactions | consistent at each timestamp |
| out-of-order input | windows + allowed lateness, late = dropped | grace period | updates are retractions, never "late" |

## Things that make Flink special

- **Snapshots that flow with the data.** A barrier is just another element in the stream. One
  coordinator RPC per source and one acknowledgement per task produce a consistent global cut.
  Processing never stops for it, except for alignment.
- **Asynchronous state copies.** Copy-on-write versions on the heap, hard-linked SSTs in RocksDB.
  Measured: 6–12 ms synchronous for heap and up to 96 ms for RocksDB, with the rest in the background.
- **Watermarks as data.** The minimum over all inputs plus idleness markers, all inside the
  `StatusWatermarkValve`. Lateness becomes a policy: drop, side output, or re-fire within allowed lateness.
- **Exactly-once state, separate from exactly-once output.** The second needs a 2PC sink driven by
  the checkpoint lifecycle. My runs show that a plain sink still duplicates up to 19 k records and
  a 2PC sink does not.
- **Key groups.** State is cut into max-parallelism slices once, so rescaling moves ranges, not keys.
- **Backpressure without a central controller.** Credits per channel, then buffer debloating to
  keep about 1 s of in-flight data, then unaligned checkpoints, so that barriers do not wait
  behind backlogs (11.6 s → 2.1 s → 22 ms here).

## Where to start reading

1. Carbone et al. 2015 (ABS), sections 3–4, then Carbone et al. 2017 (VLDB), for key groups,
   incremental checkpoints and rescaling. Read the Dataflow Model paper for watermarks and triggers.
2. `flink-core/.../api/common/eventtime/BoundedOutOfOrdernessWatermarks.java` (70 lines), then
   `streaming/runtime/watermarkstatus/StatusWatermarkValve.java`: `inputWatermark` (`:166`) and
   `inputWatermarkStatus` (`:212`).
3. `streaming/runtime/operators/windowing/WindowOperator.java`: `processElement` (`:296`),
   `isElementLate` (`:623`), `cleanupTime` (`:673`).
4. `runtime/checkpoint/CheckpointCoordinator.java`: `startTriggeringCheckpoint` (`:632`),
   `triggerTasks` (`:834`), `receiveAcknowledgeMessage` (`:1208`), `completePendingCheckpoint`
   (`:1363`). Then `PendingCheckpoint.acknowledgeTask` (`:385`).
5. `streaming/runtime/tasks/SubtaskCheckpointCoordinatorImpl.checkpointState` (`:289`, the
   numbered steps).
6. `streaming/runtime/io/checkpointing/`: `SingleCheckpointBarrierHandler.processBarrier`
   (`:225`), `AbstractAlignedBarrierHandlerState`, `AlternatingWaitingForFirstBarrierUnaligned`,
   `CheckpointBarrierTracker`.
7. `runtime/state/KeyGroupRangeAssignment.java`, `heap/CopyOnWriteStateMap.java` (header comment),
   `flink-statebackend-rocksdb/.../snapshot/RocksDBSnapshotStrategyBase.java` (`:151-180`).
8. `streaming/runtime/operators/sink/{SinkWriterOperator, CommitterOperator}.java` and
   `flink-core/.../api/connector/sink2/`. For the classic 2PC skeleton, read
   `TwoPhaseCommitSinkFunction.java`.
9. `runtime/io/network/partition/consumer/RemoteInputChannel.java` (`notifyBufferAvailable`
   `:640`, `onSenderBacklog` `:774`), `netty/CreditBasedSequenceNumberingViewReader.java`,
   `runtime/throughput/BufferDebloater.java`.

---

[← 62. Compression](62-compression.md) · [Index](README.md) · [64. Temporal →](64-durable-execution-temporal.md)

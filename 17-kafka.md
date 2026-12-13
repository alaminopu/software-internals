# Apache Kafka: a partitioned, replicated, append-only log

Source read: `apache/kafka` at `6c3a595` (2026-11-03), `trunk`. Blobless sparse clone of
`storage/`, `core/src/main`, the producer and record code in `clients/`, `group-coordinator/`,
`metadata/` and `raft/`.
Experiments: **Kafka 4.4.0** (`kafka_2.13-4.4.0.tgz` from downloads.apache.org) on
**OpenJDK 17.0.21** (Debian apt `openjdk-17-jre-headless`). One KRaft node in combined
`broker,controller` mode, heap `-Xmx384m -Xms384m`, data in `/tmp`. The VM has 1 CPU
shared with other workloads, so every throughput number here is noisy. Medians of 3 runs are
given where it matters. `strace` from apt.

## What it is

Kafka stores **streams of events** (clicks, orders, log lines, change events from a
database) and lets many programs read them, each at its own pace. Producers append records
to a **topic**. Consumers read the topic from any position and can read it again later. Kafka
does not delete a record when someone reads it. Records are deleted only by time or size
**retention**, or by **compaction**.

Analogy: a ledger with numbered lines. Writers can only add lines at the bottom. Each reader
keeps a bookmark (the line number it has reached). The ledger is split into several volumes
(**partitions**) so that many writers and readers can work at the same time, and each volume
has copies on other machines (**replicas**).

Most of the design follows from that idea:

1. **A partition is a log on disk.** It is a directory of segment files, written only at the
   end. Each record gets a 64-bit **offset**, its position in the partition.
2. **Everything is batched.** The producer groups records into batches. The broker
   writes each batch to disk as one unit and sends it to consumers unchanged, often with
   `sendfile`, so the bytes go from the page cache to the socket without passing through the JVM.
3. **Replication is pull-based.** Followers fetch from the leader in the same way consumers do.
   The **high watermark** marks how far all in-sync replicas have copied.
4. **Metadata is also a log.** Since Kafka 4.0 there is no ZooKeeper. A Raft quorum of
   controllers stores all cluster metadata in a topic called `__cluster_metadata`.

```mermaid
flowchart TD
    P1["Producer A<br/>RecordAccumulator + Sender"] -- "ProduceRequest<br/>(record batches)" --> L
    P2["Producer B"] --> L
    subgraph B1["Broker 1"]
        L["Partition t-0 LEADER<br/>UnifiedLog: segments on disk"]
    end
    subgraph B2["Broker 2"]
        F1["Partition t-0 follower"]
    end
    subgraph B3["Broker 3"]
        F2["Partition t-0 follower"]
    end
    F1 -- "Fetch (pull)" --> L
    F2 -- "Fetch (pull)" --> L
    C1["Consumer group g1<br/>member 1"] -- "Fetch up to<br/>high watermark" --> L
    C1 -- "OffsetCommit" --> CO["Group coordinator<br/>__consumer_offsets partition"]
    K["KRaft controller quorum<br/>__cluster_metadata log"] -. "metadata records:<br/>topics, leaders, ISR" .-> B1
    K -.-> B2
    K -.-> B3
```

## 1. The log: segments, `.log` / `.index` / `.timeindex`, and a sparse index

A partition `t-0` is a directory. It holds **segments**, and each segment is a group of files
named after the **base offset** (the first offset in it), padded to 20 digits:

| File | What it holds | Entry size |
|---|---|---|
| `00000000000000009528.log` | the record batches, exactly as they arrived on the wire | variable |
| `00000000000000009528.index` | sparse map: offset → byte position in `.log` | 8 bytes (`OffsetIndex.java:56`) |
| `00000000000000009528.timeindex` | sparse map: timestamp → offset | 12 bytes (`TimeIndex.java:56`) |
| `00000000000000009528.snapshot` | producer state (idempotence sequence numbers) | - |
| `leader-epoch-checkpoint` | epoch → first offset of that epoch (section 4) | - |

Only the last segment, the **active** one, receives writes. `LogSegment.shouldRoll`
(`storage/.../log/LogSegment.java:167`) starts a new segment when the active one would grow
past `segment.bytes`, when `segment.ms` has passed, when an index is full, or when an offset
no longer fits in 32 bits relative to the base offset:

```java
return size > rollParams.maxSegmentBytes() - rollParams.messagesSize() ||
    (size > 0 && reachedRollMs) ||
    offsetIndex().isFull() || timeIndex().isFull() || !canConvertToRelativeOffset(rollParams.maxOffsetInMessages());
```

Index entries store `offset - baseOffset` as an `int` (`OffsetIndex.java:150`,
`mmap().putInt(relativeOffset(offset))`). That is why the index entry is only 8 bytes, and why
the "relative offset fits in an int" check above exists.

**The index is sparse.** `LogSegment.append` (`LogSegment.java:250`) writes one index entry
only after more than `index.interval.bytes` (default 4096) bytes of batches since the last
entry:

```java
if (bytesSinceLastIndexEntry > indexIntervalBytes) {
    offsetIndex().append(batchLastOffset, physicalPosition);
    timeIndex().maybeAppend(maxTimestampSoFar(), shallowOffsetOfMaxTimestampSoFar());
    bytesSinceLastIndexEntry = 0;
}
```
(`LogSegment.java:270`)

The entry key is the batch's **last** offset, and the value is the byte position where the
batch **starts**. A lookup (`translateOffset`, `LogSegment.java:398`) binary-searches the
index for the largest entry ≤ the target offset, then scans batch headers forward in the
`.log` file from that position (`FileRecords.searchForOffsetFromPosition`). With a 4 KB
interval, the scan reads at most a few KB.

The indexes are memory-mapped files. A new index is created at its maximum size
(`raf.setLength(roundDownToExactMultiple(maxIndexSize, entrySize()))`,
`AbstractIndex.java:113`) and trimmed when the segment rolls. The binary search has a
cache-friendly twist: it first searches only the last `8192 / entrySize()` entries, the
"warm section" (`AbstractIndex.java:384`), because almost every lookup is for recent data at
the end of the log. A long comment at `AbstractIndex.java:314-381` explains that a plain
binary search touched cold pages and could make "at-least-once produce latency to jump to
about 1 second from a few ms".

```mermaid
flowchart TD
    q["Fetch offset 5200 from partition small-0"] --> seg["1. Pick the segment:<br/>largest base offset ≤ 5200<br/>(segments are in a skip list map)"]
    seg --> idx["2. Binary search 00000000000000000000.index<br/>(mmapped, 8-byte entries,<br/>warm section first)"]
    idx --> hit["Largest entry ≤ 5200:<br/>offset 5185 → position 596523"]
    hit --> scan["3. Scan batch headers in .log<br/>from byte 596523<br/>(usually 4-5 KB of scanning)"]
    scan --> found["Batch containing 5200 found<br/>return a FileRecords slice<br/>(start position, length)"]
```

### Experiment: segment files and index entries

`segment.bytes` must be at least 1 MiB (`atLeast(1024 * 1024)`, `LogConfig.java:160`; the
broker rejected 262144 with "Value must be at least 1048576"). So I created topics with
`segment.bytes=1048576`.

Topic `t`, 30,000 records of 100 bytes from `kafka-producer-perf-test` with default 16 KB batches:

```
$ ls -l data/t-0
     512  00000000000000000000.index
 1047944  00000000000000000000.log
     612  00000000000000000000.timeindex
     504  00000000000000009528.index
 1041728  00000000000000009528.log
 ...
10485760  00000000000000028472.index        <- active segment: preallocated 10 MiB
  168063  00000000000000028472.log
10485756  00000000000000028472.timeindex    <- 10 MiB rounded down to a multiple of 12
```

The preallocated active index is a sparse file: `du -k` reports 4 KB on disk for the "10 MiB"
file. The closed segment's index was trimmed to 512 bytes = 64 entries.

`kafka-dump-log.sh` shows the batches. The first segment holds 66 batches, mostly
148 records and 16,277 bytes each:

```
baseOffset: 2 lastOffset: 149 count: 148 ... partitionLeaderEpoch: 0 ... position: 279 ... size: 16277 magic: 2 compresscodec: none
baseOffset: 150 lastOffset: 297 count: 148 ... position: 16556 ... size: 16277
baseOffset: 298 lastOffset: 445 count: 148 ... position: 32833 ... size: 16277
```
and its index:

```
offset: 297 position: 16556
offset: 445 position: 32833
offset: 593 position: 49110
```

The index entry `297 → 16556` points at the **start** of the batch whose **last** offset is
297, as in the code above. Each batch here is larger than 4096 bytes, so almost every batch
gets an entry (64 entries for 66 batches).

To see the ~4 KB spacing I needed small batches. I created topic `small` and sent 10,000
records at 2,500 records/s with `linger.ms=0`, so most batches held 5 to 8 records:

```
baseOffset: 3166 lastOffset: 3170 count: 5 position: 358183 size: 606
baseOffset: 3171 lastOffset: 3177 count: 7 position: 358789 size: 824
baseOffset: 3178 lastOffset: 3182 count: 5 position: 359613 size: 606
```

| Segment `small-0/000...0` | Value |
|---|---|
| `.log` size | 1,048,538 bytes |
| batches | 1,127 |
| `.index` entries | 199 (file is 1,592 bytes = 199 × 8) |
| gap between entries | min 4,120, average 5,179, max 16,277 bytes |

The minimum gap is just over 4,096 because the check is `bytesSinceLastIndexEntry >
indexIntervalBytes`, evaluated before each batch. So one index entry serves about 5.7
batches here.

## 2. The producer: record batches, compression, `linger.ms`, `batch.size`, `acks`

### The batch format

The unit on the wire and on disk is a **record batch** ("magic v2"). The header layout is in a
comment at the top of `clients/.../record/internal/DefaultRecordBatch.java:40`:

```
BaseOffset => Int64, Length => Int32, PartitionLeaderEpoch => Int32, Magic => Int8,
CRC => Uint32, Attributes => Int16, LastOffsetDelta => Int32, BaseTimestamp => Int64,
MaxTimestamp => Int64, ProducerId => Int64, ProducerEpoch => Int16, BaseSequence => Int32,
RecordsCount => Int32, Records => [Record]
```

That adds up to **61 bytes** of header per batch. Inside, each record uses varints and stores
its offset and timestamp as *deltas* from the batch header (`DefaultRecord.java:40`). The
comment also explains a detail that matters for replication: the CRC covers everything after
the CRC field, and "the partition leader epoch field is not included in the CRC computation to
avoid the need to recompute the CRC when this field is assigned for every batch that is received
by the broker."

Measured: a 5-record batch of 100-byte values is 606 bytes = 61 + 5 × 109. So a record with a
100-byte value and no key costs 109 bytes (110 once the offset delta passes 63 and needs a
2-byte varint). That is my inference from the format, and it matches every batch size I
checked.

**Compression is per batch.** With compression on, all records after `RecordsCount` are
compressed together. The broker keeps the producer's compressed bytes when the topic's
`compression.type` is `producer` (the default, seen in the broker's config dump).
`LogValidator.validateMessagesAndAssignOffsetsCompressed` (`LogValidator.java:300`) sets
`inPlaceAssignment = sourceCompressionType == targetCompression.type()`. In that case it
still iterates the records to validate them, but with a `skipKeyValueIterator` that does not
read keys and values (`:335`), and it only rewrites the header fields.

Topic `z`, 20,000 records with `compression.type=zstd linger.ms=20 batch.size=65536`:

```
count: 669  size: 44029  compresscodec: zstd
34 batches, 20000 records, 1315438 bytes, 65.8 bytes/record
```

That is 65.8 bytes per record on disk, against 109-110 uncompressed. The perf tool's payload
is random uppercase letters, so it compresses only to about 0.6 (`compression-rate-avg 0.599`).
LZ4 managed only 0.975 on the same data. Real JSON usually compresses much better.

### RecordAccumulator and the Sender thread

`producer.send()` does not touch the network. It serializes the record, picks a partition,
and appends it to the last open batch in a per-partition `Deque<ProducerBatch>` inside the
**RecordAccumulator** (`clients/.../producer/internals/RecordAccumulator.java:285`). A separate
**Sender** thread loops on `runOnce()` (`Sender.java:310`). `sendProducerData` (`:380`) asks the
accumulator which leaders have data ready (`accumulator.ready`, `:383`), drains up to
`max.request.size` per broker (`accumulator.drain`, `:418`) and sends one ProduceRequest per
broker.

A partition is "ready" when one of these is true (`batchReady`, `RecordAccumulator.java:714`):

```java
long timeToWaitMs = backingOff ? retryBackoff.backoff(...) : lingerMs;
boolean expired = waitedTimeMs >= timeToWaitMs;
boolean sendable = full || expired || exhausted || closed || flushInProgress() || transactionCompleting;
```

So `batch.size` (default 16384, `ProducerConfig.java:450`) is the size at which a batch is
"full" and goes out at once, and `linger.ms` (default 5, `:455`) is how long a not-full batch
may wait. The doc string compares it to Nagle's algorithm and says "The default changed from 0
to 5 in Apache Kafka 4.0". `exhausted` means `buffer.memory` (32 MiB, `:430`) is used up. In
that case batches go out early and `send()` starts to block.

```mermaid
flowchart TD
    app["Application thread: producer.send(record)<br/>serialize key/value, choose partition"] --> acc["RecordAccumulator<br/>one Deque of ProducerBatch per partition<br/>memory from a 32 MiB BufferPool"]
    acc -- "batchReady(): full (batch.size), or waited ≥ linger.ms,<br/>or buffer exhausted, or flush()" --> drain["Sender thread: ready() then drain()<br/>one ProduceRequest per leader broker<br/>max.in.flight = 5"]
    drain --> broker["Leader: validate, assign offsets,<br/>append to active segment"]
    broker -- "acks=0: no wait · acks=1: after leader append<br/>acks=all: after HW passes the batch" --> cb["Complete futures, run callbacks"]
```

**acks** (`ProducerConfig.java:440`, default `"all"`):

- `acks=0`: the producer does not wait for a response ("The offset given back for each record
  will always be set to -1").
- `acks=1`: the leader responds after writing to its own log. Data is lost if the leader dies
  before followers copy it.
- `acks=all` (`-1`): the leader parks the request in the **DelayedProduce purgatory**
  (`ReplicaManager.maybeAddDelayedProduce`, `core/.../server/ReplicaManager.scala:878`) until
  the high watermark passes the batch (section 4).

Idempotence is on by default but requires `acks=all`. With `acks=1` the client logs
"Idempotence will be disabled because acks is set to 1" (`ProducerConfig.java:678`). The dump
shows the difference: batches sent with `acks=all` have `producerId: 11 baseSequence: 2`, and
batches sent with `acks=1` have `producerId: -1 baseSequence: -1`.

### Experiment: `linger.ms` × `batch.size`

`kafka-producer-perf-test`, 300,000 records × 100 bytes, `acks=1`, no compression, producer,
broker and other workloads all on the same single CPU. Three runs for each setting:

| linger.ms / batch.size | runs (records/s) | median | records per request | p50 latency (median run) |
|---|---|---|---|---|
| 0 / 16 KB | 51,440 · 35,800 · 40,220 | **40,220** | 148 | 1,545 ms |
| 5 / 16 KB (4.x default) | 84,770 · 35,129 · 45,858 | **45,858** | 148 | 1,494 ms |
| 20 / 64 KB | 133,097 · 120,919 · 95,847 | **120,919** | 590 | 5 ms |
| 50 / 256 KB | 82,713 · 170,261 · 158,814 | **158,814** | 2,362 | 7 ms |

```mermaid
xychart-beta
    title "Producer throughput, median of 3 (thousand records/s)"
    x-axis ["linger 0, 16 KB", "linger 5, 16 KB", "linger 20, 64 KB", "linger 50, 256 KB"]
    y-axis "k records/s" 0 --> 180
    bar [40.2, 45.9, 120.9, 158.8]
```

What the numbers say:

- **The batch size matters more than linger here.** The perf tool sends as fast as it can, so
  batches fill before any linger timer fires. With 16 KB batches every request carried 148
  records whether linger was 0 or 5. Raising `batch.size` cut the number of requests 4× and 16×,
  and throughput went up about 3× and 4×.
- **Small batches made latency worse, not better.** With 16 KB batches the broker could not
  keep up, records queued in the 32 MiB accumulator, and p50 latency was about 1.5 s. With big
  batches it was 5-7 ms. `linger.ms=0` only gives low latency when the producer is lightly
  loaded.
- `acks=0` and `acks=all` at 20 / 64 KB gave 61k and 67k records/s in single runs. That is
  inside the noise, and with replication factor 1 `acks=all` waits for nobody. I did not draw a
  conclusion from it.

A gotcha I hit: `--command-property a=1 --command-property b=2` keeps only the **last** flag.
My first pass had the same `batch-size-avg` of about 16,261 bytes for every setting. All
properties must go after one `--command-property` flag. The table uses the corrected runs.

## 3. Reads: offsets, the high watermark, and zero-copy `sendfile`

A consumer sends a Fetch request with `(partition, offset, max bytes)`.
`ReplicaManager.fetchMessages` (`ReplicaManager.scala:1665`) reads each partition and, if there
is not yet `fetch.min.bytes` of data, parks the request in the **DelayedFetch** purgatory until
there is. The read is `UnifiedLog.read` (`storage/.../log/UnifiedLog.java:1663`), where the
**isolation** level sets how far the consumer may read:

```java
LogOffsetMetadata maxOffsetMetadata = switch (isolation) {
    case LOG_END -> localLog.logEndOffsetMetadata();          // followers
    case HIGH_WATERMARK -> fetchHighWatermarkMetadata();      // read_uncommitted consumers
    case TXN_COMMITTED -> fetchLastStableOffsetMetadata();    // read_committed consumers
};
```
(`UnifiedLog.java:1668`)

`LogSegment.read` (`LogSegment.java:435`) does not copy any data. It returns
`log.slice(startPosition, fetchSize)`, a `FileRecords` view (file channel, start, length).
Later, when the network thread writes the response, `FileRecords.writeTo`
(`clients/.../record/internal/FileRecords.java:334`) calls
`destChannel.transferFrom(channel, position, count)`. For a plaintext connection that is

```java
public long transferFrom(FileChannel fileChannel, long position, long count) throws IOException {
    return fileChannel.transferTo(position, count, socketChannel);
}
```
(`clients/.../network/PlaintextTransportLayer.java:219`)

On Linux, the JDK implements `FileChannel.transferTo` to a socket with `sendfile(2)`. The bytes
go from the page cache to the socket buffer and never enter the Java heap. This works only
because the broker stores batches in the same format the consumer receives. With TLS it does
not apply: `SslTransportLayer.transferFrom` (`:1027`) has to read the file into a buffer and
encrypt it.

```mermaid
sequenceDiagram
    participant C as Consumer
    participant N as Network processor thread
    participant H as Request handler (KafkaApis)
    participant R as ReplicaManager / UnifiedLog
    participant K as Linux kernel
    C->>N: Fetch(t-0, offset 0, max 1 MiB)
    N->>H: request queue
    H->>R: fetchMessages, read up to high watermark
    R->>R: index lookup, slice(position, length)
    R-->>H: FileRecords (fd, position, length), no bytes copied
    H-->>N: response with FileRecords inside
    N->>K: sendfile(socket, segment fd, offset, count)
    K-->>C: bytes from page cache straight to TCP
    Note over N,K: partial writes: socket buffer full,<br/>wait for writable, call sendfile again
```

### Experiment: `strace -e sendfile` on the broker

I attached `strace -f -p <broker pid> -e trace=sendfile,pread64,read` and ran a console
consumer that read all 30,000 records of `t` from the beginning:

```
48636 sendfile(170, 166, [0] => [229236], 1047944) = 229236
48636 sendfile(170, 166, [229236] => [360228], 818708) = 130992
48636 sendfile(170, 166, [360228] => [491220], 687716) = 130992
...
48636 sendfile(170, 166, [1015188] => [1047944], 32756) = 32756
48636 sendfile(170, 973, [0] => [229236], 1041728) = 229236
...
48636 sendfile(170, 975, [0] => [168063], 168063) = 168063
```

`/proc/<pid>/fd` confirmed `166 → t-0/00000000000000000000.log`, `973 → ...9528.log`,
`974 → ...19000.log`, `975 → ...28472.log`, and fd 170 was the consumer's socket.

- **25 `sendfile` calls moved 3,299,463 bytes.** That is exactly the sum of the four segment
  files (1,047,944 + 1,041,728 + 1,041,728 + 168,063).
- One thread (48636) made every call. I assume it is a network processor thread; I did not
  check its name.
- Each fetch covered one segment. The requested count (1,047,944) is the rest of the segment,
  because `LogSegment.read` caps a read at the segment end and the consumer's
  `max.partition.fetch.bytes` is 1 MiB.
- The non-blocking socket accepted 229,236 bytes and then 130,992 per call. The broker sets
  `socket.send.buffer.bytes = 102400`. The exact chunk sizes come from the kernel and I did
  not investigate them.
- No `read`/`pread64` calls on the segment fds appeared. The only `read`s were small reads of
  request bytes from sockets.

## 4. Replication: ISR, high watermark, leader epoch

Each partition has one **leader** and some **followers**. Followers run
`ReplicaFetcherThread`s that send ordinary Fetch requests to the leader with
`FetchIsolation.LOG_END`. A follower's fetch offset tells the leader how far that follower has
copied, so no separate ack message is needed (`Partition.updateFollowerFetchState`,
`core/.../cluster/Partition.scala:769`).

**ISR (in-sync replicas)** is the set of replicas that are caught up. A follower leaves the ISR
if it has not caught up to the leader's log end within `replica.lag.time.max.ms` (30,000 in the
config dump) (`getOutOfSyncReplicas`, `Partition.scala:1158`, using
`isFollowerOutOfSync` at `:1136`). The leader does not change the ISR itself. It sends
an `AlterPartition` request to the controller. While that is in flight, it uses the "maximal"
ISR (current ISR plus the replicas being added) to be safe (KIP-497, comment at `:1007`).

The **high watermark (HW)** is the smallest log end offset among the ISR. Consumers
cannot read past it. `maybeIncrementLeaderHW` (`Partition.scala:1013`):

```scala
var newHighWatermark = leaderLogEndOffset
remoteReplicasMap.forEach { (_, replica) =>
  ...
  if (replicaState.logEndOffsetMetadata.messageOffset < newHighWatermark.messageOffset &&
      (partitionState.maximalIsr.contains(replica.brokerId) || shouldWaitForReplicaToJoinIsr))
    newHighWatermark = replicaState.logEndOffsetMetadata
}
```

It refuses to move at all if the ISR is smaller than `min.insync.replicas` (`isUnderMinIsr`). An
`acks=all` produce completes when `leaderLog.highWatermark >= requiredOffset`
(`checkEnoughReplicasReachOffset`, `:949`). If the ISR is already too small when the request
arrives, `appendRecordsToLeader` rejects it before writing anything (`NotEnoughReplicasException`,
`:1237`).

**Kafka does not fsync each write.** The broker config shows
`log.flush.interval.messages = 9223372036854775807` and `log.flush.interval.ms = null`. Data
is durable because it is in several brokers' page caches, not because it reached one disk.

```mermaid
sequenceDiagram
    participant P as Producer (acks=all)
    participant L as Leader (LEO, HW)
    participant F1 as Follower 1
    participant F2 as Follower 2
    P->>L: Produce batch, offsets 100-149
    L->>L: append, LEO=150, HW still 100
    L->>L: park request in DelayedProduce purgatory
    F1->>L: Fetch(fetchOffset=100)
    L-->>F1: records 100-149
    F2->>L: Fetch(fetchOffset=100)
    L-->>F2: records 100-149
    F1->>L: Fetch(fetchOffset=150) means "I have up to 149"
    F2->>L: Fetch(fetchOffset=150)
    L->>L: min LEO over ISR = 150, so HW=150
    L-->>P: ProduceResponse(baseOffset=100)
    Note over L,F2: followers learn the new HW in the next fetch response
```

### Leader epochs: deciding where to truncate

The HW alone is not enough to make logs agree after a leader change. A follower that restarts
used to truncate to its own (possibly stale) HW, and that could lose or diverge data (KIP-101,
from the docs). Kafka now numbers each leadership term with a **leader epoch**. The leader
stamps the epoch into every batch it appends (the `PartitionLeaderEpoch` field that the CRC
skips). Each replica keeps a `LeaderEpochFileCache`: "Leader Epoch = epoch assigned to each
leader by the controller. Offset = offset of the first message in each epoch"
(`storage/.../epoch/LeaderEpochFileCache.java:32`). `UnifiedLog.append` calls
`assignEpochStartOffset(batch.partitionLeaderEpoch(), batch.baseOffset())` when an epoch
appears for the first time (`UnifiedLog.java:1229`).

A follower includes `lastFetchedEpoch` in its fetch. If its log has diverged, the leader replies
with a `divergingEpoch` (epoch, end offset), using `endOffsetFor` (`LeaderEpochFileCache.java:284`),
and the follower truncates to that point (`Partition.scala:1292-1395`, `AbstractFetcherThread.scala:289`).

### Experiment: the leader epoch on a broker restart

With one broker, the ISR is always `[1]`, so there are no ISR changes to watch. I did not
start a second broker because a second JVM would have needed about 500 MB more RAM on a shared
2 GB VM. The ISR and HW part above is from the source only. I could watch the leader epoch:

```
$ cat t-0/leader-epoch-checkpoint      # before (after retention moved the start, section 7)
0
1
0 9528
```
I restarted the broker and produced 100 records:

```
$ cat t-0/leader-epoch-checkpoint
0
2
0 9528
2 30000

baseOffset: 29952  partitionLeaderEpoch: 0
baseOffset: 30000  partitionLeaderEpoch: 2
```
and `state-change.log` shows why the epoch went up by 2:

```
Follower t-0 starts at leader epoch 1 from offset 30000 ... Current leader is -1. Previous leader Some(1) and previous leader epoch was 0.
Leader t-0 ... starts at leader epoch 2 from offset 30000 with partition epoch 2, high watermark 30000, ISR [1]
```
During controlled shutdown the controller moved the partition to epoch 1 with **no leader**.
After the restart, epoch 2 began with broker 1 as leader at offset 30,000. Epoch 1 has no
entry in the checkpoint because nobody appended anything in it. The HW is checkpointed too:
`replication-offset-checkpoint` had `t 0 30100` after the 100 new records.

## 5. Consumer groups and committed offsets

Consumers that share a `group.id` split the partitions between them. Each partition goes to
exactly one member. The group's state lives on a **group coordinator**, which is the leader of
one partition of the internal topic `__consumer_offsets` (50 partitions by default). The
partition is chosen by hashing the group id:

```java
return Utils.abs(groupId.hashCode()) % numPartitions;
```
(`group-coordinator/.../GroupCoordinatorService.java:464`)

A commit is a record in that partition, with key (group, topic, partition) and value (offset,
leader epoch, metadata). `__consumer_offsets` is a compacted topic, so only the latest commit
per key is kept long term. Since Kafka 4.0 there are two rebalance protocols: the "classic" one
(the client leader computes the assignment) and the KIP-848 "consumer" protocol, where the
coordinator computes assignments and members heartbeat to get them
(`GroupMetadataManager.consumerGroupHeartbeat`, `:5744`). The broker config showed
`group.coordinator.rebalance.protocols = [classic, consumer, streams]`.

### Experiment: offsets and the offsets topic

A console consumer in group `g1` read 12,000 of the 30,000 records:

```
GROUP  TOPIC  PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
g1     t      0          12000           30000           18000
```

Only one of the 50 `__consumer_offsets-*` directories had any data: `__consumer_offsets-42`.
Java's `"g1".hashCode()` is 103 × 31 + 49 = 3242, and 3242 % 50 = 42. Decoded with
`kafka-dump-log.sh --offsets-decoder`:

```
offset: 1 key: {"type":"2","data":{"group":"g1"}} payload: {..."protocolType":"consumer","generation":1,"protocol":"range",...}
offset: 2 key: {"type":"1","data":{"group":"g1","topic":"t","partition":0}}
          payload: {"version":"4","data":{"offset":12000,"leaderEpoch":-1,"metadata":"","commitTimestamp":1793729409629,...}}
offset: 3 key: {"type":"2","data":{"group":"g1"}} payload: {..."generation":2,...,"members":[]}
```

The group membership changes (records of type 2) and the offset commit (type 1) are ordinary
records in an ordinary log.

Then two console consumers with `group.protocol=consumer` (KIP-848) on a 3-partition topic:

```
GROUP  COORDINATOR (ID)      ASSIGNMENT-STRATEGY  STATE   #MEMBERS
g848   localhost:19092 (1)   uniform              Stable  2

CONSUMER-ID             CLIENT-ID  #PARTITIONS  CURRENT-EPOCH  CURRENT-ASSIGNMENT  TARGET-ASSIGNMENT
xoJm2tNLQJyPFO4f0AmiFQ  c1         1            3              p3:2                p3:2
xX14ltdhRLuuObKjvgNVTw  c2         2            3              p3:0,1              p3:0,1
```

The coordinator's server-side `uniform` assignor gave one member 1 partition and the other 2.
Each member has an assignment epoch (3). This is the new protocol's replacement for the old
stop-the-world JoinGroup/SyncGroup.

## 6. KRaft: metadata as a Raft log instead of ZooKeeper

Before KRaft, a cluster stored topics, partition leaders and ISRs in ZooKeeper, and one broker
acted as controller and pushed changes to the others. Kafka 4.0 removed ZooKeeper mode (release
notes). In the `core/src/main` I read, only `kafka/tools/TestRaftServer.scala` still contains
the word.

Now a few **controller** nodes form a Raft quorum. Its replicated log is the single-partition
topic `__cluster_metadata`. The header comment of `raft/.../KafkaRaftClient.java:129` calls it

> a Kafkaesque version of the Raft protocol. Leader election is more or less pure Raft, but
> replication is driven by replica fetching and we use Kafka's log reconciliation protocol to
> truncate the log to a common point following each leader election.

So it reuses the same pieces as partition replication: followers *pull* with Fetch, and
truncation uses epochs. It adds Vote, BeginQuorumEpoch, EndQuorumEpoch and FetchSnapshot.

The Raft leader runs the **active controller**, `QuorumController`
(`metadata/.../controller/QuorumController.java:177`): "The QuorumController is
single-threaded. A single event handler thread performs most operations. This avoids the need
for complex locking." Each operation's future completes only once its records are committed
to the metadata log. Brokers are Raft **observers**. They fetch the metadata log, replay it
into an in-memory `MetadataImage` (`metadata/.../image/loader/MetadataLoader.java`), and
apply the changes (become leader for t-0, new config ...). When nothing changes, the active
controller still appends a `NoOpRecord` every `metadata.max.idle.interval.ms`, default 500
(`raft/.../MetadataLogConfig.java:76`). Those records keep the high watermark moving and show
that the controller is alive.

```mermaid
flowchart TD
    AC["Active controller = Raft leader<br/>QuorumController, one event thread"]
    AC -- "append TopicRecord, PartitionRecord,<br/>PartitionChangeRecord, NoOpRecord" --> LOG[("__cluster_metadata-0<br/>segments + .checkpoint snapshots")]
    LOG -- "voters fetch<br/>(Raft replication)" --> SC["Standby controllers (voters)<br/>replay the log, ready to take over"]
    LOG -- "observers fetch<br/>the same log" --> BR["Brokers (observers)<br/>MetadataLoader builds a MetadataImage<br/>and applies changes"]
    BR -. "AlterPartition (ISR change),<br/>BrokerHeartbeat" .-> AC
```

### Experiment: reading the metadata log

The node was formatted with `kafka-storage.sh format --standalone` (a dynamic quorum with one
voter). The broker refused to format when `controller.quorum.voters` was also set: "You cannot
specify controller.quorum.voters and format the node with --initial-controllers or
--standalone". I switched to `controller.quorum.bootstrap.servers`.

```
$ cat __cluster_metadata-0/quorum-state
{"leaderId":1,"leaderEpoch":1,"votedId":-1,"votedDirectoryId":"AAAAAAAAAAAAAAAAAAAAAA","data_version":1}

$ kafka-dump-log.sh --cluster-metadata-decoder --files __cluster_metadata-0/00000000000000000000.log
    967 NO_OP_RECORD
     53 PARTITION_RECORD
      7 CONFIG_RECORD
      6 FEATURE_LEVEL_RECORD
      4 TOPIC_RECORD
      2 BROKER_REGISTRATION_CHANGE_RECORD
      1 REGISTER_CONTROLLER_RECORD / REGISTER_BROKER_RECORD / PRODUCER_IDS_RECORD / BEGIN_/END_TRANSACTION_RECORD
```

At dump time there were 4 topics (`t`, `perf`, `small`, `__consumer_offsets`), so 4
`TopicRecord`s, and 1 + 1 + 1 + 50 = 53 partitions, so 53 `PartitionRecord`s. The 967 no-op
records match the uptime: the broker had run for about 8 minutes, and 8 × 60 s / 0.5 s = 960.
The cluster's entire metadata was a 75,377-byte log.

## 7. Retention and compaction

`cleanup.policy` decides how old data goes away. Both policies work on **closed segments
only**. The active segment is never deleted or cleaned.

**Delete (default)**. A scheduler thread runs `UnifiedLog.deleteOldSegments`
(`UnifiedLog.java:1981`) every `log.retention.check.interval.ms` (300,000 in the config dump).
It deletes whole segments from the oldest end: those before the log start offset, those
over `retention.bytes` (`:2049`), and those older than `retention.ms` by their *largest
timestamp* (`:2016`). The size rule only deletes a segment if the log stays at or above the
limit afterwards:

```java
final AtomicLong diff = new AtomicLong(logSize - retentionSize);
...
boolean delete = diff.get() - segmentSize >= 0;
```
(`UnifiedLog.java:2053-2058`)

Deleted segments are first renamed to `*.deleted` and removed later (`file.delete.delay.ms`).

**Compact**. The `LogCleaner` threads keep only the latest record for each key. `Cleaner.doClean`
(`Cleaner.java:159`) first builds an offset map, key hash → latest offset, over the dirty part
of the log (`buildOffsetMap`, `:714`). The map is a `SkimpyOffsetMap`: "This hash table uses a
cryptographically secure hash of the key as a proxy for the key" (`SkimpyOffsetMap.java:29`),
MD5 by default (`CleanerConfig.java:37`), with a 128 MiB dedupe buffer
(`log.cleaner.dedupe.buffer.size`). Then it copies each segment into a `.cleaned` file and keeps
a record only if its offset is ≥ the map's offset for that key (`shouldRetainRecord`, `:571`).
Tombstones (null values) are kept until `deleteHorizonMs` and then dropped. Cleaned segments
keep their original offsets, so the offsets now have gaps. The batch format comment notes that v2
"preserves the first and last offset/sequence numbers from the original batch when the log is
cleaned", so producer state survives cleaning.

```mermaid
flowchart TD
    subgraph before["cmp-0 before cleaning: 27,921 records in 3 closed segments + active"]
        s0["seg 0: 1,033,031 B<br/>keys 0..99 repeated"]
        s1["seg 9233: 1,045,406 B"]
        s2["seg 18577: 1,045,396 B"]
        sa["active seg 27921: 232,632 B<br/>(never cleaned)"]
    end
    s0 --> map["1. buildOffsetMap:<br/>MD5(key) → latest offset,<br/>100 distinct keys"]
    s1 --> map
    s2 --> map
    map --> copy["2. Recopy each segment, keep a record<br/>only if offset ≥ map[key]"]
    copy --> after["After: seg 0 = 0 B, seg 9233 = 0 B,<br/>seg 18577 = 11,233 B (100 records)<br/>old files renamed *.deleted"]
```

### Experiment: retention by size

Topic `t` had 3,299,463 bytes in 4 segments. I set `retention.bytes=1500000` at 18:11:11.
The code predicts: diff = 1,799,463. Segment 0 (1,047,944) fits, leaving diff 751,519. Segment
9528 (1,041,728) does not. So exactly one segment goes, and the log stays above the limit. At
the next retention check:

```
[18:12:56,566] Deleting segment LogSegment(baseOffset=0, size=1047944, ...) due to log retention
size 1500000 breach. Log size after deletion will be 2251519.
```

The partition then held 2,251,519 bytes, 50% over the "limit". Retention is a lower bound on
what Kafka keeps, measured in whole segments, so `segment.bytes` sets how precise it is.
`leader-epoch-checkpoint` was also rewritten from `0 0` to `0 9528`, the new log start.

### Experiment: compaction

Topic `cmp`: `cleanup.policy=compact`, `min.cleanable.dirty.ratio=0.01`, 30,000 records
with keys cycling through 100 values (`--key-distribution range --record-key-range 100`).
Four seconds later the cleaner ran (`log.cleaner.backoff.ms = 15000`):

```
Cleaner 0: Building offset map for log cmp-0 for 3 segments in offset range [0, 27921).
Log cleaner thread 0 cleaned log cmp-0 (dirty section = [0, 27921])
	3.0 MB of log processed in 0.2 seconds (18.3 MB/sec).
	Indexed 3.0 MB in 0.1 seconds (29.2 Mb/sec, 62.6% of total time)
	Cleaned 3.0 MB in 0.1 seconds (48.8 Mb/sec, 37.4% of total time)
	Start size: 3.0 MB (27,921 messages)
	End size: 0.0 MB (100 messages)
	99.6% size reduction (99.6% fewer messages)
```

The files afterwards: segments 0 and 9233 became 0-byte `.log` files, segment 18577 shrank
from 1,045,396 to 11,233 bytes (100 records), and the old files stayed around as `*.deleted`
for a minute. The 2,079 records in the active segment were not touched.

## Things that make Kafka special

- **The disk format is the wire format.** A batch is built once by the producer, compressed
  once, stored as is, and sent to consumers as is. That is what makes `sendfile` possible: in
  my test 25 syscalls sent 3.3 MB with no reads into the JVM.
- **Sparse, mmapped indexes.** One 8-byte entry per ~4 KB of log (199 entries for 1 MB in the
  test) keeps indexes tiny and in RAM. The search starts in a "warm" tail section so recent
  lookups touch only hot pages.
- **Batching everywhere.** Bigger producer batches gave 4× the throughput and *lower* latency
  on this overloaded VM (40k → 159k records/s, p50 1.5 s → 7 ms).
- **Replication = fetching.** Followers are consumers with `LOG_END` isolation. The HW and ISR
  come from fetch offsets, and leader epochs stamped into batch headers decide truncation.
  Durability comes from replicas, not fsync (the flush interval defaults to `Long.MAX_VALUE`).
- **Everything is a log, including Kafka's own state.** Consumer offsets are records in
  `__consumer_offsets`, and cluster metadata is records in `__cluster_metadata`, replicated by
  a Kafka-flavoured Raft. With nothing happening, the controller still writes a no-op record
  every 500 ms.
- **Retention is coarse on purpose.** It deletes whole segments only, which costs nothing per
  record. Compaction turns a topic into a "latest value per key" table without changing offsets.
- **Alternative: Redpanda** (from its docs, not tested here) speaks the Kafka protocol but is
  written in C++ on the Seastar thread-per-core framework. Each core owns its partitions and
  memory with no locks, and each partition is its own Raft group. Kafka is the opposite: one
  JVM with shared thread pools, relying on the OS page cache.

## Where to start reading

1. `storage/src/main/java/org/apache/kafka/storage/internals/log/LogSegment.java`: `append`
   (`:250`), `translateOffset` (`:398`), `read` (`:435`), `shouldRoll` (`:167`). It is short and
   shows the whole on-disk model.
2. `.../log/OffsetIndex.java`, `TimeIndex.java`, `AbstractIndex.java` (warm-section comment,
   `:314-385`).
3. `.../log/UnifiedLog.java`: `append` (`:1128`), `read` (`:1663`), `deleteOldSegments`
   (`:1981`), `maybeRoll` (`:2166`).
4. `clients/src/main/java/org/apache/kafka/common/record/internal/DefaultRecordBatch.java`
   (format comment) and `FileRecords.writeTo` (`:334`), then
   `clients/.../network/PlaintextTransportLayer.java:219`.
5. `clients/.../producer/internals/RecordAccumulator.java` (`append` `:285`, `batchReady`
   `:714`) and `Sender.java` (`sendProducerData` `:380`).
6. `core/src/main/scala/kafka/cluster/Partition.scala`: `maybeIncrementLeaderHW` (`:1013`),
   `checkEnoughReplicasReachOffset` (`:949`), `getOutOfSyncReplicas` (`:1158`); then
   `core/.../server/ReplicaManager.scala` (`appendRecords` `:638`, `fetchMessages` `:1665`).
7. `raft/src/main/java/org/apache/kafka/raft/KafkaRaftClient.java` (header comment) and
   `metadata/.../controller/QuorumController.java`.
8. `.../log/Cleaner.java` (`doClean` `:159`, `shouldRetainRecord` `:571`).
9. Try it (Java 17+, about 550 MB RSS for the broker with a 384 MB heap):
   ```bash
   tar xzf kafka_2.13-4.4.0.tgz && cd kafka_2.13-4.4.0
   bin/kafka-storage.sh format -t $(bin/kafka-storage.sh random-uuid) -c server.properties --standalone
   KAFKA_HEAP_OPTS="-Xmx384m -Xms384m" bin/kafka-server-start.sh server.properties
   bin/kafka-topics.sh --bootstrap-server localhost:9092 --create --topic t --config segment.bytes=1048576
   bin/kafka-producer-perf-test.sh --bootstrap-server localhost:9092 --topic t --num-records 300000 \
       --record-size 100 --throughput -1 --print-metrics --command-property linger.ms=20 batch.size=65536
   bin/kafka-dump-log.sh --files /tmp/data/t-0/00000000000000000000.log | head
   bin/kafka-dump-log.sh --files /tmp/data/t-0/00000000000000000000.index | head
   bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group g1
   sudo strace -f -p $(pgrep -f kafka.Kafka) -e trace=sendfile
   bin/kafka-dump-log.sh --cluster-metadata-decoder --files /tmp/data/__cluster_metadata-0/*.log
   ```

---

[← 16. Raft and etcd](16-raft-etcd.md) · [Index](README.md) · [18. Proxies →](18-proxies-nginx-envoy-quic.md)

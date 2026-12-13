# FoundationDB: an unbundled transactional key-value store

Source read: `apple/foundationdb` at `1678338` (2026-11-03, `main`, `project(foundationdb VERSION 8.0.0)`),
blobless sparse clone of `fdbserver/`, `flow/`, `fdbrpc/`, `fdbclient/`, `design/` and the Sphinx docs.
For the old actor compiler I also read tag `7.3.77` (`flow/actorcompiler/*.cs`, `fdbserver/*.actor.cpp`),
because `main` deleted it (see section 5).
Experiments: the official **7.3.77** release `.deb` packages from GitHub
(`foundationdb-server_7.3.77-1_amd64.deb` and `foundationdb-clients_7.3.77-1_amd64.deb`, sha256 checked
against the release `.sha256` files). I did not install them system-wide. I unpacked them with
`dpkg-deb -x` into `/tmp` and ran `fdbserver` by hand as a supervised service: one process, data and
logs in `/tmp`, `configure new single ssd`. Clients: `fdbcli` 7.3.77 and the Python binding
`foundationdb==7.3.79` from pip (API version 730) on Python 3.11. I also ran the release
`fdbserver -r simulation` on a small test file, and compiled the 7.3.77 actor compiler with Mono
6.8 (`mono-mcs` from apt, purged afterwards) to look at its output. The VM has 1 CPU shared with other
jobs, so throughput numbers are noisy. The binary I ran (7.3) is older than the source I read (8.0
`main`). The architecture is the same. The source layout and the actor syntax differ, and I say where.

## What it is

FoundationDB (FDB) is a distributed, ordered key-value store with ACID transactions. Keys and
values are byte strings. Keys are kept in sorted order, so range reads are cheap. A transaction can
read and write any keys anywhere in the cluster. It sees one snapshot of the whole database, and it
commits all or nothing with **strict serializability**: the result is as if transactions ran one
at a time, in an order that respects real time.

It has no SQL, no indexes, no documents. That is on purpose. FDB gives you a small, very strong
core, and everything else (tables, indexes, documents, queues) is a **layer**: a library that maps
a richer data model onto sorted keys and uses transactions to keep it consistent. Apple's
CloudKit and Snowflake's metadata store are built this way, according to the FDB paper (SIGMOD
2021, "FoundationDB: A Distributed Unbundled Transactional Key Value Store"). I did not check those
deployments myself.

Three ideas make FDB worth studying:

1. **Unbundling.** A classic database does logging, locking, versioning and storage in one server
   process. FDB splits those jobs into separate roles: one hands out versions, some check
   conflicts, some keep the log, some store data. Each role scales on its own and can be restarted
   on its own.
2. **Optimistic concurrency with a 5-second window.** No locks. A transaction reads at a snapshot
   version, buffers its writes on the client, and at commit a **resolver** checks whether anything
   it read was overwritten in the meantime. If so, the commit fails with error 1020 and the client
   retries.
3. **Deterministic simulation from day one.** The whole cluster, with its network, disks and
   clocks, can run inside one single-threaded process with a seeded random generator. FDB did this
   around 2010, years before the idea had a name. [04-tigerbeetle-dst.md](04-tigerbeetle-dst.md)
   explains deterministic simulation testing (DST) in general. Section 6 here covers what FDB did
   first and what it does differently.

Analogy: a bank with a single ticket printer. Everyone who wants to change something takes a
numbered ticket (a **version**). Clerks (the resolvers) check each ticket against a short memory of
what changed recently: "you read account 7 at ticket 100, but ticket 105 changed account 7, so
your request is void, take a new ticket". The clerks remember only the last 5 seconds of tickets.
That is why FDB transactions cannot live longer than 5 seconds.

```mermaid
flowchart TD
    client["Client library libfdb_c<br/>buffers writes, tracks read and write conflict ranges"]
    subgraph control["Control plane"]
        coord[("Coordinators<br/>small Paxos-like registers on disk")]
        cc["Cluster controller<br/>elected leader, recruits all roles"]
        rk["Ratekeeper<br/>sets the transaction start rate"]
        dd["Data distributor<br/>moves shards between storage servers"]
    end
    subgraph txn["Transaction system, rebuilt on every recovery"]
        master["Master / sequencer<br/>hands out commit versions"]
        grv["GRV proxies<br/>hand out read versions"]
        cp["Commit proxies<br/>batch commits"]
        res["Resolvers<br/>conflict check, each owns a key range"]
        tlog[("Transaction logs<br/>durable, replicated log")]
    end
    ss[("Storage servers<br/>MVCC window in memory plus a B-tree or LSM on disk")]
    coord --- cc
    cc --> master
    cc --> rk
    cc --> dd
    client -- "get read version" --> grv
    client -- "commit" --> cp
    client -- "reads at a version" --> ss
    grv --> master
    rk -. "rate" .-> grv
    cp -- "get commit version" --> master
    cp -- "conflict check" --> res
    cp -- "push mutations" --> tlog
    tlog -- "storage servers pull" --> ss
```

My single-process cluster runs every one of these roles in one OS process. `status json` listed
them:

```
['master', 'cluster_controller', 'data_distributor', 'ratekeeper', 'consistency_scan',
 'coordinator', 'commit_proxy', 'grv_proxy', 'log', 'storage', 'resolver']
```

## 1. The unbundled architecture: who does what

**The idea.** The roles split into two groups.

| Role | State | Count in a real cluster | Job |
|---|---|---|---|
| Coordinators | tiny, on disk | 3, 5 or more (odd) | Hold the "cluster state" register, elect the cluster controller |
| Cluster controller | none | 1 (elected) | Watches processes, recruits all other roles, triggers recovery |
| Master (sequencer) | none | 1 | Hands out commit versions in order |
| GRV proxies | none | a few | Answer "give me a read version" |
| Commit proxies | none | a few to dozens | Batch commits, call resolvers, push to logs, reply |
| Resolvers | 5 s of write history, in memory | 1 to a few | Detect read-write conflicts for their key range |
| Transaction logs (TLogs) | durable log on disk | a few, replicated | Make commits durable, then feed storage servers |
| Storage servers | the data | many | Serve reads at a version, apply the log |
| Ratekeeper, data distributor | none | 1 each | Admission control, shard placement |

The first group (master, proxies, resolvers, TLogs) is the **transaction system**. Except for the
log data on the TLogs it is stateless, and it is thrown away and rebuilt on every recovery
(section 4). Storage servers and coordinators live on across recoveries.

Evidence from the source (`main`, the layout changed in 8.0: one directory per role):

- The cluster controller recruits everything. `clusterWatchDatabase`
  (`fdbserver/clustercontroller/ClusterController.cpp:732`) recruits a master, and
  `clusterRecoveryCore` (`fdbserver/clustercontroller/ClusterRecovery.cpp:1704`) runs the
  recovery state machine. It moved out of the master in 7.x, which is why trace events are still
  named `MasterRecoveryState` (`design/recovery-internals.md`: "it breaks existing tooling scripts").
- Coordinators store a **generation register**. `GenerationRegVal { UniqueGeneration readGen,
  writeGen; ...}` (`fdbserver/coordinator/Coordination.cpp:65`). A read raises `readGen`
  (`:107`). A write succeeds only `if (v.readGen <= wrq.gen && v.writeGen < wrq.gen)` (`:130`).
  This is a single-register Paxos (close to Disk Paxos). It is used only to store who the current
  transaction system is, not for each commit. Compare that with Raft in
  [16-raft-etcd.md](16-raft-etcd.md), where every write goes through consensus.
- The storage engines live in `fdbserver/kvstore/`. `ssd-2` (the default I got) is SQLite's B-tree
  (`KeyValueStoreSQLite.cpp`, see [02-sqlite.md](02-sqlite.md)). `ssd-redwood-1` is FDB's own
  versioned B+tree (`VersionedBTree.cpp`). `ssd-rocksdb-v1` and `ssd-sharded-rocksdb` use RocksDB
  (see [08-lsm-trees.md](08-lsm-trees.md)).
- Ratekeeper watches queue sizes on storage servers and logs. It slows down transaction starts
  when, for example, a storage server has more than `TARGET_BYTES_PER_STORAGE_SERVER` (1000e6,
  `fdbserver/core/ServerKnobs.cpp:1083`) of mutations it has not made durable yet. GRV proxies ask
  it for a rate in `getRate` (`fdbserver/grvproxy/GrvProxyServer.cpp:418`).

Why split it like this? Each job has a different bottleneck. Version handout is one counter and
one CPU. Conflict checking is CPU and memory. Logging is fsync. Storage is disk and cache. With
separate roles you add more of whichever one is short. Commits never wait on storage servers: a
commit is done once the logs have it on disk. Storage servers catch up from the logs a few
milliseconds later. That also means the read path and the write path share almost nothing.

**Experiment: `fdbcli status details`** on the one-process cluster (trimmed):

```
Configuration:
  Redundancy mode        - single
  Storage engine         - ssd-2
  Log engine             - ssd-2
  Coordinators           - 1
  Desired Commit Proxies - 3
  Desired GRV Proxies    - 1
  Desired Resolvers      - 1
  Desired Logs           - 3
  Usable Regions         - 1

Cluster:
  FoundationDB processes - 1
  Memory availability    - 1.2 GB per process on machine with least available
                           >>>>> (WARNING: 4.0 GB recommended) <<<<<
  Fault Tolerance        - 0 machines

Workload:
  Read rate              - 25 Hz
  Write rate             - 8 Hz
  Transactions started   - 11 Hz
  Transactions committed - 3 Hz
  Conflict rate          - 1 Hz

Process performance details:
  127.0.0.1:4689         (  1% cpu; 57% machine; 0.000 Gbps;  6% disk IO; 0.1 GB / 1.2 GB RAM  )

Coordination servers:
  127.0.0.1:4689  (reachable)
```

"Desired" is what the configuration asks for. What it actually got shows up in the recovery trace
event: `CommitProxies="1" GrvProxies="1" TLogs="1" Resolvers="1"`. With only one process, the
cluster controller recruited one of each. Even an idle cluster has traffic (11 transactions
started per second). Those are system jobs: ratekeeper, data distribution, and the timekeeper
that writes a version-to-wall-clock mapping.

## 2. A transaction from start to commit

**The idea.** The client does most of the work. It talks to the cluster three times:

1. **Get a read version (GRV).** A GRV proxy returns the newest version that is known to be
   committed. Every read in the transaction uses that version, so the transaction sees one
   consistent snapshot.
2. **Read** directly from storage servers, at that version. The client records each key or range
   it read as a **read conflict range**. Writes stay in a client buffer. They are not sent anywhere
   yet, and each write adds a **write conflict range**.
3. **Commit.** The client sends read version + read conflict ranges + write conflict ranges +
   mutations to a commit proxy. The proxy gets a commit version from the master, asks the
   resolvers whether any read range was written by someone else after the read version, pushes the
   surviving mutations to the TLogs, waits for fsync, and replies.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as GRV proxy
    participant M as Master
    participant S as Storage server
    participant P as Commit proxy
    participant R as Resolver
    participant L as TLogs
    C->>G: GetReadVersion (batched)
    G->>M: getLiveCommittedVersion
    G->>L: confirmEpochLive (no newer generation?)
    G-->>C: read version rv
    C->>S: get(key) at rv
    S-->>C: value, client records read conflict range
    Note over C: writes buffered on the client, write conflict ranges recorded
    C->>P: commit(rv, read ranges, write ranges, mutations)
    Note over P: waits up to the batch window, then handles the batch as one unit
    P->>M: GetCommitVersion
    M-->>P: version cv and prevVersion
    P->>R: ResolveTransactionBatch(prevVersion, cv, all txns)
    R-->>P: committed or conflict or too old, per txn
    P->>L: push mutations at cv
    L-->>P: durable after fsync
    P-->>C: committed at cv, or error 1020
    L-->>S: storage servers pull and apply the log
```

Evidence from the source:

- The client adds a read conflict range on every non-snapshot read:
  `if (!snapshot) tr.transaction.read_conflict_ranges.push_back(tr.arena, singleKeyRange(key,
  tr.arena));` (`fdbclient/NativeAPI.cpp:3568`).
- A transaction with no writes never contacts the cluster at commit: "if this is a read-only
  transaction return immediately" (`NativeAPI.cpp:4745`).
- The GRV proxy builds its answer in `getLiveCommittedVersion` (`GrvProxyServer.cpp:739`). It asks
  the master (`:762`) and also calls `logSystem->confirmEpochLive` (`:709`). That second call is
  what makes reads strictly serializable: it checks with the TLogs that no newer transaction
  system has taken over, so the version cannot be stale.
- The commit proxy pipeline is `commitBatchImpl` (`fdbserver/commitproxy/CommitProxyServer.cpp:2150`),
  which spells out its own phases in comments: "Phase 1: Pre-resolution processing" (`:2167`),
  "Phase 2: Resolution (waiting on the network; pipelined)" (`:2176`), "Phase 3: Post-resolution"
  (`:2180`), "Phase 4: Logging" (`:2185`), "Phase 5: Replies" (`:2189`).
- Batching is adaptive. `commitBatcher` (`:234`) collects requests for `commitBatchInterval`,
  which is kept between `COMMIT_TRANSACTION_BATCH_INTERVAL_MIN` = 0.001 s and `_MAX` = 0.020 s
  (`ServerKnobs.cpp:868-869`) and tracks a fraction of recent commit latency (`:2133-2138`).
- The master's `getVersion` (`fdbserver/sequencer/masterserver.cpp:74`) makes versions follow
  wall-clock time at about `VERSIONS_PER_SECOND` = 1e6 (`ServerKnobs.cpp:151`):
  `toAdd = max(1, min(MAX_READ_TRANSACTION_LIFE_VERSIONS, VERSIONS_PER_SECOND * (t1 -
  lastVersionTime)))` (`masterserver.cpp:116-120`). So a version is roughly "microseconds", and
  the master never jumps more than 5 seconds' worth in one step.
- Each reply carries `prevVersion` as well as `version`. Resolvers and TLogs process batches
  strictly in version order by waiting for `prevVersion`: `co_await versionReady(..., req.prevVersion)`
  (`fdbserver/resolver/Resolver.cpp:313`) and `co_await logData->version.whenAtLeast(req.prevVersion)`
  (`fdbserver/tlog/TLogServer.cpp:2923`). The chain of (prevVersion, version) pairs is how many
  proxies produce one total order without talking to each other.
- If the cluster is idle, a proxy still commits an empty batch at least every
  `MAX_COMMIT_BATCH_INTERVAL` = 2.0 s (`ServerKnobs.cpp:164`): "so that versions always advance
  smoothly". The 1007 experiment in section 3 shows this.

**Experiment: latency of small transactions.** One Python thread ran 1000 transactions in a
row. Each got a read version, read one key, wrote one 16-byte value and committed
(`scripts/latency.py`). Times are as seen by the client:

```
N=1000 sequential small transactions (1 read + 1 write of 16 bytes)
get_read_version: p50 0.24 ms  p90 0.31 ms  p99 0.87 ms  mean 0.26 ms
read 1 key      : p50 0.13 ms  p90 0.17 ms  p99 0.44 ms  mean 0.14 ms
commit          : p50 1.50 ms  p90 1.83 ms  p99 2.35 ms  mean 1.56 ms
whole txn       : p50 1.89 ms  p90 2.27 ms  p99 3.27 ms  mean 1.97 ms
commit of read-only txn: p50 0.02 ms  p90 0.03 ms  p99 0.06 ms  mean 0.02 ms
```

A first run with N=500 gave GRV p50 0.31 ms and commit p50 1.62 ms. The server's own view, from
`status json` after a third run: commit proxy `commit_latency_statistics` median 1.09 ms,
`commit_batching_window_size` median 0.001 s, and storage `read_latency_statistics` median 40 µs.
My reading of these numbers (an inference, not a breakdown I measured): about 1 ms of each
sequential commit is the proxy's minimum batching window, and the rest is the resolver call, the
TLog write with fsync, and the round trip. A read-only commit costs 20 µs because it never leaves
the client.

```mermaid
xychart-beta
    title "Client p50 latency (ms), 1000 sequential small txns"
    x-axis ["read version", "read 1 key", "commit 1 write", "read-only commit", "whole txn"]
    y-axis "milliseconds" 0 --> 2
    bar [0.24, 0.13, 1.50, 0.02, 1.89]
```

**Experiment: batching.** The same client kept C commits in flight at once for 3 seconds
(blind writes to different keys, so no conflicts):

| commits in flight | run 1 commits/s | run 2 commits/s |
|---|---|---|
| 1 | 485 | 675 |
| 10 | 5,062 | 4,903 |
| 100 | 21,913 | 23,519 |

With 100 in flight, throughput is 35-45x higher than one at a time, on a single shared CPU. The
commit proxy's `ProxyMetrics` trace event during that phase showed `TxnCommitIn="9100.66"` and
`CommitBatchIn="454.383"` per second for one proxy: about 20 transactions per batch. One master
round trip, one resolver call and one log fsync are shared by the whole batch.

```mermaid
xychart-beta
    title "Commits per second vs commits in flight (run 2), 1-CPU VM"
    x-axis ["1 in flight", "10 in flight", "100 in flight"]
    y-axis "commits per second" 0 --> 25000
    bar [675, 4903, 23519]
```

## 3. Optimistic concurrency: conflict ranges, the resolver, and the 5-second limit

**The idea.** A resolver keeps, for its share of the key space, a map from key ranges to "the
last version at which this range was written". It keeps only the last 5 seconds of history. For
each transaction in a batch, in order:

1. If the transaction's read version is older than the oldest version still in the history, the
   resolver cannot tell whether a conflict happened. The answer is **too old** (error 1007,
   `transaction_too_old`).
2. If any read conflict range was written at a version newer than the read version, the answer is
   **conflict** (error 1020, `not_committed`).
3. If an earlier transaction *in the same batch* wrote a range this one read, also conflict.
4. Otherwise it commits, and its write conflict ranges go into the history at the new commit
   version.

Only reads cause conflicts. Two transactions that write the same key without reading it both
commit, and the later version wins. A conflict range can be a whole range, not only a key, so a
range read also protects against **phantoms** (a key inserted inside a range you scanned).

```mermaid
flowchart TD
    in["Transaction in a batch with commit version cv:<br/>read version rv, read ranges, write ranges"] --> old{"rv below<br/>cv - 5,000,000?"}
    old -- "yes" --> tooold["TransactionTooOld<br/>client sees error 1007"]
    old -- "no" --> hist{"read range written<br/>after rv in history?"}
    hist -- "yes" --> conf["TransactionConflict<br/>client sees error 1020"]
    hist -- "no" --> intra{"read range written<br/>earlier in this batch?"}
    intra -- "yes" --> conf
    intra -- "no" --> ok["Committed<br/>its write ranges enter the history at the commit version"]
    ok --> gc["After the batch: drop history<br/>older than commit version minus 5 s of versions"]
```

Evidence from the source:

- The history is a skip list whose nodes store, per level, the max version below them, so one
  search can skip whole stretches that are too old to matter: "keeps a record of the max versions
  for each level" (`fdbserver/resolver/ConflictSet.cpp:239`, class `SkipList` at `:224`).
  `detectConflicts` (`:446`) checks up to 16 read ranges at once, interleaved, to hide cache misses
  (`const int M = 16;`).
- The too-old test: `bool tooOld = tr.read_snapshot < newOldestVersion &&
  !tr.read_conflict_ranges.empty();` (`ConflictSet.cpp:805`). A transaction with no reads is never
  too old at the resolver.
- The window: `const Version newOldestVersion = req.version -
  SERVER_KNOBS->MAX_WRITE_TRANSACTION_LIFE_VERSIONS;` (`Resolver.cpp:359`), with
  `MAX_WRITE_TRANSACTION_LIFE_VERSIONS = 5 * VERSIONS_PER_SECOND` (`ServerKnobs.cpp:153`).
- The order of checks inside one batch is in `ConflictBatch::detectConflicts`
  (`ConflictSet.cpp:948`): sort points, `checkReadConflictRanges()` against history,
  `checkIntraBatchConflicts()` (`:913`, a bitmap `MiniConflictSet` over this batch's ranges),
  `combineWriteConflictRanges()`, `mergeWriteConflictRanges(now)`, then trim the history with
  `removeBefore` (`:986-991`).
- With several resolvers, each owns a key range and sees only the parts of each transaction that
  touch it. The proxy commits a transaction only if every resolver said yes:
  `commit = std::min(self->resolution[r].committed[...], commit);`
  (`CommitProxyServer.cpp:1160`). One wrinkle follows, which I infer from this code (each resolver
  decides alone and adds the writes it accepted to its own history): a transaction rejected by
  resolver A may still have had its writes added to resolver B's history. That can cause a few
  extra false conflicts later, never a missed one.
- The proxy turns the verdicts into errors: `tr.reply.sendError(transaction_too_old());`
  (`:2045`) and `tr.reply.sendError(not_committed());` (`:2071`).
- Storage servers enforce the same window for reads. They keep the last 5 seconds of versions in
  memory (`VersionedData versionedData`, `fdbserver/storageserver/storageserver.cpp:895`), and
  `waitForVersion` returns `transaction_too_old()` when `version < data->oldestVersion.get()`
  (`:2115-2117`). The read side uses `MAX_READ_TRANSACTION_LIFE_VERSIONS = 5 *
  VERSIONS_PER_SECOND` (`ServerKnobs.cpp:152`).

So the "5-second limit" is not a timer anywhere. It is a version distance: 5,000,000 versions,
which is 5 seconds because the master hands out about a million versions per second. The
documentation states the limit in `known-limitations.rst` ("does not support transactions running
for over five seconds"), next to the other hard limits: 10,000,000 bytes per transaction,
10,000-byte keys, 100,000-byte values (also in `fdbclient/ClientKnobs.cpp:183-186`).

**Experiment: a conflict.** Two transactions read the same counter, both write `value + 1`, and
both commit (`scripts/conflict.py`):

```
t1: read version 48681647
t2: read version 48681647
t1 committed at version 48686386
t2 failed: code 1020 b'Transaction not committed due to conflict with another transaction'
counter = b'1'
snapshot read: both committed, counter = b'2' (lost update)
blind writes: both committed, x = b'b'
atomic add twice: ctr = 2
200 increments from 20 threads: counter=b'200', attempts=381, retries=181
```

Line by line:

- Both transactions got the same read version, because nothing committed between the two GRVs.
  `t1` committed at 48,686,386. `t2` had read `counter` at 48,681,647, and the resolver knew
  `counter` was written at 48,686,386, which is newer. So `t2` gets 1020 and the counter is 1,
  not a lost update.
- With `t2.snapshot[...]` (a snapshot read adds no read conflict range), both commit and one
  increment is lost. Snapshot reads are an explicit opt-out.
- Blind writes never conflict. The last committed write wins.
- `tr.add` (an atomic mutation) needs no read, so two concurrent adds both commit and give 2.
  This is the FDB way to build hot counters.
- 20 threads each doing 10 read-modify-write increments with the `@fdb.transactional` retry loop
  ended at exactly 200, after 381 attempts: 181 commits failed with 1020 and were retried.
  Correct, but almost half the work was wasted on one hot key.

**Experiment: phantoms and conflicting-key reporting.** `t1` reads the range `p/a..p/z` (gets
`p/a` and `p/c`) and writes a count. Meanwhile `t2` inserts `p/b` and commits:

```
t1 range read p/a..p/z: [b'p/a', b'p/c']
t1: 1020 Transaction not committed due to conflict with another transaction
conflicting ranges: [b'\xff\xff/transaction/conflicting_keys/p/a': b'1',
                     b'\xff\xff/transaction/conflicting_keys/p/z': b'0']
```

`p/b` did not exist when `t1` read, but the whole range was a read conflict range, so the insert
still conflicts. With the `report_conflicting_keys` option the client can read which range caused
it from the special key space `\xff\xff/transaction/conflicting_keys/` (`1` marks a range start,
`0` its end).

**Experiment: the 5-second limit (`scripts/tooold.py`).** Get a read version, sleep, then read:

```
slept  1.0s  versions advanced         0  read OK
slept  3.0s  versions advanced 2,068,409  read OK
slept  4.5s  versions advanced 4,763,386  read OK
slept  5.5s  versions advanced 6,146,511  read failed: 1007 b'Transaction is too old to perform reads or be committed'
slept  8.0s  versions advanced 8,001,448  read failed: 1007 b'Transaction is too old to perform reads or be committed'
commit after 5.5s: 1007 b'Transaction is too old to perform reads or be committed'
```

The cutoff sits between 4.5 and 5.5 seconds, as the knobs say. The first row shows the
version-is-time rule from section 2. During one idle second the version did not move at all,
because nothing committed. After 3 seconds it had moved 2.07 million, not 3 million. The proxies
commit an empty batch every 2 seconds (`MAX_COMMIT_BATCH_INTERVAL`), and each step can jump by
the elapsed wall time. What matters for 1007 is the version distance, and over 5 seconds it
catches up with the clock.

## 4. Recovery: throw away the transaction system, start a new generation

**The idea.** FDB does not repair a broken transaction system. When the master, a proxy, a
resolver or a TLog fails, the cluster controller starts a **recovery**. It builds a whole new
transaction system (a new **generation**, or **epoch**) and retires the old one. The steps:

1. Read the previous cluster state from the coordinators (which TLogs belong to the old generation).
2. **Lock** the coordinated state, then **lock the old TLogs**. A locked TLog stops accepting
   commits. This fences off the old generation: an old proxy that is still running can no longer
   commit anything.
3. Find the end of the old log. From the locked TLogs, work out the last version that could have
   been acknowledged to a client. That becomes `lastEpochEnd`.
4. Recruit a new master, proxies, resolvers and TLogs.
5. Run a **recovery transaction** that writes the new configuration to the system keys.
6. Write the new state to the coordinators. Now the new generation is official.
7. Accept commits. The first commit version is `lastEpochEnd + MAX_VERSIONS_IN_FLIGHT`.

The trick in step 7 is a big version jump: 100 seconds' worth of versions. Any version the old
generation might have handed out is far below what the new one uses. My reading of why this
matters (an inference from the knobs, not a comment in the code): the new resolvers start with an
empty history, and the gap is much larger than the 5-second window, so a transaction that got its
read version from the old generation is "too old" and cannot commit against a resolver that never
saw its conflicts.

```mermaid
stateDiagram-v2
    [*] --> reading_coordinated_state
    reading_coordinated_state --> locking_coordinated_state
    locking_coordinated_state --> reading_transaction_system_state : old TLogs locked
    reading_transaction_system_state --> recruiting_transaction_servers
    recruiting_transaction_servers --> initializing_transaction_servers
    initializing_transaction_servers --> recovery_transaction
    recovery_transaction --> writing_coordinated_state
    writing_coordinated_state --> accepting_commits : new generation is official
    accepting_commits --> all_logs_recruited
    all_logs_recruited --> fully_recovered : old generation data no longer needed
    fully_recovered --> [*]
```

Evidence from the source:

- The state machine is `clusterRecoveryCore` (`ClusterRecovery.cpp:1704`), setting
  `RecoveryState::RECRUITING` (`:1791`), `RECOVERY_TRANSACTION` (`:1844`), `WRITING_CSTATE`
  (`:1980`) and `ACCEPTING_COMMITS` (`:2015`). `design/recovery-internals.md` describes each phase.
- Locking the old logs: `LogSystem::epochEnd` (`fdbserver/logsystem/LogSystem.cpp:1865`) sends
  `lockTLog` to every old log. On the TLog side, `tLogLock` calls `logData->stop();`
  (`TLogServer.cpp:935`), and from then on a commit gets `req.reply.sendError(tlog_stopped());`
  (`:2946`).
- The version jump: `self->lastEpochEnd = oldLogSystem->getEnd() - 1;` and then
  `self->recoveryTransactionVersion = self->lastEpochEnd + SERVER_KNOBS->MAX_VERSIONS_IN_FLIGHT;`
  (`ClusterRecovery.cpp:1382-1389`), with `MAX_VERSIONS_IN_FLIGHT = 100 * VERSIONS_PER_SECOND`
  (`ServerKnobs.cpp:156`). The master hands out `recoveryTransactionVersion` as its first version
  (`masterserver.cpp:108`).
- Old generations are kept until storage servers have pulled everything from them. The
  coordinated state tracks them as `oldTLogData`, and recovery refuses to continue if too many
  pile up (`RecoveryStoppedTooManyOldGenerations`, `ClusterRecovery.cpp` near `:1745`).

**Experiment: restart the only process during a write loop.** A client committed as fast as it
could for 25 seconds while I restarted `fdbserver` (`scripts/outage.py`). It printed every gap
longer than 0.2 s:

```
gap of 1.33s, committed version jumped 160,514,540 -> 260,614,594 (+100,100,054)
commits: 15324
```

The version jump is 100,000,000 (`MAX_VERSIONS_IN_FLIGHT`) plus about 0.1 s of normal progress.
The trace file of the new process shows the recovery itself (`MasterRecoveryState` events, times
relative to the first one):

| t (ms) | state | detail |
|---|---|---|
| 0.0 | reading_coordinated_state | |
| 2.1 | locking_coordinated_state | `TLogs="1" ActiveGenerations="1" MyRecoveryCount="4"` |
| 4.4 | reading_transaction_system_state | |
| 5.3 | recruiting_transaction_servers | |
| 5.3 | initializing_transaction_servers | `CommitProxies="1" GrvProxies="1" TLogs="1" Resolvers="1"` |
| 17.1 | recovery_transaction | |
| 21.0 | writing_coordinated_state | |
| 22.4 | accepting_commits | `RecoveryDuration="0.0224268"` |
| 89.5 | all_logs_recruited | |
| 10,026.7 | fully_recovered | |

The recovery took 22 ms. The rest of the 1.33 s outage was process start, opening the data files,
leader election and the client reconnecting. In a real cluster with several machines, failure
detection adds time on top. `fully_recovered` came 10 s later, once nothing depended on the old
generation any more. `MyRecoveryCount` is `prevDBState.recoveryCount + 2` (`ClusterRecovery.cpp:1731`).

## 5. Flow: actors in C++, then C++20 coroutines

**The idea.** In 2009 C++ had no async/await. FDB's authors wanted Erlang-style actors with C++
speed, and one more thing nobody else needed: the same code had to run on a real network and
inside the simulator. So they wrote **Flow**, a small language on top of C++. A function marked
`ACTOR` can `wait()` on a `Future<T>`. A source-to-source compiler (the **actor compiler**,
written in C#) rewrote each actor into a C++ class whose methods are callbacks, one per
continuation. Everything runs on **one thread per process**, with a cooperative run loop and
task priorities. There are no locks inside the server.

In `main` this changed. Commit `407ae2be` (2026-08-28, "Remove the actor compiler and migrate
remaining uses", +821 / -7,439 lines) deleted `flow/actorcompiler`. Code now uses standard C++20
coroutines with `co_await` / `co_return` on the same `Future<T>` and the same run loop. The
release I ran, 7.3.77, still has 499 `.actor.cpp` / `.actor.h` files. 8.0.0 has none, and `main`
has 10,159 `co_await` uses in `fdbserver`, `fdbclient`, `fdbrpc` and `flow`.

The same function in both versions. 7.3.77, `fdbserver/masterserver.actor.cpp:159`:

```cpp
ACTOR Future<Void> getVersion(Reference<MasterData> self, GetCommitVersionRequest req) {
	state Span span("M:getVersion"_loc, req.spanContext);
	state std::map<UID, CommitProxyVersionReplies>::iterator proxyItr = ...;
	...
	wait(proxyItr->second.latestRequestNum.whenAtLeast(req.requestNum - 1));
	...
			if (BUGGIFY) {
```

`main`, `fdbserver/sequencer/masterserver.cpp:74`:

```cpp
Future<Void> getVersion(Reference<MasterData> self, GetCommitVersionRequest req) {
	Span span("M:getVersion"_loc, req.spanContext);
	auto proxyItr = ...;
	...
	co_await proxyItr->second.latestRequestNum.whenAtLeast(req.requestNum - 1);
	...
			if (buggify()) {
```

`state` marked the locals that must survive a `wait`, because the compiler moved them into the
generated class. Coroutine frames keep all locals, so `state` is gone. `BUGGIFY` became a function
(section 6).

**Experiment: what the actor compiler generated.** I compiled the 7.3.77 actor compiler
(`ActorCompiler.cs`, `ActorParser.cs`, `ParseTree.cs`, `Program.cs`) with Mono's `mcs` and fed
it a 7-line actor:

```cpp
ACTOR Future<int> addLater(Future<int> a, double secs) {
	state int x = wait(a);
	wait(delay(secs));
	return x + 1;
}
```

Output: 272 lines, 211 without blank lines and `#line` markers. The structure (trimmed):

```cpp
class AddLaterActorState {
	int a_body1(int loopDepth=0) {
		StrictFuture<int> __when_expr_0 = a;
		if (actor_wait_state < 0) return a_body1Catch1(actor_cancelled(), loopDepth);
		if (__when_expr_0.isReady()) { ... return a_body1when1(__when_expr_0.get(), loopDepth); };
		actor_wait_state = 1;
		__when_expr_0.addCallbackAndClear(static_cast<ActorCallback< AddLaterActor, 0, int >*>(this));
		...
	}
	int a_body1when1(int const& __x, int loopDepth) { x = __x; loopDepth = a_body1cont1(loopDepth); ... }
	int a_body1cont1(int loopDepth) {            // the code after the first wait
		StrictFuture<Void> __when_expr_1 = delay(secs);
		...
		actor_wait_state = 2;
		__when_expr_1.addCallbackAndClear(static_cast<ActorCallback< AddLaterActor, 1, Void >*>(this));
	}
	void a_callback_fire(ActorCallback< AddLaterActor, 0, int >*, int const& value) { a_exitChoose1(); a_body1when1(value, 0); }
	void a_callback_fire(ActorCallback< AddLaterActor, 1, Void >*, Void const& value) { ... }
	Future<int> a;  double secs;  int x;         // parameters and 'state' variables become members
};
class AddLaterActor final : public Actor<int>, public ActorCallback< AddLaterActor, 0, int >,
                             public ActorCallback< AddLaterActor, 1, Void >, ... {
	void cancel() override {
		switch (wait_state) {
		case 1: this->a_callback_error((ActorCallback< AddLaterActor, 0, int >*)0, actor_cancelled()); break;
		case 2: ...
```

Every `wait` splits the function. The code after it becomes a new method (`a_body1cont1`). The
actor object inherits one `ActorCallback<Actor, N, T>` per wait point, so a future can call
straight back into the right continuation with no allocation and no `std::function`. If the
future is already ready, the code continues synchronously without a trip through the run loop.
**Cancellation** is built in. Drop the last reference to an actor's `Future`, and `cancel()`
throws `actor_cancelled` into whatever `wait` it is stuck on. Cancellation propagates down a tree
of actors, which is how FDB tears down a whole role (a proxy, say) on recovery.

```mermaid
flowchart TD
    src["ACTOR function in a .actor.cpp file<br/>state variables, wait(), choose / when"] --> ac["actorcompiler.exe (C#)<br/>run at build time, through 7.x"]
    ac --> gen["Generated C++ class per actor<br/>members = parameters and state vars<br/>one method per continuation<br/>one ActorCallback base per wait point"]
    src2["8.0 main: ordinary C++20 function<br/>co_await, co_return"] --> coro["Compiler-built coroutine frame<br/>flow/include/flow/Coroutines.h"]
    gen --> fut["Future and Promise, SAV&lt;T&gt;<br/>ready value runs the callback directly"]
    coro --> fut
    fut --> loop["g_network run loop, one thread<br/>Net2 in production, Sim2 in simulation"]
```

Evidence from the source:

- `design/coroutines.md`: "Flow uses standard C++20 coroutines for asynchronous code. Coroutines
  work with Flow's network loop, futures, RPC layer, and deterministic simulator."
- `AGENTS.md`: "FDB uses cooperative single-threaded concurrency."
- `design/fdb-coroutines-internals.md:257-260` keeps the same `actor_wait_state` values as the old
  generated code (`> 0` waiting, `-1` cancelled), so cancellation works the same way.
- The run loop is behind one global pointer, `g_network` (an `INetwork`). Production sets it to
  `Net2` (`flow/Net2.cpp`, built on Boost.ASIO, which uses epoll on Linux). Simulation sets
  `g_network = g_simulator = new Sim2(printSimTime);` (`fdbrpc/sim2.cpp:2835`). Actors only ever
  call `delay()`, `now()`, network and file interfaces through it. That one indirection is what
  makes simulation possible.

For comparison: Go's goroutines ([09-go-runtime.md](09-go-runtime.md)) get the same "write
straight-line code" effect with real stacks and a preemptive scheduler on many threads. Flow
keeps one thread and explicit suspension points, which gives determinism.

## 6. Simulation (sim2) and BUGGIFY: what FDB did first and differently

[04-tigerbeetle-dst.md](04-tigerbeetle-dst.md) covers the general idea: fake time, fake network,
fake disk, one seed. TigerBeetle's VOPR got the idea from FoundationDB. Here are the parts that
are FDB's own.

**The idea.** `Sim2` implements the same `INetwork` interface as the real network, so the
**unchanged production code** of every role runs in simulation. A whole cluster (dozens of
"machines", each with its own IP address, data folder and processes) runs in one OS thread.

| Real world | Sim2 replacement | Source |
|---|---|---|
| Clock | `double now() const override { return time; }`. Time jumps to the next timer when nothing is runnable. | `sim2.cpp:1240`, run loop `:1590-1617` |
| Slightly skewed `timer()` | `timer()` can be up to 0.1 s ahead of `now()`, picked at random | `:1242-1246` |
| `delay(seconds)` | a timer task in a priority queue. If the `MAX_BUGGIFIED_DELAY` knob was buggified on, 25% of delays get a random extra delay | `:1273-1291`, `flow/Knobs.cpp:259` |
| TCP connection | `Sim2Conn`. `halfLatency()` is drawn between `MIN_NETWORK_LATENCY` (0.1 ms) and `FAST_NETWORK_LATENCY` (0.8 ms) 99.9% of the time, and toward `SLOW_NETWORK_LATENCY` (100 ms) otherwise | `:295`, `:278-292`, `flow/Knobs.cpp:255-257` |
| Network failures | `rollRandomClose()` closes connections at random. `clogInterface()` stops traffic to an IP for a while. Partial sends of 0-1000 bytes | `:604`, `:2312`, `:394-407` |
| Disk | `AsyncFileNonDurable`. Writes that were not fsynced may, on a kill, be lost, partly written, or filled with garbage, per sector | `fdbrpc/include/fdbrpc/AsyncFileNonDurable.h:150`, `:414-447` |
| Machines | `killProcess`, `rebootProcess`, `killDataHall`, `killDataCenter`. `testing.rst` mentions "machines coming back from the dead" | `sim2.cpp:1790-1923`, `:2171` |
| Randomness | `deterministicRandom()` seeded from the command line | `flow/DeterministicRandom.cpp` |

```mermaid
flowchart TD
    roles["Unchanged role code<br/>commit proxy, resolver, TLog, storage server, cluster controller"]
    roles --> iface["g_network: INetwork<br/>delay, now, connect, open file"]
    iface -- "fdbserver -r simulation -s SEED" --> sim2["Sim2, one thread, many simulated machines<br/>kills and reboots them, e.g. Attrition workload"]
    iface -- "production" --> net2["Net2<br/>epoll, real clock, real files with fsync"]
    sim2 --> clock["Simulated time<br/>jumps to the next timer"]
    sim2 --> conn["Sim2Conn<br/>random latency, clogging, random closes"]
    sim2 --> disk["AsyncFileNonDurable<br/>lose or corrupt unsynced writes on kill"]
    seed["deterministicRandom seeded by SEED"] --> sim2
    seed --> bug["BUGGIFY sections<br/>and randomized knobs"]
    bug --> roles
```

**BUGGIFY.** This is the part of FDB's approach that most other DST systems lack. Fault injection
in the *environment* (network, disk) only exercises the paths that real faults reach. BUGGIFY puts
"evil" choices *inside the code* at places where the programmer knows something rare but legal
can happen: send a smaller batch, take a slower path, pretend a cache missed, pick an extreme knob
value. In simulation each BUGGIFY site is turned on or off once per run (25%), and an enabled site
then fires 25% of the times it is reached. In production `buggify()` is always false.

- The rule, `flow/include/flow/Buggify.h:51-80`: `P_GENERAL_BUGGIFIED_SECTION_ACTIVATED{ 0.25 }`,
  `P_..._FIRES{ 0.25 }`. The first time a `(file, line)` is reached, it draws
  `activated = rand < P_..._ACTIVATED` and remembers it in `SBVars`. `buggify()` (`:92-96`) returns
  `isGeneralBuggifyEnabled() && getGeneralSBVar(file, line) && deterministicRandom()->random01() <
  probability`. In 8.0 it uses `std::source_location` instead of the old `BUGGIFY` macro's
  `__FILE__`/`__LINE__`.
- Knobs are buggified too, and that is where most sites are. For example `MAX_COMMIT_BATCH_INTERVAL`
  is 2.0, but `if( randomize && buggify() ) MAX_COMMIT_BATCH_INTERVAL = 0.5;`
  (`ServerKnobs.cpp:164`), and `COMMIT_TRANSACTION_BATCH_INTERVAL_MIN` becomes 0.1 s
  (`:868`). Every simulation runs a slightly different FDB.
- Inside role code: the master pretends no time passed when computing a version (`if (buggify())
  { t1 = self->lastVersionTime; }`, `masterserver.cpp:113-115`), and the simulated network splits
  sends (`sim2.cpp:394`). `rg` finds 596 `BUGGIFY` or `buggify(` uses in `.cpp` and `.h` files on `main`.
- A **workload** checks correctness from outside. The `Cycle` workload keeps N keys in a ring
  (key i points to key j). Each transaction reads three hops and rotates two pointers
  (`fdbserver/workloads/Cycle.cpp:133-153`). Any isolation bug breaks the ring, and `cycleCheck`
  (`:263`) finds it at the end. `testing.rst` calls this "a clear test of transactional isolation".

What FDB did differently from TigerBeetle's VOPR, as I read both:

- **Earlier, and in C++.** FDB had it before it had customers. `testing.rst`: "It seems unlikely
  that we would have been able to build FoundationDB without this technology." The same docs
  estimate "roughly one trillion CPU-hours of simulation" (a project claim, not something I
  checked).
- **The language was built for it.** Flow exists partly so that the simulator can control every
  suspension point. TigerBeetle got determinism from Zig plus a single-threaded design with static
  allocation.
- **Code-level fault injection (BUGGIFY) and randomized knobs**, on top of environment faults.
- **Randomized cluster shape.** Each seed picks a configuration: replication mode, storage engine,
  number of proxies, regions. The experiment below shows a seed picking a configuration my test
  file could not support.
- **Not fully deterministic at the edges.** A few things read the real host (allocator samples,
  wall-clock fields in trace events). FDB's own check compares an "unseed", a random number drawn
  at the end, across two runs. The 7.3.77 binary printed `Unseed: 0` in my runs, so I compared
  outputs and trace files instead.

**Experiment: run the simulator from the release binary.** The official `fdbserver` contains the
simulator. I wrote a small test (`SmallCycle.toml`: 4 machines, `datacenters = 1`, workloads
`Cycle` at 200 tx/s, `RandomClogging` and `Attrition` killing and rebooting 1 machine, each for
10 simulated seconds) and ran `fdbserver -r simulation -f SmallCycle.toml -s SEED -b on`:

| seed | result | simulated time | wall time | notes |
|---|---|---|---|---|
| 777 | 1 tests passed | 426.8 s | 8.3 s | `triple` replication, `ssd-sharded-rocksdb`, 5 commit proxies, chosen by the seed |
| 777 again | 1 tests passed | 426.8 s | 9.6 s | stdout identical except the wall-time line |
| 778 | 1 tests passed | 316.4 s | 3.2 s | |
| 779 | timed out | 36,001 s | 43.0 s | seed chose a 2-region config with satellites. 4 machines can't host it. "Unable to set starting configuration" |

Peak RSS for seed 777 was 170 MB. Seed 777 ran about 46x faster than real time, because simulated
time skips idle periods (the docs say "about a 10-1 factor" for typical tests). Seed 779 failed
because of my undersized test file, not because of an FDB bug: with `-b on` the simulator
randomizes the cluster layout too. (An earlier run of the stock `tests/fast/CycleTest.toml` with
seed 12345 hit 633 MB RSS and failed a *performance* check, `Reason="Rate below desired rate"`,
not a correctness check. On a shared 1-CPU VM that is not surprising.)

What happened inside the seed 777 run, counted from its trace file:

| event | count |
|---|---|
| `BuggifySection` sites reached | 460, of which 120 activated (26%, close to the 25% rule) |
| activated sites by file | 82 in `ServerKnobs.cpp`, 15 `ClientKnobs.cpp`, 7 `flow/Knobs.cpp`, 3 `storageserver`, 2 `TLogServer`, 2 `CoordinatedState`, 2 `sim2`, 1 each in `masterserver`, `CommitProxyServer`, `AsyncFileNonDurable`, ... |
| recoveries reaching `accepting_commits` | 6, recovery durations 0.84 to 4.68 simulated s |
| `ClogInterface` / `ConnectionFailure` | 9 / 15 |
| `KillMachine` / `RebootingProcess` | 2 / 2 |
| Cycle workload, 6 clients | 285 transactions committed, 196 retries (159 conflicts, 34 too old) |

Determinism check: the two seed-777 trace files have 26,317 events each (leaving out host metric
events like `MachineLoadDetail`). After removing the working directory and wall-clock
`ActualTime` fields, 23 lines differ. All of them are `ProgramStart` random IDs and memory sampling
events (`HugeArenaSample`, `GetMagazineSample`). Every simulated timestamp, every recovery, every
kill and every conflict happened at the same simulated instant in both runs. A failure found at
seed 777 can be replayed exactly.

## 7. Layers: the data model lives in the client

**The idea.** FDB's core gives you sorted keys, range reads and transactions, and nothing else.
`documentation/sphinx/source/layer-concept.rst`: "Using indexing as an example, FoundationDB's
core provides no indexing and never will. Instead, a layer provides indexing by storing two kinds
of key-values, one for the data and one for the index." Transactions make that safe: the data and
the index change in the same commit, or not at all.

The bindings ship the basic building blocks:

- The **tuple layer** encodes typed tuples into bytes that sort in the same order as the tuples
  (`design/tuple.md`). Strings are `\x02 ... \x00`, small integers a type byte plus big-endian
  bytes, and so on.
- **Subspaces** are key prefixes.
- The **directory layer** maps paths like `('app', 'users')` to short allocated prefixes, so
  long names don't repeat in every key, and a directory can be moved by changing one mapping.

**Experiment: an index layer in 15 lines (`scripts/layer.py`).** A `people` directory holds
`(name, 'eye') -> color`. A `by_eye` directory holds the index `(color, name) -> ''`. The `add`
function reads the old color, deletes the old index entry, and writes both new keys, all in one
`@fdb.transactional` function. After adding alice/blue, bob/brown, carol/blue, then changing bob
to blue:

```
directory prefixes: b'\x15\x16' b'\x15 '
  data  b'\x15\x16\x02alice\x00\x02eye\x00' -> ('alice', 'eye') b'blue'
  data  b'\x15\x16\x02bob\x00\x02eye\x00' -> ('bob', 'eye') b'blue'
  data  b'\x15\x16\x02carol\x00\x02eye\x00' -> ('carol', 'eye') b'blue'
  index b'\x15 \x02blue\x00\x02alice\x00' -> ('blue', 'alice')
  index b'\x15 \x02blue\x00\x02bob\x00' -> ('blue', 'bob')
  index b'\x15 \x02blue\x00\x02carol\x00' -> ('blue', 'carol')
tuple encoding of ("alice", 42, None): b'\x02alice\x00\x15*\x00'
```

The directory layer allocated 2-byte prefixes (`\x15\x16` is the tuple encoding of integer 22).
"All blue-eyed people" is one range read over the prefix `\x15 \x02blue\x00`. Bob's old `brown`
index entry is gone, because the delete and the insert committed together. If two clients update
bob at once, the read of his old color is a read conflict range, so one of them gets 1020 and
retries. The index can't drift.

```mermaid
flowchart TD
    app["Application"] --> layer["Layer = client library<br/>record layer, document layer, your own"]
    layer --> tup["Tuple encoding<br/>order-preserving bytes"]
    layer --> dir["Directory layer<br/>path to short prefix"]
    tup --> txn["One FDB transaction<br/>data keys plus index keys"]
    dir --> txn
    txn --> core["FDB core<br/>sorted keys, range reads, ACID, nothing else"]
```

The best-known layer is Apple's **Record Layer** (Java, open source) with schemas, secondary
indexes and a query planner. All of its state is plain FDB keys. The trade-off is that every layer
has to live inside FDB's limits: 5 seconds, 10 MB per transaction, 100 KB per value. Big objects
get split across keys, and long jobs get split into many small transactions.

## Things that make FoundationDB special

- **It unbundles the database.** Version handout, conflict checking, logging and storage are
  separate roles on separate processes. A commit needs no storage server at all: it is durable
  once the TLogs fsync it.
- **Versions are time.** About 1,000,000 versions per second (`VERSIONS_PER_SECOND`). That one
  rule produces the 5-second transaction limit (5,000,000 versions of resolver and storage server
  memory) and the 100-second jump that fences off old generations on recovery (+100,100,054 in my
  restart test).
- **Optimistic, lock-free concurrency.** Reads never block writes. The resolver keeps only 5
  seconds of write history in a skip list. Conflicts are by key *range*, so phantoms are covered.
  My lost-update test got a clean 1020. 20 threads hammering one key needed 381 attempts for 200
  increments, and the fix is atomic ops (`tr.add`).
- **Batching everywhere.** GRVs, commits, resolution and log pushes are per batch. One client
  thread got 675 commits/s one at a time and 23,519 with 100 in flight, on one shared CPU.
- **Recovery replaces instead of repairing.** Lock the old logs, recruit a new generation, jump
  the version. The state machine took 22 ms in my test. The whole outage was 1.33 s, almost all of
  it process restart.
- **Flow.** Actors compiled to callback classes for about 15 years, now C++20 coroutines on the same
  single-threaded run loop. One `g_network` pointer decides whether the code talks to epoll or to
  the simulator.
- **Simulation and BUGGIFY.** Production code, a whole cluster in one thread, seeded. BUGGIFY
  adds code-level chaos and randomized knobs, so each seed tests a slightly different FDB. My
  seed-777 run killed machines, clogged links, went through 6 recoveries, and replayed identically.
- **Layers.** No SQL, no indexes, no documents in the core. Those are libraries that use
  transactions to keep several keys consistent.

## Where to start reading

Files (paths on `main`; in 7.x the same code is in `fdbserver/*.actor.cpp`):

- `design/AI-generated/foundationdb_subsystem_map.md`, then `design/recovery-internals.md` and
  `design/coroutines.md`. The FDB paper (SIGMOD 2021) is the best single overview.
- `fdbclient/NativeAPI.cpp`: `getRawVersion` (`:1930`), read conflict ranges (`:3568`),
  `commitMutations` (`:4743`). This is where a transaction lives on the client.
- `fdbserver/grvproxy/GrvProxyServer.cpp`: `getLiveCommittedVersion` (`:739`), `transactionStarter` (`:982`).
- `fdbserver/sequencer/masterserver.cpp`: `figureVersion` and `getVersion` (`:43-150`). Short,
  and it is the heart of "versions are time".
- `fdbserver/commitproxy/CommitProxyServer.cpp`: `commitBatcher` (`:234`), `commitBatchImpl`
  (`:2150`) and its five phases.
- `fdbserver/resolver/Resolver.cpp` (`resolveBatch`, `:263`) and `fdbserver/resolver/ConflictSet.cpp`
  (the skip list, `ConflictBatch::detectConflicts` at `:948`).
- `fdbserver/tlog/TLogServer.cpp`: `tLogCommit` (`:2901`), `tLogLock` (`:923`).
- `fdbserver/clustercontroller/ClusterRecovery.cpp`: `clusterRecoveryCore` (`:1704`).
- `fdbserver/coordinator/Coordination.cpp`: the generation register (`:65-135`).
- `fdbrpc/sim2.cpp`: `Sim2` (`:1238`), `runLoop` (`:1590`), `Sim2Conn` (`:295`);
  `fdbrpc/include/fdbrpc/AsyncFileNonDurable.h`; `flow/include/flow/Buggify.h`.
- `fdbserver/workloads/Cycle.cpp`: the simplest correctness workload.
- `git show 7.3.77:flow/actorcompiler/ActorCompiler.cs` for the old actor compiler.

Commands to try (with the release packages unpacked to `$R`, as in these notes):

```bash
# one-process cluster in /tmp
echo 'test:test@127.0.0.1:4689' > fdb.cluster
$R/usr/sbin/fdbserver -p 127.0.0.1:4689 -C fdb.cluster -d data -L logs &
$R/usr/bin/fdbcli -C fdb.cluster --exec 'configure new single ssd'
$R/usr/bin/fdbcli -C fdb.cluster --exec 'status details'
$R/usr/bin/fdbcli -C fdb.cluster --exec 'status json'      # roles, latency stats, qos
grep MasterRecoveryState logs/trace.*.xml                  # recovery phases with timestamps

# Python binding
pip install 'foundationdb==7.3.*'
LD_LIBRARY_PATH=$R/usr/lib python -c 'import fdb; fdb.api_version(730); db=fdb.open("fdb.cluster"); db[b"k"]=b"v"; print(db[b"k"])'

# the simulator inside the release binary: same seed twice, compare
$R/usr/sbin/fdbserver -r simulation -f SmallCycle.toml -s 777 -b on
grep -c 'Type="BuggifySection"' trace.*.xml
```

---

[← 23. PostgreSQL](23-postgresql.md) · [Index](README.md) · [25. Copy-on-write filesystems →](25-cow-filesystems.md)

# Leaderless stores: Dynamo, Cassandra and ScyllaDB

Source read: the Dynamo paper (DeCandia et al., "Dynamo: Amazon's Highly Available Key-value Store",
SOSP 2007, [PDF](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf));
`apache/cassandra` trunk at `8ceeea1` (2026-11-03, blobless sparse clone of `dht`, `locator`, `service`,
`hints`, `gms`, `db`, `io/sstable`, `repair`, `tcm`, `utils/MerkleTree.java`; the Accord core is a git
submodule, `modules/accord` → `apache/cassandra-accord` at `ce855de`, which I did not clone);
`scylladb/seastar` at `0eaed33` (2026-11-03, `src/core`, `include/seastar/core`, `doc`);
`scylladb/scylladb` at `e7b393a` (2026-11-03, sparse: `replica`, `service/storage_proxy.cc`, `service/paxos`,
`service/direct_failure_detector`, `gms`, `dht`, `locator`, `utils/logalloc.*`, `docs/dev`).
Experiments: **Apache Cassandra 5.0.9** binary tarball (sha256 checked against the `.sha256` file from
dlcdn.apache.org) on OpenJDK 17.0.21, one node, `MAX_HEAP_SIZE=384M HEAP_NEWSIZE=96M`, defaults otherwise
(16 vnodes, `SizeTieredCompactionStrategy`, `paxos_variant: v1`, `storage_compatibility_mode: CASSANDRA_4`, so
SSTables use the `nb-big` format); bundled `cqlsh`, `nodetool`, `sstabledump`, `sstablemetadata`; the
**python cassandra-driver 3.30.1** (pip, in a venv) for timing; and a ~300-line Python 3.11 simulation of a
6-node ring for the things one node cannot show (vnode balance, sloppy quorum, vector clocks, gossip, phi,
Merkle trees). ScyllaDB itself was not run: it wants several GB of RAM and whole cores, and this VM has 1 CPU
and a 1.5 GB memory cap shared with other jobs. I cover it from source.

Version note: the binary is 5.0.9, the source is trunk (the future 6.0). Trunk replaces gossip-driven
`TokenMetadata` with **Transactional Cluster Metadata** (`tcm/ClusterMetadata`) and adds **Accord**. The
read/write/hint/repair code paths I quote exist in both, but line numbers are trunk's.

## What it is

In 2007 Amazon published how its shopping cart stays writable when disks die, racks lose power, or the
network splits. The answer was **Dynamo**: a key-value store with **no leader**. Any node can take any
request. Each key is copied to N nodes. A write succeeds when W of them answer, a read when R of them
answer. If replicas disagree, the system fixes it later, in the background or on the next read. Dynamo
itself stayed internal, but the paper was copied widely: **Cassandra** (Facebook, 2008, open source) took
Dynamo's ring, replication, gossip, and repair, and combined them with Bigtable's storage engine (commit log,
memtable, SSTables; see [08-lsm-trees.md](08-lsm-trees.md)). **ScyllaDB** (2015) is a C++ rewrite of
Cassandra that speaks the same protocol and file formats but runs on **Seastar**, a framework with one
thread per CPU core and no shared memory between cores.

Analogy: a group of shops with no head office. Every shop keeps the price list for some items, and each item
is kept by three shops. A customer can ask any shop. The shop forwards the question to the three that keep
that item, and waits for two of them to answer. If one shop was closed when a price changed, a neighbour
keeps a note ("tell shop C about this") and passes it on when C opens again. Once a week the shops compare
lists to catch anything the notes missed.

This is the opposite of [16-raft-etcd.md](16-raft-etcd.md). Raft puts one leader in charge of a log and
gives you a single order of operations (**linearizability**) at the cost of being unavailable when a
majority cannot be reached. Spanner and CockroachDB ([44-spanner-cockroachdb.md](44-spanner-cockroachdb.md))
run one Raft/Paxos group per range plus clocks to get serializable transactions. Dynamo-style stores choose
**availability and low latency** and accept that replicas can disagree for a while. What "disagree" means,
and how they converge, is the whole story.

```mermaid
flowchart TD
    cl["Client<br/>driver is token-aware: picks a replica as coordinator"] --> co["Coordinator node<br/>StorageProxy"]
    co --> hash["Murmur3(partition key)<br/>= 64-bit token"]
    hash --> ring["Token ring<br/>walk clockwise, collect RF replicas<br/>skip same rack in NetworkTopologyStrategy"]
    ring --> r1["Replica 1"]
    ring --> r2["Replica 2"]
    ring --> r3["Replica 3 (down)"]
    co -. "wait for W acks<br/>(QUORUM = 2 of 3)" .-> r1
    co -. "store a hint for replica 3" .-> hints[("hints/ on coordinator")]
    r1 --> wp["Write path on each replica<br/>commit log, memtable,<br/>flush to SSTable, compaction"]
    bg["Background repair<br/>hinted handoff, read repair,<br/>Merkle-tree repair"] -.-> r3
```

## 1. The ring: consistent hashing and virtual nodes

**The idea.** Hash every key to a number on a circle. Give every node one or more positions ("tokens") on the
same circle. A key belongs to the first node clockwise from its hash, and its N replicas are the first N
*distinct* nodes on that walk (the paper calls this list the **preference list**). Adding a node only moves
the keys between the new token and its predecessor, instead of reshuffling everything like `hash % nodes`
would.

With one token per node, randomly placed tokens give badly uneven ranges. Dynamo's fix, and Cassandra's, is
**virtual nodes**: each physical node gets many tokens. The paper's section 6.2 walks through three strategies
and ends with "Q/S tokens per node, equal-sized partitions" because random tokens also made bootstrap slow
("the bootstrapping has taken almost a day to complete") and invalidated Merkle trees whenever ranges moved.

Evidence from the source:

- The hash: `Murmur3Partitioner.getToken` (`dht/Murmur3Partitioner.java:321`) takes `hash[0]` of
  `MurmurHash.hash3_x64_128` and maps `Long.MIN_VALUE` to `Long.MAX_VALUE` (`normalize`, `:433`) because
  `MINIMUM = new LongToken(Long.MIN_VALUE)` (`:64`) is reserved as "before every key". A fun detail in
  `utils/MurmurHash.java:33`: "hash3_x64_128() is *almost* MurmurHash 3.0. It was supposed to match, but we
  didn't catch a sign bug with the result that it doesn't. Unfortunately, we can't change it now without
  breaking Murmur3Partitioner." Every Cassandra-compatible system, including Scylla, must keep the bug.
- The walk: `NetworkTopologyStrategy.calculateNaturalReplicas` (`locator/NetworkTopologyStrategy.java:224`)
  iterates `TokenRingUtils.ringIterator(tokens.tokens(), searchToken, false)` (`:258`) and, per data centre,
  prefers nodes on racks it has not used yet (`seenRacks`, `:231`), so the three copies land on three racks.
- On trunk the ring lives in `ClusterMetadata.tokenMap` (`:220`), which a small Paxos-backed metadata
  service updates as a numbered log of epochs (`tcm/TransactionalClusterMetadata.md`: "Members of the CMS are
  responsible for linearizing insertion of entries into the metadata change log"). Before this, token
  ownership spread through gossip, and concurrent bootstraps could see different rings. So even Cassandra now
  uses consensus for *membership*, while data writes stay leaderless.
- Default `num_tokens: 16` in `conf/cassandra.yaml:42` with `allocate_tokens_for_local_replication_factor: 3`
  (`:59`): new nodes do not pick random tokens but run the allocator in `dht/tokenallocator/` to balance
  ownership for RF=3. Older releases used 256 random tokens.

**Experiment: one real node.** On the 5.0.9 node, `nodetool ring` lists the 16 tokens of the single node,
and every key falls in one of the 16 ranges:

```
cqlsh> SELECT k, token(k), v FROM demo.kv;
 bob   | -5396685590450884643 | 2
 carol | -3169904368870211108 | 3
 alice |  5699955792253506986 | 1

$ nodetool ring  (excerpt)            $ nodetool getendpoints demo kv alice
127.0.0.1  rack1  Up  Normal  4932205175736716085     127.0.0.1
127.0.0.1  rack1  Up  Normal  6023502286428928344
```

`alice` hashes to 5699955792253506986, so it is owned by the range (4932205175736716085,
6023502286428928344]. `nodetool describering demo` prints the same 16 ranges as `TokenRange(start_token:...,
end_token:..., endpoints:[127.0.0.1])`.

**Experiment: 6 nodes, N=3, 200,000 keys (Python simulation).** The simulation uses MD5 as the hash and walks
the ring exactly like the code above (without racks). "Replica max/mean" is how much more data the most
loaded node stores than the average; "CV" is the standard deviation of per-node replica counts over the mean.
Random layouts are averaged over 20 seeds:

| layout | primary max/mean | primary min/mean | replica max/mean | replica CV |
|---|---|---|---|---|
| 1 token per node, evenly spaced | 1.00 | 1.00 | 1.00 | 0.002 |
| 1 random token per node | 2.52 | 0.14 | 1.49 | 0.372 |
| 16 random vnodes per node | 1.35 | 0.68 | 1.20 | 0.141 |
| 256 random vnodes per node | 1.09 | 0.91 | 1.04 | 0.031 |

With one random token, the unluckiest node is primary for 2.5x its fair share, and another gets 14%. Even
spacing is perfect but breaks as soon as you add one node. 16 random vnodes still leave a node 20% heavy,
which is why Cassandra 4.0+ pairs 16 vnodes with the allocator rather than with random tokens.

The second benefit shows up when node G joins (seed 1, 50,000 keys sampled):

```
vnodes=  1: G now replicates 61.2% of keys; replicas handed over by 3 nodes: {'A': 13063, 'C': 1194, 'F': 16359}
vnodes= 16: G now replicates 39.8% of keys; replicas handed over by 6 nodes: {'A': 2797, 'B': 2338, ...}
vnodes=256: G now replicates 44.5% of keys; replicas handed over by 6 nodes: {'A': 4027, 'B': 4218, ...}
```

The fair share is 3/7 = 42.9%. With one token the new node takes 61% of keys from just three neighbours (and
A and F do almost all the streaming). With vnodes all six existing nodes stream a small slice each.

```mermaid
xychart-beta
    title "Replica load of the busiest node / mean (6 nodes, N=3, mean of 20 seeds)"
    x-axis ["1 token even", "1 token random", "16 vnodes", "256 vnodes"]
    y-axis "max / mean" 0 --> 1.6
    bar [1.00, 1.49, 1.20, 1.04]
```

ScyllaDB adds one more step: inside a node, the token also picks the **CPU core**. `zero_based_shard_of`
(`scylladb/dht/token.cc:120`) treats the token as a fraction in [0, 1) and computes
`(uint128_t(token) * shards) >> 64`. Newer Scylla versions go further and replace vnodes with **tablets**:
small token ranges that are moved between nodes *and between shards* by a Raft-managed load balancer
(`locator/tablets.hh`, `docs/dev/topology-over-raft.md`, "intranode_migration - tablet replica is moved from
one shard to another within the same node").

## 2. Quorums: N, R, W and what R + W > N does not give you

**The idea.** With N replicas, a write waits for W acknowledgements and a read waits for R answers. If
R + W > N, every read set overlaps every write set in at least one node, so a read "should" see the latest
acknowledged write. Dynamo's common setting was (N, R, W) = (3, 2, 2) (paper section 6). For a read-heavy
service the paper mentions R = 1, W = N. Cassandra names these **consistency levels**: `ONE`, `TWO`,
`QUORUM` (`RF/2 + 1`), `LOCAL_QUORUM` (quorum in the coordinator's DC), `EACH_QUORUM`, `ALL`, and `ANY`
(a hint counts as a write).

Evidence:

- `ConsistencyLevel.quorumFor` (`db/ConsistencyLevel.java:96`): `return (replicationStrategy.getReplicationFactor().allReplicas / 2) + 1;`
  and `blockFor` (`:138`) maps each level to a count.
- Writes: `StorageProxy.mutate` (`service/StorageProxy.java:978`) → `performWrite` (`:1732`) →
  `sendToHintedReplicas` (`:1827`). The coordinator sends to **all** live replicas, not only W of them, and
  returns to the client after `blockFor` acks. Replicas it believes are down get a hint instead.
- Reads: `fetchRows` (`:2652`) builds an `AbstractReadExecutor`. It asks one replica for the full data and
  the others for a **digest** (a hash). `DigestResolver.responsesMatch` (`service/reads/DigestResolver.java:105`)
  compares them. If they differ, `AbstractReadRepair.startRepair` (`service/reads/repair/AbstractReadRepair.java:129`)
  re-reads full data from all contacted replicas, merges, and writes the merged result back (section 4).
- **Speculative retry**: `shouldSpeculateAndMaybeWait` (`service/reads/AbstractReadExecutor.java:243`) waits for
  the table's sampled read latency (default policy `PercentileSpeculativeRetryPolicy.NINETY_NINE_P`,
  `PercentileSpeculativeRetryPolicy.java:35`) and then sends the read to one extra replica. This is the
  Dynamo obsession with the 99.9th percentile ("services set their performance targets at higher percentiles")
  turned into code: a slow replica costs you one p99, not a timeout.

**What it does not give you.**

1. **Sloppy quorum.** Dynamo writes to "the first N *healthy* nodes from the preference list" (section 4.6).
   If two home replicas are down, the write lands on stand-ins outside the top N, which hold it with a hint.
   The write met W, but a later read from the home replicas misses it. Cassandra does **not** do this: hints
   are stored on the coordinator and do not count toward the consistency level, except for `ANY`. The table in
   `StorageProxy.java:1814-1821` says it directly: "We DO NOT notify the handler with handler.response() for
   hints". So Cassandra's `QUORUM` is a strict quorum of home replicas, and when it cannot be met you get an
   error instead.
2. **No linearizability, even with strict quorums.** A write that fails (times out) may still have reached one
   replica. A reader can see it, and the next reader (hitting other replicas) may not. Two concurrent writers
   both "succeed" and the winner is chosen by timestamps (section 3), not by order of arrival. Read repair
   narrows this window, but per-key compare-and-set needs Paxos (section 6).
3. **Clocks decide, not quorums.** Overlap guarantees you *see* the latest write's replica; whether the newest
   version wins depends on cell timestamps.

**Experiment: consistency levels on one node.** A keyspace with RF=3 on a 1-node cluster (Cassandra warns, but
allows it) shows the counting directly:

```
CONSISTENCY ONE;    INSERT INTO demo3.kv ... -> ok
CONSISTENCY QUORUM; INSERT INTO demo3.kv ...
  Unavailable: "Cannot achieve consistency level QUORUM" info={'consistency': 'QUORUM',
  'required_replicas': 2, 'alive_replicas': 1}
CONSISTENCY ALL;    SELECT ...  -> 'required_replicas': 3, 'alive_replicas': 1
CONSISTENCY ONE;    SELECT ...  -> alice | 1
```

The coordinator refuses *before* sending anything: it counts live replicas against `blockFor` first.

**Experiment: sloppy quorum breaks R + W > N (Python simulation, Dynamo rules).** Key `cart:42`, preference
list [B, C, D], ring continues E, F, A; N=3, W=2, R=2:

```
t=1 nodes ['C', 'D'] are down
   write v1 -> B (home replica)
   write v1 -> E (stand-in, keeps hint for C)
   write v1 -> F (stand-in, keeps hint for D)
   W=2 satisfied with 3 acks, but only 1 of them on home replicas
t=2 B goes down, C and D come back, hints NOT yet replayed
   strict read R=2 from ['C', 'D'] -> [None, None]  (R+W>N but the read misses v1)
t=3 hint holders replay their hints
   E -> C: cart:42=v1
   F -> D: cart:42=v1
   read R=2 again -> ['v1', 'v1']
```

The write was "acknowledged by a quorum", and a quorum read still returned nothing. This is the price of
Dynamo's "always writeable" goal.

```mermaid
sequenceDiagram
    participant Cl as Client
    participant Co as Coordinator
    participant A as Replica A
    participant B as Replica B
    participant C as Replica C (down)
    Cl->>Co: INSERT, CL=QUORUM
    Note over Co: blockFor = 3/2+1 = 2, live = 2, ok
    Co->>A: mutation
    Co->>B: mutation
    Note over Co: C is down per failure detector, write a hint to hints/
    A-->>Co: ack
    B-->>Co: ack
    Co-->>Cl: success after 2 acks
    Cl->>Co: SELECT, CL=QUORUM
    Co->>A: full data read
    Co->>B: digest read
    A-->>Co: data (ts 1000)
    B-->>Co: digest
    Note over Co: match, return row. Mismatch, read full data, merge, write back
    Co-->>Cl: row
    Note over Co,C: later, C is back up, HintsDispatcher replays the hint to C
```

## 3. Conflicts: vector clocks and siblings vs last-write-wins

**Dynamo's way.** Every version of a value carries a **vector clock**, a list of (node, counter) pairs. If one
clock is ≥ the other in every entry, the newer version replaces the older. If neither is ≥, the versions are
**concurrent** and both are kept as **siblings**. A read returns all siblings plus an opaque context, and the
*application* merges them (the shopping cart takes the union of items, which is why deleted items could
reappear). The paper keeps clocks small by dropping the oldest pair once there are "say 10" (section 4.4), and
reports that conflicts were rare: over 24 hours, "99.94% of requests saw exactly one version" (section 6.3).
This is the same causality tracking that CRDTs build on; see [27-crdts.md](27-crdts.md), where an OR-Set does
the union merge automatically instead of asking the application.

**Cassandra's way.** No vector clocks, no siblings. Every **cell** (one column of one row) carries a 64-bit
timestamp in microseconds, and when two versions meet, the higher timestamp wins: **last-write-wins (LWW)**.
Rows are merged cell by cell, so two writers updating *different* columns of a row both survive. Two writers
updating the *same* column: one is silently dropped.

Evidence:

- `Cells.reconcile` (`db/rows/Cells.java:68`) → `resolveRegular` → `CellLivenessInfo.resolve`
  (`db/rows/CellLivenessInfo.java:81`): `if (leftTimestamp != rightTimestamp) return leftTimestamp >
  rightTimestamp ? Resolution.LEFT : Resolution.RIGHT;`. On a tie, tombstones beat live cells, then expiring
  cells beat plain ones ("Tombstones always win reconciliation with live cells of the same timstamp",
  CASSANDRA-14592), and if both are plain live cells, `compareValues(left, right) >= 0 ? left : right`
  (`Cells.java:107`): **the larger byte value wins**. That rule has to be deterministic so every replica
  picks the same winner. Scylla documents the same rules in `docs/dev/timestamp-conflict-resolution.md`.
- Where timestamps come from: `ClientState.getTimestamp` (`service/ClientState.java:265`) is
  `currentTimeMillis() * 1000`, bumped by one if it would not be larger than the last one handed out. That
  makes it monotonic **per coordinator node** only. Across nodes it is just the wall clock, so **NTP skew is a
  correctness issue**: a coordinator whose clock is 40 ms behind loses every overwrite that happens within
  40 ms after a write from a good node. Drivers can also send client-side timestamps (`USING TIMESTAMP` or
  the protocol's default timestamp), which moves the skew problem to the clients.

**Experiment: the "older" write wins.** On the real node, with explicit timestamps:

```
INSERT INTO demo.acct (id, balance) VALUES ('x', 100) USING TIMESTAMP 2000000;
INSERT INTO demo.acct (id, balance) VALUES ('x', 999) USING TIMESTAMP 1000000;   -- runs later
SELECT id, balance, WRITETIME(balance) FROM demo.acct WHERE id='x';
  x |     100 |            2000000
DELETE FROM demo.acct USING TIMESTAMP 1500000 WHERE id='x';                     -- also too old
  x |     100 |            2000000
-- three writes with the SAME timestamp: values 5, 7, 6
  y |       7 |            3000000          <- largest value wins the tie
INSERT INTO demo.acct (id, balance) VALUES ('x', 1);                            -- server clock
  x |       1 |   1793744522916593
```

The write that executed last (999) lost to the one with the larger timestamp. Even a `DELETE` is ignored when
its timestamp is older. On a tie, 7 beat 6 even though 6 was written last.

**Experiment: the same cart, both ways (Python simulation).** Two clients read the cart `{book, pen}` and then
add an item each through different coordinators:

```
client 1 adds pen via Sx        : [([(Sx,2)], {'pen', 'book'})]
client 2 via Sy, client 3 via Sz: 2 siblings -> [([(Sx,2),(Sy,1)], {'pen','lamp','book'}),
                                                 ([(Sx,2),(Sz,1)], {'pen','book','mug'})]
next read returns both, client merges, writes via Sx: [([(Sx,3),(Sy,1),(Sz,1)], {'lamp','pen','book','mug'})]

same story under LWW, coordinator Sz clock is 40 ms behind:
   write ['book', 'lamp', 'pen'] at real t=1000000010000 stamped 1000000010000
   write ['book', 'mug', 'pen'] at real t=1000000030000 stamped 999999990000
   stored: ['book', 'lamp', 'pen']  <- the later write (mug) is silently lost
```

With vector clocks, the concurrent update is detected and nothing is lost, but the application has to merge.
With LWW, the application never sees a conflict, and the mug is gone. Cassandra users avoid this by data
modelling: put each item in its own cell (a `set<text>` column or a clustering row per item), so adds touch
different cells and never conflict. A Cassandra `set` is effectively a CRDT built from LWW cells.

```mermaid
flowchart TD
    v2["v2 = book, pen<br/>clock (Sx,2)"] --> a["client 2 adds lamp via Sy<br/>clock (Sx,2)(Sy,1)"]
    v2 --> b["client 3 adds mug via Sz<br/>clock (Sx,2)(Sz,1)"]
    a --> q{"Is one clock >= the other<br/>in every entry?"}
    b --> q
    q -- "no: concurrent" --> sib["Dynamo keeps both siblings<br/>next read returns both<br/>app merges: book, pen, lamp, mug<br/>clock (Sx,3)(Sy,1)(Sz,1)"]
    q -- "Cassandra ignores clocks" --> lww["Compare cell timestamps<br/>higher wins, other is dropped<br/>clock skew picks the winner"]
```

## 4. Anti-entropy: hints, read repair, Merkle trees, and tombstones

Replicas drift apart whenever a write misses one of them. Three mechanisms pull them back together, each
slower and more thorough than the one before.

**Hinted handoff.** If a replica is down at write time, the coordinator writes a **hint** (the mutation plus
the target's host ID) to its local `hints/` directory and replays it when gossip says the node is back.
`StorageProxy.shouldHint` (`service/StorageProxy.java:3000`) refuses when hints are disabled, the replica is
itself, the node left the ring, or `endpointDowntime > maxHintWindow`. The default `max_hint_window: 3h`
(`conf/cassandra.yaml:80`). A node down for longer gets no more hints and must be fixed by repair. The files
are handled by `hints/HintsService.java`, `HintsWriter`, `HintsDispatcher` (append-only, checksummed, one
file series per target).

**Read repair.** When digests disagree during a read at `QUORUM` or above, the coordinator reads full data,
merges it, and sends each stale replica the difference (`BlockingReadRepair.repairPartition`,
`service/reads/repair/BlockingReadRepair.java:200`), and waits for those writes before answering. The old probabilistic background read repair is gone (`NEWS.txt` of
5.0.9, line 808: "Background repair has been removed. dclocal_read_repair_chance and read_repair_chance table
options have been removed").
Read repair only fixes keys that someone reads.

**Merkle-tree repair** (`nodetool repair`). For each token range, every replica builds a **Merkle tree**: leaves
are hashes of sub-ranges, parents combine their children. Replicas compare roots, descend only where hashes
differ, and stream just the mismatching leaf ranges. Dynamo did the same per virtual-node range (section 4.7).

- `utils/MerkleTree.java:60-76`: "each leaf contains a sequentially hashed range, and each inner node contains
  the binary hash of its two children ... all hashing internal to the tree is accomplished using XOR", and
  `difference(ltree, rtree)` (`:205`).
- `repair/Validator.java:213`: "MerkleTree uses XOR internally, so we want lots of output bits here" when
  hashing each partition during a **validation compaction** (a full read of the range).
- Tree size: `repair/ValidationManager.java:79`, `depth = min(ceil(log2(numPartitions)), maxDepth)`, where the
  max depth is limited by `repair_session_space` memory. A leaf can still cover many partitions, so one bad
  row streams the whole leaf: **overstreaming**. Scylla replaced this with row-level repair: "A mismatch of a
  single row in any of the 100 partitions causes 100 partitions to be transferred"
  (`scylladb/docs/dev/row_level_repair.md`).

**Experiment: tree depth vs overstreaming (simulation).** Two replicas of 200,000 keys, 3 of them different;
leaves are token sub-ranges, leaf hash = XOR of per-row SHA-256 (truncated to 64 bits):

| tree depth | leaves | hashes compared | keys streamed for 3 real differences |
|---|---|---|---|
| 6 | 64 | 31 | 9,307 |
| 10 | 1,024 | 55 | 566 |
| 15 | 32,768 | 85 | 18 |
| 18 | 262,144 | 103 | 6 |

Comparing is cheap at any depth (a few dozen hashes, because only the 3 bad paths are followed). The cost is
in the leaves: a shallow tree ships thousands of correct rows to fix 3.

**Tombstones and `gc_grace_seconds`.** A delete in an LSM store cannot remove data in place, so it writes a
**tombstone**, a marker with a timestamp that shadows older data ([08-lsm-trees.md](08-lsm-trees.md) section 5).
In a leaderless store there is an extra danger. If replica C missed the delete, and the other replicas
compact the tombstone away, then C's old copy looks like live data, and the next repair or read repair
copies it back to everyone: a **zombie**. Cassandra's rule: tombstones are kept for at least
`gc_grace_seconds` (default 864000 = 10 days), and you must run a full repair on every range within that
window. `ColumnFamilyStore.gcBefore` (`db/ColumnFamilyStore.java:2066`) is `nowInSec -
metadata.params.gcGraceSeconds`; compaction may only drop tombstones older than that. On trunk, tables managed
by Accord return `NO_GC` there, because Accord tracks durability itself.

```mermaid
stateDiagram-v2
    [*] --> Live: INSERT ts=10
    Live --> Tombstone: DELETE ts=20 (reaches A and B, C is down)
    Tombstone --> Repaired: repair or read repair copies the tombstone to C within gc_grace
    Repaired --> Purged: compaction after gc_grace, all replicas agree
    Tombstone --> Zombie: gc_grace passes without repair, A and B purge the tombstone
    Zombie --> Live: repair copies C's old ts=10 row back to A and B
    Purged --> [*]
```

**Experiment: 2,990 tombstones in front of 10 rows.** A "queue" table: insert 3,000 rows into one partition,
delete the first 2,990 one by one, flush. `sstabledump` shows one entry per deleted row:

```
{ "type" : "row", "position" : 19, "clustering" : [ 0 ],
  "deletion_info" : { "marked_deleted" : "2026-11-03T22:22:38.014895Z", "local_delete_time" : "2026-11-03T22:22:38Z" },
  "cells" : [ ] },
...
$ grep -c deletion_info dump.json
2990
```

Reading the partition with `TRACING ON`:

```
SELECT * FROM demo.q WHERE p='queue' LIMIT 3;
 queue | 2990 | payload
 queue | 2991 | payload
 queue | 2992 | payload
Warnings: Read 3 live rows and 2990 tombstone cells for query ... (see tombstone_warn_threshold)
  Key cache hit for sstable 1, size = 0                                   |   5363 us
  Merged data from memtables and 1 sstables                               |  46323 us
  Read 3 live rows and 2990 tombstone cells (see tombstone_warn_threshold) |  49442 us
```

To return 3 rows, the replica stepped over 2,990 tombstones (about 41 ms of the 49 ms in "Merged data", on a
busy 1-CPU VM). The warning fires at `tombstone_warn_threshold: 1000`; at `tombstone_failure_threshold:
100000` the query is aborted. This is why "a queue in Cassandra" is a known anti-pattern.

Then compaction, before and after shortening the grace period:

```
nodetool compact demo q            (gc_grace_seconds = 864000)  -> nb-2-big-Data.db, 2990 tombstones kept
ALTER TABLE demo.q WITH gc_grace_seconds = 0; nodetool compact  -> nb-3-big-Data.db, 136 bytes, 0 tombstones, 10 rows
```

The data file went from 26,291 bytes (first flush) to 136 bytes. With `gc_grace_seconds = 0` on a multi-node
cluster, a replica that missed one of those deletes would resurrect the row.

## 5. Gossip and the phi accrual failure detector

**Gossip.** Every second, each node bumps its own heartbeat counter and exchanges state with one random live
peer, maybe one unreachable peer, and maybe a seed. The exchange is three messages: `SYN` (my digests: node,
generation, max version), `ACK` (what I need, and what you are missing), `ACK2`. State is a map of versioned
application states per node: `STATUS`, `LOAD`, `SCHEMA`, `DC`, `RACK`, `HOST_ID`, `TOKENS`, and so on.

- `Gossiper.intervalInMillis = 1000` (`gms/Gossiper.java:157`); `GossipTask.run` (`:263`) does
  `epstate.updateHeartBeat()`, then `doGossipToLiveMember`, `maybeGossipToUnreachableMember` (probability
  `unreachable / (live + 1)`, `:888`), `maybeGossipToSeed` (`:906`), and on trunk `maybeGossipToCMS`.
- `nodetool gossipinfo` on the 5.0.9 node shows the state as `KEY:version:value`:

```
localhost/127.0.0.1
  generation:1793744436
  heartbeat:418
  STATUS:57:NORMAL,-2129644326048865342
  LOAD:360:1127291.0
  SCHEMA:393:e8cb7cf5-5393-3e91-bbf6-3b9579ac7c1c
  DC:8:datacenter1
  RACK:10:rack1
  RELEASE_VERSION:5:5.0.9
  SSTABLE_VERSIONS:6:big-nb
  TOKENS:55:<hidden>
```

**Phi accrual.** A fixed timeout ("dead after 10 s of silence") is wrong on both fast and slow networks. The
**phi accrual** detector (Hayashibara et al., 2004) instead outputs a suspicion level: phi = −log10(probability
that a heartbeat this late would still arrive). phi = 1 means a 10% chance the node is alive and just slow,
phi = 8 means 10⁻⁸. Cassandra simplifies the model to an exponential distribution, which makes phi linear in
the silence:

- `ArrivalWindow.add` (`gms/FailureDetector.java:560`) keeps the last `SAMPLE_SIZE = 1000` (`:79`)
  inter-arrival times, but **ignores** intervals above `MAX_INTERVAL_IN_NANO` (defaults to the initial value,
  2 × the 1 s gossip interval, `:118`).
- `phi(tnow)` (`:592`): `lastReportedPhi = t / mean();` and `interpret` (`:402`) convicts when
  `PHI_FACTOR * phi > getPhiConvictThreshold()`, with `PHI_FACTOR = 1.0 / Math.log(10.0)` (`:105`). So the
  node is declared down after `8 × ln(10) ≈ 18.4` mean intervals of silence with the default threshold of 8
  (`# phi_convict_threshold: 8`, `conf/cassandra.yaml:1471`).

**Experiment: gossip + phi in the simulation.** Six nodes gossip once a second (2% jitter, random peer,
SYN/ACK/ACK2 merge). F dies at t = 60 s. Node A only learns F's heartbeat second-hand, so arrivals are
irregular:

```
5 of 49 intervals were > 2 s and are dropped, as ArrivalWindow.add does
A saw 50 new F heartbeats before t=60s; inter-arrival mean 1.11s, sd 0.45s, max 2.81s
F died at 60s, A's last F heartbeat at 60.25s
phi_convict_threshold=8 crossed (exp model) after 20.5s of silence
largest phi reached during normal operation (exp model): 1.10
```

| seconds since last heartbeat | 1 | 2 | 4 | 8 | 12 | 16 | 20 | 22 |
|---|---|---|---|---|---|---|---|---|
| phi, Cassandra (exponential) | 0.39 | 0.78 | 1.56 | 3.12 | 4.68 | 6.24 | 7.80 | 8.58 |
| phi, normal model (mean 1.11, sd 0.45) | 0.22 | 1.60 | 10.03 | 51.78 | >99 | >99 | >99 | >99 |

The exponential model is conservative: about 20 s to convict, and normal operation never got above 1.1. The
normal-distribution model of the original paper (used by Akka) would convict after about 4 s here, but it is
very sensitive to the measured standard deviation, so a GC pause on a peer can trigger false "down" events.
Cassandra chose fewer false positives ("it's better to err high (false negatives ...) than low (false positives, which cause 'flapping')", comment at `:578`).

ScyllaDB dropped phi: its `service/direct_failure_detector/failure_detector.hh` sends direct pings and
marks an endpoint dead when it "does not respond to a ping for a long enough time", and `gms/gossiper.cc:1085`
`send_echo` is the ping.

```mermaid
xychart-beta
    title "Simulated phi after F stops (rising) vs threshold 8 (flat)"
    x-axis "seconds since last heartbeat" [0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24]
    y-axis "phi" 0 --> 10
    line [8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8]
    line [0, 0.78, 1.56, 2.34, 3.12, 3.90, 4.68, 5.46, 6.24, 7.02, 7.80, 8.58, 9.36]
```

## 6. The write path and compaction

Each replica is a plain LSM tree, the same design as LevelDB/RocksDB in [08-lsm-trees.md](08-lsm-trees.md):

1. Append the mutation to the **commit log** (`CommitLog.instance.add(mutation)`,
   `db/CassandraKeyspaceWriteHandler.java:99`). The default is `commitlog_sync: periodic` with
   `commitlog_sync_period: 10000ms` (`conf/cassandra.yaml:634-636`): the ack does **not** wait for fsync,
   and the data is safe because two other replicas also have it. Dynamo did the same with an in-memory
   write buffer ("this scheme trades durability for performance", section 6.1).
2. Insert into the **memtable**: `ColumnFamilyStore.apply` (`db/ColumnFamilyStore.java:1520`) →
   `mt.put(update, indexer, opGroup)`. Implementations live in `db/memtable/`: `SkipListMemtable`,
   `ShardedSkipListMemtable`, and `TrieMemtable` (new in 5.0).
3. When the memtable is full, **flush** it to an immutable **SSTable** and later recycle the commit log segment.
4. **Compaction** merges SSTables, applies LWW per cell, and drops tombstones older than `gcBefore`.

The trace of a plain insert on the real node shows steps 1 and 2 and nothing else:

```
Determining replicas for mutation [Native-Transport-Requests-4] |  581 us
Appending to commitlog            [MutationStage-2]             | 1367 us
Adding to users memtable          [MutationStage-2]             | 1751 us
Request complete                                                | 2012 us
```

**An SSTable on disk** (`nb` = version, `big` = format; trunk/5.0 also offer `bti`, a trie-indexed format):

| file | bytes (8,000-row table) | what it holds |
|---|---|---|
| `nb-5-big-Data.db` | 104,302 | rows, sorted by token then clustering key, LZ4-compressed in chunks |
| `nb-5-big-Index.db` | 79,873 | partition key → offset in Data.db |
| `nb-5-big-Summary.db` | 1,048 | sampled index, kept in memory |
| `nb-5-big-Filter.db` | 10,056 | Bloom filter on partition keys |
| `nb-5-big-Statistics.db` | 10,251 | min/max timestamps, tombstone histograms, repaired-at |
| `nb-5-big-CompressionInfo.db` | 559 | chunk offsets for the compressed Data.db |
| `nb-5-big-Digest.crc32`, `TOC.txt` | 10, 92 | checksum of Data.db, list of components |

`sstablemetadata` on the tombstone table printed `Minimum timestamp: ... (1793744557998723)`, `Maximum timestamp`,
and `Estimated droppable tombstones: 299.0`; those timestamps are what lets compaction skip files when
deciding whether a tombstone still shadows something.

```mermaid
flowchart TD
    m["Mutation arrives at replica"] --> cl["Commit log append<br/>periodic fsync every 10 s"]
    cl --> mt["Memtable<br/>skiplist or trie, sorted by token"]
    mt -- "memtable full or nodetool flush" --> ss["New SSTable<br/>Data, Index, Summary, Filter,<br/>Statistics, CompressionInfo"]
    ss --> cs{"Compaction strategy"}
    cs --> stcs["STCS: merge 4 similar-size files<br/>low write amp, reads touch many files"]
    cs --> lcs["LCS: L0 into L1..Ln of 160 MB files<br/>each level 10x the previous<br/>reads touch about one file per level"]
    cs --> ucs["UCS (5.0): one knob w<br/>T4 = tiered, L10 = leveled,<br/>sharded by token range"]
    stcs --> merged["Merged SSTable<br/>LWW per cell, drop tombstones older than gc_grace"]
    lcs --> merged
    ucs --> merged
```

**Compaction strategies, from the source.**

- **STCS** (`SizeTieredCompactionStrategy`): group SSTables of similar size (`DEFAULT_BUCKET_LOW = 0.5`,
  `DEFAULT_BUCKET_HIGH = 1.5`, `DEFAULT_MIN_SSTABLE_SIZE = 50 MiB`, `SizeTieredCompactionStrategyOptions.java:26-28`)
  and merge a bucket once it has `min_threshold` (4) files.
- **LCS** (`LeveledManifest.java`): fixed-size SSTables in levels with fan-out 10; if L0 piles up beyond
  `MAX_COMPACTING_L0 = 32` (`:63`) it falls back to STCS in L0.
- **UCS** (`UnifiedCompactionStrategy.md:44-48`): "If w < 0 then f = 2 - w and t = 2. This means leveled
  compactions, high WA but low RA ... If w > 0 then f = 2 + w and t = f. This means tiered compactions". It
  also splits the token range into shards so compactions can run in parallel on separate ranges.

**Experiment: the three strategies.** Five rounds, each writing 1,000-2,000 overlapping keys (100-byte values)
and flushing (`flush.sh` in my scratch dir), then reading `nodetool compactionhistory`:

```
STCS: after flush 1..3: 1, 2, 3 Data files; after flush 4: nb-5 only; after flush 5: nb-5 nb-6
  one compaction: bytes_in 176553 bytes_out 104293 rows_merged {1:3000, 2:4000, 3:1000}
LCS (sstable_size_in_mb=1): 1 Data file after every flush
  four compactions: bytes_in 59492, 101342, 140661, 183456  (total 484,951)  final out 133233
UCS (T4): same shape as STCS
  one compaction: bytes_in 165904 bytes_out 104741 rows_merged {1:3000, 2:4000, 3:1000}
```

`rows_merged {1:3000, 2:4000, 3:1000}` says 3,000 keys came from one input file, 4,000 from two, 1,000 from
three. LCS rewrote 2.7x more bytes than STCS for the same data, but always leaves a single overlapping file
per level, so a read touches fewer files. Same trade-off as [08-lsm-trees.md](08-lsm-trees.md) section 6, at a
tiny scale (one flush ≈ 40-60 KB here).

## 7. Lightweight transactions: Paxos per partition, and Accord

LWW cannot express "insert only if absent" or "set balance = 90 if balance = 100". Cassandra's answer
(2.0, 2013) is **lightweight transactions (LWT)**: `INSERT ... IF NOT EXISTS`, `UPDATE ... IF col = x`,
reads at `SERIAL`. Each **partition** is its own single-decree Paxos instance; there is no leader and no log.

From `service/paxos/Paxos.md` (trunk): "we apply LWTs independently to the partitions of a table ... Instead of
solving this we prefer to better support independent writes by a leaderless scheme, where each coordinator
attempts to direct its operations to completion. On congestion this runs the chance of repeated clashes ...
in which case we use randomized exponential backoff". The steps: pick a ballot (time-based, unique per node),
**prepare** (replicas promise not to accept lower ballots and return any accepted-but-uncommitted proposal
plus the current data), finish any in-progress proposal first, evaluate the condition, **propose**, then
**commit**. State lives in the `system.paxos` table. The entry point is `Paxos.cas` (`service/paxos/Paxos.java:708`);
`useV2()` (`:1293`) switches between the old v1 and the 4.1+ v2 protocol. v2 merges the read into prepare and
skips the propose for reads ("Skipping proposal for reads (Version 2 only)").

The doc also warns that it is only safe if *all* writes to the partition go through Paxos: "Any other write
(regardless of the requested consistency level) may reach a minority of replicas and leave the partition in an
inconsistent state".

**Experiment: LWT vs plain insert (5.0.9, `paxos_variant: v1`, one node, python driver, 400 sequential ops after
30 warm-ups):**

```
INSERT                       n=400 median=   1179 us  p90=   1600 us  p99=   3679 us
INSERT ... IF NOT EXISTS     n=400 median=   2631 us  p90=   5665 us  p99=   8562 us
second IF NOT EXISTS on same key -> Row(applied=False, name='hot', email='x')
INSERT, again                n=400 median=   1170 us  p90=   1519 us  p99=   3209 us
LWT/plain median ratio: 2.2x
```

On one node there is no network, so the 2.2x is pure extra local work. The trace shows where it goes:

```
Preparing 2d9150a2-d7d5-11f1-842c-be90c0bda2f2           [Native-Transport-Requests-2]
Executing single-partition query on paxos               [MutationStage-3]
Promising ballot 2d9150a2-d7d5-11f1-842c-be90c0bda2f2   [MutationStage-3]
Appending to commitlog / Adding to paxos memtable       [MutationStage-3]
Reading existing values for CAS precondition            [Native-Transport-Requests-2]
Executing single-partition query on users               [ReadStage-3]
CAS precondition is met; proposing client-requested updates for 2d9150a2-...
Accepting proposal Accepted(140130374017700002:2d9150a2-..., 1793744601770000:key=trace1 ...)
Appending to commitlog / Adding to paxos memtable       [MutationStage-1]
Committing proposal Committed(...)
Appending to commitlog / Adding to users memtable
Appending to commitlog / Adding to paxos memtable       [MutationStage-3]
CAS applied successfully
```

Four commit-log appends and two reads instead of one append. On a real 3-replica cluster, v1 needs **four
round trips** to a quorum (prepare, read, propose, commit), against one for a plain write; with replicas
across regions that is where the commonly cited "LWT is about 4x slower" comes from (an inference from the
round-trip count; I measured only the single-node 2.2x).

```mermaid
sequenceDiagram
    participant Co as Coordinator
    participant R as Quorum of replicas
    Note over Co: ballot = time-based UUID
    Co->>R: 1. PREPARE ballot
    R-->>Co: PROMISE, plus any accepted but uncommitted value
    Co->>R: 2. READ current row (v1 only, v2 folds it into prepare)
    R-->>Co: row
    Note over Co: evaluate IF NOT EXISTS
    Co->>R: 3. PROPOSE ballot, update
    R-->>Co: ACCEPTED
    Co->>R: 4. COMMIT, apply to the table
    R-->>Co: ack
```

**Accord (trunk).** Per-partition Paxos cannot do multi-partition transactions. Trunk adds **Accord**
(CEP-15), a leaderless transaction protocol whose core lives in the separate `cassandra-accord` repo (git
submodule `modules/accord`). In this clone it appears as `service/accord/` (34 files: `AccordService`,
`AccordCommandStore`, `AccordJournal` in `journal/`, …) and as a per-table switch,
`service/consensus/TransactionalMode.java:71`: `off` ("Running on Paxos V1 or V2 with Accord disabled"),
`mixed_reads`, `full` ("Execute writes through Accord skipping StorageProxy's normal write path"), and test
modes. `ConsensusRequestRouter` decides per request between `paxosV1`, `paxosV2`, and `accord`. The 5.0.9 binary
I ran has none of this; `NEWS.txt` for 5.0 lists UCS, trie memtables, and BTI SSTables but not Accord. I did
not run Accord. For how a consensus-first database does multi-key transactions, see
[44-spanner-cockroachdb.md](44-spanner-cockroachdb.md) and [24-foundationdb.md](24-foundationdb.md).

## 8. ScyllaDB: shard-per-core with Seastar

Cassandra's node is a classic JVM server: thread pools per stage (`Native-Transport-Requests`,
`MutationStage`, `ReadStage` in the traces above), shared concurrent data structures, and a GC'd heap. On
the VM, the 5.0.9 node with a 384 MB heap sat at **~490 MB RSS** and took **~40 s** to start (the first
try was OOM-killed when other jobs also needed memory, until I turned off `-XX:+AlwaysPreTouch`). ScyllaDB
keeps the data model, CQL, SSTable format, gossip, and repair, and replaces the node internals:

**One thread per core, nothing shared.** Seastar's `tutorial.md`: "each core runs independently of other cores
in an SMP system. Memory, data structures, and CPU time are not shared; instead, inter-core communication
uses explicit message passing. A Seastar core is often termed a shard." Each shard owns a slice of the token
range (`zero_based_shard_of`, section 1) and, as far as I can tell from `replica/` and the docs (I did not trace
the commit log code), its own memtables, SSTables, cache, and commit log segments, so the hot path takes **no locks** and does not bounce cache lines between cores.

- The loop: `reactor::do_run` (`seastar/src/core/reactor.cc:3349`) is `while (true) {
  _cpu_sched.run_some_tasks(); ... if (check_for_work()) ... }` (`:3454`), where `check_for_work` is
  `poll_once() || have_more_tasks()`. It **polls** (network, disk completions, other cores' queues) instead of
  sleeping in `epoll_wait` when busy, and only sleeps after a run of empty polls. Tasks are futures and
  coroutines; `task_queue::run_tasks` (`:2773`) runs them until the task quota timer fires, and a stall
  detector reports tasks that hog the core. Compare with the nginx/Envoy event loops in
  [18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md) and Tokio's work-stealing in
  [33-tokio.md](33-tokio.md): Seastar does **not** steal work between cores.
- Cross-core messages: each pair of cores has two single-producer/single-consumer lock-free rings,
  `boost::lockfree::spsc_queue<work_item*, ...>` (`include/seastar/core/smp.hh:186`, `_pending` and
  `_completed`), filled by `smp_message_queue::submit_item` (`reactor.cc:3754`) and drained by
  `process_incoming` / `process_completions` during polling.
- Scylla uses it on every request. A replica receiving a Paxos prepare computes
  `unsigned shard = schema->table().shard_for_reads(token);` and counts
  `replica_cross_shard_ops += !local`, then `co_await _sp.container().invoke_on(shard, ...)`
  (`scylladb/service/storage_proxy.cc:1099-1102`). The "shard-aware" drivers connect to each shard's port
  so that the request usually arrives on the right core and this hop is skipped (that driver behaviour is from
  Scylla's driver documentation; I did not check driver source).

**Its own memory allocator.** `seastar/src/core/memory.cc:28`: "This is a share-nothing allocator (memory
allocated on one cpu must be freed on the same cpu). Inspired by gperftools' tcmalloc." At start-up each
shard gets a fixed slice of RAM; the CPU number is encoded in the address bits (`0x0000'sccc'vvvv'vvvv`,
`:35`), so `object_cpu_id(ptr)` (`:302`) is a shift and a mask. Freeing another core's memory pushes it onto
that core's lock-free `xcpu_freelist` (`free_cross_cpu`, `:1114`) instead of taking a lock. See
[35-allocators.md](35-allocators.md) for tcmalloc-style size classes. On top of that, Scylla stores memtables
and the row cache in **LSA**, a log-structured allocator (`scylladb/utils/logalloc.hh:30`, `segment_size =
1 << 17`, 128 KiB) that can **compact memory** by moving objects between segments. That is how Scylla runs
with almost all RAM as cache and no garbage collector.

**Its own I/O scheduler.** Seastar opens files with `O_DIRECT` and Linux AIO or io_uring, bypassing the page
cache, and meters disk work itself (`seastar/doc/io-scheduler.md`): each request gets a ticket of
{1, bytes} for reads and {m_o, m_b × bytes} for writes, normalized by the disk's measured max IOPS and
bandwidth, and a token bucket with refill rate 1.0 ensures `d/dt Σ N(ticket) ≤ 1.0`. Requests from different
**scheduling groups** (queries, compaction, streaming, repair) are queued in a `fair_queue`
(`src/core/fair_queue.cc`) with shares, so compaction cannot flood the disk and push p99 query latency up.
This is the same problem the Dynamo paper describes in section 6.5 ("Balancing background vs. foreground
tasks"), which Dynamo solved with an admission controller watching latency.

```mermaid
flowchart TD
    nic["Client connections<br/>shard-aware driver picks the core"] --> s0
    nic --> s1
    subgraph core0 ["Core 0 = shard 0"]
        s0["Reactor loop<br/>poll, run tasks, never block"] --> m0["Own memory slice<br/>Seastar allocator + LSA cache"]
        s0 --> d0["Own memtables, SSTables,<br/>commit log segments"]
        s0 --> io0["I/O queue, fair_queue<br/>query vs compaction shares"]
    end
    subgraph core1 ["Core 1 = shard 1"]
        s1["Reactor loop"] --> m1["Own memory slice"]
        s1 --> d1["Own memtables, SSTables"]
        s1 --> io1["I/O queue"]
    end
    s0 <-- "SPSC lock-free queues<br/>invoke_on(shard) when token belongs to the other core" --> s1
    io0 --> disk[("NVMe, O_DIRECT + AIO / io_uring")]
    io1 --> disk
```

| | Dynamo (2007 paper) | Cassandra 5.0 / trunk | ScyllaDB (master) |
|---|---|---|---|
| Partitioning | consistent hashing, Q equal partitions (strategy 3) | Murmur3 ring, 16 vnodes + allocator | same ring, or tablets moved by Raft |
| Quorum | sloppy: first N healthy nodes | strict home replicas; hints do not count (except ANY) | same as Cassandra |
| Conflicts | vector clocks, siblings, app merges | LWW per cell, ties by value | same rules (documented in `docs/dev/`) |
| Failure detection | gossip | gossip + phi accrual (exponential) | gossip + direct pings |
| Repair | Merkle trees per vnode range | Merkle trees, incremental repair | row-level repair |
| Compare-and-set | none | Paxos per partition; Accord on trunk | Paxos per partition; Raft for metadata and strongly consistent tablets |
| Node runtime | pluggable local engines (BDB, MySQL, in-memory buffer) | JVM, staged thread pools | C++ Seastar, shard-per-core |

## Things that make Dynamo-style stores special

- **Writes never wait for a leader.** Any node coordinates, a write is one round trip to W replicas, and a
  replica can be down for hours without the cluster noticing beyond a hint file. In my runs, a plain insert
  took ~1.2 ms median on one loaded node, including Python driver overhead.
- **Consistency is a per-request dial**, `ONE` … `ALL`, and the dial counts replicas, not orderings. R + W > N
  gives overlap, not linearizability, and Dynamo's sloppy quorum does not even give overlap (simulation:
  quorum write, then quorum read returned nothing).
- **Time is part of the data model.** Every cell has a microsecond timestamp; `USING TIMESTAMP 2000000` beat a
  later write with 1000000, and ties go to the larger value. NTP skew turns into lost updates, so model data so
  concurrent writers touch different cells.
- **Deletes are writes, and they expire.** Tombstones must outlive the slowest repair (`gc_grace_seconds`,
  10 days by default) or deleted data comes back. Reading through 2,990 tombstones to return 3 rows is a
  real cost that the tracer shows.
- **Repair is part of normal operation.** Hints (3 h window), read repair, and Merkle-tree repair are three
  layers of the same idea. Overstreaming is the cost of coarse trees (9,307 keys streamed for 3 differences at
  depth 6, 6 keys at depth 18).
- **Strong consistency is bolted on per partition.** LWT costs about 2.2x locally and four quorum round trips
  in v1. Trunk's Accord and Scylla's Raft-backed tablets show both projects now adding consensus where users
  need it, while keeping the leaderless path for everything else.
- **Scylla shows how much is the runtime, not the algorithm.** Same ring, same SSTables, same CQL; the
  difference is one pinned thread per core, a per-core allocator, polling, and an I/O scheduler that knows the
  disk's limits.

## Where to start reading

1. The Dynamo paper, sections 4.2-4.8 (ring, versioning, quorums, hints, Merkle trees, gossip) and 6.2-6.5
   (load balance, divergent versions, background tasks). It is 16 pages and very readable.
2. Cassandra token ring: `dht/Murmur3Partitioner.java` (`getToken`, `:321`), `utils/MurmurHash.java:33`,
   `locator/NetworkTopologyStrategy.java:224`, `tcm/TransactionalClusterMetadata.md`.
3. Coordinator: `service/StorageProxy.java` (`mutate` `:978`, `sendToHintedReplicas` `:1827`, `shouldHint`
   `:3000`, `fetchRows` `:2652`), `db/ConsistencyLevel.java:96-170`, then `service/reads/AbstractReadExecutor.java`
   and `service/reads/repair/`.
4. Conflict resolution: `db/rows/Cells.java:68`, `db/rows/CellLivenessInfo.java:81`, `service/ClientState.java:265`.
5. Anti-entropy: `hints/HintsService.java`, `utils/MerkleTree.java`, `repair/Validator.java`,
   `repair/ValidationManager.java:79`, `db/ColumnFamilyStore.java:2066` (gcBefore).
6. Gossip: `gms/Gossiper.java:263` (GossipTask), `gms/FailureDetector.java:533-600` (ArrivalWindow, phi).
7. Storage: `db/memtable/`, `db/compaction/UnifiedCompactionStrategy.md`, `LeveledManifest.java`.
8. LWT and beyond: `service/paxos/Paxos.md`, `service/paxos/Paxos.java`, `service/consensus/TransactionalMode.java`.
9. Seastar: `doc/tutorial.md` (shared-nothing section), `src/core/reactor.cc:3349-3515`,
   `include/seastar/core/smp.hh`, `src/core/memory.cc:25-75`, `doc/io-scheduler.md`. Scylla:
   `dht/token.cc:120`, `service/storage_proxy.cc` (search `invoke_on(shard`), `utils/logalloc.hh`,
   `docs/dev/row_level_repair.md`, `docs/dev/topology-over-raft.md`.
10. Try it (one node fits in ~500 MB):
    ```bash
    curl -LO https://dlcdn.apache.org/cassandra/5.0.9/apache-cassandra-5.0.9-bin.tar.gz
    tar xzf apache-cassandra-5.0.9-bin.tar.gz && cd apache-cassandra-5.0.9
    sed -i 's/^-XX:+AlwaysPreTouch/#&/' conf/jvm-server.options
    MAX_HEAP_SIZE=384M HEAP_NEWSIZE=96M bin/cassandra -p /tmp/cass.pid
    bin/nodetool ring; bin/nodetool describering <ks>; bin/nodetool getendpoints <ks> <table> <key>
    bin/cqlsh -e "TRACING ON; INSERT INTO ks.t (k,v) VALUES ('a','b') IF NOT EXISTS"
    bin/nodetool flush ks t && tools/bin/sstabledump data/data/ks/t-*/nb-1-big-Data.db
    bin/nodetool compactionhistory; bin/nodetool gossipinfo
    kill $(cat /tmp/cass.pid)
    ```

---

[← 44. Spanner and CockroachDB](44-spanner-cockroachdb.md) · [Index](README.md) · [46. Bitcoin and Ethereum →](46-bitcoin-ethereum.md)

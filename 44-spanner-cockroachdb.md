# Globally distributed SQL: Google Spanner and CockroachDB

Source read: `cockroachdb/cockroach` at `d30c905` (2026-09-23), a blobless sparse clone with
`pkg/util/hlc`, `pkg/kv/kvserver` (top-level `replica_*.go`, `closedts`, `concurrency`, `leases`,
`uncertainty`, `batcheval`), `pkg/kv/kvclient/kvcoord`, `pkg/storage`, `pkg/base`, `pkg/rpc`,
`pkg/kv/followerreads`, `pkg/config/zonepb` and `docs/RFCS`. Spanner has no public source, so for
it I read the two papers: **"Spanner: Google's Globally-Distributed Database"** (Corbett et al.,
OSDI 2012) and **"Spanner: Becoming a SQL System"** (Bacon et al., SIGMOD 2017). Every Spanner
claim below comes from those papers, not from code.
Experiments: the prebuilt **CockroachDB v26.3.4** binary (`cockroach-latest.linux-amd64.tgz`,
build commit `59c18a63`, built 2026-10-27, Go 1.26.10). The binary is about a month newer than the
source checkout. Both are on the 26.x line. Clients were `psql` 15.19 and Python `psycopg` 3.3.7.
I ran a **3-node local cluster** (ports 26251-26253) with `--cache=48MiB --max-sql-memory=48MiB`
and `GOGC=40 GOMEMLIMIT=140-160MiB`, plus single-node runs for the clock-offset tests. Memory
decided this. One node with the requested `--cache=64MiB` used **227 MB anonymous + 152 MB
file-backed RSS**. My first try at three such nodes at once pushed the VM into page-cache
thrashing (load average 16, 48% iowait), so I killed them. With the Go memory limit a node used
about **145 MB anonymous + 137 MB file** RSS. The file pages are the shared 343 MB binary.
Three nodes then fit while ~400-850 MB stayed available. The VM has 1 shared CPU, so the
latencies below are local-loopback numbers with noisy tails. They are not WAN numbers.

## What it is

A **globally distributed SQL database** looks like one PostgreSQL-style database to the
application. Inside, it splits the data into many small shards, keeps each shard on 3 or 5
machines (possibly on different continents), and still runs **serializable ACID transactions**
across shards. Two systems defined this space:

- **Google Spanner** (OSDI 2012 paper; it backs Google's F1/AdWords database and is sold as
  Cloud Spanner). Its trick is **TrueTime**: GPS receivers and atomic clocks in every datacenter, and a
  clock API that returns an *interval* `[earliest, latest]` instead of a single instant. When a
  transaction commits, Spanner **waits out the uncertainty** ("commit wait", a few ms). After that,
  timestamp order is the same as real-time order everywhere.
- **CockroachDB** (2015-, open source core, written in Go, inspired by Spanner). It runs on
  ordinary NTP clocks, so it cannot know its uncertainty to the millisecond. It assumes a
  configured **maximum clock offset** (500 ms by default) and uses **hybrid logical clocks**.
  When a read finds a value that might have been written "just before" it in real time, it
  **restarts the read at a later timestamp** (an uncertainty restart) instead of waiting on every
  commit.

Analogy: two banks that both need cheques processed in the order they were written. Spanner
gives every clerk an atomic watch that says "it is 12:00:00.004 ± 0.004". A clerk stamps a
cheque and then waits 8 ms before saying "done". After that, any cheque stamped later really
was written later. CockroachDB's clerks have ordinary watches, "good to half a second". A clerk
never waits. But when a clerk reads a ledger entry stamped up to half a second *after* the
reader's own stamp, the clerk cannot tell which came first. So the reader moves their own stamp
forward and reads again.

Both are built from the same parts:

| Part | Spanner (paper) | CockroachDB (code) |
|---|---|---|
| Shard | *tablet* / *split* (a set of *directories*); a Paxos group per split | *range*: 512 MiB max by default (`config/zonepb/zone.go:257`) |
| Replication | Multi-Paxos with 10 s leader leases | Raft per range (etcd/raft fork), see [16-raft-etcd.md](16-raft-etcd.md) |
| Who serves reads/writes | Paxos leader | **leaseholder** (in 26.x usually the Raft leader, "leader leases") |
| Concurrency control | 2-phase locking (wound-wait) on the leader + MVCC | MVCC + write intents/locks + timestamp cache; optimistic **read refresh** |
| Cross-shard commit | Two-phase commit across Paxos groups, with commit wait | **Parallel commits**: one round of consensus (STAGING record) |
| Clock | TrueTime, ε ~1–7 ms | HLC + `--max-offset` 500 ms |
| Lock-free reads in the past | snapshot reads at `t ≤ t_safe` on any replica | `AS OF SYSTEM TIME` + **closed timestamps** → follower reads |
| Storage | Colossus files; SSTables, later **Ressi** (SIGMOD'17) | **Pebble**, an LSM in Go, see [08-lsm-trees.md](08-lsm-trees.md) |

```mermaid
flowchart TD
    app["Application<br/>Postgres wire protocol (pgwire)"] --> sql["SQL layer: parser, optimizer, DistSQL<br/>any node can be the gateway"]
    sql --> tcs["TxnCoordSender (kvcoord)<br/>stack of interceptors: heartbeater, seq nums,<br/>write buffer, pipeliner, committer, span refresher"]
    tcs --> ds["DistSender<br/>splits a batch by range, finds the leaseholder<br/>via the range cache (meta1/meta2 ranges)"]
    ds -- "gRPC BatchRequest" --> lh["Leaseholder replica of range r<br/>(kvserver)"]
    lh --> cm["Concurrency manager<br/>latches, lock table, timestamp cache"]
    cm --> ev["Evaluate the batch to a Pebble write batch<br/>(batcheval, storage/mvcc.go)"]
    ev --> raft["Raft proposal<br/>replicate to a quorum of 3 replicas"]
    raft --> peb["Apply to Pebble on every replica<br/>MVCC keys: key + 0x00 + wall + logical"]
    lh -. "reads at or below the closed timestamp<br/>can also go to followers" .-> fol["Follower replicas"]
```

## 1. Spanner: TrueTime and commit wait

**The idea.** Spanner wants **external consistency** (the paper also calls it linearizability):
*"if a transaction T1 commits before another transaction T2 starts, then T1's commit timestamp
is smaller than T2's"* (OSDI'12 §1). With perfect clocks you would just stamp each commit with
"now". Real clocks are wrong by some unknown amount, so Spanner makes the error **explicit and
bounded**. TrueTime (Table 1 of the paper) has three methods:

| Method | Returns |
|---|---|
| `TT.now()` | `TTinterval: [earliest, latest]`, guaranteed to contain the absolute time of the call |
| `TT.after(t)` | true if `t` has definitely passed |
| `TT.before(t)` | true if `t` has definitely not arrived |

The implementation (§3): per datacenter a set of *time masters*, most with GPS antennas, the
rest ("Armageddon masters") with atomic clocks. Every machine runs a timeslave daemon that polls
several masters. Between polls the daemon assumes the local clock drifts at most 200 µs/s. The
paper's numbers: *"ε is typically a sawtooth function of time, varying from about 1 to 7 ms over
each poll interval. ε̄ is therefore 4 ms most of the time. The daemon's poll interval is
currently 30 seconds, and the current applied drift rate is set at 200 microseconds/second,
which together account for the sawtooth bounds from 0 to 6 ms. The remaining 1 ms comes from the
communication delay to the time masters."* Check: 30 s × 200 µs/s = 6 ms. ✓

**The two rules** (§4.1.2), for a read-write transaction T with commit timestamp `s`:

- **Start**: the coordinator leader picks `s ≥ TT.now().latest`, computed after the commit
  request arrives.
- **Commit wait**: *"The coordinator leader ensures that clients cannot see any data committed by
  Ti until TT.after(si) is true."*

Why this gives external consistency: when T1 is acknowledged, `TT.after(s1)` was true, so the
absolute time is already past `s1`. T2 starts later. Its `s2 ≥ TT.now().latest`, and `latest` is
at least the true time, so `s2 > s1`. The clock's uncertainty becomes a **latency cost on
writes**. It never costs correctness.

### Computing commit wait from the paper's numbers

`s` is chosen as `TT.now().latest = t_true + ε`. Commit wait ends when `TT.now().earliest > s`,
that is when `t_true' − ε' > t_true + ε`. If ε stays about the same over those few ms, the wait is
**≈ 2ε**. The paper: *"the expected wait is at least 2 ∗ ε̄. This wait is typically overlapped
with Paxos communication."*

| Case | ε | Commit wait ≈ 2ε |
|---|---|---|
| Just after a poll (sawtooth bottom) | 1 ms | 2 ms |
| Average (ε̄) | 4 ms | **8 ms** |
| Just before the next poll (sawtooth top) | 7 ms | 14 ms |
| Measured, Table 3: 1-replica write 14.4 ms − "1D" (commit wait disabled) 9.4 ms | | **5.0 ms** |

The paper itself says *"From the 1-replica experiments, commit wait is about 5ms, and Paxos
latency is about 9ms."* 5 ms is below the 8 ms estimate. My reading (an inference) is that part
of the wait overlaps with the Paxos log write, as the paper says. Only the part of the 2ε that
sticks out past the Paxos write adds latency. For comparison, a CockroachDB transaction with the
default `max_offset = 500 ms` would need to wait ≈ 500 ms or more if it used the same scheme.
That is why CockroachDB does not commit-wait by default (section 2). When it does commit-wait
(global tables, section 6), I measured 803 ms.

```mermaid
xychart-beta
    title "Spanner write latency, ms (1D = no commit wait)"
    x-axis ["1D", "1", "3", "5"]
    y-axis "ms" 0 --> 16
    bar [9.4, 14.4, 13.9, 14.4]
```

### Paxos groups, 2PC, and lock-free snapshot reads

- **Placement**: a spanserver hosts 100–1000 tablets. Each tablet has one Paxos state machine.
  *"Our Paxos implementation supports long-lived leaders with time-based leader leases, whose
  length defaults to 10 seconds."* A *directory* (a set of rows sharing a key prefix) is the unit
  of data movement. A directory can be split into fragments served by different Paxos groups.
- **Single-group transactions** skip the transaction manager: *"the lock table and Paxos
  together provide transactionality."*
- **Multi-group transactions** run **two-phase commit**. One group's leader is the coordinator.
  Each participant leader takes write locks, picks a prepare timestamp, and logs a prepare
  record *through Paxos*. The coordinator picks `s ≥` all prepare timestamps and `≥
  TT.now().latest`, logs the commit through Paxos, **waits until `TT.after(s)`**, then tells the
  client and the participants. Because each participant is itself a replicated Paxos group, the
  coordinator failing does not block 2PC forever, as it does in classic 2PC.
- **Writes are buffered at the client** until commit (*"reads in a transaction do not see the
  effects of the transaction's writes"*). Reads in read-write transactions take read locks at the
  leader. Deadlocks are avoided with **wound-wait**. CockroachDB 26.x now also buffers writes on
  the client by default. I saw this in the experiments (section 4).
- **Snapshot reads at a timestamp are lock-free** and can run on **any replica** that is
  "sufficiently up-to-date". Each replica tracks `t_safe = min(t_Paxos_safe, t_TM_safe)`. A read
  at `t` may proceed if `t ≤ t_safe`. Prepared-but-uncommitted 2PC transactions hold `t_TM_safe`
  back. An idle Paxos leader still advances `MinNextTS` *"every 8 seconds"*. This is the same idea
  as CockroachDB's **closed timestamps** (section 6).
- **Read-only transactions** get `s_read = TT.now().latest` (or `LastTS()` for a single group) and
  then run as snapshot reads. Table 3: a read-only transaction 1.3–1.4 ms, a snapshot read
  1.2–1.3 ms.

```mermaid
sequenceDiagram
    participant C as Client
    participant L1 as Coordinator leader (group 1)
    participant L2 as Participant leader (group 2)
    participant P1 as Group 1 replicas
    participant P2 as Group 2 replicas
    C->>L1: commit (buffered writes for groups 1 and 2)
    C->>L2: writes for group 2
    L2->>L2: take write locks, choose prepare ts
    L2->>P2: Paxos write: PREPARE record
    P2-->>L2: quorum ack
    L2-->>L1: prepared at s_prepare
    L1->>L1: s = max(prepare ts, TT.now().latest)
    L1->>P1: Paxos write: COMMIT at s
    Note over L1: commit wait until TT.after(s)<br/>about 2 epsilon, overlaps the Paxos write
    P1-->>L1: quorum ack
    L1-->>C: committed at s
    L1->>L2: commit at s
    L2->>P2: Paxos write: outcome, then release locks
```

**SIGMOD 2017, "Becoming a SQL System".** The second paper covers the SQL layer on top: the query
compiler puts a **Distributed Union** operator above every table scan (`Scan(T) ⇒
DistributedUnion[shard ⊆ T](Scan(shard))`) and pulls it up the tree so filtering, aggregation and
even `TOP 5` run on the shards. Because shards split and move *during* a query, Spanner makes
queries **restartable**: every batch of results carries a restart token, and the client library
resumes transparently *"even when partial results have been consumed by user's code"*. It also
replaced the SSTable stack with **Ressi**, an LSM whose blocks are row-major across rows but
column-major inside (PAX layout), with separate "active" (latest version) and "inactive" (old
versions) files. The paper notes that strong reads at "now + epsilon" let the system skip
timestamp negotiation, and that SQL volume grew 5× in the year after SQL became the main API.

## 2. CockroachDB's clock: HLC, max offset and uncertainty intervals

**HLC.** A CockroachDB timestamp is `{wall_time int64 (ns), logical int32}`
(`pkg/util/hlc/timestamp.proto:13-27`). The clock combines the physical clock with a Lamport
counter. `Now()` (`hlc.go:422-437`):

```go
if c.mu.timestamp.WallTime >= physicalClock {
    // The wall time is ahead, so the logical clock ticks.
    c.mu.timestamp.Logical++
} else {
    // Use the physical clock, and reset the logical one.
    atomic.StoreInt64(&c.mu.timestamp.WallTime, physicalClock)
    c.mu.timestamp.Logical = 0
}
```

Every RPC carries the sender's HLC timestamp. The receiver calls `Update()` (`hlc.go:471-497`),
which jumps its own clock forward to the larger of the two. So **a causal chain of messages
always has increasing timestamps**, even if the physical clocks disagree. `UpdateAndCheckMaxOffset`
(`hlc.go:517`) refuses a remote time *"too far ahead (%s) to be trustworthy"* if it is more than
`maxOffset` past the local wall clock. A node also kills itself if its offset to half the cluster
grows too large: *"clock synchronization error: this node is more than %s away from at least half
of the known nodes"* (`pkg/rpc/clock_offset.go:469`). The tolerated offset is
`0.8 × max-offset` (`server/config.go:86`, `toleratedOffsetMultiplier = 0.8`).

**Experiment: what an HLC timestamp looks like.**

```
> select cluster_logical_timestamp(), now();
   cluster_logical_timestamp    |              now
--------------------------------+-------------------------------
 1793744500388279608.0000000000 | 2026-11-03 22:21:40.388269+00
```

The integer part is Unix nanoseconds (1793744500.388 s = 2026-11-03 22:21:40.388 UTC). The ten
decimal digits are the logical counter. Retry errors print the same thing as `wall.nanos,logical`,
e.g. `ts=1793744565.133064877,1`. The `,1` means the logical counter ticked once because the
transaction was pushed just above another transaction's read.

**Why HLC alone is not enough.** HLC orders *causally related* events. Now suppose client A
writes key k through node n2 and gets "OK". Then A tells B by phone, and B reads k through node
n1. No message went from n2 to n1. If n1's clock is 200 ms behind, B's read timestamp can be
*lower* than A's write timestamp, and B would miss a write that finished before B started in real
time. That is a stale read. Spanner avoids it with commit wait. CockroachDB instead gives every
transaction an **uncertainty interval** `(read_ts, read_ts + max_offset]`. A value written in that
window *might* have been written before the reader started, so the reader may not ignore it.

`pkg/kv/kvserver/uncertainty/interval.go:41-63`:

```go
type Interval struct {
    GlobalLimit hlc.Timestamp
    LocalLimit  hlc.ClockTimestamp
}
func (in Interval) IsUncertain(valueTs hlc.Timestamp, localTs hlc.ClockTimestamp) bool {
    ...
    if !in.LocalLimit.IsEmpty() && in.LocalLimit.Less(localTs) {
        // The reader has an observed timestamp that precedes the local timestamp of
        // this value. There is no uncertainty as the reader transaction must have
        // started before the writer transaction completed, so they are concurrent.
        return false
    }
    return valueTs.LessEq(in.GlobalLimit)
}
```

- **GlobalLimit** = `read_ts + max_offset`. This is `gul=` in error messages.
- **LocalLimit** comes from **observed timestamps** (`obs={n1@...}`). The first time a
  transaction visits node n, it records n's HLC clock. HLC clocks only move forward, so any value
  written by n's leaseholders *after* that moment has a larger local timestamp. That value
  certainly did not finish before the transaction started, so it can be ignored. This shrinks the
  interval for every node the transaction has already visited (`uncertainty/doc.go:123-145`).
- The MVCC scanner checks `p.uncertainty.IsUncertain(...)` for every newer version it steps over
  (`pkg/storage/pebble_mvcc_scanner.go:917, 1439, 1548`). If the check is true it raises
  `ReadWithinUncertaintyIntervalError`.

```mermaid
flowchart TD
    v["Reader at read_ts finds a committed version at value_ts"] --> q1{"value_ts <= read_ts ?"}
    q1 -- yes --> see["Visible: read it"]
    q1 -- no --> q2{"Has an observed timestamp for this node<br/>and value's local_ts > LocalLimit ?"}
    q2 -- yes --> ign["Ignore: written after the reader<br/>first contacted this node"]
    q2 -- no --> q3{"value_ts <= GlobalLimit<br/>(read_ts + max_offset) ?"}
    q3 -- no --> ign2["Ignore: definitely in the future"]
    q3 -- yes --> err["ReadWithinUncertaintyIntervalError"]
    err --> ref{"Can the txn refresh its earlier reads<br/>up to value_ts ?"}
    ref -- yes --> again["Bump read_ts above value_ts, re-read<br/>(invisible to the client)"]
    ref -- no --> r40001["40001 to the client:<br/>restart transaction"]
```

**Experiment: an uncertainty restart, caught live (3 nodes).** I timed it so the read hits a node
the transaction has not visited yet. T1 runs on gateway n1. It first reads id=519, whose
leaseholder is n1. So T1 has an observed timestamp only for n1. 100 ms later T2, connected to
n2, writes id=1, whose leaseholder is n2, and commits. Then T1 reads id=1. I ran the script (`unc.py`) twice: once as is, and once with a T3 that
overwrites id=519 so that T1's first read becomes stale. Output abbreviated:

```
== case: refresh can succeed
T1@n1 read local: [(2,)]
T2@n2 write remote: ok
T1 read remote: [(967,)]
T1 commit: ok
   trace: r89: sending batch 1 Get to (n1,s1):1
   trace: r98: sending batch 1 Get to (n2,s2):2        <- hits the uncertain value
   trace: r89: sending batch 1 Refresh to (n1,s1):1    <- re-validate read of 519 at a higher ts
   trace: r98: sending batch 1 Get to (n2,s2):2        <- read again, now sees 967
== case: refresh will fail   (T3 overwrote id=519 in between)
T1 read remote: ERR 40001: restart transaction: TransactionRetryWithProtoRefreshError:
  ReadWithinUncertaintyIntervalError: read at time 1793744967.925026286,0 encountered previous
  write with future timestamp 1793744968.032046343,0 within uncertainty interval
  `t <= (local=1793744968.044009186,0, global=1793744968.425026286,0)`;
  observed timestamps: [{1 1793744967.925026286,0} {2 1793744968.044009186,0}]
```

All the numbers fit the model. The value is 107 ms newer than T1's read timestamp. That is
inside the 500 ms window: `global` = read + 500.000 ms exactly. n2's observed timestamp (`local`)
was taken *when T1 reached n2*, 12 ms after the write. So the write is not "certainly after" T1
and must be treated as uncertain. In the first case the client saw nothing, because the
**span refresher** quietly moved T1 forward (section 4). In the second case the refresh failed,
because id=519 had changed, and the client got 40001.

**Clock skew: what I could and could not simulate.** CockroachDB reads wall time through Go's
`time.Now()`, which uses the vDSO `clock_gettime(CLOCK_REALTIME)` directly. So `LD_PRELOAD`
fakers such as libfaketime do not reach it. Linux time namespaces only offset `MONOTONIC` and
`BOOTTIME`. Changing the VM's real clock would disturb other workloads. I found no
environment-variable knob in `pkg/util/hlc` or `pkg/rpc` (`grep envutil.*CLOCK|OFFSET|SKEW` found
nothing). Skew is injected only through test-only `WallClock` implementations (`hlc.NewClock(wallClock,
...)`, `hlc.go:233`). The binary has `--max-offset`, `--disable-max-offset-check` and
`--clock-device` (PTP). So I varied **`--max-offset`** instead. It moved `gul` exactly: at 250 ms,
an error showed `min=1793745609.765857843` and `gul=1793745610.015857843`, which is +250.000 ms.
It also changed the commit wait of global tables (section 6). What happens under real skew
beyond max-offset, read from the code: a node that sees its offset to the majority above
0.8 × max-offset fatals itself (`clock_offset.go:469`). A remote timestamp more than max-offset
ahead is rejected (`hlc.go:517-535`). Skew *within* max-offset is safe, and only makes
uncertainty restarts more likely.

## 3. Ranges, Raft and leases

**Ranges.** The whole keyspace (system tables, then `/Table/<id>/<index>/<pk>...`) is one
sorted map cut into **ranges**. The defaults are in `DefaultZoneConfig()`
(`config/zonepb/zone.go:253-259`): `RangeMaxBytes: 512 << 20`, min 128 MiB, `NumReplicas: 3`,
`TTLSeconds: 4 * 60 * 60` (GC TTL 4 h; older versions used 25 h). The range descriptors live in
two levels of meta ranges (`/Meta1`, `/Meta2`) that DistSender caches.

**Raft per range.** Each range is its own Raft group (thousands per node). Raft's logic is the
one in [16-raft-etcd.md](16-raft-etcd.md), from an etcd/raft fork in `pkg/raft`. Raft
**leadership** and the **lease** are separate concepts:

- The **leaseholder** is the one replica allowed to serve consistent reads and to evaluate writes.
  Reads at the leaseholder need no Raft round trip. Writes are evaluated there, then proposed to
  Raft.
- Lease types (`roachpb/data.go:1981-1993`): `LeaseExpiration` (*"allows range operations while
  the wall clock is within the expiration timestamp"*), `LeaseEpoch` (tied to the node-liveness
  epoch), and the new **`LeaseLeader`** (*"allows range operations while the replica is
  guaranteed to be the range's raft leader"*). Leader leases rely on **store liveness** (each
  store promises "support" to others for a few seconds) plus **Raft leader fortification**, so
  the leader knows no other leader can be elected while it holds support.

**Experiment: ranges, splits, replicas, leaseholders.**

```
> alter table bank.acct split at values (250),(500),(750);
> select start_key,end_key,range_id,replicas,voting_replicas,lease_holder
    from [show ranges from table bank.acct with details];
  start_key   |   end_key    | range_id | replicas | voting_replicas | lease_holder
--------------+--------------+----------+----------+-----------------+--------------
 …/<TableMin> | …/1/250      |       98 | {1,2,3}  | {1,2,3}         |            2
 …/1/250      | …/1/500      |       88 | {1,2,3}  | {1,2,3}         |            3
 …/1/500      | …/1/750      |       89 | {1,2,3}  | {1,2,3}         |            1
 …/1/750      | <after:/Max> |       90 | {1,2,3}  | {1,2,3}         |            2
> select lease_holder, count(*) from [show cluster ranges with details] group by 1;
 1 | 36      2 | 28      3 | 27            (91 ranges in a fresh cluster)
```

Up-replication was fast. Polling every 5 s after n3 joined: 13 of 90 ranges had 3 replicas, then
49 of 90, then 91 of 91, all within about 30 s. The Raft state per replica comes from the HTTP status endpoint
`/_status/raft`. For range 1: n3 `StateLeader` with `progress` for replicas 1, 2, 3, while n1 and
n2 are `StateFollower`, all at `applied: 78` and `lead: 3`. The lease record of r88 had
`"epoch":"0"`, `"expiration":null`, `"term":"7"`. That is a **leader lease** bound to Raft term 7.
`kv.raft.leader_fortification.fraction_enabled = 1`.

**Experiment: kill the leaseholder (`kill -9` on a node PID I started).** I moved the lease of r98
(id=1) to n2 (`ALTER RANGE 98 RELOCATE LEASE TO 2`). A probe on n1 ran `UPSERT` + `SELECT` of
id=1 every 20 ms. Then I SIGKILLed n2:

| Run | kill at (unix s) | first op after kill | op finished | stall | what the client saw |
|---|---|---|---|---|---|
| 1 | (not logged) | | | **6.54 s** | 1 error: `result is ambiguous: ... Put, EndTxn(parallel commit)` |
| 2 | 1793745076.090 | 1793745076.108 | 1793745080.606 | **4.50 s** | same 1 ambiguous error, then normal |

After the stall the lease was on n1. Run 2 had 732 ops and 1 error in 25 s. The **ambiguous
result** error is important. The write was in flight to n2 when n2 died, so the gateway cannot
know whether it committed. CockroachDB reports that honestly and does not guess. The design
budget for this case is in the comment above `defaultRangeLeaseDuration`
(`pkg/base/config.go:148-198`, generated by `TestDefaultRaftConfig`):

```
// Leader lease acquisition (including raft election):
// - Store Liveness heartbeat offset (0-1 heartbeat interval) [-1.00s - 0.00s]
// - Store Liveness expiration (constant)                     [ 3.00s - 3.00s]
// - Store Liveness withdrawal (0-1 withdrawal interval)      [ 0.00s - 0.10s]
// - Raft election timeout jitter (random election jitter)    [ 0.00s - 2.00s]
// - Election (3x RTT: prevote, vote, append)                 [ 0.03s - 1.20s]
// - Lease acquisition (1x RTT: append)                       [ 0.01s - 0.40s]
// Total latency                                              [ 2.04s - 6.70s]
```

Both measured stalls (4.50 s, 6.54 s) are inside 2.04–6.70 s. The Raft tick is 500 ms, the
election timeout 4 ticks (+ jitter), and expiration-based leases last 6 s (`config.go:198-293`).

```mermaid
xychart-beta
    title "Stall after kill -9 of leaseholder, s"
    x-axis ["budget min", "run 2", "run 1", "budget max"]
    y-axis "seconds" 0 --> 7
    bar [2.04, 4.50, 6.54, 6.70]
```

Side note, unexplained: a SIGKILLed store could not always be reopened in this VM. 2 of 4
`kill -9`s left a store that failed WAL replay (`pebble/record: unexpected EOF`, `zeroed chunk`,
in a WAL that was *not* the newest). Both times this blocked `cockroach debug keys` and once a
restart. The other two restarted fine. I did not find the cause. It may come from this VM's
filesystem layer. I would not read it as a Pebble bug without reproducing it on a normal kernel.

## 4. Transactions: intents, the transaction record, and the interceptor stack

**The model.** A write in a transaction lays down a **write intent**: a provisional MVCC value at
the transaction's timestamp, plus an exclusive lock that points to the transaction. Each
transaction has a **transaction record** stored as a range-local key near its first write
(`/Local/Range/<anchor key>/Transaction/<uuid>`). Its status is `PENDING`, `STAGING`,
`COMMITTED`, `ABORTED` or `PREPARED` (`roachpb/data.proto:319-348`). A reader that runs into an
intent looks up the record. If the record says committed, the reader treats the intent as a
value (and resolves it). If the coordinator stopped heartbeating, the reader **pushes** it:
it aborts the transaction, or moves its timestamp forward.

Committing is one write to the record. Afterwards the intents are **resolved asynchronously**
into plain values. Compare the database-wide commit log in PostgreSQL
([23-postgresql.md](23-postgresql.md), `pg_xact` + `HeapTupleSatisfiesMVCC`). CockroachDB
distributes that "is xid committed?" lookup. Each intent points at its own record.

The client side is a **stack of interceptors** in `TxnCoordSender`
(`kvcoord/txn_coord_sender.go:289-320`):

```go
tcs.interceptorAlloc.arr = [...]txnInterceptor{
    &tcs.interceptorAlloc.txnHeartbeater,      // keeps the record alive (PENDING) every ~1s
    &tcs.interceptorAlloc.txnSeqNumAllocator,  // sequence numbers for savepoints/idempotence
    &tcs.interceptorAlloc.txnWriteBuffer,      // NEW: buffer writes on the gateway until commit
    &tcs.interceptorAlloc.txnPipeliner,        // async consensus for writes, QueryIntent proofs
    &tcs.interceptorAlloc.txnCommitter,        // parallel commits (STAGING)
    &tcs.interceptorAlloc.txnSpanRefresher,    // read refreshes instead of restarts
    &tcs.interceptorAlloc.txnMetricRecorder,
}
```

**Write buffering** (`txn_interceptor_write_buffer.go:79-104`) is on by default in this version
(`kv.transaction.write_buffering.enabled = t`). It works like Spanner's client-side buffering:
*"txnWriteBuffer is a txnInterceptor that buffers transactional writes until commit time"*. The
reasons it gives are more batching, removing redundant writes, local read-your-writes, and
passively hitting the 1-phase-commit path. What it does replicate early is **locks**. The
experiment below shows this.

**Pipelining** (`txn_interceptor_pipeliner.go:125-170`): *"pipelines transactional writes by using
asynchronous consensus"*. A write returns to the SQL layer as soon as it has been *evaluated* at
the leaseholder, before Raft has replicated it. The pipeliner remembers it as an **in-flight
write**. Later requests to the same key, and the final commit, carry a `QueryIntent` that
*proves* the write landed. Without pipelining, an N-statement transaction pays N consensus round
trips. With it, it pays about one, at commit.

**Experiment: the transaction record and the locks, in raw Pebble form.** T1 ran
`UPSERT INTO hist VALUES (2,'INTENT2'),(3,'INTENT3')` and stayed open for ~40 s. Then I stopped
n3 (SIGTERM) and dumped its store with `cockroach debug keys --values`. The Raft log entries
contain the replicated write batches:

```
Put: /Table/107/1/2/0/Exclusive/04cee900-7509-48ad-97e8-693cd19802be: 1793745170.769184178,0
     txn={id=04cee900 key=/Table/107/1/2/0 iso=Serializable pri=0.02563922 epo=0 ts=1793745170.769184178,0 ...} 
Put: /Table/107/1/3/0/Exclusive/04cee900-...: ...
Put: 0,0 /Local/Range/Table/107/1/2/0/Transaction/"04cee900-7509-48ad-97e8-693cd19802be":
     meta={id=04cee900 key=/Table/107/1/2/0 ... ts=1793745170.769184178,0 ...} lock=true stat=PENDING
     ... (the same record re-written 47 times in all: one heartbeat per second)
Put: ... /Transaction/"04cee900-...": meta={... ts=1793745212.315587865,0 min=1793745170.769184178,0} stat=PENDING
```

What this shows:

- The **record** lives at `/Local/Range/<key of first write>/Transaction/<txn id>`. That puts it
  in the same range as key `/Table/107/1/2/0`, its *anchor*. Its status is `PENDING`. The
  heartbeater rewrote it about once a second. In the last copy `ts` moved forward 41.5 s while
  `min` (the original start) stayed fixed. My reading of that last bump (an inference): someone
  pushed the old transaction's timestamp, likely the closed-timestamp / GC machinery or the
  shutdown.
- With write buffering, the provisional values `'INTENT2'`, `'INTENT3'` were **never sent**. They
  sat in the gateway's memory. Only **replicated exclusive locks** on keys 2 and 3 were written
  through Raft. The real intents would appear only in the commit batch.
- Earlier schema-change transactions in the same dump show the full **parallel-commit
  lifecycle** of a record. The same record `e45a2a6a` appears first as `stat=STAGING ... ifw=2`
  (2 in-flight writes), then as `stat=COMMITTED`, then as a `Delete` once all intents were
  resolved and the record was no longer needed.

```mermaid
stateDiagram-v2
    [*] --> PENDING: first heartbeat (about 1 s) or first write
    PENDING --> PENDING: heartbeat / timestamp push
    PENDING --> STAGING: EndTxn sent in parallel with<br/>the last writes (in-flight writes listed)
    STAGING --> COMMITTED: all in-flight writes proven<br/>(async, by the coordinator)
    STAGING --> ABORTED: recovery finds a missing write<br/>and prevents it
    PENDING --> ABORTED: pushed after heartbeats stop,<br/>or rollback
    COMMITTED --> [*]: intents resolved, record deleted
    ABORTED --> [*]: intents removed, record deleted
```

## 5. Parallel commits and read refreshes: when a commit is "done"

**Parallel commits** (RFC `docs/RFCS/20180324_parallel_commit.md`): *"Cut the commit latency for
the final batch of a transaction in half, from two rounds of consensus down to one"*. A naive
commit is two consensus rounds: write the intents, *then* write `COMMITTED` to the record.
Instead the client sends `EndTxn` **together with** the last writes and puts the record in
**STAGING**, listing the writes still in flight. The committer's definition of "committed"
(`txn_interceptor_committer.go:50-60`):

```
//  1. a transaction is *explicitly committed* if it has a transaction record with
//     a COMMITTED status
//  2. a transaction is *implicitly committed* if it has a transaction record with
//     a STAGING status and intents written for all writes declared as "in-flight"
//     on the transaction record at equal or lower timestamps than the transaction
//     record's commit timestamp
```

So once all of those parallel writes succeed, the transaction **is committed**, and the client
gets "OK" after **one** round of consensus. The coordinator then flips the record to COMMITTED and
resolves intents in the background. If the coordinator dies in between, any reader that meets a
STAGING record runs **transaction recovery**. It checks every in-flight write. If one is missing,
it writes a marker that keeps it from landing and aborts the transaction. If all are present, it
marks the transaction committed.

The client's view in the crash test fits this. The batch that died with n2 was printed as
`Put [/Table/106/1/1/0], EndTxn(parallel commit) [/Table/106/1/1/0]`.

```mermaid
sequenceDiagram
    participant G as Gateway (TxnCoordSender)
    participant A as Range A leaseholder<br/>(holds txn record)
    participant B as Range B leaseholder
    G->>A: Put k1 + EndTxn(STAGING, in-flight k1 and k2)
    G->>B: Put k2 (in parallel)
    A->>A: Raft: intent k1 + record STAGING
    B->>B: Raft: intent k2
    A-->>G: ok (STAGING)
    B-->>G: ok
    Note over G: implicitly committed now.<br/>Reply to the client after ONE consensus round
    G->>A: async: EndTxn COMMITTED, resolve k1
    G->>B: async: resolve intent k2
```

**Read refreshes** (`txn_interceptor_span_refresher.go:59-99`). Under SERIALIZABLE, all of a
transaction's reads and writes must happen at one timestamp. But a write can be **pushed** to a
later timestamp. The leaseholder's **timestamp cache** (`replica_tscache.go:412`, `rTS, rTxnID :=
r.store.tsCache.GetMax(...)`) records the latest read on every key span. A write under an
existing read is moved above it. That preserves the reader's view and costs the writer a later
timestamp. A `WriteTooOld` error (`storage/mvcc.go:2643-2659`: *"This is the case where we're
trying to write under a committed value"*) pushes it too, and so does an uncertain value. Instead
of restarting the whole transaction, the span refresher keeps the **read spans** (bounded by
`kv.transaction.max_refresh_spans_bytes`) and sends a `Refresh` request. That asks: "did anything
change in these spans between my old and new timestamp?" If nothing did, the transaction just
moves forward.

**Experiment: four conflicts and their causes (single node, `conflict.py`, `c3.py`).**

| Scenario | Who fails | Error (excerpt) | Cause |
|---|---|---|---|
| **Write skew**: T1 reads 1 writes 2, T2 reads 2 writes 1 | T1 at COMMIT | `RETRY_SERIALIZABLE ... ts=...133064877,1 min=...132754182,0` | T2's read of key 2 bumped the tscache, so T1's write to 2 was pushed +0.31 ms. T1 must refresh its read of key 1, and key 1 now has T2's write/lock on it (inference from the outcome), so the refresh fails |
| **Lost update**: both read 3, T1 writes + commits, T2 writes | T2 at its UPDATE | `WriteTooOldError: write for key /Table/106/1/3/0 at timestamp ...141498762,0 too old; must write at or above ...141498762,2` | UPDATE does a locking read (`Scan ... lock Exclusive`) and finds T1's newer committed version. T2 had already read the old value, so a refresh cannot help |
| **Blind write under a newer read**, T1's ts fixed by `cluster_logical_timestamp()` | T1 at COMMIT | `RETRY_SERIALIZABLE`, `ts=...204841300,1 min=...153783898,0` | the tscache pushed T1 51 ms forward. Normally a refresh fixes this, but the builtin **fixes the commit timestamp**, so it cannot move |
| Same, without the builtin | nobody | commit ok | KV trace: `Put, 1 EndTxn` → `sending batch 2 Refresh` → `Put` → `EndTxn`: a server-invisible refresh |
| **WriteTooOld**: T1 reads 6, T2 writes 6 + commits, T1 writes 6 | T1 at UPDATE | `WriteTooOldError ... must write at or above ...208023307,1` | T1 would overwrite a version newer than its read |

The two refresh outcomes appeared side by side in `c3.py`. Without the builtin the trace was
`r91: sending batch 1 Put, 1 EndTxn` → `r91: sending batch 2 Refresh` → `Put` → `EndTxn`, and
the commit succeeded. With `cluster_logical_timestamp()` the trace stops after the first
`EndTxn` and the client gets 40001. The extra round trips are the price of an optimistic,
refresh-based protocol. FoundationDB has no such rescue: it checks read conflicts once, at commit,
in the resolvers, and aborts if they fail ([24-foundationdb.md](24-foundationdb.md)). CockroachDB
first tries to move the transaction forward in time.

## 6. Closed timestamps, follower reads, and "global" tables (CockroachDB's commit wait)

**Closed timestamps** are CockroachDB's `t_safe`. A leaseholder promises that it will never
again accept a write at or below some timestamp `C` on a range. With that promise, any follower
that has applied the log up to that point can serve reads at `ts ≤ C`, with no lease and no
round trip to the leaseholder. `C` reaches the followers in two ways. It rides on Raft commands
(`closed_timestamp` in every log entry; I saw `raft_closed_timestamp:<wall_time:...>` in
`RangeAppliedState` in the dump). For idle ranges a **side transport** sends it every
`kv.closed_timestamp.side_transport_interval = 200ms`. The usual target is
`now − kv.closed_timestamp.target_duration` (**3 s**). The follower check
(`replica_follower_read.go:53-56`):

```go
requiredFrontier := ba.RequiredFrontier()
maxClosed := r.getCurrentClosedTimestamp(ctx, requiredFrontier /* sufficient */, appliedLAI, ...)
canServeFollowerRead := requiredFrontier.LessEq(maxClosed)
```

`RequiredFrontier` is the transaction's read timestamp, write timestamp or *global uncertainty
limit*, whichever is highest (`roachpb/data.go:1161`). So a present-time read can only be served
by a follower if `C` is at least `now + max_offset`.

`follower_read_timestamp()` picks a timestamp old enough to be closed everywhere
(`pkg/kv/followerreads/followerreads.go:32-43`):
`return -targetDuration - sideTransportInterval - slack` = −(3 s + 0.2 s + 1 s) = **−4.2 s**.

```
> select now() - follower_read_timestamp() as follower_lag;
 00:00:04.199893
```

**Experiment: follower read vs leaseholder read (3 nodes, gateway n1).** I read id=300 (range
r88, leaseholder n3) both ways with KV tracing on:

```
r88: sending batch 1 Get to (n3,s3):3     <- normal read: goes to the leaseholder n3
r88: sending batch 1 Get to (n1,s1):1     <- AS OF SYSTEM TIME follower_read_timestamp(): served by local follower n1
```

**Global tables: CockroachDB's version of commit wait.** For read-mostly data you can set the
zone config `global_reads = true` (the `GLOBAL` table locality in multi-region databases). Its
range then uses the `LEAD_FOR_GLOBAL_READS` closed-timestamp policy. The leaseholder closes
timestamps *in the future*, so every follower can serve *present-time* reads. The cost: a write
must be at a timestamp above that future closed timestamp, so it is a **future-time write**, and
the writer must **commit-wait** until its clock passes the commit timestamp. This is exactly
Spanner's rule. `TxnCoordSender.maybeCommitWait` (`txn_coord_sender.go:674-719`):

```go
commitTS := tc.mu.txn.WriteTimestamp
...
if waitUntil.LessEq(tc.clock.Now()) {
    // No wait fast-path. This is the common case for most transactions. Only
    // transactions who have their commit timestamp bumped into the future will
    // need to wait.
    return nil
}
...
err := tc.clock.SleepUntil(ctx, waitUntil)
```

The lead comes from `closedts/policy.go:24-104`:
`closed_ts_at_sender = now + max_offset + max(1.5·RTT + 20ms, 0.5·RTT + side_transport_interval
+ pacing)`, plus a `bufferTime` of 25 ms. With no latency info the RTT is `DefaultMaxNetworkRTT
= 150ms`: `500 + max(245, 75+200+10) + 25 = 810 ms`. The comment says *"By default, this leads
to a closed timestamp target that leads the senders current clock by 800ms."*

**Experiment: commit wait, measured (single node, 25 UPSERTs each, after 30 s for the span
config to apply).**

| `--max-offset` | UPSERT into `global_reads` table, p50 | min / max | normal table p50 | lead predicted by `policy.go` |
|---|---|---|---|---|
| 500 ms (default) | **803.1 ms** (two runs: 803.1, 803.4) | 672.6 / 834.4 (run 2: 801.6 / 804.9) | 1.2–2.0 ms | 810 ms |
| 250 ms | **401.4 ms** | 400.3 / 611.4 | 1.1 ms | 560 ms |
| 100 ms | **401.3 ms** | 399.3 / 407.6 | 1.1 ms | 410 ms |

The trace of one 250 ms write shows the mechanism:
`bumped write timestamp due to closed ts: 1793745594.399319081,1` →
`performing commit-wait sleep for ~433.840887ms` → `completed commit-wait sleep, took
433.904005ms`. Reads of the global table stayed fast (p50 0.9 ms). The 500 ms and 100 ms rows
match the formula. The 250 ms row (401 ms, not ~560 ms) does **not**, and I could not explain it
from the source I read. The source is a month older than the binary, so the policy calculation
may differ in v26.3.4. Treat that row as measured but unexplained.

```mermaid
xychart-beta
    title "p50 UPSERT into global_reads table, ms"
    x-axis ["max-offset 500ms", "max-offset 250ms", "max-offset 100ms", "normal table"]
    y-axis "ms" 0 --> 900
    bar [803.1, 401.4, 401.3, 1.2]
```

So the two systems make opposite default bets. **Spanner** pays ~2ε ≈ 5–8 ms on *every*
read-write commit and gets cheap, strong reads anywhere. **CockroachDB** pays nothing at commit
and instead pays (a) occasional uncertainty restarts, (b) reads that must go to the leaseholder
unless they are stale by ~4.2 s, and (c) ~800 ms writes only for tables you mark global.

## 7. MVCC on Pebble: the key encoding, history and GC

CockroachDB stores everything in **Pebble**, its Go rewrite of RocksDB (an LSM tree: memtable +
WAL, sorted SSTables in levels, compaction; see [08-lsm-trees.md](08-lsm-trees.md)). MVCC versions
are separate Pebble keys with the timestamp as a suffix (`storage/mvcc_key.go:152-174`):

```
// [key] [sentinel] [timeWall] [timeLogical] [timeLength]
// [key] [sentinel] [timeWall] [timeLength]
// [key] [sentinel]
// sentinel:      separates key and timestamp          (1 byte: 0x00)
// timeWall:      Timestamp.WallTime                   (8 bytes: big-endian uint64)
// timeLogical:   Timestamp.Logical                    (4 bytes: big-endian uint32)
// timeLength:    encoded timestamp length inc. itself (1 byte: uint8)
```

The comparator (`cockroachkvs.Comparer`, used by `EngineComparer` in `storage/pebble.go:605`)
sorts the same user key's versions **newest first**. So a read at `ts` seeks to `key@ts` and the
first entry it finds is the visible version. Locks and intents' metadata live in a separate
**lock-table keyspace** (`/Local/Lock/...`). In earlier versions they lived inline next to the
value.

**Experiment: one row's history, in SQL and as raw Pebble keys.** I inserted `(1,'v1')`, updated
to `v2` and `v3` 1.1 s apart, then deleted it:

```
> select * from hist;                                   -> (0 rows)
> select * from hist as of system time '-1.5s';         -> 1 | v2
> select * from hist as of system time '-2.5s';         -> 1 | v1
> select * from hist as of system time '-3.5s';         -> ERROR: relation "hist" does not exist
```

The last line is a nice detail. The table *descriptor* is MVCC data too, so 3.5 s ago the table
had not been created yet. `cockroach debug keys` on the store printed the four versions:

```
1793745138.297174598,0 /Table/107/1/1/0 (0xf38989880018e4a9b319c97a4609): ""             <- DELETE = empty tombstone
1793745137.179380791,0 /Table/107/1/1/0 (0xf38989880018e4a9b2d7294c3709): "...\x02v3"
1793745136.069402719,0 /Table/107/1/1/0 (0xf38989880018e4a9b29500605f09): "...\x02v2"
1793745134.957045562,0 /Table/107/1/1/0 (0xf38989880018e4a9b252b3273a09): "...\x02v1"
```

Decoding the first raw key, `f3 89 89 88 00 18e4a9b319c97a46 09`:

| Bytes | Meaning |
|---|---|
| `f3` | table ID 107, as an order-preserving varint (`0x88 + 107 = 0xf3`, the 1-byte form for small values) |
| `89` | index ID 1 (the primary key), `0x88 + 1` |
| `89` | primary-key value 1 |
| `88` | column family 0 |
| `00` | sentinel: end of the user key |
| `18e4a9b319c97a46` | wall time, big-endian = 1793745138297174598 ns |
| (none) | logical = 0, omitted |
| `09` | timestamp length incl. itself = 8 + 1 |

The value starts with a 4-byte checksum and a tag, then the column data (`\x02v3`). Old versions
stay until **MVCC GC** removes those older than the zone's `gc.ttlseconds`. Reading below the GC
threshold is refused:

```
> alter table acct configure zone using gc.ttlseconds = 60;    -- (wait ~10 s to propagate)
> select count(*) from acct as of system time '-3m';
ERROR:  batch timestamp 1793744982.990340499,0 must be after replica GC threshold 1793745089.301012913,0 (r98: /Table/106{-/1/250})
> select count(*) from acct as of system time '-50s';
 1000
```

This is the CockroachDB counterpart of PostgreSQL's VACUUM ([23-postgresql.md](23-postgresql.md),
section 5). There, old tuple versions sit in the heap page until vacuum. Here, they are extra
LSM keys until a GC request writes point deletions, and compaction drops the bytes.

**Experiment: latencies on a local 3-node cluster (gateway n1, 200 ops each, `lat3.py`).**

| Operation | p50 | p90 | p99 |
|---|---|---|---|
| read, gateway is leaseholder | 0.61 ms | 0.85 | 7.81 |
| read, leaseholder on another node | 0.87 ms | 3.20 | 10.29 |
| follower read (`follower_read_timestamp()`), leaseholder elsewhere | 0.75 ms | 1.31 | 10.38 |
| write 1 row (1PC), gateway is leaseholder | 3.90 ms | 6.94 | 19.54 |
| write 1 row (1PC), leaseholder elsewhere | 4.07 ms | 8.31 | 17.89 |
| write 2 rows in 2 ranges (parallel commit) | 13.90 ms | 26.30 | 319.85 |

On one node the same single-row UPSERT was 1.20 ms p50 and the 2-range write 8.84 ms. So Raft
replication to 2 followers, plus an fsync each on one shared disk, added roughly 2.7 ms here
(rough, because the two runs used different memory settings). On loopback
the follower read saves only ~0.1 ms. Across regions it would save a whole WAN round trip, which
this VM cannot show. The 2-range write costs ~3.5× a 1PC write even with parallel commits. A
1-range transaction takes the **one-phase commit** fast path (no record, no intents: the values
are written directly). A 2-range one has to write a STAGING record and intents, then resolve them.
On a single shared CPU and disk, that background work competes with the next transaction.

```mermaid
xychart-beta
    title "CockroachDB p50 latency, 3 local nodes, ms"
    x-axis ["read local LH", "read remote LH", "follower read", "1PC write local", "1PC write remote", "2-range write"]
    y-axis "ms" 0 --> 15
    bar [0.61, 0.87, 0.75, 3.90, 4.07, 13.90]
```

## Things that make Spanner and CockroachDB special

- **Time is part of the protocol.** Spanner turns clock error into a bounded wait. TrueTime ε
  of 1–7 ms gives a commit wait of ≈ 2ε. The paper's own Table 3 shows ~5 ms (14.4 − 9.4).
  CockroachDB turns clock error into a read-side window (`gul = read_ts + 500 ms`, seen exactly
  in the errors) and a self-kill rule at 0.8 × max-offset.
- **HLC with observed timestamps** cuts the uncertainty window to almost nothing for nodes a
  transaction has already visited. The live error showed `local=` only 12 ms after the write,
  against `global=` 500 ms after the read.
- **Optimistic transactions that can move in time.** Pushes, the timestamp cache, and refresh
  spans let a serializable transaction commit at a later timestamp with no client retry. The
  trace showed `Refresh` and then success. You still see 40001 when a refresh cannot work. I
  reproduced 5 such cases with distinct causes.
- **One consensus round per transaction.** Pipelining moves consensus off the per-statement path.
  Parallel commits makes the commit itself one round, using a STAGING record whose
  STAGING → COMMITTED → deleted lifecycle is visible in the Raft log. 26.x adds client-side write
  buffering, so before commit only locks are replicated.
- **Leases tied to Raft leadership** (leader leases + store liveness): failover budget
  2.04–6.70 s. I measured 4.50 s and 6.54 s, with one honest "ambiguous result" error.
- **Reads in the past are free and replica-local.** Spanner's `t_safe` and CockroachDB's closed
  timestamps both turn "nobody will write below T any more" into lock-free reads on any replica.
  Push the closed timestamp *into the future* and CockroachDB gets present-time follower reads,
  paying Spanner-style commit wait instead (803 ms at the default offset).
- **Everything is a key in one sorted map**: table data, descriptors (hence "relation does not
  exist" in the past), range descriptors, transaction records. All of it is in Pebble, versioned
  as `key\x00<wall><logical><len>`.

## Where to start reading

1. Spanner OSDI'12: §3 (TrueTime, Table 1), §4.1.2 (the start and commit-wait rules, with proof),
   §4.1.3 (`t_safe`), §4.2.1 (2PC), Table 3 (commit wait ≈ 5 ms). Then SIGMOD'17 §3 (Distributed
   Union), §5 (query restarts), §7 (Ressi).
2. `pkg/util/hlc/hlc.go`: `Now` (`:411-437`), `Update` (`:471-497`), `UpdateAndCheckMaxOffset`
   (`:517`). Then `pkg/kv/kvserver/uncertainty/doc.go` (a numbered tour, D1–D…) and
   `interval.go:41-63`.
3. `pkg/kv/kvclient/kvcoord/txn_coord_sender.go:289-320` (the interceptor stack), `:674-719`
   (`maybeCommitWait`). Then the interceptors' header comments: `txn_interceptor_write_buffer.go:79`,
   `txn_interceptor_pipeliner.go:125`, `txn_interceptor_committer.go:33-120`,
   `txn_interceptor_span_refresher.go:59`.
4. `docs/RFCS/20180324_parallel_commit.md`, `20191108_closed_timestamps_v2.md`,
   `20180603_follower_reads.md`, `20200811_non_blocking_txns.md` (the "Commit Wait: Not Just for
   the Cool Kid With the Fancy Hardware" section at `:624` compares directly with Spanner).
5. Server side: `replica_send.go:448` (`executeBatchWithConcurrencyRetries`),
   `concurrency/concurrency_control.go:27` (the `Manager` comment: latches, lock table, pushes),
   `concurrency/lock_table.go:186`, `replica_tscache.go:397`, `replica_follower_read.go:27`,
   `closedts/policy.go:24`, `leases/build.go:370` (`leaseType`), `pkg/base/config.go:148`
   (failover budget).
6. Storage: `pkg/storage/mvcc_key.go:152` (encoding), `mvcc.go:1401` (`MVCCGet`), `:2251`
   (`mvccPutInternal`, WriteTooOld at `:2643`), `pebble_mvcc_scanner.go:806` (uncertainty errors).
7. Try it (about 280 MB RSS per node with `GOMEMLIMIT`):
   ```bash
   curl -sSL https://binaries.cockroachdb.com/cockroach-latest.linux-amd64.tgz | tar xz
   C=./cockroach-v*/cockroach
   for i in 1 2 3; do GOMEMLIMIT=140MiB $C start --insecure --store=n$i --cache=48MiB \
     --max-sql-memory=48MiB --listen-addr=127.0.0.1:2625$i --http-addr=127.0.0.1:2808$i \
     --join=127.0.0.1:26251,127.0.0.1:26252,127.0.0.1:26253 --background; done
   $C init --insecure --host=127.0.0.1:26251
   psql "postgresql://root@127.0.0.1:26251/defaultdb?sslmode=disable"
     -- show ranges from table t with details;  select cluster_logical_timestamp();
     -- set tracing = kv; ...; select message from [show kv trace for session];
     -- select * from t as of system time follower_read_timestamp();
     -- alter table t configure zone using global_reads = true;   -- then time an UPSERT
   curl -s http://127.0.0.1:28081/_status/raft | jq '.ranges["1"]'
   $C debug keys n1 --values      # on a stopped node's store
   ```

---

[← 43. Signal protocol](43-signal.md) · [Index](README.md) · [45. Dynamo, Cassandra, ScyllaDB →](45-dynamo-cassandra-scylla.md)

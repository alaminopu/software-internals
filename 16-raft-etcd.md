# Raft through etcd: elections, the log, and MVCC on top

Source read: `etcd-io/raft` at `c51f010` (2026-10-23) and `etcd-io/etcd` at `4b0b745`
(2026-11-02), a blobless sparse checkout of `server/etcdserver/` and `server/storage/`.
etcd `main` pins `go.etcd.io/raft/v3 v3.7.0` (`server/go.mod:30`); raft `main` is a little
newer, so a few line numbers may differ from what the release binary runs.
Experiments: the prebuilt **etcd v3.7.3** release (`etcd`, `etcdctl`; Go 1.26.10,
linux-amd64) on the VM (1 CPU, ext4). Three members on `127.0.0.1` ports `12379/22379/32379`
with the default 100 ms heartbeat and 1000 ms election timeout. I killed the leader five
times, wrote keys, watched from old revisions, compacted, forced Raft snapshots with
`--snapshot-count 200`, added and promoted a learner, and timed 400 puts and reads per case
with `curl` against etcd's JSON gateway.

## What it is

A **consensus** protocol lets a group of machines agree on one ordered list of commands,
even when some of them crash or the network drops messages. If every machine applies the
same commands in the same order to the same starting state, they all end up with the same
state. That is a **replicated state machine**, and it is how you build a database that
survives losing a server without losing a write.

**Raft** (Ongaro and Ousterhout, 2014) is the consensus protocol most systems pick today,
because it was designed to be understood. It splits the problem into three parts:

1. **Leader election.** One member is the leader for a **term**. Only the leader accepts
   writes.
2. **Log replication.** The leader appends each command to its log and copies it to the
   others. Once a majority has it on disk, the entry is **committed** and can be applied.
3. **Safety.** A few small rules make sure a committed entry is never lost or replaced,
   whatever crashes happen.

**etcd** is a key-value store built on Raft. Kubernetes keeps all of its cluster state in
it. etcd adds what an application needs on top of the bare log: a multi-version key-value
store (**MVCC**) where every write gets a global **revision** number, **watches** that
stream changes from any past revision, leases, and transactions.

Analogy: a committee that keeps minutes. The chair (leader) writes each decision in the
minute book and reads it out. A decision counts once most members have copied it into
their own book. If the chair leaves, the members elect a new chair, but only someone whose
book is at least as complete as theirs.

[`04-tigerbeetle-dst.md`](04-tigerbeetle-dst.md) covers TigerBeetle, which uses **Viewstamped Replication** (VSR) for
the same job. The two protocols are close relatives:

| Idea | Raft (etcd) | VSR (TigerBeetle) |
|---|---|---|
| Epoch number | term | view |
| Who leads | whoever wins a vote with an up-to-date log | `view mod replica_count`, round robin |
| Changing leader | election (`MsgVote`) | view change (`start_view_change`, `do_view_change`) |
| A lagging new leader | cannot win (the election restriction, section 3) | collects logs from a quorum and picks the best one during the view change |
| Testing | interaction tests (`testdata/*.txt`), a TLA+ spec, trace validation | the VOPR deterministic simulator |

The etcd Raft library is **only the algorithm**. It does no disk I/O, no networking and has
no timers. The application (etcd) drives it with "a tick happened" and "this message
arrived", and in return gets a `Ready` struct: entries to write, messages to send, entries
to apply. Section 2 shows that loop. The design is what makes the library deterministic
enough to test with plain text scripts, the same idea [`04-tigerbeetle-dst.md`](04-tigerbeetle-dst.md) explains for
DST.

```mermaid
flowchart TD
    cli["Client: etcdctl / Kubernetes API server"] --> grpc["etcd gRPC server<br/>(Put, Range, Txn, Watch)"]
    grpc -- "writes: Propose" --> raft["raft library<br/>(raft.go: Step, tick, log)<br/>pure state machine, no I/O"]
    grpc -- "linearizable reads: ReadIndex" --> raft
    raft -- "Ready: Entries, HardState" --> wal[("WAL<br/>member/wal/*.wal")]
    raft -- "Ready: Messages" --> net["rafthttp transport<br/>to peers"]
    net -- "peer messages: Step" --> raft
    raft -- "Ready: CommittedEntries" --> apply["etcdserver apply loop<br/>(applyAll)"]
    apply --> mvcc["MVCC store<br/>treeIndex in memory + bbolt"]
    mvcc --> db[("bbolt file<br/>member/snap/db")]
    mvcc --> watch["watchableStore<br/>synced / unsynced watchers"]
    watch --> cli
```

## 1. Terms and elections

Every member is in one of four states: follower, pre-candidate, candidate or leader
(`StateType`, `raft.go:112`). Time inside the library is counted in **ticks**; etcd ticks
every 100 ms (`--heartbeat-interval`) and sets `HeartbeatTick: 1` and `ElectionTick` to
election-timeout / heartbeat = 10 (`server/etcdserver/bootstrap.go:571-572`).

**Randomized timeouts.** A follower that hears nothing from a leader for its election
timeout starts an election. The timeout is re-drawn after every reset
(`raft.go:2045-2046`):

```go
func (r *raft) resetRandomizedElectionTimeout() {
	r.randomizedElectionTimeout = r.electionTimeout + globalRand.Intn(r.electionTimeout)
}
```

So with etcd's defaults, each follower waits a random 10 to 19 ticks, 1.0 to 1.9 s. The
randomness is the whole trick: one follower usually times out well before the others,
wins, and its heartbeats reset everyone else's timer before they try.

**Terms.** `becomeCandidate` does `r.reset(r.Term + 1)` and `r.Vote = r.id`
(`raft.go:902-915`). `reset` clears `Vote` whenever the term changes. Every message carries
the sender's term, and `Step` checks it first (`raft.go:1096-1186`). A message with a
higher term makes the receiver step down to follower in that term. A message with a lower
term is dropped (or answered so the stale sender learns the new term). The term is a
logical clock: there is at most one leader per term, because each member votes at most
once per term and a winner needs a majority.

**Voting.** The vote handler (`raft.go:1212-1260`) grants a vote only if

```go
canVote := r.Vote == m.GetFrom() ||
	// ...we haven't voted and we don't think there's a leader yet in this term...
	(r.Vote == None && r.lead == None) ||
	// ...or this is a PreVote for a future term...
	(m.GetType() == pb.MsgPreVote && m.GetTerm() > r.Term)
```

and the candidate's log is at least as up to date as the voter's (section 3). The vote is
saved in `HardState{Term, Vote, Commit}` and must reach disk before the reply leaves; the
library hands the candidate's own vote back to it only "once the vote has been durably
persisted" (`raft.go:1053-1055`).

**PreVote.** A member cut off from the others keeps timing out and bumping its term. When
it reconnects, its high term would force the healthy leader to step down for nothing. With
**PreVote** (on by default in etcd, `--pre-vote 'true'`), a member first becomes a
**pre-candidate** and asks "would you vote for me in term T+1?" without changing its own
term ("it does not increase r.Term or change r.Vote", `raft.go:921-923`). Only if a
majority says yes does it run a real election.

**CheckQuorum and the leader lease.** etcd sets `CheckQuorum: true`
(`bootstrap.go:576`). A leader that has not heard from a majority within an election
timeout steps down (`MsgCheckQuorum` in `stepLeader`, `raft.go:1281-1293`). A follower
that heard from a leader within the timeout ignores vote requests
(`inLease`, `raft.go:1103`).

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> PreCandidate: timeout, 10-19 ticks
    PreCandidate --> Candidate: majority of MsgPreVoteResp<br/>(term + 1, vote for self)
    PreCandidate --> Follower: rejected
    Candidate --> Leader: majority of MsgVoteResp
    Candidate --> PreCandidate: timeout, split vote
    Candidate --> Follower: message with term >= own<br/>from a leader
    Leader --> Follower: higher term seen,<br/>or CheckQuorum fails
```

### Experiment: the first election and five leader kills

At boot, member `s3` (ID `25a6dd7b7c82a0f0`) logged, from etcd's `raft` logger:

```
18:01:51.897 newRaft 25a6dd7b7c82a0f0 [peers: [], term: 0, commit: 0, applied: 0, lastindex: 0, lastterm: 0]
18:01:52.199 25a6dd7b7c82a0f0 is starting a new election at term 1
18:01:52.199 25a6dd7b7c82a0f0 became pre-candidate at term 1
18:01:52.199 25a6dd7b7c82a0f0 [logterm: 1, index: 3] sent MsgPreVote request to 1781ae0c8f647c5f at term 1
18:01:52.200 25a6dd7b7c82a0f0 has received 2 MsgPreVoteResp votes and 0 vote rejections
18:01:52.200 25a6dd7b7c82a0f0 became candidate at term 2
18:01:52.201 25a6dd7b7c82a0f0 has received 2 MsgVoteResp votes and 0 vote rejections
18:01:52.201 25a6dd7b7c82a0f0 became leader at term 2
```

The first election came only 302 ms after start because etcd fast-forwards
`ElectionTicks - 2` ticks once it sees its peers connected
(`adjustTicks`, `server/etcdserver/server.go:467`, `--initial-election-tick-advance 'true'`).
The three log entries at term 1 (`index: 3`) are the bootstrap configuration entries, one
per member. The whole two-phase vote took 2 ms on localhost.

`etcdctl endpoint status -w table` right after boot (columns trimmed):

```
ENDPOINT                ID                IS LEADER  RAFT TERM  RAFT INDEX  RAFT APPLIED INDEX
http://127.0.0.1:12379  5baf0fccf1128576  false      2          8           8
http://127.0.0.1:22379  1781ae0c8f647c5f  false      2          8           8
http://127.0.0.1:32379  25a6dd7b7c82a0f0  true       2          8           8
```

Then I killed the leader with `kill -9` five times (restarting the dead member between
runs) and took the timings from the survivors' raft logs, measured from the moment of the
kill:

| Run | Killed leader (term) | New leader (term) | Election started | Leader elected | Client saw new leader |
|---|---|---|---|---|---|
| 1 | s3 (2) | s2 (3) | +1769 ms | +1771 ms | (poll loop lost) |
| 2 | s2 (3) | s1 (4) | +1475.7 ms | +1476.8 ms | 1745 ms |
| 3 | s1 (4) | s3 (5) | +1616.3 ms | +1618.5 ms | 2213 ms |
| 4 | s3 (5) | s1 (6) | +1236.1 ms | +1237.6 ms | 1439 ms |
| 5 | s1 (6) | s2 (7) | +1219.6 ms | +1220.9 ms | 1435 ms |

The term went up by exactly one each time. Almost all the downtime (1.2 to 1.8 s, mean
1.47 s) is the randomized election timeout; the vote itself took 1 to 2 ms. All five fall
inside the expected window. The timer starts at the last heartbeat (at most 100 ms before
the kill), so the first timeout fires 0.9 to 2.0 s after the kill. The "client saw" column
is my poll loop, which calls `etcdctl` every 50 ms and adds process start-up time.

In run 1 the surviving follower `s1` granted a PreVote and then the real vote:

```
5baf0fccf1128576 [logterm: 2, index: 16, vote: 25a6dd7b7c82a0f0] cast MsgPreVote for 1781ae0c8f647c5f [logterm: 2, index: 16] at term 2
5baf0fccf1128576 became follower at term 3
5baf0fccf1128576 [logterm: 2, index: 16, vote: 0] cast MsgVote for 1781ae0c8f647c5f [logterm: 2, index: 16] at term 3
```

Note `vote: 25a6dd...` (it still remembered voting for the dead leader in term 2) turning
into `vote: 0` once the term moved to 3.

```mermaid
xychart-beta
    title "Leader kill to new leader elected (ms, from raft logs)"
    x-axis ["run 1", "run 2", "run 3", "run 4", "run 5"]
    y-axis "milliseconds" 0 --> 2000
    bar [1771, 1477, 1619, 1238, 1221]
```

## 2. Log replication and the commit index

Each log entry has an **index** (its position) and the **term** of the leader that
created it. A client write becomes a `MsgProp`. On the leader, `stepLeader` appends it with
the current term (`appendEntry`, `raft.go:812`) and calls `bcastAppend()`, which sends
`MsgApp` to every follower (`raft.go:1294-1353`). A `MsgApp` carries the new entries plus
the (index, term) of the entry just before them, and the leader's commit index.

**The consistency check.** A follower accepts the entries only if its own log has an
entry at that previous index with the same term (`maybeAppend` → `matchTerm`,
`log.go:109-131`). If an existing entry conflicts with a new one (same index, different
term), the follower drops its entry and everything after it (`findConflict`,
`log.go:154`). A conflict at or below the commit index is a bug and panics
("entry %d conflict with committed entry", `log.go:121`). By induction, if two logs have an
entry with the same index and term, the logs are identical up to there. Raft calls that the
**Log Matching Property**.

If the check fails, the follower rejects with a hint, and the leader backs up. The leader
tracks each follower in a `Progress` with `Match` (highest index known to be on that
follower) and `Next`, and a state: `StateProbe` (finding where the logs agree),
`StateReplicate` (streaming), or `StateSnapshot` (`tracker/state.go`). The reject path does
not walk back one entry per round trip: both sides use `findConflictByTerm` to skip a whole
term at a time (`raft.go:1501`, `raft.go:1816`), and the comment explains why: probing one
by one "can easily result in hours of time spent probing".

**The commit index.** After each `MsgAppResp`, the leader recomputes the commit index as
the highest index that a majority has stored. The code is short. It sorts the `Match`
values and picks the one that a quorum has reached (`quorum/majority.go:120-162`):

```go
slices.Sort(srt)
// The smallest index into the array for which the value is acked by a
// quorum. In other words, from the end of the slice, move n/2+1 to the
// left (accounting for zero-indexing).
pos := n - (n/2 + 1)
return Index(srt[pos])
```

For three voters with `Match` = 14, 14, 9 that gives 14. The leader then advances its
commit index, but only through `maybeCommit(entryID{term: r.Term, index: ...})`
(`raft.go:778`). Section 3 explains why the term is in there. Followers learn the new
commit index from the next `MsgApp` or heartbeat and pass the entries to the application.

**The library does no I/O: Ready and Advance.** The application loop (`doc.go:121-145`)
is the contract:

1. `Tick()` every heartbeat interval; `Step(msg)` for every message from a peer.
2. Read a `Ready` (`node.go:52-115`). Write `HardState` and `Entries` to stable storage
   **before** sending `Messages`, because a vote or an append acknowledgement must never
   be sent for something that could be lost in a crash.
3. Send `Messages`. Apply `CommittedEntries` to the state machine.
4. Call `Advance()`.

etcd's version is `raftNode.start` (`server/etcdserver/raft.go:174-335`). It hands
committed entries to the apply goroutine first, then saves the snapshot (if any), then
`r.storage.Save(rd.HardState, rd.Entries)` to the WAL with fsync (`raft.go:256`), then
appends to the in-memory `raft.MemoryStorage`. One twist: the **leader sends its messages
before its own fsync** (`raft.go:236-243`): "the leader can write to its disk in parallel
with replicating to the followers ... check raft thesis 10.2.1". That is safe because the
leader counts itself toward the majority only after its own write finishes; the self-ack
`MsgAppResp` is delivered "after these entries have been written to stable storage"
(`raft.go:835-838`).

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader etcd
    participant LW as Leader WAL
    participant F as Follower etcd (x2)
    participant FW as Follower WAL
    C->>L: Put(foo, v1)
    L->>L: Propose: MsgProp, appendEntry at term T
    L->>F: MsgApp(prev index/term, entries, commit)
    L->>LW: Save + fsync (in parallel with sending)
    F->>FW: Save + fsync
    F->>L: MsgAppResp(index)
    Note over L: Match sorted per voter,<br/>pick the quorum's index,<br/>entry term == T, so commit
    L->>L: CommittedEntries: apply to MVCC (revision+1)
    L-->>C: OK, header.revision
    L->>F: next MsgApp or heartbeat carries new commit
    F->>F: apply the same entry
```

```mermaid
flowchart TD
    rd["rd := <-r.Ready()"] --> ap["hand CommittedEntries + Snapshot<br/>to the apply goroutine"]
    ap --> role{"leader?"}
    role -- "yes" --> lsend["Send(Messages) first"]
    lsend --> lsave["SaveSnap, Save(HardState, Entries)<br/>WAL fsync, raftStorage.Append"]
    role -- "no" --> fsave["SaveSnap, Save(HardState, Entries)<br/>WAL fsync, raftStorage.Append"]
    fsave --> fsend["Send(Messages) after fsync:<br/>acks are durable"]
    lsave --> adv["r.Advance()"]
    fsend --> adv
```

### Experiment: one write, one Raft entry, one fsync

After six writes the Raft index went from 8 to 14 on all three members and the key-value
revision reached 7. The bootstrap entries, the new leader's empty entry and etcd's own
membership publishes also use Raft indexes, so index and revision differ by a constant.
Later, after 600 more puts, the index was 630 and the revision 608.

The leader's Prometheus metrics at the end of the latency test:

| Member | `wal_fsync` count | fsync total | mean fsync | `backend_commit` count | mean commit |
|---|---|---|---|---|---|
| s3 (leader) | 2020 | 0.932 s | 0.46 ms | 173 | 0.92 ms |
| s1 (follower) | 1409 | 0.668 s | 0.47 ms | 48 | 1.50 ms |

About one WAL fsync per proposal, but more than ten proposals per bbolt commit: the MVCC
backend batches writes and commits every `defaultBatchInterval = 100 * time.Millisecond`
or `defaultBatchLimit = 10000` (`server/storage/backend/backend.go:36-37`). The WAL is what
makes a write durable; bbolt can lag because the WAL can replay it. (Counters reset on
restart: s1 restarted after the snapshot test in section 4, so it missed about 600 writes.)

## 3. The safety rules

Two rules, both a few lines of code, are what make Raft correct.

**The election restriction.** A member votes only for a candidate whose last log entry is
at least as up to date as its own: higher last term, or same last term and at least as
long a log (`log.go:442-445`):

```go
func (l *raftLog) isUpToDate(their entryID) bool {
	our := l.lastEntryID()
	return their.term > our.term || their.term == our.term && their.index >= our.index
}
```

A committed entry is on a majority. A winner needs votes from a majority. The two
majorities overlap in at least one member, and that member refuses to vote for a candidate
missing the entry. So **every leader already holds every committed entry** and never has to
fetch anything. Data only flows leader → follower. VSR handles this differently: a new
primary collects logs during the view change (see the table at the top).

The log lines in section 1 show the check at work: every vote request and grant prints
`[logterm: 2, index: 16]` for both sides.

**Only count replicas for entries from the current term.** Suppose a leader in term 2
replicates entry 5 to a majority and crashes before committing it. A later leader can
still overwrite entry 5 (Figure 8 in the Raft paper). So "on a majority" is enough to commit
only for entries of the leader's **own** term. Older entries are committed indirectly, when
a current-term entry after them is. In etcd's raft, that is the `term: r.Term` in

```go
return r.raftLog.maybeCommit(entryID{term: r.Term, index: r.trk.Committed()})
```

`maybeCommit` only moves the commit index if the entry at that index has that term
(`log.go:455-464`).

**The empty entry.** Because of that rule, a new leader could not commit anything until a
client wrote something. So `becomeLeader` appends an empty entry right away
(`emptyEnt := &pb.Entry{Data: nil}`, `raft.go:961`). Committing it also commits every older
entry and tells the leader where the commit index really is. Reads depend on this too
(section 6).

```mermaid
flowchart TD
    a["Entry e committed in term T:<br/>stored on a majority M1"] --> d["Candidate C for term U > T needs a majority M2.<br/>M1 and M2 share at least one member X"]
    d --> e{"isUpToDate(C's last entry)<br/>checked by X"}
    e -- "C lacks e: older last term,<br/>or same term and shorter" --> f["X rejects, C cannot win"]
    e -- "C's log is as new as X's" --> g["C already has e,<br/>so e survives into term U"]
```

## 4. Snapshots and log compaction

A log that grows forever is a problem: restart replays it all, and disk fills. So the
application takes a **snapshot** of its state machine at some applied index, and the log
before that index can be thrown away.

In the library, `MemoryStorage.CreateSnapshot(i, confState, data)` records the snapshot and
`MemoryStorage.Compact(compactIndex)` drops older entries (`storage.go:243`, `:268`). A
follower that needs an entry the leader no longer has gets the whole snapshot:
`maybeSendSnapshot` puts it in `StateSnapshot` and sends `MsgSnap` (`raft.go:666-690`). The
follower installs it with `restore` (`raft.go:1852`), which replaces its log.

etcd's policy, in `applyEntries` → `snapshot` → `compactRaftLog`
(`server/etcdserver/server.go:1180-1218`, `:2078`, `:2132`):

- Every `SnapshotCount` applied entries (`DefaultSnapshotCount = 10000`, `server.go:78`),
  write a snapshot to disk (`member/snap/<term>-<index>.snap`) and release old WAL files.
  There is also an in-memory snapshot every `memorySnapshotCount = 100` entries
  (`server.go:116`).
- Then compact the in-memory Raft log, but keep `SnapshotCatchUpEntries`
  (`DefaultSnapshotCatchUpEntries uint64 = 5000`, `server.go:85`) entries so a slightly slow
  follower can catch up from the log instead of a snapshot.
- Skip compaction while a snapshot is being sent ("Pausing compaction avoids triggering a
  snapshot sending cycle", `server.go:2135-2140`).

The interesting part is what an etcd snapshot **contains**. The key-value state already
lives in a file, the bbolt database. So on `main` the Raft snapshot itself carries no data
(`CreateSnapshot(ep.appliedi, ep.confState, nil)`, `server.go:2102`), and when a follower
needs one, etcd streams the bbolt file and attaches it to the `MsgSnap`
(`createMergedSnapshotMessage`, `server/etcdserver/snapshot_merge.go:32`). In the v3.7.3
release I ran, the `.snap` file still held a JSON dump of the old v2 store (membership
data), 8,987 bytes, not the keys.

### Experiment: catching up a member from a snapshot

I stopped `s1`, restarted `s2` and `s3` with `--snapshot-count 200
--snapshot-catchup-entries 50`, and wrote 600 keys (11.9 s, mostly `etcdctl` start-up).
Both members logged `triggering snapshot` / `saved snapshot to disk` at applied indexes
201, 402 and 603, and the snap directory held:

```
000000000000000a-00000000000000c9.snap   8987   (term 10, index 201)
000000000000000a-0000000000000192.snap   8987   (index 402)
000000000000000a-000000000000025b.snap   8987   (index 603)
```

Then I started `s1`, last applied at index 23. The leader no longer had entries 24 to 552,
so it sent a snapshot. Leader `s3`:

```
18:05:32.282 sending merged snapshot          91 kB
18:05:32.283 sent database snapshot to writer 82 kB
18:05:32.288 sent database snapshot           (index 630)
```

and `s1`:

```
18:05:32.283 receiving database snapshot
18:05:32.288 saved database snapshot to disk  82 kB
18:05:32.288 log [committed=23, applied=23, ...] starts to restore snapshot [index: 630, term: 10]
18:05:32.288 5baf0fccf1128576 [commit: 630, lastindex: 630, lastterm: 10] restored snapshot [index: 630, term: 10]
```

The jump from index 23 to 630 took 6 ms. A serializable read on `s1` right after returned
`snapkey7 = val587` at revision 608, the leader's latest value.

## 5. Membership changes

Changing the set of voters is dangerous. If you switch from {A, B, C} to {A, B, C, D, E}
in one step, some members could be using the old configuration and some the new one, and
{A, B} (a majority of the old) and {C, D, E} (a majority of the new) could elect two
leaders in one term.

Raft offers two ways out, and the etcd library implements both:

**Joint consensus.** Move to a joint configuration `C_old,new` first, in which every
decision needs a majority of **both** the old and the new voters, then to `C_new`. The
library's `JointConfig` is literally two majority configs, and the commit index is the
smaller of the two (`quorum/joint.go:49-56`):

```go
func (c JointConfig) CommittedIndex(l AckedIndexer) Index {
	idx0 := c[0].CommittedIndex(l)
	idx1 := c[1].CommittedIndex(l)
	if idx0 < idx1 {
		return idx0
	}
	return idx1
}
```

Votes are combined the same way: "A joint quorum requires both majority quorums to vote in
favor" (`quorum/joint.go:58-75`). `confchange.Changer.EnterJoint` and `LeaveJoint` build the
configs (`confchange/confchange.go:51`, `:94`); the test data prints a joint config as
`voters=(1 2 3)&&(1)`.

**One voter at a time.** Changing a single voter needs no joint phase, because any majority
of the old set and any majority of the new set must overlap. The library refuses anything
bigger: "more than one voter changed without entering joint config"
(`confchange/confchange.go:141`). A leader also allows only one pending change at a time
(`alreadyPending`, `raft.go:1326`).

**What etcd uses.** etcd's member API proposes `ConfChange` v1, one member per change
(`ProposeConfChange`, `server.go:1755`). In all three members' logs from my experiments
there is no `&&`; every change went straight from one voter set to the next.

**Learners.** A new member starts empty. If it joined as a voter right away, a 3-member
cluster would become 4 voters needing 3 acks, with one of them far behind, and losing one
more member would stop writes. A **learner** gets the log but does not vote and does not
count toward quorums (`promotable()` is false for learners, `raft.go:1938-1941`). etcd adds
members as learners with `member add --learner`
(`cc.Type = raftpb.ConfChangeAddLearnerNode`, `server.go:1398`) and only promotes one whose
`Match` is at least `readyPercentThreshold = 0.9` of the leader's (`server.go:113`,
`isLearnerReady` at `:1555`). By default a cluster may have one learner
(`--max-learners '1'`).

```mermaid
flowchart TD
    a["voters = s1 s2 s3"] -- "member add s4 --learner<br/>ConfChangeAddLearnerNode" --> b["voters = s1 s2 s3<br/>learners = s4"]
    b -- "s4 starts, catches up<br/>(log or snapshot)" --> c{"s4 Match >= 0.9 x<br/>leader Match?"}
    c -- "no" --> rej["promote rejected:<br/>learner is not ready"]
    c -- "yes: member promote" --> d["voters = s1 s2 s3 s4<br/>quorum is now 3 of 4"]
    d -- "member remove s4" --> e["voters = s1 s2 s3"]
    j["Library only: joint consensus<br/>voters = (new)&&(old)<br/>both majorities needed"] -.-> d
```

### Experiment: a learner

```
$ etcdctl member add s4 --learner --peer-urls=http://127.0.0.1:42380
Member 8af35aa5cc3d3a88 added as learner to cluster 480828a9c9f60ad3
```

The leader logged `switched to configuration voters=(1781ae0c8f647c5f 25a6dd7b7c82a0f0
5baf0fccf1128576) learners=(8af35aa5cc3d3a88)`. After starting `s4`, its status showed
`isLearner: true` at the same Raft index (634) as the voters. A learner only serves
serializable reads: `put` and the default (linearizable) `get` on `s4` both failed with
`etcdserver: rpc not supported for learner`, while `get --consistency=s` returned
revision 608. `member promote` changed the leader's config to four voters at 18:06:11.065, and
`member remove` put it back to three at 18:06:11.175, after which `s4` shut itself down.

## 6. Linearizable reads

A read must not return stale data. The naive way is to send every read through the log
like a write. Cheaper: the **ReadIndex** protocol (Raft thesis section 6.4):

1. The leader notes its current commit index as the read index.
2. It confirms it is still the leader by getting heartbeat acks from a majority. A deposed
   leader cannot get them.
3. The server waits until its applied index reaches the read index, then reads locally.

Before step 1, a new leader must have committed an entry in its own term, or its commit
index could be behind (this is the empty entry from section 3). Reads that arrive earlier
are parked in `pendingReadIndexMessages` (`raft.go:1354-1360`) and released after that first
commit (`releasePendingReadIndexMessages`, `raft.go:2119`).

In the library, `sendMsgReadIndexResponse` does step 2 (`raft.go:2138-2165`). With
`ReadOnlySafe`, the default and what etcd uses (it leaves `ReadOnlyOption` unset,
`bootstrap.go:568-579`), it queues the request and broadcasts a heartbeat with a context.
The newer code counts heartbeat acks as positions in a queue and reuses the commit-index
function to decide how many queued reads are confirmed (`maybeAdvance`, `read_only.go:79`). With
`ReadOnlyLeaseBased` it skips the round trip and trusts the leader lease, which the code
warns "can be affected by clock drift" (`raft.go:64-69`). A single-voter cluster answers at
once.

A follower can serve linearizable reads too: it forwards `MsgReadIndex` to the leader,
gets the index back, and waits for its own apply. etcd batches this. `LinearizableReadLoop`
(`server/etcdserver/read/read.go:96-145`) takes all reads waiting since the last round, asks
for one read index, waits until `appliedIndex >= confirmedIndex`, and wakes them all. A
`Range` without `serializable` calls `LinearizableReadNotify` first
(`server/etcdserver/v3_server.go:175`). A **serializable** read skips all of this and reads
the local bbolt state, which may be stale.

```mermaid
sequenceDiagram
    participant C as Client
    participant F as Follower etcd
    participant L as Leader raft
    participant P as Other follower
    C->>F: Range(key) linearizable
    F->>F: LinearizableReadLoop batches waiting reads
    F->>L: MsgReadIndex
    L->>L: committed an entry this term? (else park it)
    L->>P: MsgHeartbeat(ctx)
    L->>F: MsgHeartbeat(ctx)
    P-->>L: MsgHeartbeatResp(ctx)
    F-->>L: MsgHeartbeatResp(ctx)
    Note over L: majority acked, still leader,<br/>read index = commit index
    L->>F: MsgReadIndexResp(index)
    F->>F: wait until applied >= index
    F->>C: value read from local MVCC
```

### Experiment: what a read costs

400 sequential requests per case, one `curl` process reusing a connection, 100-byte value,
three members on one CPU shared with other work:

| Request | p50 | p90 | p99 | max |
|---|---|---|---|---|
| put, sent to leader | 1.91 ms | 3.98 ms | 6.44 ms | 10.67 ms |
| put, sent to follower | 1.67 ms | 3.77 ms | 6.66 ms | 8.68 ms |
| linearizable get, leader | 0.60 ms | 2.49 ms | 4.86 ms | 12.38 ms |
| linearizable get, follower | 0.68 ms | 2.46 ms | 5.81 ms | 6.38 ms |
| serializable get, follower | 0.28 ms | 1.82 ms | 3.89 ms | 5.02 ms |

On localhost, a linearizable read costs about 0.3 to 0.4 ms more than a serializable one
(the heartbeat round), and about a third of a put, which needs a WAL fsync on two members.
Forwarding to the leader added nothing measurable here, because the forward is a loopback
call; on a real network it adds a round trip. The p90 and p99 values swing a lot from run to
run on this shared machine, so read only the medians as a comparison. I did not run
`etcdctl check perf`: its smallest load (`s`) runs 50 clients for 60 s
(`etcdctl/ctlv3/command/check.go:55-58`), too heavy for this shared 1-CPU VM.

## 7. etcd on top: MVCC, revisions, compaction, watch

Committed entries reach `applyAll` (`server/etcdserver/server.go:978`), which runs them
against the **MVCC store** in `server/storage/mvcc`.

**Revisions.** The store has one global counter, the revision. Every committed write
transaction gets the next **main** revision, and each change inside it gets a **sub**
revision (`revision.go:35-43`). Each key-value also records `create_revision`,
`mod_revision` and `version` (writes since creation).

**Two structures.** bbolt holds the data in a bucket named `key`
(`schema/bucket.go:25`), keyed **by revision, not by key name**. The bucket key is 17 bytes:
"First 8 bytes is the revision.main in big-endian format. The 9th byte is a '_'. The last
8 bytes is the revision.sub" (`revision.go:22-26`), plus a `'t'` byte for a deletion
tombstone (`markTombstone`, `:32`). A put does
`tw.tx.UnsafeSeqPut(schema.Key, ibytes, d)` and then `tw.s.kvindex.Put(key, idxRev)`
(`kvstore_txn.go:259-260`). The second structure, `treeIndex`, is an in-memory B-tree of
degree 32 (`btree.New(32, ...)`, `index.go:47`) from key name to a `keyIndex`: the list
of revisions where that key changed, split into **generations** that end at a delete
(`key_index.go:28-41`). A read at revision R finds the newest revision ≤ R in the key's
`keyIndex`, then fetches that revision from bbolt. Because the bbolt key is the revision,
writes always append at the end of the B+tree.

**Compaction.** Old revisions pile up until someone compacts. `Compact(rev)` removes all
revisions below `rev` except the newest one per key, from the `treeIndex` and then from
bbolt in batches of `defaultCompactionBatchLimit = 1000` keys with a
`defaultCompactionSleepInterval = 10 * time.Millisecond` pause between them
(`kvstore.go:44-45`, `kvstore_compaction.go:28-100`). This is **MVCC compaction**, separate
from Raft log compaction in section 4. The file does not shrink until `defrag`.

**Watch.** A watch is (key or range, start revision). In `watchableStore.watch`
(`watchable_store.go:128-157`), a watcher whose start revision is the next one or later goes
into the **synced** group and gets events pushed by `notify` as writes happen (`:470`). A
watcher with an older start revision goes into **unsynced**. `syncWatchersLoop` runs every
`watchResyncPeriod = 100 * time.Millisecond` (`:44`), takes up to
`maxWatchersPerSync = 512` unsynced watchers, reads their missing revisions **from bbolt**
in revision order, sends them, and moves them to synced. A watcher whose start is below the
compacted revision gets a response with `CompactRevision` set and is cancelled
(`watcher_group.go:255-258`). Each watcher's channel holds `chanBufLen = 128` responses
(`:38`); a blocked one becomes a "victim" and is retried later.

```mermaid
flowchart TD
    put["Txn at main revision 5:<br/>put foo v3, put bar b2"] --> b1[("bbolt bucket key:<br/>5_0 -> foo=v3<br/>5_1 -> bar=b2")]
    put --> ti["treeIndex, an in-memory btree<br/>foo: gen [2, 3, 5, 7]<br/>bar: gen [4, 5, 6t], then empty gen"]
    get["get foo --rev=3"] --> ti
    ti -- "newest rev <= 3 is 3_0" --> b1
    w["watch foo --rev=2"] --> uns["unsynced group"]
    uns -- "syncWatchersLoop every 100 ms:<br/>range bbolt revs 2..current" --> b1
    uns -- "caught up" --> syn["synced group"]
    newput["new write at rev 8"] -- "notify()" --> syn
    syn --> stream["watch stream to client"]
```

### Experiment: revisions, watch from the past, compaction

Six commands on a fresh cluster (revision 1):

| Command | Revision |
|---|---|
| `put foo v1` | 2 |
| `put foo v2` | 3 |
| `put bar b1` | 4 |
| `txn`: `put foo v3`, `put bar b2` | 5 (both, sub 0 and 1) |
| `del bar` | 6 |
| `put foo v4` | 7 |

```
$ etcdctl get foo -w json   →  {"revision":7,"raft_term":2}
  {"key":"foo","value":"v4","create_revision":2,"mod_revision":7,"version":4}
$ etcdctl get foo --rev=3   →  v2   (mod_revision 3, version 2)
$ etcdctl get bar --rev=5   →  b2   (mod_revision 5)
$ etcdctl get bar           →  (no keys)
```

A Python scan of a copy of `s1`'s `member/snap/db` for 17-byte revision keys found exactly
the layout from `revision.go`:

```
00 00 00 00 00 00 00 05 5f 00 00 00 00 00 00 00 00   main=5 sub=0
00 00 00 00 00 00 00 05 5f 00 00 00 00 00 00 00 01   main=5 sub=1
00 00 00 00 00 00 00 06 5f 00 00 00 00 00 00 00 00   main=6 sub=0  + 't' (tombstone)
```

A watch from revision 2 replayed all history in one response, and a watch from revision 1
on `bar` showed the delete:

```
$ etcdctl watch foo --rev=2 -w json
{"rev":7,"ev":[{"PUT","foo","v1",mod 2},{"PUT","foo","v2",mod 3},{"PUT","foo","v3",mod 5},{"PUT","foo","v4",mod 7}]}
$ etcdctl watch bar --rev=1
PUT bar b1   PUT bar b2   DELETE bar
```

A live watch started at the current revision received `put foo v5` at revision 8.

Compaction at revision 5 took 0.9 ms (`finished scheduled compaction ... "took":"898.855µs"`):

```
$ etcdctl compact 5
compacted revision 5
$ etcdctl get foo --rev=3
Error: etcdserver: mvcc: required revision has been compacted
$ etcdctl get foo --rev=4
Error: etcdserver: mvcc: required revision has been compacted
$ etcdctl get foo --rev=5       →  v3
$ etcdctl watch foo --rev=2
watch was canceled (etcdserver: mvcc: required revision has been compacted)
```

Revision 5 itself survives: compaction keeps the state *as of* revision 5. A client that
falls behind the compacted revision has to re-list and start a new watch, which is exactly
what Kubernetes informers do when they get a "too old resource version" error (from the
Kubernetes docs, not checked in code here).

## Things that make Raft and etcd special

- **The algorithm is a library with no I/O.** `raft.go` never touches a disk, socket or
  clock. Everything goes through `Step`, `Tick` and `Ready`/`Advance`. Because of that, the
  repo can test elections and conf changes with 28 plain-text scripts in `testdata/`
  (`prevote.txt`, `confchange_v2_replace_leader.txt`, ...), and checks real traces against
  a TLA+ spec (`tla/Traceetcdraft.tla`, `state_trace.go`).
- **Safety is two small checks.** `isUpToDate` (4 lines) and the `term: r.Term` in
  `maybeCommit` carry the correctness argument. Everything else (PreVote, CheckQuorum,
  probing hints, flow control) is about availability and speed.
- **Elections are slow on purpose and fast in practice.** Measured downtime after a leader
  crash was 1.2 to 1.8 s, almost all of it waiting out the randomized timeout; the vote took
  1 to 2 ms.
- **Learners and single-step changes instead of joint consensus.** The library has full
  joint consensus; etcd uses one member at a time plus learners, which is simpler to
  operate.
- **The key-value store is keyed by revision.** bbolt keys are `main_sub` revisions, so
  history, point-in-time reads and watches from any revision come almost for free, and
  compaction is the price.
- **etcd's Raft snapshot is the database file.** A lagging member received the 82 kB bbolt
  file and jumped from index 23 to 630 in 6 ms.

## Where to start reading

1. `raft/README.md` and `raft/doc.go`: the usage loop (`doc.go:121-145`) and the rules for
   handling `Ready`.
2. `raft/raft.go`: `Step` (`:1089`), `stepLeader` (`:1275`), `stepFollower` (`:1710`),
   `becomeCandidate`/`becomeLeader` (`:902`, `:933`), `campaign` (`:1025`),
   `handleAppendEntries` (`:1783`), `sendMsgReadIndexResponse` (`:2138`).
3. `raft/log.go`: `maybeAppend`, `findConflict`, `isUpToDate`, `maybeCommit`;
   `raft/quorum/majority.go`: `CommittedIndex`; `raft/quorum/joint.go`.
4. `raft/testdata/*.txt` with `interaction_test.go`: readable scripts of real message flows.
5. `etcd/server/etcdserver/raft.go`: `raftNode.start` (`:174`), the Ready loop with WAL saves.
6. `etcd/server/etcdserver/server.go`: `applyAll` (`:978`), `snapshot` (`:2078`),
   `compactRaftLog` (`:2132`); `read/read.go`: `LinearizableReadLoop` (`:96`).
7. `etcd/server/storage/mvcc/`: `revision.go`, `key_index.go` (the generations comment),
   `kvstore_txn.go`, `watchable_store.go`.
8. Try it (download the release tarball from GitHub; three members on one machine):
   - `etcdctl --endpoints=... endpoint status -w table` (leader, term, Raft index)
   - `kill -9` the leader, then `jq -r 'select(.logger=="raft") | .msg' s1.log`
   - `etcdctl put`, `etcdctl get k --rev=N -w json`, `etcdctl watch k --rev=1`
   - `etcdctl compact N`, then `get --rev` below N
   - `etcdctl member add sN --learner ...`, `member promote <id>`
   - start members with `--snapshot-count 200 --snapshot-catchup-entries 50` to see
     `MsgSnap` catch-up after stopping one member

---

[← 15. Containers](15-containers.md) · [Index](README.md) · [17. Kafka →](17-kafka.md)

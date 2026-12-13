# Gossip and SWIM: how a cluster agrees on who is alive without a leader

Sources read: `hashicorp/memberlist` at `5cd2c4b` (2026-10-12). Files: `state.go` (probe loop, `probeNode`,
`gossip`, `pushPull`, `refute`, `aliveNode`, `suspectNode`, `deadNode`, `mergeState`), `suspicion.go`,
`awareness.go`, `broadcast.go`, `queue.go` (`TransmitLimitedQueue`), `net.go` (`sendMsg`, `handleIndirectPing`,
push/pull over TCP), `util.go` (`suspicionTimeout`, `retransmitLimit`, `pushPullScale`, `kRandomNodes`),
`config.go` (LAN/WAN/Local defaults), `transport.go`. `hashicorp/serf` at `de09668` (2026-10-15): `serf/serf.go`,
`serf/lamport.go`, `serf/coalesce*.go`, `serf/query.go`, `serf/snapshot.go`, `serf/messages.go`,
`serf/delegate.go`, `cmd/serf/command/agent/command.go`. Both are shallow clones in
`workspace/{memberlist,serf}`.
Papers: Demers et al., *Epidemic Algorithms for Replicated Database Maintenance* (PODC 1987); Das, Gupta and
Motivala, *SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol* (DSN 2002);
Dadgar, Phillips and Currey, *Lifeguard: Local Health Awareness for More Accurate Failure Detection*
(arXiv 1707.00788, 2017); Karp, Schindelhauer, Shenker and Vöcking, *Randomized Rumor Spreading* (FOCS 2000) and
Pittel, *On Spreading a Rumor* (1987) for the round-count formulas. Claims I took from the papers or from
HashiCorp docs, not from code, are marked as such.
Experiments: Go 1.27.3 (official tarball, deleted afterwards) building small programs against that memberlist
commit. For the experiments I used a copy with four extra log lines (`[TRACE] suspect/alive/dead/refute`) and
no other change. Serf ran unmodified, built against the same memberlist commit through a `replace`
directive (Serf's own `go.mod` pins memberlist v0.7.0). Python 3.11 for the epidemic simulation. Packet loss came from `nft`
(nftables 1.0.6) rules, scoped to one UDP/TCP port and one throwaway Unix user. Pauses came from
`SIGSTOP`/`SIGCONT`, and CPU limits from a cgroup v2 `cpu.max`. Machine: a test VM, a 1-vCPU Firecracker VM
with 2 GB RAM shared with other workloads. All "nodes" are processes on `127.0.0.1`, so network RTT is about zero.
Every timing below is protocol timers plus scheduling noise, not network delay. 100 nodes in 11 processes used
about 160 MB RSS.

## What it is

A cluster of machines needs a **membership list**: who is in the group, at which address, and whether each
member is alive. Every node wants its own copy, kept roughly current, without a central server that could
itself fail.

The obvious design is **heartbeats**: every node tells every other node "I'm alive" each second and declares
a peer dead after a few silent seconds. That costs N × (N−1) messages per second. 100 nodes send 9,900
messages/s, and 1,000 nodes send almost a million. Worse, a single slow receiver makes everyone suspect
everyone.

**Gossip** (also called *epidemic* dissemination) replaces "tell everyone" with "tell a few random peers,
who tell a few more". A rumor reaches the whole cluster in O(log N) rounds, the way a cold spreads through an
office. **SWIM** applies this to membership and splits the job in two:

1. **Failure detection.** Once per *protocol period* each node pings one random member. If no answer
   comes, it asks k other members to ping the target for it (*indirect probe*). If they also fail, the
   target becomes **suspect**, not dead.
2. **Dissemination.** News ("B is suspect", "C joined", "D is dead") does not get its own messages. It
   **piggybacks** on the pings and acks that are sent anyway, and each item is retransmitted about
   λ·log(N) times.

A suspect node that is actually alive hears the rumor about itself and **refutes** it by raising its
**incarnation number**, a per-node counter that only that node may increase. If nobody refutes before the
suspicion timeout, the node is declared dead.

HashiCorp's **memberlist** is a Go implementation of SWIM plus three additions: a periodic TCP **push/pull**
full-state exchange (anti-entropy, from Demers et al.), a TCP fallback ping, and **Lifeguard** (local health
awareness). **Serf** sits on top of memberlist and adds user events, request/response queries, Lamport
clocks and a snapshot file. **Consul** (from its docs, not read here) runs one Serf "LAN" pool per
datacenter and a "WAN" pool of servers across datacenters. It uses Raft only for the catalog, not for liveness.

```mermaid
flowchart TB
    subgraph node["one memberlist node"]
        probe["probe loop, every ProbeInterval (1 s)<br/>ping one member, round robin over a shuffled list"]
        gossip["gossip loop, every GossipInterval (200 ms)<br/>send queued news to GossipNodes (3) random members"]
        pp["push/pull loop, every PushPullInterval (30 s, scaled up past 32 nodes)<br/>full state exchange with 1 member over TCP"]
        q["TransmitLimitedQueue<br/>each item sent RetransmitMult x ceil(log10(N+1)) times"]
        st["node table<br/>name, addr, incarnation, alive / suspect / dead / left"]
        aw["awareness score 0..7<br/>(Lifeguard)"]
    end
    aw -- "scales probe interval" --> probe
    probe -- "ack / suspect" --> st
    st -- "state change" --> q
    q -- "piggyback on pings and acks" --> probe
    q -- "send rest" --> gossip
    st <-- "merge full table" --> pp
    st -- "NotifyJoin / Leave / Update" --> serf["Serf<br/>member events, user events, queries,<br/>Lamport clocks, snapshot"]
    serf --> consul["Consul agents<br/>LAN pool per DC, WAN pool of servers"]
```

How this differs from the two other membership designs in these notes:

| | Heartbeats + phi accrual ([45-dynamo-cassandra-scylla.md](45-dynamo-cassandra-scylla.md) §5) | SWIM / memberlist (this note) | Consensus ([16-raft-etcd.md](16-raft-etcd.md) §5) |
|---|---|---|---|
| Who decides a node is down | each observer, from heartbeat inter-arrival statistics | each node, after a suspicion timeout that the target can refute | not decided automatically. Membership is a log entry an operator commits |
| Messages per node per second | O(N) for all-to-all, or 1 gossip exchange carrying O(N) state (Cassandra) | constant, about 1 ping + 1 ack (measured: about 2 packets out/s at every N) | heartbeats from the leader only |
| Agreement | eventual | eventual. Views can differ for seconds | linearizable. Every member sees the same config at the same log index |
| Survives a partition | both sides keep going | both sides keep going and mark the other side dead | only the majority side makes progress |
| Typical size | tens to hundreds | thousands (HashiCorp docs mention large Consul clusters) | 3–7 voters |

Gossip state is also a natural fit for the "merge by taking the max" rule of state-based CRDTs: an
incarnation number or a Lamport time is a max-register, and merging two node tables is a join. See
[27-crdts.md](27-crdts.md). The same random-peer spreading shows up in peer-to-peer networks in
[70-bittorrent-dht.md](70-bittorrent-dht.md).

## 1. Epidemics: why log N rounds, and why push-pull wins

Demers et al. (1987) studied how to keep replicas of the Xerox Clearinghouse database in sync. They named
two styles:

- **Anti-entropy**: every period, each site picks a random partner and they compare and reconcile their
  *whole* state. It is slow and expensive, but it always converges.
- **Rumor mongering**: a site with a new update ("hot rumor") sends it to random partners and stops after
  a while (after k contacts that already knew it, or with probability 1/k each time). It is cheap but can
  leave a few sites uninformed, so the paper backs it up with occasional anti-entropy.

Each exchange can be **push** (I send you what I have), **pull** (you send me what you have), or
**push-pull** (both). The infection math comes from the paper and from Karp et al. (2000). With push and
fanout 1, the informed set roughly doubles each round while it is small, because every informed node
recruits one more. That gives log₂N rounds to reach half the cluster. The last few nodes are slow, because
most pushes land on nodes that already know, so the total is about log₂N + ln N rounds (Pittel 1987). Pull
is the opposite: slow at the start, but once most nodes know, an uninformed node's chance of staying
uninformed is squared each round, so the end is fast. Push-pull gets both and finishes in about log₃N +
O(log log N) rounds.

memberlist uses rumor mongering for news (a retransmit limit, §4) and anti-entropy for repair (push/pull,
§5). SWIM's paper uses only the first.

### Experiment: simulate push, pull and push-pull on 1,000–10,000 nodes

`sim.py` (about 50 lines) runs synchronous rounds. Every node picks one uniformly random peer other than itself.
A push copies the rumor to the peer, and a pull copies it from the peer. Decisions use the state at the
start of the round. Ten trials per cell, seed 42, 5.0 s of CPU in total:

```
python3 -I sim.py 10
```

| N | push (fanout 1) | log₂N + ln N | pull | push-pull | log₃N (leading term) | push, fanout 3 |
|---|---|---|---|---|---|---|
| 1,000 | 19.2 (18–22) | 16.9 | 14.2 | 9.4 (9–10) | 6.3 | 8.5 |
| 2,000 | 20.6 (19–24) | 18.6 | 14.5 | 9.9 | 6.9 | 8.8 |
| 5,000 | 21.8 (20–23) | 20.8 | 16.4 | 11.1 | 7.8 | 9.9 |
| 10,000 | 24.3 (22–28) | 22.5 | 17.8 | 11.7 (11–12) | 8.4 | 10.5 |

Going from 1,000 to 10,000 nodes adds about 5 rounds for push and 2.3 for push-pull, which is what O(log N)
predicts. Push is close to Pittel's formula, about 1–2 rounds above it. Push-pull sits about 3 rounds above
log₃N because the O(log log N) term is not small at these sizes. I only printed the leading term.

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#d62728, #7f7f7f, #1f77b4, #2ca02c, #ff7f0e"}}}}%%
xychart-beta
    title "Rounds until all N nodes know (sim, mean of 10)"
    x-axis "N (nodes)" [1000, 2000, 5000, 10000]
    y-axis "rounds" 0 --> 26
    line [19.2, 20.6, 21.8, 24.3]
    line [16.9, 18.6, 20.8, 22.5]
    line [14.2, 14.5, 16.4, 17.8]
    line [9.4, 9.9, 11.1, 11.7]
    line [8.5, 8.8, 9.9, 10.5]
```

Lines from top: push simulated (red), push by Pittel's formula (grey), pull (blue), push-pull (green), push with fanout 3 (orange).

One run at N = 10,000 shows the shapes: push doubles exactly (1, 2, 4, 8, … 948) and then crawls for its
last 30 nodes over 6 rounds. Push-pull roughly triples (1, 3, 9, 29, 90, 267, 779 …):

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#d62728, #1f77b4, #2ca02c"}}}}%%
xychart-beta
    title "Informed nodes per round, N = 10000"
    x-axis "round" [0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24]
    y-axis "informed nodes" 0 --> 10000
    line [1, 4, 16, 64, 253, 948, 3120, 6971, 9384, 9922, 9990, 9997, 10000]
    line [1, 3, 13, 61, 223, 845, 2898, 7512, 9958, 10000, 10000, 10000, 10000]
    line [1, 9, 90, 779, 5012, 9869, 10000, 10000, 10000, 10000, 10000, 10000, 10000]
```

Lines: push (red, slowest tail), pull (blue), push-pull (green, leftmost).

## 2. The SWIM failure detector: ping, ping-req, suspect

Every `ProbeInterval` (1 s in `DefaultLANConfig`, `config.go:302`) the probe ticker calls `probe()`
(`state.go:232`). It does not pick a uniformly random node. It walks `m.nodes` round robin, skipping itself
and dead nodes. When it wraps around, `resetNodes()` removes long-dead nodes and **shuffles** the list. This
is the SWIM paper's "round-robin probe target selection", which bounds the worst-case detection time: every
live member is probed by every other member once per pass.

`probeNode` (`state.go:305`) then does this:

1. Send a UDP `ping` with a sequence number and register an ack handler whose reaper fires after the
   *probe interval*, not after the probe timeout (`setProbeChannels`, `state.go:833`).
2. Wait `ProbeTimeout` (500 ms) for a direct ack (`state.go:406`).
3. On timeout, pick `IndirectChecks` (3) random alive members and send each an `indirectPingReq`
   (`ping-req` in the paper). Each of them pings the target and forwards the ack. If the target does not
   answer within `ProbeTimeout`, they send back a **nack** (`handleIndirectPing`, `net.go:598`, nack at
   `:660-670`). Nacks are a Lifeguard addition (§6).
4. At the same time, try the target over **TCP** (`sendPingAndWaitForAck`). This is a memberlist
   addition. A node that answers TCP but not UDP is logged as "network may be misconfigured" and not
   suspected.
5. Wait for any ack until the probe interval runs out. If none came, call `suspectNode` with the target's
   current incarnation.

```mermaid
sequenceDiagram
    participant A as A (prober)
    participant B as B (target)
    participant C as C, D, E (k = 3 helpers)
    A->>B: ping seq=17 (UDP), piggybacked news
    Note over A: wait ProbeTimeout = 500 ms
    A->>C: ping-req(B, seq=17)
    A-->>B: ping over TCP (fallback)
    C->>B: ping
    alt B answers a helper
        B->>C: ack
        C->>A: ack forwarded, probe succeeds
    else B silent for ProbeTimeout
        C->>A: nack (helper is alive, so A's own network is fine)
        Note over A: no ack by end of ProbeInterval<br/>suspect B (incarnation i)<br/>broadcast suspect msg
    end
```

Why indirect probes? A missing ack can mean B is dead, or only that the A→B path dropped a packet or is
congested. Asking three other nodes uses three different paths. The SWIM paper's analysis (as I recall
it, not re-derived here) has the false positive rate falling roughly exponentially in k.

Why suspicion instead of death? A slow node (GC pause, CPU starvation, full receive buffer) fails probes
but is not dead. `suspectNode` (`state.go:1157`) marks it `StateSuspect`, broadcasts a `suspect` message, and
starts a timer. Only when the timer fires does it call `deadNode`.

**Incarnation numbers** make refutation safe. Each node owns a counter and is the only one that may increase
it. All messages carry the incarnation they refer to, and the precedence rules come from the paper and
`aliveNode`/`suspectNode`/`deadNode`:

- `alive(i)` overrides `suspect(j)` or `alive(j)` only if i > j (`state.go:1071`: "Bail if the incarnation
  number is older").
- `suspect(i)` overrides `alive(j)` if i ≥ j, and `dead(i)` overrides anything with j ≤ i.
- If a node hears `suspect` or `dead` about **itself**, it calls `refute` (`state.go:912`), which sets its
  incarnation to max(own + 1, accused + 1) and broadcasts `alive`.

So "alive at i+1" beats "suspect at i", and an old suspicion can never come back once the node has refuted.
There is one more trick, the **buddy system** (Lifeguard): if the node being probed is already suspect, the
ping carries the `suspect` message with it (`state.go:337`: "tack on a suspect message so that it has a
chance to refute as soon as possible"). The accused learns of the accusation from the very next probe,
without waiting for gossip to reach it.

```mermaid
stateDiagram-v2
    [*] --> Alive: join / alive(i)
    Alive --> Suspect: probe failed, or suspect msg
    Suspect --> Alive: refuted, alive with higher inc
    Suspect --> Dead: suspicion timer fires
    Dead --> Alive: alive with higher inc
    Alive --> Left: graceful Leave
    Dead --> [*]: reaped after GossipToTheDeadTime
    Left --> [*]: reaped after GossipToTheDeadTime
```

### Experiment: suspect, refute, and declared dead, with SIGSTOP

Ten nodes (LAN config) in two processes: nine in one and the victim `n47009` alone in a second, so I can
freeze it. `exp.py freeze` sends `SIGSTOP` to the victim for 2, 4, 6 and 12 s, with 25 s between freezes.
With N = 10 the suspicion timeout is min = 4 × max(1, log10 10) × 1 s = **4 s** (`suspicionTimeout`,
`util.go:65`) and max = 6 × min = 24 s. Confirmations bring it down to min (§6). From the trace lines (times
relative to `SIGSTOP`):

| freeze | first suspect | who suspected (independently) | dead declared | victim refutes | new incarnation | others see it alive |
|---|---|---|---|---|---|---|
| 2 s | +1.50 s | n47003, n47002 | no | +2.00 s (at `SIGCONT`), "Refuting a suspect message" | 1 → 2 | +2.02 to +2.30 s |
| 4 s | +1.50 s | n47008 | no (suspect for 2.5 s, below 4 s) | +4.00 s | 2 → 3 | +4.02 to +4.30 s |
| 6 s | +1.50 s | n47003, n47004, n47007 | +5.50 s by 7 nodes ("2 peer confirmations") | +6.00 s, "Refuting a **dead** message" | 3 → 4 | +6.02 s, with `NotifyJoin` again |
| 12 s | +4.50 s | n47002 | +8.50 s, `NotifyLeave` on all 9 | +12.00 s | 4 → 5 | +12.00 s, `NotifyJoin` on all 9 |

The trace for the 6 s freeze, abridged:

```
1643.393 n47003 [TRACE] suspect n47009 inc=3 from=n47003
1643.394 n47004 [TRACE] suspect n47009 inc=3 from=n47004
1643.394 n47007 [TRACE] suspect n47009 inc=3 from=n47007
1647.393 n47003 [INFO] memberlist: Marking n47009 as failed, suspect timeout reached (2 peer confirmations)
1647.393 n47003 [TRACE] dead n47009 inc=3 from=n47003
1647.894 n47009 [TRACE] refute inc=4 accused=3
1647.894 n47009 [WARN] memberlist: Refuting a dead message (from: n47003)
1647.912 n47002 [TRACE] alive n47009 inc=4 was=2        (2 = StateDead)
```

What this shows:

- Detection takes the probe timeout plus the time until some node's round robin reaches the victim. The
  first suspicion came 1.5 s after the freeze in three of four cases: 1 s probe interval, 0.5 s timeout.
- The refutation reaches everyone within 20–300 ms, because the victim's `alive(i+1)` message is queued
  for broadcast and goes out on the next gossip tick (100–200 ms).
- A node that was declared dead but is not dead comes straight back by refuting. Applications see a
  `NotifyLeave` followed by a `NotifyJoin`. That flap is exactly what Lifeguard tries to avoid. A
  frozen node also cannot tell that time has passed, so it "wins" its argument the moment it wakes.

## 3. How long detection takes as the cluster grows

The suspicion timeout grows with log10 N (`util.go:65`):

```go
func suspicionTimeout(suspicionMult, n int, interval time.Duration) time.Duration {
	nodeScale := math.Max(1.0, math.Log10(math.Max(1.0, float64(n))))
	timeout := time.Duration(suspicionMult) * time.Duration(nodeScale*1000) * interval / 1000
	return timeout
}
```

The reason, according to the comment and the SWIM paper: the refutation needs about log N gossip rounds to
reach the accusers, so bigger clusters must wait longer before declaring death.

### Experiment: join, kill, and broadcast at N = 5, 20, 50, 100

`gnode` (250 lines of Go) hosts up to 10 memberlist nodes per process with `DefaultLANConfig`. It wraps
`NetTransport` to count outgoing UDP packets/bytes and TCP bytes, and logs `NotifyJoin`/`NotifyLeave` with
nanosecond timestamps. `exp.py scale N` runs N − 2 background nodes and one victim process, waits, measures
traffic for 30 s, starts one more node (the joiner), sends 5 custom broadcasts (§4), then `SIGKILL`s the
victim:

| N | join seen by all others, median / max | kill → first suspect | kill → first dead | kill → `NotifyLeave` on all N−1 | dead − suspect | `suspicionTimeout` min |
|---|---|---|---|---|---|---|
| 5 | 195 / 202 ms | 2.0 s | 6.0 s | 6.0 s | 4.0 s | 4.0 s |
| 20 | 287 / 486 ms | 1.0 s | 6.2 s | 6.4 s | 5.2 s | 5.2 s |
| 50 | 400 / 698 ms | 2.4 s | 9.2 s | 9.5 s | 6.8 s | 6.8 s |
| 100 | 394 / 697 ms | 4.5 s | 12.5 s | 12.8 s | 8.0 s | 8.0 s |

(One run per size. The "first suspect" column depends on where the victim sits in each prober's
round-robin order, so it is noisy.)

The suspect-to-dead gap equals the formula's **minimum** in every run. That is because each suspicion got
k = `SuspicionMult` − 2 = 2 independent confirmations from other probers (the log line says "2 peer
confirmations"), which pulls the timer from max (6×) down to min (§6). Once one node declares the victim dead,
the rest follow within 0–300 ms. Most of them run their own timers, started when they heard the same
suspicion, so they fire together.

Traffic per node did **not** grow with N:

| N | UDP packets out/s per node | UDP bytes out/s per node | TCP bytes out/s (push/pull + joins) | push/pull interval (`pushPullScale`) |
|---|---|---|---|---|
| 5 | 2.32 | 99 | 12 | 30 s |
| 20 | 2.52 | 106 | 28 | 30 s |
| 50 | 2.45 | 103 | 23 | 60 s |
| 100 | 2.62 | 110 | 15 | 90 s |

Whole-run averages per node from the counting transport. In the quiet 30 s window the median was exactly
2.0 packets/s and 87 B/s at every N: one ping and one ack per second, about 44 bytes each (compression is on
by default). All-to-all heartbeats at N = 100 would be 99 packets/s per node. Push/pull cost is O(N) per
exchange, but `pushPullScale` (`util.go:89`) stretches the interval by ⌈log₂N − 5⌉ + 1 once N > 32, which
keeps the TCP rate flat in this range.

```mermaid
xychart-beta
    title "Measured detection time after SIGKILL"
    x-axis "cluster size N" [5, 20, 50, 100]
    y-axis "seconds" 0 --> 14
    bar [6.0, 6.4, 9.5, 12.8]
    line [4.0, 5.2, 6.8, 8.0]
```

Bars: kill until all N−1 nodes got `NotifyLeave`. Line: the configured minimum suspicion timeout. The
difference is the time to first suspicion.

## 4. Piggybacked dissemination and the retransmit limit

All membership news goes through one queue, `m.broadcasts`, a `TransmitLimitedQueue` (`queue.go`). Each item
counts how many times it has been sent. `GetBroadcasts` (`queue.go:277`) fills the space left in a UDP packet
(`UDPBufferSize` 1400 minus headers), taking the **least-transmitted items first**. It drops an item once it
reaches (`util.go:73`):

```go
func retransmitLimit(retransmitMult, n int) int {
	nodeScale := math.Ceil(math.Log10(float64(n + 1)))
	limit := retransmitMult * int(nodeScale)
	return limit
}
```

With the LAN `RetransmitMult` = 4 this is 4 sends below 10 nodes, 8 up to 99 nodes, and 12 up to 999. This is
SWIM's λ·log N, with λ = 4 and base-10 logs. News about the same node **invalidates** older news
(`memberlistBroadcast.Invalidates`, `broadcast.go`). An `alive(inc=3)` replaces a queued `suspect(inc=2)`, so
the queue never carries contradictions.

The queue is drained in two places:

- `sendMsg` (`net.go:802`) appends broadcasts to **every** outgoing packet: pings, acks and indirect pings.
  This is SWIM's original piggybacking.
- `gossip()` (`state.go:590`), every `GossipInterval` (200 ms), sends a packet of queued news to
  `GossipNodes` (3) random members, including recently dead ones so they can hear and refute. If the
  queue is empty, it sends nothing. memberlist added this because news riding only on 1 ping/s would
  spread too slowly.

Application data uses the same path. A `Delegate`'s `GetBroadcasts` is asked to fill whatever space
memberlist's own news left (`broadcast.go:80`). Serf, and my test program below, use their own
`TransmitLimitedQueue` for this.

```mermaid
flowchart TB
    ev["state change<br/>or user broadcast"] --> qq["TransmitLimitedQueue<br/>btree ordered by transmits, then size"]
    qq -- "fewest-sent first,<br/>fits in 1400 B" --> pk["outgoing UDP packet"]
    pk --> p1["ping / ack / ping-req<br/>(1 per probe)"]
    pk --> p2["gossip packet<br/>to 3 random nodes every 200 ms"]
    qq -- "transmits reach 4 x ceil(log10(N+1))" --> done["dropped<br/>Finished() called"]
    newer["newer msg about same node"] -- "Invalidates" --> qq
```

### Experiment: a custom broadcast through a Delegate

Each `gnode` node implements `Delegate`. On first receipt of a message it logs `MSG` with a timestamp and
re-queues the message in its own queue, so it is re-gossiped like a rumor. `SIGUSR1` makes the first node
originate `b<port>-<seq>`. Five broadcasts per cluster size, 3 s apart:

| N | reached | time until last node, per broadcast (ms) | median of those | gossip rounds (÷ 200 ms) | log₄N | log₂N |
|---|---|---|---|---|---|---|
| 5 | 4/4 every time | 6, 206, 301, 205, 204 | 205 | 1.0 | 1.2 | 2.3 |
| 20 | 19/19 | 596, 495, 497, 595, 496 | 497 | 2.5 | 2.2 | 4.3 |
| 50 | 49/49 | 536, 609, 604, 701, 608 | 608 | 3.0 | 2.8 | 5.6 |
| 100 | 99/99 | 638, 633, 631, 752, 652 | 638 | 3.2 | 3.3 | 6.6 |

Every broadcast reached every node. The time is set by the 200 ms gossip tick: about 3 ticks at N = 100,
which matches log₄N (each informed node pushes to 3 new ones per round, so the informed set can grow 4×),
not log₂N. Going from 50 to 100 nodes cost about 30 ms more. The 6 ms outlier at N = 5 is a broadcast that
happened to ride on pings already being sent, instead of waiting for the next gossip tick.

## 5. Anti-entropy: push/pull full state sync

Rumors can be lost: the retransmit limit is a probability argument, a node can be partitioned while
the rumor is hot, and a new node knows nothing. So memberlist also does what Demers et al. call anti-entropy.
Every `PushPullInterval` (30 s LAN, scaled up past 32 nodes) `pushPull()` (`state.go:648`) picks one random
live node, opens a TCP connection, and both sides send their **entire** node table (name, address,
incarnation, state, metadata) plus the delegate's `LocalState` (`sendAndReceiveState`, `net.go:965`). Each
side then calls `mergeState` (`state.go:1311`), which feeds each remote entry through the normal
`aliveNode`/`suspectNode`/`deadNode` rules. So merging is idempotent and order-independent: the higher
incarnation wins, as with a CRDT join ([27-crdts.md](27-crdts.md)). There is one deliberate exception:

```go
case StateDead:
	// If the remote node believes a node is dead, we prefer to
	// suspect that node instead of declaring it dead instantly
	fallthrough
case StateSuspect:
```

A dead claim from a full sync only makes the node *suspect* locally. It gets a fresh chance to refute.

`Join` is a push/pull too (`memberlist.go:270`, with `join = true`): the new node contacts a seed over TCP,
gets the full list in one round trip, and its own `alive` message then spreads by gossip. That is why the
join times in §3 are a few hundred ms. They cover the TCP exchange plus 1–3 gossip ticks for the other
N − 2 nodes to hear the `alive`.

### Experiment: what a full sync costs

The counting transport in the §3 runs also wraps every TCP connection. It counts bytes written by both
sides, after memberlist's compression, and the number of outgoing dials. Totals over each whole run:

| N | TCP dials (joins + periodic push/pull) | TCP bytes written | average bytes per exchange |
|---|---|---|---|
| 5 | 19 | 8,474 | 446 |
| 20 | 90 | 82,915 | 921 |
| 50 | 148 | 199,932 | 1,351 |
| 100 | 199 | 312,423 | 1,570 |

About half of the dials are joins, made while the cluster was still smaller, so the average understates
the cost of a full sync at size N. The state is O(N) per exchange, and with compression it stays small:
about 1.6 KB for both directions at 100 nodes. The Serf experiment in §7 shows what this buys: a node that
the rumors missed got the events 21 s later through a push/pull.

Serf adds its own fields to the push/pull (`messagePushPull`, `messages.go:66`): its Lamport times, the
status time of every member, left members, and the recent user events. A node that missed an event while
partitioned can catch up at the next sync.

## 6. False positives and Lifeguard

SWIM assumes a node that fails to answer is the problem. HashiCorp found in production (Lifeguard paper,
§1–2, my summary) that the **prober** is often the problem. A node starved of CPU, paused for GC, or with a
full network queue sends pings, then cannot process the acks in time. It suspects healthy peers and spreads
those suspicions, and the healthy peers have to refute. One sick node causes cluster-wide flapping. Lifeguard
adds three mechanisms, all in memberlist:

**1. Local health awareness (LHA-probe)** (`awareness.go`). Each node keeps a score from 0 to
`AwarenessMaxMultiplier` − 1 (8 − 1 = 7). In `probeNode`:

- a successful probe: −1 (`state.go:388`)
- a failed probe where helpers were asked: + (expected nacks − nacks received) (`state.go:508-516`). If
  the helpers answered "I could not reach it either" (nack), my own network is fine. If even the nacks are
  missing, I am probably the sick one.
- having to refute a suspicion about myself: +1 (`refute`, `state.go:921`)

`ScaleTimeout` multiplies the probe interval by (score + 1). A score of 7 means probing every 8 s instead of
every second, giving the slow node more time per probe and fewer opportunities to accuse others.

**2. Dynamic suspicion timeout (LHA-suspicion)** (`suspicion.go`). The timer starts at
max = `SuspicionMaxTimeoutMult` × min (6 × 4 s = 24 s for 10 nodes). Each *independent* confirmation, meaning
a `suspect` message from a different node, shortens it:

```go
func remainingSuspicionTime(n, k int32, elapsed time.Duration, min, max time.Duration) time.Duration {
	frac := math.Log(float64(n)+1.0) / math.Log(float64(k)+1.0)
	raw := max.Seconds() - frac*(max.Seconds()-min.Seconds())
```

With k = 2 wanted confirmations: 0 → 24 s, 1 → 24 − 0.63 × 20 = 11.4 s, 2 → 4 s. A single sick accuser
cannot get anyone killed quickly. Several healthy accusers agreeing get fast detection. The §3 runs always
reached 2 confirmations, which is why they hit the minimum.

**3. Buddy system.** A ping to a suspect node carries the suspicion (§2), so the accused hears it directly.

### Experiment: packet loss on one node, Lifeguard on vs off

Twenty nodes: 19 healthy ones in two processes, and the victim in a third process running as a throwaway
user `gossipexp`. I wanted the loss to hit only the victim, so I used nftables:

```
table inet gossipexp {
  chain in { type filter hook input priority -10; udp dport 47019 numgen random mod 100 < 40 drop
    tcp dport 47019 numgen random mod 100 < 40 drop
  }
  chain out { type filter hook output priority -10; meta skuid gossipexp numgen random mod 100 < 40 drop
  }
}
```

That drops 40% of the victim's incoming and outgoing packets for 90 s. (My first attempt with `iptables -m
statistic` + `-m owner` failed with "Extension owner revision 0 not supported" on this kernel's
iptables-nft. Two INPUT rules from it were active for about a minute before I removed them.) "Lifeguard
off" means `AwarenessMaxMultiplier = 1` (score always 0) and `SuspicionMaxTimeoutMult = 1` (max = min).
Counts during the 90 s loss window:

| run | victim suspected (episodes) | victim declared dead | false accusations by the victim (distinct healthy nodes) | refutations by healthy nodes | victim's max / mean health score | victim UDP packets out/s |
|---|---|---|---|---|---|---|
| Lifeguard on, run 1 | 7 | 0 | 4 (4) | 4 | 4 / 1.18 | 5.47 |
| Lifeguard on, run 2 | 7 | 0 | 4 (4) | 4 | 3 / 0.72 | 5.49 |
| Lifeguard off, run 1 | 10 | 0 | 5 (4) | 5 | 0 / 0 | 6.28 |
| Lifeguard off, run 2 | 9 | 0 | 9 (6) | 9 | 0 / 0 | 6.06 |

All false positives were *suspicions*. No healthy node and not the victim was ever declared dead: the victim
always got its refutation through within the 5.2 s window, partly because the buddy system puts the
accusation in every ping that reaches it. With Lifeguard the victim's score rose to 3–4, so it probed every
4–5 s instead of every second (fewer packets, fewer chances to accuse). It falsely accused healthy nodes
4 and 4 times with Lifeguard, against 5 and 9 times without, and was itself suspected 7 and 7 times against
10 and 9. With two runs per side and one sick node, this is a direction, not a measurement of the size of
the effect. The Lifeguard paper reports much larger reductions under heavier, correlated overload, which I
did not reproduce.

### Experiment: CPU starvation and GC-like pauses

First I tried CPU starvation with a cgroup v2 limit on the victim: `cpu.max` = `1000 1000000` (1 ms per
second) in one run pair, and in a second pair a busy-loop `sh` placed in the same cgroup with `100000
1000000`, so the group spends about 900 ms of every second throttled. Both pairs gave **zero suspicions** in
90 s, Lifeguard on or off. The cgroup's `cpu.stat` confirmed the throttling (cumulative `nr_throttled` 181 of 423 periods).
The reason is in `probeNode`: the direct ping only waits `ProbeTimeout` (500 ms) before sending indirect
probes, but the ack handler stays registered for the whole probe interval (1 s). A late direct ack, or an
ack relayed by a helper, still counts. A node that stalls for less than about one probe interval is never
suspected. The only trace is a `[DEBUG] Failed UDP ping` line, which my logger filtered out.

So I used longer stalls, like stop-the-world GC pauses: `SIGSTOP` for 2.5 s, then `SIGCONT` for 1.5 s,
repeated for 80 s (20 pauses). Same 20-node layout, two runs per setting, interleaved on, off, on, off:

| run | victim suspected (episodes) | victim declared dead | false accusations by the victim | victim's max / mean health score |
|---|---|---|---|---|
| Lifeguard on, a | 16 | 0 | 1 | 2 / 0.07 |
| Lifeguard off, a | 18 | 0 | 0 | 0 / 0 |
| Lifeguard on, b | 18 | 0 | 3 | 2 / 0.28 |
| Lifeguard off, b | 17 | 0 | 0 | 0 / 0 |

Almost every pause led to a suspicion (16–18 of 20), and every one was refuted when the process woke. A
2.5 s pause is shorter than the 5.2 s minimum suspicion timeout at N = 20, so nobody was declared dead. Here
Lifeguard did **not** reduce false accusations: the paused node accused healthy peers 1 and 3 times with
it, 0 and 0 times without. My inference, not verified: with a raised health score the victim's probe window
grows to 2–3 s, so more of its probes are in flight when a pause starts. A frozen prober also cannot tell
whether nacks are missing, because everything it would count is waiting in its socket buffer. Lifeguard's
signal (missing nacks, being asked to refute) only says "something is wrong with me" after the fact. The
effect sizes in both of my experiments are a few events per run, so treat these tables as an illustration
of the mechanism, not a benchmark.

```mermaid
xychart-beta
    title "False accusations by the sick node (2 runs each)"
    x-axis ["loss on a", "loss on b", "loss off a", "loss off b", "pause on a", "pause on b", "pause off a", "pause off b"]
    y-axis "accusations of healthy nodes" 0 --> 10
    bar [4, 4, 5, 9, 1, 3, 0, 0]
```

## 7. Serf: events, queries and Lamport clocks on top of memberlist

Serf (`serf/serf.go`) turns memberlist's join/leave callbacks into **member events** (`member-join`,
`member-leave`, `member-failed`, `member-update`, `member-reap`) and adds two application features that
reuse the same gossip path.

**User events** (`UserEvent`, `serf.go:464`): a name and a payload, at most 512 bytes by default
(`UserEventSizeLimit`), broadcast with Serf's own `TransmitLimitedQueue`. Gossip delivers messages
**several times** and in any order, so each event is stamped with a **Lamport time** from `eventClock`. A
Lamport clock is a counter that each node increments when it creates an event and raises to at least
(seen + 1) when it receives one (`lamport.go`, `Witness` uses a CAS loop). `handleUserEvent`
(`serf.go:1258`) uses it for deduplication: it keeps a ring of `EventBuffer` = 512 slots indexed by
`LTime % 512`. It drops an event whose LTime is older than the ring covers, or which is already in its slot
with the same name and payload. Three separate clocks exist (`clock` for membership intents, `eventClock`,
`queryClock`). Member join/leave **intents** carry an LTime too, and `handleNodeLeaveIntent` ignores any
intent older than the member's `statusLTime` (`serf.go:1115`). This stops a stale "leave" from overriding a
newer "join" (the same role that incarnation plays inside memberlist).

**Coalescing** (`coalesce.go`): an agent running a handler script per event would be overwhelmed by
100 join events in one second. `coalesceLoop` collects events until either `CoalescePeriod` has passed since
the first one or `QuiescentPeriod` has passed with no new one. It then flushes one event per member (or, for
user events, the newest event of each name). The `serf agent` CLI uses 3 s / 1 s (`command.go:350`).

**Queries** (`Query`, `serf.go:527`) are user events that expect answers. Each node that receives one can
`Respond`. The response goes back **directly** to the asker over UDP, not by gossip. The asker collects
answers until `DefaultQueryTimeout` = `GossipInterval` × `QueryTimeoutMult` (16) × ⌈log10(N + 1)⌉
(`query.go:48`). Consul uses internal queries for things like key rotation (`internal_query.go`).

**Snapshot** (`snapshot.go`): an append-only file of member joins/leaves and the latest clock values,
flushed every 500 ms and compacted when it grows past 2 × 128 bytes × N. After a restart Serf rejoins the
remembered nodes and sets `eventMinTime` to the saved clock + 1, so it does not replay old events
(`serf.go:344-348`).

### Experiment: five Serf agents, user events, coalescing and a query

`sserf` (about 150 lines of Go) starts 5 unmodified Serf agents in one process with memberlist's
`DefaultLocalConfig` (gossip every 100 ms, `RetransmitMult` 2, push/pull every 15 s). Only `s4` enables user
event coalescing (1 s period, 300 ms quiescent). `s0` sends `deploy v1`, `deploy v2`, `deploy v3`, 30 ms
apart, and `s1` sends `restart web` in between. Then `s0` asks the query `ping`, which `s1`–`s3` answer.
Abridged output of the third of three runs (`s0`'s own times are when my loop read its channel, not
delivery times):

```
s1               +  60ms user restart payload=web LTime=1
s0 (no coalesce) +  91ms user deploy  payload=v1 LTime=1
s0 (no coalesce) +  91ms user deploy  payload=v2 LTime=2
s0 (no coalesce) +  91ms user deploy  payload=v3 LTime=3
s1               +  99ms user deploy  payload=v1 LTime=1
s3               +  99ms user restart payload=web LTime=1
s0 (no coalesce) + 199ms user restart payload=web LTime=1
s4 (coalesce)    + 499ms user deploy  payload=v3 LTime=3
s4 (coalesce)    + 499ms user restart payload=web LTime=1
default query timeout=1.6s
query response +6ms from s3: pong from s3
query response +8ms from s1: pong from s1
s2               +21469ms user deploy  payload=v1 LTime=1
s2               +21469ms user deploy  payload=v2 LTime=2
s2               +21469ms user deploy  payload=v3 LTime=3
query: acks=4 responses=2 finished after 1600ms
```

| observation | runs 1 / 2 / 3 |
|---|---|
| nodes that got all 4 events by rumor (within 200 ms) | 5 / 5 / 4 |
| events delivered by the coalescing node `s4` | 2 / 2 / 2 (newest `deploy` plus `restart`, instead of 4) |
| query responses (of 3 responders) | 3 / 3 / 2 |
| late delivery by push/pull | none / none / `s2` got the 3 `deploy` events at +21.5 s |

What it shows:

- **Lamport times order, but are not unique.** `restart` from `s1` got LTime 1, the same as `deploy v1`,
  because `s1` created it before it had witnessed `s0`'s events. Serf dedupes on (LTime, name, payload), so
  that is fine. It only needs "is this newer than what the buffer covers".
- **Coalescing** turned 4 events into 2 at `s4`, about 300 ms after the last one arrived (the quiescent
  period).
- **Rumors can miss a node, and anti-entropy fixes it.** With `RetransmitMult` 2 on 5 nodes, each node
  forwards an item only 2 × ⌈log10 6⌉ = 2 times. In run 3 no forward reached `s2` for the `deploy` events
  or for the query. `s2` therefore never answered the query, and only got the events 21 s later when a
  push/pull carried Serf's recent-event buffer. Queries have no such repair: a missed query is a missing
  answer.
- **Query answers come back directly**, 5–8 ms after the question, and the asker waits for the full
  `DefaultQueryTimeout` = 100 ms × 16 × ⌈log10(5 + 1)⌉ = 1.6 s.

## Things that make gossip membership special

- **Constant load per node.** One probe per second whatever the cluster size: measured 2.0 packets/s and
  87 B/s per node at 5, 20, 50 and 100 nodes. All-to-all heartbeats grow with N.
- **Detection and dissemination are decoupled.** The failure detector has bounded, predictable cost. News
  rides on its packets, plus a 200 ms gossip tick, and spreads in about log₄N ticks (3.2 at N = 100,
  measured).
- **"Suspect", not "dead".** A suspicion timeout plus incarnation numbers let a slow node defend itself.
  Only the accused may raise its incarnation, so the protocol needs no coordinator to settle conflicts.
- **Accusers are checked too.** Lifeguard makes a node that fails its own probes slow down (score up to 7,
  so 8× the probe interval), and makes a lone accusation wait 6× longer than one confirmed by others.
- **Rumors plus anti-entropy.** Cheap retransmit-limited rumors (4 × ⌈log10(N+1)⌉ sends) are backed by a
  periodic full state exchange whose interval grows with log₂N.
- **Eventually consistent on purpose.** Views differ for seconds, and both sides of a partition declare the
  other dead. Systems that need agreement (Consul's catalog, etcd's own membership) put Raft on top, or
  next to it ([16-raft-etcd.md](16-raft-etcd.md)).

## Where to start reading

1. The SWIM paper (Das, Gupta, Motivala 2002), sections 3–4: about 10 pages, and the code follows it closely.
2. `memberlist/config.go:302-393`: `DefaultLANConfig`, `DefaultWANConfig` and `DefaultLocalConfig` with one-line
   comments on every knob.
3. `memberlist/state.go`: `probe` (`:232`), `probeNode` (`:305-521`), then `suspectNode` (`:1157`),
   `deadNode` (`:1250`), `refute` (`:912`), `aliveNode` (`:940`, long, read the incarnation checks near
   `:1071`).
4. `memberlist/suspicion.go` (133 lines) and `awareness.go` (76 lines): all of Lifeguard's timers. Then the
   Lifeguard paper.
5. `memberlist/queue.go` `GetBroadcasts` (`:277`) and `util.go` (`retransmitLimit`, `suspicionTimeout`,
   `pushPullScale`, `kRandomNodes`).
6. `memberlist/net.go`: `handleIndirectPing` (`:598`) for nacks, `sendMsg` (`:802`) for piggybacking,
   `sendAndReceiveState` (`:965`) and `mergeRemoteState` (`:1289`) for push/pull.
7. `serf/serf/lamport.go`, `handleUserEvent` (`serf.go:1258`), `coalesce.go`, `query.go`.
8. Demers et al. (1987) for the anti-entropy vs rumor mongering trade-off, and
   [45-dynamo-cassandra-scylla.md](45-dynamo-cassandra-scylla.md) §5 for the heartbeat + phi accrual
   alternative.

---

[← 65. gRPC, HTTP/2, protobuf](65-grpc-http2-protobuf.md) · [Index](README.md) · [67. Load balancers →](67-load-balancers.md)

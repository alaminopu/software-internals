# TigerBeetle: deterministic simulation testing

Source read: `tigerbeetle/tigerbeetle` at `0450c32` (2026-10-14), mainly `src/vopr.zig`,
`src/testing/`, `docs/ARCHITECTURE.md` and `docs/internals/vopr.md`.
Experiments: built the simulator (`./zig/zig build vopr:build`, Debug mode, Zig 0.16) and
ran 9 seeds on a 1-CPU VM.

## What it is

**TigerBeetle** is a database for financial transactions (double-entry accounting:
accounts and transfers). It runs as a cluster of up to 6 replicas that agree on one
ordered log of operations, using the Viewstamped Replication (VSR) consensus protocol.

It is famous less for *what* it does than for *how it is tested*: **deterministic
simulation testing (DST)**. The idea came from FoundationDB, and TigerBeetle's
simulator is called **the VOPR** ("Viewstamped Operation Replicator", after the WOPR
computer in the film *WarGames*).

## The problem DST solves

Distributed systems fail in rare combinations: a packet is delayed, *then* a disk write
is torn, *then* the primary crashes during a view change. Such bugs:

- show up once a month in production, never on a laptop;
- can't be reproduced, because the timing never repeats;
- are what consensus code exists to survive, so they're exactly what must be tested.

The root cause is **non-determinism**. The program's behavior depends on things
outside the code:

| Source | Example |
|---|---|
| Time | Timeouts fire at slightly different moments |
| Network | Packets arrive late, out of order, twice, or never |
| Disk | Writes are slow, torn by a crash, or silently corrupted |
| Scheduling | Threads interleave differently on each run |
| Randomness | Random IDs, random backoff |

## The idea: make the whole world fake and seeded

Run the **real production code**, but replace every source of non-determinism with a
simulated one, and drive every random choice from **one seed number**.

```mermaid
flowchart TB
    subgraph prod["Production"]
        r1["Replica code<br/>(vsr/replica.zig)"] --> os1["Real clock"]
        r1 --> net1["Real network<br/>(TCP, io_uring)"]
        r1 --> disk1["Real disk<br/>(io_uring)"]
    end
    subgraph sim["Simulation (VOPR)"]
        r2["SAME replica code"] --> os2["TimeSim<br/>clock advances by ticks"]
        r2 --> net2["PacketSimulator<br/>drops, delays, replays,<br/>partitions"]
        r2 --> disk2["Storage (in memory)<br/>latency, corruption,<br/>torn writes on crash"]
    end
```

Two design choices make this possible without slowing down production:

- **I/O is a type parameter.** `ReplicaType(StateMachine, MessageBus, Storage, AOF)`
  (`src/vsr/replica.zig:144`) is a compile-time generic. Production plugs in the real
  message bus and disk; the simulator plugs in fakes. No mocks, no runtime branching.
- **TigerBeetle is single-threaded and statically allocated** (`docs/ARCHITECTURE.md`,
  "Single Thread" and "Determinism"). With one thread and no memory allocation after
  startup, there is no scheduling non-determinism left to remove. The whole cluster
  (replicas, clients, network, disks) can run inside one simulator process.

## One seed controls everything

```mermaid
flowchart TD
    seed["seed = 8"] --> prng["PRNG.from_seed(seed)"]
    prng --> swarm["options_swarm():<br/>pick the cluster SHAPE"]
    swarm --> shape["replicas = 5, standbys = 6, clients = 2,<br/>batch sizes, cache sizes ..."]
    swarm --> netopt["Network faults:<br/>2% loss, 21% replay,<br/>delays, partitions"]
    swarm --> diskopt["Disk faults:<br/>8% read, 10% write faults,<br/>latencies"]
    swarm --> crash["Crash / restart / pause<br/>probabilities"]
    netopt --> s1["own sub-seed"]
    diskopt --> s2["own sub-seed"]
    shape --> s3["workload sub-seed"]
```

`options_swarm` (`src/vopr.zig:374`) doesn't just pick *events* at random; it picks the
**configuration itself** at random: 1–6 replicas, 0–6 standbys, how lossy the
network is, how faulty the disk is. This is called **swarm testing**: different seeds
explore very different worlds, instead of slight variations of one.

The seed and parameters are printed at the top of every run. From seed 8:

```
          SEED=8
          replicas=5
          standbys=6
          clients=2
          packet_loss_probability=2/100
          packet_replay_probability=21/100
          read_fault_probability=8/100
          write_fault_probability=10/100
          crash_probability=2/10000000
```

## Time is just a counter

There is no real clock. `TimeSim` (`src/stdx/time.zig:198`) holds a tick counter;
each tick is 10 ms of "cluster time" (`tick_ms = 10`, `src/config.zig:120`). Advancing
time is `ticks += 1`, so the simulator can skip idle time instantly.

The simulated wall clock can also be made *wrong* on purpose: it drifts linearly, swings
like a sine wave, jumps in steps, or wobbles randomly (`OffsetType`: linear, periodic,
step, non_ideal). That tests the code that synchronizes clocks across replicas.

Measured: **seed 4 simulated 1,458,056 ticks ≈ 4.05 hours of cluster time in
4.9 seconds** of real time, about 3,000× faster than real life, in an unoptimized
Debug build.

## The main loop

Each simulator tick (`Simulator.tick`, `src/vopr.zig:842`) advances every part of the
world one step, in a fixed order:

```mermaid
flowchart TD
    start(["tick"]) --> cl["cluster.tick()"]
    cl --> net["network.step()<br/>deliver packets whose delay expired"]
    net --> disk["storage.step() for each replica<br/>complete reads/writes, maybe corrupt them"]
    disk --> more{"anything<br/>advanced?"}
    more -- yes --> net
    more -- no --> reps["each replica's tick()<br/>timeouts, retries"]
    reps --> req["tick_requests()<br/>clients send new transfers"]
    req --> crash["tick_crash()<br/>maybe crash or restart a replica"]
    crash --> pause["tick_pause()<br/>maybe freeze a replica"]
    pause --> start
```

Because the order is fixed and every random choice comes from the seeded PRNG, the
same seed always produces the exact same history.

## Faults that are nasty but fair

The simulator injects faults the cluster *should* survive, and no more. If it corrupted
every copy of some data, a failure would say nothing about the code.

- **Network** (`src/testing/packet_simulator.zig`): random delay, loss, duplicate
  delivery ("replay"), clogged links, and network partitions (symmetric or one-way).
- **Disk** (`src/testing/storage.zig`): read faults, write faults, and *misdirected*
  writes (data lands in the wrong place). A `ClusterFaultAtlas` spreads faults so that
  **at least one replica always has a good copy** of every piece of data, so repair is
  always possible.
- **Crashes**: when a replica crashes, its in-flight writes may be corrupted
  (`Storage.reset`, `src/testing/storage.zig:274`), like a torn write after power loss.
  The crash chance is **10× higher while the replica has writes in flight**
  (`tick_crash_up`, `src/vopr.zig:1520`), to aim crashes at the most dangerous moment.

| Network | Disk | Process | Clock |
|---|---|---|---|
| delay | slow I/O | crash mid-write | drift |
| drop | corrupt read or write | restart | jumps |
| duplicate | misdirected write | pause (freeze) | periodic swings |
| partition | | upgrade to a new release | |

## Checking: safety, then liveness

Every run has two phases (`main`, `src/vopr.zig:262-360`):

```mermaid
stateDiagram-v2
    [*] --> Safety
    Safety: Safety mode
    Safety: all faults on, clients send requests
    Safety: checkers verify nothing incorrect ever happens
    Liveness: Liveness mode
    Liveness: pick a "core" of replicas, heal them,
    Liveness: stop crashes and partitions among them
    Safety --> Liveness: all requests answered<br/>(or tick budget used up)
    Liveness --> Passed: core converges to the same state
    Liveness --> Failed: no convergence → print seed
    Safety --> Failed: an assertion or checker fails → print seed
    Passed --> [*]
```

- **Safety** ("nothing bad happens"): the `StateChecker`
  (`src/testing/cluster/state_checker.zig`) records the one true sequence of committed
  operations and asserts that every replica's state matches it, by checksum. Two
  replicas committing different things at the same position (split brain) fails
  immediately. Other checkers verify the WAL, the storage grid, and that caught-up
  replicas' data files are **byte-for-byte identical**.
- **Liveness** ("something good eventually happens"): once faults stop for a healthy
  majority, the cluster must catch up and agree. Getting stuck counts as a bug, too.
- **Assertions stay on in production.** The codebase has thousands of `assert`s, and the
  simulator refuses to build in modes that disable them (`src/vopr.zig:133`). Any broken
  invariant crashes the simulation at the exact moment it goes wrong.

## A real run: seed 8, a replica crashes and catches up

I ran `./zig-out/bin/vopr 8`. Each output line is one replica's state change. The
format is documented in `docs/internals/testing.md`. The key columns are the replica
number, an event (`!` crash, `^` restart), its role (`/` primary, `\` backup, `|`
standby), the view (`50V`), and `checkpoint/committed-here/committed-in-cluster`.

```
 0   / .              50V  99/113/113C ...   ← replica 0 is primary of view 50
 1   \  .             50V  99/112/112C ...   ← replica 1 (a backup) has committed op 112
 1 ! #  #                                    ← replica 1 CRASHES
 2   /   .            52V  99/114/114C ...   ← view change: replica 2 is primary (52 mod 5 = 2)
 1 ^ /  v             51V  99/_99/112C ...   ← replica 1 restarts from its op-99 checkpoint
 1   \  .             53V  99/100/124C ...   ← it learns the cluster is at op 124, replays from 100
 1   \  .             53V 119/124/124C ...   ← caught up: same op 124 as everyone else
          PASSED (74857 ticks)
```

```mermaid
sequenceDiagram
    participant R0 as Replica 0
    participant R1 as Replica 1
    participant R2 as Replica 2
    Note over R0: primary, view 50
    Note over R1: backup, committed up to op 112
    Note over R1: CRASH (in-flight writes may be torn)
    Note over R0,R2: view change → view 52,<br/>primary = 52 mod 5 = replica 2
    R2->>R0: prepares continue (op 114 ...)
    Note over R1: restart: load checkpoint (op 99),<br/>check own WAL for damage
    R1->>R2: ask other replicas for missing ops / headers
    R2-->>R1: repair data
    Note over R1: replay ops 100 → 124
    Note over R0,R2: all replicas at op 124, view 53 → PASSED
```

The 9 seeds I ran all passed:

| Seed | Replicas | Crashes | Highest view | Simulated ticks |
|---|---|---|---|---|
| 1 | 4 | 1 | 9 | 28,378 |
| 2 | 1 | 0 | 1 | 29,867 |
| 3 | 1 | 3 | 3 | 263,350 |
| 4 | 2 | 6 | 4 | 1,458,056 |
| 5 | 1 | 0 | 1 | 27,149 |
| 6 | 4 | 0 | 41 | 92,236 |
| 7 | 2 | 2 | 3 | 1,184,110 |
| 8 | 5 | 1 | 53 | 74,857 |
| 42 | 4 | 0 | 1 | 5,325 |

Seed 6 reached view 41 with no crashes at all. Its network dropped 7% of packets and
partitioning was off, so those view changes most likely came from backups timing out
on a primary they couldn't hear from (an inference from the parameters, not traced).

## Why determinism is the superpower: bugs become a number

Running seeds 4 and 8 twice produced **byte-identical output** (474 and 1,466 lines).
So a failure is fully described by **(git commit, seed)**:

```mermaid
flowchart TD
    fleet["Run millions of random seeds<br/>on many CPU cores"] --> fail{"A seed fails"}
    fail -- "prints seed" --> dev["Developer runs<br/>zig build vopr -- SEED"]
    dev --> same["Exact same failure,<br/>every time, on a laptop"]
    same --> debug["Add logs, step through,<br/>fix the bug"]
    debug --> verify["Re-run the seed:<br/>now passes"]
    fail -- no --> fleet
```

On failure the simulator logs `you can reproduce this failure with seed=…`
(`src/vopr.zig:349`). Compare this with a flaky test in a normal distributed system,
where "it failed once on CI" is often the end of the investigation.

## DST vs. other ways to test distributed systems

| Approach | Tests the real code? | Reproducible? | Explores rare timings? |
|---|---|---|---|
| Unit / integration tests | Yes | Yes | No |
| Chaos testing in staging (e.g. Jepsen) | Yes | No | Somewhat, slowly |
| Formal model (TLA+) | No, a model of it | Yes | Yes |
| **Deterministic simulation** | **Yes** | **Yes** | **Yes, at 1000s× real time** |

The architecture doc puts it this way: tools like TLA+ "are of little help if you want to
check if your code implements the algorithm correctly".

The cost: the code must be designed for it from the start. All I/O goes through
swappable interfaces, nothing reads the real clock directly, and no code path depends on
thread timing.

## Where to start reading

1. `docs/internals/vopr.md` and `docs/ARCHITECTURE.md` ("Determinism", "Simulation Testing").
2. `src/vopr.zig`: `main` (the two phases), `options_swarm`, `Simulator.tick`.
3. `src/testing/storage.zig` header comment: which disk faults are allowed, and why.
4. `src/testing/cluster/state_checker.zig`: how correctness is defined.
5. Try it: `./zig/zig build vopr -- 8`. In the browser: <https://sim.tigerbeetle.com>.

---

[← 03. Git](03-git.md) · [Index](README.md) · [05. V8 →](05-v8.md)

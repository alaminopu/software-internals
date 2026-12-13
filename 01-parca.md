# Parca: how a continuous profiler works

Sources read: `parca-dev/parca` (server), `parca-dev/parca-agent`, and the fork it
pins, `parca-dev/opentelemetry-ebpf-profiler` at commit `302e24b6`.

## What it is

Parca answers one question: **which parts of my code are using the CPU right now?**

It is a *continuous profiler*: it runs all the time in production, not only while
someone is debugging, and shows which functions use the most CPU time.

### The idea: sampling

Think of a photographer who photographs every desk in an office 19 times a second
and notes what each person is working on. After an hour, you count the photos:
"Alice was writing emails in 60% of them."

Parca does the same with programs:

1. 19 times per second, per CPU core, the Linux kernel briefly pauses whatever is running.
2. Parca records the **call stack**, the chain of functions that led here:
   `main → handleRequest → parseJSON`.
3. The program continues. Each pause takes microseconds, so overhead is about 1%.

Over millions of samples, the functions that appear most often are the ones using the
most CPU.

```mermaid
timeline
    title One CPU core, sampled 19 times per second (about every 53 ms)
    0 ms   : main → handleRequest → parseJSON
    53 ms  : main → handleRequest → parseJSON
    105 ms : main → gc
    158 ms : main → handleRequest → db.Query
    211 ms : main → handleRequest → parseJSON
```

Counting these 5 samples: `parseJSON` 3/5 = 60%, `db.Query` 1/5 = 20%, `gc` 1/5 = 20%.

### The three parts

| Part   | Runs where                | Does what |
|--------|---------------------------|-----------|
| Agent  | Every machine you watch   | Takes samples with an eBPF program inside the Linux kernel. No code changes or restarts. |
| Server | One central place         | Receives samples from all agents, stores them, turns memory addresses into function names. |
| UI     | Browser                   | Draws a **flame graph**: wider box = more CPU time spent there. |

```mermaid
flowchart LR
    subgraph m1["Machine A"]
        a1["App processes"] -.sampled by.- ag1["Parca agent"]
    end
    subgraph m2["Machine B"]
        a2["App processes"] -.sampled by.- ag2["Parca agent"]
    end
    ag1 -- "stacks every 5 s" --> srv["Parca server<br/>store + symbolize"]
    ag2 -- "stacks every 5 s" --> srv
    srv -- "flame graph" --> ui["UI in your browser"]
```

![Example flame graph: main 100%, handleRequest 80%, gc 20%, parseJSON 60%, db.Query 20%](images/flamegraph.svg)

The width of a box is its share of CPU time. In this example, `parseJSON` is the
place to optimize.

Why it matters: profiles are the newest OpenTelemetry signal, alongside logs,
metrics and traces. Traces show *which request* was slow; profiles show *which line
of code* used the CPU.

## Design principle

**Do as little as possible on the profiled host, and push expensive work late.**
The kernel only walks the stack. The agent ships raw addresses. The server turns
addresses into function names only when someone opens a flame graph.

```mermaid
flowchart TB
    subgraph kernel["Linux kernel"]
        perf["perf event<br/>19 Hz per CPU"] --> unwind["eBPF unwinders<br/>native ⇄ interpreter"]
        unwind --> ring["Ring buffer<br/>whole trace"]
    end
    subgraph agent["Parca agent (user space)"]
        sync["Sync process<br/>/proc/PID/maps,<br/>load unwind tables"]
        handle["HandleTrace<br/>kernel + Python names"] --> rep["Reporter<br/>labels + Arrow rows"]
        up["Debug info uploader"]
    end
    subgraph server["Parca server"]
        db[("FrostDB")] --> q["Query<br/>group by stack,<br/>symbolize, build tree"]
        dbg[("Debug info<br/>by build ID")]
    end
    ring --> handle
    rep -- "WriteArrow every 5 s" --> db
    unwind -. "unknown PID" .-> sync
    rep -. "new binary" .-> up
    up -.-> dbg
    dbg -. "used at query time" .-> q
    q --> ui["Flame graph"]
```

## 1. Kernel: walking the stack (eBPF)

- **The problem:** production binaries are compiled without frame pointers, so there
  is no simple linked list of frames to follow.
- **Unwind rules are prepared ahead of time in user space.** The agent reads each
  binary's `.eh_frame`, `.debug_frame` and `.gopclntab` once and turns them into
  compact "stack deltas". Each delta is the rule for one address range: where the
  caller's frame (CFA) and the return address are.
    - One delta is **4 bytes**: `{u16 addrLow; u16 unwindInfo}`
      (`support/ebpf/types.h:1137`).
    - Deltas are grouped into 64 KiB pages: one hash lookup, then a binary search
      capped at 16 steps (`native_stack_trace.h:104`).

- **The eBPF verifier shapes the design.**
    - One BPF program unwinds at most **8 native frames**, then tail-calls itself or an
      interpreter unwinder (Python, JVM, V8, Ruby, .NET, BEAM, ...).
    - It stops at **29 tail calls**, so there is always room left to report the trace
      (`tracemgmt.h:1048`).
- **Python:** the struct offsets come from CPython's own `tp_members` metadata
  instead of being hard-coded per version. If the kernel can't read a code object
  (for example, it is paged out), it sends the raw address and user space resolves it.
- **Lazy process discovery:** the first sample from an unknown PID is dropped and
  reported. User space then parses `/proc/PID/maps` and loads that process's tables.

How the eBPF code finds the rule for one return address, and uses it to step to the
caller:

```mermaid
flowchart TD
    pc["Program counter (PC)<br/>e.g. 0x7f12_3456_789a"] --> lpm["pid_page_to_mapping_info (LPM trie)<br/>PID + PC → which file, load bias"]
    lpm --> page["stack_delta_page_to_info (hash)<br/>file + 64 KiB page → first delta, count"]
    page --> bs["Binary search the page's deltas<br/>by low 16 bits of the address, ≤ 16 steps"]
    bs --> delta["StackDelta: 4 bytes<br/>addrLow (u16) | unwindInfo index (u16)"]
    delta --> info["unwind_info_array[index]<br/>e.g. CFA = RSP + 16, return address at CFA − 8"]
    info --> step["Compute CFA, read return address,<br/>SP = CFA → caller's frame"]
    step -- "next frame" --> pc
```

How one sample hops between BPF programs (each program has a small instruction budget):

```mermaid
flowchart LR
    entry["native_tracer_entry<br/>read registers,<br/>kernel stack"] --> nat["native unwinder<br/>≤ 8 frames"]
    nat -- "more native frames" --> nat
    nat -- "PC inside interpreter loop" --> py["Python unwinder<br/>≤ 10-15 frames"]
    py -- "back in native code" --> nat
    nat -- "PC inside JVM / V8 / Ruby ..." --> other["other interpreter<br/>unwinders"]
    other --> nat
    nat -- "end of stack or<br/>29 tail calls used" --> stop["unwind_stop<br/>send trace to ring buffer"]
```

## 2. Agent: ships addresses, not names

- **Whole traces go through a BPF ring buffer**, with no hashing in the kernel. An
  upstream design doc removed it for simplicity.
- **Every sample becomes one Arrow row.** Repeated stacks cost a few integers thanks
  to the `ListView<Dictionary<Location>>` encoding.
- **Every 5 s (±20% jitter)** the batch is LZ4-compressed and sent in one
  `WriteArrow` call.
- **Labels** come from process, container and k8s metadata plus Prometheus
  relabeling.
- **Native frames leave as build ID + address.** Only kernel frames (via kallsyms)
  and interpreted frames get names on the host.
- **Debug info is uploaded once per build ID**, stripped to debug sections only.
  The handshake is `ShouldInitiateUpload → InitiateUpload → upload →
  MarkUploadFinished`, and the server checks debuginfod first.

```mermaid
sequenceDiagram
    participant A as Agent
    participant S as Parca server
    participant D as debuginfod
    participant B as Object storage
    A->>S: ShouldInitiateUpload(build ID)
    S->>D: Exists(build ID)?
    alt public debug info exists
        D-->>S: yes
        S-->>A: no upload needed
    else not found
        S-->>A: please upload
        A->>A: strip binary to debug sections only
        A->>S: InitiateUpload(build ID, hash, size)
        S-->>A: upload ID + signed URL (or gRPC stream)
        A->>B: PUT debug file
        A->>S: MarkUploadFinished(upload ID)
    end
```

What one sample looks like on the wire. Native frames carry no names yet:

```mermaid
flowchart LR
    row["One Arrow row"] --> lbl["labels<br/>pod=api-7f, container=api"]
    row --> val["value = 1 sample<br/>period = 52.6 ms"]
    row --> st["stacktrace"]
    st --> f1["frame: kernel<br/>name = do_syscall_64"]
    st --> f2["frame: Python<br/>name = handle(), app.py:42"]
    st --> f3["frame: native<br/>build ID ab12... + address 0x4a3f20<br/>(no name yet)"]
```

## 3. Server: stores, then symbolizes late

- **Storage: FrostDB**, Polar Signals' embedded columnar database (in-memory LSM,
  then Parquet in object storage).
    - A stack is stored as a list of location blobs that each describe themselves,
      dictionary-encoded, with no separate ID table.
- **Query:** a flame graph is a scan plus `GROUP BY stacktrace`.
    - Function names are resolved at this point, **once per unique dictionary entry**,
      using DWARF / gopclntab / symtab, with a Badger cache
      (`pkg/parcacol/querier.go:1015`).
    - The tree is built on the server and sent to the UI as LZ4 Arrow IPC.
- **Diff views** append the baseline's rows with negated values, so the subtraction
  happens while the tree is built.

What happens when you open a flame graph:

```mermaid
flowchart TD
    req["UI: flame graph for<br/>pod=api, last 1 hour"] --> scan["FrostDB scan<br/>filter labels + time range"]
    scan --> group["GROUP BY stacktrace<br/>sum(value)"]
    group --> uniq["Unique locations<br/>(dictionary entries)"]
    uniq --> sym{"Already has<br/>a name?"}
    sym -- "yes: kernel, Python, ..." --> tree
    sym -- "no: native address" --> look["Look up debug info by build ID<br/>DWARF → gopclntab → symtab<br/>(cached)"]
    look --> tree["Build flame graph tree<br/>merge identical frames"]
    tree --> out["Send to UI as compressed Arrow"]
```

How storage dedups stacks: each distinct location is stored once in a dictionary,
and each row's stack is a list of indexes into it. Identical stacks repeat only
small integers.

| Location dictionary | | Rows (one per sample) | stack |
|---|---|---|---|
| 0 | `main` | row 1 | `[0, 1, 2]` → main → handleRequest → parseJSON |
| 1 | `handleRequest` | row 2 | `[0, 1, 2]` (same stack, same indexes) |
| 2 | `parseJSON` | row 3 | `[0, 3]` → main → gc |
| 3 | `gc` | | |

## Notes

- The profiler's `doc/internals.md` is out of date: it describes a trace handler with
  BPF hashing that no longer exists.
- **Possible bug, not confirmed by a test:** `pkg/query/flamegraph_arrow.go:1689`
  uses `max` where `min` is expected for `smallestDiffValue`.

---

[Index](README.md) · [02. SQLite →](02-sqlite.md)

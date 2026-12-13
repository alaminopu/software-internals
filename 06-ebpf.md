# Linux eBPF: safe programs inside the kernel

Source read: `torvalds/linux` at `6628e7d` (Linux 7.4-rc1, 2026-11-01), a sparse checkout of
`kernel/bpf/`, `arch/x86/net/`, `include/linux/bpf*.h`, `include/linux/filter.h` and
`include/uapi/linux/bpf.h`.
Experiments: the VM's kernel, **Linux 6.1.158**, with `clang -target bpf`, `bpftool` and
`bpftrace 0.17` (installed with apt). Line numbers refer to Linux `main`; the 6.1 kernel is
older, so some details differ.

## What it is

eBPF lets you **load small programs into a running Linux kernel** and run them when
something happens: a system call, a network packet arriving, a function being entered, a
timer firing. No kernel module, no reboot, no recompiling the kernel.

It is what powers most modern Linux observability and networking tools:

| Tool | Uses eBPF for |
|---|---|
| Parca, the OTel eBPF profiler | Walking stacks on every CPU sample (see [`01-parca.md`](01-parca.md)) |
| bpftrace, BCC | One-line tracing scripts |
| Cilium | Kubernetes networking and firewalls |
| Katran (Meta), Cloudflare | Load balancing and DDoS filtering at line rate |
| Falco, Tetragon | Security monitoring |

The hard problem: kernel code that crashes takes the whole machine down, and kernel code
can read anything. So how can the kernel safely run code that *users* wrote?

The answer is a pipeline with a **verifier** at its heart: a static analyzer that proves a
program is safe *before* it is allowed to run.

```mermaid
flowchart TD
    c["Your program in C<br/>(or bpftrace script)"] --> clang["clang -target bpf<br/>→ eBPF bytecode in an ELF file"]
    clang --> load["bpf() system call<br/>BPF_PROG_LOAD"]
    load --> ver{"Verifier<br/>proves it is safe"}
    ver -- "rejected" --> err["Error + verifier log<br/>(nothing runs)"]
    ver -- "accepted" --> rewrite["Rewrite: resolve maps,<br/>helpers, patch instructions"]
    rewrite --> jit["JIT → native x86 / arm64 code<br/>(or the interpreter if no JIT)"]
    jit --> attach["Attach to a hook<br/>tracepoint, kprobe, XDP, cgroup ..."]
    attach --> run["Runs on every event"]
    run <--> maps[("Maps<br/>shared with user space")]
```

## 1. The eBPF virtual machine

eBPF is a small, RISC-like instruction set designed to map 1:1 onto real CPUs:

- **11 registers**, 64-bit: `r0` (return value), `r1`–`r5` (function arguments),
  `r6`–`r9` (preserved across calls), `r10` (read-only frame pointer)
  (`include/uapi/linux/bpf.h:86`).
- **512 bytes of stack** (`MAX_BPF_STACK 512`, `include/linux/filter.h:100`).
- Each instruction is 8 bytes: opcode, two registers, a 16-bit offset, a 32-bit immediate.
- Programs can't call arbitrary kernel functions. They call a fixed set of **helpers**
  (`bpf_map_lookup_elem`, `bpf_get_current_pid_tgid`, `bpf_ringbuf_output` ...).
  Linux `main` lists 212 of them (`FN(...)` entries in `include/uapi/linux/bpf.h`), plus
  newer "kfuncs".

The registers were chosen so a JIT can map them straight onto hardware registers. The x86
mapping (`reg2hex`, `arch/x86/net/bpf_jit_comp.c:161`) puts `r1`–`r5` exactly where the x86
calling convention passes arguments, so a helper call becomes a plain `call`:

| eBPF | x86-64 | Why |
|---|---|---|
| r0 | RAX | return value |
| r1, r2, r3, r4, r5 | RDI, RSI, RDX, RCX, R8 | the C argument registers, in order |
| r6–r9 | RBX, R13, R14, R15 | callee-saved, survive helper calls |
| r10 | RBP | frame pointer |

### A real program

I wrote a program that counts `openat` calls per process in a hash map:

```c
struct { __uint(type, BPF_MAP_TYPE_HASH); __uint(max_entries, 1024);
         __type(key, __u32); __type(value, __u64); } counts SEC(".maps");

SEC("tracepoint/syscalls/sys_enter_openat")
int count_openat(void *ctx) {
    __u32 pid = bpf_get_current_pid_tgid() >> 32;
    __u64 one = 1, *val = bpf_map_lookup_elem(&counts, &pid);
    if (val) __sync_fetch_and_add(val, 1);
    else     bpf_map_update_elem(&counts, &pid, &one, BPF_ANY);
    return 0;
}
```

clang turned it into 23 eBPF instructions. After loading, `bpftool prog dump xlated` shows
what the kernel actually stores, with the source lines interleaved:

```
   0: (85) call bpf_get_current_pid_tgid#171248
   1: (77) r0 >>= 32                       ; pid = upper 32 bits
   2: (63) *(u32 *)(r10 -4) = r0           ; put pid on the stack
   5: (bf) r2 = r10
   6: (07) r2 += -4                        ; r2 = &pid
   7: (18) r1 = map[id:36]                 ; r1 = the map (patched in at load time)
   9: (85) call bpf_map_lookup_elem#170640
  10: (15) if r0 == 0x0 goto pc+2          ; NULL check
  11: (db) lock *(u64 *)(r0 +0) += r6      ; atomic increment
  ...
  22: (95) exit
```

In clang's output, instruction 7 was `r1 = 0 ll`, a placeholder. The kernel replaced it
with a real pointer to map 36, and replaced the helper numbers with offsets to the actual
kernel functions.

## 2. The verifier: proving safety before running

The verifier (`kernel/bpf/verifier.c`, about 24,000 lines, entry point `bpf_check` at
`:23803`) simulates **every possible path** through the program and tracks what each
register could hold. It must prove:

- The program **always terminates**.
- Every memory access is **in bounds** and to memory the program is allowed to touch.
- Pointers that might be NULL are **checked before use**.
- No uninitialized memory is read, and no kernel pointers leak to user space.
- Helpers are called with arguments of the right type.

```mermaid
flowchart TD
    start["Instruction 0<br/>r1 = ctx, r10 = stack, others = uninit"] --> step["Simulate one instruction:<br/>update each register's type + value range"]
    step --> check{"Is this access<br/>provably safe?"}
    check -- "no" --> reject["Reject with an error"]
    check -- "yes" --> branch{"Branch?"}
    branch -- "yes" --> both["Explore BOTH sides<br/>(push one onto a stack)"]
    branch -- "no" --> seen
    both --> seen{"Seen an equivalent<br/>state here before?"}
    seen -- "yes: prune" --> next["Next pending path"]
    seen -- "no" --> limit{"Over 1M<br/>instructions?"}
    limit -- "yes" --> toolarge["Reject: too large"]
    limit -- "no" --> step
    next --> done{"All paths<br/>reach exit?"}
    done -- "yes" --> accept["Accept"]
```

### Registers have types

The verifier doesn't just track numbers; it tracks **what kind of thing** each register
holds. Here is the verifier log of my counting program around the NULL check:

```
 9: call bpf_map_lookup_elem   ; R0 = map_value_or_null
10: if r0 == 0x0 goto pc+2     ; on the fall-through path: R0 = map_value
11: lock *(u64 *)(r0 +0) += r6 ; allowed: R0 is a map_value with 8-byte values (vs=8)
processed 23 insns (limit 1000000)
```

After `bpf_map_lookup_elem`, `r0` has type `map_value_or_null`. The `if r0 == 0` branch
**narrows** the type: on the path where it isn't zero, `r0` becomes `map_value`
(`mark_ptr_or_null_regs`, `verifier.c:18592`), and only then can it be dereferenced.

```mermaid
stateDiagram-v2
    [*] --> map_value_or_null: bpf_map_lookup_elem()
    map_value_or_null --> map_value: if (r0 != 0) branch
    map_value_or_null --> scalar_zero: if (r0 == 0) branch
    map_value --> [*]: load/store allowed<br/>within value size
    map_value_or_null --> rejected: dereference<br/>→ invalid mem access
```

### Experiment: forgetting the NULL check

The same program without the check:

```c
__u64 *val = bpf_map_lookup_elem(&counts, &pid);
*val += 1;            /* BUG: val may be NULL */
```

The kernel refuses to load it:

```
6: (85) call bpf_map_lookup_elem#1    ; R0_w=map_value_or_null(id=1,off=0,ks=4,vs=8,imm=0)
7: (79) r1 = *(u64 *)(r0 +0)
R0 invalid mem access 'map_value_or_null'
processed 7 insns (limit 1000000)
```

This message comes from `check_mem_access` (`verifier.c:7240`, message at `:7296`). The bug
was caught after simulating 7 instructions, before the program ever ran. In a kernel
module, the same bug would be a kernel crash in production.

### Experiment: loops and the 1-million-instruction limit

Loops used to be forbidden. Since Linux 5.3 they're allowed if the verifier can prove they
end, which it does the simple way: it **simulates every iteration**. I loaded
`for (i = 0; i < N; i++) s += i;` (compiled with `-fno-unroll-loops`) for different N:

| N (iterations) | Instructions the verifier simulated | Result |
|---|---|---|
| 10 | 74 | accepted |
| 1,000 | 7,004 | accepted |
| 100,000 | 700,004 | accepted |
| 1,000,000 | 1,000,001 | **rejected**: `BPF program is too large` |

About 7 simulated instructions per iteration, until it hits the hard limit
`BPF_COMPLEXITY_LIMIT_INSNS 1000000 /* yes. 1M insns */` (`include/linux/bpf.h:2573`).
This is the constraint that forced the Parca profiler to unwind only 8 native frames per
program and chain programs with tail calls ([`01-parca.md`](01-parca.md), section 1).

A loop the verifier *can't* prove ends:

```c
volatile __u64 x = bpf_get_prandom_u32();
while (x != 7) x = x * 3 + 1;
```

```
infinite loop detected at insn 11
processed 140 insns
```

The message comes from `bpf_is_state_visited` (`kernel/bpf/states.c:1390`, message at
`:1568`): the verifier reached instruction 11 again in a state that was no more precise
than before, so simulating further would never finish.

(A side lesson: my first version without `volatile` was *accepted*, because clang deleted
the side-effect-free loop entirely. The verifier checks the bytecode, not your C.)

### State pruning: why verification doesn't explode

With every branch doubling the paths, a program with 30 `if`s would have a billion paths.
The verifier saves a snapshot of register states at some instructions. When it reaches the
same instruction again with a state that is **equal or more constrained** than one already
proven safe, it stops exploring that path. In the logs above, `total_states 2` for the
counting program means only 2 snapshots were needed.

## 3. Running it: interpreter or JIT

After verification, the kernel picks how to run the program
(`bpf_prog_select_runtime`, `kernel/bpf/core.c:2799`):

- **JIT** (the normal case): `bpf_int_jit_compile` → `do_jit`
  (`arch/x86/net/bpf_jit_comp.c:4812`, `:2516`) translates each eBPF instruction into a
  few x86 instructions. The result runs at roughly native-C speed.
- **Interpreter**: `___bpf_prog_run` (`kernel/bpf/core.c:1871`), a loop that jumps through
  a 256-entry table of labels, one per opcode (`goto *jumptable[insn->code]`, `:1899`).
  This is the same "threaded dispatch" trick as fast bytecode interpreters like CPython's.

**Surprise in this VM:** its kernel is built without a JIT:

```
$ bpftool feature probe kernel | grep JIT
CONFIG_BPF_JIT is not set
$ bpftool prog show
492: tracepoint  name count_openat  ...  xlated 184B  not jited
```

So every program here runs on the interpreter. Most distribution kernels enable the JIT,
and many set `CONFIG_BPF_JIT_ALWAYS_ON` to remove the interpreter for security (it makes
some Spectre attacks harder).

```mermaid
flowchart LR
    bc["Verified eBPF bytecode"] --> sel{"CONFIG_BPF_JIT?"}
    sel -- "yes (most distros)" --> jit["x86 JIT: do_jit()<br/>1 eBPF insn → 1-4 x86 insns"] --> native["Native code<br/>called directly"]
    sel -- "no (this VM)" --> interp["___bpf_prog_run()<br/>jump table per opcode"]
```

### Experiment: what a probe costs

A Python loop doing 200,000 `open()` + `close()` of a file, with and without a bpftrace
program that counts `openat` per process (attached to `raw_syscalls:sys_enter`, so it runs
on *every* system call and filters on the syscall number):

| | ns per open+close (3 runs) | Mean |
|---|---|---|
| No probe | 1,258 / 1,235 / 1,343 | 1,279 |
| With probe (interpreted) | 1,373 / 1,455 / 1,467 | 1,432 |

About **+150 ns per open+close**, so roughly 75 ns per probe run (two system calls each),
including the tracepoint dispatch and a hash-map update, on the slow interpreter path.
The map showed **200,046 opens** for each run's Python process: the 200,000 in the loop plus
interpreter startup. Every event was counted, none were sampled or lost.

(Single runs on a 1-CPU VM are noisy; treat the overhead as an order of magnitude.)

## 4. Maps: memory shared with user space

eBPF programs keep no state between runs. Instead they use **maps**: kernel data structures
created through the `bpf()` system call and accessible from both the program (via helpers)
and user space (via file descriptors). Linux `main` has 36 map types; the common ones:

| Map type | What it is | Used for |
|---|---|---|
| `HASH` (`kernel/bpf/hashtab.c`) | Hash table | Counting per PID, per connection |
| `ARRAY` (`arraymap.c`) | Fixed array, preallocated | Configuration, per-index counters |
| `PERCPU_HASH` / `PERCPU_ARRAY` | One copy per CPU | Counters without locking |
| `LPM_TRIE` (`lpm_trie.c`) | Longest-prefix match | IP routing; Parca's PID → memory mapping lookup |
| `PROG_ARRAY` | Array of programs | Tail calls between programs |
| `RINGBUF` (`ringbuf.c`) | Shared ring buffer | Sending events to user space |
| `HASH_OF_MAPS` | Map of maps | Parca's one-table-per-binary unwind info |

```mermaid
flowchart LR
    subgraph kernel["Kernel"]
        p1["eBPF program<br/>(tracepoint)"] -- "bpf_map_update_elem" --> m[("HASH map<br/>pid → count")]
        p1 -- "bpf_ringbuf_output" --> rb[("RINGBUF")]
    end
    subgraph user["User space"]
        tool["bpftool / bpftrace /<br/>your agent"]
    end
    tool -- "bpf(BPF_MAP_LOOKUP_ELEM)<br/>poll counts" --> m
    rb -- "mmap: read events<br/>with no copy" --> tool
```

`bpftool map show` for my program: `36: hash name counts  key 4B  value 8B
max_entries 1024  memlock 16384B`. All sizes are fixed when the map is created; nothing
allocates without limit inside an eBPF program.

### The ring buffer's double-mapping trick

The ring buffer (`kernel/bpf/ringbuf.c`) has to handle records that wrap around the end of
the buffer. Instead of splitting them, it **maps every data page twice, back to back**
(comment at `ringbuf.c:105`):

```
| meta pages |  real data pages  |  same data pages  |
|            | 1 2 3 4 5 6 7 8 9 | 1 2 3 4 5 6 7 8 9 |
```

A record that starts at page 9 and continues into page 1 is still contiguous in virtual
memory, so neither the kernel nor the reader ever needs wrap-around code. Producers call
`bpf_ringbuf_reserve` (`:540`) to claim space, fill it in place, then `bpf_ringbuf_submit`
(`:587`); user space reads the same pages through `mmap` with no copying.

## 5. Hooks: where programs attach

Linux `main` has 31 program types. A program's type decides where it can attach, what its
context argument `r1` points to, and which helpers it may call.

```mermaid
flowchart TD
    subgraph net["Network"]
        nic["NIC driver"] --> xdp["XDP<br/>before the kernel allocates<br/>a packet buffer"]
        xdp --> tc["tc (traffic control)<br/>ingress / egress"]
        tc --> sock["socket / cgroup hooks"]
    end
    subgraph trace["Tracing"]
        tp["tracepoints<br/>stable kernel events"]
        kp["kprobes / fentry<br/>any kernel function"]
        up["uprobes / USDT<br/>any user-space function"]
        perf["perf events<br/>CPU sampling (Parca)"]
    end
    subgraph sec["Security"]
        lsm["LSM hooks<br/>allow or deny operations"]
    end
```

- **Tracepoints** are stable, documented kernel events. Here the `syscalls:sys_enter_*`
  tracepoints didn't exist (bpftrace: `tracepoint not found: syscalls:sys_enter_openat`),
  so I used the generic `raw_syscalls:sys_enter` and filtered by syscall number 257. Which
  hooks exist depends on how the kernel was configured.
- **kprobes** can attach to almost any kernel function, but are not a stable API.
- **XDP** runs in the network driver before a packet is even turned into a kernel
  `sk_buff`, which is why eBPF load balancers can drop or redirect millions of packets
  per second per core.

## 6. Tail calls and BTF

- **Tail calls** let one program jump to another through a `PROG_ARRAY` map, without
  returning. The chain is capped at `MAX_TAIL_CALL_CNT 33` (`include/linux/bpf.h:2574`).
  Each program in the chain is verified separately, which is how big tools stay under the
  1M-instruction limit. Parca stops at 29 to keep room for its final reporting step.
- **BTF** (BPF Type Format) is compact type information for the whole kernel, exposed at
  `/sys/kernel/btf/vmlinux` (present in this VM). It lets programs read kernel structs
  without hard-coded offsets and be compiled once for many kernel versions ("CO-RE":
  compile once, run everywhere), because libbpf fixes up the field offsets at load time.

## Putting it together

```mermaid
sequenceDiagram
    participant U as User space (bpftool)
    participant K as bpf() syscall
    participant V as Verifier
    participant J as JIT / interpreter
    participant H as Hook (tracepoint)
    U->>K: BPF_MAP_CREATE (hash, 1024 entries)
    K-->>U: map fd
    U->>K: BPF_PROG_LOAD (bytecode, map fd)
    K->>V: bpf_check(): simulate all paths
    V-->>K: safe (23 insns processed)
    K->>J: compile, or keep for the interpreter
    K-->>U: program fd
    U->>H: attach program to the event
    Note over H: every openat() now runs the program
    H->>J: run with r1 = event context
    J->>K: helper: update map
    U->>K: BPF_MAP_LOOKUP_ELEM: read counts
```

## Things that make eBPF special

- **Safety by proof, not by sandboxing at run time.** Checks are done once at load time,
  so the program runs with no extra checks per instruction.
- **Designed for the JIT.** The register set and calling convention match real CPUs, so
  JIT output is close to what a C compiler would produce.
- **Bounded everything.** Bounded stack, bounded loops, fixed-size maps, a limit on
  verified instructions and on tail calls. Limits are the price of running user code in
  the kernel.
- **The verifier is the hardest part.** It is the largest file in `kernel/bpf/`, and bugs
  in it are security bugs, which is why unprivileged eBPF is off on most systems (this
  VM: `/proc/sys/kernel/unprivileged_bpf_disabled = 2`).

## Where to start reading

1. `Documentation/bpf/` in the kernel tree, especially `verifier.rst` and the
   instruction set docs.
2. `include/uapi/linux/bpf.h`: registers, instruction format, helpers, map and program types.
3. `kernel/bpf/verifier.c`: `bpf_check`, `do_check` (`:20517`), `check_mem_access`.
4. `kernel/bpf/core.c`: `___bpf_prog_run`, the whole interpreter on one screen per opcode group.
5. `arch/x86/net/bpf_jit_comp.c`: `reg2hex` and `do_jit`.
6. Try it: `sudo bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'`,
   then `sudo bpftool prog show` and `sudo bpftool prog dump xlated id <ID>`.

---

[← 05. V8](05-v8.md) · [Index](README.md) · [07. Redis →](07-redis.md)

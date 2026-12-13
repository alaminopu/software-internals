# Process sandboxes on Linux: seccomp-bpf, Landlock, namespaces, and how Chromium, bubblewrap and systemd combine them

Sources read: **Linux** `torvalds/linux` at `6628e7d` (2026-11-01): `kernel/seccomp.c`,
`include/uapi/linux/seccomp.h`, `include/uapi/linux/landlock.h`, `security/landlock/{syscalls.c,
ruleset.c, ruleset.h, domain.c, fs.c, net.c, limits.h}`, `net/core/filter.c` (the classic-to-eBPF
converter), and the docs `Documentation/userspace-api/seccomp_filter.rst` and `landlock.rst`.
**Chromium** at `9d09d3e6` (2026-11-03): `sandbox/linux/seccomp-bpf/sandbox_bpf.cc`,
`sandbox/linux/bpf_dsl/policy_compiler.cc`, `sandbox/linux/seccomp-bpf-helpers/{baseline_policy.cc,
syscall_sets.cc}`, `sandbox/policy/linux/{bpf_renderer_policy_linux.cc, sandbox_linux.cc,
sandbox_seccomp_bpf_linux.cc}`, `sandbox/linux/syscall_broker/broker_process.h`,
`sandbox/linux/services/{namespace_sandbox.cc, credentials.cc}`, `docs/linux/sandbox_ipc.md`.
**bubblewrap** `containers/bubblewrap` at `1fb0aa2` (2026-10-14): `bubblewrap.c`. **OpenBSD**
`sys/kern/kern_pledge.c` rev 1.369 (2026-09-21, GitHub mirror commit `1c37ded`), and the man pages
`pledge.2` and `unveil.2`. Mojo is described from memory of Chromium's design docs; I did not read
Mojo source for this note.
Binaries actually run: the **running kernel is Linux 6.1.158** (`uname`), which is older than the
source I read. It has `CONFIG_SECCOMP_FILTER=y`, `CONFIG_SECURITY_LANDLOCK=y` (active LSMs:
`capability,landlock`), `CONFIG_USER_NS=y`, **no `CONFIG_BPF_JIT`** (so seccomp filters run in the
BPF interpreter) and **no `CONFIG_CHECKPOINT_RESTORE`**. Its Landlock ABI is **2**; the source is at
ABI **12**. Also run: gcc 12.2, glibc 2.36, libseccomp 2.5.4 (Debian `libseccomp-dev` and
`seccomp`), bubblewrap 0.8.0 (Debian, older than the source read), strace 6.1, systemd 252,
Google Chrome 156.0.8078.79 (the binary may not match the Chromium source commit exactly).
Machine: a test VM, a 1-vCPU Firecracker VM with 2 GB RAM shared with other workloads. Timings are
best-of-N with configurations interleaved, and they still move by 10-30% between runs.

## What it is

A **sandbox** is a process that has given up most of what it could do, so that a bug in it (a
memory-corruption exploit in a parser, say) cannot do much harm. On Linux there is no single
"sandbox" switch. There are about five independent mechanisms, and real sandboxes stack them:

| Mechanism | Question it answers | Granularity | Needs root? |
|---|---|---|---|
| **seccomp-bpf** | which *system calls*, with which *argument values*, may run | syscall number + raw register values | no (needs `no_new_privs`) |
| **Landlock** | which *files and directories* (and TCP ports, ABI 4+) may be touched | file hierarchies, access-right bits | no (needs `no_new_privs`) |
| **namespaces** | what the process can *see*: mounts, PIDs, network, users | per resource type | no, if user namespaces are allowed |
| **capabilities** | which root powers the process holds | ~41 bits | dropping is always allowed |
| **`no_new_privs`** | can `execve` ever *gain* privileges (setuid, file caps)? | one bit, one-way | no |

The key idea in all of them is **one-way restriction**: a process can always make itself weaker,
never stronger, and its children inherit the restrictions. A filter, once installed, cannot be
removed. A Landlock domain, once entered, cannot be left.

Analogy: a building. Namespaces are what rooms the tenant can see through the windows. Landlock is
the key ring (these doors, and only to read). seccomp is the list of verbs the tenant may say to
the building manager (the kernel) at all. Capabilities are master keys, which you hand back.
`no_new_privs` promises that no door the tenant walks through later gives back a master key.

OpenBSD solves the same problem with two calls, `pledge("stdio rpath")` and `unveil(path, "r")`.
That is the simple-API contrast in section 3. Wasm takes a different road: the sandboxed code is
compiled so that it *cannot* make syscalls at all ([31-wasmtime.md](31-wasmtime.md)). gVisor puts a
whole user-space kernel between the app and Linux and seccomp-filters *that*
([15-containers.md](15-containers.md), section 6).

```mermaid
flowchart TD
    app["sandboxed process<br/>(renderer, parser, service)"] -- "syscall instruction" --> entry["kernel syscall entry"]
    entry --> sc{"seccomp filters<br/>(classic BPF on nr, arch, args)"}
    sc -- "KILL / TRAP / ERRNO" --> stop["syscall never runs"]
    sc -- "USER_NOTIF" --> sup["supervisor process decides"]
    sc -- "ALLOW / LOG" --> body["syscall body<br/>path lookup, socket ops"]
    body --> ns["namespaces decide what exists<br/>mount table, pid table, net devices"]
    body --> lsm{"LSM hooks<br/>Landlock domain layers"}
    lsm -- "deny" --> eacces["EACCES"]
    lsm -- "allow" --> dac{"classic checks<br/>uid, mode bits, capabilities"}
    dac --> ok["work happens"]
    nnp["no_new_privs bit<br/>required to install seccomp or Landlock"] -.-> sc
    nnp -.-> lsm
```

seccomp runs *before* the syscall, on raw numbers: it cannot see a path string, only a pointer.
Landlock runs *inside* the syscall, at LSM hooks (Linux Security Module hooks, the same places
SELinux and AppArmor use), after the kernel has resolved the path to a real inode. That split is
the main reason both exist.

## 1. seccomp-bpf: a tiny program that judges every syscall

**seccomp** ("secure computing") started in 2005 as *strict mode*: only `read`, `write`, `exit`
and `sigreturn`. In 2012 (Linux 3.5) it gained **filter mode**: the process hands the kernel a
**classic BPF** program. Classic BPF (cBPF) is the small packet-filter bytecode from 1992 that
`tcpdump` uses. It has one accumulator `A`, an index register `X`, 16 scratch words, forward-only
jumps, and no loops. It is *not* eBPF (see [06-ebpf.md](06-ebpf.md)): there are no maps, no helper
calls, no verifier of the eBPF kind. Instead of a packet, the program reads this struct
(`include/uapi/linux/seccomp.h:64`):

```c
struct seccomp_data {
    int   nr;                   /* syscall number */
    __u32 arch;                 /* AUDIT_ARCH_X86_64 etc. */
    __u64 instruction_pointer;  /* where the syscall came from */
    __u64 args[6];              /* raw register values, NOT the memory they point to */
};
```

It returns a 32-bit value: the top 16 bits are the **action**, the low 16 bits are data
(`seccomp.h:40-53`):

| Action | Value | Effect |
|---|---|---|
| `KILL_PROCESS` | `0x80000000` | whole process dies with SIGSYS (core dump) |
| `KILL_THREAD` | `0x00000000` | only this thread dies |
| `TRAP` | `0x00030000` | syscall skipped, SIGSYS delivered; the handler can emulate it |
| `ERRNO` | `0x00050000` | syscall skipped, returns `-data` (e.g. `-EPERM`) |
| `USER_NOTIF` | `0x7fc00000` | thread sleeps, a supervisor process decides (section 2) |
| `TRACE` | `0x7ff00000` | a ptrace tracer is asked ([54-debuggers.md](54-debuggers.md)) |
| `LOG` | `0x7ffc0000` | allowed, but logged |
| `ALLOW` | `0x7fff0000` | allowed |

The numeric order *is* the precedence. Filters stack (each `seccomp()` call adds one, and a forked
child shares its parent's chain). The kernel runs **every** filter in the chain and keeps the
**lowest** action value (`seccomp_run_filters`, `kernel/seccomp.c:406-432`). So a later filter can
only make things stricter. The kernel docs add a warning about `TRACE`: a tracer can change the
syscall after the filter ran, so allowing `ptrace` inside a sandbox is an escape path
(`seccomp_filter.rst:151`).

Installing a filter requires either `CAP_SYS_ADMIN` or the **`no_new_privs`** bit
(`seccomp_prepare_filter`, `seccomp.c:693`). The reason: without it, an unprivileged user could
install a filter that makes `setuid()` return success without doing anything, then exec a setuid
root program that "drops" privileges and keeps running as root. With `no_new_privs` set, `execve`
can never raise privileges, so the trick is useless.

At install time the kernel checks the program (`seccomp_check_filter`, `seccomp.c:280`: loads
must be 32-bit aligned and inside `seccomp_data`), converts it to eBPF internally
(`bpf_prog_create_from_user`, `net/core/filter.c`), and JIT-compiles it if the kernel has a BPF JIT.
**This kernel has none, so every filter here runs in the eBPF interpreter.**

```mermaid
flowchart TD
    s["syscall entry, SYSCALL_WORK_SECCOMP set"] --> pop["populate_seccomp_data<br/>nr, arch, ip, args"]
    pop --> cache{"newest filter's allow bitmap<br/>bit for nr set?"}
    cache -- "yes: every filter always allows nr" --> allow["ALLOW, no BPF runs"]
    cache -- "no" --> loop["run filter N, N-1, ... 1<br/>bpf_prog_run each"]
    loop --> min["keep lowest action value"]
    min --> sw{"action"}
    sw -- "ERRNO" --> e["set return -data, skip"]
    sw -- "TRAP" --> t["force SIGSYS, si_syscall = nr"]
    sw -- "USER_NOTIF" --> u["queue notification, sleep"]
    sw -- "KILL" --> k["mode = DEAD, SIGSYS, core dump"]
    sw -- "ALLOW or LOG" --> allow
```

### Experiment: a filter written by hand

`raw.c` builds the program from the `BPF_STMT`/`BPF_JUMP` macros: check the architecture, return
`ERRNO|EACCES` for `openat`, allow five syscalls, and apply a default action to everything else.

```c
BPF_STMT(BPF_LD | BPF_W | BPF_ABS, offsetof(struct seccomp_data, arch)),
BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, AUDIT_ARCH_X86_64, 1, 0),
BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_KILL_PROCESS),
BPF_STMT(BPF_LD | BPF_W | BPF_ABS, offsetof(struct seccomp_data, nr)),
BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, __NR_openat, 0, 1),
BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_ERRNO | EACCES),
ALLOW(__NR_write), ALLOW(__NR_exit_group), ALLOW(__NR_rt_sigreturn), ALLOW(__NR_getpid), ALLOW(__NR_wait4),
BPF_STMT(BPF_RET | BPF_K, deflt),       /* KILL_PROCESS, or TRAP|42 */
...
prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);
syscall(SYS_seccomp, SECCOMP_SET_MODE_FILTER, 0, &prog);
```

My 30-line Python disassembler (`dis.py`, decodes 8-byte `sock_filter` records) prints it:

```
L0   ld  [arch]
L1   jeq #0xc000003e, L3, L2
L2   ret KILL_PROCESS
L3   ld  [nr]
L4   jeq #0x101, L5, L6          ; 0x101 = 257 = openat
L5   ret ERRNO|13
L6   jeq #0x1, L7, L8            ; write
L7   ret ALLOW
...
L14  jeq #0x3d, L15, L16         ; wait4
L15  ret ALLOW
L16  ret KILL_PROCESS
```

Output, three modes (the program first tries to install the filter *without* `no_new_privs`):

```
seccomp without NNP: Permission denied           <- EACCES from seccomp.c:693
open -> -1 errno=13 (Permission denied)          <- the ERRNO action; the file was never opened
getpid -> 1608539, now calling getppid (nr 110)...
== KILL_PROCESS:   bash: Bad system call  (exit 159 = 128 + SIGSYS 31)
== TRAP|42 with a SIGSYS handler:
SIGSYS: si_code=1 (SYS_SECCOMP=1) si_syscall=110 si_arch=0xc000003e si_errno(data)=42
== KILL in a forked child: parent: child signaled=1 sig=31 (Bad system call) core=0
```

`TRAP` delivers the syscall number, the architecture and the filter's 16 data bits in `siginfo`.
That is how Chromium's sandbox emulates or redirects syscalls from inside the process (section 6).
The `core=0` is because the VM's core size limit is 0, not because of seccomp.

libseccomp produces the same thing from a higher-level API. `seccomp_export_pfc` prints its
"pseudo filter code" and `seccomp_export_bpf` the raw program. For 5 ERRNO rules plus one
argument rule (`getppid` with `a0 == 12345`), the binary-tree mode prints:

```
if ($arch == 3221225534)
  if ($syscall > 4)
    if ($syscall == 110)
      if ($a0.hi32 == 0)
        if ($a0.lo32 == 12345)
          action ERRNO(1);
    if ($syscall == 18) action ERRNO(1);
    ...
  else # ($syscall <= 4)
    if ($syscall == 4) action ERRNO(1);
    ...
  action ALLOW;
action KILL;
```

Two things show up here. First, the 64-bit argument is compared as two 32-bit halves, because
classic BPF only has 32-bit loads. Second, libseccomp also adds a check against the x32 ABI (bit 30
of `nr`, `jge #0x40000000`), an old escape route: on x86-64 the same `syscall` instruction can call
the x32 table, with different numbers, and a filter that checks only `arch` would miss it.

## 2. What a filter costs, and the constant-action cache

Every syscall of a filtered thread pays for running the filter. Since Linux 5.11 there is a
shortcut (`seccomp_cache_prepare`, `seccomp.c:891`). When a filter is attached, the kernel
**emulates** it once for every syscall number (`seccomp_is_const_allow`, `seccomp.c:772`). The
emulator understands only loads of `nr` and `arch`, `and`, the four compare-jumps, and `ret`. If
the program reaches `ret ALLOW` without ever reading an argument or the instruction pointer, that
syscall number's bit is set in a per-filter bitmap. The new filter's bitmap starts as a copy of
the previous filter's (`seccomp_cache_prepare_bitmap`, `seccomp.c:849`), so a bit is set only if **every** filter in the chain
always allows that syscall. At syscall time, one `test_bit` (`seccomp.c:418`) skips all BPF.

### Experiment: getppid under 1, 50 and 300 rules

`bench.c` installs N rules that return `ERRNO` for N syscalls the benchmark never makes, then times
400,000 `getppid()` calls, best of 7 rounds. "Cacheable" means `getppid` falls through to a
constant `ALLOW`. "Arg check" adds one rule that reads `args[0]` for `getppid`, which defeats the
cache. Three ways to build the filter:

- **lin**: my hand-written linear chain, `jeq nr, 0, 1` + `ret ERRNO` per rule, getppid tested last;
- **lib1**: libseccomp 2.5.4 default (one compare per rule, in priority order);
- **lib2**: libseccomp with `SCMP_FLTATR_CTL_OPTIMIZE=2` (binary tree over syscall numbers).

Minimum of three interleaved runs, ns per `getppid` (no filter: **83.2 ns**):

| Rules | lin, cacheable | lib1, cacheable | lib2, cacheable | lin, arg check | lib1, arg check | lib2, arg check |
|---|---|---|---|---|---|---|
| 1 | 91.2 | 91.6 | 91.7 | 122.4 | 125.1 | 124.9 |
| 50 | 92.1 | 92.0 | 92.0 | 240.2 | 165.1 | 131.8 |
| 300 | 92.2 | 92.3 | 91.8 | **789.5** | 307.0 | **136.0** |

Instructions executed for `getppid`, counted by my cBPF emulator (`emu.py`) on the exported
programs:

| Filter | Program length | Executed for getppid |
|---|---|---|
| lib1, 50 rules | 63 | 60 |
| lib1, 300 rules | 315 | 310 |
| lib2, 50 rules | 76 | 15 |
| lib2, 300 rules | 393 | 18 |
| lin, 300 rules | 609 | 307 |

```mermaid
xychart-beta
    title "getppid ns at 300 rules"
    x-axis ["no filter", "cache hit", "lib tree", "lin2", "lib default", "lin naive"]
    y-axis "ns per call" 0 --> 850
    bar [83, 92, 136, 289, 307, 790]
```

(Best runs. "cache hit" is any of the three filters with getppid constant-allowed. The other bars
check `args[0]` for getppid. `lin2` is explained in the last bullet below.)

What this shows:

- **The cache makes rule count irrelevant for cacheable syscalls.** With 300 rules, an allowed
  `getppid` costs about 9 ns more than no filter, the same as with 1 rule. The 9 ns is entering
  the seccomp path and filling `seccomp_data`.
- **Once the cache misses, cost is linear in executed instructions.** libseccomp's default runs
  ~0.75 ns per instruction here (307 − 83 = 224 ns for 310 instructions), in the interpreter.
- **A binary tree flattens it.** 18 executed instructions instead of 310: 136 ns at 300 rules.
- **My linear filter is 2.5x slower than libseccomp's at the same executed-instruction count.**
  That surprised me. I added a variant (`lin2`) where every compare jumps *forward* to one shared
  `ret ERRNO`, like libseccomp's layout: 311 instructions, 308 executed, and **289-328 ns** against
  **790-855 ns** for `lin` at 300 rules (3 runs each). The cBPF-to-eBPF converter in
  `net/core/filter.c:761-797` turns both shapes into one eBPF jump each, so the executed eBPF
  count should be the same. I did not find the cause. My guess (unverified) is the doubled
  program size (609 cBPF instructions, each `ret` becoming two eBPF instructions) and how the
  interpreter's indirect jumps behave on it, with retpolines enabled. With a JIT the gap may vanish.

### Experiment: systemd's 31 filters, one cached syscall and one not

systemd turns each sandbox option into its own seccomp filter. A service with 18 hardening options
(list in section 8) runs with `Seccomp_filters: 31` in `/proc/<pid>/status`. I ran the same
benchmark inside it with `systemd-run`, calling `getppid` (allowed by every filter, cacheable) and
`personality` (nr 135; `LockPersonality=yes` filters it *by argument*, so it is not cacheable):

| Syscall | No filters | 31 systemd filters (3 runs) |
|---|---|---|
| `getppid` | 95.6-97.7 ns | 92.4-110.3 ns |
| `personality(0xffffffff)` | 89.9-105.1 ns | **1,015-1,198 ns** |

One argument-checking rule anywhere in the chain clears that syscall's bit, and then **all 31
filters** run in the interpreter: about 30 ns each. Everything that stays constant per syscall
number costs nothing.

## 3. USER_NOTIF: a supervisor decides instead of the filter

A BPF program cannot follow a pointer, so it cannot decide based on a path. **`SECCOMP_RET_USER_NOTIF`**
(Linux 5.0) moves the decision out of the kernel. Installing the filter with
`SECCOMP_FILTER_FLAG_NEW_LISTENER` returns a file descriptor. The sandboxed process passes it to a
supervisor (over a Unix socket with `SCM_RIGHTS`). When the filter returns `USER_NOTIF`, the
thread queues a notification and sleeps (`seccomp_do_user_notification`, `seccomp.c:1168`). The
supervisor reads it with `ioctl(SECCOMP_IOCTL_NOTIF_RECV)`, reads the arguments out of the
child's memory, and answers with `SECCOMP_IOCTL_NOTIF_SEND`. The answer is either an error/return
value, or **`SECCOMP_USER_NOTIF_FLAG_CONTINUE`**: "run the syscall as if allowed".

`CONTINUE` has a real trap, which the header documents (`seccomp.h:87-110`). Between the
supervisor reading the path and the kernel running the syscall, another thread of the child can
rewrite the path in memory. That is a TOCTOU race (time-of-check to time-of-use). So `CONTINUE` is
safe only when the decision does not depend on pointed-to memory. A safe supervisor does the work
itself (e.g. `mkdir` on the child's behalf, or `SECCOMP_IOCTL_NOTIF_ADDFD` to inject an opened fd)
and returns the result. LXD and gVisor-like tools use this to emulate `mknod` or `mount` for
containers.

```mermaid
sequenceDiagram
    participant C as child (filtered)
    participant K as kernel seccomp
    participant S as supervisor
    C->>K: mkdir("/tmp/evil")
    K->>K: filter returns USER_NOTIF
    K-->>S: listener fd becomes readable
    K->>K: child sleeps on completion
    S->>K: ioctl NOTIF_RECV (id, pid, nr, args)
    S->>C: process_vm_readv(args[0]) reads the path
    S->>K: ioctl NOTIF_ID_VALID (child still waiting?)
    S->>K: ioctl NOTIF_SEND error = -EPERM
    K->>C: mkdir returns EPERM
```

### Experiment: intercepting mkdir

`notif.c`: the child installs `if nr == mkdir: USER_NOTIF else ALLOW`, sends the listener fd to
the parent, and calls `mkdir`. The supervisor allows paths under `/tmp/sandboxes-exp/ok` with
`CONTINUE` and denies everything else with `EPERM`:

```
supervisor: pid 1611622 nr 83 path /tmp/sandboxes-exp/ok/new -> CONTINUE
supervisor: pid 1611622 nr 83 path /tmp/sandboxes-exp/evil -> EPERM
child: mkdir ok/new -> 0 (created)
child: mkdir evil   -> -1 (Operation not permitted)
```

Latency, 20,000 `mkdir` calls per row, five runs:

| Case | Best | Median |
|---|---|---|
| no filter, `mkdir` on an existing dir (EEXIST) | 311 ns | 330 ns |
| USER_NOTIF, supervisor denies | 2,562 ns | 2,803 ns |
| USER_NOTIF, supervisor says CONTINUE (EEXIST) | 2,925 ns | 3,098 ns |

So a round trip through a user-space supervisor costs about **2.3-2.5 µs** on this 1-vCPU VM. At
least two context switches (child to supervisor, and back) and four syscalls on the supervisor
side (`poll`, `RECV`, `ID_VALID`, `SEND`, plus `process_vm_readv`). That is fine for `mkdir` or
`mount`, and far too slow for `read`.

A small bug I hit: my first supervisor waited for `POLLHUP` on the listener to know the child was
done. The child exited, but `POLLHUP` never came, because a **zombie** still holds its filter until
the parent calls `waitpid`, and the parent was the one waiting. The fixed version has the child send
one byte over the socket when it is done.

## 4. OpenBSD pledge and unveil: the simple API

OpenBSD chose the opposite design. A program calls

```c
unveil("/var/www", "r");      /* this subtree, read-only */
unveil(NULL, NULL);           /* lock the unveil list */
pledge("stdio rpath inet", NULL);
```

and from then on it can do only what those **promises** cover. There are **35 promise names** in
`kern_pledge.c:376` (`stdio`, `rpath`, `wpath`, `cpath`, `inet`, `unix`, `dns`, `proc`, `exec`,
`tty`, ...). The kernel keeps one 64-bit mask per process. The syscall check
(`pledge_syscall`, `kern_pledge.c:537`) is a table lookup:

```c
if (pledge_syscalls[code] == PLEDGE_ALWAYS) return 0;
if (p->p_pledge & pledge_syscalls[code])    return 0;   /* e.g. [SYS_open] = PLEDGE_RPATH | PLEDGE_WPATH */
return EPERM;                                           /* then pledge_fail() */
```

`pledge_syscalls[]` has 191 entries. A violation calls `pledge_fail` (`kern_pledge.c:557`): it
prints `prog[pid]: pledge "rpath", syscall 5` to the terminal and sends an **uncatchable SIGABRT**
(core dump). The optional `"error"` promise turns that into `ENOSYS` instead. The rest of the file
(`pledge_namei`, `pledge_ioctl`, `pledge_sockopt`, `pledge_sysctl`) is hand-written knowledge about
what each promise really means: `stdio` may open `/dev/null`, `dns` may read `/etc/resolv.conf`,
`tty` allows a list of terminal ioctls. `unveil` (`unveil.2`) hides the whole file system except
the listed paths, and a later `pledge` without `"unveil"` locks the list.

| | OpenBSD pledge + unveil | Linux seccomp + Landlock |
|---|---|---|
| Vocabulary | 35 named promises | ~460 syscall numbers × raw arguments, ~17 FS rights |
| Who knows syscall semantics | the kernel (kern_pledge.c, 1,738 lines) | the policy author (or libseccomp, Chromium's syscall_sets.cc) |
| Libc changes | libc and kernel ship together, so a new libc syscall cannot break a promise | glibc may switch `open` to `openat`, or start using `clone3`, and break old filters |
| Paths | unveil, by name | Landlock, by inode hierarchy |
| On violation | SIGABRT and a message | whatever the filter returns |
| Generality | fixed promises | any policy, including argument values |

The Linux design is more general and unprivileged-composable. The OpenBSD design is short enough
that most base-system daemons actually use it. This is the trade-off in one line.

## 5. Landlock: unprivileged file-system and network rules

**Landlock** (Linux 5.13, by Mickaël Salaün) is an LSM that any process can use on itself. It
works with three syscalls (`security/landlock/syscalls.c`):

1. `landlock_create_ruleset(attr, size, 0)` (`:230`) creates a ruleset fd. `attr` lists the access
   rights the ruleset **handles**. Handled rights are denied unless a rule grants them. Rights not
   handled stay unrestricted. This is how old programs keep working on newer kernels.
2. `landlock_add_rule(fd, LANDLOCK_RULE_PATH_BENEATH, {allowed_access, parent_fd}, 0)` (`:661`)
   grants rights on a directory *and everything beneath it*. `LANDLOCK_RULE_NET_PORT` (ABI 4+)
   grants `BIND_TCP`/`CONNECT_TCP` on a port.
3. `landlock_restrict_self(fd, 0)` (`:732`) turns the ruleset into a new **layer** on the calling
   thread's credentials. It needs `no_new_privs` or `CAP_SYS_ADMIN`, the same rule as seccomp
   (`:756`). ABI 11 adds `LANDLOCK_RESTRICT_SELF_NO_NEW_PRIVS` to set the bit in the same call.

Rules are stored in a red-black tree keyed by inode (`struct landlock_rule`, `ruleset.h:97`). Each
rule carries a stack of per-layer access masks. A domain can have at most **16 layers**
(`LANDLOCK_MAX_NUM_LAYERS`, `limits.h:21`), and an access is allowed only if **every** layer
allows it (`landlock.rst:429`). That is what makes it safe to nest: a sandboxed program can add its
own stricter layer, but cannot undo its parent's.

On each check, for example `hook_file_open` (`fs.c:1856`), Landlock walks from the file up to the
root through `walker_path` (`is_access_to_paths_allowed`, `fs.c:795`). At each directory that has
a rule, it clears the bits that rule grants, and stops early once every layer is satisfied. The
policy is attached to inodes, not path strings, so renaming or bind-mounting cannot trick it the way
it can trick a path-name check. `LANDLOCK_ACCESS_FS_REFER` (ABI 2) controls moving and linking
files *between* directories with different rules, so a file cannot be moved out of a restricted
hierarchy into a less restricted one.

The ABI grows with every few kernels (`landlock.rst:713-1041`): 1 = basic FS rights, 2 = `REFER`,
3 = `TRUNCATE`, 4 = TCP bind/connect, 5 = device `IOCTL_DEV`, 6 = scoping of abstract Unix sockets
and signals, 7 = audit logging, 8 = thread sync, 9 = pathname Unix sockets, 10 = UDP and quiet
rules, 11 = the `NO_NEW_PRIVS` flag, 12 = capabilities and namespaces
(`syscalls.c:194`: `landlock_abi_version = 12`). A program asks for the version and handles only
what exists.

```mermaid
flowchart TD
    cr["landlock_create_ruleset<br/>handled: all FS rights"] --> ar1["add_rule PATH_BENEATH<br/>/usr: EXECUTE, READ_FILE, READ_DIR"]
    ar1 --> ar2["add_rule PATH_BENEATH<br/>/tmp/x: every right"]
    ar2 --> nnp["prctl NO_NEW_PRIVS"]
    nnp --> rs["landlock_restrict_self<br/>new layer on the credentials"]
    rs --> dom["domain: up to 16 layers<br/>inherited by fork and execve"]
    dom --> chk["open file: walk up to root<br/>each layer must find a granting rule"]
```

### Experiment: read /usr, write /tmp/x, nothing else

`ll.c` asks the kernel for the ABI, handles all rights that ABI knows, grants read+execute on
`/usr` and everything on `/tmp/x`, restricts itself as uid 1000, and then execs `sh`:

```
Landlock ABI version: 2
net port rule on ABI 2 -> -1 (Invalid argument): no TCP rules on this kernel
before restrict_self:
  open(/etc/hostname         , O_RDONLY) -> ok
after restrict_self:
  open(/usr/include/stdio.h  , O_RDONLY) -> ok
  open(/usr/evil             , O_WRONLY|O_CREAT) -> Permission denied
  open(/etc/hostname         , O_RDONLY) -> Permission denied
  open(/tmp/x/out.txt        , O_WRONLY|O_CREAT) -> ok
  open(/tmp/x/out.txt        , O_RDONLY) -> ok
  open(/tmp/y.txt            , O_WRONLY|O_CREAT) -> Permission denied
  open(/home/user            , O_RDONLY) -> Permission denied
  rename /tmp/x/out.txt -> /tmp/x/o2: ok
  mkdir /tmp/x/d: ok
  child sh:
    cat: /etc/hostname: Permission denied
    bin
    games
    d
    o2
```

The exec'd shell runs fine (`/bin` is a symlink into `/usr`, and the loader and libc are under
`/usr`) and inherits the domain. **Network rules could not be tested**: this 6.1 kernel is ABI 2,
and adding a `NET_PORT` rule fails with `EINVAL`. TCP rules need ABI 4 (Linux 6.7).

### Experiment: what a Landlock check costs

`open()+close()` of a file 3 or 6 directories deep, best of 5 rounds of 50,000, then best of five
interleaved process runs:

| Layers | `/usr/include/stdio.h` (depth 3) | `/usr/include/x86_64-linux-gnu/sys/types.h` (depth 6) |
|---|---|---|
| 0 | 727 ns | 767 ns |
| 1 | 800 ns (+10%) | 873 ns (+14%) |
| 16 | 858 ns (+18%) | 924 ns (+20%) |

The cost grows a little with path depth (the walk up to `/`) and with the number of layers. Even
the maximum of 16 layers adds about 130-160 ns per open here.

## 6. Capabilities, no_new_privs and user namespaces

**Capabilities** split root into ~41 powers (`CAP_SYS_ADMIN`, `CAP_NET_ADMIN`, `CAP_SYS_PTRACE`,
...). Each process has *effective*, *permitted*, *inheritable*, *ambient* and *bounding* sets. The
**bounding set** caps what any later `execve` can ever give back, so a sandbox drops it bit by bit
with `prctl(PR_CAPBSET_DROP)` (bubblewrap does this for all 41, see below).

**`no_new_privs`** (`prctl(PR_SET_NO_NEW_PRIVS, 1)`, Linux 3.5) is one bit that can never be
cleared and is inherited. With it, `execve` ignores setuid/setgid bits and file capabilities. It
was added *for* seccomp: it is what makes unprivileged filters safe.

**User namespaces** (`CLONE_NEWUSER`) are the odd one out: they *grant* power. Inside a new user
namespace a normal user becomes uid 0 with a full capability set, but those capabilities count only
for objects owned by that namespace ([15-containers.md](15-containers.md), section 1, covers the
mechanism and `uid_map`). That is enough to create the other namespaces (mount, PID, network) and
do `mount`, `pivot_root` and `chroot` *inside* them, which is exactly what a sandbox needs to build
an empty, private view of the system without being setuid root. The cost is attack surface: code
that used to be root-only (netfilter, mount of some file systems) becomes reachable by any user,
and many kernel privilege escalations since 2013 needed it. That is why some distributions restrict
unprivileged user namespaces (Ubuntu via AppArmor, older Debian via a sysctl), and why sandboxes
like bubblewrap and systemd (`RestrictNamespaces=`) forbid the sandboxed program from creating more
of them. On this VM, `user.max_user_namespaces` is 7910 and there is no Debian
`unprivileged_userns_clone` sysctl, so they are open to everyone.

### Experiment: bubblewrap, step by step

**bubblewrap** (`bwrap`) is the sandbox tool that Flatpak uses for every app. It is a ~3,600-line
C program that builds a sandbox from namespaces, then execs the target. A shell inside a sandbox
with a read-only `/usr` and fresh namespaces:

```
bwrap --unshare-all --die-with-parent --ro-bind /usr /usr --symlink usr/bin /bin \
  --symlink usr/lib /lib --symlink usr/lib64 /lib64 --symlink usr/sbin /sbin \
  --proc /proc --dev /dev --tmpfs /tmp --hostname sbx /bin/bash /inside.sh
```

What the shell sees:

```
id: uid=1000 gid=1000 groups=1000,65534
hostname: sbx
ls /: bin dev inside.sh lib lib64 proc sbin tmp usr
ps:   PID USER  COMMAND
        1 1000  bwrap --unshare-all ...        <- bwrap stays as PID 1, the reaper
        2 1000  /bin/bash /inside.sh
net devs: lo
  CapEff: 0000000000000000   CapBnd: 0000000000000000   NoNewPrivs: 1   Seccomp: 0
uid_map:       1000          0          1
  touch: cannot touch '/usr/x': Read-only file system
  /tmp is writable (tmpfs)
  ls: cannot access '/home': No such file or directory
```

Namespace ids from `readlink /proc/self/ns/*`: host `user:[4026531837] pid:[4026531836]
net:[4026531840] mnt:[4026531841]`; inside `user:[4026532208] pid:[4026532207] net:[4026532272]
mnt:[4026532204]`. All four are new. Bubblewrap adds no seccomp filter by default. Flatpak passes
one in with `--seccomp FD`.

`strace -f` of the same command shows the order of operations (208 traced lines, 22 `mount`
calls). Source lines are from `bubblewrap.c` at `1fb0aa2`; the binary is 0.8.0.

```mermaid
sequenceDiagram
    participant P as bwrap parent
    participant C as bwrap child (PID 1 inside)
    participant T as target program
    P->>P: prctl NO_NEW_PRIVS (2928)
    P->>C: clone NEWNS NEWUSER NEWPID NEWNET NEWIPC NEWUTS NEWCGROUP (3115)
    P->>P: capset to zero, PDEATHSIG
    C->>C: PR_CAPBSET_DROP x 41
    C->>C: netlink: bring lo up
    C->>C: write uid_map, setgroups, gid_map (3267)
    C->>C: mount / MS_SLAVE, tmpfs on /tmp, pivot_root to it (3322)
    C->>C: bind /oldroot/usr to /newroot/usr, remount read-only
    C->>C: proc, tmpfs /dev, 6 device binds, devpts, tmpfs /tmp
    C->>C: sethostname sbx
    C->>C: umount oldroot, pivot_root . . (3366)
    C->>C: unshare NEWUSER again, map 1000 to 0 (3408)
    C->>C: capset to zero (drop_privs 3429)
    C->>T: clone, PDEATHSIG, execve /bin/true (3555)
    T-->>C: exit 0
    C-->>P: exit status over eventfd
```

Two details are worth seeing in the trace. First, the **double pivot**: `pivot_root` into a tmpfs,
build the new root under `/newroot` while the old root is still at `/oldroot`, then `pivot_root(".",
".")` and detach the old root so no path leads back to the host. Second, the **second user
namespace**: the first one maps the user to uid 0 so that `devpts` can be mounted (the source
comment at `:3259` calls it "a bit hacky"), and then a nested one maps back to uid 1000. Because
the sandbox is now in a child user namespace with no capabilities, it cannot undo the mounts of the
parent one.

Start-up cost, 20 runs each, three rounds (wall time, including fork+exec from the shell loop):

| Command | Per run |
|---|---|
| `/bin/true` | 0.97-1.16 ms |
| `bwrap --ro-bind / / /bin/true` (user + mount ns, one bind) | 2.72-2.84 ms |
| the full command above | 4.40-4.50 ms |

About 3.4 ms of namespace and mount setup for a full sandbox, on this slow shared VM. gVisor's
`runsc` start in [15-containers.md](15-containers.md) took 49-108 ms for comparison.

## 7. Chromium: the browser keeps the power, renderers keep nothing

A web page is untrusted code that runs JavaScript, parses images and fonts, and decodes video.
Chromium puts that work in **renderer** processes ([21-browser-rendering.md](21-browser-rendering.md)
covers the process model) and sandboxes them hard. The design is a **broker/target split**: the
**browser** process is unsandboxed and owns every file, socket and window. **Targets** (renderers,
GPU, utility processes) get almost no syscalls. They reach anything outside through IPC to a more
privileged process. For normal work that IPC is **Mojo**: message pipes over Unix sockets with typed
interfaces generated from `.mojom` files, where file descriptors and shared memory travel as
handles. (From my reading of Chromium's docs, not of Mojo's source.) A renderer that wants a file
asks the browser over a Mojo interface and gets back an fd, or a refusal. Only one legacy request,
`localtime`, still uses the older low-level "sandbox IPC" socket on fd 4 (`docs/linux/sandbox_ipc.md`).

On Linux there are two layers:

1. **Layer 1, the namespace sandbox** (`sandbox/linux/services/namespace_sandbox.cc:142`:
   `CLONE_NEWUSER | CLONE_NEWPID | CLONE_NEWNET`). A **zygote** process is started early, enters a
   new user namespace and network namespace, and forks renderers, each into its own PID namespace.
   Instead of a mount namespace, it **chroots into an empty directory**: `ChrootToSafeEmptyDir`
   (`credentials.cc:74`) clones a short-lived helper process, chroots into that helper's
   `/proc/<pid>/fdinfo`, and lets the helper die. The directory then no longer exists, so the
   process's root is a dead, empty directory nobody can create files in. (On systems without user
   namespaces, a setuid helper `chrome-sandbox` does the same.)
2. **Layer 2, seccomp-bpf** with a per-process-type policy written in a C++ DSL (`bpf_dsl`). The
   policy for each process type is chosen in `sandbox_seccomp_bpf_linux.cc:191`.
   `sandbox_bpf.cc:245` sets `no_new_privs`, then `:275` calls `seccomp(SET_MODE_FILTER)` with
   `SECCOMP_FILTER_FLAG_TSYNC` so all threads get the filter at once.

The policy compiler (`policy_compiler.cc:130`) produces `CheckArch(MaybeAddEscapeHatch(DispatchSyscall()))`:
check `arch`, reject x32 numbers (`CheckSyscallNumber`), then a **binary search over ranges** of syscall numbers
with identical results (`AssembleJumpTable`, `:248`), the same idea as libseccomp's tree. The
"escape hatch" is notable: if the policy uses `Trap()` handlers, the filter allows any syscall made
from one specific instruction address inside Chromium's own `Syscall::Call`, so that a SIGSYS
handler can make the real syscall itself. Processes that need files but must not open them (the
GPU process, some utilities) use `Trap(BrokerClient::SIGSYS_Handler)` (`sandbox_linux.cc:574`): an
`open` traps, the handler forwards it over a socket to a small **broker** process
(`syscall_broker/broker_process.h`), which checks an allow-list and passes back an fd.

```mermaid
flowchart TD
    browser["browser process<br/>unsandboxed, owns files, sockets, windows"]
    zyg["zygote<br/>new user ns + net ns, NoNewPrivs"]
    r1["renderer<br/>own pid ns, chroot to dead dir<br/>seccomp renderer policy"]
    gpu["GPU process<br/>seccomp GPU policy"]
    brk["broker process<br/>allow-listed open and stat"]
    net["network service<br/>sandbox type none"]
    browser -- "fork via zygote" --> zyg
    zyg -- "fork, CLONE_NEWPID" --> r1
    r1 -- "Mojo IPC: files, fonts, network, clipboard" --> browser
    r1 -- "Mojo: fetch" --> net
    browser --> gpu
    gpu -- "open traps to SIGSYS, forwarded" --> brk
```

### Experiment: count what the renderer policy allows

`bpf_renderer_policy_linux.cc` (143 lines) adds a few syscalls and falls through to the baseline
policy (`baseline_policy.cc`, 433 lines, built on 59 predicates in `syscall_sets.cc`, 1,242 lines).
To count the result for x86-64, I compiled the real `EvaluateSyscall` functions and
`syscall_sets.cc` with a stub `bpf_dsl` that only labels each result (allow, conditional on
arguments, errno, or crash with SIGSYS), and ran it for syscall numbers 0-462:

| Result | Baseline | Renderer |
|---|---|---|
| `Allow()` | 64 | **74** |
| conditional on arguments (`Restrict*`, `If(...)`) | 34 | **36** |
| `Error(errno)` (fail quietly) | 85 | 85 |
| `CrashSIGSYS()` | 280 | 268 |

The crash count includes numbers that do not exist on x86-64 (335-423 are a gap), so about 200 real
syscalls crash the renderer. The renderer adds `pwrite64, mremap, fsync, fdatasync, getrlimit,
setrlimit, sysinfo, times, sched_get_priority_max/min` and conditional `ioctl` and `clock_getres`.
The always-allowed set is the boring core: `read write close fstat poll lseek munmap brk
rt_sigaction ... epoll_* eventfd2 dup3 pipe getpid gettid ...` and `rseq`, plus one number
libseccomp 2.5.4 could not name (probably 462, `mseal`; inferred). The conditional set is where the
security work is: `clone` only with thread flags (`RestrictCloneToThreadsAndEPERMFork`), `mmap`
and `mprotect` without dangerous flag combinations, `futex` without the PI/requeue operations that
had kernel bugs, `kill` and `sched_*` only on itself, `socketpair` only `AF_UNIX`, `madvise` only
five advice values. The errno set is every path-based file-system call (`open`, `openat`, `stat`,
`mkdir`, `execve`, `chdir`, ...) plus `socket`, `connect`, `bind`, `fork`, SysV IPC and `seccomp`
itself. They fail with `EPERM` (or `ENOSYS` for `clone3`, so glibc falls back to `clone`) instead of
crashing, because libraries probe them. The renderer has **no path-based file access at all**.
Everything comes as fds over Mojo.

### Experiment: a live renderer

I started headless Chrome (`google-chrome --headless=new --disable-gpu ... about:blank`, private
`--user-data-dir`) and read `/proc/<pid>/status` and `/proc/<pid>/ns/*` of my own processes:

| Process | NoNewPrivs | Seccomp | Seccomp_filters | CapEff | user ns | pid ns | net ns |
|---|---|---|---|---|---|---|---|
| browser | 0 | 0 | 0 | 0 | host `…837` | host `…836` | host `…840` |
| zygote (sandboxed) | 1 | 0 | 0 | `0x200000` (`CAP_SYS_ADMIN`, in its own userns) | `4026532199` | `4026532205` | `4026532206` |
| renderer | 1 | **2** | **1** | 0 | `4026532199` | **`4026532309`** | `4026532206` |
| GPU process | 1 | 0 | 0 | 0 | host | host | host |
| network service | 1 | 0 | 0 | 0 | host | host | host |

The renderer has `Seccomp: 2` (filter mode) with one filter, no capabilities, `no_new_privs`, the
zygote's user and network namespaces (the network namespace has nothing in it, so no sockets reach
anything) and **its own PID namespace**. Its mount namespace is the host's, but
`ls -l /proc/<renderer>/root` points to `/proc/1617344/fdinfo`, a process that no longer exists:
the chroot-to-dead-dir trick, seen live. The GPU process had no seccomp in this run. I infer that
is because of `--disable-gpu` and SwiftShader software rendering in headless mode. I did not
check that in the source. The network service runs with `--service-sandbox-type=none`, as in [note 21](21-browser-rendering.md).

I tried to dump the renderer's actual BPF program with `ptrace(PTRACE_SECCOMP_GET_FILTER)` as root.
It **failed with `EINVAL`**: that call needs `CONFIG_CHECKPOINT_RESTORE`, which this kernel lacks.
So the counts above come from the source, not from the running filter, and Chrome 156 may differ
from source commit `9d09d3e6` in details. I killed only the browser PID I started and checked that
none of its children remained.

## 8. systemd: sandboxing by configuration

systemd exposes all of the above as unit-file options ([58-boot.md](58-boot.md) covers units).
For example, `ProtectSystem=strict` (read-only bind mounts in a mount namespace), `PrivateTmp=`,
`PrivateDevices=`, `PrivateNetwork=` (a network namespace with only `lo`), `PrivateUsers=`,
`CapabilityBoundingSet=`, `NoNewPrivileges=`, `RestrictNamespaces=` (seccomp on `clone`/`unshare`
flags), `SystemCallFilter=@system-service` (a named syscall group, compiled with libseccomp),
`MemoryDenyWriteExecute=` (seccomp on `mmap`/`mprotect` flags) and `RestrictAddressFamilies=`.
`systemd-analyze security` scores a unit from 0 (locked down) to 10 (fully exposed) by weighting
about 80 such checks.

### Experiment: exposure score, option by option

Read-only, on this VM: most units score 9.2-9.6 "UNSAFE". `redis-server.service` from Debian
scores **1.1 OK**, with 73 of the checks passing. I then wrote a dummy unit
(`ExecStart=/usr/bin/sleep 1000`) and added options cumulatively, scoring each step with
`systemd-analyze security --offline=yes ./demo.service`:

| Option added | Score |
|---|---|
| (none) | 9.6 UNSAFE |
| `User=nobody` | 9.5 |
| `NoNewPrivileges=yes` | 9.3 |
| `ProtectSystem=strict` | 9.2 |
| `ProtectHome=yes` | 9.0 |
| `PrivateTmp=yes` | 8.8 EXPOSED |
| `PrivateDevices=yes` | 8.2 |
| `PrivateNetwork=yes` | 7.7 |
| `CapabilityBoundingSet=` (empty) | 5.5 MEDIUM |
| `ProtectKernelTunables/Modules/Logs`, `ProtectControlGroups` | 4.8 OK |
| `RestrictNamespaces=yes` | 4.1 |
| `SystemCallFilter=@system-service`, `SystemCallArchitectures=native` | 2.6 |
| 13 more (`PrivateUsers`, `ProtectProc=invisible`, `ProtectClock`, `MemoryDenyWriteExecute`, `RestrictAddressFamilies=AF_UNIX`, `IPAddressDeny=any`, ...) | **0.9 SAFE** |

```mermaid
xychart-beta
    title "systemd exposure score"
    x-axis ["none", "User", "NNP", "PSys", "PHome", "PTmp", "PDev", "PNet", "CapBnd", "Kernel", "NoNS", "SysCall", "rest"]
    y-axis "exposure (10 = worst)" 0 --> 10
    bar [9.6, 9.5, 9.3, 9.2, 9.0, 8.8, 8.2, 7.7, 5.5, 4.8, 4.1, 2.6, 0.9]
```

The score is a heuristic with fixed weights, not a measurement. Its biggest single step is emptying
the capability bounding set (−2.2), because for a root service that removes most of root.

I then ran a process with a typical set under `sudo systemd-run --wait --pipe -p ...`
(`DynamicUser=yes`, `SystemCallFilter=@system-service`, `ProtectSystem=strict`, `PrivateNetwork=yes`,
`CapabilityBoundingSet=`, `RestrictNamespaces=yes`, `MemoryDenyWriteExecute=yes`, ...):

```
uid=64419(run-u1037) gid=64419(run-u1037) groups=64419(run-u1037)
CapEff: 0000000000000000   CapBnd: 0000000000000000   NoNewPrivs: 1
Seccomp: 2   Seccomp_filters: 11
touch: cannot touch '/usr/x': Read-only file system
net devices: lo
unshare: unshare failed: Operation not permitted       <- RestrictNamespaces
mnt:[4026532304]  net:[4026532199]  user:[4026531837]  <- new mnt and net, host user ns
```

Eight options produced 11 seccomp filters. With all 18 options in section 2's test, it was 31.
systemd installs one filter per feature instead of merging them. Thanks to the constant-action
cache this costs nothing for ordinary syscalls, but about 1 µs for a syscall that any of them
filters by argument (section 2).

## Things that make Linux sandboxing special

- **Everything is unprivileged and one-way.** seccomp, Landlock and dropping capabilities need no
  root, only `no_new_privs`, and nothing can be undone. Layers stack: the kernel takes the
  strictest seccomp action (lowest value), and every Landlock layer must agree.
- **Syscall filtering and object access control are different jobs.** seccomp sees numbers and raw
  registers before the syscall (and cannot read a path). Landlock sees resolved inodes inside it.
  USER_NOTIF bridges the gap at about 2.5 µs per call here, with a TOCTOU trap on `CONTINUE`.
- **A filter's cost depends on whether it can be cached, not on its length.** Up to 300 rules cost
  ~9 ns for a constant-allowed syscall. Once a syscall needs argument checks, every filter in the
  chain runs: 136 ns (tree) to 790 ns (naive linear) at 300 rules, and ~1 µs under systemd's 31
  filters, in this JIT-less kernel.
- **Policies are hard to write, so libraries hold the knowledge.** libseccomp, Chromium's
  `syscall_sets.cc` (59 predicates) and systemd's `@system-service` group play the role that
  `kern_pledge.c` plays on OpenBSD, where 35 promise words do the same work.
- **User namespaces are both the tool and the risk.** They let bubblewrap and Chromium build a
  private root with `pivot_root` or a chroot into a dead `/proc` directory without setuid, and they
  expose kernel code that used to be root-only, so every sandbox forbids creating more of them.
- **Chromium's renderer can open nothing.** No path-based syscall works (85 fail with `EPERM`,
  ~200 more crash). Every file, socket and font arrives as a handle over Mojo from the browser.

## Where to start reading

1. `Documentation/userspace-api/seccomp_filter.rst`: actions, precedence, the `no_new_privs` rule.
2. `include/uapi/linux/seccomp.h`: `seccomp_data`, the action values, the USER_NOTIF ioctls and the
   `CONTINUE` warning.
3. `kernel/seccomp.c`: `seccomp_run_filters` (406), `__seccomp_filter` (1268),
   `seccomp_is_const_allow` and `seccomp_cache_prepare_bitmap` (772-880),
   `seccomp_do_user_notification` (1168).
4. `Documentation/userspace-api/landlock.rst`: the API with a full example and the ABI history.
5. `security/landlock/syscalls.c` (the three syscalls), then `fs.c`: `is_access_to_paths_allowed`
   (795) and the hook table (2086).
6. OpenBSD `pledge.2`, then `kern_pledge.c`: `pledgereq[]` (376), `pledge_syscall` (537),
   `pledge_fail` (557).
7. `bubblewrap.c` from `main` near line 2900 to the `execvp` at 3555: a whole namespace sandbox in
   one function.
8. Chromium `sandbox/linux/bpf_dsl/policy_compiler.cc`, then
   `seccomp-bpf-helpers/baseline_policy.cc` and `sandbox/policy/linux/bpf_renderer_policy_linux.cc`.
9. Chromium `sandbox/linux/services/credentials.cc` (`ChrootToSafeEmptyDir`) and
   `namespace_sandbox.cc`.
10. `man systemd.exec`, section "Sandboxing", with `systemd-analyze security <unit>` next to it.

---

[← 72. Zero-knowledge proofs](72-zero-knowledge-proofs.md) · [Index](README.md) · [74. Text rendering →](74-text-rendering.md)

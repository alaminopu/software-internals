# Debuggers: ptrace, int3, debug registers and DWARF

Sources read: `torvalds/linux` at `6628e7d` (Linux 7.4-rc1, 2026-11-01). I added these files to the
existing sparse checkout: `kernel/ptrace.c`, `kernel/signal.c`, `arch/x86/kernel/ptrace.c`,
`arch/x86/kernel/step.c`, `arch/x86/kernel/hw_breakpoint.c`, `arch/x86/kernel/traps.c`,
`kernel/events/hw_breakpoint.c`, `arch/x86/include/uapi/asm/debugreg.h`. The debugger read is
**Delve**, `go-delve/delve` at `c2e6e81` (2026-11-03), a shallow sparse clone of
`pkg/proc/native/`, `pkg/proc/*.go`, `pkg/proc/amd64util/` and `pkg/dwarf/`. From **GDB** I fetched
single files from `binutils-gdb` HEAD (`3d186a65`, fetched 2026-11-04): `gdb/infrun.c`,
`gdb/breakpoint.c` and `gdb/dwarf2/loc.c`. From **rr**, `rr-debugger/rr` at `116719a` (2026-11-02),
I read `src/PerfCounters*.{cc,h}`, `src/ReplaySession.cc` and `README.md`. The spec is the
**DWARF Debugging Information Format, Version 5** (dwarfstd.org, 2017-02-13); section numbers below
refer to it. rr's design comes from O'Callahan et al., *Engineering Record And Replay For
Deployability* (USENIX ATC 2017; arXiv 1705.05937). I cite that paper from the rr README and
from memory; I did not reread it.
Experiments: the VM's kernel is **Linux 6.1.158**, so it is older than the 7.4-rc1 source I read.
The functions named below exist in both versions, but line numbers are from 7.4-rc1. Tools:
gcc 12.2, GNU binutils 2.40 (`readelf`, `objdump`, `nm`, `addr2line`), **GDB 13.1** (Debian, so
older than the GDB source I read), strace 6.1, perf 6.1 (software events only), and Python 3.11
with pyelftools 0.33 in a venv. I wrote a 137-line C ptrace debugger (`minidbg`) and three small
Python tools (a line-table decoder, a core-file unwinder, a location counter). For a bigger binary I built Lua 5.5.1 (`onelua.c` from the repo of
[22-lua.md](22-lua.md)). rr 5.6.0 (apt) **could not record**: the VM has no hardware performance
counters (section 8). The test machine is a VM: a 1-vCPU Firecracker VM (Intel Xeon, 2.6 GHz)
shared with other workloads, so wall times swing by 2-3x. For costs I report CPU time (user+sys of
debugger and debuggee together) as well as wall time.

## What it is

A debugger lets you stop a running program, look at its memory and registers in terms of your
source code, and then let it continue. Three separate pieces of machinery make this work:

1. **Control: the kernel.** On Linux, a debugger is an ordinary process. It uses the `ptrace`
   system call to become the *tracer* of another process, the *tracee*. The kernel then stops
   the tracee whenever it gets a signal, and lets the tracer read and write the tracee's memory and
   registers. ptrace has no idea what a breakpoint is.
2. **Stopping at the right place: the CPU.** A *software breakpoint* is one byte, `0xCC` (the
   `int3` instruction), written over the first byte of an instruction. When the CPU executes it,
   it raises an exception. The kernel turns that into `SIGTRAP`, and the tracer wakes up. The CPU
   also has a *trap flag* that stops after every instruction (single-stepping), and four *debug
   registers* that stop when a chosen address is read or written (hardware watchpoints).
3. **Meaning: debug info.** The CPU only knows addresses and registers. The compiler writes
   **DWARF** sections into the ELF file (see [53-linkers-loaders.md](53-linkers-loaders.md) for
   ELF itself). They map addresses to source lines, describe every type and variable, say where a
   variable lives at each instruction, and explain how to find the caller's frame. They also
   describe variables that live nowhere at all.

Analogy: ptrace is a remote control with "pause", "play", "one frame" and "read memory" buttons.
int3 is a bookmark glued into the tape. DWARF is the subtitle file that tells you what the
pictures mean.

```mermaid
flowchart TD
    user["you: break work, run, p x, bt"] --> dbg["debugger process<br/>(gdb, delve, lldb, minidbg)"]
    dbg -- "ptrace(PEEKDATA, POKEDATA, GETREGS,<br/>CONT, SINGLESTEP), waitpid" --> kern["Linux kernel<br/>kernel/ptrace.c, arch/x86/kernel/ptrace.c"]
    kern -- "stop, resume,<br/>read and write memory" --> tracee["tracee process<br/>(your program)"]
    tracee -- "int3 gives #BP, trap flag or<br/>debug registers give #DB" --> cpu["CPU exceptions<br/>traps.c: exc_int3, exc_debug"]
    cpu -- "SIGTRAP, tracee stops,<br/>tracer's waitpid returns" --> kern
    elf["ELF file on disk<br/>.symtab, .eh_frame,<br/>.debug_info, .debug_line, .debug_loclists"] --> dbg
    dinfo["separate debug info<br/>.dwo files, debuginfod server"] -.-> dbg
```

The rest of this note follows the debugger's work in order: get control (1), stop at a line
(2-3), watch data (4), translate addresses to source (5), read variables (6), walk the stack (7).
Section 8 covers record-and-replay.

## 1. ptrace: one process controls another

`ptrace(request, pid, addr, data)` is one system call that takes a few dozen different requests
(`SYSCALL_DEFINE4(ptrace, ...)`, `kernel/ptrace.c:1416`; generic ones in
`include/uapi/linux/ptrace.h`, x86 ones in the arch headers). The important ones:

| Request | What it does | Kernel code |
|---|---|---|
| `PTRACE_TRACEME` | the child asks its parent to trace it (before `execve`) | `ptrace_traceme` |
| `PTRACE_ATTACH` | attach to a running process and send it `SIGSTOP` | `ptrace_attach`, `ptrace.c:434` |
| `PTRACE_SEIZE` | attach without stopping it; enables `PTRACE_INTERRUPT` and `PTRACE_LISTEN` | same function, `seize = true`, sets `PT_SEIZED` |
| `PTRACE_PEEKDATA` / `POKEDATA` | read or write one 8-byte word of tracee memory | `generic_ptrace_peekdata`, `:1453` |
| `PTRACE_GETREGS` / `SETREGS` | copy all general registers (`struct user_regs_struct`) | `arch_ptrace`, `arch/x86/kernel/ptrace.c:730` |
| `PTRACE_PEEKUSER` / `POKEUSER` | read or write the "user area", which includes the debug registers | `ptrace_get_debugreg` / `ptrace_set_debugreg`, `:611`/`:669` |
| `PTRACE_CONT` / `SINGLESTEP` / `SYSCALL` | resume, optionally after one instruction or at the next syscall | `ptrace_resume`, `ptrace.c:849` |
| `PTRACE_SETOPTIONS` | e.g. `PTRACE_O_TRACECLONE` (follow new threads), `PTRACE_O_EXITKILL` | `ptrace_setoptions`, `:685` |

How it works inside:

- **Attaching is a permission check plus a link.** `ptrace_attach` refuses kernel threads and
  your own thread group. It calls `__ptrace_may_access` (`:305`), which checks credentials and the
  LSM hooks (Yama's `ptrace_scope` lives there; this VM has no Yama). It sets `task->ptrace` and
  makes the tracer the tracee's "ptrace parent" (`ptrace_link`). From then on the tracer gets the
  tracee's stop notifications through `waitpid`, as if it were the real parent.
- **Stops.** A traced task that receives *any* signal does not handle it. It calls
  `ptrace_stop` (`kernel/signal.c:2427`), goes to sleep in the `TASK_TRACED` state, and wakes the
  tracer's `waitpid`. The tracer decides: `PTRACE_CONT` with `data = 0` throws the signal away,
  and `data = sig` delivers it. That is how a debugger hides its own `SIGTRAP`s but still passes
  `SIGSEGV` to the program.
- **Most requests require a stopped tracee.** `ptrace_check_attach` (`:257`) calls
  `ptrace_freeze_traced` (`:202`), so the task cannot be woken (even by `SIGKILL`) while the
  tracer pokes at its registers.
- **Memory access ignores page protections.** `PEEKDATA`/`POKEDATA` go through
  `ptrace_access_vm(..., FOLL_FORCE)`. `FOLL_FORCE` is why a debugger can write `0xCC` into a
  read-only, executable code page. The kernel does a copy-on-write, so the file on disk and other
  processes that map it are unchanged. `/proc/<pid>/mem` uses the same path and moves many bytes
  per call; GDB reads memory through it (the `pread64` calls in section 2).
- **Resuming** (`ptrace_resume`) sets or clears the single-step flag
  (`user_enable_single_step`, section 3), stores the signal to deliver in `child->exit_code`, and
  wakes the task from `__TASK_TRACED`.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Running: TRACEME + execve, or SEIZE
    Running --> SignalStop: a signal arrives
    Running --> SyscallStop: syscall entry or exit
    Running --> EventStop: clone, exec, exit
    SignalStop --> Running: CONT
    SignalStop --> StepStop: SINGLESTEP
    StepStop --> Running: CONT
    SyscallStop --> Running: CONT or SYSCALL
    EventStop --> Running: CONT
    Running --> [*]: process exits
```

A signal stop happens for any signal (the `SIGTRAP` from `int3`, a `SIGSEGV` ...). A syscall
stop needs `PTRACE_SYSCALL`, an event stop needs a `PTRACE_O_TRACE*` option, and a step stop
comes one instruction after `PTRACE_SINGLESTEP` (it is really a signal stop for `SIGTRAP`).
In every stopped state the tracer's `waitpid` has returned. The status tells it which kind of
stop it is: `WIFSTOPPED` with `WSTOPSIG == SIGTRAP`, or `SIGTRAP | 0x80` for syscall stops with
`PTRACE_O_TRACESYSGOOD`, or an event code in bits 16+.

Delve's Linux backend uses exactly these calls. `ptraceAttach`, `ptraceCont` and
`ptraceSingleStep` in `pkg/proc/native/ptrace_linux.go` are thin wrappers. Its options are
`PTRACE_O_TRACECLONE`, plus `TRACEVFORK|TRACEEXEC` when following child processes
(`proc_linux.go:338-339`). One detail: Linux requires every ptrace call for a tracee to come from
the same OS thread that attached. Go moves goroutines between threads, so Delve sends all ptrace
calls to one locked thread (`execPtraceFunc`).

**Experiment: minidbg.** I wrote a 137-line C debugger (`minidbg.c`). It forks, calls
`PTRACE_TRACEME` in the child and runs `execv` (the exec delivers a `SIGTRAP`, so the child stops
before `main`). Then it reads the PIE load address from `/proc/<pid>/maps` and adds the offset of
`work` from `nm`. The target is a 22-line C program that calls `work(10)` (a loop summing `i*i`)
in a loop and finally stores the result in a global, `g_watch`.

```text
$ gcc -O0 -g -o t0 target.c
$ nm t0 | grep -w -e work -e g_watch
0000000000001149 T work
0000000000004028 B g_watch
$ ./minidbg demo ./t0 0x1149 0x4028
pid 354250 base 0x5573436a3000  work=0x5573436a4149  g_watch=0x5573436a7028
byte at work before: 0x55
byte at work after : 0xcc  (/proc/354250/mem)
stopped: signal 5 (Trace/breakpoint trap), rip=0x5573436a414a = work+1
  rdi=10 (arg n)  rsp=0x7ffd48f91898  rbp=0x7ffd48f918d0  rax=0
  return address [rsp] = 0x5573436a41d3 = base+0x11d3
work(10) took 82 single steps; returned rax=285
DR7 written = 0x90001
watchpoint: signal 5, rip=0x5573436a41f1 = base+0x11f1, DR6=0xffff0ff1, g_watch now 855
```

Each line of this output is explained in sections 2-4. The register dump already shows the
calling convention at work: on entry to `work`, the argument `n = 10` is in `rdi`, and `[rsp]`
holds the return address in `main`.

## 2. Software breakpoints: write 0xCC, then step over it

`int3` is the one-byte instruction `0xCC`. It is one byte so that it can replace the first byte of
*any* x86 instruction, even the shortest one, without overwriting the next instruction. Setting a
breakpoint means:

1. read the original word at the address (`PTRACE_PEEKDATA`),
2. write it back with the low byte replaced by `0xCC` (`PTRACE_POKEDATA`).

When the CPU executes `0xCC`, it raises exception #BP (vector 3). The kernel entry is
`exc_int3` (`arch/x86/kernel/traps.c:1004`). For user mode it calls `do_int3_user` (`:994`).
That function first offers the trap to kprobes and to the die-notifier chain (`do_int3`, `:974`;
uprobes use this chain). If nobody claims it, `do_trap(X86_TRAP_BP, SIGTRAP, ...)` sends
`SIGTRAP` to the task. The task enters `ptrace_stop`, and the tracer's `waitpid` returns.

`int3` is a *trap*, not a fault: the saved `rip` points **after** the `0xCC`. The experiment shows
`rip = work+1`. To continue correctly, the debugger has to undo this:

```mermaid
sequenceDiagram
    participant D as debugger
    participant K as kernel
    participant T as tracee
    D->>K: POKEDATA addr, byte 0xCC
    D->>K: PTRACE_CONT
    K->>T: resume
    T->>K: executes 0xCC, BP exception, rip = addr+1
    K->>K: do_int3_user, SIGTRAP, ptrace_stop
    K-->>D: waitpid returns: stopped by SIGTRAP
    D->>K: GETREGS (rip == addr+1, so it is our breakpoint)
    Note over D: show the user registers, source line, variables
    D->>K: POKEDATA addr, original byte
    D->>K: SETREGS rip = addr
    D->>K: PTRACE_SINGLESTEP
    T->>K: runs the one real instruction, DB exception
    K-->>D: waitpid: SIGTRAP
    D->>K: POKEDATA addr, 0xCC again
    D->>K: PTRACE_CONT
```

This "remove, step, re-insert" dance is how Delve does it: `stepInstruction`
(`pkg/proc/native/threads.go:35`) clears the software breakpoint, single-steps, and uses a
`defer` to write it back. `WriteBreakpoint` (`proc.go:184`) saves `OriginalData` first. This is
safe in Delve because Delve stops **all** threads at every stop. If other threads were running,
one of them could run through the window when the breakpoint is missing and never stop.

GDB has a second method for that case, **displaced stepping** (`infrun.c`,
`displaced_step_prepare_throw` at `:1834`). GDB copies the original instruction to a scratch
buffer somewhere else in the process, single-steps *the copy*, and then fixes up `rip` (and any
`rip`-relative operand) as if the instruction had run in place. The breakpoint stays in memory the
whole time, so other threads can keep running ("non-stop mode"). The comment at `infrun.c:1738`
says GDB picks this automatically when the target works in a non-stop way. GDB 13's native Linux
target does so, even for a single-threaded program:

```text
$ gdb -batch -ex 'set debug displaced on' -ex 'break work if n == 0' -ex run --args ./t0 2
[displaced] prepare: selected buffer at 0x555555555062
[displaced] amd64_displaced_step_copy_insn: copy 0x555555555151->0x555555555062: 48 c7 45 f8 00 00 00 00 ...
[displaced] resume_1: run 0x555555555062: 48 c7 45 f8
[displaced] amd64_displaced_step_fixup: relocated %rip from 0x55555555506a to 0x555555555159
```

The scratch buffer at offset `0x1062` is `_start`, the program's entry point. That code has
already run and will not run again, so GDB can reuse it. The copied instruction
(`48 c7 45 f8 00 00 00 00` = `movq $0, -8(%rbp)`, 8 bytes) runs at `0x...062`, and GDB moves `rip`
from `0x...06a` to `0x...159` (`0x151 + 8`).

Note also that GDB put the breakpoint at `0x1151`, not at `work`'s first byte `0x1149`. GDB
skips the *prologue* (the frame setup) using the line table, which has a second row for line 7
there (section 5). At that address the arguments are already stored where DWARF says they are.

**Experiment: the 0xCC is visible from outside.** In the demo output above, the byte at `work`
read through `/proc/<pid>/mem` is `0x55` (`push %rbp`) before and `0xcc` after the `POKEDATA`.
Any tool that reads the process's memory sees the patch, including the program itself. This is
why anti-debugging code checksums its own text, and why debuggers hide their breakpoints when you
ask them to disassemble or `x/` memory. GDB keeps the original bytes as the "shadow contents"
of each inserted location, and `breakpoint_xfer_memory` (`breakpoint.c:2192`) puts them back
into every memory read.

**Experiment: what one breakpoint hit costs.** Three loops in `minidbg`, 100,000 events each:

- **int3 round trip:** a test program executes `int3` itself in a loop, and the tracer only calls
  `PTRACE_CONT` and `waitpid`.
- **breakpoint hit with step-over:** a breakpoint on `work`, with the full remove, step and
  re-insert sequence from the diagram.
- **single step:** the tracer single-steps the whole program from `execve` to exit.

| Event (100,000 each, 3 runs) | Wall µs per event | CPU µs per event |
|---|---|---|
| int3 round trip: trap, `SIGTRAP`, `waitpid`, `PTRACE_CONT` | 3.5 / 3.5 / 4.6 | 2.2 |
| breakpoint hit with step-over (minidbg) | 33.2 / 33.3 / 33.2 in a quiet window, 64-80 under load | 33-37 |
| ... of which `CONT` to trap (quiet window) | 2.8-2.9 | |
| ... of which step-over (2 `POKEDATA`, `SETREGS`, 1 `SINGLESTEP`) | 30.3-30.5 | |
| one call of `work(10)` without a debugger (`-O0`) | 0.0076 (100M calls in 0.76 s user) | |

The trap and the context switches cost ~2-3 µs. The single step inside the step-over costs ten
times as much. Section 3 shows why that is specific to this VM.

**Experiment: a conditional breakpoint in GDB.** `break work if n == 0` is never true, but GDB has
to stop, read `n`, evaluate the condition and resume on every call:

| `./t0 20000` (20,000 calls of `work`) | Wall | CPU (user+sys) |
|---|---|---|
| native | 0.00 s | 0.00 s |
| under GDB, no breakpoints | 0.40-0.59 s | 0.14-0.16 s |
| under GDB, `break work if n == 0` | 9.83 / 11.80 / 12.55 s | 3.04 / 3.43 / 3.55 s |

That is **~150-175 µs of CPU per call** (490-630 µs wall), against 7.6 ns for the call itself:
about 20,000x slower. `strace -c` on GDB (2,000 hits) shows the work per hit: about 16 `ptrace`
calls, 4 `wait4`, 8 `pread64` and 2 `pwrite64` on `/proc/<pid>/mem` (the displaced-step buffer:
copy in, restore), 16 `read`, and 2 `openat`. That is why "add a condition" does not help a hot
loop. In-process alternatives exist: GDB's fast tracepoints with the in-process agent (gdbserver
only), uprobes with eBPF ([06-ebpf.md](06-ebpf.md)), or a `if (n == 0) raise(SIGTRAP);` that you
compile in yourself.

## 3. Single-stepping: the trap flag

Bit 8 of `RFLAGS` is **TF**, the trap flag. When it is set, the CPU raises a debug exception
(#DB, vector 1) after executing one instruction. `PTRACE_SINGLESTEP` reaches
`user_enable_single_step` → `enable_step` → `enable_single_step` (`arch/x86/kernel/step.c:113`).
That function just does `regs->flags |= X86_EFLAGS_TF` on the tracee's saved registers (`:146`), so
the flag takes effect when the task returns to user mode.

There are some subtleties:

- **The program might use TF itself** (some anti-debug tricks and emulators do). The kernel sets
  `TIF_FORCED_TF` only when *it* set TF, and `user_disable_single_step` clears TF only in that case
  (`step.c:241-243`). `is_setting_trap_flag` (`:58`) checks if the next instruction is a
  `popf`/`iret` that would load TF, so the debugger does not lose control.
- **Block stepping.** `PTRACE_SINGLEBLOCK` additionally sets `DEBUGCTLMSR_BTF`
  (`set_task_blockstep`, `:174`). Then the trap happens only at the next *branch*, not after every
  instruction.
- **The #DB handler** is `exc_debug_user` (`traps.c:1295`). It reads DR6 (the debug *status*
  register), keeps the `DR_STEP` bit in `current->thread.virtual_dr6` so the debugger can read it
  with `PEEKUSER`, lets hardware-breakpoint handlers look at the trap (`notify_debug`), and
  finally calls `send_sigtrap` (`:1358`).

A debugger's `stepi` is one `PTRACE_SINGLESTEP`. Source-level `step`/`next` is a loop. The
debugger single-steps, or puts temporary breakpoints at the next line's addresses and at the
return address, until the pc reaches an address that the line table marks as the start of a
different line. Delve's `next` (`pkg/proc/target_exec.go:717`) does not single-step at all. It
collects the statement addresses of the whole current function from the line table
(`AllPCsBetween`), puts a temporary `NextBreakpoint` on each one with a "same goroutine and same
frame" condition (`:860`), adds one on the return address (`:907`), and continues. Recursion and
other goroutines can hit those breakpoints too, which is what the condition filters out.

**Experiment: counting instructions.** `minidbg demo` steps from `work`'s entry until `rip`
equals the return address:

| `work(10)` | Single steps | Why |
|---|---|---|
| `-O0` | 82 | every `i`, `s` load and store goes through the stack |
| `-O2` | 67 | 4 setup + 1 `nopl` + 10 iterations x 6 instructions (`mov imul add add cmp jne`) + `mov` + `ret` |

Single-stepping the **whole** program shows what happens before `main`. `./t0 1` (one call of
`work`) takes **130,104** single steps, and `./t2 1` takes 130,041. Almost all of that is the
dynamic loader `ld.so` relocating libc ([53-linkers-loaders.md](53-linkers-loaders.md), section 5),
libc's startup code, `printf`, and `exit`. One call of
`work` is a rounding error. With `./t0 1000` the count goes up to 219,114, so each loop iteration
adds 89 instructions (82 in `work` plus 7 in `main`'s loop). Under `sudo` the count was 101,688.
I did not check why; my guess is the smaller environment that `sudo` passes. A debugger that
single-steps blindly pays for all of this.

**Experiment: single-step throughput.**

| Run | Steps | Wall | steps/s | CPU (user+sys) | CPU µs per step |
|---|---|---|---|---|---|
| `steps ./t2 2000`, quietest run | 130,140 | 4.38 s | 29,714 | | |
| `steps ./t2 1000` x3 | 130,140 | 8.1-10.7 s | 11,000-16,000 | 3.61-3.94 s | 27.7-30.3 |
| `steps ./t0 300` x3 | 156,610 | 9.1-11.6 s | 13,600-17,200 | 4.51-5.01 s | 28.8-32.0 |

(`t2` takes the same number of steps for 1, 1000 or 2000 iterations. At `-O2`, gcc calls `work`
only once, see section 6.)

So one single step costs about **29 µs of CPU** here, while an `int3` round trip costs 2.2 µs.
Both are an exception, a signal, two context switches and a `waitpid`. The difference is inside
the kernel's #DB path. `perf record -e cpu-clock` on `minidbg steps` puts **76.4%** of all samples
in `noist_exc_debug` (the 6.1 name of the user-mode #DB entry) and 14.5% in
`finish_task_switch`. I could not annotate further (no vmlinux for this kernel). My guess, not
verified: in a KVM guest, the reads and writes of DR6/DR7 in the #DB path
(`debug_read_reset_dr6`, `traps.c:1146`) cause exits to the hypervisor, and that time is charged
to the instruction where interrupts are re-enabled. On bare metal I would expect a single step to
cost a few µs, not ~29.

```mermaid
xychart-beta
    title "CPU µs per debug event (this VM)"
    x-axis ["int3 trip", "single step", "bp step-over", "gdb sw watch", "gdb cond bp"]
    y-axis "µs CPU per event" 0 --> 180
    bar [2.2, 29, 34, 60, 165]
```

## 4. Hardware watchpoints: debug registers and perf events

x86 has eight debug registers, of which six exist (DR4 and DR5 are aliases):

| Register | Meaning |
|---|---|
| DR0-DR3 | four linear addresses to watch |
| DR6 | status: which of DR0-3 fired (bits 0-3, `DR_TRAP0..3`), `DR_STEP` (bit 14) for single-step |
| DR7 | control: for each DRn a local/global enable bit (bits 2n, 2n+1), and at bit 16+4n a 4-bit field with RW (00 execute, 01 write, 11 read/write) and LEN (00 = 1, 01 = 2, 11 = 4, 10 = 8 bytes) |

The constants are in `arch/x86/include/uapi/asm/debugreg.h`: `DR_RW_WRITE 0x1`, `DR_LEN_8 0x8`,
`DR_CONTROL_SHIFT 16`, `DR_CONTROL_SIZE 4`. The CPU compares every memory access against DR0-3
in hardware. A match raises #DB **after** the writing instruction (data breakpoints are traps).
So a watchpoint costs **nothing** until it fires, but you get only four, each at most 8 bytes
long and aligned. Delve's limit check is literally `"hardware breakpoints exhausted"`
(`amd64util/debugregs.go:63`).

User space cannot write debug registers (`mov %dr7` is privileged). A debugger writes them through
`PTRACE_POKEUSER` at `offsetof(struct user, u_debugreg[n])`. In Linux this is not a direct
register write: since Linux 2.6.33 (from memory) the debug registers are managed by the **perf events** subsystem as
`PERF_TYPE_BREAKPOINT` events:

```mermaid
flowchart LR
    subgraph setup["set up: tracer calls ptrace"]
        direction TB
        poke["POKEUSER u_debugreg[0] = addr,<br/>u_debugreg[7] = 0x90001"] --> set["ptrace_set_debugreg :669<br/>ptrace_write_dr7 :560"]
        set --> reg["register_user_hw_breakpoint<br/>a perf event, callback ptrace_triggered"]
        reg --> slot["reserve_bp_slot<br/>at most 4 per CPU"]
        slot --> inst["tracee scheduled in:<br/>arch_install_hw_breakpoint :97<br/>writes DR0 and DR7"]
    end
    subgraph fire["fire: the CPU traps"]
        direction TB
        hit["tracee writes the address,<br/>DB exception after the instruction"] --> hand["exc_debug_user<br/>hw_breakpoint_handler :511"]
        hand --> vdr6["ptrace_triggered :471<br/>sets bit i in virtual_dr6"]
        vdr6 --> sig["send_sigtrap, TRAP_HWBKPT<br/>tracer reads DR6 with PEEKUSER"]
    end
    setup -- "tracee runs" --> fire
```

Some things to notice in the code:

- The DR7 a debugger writes is **virtual**. The kernel decodes it and builds the real DR7 with
  `encode_dr7` (`hw_breakpoint.c:69`), which uses the *global* enable bits and `DR_GLOBAL_SLOWDOWN`.
  The real registers are loaded only while the tracee is on a CPU, when perf schedules its event
  in (`arch_install_hw_breakpoint`).
- DR6 is virtual too. `ptrace_triggered` records which slot fired in `thread.virtual_dr6`, and
  `PEEKUSER` of DR6 returns that value (`ptrace_get_debugreg`).
- The same events are available without ptrace: `perf_event_open` with
  `type = PERF_TYPE_BREAKPOINT`, `bp_addr`, `bp_type = HW_BREAKPOINT_W` gives watchpoints that
  count or sample (`perf record -e mem:0x1234:w`). The perf events directory on this VM lists
  `breakpoint` next to `software` and `tracepoint`, even though there is no hardware counter PMU.
- An **execute** breakpoint (RW = 00) is a *fault*, reported before the instruction runs. To avoid
  an endless loop on return, the handler sets the resume flag `X86_EFLAGS_RF` (`:563`).

**Experiment: a write watchpoint through POKEUSER** (the tail of the demo output in section 1).
`minidbg` sets DR0 = `&g_watch` and DR7 = `1 | (1<<16) | (2<<18)` = `0x90001`: L0 enabled,
RW0 = 01 (write), LEN0 = 10 (8 bytes). Reading DR7 back gives `0x90001`. Then it continues:

| Field | Value | Meaning |
|---|---|---|
| signal | 5 (`SIGTRAP`) | |
| `rip` | `base+0x11f1` | the instruction **after** `mov %rax,0x2e37(%rip) # 4028 <g_watch>` at `0x11ea` (trap semantics) |
| DR6 | `0xffff0ff1` | bit 0 (`DR_TRAP0`) set; the other set bits are the reserved ones that read as 1 |
| `g_watch` | 855 | the write already happened |

(My first version had LEN0 = 11, thinking that meant 8 bytes. It means 4. The trap still fired,
because the 8-byte store overlapped the watched low 4 bytes.)

**Experiment: GDB's `watch`, hardware vs software.** GDB normally uses a debug register
(`Hardware watchpoint 2: g_watch`). After the stop, `p $_siginfo.si_code` printed `4`, which is
`TRAP_HWBKPT`. With `set can-use-hw-watchpoints 0` GDB falls back to a *software* watchpoint: it
single-steps the program and compares the value after every instruction.

| `./t0 1000`: break main, watch g_watch, continue (2 runs each, interleaved) | Wall | CPU (user+sys) |
|---|---|---|
| hardware watchpoint | 0.55 / 0.46 s | 0.17 / 0.21 s |
| software watchpoint | 11.31 / 8.93 s | 5.55 / 5.35 s |

Both found `Old value = 0, New value = 285000` at line 19. The software version single-stepped
about 89,000 instructions (1,000 iterations x 89), which is ~60 µs of CPU per step. That is twice
minidbg's 29 µs, because GDB also reads the watched value and checks which frame it is in after
every step.

## 5. DWARF: DIEs, and the line table

DWARF is a set of ELF sections. They are not loaded into memory when the program runs (no
`SHF_ALLOC` flag), and they can be stripped or moved to another file without changing the code.
Here is what the compiler emitted for a 12-line test program, `dw.c`, built with `-O0 -g` (gcc
12 writes **DWARF 5** by default):

| Section | Bytes at `-O0` | Bytes at `-O2` | Contents |
|---|---|---|---|
| `.debug_info` | 281 | 365 | the tree of DIEs |
| `.debug_abbrev` | 205 | 232 | templates: which attributes each kind of DIE has, and their encodings |
| `.debug_line` | 108 | 155 | the line-number program |
| `.debug_str`, `.debug_line_str` | 178 + 45 | 178 + 45 | strings (names, directories) |
| `.debug_aranges` | 48 | 64 | address ranges to CU index, for quick lookup |
| `.debug_loclists`, `.debug_rnglists` | none | 200 + 33 | location lists and range lists |
| `.eh_frame` (+ `_hdr`) | 204 + 52 | 192 + 52 | unwind tables, loaded at run time (section 7) |

**DIEs (DWARF 5 §2.1).** A *debugging information entry* has a tag (`DW_TAG_subprogram`,
`DW_TAG_variable`, `DW_TAG_base_type`...) and attributes (`DW_AT_name`, `DW_AT_type`,
`DW_AT_low_pc`...). DIEs form a tree: compile unit, then functions, then their parameters,
lexical blocks and variables. `readelf --debug-dump=info dw0`, annotated:

```text
 <0><c>: (DW_TAG_compile_unit)
    DW_AT_producer    : GNU C17 12.2.0 -mtune=generic -march=x86-64 -g -O0 -fasynchronous-unwind-tables
    DW_AT_low_pc      : 0x1139          <- code of this CU starts here
    DW_AT_high_pc     : 0x67            <- ... and is 0x67 bytes long
    DW_AT_stmt_list   : 0               <- its line program is at offset 0 in .debug_line
 <1><58>: (DW_TAG_base_type)  DW_AT_byte_size 4, DW_AT_encoding 5 (signed), DW_AT_name int
 <1><d6>: (DW_TAG_subprogram)
    DW_AT_name        : scale
    DW_AT_low_pc      : 0x1139   DW_AT_high_pc : 0x41
    DW_AT_frame_base  : 1 byte block: 9c   (DW_OP_call_frame_cfa)   <- frame base = CFA, from CFI
 <2><f4>: (DW_TAG_formal_parameter)  DW_AT_name x, DW_AT_type <0x58> (int)
    DW_AT_location    : 2 byte block: 91 5c   (DW_OP_fbreg: -36)   <- x is at CFA-36
 <2><101>: (DW_TAG_variable) y   DW_AT_location : 91 6c (DW_OP_fbreg: -20)
 <2><10c>: (DW_TAG_variable) z   DW_AT_location : 91 68 (DW_OP_fbreg: -24)
```

The `DW_AT_type <0x58>` is a reference to the `int` DIE. Structs, pointers, `const` and typedefs
are DIEs that point at each other in the same way, so the debugger can print any value. The
attribute encodings are not stored with each DIE; the DIE has an *abbreviation number*, and
`.debug_abbrev` lists the attributes and forms for that number. This keeps `.debug_info` small.

**The line table (§6.2).** Conceptually it is a matrix with one row per instruction address:
address, file, line, column, `is_stmt` (a good place for a breakpoint), `prologue_end`, and so on.
Storing that directly would be larger than the code, so DWARF stores a **program** for a small
state machine (§6.2.2 lists its registers). Running the program produces the rows. Most rows come
from one-byte **special opcodes** (§6.2.5.1). Each one adds to both `address` and `line`, then
appends a row:

```text
adjusted  = opcode - opcode_base                 (13 here)
address  += (adjusted / line_range) * min_inst_length      (line_range 14, min length 1)
line     += line_base + (adjusted % line_range)            (line_base -5)
```

The header from `readelf --debug-dump=line dw0`: DWARF version 5, `Minimum Instruction Length 1`,
`Line Base -5`, `Line Range 14`, `Opcode Base 13`. readelf prints the *adjusted* opcode. Its
line `Special opcode 160: advance Address by 11 to 0x1144 and Line by 1 to 4` is the raw byte 173:
173 - 13 = 160, 160 / 14 = 11, and -5 + 160 % 14 = 1. A whole line of source costs one byte. The
whole line program for `scale` and `main` is 45 bytes, and it produces 10 rows.

```mermaid
flowchart LR
    hdr["header: line_base -5, line_range 14,<br/>opcode_base 13, file table"] --> sm["state machine registers<br/>address, file, line, column,<br/>is_stmt, prologue_end ..."]
    sm --> op{"next opcode byte"}
    op -- "13..255 special" --> sp["adj = byte - 13<br/>address += adj / 14<br/>line += -5 + adj % 14<br/>append row"]
    op -- "1..12 standard" --> st["advance_pc, advance_line,<br/>set_file, set_column,<br/>negate_stmt, const_add_pc ..."]
    op -- "0 extended" --> ex["set_address,<br/>end_sequence (append row, reset)"]
    sp --> op
    st --> op
    ex --> op
    sp --> rows["rows: address to file:line:column"]
```

**Experiment: my own line-table decoder.** `addr2line.py` (68 lines) uses pyelftools only to
parse the header and the file table. It runs the opcode loop itself. Delve's equivalent is
`pkg/dwarf/line/state_machine.go` (`execSpecialOpcode` at `:441` is the same three lines of
arithmetic). Its output on `dw0`, with the raw opcode bytes:

```text
0x1139  dw.c:3:44  (20)        scale's opening line
0x1144  dw.c:4:9   (173)       int y = x * 3;
0x1150  dw.c:5:9   (187)
0x1159  dw.c:6:5   (145)       printf
0x1172  dw.c:7:14  (131)       return x + 1;
0x1178  dw.c:8:1   (103)
0x117a  dw.c:10:33 (48)        main
...
0x11a0  None:0:0   (end)
$ addr2line.py dw0 0x1144 0x1160 0x1175 0x1190     vs   binutils addr2line -e dw0 ...
0x1144 -> dw.c:4   0x1160 -> dw.c:6   0x1175 -> dw.c:7   0x1190 -> dw.c:11      (identical)
```

A lookup finds the last row whose address is `<=` the pc, within one sequence. For a return
address you look up `pc - 1`; otherwise the result can be the line *after* the call.

At `-O2` the same function's rows are no longer in source order. Four rows share address `0x1160`
(lines 3, 4, 5, 6: gcc emits *location views* so they can be told apart), then the line goes
3 → 5 → 3 → 6 → 6 → 7 → 8, with `is_stmt` switched off and on. GDB's `break scale` therefore
stops at line **6**: lines 4 and 5 have no instruction of their own. Section 6 shows where `y` and
`z` went.

**Split DWARF and debuginfod.** Debug info is big, and it slows down links. For Lua 5.5.1
(`onelua.c`, all of Lua in one file), section sizes in bytes:

| Build | File size | `.debug_info` | `.debug_loclists` | `.debug_line` | `.debug_rnglists` | other |
|---|---|---|---|---|---|---|
| `-O2`, no `-g` | 335,688 | | | | | `text` 289,985 (`size`) |
| `-O0 -g` | 667,104 | 152,240 | none | 74,219 | 341 | |
| `-O2 -g` | 1,637,816 | 530,911 | 435,940 | 235,986 | 73,037 | |
| `-O2 -g -gsplit-dwarf`: executable | 809,712 | 49 (skeleton) | none | 235,986 | 32 | `.debug_addr` 210,384 |
| ... plus `onelua.dwo` | 934,200 | 428,794 | 399,416 | 987 | 66,949 | |

At `-O2` the `.debug_*` sections add up to 1,301,499 bytes, **4.5x** the 289,985 bytes of code and
read-only data. At `-O0` the location lists do not exist at all, and `.debug_info` is 3.5x smaller. With `-gsplit-dwarf` (DWARF 5 §7.3.2) most of the
data goes into a `.dwo` file that the linker never reads. The executable keeps a
`DW_TAG_skeleton_unit` with `DW_AT_dwo_name: onelua.dwo` and a `DWO ID` that must match, plus the
line table and the address table (`.debug_addr`). Many `.dwo` files can be packed into one `.dwp`
(§7.3.5).

Distributions instead strip the debug info into a separate file, and find it by the ELF **build
ID** (a hash in the `.note.gnu.build-id` note). **debuginfod** is an HTTP server that returns
debug info for a build ID:

```text
$ readelf -n /usr/bin/true | grep 'Build ID'
    Build ID: c89156ebdabf859f4ee70cb0c303004dccf1ae51
$ curl -s -o true.debug -w '%{http_code} %{size_download} bytes\n' \
    https://debuginfod.debian.net/buildid/c89156ebdabf859f4ee70cb0c303004dccf1ae51/debuginfo
200 45512 bytes
$ DEBUGINFOD_URLS=https://debuginfod.debian.net gdb -iex 'set debuginfod enabled on' -ex 'break main' -ex run /usr/bin/true
Downloading separate debug info for /usr/bin/true...
Breakpoint 1, main (argc=1, argv=0x7fffffffd808) at src/true.c:59
Producer is GNU C17 12.2.0 ... -g -O2 ... Compiled with DWARF 5 debugging format.
```

`/usr/bin/true` itself has no `.debug_*` sections. GDB downloaded its debug info (and that of
`ld.so` and the vDSO) into the cache, 141 KB in total. Fetching the *source* failed
(`Download failed: Invalid argument`), so GDB showed line numbers but no source text. I did not
look into why the Debian server did not return the source.

## 6. Reading a variable: location expressions, and "optimized out"

What `p x` does, in order:

```mermaid
flowchart TD
    pc["pc of the selected frame (return address - 1 for callers):<br/>find the CU and function DIE (.debug_aranges, low_pc/high_pc),<br/>then search its lexical blocks for a DIE named x"] --> loc{"DW_AT_location form?"}
    loc -- "exprloc: one expression<br/>for the whole scope" --> eval
    loc -- "loclist: pick the entry<br/>whose range contains the pc" --> pick["dwarf2_find_location_expression<br/>gdb dwarf2/loc.c:366"]
    loc -- "no attribute, or no entry for this pc" --> oo["value::allocate_optimized_out<br/>prints optimized out"]
    pick --> eval["run the DWARF stack machine<br/>DW_OP_fbreg needs the frame base = CFA from CFI,<br/>DW_OP_breg3 needs rbx of THIS frame (unwound)"]
    eval --> res{"result"}
    res -- "memory address" --> mem["read sizeof(type) bytes<br/>through ptrace or /proc/pid/mem"]
    res -- "DW_OP_regN" --> regv["take the register value"]
    res -- "DW_OP_stack_value" --> val["the value itself, it exists nowhere"]
    mem --> fmt["format with the type DIE<br/>(int, struct, pointer ...)"]
    regv --> fmt
    val --> fmt
```

A **location description** (DWARF 5 §2.6) is a small program for a stack machine (§2.5): push
register values, constants or memory, do arithmetic, and the top of the stack is the answer. At
`-O0` every variable has one simple expression: `DW_OP_fbreg -36` means "frame base minus 36", and
the frame base is `DW_OP_call_frame_cfa`, which comes from the unwind tables. Delve's
interpreter is `op.ExecuteStackProgram` (`pkg/dwarf/op/op.go:63`, 573 lines in total). It has one
small function per opcode, such as `framebase`, `bregister`, `piece` and `callframecfa`.

At `-O2`, a variable moves between registers, gets recomputed, or disappears during its scope.
DWARF describes this with a **location list** (§2.6.2): a list of (address range → expression)
pairs. Here is the real list gcc wrote for `scale` at `-O2`:

```text
0000000000001160 <scale>:
    1160: push %rbx
    1161: lea  0x7(%rdi,%rdi,2),%esi      # z = x*3 + 7, computed straight into printf's 2nd argument
    1165: mov  %edi,%ebx                  # save x in callee-saved rbx, across the call
    1167: xor  %eax,%eax
    1169: lea  0xe94(%rip),%rdi
    1170: call printf@plt
    1175: lea  0x1(%rbx),%eax             # return x + 1
    1178: pop  %rbx
    1179: ret

x: [0x1160,0x1170) DW_OP_reg5 (rdi)
   [0x1170,0x1179) DW_OP_reg3 (rbx)
   [0x1179,0x117a) DW_OP_breg0 (rax): -1; DW_OP_stack_value          <- x = return value - 1
y: [0x1160,0x1170) DW_OP_breg5 (rdi): 0; DW_OP_lit3; DW_OP_mul; DW_OP_stack_value       <- y = rdi*3
   [0x1170,0x1179) DW_OP_breg3 (rbx): 0; DW_OP_lit3; DW_OP_mul; DW_OP_stack_value       <- y = rbx*3
   [0x1179,0x117a) DW_OP_breg0 (rax): -1; DW_OP_lit3; DW_OP_mul; DW_OP_stack_value
z: same as y, then DW_OP_plus_uconst: 7
```

`y` never exists in the machine code: gcc folded it into one `lea`. But the debug info tells the
debugger how to **recompute** it from whatever register currently holds `x`, and
`DW_OP_stack_value` says "this is the value, not an address". So GDB at line 7 of the `-O2`
binary prints `x = 41`, `y = 123`, `z = 130`, the same as at `-O0`. `info address y` prints the
three ranges ("Symbol y is multi-location"). Notice also the last entry for `x`: at the `ret`,
`pop %rbx` has already given `rbx` back to the caller, so `x` is recovered by working backwards
from the return value in `rax`.

A variable is shown as `<optimized out>` when no expression can be found for the pc. In GDB this
is the `loc_desc.empty()` check in `dwarf2_evaluate_loc_desc_full` (`loc.c:1497-1498`), which
returns `value::allocate_optimized_out`. In the same session, the caller frame shows it:

```text
0x000055555555505c in main (argc=<optimized out>, argv=<optimized out>) at dw.c:11
```

`main`'s `argc` has the list `[0x1050,0x1057) rdi`, `[0x1057,0x105b) rdi-40 stack_value`, then
`[0x105b,0x1069) DW_OP_entry_value(DW_OP_reg5 (rdi)); DW_OP_stack_value`. **`DW_OP_entry_value`**
(§2.5.1.7) means "the value `rdi` had when this function was entered". The debugger can only find
that through a `DW_TAG_call_site_parameter` in the *caller* (§3.4), which records how the caller
computed that argument. The caller of `main` is libc's `__libc_start_call_main`. By default GDB
does not unwind past `main` (`up` says "Initial frame selected; you cannot go up"), so it never
looks there. With `set backtrace past-main on` (`libc6-dbg` was already installed in the VM) the
same stop shows:

```text
#0  scale (x=x@entry=41) at dw.c:6
#1  0x000055555555505c in main (argc=argc@entry=1, argv=argv@entry=0x7fffffffd8c8) at dw.c:11
#2  0x00007ffff7dfa24a in __libc_start_call_main (main=main@entry=0x555555555050 <main>, argc=argc@entry=1, ...)
    at ../sysdeps/nptl/libc_start_call_main.h:58
```

and `p argc` in frame 1 prints `1`. `argc@entry` is GDB's way of saying "the value this parameter
had on entry, recovered from the caller's call site". The same mechanism works for `printf`: the `-O2` `scale` DIE has a call site for `printf` that records how to
compute its arguments (`DW_AT_call_value: DW_OP_breg3 (rbx): 0; DW_OP_lit1; DW_OP_shl;
DW_OP_breg3 (rbx): 0; DW_OP_plus; DW_OP_plus_uconst: 7` = `rbx*2 + rbx + 7`). A debugger stopped
inside `printf` could use that to show `printf`'s second argument even after it was overwritten.

**Experiment: how many variables have a simple location?** `locstats.py` walks all local
variable and parameter DIEs of the Lua builds. It skips the "abstract" copies of inlined
functions, whose concrete copies carry the locations.

| Lua 5.5.1 | Variables and params | Single expression | Location list | `DW_AT_const_value` | No location at all | Inlined-call DIEs |
|---|---|---|---|---|---|---|
| `-O0 -g` | 5,316 | 5,316 (100%) | 0 | 0 | 0 | 0 |
| `-O2 -g` | 15,353 | 462 (3.0%) | 14,041 (91.5%) | 40 | 810 (5.3%) | 3,695 |

At `-O2` almost every variable has a location list, and 1 in 19 has no location anywhere.
There are also 2.9x more variable DIEs, because each of the 3,695 inlined calls gets its own copy
of the inlined function's variables. I did not measure how much of each scope the lists cover.
`main`'s `argc` above shows that a list can cover only part of the scope, so some of the
14,041 are probably `<optimized out>` at some pcs (an inference).

**Why debugging optimized code is hard**, with an example from this note for each point:

| What the optimizer did | What you see in the debugger | Seen here |
|---|---|---|
| hoisted a pure call out of a loop | `break work` hits **once** for `./t2 1000`; `-O2` computes `work(10) * iters` with one `imul` | `info breakpoints`: "already hit 1 time" |
| merged or reordered lines | `next` jumps backwards, some lines cannot get a breakpoint | `-O2` line table: 3, 5, 3, 6; `break scale` lands on line 6 |
| kept a variable only in a register, or recomputed it | the value depends on the pc, through location lists | `x` in `rdi`, then `rbx`, then `rax - 1` |
| let a value die early | `<optimized out>`, or `argc@entry` if the caller's call site helps | `main`'s `argc` after the call |
| inlined a function | a "frame" with no stack frame of its own; the debugger fakes it from `DW_TAG_inlined_subroutine` | 3,695 inlined calls in Lua |
| omitted the frame pointer | the stack can be walked only with CFI | section 7 |
| tail call (`jmp` instead of `call`) | the caller is missing from the backtrace | not tested here |

## 7. Unwinding the stack and symbolizing addresses

A backtrace needs the caller's registers at every level: at least its `rip` (the return address),
its `rsp`, and every callee-saved register the callee changed. With **frame pointers**
(`-fno-omit-frame-pointer`), every function starts with `push %rbp; mov %rsp,%rbp`. The `rbp`
values then form a linked list: `[rbp]` is the caller's `rbp` and `[rbp+8]` is the return address.
gcc and clang leave out the frame pointer at `-O2` on x86-64, to get one more register. The
replacement is **Call Frame Information** (CFI, DWARF 5 §6.4). The spec describes it as a huge
table with one row per code address:

```text
LOC   CFA   R0   R1 ... RN        (§6.4.1)
```

The **CFA** (canonical frame address) is the value of `rsp` in the caller just before the `call`,
and each register column says where the caller's value of that register is saved
(`offset(N)`: at CFA+N; `same value`; `undefined`...). The table is compressed into byte-code too:
`DW_CFA_def_cfa_offset`, `DW_CFA_offset`, `DW_CFA_advance_loc` (§6.4.2). It comes in two flavours.
`.debug_frame` is the DWARF one. `.eh_frame` is the variant that C++ exception handling needs at
run time, so it is **allocated** (loaded into memory) and survives `strip`. `.eh_frame_hdr` is a
sorted table for binary search, and `PT_GNU_EH_FRAME` points to it.

`readelf --debug-dump=frames-interp unw_nofp` for three functions of a `-O2` test program
(`main → top → mid → leaf`, no frame pointers):

```text
CIE: DW_CFA_def_cfa: r7 (rsp) ofs 8;  DW_CFA_offset: r16 (rip) at cfa-8     <- the rule at every function's entry
FDE leaf 0x401160..0x4011a4: no instructions: CFA = rsp+8 everywhere      (leaf uses the red zone, no push)
FDE mid  0x4011b0..0x4011d0:
   LOC       CFA      ra
   4011b0    rsp+8    c-8          entry
   4011b4    rsp+64   c-8          after  sub $0x38,%rsp
   4011cc    rsp+8    c-8          after  add $0x38,%rsp
FDE top  0x4011d0..0x4011e6:  rsp+8, then rsp+16 after sub $0x8, then rsp+8
```

The same `mid` with `-fno-omit-frame-pointer` switches its CFA rule from `rsp+16` to `rbp+16` once
`mov %rsp,%rbp` has run, and records `rbp` at `c-16`.

```mermaid
flowchart TD
    start["registers of the stopped thread<br/>rip, rsp, rbp, rbx ..."] --> look["pc to look up = rip<br/>(rip - 1 above the first frame)"]
    look --> fde["find the FDE for pc (.eh_frame_hdr binary search),<br/>run CIE + FDE instructions up to pc:<br/>row = CFA rule + register rules"]
    fde --> ra["CFA = rsp + 64 (or rbp + 16 ...)<br/>caller rip = memory at CFA - 8<br/>caller rbp, rbx = memory at CFA + offset<br/>caller rsp = CFA"]
    ra --> sym["symbolize the pc:<br/>.symtab name, .debug_line file:line"]
    sym --> more{"FDE for<br/>the new pc?"}
    more -- "yes" --> look
    more -- "no, or rip = 0" --> stop["end of stack"]
```

**Experiment: unwind a core file by hand.** I stopped both builds in `leaf` with GDB and saved a
core (`gcore`). `unwind.py` (70 lines) reads the registers from the core's `NT_PRSTATUS` note
(`pr_reg` starts at byte 112 of `struct elf_prstatus`) and the stack from its `PT_LOAD` segments.
Then it unwinds in two ways: with `.eh_frame` (pyelftools decodes the FDE rows, my code applies
them) and by following `rbp`. Symbols come from `.symtab` and my line decoder of section 5. The
binaries are non-PIE (`-no-pie`), so I did not have to handle a load bias.

```text
=== unw_nofp   (-O2, no frame pointer)
CFI unwind (.eh_frame):
  #0 pc=0x401196 leaf+0x36   unw.c:6     rsp=0x7fffffffd6b8  CFA=rsp+8=0x7fffffffd6c0
  #1 pc=0x4011c0 mid+0xf     unw.c:10    rsp=0x7fffffffd6c0  CFA=rsp+64=0x7fffffffd700
  #2 pc=0x4011dd top+0xc     unw.c:13    rsp=0x7fffffffd700  CFA=rsp+16=0x7fffffffd710
  #3 pc=0x40104c main+0xb    unw.c:17    rsp=0x7fffffffd710  CFA=rsp+16=0x7fffffffd720
  #4 0x7ffff7dfa24a ??   (no FDE: stop)
frame-pointer walk (rbp chain):
  #0 pc=0x401196 leaf+0x36   unw.c:6     rbp=0x1
  rbp=0x1 is not a readable stack address: stop
=== unw_fp     (-O2 -fno-omit-frame-pointer)
CFI unwind:      leaf, mid, top, main  (CFA=rbp+16 in every frame)
frame-pointer walk: #0 leaf rbp=0x7fffffffd6b0, #1 mid rbp=0x7fffffffd6f0, #2 top, #3 main, #4 0x7ffff7dfa24a (libc)
```

Without frame pointers, `rbp` is just a general register that happens to hold `1`, and the
`rbp` chain dies at once. The CFI walk gives exactly GDB's `bt` (`#1 0x4011c0 in mid`, `#2 0x4011dd
in top`, `#3 0x40104c in main`). Frame #4 is in libc. My script only loaded the executable's
`.eh_frame`; GDB loads every mapped library's table and keeps going into
`__libc_start_call_main`.

Delve does the same in `stackIterator.advanceRegsDWARF` (`pkg/proc/stack.go:705`): `FDEForPC`,
then `EstablishFrame`, which runs the CFA program (`pkg/dwarf/frame/table.go`, with
`DW_CFA_remember_state`/`restore_state` as a real stack). If there is no FDE, `amd64FixFrameUnwindContext`
(`pkg/proc/amd64_arch.go:50-75`) falls back to the frame pointer: CFA = `rbp+16`, return address at
CFA-8, caller's `rbp` at CFA-16. A profiler has the same problem with a much smaller time budget. Parca's eBPF
unwinder converts `.eh_frame` into compact "stack deltas" ahead of time, as described in
[01-parca.md](01-parca.md). As far as I know (I did not read that code for this note), the
kernel's own user-stack walker for perf and the BPF `bpf_get_stack` helper follow frame pointers
only, which is why profilers either need frame pointers or bring their own CFI unwinder
([06-ebpf.md](06-ebpf.md)).

**Symbolization** means turning an address into `function+offset file:line`. The steps:

1. Map the address to a module and subtract its load bias (`/proc/<pid>/maps`, or `NT_FILE` in a
   core; for PIE and shared libraries see [53-linkers-loaders.md](53-linkers-loaders.md)).
2. Find the function. `.symtab` (or `.dynsym`, which `strip` keeps) gives name + size ranges.
   DWARF `DW_TAG_subprogram` gives the same, plus *inlined* frames: one address can expand to
   several source frames, through `DW_TAG_inlined_subroutine` with `DW_AT_call_file`/`call_line`.
3. Find the line with the line table, using `pc - 1` for return addresses.
4. If the binary was stripped, get the debug info by build ID (debuginfod, `/usr/lib/debug/.build-id/xx/rest.debug`).

Profilers and crash reporters do these steps later and somewhere else ("late symbolization"):
they ship only addresses and build IDs (as in Parca, [01-parca.md](01-parca.md)).

## 8. Record and replay: rr, and why it needs a hardware counter

A normal debugger can only go forward. If you step too far, you start again, and a rare bug may not
come back. **rr** records one execution and can then replay it exactly, as often as you like,
inside GDB, including *backwards* (`reverse-continue`, `reverse-step`, and a watchpoint that
runs backwards to the last write).

The idea (from the rr README and paper):

- A single-threaded program is deterministic, except for its inputs: system call results,
  signals, `rdtsc`, `cpuid`, and memory shared with other processes. rr runs all of a recording's
  threads on **one core**, one thread at a time, so data races also become deterministic.
- During **recording**, rr ptraces the program and saves every syscall's results. To keep that
  cheap, it injects a library that does most syscalls in-process (the "syscall buffer").
- During **replay**, no real syscalls with side effects run. rr writes the recorded results into
  registers and memory.

The hard part is **asynchronous events**. A signal or a thread switch happened "at some point" in
the instruction stream, and the replay must stop at *exactly* that point. The pc alone is not
enough, because the same pc runs in every loop iteration. rr needs a counter of executed work
that is exactly the same in recording and replay. rr uses the CPU's **retired conditional branches**
counter (RCB). The `pmu_configs` table in `src/PerfCounters.cc:226-245` lists the raw event per CPU model
(the struct `PmuConfig` is at `:192`):
`0x5101c4` for Nehalem through Comet Lake, `0x5111c4` for Ice Lake through Meteor Lake, and
`0x517ec4` for Silvermont/Goldmont, all marked `PMU_TICKS_RCB`. The tuple (ticks, registers) then
identifies a point in time. From memory of the paper, not checked here: the instructions-retired counter is not exact
enough on x86 (some events are counted twice or not at all), which is why rr counts branches.

Replay uses the counter to get close, then single-steps or uses breakpoints for the rest. Counter
overflow interrupts arrive late ("skid"), so rr programs the interrupt `skid_size` ticks early:

```mermaid
flowchart TD
    subgraph rec["record"]
        direction TB
        r1["run all threads on one core,<br/>count RCB ticks with perf_event_open"] --> r2["syscall: save its results<br/>signal or switch: save ticks + registers"]
    end
    subgraph rep["replay"]
        direction TB
        p1["program the counter to interrupt at<br/>target - skid_size (ReplaySession.cc:982)"] --> p2["overflow signal arrives a bit late,<br/>but still before the target"]
        p2 --> p3["breakpoint on the target pc, then continue<br/>or single-step until ticks and registers match"]
        p3 --> p4["inject the recorded signal<br/>or syscall result"]
    end
    rec -- "trace directory" --> rep
```

The comment above `compute_ticks_request` (`ReplaySession.cc:463-495`) asks "How was this magic number
determined?" and answers "Trial and error". The per-CPU `skid_size` field is 100 for most Intel
models and 125 for Alder Lake and later.

**Experiment (failed, as expected).** I installed rr 5.6.0 from Debian. `rr record ./t0 3` first
refuses because `perf_event_paranoid` is 2. I did not lower that system-wide setting, because other
workloads share the machine. Run as root it gets one step further and stops:

```text
[FATAL ./src/PerfCounters.cc:306:start_counter()] Unable to open performance counter with
'perf_event_open'; are hardware perf events available?
```

`perf stat -e instructions,branches true` prints `<not supported>` for both events. Firecracker
does not expose a virtual PMU to this guest. The rr README says "Running in a VM guest is
supported, as long as the VM supports virtualization of hardware performance counters". So rr
does not run in this VM at all. Everything in this section comes from the source and docs, not
from a run.

## Things that make debuggers special

- **The CPU does almost all the work, and it is tiny.** One byte (`0xCC`), one flag (TF), four
  address registers. Everything else is bookkeeping in the debugger.
- **A breakpoint is a code patch.** It is visible to the program (`0x55` → `0xcc` through
  `/proc/<pid>/mem`), and continuing past it needs the remove/step/re-insert dance, or GDB's
  displaced stepping, which runs a copy of the instruction in `_start`.
- **Stopping is expensive, running is free.** A hardware watchpoint costs nothing until it fires.
  Each stop costs 2-35 µs of CPU here (≈29 µs per single step, inflated by the VM), and a GDB
  conditional breakpoint costs ~160 µs per hit: 20,000x a 7.6 ns function call.
- **Debug info is a set of compressed programs.** The line table is byte-code for a state
  machine, CFI is byte-code for building a table, and variable locations are byte-code for a stack
  machine. At `-O2`, Lua carries 4.5x more debug info than code.
- **"Optimized out" is a statement of fact, not a bug.** At `-O2`, 91.5% of Lua's variables
  have location lists and 5.3% have no location at all. Yet DWARF can describe values that exist
  nowhere (`DW_OP_stack_value`, `DW_OP_entry_value`).
- **Unwinding without frame pointers relies on tables written for C++ exceptions.**
  `.eh_frame` is loaded and survives `strip`, so even stripped binaries can be unwound.
- **Replaying needs a deterministic clock.** rr counts retired conditional branches, so it needs
  a real (or virtualized) PMU.

## Where to start reading

1. `man 2 ptrace`, then `kernel/ptrace.c`: `ptrace_attach` (`:434`), `ptrace_resume` (`:849`),
   `ptrace_request` (`:1162`); `kernel/signal.c`: `ptrace_stop` (`:2427`).
2. `arch/x86/kernel/traps.c`: `exc_int3` (`:1004`) and `exc_debug_user` (`:1295`), then
   `arch/x86/kernel/step.c` (244 lines, all of single-stepping).
3. `arch/x86/kernel/ptrace.c:465-730` (debug registers through perf events), then
   `arch/x86/kernel/hw_breakpoint.c`: `arch_install_hw_breakpoint` (`:97`),
   `hw_breakpoint_handler` (`:511`).
4. Delve `pkg/proc/native/threads.go:35` `stepInstruction` and `proc.go:184` `WriteBreakpoint`
   (the simplest real breakpoint code), `amd64util/debugregs.go` (DR7 encoding).
5. DWARF 5 §6.2 (line table, pages 148-170), then Delve `pkg/dwarf/line/state_machine.go`.
6. DWARF 5 §2.5-2.6 (expressions and location lists), then Delve `pkg/dwarf/op/op.go`, and GDB
   `dwarf2/loc.c`: `dwarf2_find_location_expression` (`:366`), `dwarf2_evaluate_loc_desc_full` (`:1481`).
7. DWARF 5 §6.4 (CFI), then Delve `pkg/dwarf/frame/table.go` and `pkg/proc/stack.go:705`.
8. GDB `infrun.c` around `:1457-1850` (step-over queue, displaced stepping) and `breakpoint.c`
   `breakpoints_should_be_inserted_now` (`:853`).
9. rr: the arXiv paper 1705.05937, then the `pmu_configs` table in `src/PerfCounters.cc:226` and
   the skid comment in `src/ReplaySession.cc:463`.

---

[← 53. Linkers and loaders](53-linkers-loaders.md) · [Index](README.md) · [55. Fuzzers and sanitizers →](55-fuzzers-sanitizers.md)

# Terminals, pseudo-terminals and shells: from a key press to a process, and from bytes to pixels

Sources read: the Linux kernel tty layer in `torvalds/linux` at `6628e7d` (2026-11-01, "Linux 7.4-rc1"):
`drivers/tty/n_tty.c` (the line discipline), `tty_io.c`, `pty.c`, `tty_jobctrl.c`, `tty_buffer.c`,
`include/uapi/asm-generic/termbits*.h`. Bash from the GNU savannah repo at `9c46586` (2026-09-15, bash
5.3 patch 20): `jobs.c`, `execute_cmd.c`. The `vte` crate (`alacritty/vte` at `89c9c22`, 2026-10-25,
v0.15.0): `src/lib.rs`. Alacritty at `aecf0f6` (2026-11-02, 0.26.1-dev): `alacritty_terminal/src/{event_loop.rs,
term/mod.rs, term/cell.rs, grid/storage.rs}` and `alacritty/src/{renderer/text/atlas.rs, renderer/text/glsl3.rs,
event.rs, display/mod.rs}`. Ghostty at `c7f68a7` (2026-11-03): `src/terminal/{Parser.zig, parse_table.zig,
page.zig, PageList.zig, stream.zig, compress.zig}`.
Specs and docs: ECMA-48 5th edition (1991), *Control Functions for Coded Character Sets* (the standard
for CSI, SGR and friends); DEC's VT100 User Guide (EK-VT100-UG, 1978) as hosted on vt100.net; Paul Flo
Williams, *A parser for DEC's ANSI-compatible video terminals* (vt100.net/emu/dec_ansi_parser), which I
read for this note; xterm's *ctlseqs* (Thomas Dickey) for the private modes (1049, 2004, 1000/1006). Claims
about xterm modes and about history come from those documents and from memory, not from code I ran.
Experiments ran on the VM's **Linux 6.1.158** kernel (the source I read is 7.4-rc1; the code paths I
cite exist in both, but line numbers are for 7.4-rc1), **bash 5.2.15** (older than the 5.3 source),
Python 3.11.6 (`pty`, `termios`, `fcntl`), strace 6.1, util-linux `script` 2.38.1, tmux 3.3a, vim, less,
gcc 12.2 for a small C benchmark, and `perf` with software events only. The machine is a 1-vCPU
Firecracker VM shared with other workloads. During the perf run a neighbour's fuzzer took 37% of the CPU
samples, so throughput numbers are medians of 5 interleaved runs and still noisy. I did not build
Alacritty, Ghostty or the `vte` crate (no Rust toolchain on the VM, and it would be heavy); the
emulator sections are source reading, plus tmux as a terminal emulator I could run headless.

## What it is

When you type in a terminal window, three separate programs and one kernel subsystem take part:

- The **terminal emulator** (Alacritty, Ghostty, xterm, iTerm2, the VS Code panel) is an ordinary
  GUI program. It turns key presses into bytes, and turns the bytes it reads back into a grid of
  characters that it draws on screen.
- The **pseudo-terminal (pty)** is a kernel object with two ends. The emulator holds the **master**
  end. The shell and its children hold the **slave** end, which looks exactly like an old serial
  terminal (`/dev/pts/3`). Bytes written to one end come out of the other.
- Between the two ends sits the **line discipline** (`n_tty`), a piece of kernel code that does line
  editing (backspace), echo, newline translation, and turns `^C` into a signal. This is the "cooked
  mode" that every program gets unless it asks for raw mode.
- The **shell** (bash) reads command lines, forks and execs programs, puts each pipeline into its own
  **process group**, and tells the terminal which group is in the **foreground**. That is job control:
  `^Z`, `fg`, `bg`.

Analogy: the pty is a telephone line, the line discipline is an operator on the line who can edit
what you say and hang up on people, the shell is a receptionist who decides who gets the phone, and
the emulator is the phone itself, with a screen.

All of this exists because the original "terminal" was a **teletype**: an electric typewriter
connected to the computer by a serial line. Unix's `tty` is short for teletype.

| Era | Device | What it added (from DEC docs and ECMA-48, plus memory for dates) |
|---|---|---|
| 1960s | Teletype Model 33 ASR, ~10 characters/s | paper output; CR and LF are separate motions of the print head, which is why `\r\n` still exists |
| 1970s | "Glass teletypes", then smart video terminals | a cursor you can move; each vendor had its own control codes |
| 1976 / 1979 | ECMA-48 1st edition, ANSI X3.64 | one standard syntax: `ESC [` params final byte |
| 1978 | DEC VT100 | the first very popular terminal to follow X3.64; its dialect is still the baseline |
| 1984+ | xterm and other emulators | a program pretends to be a VT100/VT220 and adds private modes (mouse, alternate screen, 256 colours) |
| 1980s Unix | BSD and System V ptys | a fake serial line, so `telnet`, `script`, and emulators can host a shell |
| 2010s+ | GPU emulators (Alacritty 2017, Ghostty 2024) | glyph atlases on the GPU, damage tracking, very fast parsers |

```mermaid
flowchart TB
    subgraph user ["User space: terminal emulator"]
      direction LR
      kb["Keyboard"] --> emu["Emulator:<br/>key to bytes"]
      p["VT parser<br/>Williams state machine"] --> g["grid + scrollback<br/>cells, damage"]
      g --> r["renderer<br/>GPU glyph atlas"] --> px["pixels"]
    end
    subgraph kernel ["Linux kernel"]
      direction LR
      m["pty master<br/>/dev/ptmx fd"] --> fb["flip buffer<br/>tty_buffer.c"]
      fb -- "kworker:<br/>flush_to_ldisc" --> ld["line discipline n_tty<br/>echo, ^C to SIGINT,<br/>line editing"]
      ld --> s["pty slave<br/>/dev/pts/N"]
    end
    emu -- "write(master)" --> m
    s -- "read(0), write(1)" --> sh["shell and its jobs<br/>bash, vim, cat"]
    sh -- "output: LF becomes CR LF<br/>(ONLCR), then to master" --> m
    m -- "read(master)" --> p
```

The note follows a byte in both directions. Sections 1–3 are the kernel side (pty, line discipline,
sessions). Section 4 is the shell. Sections 5–7 are the emulator (escape sequences, parser, grid and
renderer). Section 8 measures speed. Processes, syscalls and signals in general are in
[14-linux-kernel.md](14-linux-kernel.md). PID namespaces, and why PID 1 in a container ignores
signals it has no handler for, are in [15-containers.md](15-containers.md). How a glyph becomes
pixels (font rasterisation, shaping) belongs to [74-text-rendering.md](74-text-rendering.md).

## 1. The pty pair: two ends of one fake serial line

A process gets a pty by opening `/dev/ptmx`. `ptmx_open` (`drivers/tty/pty.c:764`) picks a free
index from the devpts filesystem, allocates **two** `tty_struct`s (master and slave) that point at
each other through `tty->link`, creates `/dev/pts/<index>`, and returns the master fd. The slave is
locked (`TTY_PTY_LOCK`) until the caller runs `unlockpt` (`TIOCSPTLCK`). In C this is
`posix_openpt` + `grantpt` + `unlockpt` + `open(ptsname(m))`. Python's `pty.fork()` also does
`setsid()` and makes the slave the child's controlling terminal (section 3).

The two ends are not symmetric:

- The master's default termios is all zeros (`unix98_pty_init`, `pty.c:871-877`: `c_iflag = 0`,
  `c_oflag = 0`, `c_lflag = 0`). It is a raw byte pipe.
- The slave gets the standard "cooked" settings (`tty_std_termios`): `ICRNL IXON` on input,
  `OPOST ONLCR` on output, `ISIG ICANON ECHO ...` locally. `stty -a` inside a pty on this VM shows
  exactly that, with `intr = ^C; quit = ^\; erase = ^?; kill = ^U; eof = ^D; susp = ^Z`.

Moving bytes is short. `pty_write` (`pty.c:109`) is the "hardware" of the slave: whatever the line
discipline on one side wants to send, it pushes straight into the other side's input queue:

```c
static ssize_t pty_write(struct tty_struct *tty, const u8 *buf, size_t c)
{
	struct tty_struct *to = tty->link;
	if (tty->flow.stopped || !c)
		return 0;
	return tty_insert_flip_string_and_push_buffer(to->port, buf, c);
}
```

`tty_insert_flip_string_and_push_buffer` (`tty_buffer.c:558`) copies into a **flip buffer** (a chain
of chunks, capped at `TTYB_DEFAULT_MEM_LIMIT` = 640 KiB per port, `tty_buffer.c:31`) and queues a
work item. A **kernel worker thread** (kworker) later runs `flush_to_ldisc` (`tty_buffer.c:469`),
which hands the bytes to the other side's line discipline. So every byte crosses a thread boundary
inside the kernel. Section 8 measures what that costs.

Each write is also split into chunks of **2,048 bytes** (`iterate_tty_write`, `tty_io.c:977`), "because
the NTTY layer has problems with bigger chunks", and the n_tty read buffer is only **4,096 bytes**
(`N_TTY_BUF_SIZE`, `n_tty.c:59`). Those two constants explain why reads from a pty come back in
≤ 4 KiB pieces, while a pipe returns 64 KiB.

Closing the master **hangs up** the slave: `pty_close` (`pty.c:47`) calls `tty_vhangup(tty->link)`.
The session leader gets SIGHUP (section 3), and any input not yet read is thrown away. I saw that
throw-away in the throughput test: when the writer closed the master right after its last write, the
slave-side reader lost 13–18 KB of the 100 MB.

## 2. The line discipline: cooked mode, raw mode, echo, and ^C

The line discipline is the code between the flip buffer and `read()`. For each incoming byte,
`n_tty_receive_buf_standard` (`n_tty.c:1547`) checks a 256-bit bitmap, `char_map`. Bytes that are
not special go to `n_tty_receive_char` (echo it, queue it). Special bytes go to
`n_tty_receive_char_special` (`n_tty.c:1330`). `n_tty_set_termios` (`n_tty.c:1774`) rebuilds the
bitmap whenever termios changes: `\r` if `ICRNL`; ERASE, KILL, EOF, `\n`, EOL if `ICANON`; START/STOP
if `IXON`; INTR, QUIT, SUSP if `ISIG`. If none of these flags are set, the discipline marks itself
`raw`, or even `real_raw`, and the per-byte loop is replaced by one `memcpy`
(`n_tty_receive_buf_real_raw`, `n_tty.c:1498`).

The signal keys are handled right in that function, before the program sees anything:

```c
	if (L_ISIG(tty)) {
		if (c == INTR_CHAR(tty)) {
			n_tty_receive_signal_char(tty, SIGINT, c);
			return;
		} else if (c == QUIT_CHAR(tty)) {
			n_tty_receive_signal_char(tty, SIGQUIT, c);
		...  SUSP_CHAR -> SIGTSTP
```

`n_tty_receive_signal_char` (`:1182`) calls `isig` (`:1067`). That sends the signal to the
**foreground process group** of the terminal with `kill_pgrp(tty_pgrp, sig, 1)` (`__isig`, `:1044`),
flushes the input and output queues unless `NOFLSH` is set, and echoes `^C`. The byte `0x03` is
never queued, so no program ever `read()`s it.

In canonical mode (`ICANON`) the reader only wakes when a line is complete.
`n_tty_receive_handle_newline` (`:1234`) sets a bit in `read_flags` at the newline position and
publishes `canon_head`. `canon_copy_from_read_buf` (`:1991`) returns at most **one line per
`read()`**, by searching for the next set bit. `^D` (EOF) is stored as a line end with the special
value `__DISABLED_CHAR` (`:1296`). It is stripped on read, so `^D` on an empty line makes `read()`
return 0, which programs take as end of file.

| termios flag | Where | Effect | Code |
|---|---|---|---|
| `ICANON` | `c_lflag` | line buffering, ERASE/KILL/WERASE editing, EOF | `n_tty_receive_char_canon` `:1245` |
| `ECHO`, `ECHOE`, `ECHOCTL` | `c_lflag` | echo input; erase as `\b \b`; show `^C` | `echo_char`, `eraser` `:925` |
| `ISIG` | `c_lflag` | INTR/QUIT/SUSP become SIGINT/SIGQUIT/SIGTSTP | `:1338-1349` |
| `ICRNL` | `c_iflag` | input `\r` becomes `\n` (the Enter key sends `\r`) | `:1359` |
| `IXON` | `c_iflag` | `^S`/`^Q` stop and start output | `n_tty_receive_char_flow_ctrl` |
| `OPOST` + `ONLCR` | `c_oflag` | output `\n` becomes `\r\n` | `process_output_block` `:506` |
| `TOSTOP` | `c_lflag` | background writes get SIGTTOU | `n_tty_write` `:2335` |

### Experiment: the same keys in cooked and raw mode

`ex1_cooked_raw.py` calls `pty.fork()`. The child is a Python program that installs handlers for
SIGINT and SIGTSTP. It then loops on `os.read(0, 100)` and prints what each read returned. In "raw"
mode it first calls `tty.setraw(0)` (which clears ICANON, ECHO, ISIG, ICRNL, OPOST, ...). The parent
writes keys to the master and reads back everything the master produces. Output, verbatim:

```
=== mode=cooked
  sent b'ab'        (partial line) -> master read b'ab'
  sent b'\x7f'      (DEL erases b) -> master read b'\x08 \x08'
  sent b'c\r'       (finish line) -> master read b"c\r\n<read b'ac\\n'>\r\n"
  sent b'\x03'      (^C) -> master read b'^C<child got SIGINT>\r\n'
  sent b'\x1a'      (^Z) -> master read b'^Z<child got SIGTSTP>\r\n'
  sent b'\x04'      (^D at line start) -> master read b"<read b''>\r\n"
=== mode=raw
  sent b'ab'        (partial) -> master read b"<read b'ab'>\n"
  sent b'\x7f'      (DEL) -> master read b"<read b'\\x7f'>\n"
  sent b'c\r'       (CR) -> master read b"<read b'c\\r'>\n"
  sent b'\x03'      (^C) -> master read b"<read b'\\x03'>\n"
  sent b'\x1a'      (^Z) -> master read b"<read b'\\x1a'>\n"
  sent b'\x04'      (^D) -> master read b"<read b'\\x04'>\n"
```

What each line shows:

- **Echo is the kernel's job.** In cooked mode, `ab` comes back on the master before the child has
  read anything. The child is still blocked in `read()`, because the line is not finished.
- **DEL is line editing.** The kernel echoes `\b \b` (back, space, back) and removes `b` from the
  queue. The child later reads `ac\n`, not `ab\x7fc\n`.
- **Translation in both directions.** The `\r` typed by "Enter" reached the child as `\n` (`ICRNL`).
  The child's `\n` reached the master as `\r\n` (`ONLCR`). In raw mode both stay as they are: the
  child reads `c\r`, and its output ends in a bare `\n`.
- **`^C` is delivered by the kernel, not by the program.** In cooked mode the child never reads
  `0x03`. A signal arrives instead, and the kernel echoes `^C`. In raw mode the same byte is plain
  data. That is how vim, emacs and ssh get `^C` as a key.
- **`^D` is not a character in cooked mode.** It ends the line. On an empty line, `read()` returns 0
  bytes, which programs treat as end of file.

A pitfall I hit: the first run of the job-control experiment (section 4) showed `^C` doing
nothing. The VM's tool shell starts commands with **SIGINT and SIGQUIT ignored**
(`SigIgn: 0000000000000006` in `/proc/self/status`). An ignored disposition **survives `exec`**, and
bash records a signal that was ignored when it started as `SIG_HARD_IGNORE` (`trap.c:63`,
`:136-146`) and does not reset it for children. So `sleep` inherited SIG_IGN, and the kernel's SIGINT was thrown away. The same
thing happens to background jobs started by a non-interactive `sh` (`cmd &`), and to processes under
`nohup` (for SIGHUP). After I reset both signals to SIG_DFL in the harness, `^C` worked.

```mermaid
sequenceDiagram
    participant E as Emulator (master fd)
    participant W as kworker (flush_to_ldisc)
    participant L as n_tty on slave
    participant F as Foreground pgrp
    participant B as Background pgrp
    E->>W: write(master, "a"): pty_write queues work
    W->>L: n_tty_receive_buf: 'a' is not in char_map
    L-->>E: echo "a" via pty_write back to the master
    L->>L: put_tty_queue('a'), no wakeup (ICANON, no newline yet)
    E->>W: write(master, 0x03)
    W->>L: char_map hit: INTR_CHAR and ISIG
    L->>F: isig: kill_pgrp(SIGINT), flush queues
    L-->>E: echo "^C"
    Note over B: not signalled: only tty->ctrl.pgrp gets it
```

## 3. Sessions, process groups and the controlling terminal

Unix groups processes at two levels:

- A **process group** (pgrp) is a job: all processes of one pipeline. Signals from the keyboard
  go to a whole group. Its id is the pid of its first member.
- A **session** is everything started from one login or one terminal window. Its **session
  leader** (usually the shell) called `setsid()`. A session has at most one **controlling
  terminal**, and the terminal records one **foreground process group** (`tty->ctrl.pgrp`, read and
  written with `tcgetpgrp`/`tcsetpgrp`, which are the `TIOCGPGRP`/`TIOCSPGRP` ioctls).

The kernel rules that follow from this, with their code:

| Rule | Code |
|---|---|
| A session leader without a tty gets one by opening a tty without `O_NOCTTY`, or with `TIOCSCTTY` | `tty_open_proc_set_tty` `tty_jobctrl.c:132`, `tiocsctty` `:365` |
| `tcsetpgrp` only accepts a pgrp in the caller's own session (`-EPERM` otherwise) | `tiocspgrp` `:493` |
| Keyboard signals (^C ^\ ^Z) go to the foreground pgrp only | `__isig` `n_tty.c:1044` |
| A background process that reads the tty gets **SIGTTIN** and stops (or `EIO` if it ignores it or its group is orphaned) | `job_control` `n_tty.c:2090` → `__tty_check_change` `tty_jobctrl.c:33` |
| A background process that writes with `TOSTOP` set, or changes termios, or calls `tcsetpgrp`, gets **SIGTTOU** | `tty_check_change` `:69` |
| Window size change: SIGWINCH to the foreground pgrp | `tty_do_resize` `tty_io.c:2299`, `pty_resize` `pty.c:279` |
| Hangup: SIGHUP + SIGCONT to the session leader, SIGHUP to the foreground pgrp | `tty_signal_session_leader` `tty_jobctrl.c:196`, `__tty_hangup` `tty_io.c:568` |

The `tcsetpgrp` rule has a twist. `tiocspgrp` first calls `tty_check_change`, so a shell that is in
the background when it calls `tcsetpgrp` would itself get SIGTTOU. Job-control shells therefore ignore
SIGTTOU (bash: `initialize_job_signals`, `jobs.c:4949`) or block it around the call (`give_terminal_to`, `jobs.c:4998`).
When SIGTTOU is ignored, `__tty_check_change` lets the call through (`is_ignored(sig)` returns 0 for
SIGTTOU).

```mermaid
flowchart LR
    subgraph sess ["Session 347171: leader bash, controlling tty /dev/pts/N"]
      direction TB
      g1["pgrp 347171<br/>bash"]
      g2["pgrp 347184<br/>sleep 100, cat<br/>(the pipeline)"]
      g3["pgrp 348504<br/>cat & (background)"]
    end
    t["tty_struct for /dev/pts/N<br/>ctrl.session = 347171<br/>ctrl.pgrp = 347184<br/>(the foreground group)"]
    g1 -- "tcsetpgrp<br/>(ioctl TIOCSPGRP)" --> t
    t -- "keyboard signals<br/>and SIGWINCH" --> g2
    g3 -. "read() gives SIGTTIN,<br/>the job stops" .-> t
```

### Experiment: SIGWINCH and SIGHUP

`ex6_winch.py`: the child (session leader, foreground) forks a grandchild that calls `setpgid(0,0)`,
which makes it a background group. Both install handlers for SIGWINCH and SIGHUP. The parent calls
`TIOCSWINSZ` on the **master** three times, then closes the master.

| Action by the "emulator" | Foreground leader | Background pgrp |
|---|---|---|
| `TIOCSWINSZ` 40x120 | SIGWINCH after 166 µs; `TIOCGWINSZ` already says (40, 120) | nothing |
| `TIOCSWINSZ` 40x120 again (same size) | **no signal** (`memcmp` check in `pty_resize`, `pty.c:286`) | nothing |
| `TIOCSWINSZ` 50x132 | SIGWINCH after 89 µs | nothing |
| `close(master)` | SIGHUP after 300 µs | **nothing: it kept running, with no tty** |

The latencies include Python's signal-handler delay, so they are upper bounds. The last row
matters. The kernel only sends SIGHUP to the session leader and the *foreground* group. A
background job survives the window closing, unless the shell forwards the hangup itself. Bash does
this in `hangup_all_jobs` (`jobs.c:1783`: `killpg(pgrp, SIGHUP)`, plus SIGCONT if the job is
stopped) when it receives SIGHUP. That is also why `disown` and `nohup` exist. I killed the leftover
process by its pid.

## 4. How bash runs `sleep 100 | cat`, and what ^Z and fg do

Pipelines start in `execute_pipeline` (`execute_cmd.c:2620`). For each `|` it calls `pipe()`
(`:2645`). For each command it calls `make_child` (`jobs.c:2265`), which forks. Both the parent and
the child then put the child into the pipeline's group. The comment cites POSIX's rationale: doing it
in both closes a race.

```c
/* in the child (jobs.c:2390) */
if ((flags & FORK_NOJOB) == 0 && setpgid (mypid, pipeline_pgrp) < 0) ...
if ((flags & FORK_NOTERM) == 0 && async_p == 0 && pipeline_pgrp != shell_pgrp ...)
    give_terminal_to (pipeline_pgrp, 0);           /* tcsetpgrp */
/* in the parent (jobs.c:2455) */
if ((flags & FORK_NOJOB) == 0)
    setpgid (pid, pipeline_pgrp);
```

The parent then waits with `waitpid(-1, ..., WUNTRACED|WCONTINUED)` (`waitchld`, `jobs.c:4057`).
`WUNTRACED` makes it also wake up when a child *stops*, not just when it exits. When the job stops
or ends, bash calls `give_terminal_to(shell_pgrp)` to take the terminal back. It also restores its
saved termios (`set_tty_state`, `jobs.c:2655`), so a stopped vim does not leave the terminal in raw
mode. `fg` is `start_job` (`jobs.c:3826`): give the terminal to the job, then
`killpg(pgrp, SIGCONT)` (`:3928`).

### Experiment: strace an interactive bash in a pty

`ex2_jobctl.py` runs `strace -D -f -e trace=setpgid,ioctl,kill,clone,execve,wait4 bash --norc -i`
in a pty. `-D` keeps bash's pid and its role as session leader. The script types `sleep 100 | cat`,
`^Z`, `fg`, `^C`, `cat &`, `kill -9 %1`, `exit`, and runs `ps -o pid,pgid,sid,tpgid,stat -g <sid>` in
between. Trace lines (repetitive `TCGETS`/`TIOCGWINSZ` lines dropped; times are the microsecond
fraction of `strace -tt`):

```
348343 .343824 clone(...) = 348407                          # fork sleep
348343 .343946 setpgid(348407, 348407) = 0                  # parent: new group = sleep's pid
348343 .343998 clone(...) = 348408                          # fork cat
348343 .344069 setpgid(348408, 348407) = 0                  # cat joins sleep's group
348343 .344126 ioctl(255, TIOCSPGRP, [348407]) = 0          # parent hands the terminal over
348408 .347607 setpgid(348408, 348407) = 0                  # child does the same (race-proofing)
348408 .347647 ioctl(255, TIOCSPGRP, [348407]) = 0
348408 .347943 execve("/usr/bin/cat", ...)
348407 .349003 execve("/usr/bin/sleep", ...)
           --- user types ^Z ---
348408 .867904 --- SIGTSTP {si_code=SI_KERNEL} ---         # sent by n_tty, not by bash
348407 .867931 --- SIGTSTP {si_code=SI_KERNEL} ---
348343 .867948 wait4(-1, [WIFSTOPPED, SIGTSTP], WSTOPPED|WCONTINUED) = 348407
348343 .868037 ioctl(255, TIOCSPGRP, [348343]) = 0          # bash takes the terminal back
           --- user types fg ---
348343 .892832 ioctl(255, TIOCSPGRP, [348407]) = 0
348343 .892846 kill(-348407, SIGCONT) = 0                   # negative pid = whole group
           --- user types ^C ---
348408 .894354 --- SIGINT {si_code=SI_KERNEL} ---
348408 .894569 +++ killed by SIGINT +++
348343 .894705 ioctl(255, TIOCSPGRP, [348343]) = 0
           --- user types: cat & ---
348504 .920016 execve("/usr/bin/cat", ...)
348504 .924447 --- SIGTTIN {si_code=SI_KERNEL} ---         # background read of the tty
348504 .924469 --- stopped by SIGTTIN ---
```

`ps` at three moments (the `strace` process omitted):

| Moment | bash `STAT` | sleep/cat `PGID` | `TPGID` (foreground group) | sleep/cat `STAT` |
|---|---|---|---|---|
| pipeline running | `Ss` | 347184 (= sleep's pid) | 347184 | `S+` (`+` = in foreground) |
| after ^Z | `Ss+` | 347184 | 347171 (bash) | `T` (stopped; `t` under strace) |
| `cat &` | `Ss+` | cat: 348504 | bash's | `T` (stopped by SIGTTIN) |

What the trace shows:

- **fd 255** is bash's own copy of the terminal (`initialize_job_control` opens `/dev/tty` and moves
  it to a high fd, `jobs.c:4763-4772`). It keeps fds 0–2 free for redirections.
- **Readline uses non-canonical mode.** Between commands bash sets `c_lflag` without `ICANON` and
  `ECHO` (`TCSETSW`). It does its own line editing, history and echo in user space, and restores
  cooked mode before running a command.
- From `fork` to the terminal being handed over takes 0.3 ms in the parent. The children repeat
  `setpgid` and `tcsetpgrp` about 4 ms later (the delay includes strace's overhead).
- `^C` → kernel SIGINT → process dead → bash has the terminal back: 0.35 ms.
- The `kill -9 %1` became `kill(-348504, SIGKILL)`. Job specs are process groups.

The strace `-e signal=` filter also shows `si_code=SI_KERNEL` for SIGINT, SIGTSTP and SIGTTIN, while
the SIGCONT from `fg` has `si_code=SI_USER, si_pid=<bash>`. So the keyboard signals came from the
line discipline, not from the shell.

The same run as a diagram (pids shortened to their last three digits):

```mermaid
sequenceDiagram
    participant T as tty (n_tty)
    participant B as bash (pgrp 343)
    participant S as sleep (pgrp 407)
    participant C as cat (pgrp 407)
    B->>S: fork, setpgid(407, 407)
    B->>C: fork, setpgid(408, 407)
    B->>T: TIOCSPGRP 407
    B->>B: wait4(-1, WUNTRACED)
    Note over T: user presses ^Z
    T->>S: SIGTSTP (SI_KERNEL)
    T->>C: SIGTSTP (SI_KERNEL)
    S-->>B: wait4: WIFSTOPPED
    B->>T: TIOCSPGRP 343 (take terminal back), restore termios
    Note over B: user types fg
    B->>T: TIOCSPGRP 407
    B->>S: kill(-407, SIGCONT)
    Note over T: user presses ^C
    T->>S: SIGINT, killed
    T->>C: SIGINT, killed
    B->>T: TIOCSPGRP 343
```

## 5. Escape sequences: what programs actually send

Everything an emulator shows is in-band: text and commands share one byte stream. ECMA-48 defines
the grammar:

- **C0 controls** 0x00–0x1F: `BEL` 0x07, `BS` 0x08, `HT` 0x09, `LF` 0x0A, `CR` 0x0D, `ESC` 0x1B.
- **CSI** (Control Sequence Introducer) is `ESC [` (or the 8-bit byte 0x9B). It is followed by
  *parameter bytes* 0x30–0x3F (digits, `;`, and the private markers `< = > ?`), then *intermediate
  bytes* 0x20–0x2F, then one *final byte* 0x40–0x7E that names the function. Example: `ESC [ 2 ; 5 H`
  = CUP (cursor position) to row 2, column 5.
- **OSC** (Operating System Command), `ESC ]` ... ended by ST (`ESC \`) or, in xterm's extension,
  by `BEL`. Used for the window title (`OSC 0`), hyperlinks (`OSC 8`), and colour queries (`OSC 10/11`).
- **DCS**, **SOS**, **PM**, **APC**: other string types (`ESC P`, `ESC X`, `ESC ^`, `ESC _`). Sixel
  graphics and the kitty graphics protocol use them.
- **SGR** (Select Graphic Rendition) is `CSI ... m`: `0` reset, `1` bold, `4` underline, `7`
  reverse, `30–37`/`90–97` foreground colours, `38;5;n` for a 256-colour palette, and `38;2;r;g;b`
  for 24-bit colour. ECMA-48 and ITU T.416 separate the sub-parameters with `:`. Most programs send
  `;`, so parsers accept both.
- **DEC private modes** `CSI ? n h` (set) / `l` (reset): `?25` cursor visible, `?1049` alternate
  screen with saved cursor, `?2004` bracketed paste, `?1000`/`?1002`/`?1006` mouse reporting, `?1004`
  focus events, `?1` application cursor keys. These come from DEC and xterm, not from ECMA-48.

Programs do not hard-code these bytes. They look them up in **terminfo** by `$TERM`. From
`infocmp xterm-256color` on the VM: `smcup=\E[?1049h\E[22;0;0t`, `rmcup=\E[?1049l\E[23;0;0t`,
`cup=\E[%i%p1%d;%p2%dH`, `el=\E[K`, `civis=\E[?25l`, `smkx=\E[?1h\E=`.

### Experiment: capture and annotate

`capture.py` runs a command in a 24x80 pty with `TERM=xterm-256color`, types keys after a delay, and
saves every byte the program wrote. The same job can be done with `script -q -c cmd log`.

`ls --color=always demo` (101 bytes):

```
archive.tar.gz  file.txt  \e[0m\e[01;36mlink\e[0m  numbers.txt  \e[01;32mrun.sh\e[0m  \e[01;34msubdir\e[0m\r\n
                          SGR reset, then bold(1)+cyan(36) for a symlink; green(32)=executable; blue(34)=dir
```

`less numbers.txt`, then `q` (164 bytes in total):

```
\e[?1049h          smcup: save cursor, switch to the ALTERNATE screen (empty, no scrollback)
\e[22;0;0t         xterm window op: push the window title on a stack
\e[?1h \e=         smkx: arrow keys send ESC O A instead of ESC [ A ("application" mode)
\r1\r\n2\r\n ... 23\r\n
\e[7mdemo/numbers.txt\e[27m\e[K    reverse video prompt line, erase to end of line
\r\e[K             (after q) clear the prompt
\e[?1l \e>         rmkx
\e[?1049l          rmcup: back to the MAIN screen, restore cursor: the shell output is untouched
\e[23;0;0t         pop the title
```

`vim -u NONE -N file`, then `:q!` (2,283 bytes, 73 CSI sequences, 2 OSC): it starts with
`\e[?1049h`, `\e[?2004h` (bracketed paste: pasted text arrives wrapped in `\e[200~` ... `\e[201~`, so
an editor can tell typing from pasting, and a shell won't run pasted newlines), `\e[?1004h` (focus
events), and `\e[1;24r` (scroll region = rows 1–24). Then it **asks the terminal questions**:
`\e[6n` (where is the cursor?), `\e[>c` (secondary device attributes: which terminal are you?),
`\e]10;?\a` and `\e]11;?\a` (what are your foreground and background colours?). My capture script
never answered, so vim waited and went on with defaults. The replies would travel back up the
*input* side, as if the user had typed them. With `-c 'set mouse=a'` the capture also contains
`\e[?1006;1000h` and `\e[?1002h`: report button presses and drags, in SGR encoding
(`\e[<0;12;5M`). With 1006, coordinates are no longer limited to 223 columns.

`printf` with an OSC 8 hyperlink and 24-bit colour:
`\e[1;31mred bold\e[0m \e[38;2;255;128;0mtruecolor\e[0m ... \e]0;my title\a\e]8;;https://example.com\e\\link\e]8;;\e\\`.

## 6. The parser: Paul Williams' state machine

A terminal must parse a byte stream that can be cut at any point, contain garbage, or contain
sequences it doesn't know. Paul Williams worked out DEC's actual behaviour and wrote it down as one
state machine with **14 states** and a fixed action for **every** byte in every state. The states are
ground, escape, escape intermediate, csi entry/param/intermediate/ignore, dcs
entry/param/intermediate/passthrough/ignore, osc string, sos/pm/apc string. The actions are print,
execute, clear, collect, param, esc_dispatch, csi_dispatch, hook/put/unhook, osc_start/put/end.
Some transitions apply in **every** state ("anywhere"): CAN (0x18) and SUB (0x1A) abort, ESC restarts
(and `clear`s, so `CSI 3 ; 1 CSI 2 J` is handled), and C1 controls execute. Only 16 parameters are
kept, and `:` or a misplaced private marker sends the sequence to *ignore*, not to the screen.

Both emulators I read implement this machine exactly, with the same 14 states:

- **vte** (Alacritty) cites the page in its docs (`src/lib.rs:3`, `:28`) and has the same 14 states in
  `enum State` (`:740`). Its `advance` (`:111`) loops over the input. In ground state,
  `advance_ground` (`:599`) uses `memchr::memchr(0x1B, bytes)` (SIMD) to find the next ESC, then
  validates the whole run with `str::from_utf8` and hands it over in one call. Plain text never goes
  through the per-byte state machine. Limits: `MAX_INTERMEDIATES = 2`, `MAX_OSC_PARAMS = 16`,
  `MAX_OSC_RAW = 1024` (`:46-48`). Differences from Williams listed in the docs: UTF-8 input, OSC
  ended by BEL, 7-bit only.
- **Ghostty** says the same (`Parser.zig:1-4`). Its transition table is generated at compile time
  from the diagram (`parse_table.zig`, `table[byte][state]`). The table accepts `:` in `csi_param`
  "since the SGR command accepts colon". `Parser.next` (`:257`) returns up to three actions per
  byte, `[exit, transition, entry]`, in the order Williams specifies. `stream.zig:899-903` also has a
  SIMD fast path: `utf8DecodeUntilControlSeq` decodes UTF-8 until the next control byte.

```mermaid
stateDiagram-v2
    [*] --> ground
    ground --> ground: 20-7F print, C0 execute
    ground --> escape: 1B
    escape --> csi_entry: 5B "["
    escape --> osc_string: 5D "]"
    escape --> sos_pm_apc_dcs: 50 58 5E 5F
    escape --> esc_intermediate: 20-2F collect
    escape --> ground: 30-7E esc_dispatch
    esc_intermediate --> ground: 30-7E esc_dispatch
    csi_entry --> csi_param: 30-3B param, 3C-3F collect
    csi_entry --> ground: 40-7E csi_dispatch
    csi_param --> csi_param: 30-39 3B param
    csi_param --> csi_ignore: 3C-3F misplaced marker
    csi_param --> csi_intermediate: 20-2F collect
    csi_param --> ground: 40-7E csi_dispatch
    csi_intermediate --> ground: 40-7E csi_dispatch
    csi_intermediate --> csi_ignore: 30-3F
    csi_ignore --> ground: 40-7E (no dispatch)
    osc_string --> ground: 07 or ST, osc_end
    sos_pm_apc_dcs --> ground: ST
    note right of ground
      anywhere: 18 and 1A go to ground,
      1B goes to escape with clear
    end note
```

### Experiment: a 105-line VT parser in Python

`vt.py` implements a subset of this state machine (no DCS hook, no C1 controls, no charsets) plus a
`Screen` with a cell grid, SGR attributes per cell, scrollback, the alternate screen, wide
characters, and a set of dirty rows. The core loop, shortened:

```python
for b in data:
    if b in (0x18, 0x1A): state = "ground"; continue           # anywhere: CAN/SUB
    if b == 0x1B and state != "osc": state = "escape"; clear(); continue
    if state == "ground":
        if b < 0x20: screen.execute(b)                          # CR, LF, BS, HT
        else: screen.put(decode_utf8(b))
    elif state == "escape":
        if b == 0x5B: state = "csi_entry"
        elif b == 0x5D: state = "osc"
        elif b in (0x50, 0x58, 0x5E, 0x5F): state = "string"    # DCS/SOS/PM/APC: skip
        elif 0x20 <= b <= 0x2F: inter += chr(b); state = "esc_inter"
        else: state = "ground"                                  # esc_dispatch
    elif state in ("csi_entry", "csi_param"):
        if 0x30 <= b <= 0x3F:
            if state == "csi_param" and b in b"<=>?": state = "csi_ignore"
            else: params += chr(b); state = "csi_param"
        elif 0x20 <= b <= 0x2F: inter += chr(b); state = "csi_inter"
        elif 0x40 <= b <= 0x7E: screen.csi(params, inter, chr(b)); state = "ground"
    ...
```

`Screen.csi` handles `m` (SGR), `H` (CUP), `A`–`D` (cursor moves), `K` (EL), `J` (ED), and
`?1049h/l`. When the alternate screen is entered it allocates a blank grid. When it is left it saves
a snapshot and switches back to the untouched main grid. Results on the captured bytes:

| Input | Result |
|---|---|
| `ls.bin` | row 0 = `archive.tar.gz  file.txt  link  numbers.txt  run.sh  subdir`; the cells of `link` carry attribute `[01;36]` |
| `printf.bin` | text `red bold truecolor ul` / `link`; title = `my title` (OSC 0) |
| `less.bin` | alternate screen showed `1` … `23`; after `rmcup` the main screen is empty again, as in a real terminal |
| `vim.bin` | alternate screen: `hello`, then `~` lines (the queries were parsed and ignored) |
| `"日本語abcde\r\n"` in a 4x10 grid | `日本語abcd` / `e`: each wide char takes 2 cells (a char + an empty spacer), and `e` wraps |
| 30 lines into a 5x20 grid | 26 lines in scrollback, screen shows `line 26` … `line 29` |
| 1.28 MB of coloured `ls`-like output | **3.5 MB/s** (best of 3, CPU time) |

The Python parser is about 100 times slower than the kernel pty that feeds it (section 8). That is
why real emulators skip the state machine for runs of plain text and use SIMD.

## 7. Inside the emulator: grid, scrollback, damage, glyph atlas

```mermaid
flowchart TB
    subgraph io ["I/O thread"]
      direction LR
      pty["pty master fd"] -- "read() into a<br/>1 MiB buffer" --> rd["pty_read<br/>event_loop.rs"]
      rd -- "parser.advance under lock,<br/>at most 64 KiB per lock" --> term["Term<br/>grid, cursor, modes, damage"]
    end
    subgraph ui ["UI thread, once per display frame"]
      direction LR
      draw["draw: read damage,<br/>build instance batch"] --> atlas["glyph cache: rasterise once,<br/>store in 1024x1024 atlas"]
      draw --> gpu["instanced draw call,<br/>up to 65,536 cells per batch"]
      gpu -- "swap_buffers_with_damage" --> screen["screen"]
    end
    term -- "Event::Wakeup, redraw<br/>only if has_frame" --> draw
```

**Threads and frames (Alacritty).** A dedicated I/O thread reads the pty into a buffer of
`READ_BUFFER_SIZE = 0x10_0000` (1 MiB, `event_loop.rs:24`). It parses with the terminal lock held,
but gives the lock back after `MAX_LOCKED_READ = u16::MAX` bytes (`:27`) so the UI thread can draw.
It then sends `Event::Wakeup` (`:167`), unless all the bytes were inside a *synchronized update*
(DEC mode 2026, `sync_bytes_count`). The UI thread marks the window dirty. It only calls
`request_redraw` if `has_frame` is true, that is, if the compositor has asked for the next frame
(`alacritty/src/event.rs:409-414`). So a `cat` of 100 MB parses 100 MB but draws perhaps 60 frames a
second. Most lines never reach the screen.

**Cells.** Alacritty's `Cell` is `{c: char, fg: Color, bg: Color, flags: Flags, extra:
Option<Arc<CellExtra>>}`, and a test asserts it is ≤ 24 bytes (`term/cell.rs:141`, `:310-313`).
Ghostty's `Cell` is a `packed struct(u64)`, 8 bytes (`page.zig:2389`). It holds a 21-bit codepoint
(or a palette/RGB background for empty cells), a `style_id` that refers to a reference-counted style
set in the page, a 2-bit `wide` field (`narrow`, `wide`, `spacer_tail`, `spacer_head`), and flags.
Styles are deduplicated per page, so a cell doesn't carry its colours. Each Ghostty `Row` is also 8
bytes, with hint bits (`styled`, `grapheme`, `hyperlink`) that "can have false positives but never
false negatives". The comment says the `styled` bit makes erasing unstyled rows "around 4x" faster.

**Wide characters.** CJK and most emoji take 2 columns (Unicode East Asian Width W/F). Alacritty's
`Term::input` (`term/mod.rs:1062`) writes the char with `WIDE_CHAR` and the next cell as
`WIDE_CHAR_SPACER`. If the char would start in the last column, it writes a
`LEADING_WIDE_CHAR_SPACER` and wraps first. Zero-width characters (combining marks) are attached to
the previous cell (`push_zerowidth`). The program and the emulator must agree on widths, or the
cursor drifts. Both sides use `wcwidth`-style tables, which differ between Unicode versions. That
mismatch is a classic source of garbled prompts (my observation, not measured here).

**Scrollback.** Alacritty's `Storage<T>` (`grid/storage.rs`) is a ring buffer of rows with a `zero`
offset. "rotate is a fast modular addition on the internal zero field", so scrolling one line moves no
memory. History defaults to 10,000 lines (`alacritty/src/config/scrolling.rs:34`), with a maximum of
100,000 (`MAX_SCROLLBACK_LINES`). Ghostty's `PageList` is a linked list of **pages**. Each page is one
page-aligned `mmap`ed block holding rows, cells, styles, graphemes and hyperlink strings, addressed
by offsets, not pointers (`page.zig:30-40`). The standard page holds 215x215 cells (`std_capacity`,
`page.zig:2031`). Growing usually just uses the next free row in the last page (`PageList.grow`,
`:4028`). The scrollback limit is in **bytes** (`max_size`, `:615-636`), not lines. Recent Ghostty
also LZ4-compresses inactive pages (`compress.zig`, `compress/lz4.zig`).

**Damage tracking.** Redrawing 200x50 cells for every changed character is wasteful.
Alacritty keeps, per visible line, the leftmost and rightmost changed column (`LineDamageBounds`,
`term/mod.rs:137`). `Term::damage()` (`:458`) returns either `TermDamage::Full` (after a resize,
scroll, or insert mode) or a per-line iterator, plus the old and new cursor positions. The renderer
passes the damage rectangles to `swap_buffers_with_damage` (`display/mod.rs:616`), so the compositor
only recomposites those rectangles. Ghostty keeps a `dirty` bit per row and per page (`page.zig:189-195`).

**Glyph atlas.** A GPU draws text quickly only if every glyph is already in a texture. Alacritty
rasterises each (font, glyph, size) once on the CPU, then packs it into a 1024x1024 **atlas**
(`ATLAS_SIZE`, `renderer/text/atlas.rs:12`) with a simple shelf packer. Glyphs go left to right in a
row whose height is the tallest glyph so far, and a new row starts when one doesn't fit (diagram in
the file's doc comment). When the atlas is full, a new texture is added. Each frame builds an array
of `InstanceData` (column, row, glyph UV in the atlas, colours) for every visible cell. It uploads the
array and draws up to `BATCH_MAX = 0x1_0000` cells per instanced draw call
(`renderer/text/glsl3.rs:27`, `:284`). The vertex shader places each cell's quad, and the fragment
shader samples the atlas. Font shaping and rasterisation are outside this note; see
[74-text-rendering.md](74-text-rendering.md).

## 8. Speed: pty vs pipe, cooked vs raw, and why `cat bigfile` speed differs between terminals

### Experiment: moving 100 MB

`thru.c` forks. The child writes 100 MB in 64 KiB writes of 80-byte lines (79 letters + `\n`). The
parent reads with a 64 KiB buffer until EOF. Configurations: a pipe; a pty in the *output* direction
(program writes the slave, emulator reads the master), with the slave raw (`cfmakeraw`) or cooked
(`OPOST ONLCR`); and the *input* direction (master → slave), raw or canonical (`ICANON` on, `ECHO`
off). Five rounds, configurations interleaved, medians:

| Path | MB/s (median) | range | reads | bytes per read | process CPU (s) |
|---|---|---|---|---|---|
| pipe | 5,753 | 4,131–6,056 | 1,526 | 65,531 | 0.010 |
| pty out, raw | 332 | 220–345 | ~24,900 | ~4,020 | 0.132 |
| pty out, cooked (`ONLCR`) | 186 | 165–193 | ~25,000 | ~4,040 | 0.144 |
| pty in, raw | 302 | 246–352 | ~24,900 | ~4,010 | 0.137 |
| pty in, canonical | 45 | 35–48 | **1,249,684** | **80** | 0.566 |

```mermaid
xychart-beta
    title "100 MB through a pty (MB/s)"
    x-axis ["out raw", "out cooked", "in raw", "in canonical"]
    y-axis "MB/s, median of 5" 0 --> 400
    bar [332, 186, 302, 45]
```

The chart leaves out the pipe (5,753 MB/s), which would flatten the other bars. The cooked output
path produced 101,249,695 bytes for 100,000,000 written: one extra `\r` per `\n`.

Why the gaps (from the source in sections 1–2, and a perf profile):

- **Pipe vs pty: ~17x.** A pipe copies from the writer's pages to the reader in up to 64 KiB
  pieces. A pty copies each 2 KiB write chunk into a flip buffer, wakes a kworker to run
  `flush_to_ldisc`, copies into the 4 KiB `read_buf`, and only then into the reader. A
  `perf record -a -e cpu-clock -g` of the raw output run attributed 50.6% of samples to `thru`
  (top symbols `copy_from_read_buf` 13.7%, `finish_task_switch` 8.8% from the extra sleeps and
  wakeups, `queue_work_on` 3.2%), 8.8% to the `kworker`, and 37% to a neighbour's fuzzer. Process
  CPU (0.13 s) is less than wall time (0.30 s). The rest is the kworker plus the neighbour (the
  split is my reading of the profile).
- **Cooked output: ~1.8x slower** than raw. `process_output_block` scans every byte for `\n` and
  writes `\r\n` instead.
- **Canonical input: ~7x slower** than raw, but not because each byte costs more. It is the
  **one-line-per-read** rule: 1.25 million `read()`s of 80 bytes instead of 25,000 of 4 KiB.

A terminal's input side carries only what a human types, so that slow path never matters. The output
side matters for `cat`, compiler logs and `yes`. At ~300 MB/s the kernel is not the bottleneck. The
emulator is.

### Experiment: the same 20 MB file, different consumers

`big.txt` is 20 MB of the coloured `ls`-like line (three SGR sequences per 78-byte line).

| Consumer of `cat big.txt` | Time for 20 MB | MB/s | Notes |
|---|---|---|---|
| pty, master drained and discarded (Python, 64 KiB reads) | 0.155 s (3 runs: 0.154–0.159) | 129 | kernel + `ONLCR` only |
| tmux 3.3a, detached (parses into its grid, no client) | 1.31 s (median of 5: 1.09–1.76) | 15 | a real emulator, but no drawing at all |
| tmux attached, client output drained | 2.58 s (median of 3: 1.64–2.89) | 7.8 | the client re-emitted 21.3 MB of escape codes |
| my Python `vt.py` | (from 3.5 MB/s) | 3.5 | per-byte state machine in Python |

```mermaid
xychart-beta
    title "cat of 20 MB: MB/s by consumer"
    x-axis ["pty drained", "tmux detached", "tmux attached", "python vt.py"]
    y-axis "MB/s" 0 --> 140
    bar [129, 15, 7.8, 3.5]
```

The kernel can move the bytes about 10x faster than tmux can parse them. tmux attached was slower
again: its client re-encoded almost every byte (21.3 MB out for 20 MB in) for its own outer
"terminal", which here was my drain loop and never fell behind. So "how fast is `cat` in this
terminal" is really "how fast is this terminal's parser and grid update, and does it draw per byte or
per frame". From the source, Alacritty and Ghostty are built for exactly this:

1. **Skip the state machine for plain text.** vte `memchr`s for ESC and validates UTF-8 in bulk.
   Ghostty decodes UTF-8 with SIMD until the next control byte.
2. **Big reads, bounded lock time.** 1 MiB buffer, lock released every 64 KiB.
3. **Draw per frame, not per byte.** Wakeup → redraw only when the compositor wants a frame. A
   100 MB `cat` costs parse time plus about 60 frames per second.
4. **Cheap scrolling.** A ring buffer rotation (Alacritty) or appending a row in a page (Ghostty).
   Neither copies the screen.
5. **Compact cells.** 8 bytes (Ghostty) vs 24 (Alacritty) means less memory traffic per line written.

Emulators that render every update synchronously, keep a DOM node per line (some web-based
terminals), or reflow a large scrollback on every line can be orders of magnitude slower. That is
an inference from these designs. I did not benchmark GUI terminals, because the VM has no display
or GPU.

## Things that make terminals special

- **The protocol is 1970s hardware, still on the wire.** `\r\n`, `^S` freezing output, 38400 baud
  in `stty`, and `TIOCSWINSZ` being purely advisory all come from teletypes and serial lines.
- **The kernel, not the program, turns ^C into SIGINT,** and sends it to a whole process group. In
  raw mode the same byte is just data. Signals ignored at startup survive exec, so ^C can silently do
  nothing.
- **Job control is a three-party agreement** between the kernel (sessions, foreground pgrp,
  SIGTTIN/SIGTTOU), the shell (setpgid twice, tcsetpgrp, WUNTRACED), and programs (restore termios
  on SIGTSTP and SIGCONT).
- **Control is in-band.** Commands and text share one byte stream. Programs even ask the
  terminal questions (`\e[6n`, `\e[>c`, `OSC 11;?`), and the answers come back as if typed. A
  parser has to survive any byte sequence. That is why Williams' complete state machine is still
  the reference, and both modern emulators implement it state for state.
- **Closing a window is a hangup.** It reaches the session leader and the foreground group only.
  Background jobs survive unless the shell forwards SIGHUP.
- **The bottleneck is the emulator, not the kernel.** A pty moves ~300 MB/s. A terminal is fast
  only if it parses in bulk, scrolls without copying, and draws per frame from a GPU glyph atlas.

## Where to start reading

1. vt100.net, *A parser for DEC's ANSI-compatible video terminals* (Williams): the state diagram
   and the "What X3.64 doesn't say" section. Then ECMA-48 §5.4 (control sequence format) and §8.3.117
   (SGR).
2. `drivers/tty/n_tty.c`: `n_tty_set_termios` (`:1774`, building `char_map`),
   `n_tty_receive_char_special` (`:1330`), `isig` (`:1067`), `n_tty_receive_char_canon` (`:1245`),
   `canon_copy_from_read_buf` (`:1991`), `job_control` (`:2090`).
3. `drivers/tty/pty.c`: `ptmx_open` (`:764`), `pty_write` (`:109`), `pty_resize` (`:279`),
   `pty_close` (`:47`). Then `tty_buffer.c`: `tty_insert_flip_string_and_push_buffer` (`:558`),
   `flush_to_ldisc` (`:469`).
4. `drivers/tty/tty_jobctrl.c`: `__tty_check_change` (`:33`), `tty_signal_session_leader` (`:196`),
   `tiocsctty` (`:365`), `tiocspgrp` (`:493`).
5. bash `jobs.c`: `make_child` (`:2265`, the double `setpgid` at `:2390`/`:2455`),
   `give_terminal_to` (`:4998`), `start_job` (`:3826`), `waitchld` (`:4057`), `initialize_job_control`
   (`:4731`); `execute_cmd.c`: `execute_pipeline` (`:2620`).
6. `alacritty/vte` `src/lib.rs`: `advance` (`:111`), `advance_ground` (`:599`), `enum State` (`:740`),
   `trait Perform`. Then Ghostty `src/terminal/Parser.zig` (`next`, `:257`) and `parse_table.zig`.
7. Alacritty `alacritty_terminal/src/event_loop.rs` (`pty_read`, `:104`), `term/mod.rs` (`input`,
   `:1062`; `damage`, `:458`), `grid/storage.rs`; `alacritty/src/renderer/text/atlas.rs`.
8. Ghostty `src/terminal/page.zig` (`Cell` `:2389`, `Row` `:2208`, `std_capacity` `:2031`) and
   `PageList.zig` (`grow`, `:4028`).
9. Try it (Linux, Python 3):
   ```bash
   python3 -c 'import pty; pty.spawn(["bash","--norc"])'        # a shell in a fresh pty
   script -q -c 'vim -u NONE x' out.log; cat -v out.log | head   # see the escape codes
   stty -a; stty raw -echo; od -c; stty sane                     # see what each key sends
   strace -D -f -e trace=setpgid,ioctl,kill,wait4 bash -i        # then: sleep 9 | cat, ^Z, fg
   ps -o pid,pgid,sid,tpgid,stat,comm -t "$(tty)"
   ```

Related notes: [14-linux-kernel.md](14-linux-kernel.md) (syscalls, processes, signals, scheduling),
[15-containers.md](15-containers.md) (PID namespaces; PID 1 ignores signals without a handler, and
`docker run -t` allocates exactly the pty pair described here), [74-text-rendering.md](74-text-rendering.md)
(font rasterisation and shaping behind the glyph atlas).

---

[← 55. Fuzzers and sanitizers](55-fuzzers-sanitizers.md) · [Index](README.md) · [57. Text editor buffers →](57-text-editors.md)

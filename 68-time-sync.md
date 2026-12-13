# Time sync: how computers keep time, from quartz to TrueTime

Sources read: the Linux kernel `torvalds/linux` at `6628e7d` (2026-11-01). Files:
`kernel/time/timekeeping.c`, `kernel/time/ntp.c`, `kernel/time/clocksource.c`,
`include/linux/timex.h`, `arch/x86/kernel/tsc.c`, `arch/x86/kernel/kvmclock.c`,
`arch/x86/include/asm/pvclock.h`, `arch/x86/include/asm/vdso/gettimeofday.h`,
`lib/vdso/gettimeofday.c`, `drivers/ptp/ptp_kvm_x86.c` and `kvm_pv_clock_pairing()` in
`arch/x86/kvm/x86.c`. Chrony `gitlab.com/chrony/chrony` at `7fab541` (2026-10-05). Files:
`ntp_core.c`, `sources.c` (selection), `sourcestats.c` and `regress.c` (regression),
`reference.c`, `sys_generic.c`, `sys_linux.c`, `smooth.c`, `refclock_phc.c`. Specs and docs:
RFC 5905 (NTPv4), RFC 8915 (NTS), Google's
[leap smear page](https://developers.google.com/time/smear), and the Spanner paper (Corbett
et al., OSDI 2012), already covered in [44-spanner-cockroachdb.md](44-spanner-cockroachdb.md).
IEEE 1588 (PTP) content is from memory of the standard and of linuxptp's documentation. This VM
has no PTP hardware, so the PTP section is a simulation.
What I ran: **chronyd/chronyc 4.3** (Debian package, already installed and running as the VM's
own time daemon, which I only queried read-only). Extra chronyd instances ran with `-x` (never
touch the clock) or `-Q` (measure only). I also ran Python 3.11 scripts (an SNTP client, a
selection algorithm, simulations) and a small C benchmark (gcc 12.2, `-O2`). The running kernel
is **6.1.158**, much older than the source I read. That matters for `ntp.c`: the
`ntp_drain_skew()` delivery logic quoted in section 3 is newer than 6.1, but the PLL maths
(`ntp_update_offset()`) is the same.
Machine caveat: a 1-vCPU Firecracker VM (Xeon @ 2.60 GHz, TSC at 2.1 GHz) shared with other
workloads. I did **not** change this VM's clock. Every experiment was read-only, measure-only,
inside network/time namespaces, or simulated. Timings are medians of 7 runs and still move by
about 2x when a neighbour is busy.

## What it is

A computer has no idea what time it is. It has a **counter** that ticks at a roughly known
rate, plus a guess of what the counter read at some known moment. "The time" is
`guess + ticks / rate`. Everything in this note is about two problems:

1. **Rate.** The counter is driven by a quartz crystal. Its real frequency is off by a few
   **ppm** (parts per million; 1 ppm = 1 µs per second = 86 ms per day), and the error changes
   with temperature.
2. **Offset.** The starting guess is wrong. Even if the guess were right once, a rate error
   turns into a growing offset.

The fix is to compare the clock with a better clock somewhere else. The protocol for that is
**NTP** (milliseconds over the internet, microseconds on a LAN) or **PTP** (nanoseconds with
hardware support). A daemon (chrony, ntpd) does the comparing and steers the kernel's clock
through one system call, `adjtimex`. The kernel then serves the steered time to every process
cheaply through the vDSO, with no system call needed.

Analogy: a ship's navigator with a cheap chronometer. Each time a radio time signal comes in,
he notes how far off the chronometer is and how fast it is drifting. He does not move the hands
abruptly. He nudges the rate so the error fades smoothly. NTP is the radio, chrony is the
navigator, and the kernel's timekeeper is the chronometer.

```mermaid
flowchart TD
    subgraph hw["hardware and hypervisor"]
        xtal["quartz crystal<br/>+- 10s of ppm"] --> tsc["TSC counter<br/>2.1 GHz here"]
        tsc --> kvm["kvm-clock (pvclock)<br/>host-scaled TSC, ns"]
    end
    subgraph kern["kernel"]
        tk["timekeeper<br/>mult/shift, xtime, offsets"] --> clocks["REALTIME / MONOTONIC<br/>BOOTTIME / TAI / RAW"]
        clocks --> vdso["vDSO data page"]
    end
    subgraph user["user space"]
        apps["applications, databases<br/>clock_gettime"]
        chrony["chronyd<br/>filter, regress, select, combine"]
    end
    net["NTP servers / PTP grandmaster"] -- "4 timestamps per exchange" --> chrony
    kvm --> tk
    vdso --> apps
    chrony -- "adjtimex: freq, offset, leap, TAI" --> tk
```

On this VM the left half is unusual: the hypervisor exposes a *virtual PTP clock*
(`/dev/ptp0`, "KVM virtual PTP"), and the VM's chronyd uses only that. As section 7 shows,
that source never works here, so **the VM's clock is 295 ms slow and nothing corrects it**.
That turned out to be a convenient fixed error to measure against.

## 1. Hardware clocks: crystals, TSC, HPET, kvm-clock

A **crystal oscillator** is a sliver of quartz that vibrates at a fixed frequency when a voltage
is applied. Cheap crystals are specified to about ±20-100 ppm. The error also changes with
temperature, which is why NTP must keep re-estimating frequency rather than measuring it once.
The kernel allows NTP up to `MAXFREQ 500000` ns/s = **500 ppm** of correction
(`include/linux/timex.h:136`). `adjtimex` reported `tolerance 32768000` = 500 ppm × 2^16 here.

x86 machines have several counters, all driven from such oscillators:

| Counter | What it is | Read cost | Kernel clocksource rating |
|---|---|---|---|
| **TSC** (time stamp counter) | 64-bit per-core counter read by the `rdtsc` instruction. "Invariant" TSCs (`constant_tsc`, `nonstop_tsc` flags) tick at a fixed rate in all power states | ~14 ns measured | `tsc` 300, `tsc-early` 299 (`arch/x86/kernel/tsc.c:1155-1186`) |
| **HPET** | chipset timer in memory-mapped I/O, ~14-25 MHz | slow (an MMIO read; in a VM, a trap) | 250 (from memory; not present here) |
| **ACPI PM timer** | 3.58 MHz I/O port | slow | 200 (from memory) |
| **kvm-clock** | paravirtual: the host publishes per-vCPU `(tsc_timestamp, system_time, mul, shift)`; the guest reads TSC and scales it | rdtsc + a few multiplies | 400, or 299 if the TSC is invariant (`arch/x86/kernel/kvmclock.c:183,368`) |

The kernel picks the highest-rated **clocksource** (`__clocksource_select`,
`kernel/time/clocksource.c:1109`). Sources marked `CLOCK_SOURCE_MUST_VERIFY` (the TSC) are
checked by a **watchdog** every 0.5 s (`WATCHDOG_INTERVAL (HZ >> 1)`, line 125). If the TSC
drifts relative to another counter it is marked unstable ("unstable due to frequency skew",
line 582) and the kernel falls back. TSC details (invariance, the 2.1 GHz rate on this host)
are in [34-cpu.md](34-cpu.md). How the hypervisor builds kvm-clock is in
[38-qemu-kvm.md](38-qemu-kvm.md).

kvm-clock's read function is one line of arithmetic (`arch/x86/include/asm/pvclock.h:84`):

```c
u64 delta  = tsc - src->tsc_timestamp;
u64 offset = pvclock_scale_delta(delta, src->tsc_to_system_mul, src->tsc_shift);
return src->system_time + offset;      /* nanoseconds since host-defined epoch */
```

The guest wraps it in a version-counter retry loop, so it never sees a half-updated record. The
vDSO may use it only if the host sets `PVCLOCK_TSC_STABLE_BIT`, which means all vCPUs see one
synchronized TSC (`arch/x86/include/asm/vdso/gettimeofday.h:124`).

**Experiment: what this VM runs** (read-only `/sys` and `/proc`):

| Item | Value |
|---|---|
| `available_clocksource` | `tsc kvm-clock` |
| `current_clocksource` | `kvm-clock` |
| why | kernel command line has `clocksource=kvm-clock` (Firecracker sets it) |
| CPU flags | `constant_tsc nonstop_tsc tsc_known_freq rdtscp tsc_deadline_timer` |
| TSC rate vs MONOTONIC_RAW over 0.5 s | 2,099,996,152 Hz (three runs: 2.09999-2.10000 GHz) |
| `/dev/ptp0` | `KVM virtual PTP` (from `drivers/ptp/ptp_kvm_*`) |

With an invariant TSC, kvmclock.c would lower itself to 299 and lose to `tsc` (300). Here the
command line forces kvm-clock anyway.

## 2. The kernel timekeeper: from cycles to five clocks

The kernel turns the counter into nanoseconds with one multiply and one shift. No division:
`ns = ((cycles - cycle_last) * mult + xtime_nsec) >> shift`
(`timekeeping_cycles_to_ns`, `kernel/time/timekeeping.c:457`). Periodically, from the timer
tick, `__timekeeping_advance` (line 2610) folds elapsed cycles into the stored time (`xtime`),
in chunks of `cycle_interval << shift` so a long idle period costs O(log n)
(`logarithmic_accumulation`, line 2555). Every full second it calls NTP's
`second_overflow()`, which handles leap seconds (section 6).

**How NTP changes the rate.** NTP never changes the counter. It changes `mult`. The NTP layer
computes the ideal length of one tick (`ntp_tick_length`, line 390 in `ntp.c`, from
`ntp_update_frequency`, `ntp.c:263`: nominal ns per second + `time_freq` + tick adjustment).
`timekeeping_adjust` (line 2435) compares it with what `mult` actually delivers and keeps an
error accumulator, `ntp_error`. It then chooses `mult` or `mult + 1` for the next tick, a
dither that delivers fractional rates. When `mult` changes, `timekeeping_apply_adjustment`
(line 2351) subtracts `offset` from `xtime_nsec`, so the time *now* is unchanged and only its
future slope changes. The comment there works through the algebra
(`xtime_nsec_2 = xtime_nsec_1 - offset`).

**Five clocks from one counter.** The timekeeper stores one monotonic base plus offsets
(`tk_set_wall_to_mono`, line 251, sets `offs_real` and `offs_tai`):

| Clock | Definition | Steered by NTP rate? | Jumps on `settimeofday`/leap? | Counts suspend? |
|---|---|---|---|---|
| `CLOCK_REALTIME` | UTC, seconds since 1970 | yes | yes | yes |
| `CLOCK_TAI` | REALTIME + `tai_offset` (37 s today if set) | yes | no leap jumps | yes |
| `CLOCK_MONOTONIC` | since boot, never goes back | yes (slewed) | no | no |
| `CLOCK_BOOTTIME` | MONOTONIC + time suspended (`offs_boot`) | yes | no | yes |
| `CLOCK_MONOTONIC_RAW` | raw counter × nominal `mult`, separate `tkr_raw` | **no** | no | no |

`CLOCK_TAI` is only correct if a daemon told the kernel the offset (`ADJ_TAI`). This VM's
kernel has `tai = 0`, so TAI equals REALTIME. The measured difference was −0.24 µs, which is
just the gap between the two reads.

**The vDSO.** `clock_gettime` normally never enters the kernel. The kernel maps a data page with
`mult`, `shift`, `cycle_last` and the base times. User-space code in `lib/vdso/gettimeofday.c`
(`do_hres`, line 176) reads the clocksource and does the same arithmetic under a sequence
counter. If the clocksource cannot be read from user space, it falls back to the real syscall
(`clock_gettime_fallback`). [14-linux-kernel.md](14-linux-kernel.md) has the general vDSO
mechanism. Here is the time-specific part:

```mermaid
flowchart TD
    call["clock_gettime(id)"] --> valid{"id is HRES, COARSE or RAW?"}
    valid -- "no (e.g. CPU-time clocks)" --> sys["syscall fallback<br/>~250 ns here"]
    valid -- "COARSE" --> coarse["copy basetime under seqcount<br/>no counter read, 4 ms resolution"]
    valid -- "HRES or RAW" --> seq["seq = vdso_read_begin()"]
    seq --> mode{"vdso_clock_mode"}
    mode -- "PVCLOCK and TSC_STABLE" --> pv["vread_pvclock: rdtsc + pvti scale"]
    mode -- "TSC" --> tscr["rdtsc_ordered"]
    mode -- "NONE / unstable" --> sys
    pv --> calc["ns = (cycles - cycle_last) * mult + base, >> shift"]
    tscr --> calc
    calc --> retry{"seq changed?"}
    retry -- "yes, kernel updated meanwhile" --> seq
    retry -- "no" --> done["return timespec"]
```

**Experiment: read cost and resolution.** `bench.c` calls each clock 200,000 times through
glibc (vDSO) and through `syscall(SYS_clock_gettime, ...)`, median of 7 interleaved rounds:

| Clock | vDSO ns/call | syscall ns/call | `clock_getres` | smallest observed step |
|---|---|---|---|---|
| REALTIME | 53.1 | 251.7 | 1 ns | 20 ns |
| MONOTONIC | 56.9 | 255.5 | 1 ns | 20 ns |
| MONOTONIC_RAW | 47.8 | 260.1 | 1 ns | 20 ns |
| BOOTTIME | 42.0 | 270.2 | 1 ns | 20 ns |
| TAI | 43.7 | 242.5 | 1 ns | 20 ns |
| REALTIME_COARSE | 4.5 | 201.3 | 4,000,000 ns | 4,000,000 ns |
| MONOTONIC_COARSE | 4.3 | 208.1 | 4,000,000 ns | 4,000,000 ns |
| raw `rdtsc` | 13.8 | | | |
| `rdtscp` | 39.1 | | | |

Two later runs, while a neighbour was busy, gave 85-111 ns (vDSO) and 515-623 ns (syscall). The
*ratio* stayed near 5x. Takeaways:

- The vDSO is 5x cheaper than a syscall. The syscall itself is not slow here; this
  Firecracker guest's kernel entry costs ~200 ns.
- A vDSO read through kvm-clock costs ~3-4x a bare `rdtsc`: rdtsc, the pvclock scaling, then
  the timekeeper scaling and the seqcount checks. [14-linux-kernel.md](14-linux-kernel.md)
  measured 28 ns on an earlier day. Same order, different neighbour load.
- `clock_getres` says 1 ns, but the smallest step two consecutive reads could see is 20 ns.
  The call itself takes longer than the clock's real resolution.
- The COARSE clocks just copy the last tick's time: 4 ns per call, but 4 ms steps, so HZ = 250.

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#4c72b0, #dd8452, #55a868"}}}}%%
xychart-beta
    title "clock_gettime cost (ns, median)"
    x-axis ["REALTIME", "MONO", "RAW", "BOOT", "TAI", "COARSE", "rdtsc"]
    y-axis "ns per call" 0 --> 300
    bar [251.7, 255.5, 260.1, 270.2, 242.5, 201.3, 13.8]
    bar [53.1, 56.9, 47.8, 42.0, 43.7, 4.5, 13.8]
```

(Blue bars: forced syscall. Orange bars: vDSO, drawn in front. For `rdtsc` both bars are the same instruction.)

**Experiment: time namespaces.** A time namespace (Linux 5.6+) shifts only MONOTONIC and
BOOTTIME. It is how containers can be migrated without their monotonic clocks jumping. It does
not touch the real clock, so it was safe to try:

```
$ sudo unshare --fork --time --monotonic 86400 --boottime 172800 python3 -c '...'
REALTIME      1793791225.205   (unchanged)
MONOTONIC     134424.022       (host 48024 + 86400)
BOOTTIME      220824.022       (host 48024 + 172800)
TAI           1793791225.205   (unchanged)
MONOTONIC_RAW 134424.005       (shifted with MONOTONIC)
```

The vDSO handles this through `do_hres_timens` (`lib/vdso/gettimeofday.c:148`), which adds the
namespace's offset page. On the host, BOOTTIME equals MONOTONIC to the millisecond: this VM has
never been suspended.

## 3. Steering the clock: adjtimex, the kernel PLL/FLL, and how chrony uses it

`adjtimex(2)` is the one door into the kernel clock. A daemon can:

- `ADJ_SETOFFSET`: **step** the clock (jump). chrony does this only above `makestep` (here
  `makestep 1.0 3`: step if off by >1 s, only during the first 3 updates).
- `ADJ_FREQUENCY`: set `time_freq`, the rate correction in ppm × 2^16.
- `ADJ_OFFSET`: hand the kernel a phase error and let the **kernel PLL** remove it.
- `ADJ_STATUS` with `STA_INS`/`STA_DEL`: arm a leap second. `ADJ_TAI`: set the TAI offset.

`modes = 0` reads the state without changing anything.

**Experiment: read-only adjtimex** (Python ctypes, `modes=0`):

| Field | Value | Meaning |
|---|---|---|
| return | 5 = `TIME_ERROR` | clock not synchronized |
| status | 0x40 = `STA_UNSYNC` | no daemon has ever marked it synced |
| freq | 0 | no rate correction applied |
| offset | 0 | no pending phase correction |
| maxerror / esterror | 16,000,000 µs | 16 s, the "unknown" ceiling (`NTP_PHASE_LIMIT`) |
| constant | 2 | PLL time constant |
| tick | 10000 µs | nominal, USER_HZ = 100 |
| tai | 0 | TAI offset never set |

So the kernel here is free-running on kvm-clock. Section 7 explains why.

**The kernel PLL.** A phase-locked loop (PLL) steers frequency in proportion to the measured
phase error. A frequency-locked loop (FLL) steers in proportion to *offset ÷ time*. The
kernel's version is a few lines (`ntp_update_offset`, `kernel/time/ntp.c:297`):

```c
offset = clamp(offset, -MAXPHASE, MAXPHASE);           /* +-0.5 s */
secs   = real_secs - time_reftime;                      /* since last update */
freq_adj  = ntp_update_offset_fll(...);                 /* FLL only if secs > 2048 or STA_FLL */
freq_adj += (offset64 * secs) << (NTP_SCALE_SHIFT - 2 * (SHIFT_PLL + 2 + time_constant));
time_freq = clamp(freq_adj + time_freq, -MAXFREQ_SCALED, MAXFREQ_SCALED);
time_offset = offset ...;                               /* phase to slew out */
```

Then once per second `second_overflow()` slews out a fraction of the remaining phase,
`offset >> (SHIFT_PLL + time_constant)` (`ntp_offset_chunk`, line 141). With `SHIFT_PLL = 2`
and constant 2 that is 1/16 per second. Freshly read: in the current tree the slew is delivered
through a per-tick `skew_delta` that biases `mult` (`ntp_drain_skew`, lines 406-523). That is
newer code than the 6.1 kernel running here.

**Experiment: the PLL equations in simulation.** I copied these two update rules into Python:
a clock 20 ppm fast, offset measured every 16 s, time constant 2, one-second steps:

| t (s) | phase error (µs) | frequency correction (ppm) |
|---|---|---|
| 16 | 320 | −1.25 |
| 48 | **422 (peak)** | |
| 128 | 267 | −10.98 |
| 256 | 111 | −16.24 |
| 512 | 19 | −19.35 |
| 934 | < 1 | |
| 2048 | 0 | −20.00 |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#4c72b0, #dd8452, #55a868"}}}}%%
xychart-beta
    title "Kernel PLL sim, 20 ppm error"
    x-axis "seconds" [128, 256, 384, 512, 640, 768, 896, 1024]
    y-axis "phase error (us)" 0 --> 300
    line [267, 111, 46, 19, 8, 3, 1, 1]
```

The loop locks onto exactly −20 ppm and the phase error decays with a time constant of a few
minutes. A larger `constant` makes the loop slower but less sensitive to network noise. ntpd
raises it as the poll interval grows.

**chrony does not use the kernel PLL.** It runs its own loop in user space and gives the kernel
only a frequency. `sys_linux.c:136-152` splits the frequency into a `tick` change (whole
units of 1/USER_HZ µs per tick) plus `ADJ_FREQUENCY` for the remainder. To remove an offset,
`sys_generic.c` temporarily adds an extra frequency, `corr_freq = offset / duration`, for 1 to
10,000 s (`MIN_SLEW_DURATION`, `MAX_SLEW_DURATION`, lines 77-78), capped by `maxslewrate`. The
duration comes from `correction_time_ratio * 0.5 * offset_sd * update_interval`
(`reference.c:906`). A noisy source is therefore corrected slowly and a clean one quickly.

## 4. NTP: four timestamps, offset and delay

An NTP client/server exchange records four timestamps. T1 and T4 come from the client's clock,
T2 and T3 from the server's:

```mermaid
sequenceDiagram
    participant C as client clock
    participant S as server clock
    Note over C: T1 = send time (local)
    C->>S: request (mode 3), transmit = T1
    Note over S: T2 = receive time (server)
    Note over S: T3 = transmit time (server)
    S->>C: reply (mode 4): origin=T1, receive=T2, transmit=T3
    Note over C: T4 = receive time (local)
    Note over C: delay = (T4 - T1) - (T3 - T2)
    Note over C: offset = ((T2 - T1) + (T3 - T4)) / 2
```

**Offset** is how far the server is ahead of the client. **Delay** is the round trip minus the
server's processing time. The offset formula assumes the two directions take equal time. If
the outbound trip takes `a` and the return `b`, the error is `(a − b) / 2`. NTP cannot detect
it; it can only *bound* it, since the error is at most `delay / 2`. That is why every NTP error
bound contains `delay / 2`. The reply also carries **stratum** (1 = server attached to a
reference clock such as GPS or an atomic clock; each NTP hop adds 1; 16 = unsynchronized),
**root delay** and **root dispersion** (accumulated delay and error back to the stratum-1
source), a reference ID, and the leap indicator. Timestamps are 64-bit, seconds since 1900 plus
a 32-bit fraction (233 ps units).

**Experiment: SNTP by hand.** `ntplib2.py` (40 lines) sends a 48-byte mode-3 packet, checks
that the reply's origin field equals our T1 (a basic anti-spoofing test), and computes offset
and delay. UDP 123 to the internet works from this VM. 20 rounds against each of 5 servers,
1 s apart:

| Server | Address | Stratum | Ref ID | Offset median (ms) | Offset range (ms) | Delay min / median / max (ms) | Root delay (ms) |
|---|---|---|---|---|---|---|---|
| time.google.com (smeared) | 216.239.35.4 | 1 | GOOG | 295.493 | 295.368-295.609 | **0.600** / 0.772 / 1.108 | 0.000 |
| time.cloudflare.com | 162.159.200.1 | 3 | 10.30.8.145 | 295.479 | 295.240-296.054 | 5.895 / 7.382 / 8.471 | 28.473 |
| time.nist.gov | 129.6.15.25 | 1 | NIST | 298.361 | 293.883-298.692 | 71.790 / 73.031 / 82.269 | 0.031 |
| 0.pool.ntp.org | 5.161.94.12 | 4 | 123.18.218.131 | 298.029 | 293.236-298.224 | 62.078 / 63.075 / 72.462 | 20.050 |
| 1.pool.ntp.org | 24.63.87.46 | 2 | 10.10.77.16 | **496.294** | 383.752-852.482 | 84.306 / 89.286 / 96.479 | 0.427 |

Every server agrees the VM's clock is about **295.5 ms behind UTC**, except two. NIST and the
first pool server read ~2.5 ms higher. That is consistent with path asymmetry on a 60-70 ms
path, where the bound is ±31-36 ms. One pool server is off by ~200 ms with 470 ms of scatter:
a bad or overloaded server, the kind of outlier NTP's algorithms exist to reject. Google's 0.6 ms
round trip says Google's time servers are close to this VM's datacenter (an inference from
the delay alone). One Google sample: `T1 = 1793790779.160438`, `T2 = T3 = 1793790779.4562511`,
`T4 = 1793790779.1610882`. The server's processing time rounds to 0.

## 5. Filtering, selection, combining: NTP's algorithms and chrony's

Turning noisy samples from several servers into one number takes three stages:

1. **Clock filter, per server.** NTPv4 keeps the last 8 samples (`NSTAGE 8`, RFC 5905) and uses
   the one with the **lowest delay**. Queueing only ever adds delay, so the lowest-delay sample
   has the least room for asymmetry error.
2. **Selection.** Each server gives an interval `offset ± root distance`, where root
   distance ≈ `rootdelay/2 + rootdisp + delay/2 + dispersion + jitter`
   (`root_dist()`, RFC 5905 A.5.5.2). Marzullo's algorithm finds the point covered by the most
   intervals. Servers whose interval misses it are **falsetickers**. The others are
   **truechimers**, and they need a majority.
3. **Cluster and combine.** Repeatedly drop the survivor whose offset is farthest from the others
   ("selection jitter"), down to a minimum count. Then average the rest, weighted by
   1/distance.

**Experiment: my own filter + Marzullo + cluster** on the 20-sample data (`select.py`):

| Server | Raw offset sd (ms) | Filtered offset (min delay of last 8) | Root distance (ms) | Interval (ms) |
|---|---|---|---|---|
| google | 0.057 | 295.501 | 0.464 | [295.037, 295.964] |
| cloudflare | 0.296 | 295.419 | 18.081 | [277.339, 313.500] |
| nist | 0.995 | 297.930 | 37.419 | [260.511, 335.349] |
| pool 0 | 1.075 | 297.612 | 44.579 | [253.032, 342.191] |
| pool 1 | 125.795 | 498.816 | 262.539 | [236.277, 761.355] |

- Intersection with f = 0 falsetickers: **[295.037, 295.964] ms**, all 5 are truechimers. The
  bad pool server is not a falseticker by this test: its interval is so wide (±263 ms) that it
  contains the truth. Intervals are honest. A server that admits a large error cannot be called
  wrong.
- Cluster stage: selection jitter for pool 1 was 202 ms against 1.9 ms for the rest. It is
  pruned first, then NIST. Survivors: google, cloudflare, pool 0. The 1/λ-weighted combined
  offset is **295.520 ms**, dominated by Google's tight interval.

**chrony's version is different in the details.** Per-sample tests in
`ntp_core.c:2028-2271`: tests 1-7 check the packet (duplicate, bogus origin, invalid
timestamps, authentication), and tests A-D check the measurement (`maxdelay`, delay ratio,
delay-vs-stddev, sync loop). Then:

```mermaid
flowchart LR
    subgraph per["per source"]
        direction TB
        pkt["reply + RX timestamp<br/>(kernel or hardware)"] --> tests["ntp_core.c tests 1-7 (packet)<br/>and A-D (delay, ratio, loop)"]
        tests -- "good sample" --> sst["sourcestats.c<br/>up to 64 samples"]
        sst --> regr["weighted regression<br/>offset vs time = phase + freq<br/>runs test drops old samples"]
    end
    subgraph sys["all sources"]
        direction TB
        sel["sources.c SRC_SelectSource<br/>intervals, majority, falsetickers"] --> score["score by distance + stratum<br/>switch only above 10"]
        score --> comb["combine_sources<br/>weighted by distance"]
        comb --> ref["reference.c<br/>freq, offset, skew, step or slew"]
        ref --> drv["sys_linux.c<br/>adjtimex tick + ADJ_FREQUENCY"]
    end
    per -- "phase, freq, interval per source" --> sys
```

- **Regression, not a min-delay pick.** `SST_DoNewRegression` (`sourcestats.c:505`) fits a line
  through up to 64 samples (`MAX_SAMPLES 64`): intercept = current offset, slope = frequency
  error. Samples with large delay get weight `(1 + (dist − min)/sd)^2`, i.e. smaller influence.
  `RGR_FindBestRegression` (`regress.c:199`) runs a **runs test** on the residuals: too few sign
  changes means the line is the wrong model, for example because the temperature changed, so it
  drops the oldest samples until the residuals look random (`critical_runs[]`, line 157). This
  is chrony's main idea. History length adapts to how stable the oscillator is, and frequency
  comes from the slope.
- **Selection** (`sources.c:963`) sorts interval endpoints (`qsort`, line 1205) and sweeps for
  the deepest overlap. It refuses if `best_depth <= n_sel_sources / 2`, "Can't synchronise: no
  majority" (line 1279). Sources whose interval does not contain the best interval are
  falsetickers.
- **Sticky choice.** Each source has a score multiplied by `sel_src_distance / distance` on every
  update (line 1422). The current source is replaced only when another's score exceeds
  `SCORE_LIMIT 10` (line 191), so chrony does not flap between two similar servers.
- **Asymmetry estimate.** `correct_asymmetry` (`sourcestats.c:460`) tries to *estimate* path
  asymmetry from the correlation between delay and offset, since offset moves when delay
  increases on only one direction. It is used only if a long run of consistent estimates
  exists (`MIN_ASYMMETRY_RUN 10`).

**Experiment: chronyd -x against the same servers.** I ran a second chronyd with `-x` (never
touch the clock), its own command socket, `minpoll 4 maxpoll 5`, for ~8 minutes:

```
chronyc sources                                         chronyc sourcestats
^* 216.239.35.4   1  4 377  +6516ns[+7869ns] +/- 504us   NP 25 Span 446  Freq +0.003  Skew 0.277  Offset +32ns   SD 52us
^- 162.159.200.1  3  4 377    -64us[  -62us] +/-  19ms   NP 25 Span 444  Freq +0.074  Skew 1.855  Offset -22us   SD 320us
^- 132.163.97.3   1  4 377  -2478us[-2477us] +/-  16ms   NP 25 Span 444  Freq +0.044  Skew 1.380  Offset -2009us SD 238us
^- 5.161.94.12    4  4 377  -2062us[-2061us] +/-  43ms   NP 25 Span 445  Freq +0.113  Skew 1.657  Offset -2258us SD 283us
^- 24.63.87.46    2  4 377  +5431us[+5433us] +/-  47ms   NP 23 Span 424  Freq +3.555  Skew 8.045  Offset +4171us SD 1083us

chronyc tracking: Stratum 2, System time 0.295245439 seconds slow of NTP time,
Frequency 0.461 ppm fast, Skew 0.291 ppm, Root delay 0.596 ms, RMS offset 28 us
chronyc selectdata: * google [-451us, +437us]; all others "D" (not combined: distance too large)
```

chrony's offsets are relative to the clock it would have been steering, so they sit near 0
rather than at 295 ms. The same ~2 ms NIST and pool-0 bias shows up. The bad pool server is
**+4 ms** here, where my 1 s SNTP probes saw +200 ms. That is the min-delay filter and the
regression working (the server may also have improved; I cannot separate the two). chrony
picked Google alone and marked all others `D`. With a 0.5 ms interval next to 16-47 ms
intervals, `combinelimit` excludes them. The `-Q` one-shot mode printed simply "System clock
wrong by 0.295031 seconds (ignored)".

**NTS.** `server time.cloudflare.com iburst nts` with `chronyd -Q` completed the NTS-KE TLS
handshake (TCP 4460, ALPN `ntske/1`) and stored a cookie file listing AEAD algorithm 15
(`AEAD_AES_SIV_CMAC_256`), the C2S/S2C keys and the cookies. The authenticated measurements
agreed with the plain ones: offset 0.295 s, delay 6.7-8.2 ms. Per RFC 8915, the server keeps no
per-client state. It packs the keys into encrypted cookies the client sends back, one per
request. NTS authenticates the 48-byte header but cannot fix asymmetric delay. An attacker who
can delay packets in one direction can still shift your clock by up to delay/2.

## 6. Leap seconds and leap smearing

UTC follows the Earth's rotation, so it occasionally gets a **leap second**: 23:59:60 is
inserted at the end of June 30 or December 31. TAI does not. The current TAI − UTC is 37 s. The
last leap was 2016-12-31 (from memory; none since). POSIX time pretends every day has 86,400
seconds, so a Linux REALTIME clock cannot represent 23:59:60. The kernel's state machine in
`second_overflow()` (`ntp.c:606`) handles it by **stepping back**:

```mermaid
stateDiagram-v2
    direction TB
    [*] --> TIME_OK
    TIME_OK --> TIME_INS: set STA_INS
    TIME_INS --> TIME_OK: STA_INS cleared
    TIME_INS --> TIME_OOP: secs == next_leap_sec, leap = -1, xtime_sec -= 1, tai_offset += 1
    TIME_OOP --> TIME_WAIT: next second
    TIME_WAIT --> TIME_OK: STA_INS and STA_DEL cleared
    TIME_OK --> TIME_DEL: set STA_DEL
    TIME_DEL --> TIME_WAIT: secs == next_leap_sec, leap = +1
```

When the leap fires, `accumulate_nsecs_to_secs` (`timekeeping.c:2506`) adds `leap` to
`xtime_sec`, moves `wall_to_monotonic` by the same amount (so MONOTONIC does not jump), and
calls `__timekeeping_set_tai_offset(tk, tai_offset - leap)`. The second 23:59:59 happens twice
in REALTIME. CLOCK_TAI ticks straight through. chrony offers `leapsecmode system` (the kernel
steps), `step`, `slew`, and `ignore` (`reference.c:263-266`). With `smoothtime ... leaponly` a
chrony *server* can also hand out smeared time (`smooth.c`).

**Smearing** avoids the repeated second by running the clocks slightly slow for a while.
Google smears linearly over 24 hours, noon to noon, centered on the leap: 86,401 SI seconds
shown as 86,400, **about 11.6 ppm** slower (Google's doc). That is within normal crystal error and
far below NTP's 500 ppm slew limit.

**Experiment: step vs smear, simulated** (`sim.py`). The values are clock minus TAI, both zero
at noon on the leap day:

| Time vs midnight | Linux step | Linear 24 h smear | Cosine 24 h smear |
|---|---|---|---|
| −12 h (noon) | 0 | 0 | 0 |
| −6 h | 0 | −0.250 | −0.146 |
| −1 h | 0 | −0.458 | −0.435 |
| −0.5 s | 0 | −0.500 | −0.500 |
| 0 (leap) | **−1.000** (23:59:59 repeats) | −0.500 | −0.500 |
| +1 h | −1.000 | −0.542 | −0.565 |
| +6 h | −1.000 | −0.750 | −0.854 |
| +12 h | −1.000 | −1.000 | −1.000 |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#4c72b0, #dd8452, #55a868"}}}}%%
xychart-beta
    title "Leap: clock minus TAI (s)"
    x-axis "hours from noon before" ["0", "2", "4", "6", "8", "10", "12-", "12+", "14", "16", "18", "20", "22", "24"]
    y-axis "seconds" -1 --> 0
    line [0, 0, 0, 0, 0, 0, 0, -1, -1, -1, -1, -1, -1, -1]
    line [0, -0.083, -0.167, -0.25, -0.333, -0.417, -0.5, -0.5, -0.583, -0.667, -0.75, -0.833, -0.917, -1]
    line [0, -0.017, -0.067, -0.146, -0.25, -0.371, -0.5, -0.5, -0.629, -0.75, -0.854, -0.933, -0.983, -1]
```

(Blue: Linux step. Orange: linear smear. Green: cosine smear. "12-" and "12+" are just before and after the leap at midnight.) Rate change: linear 1/86401 = **11.57 ppm** for the
whole day. Cosine peaks at π/2 × 11.57 = **18.18 ppm** at the leap. The danger is mixing:
a client following a smeared server and one following a stepping server differ by up to
**0.500 s** at midnight. That is why Google says not to mix smeared and non-smeared servers.
My `time.google.com` query in section 4 hit a smearing server. Outside a leap window it serves
true UTC. It agreed with Cloudflare to 14 µs (median) today.

I could not show a real REALTIME/TAI split: the kernel's `tai` is 0 here, and setting it
(`ADJ_TAI`) or arming `STA_INS` would change the VM's real clock state.

## 7. PTP / IEEE 1588 and the virtual PTP clock

**PTP** (Precision Time Protocol, IEEE 1588) uses the same four timestamps, with two
differences that take it from milliseconds to nanoseconds:

- **Hardware timestamps.** The NIC stamps each packet as it crosses the wire with its own clock,
  the PTP hardware clock (**PHC**, `/dev/ptpN`). OS scheduling jitter and queueing in the
  kernel stack leave the measurement.
- **Network help.** "Transparent clocks" (switches) add their residence time to a correction
  field. "Boundary clocks" terminate and regenerate PTP at each hop. Asymmetry from the switches
  is removed as well.

The message flow (delay request-response mode, from memory of the standard):

```mermaid
sequenceDiagram
    participant M as grandmaster (PHC)
    participant S as slave (PHC)
    M->>S: Sync (stamped t1 in hardware on egress)
    M->>S: Follow_Up (carries precise t1)
    Note over S: t2 = hardware RX stamp of Sync
    S->>M: Delay_Req (t3 = hardware TX stamp)
    Note over M: t4 = hardware RX stamp of Delay_Req
    M->>S: Delay_Resp (carries t4)
    Note over S: offset = ((t2 - t1) - (t4 - t3)) / 2
    Note over S: meanPathDelay = ((t2 - t1) + (t4 - t3)) / 2
    Note over S: servo (PI) steers PHC, phc2sys copies PHC to system clock
```

On Linux the slave runs `ptp4l` (steers the NIC's PHC). `phc2sys`, or chrony's
`refclock PHC` (`refclock_phc.c`), copies PHC time into the system clock. chrony can also
use NIC hardware timestamps for plain NTP (`hwtimestamp`), and `ntpdata` above showed
`TX/RX timestamping: Kernel` (software kernel timestamps; no hardware stamping in this VM).

**Experiment: asymmetry is invisible, simulated** (`sim.py`, 200 exchanges per case, true
offset 0):

| Case | Master→slave | Slave→master | Timestamp noise (σ) | Mean offset error | Offset σ |
|---|---|---|---|---|---|
| HW stamps, symmetric | 5.000 µs | 5.000 µs | 8 ns | 0.2 ns | 5.6 ns |
| HW stamps, 200 ns asymmetry | 5.100 µs | 4.900 µs | 8 ns | **100.2 ns** | 5.7 ns |
| HW stamps, 1 m extra fibre one way | 5.005 µs | 5.000 µs | 8 ns | 2.2 ns | 6.0 ns |
| SW stamps, symmetric | 5 µs | 5 µs | 20 µs | −571 ns | 14,870 ns |
| SW stamps, 2 ms / 0 | 2000 µs | 0 | 20 µs | **999,771 ns** | 13,435 ns |

Hardware stamping cuts noise by ~2,500x (5.6 ns vs 14.9 µs). But the *bias* from asymmetry,
exactly (a − b)/2, survives any amount of averaging and shows no sign in the data. PTP
deployments calibrate it out per link (the `delayAsymmetry` setting).

**Experiment: the same thing with real chronyd, inside network namespaces.** Two namespaces
`tsx-a` and `tsx-b` with a veth pair. A chronyd server in `tsx-a` (`local stratum 8`, `-x`) and
a chronyd client in `tsx-b` (`-x`). Both share the one kernel clock, so the true offset is 0.
`tc netem` is not available in this kernel ("Specified qdisc kind is unknown"). So I put a
40-line Python UDP proxy in front of the server, which holds each packet for a set time per
direction:

| Path | Delay up / down | chrony offset (`ntpdata`) | Peer delay | sourcestats SD |
|---|---|---|---|---|
| direct | 0 / 0 | +0.3-0.6 µs (±2.8 µs) | ~20 µs | 0.2 µs |
| proxy, symmetric | 5 ms / 5 ms | −54 µs (±5.4 ms bound) | ~10.4 ms | 37 µs |
| proxy, asymmetric | 10 ms / 0 ms | **+5.400 ms** (±5.2 ms bound) | 10.87 ms | 24 µs |

The asymmetric path made chrony believe, with a 24 µs standard deviation, that the server is
5.4 ms ahead. The expected (10 − 0)/2 = 5 ms, plus ~0.4 ms of Python proxy scheduling. Nothing
in the data warns about it. The error bound (±delay/2) is the only honest thing chrony can
report, and it did. (The first attempt put both proxies on one IP with different ports. chrony
4.3 refused the second with "Could not add source", so the asymmetric proxy got its own
address, 10.77.0.3.)

**Why the VM's clock is 295 ms off.** The VM's chronyd (PID 340, `-F 1` seccomp filter) has
exactly one source, `refclock PHC /dev/ptp0 poll 2 dpoll 2`. That device is **ptp_kvm**: its
"read" is a hypercall, `KVM_HC_CLOCK_PAIRING`, that asks the host for a (wall-clock, TSC) pair
(`drivers/ptp/ptp_kvm_x86.c:110-120`). `dmesg` holds 1,727 copies of
`clock pairing hypercall ret 18446744073709551521`, which is −95 = `KVM_EOPNOTSUPP`. The host's
`kvm_pv_clock_pairing()` returns that when its own clocksource is not TSC-based, when the vCPU
is in TSC catch-up mode, or for a non-wallclock request (`arch/x86/kvm/x86.c:7254-7270`). Which
one applies on the host is an inference I cannot check. `chronyc sources` shows
`#? PHC0 ... Reach 0`, tracking shows stratum 0 and "Not synchronised", and `adjtimex` says
`STA_UNSYNC`.

**Experiment: free-running drift.** For 15 minutes, every ~22 s: read MONOTONIC and
MONOTONIC_RAW back to back, and take the min-delay of 4 SNTP queries each to Cloudflare and
Google (`drift.py`). Linear fits:

| Quantity | Slope | Meaning |
|---|---|---|
| MONOTONIC − MONOTONIC_RAW | −0.0003 ppm over 910 s, 40 points (−6.3 to +0.2 µs scatter from the read gap; one 172 µs preemption outlier dropped) | zero, as expected: `adjtimex freq = 0`, so MONOTONIC runs at the raw rate |
| offset to Google | −0.445 ppm (295.530 → 295.209 ms) | the VM's clock gains ~0.45 µs per second on UTC |
| offset to Cloudflare | −0.471 ppm (295.479 → 295.142 ms) | same, noisier path |
| chronyd -x frequency estimate | 0.461 ppm fast (skew 0.29) | chrony's regression agrees |

On a disciplined machine MONOTONIC − RAW would grow at the NTP frequency correction: the ppm
the daemon applies. Here both are 0, because nothing disciplines the clock. The ~0.45-0.47 ppm
is the kvm-clock rate error as seen from outside. That is ~40 ms per day: the 295 ms offset
would take ~7 days to build up at this rate. Uptime is 13 h (≈ 22 ms at this rate), so most of
the offset must have been inherited at boot (inference).

## 8. Why distributed databases care

A single machine only needs time to move forward (MONOTONIC). A distributed database wants
**timestamps from different machines to be comparable**: "transaction A committed before B
started, so B must see A". That works only if clock error is *bounded* and the bound is *known*:

- **Spanner's TrueTime** returns an interval `[earliest, latest]`, with ε ≈ 1-7 ms from GPS and
  atomic clocks per datacenter. Commit waits out about 2ε. See
  [44-spanner-cockroachdb.md](44-spanner-cockroachdb.md), section 1. TrueTime is the
  selection algorithm's interval from section 5 turned into an API.
- **CockroachDB** assumes `--max-offset` 500 ms by default and handles uncertainty with read
  restarts. Nodes whose offset exceeds the limit shut themselves down (44-spanner-cockroachdb.md).

Numbers from this VM put those designs in perspective:

| Situation (measured or simulated here) | Error |
|---|---|
| this VM, undisciplined, after 13 h uptime | **295 ms** (59% of CockroachDB's 500 ms budget) |
| a bad pool.ntp.org server, single samples | ~200 ms, ±470 ms scatter |
| smeared vs non-smeared server at a leap | 500 ms |
| 2.5 ms bias on a 60-70 ms internet path | 2-2.5 ms |
| asymmetric 10/0 ms path, chrony fully "locked" | 5.4 ms, SD 24 µs |
| chrony against a 0.6 ms-away stratum 1 | ±0.5 ms bound, 28 µs RMS |
| PTP with hardware stamps, symmetric (sim) | ~6 ns noise |

The lesson matches TrueTime's design: the useful output of time sync is not the offset but the
**error bound**. A database needs an ε it can trust, which means monitoring the root distance
and treating a missing or unsynchronized source as "ε = unknown". The `STA_UNSYNC` bit and
`maxerror = 16 s` on this VM are exactly such a signal, and a careful system would read them.
NTP itself runs over the same internet plumbing (anycast addresses such as 162.159.200.1 and
216.239.35.4, DNS-based pools) covered in [42-dns-bgp.md](42-dns-bgp.md).

## Things that make time sync special

- **Rate first, offset second.** Every good discipline estimates frequency (kernel PLL/FLL,
  chrony's regression slope) and removes offset gradually. Steps are a last resort.
- **The kernel never edits the counter.** NTP changes `mult` by ±1 per tick and compensates
  `xtime_nsec`, so time is continuous and monotonic even while being corrected.
- **Five clocks, one counter, three offsets.** REALTIME, TAI and BOOTTIME are MONOTONIC plus
  `offs_real`, `offs_tai`, `offs_boot`. Only MONOTONIC_RAW has its own unsteered accumulator.
- **Asymmetry is undetectable.** NTP and PTP can only bound it by delay/2. My namespace run
  produced a 5.4 ms error that chrony reported with 24 µs precision.
- **Intervals, not points.** Marzullo/NTP selection, chrony's `lo_limit/hi_limit`, and TrueTime
  all reason about error bounds. A server with a wide honest interval is never a falseticker.
- **Leap seconds break POSIX time.** Kernels repeat a second, Google smears 11.6 ppm over a day.
  Mixing the two costs 0.5 s.
- **Virtual machines add a layer.** kvm-clock rescales the host's TSC, and ptp_kvm asks the host
  for the time by hypercall. When that hypercall fails, as here, the guest drifts silently.

## Where to start reading

1. RFC 5905 sections 8 (on-wire protocol), 10 (clock filter), 11.2 (selection, cluster,
   combine), and `root_dist()` in appendix A.5.5.2.
2. `kernel/time/timekeeping.c`: `timekeeping_cycles_to_ns` (457), `__timekeeping_advance`
   (2610), `timekeeping_adjust` and `timekeeping_apply_adjustment` (2351-2500),
   `accumulate_nsecs_to_secs` (2506).
3. `kernel/time/ntp.c`: `ntp_update_offset` (297), `second_overflow` (606), `ntp_adjtimex`
   (1012), then `include/linux/timex.h:120-151` for the constants.
4. `lib/vdso/gettimeofday.c` (`do_hres`, 176) and `arch/x86/include/asm/vdso/gettimeofday.h`
   (`vread_pvclock`, 93).
5. `arch/x86/kernel/kvmclock.c` and `arch/x86/include/asm/pvclock.h`. Then `tsc.c`
   (calibration, `clocksource_tsc`) and the watchdog in `kernel/time/clocksource.c:120-160`.
6. chrony `ntp_core.c` around line 2100-2271 (offset/delay and tests A-D), then
   `sourcestats.c:SST_DoNewRegression` and `regress.c:RGR_FindBestRegression`, then
   `sources.c:SRC_SelectSource`, then `reference.c` and `sys_generic.c`.
7. Google's leap smear page, then RFC 8915 sections 4-5 for NTS.
8. For PTP: linuxptp's `ptp4l(8)` and `phc2sys(8)` man pages, and `drivers/ptp/` in the kernel.

---

[← 67. Load balancers](67-load-balancers.md) · [Index](README.md) · [69. Tor →](69-tor.md)

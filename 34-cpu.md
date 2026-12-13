# The CPU, as a programmer sees it through microbenchmarks

Source read: `torvalds/linux` at `6628e7d` (2026-11-01, `v7.4-rc1`, the existing sparse checkout,
read with `git show HEAD:<path>`): `arch/x86/kernel/cpu/{bugs.c,common.c,cacheinfo.c,proc.c,scattered.c}`,
`arch/x86/include/asm/{cpufeatures.h,nospec-branch.h,barrier.h}`, `arch/x86/entry/entry_64.S`,
`arch/x86/lib/getuser.S`, `drivers/base/cpu.c`. Vendor documents: the **Intel 64 and IA-32
Architectures Optimization Reference Manual, Vol. 1** (order 248966-050, April 2024. Edition 051
from October 2026 exists. I read 050.), the **Software Optimization Guide for the AMD Zen4
Microarchitecture** (57647 rev 1.00), **Agner Fog's** `microarchitecture.pdf`, and **uops.info**
instruction pages (ADDSD, MULSD, DIV r64).
Experiments: about a dozen small C programs, built with **gcc 12.2.0** (Debian) at `-O2` (with other
flags where I say so). Each prints the CPU model first, pins itself to CPU 0, and keeps the best
(or median) of many repeats. Timing uses `clock_gettime(CLOCK_MONOTONIC)` (vDSO) and `rdtsc`.
The test machine is a VM: a **1-vCPU KVM guest** (Firecracker, `virtio_mmio` devices on the kernel
command line), guest kernel **6.1.158**, about 2 GB RAM, and other jobs share the host. **perf 6.1**
is installed, but `perf stat -e cycles,instructions` prints `<not supported>`. The guest has no
PMU (`/sys/bus/event_source/devices` lists only `breakpoint msr software tracepoint uprobe`), so
only software events such as `page-faults` work. Every number below therefore comes from timing,
not from counters, and it includes virtualization effects: nested page tables, a host that
schedules other tenants, and a CPUID that is not the real CPU's (section 7). The guest kernel
(6.1) is much older than the source I read (7.4-rc1). The sysfs strings I quote match both.

## What it is

From the programmer's side a CPU looks simple: it runs your instructions one after the other,
and each load reads memory. Neither statement is true inside. A modern x86 core:

- **fetches and predicts** far ahead of the instruction that is "current", guessing every
  branch. A wrong guess throws away the work done on the wrong path.
- **renames registers and runs instructions out of order**. Any instruction whose inputs are
  ready can run, on one of several execution ports. The core then **retires** results in program
  order, so the program can't tell. Speed then depends on *dependency chains* more than on
  instruction counts.
- **hides memory behind caches**: a 48 KiB L1, an L2 of about 1–2 MiB, a big shared L3, then DRAM.
  Each level costs about 3–10× more than the one before. Virtual addresses are translated by
  **TLBs**, which are caches of the page tables.
- **runs SIMD** instructions that work on 16, 32 or 64 bytes at once.
- **keeps caches coherent** between cores in 64-byte lines. That makes atomics and shared writes
  cost far more than plain ones.

Analogy: a restaurant kitchen with one head chef who reads the recipe in order but has ten cooks.
The chef hands out every step whose ingredients are ready, guesses which way "if the customer wants
dessert" goes before the customer has said so, and keeps the most-used ingredients on the counter
(L1), in the fridge (L2), in the cellar (L3) and at the market (DRAM). The recipe's line count
tells you little about service time. Waiting between steps and walking to the cellar decide it.

```mermaid
flowchart TD
    fe["Front end<br/>branch predictor, fetch, decode, uop cache<br/>mispredict: about 7.6 ns lost"] --> ren["Rename and allocate<br/>add reg,imm and some movs finish here"]
    ren --> sch["Scheduler: out of order<br/>runs whatever has its inputs"]
    sch --> alu["Integer ports<br/>add 1 cycle, imul 3, div 15"]
    sch --> vec["Vector/FP ports<br/>addsd 2, mulsd 3, AVX-512 FMA"]
    sch --> lsu["Load/store ports"]
    lsu --> tlb["DTLB, then STLB<br/>miss: page walk about 36 ns here"]
    lsu --> l1["L1d 48 KiB<br/>1.2-1.4 ns = 5 cycles"]
    l1 --> l2["L2 about 1.25-2 MiB<br/>4.6 ns = 16-19 cycles"]
    l2 --> l3["L3 shared, VM says 54 MiB<br/>47-60 ns measured"]
    l3 --> dram["DRAM<br/>120-170 ns, 17-28 GB/s per core"]
    alu --> rob["Retire in program order"]
    vec --> rob
    lsu --> rob
```

### How the measurements work (and which numbers to trust)

- **The model string is not the whole truth.** `/proc/cpuinfo` says `Intel(R) Xeon(R) Processor
  @ 2.60GHz`, family 6, **model 106** (`0x6a`, Ice Lake-SP), and `lscpu` reports L1d 48 KiB,
  L2 1.3 MiB, L3 54 MiB. Section 7 shows that the hardware underneath is newer than Ice Lake.
- **Three different clocks.** The TSC ticks at **2.100 GHz**: I measured `rdtsc` against
  `clock_gettime` over 0.5 s three times, and every run gave 2.1000. The brand string says
  2.60 GHz. The core itself runs at **about 1.4–4.1 GHz** and drifts while the host balances its
  tenants. So `rdtsc` cannot count core cycles.
- **Cycles come from a reference chain.** A chain of dependent `add reg,reg` runs at exactly 1 per
  core cycle on every x86 core since the Pentium Pro. To report a cost in cycles, I time an add
  chain right before the test and divide. For the instruction tables I take the median ratio over
  21 back-to-back pairs (`ilp.c`). One trap: I first used `add $1,%reg` as the reference and got
  "19.7 GHz". This core finishes immediate adds at rename with zero latency (Agner Fog,
  `microarchitecture.pdf` §13: "Integer addition with a small immediate constant has zero latency
  in some cases"). My immediate-add chain ran at 0.046–0.061 ns per add, against 0.247 ns for
  `add reg,reg`.
- **Noise.** The host is shared. The same DRAM test gave 3.6, 5.3 and 9.3 GB/s in three runs
  minutes apart, then 17.5 GB/s once I interleaved all tests in rounds and kept the best of 25.
  Treat DRAM-level numbers as ±30 %. L1 and L2 numbers and instruction latencies repeat to within
  2 %.

## 1. The memory hierarchy: pointer chasing finds L1, L2, L3, DRAM and the TLB

**The idea.** A cache is a small fast memory that keeps recently used 64-byte **lines**. To see
each level, make every load depend on the one before it (`p = *p`) and visit the lines of a buffer
in a random cyclic order. Then the out-of-order core and the prefetchers can't hide anything, and
time per load equals load-to-use latency. Grow the buffer from 4 KiB to 128 MiB, and the latency
steps up each time the working set stops fitting in a level.

**What the documents say.** Intel's manual describes this exact experiment ("varying the access
stride … when populating the array for circular pointer chasing", §9.5.3). For the core family the
manual's Figure 2-2 (§2.4, Golden Cove) shows a "48KB DCU" and "1.25MB Client / 2MB Server MLC"
(mid-level cache = L2). Agner Fog's Table 13.1 (Alder Lake P core = Golden Cove) gives L1d
"48 kB, 12 way … latency 5" and L2 "1280 kB … latency 15". AMD's Zen 4 guide (57647 §2.6) has
"a 4- or 5- cycle integer load-to-use latency" for L1, L2 "no less than 14 cycles", and an L3
"average load-to-use latency of 50 cycles".

The sizes `lscpu` prints come from CPUID leaf 4. The kernel multiplies four fields
(`arch/x86/kernel/cpu/cacheinfo.c:232`):

```c
id4->size = (ecx.split.number_of_sets          + 1) *
	    (ebx.split.coherency_line_size     + 1) *
	    (ebx.split.physical_line_partition + 1) *
	    (ebx.split.ways_of_associativity   + 1);
```

I read leaf 4 myself. L2 is 20 ways × 1024 sets × 64 B = **1280 KiB**, L3 is **55296 KiB**. The
hypervisor fills these values in, so they describe the CPU model the VM claims to be.

**Experiment** (`chase.c`). One pointer per 64-byte line, a Fisher–Yates shuffle into one cycle,
and 21 alternating repeats of a 4 KiB-page buffer (`MADV_NOHUGEPAGE`) and a huge-page buffer
(`MADV_HUGEPAGE`, `smaps_rollup` showed `AnonHugePages: 131072 kB`). Core clock about 3.6–4.1 GHz.

| working set | 4 KiB pages | 2 MiB pages | what fits |
|---|---|---|---|
| 4–48 KiB | 1.37–1.47 ns (5.0 cycles) | 1.37–1.45 ns | L1d (48 KiB) |
| 64–384 KiB | 4.5–4.8 ns (16–17 cycles) | 4.6–4.75 ns | L2 |
| 512 KiB | 5.32 | 4.84 | L2 |
| 1024 KiB | 6.91 | 4.61 | L2 (4K pages: L1 DTLB misses add up) |
| 1536 KiB | 12.03 | 5.76 | L2 limit (more than lscpu's 1280 KiB still fits) |
| 2048 KiB | 40.76 | 26.41 | spills into L3 |
| 3–8 MiB | 47.9–52.2 | 45.5–47.3 | L3 |
| 12–24 MiB | 57–66 | 50–60 | L3 |
| 32 MiB | 78.75 | 67.28 | L3 to DRAM transition |
| 48 MiB | 109.63 | 93.01 | mostly DRAM |
| 128 MiB | 141.95 | 120.37 | DRAM |

(The 64 MiB point read 235/253 ns in this run and 98–105 ns in two others, so a neighbour was
busy. I left it out of the chart. A separate huge-page run at 256 and 384 MiB gave 151–165 ns on a
quiet run and 276–534 ns on a busy one.)

```mermaid
xychart-beta
    title "Load latency ns: bars 4 KiB pages, line 2 MiB pages"
    x-axis ["32K", "64K", "512K", "1M", "1.5M", "2M", "4M", "8M", "16M", "32M", "48M", "128M"]
    y-axis "ns per load" 0 --> 150
    bar [1.37, 4.61, 5.32, 6.91, 12.03, 40.76, 48.93, 52.18, 57.26, 78.75, 109.63, 141.95]
    line [1.37, 4.62, 4.84, 4.61, 5.76, 26.41, 46.71, 47.34, 49.78, 67.28, 93.01, 120.37]
```

Compared with lscpu:

- **L1: exact.** The step comes between 48 and 64 KiB, at 5 cycles. Agner says 5.
- **L2: larger than lscpu says.** With huge pages, 1536 KiB still costs 5.8 ns, and the big jump
  waits until 2 MiB. That fits the "2MB Server MLC" in Intel's figure better than the 1280 KiB that
  CPUID reports (my inference). 16–19 cycles is close to Agner's 15.
- **L3: slow and not 54 MiB of mine.** 47–60 ns is about 200 cycles. That is 3× the desktop
  number in Agner's table (65 cycles). My reading: a large server mesh (each L3 slice sits on a
  different tile) plus other tenants that use the same L3. Latency starts to climb at 32 MiB, well
  before 54 MiB.
- **DRAM: 120–170 ns.** The huge-page column is lower everywhere past L2, because with 4 KiB pages
  a random load also misses the TLB.

### The TLB, measured on its own

**The idea.** Every load needs its virtual page translated. The L1 DTLB holds a few dozen entries,
and the second-level STLB holds a few thousand. Intel's manual says Golden Cove raised the "number
of entries for 4K pages in the load DTLB … from 64 to 96" (§2.4). AMD Zen 4 has a 72-entry L1 DTLB
and a 3072-entry L2 DTLB (57647 §2.7). A miss in both means a **page walk** through four levels of
page tables. In a VM it is a two-dimensional walk: each guest page-table level is itself a guest
physical address that the host has to translate (my summary of how nested paging works, not
measured here).

**Experiment** (`tlb.c`). To separate the TLB from the data caches, touch **one random line per
4 KiB page** in random page order. 1024 pages then span 4 MiB but hold only 64 KiB of data. The
same code with `MADV_HUGEPAGE` needs only one TLB entry per 512 such pages.

| pages touched | span | data | 4 KiB pages | 2 MiB pages |
|---|---|---|---|---|
| 8–64 | ≤ 256 KiB | ≤ 4 KiB | 1.21 ns | 1.21–1.45 ns |
| 128 | 512 KiB | 8 KiB | **2.93** | 1.21 |
| 512 | 2 MiB | 32 KiB | 3.21 | 1.49 |
| 1024 | 4 MiB | 64 KiB | 9.31 | 4.17 (L2 data) |
| 4096 | 16 MiB | 256 KiB | 18.03 | 4.31 |
| 16384 | 64 MiB | 1 MiB | **40.49** | **4.82** |
| 32768 | 128 MiB | 2 MiB | 106.44 | 38.74 (data spills L2) |

```mermaid
xychart-beta
    title "ns per page touched: bars 4 KiB, line huge pages"
    x-axis ["64", "128", "512", "1024", "2048", "4096", "8192", "16384", "32768"]
    y-axis "ns per load" 0 --> 110
    bar [1.21, 2.93, 3.21, 9.31, 13.97, 18.03, 26.73, 40.49, 106.44]
    line [1.21, 1.21, 1.49, 4.17, 4.65, 4.31, 4.14, 4.82, 38.74]
```

The huge-page line shows only cache effects (L1 → L2 at 1024 pages, L2 → L3 at 32768). The gap
between the bars and the line is the translation cost:

- **Beyond about 64–96 pages** (the L1 DTLB): +1.7 ns per load (3.21 vs 1.49 at 512 pages, data
  in L1). That is an STLB hit, about 7 cycles.
- **Beyond the STLB** (thousands of entries, so 8–16 MiB of 4 KiB pages): +36 ns per load at
  64 MiB (40.5 vs 4.8, data in L2). The page walk costs **8× the data access itself.**
- **Independent loads hide much of it.** The same pages read in order with independent loads cost
  0.6 ns up to 2048 pages, and 4.8–6.8 ns beyond, against 0.55–0.75 ns with huge pages. The core
  overlaps several walks.

THP is in `[madvise]` mode here (`/sys/kernel/mm/transparent_hugepage/enabled`), so a program only
gets huge pages if it asks. The one hardware-free counter that works shows the other side of
huge pages. Touching 256 MiB took **65,594 page faults** with 4 KiB pages and **185** with
`MADV_HUGEPAGE` (`perf stat -e page-faults`). Wall time was about the same, 114 vs 112 ms,
because zeroing 256 MiB dominates either way. PostgreSQL's `huge_pages` setting
([23-postgresql.md](23-postgresql.md)) and the JVM's `-XX:+UseLargePages`
([29-jvm-hotspot.md](29-jvm-hotspot.md)) exist for this STLB-miss cost.

## 2. Bandwidth, prefetchers, and memory-level parallelism

**The idea.** Latency is the cost of one load that waits. Bandwidth is how many bytes per second
flow when loads don't wait for each other. The gap between the two comes from **memory-level
parallelism** (many misses in flight at once) and from **hardware prefetchers**, which spot a
pattern and request lines before the program asks. Intel's manual lists the L2 prefetchers and
says: "They prefetch only inside page boundary (4 KBytes)" (§3.7.3), and "It will not prefetch
across a 4-KByte page boundary" (§9.5). AMD lists five data prefetchers: L1 Stream, L1 Stride,
L1 Region, L2 Stream, L2 Up/Down (57647 §2.12.1). The newest Intel server core even adds an
"Array of Pointers (AOP) hardware prefetcher" that "treats the data prefetched for a constant
stride load as a pointer" (§2.1.1.5, Redwood Cove).

**Experiment** (`bw.c`). A 128 MiB array (twice what the VM claims as L3), 15 tests run in
rotation for 25 rounds, keeping the best time of each. Reads are summed with 4 independent
accumulators.

| access pattern | result |
|---|---|
| sequential read, 16 KiB (L1) | 106 GB/s |
| sequential read, 512 KiB (L2) | 95 GB/s |
| sequential read, 16 MiB (L3) | 25 GB/s |
| sequential read, 128 MiB (DRAM) | 17.5 GB/s |
| `memset` 128 MiB (write) | 24 GB/s |
| stride 64 B (1 load per line) | 2.40 ns/line = 26.7 GB/s of lines |
| stride 128 B | 3.96 ns/line |
| stride 256 B | 8.01 ns/line |
| stride 512 B / 4096 B | 9.6 / 7.1 ns/line |
| random 8-byte reads, independent | 7.69 ns each |
| … with `__builtin_prefetch` 64 ahead | 6.34 ns each |
| random reads, **dependent** (chase) | **66.96 ns** each |

What it shows:

1. **Random independent reads are 9× faster than dependent ones** (7.7 vs 67 ns) on the same
   lines, with no prefetcher involved. The out-of-order core keeps about 9 misses in flight at
   once. This is why a hash join that probes many keys at once is faster than a linked list walk
   of the same size.
2. **The prefetchers like small strides.** Per line touched, stride 64 B costs 2.4 ns, 128 B
   costs 4.0, and 256 B or more costs 8–10 ns. Large strides leave a whole page behind after a
   few lines, and the streamer stops at page boundaries.
3. **Software prefetch helps a little at most.** 64 iterations ahead gave 18 % in this run. In
   noisier runs it went from 24.6 to 13.2 ns, or got worse at short distances. Intel's §9.5.6
   explains why: the right distance "is processor- and platform-dependent", and §11.5.3 warns
   against "excessive software prefetches".
4. **SIMD dot products read DRAM faster** (28 GB/s, section 5) than my scalar sum (17.5 GB/s).
   The difference is how many loads the loop keeps in flight.

## 3. Branch prediction: sorted vs unsorted, and the branchless versions

**The idea.** The core fetches about 20 cycles ahead of execution, so it must guess every
conditional branch before the condition is known. When the guess is wrong, everything fetched
after the branch is thrown away. Intel's §3.4.1.1 "Eliminating Branches" (Example 3-3, "Eliminating
Branch with CMOV Instruction") recommends `cmov` and masks for branches that can't be predicted.
AMD gives a misprediction penalty "from 11 to 18 cycles … The common case penalty is 13 cycles"
for Zen 4 (57647 §2.8) and says "replacing known hard-to-predict branches with conditional mov
instructions can improve performance". Agner measured more than 20 cycles on Alder Lake (§13.1).

**Experiment** (`branch.c`). Sum the elements ≥ 128 of 65,536 random bytes stored as ints,
unsorted and then sorted.

**First surprise: gcc removed the branch.** At `-O2`, gcc 12 compiles the plain
`if (d[i] >= 128) s += d[i];` with no jump:

```asm
.L4:	movslq	(%rdi), %rax
	movq	%rax, %rcx
	addq	%rdx, %rax
	cmpl	$127, %ecx
	cmovg	%rax, %rdx        ; s = (x > 127) ? s + x : s
	addq	$4, %rdi
	cmpq	%rdi, %rsi
	jne	.L4
```

To get a real branch I compiled the same source with
`__attribute__((optimize("no-if-conversion","no-if-conversion2")))`. That gives
`cmpl $127,%eax; jle .L10; addq %rax,%rdx`. Results, ns per element, best of 31:

| version | unsorted | sorted |
|---|---|---|
| `if`, plain gcc -O2 (became `cmovg`) | 0.572 | 0.588 |
| `if`, if-conversion off (real `jle`) | **4.100** | **0.295** |
| ternary `v >= 128 ? v : 0` (`cmovg`) | 0.572 | 0.588 |
| mask `x & -(x >= 128)` (`setg`, `neg`, `and`) | 0.429 | 0.442 |

- The real branch is **14× slower on random data** than on sorted data. Half the branches go
  each way at random, so about half mispredict. (4.10 − 0.295) / 0.5 = **7.6 ns per
  misprediction**, about 30 cycles at the 4.1 GHz the add chain showed. That is more than AMD's 13
  and in the range of Agner's "sometimes exceeding 20".
- **Branchless code doesn't care about the order of the data**, but it costs more than a perfectly
  predicted branch (0.43–0.59 vs 0.295 ns). The `cmov` version is slow for a second reason: it
  turns the sum into a 2-instruction dependency chain (`add` then `cmov`) per element.
- The sorted-then-branchy version wins, if sorting is free. Usually it isn't.

**How much history can the predictor learn?** The same branch now sees a random pattern with
exactly half taken that repeats every P elements:

```mermaid
xychart-beta
    title "Branch on random pattern of period P, ns per element"
    x-axis ["2", "8", "16", "64", "256", "1024", "4096", "8192", "16384", "32768", "65536"]
    y-axis "ns per element" 0 --> 4
    bar [0.271, 0.271, 0.632, 0.663, 0.704, 0.740, 0.704, 1.695, 3.232, 3.634, 3.798]
```

A period-4096 random pattern costs only 0.70 ns, so the predictor recalls most of 4096 outcomes
from recent history (TAGE-style predictors index tables by long global histories, as the AMD guide
and Agner describe). At 8192 and above it falls apart, to nearly the fully random cost. I can't
tell from timing alone how much of that is history length and how much is table size.

## 4. Out-of-order execution: latency, throughput, and independent chains

**The idea.** Every instruction has a **latency** (cycles until its result is usable) and a
**throughput** (how often a new one can start, given the ports it uses). A dependency chain runs
at the latency. Independent work runs at the throughput. The core finds independent work itself,
inside a window of a few hundred instructions. The programmer's job is to give it some.

```mermaid
flowchart TD
    subgraph one["K = 1: one accumulator"]
        a1["s += a0"] --> a2["s += a1"] --> a3["s += a2"] --> a4["s += a3"]
    end
    subgraph four["K = 4: four accumulators"]
        b1["s0 += a0"] --> b5["s0 += a4"]
        b2["s1 += a1"] --> b6["s1 += a5"]
        b3["s2 += a2"] --> b7["s2 += a6"]
        b4["s3 += a3"] --> b8["s3 += a7"]
    end
    one --> r1["each add waits 2 cycles for the previous one<br/>measured 2.00 cycles per element"]
    four --> r2["4 chains overlap, 2 adds start per cycle<br/>measured 0.52 cycles per element"]
```

**Experiment** (`ilp.c`, `gcc -O2 -fno-tree-vectorize` so only ILP changes). Latency is timed as
a chain of 16 identical instructions per loop pass. Throughput uses 8 independent chains. Each
value is the median ratio to an `add reg,reg` chain over 21 pairs, and it repeated within ±0.1
across 3 runs. I compare with uops.info for Ice Lake (what CPUID claims) and for newer cores:

| instruction | measured latency | measured throughput | uops.info Ice Lake | uops.info newer |
|---|---|---|---|---|
| `add r64,r64` | 1.00 | — | 1 | 1 |
| `add r64,imm` | ~0.2 (eliminated) | — | 1 | 0 in some cases (Agner §13) |
| `imul r64,r64` | 3.0 | 1.0 | 3 / 1 | 3 / 1 |
| `div r64` (64-bit dividend) | 15.0 | 10.0 | 14–18 / 10 | ADL-P 14–18 / 10; Skylake 35–88 / 21 |
| `div r32` | 12.0 | — | | |
| `addsd` | **2.0** | 0.50 | **4** / 0.5 | 2 on ADL-P, EMR, MTL-P |
| `mulsd` | **3.0** | — | 4 | 4 on ADL-P, EMR; **3 on MTL-P, ARL-P** |
| `divsd` | 13.1 | — | | |
| `sqrtsd` | 13.1 | — | | |
| L1 load-to-use (`mov (%rax),%rax`) | 5.0 | — | | Agner: 5 |

Then the sum of 4096 doubles held in L1, with K independent accumulators:

| K | cycles per element |
|---|---|
| 1 | 2.00 (= `addsd` latency) |
| 2 | 1.01 |
| 4 | 0.52 |
| 8 | 0.52 (= 2 loads and 2 adds per cycle, throughput bound) |

What it shows:

- **Throughput can be several times the latency.** `imul` has latency 3 but starts one per cycle,
  so three independent multiplies cost as much as one. With 4 accumulators the sum runs 4× faster
  from the same instruction count. This is why compilers won't reassociate a floating-point sum
  without `-ffast-math`: K accumulators give a different rounding.
- **Division is the expensive one.** At 10–15 cycles, one `div` costs as much as 15 `add`s.
  Compilers turn division by a constant into a multiply and a shift for this reason. The
  Skylake row (35–88 cycles) shows how much newer cores improved it.
- **This "Ice Lake" isn't one.** Ice Lake has 4-cycle `addsd` and `mulsd`. I measured 2 and 3.
  Together with the zero-latency immediate adds, the latencies match a Redwood Cove-class core
  (uops.info MTL-P: addsd 2, mulsd 3) better than Ice Lake or Golden Cove/EMR (mulsd 4).
  Section 7 adds more evidence. This is an inference from timing, not something the VM reports.

## 5. SIMD: scalar vs auto-vectorized vs intrinsics

**The idea.** SIMD instructions apply one operation to a whole vector register: 4 floats in SSE
(128-bit), 8 in AVX2 (256-bit), 16 in AVX-512. `/proc/cpuinfo` lists `avx2`, `fma`, `avx512f`,
`avx512bw`, `avx512vl`, `avx512_vnni` and more. Intel's Table 2-3 (§2.4) gives the Golden Cove FMA
stacks as "3x256-bit 2x512-bit". AMD's Zen 4 runs AVX-512 on 256-bit datapaths: "the scheduler uses
two consecutive cycles to issue a 512-bit operation. The peak FLOPS are the same for 512-bit
operations compared to 256-bit" (57647 §2.11). So AVX-512 only doubles peak FLOPS on cores that
really have 512-bit units. Vectorized query engines ([11-columnar-analytics.md](11-columnar-analytics.md))
and the LLVM loop vectorizer ([13-compilers-llvm-rust.md](13-compilers-llvm-rust.md)) build on this.

**Experiment** (`simd/`). A float dot product `s += a[i] * b[i]`. The same C file is compiled six
times with different flags, and three hand-written intrinsic versions use 4 accumulators each
(`_mm_mul_ps`/`_mm_add_ps`, `_mm256_fmadd_ps`, `_mm512_fmadd_ps`). What gcc emitted, counted with
`objdump`:

| build | instructions in the loop |
|---|---|
| `-O2 -fno-tree-vectorize` | `mulss`, `addss` (scalar) |
| `-O2` | `mulss`, `addss`: gcc 12 doesn't vectorize at -O2 |
| `-O3` | `mulps` but 4 sequential `addss`: products vectorized, sum not (FP order) |
| `-O3 -ffast-math` | `mulps`, `addps` |
| `-O3 -ffast-math -mavx2 -mfma` | `vfmadd231ps` on `%ymm` |
| `… -mavx512f -mprefer-vector-width=512` | `vfmadd231ps` on `%zmm` |

Results, best of 201 (L1) or 9 (DRAM):

| version | n = 4096 (32 KiB, L1) | n = 16 M (128 MiB, DRAM) |
|---|---|---|
| scalar | 0.475 ns/el, 4.2 GFLOP/s | 0.659 ns/el |
| auto, gcc -O2 | 0.504 ns/el, 4.0 | 1.091 |
| auto, gcc -O3 | 0.473 ns/el, 4.2 | 0.532 |
| auto, -O3 -ffast-math (SSE) | 0.115 ns/el, 17.3 | 0.291 |
| auto, + AVX2 + FMA | 0.104 ns/el, 19.2 | 0.282 |
| auto, + AVX-512 | 0.052 ns/el, 38.8 | 0.285 |
| intrinsics SSE, 4 accumulators | 0.050 ns/el, 39.9 | 0.283 |
| intrinsics AVX2+FMA, 4 accumulators | 0.028 ns/el, 70.6 | 0.281 |
| intrinsics AVX-512, 4 accumulators | **0.019 ns/el, 105.3** | 0.281 |

```mermaid
xychart-beta
    title "Dot product in L1, GFLOP/s (higher is better)"
    x-axis ["scalar", "O3", "O3 fast-math", "AVX2 auto", "AVX-512 auto", "SSE intr", "AVX2 intr", "AVX-512 intr"]
    y-axis "GFLOP/s" 0 --> 110
    bar [4.2, 4.2, 17.3, 19.2, 38.8, 39.9, 70.6, 105.3]
```

What it shows:

- **Without `-ffast-math` nothing happens.** The sum is a single floating-point chain, and
  reordering it changes the result, so gcc won't vectorize it (`-O3` still does 4 `addss` in a row).
- **Auto-vectorized code uses one accumulator, so it is latency bound.** SSE at 0.115 ns per float
  is 0.46 ns per `addps`, about 2 cycles, which is the add latency. The AVX2 version (0.83 ns per
  8-float FMA, about 3.4 cycles) is nearly no faster than SSE, because the FMA's latency is longer.
  The SSE intrinsics with 4 accumulators beat gcc's AVX2 code. Section 4's lesson again, at vector
  width.
- **AVX-512 with 4 accumulators: 105 GFLOP/s, 25× scalar.** At about 4 GHz that is 26 FLOP per
  cycle. The 2×512-bit FMA ports could do 64. Each FMA needs two loads, so my guess is that load
  ports, not FMAs, are the limit here (inference: no counters to check).
- **From DRAM every version is equal** at 0.28 ns/element = **28 GB/s**. Once data comes from
  memory, SIMD only helps if it lets the loop issue loads faster. Columnar engines work on cache-sized
  batches for this reason.

## 6. Atomics, memory ordering, and false sharing (and what 1 vCPU can't show)

**The idea.** x86 is **TSO** (total store order): a core's stores become visible in program order,
and the only reordering a core does is letting a load pass its own earlier store to a different
address (through the **store buffer**). A `lock`-prefixed instruction (or `xchg` with memory) does
its read-modify-write atomically and also drains the store buffer, so it is a full barrier. That is
why `atomic_store` with `seq_cst` compiles to `xchg`, and `release` to a plain `mov`. The kernel
itself prefers a locked add to `mfence` for SMP barriers (`arch/x86/include/asm/barrier.h:53`):

```c
#define __smp_mb()	asm volatile("lock addl $0,-4(%%" _ASM_SP ")" ::: "memory", "cc")
```

**Experiment** (`atomics.c`, single thread, no contention, cycles as the median ratio to an add chain):

| operation (what gcc emitted) | ns | cycles |
|---|---|---|
| `add reg,reg` | 0.24 | 1.0 |
| `addq $1,mem`, same address each time (plain `x++`) | 0.24 | **1.0** |
| `addq $1,mem`, 4 different lines in turn | 0.50 | 2.1 |
| `lock addq $1,mem`, same address | 4.63 | **18.4** |
| `lock addq`, 4 different lines | 4.39 | 17.3 |
| `atomic_fetch_add` relaxed → `lock addq` | 4.72 | 18.4 |
| `xchg reg,mem` | 4.83 | 17.6 |
| CAS loop increment → `lock cmpxchg` | 7.72 | 31.5 |
| `atomic_store` seq_cst → `xchg` | 4.20 | 17.3 |
| `atomic_store` release → `mov` | 0.16 | 0.7 |
| `mfence` | 9.57 | 35.0 |

```mermaid
xychart-beta
    title "Uncontended memory operations, cycles each"
    x-axis ["x++", "release store", "lock add", "fetch_add", "xchg", "seq_cst store", "CAS loop", "mfence"]
    y-axis "cycles" 0 --> 36
    bar [1.0, 0.7, 18.4, 18.4, 17.6, 17.3, 31.5, 35.0]
```

- **A plain `x++` on memory costs 1 cycle.** That's not "load 5 + add 1 + store": the
  store-to-load path forwards the value without waiting. Agner describes zero-latency
  "fast forwarding" of 8/32/64-bit stores to later loads of the same address on recent Intel cores
  (§12.13).
- **Any locked RMW costs about 18 cycles even with no other core around.** The cost is draining the
  store buffer and the barrier, not the cache line. A **CAS loop costs about 31**: a load, then a
  `lock cmpxchg`. Prefer `fetch_add` when it fits. Go's run queue CAS
  ([09-go-runtime.md](09-go-runtime.md)) and PostgreSQL's buffer-state word and clock sweep
  `fetch_add` ([23-postgresql.md](23-postgresql.md)) each pay about this per operation at minimum.
- **`mfence` (35) costs twice a locked add (18)**, which is the kernel's reason above.
- `seq_cst` stores cost 25× `release` stores. On x86 the release semantics come free.

**False sharing.** Two threads increment their own counters. When both counters are in one
64-byte line, every write by one core takes the line away from the other core (invalidation, then
a transfer through L2/L3). Intel's §3.11.5 "Scalability With False Sharing" (on a 224-thread Xeon)
and §11.4.5 describe the cost and the fix: pad to the line size, read with
`CPUID.01H:EBX[15:8]` (`clflush size: 64` here).

`fs.c` runs this with two unpinned threads, counters 8 bytes apart vs 128 bytes apart:

| ns per increment | one thread, both counters | two threads, same line | two threads, 128 B apart |
|---|---|---|---|
| plain `(*c)++` | 0.27 | 0.26 | 0.27 |
| `lock xadd` | 4.46 | 4.52 | 4.45 |

No difference at all, and that's the honest result: **false sharing can't be measured on 1 vCPU.**
The two threads never run at the same time. The scheduler alternates them in multi-millisecond
slices (122 and 1887 involuntary context switches over the runs), so the line moves at most once
per slice instead of once per increment, and it never leaves this core's L1 anyway. What a real
multi-core run would show is a line-transfer cost on every write, typically tens of ns between
cores of one socket. That figure is from the literature, not measured here. To see it, run `fs.c`
on any machine with 2+ cores, pin the threads to different cores, and compare the two columns.

## 7. What the VM shows and hides: CPUID, Spectre mitigations, and the syscall cost

**CPUID is set by the hypervisor.** The kernel fills its feature words straight from CPUID
(`arch/x86/kernel/cpu/common.c:1037`, `cpuid_count(0x00000007, 0, …)` into
`c->x86_capability[CPUID_7_0_EBX]`), and `/proc/cpuinfo` prints every set bit by name
(`arch/x86/kernel/cpu/proc.c:104-107`). My `sys.c` reads CPUID directly:

```
cpuid 0: max leaf 22, vendor GenuineIntel
cpuid 1: family 6 model 106 (0x6a) stepping 6, hypervisor bit (ecx[31]) = 1
cpuid 7.0: avx2 1 avx512f 1 (ebx[16]) | avx512_fp16 0 (edx[23]) serialize 0 (edx[14]) | max subleaf 0
cpuid 7.1: avx_vnni 0 (eax[4]) avx512_bf16 0 (eax[5])
cpuid 7.2: BHI_CTRL 0 (edx[4])
cpuid 0x40000000 (hypervisor leaf): "KVMKVMKVM"
cpuid 0x40000010: TSC freq 0 kHz
```

CPUID says these features are missing, yet the instructions run. `probe.c` executes each one with
a `SIGILL` handler (encodings checked with `objdump`):

```
avx512f vaddps zmm                       executes
avx512_fp16 vaddph zmm (SPR+)            executes
avx_vnni vpdpbusd ymm VEX (ADL/SPR+)     executes
serialize (SPR/ADL+)                     executes
avx512_bf16 vcvtne2ps2bf16 (CPX/SPR)     executes
ud2 (control)                            SIGILL
```

A CPU can only run `vaddph` (AVX512-FP16) if it is Sapphire Rapids or newer. Together with
section 4's latencies (2-cycle `addsd`, 3-cycle `mulsd`, zero-latency immediate adds) and the
larger L2, my inference is that the host is a recent Xeon (Sapphire Rapids at the earliest, most
likely a Redwood Cove-based Xeon 6) behind a **CPU template that reports Ice Lake-SP**. Templates
like this let VMs migrate between hosts. The lesson for programmers: **check CPUID (or
`/proc/cpuinfo`) before using an instruction, and never run one CPUID doesn't report.** Hardware
support doesn't make it safe: the VM may move to a host without it, and the kernel won't save the
state of extensions it doesn't know about.

**Spectre in sysfs.** `drivers/base/cpu.c:682` creates the `vulnerabilities` directory, and each
file is a string chosen in `arch/x86/kernel/cpu/bugs.c`. On this guest:

| file | value |
|---|---|
| `meltdown`, `mds`, `l1tf`, `retbleed`, `srbds`, `tsx_async_abort`, `mmio_stale_data`, … | Not affected |
| `spectre_v1` | Mitigation: usercopy/swapgs barriers and __user pointer sanitization |
| `spectre_v2` | Mitigation: Enhanced / Automatic IBRS; IBPB: conditional; PBRSB-eIBRS: SW sequence; BHI: SW loop, KVM: SW loop |
| `spec_store_bypass` | Mitigation: Speculative Store Bypass disabled via prctl |
| `indirect_target_selection` | Mitigation: Aligned branch/return thunks |

Not affected by Meltdown means no page-table isolation, so `SWITCH_TO_KERNEL_CR3` costs nothing
(see [14-linux-kernel.md](14-linux-kernel.md)). The interesting part is **"BHI: SW loop"**.
Branch History Injection lets user code steer the kernel's indirect branches through the shared
branch history. The kernel source covers both the hardware and the VM case:

```c
/* arch/x86/kernel/cpu/common.c:1588-1595 */
	 * Intel parts with eIBRS are vulnerable to BHI attacks. Parts with
	 * BHI_NO still need to use the BHI mitigation to prevent Intra-mode
	 * attacks.  When virtualized, eIBRS could be hidden, assume vulnerable.
	 */
	if (!cpu_matches(cpu_vuln_whitelist, NO_BHI) &&
	    (boot_cpu_has(X86_FEATURE_IBRS_ENHANCED) ||
	     boot_cpu_has(X86_FEATURE_HYPERVISOR)))
		setup_force_cpu_bug(X86_BUG_BHI);
```

The hardware fix is a bit in `MSR_IA32_SPEC_CTRL`, `BHI_DIS_S`. It is advertised by CPUID
leaf 7.2 EDX bit 4 (`scattered.c:34`), and `spec_ctrl_bhi_dis()` (`bugs.c:2043`) uses it only if
`X86_FEATURE_BHI_CTRL` is set. My CPUID read shows `BHI_CTRL 0`: the hypervisor hides it, even
though a Sapphire-Rapids-or-newer host has it. So the guest falls back to the software loop
(`bugs.c:3548` prints "BHI: SW loop, KVM: SW loop"), and the comment above that loop
(`entry_64.S:1508`) describes this exact case:

```
 * It should be used on parts prior to Alder Lake. Newer parts should use the
 * BHI_DIS_S hardware control instead. If a pre-Alder Lake part is being
 * virtualized on newer hardware the VMM should protect against BHI attacks by
 * setting BHI_DIS_S for the guests.
```

```mermaid
flowchart TD
    a["Boot: CPUID says Ice Lake-SP model 0x6a<br/>hypervisor bit set, ibrs_enhanced set"] --> b{"Whitelisted as NO_BHI?"}
    b -- "no" --> c["setup_force_cpu_bug X86_BUG_BHI<br/>common.c:1595"]
    c --> d{"bhi_mitigation AUTO, attack vectors on?<br/>bugs.c:2083"}
    d -- "ON" --> e{"X86_FEATURE_BHI_CTRL?<br/>CPUID 7.2 EDX bit 4"}
    e -- "yes, real hardware" --> f["set BHI_DIS_S in SPEC_CTRL<br/>sysfs: BHI: BHI_DIS_S<br/>no per-syscall cost"]
    e -- "no, hidden by the VMM" --> g["force CLEAR_BHB_LOOP and CLEAR_BHB_VMEXIT<br/>sysfs: BHI: SW loop, KVM: SW loop"]
    g --> h["every syscall entry calls clear_bhb_loop<br/>entry_64.S:119"]
```

The syscall entry path (`arch/x86/entry/entry_64.S:87-121`, explained in
[14-linux-kernel.md](14-linux-kernel.md)) ends with three mitigation macros before `do_syscall_64`:

```asm
	/* clobbers %rax, make sure it is after saving the syscall nr */
	IBRS_ENTER
	UNTRAIN_RET
	CLEAR_BRANCH_HISTORY

	call	do_syscall_64		/* returns with IRQs disabled */
```

Each one is an `ALTERNATIVE` that boot code patches into a call or into nothing.
`CLEAR_BRANCH_HISTORY` becomes `call clear_bhb_loop` when `X86_FEATURE_CLEAR_BHB_LOOP` is set
(`nospec-branch.h:388`). The loop makes 5 calls, each running 5 taken jumps, then an `lfence`,
which overwrites the branch history buffer with harmless entries. On this guest I would expect
`IBRS_ENTER` and `UNTRAIN_RET` to patch to nothing: with eIBRS, IBRS stays on and isn't toggled
per entry, and retbleed is not affected. That is my reading of the sysfs strings, not a
disassembly of the running kernel.

**Experiment** (`sys.c`, 21 repeats, min and median):

| operation | min | median |
|---|---|---|
| `rdtsc` | 13.1 ns | 13.6 ns |
| `clock_gettime(MONOTONIC)` (vDSO, `kvm-clock`) | 22.5 ns | 26.9 ns |
| `syscall(SYS_getppid)` | **94.3 ns** | 98.2 ns |
| `syscall(SYS_getpid)` | 98.6 ns | 102.3 ns |
| user-space copy of `clear_bhb_loop` | 25.1 ns | 26.3 ns |
| `lfence` alone | 4.0 ns | 4.2 ns |
| `cpuid` leaf 0 (exits to the hypervisor) | **7217 ns** | 7480 ns |

```mermaid
sequenceDiagram
    participant U as user code
    participant E as entry_SYSCALL_64
    participant K as do_syscall_64
    U->>E: syscall instruction (about 94 ns round trip in total)
    E->>E: swapgs, CR3 switch is a no-op (no Meltdown, no PTI)
    E->>E: push pt_regs and clear registers
    E->>E: IBRS_ENTER and UNTRAIN_RET, patched out here (my reading)
    E->>E: CLEAR_BRANCH_HISTORY calls clear_bhb_loop (a user copy takes 25 ns)
    E->>K: call do_syscall_64
    K->>K: getppid, a few loads under RCU
    K-->>E: return
    E-->>U: sysret, branch predictor state now partly flushed
```

- **`getppid` costs 94–98 ns here, against the ~89 ns (87–94 ns host, 85–89 ns runc) measured in
  [15-containers.md](15-containers.md)** on a VM at an earlier date. Same order, within run-to-run
  and host-to-host variation, so I wouldn't read a trend from it.
- **The BHB clearing loop alone is about a quarter of it.** My user-space copy of `clear_bhb_loop`
  (same 5 × 5 call and jump shape, without the alignment `.skip`s) takes 25 ns. If the kernel's
  copy costs the same, a guest that could use `BHI_DIS_S` would make every syscall roughly 25 %
  cheaper. This estimate is my inference. I can't boot this guest with `spectre_bhi=off` to check.
- **`cpuid` is 7.2 µs**, 75 syscalls' worth, because every `cpuid` in a VM is a VM exit to the
  hypervisor. Code that runs `cpuid` in a hot path (some old feature-detection libraries did) is
  very slow in VMs. `rdtsc` doesn't exit (13 ns), and `clock_gettime` stays in user space through
  the vDSO and `kvm-clock`.
- **Spectre v1 in the source.** `getuser.S` clamps the user pointer with a `cmova` instead of
  branching on it, so a mispredicted bounds check can't load from a kernel address
  (`arch/x86/lib/getuser.S:40-44`, `cmp %rdx, %rax` / `cmova %rdx, %rax`). That's the "__user
  pointer sanitization" in the sysfs string.
- **Speculative Store Bypass is per process.** `prctl(PR_GET_SPECULATION_CTRL, PR_SPEC_STORE_BYPASS)`
  returns `0x3` (prctl-controllable, currently enabled). After `PR_SPEC_DISABLE` it returns `0x5`.
  I wrote a kernel with a store whose address arrives late (four dependent `imul`s) followed by an
  independent load chain, to see SSBD stop the load from going first: 1.204–1.208 ns per iteration
  with bypass allowed, 1.205–1.206 with SSBD. **No measurable difference.** Either my kernel
  doesn't depend on bypassing, or the host doesn't pass the SSBD bit through. I can't tell which
  without counters.

## Things that make a modern CPU special

- **Dependency chains decide speed, not instruction counts.** 4 accumulators made a sum 4× faster
  (2.00 → 0.52 cycles per element), and independent random reads ran 9× faster than dependent ones
  (7.7 vs 67 ns) on the same lines.
- **The memory hierarchy is a 100× staircase.** 1.2–1.4 ns in L1, 4.6 in L2, about 50 in L3 and
  120–170 ns in DRAM here, with a separate TLB staircase on top: a page walk added 36 ns per load
  at 64 MiB with 4 KiB pages, and huge pages removed it.
- **Prediction is so good that misprediction is the cost.** A random branch made a loop 14× slower
  (4.10 vs 0.295 ns), about 7.6 ns per miss. The predictor still learned a random pattern 4096
  outcomes long. gcc already uses `cmov` when it thinks the branch is unpredictable.
- **SIMD is 25× only when the loop is written for it.** 4.2 → 105 GFLOP/s in L1 with AVX-512
  intrinsics and 4 accumulators, but gcc's auto-vectorized code reached 39 at best, and nothing
  beats 28 GB/s once data comes from DRAM.
- **Atomics cost about 18 cycles before any contention**, and CAS loops about 31. Coherence and
  false sharing cost more, but a 1-vCPU VM can't show it.
- **Instructions get eliminated.** Immediate adds and same-address `x++` ran at 0–1 cycle,
  so a "chain of adds" isn't a reliable clock anymore.
- **In a VM the CPU is partly fiction.** The model (Ice Lake-SP), L2 size, feature bits and
  `BHI_CTRL` are what the hypervisor chose to report. The hidden `BHI_CTRL` bit pushes the guest
  kernel onto a software BHB-clearing loop that I estimate at a quarter of a 94 ns syscall.

## Where to start reading

1. Intel Optimization Reference Manual Vol. 1 (248966): §2.4 (Golden Cove core, Fig. 2-2,
   Table 2-3), §3.4.1 (branch prediction, Example 3-3 CMOV), §3.7 and Chapter 9 (prefetching,
   §9.5.3 pointer chasing, §9.5.6 prefetch distance), §3.11.5 and §11.4.5 (false sharing).
2. AMD Zen 4 Software Optimization Guide (57647): §2.6 caches, §2.7 TLBs, §2.8 branches,
   §2.11 FPU (512-bit split), §2.12.1 prefetchers, §2.15 LOCKs.
3. Agner Fog, `microarchitecture.pdf`: Chapter 3 (branch prediction, all processors), §12
   (Ice Lake, fast store forwarding) and §13 (Alder Lake / Golden Cove). His `instruction_tables.pdf`
   and uops.info (`https://uops.info/html-instr/<INSTR>.html`) for latency and throughput per core.
4. Linux: `arch/x86/kernel/cpu/common.c` (`get_cpu_cap`, `cpu_set_bug_bits` at `:1465`, the
   vulnerability tables around `:1300`), `arch/x86/kernel/cpu/bugs.c` (one `*_select_mitigation`
   per bug, the sysfs strings at the end), `arch/x86/include/asm/cpufeatures.h` (every flag name in
   `/proc/cpuinfo`), `arch/x86/entry/entry_64.S` (`entry_SYSCALL_64` at `:87`, `clear_bhb_loop` at
   `:1538`), `arch/x86/include/asm/barrier.h`, `arch/x86/kernel/cpu/cacheinfo.c`.
5. Try it:
   ```bash
   lscpu; grep -m1 flags /proc/cpuinfo; grep . /sys/devices/system/cpu/vulnerabilities/*
   grep . /sys/devices/system/cpu/cpu0/cache/index*/size
   cat /sys/kernel/mm/transparent_hugepage/enabled
   perf stat -e cycles,instructions true          # <not supported> means no PMU (VM)
   perf stat -e page-faults ./a.out               # software events still work
   gcc -O2 -S -o - branch.c | less                # look for cmovg vs jle
   objdump -d --no-show-raw-insn a.out | grep -E 'lock|xchg|vfmadd|%zmm'
   ```
   The core benchmark is ten lines of C: shuffle `n` line indexes into one cycle, store a pointer
   to the next line in each, then time `for (i = 0; i < steps; i++) p = *(char **)p;` for `n` from
   64 up to 2 million lines. Run it once with `madvise(MADV_NOHUGEPAGE)` and once with
   `MADV_HUGEPAGE`. Time an `add %reg,%reg` chain next to every test, because the clock moves.

---

[← 33. Tokio](33-tokio.md) · [Index](README.md) · [35. Memory allocators →](35-allocators.md)

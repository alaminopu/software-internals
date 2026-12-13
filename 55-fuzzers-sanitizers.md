# Fuzzers and sanitizers: AFL++, libFuzzer, ASan, UBSan, TSan

Sources read: `AFLplusplus/AFLplusplus` at `d007072` (2026-10-19, "Merge pull request #2906"; the
build calls itself **AFL++ 5.04a**). Files: `instrumentation/afl-compiler-rt.o.c` (runtime:
fork server, persistent loop, coverage and CmpLog hooks), `instrumentation/SanitizerCoveragePCGUARD.so.cc`,
`instrumentation/afl-gcc-pass.so.cc`, `src/afl-fuzz-bitmap.c`, `src/afl-fuzz-queue.c`,
`src/afl-fuzz-one.c`, `src/afl-fuzz-run.c`, `src/afl-fuzz-redqueen.c`, `include/config.h`,
`include/cmplog.h`, `instrumentation/README.cmplog.md`. Also `llvm/llvm-project` at `08458ae`
(2026-11-03), sparse: `compiler-rt/lib/asan/{asan_mapping.h, asan_allocator.cpp, asan_poisoning.cpp,
asan_flags.inc, asan_flags.cpp, asan_internal.h}`, `compiler-rt/lib/fuzzer/{FuzzerLoop.cpp,
FuzzerMutate.cpp, FuzzerTracePC.cpp, FuzzerTracePC.h, FuzzerFlags.def}`,
`compiler-rt/lib/tsan/rtl/{tsan_defs.h, tsan_shadow.h, tsan_rtl_access.cpp, tsan_vector_clock.h,
tsan_platform.h}`, `compiler-rt/lib/msan/msan.h`, and the LLVM pass
`llvm/lib/Transforms/Instrumentation/AddressSanitizer.cpp`. Papers and docs: Michał Zalewski,
*American Fuzzy Lop technical whitepaper* (`lcamtuf.coredump.cx/afl/technical_details.txt`);
Serebryany, Bruening, Potapenko, Vyukov, *AddressSanitizer: A Fast Address Sanity Checker*,
USENIX ATC 2012; the Redqueen paper (Aschermann et al., NDSS 2019) only through AFL++'s
README. Binaries run: AFL++ built from that commit with Debian **clang/LLVM 14.0.6**
(`make -j1`; `gcc_mode` was skipped because the GCC plugin headers are missing). libFuzzer and the
ASan/UBSan/TSan/MSan runtimes are the ones that ship with Debian clang 14.0.6. They are about
4.5 years older than the compiler-rt source I read. Where internals matter (TSan's shadow
format, ASan flags) I describe the source, and the measured behaviour comes from the old
runtime. Overhead benchmark: Lua from `workspace/lua` at `8cb93ba`. Machine: this
VM, 1 vCPU (`nproc` = 1), 2 GB RAM shared with other workloads. Timings are noisy, so I give every
run or medians of 5–6.

## What it is

A **fuzzer** runs a program on millions of generated inputs, looking for one that makes it
crash. Pure random bytes rarely get past the first `if`. Modern fuzzers are
**coverage-guided**: the program is compiled with extra code that records which branches each
input took. An input that reached new code is saved, and later inputs are made by mutating
saved ones. That turns a blind search into a hill climb, one branch at a time.

A **sanitizer** is a compiler mode that adds checks to the program, so that a bug that
would silently corrupt memory instead stops the program with a precise report.
AddressSanitizer (ASan) checks every load and store against a "shadow" map of which bytes
are valid. UBSan checks C's undefined-behaviour rules (overflow, misalignment, bad shifts).
ThreadSanitizer (TSan) checks that every pair of conflicting memory accesses from two threads
is ordered by synchronisation. MemorySanitizer (MSan) tracks uninitialised bits.

The two need each other. A fuzzer only notices a crash. Many memory bugs do not crash: my
fuzz target's 32-byte write into a 16-byte buffer exits with status 0 without ASan (section 1).
And a sanitizer only checks the paths that actually run, so it needs a fuzzer to drive
the program into the rarely-run paths where bugs live.

Analogy: the fuzzer is a crowd of monkeys trying doors in a building. They keep a map of
rooms already seen, and they go back to the newest rooms first. The sanitizer is an alarm on
every door frame, so a monkey that breaks a lock is caught at once and does not slip through
unnoticed.

```mermaid
flowchart LR
    Q["corpus / queue<br/>inputs that found new coverage"] --> M["mutate<br/>havoc, splice, dictionary, CmpLog"]
    M --> R["instrumented target runs the input<br/>coverage counters + sanitizer checks"]
    R --> C{"edge bitmap:<br/>new edge or<br/>new bucket?"}
    C -- "yes: keep" --> Q
    C -- "no: drop" --> M
    R -- "sanitizer abort" --> CR["crash saved<br/>input + stack trace"]
```

Sizes of what I read (`wc -l`): `afl-compiler-rt.o.c` 7,087, `afl-fuzz-one.c` 4,031,
`afl-fuzz-queue.c` 2,127, `afl-fuzz-redqueen.c` 3,644, `afl-fuzz-bitmap.c` 1,777. All the
`src/afl-fuzz-*.c` files together are 35,202 lines.

## 1. Why random testing finds bugs, and where it gets stuck

Bugs live on paths that normal tests never take: odd lengths, bad nesting, a field that
contradicts another field. A fuzzer is cheap enough to try every such combination. On this VM
my small target ran at **0.25–1.3 million executions per second**, which is about 10^11 inputs
a day on one core. The weak point is a **magic value**. If the code does
`if (memcmp(d, "FUZZ", 4))`, a random 4-byte guess passes with probability 2^-32. At
400 k execs/s that takes about 3 hours on average. Coverage alone does not help, because a
failed and a passed comparison look the same until the branch is taken.

**Experiment: the target.** I wrote a mini packet parser with an overflow behind three gates:
a 4-byte magic, a version byte, and a checksum of the payload. Then the records are parsed,
and a type-`N` record copies `rl` bytes into a 16-byte buffer.

```c
if (memcmp(d, "FUZZ", 4) != 0) return 0;      // magic
if (d[4] != 2) return 0;                        // version
uint8_t len = d[5];
...
if (csum(pl, len) != want) return 1;            // checksum gate (8-bit; a 32-bit variant later)
char *name = malloc(16);
...
  case 'N': memcpy(name, pl + i + 2, rl); break; // BUG: rl may exceed 16
```

At `-O1` clang turns the `memcmp` into one 32-bit compare. The AFL++-instrumented binary
(`objdump -d bin/afl_fork`) has `cmp DWORD PTR [rdi],0x5a5a5546` (`"FUZZ"` little-endian). So
the fuzzer sees a single branch, with no partial progress for getting 3 of 4 bytes right.

**Experiment: the same crashing input with and without ASan.** I handcrafted
`FUZZ\x02\x22N\x20` + 32 x `Q` + checksum:

| Build | Result |
|---|---|
| `clang -O1` (no sanitizer), AFL++ fork-server build | exit status **0**, nothing printed |
| `-fsanitize=address` | `heap-buffer-overflow ... WRITE of size 32`, `target.c:35:17` |

The plain build survives because glibc rounds `malloc(16)` up to a 32-byte chunk, and the
overflow only damages the next chunk's header and data, which nobody checks before exit (glibc chunk
layout: [35-allocators.md](35-allocators.md), section 2). My first version of the target had
another surprise. With nothing reading `name`, clang removed both the `malloc` and the
`memcpy` as dead code, and even ASan saw no bug. I had to add an empty `asm volatile` that
"uses" the pointer.

Deterministic simulation testing ([04-tigerbeetle-dst.md](04-tigerbeetle-dst.md)) is the other
big random-testing method. It randomises the *environment* (message order, disk faults,
clock) from a seed and checks invariants. Fuzzing randomises the *input* and checks for
crashes. Both make bugs reproducible: a seed in DST, a saved input file here.

## 2. Coverage feedback: an edge bitmap with hit-count buckets

The whitepaper's instrumentation, inserted at every branch point:

```c
cur_location = <COMPILE_TIME_RANDOM>;
shared_mem[cur_location ^ prev_location]++;
prev_location = cur_location >> 1;
```

`shared_mem` is a 64 KiB shared-memory region (`MAP_SIZE = 1 << 16`, `include/config.h:542-546`).
Each byte counts one **edge**: a (previous block, current block) pair. Counting edges instead
of blocks tells "A then B" apart from "B then A". The `>> 1` matters too. Without it,
`A^B == B^A`, and a tight loop `A -> A` would always hit index 0. The whitepaper gives the
cost of hashing into 64 K slots: about 0.75% colliding tuples at 1,000 branches, 7% at 10,000,
14% at 20,000 (sqlite).

AFL++ still emits this XOR scheme in its GCC plugin (`afl-gcc-pass.so.cc:331`, "Store bid >> 1
in `__afl_prev_loc`"). But its default LLVM mode is now **PCGUARD**
(`docs/env_variables.md`: "PCGUARD - our own pcguard based instrumentation (default)").
Every edge gets its own index at compile time, so there are no hash collisions. The pass
emits load, add, `umax(x, 1)`, store (`SanitizerCoveragePCGUARD.so.cc:729-741`). The `umax` is
"NeverZero": a counter that wraps from 255 goes to 1, not 0, so an edge hit 256 times does
not vanish. In my binary this is 7 instructions per edge:

```asm
mov    al,BYTE PTR [rbx+rcx*1]   ; rbx = __afl_area_ptr, rcx = this edge's guard id
add    al,0x1
movzx  edx,al
cmp    dl,0x2
mov    eax,0x1
cmovb  edx,eax                    ; 0 (wrapped) becomes 1
mov    BYTE PTR [rbx+rcx*1],dl
```

The runtime callback for clang's own trace-pc-guard mode does the same thing in C
(`afl-compiler-rt.o.c:2695-2732`: `__afl_area_ptr[*guard] = __afl_area_ptr[*guard] + 1 + (... == 255 ? 1 : 0)`).

**Hit-count buckets.** A loop running 47 or 48 times should not count as new behaviour,
but 1 vs 2 times should. After each run, `classify_counts` maps every byte through
`count_class_lookup8` (`src/afl-fuzz-bitmap.c:50-62`). In the current AFL++ the buckets are

| Raw count | 0 | 1 | 2-3 | 4-7 | 8-15 | 16-31 | 32-63 | 64-127 | 128-255 |
|---|---|---|---|---|---|---|---|---|---|
| Bucket bit | 0 | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 |

The source keeps the whitepaper's table in a comment marked "OLD":
`1, 2, 3, 4-7, 8-15, 16-31, 32-127, 128+`. So AFL++ now merges 2 and 3 and splits 32-127.
libFuzzer kept the old table (`CounterToFeature`, `FuzzerTracePC.h:213-235`, with a comment
crediting the AFL whitepaper).

**Is it new?** `has_new_bits` (`afl-fuzz-bitmap.c:242`) walks the map 8 bytes at a time against
a **virgin map**: all-ones at start, with a bit cleared once that bucket of that edge has been
seen. It returns 2 for an edge never seen before, 1 for a new bucket on a known edge, and 0
otherwise. Because the bucket values are one-hot bits, "new bucket" is just
`current & virgin != 0`.

```mermaid
flowchart LR
    T["target run<br/>trace_bits: one u8 counter per edge"] --> CC["classify_counts<br/>count to one-hot bucket bit"]
    CC --> HN{"has_new_bits<br/>trace AND virgin"}
    HN -- "0: nothing new" --> D["discard input"]
    HN -- "1: new hit-count bucket" --> S["save_if_interesting<br/>add to queue"]
    HN -- "2: new edge" --> S
    S --> V["clear those bits<br/>in the virgin map"]
    S --> CAL["calibrate_case<br/>run 7 more times"]
```

**Experiment: edge coverage over time.** To compare the two fuzzers fairly, I replayed every
saved input from each seed-1 run through `afl-showmap` on one common non-ASan build. I used
AFL++'s `time:` field in queue file names, and file mtimes for libFuzzer, then took the union
of edges. The map has 40 edges in total, including the `main` driver. Target with 8-bit checksum:

| Edges found by time | 0.05 s | 0.3 s | 2 s | 5 s | 10 s | 120 s |
|---|---|---|---|---|---|---|
| AFL++ plain | 5 | 5 | 5 | 5 | 5 | 5 |
| AFL++ `-x` dictionary | 20 | 20 | 21 | 21 | 24 (crash 7.8) | — |
| AFL++ `-c` CmpLog | 18 | 20 | 22 | 24 | 26 (crash 8.6) | — |
| libFuzzer `-use_cmp=0` | 5 | 5 | 5 | 5 | 5 | 5 |
| libFuzzer default | 5 | 20 | 20 | 22 | 23 (crash 5.9) | — |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1f77b4, #ff7f0e, #7f7f7f"}}}}%%
xychart-beta
    title "Edges vs time (s), seed 1"
    x-axis ["0", "0.05", "0.1", "0.3", "1", "2", "5", "10", "120"]
    y-axis "edges" 0 --> 28
    line [5, 18, 20, 20, 20, 22, 24, 26, 26]
    line [4, 5, 6, 20, 20, 20, 22, 23, 23]
    line [5, 5, 5, 5, 5, 5, 5, 5, 5]
```

Blue (top) line: AFL++ with CmpLog. Orange: libFuzzer default. Grey flat line: plain AFL++
(libFuzzer with `-use_cmp=0` is the same flat line). The x axis is in categories, not to
scale. The shape is typical. Once the magic is solved, the easy coverage arrives in a burst
under 0.3 s, then progress comes in rare steps (the
checksum, then each record type). Without help for the magic, nothing happens: plain AFL++ ran
**30.7 million** inputs and libFuzzer `-use_cmp=0` ran **124 million**, and both stayed at 5 edges.

## 3. The queue, calibration, favored entries and energy

Every saved input becomes a `queue_entry`. Three mechanisms decide how much time each one gets.

**Calibration** (`calibrate_case`, `afl-fuzz-run.c:377`). A new entry is run `CAL_CYCLES` = 7
times (`config.h:231`), or 12 if its coverage varies (`CAL_CYCLES_LONG`). AFL++ records the
average exec time and the bitmap size. Bytes of the map that change between identical
runs are marked in `var_bytes`, and the share of stable bytes is the "stability" figure.
Unstable edges come from threads, timers or global state in persistent mode. They are
ignored so they do not keep looking new.

**Favored entries** (`update_bitmap_score`, `afl-fuzz-queue.c:1287`; `cull_queue`, `:1577`).
For each edge, AFL++ keeps the entry that hits it with the smallest `fav_factor = exec_us *
len` (`:1317`). `cull_queue` then greedily picks a small set that covers every edge seen so
far. This is the whitepaper's algorithm, which it says gives a set "5-10x smaller than the
starting data set". Favored entries are fuzzed first, and others are often skipped.

**Energy** (`calculate_score`, `afl-fuzz-queue.c:1720`). Energy is how many havoc mutations an
entry gets this round. It starts at 100 and is multiplied by:

| Factor | Rule (from source) |
|---|---|
| speed | 0.1x if 10x slower than average ... 3x if 4x faster (`:1744-1770`) |
| bitmap size | 0.25x ... 3x for larger coverage than average (`:1781-1803`) |
| handicap | 2x-4x for entries found late, "until they catch up" (`:1811-1817`) |
| depth | 1x (depth 0-3) up to 5x (depth > 25): deep chains of mutations (`:1825-1840`) |
| schedule | `FAST` (AFLFast, Böhme et al.): 4x if this path was hit rarely (log2 of hits ≤ 1), down to 0.4x for very common paths (`:1873-1911`) |

The default schedule is `EXPLORE` (`afl-fuzz-state.c:54`). libFuzzer's default is the
**entropic** schedule (`FuzzerFlags.def:194`, `entropic = 1`). It gives more energy to inputs
whose rare features (rarely hit edges and buckets) carry the most information.

```mermaid
stateDiagram-v2
    [*] --> Saved: new edge or bucket
    Saved --> Calibrated: run 7x, measure time, bitmap, stability
    Calibrated --> Favored: smallest exec_us x len for some edge
    Calibrated --> Redundant: every edge has a better entry
    Favored --> Fuzzed: CmpLog stage, deterministic, havoc, splice
    Redundant --> Fuzzed: only sometimes (skipped with high probability)
    Fuzzed --> Favored: next queue cycle
    Fuzzed --> Redundant: a better entry appears
```

## 4. Mutators, dictionaries and CmpLog

**Havoc** is the main mutator (`fuzz_one`, `afl-fuzz-one.c:2206` onward). For each of
`perf_score` iterations it copies the input and applies a stack of `1 + rand(stack_max)`
random mutations. `stack_max = 1 << (1 + rand(HAVOC_STACK_POW2 = 4))`, so the stack is up to 32
mutations (`:2347`, `:2385`). The mutation list (`case MUT_*`, `:2447-3674`) includes:
flip a bit, set an "interesting" 8/16/32-bit value (`-1`, `0x7f`, `0x80`, `0xffff` ...),
add or subtract small numbers in either endianness, random byte, clone or insert a block,
overwrite with a block of one repeated byte, delete, shuffle, ASCII-number edits, and
insert/overwrite a dictionary token. **Splice** (`MUT_SPLICE_OVERWRITE/INSERT`, and the
"splice N" stage, `:2216`) cuts in a random part of another queue entry. This is crossover, as in
a genetic algorithm. AFL++ 5 also runs an "enhanced deterministic" stage by default (`afl-fuzz-skipdet.c`,
`-z` turns it off). The old `-d/-D` flags only print "deprecated" (`afl-fuzz.c:1367-1376`).

libFuzzer's list is shorter (`FuzzerMutate.cpp:33-51`): EraseBytes, InsertByte,
InsertRepeatedBytes, ChangeByte, ChangeBit, ShuffleBytes, ChangeASCIIInt, ChangeBinInt,
CopyPart, CrossOver, manual dictionary, persistent auto-dictionary, and **CMP**. It applies up to
`mutate_depth` = 5 of them per input (`FuzzerLoop.cpp:749`) and stops early when one
finds new coverage.

**Dictionaries.** `afl-fuzz -x file` or `libFuzzer -dict=file` give tokens like `"FUZZ"`, which
the mutators insert whole. That reduces the magic from 2^-32 to roughly "pick the token
mutator, pick the right position".

**CmpLog / Redqueen** (AFL++ `-c`, `afl-fuzz-redqueen.c`). A second binary built with
`AFL_LLVM_CMPLOG=1` logs the two operands of every comparison, and of calls like `memcmp`/`strcmp`,
into a shared table: `CMP_MAP_W` = 65,536 comparison sites x `CMP_MAP_H` = 32 logged pairs
each (`include/cmplog.h:39-40`). For a new queue entry, AFL++ first runs **colorization**
(`colorization`, `:498`): it replaces as many bytes as possible with random ones while the path
stays the same. This shows which bytes are free and makes operands easy to find. Then comes
**input-to-state** (`input_to_state_stage`, `:3270`; `cmp_fuzz`, `:2057`). If one operand of a
comparison appears verbatim in the input (also tried byte-swapped, ±1, and as hex or base64),
it is overwritten with the *other* operand. For `cmp [rdi], 0x5a5a5546` the input bytes at
`rdi` are replaced by `46 55 5a 5a`. Useful values also go into a dictionary
(`try_to_add_to_dict`, `:1965`).

libFuzzer does the same thing in-process. `-fsanitize=fuzzer` adds `-fsanitize-coverage=trace-cmp`,
so every comparison calls `__sanitizer_cov_trace_cmp{1,2,4,8}`. `TracePC::HandleCmp`
(`FuzzerTracePC.cpp:356-366`) stores 4- and 8-byte operand pairs in small tables
(`TORC4`, `TORC8`; `memcmp` arguments go into `TORCW`). The **CMP** mutator
(`Mutate_AddWordFromTORC`, `FuzzerMutate.cpp:260`) writes one operand where the other
appears in the input. **Value profile** (`-use_value_profile=1`, off by default) goes
further. It turns the *distance* between operands into coverage features:
`AddValue(PC * 128 + popcount(a ^ b))` and `AddValue(PC * 128 + 64 + clz(a - b) + 1)`. So an
input that gets one more bit of a comparison right counts as "new coverage" and is kept. That
turns a 2^32 needle into a 32-step hill climb.

**Experiment: time to first crash.** Target with 8-bit checksum, ASan builds, one fuzzer
process, seeds 1-6, limit 120 s, seed corpus = one file `hello world 1234`. AFL++ runs use the
persistent-mode binary.

| Configuration | Crashed | Seconds to crash (all runs, sorted) | Median | Execs/s (median) |
|---|---|---|---|---|
| AFL++ plain | 0/1 | none in 120 s (30.7 M execs) | > 120 | 256 k |
| AFL++ `-x` dict (`"FUZZ"`) | 6/6 | 0.8, 3.7, 3.7, 4.8, 7.8, 13.3 | 4.3 | 418 k |
| AFL++ `-c` CmpLog | 6/6 | 0.4, 2.3, 2.6, 4.3, 7.5, 8.6 | 3.5 | 411 k |
| libFuzzer `-use_cmp=0` | 0/1 | none in 120 s (124 M execs) | > 120 | 1,024 k |
| libFuzzer `-use_cmp=0 -dict` | 6/6 | 0.6, 0.8, 1.5, 12.7, 16.8, 34.5 | 7.1 | 1,314 k |
| libFuzzer default (`use_cmp=1`) | 6/6 | 3.0, 5.9, 7.7, 17.4, 32.9, 56.3 | 12.6 | 1,243 k |
| libFuzzer `-use_value_profile=1 -use_cmp=0` | 6/6 | 17.0, 17.5, 19.3, 21.7, 32.8, 47.7 | 20.5 | 561 k |

```mermaid
xychart-beta
    title "Median seconds to crash (120 = never)"
    x-axis ["AFL plain", "AFL dict", "AFL CmpLog", "LF nocmp", "LF dict", "LF default", "LF valprof"]
    y-axis "seconds" 0 --> 125
    bar [120, 4.3, 3.5, 120, 7.1, 12.6, 20.5]
```

What the table shows:

- Every helper solves the magic. Without one, neither fuzzer gets past it in 120 s.
  libFuzzer's log shows *how*: `#360 REDUCE ... MS: 3 InsertByte-CMP-CopyPart- DE: "FUZZ"`.
  The CMP mutator inserted the operand after 360 executions.
- Value profile needs no dictionary and no CMP table. It climbs the bits, at about half the
  exec rate (561 k vs 1.2 M execs/s), because each comparison also updates a 64 K-bit feature map.
- Once the magic is passed, the 8-bit checksum (1 in 256) and the `N` record are found by
  plain havoc luck. That is why dictionary and CmpLog give similar times here.
- One fork-vs-persistent run (section 5, plain AFL++, no dictionary, 30 s) *did* get past the
  magic by luck after 11.2 M execs. The queue entry is `FUZZZZZZ`: one "insert a block of a
  repeated byte" mutation supplied `ZZ...`, and two random bytes supplied `F` and `U`. That
  is closer to 2^-24 than 2^-32. Two other plain runs (30.7 M and 13.8 M execs) did not.

**Experiment: a 32-bit checksum.** I made the checksum a 32-bit value stored in 4 input bytes
(`target32.c`), so only an input-to-state method can pass it. 120 s per run:

| Configuration | Runs | Edges (common replay) | Passed the checksum? | Crash |
|---|---|---|---|---|
| AFL++ `-x` dict | 2 | 16 | no | no |
| AFL++ `-c` CmpLog | 2 | 20 | yes, after 0.13 s and 0.29 s (3-4 queue entries with a valid checksum) | no |
| libFuzzer default | 2 | 20-21 | yes | no |

CmpLog fixes the checksum for the input it is looking at. But the bug needs a *different*
payload (an `N` record with `rl > 16`), and every havoc mutation of the payload breaks the
checksum again. The fix has to happen in the same input as the payload change, and neither
fuzzer managed that in 2 minutes. That is why fuzzing guides tell you to compile checksums
out under `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION` (this advice is from docs, not tested here).

## 5. Speed: fork server, persistent mode, and libFuzzer's in-process loop

Executions per second are the fuzzer's budget, so a lot of engineering goes into the
cost of one run.

- **Fork server.** The instrumented binary stops at its first instrumented code
  (`__afl_start_forkserver`, `afl-compiler-rt.o.c:1902`) and waits on pipe fd `FORKSRV_FD`
  = 198 (`config.h:496`). For each input `afl-fuzz` writes 4 bytes. The server calls `fork()`
  (`:2258`), returns the child pid, and later the `waitpid` status (`:2307`). `execve`,
  dynamic linking and libc init happen once. The whitepaper says this gives "usually between
  1.5x and 2x" over plain `execve`.
- **Persistent mode.** The target loops itself: `while (__AFL_LOOP(100000)) { parse(buf, len); }`.
  The input comes in shared memory (`__AFL_FUZZ_TESTCASE_BUF`). Only every 100,000th input
  pays for a `fork`. `__afl_persistent_loop` (`:2350`) resets the coverage map on the first
  pass. Between iterations, AFL++ 5.04a hands off through a **futex** word with states
  RUN/DONE/EXITED (`:2448-2480`). Older versions, and the non-futex path, have the child
  `raise(SIGSTOP)` (`:2506`) and the parent resume it.
- **libFuzzer** has no second process at all. `Fuzzer::ExecuteCallback` (`FuzzerLoop.cpp:600-632`)
  copies the input into a fresh `new uint8_t[Size]` ("so that we reliably find buffer
  overflows in it"), resets the counters, calls `LLVMFuzzerTestOneInput`, and checks the
  input was not modified. `RunOne` (`:510`) then folds the counters into features
  (`TPC.CollectFeatures`) and adds the input to the corpus if any feature is new. The price is
  isolation: a leak, a global-state change or a non-crash `exit()` affects every later run.

```mermaid
sequenceDiagram
    participant F as afl-fuzz
    participant S as fork server (target, paused before main work)
    participant C as child
    F->>S: write 4 bytes on fd 198 (go)
    S->>C: fork() (copy-on-write)
    S->>F: child pid
    Note over C: read input, run,<br/>update shared bitmap
    C-->>S: exit status
    S->>F: status via fd 199
    Note over F,C: persistent mode: no fork per input
    F->>C: futex RUN (input in shared memory)
    Note over C: one __AFL_LOOP iteration
    C->>F: futex DONE
```

**Experiment: fork server vs persistent mode.** Same target, no dictionary, 30 s each,
interleaved, two seeds:

| Binary | Run 1 execs/s | Run 2 execs/s | vs fork, same build |
|---|---|---|---|
| fork server, no sanitizer | 13,942 | 14,351 | 1x |
| persistent, no sanitizer | 459,406 | 460,018 | **32x** |
| fork server, ASan | 4,450 | 4,931 | 1x |
| persistent, ASan | 498,051 | 455,834 | **102x** |

Two points. Persistent mode is 30-100x faster. In fork mode one run costs about 70 µs in
total (1/14,000 s), while the parser itself takes well under a microsecond for most inputs, so
nearly all of it is `fork`, `waitpid` and AFL++'s bookkeeping. That split is an inference
from the two rates. I did not profile it. Also, ASan made fork mode 3x *slower*
but did not slow persistent mode, because most inputs fail the magic check after a few
instructions. My guess, not measured: the fork cost comes from copying page tables for
ASan's huge shadow mappings and its larger heap. libFuzzer on the same target averaged
1.0-1.3 M execs/s, about 2.5x faster than AFL++ persistent mode. All of AFL++'s per-exec
bookkeeping (futex handoff, `classify_counts`/`has_new_bits` over the map) is replaced by a
function call there.

## 6. AddressSanitizer: shadow memory, redzones, quarantine

**Shadow memory.** ASan sets aside 1/8 of the address space as a map of the rest. Each
8-byte, 8-aligned "granule" of application memory has one shadow byte:

```
Shadow = (Addr >> 3) + 0x7fff8000          // x86-64 Linux
```

The scale is `kDefaultShadowScale = 3` (`AddressSanitizer.cpp:99`). The offset is
`kSmallX86_64ShadowOffsetBase & (~0xFFF << 3)` = `0x7fff8000` (`:104`, `:301`), a small constant
that fits in an instruction's immediate field. The layout, from the comment in `asan_mapping.h`:

```mermaid
flowchart TB
    HM["HighMem 0x10007fff8000 - 0x7fffffffffff<br/>heap, stacks, libraries"]
    HS["HighShadow 0x02008fff7000 - 0x10007fff7fff<br/>shadow of HighMem = addr / 8 + 0x7fff8000"]
    G["ShadowGap 0x00008fff7000 - 0x02008fff6fff<br/>mapped no-access: shadow of the shadow"]
    LS["LowShadow 0x00007fff8000 - 0x00008fff6fff<br/>shadow of LowMem = addr / 8 + 0x7fff8000"]
    LM["LowMem 0x000000000000 - 0x00007fff7fff<br/>non-PIE binary, low mappings"]
    HM --- HS --- G --- LS --- LM
```

A shadow byte value `k`: `0` means all 8 bytes are addressable. `1..7` means only the first `k`
are (the tail of an object whose size is not a multiple of 8). A negative value (`0xf1`,
`0xfa`, `0xfd` ...) means none are, and the value says why (`asan_internal.h:141-155`):
`fa` heap redzone, `fd` freed heap, `f1/f2/f3` stack left/mid/right redzone, `f5` stack after
return, `f8` use after scope, `f9` global redzone.

**The check on every load and store.** `AddressSanitizer::instrumentAddress`
(`AddressSanitizer.cpp:1733`) emits: load the shadow byte; if it is non-zero, and the access is
smaller than 8 bytes, run the "slow path" `createSlowPathCmp` (`:1670`):
`(addr & 7) + size - 1 >= shadow` means bad. For `int load4(int *p) { return *p; }` at `-O2`:

```asm
mov   rax, rdi
shr   rax, 3
mov   al, byte ptr [rax + 2147450880]   ; 0x7fff8000
test  al, al
jne   .slow                              ; fast path: one load, one test, one branch
mov   eax, dword ptr [rdi]               ; the real load
...
.slow: mov ecx, edi
and   cl, 7
add   cl, 3                              ; (addr & 7) + 4 - 1
cmp   cl, al
jl    .ok
call  __asan_report_load4
```

**Redzones and the allocator.** ASan replaces `malloc`. Every chunk gets a 16-byte header
(`kChunkHeaderSize == 16`, `asan_allocator.cpp:149-151`) stored in its left redzone. The header
holds the state (`CHUNK_ALLOCATED` = 2, `CHUNK_QUARANTINE` = 3, `:155-163`) and compressed
alloc/free stack ids. Redzones grow with the allocation: `ComputeRZLog` (`:465`) picks 16 bytes for
requests ≤ 48, 32 for ≤ 96, up to 2,048 for > 64 KiB. Stack arrays and globals get redzones from
the compiler: the frame is padded, and the prologue poisons the shadow.

**Quarantine.** `free` does not return memory to the allocator right away. The chunk is marked
`fd` in the shadow and pushed onto a FIFO quarantine (`QuarantineChunk`, `:713`). Only when
the quarantine exceeds `quarantine_size_mb` (default `1 << 8` = 256 MB, `asan_flags.cpp:188-190`,
with a 1 MB thread-local stage) is the oldest chunk really freed. A dangling pointer stays
detectable until about 256 MB of later frees have passed.
([35-allocators.md](35-allocators.md) shows the opposite in glibc and jemalloc: tcache
LIFO reuse hands the same chunk back at once.)

**Experiment: three reports, annotated, and the shadow address by hand.**
`clang -g -O1 -fsanitize=address asan_demo.c`.

*Heap-buffer-overflow*: `char *p = malloc(13); p[13] = 'x';`

```
p=0x602000000010 shadow=0xc047fff8002            <- printed by the program itself
ERROR: AddressSanitizer: heap-buffer-overflow on address 0x60200000001d
WRITE of size 1 at 0x60200000001d thread T0
    #0 ... in main asan_demo.c:11:11
0x60200000001d is located 0 bytes to the right of 13-byte region [0x602000000010,0x60200000001d)
=>0x0c047fff8000: fa fa 00[05]fa fa fa fa fa fa fa fa fa fa fa fa
```

By hand: `0x60200000001d >> 3` = `0xc0400000003`; `+ 0x7fff8000` = **`0xc047fff8003`**. The
report row starts at `0x0c047fff8000`, and the bracketed byte is the 4th, offset 3: the same
address. Reading the row: `fa fa` is the 16-byte left redzone (the chunk header lives there),
`00` is bytes 0-7 of `p`, `05` means "only 5 of the next 8 bytes are valid" (13 = 8 + 5), then
`fa` right redzone. The check: `(0x1d & 7) + 1 - 1 = 5 >= 5`, so the access is bad.

*Heap-use-after-free*: `int *q = malloc(40); free(q); return q[3];`

```
ERROR: AddressSanitizer: heap-use-after-free on address 0x60400000009c
READ of size 4 ... 0x60400000009c is located 12 bytes inside of 40-byte region [0x604000000090,0x6040000000b8)
freed by thread T0 here: #1 main asan_demo.c:15:5
previously allocated by thread T0 here: #1 main asan_demo.c:14:14
=>0x0c087fff8010: fa fa fd[fd]fd fd fd fa ...
```

`(0x60400000009c >> 3) + 0x7fff8000 = 0xc087fff8013`, the bracketed byte. All 5 granules of
the 40-byte object are `fd`. The free stack comes from the chunk header.

*Stack-buffer-overflow*: `char buf[24]; buf[24] = 1;` (index computed at run time)

```
ERROR: AddressSanitizer: stack-buffer-overflow on address 0x7ffc57200638
  This frame has 1 object(s):
    [32, 56) 'buf' (line 18) <== Memory access at offset 56 overflows this variable
=>0x10000ae380c0: f1 f1 f1 f1 00 00 00[f3]f3 f3 f3 f3 00 00 00 00
```

`(0x7ffc57200638 >> 3) + 0x7fff8000 = 0x10000ae380c7`, offset 7 in that row. The frame layout
is visible: 32 bytes of left redzone (`f1` x 4), 24 bytes of `buf` (`00` x 3), then a right redzone.

*Stack overflow* (infinite recursion) is different. It is not a shadow check. ASan's SEGV
handler runs on an alternate stack and sees the fault address next to the stack pointer:
`ERROR: AddressSanitizer: stack-overflow on address 0x7fffea2edff8 ... #0 rec asan_demo.c:5`,
followed by the repeated frames.

**Experiment: the quarantine sets the detection window.** A 40-byte chunk is freed. Then I
call `malloc(40)`/`free` in a loop until the old address comes back, and finally read through the
stale pointer:

| Allocator | Reused after N malloc/free pairs | Final stale read reported? | RSS | Time |
|---|---|---|---|---|
| glibc, no ASan | 1 | no (silent) | — | — |
| ASan, quarantine 0 + thread-local 0 | **1** | no | 4.6 MB | 0.01 s |
| ASan, 1 MB (+64 KB local) | 19,859 | no | 6.2 MB | 0.03 s |
| ASan, 4 MB | 78,724 | no | 11.1 MB | 0.07 s |
| ASan, 16 MB | 347,503 | no | 32.4 MB | 0.36 s |
| ASan, 256 MB (default) | **5,557,719** | no | 447 MB | 4.5 s |

The final read is never reported, because by then the address belongs to a live chunk again. That
is the real limit of the quarantine. A use-after-free is caught only while the chunk is still in
the FIFO, which is about `quarantine_bytes / ~53 bytes` frees later for a 40-byte object here. In an
earlier version that leaked instead of freeing (so nothing was recycled), every setting except
"quarantine 0 + thread-local 0" reported the use-after-free.

**Experiment: ASan's cost on a real program.** Lua (33 C files) built `clang -O2` five ways.
The workload is a script with 40 passes over a 1 M-element array, 200 k string concatenations,
and 40 binary trees of depth 14. Five interleaved runs, median user time:

| Build | User time (s) | Slowdown | Max RSS | RSS ratio |
|---|---|---|---|---|
| plain | 0.52 | 1.0x | 31.9 MB | 1.0x |
| `-fsanitize=address` | 1.30 | 2.5x | 240.7 MB | 7.5x |
| ASan, quarantine off (3 runs) | 1.20 | 2.3x | 38.4 MB | 1.2x |
| `-fsanitize=undefined` | 1.42 | 2.7x | 34.3 MB | 1.1x |
| `-fsanitize=memory` | 1.26 | 2.4x | 59.2 MB | 1.9x |
| `-fsanitize=thread` | 3.41 | 6.6x | 103.3 MB | 3.2x |

```mermaid
xychart-beta
    title "Lua benchmark: slowdown vs plain -O2"
    x-axis ["ASan", "ASan no quarantine", "UBSan", "MSan", "TSan"]
    y-axis "x slower" 0 --> 7
    bar [2.5, 2.3, 2.7, 2.4, 6.6]
```

The ASan paper reports **73%** average slowdown (1.73x) and **3.37x** memory on SPEC CPU2006.
For those measurements it set the quarantine to zero and used 32-byte redzones. My 2.5x is
higher. An interpreter is nothing but loads and stores, and Lua's GC frees constantly. The
RSS line shows where ASan's memory goes on a GC'd program: 200 MB of the 241 MB is the
quarantine, and with it off, RSS is only 1.2x.

## 7. UBSan, and MSan briefly

**UBSan** is the cheapest sanitizer: no shadow memory, no allocator. The compiler adds a
check around each operation whose result could be undefined, and calls a handler that prints
the source location. For `int y = x + 1;` with `-fsanitize=signed-integer-overflow`, the IR is
an overflow intrinsic plus a cold call:

```llvm
%8 = call { i32, i1 } @llvm.sadd.with.overflow.i32(i32 %7, i32 1), !nosanitize !9
call void @__ubsan_handle_add_overflow(i8* ... @1 ..., i64 %11, i64 1)
```

**Experiment: overflow, misaligned load, bad shift.** `./ubsan_demo 2147483647 1 33`:

```
ubsan_demo.c:7:13: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
ubsan_demo.c:10:16: runtime error: load of misaligned address 0x7ffc0b396641 for type 'uint32_t'
    (aka 'unsigned int'), which requires 4 byte alignment
0x7ffc0b396641: note: pointer points here
 55 00 00  00 00 00 00 ...
              ^
ubsan_demo.c:11:14: runtime error: shift exponent 33 is too large for 32-bit type 'int'
y=-2147483648 v=0 sh=2
exit 0
```

By default UBSan *reports and continues* (exit 0). The plain build prints the same
`y=-2147483648 v=0 sh=2` with no warning: on x86 the add wraps, the unaligned load works, and
`shl` masks the count to 33 & 31 = 1. That is exactly why these bugs survive. A different
compiler or optimisation level may assume they never happen and remove code. For fuzzing,
build with `-fno-sanitize-recover=all`: the same input then stops at the first error with
exit 1, which the fuzzer sees as a crash.

**MSan** finds reads of uninitialised memory, which ASan cannot. Its shadow is
*bit-for-bit*: one shadow bit per application bit, `1` = uninitialised. On x86-64 Linux the
mapping is an XOR, `MEM_TO_SHADOW(mem) = mem ^ 0x500000000000`, plus an optional
"origin" map at `shadow + 0x100000000000` that records where the poisoned value came from
(`msan.h:247-248`). Copies and arithmetic propagate shadow bits. Only a *use* that changes
behaviour is reported: a branch, a pointer dereference, or a syscall argument. MSan needs
*every* line of code instrumented, including the C++ standard library, or values written by
uninstrumented code look uninitialised. Lua uses only libc, which MSan intercepts, so it ran
cleanly at 2.4x.

## 8. ThreadSanitizer: happens-before with vector clocks and shadow words

A **data race** is two accesses to the same memory from different threads, at least one a
write, with no synchronisation ordering them. TSan does not look for accesses that happen at
the same time. It checks whether one access **happens-before** the other, in the formal
sense: ordered by program order plus synchronisation edges (mutex unlock → later lock,
`pthread_create` → child start, child exit → `pthread_join`, release store → acquire load).

**Vector clocks.** Each thread has a vector clock `clk_[256]` of 14-bit epochs, one slot per
thread "sid" (`tsan_vector_clock.h`; `kThreadSlotCount = 256`, `kEpochBits = 14`,
`tsan_defs.h:58-66`). A thread bumps its own slot on sync events. Unlock copies (releases)
its clock into the mutex. Lock joins (acquires) the mutex's clock into the thread's: an
element-wise max. After that, the thread's `clk[T]` says "I have seen everything thread `T`
did up to epoch `clk[T]`".

**Shadow words.** Each 8 bytes of application memory has a shadow cell of `kShadowCnt` = 4
32-bit words (`tsan_defs.h:77-87`, so shadow is 2x application memory). Each word records one
recent access: sid (8 bits), epoch (14 bits), an 8-bit mask of the bytes touched, and
read/atomic flags (`tsan_shadow.h:57-80`). On each instrumented access, `CheckRaces`
(`tsan_rtl_access.cpp:195-228`) scans the 4 words:

```cpp
if (!(cur.access() & old.access())) continue;           // different bytes
if (cur.sid() == old.sid()) { ... continue; }           // same thread
if (old.IsBothReadsOrAtomic(typ)) continue;             // read/read is fine
if (thr->clock.Get(old.sid()) >= old.epoch()) continue; // old access happens-before us
DoReportRace(thr, shadow_mem, cur, old, typ);           // otherwise: race
```

If no race is found, the current access goes into an empty slot or replaces a random one. So
TSan remembers only the last 4 accesses per 8 bytes, which is a known source of missed races.
On x86 there is also an SSE version that checks all 4 words at once (`:305`).

```mermaid
sequenceDiagram
    participant M as main (sid 0)
    participant W as worker (sid 1)
    M->>W: pthread_create: W.clk = M.clk joined, so W has seen M up to now
    Note over W: counter++ (write)<br/>shadow word = sid 1, epoch 2
    W-->>M: worker finishes (no join yet)
    Note over M: usleep(200 ms): no sync edge
    Note over M: counter++ (write)<br/>M.clk[sid 1] still older than epoch 2
    Note over M: not ordered: DATA RACE reported
    M->>W: pthread_join (too late, the access was already checked)
```

**Experiment: a race found on a 1-CPU machine.** `race.c`: a worker thread does `counter++`,
and `main` does `counter++`. Mode 1 sleeps 200 ms first, so the worker has *finished* before main
touches the variable: the two writes never overlap in real time. Mode 2 wraps both in a mutex.
`clang -O1 -fsanitize=thread`, `nproc` = 1, `taskset -c 0`, 20 runs each:

| Mode | Real-time overlap? | Reported | Exit | `counter` |
|---|---|---|---|---|
| 0: no lock | on 1 CPU, effectively none | **20/20** | 66 | 2 |
| 1: no lock, writes 200 ms apart | none | **20/20** | 66 | 2 |
| 2: mutex around both | none | 0/20 | 0 | 2 |

The mode-1 report says so itself:

```
WARNING: ThreadSanitizer: data race (pid=1492825)
  Write of size 4 at 0x55c60a054284 by main thread:
    #0 main race.c:20:10
  Previous write of size 4 at 0x55c60a054284 by thread T1:
    #0 worker race.c:10:10
  As if synchronized via sleep:
    #0 usleep
    #1 main race.c:18:18
  Thread T1 (tid=1492827, finished) created by main thread at: ...
```

Real parallelism is not needed because the check compares *logical* clocks, not wall time.
The worker's write is stamped (sid 1, epoch e). When main writes, its vector clock entry for sid 1 is
still older than e, since main did no acquire after the worker's write. That holds whatever
order the scheduler picked, so the race is found on every run, even on one core. The plain
build printed `counter=2` every time. The bug is there, but this schedule hides it. A tool
that waits for a wrong *result* would need luck. (What one vCPU can and cannot show about
real memory ordering: [34-cpu.md](34-cpu.md), section 6.)

**Cost.** In the Lua benchmark above (single-threaded, but every load and store still calls into
the runtime), TSan was the most expensive: **6.6x** time, 3.2x RSS. The shadow is 2x
application memory, plus a "meta" shadow for sync objects. On x86-64 TSan maps application
addresses into shadow at `0x100000000000` (`tsan_platform.h:72-89`).

## Things that make fuzzers and sanitizers special

- **Coverage as fitness.** One byte per edge, bucketed to one-hot bits, compared against a
  virgin map 8 bytes at a time. That cheap signal turns random mutation into a search that
  went from 5 to 26 edges in 9 seconds here.
- **Comparisons are the real obstacle, and the real hint.** A 32-bit `cmp` is a 2^-32 wall
  for havoc. CmpLog, libFuzzer's CMP table and value profile all read the operands and write
  the answer into the input. This is the difference between "never" and 3-20 s in my runs. A
  checksum that has to be fixed in the same step as a payload change is still too hard (0
  of 6 runs).
- **Speed is architecture.** Fork per input: 14 k execs/s. Persistent loop: 460 k. In-process
  libFuzzer: 1-1.3 M. With ASan, fork mode dropped to 4.7 k while persistent mode did not slow down.
- **ASan's whole design fits in one formula.** `(addr >> 3) + 0x7fff8000`, one byte per 8, with
  partial-granule counts and redzone magic values. The hand-computed address matched the report
  byte for byte in all three cases.
- **Quarantine trades memory for time.** The default 256 MB kept a freed chunk out of reuse
  for 5.6 M frees, and it was 200 MB of Lua's 241 MB ASan RSS.
- **TSan checks logic, not luck.** Happens-before with vector clocks found a race between two
  writes 200 ms apart, on one CPU, in 20 of 20 runs.
- **Sanitizers make silent bugs loud.** The same 32-byte heap overflow: exit 0 without ASan, an
  exact report with it. A fuzzer can only find what makes the program stop.

## Where to start reading

1. lcamtuf's whitepaper, `technical_details.txt`, sections 1-4 (coverage, buckets, queue culling)
   and 10 (fork server). It is short and still the best explanation.
2. AFL++ `instrumentation/afl-compiler-rt.o.c`: `__afl_start_forkserver` (`:1902`),
   `__afl_persistent_loop` (`:2350`), `__sanitizer_cov_trace_pc_guard` (`:2695`), and the CmpLog
   hooks around `:3438-3510`.
3. AFL++ `src/afl-fuzz-bitmap.c`: `count_class_lookup8` (`:50`), `has_new_bits` (`:242`),
   `save_if_interesting` (`:927`). Then `src/afl-fuzz-queue.c`: `update_bitmap_score`
   (`:1287`), `cull_queue` (`:1577`), `calculate_score` (`:1720`).
4. AFL++ `src/afl-fuzz-one.c` from `:2206` (havoc and splice), `include/afl-mutations.h`, and
   `src/afl-fuzz-redqueen.c`: `colorization` (`:498`), `cmp_fuzz` (`:2057`),
   `input_to_state_stage` (`:3270`).
5. libFuzzer: `FuzzerLoop.cpp` (`ExecuteCallback` `:600`, `RunOne` `:510`, `MutateAndTestOne`
   `:727`), `FuzzerTracePC.cpp` (`HandleCmp` `:356`), `FuzzerMutate.cpp` (`:33-51`, `:260`).
6. The ASan paper (USENIX ATC 2012), then `compiler-rt/lib/asan/asan_mapping.h` (top comment),
   `llvm/lib/Transforms/Instrumentation/AddressSanitizer.cpp` (`instrumentAddress` `:1733`),
   and `asan_allocator.cpp` (`ComputeRZLog` `:465`, `QuarantineChunk` `:713`). The LLVM pass
   pipeline these passes plug into is in [13-compilers-llvm-rust.md](13-compilers-llvm-rust.md).
7. `compiler-rt/lib/tsan/rtl/tsan_shadow.h`, `tsan_rtl_access.cpp` (`CheckRaces`),
   `tsan_vector_clock.h`.
8. Try it:
   ```bash
   cat > t.c <<'EOF'
   #include <stdint.h>
   #include <stddef.h>
   #include <string.h>
   volatile char sink;
   int LLVMFuzzerTestOneInput(const uint8_t *d, size_t n) {
     char b[8];
     if (n > 4 && !memcmp(d, "FUZZ", 4)) { memcpy(b, d, n); sink = b[0]; }  /* overflow if n > 8 */
     return 0;
   }
   EOF
   clang -g -O1 -fsanitize=fuzzer,address t.c -o t && ./t -max_total_time=60
   ```
   The `sink` line matters. Without it clang deletes the dead `memcpy`, and I saw 55 M runs in
   30 s with no report. With it, ASan reported a `stack-buffer-overflow` within the 30 s.

---

[← 54. Debuggers](54-debuggers.md) · [Index](README.md) · [56. Terminals, ptys and shells →](56-terminals-ptys-shells.md)

# GPUs: thousands of slow threads that hide memory latency

**This VM has no GPU.** I checked: there is no `/dev/dri`, no `/dev/nvidia*`, no `/dev/kfd`,
and no `/sys/class/drm`. Note [21-browser-rendering.md](21-browser-rendering.md) saw the same
thing from Chrome, which reported `SwiftShader Device (Subzero)` as its "GPU". So every fact in
this note comes from one of four kinds of evidence, and I label each one:

- **[measured-CPU]**: a run on this VM's CPU, through Mesa's software Vulkan driver or Python.
- **[sim]**: my own small Python simulators. They show the *mechanism* and use parameters I chose.
  They are not measurements of any GPU.
- **[compiled]**: real GPU machine code from real compilers (LLVM's NVPTX and AMDGPU backends,
  Mesa's `spirv2nir`). I produced it here, but nothing ran it.
- **[doc]**: vendor specs and papers, cited inline. I did not verify any of them on hardware.

Sources read: `mesa/mesa` at `0b6d3f4` (2026-11-04, `VERSION` = 27.0.0-devel). Files:
`src/compiler/nir/{nir.h, nir_divergence_analysis.c}`, `src/compiler/spirv/spirv2nir.c`,
`src/gallium/drivers/llvmpipe/{lp_limits.h, lp_screen.c, lp_state_cs.c, lp_cs_tpool.c,
lp_setup_tri.c, lp_rast_tri_tmp.h}`, `src/gallium/frontends/lavapipe/{lvp_device.c,
lvp_execute.c}`, and `src/amd/compiler/{README.md, instruction_selection/aco_select_nir.cpp,
instruction_selection/aco_isel_cfg.cpp}`. Also `accel-sim/gpgpu-sim_distribution` at `4195dd4`
(2026-10-27): `src/abstract_hardware_model.cc` (the SIMT stack) and `src/gpgpu-sim/shader.cc`
(warp schedulers).
Docs: the NVIDIA *CUDA Programming Guide* (§2.3 "Writing SIMT Kernels", §3.2 "Advanced Kernel
Programming", §5.1 "Compute Capabilities"), the *Ampere Tuning Guide* §1.4.1.1, the *CUDA Best
Practices Guide* §10.2, the *H100 datasheet* and *Hopper architecture* blog, the *Ada GPU
Architecture* whitepaper (Appendix A, RTX 4090), AMD's *"RDNA 2" Instruction Set Architecture
Reference Guide* (30 Nov 2020), and Fabian Giesen, *A trip through the Graphics Pipeline 2011*
(parts 2, 6 and 8; I re-read only part 6 for this note).
Binaries run: Debian 12 **Mesa 22.3.6** (lavapipe/llvmpipe on **LLVM 15.0.6**), vulkan-tools
1.3.239, mesa-utils 8.5.0 (`eglinfo`), glslang 12.0.0, SPIRV-Tools 2023.1, **clang/LLVM 14.0.6**
(NVPTX and AMDGPU targets), python `wgpu` 0.32.0 (wgpu-native), numpy 2.4.6, Python 3.11. I
built Mesa's `spirv2nir` tool from the `0b6d3f4` source (meson, `ninja -j1`, 375 steps, peak RSS
318 MB). **The Mesa source I read is four years newer than the Mesa 22.3.6 driver I ran**, and I
say where that matters.
Machine: a test VM. It has 1 vCPU (Xeon, Ice Lake class, AVX-512), 2 GB RAM, and is shared with
other workloads. CPU timings are medians of 5-15 runs, and I repeated runs in interleaved rounds.

## What it is

A CPU core is built to finish **one** thread's instructions as fast as possible. It has big
caches, a branch predictor, and out-of-order execution. All of that hides memory latency for a
single thread ([34-cpu.md](34-cpu.md)). A GPU makes the opposite bet. It runs **tens of thousands
of threads** at once. Each thread is slow and has no prediction or speculation. When one group of
threads waits for memory, the hardware switches to another group in the next cycle, at no cost.
Latency is not removed; it is *covered* by having more work ready than the machine can issue.
This is called **latency hiding by oversubscription**, and a GPU is a **throughput-oriented**
processor.

Analogy: a CPU is a chef who cooks one dish very quickly and preps the next step while the pan
heats. A GPU is a kitchen with 100 cooks who all follow the same recipe card in lock-step. When
the card says "wait 10 minutes for the oven", the head chef hands the whole team a different
recipe card. The cooks are not clever, but there are many of them and they are never idle.

Three hardware ideas make this cheap:

1. **SIMT (single instruction, multiple threads).** Threads are grouped into **warps** (NVIDIA,
   32 threads) or **wavefronts** (AMD, 32 or 64). One instruction fetch and decode serves the
   whole group. Each thread is one **lane** of a wide SIMD unit. When threads disagree at a
   branch, the hardware runs both paths and switches lanes off with a mask (section 2).
2. **A huge register file instead of big caches.** Every resident thread keeps its registers on
   chip all the time, so switching warps costs nothing. An NVIDIA SM (streaming multiprocessor,
   the GPU's "core") has 64K 32-bit registers, which is **256 KB** [doc: CUDA guide §5.1]. That
   is 5x the 48 KiB L1 data cache of this VM's CPU core.
3. **Memory built for bandwidth, not latency.** HBM3 on an H100 delivers **3.35 TB/s** [doc:
   H100 datasheet]. This VM's DRAM measured **17.5-28 GB/s** ([34-cpu.md](34-cpu.md)). The
   hardware rewards threads that access memory together (*coalescing*, section 3).

```mermaid
flowchart TD
    app["Application<br/>CUDA / HIP / OpenCL / Vulkan / WebGPU"] --> drv["User-mode driver<br/>shader compiler + command buffer builder"]
    drv -- "ISA binary + command buffer<br/>in GPU-visible memory" --> kmd["Kernel driver<br/>queue, doorbell, memory mapping"]
    kmd --> cp["GPU command processor<br/>reads the commands"]
    cp --> disp["Workgroup dispatcher<br/>assigns blocks to SMs / CUs"]
    disp --> sm1["SM 0: 4 schedulers,<br/>64K registers, shared mem / L1"]
    disp --> sm2["SM 1 ... SM 131"]
    sm1 --> l2["L2 cache, 50 MB on H100"]
    sm2 --> l2
    l2 --> hbm["HBM3, 80 GB, 3.35 TB/s"]
```

The H100 numbers in the diagram (132 SMs, 50 MB L2) come from NVIDIA's Hopper architecture blog
[doc]. What I could run here is the *software* version of this whole stack:

| Layer | On a real GPU | What ran on this VM |
|---|---|---|
| API | Vulkan / WebGPU | Vulkan 1.3 via wgpu 0.32 |
| Driver + compiler | RADV + ACO, NVIDIA blob, ... | **lavapipe** (Mesa's Vulkan-on-CPU) + llvmpipe + LLVM 15 |
| "GPU" | SMs / CUs | 1 Xeon core, 256-bit LLVM vectors = **8 lanes** |

## 1. Throughput by oversubscription: why a GPU wants 48-64 warps per SM

**The idea.** A load from GPU DRAM takes hundreds of cycles. A CPU hides that latency inside
*one* thread: it runs later independent instructions out of order and prefetches data. A GPU SM
instead holds many warps at once (up to 48 on compute capability 8.6, 64 on 8.0 and 9.0 [doc:
CUDA guide §5.1]). Each cycle, each of its schedulers picks *any* warp whose next instruction is
ready. A warp that waits for memory just isn't picked. All warps' registers stay on chip, so this
is not a context switch. It is a multiplexer choosing which register-file slice to read.

| | This VM's CPU core ([34-cpu.md](34-cpu.md)) | One NVIDIA SM (CC 8.6/9.0) [doc] |
|---|---|---|
| Threads that hold state in hardware | 1 (2 with SMT) | up to 1,536 / 2,048 |
| How latency is hidden | out-of-order window, prefetchers, 3 cache levels | switch to another ready warp |
| Branch prediction | yes, large tables | none; divergence uses masks (section 2) |
| Register storage | a few hundred renamed physical registers (from memory, not measured) | 65,536 x 32-bit = 256 KB |
| SIMD width | AVX-512: 16 floats | 32 lanes per warp instruction; 128 FP32 lanes per SM |

The real version of this is the scheduler loop in gpgpu-sim. `scheduler_unit::cycle`
(`shader.cc:1477`) walks warps in a priority order. It skips warps whose instruction buffer is
empty (`ibuffer_empty`) or that are `waiting()`, and it asks the scoreboard whether the next
instruction's source registers are still being written (`m_scoreboard->checkCollision`). The
order comes from policies such as loose round-robin (`lrr_scheduler`) and greedy-then-oldest
(`gto_scheduler::order_warps`, `shader.cc:1827`). GTO keeps issuing from one warp until it
stalls, then falls back to the oldest warp.

**Experiment [sim].** `latency.py` is a 30-line model of one scheduler. It issues 1 instruction
per cycle. Each warp runs 20 iterations of: 1 load that takes `LAT` cycles, then `K` ALU
instructions that need the loaded value. The policy is greedy, then longest-waiting. I report the
fraction of cycles that issued an instruction.

```
python3 latency.py 400 8     # LAT=400 cycles, K=8 ALU ops per load
python3 latency.py 400 32
```

| warps on the SM | 1 | 4 | 8 | 16 | 24 | 32 | 40 | 48 | 64 |
|---|---|---|---|---|---|---|---|---|---|
| issue utilization, K=8 | 2% | 9% | 18% | 35% | 52% | 68% | 85% | **96%** | 97% |
| issue utilization, K=32 | 8% | 30% | 60% | **96%** | 98% | 98% | 99% | 99% | 99% |
| simple model `N(K+1)/(K+1+LAT)`, K=8 | 2% | 9% | 18% | 35% | 53% | 70% | 88% | 100% | 100% |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1f77b4, #ff7f0e"}}}}%%
xychart-beta
    title "Issue slots used vs resident warps [sim]"
    x-axis "warps per SM" [1, 2, 4, 8, 12, 16, 24, 32, 40, 48, 56, 64]
    y-axis "% of cycles issuing" 0 --> 100
    line [2, 4, 9, 18, 26, 35, 52, 68, 85, 96, 97, 97]
    line [8, 15, 30, 60, 88, 96, 98, 98, 99, 99, 99, 99]
```

(Blue: 8 ALU ops per load. Orange: 32 ALU ops per load.)

What it shows:

- **Each warp needs about `LAT / (K+1)` other warps behind it to cover its latency.** With 8 ALU
  ops per 400-cycle load, you need about 45 warps. That is why SMs hold 48-64 warps. It is also
  why *occupancy* (section 4) matters.
- **More arithmetic per load needs fewer warps.** At K=32 the curve flattens at 16 warps. This is
  the same "arithmetic intensity" that the roofline in section 7 is built on.
- **The scheduling policy matters.** My first version used pure loose round-robin, switching warp
  every cycle. At 48 warps it reached only **55%** with K=8, because every warp's ALU run got
  spread over N cycles, and that delayed its next load. A "lowest index first" greedy version
  starved the high warps and dropped to **53%**. That is a mild version of the fairness problem
  GTO schedulers have to deal with.

## 2. SIMT: one instruction, 32 lanes, an active mask, and reconvergence

**The idea.** The programmer writes code for *one* thread (`y[i] = a*x[i] + y[i]`). The hardware
runs 32 of those threads as one instruction stream. Each instruction carries an **active mask**,
one bit per lane. When lanes disagree at a branch (**divergence**), the warp runs the "then"
side with some lanes masked off, then the "else" side with the others. At the **reconvergence
point** (the *immediate post-dominator* of the branch, the first instruction that every path must
reach) all lanes run together again. Before Volta, NVIDIA kept the pending paths on a per-warp
**reconvergence stack** of `(pc, reconvergence pc, mask)` entries.

gpgpu-sim implements exactly that. In `simt_stack::update` (`abstract_hardware_model.cc:1069`),
after each instruction it groups active lanes by their next PC (at most 2 groups,
`assert(num_divergent_paths <= 2)`). It then turns the top entry into the reconvergence entry
(`m_stack.back().m_pc = new_recvg_pc`) and pushes one entry per path. Paths whose next PC already
equals the reconvergence PC are dropped ("discard the new entry if its PC matches with
reconvergence PC"). When the top entry reaches its `m_recvg_pc`, it is popped.

Since compute capability 7.0 (Volta), NVIDIA documents **independent thread scheduling**: "the
GPU maintains execution state per thread, including a program counter and call stack". So
"threads can now diverge and reconverge at sub-warp granularity" [doc: CUDA guide §3.2]. The
lanes still execute in SIMD groups. What changed is that a diverged warp may interleave its
paths, and `__syncwarp()` is the explicit reconvergence point. NVIDIA does not document the
mechanism; it is SASS-level and I cannot inspect it here.

**Experiment [sim]: my own SIMT simulator.** `simt.py` is about 150 lines. It has one 32-lane
warp, a tiny ISA (`alu`, `bra cond target rpc`, `jmp`, `exit`), and a reconvergence stack. The
branch handling is the core of it:

```python
taken = mask of active lanes where cond is true
fall  = mask & ~taken
if fall == 0:      top.pc = target                     # uniform: all jump
elif taken == 0:   top.pc = pc + 1                     # uniform: none jump
elif rpc == rec:   top.pc, top.mask = target, taken    # loop back-edge: exiting lanes
                                                       # already wait in the entry below
else:                                                  # divergence: split
    top.pc = rec                                       # top now waits at reconvergence
    push([pc + 1, rec, fall]); push([target, rec, taken])
# main loop: if top.pc == top.rpc: pop
```

A trace of `if (tid % 2 == 0) {2 ops} else {2 ops}`. The mask prints lane 31 on the left:

```
pc= 0 bra  mask=11111111111111111111111111111111 depth=1
pc= 4 alu  mask=01010101010101010101010101010101 depth=3   <- "then" side: even lanes
pc= 5 alu  mask=01010101010101010101010101010101 depth=3
pc= 1 alu  mask=10101010101010101010101010101010 depth=2   <- "else" side: odd lanes
pc= 2 alu  mask=10101010101010101010101010101010 depth=2
pc= 3 jmp  mask=10101010101010101010101010101010 depth=2
pc= 6 exit mask=11111111111111111111111111111111 depth=1   <- reconverged
```

Lane utilization is (active lanes summed over issued instructions) / (32 x instructions issued):

| kernel (10 ALU ops per side) | instructions issued | utilization | max stack depth |
|---|---|---|---|
| branch on warp id (uniform inside each warp), 2 warps | 25 | **100.0%** | 1 |
| `if (tid % 2 == 0) ... else ...` | 23 | 54.3% | 3 |
| `if (tid < 8) ... else ...` | 23 | 55.4% | 3 |
| `if (tid % 32 == 0) ...` (one lane works) | 12 | **19.3%** | 2 |
| nested if, 3 paths | 24 | 40.6% | 5 |
| loop, 16 trips for every lane | 98 | 100.0% | 1 |
| loop, trip count = lane + 1 (1..32) | 194 | 52.1% | 2 |
| loop, 32 trips for lane 0, 1 for the rest | 194 | **7.1%** | 2 |

- A two-way branch costs **both sides**. The split (even/odd or 8/24) does not matter. What
  matters is that the warp has to issue both bodies.
- A loop runs as long as its **slowest lane**. One lane needing 32 trips makes the whole warp pay
  for 32 trips, at 7% utilization.
- A branch that is uniform *per warp* (on `tid / 32`) is free. That is why GPU code tries to make
  conditions depend on warp or block indices.

```mermaid
flowchart TD
    b0["bra: if tid is even<br/>mask = all 32 lanes"] -->|"push else entry (odd lanes)<br/>push then entry (even lanes)"| t["then side<br/>mask = 16 even lanes"]
    t -->|"reaches reconvergence pc: pop"| e["else side<br/>mask = 16 odd lanes"]
    e -->|"reaches reconvergence pc: pop"| r["reconvergence point<br/>mask = all 32 lanes again"]
    b0 -.->|"if all lanes agree: no push, plain jump"| r
```

**Experiment [compiled]: the same thing in real ISAs.** I compiled a small kernel with clang 14
for NVIDIA (`--cuda-gpu-arch=sm_86`, output is PTX) and for AMD (`--offload-arch=gfx1030`, RDNA2,
and `gfx90a`, CDNA2). I used compiler builtins instead of SDK headers, because there is no CUDA
or ROCm SDK here:

```
clang -x cuda --cuda-device-only -nocudainc -nocudalib --cuda-gpu-arch=sm_86 -O2 -S k.cu -o k.ptx
clang -x hip  --cuda-device-only -nogpuinc -nogpulib --offload-arch=gfx1030 -O2 -S k.cu -o k.s
```

The kernel is `if (i & 1) { 4 x v = v*v + 1 } else { v = sqrt(v) * 3 }`. AMD RDNA2 output for
`gfx1030`, wave32:

```
v_cmp_eq_u32_e32 vcc_lo, 1, v2        ; per-lane compare -> 32-bit lane mask in VCC
s_and_saveexec_b32 s0, vcc_lo         ; s0 = old EXEC; EXEC = EXEC & cond   (enter "then")
s_xor_b32 s0, exec_lo, s0             ; s0 = lanes that still need the "else"
s_cbranch_execz .LBB1_2               ; skip "then" if no lane is active
v_fma_f32 v2, v3, v3, 1.0             ; ... 4 FMAs, executed only by odd lanes
.LBB1_2:
s_or_saveexec_b32 s0, s0              ; switch EXEC to the else lanes
s_xor_b32 exec_lo, exec_lo, s0
s_cbranch_execz .LBB1_4
v_sqrt_f32_e32 v2, v3                 ; even lanes
v_mul_f32_e32 v2, 0x40400000, v2
.LBB1_4:
s_or_b32 exec_lo, exec_lo, s0         ; reconverge: EXEC = all lanes again
```

This is the reconvergence stack done by the compiler. The **EXEC** register is the active mask
("a bit mask with one bit per thread, which is applied to vector instructions" [doc: RDNA 2 ISA
§2]). Saved masks live in scalar registers (`s0`), and nesting gets more of them. The `gfx90a`
build is identical but uses 64-bit `exec` and `s_and_saveexec_b64`, because CDNA runs
**wave64** (`.wavefront_size: 64`). RDNA "is primarily natively wave32", and wave64 instructions
issue twice, "once for the low 32 workitems, and then again for the high 32" [doc: RDNA 1.0 ISA
§2.1].

In PTX the same branch is a **predicate**: `setp.eq.b32 %p1, %r5, 1;` sets a per-thread 1-bit
register, and `@%p4 bra LBB1_2;` branches under it. PTX is written for one thread. The masking
and reconvergence happen below it, in SASS and hardware. **Predication** means any instruction
can be guarded this way. For short branches, a compiler can predicate both sides and avoid the
branch entirely. Clang chose real branches here, because the "then" side is 4 dependent FMAs.

How Mesa's AMD compiler decides between those two code shapes: ACO's `visit_if`
(`aco_select_nir.cpp:1090`) asks `nir_src_is_divergent(&if_stmt->condition)`. If the condition is
uniform, it emits `begin_uniform_if_then`: a scalar branch, with no EXEC changes. If it is
divergent, it emits `begin_divergent_if_then` (`aco_isel_cfg.cpp:289`), which produces the EXEC
dance above. ACO's README explains that it keeps two CFGs: the "logical CFG", which is the
program's control flow, and the "linear CFG", which "represents how the program is physically
executed on GPU" (following Karrenberg and Hack's *Whole-Function Vectorization*). Divergence is
computed by NIR's `nir_divergence_analysis.c`, which implements "The Simple Divergence Analysis"
of Sampaio et al. (TOPLAS 2013). It sets `nir_def::divergent` (`nir.h:1121`) on every SSA value
that "may have different values in different SIMD invocations".

## 3. The memory hierarchy: coalescing and bank conflicts

**The idea.** Going from fast to slow [doc, CUDA guide §5.1 and the H100 blog]: registers (256 KB
per SM), **shared memory** (NVIDIA) / **LDS** (local data share, AMD), which is a
software-managed scratchpad that shares SRAM with the L1 cache (100 KB per SM on CC 8.6, 228 KB
on 9.0), then a chip-wide **L2** (50 MB on H100), then **HBM** or **GDDR** DRAM. GPU caches are
small *per thread*. An H100 SM can hold 2,048 threads, so its 256 KB of combined L1/shared
memory (Hopper blog, from memory) comes to about 128 bytes per thread. That is why GPU code moves data explicitly through shared memory
instead of relying on the cache.

Two rules decide how fast a warp's memory instruction is:

1. **Coalescing (global memory).** The 32 addresses of a warp are merged into as few memory
   transactions as possible. DRAM and L2 move data in 32-byte sectors and 128-byte lines. If
   lane *i* reads `x[i]`, the warp needs 128 contiguous bytes, which is 4 sectors and 1 line. If
   lane *i* reads `x[i*32]`, it needs 32 separate sectors, and 7/8 of the bytes moved are wasted.
   (From the *CUDA Best Practices Guide* §10.2.1, as I remember it: global accesses become
   32-byte transactions. I did not re-read that section.)
2. **Bank conflicts (shared memory).** "Shared memory has 32 banks that are organized such that
   successive 32-bit words map to successive banks. Each bank has a bandwidth of 32 bits per
   clock cycle" [doc: CUDA guide §2.3]. If several lanes hit *different* words in the same bank,
   the access is replayed once per word. AMD's LDS is 128 kB per WGP with **64 banks** of 4 bytes
   [doc: RDNA 2 ISA].

**Experiment [sim].** `mem.py` computes, for one 32-lane warp reading 4-byte floats at
`base + lane*stride`, the set of 128-byte lines and 32-byte sectors it touches. It also computes
the worst bank load for a shared-memory access at `lane*stride` words:

| stride (floats) | 128 B lines | 32 B sectors | bytes moved for 128 useful | efficiency |
|---|---|---|---|---|
| 1 | 1 | 4 | 128 | **100%** |
| 1, base shifted by 4 bytes | 2 | 5 | 160 | 80% |
| 2 | 2 | 8 | 256 | 50% |
| 4 | 4 | 16 | 512 | 25% |
| 8 | 8 | 32 | 1,024 | 12.5% |
| 32 | 32 | 32 | 1,024 | **12.5%** |

| shared-memory stride (32-bit words) | 1 | 2 | 3 | 4 | 8 | 16 | 17 | 32 | 33 |
|---|---|---|---|---|---|---|---|---|---|
| passes needed (n-way conflict) | 1 | 2 | 1 | 4 | 8 | 16 | 1 | **32** | **1** |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1f77b4, #ff7f0e"}}}}%%
xychart-beta
    title "One warp: sectors and bank passes vs stride [sim]"
    x-axis "stride (elements)" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 14, 16, 20, 24, 28, 31, 32]
    y-axis "count" 0 --> 34
    line [4, 8, 12, 16, 20, 24, 28, 32, 32, 32, 32, 32, 32, 32, 32, 32, 32, 32]
    line [1, 2, 1, 4, 1, 2, 1, 8, 1, 2, 4, 2, 16, 4, 8, 4, 1, 32]
```

(Blue: 32-byte global-memory sectors touched. Orange: shared-memory passes, the n-way bank conflict.)

- Global memory: the sector count grows linearly with the stride and saturates at **one sector
  per lane** from stride 8 on. A badly strided kernel moves 8x the bytes it uses.
- Shared memory: the conflict degree is `gcd(stride, 32)`. Odd strides are free. Powers of two
  are the worst case. This is why the classic matrix transpose pads its shared tile to 33 columns:
  a column read then has stride 33, and the 32-way conflict becomes no conflict.
- The two rules point in opposite directions for the same access. A *column* of a row-major tile
  is a conflict in shared memory and a non-coalesced read in global memory. Tiled kernels load
  rows from global memory (coalesced), then read columns from shared memory with padding.

## 4. Occupancy and register pressure

**The idea.** Section 1 showed that latency hiding needs many resident warps. **Occupancy** is
resident warps / maximum warps per SM. It is limited by whichever resource runs out first:

- **registers**: 65,536 per SM, allocated per warp in units of 256 (the allocation granularity
  is from NVIDIA's occupancy calculator, from memory),
- **shared memory**: 100 KB per SM on CC 8.6, minus 1 KB that CUDA reserves per block,
- **warp slots**: 48 on CC 8.6,
- **block slots**: 16 on CC 8.6.

The limits are from [doc: CUDA guide §5.1; Ampere Tuning Guide §1.4.1.1: "CUDA reserves 1 KB of
shared memory per thread block"]. A thread that needs more registers than the compiler gives it
**spills** to "local memory", which is per-thread DRAM behind the caches. So compilers trade
registers for occupancy.

**Experiment [sim]: an occupancy calculator** (`mem.py occ`), using the CC 8.6 limits above. It
is simplified: real hardware also splits registers across 4 sub-partitions, which I don't model.

| threads/block | regs/thread | shared/block | active warps | occupancy | limited by |
|---|---|---|---|---|---|
| 256 | 32 | 0 | 48 | **100%** | warp slots |
| 256 | 64 | 0 | 32 | 67% | registers |
| 256 | 128 | 0 | 16 | **33%** | registers |
| 1024 | 32 | 0 | 32 | 67% | warp slots (48 is not a multiple of 32) |
| 256 | 32 | 16 KB | 40 | 83% | shared memory (5 blocks of 17 KB) |
| 256 | 32 | 48 KB | 16 | 33% | shared memory |
| 64 | 32 | 0 | 32 | 67% | block slots (16 x 2 warps) |
| 32 | 32 | 0 | 16 | 33% | block slots |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1f77b4, #ff7f0e"}}}}%%
xychart-beta
    title "Occupancy vs registers per thread [sim]"
    x-axis "registers per thread (256-thread blocks)" [16, 24, 32, 40, 48, 56, 64, 72, 80, 96, 128, 168, 200, 255]
    y-axis "occupancy %" 0 --> 100
    line [100, 100, 100, 100, 83, 67, 67, 50, 50, 33, 33, 17, 17, 17]
    line [100, 100, 100, 75, 62, 50, 50, 38, 38, 25, 25, 12, 12, 12]
```

(Blue: CC 8.6, 48 warps max. Orange: CC 9.0, 64 warps max. The register file is the
same 64K, so a register-heavy kernel reaches a smaller *fraction* of the bigger warp limit.)

The steps are the useful part. Going from 40 to 48 registers per thread costs a whole block of
8 warps (100% → 83%). Going from 48 to 56 costs another block. This is why `__launch_bounds__`
and `-maxrregcount` exist. Section 1's model shows that losing occupancy only hurts when there
is too little arithmetic per load to cover latency.

**Experiment [compiled]: what the compiler reports.** The LLVM AMDGPU backend prints its own
occupancy estimate in the assembly. For the SAXPY kernel on `gfx1030` it reports
`NumVgprs: 4, NumSgprs: 10, Occupancy: 16` (waves per SIMD). For `gfx90a` it reports
`Occupancy: 8`. A matrix kernel with an MFMA instruction (section 7) reports
`NumVgprs: 6, NumAgprs: 16, TotalNumVgprs: 24`. AMD splits **SGPRs** (scalar registers, one
value per wave, used for uniform values like the mask or the base pointer) from **VGPRs** (one
value per lane). That split is where NIR's divergence analysis pays off: every value it proves
uniform goes into a cheap SGPR and does not use up a VGPR in each of 32-64 lanes.

## 5. The programming model, and running it on lavapipe

**The idea.** Every GPU compute API has the same three levels: a **grid** of **blocks**, and
each block has up to 1,024 **threads**. A block always runs on one SM. Its threads can share
memory and synchronize with a barrier. Blocks must be independent, because the hardware runs them
in any order on any SM. That is what lets the same program scale from 8 SMs to 132.

| Concept | CUDA | HIP (AMD) | OpenCL | Vulkan / GLSL | WebGPU / WGSL |
|---|---|---|---|---|---|
| one thread | thread | thread | work-item | invocation | invocation |
| SIMD group | warp (32) | wavefront (32/64) | sub-group | subgroup | subgroup (extension) |
| block | thread block | block | work-group | workgroup | workgroup |
| grid | grid `<<<g, b>>>` | grid | NDRange | `vkCmdDispatch(x,y,z)` | `dispatchWorkgroups` |
| block memory | `__shared__` | `__shared__` (LDS) | `__local` | `shared` | `var<workgroup>` |
| barrier | `__syncthreads()` | `__syncthreads()` | `barrier(...)` | `barrier()` | `workgroupBarrier()` |
| shipped as | PTX + SASS | AMDGCN code object | source or SPIR-V | SPIR-V | WGSL text |

**Experiment [measured-CPU]: a Vulkan "GPU" that is a CPU.** Mesa's **lavapipe** implements
Vulkan on top of **llvmpipe**, a Gallium driver that JIT-compiles shaders to x86 with LLVM.

```
$ vulkaninfo --summary          (XDG_RUNTIME_DIR set, no display)
    deviceType         = PHYSICAL_DEVICE_TYPE_CPU
    deviceName         = llvmpipe (LLVM 15.0.6, 256 bits)
    driverInfo         = Mesa 22.3.6 (LLVM 15.0.6)
    conformanceVersion = 1.3.1.1
$ vulkaninfo | grep ...
    subgroupSize                    = 8
    maxComputeWorkGroupInvocations  = 1024
    maxComputeSharedMemorySize      = 32768
    memoryHeaps[0].size             = 2147483648 (2.00 GiB)    <- system RAM
$ eglinfo -B     (surfaceless platform)  ->  EGL driver name: swrast
wgpu adapters:  "llvmpipe (LLVM 15.0.6, 256 bits) (CPU) via Vulkan"
                "llvmpipe ... via OpenGL", description "4.5 (Core Profile) Mesa 22.3.6"
```

`subgroupSize = 8` is the CPU's "warp". In the current source, `lp_screen.c:181` sets
`caps->subgroup_sizes = lp_native_vector_width / 32`. With 256-bit vectors that is 8 lanes of
32-bit floats. llvmpipe uses 256 bits even though this CPU has AVX-512. A "workgroup" of 256
invocations becomes a loop over 32 subgroups of 8 lanes. In `lp_state_cs.c`, `num_subgroup_loop`
is the invocation count rounded up to the vector length (`:614-615`). When the shader uses a
barrier, each subgroup becomes an LLVM **coroutine** that suspends at the barrier:
`bool use_coro = nir->info.uses_control_barrier || is_mesh;` (`:329`). Workgroups are spread
over a thread pool (`lp_cs_tpool.c`); here it has 1 vCPU.

I ran WGSL kernels through wgpu (WGSL → naga → SPIR-V → lavapipe). The timing covers
submit + wait (a 16-byte readback), with buffers already uploaded. Each result was checked
against numpy (max error 0 for SAXPY, 2e-5 for matmul).

| Kernel (fp32) | lavapipe (median of 9) | numpy on the same core | ratio |
|---|---|---|---|
| SAXPY `y = 2x + y`, n = 4M (48 MB of traffic) | 17.3-21.8 ms = **2.4-3.0 GB/s** | 2.7-3.2 ms = **16-18 GB/s** (2 numpy passes via a temp) | ~6-7x |
| matmul 256³, naive (one thread per output) | 42-48 ms = **0.70-0.82 GFLOP/s** | 0.19-0.30 ms = **125-181 GFLOP/s** (OpenBLAS) | ~200x |
| matmul 256³, tiled with 16x16 `var<workgroup>` tiles + 2 barriers | 67-90 ms = 0.38-0.50 GFLOP/s | | |
| matmul 512³ naive / tiled | 422 / 528 ms = 0.64 / 0.51 GFLOP/s | 1.6 ms = 168 GFLOP/s | |

These are the quiet rounds. In two later rounds a neighbour was busy, and both columns got
about 2x slower (lavapipe 32-43 ms, numpy 6.6-7.9 ms median). My first numpy SAXPY line had a
bug (it computed `4x`, not `2x + y`). The numbers above are from the fixed version.

SAXPY at different sizes, to separate fixed cost from per-element cost:

| n | 256 | 4,096 | 65,536 | 1,048,576 | 4,194,304 |
|---|---|---|---|---|---|
| median ms per dispatch | 0.118 | 0.123 | 0.387 | 4.39 | 19.3 |
| ns per element | 463 | 30 | 5.9 | 4.2 | 4.6 |

Why it is slow. The first point is measured; the rest are inferences, because this Debian build
has no shader dump:

- **It is one CPU core.** The "GPU" has 8 lanes and 1 core, against 16,896 FP32 lanes on an H100.
  A real GPU would hide each SAXPY load behind other warps. Here every subgroup waits for its own
  loads in turn.
- **About 0.12 ms of fixed cost per submit** (measured): command recording, the queue thread,
  and fences. A real GPU has fixed launch costs too, of a few microseconds. That is why small
  kernels get *fused*.
- **The tiled matmul is slower than the naive one on lavapipe.** On a real GPU it would be the
  faster one, because shared memory saves global bandwidth. On a CPU, "shared memory" is just
  more RAM, the naive version's reuse is already served by the CPU caches, and the barrier forces
  the coroutine path (`use_coro`). Each barrier then becomes 32 coroutine suspends and resumes per
  workgroup. (Mesa 22.3.6 may have used coroutines for all compute shaders; I read only the
  current source.)
- numpy's matmul is OpenBLAS: cache-blocked AVX-512 FMA, written by hand for exactly this CPU.

`LP_DEBUG=cs`, `GALLIVM_DEBUG=ir` and `NIR_DEBUG=print_cs` printed **nothing**. `strings` on the
Debian `libvulkan_lvp.so` lists `LP_PERF` and `LVP_POISON_MEMORY` but none of those variables.
Debian builds Mesa as a release build, and the debug options are compiled out. That is why I
built `spirv2nir` myself (section 6).

## 6. The driver and compiler stack: SPIR-V, NIR, PTX, and command buffers

**The idea.** GPU programs ship in an intermediate form. The driver finishes compiling them at
run time for the exact chip, because GPU ISAs change every generation and vendors do not promise
binary compatibility.

- **NVIDIA:** CUDA C++ → **PTX**, a documented virtual ISA for one thread with unlimited virtual
  registers → `ptxas` (or the driver's JIT) → **SASS**, the real ISA, which is mostly
  undocumented. A binary can carry both, so newer GPUs JIT the PTX.
- **Vulkan/OpenGL/OpenCL:** the application ships **SPIR-V**, a Khronos binary SSA IR. Mesa's
  drivers convert it with `spirv_to_nir` (`spirv_to_nir.c`, 7,679 lines) into **NIR**, run shared
  optimization passes, then hand it to a backend: **ACO** for AMD (`src/amd/compiler`), ir3 for
  Qualcomm Adreno (freedreno), or gallivm/LLVM for llvmpipe.
- **WebGPU:** WGSL text → the browser or wgpu (naga) translates it to SPIR-V, MSL or HLSL.

```mermaid
flowchart LR
    cu["CUDA C++"] --> ptx["PTX<br/>virtual ISA"]
    ptx --> sass["SASS<br/>(ptxas, not run here)"]
    hip["HIP / OpenCL C"] --> llvm["LLVM IR"]
    llvm --> gcn["AMDGCN ISA<br/>s_and_saveexec ..."]
    glsl["GLSL / HLSL"] --> spv["SPIR-V"]
    wgsl["WGSL"] -- "naga" --> spv
    spv -- "spirv_to_nir" --> nir["NIR<br/>SSA, structured if / loop"]
    nir --> aco["ACO: AMD RDNA / GCN"]
    nir --> ir3["ir3: Adreno"]
    nir --> gallivm["gallivm + LLVM:<br/>llvmpipe x86 SIMD"]
```

**Experiment [compiled]: one SAXPY through each IR.** The GLSL source:

```glsl
layout(local_size_x = 256) in;
layout(std430, binding = 0) readonly buffer X { float x[]; };
layout(std430, binding = 1) buffer Y { float y[]; };
layout(push_constant) uniform P { float a; uint n; };
void main() { uint i = gl_GlobalInvocationID.x; if (i < n) y[i] = a * x[i] + y[i]; }
```

`glslangValidator -V` → 1,508 bytes of SPIR-V. The `spirv-dis` output, trimmed:

```
OpExecutionMode %main LocalSize 256 1 1
%27 = OpULessThan %bool %16 %25
      OpSelectionMerge %29 None             ; <- the reconvergence point, named in the IR
      OpBranchConditional %27 %28 %29
%28 = OpLabel
%46 = OpLoad %float %45                     ; x[i]
%47 = OpFMul %float %38 %46
%50 = OpLoad %float %49                     ; y[i]
%51 = OpFAdd %float %47 %50
      OpStore %52 %51
```

SPIR-V requires **structured control flow**: every conditional branch declares its merge block
(`OpSelectionMerge %29`). That is the reconvergence PC from section 2, given to the driver for
free.

Then I ran Mesa's `spirv2nir -s cs --optimize saxpy.spv`, built from source at `0b6d3f4`, which
is newer than the 22.3.6 runtime. Trimmed output:

```
shader: MESA_SHADER_COMPUTE
workgroup_size: 256, 1, 1
impl main {
    block b0:
    32x3   %1 = @load_deref (%0)                         // gl_GlobalInvocationID
    32     %4 = @load_deref (%3)                         // push constant n
    1      %5 = ult %1.x, %4
    if %5 {
        block b1:
        32    %10 = @vulkan_resource_index (%9 (0x0)) (desc_set=0, binding=0, desc_type=SSBO ...)
        32    %15 = @load_deref (%14) (access=readonly)  // x[i]
        32    %16 = fmul %8, %15
        32    %22 = @load_deref (%21)                    // y[i]
        32    %23 = fadd %16, %22
                    @store_deref (%21, %23) (wrmask=x)
    } else { block b2: }
    block b3:
}
```

NIR keeps `if` and `loop` as tree nodes rather than as arbitrary jumps. Every value has a bit
size (`32`, `32x3`, `1`). Resource access is an **intrinsic** (`@vulkan_resource_index`,
`@load_deref`) that each driver lowers its own way. `nir_opcodes.py` defines 283 ALU opcodes and
`nir_intrinsics.py` 411 intrinsics (my counts of definition lines). Compare the clang PTX for the
same kernel: `setp.ge.s32 %p1, %r1, %r2; @%p1 bra LBB0_2; ... ld.global.f32 ...;
fma.rn.f32 %f4, %f2, %f1, %f3; st.global.f32`. CUDA contracts `a*x+y` into one `fma`, but the
GLSL path keeps `fmul` + `fadd`. GLSL only allows fusion where the driver decides it may.

**What failed:** I wanted ACO's real output. Mesa has a "null winsys" that fakes an AMD GPU. With
`RADV_FORCE_FAMILY=navi21`, wgpu listed `Null hardware (RADV NAVI21) (DiscreteGPU) via Vulkan`.
But device creation failed ("Parent device is lost"), and `vulkaninfo` segfaulted. gdb showed a
call to address `0x0` inside `libvulkan_radeon.so`, so the 22.3.6 null winsys lacks a callback
that device creation needs. The AMD ISA in this note therefore comes from **LLVM's** AMDGPU
backend, not ACO. I also did not run `ptxas` (it needs the multi-GB CUDA toolkit), so there is
no SASS here.

**Command buffers and queues.** The CPU never "calls" a GPU kernel. It records commands (bind
pipeline, bind buffers, dispatch, barrier, copy) into a **command buffer**, then submits it to a
**queue**, and later waits on a **fence**. On real hardware the command buffer is memory that the
GPU's command processor reads by DMA after the kernel driver rings a doorbell [doc: Giesen part 2].
lavapipe mimics this in software. `vkCmd*` calls are recorded into a `vk_cmd_queue` list. On
`vkQueueSubmit` a submit thread (`vk_queue_enable_submit_thread`, `lvp_device.c:1940`) runs
`lvp_queue_submit` (`:1880`), which calls `lvp_execute_cmds` (`lvp_execute.c:6325`). That walks the
list and, for a dispatch, calls `handle_dispatch` (`:3311`) →
`state->pctx->launch_grid(state->pctx, &state->dispatch_info)`, which is llvmpipe's compute entry.

```mermaid
sequenceDiagram
    participant App as App thread
    participant Drv as Driver (lavapipe)
    participant Q as Queue thread
    participant Dev as "GPU" (llvmpipe threads)
    App->>Drv: vkBeginCommandBuffer, vkCmdBindPipeline, vkCmdDispatch(16384,1,1)
    Note over Drv: only recorded into vk_cmd_queue, nothing runs yet
    App->>Drv: vkQueueSubmit(cmdbuf, fence)
    Drv->>Q: hand over the submit, return at once
    Q->>Dev: lvp_execute_cmds, handle_dispatch, launch_grid
    Dev-->>Q: all workgroups done
    Q-->>App: signal fence
    Note over App,Drv: vkWaitForFences returns, about 0.12 ms round trip here
```

## 7. Tensor cores, and the roofline: why LLM inference runs on GPUs

**Matrix units.** Since Volta, NVIDIA SMs have **tensor cores**. One *warp-wide* instruction
multiplies small matrix tiles: the warp's 32 threads together hold a 16x16 fp16 A tile, a B tile,
and an fp32 accumulator, each spread across their registers. AMD CDNA has the same idea as
**MFMA** (matrix fused multiply-add) with separate accumulator registers (AGPRs), and RDNA3 has
**WMMA**. Each instruction does hundreds to thousands of multiply-adds, so the instruction fetch
and register traffic per FLOP almost disappear. That is where the large numbers come from: H100
SXM does **66.9 TFLOP/s** FP32 on its normal lanes and **989.4 TFLOP/s** dense FP16 on tensor
cores [doc: Hopper architecture; the datasheet's 1,979 is with 2:4 sparsity].

**Experiment [compiled]:**

```
# NVIDIA, sm_80, PTX 7.0 (clang builtins __hmma_m16n16k16_*)
wmma.load.a.sync.aligned.row.m16n16k16.f16  {%hh1, ..., %hh8}, [%rd1], %r1;
wmma.mma.sync.aligned.row.col.m16n16k16.f32.f32  ...
wmma.store.d.sync.aligned.row.m16n16k16.f32  [%rd3], {%f9, ..., %f16}, %r1;
# AMD CDNA2, gfx90a (__builtin_amdgcn_mfma_f32_32x32x8f16)
v_mfma_f32_32x32x8f16 a[0:15], v[2:3], v[4:5], a[0:15]     ; NumAgprs: 16
```

Each thread holds 8 registers of A (`%hh1..%hh8`, packed fp16 pairs) and 8 floats of C. Only the
warp *as a whole* has the matrix. The `.sync.aligned` suffix means all 32 lanes must execute it
together, unmasked. This is SIMT turned into plain SIMD on purpose.

**Experiment [measured-CPU]: why spec sheets list "with FP32 accumulate".** In numpy I emulated
fp16 inputs multiplied in 16-wide k-chunks (like an MMA tile), with the running sum kept in fp16
or in fp32. Error is relative to fp64:

| K (dot length) | fp16 accumulator | fp32 accumulator |
|---|---|---|
| 256 | 5.3e-4 | 9.3e-8 |
| 4,096 | **2.1e-3** | 2.7e-7 |

The fp16 accumulator loses about 4 orders of magnitude. The RTX 4090 sheet lists **330.3**
TFLOP/s FP16 tensor with FP16 accumulate but **165.2** with FP32 accumulate [doc: Ada whitepaper
App. A]. Training and LLM inference use the fp32-accumulate rate.

**The roofline.** A kernel's speed is bounded by `min(peak FLOP/s, arithmetic intensity x memory
bandwidth)`. **Arithmetic intensity** (AI) is FLOPs per byte moved from DRAM. The **ridge point**
`peak / bandwidth` is the AI a kernel needs before compute, rather than memory, becomes the limit.

| Machine | peak used | bandwidth | ridge (FLOP/byte) | source |
|---|---|---|---|---|
| H100 SXM, FP16 tensor (dense) | 989.4 TFLOP/s | 3.35 TB/s | **295** | [doc] |
| H100 SXM, FP32 lanes | 66.9 TFLOP/s | 3.35 TB/s | 20 | [doc] |
| RTX 4090, FP16 tensor, FP32 accumulate | 165.2 TFLOP/s | 1.008 TB/s | 164 | [doc] |
| this VM, 1 core, fp32 | 0.181 TFLOP/s (numpy sgemm, best) | 26.6 GB/s (numpy GEMV 64 MiB) | **6.8** | [measured-CPU] |

| Kernel | AI (FLOP/byte) | H100 bound | RTX 4090 bound | this core |
|---|---|---|---|---|
| SAXPY fp32 (2 FLOP / 12 B) | 0.17 | 0.56 TFLOP/s | 0.17 | 0.004 |
| GEMV fp32 (`W @ x`, W read once) | 0.5 | 1.7 | 0.50 | 0.013 (**measured 13.3 GFLOP/s**) |
| GEMV fp16 weights | 1 | 3.4 | 1.0 | 0.027 |
| GEMV Q4_0 weights (4.5 bits) | 3.6 | 11.9 | 3.6 | 0.095 |
| GEMM fp16 4096³ (ideal reuse) | 1,365 | **989** (peak) | 165 (peak) | 0.18 (peak) |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2ca02c, #1f77b4, #d62728"}}}}%%
xychart-beta
    title "Roofline, log10 of GFLOP/s"
    x-axis "arithmetic intensity, FLOP per byte" [0.125, 0.25, 0.5, 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024]
    y-axis "log10 GFLOP/s" 0 --> 6.5
    line [2.62, 2.92, 3.22, 3.53, 3.83, 4.13, 4.43, 4.73, 5.03, 5.33, 5.63, 5.93, 6.0, 6.0]
    line [2.1, 2.4, 2.7, 3.0, 3.3, 3.61, 3.91, 4.21, 4.51, 4.81, 5.11, 5.22, 5.22, 5.22]
    line [0.52, 0.82, 1.12, 1.42, 1.73, 2.03, 2.26, 2.26, 2.26, 2.26, 2.26, 2.26, 2.26, 2.26]
```

(Green: H100 FP16 tensor [doc]. Blue: RTX 4090 FP16 tensor with FP32 accumulate [doc]. Red: this core, fp32 [measured-CPU]. Each line
is `min(peak, AI x bandwidth)`; I computed the points, I did not measure them on a GPU.)

**What this means for llama.cpp.** [52-llama-cpp.md](52-llama-cpp.md) measured that decoding
one token is a matrix-*vector* product over all weights. That is GEMV, at AI ≈ 1-4. On every
machine above it sits far left of the ridge, so it is **bandwidth-bound**. Tokens/s ≈ bandwidth /
bytes of weights. For a 7B-parameter model at 4.5 bits per weight (6.74e9 x 4.5 / 8 = 3.79 GB,
my arithmetic):

| | bandwidth | decode bound, tokens/s | basis |
|---|---|---|---|
| H100 SXM | 3.35 TB/s | ~880 | [doc] spec, upper bound |
| RTX 4090 | 1.008 TB/s | ~265 | [doc] spec, upper bound |
| this VM, 1 core | 14-28 GB/s | ~4-7 | [note 52](52-llama-cpp.md) measured 14.3 GB/s for Q4_0 decode |

So a GPU speeds up decode by its **bandwidth** ratio (~120-240x here), not its FLOP ratio
(~5,000x for tensor FP16 vs this core). The FLOPs pay off when you raise the AI. Prefill
processes many prompt tokens per weight read. Batching B users' decodes together multiplies the
GEMV's AI by about B. On an H100, fp16 weights need a batch of roughly 300 before decode becomes
compute-bound. That is an inference from the ridge point, not a measurement. It is why
inference servers batch requests.

## 8. The graphics pipeline, briefly, and tiles everywhere

**The idea.** Before compute, GPUs existed to draw triangles. The fixed pipeline: the **vertex
shader** transforms each vertex. **Primitive assembly** and clipping build triangles. The
**rasterizer** finds which pixels each triangle covers. The **fragment (pixel) shader** colors
each covered pixel. **ROPs** (raster output units) do depth test and blending into the
framebuffer. The shaders run on the same SIMT cores as compute. Rasterization, texture filtering
and blending are fixed-function hardware.

Hardware rasterizers evaluate three **edge functions** `E(x,y) = ax + by + c` per triangle.
Stepping one pixel right adds `a`, so a block of pixels is "a bunch of integer adders" in
parallel. A *coarse* rasterizer first finds candidate tiles, then a *fine* one produces coverage
masks per 8x8 block [doc: Giesen part 6]. Pixels are shaded in **2x2 quads**, so that texture
derivatives can be computed from neighbors. That means tiny triangles waste lanes, and "with tiny
triangles, it's easy to get either triangle setup or coarse rasterization bound" [Giesen part 6].

```mermaid
flowchart TD
    vb["vertex buffers"] --> vs["vertex shader<br/>SIMT cores"]
    vs --> pa["primitive assembly,<br/>clip, cull, viewport"]
    pa --> bin{"tiled GPU?<br/>(mobile)"}
    bin -- "yes: binning pass<br/>triangles sorted per screen tile" --> tilemem["per tile:<br/>raster + shade in on-chip memory,<br/>write tile out once"]
    bin -- "no: immediate mode<br/>(desktop)" --> rast["rasterizer<br/>edge functions, 2x2 quads"]
    rast --> fs["fragment shader<br/>SIMT cores"]
    fs --> rop["ROP: depth test,<br/>blend into framebuffer in DRAM"]
    tilemem --> fb["framebuffer"]
    rop --> fb
```

**Tiled renderers.** Mobile GPUs (Arm Mali, Qualcomm Adreno, Apple, Imagination PowerVR) are
mostly *tile-based*. A binning pass sorts every triangle into screen tiles. Then each tile is
rasterized, shaded, depth-tested and blended entirely in on-chip memory, and written to DRAM once.
Phones have little DRAM bandwidth to spend, and that bandwidth costs power. Giesen calls desktop
GPUs "sort-last" and notes that tiled renderers "need at least another 'ultra-coarse'
rasterization stage ... usually called 'binning'" [part 6].

**llvmpipe is itself a binning tile renderer**, and its source makes the hierarchy concrete:

- `lp_limits.h:39-40`: `TILE_ORDER 6`, so `TILE_SIZE` = **64x64** pixels.
- `lp_setup_bin_triangle` (`lp_setup_tri.c:763`) puts each triangle into the bins of the 64x64
  tiles its bounding box touches (`lp_scene_bin_cmd_with_state`). A triangle that fits in one
  tile is binned with a smaller 16x16 or 4x4 rasterizer command.
- Rasterizer threads take whole tiles. `lp_rast_triangle` (`lp_rast_tri_tmp.h:172`) walks 16x16
  blocks. `do_block_16` (`:88`) evaluates the edge planes at the corners of its sixteen 4x4
  sub-blocks and builds `outmask` / `partmask` bit masks. Fully covered 4x4 blocks are shaded
  directly; partial ones go to `do_block_4` (`:43`), which builds a 16-bit per-pixel coverage mask
  and calls `lp_rast_shade_quads_mask_sample`. That is Giesen's coarse/fine edge-function scheme,
  done with integer SIMD on a CPU.

The old software renderers in [49-doom-quake.md](49-doom-quake.md) drew spans one scanline at a
time. Hardware and llvmpipe instead test **blocks** in parallel. Chrome's SwiftShader
([21-browser-rendering.md](21-browser-rendering.md)) is the same kind of CPU Vulkan
implementation as lavapipe.

**Experiment [measured-CPU]: llvmpipe drawing a 1024x1024 frame** through wgpu (Vulkan →
lavapipe). The same screen area is covered by 2 to 524,288 triangles, with a trivial fragment
shader. Median of 5, with the frame read back to check it (all 1,048,576 pixels written, center
pixel `[128,127,64,255]` as expected):

| triangles | pixels per triangle | ms per frame (2 runs) |
|---|---|---|
| 2 | 524,288 | 2.3 / 3.0 |
| 128 | 8,192 | 2.3 / 2.8 |
| 8,192 | 128 | 5.3 / 5.4 |
| 131,072 | 8 | 26.9 / 24.6 |
| 524,288 | **2** | **93.2 / 94.8** |

The fragment cost, with one full-screen quad and a loop of `fract()` per pixel:

| fragment loop iterations | 0 | 8 | 32 | 128 |
|---|---|---|---|---|
| ms per frame | 2.5-2.7 | 5.7-6.8 | 19.8-23.5 | 99.9-124.3 |
| ns per pixel | 2.4-2.6 | 5.5-6.5 | 18.8-22.4 | 95-119 |

- Same pixels, 30-40x the time: at 2 pixels per triangle, the frame is bound by **per-triangle
  setup and binning** (about 180 ns per triangle here), not by pixels. That is Giesen's
  "tiny triangles" warning, measured on the software version.
- A trivial full-screen frame costs about 2.5 ns per pixel, which is about 0.4 Gpixel/s on one
  core. Shader cost then grows linearly with the work per pixel, at about 0.7-0.9 ns per loop
  iteration per pixel. The 8-lane vectors divide that cost, but nothing hides it.

## Things that make GPUs special

- **Latency is hidden, not avoided.** No branch prediction, no out-of-order execution, small
  caches per thread. Instead there are 48-64 resident warps per SM, with all their registers on
  chip, and a free switch every cycle. My model needs about `LAT/(K+1)` warps (about 45 for a
  400-cycle load with 8 ALU ops each) to keep one scheduler busy.
- **SIMT: scalar code, SIMD hardware.** A warp issues once for 32 lanes and turns lanes off with
  a mask. Divergent branches cost both sides (54% utilization for even/odd), and loops cost the
  longest lane (7% when one lane loops 32x). AMD makes the mask visible as `EXEC` and
  `s_and_saveexec`. SPIR-V names the reconvergence point (`OpSelectionMerge`).
- **Bandwidth only if you ask together.** A coalesced warp moves 128 B in 4 sectors. Stride ≥ 8
  moves 1,024 B for the same data. Shared memory has 32 banks, so the conflict degree is
  `gcd(stride, 32)`, and a padding column fixes it.
- **Occupancy is a resource puzzle.** 64K registers per SM: 32 registers/thread gives 100%,
  64 gives 67%, 128 gives 33% on CC 8.6.
- **Compilers decide uniformity.** NIR's divergence analysis marks every SSA value uniform or
  divergent. ACO then uses scalar registers and scalar branches for uniform ones, and EXEC masks
  for the rest.
- **Matrix units dominate the FLOP budget.** 989 dense FP16 tensor TFLOP/s vs 67 FP32 on H100.
  But GEMV, and therefore LLM decode, at AI ≈ 1-4 runs at memory speed, so tokens/s scales with
  the 3.35 TB/s, not the FLOPs.
- **Everything is asynchronous and recorded.** Command buffers, queues and fences. lavapipe's
  round trip here is about 0.12 ms even for 256 elements.

## Where to start reading

1. NVIDIA, *CUDA Programming Guide* §2.3 (thread hierarchy, shared-memory banks) and §3.2 (SIMT,
   independent thread scheduling); then §5.1's per-compute-capability table.
2. Fabian Giesen, *A trip through the Graphics Pipeline 2011*, index at
   `fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/`. Read part 2
   (command processor), part 6 (rasterization) and part 13 (compute shaders).
3. AMD, *"RDNA 2" Instruction Set Architecture Reference Guide*, §2 (wave32/64, EXEC, VCC) and
   the LDS chapter. Then compile a kernel yourself:
   `clang -x hip --cuda-device-only -nogpuinc -nogpulib --offload-arch=gfx1030 -O2 -S k.cu`.
4. gpgpu-sim, `src/abstract_hardware_model.cc:1069` (`simt_stack::update`), then
   `src/gpgpu-sim/shader.cc:1477` (`scheduler_unit::cycle`) and the `*_scheduler::order_warps`
   variants.
5. Mesa `src/amd/compiler/README.md` (logical vs linear CFG), then
   `instruction_selection/aco_select_nir.cpp:1090` (`visit_if`) and `aco_isel_cfg.cpp:289`.
6. Mesa `src/compiler/nir/nir.h` (`nir_def` at `:1105`, instruction types at `:1041`) and
   `nir_divergence_analysis.c` (header comment). To see NIR for any SPIR-V, build
   `src/compiler/spirv/spirv2nir`. It needs one Gallium driver enabled (e.g.
   `-Dgallium-drivers=softpipe -Dopengl=true -Dtools=nir`), otherwise `libnir` is built as a stub.
7. Mesa llvmpipe: `lp_limits.h` (tile size), `lp_setup_tri.c:763` (binning),
   `lp_rast_tri_tmp.h` (`do_block_16`, `do_block_4`), `lp_state_cs.c:329` (compute shaders and
   coroutines), and lavapipe's `lvp_execute.c:3311` (`handle_dispatch`).
8. Try it on any Linux box without a GPU:
   ```bash
   sudo apt install mesa-vulkan-drivers vulkan-tools glslang-tools spirv-tools
   vulkaninfo --summary                      # "llvmpipe ... PHYSICAL_DEVICE_TYPE_CPU"
   glslangValidator -V saxpy.comp -o s.spv && spirv-dis s.spv
   pip install wgpu numpy                    # wgpu picks lavapipe when there is no GPU
   ```

Related notes: [34-cpu.md](34-cpu.md) (the latency-oriented design, SIMD, the bandwidth numbers
used above), [52-llama-cpp.md](52-llama-cpp.md) (decode is a bandwidth benchmark),
[21-browser-rendering.md](21-browser-rendering.md) (GPU compositing, SwiftShader),
[49-doom-quake.md](49-doom-quake.md) (software rasterizers by scanline).

---

[← 75. Image formats](75-image-formats.md) · [Index](README.md) · [77. GHC →](77-ghc-haskell.md)

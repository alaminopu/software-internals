# Compilers: LLVM's optimizer and Rust's borrow checker

Source read: `llvm/llvm-project` at `08458ae` (`main`, 2026-11-03). This is a blobless sparse checkout of
`llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp`, `llvm/lib/Transforms/Scalar/`,
`llvm/lib/Passes/` and `llvm/include/llvm/IR/`, plus one file I fetched on its own
(`llvm/lib/Analysis/InlineCost.cpp`). For Rust: `rust-lang/rust` at `6a98084` (2026-11-03), a sparse
checkout of `compiler/rustc_borrowck/` and `compiler/rustc_middle/src/mir/`, plus
`compiler/rustc_session/src/config.rs` fetched on its own.
Experiments: Debian's **clang/opt/llc 14.0.6** (already on the VM), and a temporary rustup
**minimal nightly, rustc 1.101.0-nightly (1c3a65069 2026-11-02)**, which bundles LLVM 23.1.5. I installed
the nightly under `/tmp` and deleted it afterwards. LLVM line numbers refer to `main`. LLVM 14 is
four years older, so its pass names and some output differ from `main`. I say where that matters.

## What it is

A compiler turns source code into machine code. Modern compilers split that job into three
parts that talk through one shared language in the middle:

- The **front end** knows one source language. It parses the code, checks types (and, for
  Rust, borrows), and lowers the program to an **intermediate representation (IR)**.
  Examples: clang for C/C++, rustc for Rust, swiftc for Swift.
- The **middle end** (the "optimizer") rewrites IR into faster IR. It knows nothing about C or
  Rust and nothing about x86 or ARM.
- The **back end** turns IR into machine code for one CPU: it picks instructions, assigns
  registers and lays out the stack.

With N languages and M CPUs you write N front ends and M back ends, not N×M compilers.
LLVM is the most widely used middle and back end: clang, rustc, Swift, Zig and Julia all emit
LLVM IR. An analogy: LLVM IR is like a shipping container. Every factory (front end) packs goods
into the same box, every port (back end) knows how to unload that box, and the optimizer
works on the box without caring who packed it.

```mermaid
flowchart TD
    c["C source"] --> clang["clang front end<br/>parse, types, lower"]
    rs["Rust source"] --> rustc["rustc front end<br/>parse, types, borrowck on MIR"]
    sw["Swift, Zig, Julia ..."] --> other["their front ends"]
    clang --> ir["LLVM IR<br/>(SSA, typed, target-independent)"]
    rustc --> ir
    other --> ir
    ir --> opt["Middle end: pass pipeline<br/>about 100 passes at -O2"]
    opt --> be["Back end: instruction selection,<br/>register allocation, scheduling"]
    be --> x86["x86-64 machine code"]
    be --> arm["AArch64 machine code"]
    be --> more["RISC-V, WebAssembly, ..."]
```

The C function used for most experiments:

```c
static int square(int x) { return x * x; }

int sum_squares(const int *a, int n) {
    int s = 0;
    for (int i = 0; i < n; i++)
        s += square(a[i]);
    return s;
}

int max(int a, int b) {
    int r;
    if (a > b) r = a; else r = b;
    return r;
}
```

## 1. The front end, IR and back end split

Each layer has a clear contract:

| Layer | Input | Output | In this note |
|---|---|---|---|
| Front end | text | LLVM IR, unoptimized | `clang -O0 -S -emit-llvm`, `rustc --emit=llvm-ir` |
| Middle end | LLVM IR | LLVM IR | `opt -passes=...`, the pipeline in `llvm/lib/Passes/` |
| Back end | LLVM IR | assembly / object file | `llc`, `clang -S` |

The front end is allowed to be simple. clang at `-O0` does not try to keep variables in
registers. Every local variable gets a stack slot (`alloca`), and every read and write becomes
a `load` or `store`. Turning those stack slots into fast SSA values is the middle end's job
(section 3). This works well: clang does not need to know SSA construction, and LLVM does it
once for every language.

Rust adds its own middle layer before LLVM. rustc lowers code to **MIR** (Mid-level IR), runs
the borrow checker and its own optimizations on MIR, and only then emits LLVM IR (section 7).
I compiled a Rust version of `sum_squares` with `rustc -C opt-level=2 --emit=llvm-ir`. Its loop
had the same shape as clang's: `%wide.load = load <4 x i32>` and `mul <4 x i32>`. The same LLVM
vectorizer ran on it.

## 2. LLVM IR and SSA

LLVM IR looks like typed assembly for an infinite-register machine:

- Values are named `%0`, `%1`, `%sum` ... and **each one is assigned exactly once**. This is
  **Static Single Assignment (SSA)** form.
- A function is a list of **basic blocks**: straight-line code that ends in one terminator
  (`br`, `ret`, `switch` ...). The blocks and their branches form the **control flow graph (CFG)**.
- `include/llvm/IR/Instruction.def` defines the full instruction set: 71 numbered opcodes,
  from `Ret` (1) to `BitExtract` (71). Two of them (`UserOp1`, `UserOp2`, `:60-61`) are scratch
  opcodes that only passes use internally. By group: 12 terminators, 1 unary, 18 binary,
  7 memory, 14 casts, 2 funclet pads, 15 "other". `Alloca` is opcode 32
  (`Instruction.def:172`) and `PHI` is 57 (`:210`). `BitInsert`/`BitExtract` (70, 71) are recent
  additions that LLVM 14 does not have.

### Phi nodes

SSA has a problem with code like `if (a > b) r = a; else r = b; return r;`. `r` gets two
values on two paths, but SSA allows only one assignment. The fix is a **phi node** at the
point where the paths join. It picks a value based on which block control came from:

```llvm
6:                               ; preds = %5, %4
  %.0 = phi i32 [ %0, %4 ], [ %1, %5 ]    ; = a if we came from %4, = b if from %5
  ret i32 %.0
```

That is real output from `opt -passes=mem2reg` on `max`. The class comment in
`include/llvm/IR/Instructions.h:2721` is fond of it: *"The PHINode class is used to represent
the magical mystical PHI node, that can not exist in nature, but can be synthesized in a
computer scientist's overactive imagination."*

Loops need phis too: the loop header joins the entry edge and the back edge. Here is
`sum_squares` after mem2reg, as a CFG:

```mermaid
flowchart TD
    entry["entry (%2)<br/>br label %3"] --> header
    header["loop header (%3)<br/>s = phi [0, entry], [%10, latch]<br/>i = phi [0, entry], [%12, latch]<br/>%4 = icmp slt i, n"]
    header -- "true" --> body["body (%5)<br/>%8 = load a[i]<br/>%9 = call square(%8)<br/>%10 = add s, %9"]
    header -- "false" --> exit["exit (%13)<br/>ret s"]
    body --> latch["latch (%11)<br/>%12 = add i, 1"]
    latch -- "back edge" --> header
```

Why SSA makes optimization easier: every use of `%10` has exactly one definition, so
"where does this value come from?" is a pointer lookup, not a dataflow analysis. Def-use chains
come for free (`Value::users()` in the C++ API). Constant propagation, dead code elimination
and value numbering all become simple walks over those chains.

## 3. mem2reg: from stack slots to SSA

`clang -O0` output for `sum_squares` has 4 `alloca`s (for `a`, `n`, `s`, `i`), and every use
goes through memory:

```llvm
11:
  %12 = load i32*, i32** %3, align 8      ; reload a
  %13 = load i32, i32* %6, align 4        ; reload i
  ...
  %18 = load i32, i32* %5, align 4        ; reload s
  %19 = add nsw i32 %18, %17
  store i32 %19, i32* %5, align 4         ; write s back
```

The mem2reg pass (class `PromotePass`) removes those stack slots. The file header of
`llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp` (1,366 lines) describes the algorithm:

> *"It promotes alloca instructions which only have loads and stores as uses. An alloca is
> transformed by using iterated dominator frontiers to place PHI nodes, then traversing the
> function in depth-first order to rewrite loads and stores as appropriate."*

This is the classic Cytron et al. SSA construction:

```mermaid
flowchart TD
    a["For each alloca:<br/>isAllocaPromotable? (:66)<br/>only plain loads/stores, no address taken"] -- "no" --> keep["Leave it in memory"]
    a -- "yes" --> fast{"Simple case?"}
    fast -- "one store" --> one["rewriteSingleStoreAlloca (:576)<br/>replace loads with the stored value"]
    fast -- "used in one block" --> blk["promoteSingleBlockAlloca (:689)"]
    fast -- "general" --> live["ComputeLiveInBlocks (:979)<br/>where is the variable live?"]
    live --> idf["IDF.calculate (:988)<br/>iterated dominance frontier<br/>of the blocks that store to it"]
    idf --> phi["QueuePhiNode (:1208)<br/>insert an empty phi in each IDF block"]
    phi --> ren["RenamePass (:1242)<br/>walk the CFG, track the current value,<br/>loads become that value, stores update it,<br/>fill in phi operands"]
    ren --> clean["Delete the loads, stores and alloca"]
```

The **dominance frontier** of a block B is where B's dominance ends: the first blocks that
can be reached from B *and* from somewhere else. A store in B creates a new version of the
variable, and that version meets other versions at the frontier, so a phi goes there.
`ComputeLiveInBlocks` adds a pruning step: no phi is placed where the variable is dead.

`isAllocaPromotable` (`:66`) is strict. If the address of the variable escapes
(`if (SI->getValueOperand() == AI) return false; // Don't allow a store OF the AI, only INTO the AI.`),
or a load is volatile, it gives up. Structs and arrays are SROA's job (section 5).

### Experiment: opt -passes=mem2reg

`clang -O0` marks every function `optnone`, and passes skip `optnone` functions. My first run
of `opt -passes=mem2reg` on plain `-O0` output changed nothing: 29, 6 and 17 instructions
before and after. You need `clang -O0 -Xclang -disable-O0-optnone`. After that:

| Function | `-O0` IR | after `mem2reg` | `alloca`s | `phi`s added |
|---|---|---|---|---|
| `sum_squares` | 29 | 14 | 4 → 0 | 2 (`s` and `i`) |
| `square` | 6 | 2 | 1 → 0 | 0 |
| `max` | 17 | 6 | 3 → 0 | 1 (`r`) |

`square` became just `%2 = mul nsw i32 %0, %0` and `ret`. `max` has a phi at the join (section 2).
mem2reg only promotes. It did not clean up the two empty blocks in `max` (`br label %6` twice).
SimplifyCFG and InstCombine do that later, and at `-O2` the whole function becomes
`select i1 %3, i32 %0, i32 %1`.

## 4. The pass pipeline: O0 vs O2

The optimizer is a sequence of **passes**, each a small transformation. In `main`, the pass
manager can register 379 pass names (`llvm/lib/Passes/PassRegistry.def`: 119 module passes,
169 function passes, 24 loop passes and others, plus 55 that take parameters; this includes
printers and verifiers). `-O1/-O2/-O3` are only preset lists of passes.

`PassBuilder::buildPerModuleDefaultPipeline` (`PassBuilderPipelines.cpp:1654`) starts with:

```cpp
  if (Level == OptimizationLevel::O0)
    return buildO0DefaultPipeline(Level, Phase);
```

Otherwise it adds `buildModuleSimplificationPipeline` (simplify, inline, clean up) and then
`buildModuleOptimizationPipeline` (vectorize, unroll, final cleanup). `-O1` uses its own smaller
function pipeline (`:514`, `buildO1FunctionSimplificationPipeline`).

### Experiment: printing the pipelines

`opt -passes='default<O0>' -print-pipeline-passes` (LLVM 14) printed the whole O0 pipeline:

```
verify,always-inline,function(coro-early),cgscc(coro-split),function(coro-cleanup),
function(annotation-remarks),verify
```

Only correctness passes: `always_inline` functions must be inlined and coroutines must be
lowered. Nothing else. At O2 the printed pipeline is 2,734 characters long. Counting
comma-separated entries (a rough count; adaptors like `loop-mssa(` count as one): O0 **7**,
O1 **87**, O2 **99**, O3 **102**. Key passes in each level:

| Pass | O1 | O2 |
|---|---|---|
| `sroa` | yes | yes |
| `inline` | yes | yes |
| `licm` | yes | yes |
| `gvn` | **no** | yes |
| `loop-vectorize` | `vectorize-forced-only` | yes |
| `slp-vectorizer` | **no** | yes |

The `vectorize-forced-only` at O1 comes from `PassBuilder.cpp:2064`:
`PTO.LoopVectorization = L >= OptimizationLevel::O2;`. At O1 the vectorizer only acts on loops
marked with `#pragma clang loop vectorize(enable)`.

```mermaid
flowchart TD
    lvl{"buildPerModuleDefaultPipeline<br/>Level == O0?"}
    lvl -- "yes: 7 entries" --> z1["verify, always-inline,<br/>coroutine lowering, verify<br/>(nothing that optimizes)"]
    lvl -- "no: about 99 entries at O2" --> s1["Early cleanup per function:<br/>simplifycfg, sroa, early-cse"]
    s1 --> s2["Module: ipsccp, globalopt,<br/>mem2reg, instcombine"]
    s2 --> s3["CGSCC inliner loop, bottom-up over the call graph:<br/>inline, then on each function: sroa, early-cse,<br/>jump-threading, instcombine, licm, loop-rotate,<br/>indvars, gvn, sccp, dse ..."]
    s3 --> s4["Optimization: loop-rotate, loop-vectorize,<br/>slp-vectorizer, loop-unroll, licm"]
    s4 --> s5["Final: instcombine, simplifycfg,<br/>globaldce, constmerge"]
```

The inliner sits **inside** a CGSCC (call graph strongly connected component) pass manager.
Functions are visited bottom-up (callees before callers), and after inlining into a function
the whole function simplification pipeline runs on it again. Each caller is therefore already
simplified when the inliner looks at it, and its inline cost estimate is more accurate.

### Experiment: -print-after-all

`clang -O2 -mllvm -print-after-all` on the 3-function file printed **435 dumps**. 215 were
middle-end passes (66 distinct) and 220 were codegen passes (104 distinct). The most frequent
were SimplifyCFG (22 runs) and InstCombine (21). These cleanup passes run after nearly every
other transformation. At `-O0` there were 140 dumps, almost all codegen.

I filtered the dumps to `sum_squares` (`-filter-print-funcs=sum_squares`) and counted its
instructions after each pass that changed the count:

```mermaid
xychart-beta
    title "sum_squares: IR instruction count through the -O2 pipeline (clang 14)"
    x-axis ["start", "SROA", "inline", "LCSSA", "GVN", "vector", "cleanup", "unroll", "end"]
    y-axis "instructions" 0 --> 100
    bar [38, 13, 13, 17, 16, 48, 38, 91, 81]
```

The bars are the count after: the frontend (start), the first SROA, the inliner, the first
LCSSA, GVN, LoopVectorize, InstCombine + SimplifyCFG after it, LoopUnroll, and the last
middle-end pass. What happens at each step:

- **SROA** (the first one, dump 6): 38 → 13 instructions, 4 allocas → 0, 2 phis. At `-O2`
  clang does not set `optnone`, and SROA does mem2reg's job here.
- **Inliner**: the count stays 13, but `call fastcc i32 @square(i32 %11)` becomes
  `mul nsw i32 %11, %11`.
- **LCSSA / LoopSimplify**: they add a preheader and exit phis (13 → 17). Loop passes need
  that canonical shape, and cleanups shrink it again.
- **LoopVectorize**: 17 → 48 instructions, 12 of them on `<4 x i32>` vectors.
- **LoopUnroll**: 38 → 91. `-Rpass=loop-unroll` says `unrolled loop by a factor of 2 with
  run-time trip count`; the extra copy needs a remainder check too.
- The last middle-end pass leaves 81. Codegen preparation passes then change a few more
  (`expand-reductions` turns `llvm.vector.reduce.add` into shuffles: 95 by `codegenprepare`).

### Experiment: instruction counts per level

| | `-O0` | `-O0` + `mem2reg` | `-O1` | `-O2` | `-O3` |
|---|---|---|---|---|---|
| `sum_squares` IR | 29 (+6 in `square`) | 14 (+2) | 15 | 81 | 81 |
| `max` IR | 17 | 6 | 3 | 3 | 3 |
| `sum_squares` x86 asm | 24 (+7 in `square`) | | | 97 | |
| `max` x86 asm | 15 | | | 4 | |

```mermaid
xychart-beta
    title "sum_squares IR instructions by optimization level"
    x-axis ["O0", "O0 + mem2reg", "O1", "O2", "O3"]
    y-axis "instructions" 0 --> 90
    bar [35, 16, 15, 81, 81]
```

(The O0 and mem2reg bars include `square`, which is still a separate function there.)
"More optimized" does not mean "fewer instructions". The O2 code is 5× larger than O1 but
processes 16 elements per loop iteration (two 4-wide vectors × unroll 2) instead of 1. The O1
loop is 8 tight scalar instructions:

```llvm
  %12 = load i32, i32* %11, align 4
  %13 = mul nsw i32 %12, %12
  %14 = add nuw nsw i32 %13, %10
  %15 = add nuw nsw i64 %9, 1
  %16 = icmp eq i64 %15, %5
  br i1 %16, label %6, label %8
```

## 5. Key passes

### Inlining

Inlining replaces a call with a copy of the callee's body. It matters mostly because it
*enables* other passes: after inlining, `square`'s multiply sits inside the loop, where the
vectorizer can see it. The decision is a cost model: the inliner estimates how much code the
inlined body adds, subtracts what it expects to simplify, and compares with a threshold.

Remark from `clang -O2 -Rpass=inline`:

```
sum.c:6:14: remark: 'square' inlined into 'sum_squares' with (cost=-15030, threshold=337)
```

The cost is negative because `square` is `static` and this is its only call. In
`llvm/lib/Analysis/InlineCost.cpp`, `isSoleCallToLocalFunction` (`:1165`) triggers
`addCost(-LastCallToStaticBonus)` (`:2119`). After inlining, the original function can be
deleted, so the code gets *smaller*. The bonus comes from `TTI.getInliningLastCallToStaticBonus()`
(`:2024`). I did not read its default value. That it is 15,000 is an inference from the
remark (-15030 = -15000 - 30). The default threshold is `inlinedefault-threshold`, `cl::init(225)`
(`:60`). The 337 in the remark is 1.5 × 225 rounded down. I did not trace which bonus adds the 50%.

A gotcha: with `-Rpass=inline -Rpass=loop-vectorize` I only got the vectorizer remark. The
last `-Rpass` wins. Use one regex: `-Rpass='inline|loop-vectorize'`.

### SROA: Scalar Replacement Of Aggregates

`SROA.cpp` (6,697 lines) splits structs and arrays on the stack into separate scalar
variables, then promotes them like mem2reg. From its header: *"Because this also performs
alloca promotion, it can be thought of as also serving the purpose of SSA formation."* That is
why SROA, not mem2reg, is the first thing in the `-O2` pipeline (`PassBuilderPipelines.cpp:383`,
`:524`, `:1062`). mem2reg (`PromotePass`) still runs once, at `:1124`.

```c
struct pt { int x, y; };
int sroa_demo(int a, int b) {
    struct pt p = { a, b };
    struct pt q = p;          // a memcpy at -O0
    return q.x + q.y;
}
```

`-O0` IR: 21 instructions, including a `call void @llvm.memcpy`. After `opt -passes=sroa`:

```llvm
define dso_local i32 @sroa_demo(i32 noundef %0, i32 noundef %1) #0 {
  %3 = add nsw i32 %0, %1
  ret i32 %3
}
```

### GVN: Global Value Numbering

GVN (`GVN.cpp`, 4,445 lines; `processLoad` `:3093`, `performPRE` `:4146`) gives each
computed value a number so that two expressions that must compute the same value get the
same number. The second one is then deleted. Its header: *"eliminate fully redundant
instructions. It also performs simple dead load elimination."* Unlike EarlyCSE, it works
across blocks and uses alias analysis to reason about loads.

```c
int gvn_demo(int *p, int c) {
    int a = *p;
    if (c) a += 1;
    return a + *p;          /* second load of *p */
}
```

After mem2reg there are two `load i32, i32* %0`. After `opt -passes=gvn` the second is gone:
`%8 = add nsw i32 %.0, %3`, reusing `%3`, the first load. Nothing writes memory between the two
loads, so they must return the same value.

### LICM: Loop Invariant Code Motion

LICM (`LICM.cpp`; `hoistRegion` `:613`, `sinkRegion` `:530`, `promoteLoopAccessesToScalars`
`:1655`) moves computations that give the same result on every iteration out of the loop. Its
header also describes *scalar promotion*: if a loop keeps loading and storing the same
address, LICM keeps the value in a register and stores it once after the loop.

```c
void licm_demo(int *a, int n, int x, int y) {
    for (int i = 0; i < n; i++)
        a[i] = x * y + i;
}
```

After `opt -passes='loop-mssa(licm)'`, `%5 = mul nsw i32 %2, %3` moved from the loop body
to the function entry (the preheader), so the multiply runs once instead of `n` times. LICM
appears 5 times in the O2 dumps above.

### Loop vectorization

The loop vectorizer (in `llvm/lib/Transforms/Vectorize/`, not in my checkout) rewrites a
scalar loop to process several iterations at once with SIMD instructions. It is added in
`addVectorPasses` (`PassBuilderPipelines.cpp:1249`) and needs a vector loop, a scalar
remainder loop, and run-time checks (here: `n < 8` skips straight to the scalar loop).

| Compile | Remark |
|---|---|
| `clang -O2` (baseline x86-64, SSE2) | `vectorized loop (vectorization width: 4, interleaved count: 2)` |
| `clang -O2 -march=x86-64-v3` (AVX2) | `vectorized loop (vectorization width: 8, interleaved count: 4)` |
| `float` sum, `-O2` | `loop not vectorized: cannot prove it is safe to reorder floating-point operations; ... '-ffast-math'` |
| same with `-ffast-math` | `vectorized loop (vectorization width: 4, interleaved count: 2)` |
| `a[i] = a[i-1] + a[i]` | `loop not vectorized: value that could not be identified as reduction is used outside the loop` |

The float case shows a correctness rule: float addition is not associative, and
vectorizing a sum changes the order of the additions. LLVM refuses unless you allow it. The
prefix-sum loop depends on the previous iteration, so it cannot run 4 iterations at once.

Also visible in the asm: baseline x86-64 has no 32-bit vector multiply (`pmulld` is SSE4.1),
so the SSE2 loop uses `pmuludq` + `pshufd` + `punpckldq` to emulate it. With
`-march=x86-64-v3` it is one `vpmulld %ymm4, %ymm4, %ymm4` on 8 lanes. This is a back end
choice: the same IR maps to different instructions on each target.

## 6. The back end: instruction selection and register allocation

`llc -debug-pass=Structure` lists the codegen pipeline. The main steps for x86:

```mermaid
flowchart TD
    ir["LLVM IR, after the optimizer<br/>+ codegen prep passes"] --> isel["Instruction selection, per block:<br/>build a SelectionDAG, legalize types,<br/>pattern-match to x86 opcodes"]
    isel --> mir["Machine IR in SSA form<br/>unlimited virtual registers %0, %1 ..."]
    mir --> mopt["Machine passes<br/>machine LICM and CSE, peephole,<br/>phi elimination, two-address,<br/>coalescing, scheduling"]
    mopt --> ra{"Register allocation"}
    ra -- "-O0" --> fast["Fast Register Allocator<br/>quick, simple"]
    ra -- "-O2" --> greedy["Greedy Register Allocator<br/>splits live ranges,<br/>picks spills by cost"]
    fast --> post["Prologue and epilogue,<br/>branch folding, block placement"]
    greedy --> rw["Virtual Register Rewriter"] --> post
    post --> asm["Assembly / object file"]
```

**Instruction selection** works on one basic block at a time. LLVM builds a DAG (directed
acyclic graph) of the operations, "legalizes" types the CPU does not have, and matches
patterns from the target's TableGen description to real opcodes. The output is **Machine IR**
in SSA form with **virtual registers**. Here is `max` right after isel
(`llc -O2 -print-after=finalize-isel`):

```
  %1:gr32 = COPY $esi
  %0:gr32 = COPY $edi
  %2:gr32 = SUB32rr %0:gr32(tied-def 0), %1:gr32, implicit-def $eflags
  %3:gr32 = CMOV32rr %1:gr32(tied-def 0), %0:gr32, 15, implicit $eflags
  $eax = COPY %3:gr32
  RET 0, $eax
```

The IR `select` became `CMOV32rr` (a conditional move). `gr32` is the register class
"any 32-bit general purpose register". `tied-def 0` marks the x86 rule that the destination
must equal the first source (x86 is a two-address machine).

**Register allocation** maps the unlimited virtual registers onto x86-64's 16 general purpose
registers. A value that does not fit is **spilled** to the stack. After the greedy allocator
and the `virtregrewriter`:

```
16B	  renamable $eax = COPY $esi
48B	  CMP32rr renamable $edi, renamable $eax, implicit-def $eflags
80B	  renamable $eax = CMOV32rr killed renamable $eax(tied-def 0), killed renamable $edi, 15, ...
112B	  RET 0, $eax
```

The allocator put `%3` straight into `$eax`, the return register. That saves a copy, and the
`SUB` became a `CMP` because its result was unused. Final `-O2` asm, 4 instructions:

```asm
max:
	movl	%esi, %eax
	cmpl	%esi, %edi
	cmovgl	%edi, %eax
	retq
```

At `-O0` (fast register allocator, `optnone` IR with all those allocas) `max` is 15
instructions. 9 of them read or write `-N(%rbp)` stack slots, because every C variable lives
in memory.

## 7. Rust: HIR → MIR → borrow checking

rustc runs several IRs before LLVM. Only `rustc_middle/src/mir` and `rustc_borrowck` are
in my checkout. The earlier stages below come from the rustc dev guide, not from code I read.

```mermaid
flowchart TD
    src["Rust source"] --> ast["AST<br/>parse, expand macros, resolve names"]
    ast --> hir["HIR: desugared AST, then type check<br/>for, if let, ? become loop and match"]
    hir --> thir["THIR: fully typed,<br/>method calls and auto-refs explicit"]
    thir --> built["MIR: phase Built, then Analysis<br/>a CFG of basic blocks"]
    built --> bck["Borrow checker (rustc_borrowck)<br/>type check MIR with region variables,<br/>liveness, region inference, borrow dataflow"]
    bck --> rt["MIR, phase Runtime<br/>drop elaboration, MIR optimizations"]
    rt --> llvm["LLVM IR via rustc_codegen_llvm<br/>then the LLVM pipeline above"]
```

**MIR** (`rustc_middle/src/mir/syntax.rs`) is a CFG like LLVM IR, but it still knows Rust:
borrows (`&`, `&mut`), moves vs copies, drops, and `StorageLive`/`StorageDead` markers for
variable scopes. It is *not* SSA: locals `_1`, `_2` can be assigned more than once. `MirPhase`
(`syntax.rs:44`) names three dialects: `Built`, `Analysis` (*"used for borrowck and friends"*)
and `Runtime` (*"used for CTFE, optimizations, and codegen"*).

### Experiment: MIR for a function

`rustc --emit=mir` on a debug build of:

```rust
pub fn sum_squares(a: &[i32]) -> i32 {
    let mut s = 0;
    for x in a { s += x * x; }
    s
}
```

gives (trimmed):

```
    bb2: {
        _6 = &mut _4;
        _5 = <std::slice::Iter<'_, i32> as Iterator>::next(copy _6) -> [return: bb3, unwind continue];
    }
    bb3: {
        _7 = discriminant(_5);
        switchInt(move _7) -> [0: bb6, 1: bb5, otherwise: bb4];
    }
    bb5: {
        _8 = copy ((_5 as Some).0: &i32);
        _9 = <&i32 as Mul>::mul(copy _8, copy _8) -> [return: bb7, unwind continue];
    }
    bb7: {
        _10 = AddWithOverflow(copy _2, copy _9);
        assert(!move (_10.1: bool), "attempt to compute `{} + {}`, which would overflow", ...
```

The `for` loop was desugared into `IntoIterator::into_iter` plus `loop { match iter.next() }`.
`s += ...` became `AddWithOverflow` plus an `assert` (debug builds check overflow). Calls are
block terminators with explicit `unwind` edges. `-Zdump-mir=sum_squares` wrote 99 files:
the MIR before and after each MIR pass (53 distinct pass and phase names). The function went from 20 basic blocks / 71
statements (`built`) to 12 / 62 (`analysis`, what borrowck sees) to 9 / 19 (`runtime-optimized`).

### Regions and NLL

A **region** (lifetime) is a set of points in the MIR CFG where a reference must stay
valid. The borrow checker works in three steps:

1. **Renumber**: replace every lifetime in the MIR with a fresh inference variable
   `'?0, '?1, ...` (`nll.rs:56`, `replace_regions_in_mir`).
2. **Collect constraints** (`lib.rs:318`, `borrowck_collect_region_constraints`): type checking
   the MIR produces *outlives* constraints (`'?a: '?b` means `'?a` must contain `'?b`) from
   assignments and calls. **Liveness** adds the rest: from `type_check/liveness/trace.rs:29`,
   *"For each variable X ... it walks over all the uses of X and does a reverse depth-first
   search ("trace") through the MIR. This search stops when we find a definition of that
   variable."* Every point where a reference variable is live is added to its region.
3. **Solve** (`region_infer/region_context.rs:105`, `solve`): regions grow to the smallest sets
   that satisfy all constraints. A dataflow pass (`dataflow.rs`, `Borrows`) then knows which
   loans are in scope at each point. `kill_loans_out_of_scope_at_location` (`:416`) ends a loan
   at the first point outside its region. `lib.rs:1268`, `check_access_for_conflict`, reports an
   error when a write or a `&mut` touches a place with a conflicting loan in scope.

This is **NLL (non-lexical lifetimes)**: a region ends at the reference's last use, not at
the end of its `{ }` block. Before NLL (the "AST borrowck", replaced in 2019 according to the Rust
blog), a borrow lasted until the end of its lexical scope.

```mermaid
flowchart TD
    subgraph R["region '?3 = bb0[3..=4], bb1[0..=4]"]
        direction TB
        b0["bb0[3]: _4 = &(*_1)<br/>loan bw0 (shared) issued"] --> b1["bb0[4]: _3 = Index::index(move _4, 0)"]
        b1 --> b2["bb1[1]: _2 = &(*_3), the variable first"]
        b2 --> b3["bb1[4]: _5 = copy (*_2)<br/>LAST USE of first"]
    end
    b3 --> b4["bb1[8]: _7 = &mut (*_1)<br/>loan bw1 (mutable) issued"]
    b4 --> b5["bb1[11]: Vec::push(move _7, move _8)"]
    b4 --> chk{"Is bw0 in scope<br/>at bb1[8]?"}
    chk -- "first_or_push: no" --> ok["Compiles"]
    chk -- "bad.rs, first used<br/>after push: yes" --> err["E0502"]
```

### Experiment: NLL accepts, a real conflict is rejected

```rust
pub fn first_or_push(v: &mut Vec<i32>) -> i32 {
    let first = &v[0];      // shared borrow of *v
    let f = *first;         // last use of `first`
    v.push(f);              // OK under NLL: `first` is dead here
    f
}
```

This compiles. `-Zdump-mir=first_or_push` writes the region inference result (`*.nll.0.mir`):

```
| '?3 | U0 | {bb0[3..=4], bb1[0..=4]}
...
| Borrows
| bw0: issued at bb0[3] in '?3
| bw1: issued at bb1[8] in '?5
```

The shared loan `bw0` lives in `'?3`, which ends at `bb1[4]` (`_5 = copy (*_2)`, the last use).
The `&mut` for `push` is created at `bb1[8]`, outside `'?3`, so there is no conflict. This is the
same diagram as above, but read from the compiler's output.

Use `first` after the push and it fails:

```
error[E0502]: cannot borrow `*v` as mutable because it is also borrowed as immutable
 --> bad.rs:3:5
  |
2 |     let first = &v[0];
  |                  - immutable borrow occurs here
3 |     v.push(1);
  |     ^^^^^^^^^ mutable borrow occurs here
4 |     *first           // `first` is still live here
  |     ------ immutable borrow later used here
```

Now `first` is live at the `push`, so `'?3` contains it, and the loan conflicts. This is a real bug
the checker prevents: `push` may reallocate the vector and leave `first` dangling.

### Polonius

NLL has a known false positive, "problem case #3": a borrow that is *returned on one path*
must last for the caller's whole lifetime `'1`, and NLL then applies that to *every* path.

```rust
pub fn get_or_insert(map: &mut HashMap<u32, String>) -> &String {
    if let Some(v) = map.get(&22) {
        return v;
    }
    map.insert(22, String::from("hi"));   // NLL: "immutable borrow occurs here ... returning this value requires..."
    map.get(&22).unwrap()
}
```

**Polonius** fixes this by making the check *flow-sensitive*: it asks whether a loan can
actually reach a point along the CFG. `polonius/mod.rs` describes the current version: *"Loan
propagation is seen as a reachability problem ... between where the loan is introduced and a
given point."* The `Polonius` enum (`rustc_session/src/config.rs:3735`) has three values, `Off`,
`Legacy` (the old datalog engine) and `Next` (the in-tree version). The default is `Next` when
rustc is built with `CFG_DEFAULT_POLONIUS_NEXT` (`:3754`).

Results on this nightly:

| `rustc` flag | `get_or_insert` | `first_then_push` (real bug) |
|---|---|---|
| `-Zpolonius=off` (NLL, what stable uses) | **E0502** | E0502 |
| no flag (nightly default) | compiles | E0502 |
| `-Zpolonius=legacy` | compiles | |
| `-Zpolonius=next` | compiles | E0502 |

`rustc -Zhelp` prints `polonius=val -- enable polonius-based borrow-checker (default: next)`.
This nightly also wrote a `*.polonius.0.html` dump without being asked, and `polonius/dump.rs:56`
returns early unless `is_next_enabled()`. So this nightly is already borrow-checking with
Polonius. According to the Rust blog (2026-08-04, "Enabling the next iteration of the borrow
checker on nightly"), this "Polonius Alpha" has been the nightly default since nightly-2026-08-06
and is aimed at stabilization by the end of 2026. Stable still uses NLL. I did not install a stable
toolchain to confirm that.

## Things that make LLVM (and rustc) special

- **One IR for everything.** clang and rustc produce the same LLVM IR, and in my runs the
  same vectorizer produced the same `<4 x i32>` loop for C and for Rust. A new language gets
  ~100 optimization passes and a dozen back ends for free.
- **SSA plus a lazy front end.** Front ends emit naive `alloca`/`load`/`store` code, and
  SROA/mem2reg build SSA with phi nodes for them. The `sum_squares` IR went from 29 to 14
  instructions with mem2reg alone.
- **Optimization levels are just pass lists.** O0 is 7 pipeline entries and O2 is about 99.
  `opt -print-pipeline-passes` prints them, and you can run any single pass
  (`opt -passes=gvn`) to see what it does.
- **Small passes, repeated cleanups.** 215 middle-end pass runs for 3 tiny functions.
  SimplifyCFG ran 22 times and InstCombine 21. Big passes (inline, vectorize, unroll) leave
  messy code and rely on the cleanup passes after them.
- **The compiler explains itself.** `-Rpass` remarks give the inliner's cost and threshold
  and the vectorizer's width, or why it gave up (floating-point reordering, loop-carried
  dependencies).
- **Rust's safety check is a compiler pass on a CFG.** Borrow checking is region inference on
  MIR: liveness plus outlives constraints, then a dataflow of loans. Polonius turns it into
  reachability over a CFG-plus-constraints graph, and it is already the nightly default.

## Where to start reading

1. `llvm/include/llvm/IR/Instruction.def` (every opcode) and `Instructions.h` (`PHINode` at
   `:2725`). Then the LLVM Language Reference (`llvm/docs/LangRef.rst`) for the semantics.
2. `llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp`: `PromoteMem2Reg::run` (`:892`),
   then `RenamePass` (`:1242`). This is SSA construction in about 1,400 lines.
3. `llvm/lib/Passes/PassBuilderPipelines.cpp`: `buildPerModuleDefaultPipeline` (`:1654`),
   `buildFunctionSimplificationPipeline` (`:508`), `addVectorPasses` (`:1249`),
   `buildO0DefaultPipeline` (`:2309`).
4. One pass end to end: `llvm/lib/Transforms/Scalar/LICM.cpp` (`hoistRegion`, `:613`). Then
   `GVN.cpp` and `SROA.cpp`.
5. `compiler/rustc_middle/src/mir/syntax.rs` (`MirPhase`, `StatementKind` `:307`,
   `TerminatorKind` `:685`), then `compiler/rustc_borrowck/src/lib.rs` (`mir_borrowck`, `:115`),
   `nll.rs` (`compute_regions`, `:114`), `type_check/liveness/trace.rs`, `dataflow.rs`.
6. Try it:
   - `clang -O0 -Xclang -disable-O0-optnone -S -emit-llvm f.c -o f.ll && opt -S -passes=mem2reg f.ll`
   - `opt -passes='default<O2>' -print-pipeline-passes -disable-output f.ll`
   - `clang -O2 -c f.c -Rpass='inline|loop-vectorize' -Rpass-missed=loop-vectorize -Rpass-analysis=loop-vectorize`
   - `clang -O2 -mllvm -print-after-all -mllvm -filter-print-funcs=<fn> -c f.c -o /dev/null`
   - `llc -O2 f.ll -print-after=finalize-isel` and `-print-after=virtregrewriter`
   - `rustc --crate-type=lib --emit=mir f.rs`
   - `rustc +nightly --crate-type=lib -Zdump-mir=<fn> -Zdump-mir-dir=dump f.rs` (read
     `*.nll.0.mir` for regions and loans)
   - `rustc +nightly -Zpolonius=off ...` to compare NLL with Polonius

---

[← 12. OpenTelemetry Collector](12-otel-collector.md) · [Index](README.md) · [14. Linux kernel →](14-linux-kernel.md)

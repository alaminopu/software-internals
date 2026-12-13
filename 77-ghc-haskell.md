# GHC: how a lazy language runs on a normal CPU

Source read: `ghc/ghc` (GitHub mirror of gitlab.haskell.org/ghc/ghc), blobless sparse clone at
`37ad471` (2026-11-03, "EPA: Use AnnList for GADT declarations"). Files read:
`compiler/GHC/Core/Opt/{Pipeline.hs, DmdAnal.hs, WorkWrap.hs, Simplify/Iteration.hs}`,
`compiler/GHC/Stg/Pipeline.hs`, `compiler/GHC/StgToCmm/{Bind.hs, Closure.hs, Layout.hs}`,
`rts/{Schedule.c, Capability.h, Threads.c, ThreadPaused.c, STM.c, PrimOps.cmm, Updates.cmm,
Updates.h, RtsFlags.c, Timer.c}`, `rts/sm/{GC.c, Evac.c, NonMoving.c}`,
`rts/include/rts/storage/{Closures.h, InfoTables.h}`, and
`libraries/ghc-internal/src/GHC/Internal/{Base.hs, List.hs, Enum.hs}` (the fusion rules).
Papers cited (from memory, not re-read for this note): Peyton Jones, *Implementing lazy
functional languages on stock hardware: the Spineless Tagless G-machine* (JFP, 1992); Gill,
Launchbury and Peyton Jones, *A short cut to deforestation* (FPCA 1993, foldr/build); Marlow and
Peyton Jones, *Making a fast curry: push/enter vs. eval/apply* (ICFP 2004); Harris, Marlow,
Peyton Jones and Herlihy, *Composable memory transactions* (PPoPP 2005); Coutts, Leshchinskiy and
Stewart, *Stream fusion* (ICFP 2007); Gamari and Dietz, *Alligator collector* (ISMM 2020, the
non-moving GC).
Experiments: Debian's **GHC 9.0.2** (`apt install ghc`, base-4.15, 776 MB installed), plus the
Debian packages `libghc-vector-dev` 0.12.3.1 and `libghc-ghc-events-dev` 0.17.0.3. **The binary is
about five years older than the source I read**, and I say so where it matters (default nursery
size, the strictness of `sum`, the strictness-signature syntax). All programs were built with
`ghc -O0` or `-O2` and run on this VM: 1 vCPU shared with other workloads (load average 6–7 during
the GC runs), so I report CPU time from `+RTS -s` where I can. Elapsed times are 2–8× higher than
CPU time and should be read as noise.

## What it is

GHC is the main compiler for **Haskell**, a pure, lazy, statically typed functional language.
*Pure* means a function cannot have side effects unless its type says so (`IO`). *Lazy* means an
expression is not computed when it is bound to a name. It is computed the first time something
needs its value, and then the result is kept. Analogy: a lazy value is an IOU note. Whoever first
needs the money cashes the note and staples the cash to it, so later readers get the cash.

GHC has two halves:

- **The compiler** (`compiler/`, written in Haskell) translates a program through four
  intermediate languages. **Core** is a tiny typed lambda calculus where nearly all optimisation
  happens. **STG** (Spineless Tagless G-machine) is Core with every allocation and every
  evaluation made explicit. **Cmm** is a portable, C-like assembly. From Cmm, GHC emits x86/ARM
  machine code itself (the NCG, native code generator) or hands LLVM IR to LLVM (`-fllvm`, see
  [13-compilers-llvm-rust.md](13-compilers-llvm-rust.md)).
- **The runtime system** (`rts/`, about 80k lines of C and Cmm) is linked into every program. It
  holds the scheduler for **green threads** (threads the runtime switches itself, not the OS),
  MVars, STM, the FFI glue, and the garbage collectors.

```mermaid
flowchart TD
    src["Haskell source"] --> rn["parse, rename, typecheck"]
    rn --> ds["desugar to Core"]
    ds --> simp["Core-to-Core passes<br/>simplifier + rules, demand analysis,<br/>worker/wrapper, SpecConstr, CSE<br/>GHC/Core/Opt/Pipeline.hs"]
    simp --> prep["CorePrep: name every argument<br/>(A-normal form)"]
    prep --> stg["STG: let = allocate a closure<br/>case = evaluate<br/>GHC/Stg/Pipeline.hs"]
    stg --> cmm["StgToCmm: info tables, heap and stack checks,<br/>update frames, calls<br/>GHC/StgToCmm/"]
    cmm --> ncg["native code generator"]
    cmm --> llvm["LLVM backend (-fllvm)"]
    ncg --> obj["object file"]
    llvm --> obj
    obj --> link["link with the RTS (rts/)<br/>scheduler, GC, STM, FFI"]
```

The rest of the note follows a value through this pipeline: how laziness becomes heap objects
(section 1), how calls work (2), how the optimiser removes most of the laziness (3), what a
space leak looks like (4), how intermediate lists disappear (5), and then the runtime: threads
and the FFI (6), MVars and STM (7), and the two garbage collectors (8).

## 1. Laziness as thunks: closures, info tables and update frames

**The idea.** Every heap object in a GHC program is a **closure**: one header word that points to
an **info table**, followed by a payload. The info table is read-only data made by the compiler.
It says what kind of object this is (constructor, function, thunk, ...), where its pointers are
(for the GC), and, right after it in memory, the **entry code**. A **thunk** is a closure for a
suspended computation. Its payload holds the free variables of the expression.

The structs are in `rts/include/rts/storage/Closures.h:77-109`: `StgThunkHeader` is the info
pointer plus one extra word, `StgSMPThunkHeader pad`. The comment explains that the extra word "is
to take the updated value. This is so that the update doesn't overwrite the payload, so we can
avoid needing to lock the thunk during entry and update." The info table (`InfoTables.h:189`) is a
layout word, a 32-bit closure type and an SRT field (static reference table: which top-level
closures the code refers to, for the GC). With `TABLES_NEXT_TO_CODE`, the info pointer points at
the *end* of the table, where the code begins. One pointer therefore gives both the metadata (at
negative offsets) and the code to jump to. This is the "tagless" part of STG: the code does not
test a tag in the object to learn what it is. It jumps to the object's code.

**Evaluating a thunk** (`rts/Updates.h:30-60` has a long Note with ASCII pictures):

1. The caller *enters* the thunk: it jumps to the entry code with the closure in register R1.
2. The entry code pushes an **update frame** on the stack: a 2-word stack frame
   (`stg_upd_frame_info`, pointer to the thunk). Then it computes the expression.
3. When the value is returned, the return goes to the update frame's code (`Updates.cmm:35`). This
   code runs `updateWithIndirection` (`Updates.h:455`): it writes the value into the
   `indirectee` word and changes the thunk's info pointer to `stg_BLACKHOLE_info`. From now on,
   entering it just returns the value. If the thunk lives in an old generation, the update also
   records it on the mutable list (`recordMutableCap`), because an old object now points to a
   young one (section 8).
4. A thunk under evaluation can be turned into a **BLACKHOLE** early. GHC does this lazily: when
   a thread stops (`threadPaused`, `ThreadPaused.c:218`), the RTS walks its update frames and
   blackholes their thunks. Another thread that enters a blackhole blocks until it is updated.
   A thread that enters its own blackhole has found an infinite loop (`<<loop>>`).

```mermaid
stateDiagram-v2
    [*] --> THUNK: let x = e allocates info + pad + free vars
    THUNK --> UnderEvaluation: entered, push stg_upd_frame
    UnderEvaluation --> BLACKHOLE: threadPaused or eager blackholing
    UnderEvaluation --> Updated: value returned to update frame
    BLACKHOLE --> Updated: value returned to update frame
    Updated --> Value: GC removes the indirection
    Value --> [*]
    note right of Updated
      info = stg_BLACKHOLE_info
      indirectee = the value
    end note
```

At the next GC the collector short-cuts the indirection: it copies the value and not the old
thunk (`evacuate` in `sm/Evac.c:697` follows `IND` and updated `BLACKHOLE`s).

### Experiment: a thunk in STG and in Cmm

`mySum (x:xs) = x + mySum xs`, compiled with `ghc -O0 -ddump-stg-final -ddump-cmm -dsuppress-all`:

```
mySum = \r [ds]                                  -- \r: re-entrant function
    case ds of {                                 -- case = force evaluation
      [] -> I# [0#];
      : x xs -> let { sat = \u [] mySum xs; }    -- \u: UPDATABLE thunk, 0 args
                in  + $fNumInt x sat; };         -- call (+) from the Num Int dictionary
```

The Cmm for the thunk's entry code (excerpt, my comments):

```
sat_szV_entry:                       -- info: HeapRep 1 ptrs { Thunk }
    if ((Sp + 8) - 24 < SpLim) goto gc;      -- stack check
    I64[Sp - 16] = stg_upd_frame_info;       -- push update frame: return address...
    P64[Sp - 8]  = _szV::P64;                -- ...and the thunk to update
    _szU::P64    = P64[_szV::P64 + 16];      -- free variable xs, at offset 16 (after info + pad)
    R2 = _szU; Sp = Sp - 16;
    call mySum_info(R2)                      -- tail call; the result returns to the frame
```

And in `mySum` itself, the allocation of that thunk:

```
    Hp = Hp + 24;  if (Hp > HpLim) goto gc;  -- bump-pointer allocation, 3 words
    I64[Hp - 16] = sat_szV_info;             -- word 0: info pointer
    P64[Hp]      = _szU::P64;                -- word 2: xs   (word 1 is the update pad)
    ...
    if (R1 & 7 != 0) goto evaluated;         -- pointer tagging: low bits say "already a value"
```

What the dump shows:

| Thing | Where in the dump | Size or cost |
|---|---|---|
| Thunk | `\u []` in STG, `HeapRep 1 ptrs { Thunk }` in Cmm | 3 words = 24 B: info, update pad, `xs` |
| Allocation | `Hp = Hp + 24; if (Hp > HpLim)` | one add and one compare |
| Update frame | `stg_upd_frame_info` + updatee | 2 stack words |
| Already-evaluated check | `R1 & 7 != 0` | **pointer tagging**: the low 3 bits of a pointer hold the constructor number if the object is evaluated, so most `case`s skip the jump |

Pointer tagging is a later addition to the 1992 design (Marlow, Yakushev and Peyton Jones, 2007,
cited from memory). It is why "tagless" is no longer quite true in practice.

### Experiment: an infinite list, `take`, and sharing

```haskell
nats = go 0 where go n = trace ("cons " ++ show n) (n : go (n+1))
main = do hSetBuffering stdout NoBuffering
          print (take 3 nats)
          let x = trace "evaluating x" (sum [1..100 :: Int])
          print (x + x)
          print (fst (1 :: Int, undefined :: Int))
          print (length (map (*2) [1..5 :: Int]))
```

Output at `-O0` (stderr and stdout interleaved):

```
cons 0
[0cons 1
,1cons 2
,2]
evaluating x
10100
1
5
```

- The infinite list is fine because `take 3` demands only three cells. `print` demands them one
  at a time, so each `cons n` trace appears just before the element is printed.
- `x` is used twice and evaluated **once**: the second use finds the updated thunk.
- `undefined` is never touched, because `fst` does not demand it.
- `length` walks the spine only. The five `(*2)` thunks are never run.

A function is not a thunk. With `let f () = trace ... (sum [1..100])` and `f () + f ()`, `-O0`
prints "evaluating f ()" **twice**. `-O2` prints it **once**, because the optimiser floated the
constant expression out of the function (full laziness) and shared it. This is an optimisation,
not a language guarantee. It is also a known cause of space leaks, when a big floated value stays
alive.

## 2. Calling functions: eval/apply and the STG machine

**The idea.** In a lazy higher-order language, the caller often does not know the arity of the
function it calls. `map f xs` calls `f` with one argument, but `f` might take one argument, or two
(then the result is a partial application), or it might be a thunk that has to be evaluated first
to produce a function. The 1992 STG machine used **push/enter**: push all the arguments on the
stack and jump to the function, and the function checks how many arguments it got. Marlow and
Peyton Jones (2004) measured both and switched GHC to **eval/apply**: the *caller* evaluates the
function to a value, looks at its arity in the info table, and then calls it with exactly the
right number of arguments. The paper reported that eval/apply was about as fast and much simpler,
especially for the code generator and for a register-based calling convention.

In the code generator, `getCallMethod` (`StgToCmm/Closure.hs:506`) picks one of these
(`data CallMethod`, line 473):

| Call method | When | Code |
|---|---|---|
| `EnterIt` | a thunk, no arguments | jump to its entry code |
| `ReturnIt` / `InferedReturnIt` | a known value (tag inference proves it is evaluated) | return it |
| `DirectEntry` | a known function with at least its arity of arguments | jump straight to its code, arguments in registers |
| `SlowCall` | unknown function, or too few arguments | `slowCall` (`StgToCmm/Layout.hs:198`): call an RTS helper `stg_ap_<pattern>_fast` |
| `JumpToIt` | a join point or a local loop | a plain jump |

The `stg_ap_*` helpers are generated per argument pattern (`p` = pointer, `n` = word, `v` = void,
`d` = double ...). `stg_ap_pp_fast` applies something to two pointers. The comment at
`Layout.hs:175-186` shows the shape: arguments that do not fit in the first call are pushed on the
stack under a `stg_ap_pp_info` return frame. In the `mySum` Cmm above, the call to `(+)` through
the `Num Int` dictionary is exactly this:

```
    R2 = $fNumInt_closure;
    I64[Sp - 16] = stg_ap_pp_info;      -- "when + returns a function, apply it to these 2"
    P64[Sp - 8]  = x;   P64[Sp] = sat;
    call +_info(R2)                     -- + is the class-method selector, arity 1
```

```mermaid
sequenceDiagram
    participant C as caller (mySum)
    participant S as stack
    participant P as + selector
    participant A as stg_ap_pp return code
    participant F as plusInt
    C->>S: push stg_ap_pp_info, x, sat
    C->>P: call + with the Num Int dictionary in R2
    P-->>A: return the plusInt function closure in R1
    A->>A: read arity from the info table = 2, args = 2
    A->>F: exact call plusInt(x, sat)
    F-->>C: return the boxed Int to the caller's frame
```

This is the slow path of an unoptimised, overloaded call. At `-O2` the dictionary disappears, `+`
becomes the primitive `+#` on unboxed integers, and none of this is left (section 3).

## 3. Strictness analysis and worker/wrapper

**The idea.** Thunks are expensive: 3+ words of allocation, an indirect jump, and an update. If
the compiler can prove that a function will **certainly** evaluate an argument, it can evaluate
the argument before the call. Nothing observable changes, because the argument would have been
evaluated anyway (or the program would have diverged anyway). This proof is **demand analysis**
(`GHC/Core/Opt/DmdAnal.hs`, `dmdAnalProgram` at line 93). It gives every function a *demand
signature*. In GHC 9.0 syntax, `<S,1*U(U)>` means "strict (S), used once (1*), and the
components of the box are used (U(U))". Newer GHCs write the same thing as `<1!P(L)>`.

Then **worker/wrapper** (`WorkWrap.hs`, `tryWW` at line 543, `splitFun` at 764) splits each such
function in two:

- a **worker** `$wf` that takes unboxed arguments (`Int#`, a raw machine integer) and, thanks to
  CPR analysis (constructed product result, `CprAnal.hs`), returns an unboxed result;
- a small **wrapper** `f` with the original type, which unboxes, calls the worker, and re-boxes.
  The wrapper is marked INLINE. Callers inline it, and the box/unbox pairs cancel out.

The pass order is set in `getCoreToDo` (`Core/Opt/Pipeline.hs:123`). Line 175 runs
`[CoreDoDemand True, CoreDoCpr, CoreDoWorkerWrapper]` together, after several simplifier rounds.

```mermaid
flowchart TD
    f["go :: Int -> [Int] -> Int<br/>acc is a boxed, maybe-thunk Int"] --> dmd["demand analysis<br/>go: Str = S,1*U(U) for acc"]
    dmd --> ww["worker/wrapper split"]
    ww --> w["worker $wgo takes Int# and a list,<br/>returns Int#: a loop on raw machine ints"]
    ww --> wr["wrapper go: unbox acc,<br/>call $wgo, box the result<br/>INLINE"]
    wr --> inl["callers inline the wrapper,<br/>box/unbox pairs cancel"]
```

### Experiment: a lazy and a strict accumulator

```haskell
sumLazy = go 0 where go acc []     = acc
                     go acc (x:xs) = go (acc + x) xs
sumStrict = go 0 where go !acc []     = acc          -- bang pattern: force acc
                       go !acc (x:xs) = go (acc + x) xs
```

At `-O0`, `-ddump-stg-final` shows both versions allocate a thunk for `acc + x` on every step
(`let { sat = \u [] + $fNumInt acc x; } in go1 sat xs`). The bang only adds a `case acc of` before
it. The bang forces the *old* accumulator, which is already a value, so it barely helps without
the optimiser. At `-O2`, `-ddump-simpl` gives:

```
$wgo = \ ww w -> case w of {                    -- Str=<L,U><S,1*U>
         [] -> ww;
         : x xs -> case x of { I# y -> $wgo (+# ww y) xs } }
sumLazy_go = \ w w1 -> case w of { I# ww1 ->    -- Str=<S,1*U(U)><S,1*U>
             case $wgo ww1 w1 of ww2 { __DEFAULT -> I# ww2 } }
sumStrict = \ w -> case $wgo 0# w of ww { __DEFAULT -> I# ww }
sumLazy = sumStrict
```

The analysis found that the "lazy" `go` is strict in `acc` (every path ends by returning `acc`,
so it will be demanded). After worker/wrapper, the two functions were **identical**, and CSE
merged them: `sumLazy = sumStrict`. The loop `$wgo` adds raw `Int#`s and allocates nothing. The
non-tail-recursive `mySum` got a worker too (`$wmySum` returns `Int#`), but it still uses one stack
frame per element.

## 4. Space leaks: `foldl` vs `foldl'`

**The idea.** A **space leak** is a program that holds far more memory than its result needs,
usually because of a long chain of unevaluated thunks. The classic case is
`foldl (+) 0 [1..n]`: `foldl` never looks at the accumulator, so it builds
`(((0+1)+2)+3)...` as `n` nested thunks, and only `print` forces the chain at the end. Forcing it
is itself deep recursion: each `+` must evaluate its left argument first, so it needs `n` stack
frames. `foldl'` (`Data.List`) uses `seq` to evaluate the accumulator at every step.

### Experiment: `foldl` vs `foldl'` with `+RTS -s`

`print (foldl (+) 0 [1..n])` vs `foldl'`, with `n` from the command line. Built with `-O0` (with
`-O2`, demand analysis makes `foldl` strict, as in section 3). CPU times from `+RTS -s`. Max RSS
from `/usr/bin/time`.

| Build | n | Allocated | Max residency | GC CPU | MUT CPU | Max RSS |
|---|---|---|---|---|---|---|
| `-O0` foldl | 10⁶ | 161 MB | **56.9 MB** | 0.158 s | 0.032 s | 118 MB |
| `-O0` foldl | 3·10⁶ | 484 MB | **184 MB** | 0.778 s | 0.113 s | 278 MB |
| `-O0` foldl, `-M200m` | 10⁷ | 415 MB, then **"Heap exhausted"** | 207 MB | | | 215 MB |
| `-O0` foldl' | 10⁶ | 88 MB | 44 KB | 0.000 s | 0.009 s | 4.4 MB |
| `-O0` foldl' | 10⁷ | 880 MB | 44 KB | 0.001 s | 0.072 s | 4.4 MB |
| `-O2` foldl | 10⁷ | 59 KB | | 0.000 s | 0.003 s | 3.3 MB |
| `-O2` foldl' | 10⁷ | 59 KB | | 0.000 s | 0.003 s | 3.4 MB |

- The lazy fold keeps about **61 bytes per element** alive (184 MB / 3·10⁶). At 10⁷ elements it
  would need about 610 MB, so I capped the heap at 200 MB and let it fail instead of running it.
- It spends **5–7× more CPU in GC than in the program**: the copying collector copies the
  growing thunk chain again at every major collection.
- `foldl'` allocates the same list cells but nothing stays alive: 44 KB residency at any `n`.
- With `-O2`, both versions allocate 59 KB in total (this is the RTS startup). The list itself is
  gone too, thanks to fusion (section 5).

A surprise while setting up the fusion experiment: at `-O0`, plain `sum [1..10⁶]` on GHC 9.0.2
also leaked (92 MB max residency, 185 MB RSS). My first attempt at 10⁷ was killed by the VM's
OOM policy. The current source defines `sum = foldl' (+) 0` (`GHC/Internal/List.hs:500`), so this
leak is fixed in newer GHCs. From memory, the change came with base-4.16 / GHC 9.2. I have not
checked the exact version.

### Experiment: the heap profile of the leak

`./leak0 lazy 2000000 +RTS -hT -i0.01` writes a census by closure type every 10 ms of run time
(`-hT` works without a profiling build). I read the `.hp` file with a short script:

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#d62728, #1f77b4, #2ca02c"}}}}%%
xychart-beta
    title "foldl leak, -hT census (MB)"
    x-axis "run time (ms)" [3, 24, 30, 34, 38, 45, 51, 56, 58, 59]
    y-axis "MB" 0 --> 70
    line [12.5, 52.2, 39.3, 28.4, 19.1, 1.4, 0, 0, 0, 0]
    line [0, 20.1, 30.7, 39.8, 47.5, 62.3, 39.0, 22.3, 11.9, 0]
    line [0, 9.6, 14.8, 19.1, 22.9, 30.0, 18.8, 10.7, 5.7, 0]
```

Red is `THUNK`, blue is `STACK`, green is `BLACKHOLE`. `I#` boxes (16 B each) stay
flat at 30.5 MB until evaluation ends, and are not drawn. The shape has three phases:

1. **Build** (0–24 ms): `foldl` walks the list and allocates one `THUNK` per element.
2. **Force** (24–45 ms): `print` enters the outermost thunk. Each thunk pushes an update frame
   and enters its left child. `THUNK` falls while `STACK` rises to 62 MB, about 31 B per pending
   frame (2M frames, my arithmetic). The thunks under evaluation show up as `BLACKHOLE`: that is
   lazy blackholing by `threadPaused` (section 1), which runs at every GC.
3. **Unwind** (45–59 ms): the innermost `+` returns, each update frame overwrites its blackhole
   with a value, and stack and blackholes shrink together.

GHC 9.0's default maximum stack is 80% of physical memory (from memory of the RTS docs), so this program does not hit a
stack overflow. It just uses a lot of memory.

## 5. Rewrite rules and fusion: removing the intermediate lists

**The idea.** Idiomatic Haskell chains list functions, as in `sum (map (*2) [1..n])`. Run
literally, this builds a list of `n` cells, then a second list, then folds it. **Fusion** rewrites
such chains into a single loop with no lists. GHC does this with **rewrite rules**: library
authors write `{-# RULES #-}` equations, and the simplifier applies them left to right when it
sees a match (`tryRules`, `Simplify/Iteration.hs:2766`).

**foldr/build** (Gill, Launchbury and Peyton Jones 1993). A list *producer* is written as
`build g`, where `g` takes "what to do for a cons" and "what to do for nil". A *consumer* is
written as `foldr k z`. One rule joins them (`GHC/Internal/Base.hs:1871`):

```haskell
"fold/build" forall k z (g :: forall b. (a->b->b) -> b -> b).
             foldr k z (build g) = g k z
```

`map` and `[x..y]` are rewritten into `build` form in the early phases (rules `"map"`,
`Base.hs:1977`, and `"eftInt"`, `Enum.hs:617`). If nothing fuses, they are rewritten back to the
plain recursive versions in phase 1 (`"mapList"`, `"eftIntList"`). `foldl` and `sum` are defined
with `foldr` and `oneShot` (`List.hs:369-370`), so they fuse as consumers.

```mermaid
flowchart TD
    e["sum (map (*2) [1..n])"] --> r1["rule map: map f xs<br/>= build (\c n -> foldr (mapFB c f) n xs)"]
    e --> r2["Class op enumFromTo, then<br/>eftInt rule: [1..n] = build (eftIntFB ...)"]
    r1 --> fb1["fold/build fires:<br/>foldr over a build disappears"]
    r2 --> fb1
    fb1 --> fb2["fold/build fires a second time<br/>(sum's foldr meets map's build)"]
    fb2 --> inl["inline, beta-reduce,<br/>worker/wrapper on the accumulator"]
    inl --> loop["joinrec $wgo w ww =<br/>... jump $wgo (w +# 1) (ww +# w *# 2)"]
```

**Stream fusion** (Coutts, Leshchinskiy and Stewart 2007) is used by `vector` (and by `text`
before version 2.0, from memory). Each operation is a non-recursive step function over a
`Stream`. The library rule `stream (unstream s) = s` removes the conversions between arrays and
streams, and GHC's SpecConstr pass then turns the step function into a tight loop.

### Experiment: `sum (map (*2) [1..n])` at `-O0` and `-O2`

`ghc -O2 -ddump-rule-firings Fuse.hs` listed 14 firings. The interesting ones, in order:
`Class op enumFromTo`, `map`, `fold/build`, `fold/build` (the rest are class-method selection and
`show`/string helpers). The final Core is the loop from the diagram:

```
joinrec { $wgo9 w ww = case ==# w y of {
            __DEFAULT -> jump $wgo9 (+# w 1#) (+# ww (*# w 2#));
            1# -> ... $witos (+# ww (*# w 2#)) ... } }
in jump $wgo9 1# 0#
```

`+RTS -s`, CPU time:

| Program | n | Bytes allocated | MUT CPU |
|---|---|---|---|
| list, `-O0` | 10⁶ | 265 MB (and 92 MB max residency, the `sum` leak) | 0.047 s (GC 0.230 s) |
| list, `-O2 -fno-enable-rewrite-rules` | 10⁷ | 1,760 MB | 0.104 s |
| list, `-O2` | 10⁷ | **58 KB** | 0.004 s |
| `Data.Vector.Unboxed`, `-O0` | 10⁶ | 529 MB | 0.078 s |
| `Data.Vector.Unboxed`, `-O0` | 10⁷ | 2,083 MB, then "Heap exhausted" at `-M250m` | |
| `Data.Vector.Unboxed`, `-O2` | 10⁷ | **58 KB** | 0.006 s |

Per element of `n = 10⁷`, the unfused `-O2` build allocates 176 B: two list cells (24 B each)
and their `I#` boxes and thunks. The fused build allocates **0 B** per element (58 KB is the
fixed RTS and `show` cost) and runs **26× faster** in MUT time. For `vector`, 82 rule firings
included `stream/unstream [Vector]` ×2 and several `SC:` (SpecConstr) specialisations of the fold
loop. At `-O0` no rules fire, and `vector` really builds two 80 MB unboxed arrays.

```mermaid
xychart-beta
    title "Bytes allocated per element"
    x-axis ["list -O0", "list -O2 no rules", "list -O2", "vector -O0", "vector -O2"]
    y-axis "bytes per element" 0 --> 550
    bar [265, 176, 0, 529, 0]
```

(`list -O0` and `vector -O0` are measured at n = 10⁶, the others at 10⁷. The two zeros are
58 KB / 10⁷ = 0.006 B.)

Rules are fragile. They need the producer and consumer to meet *syntactically* after inlining. A
named intermediate list that is used twice will not fuse, and the phase numbers in
`[~1]`/`[1]` are there to make sure the rules fire before the functions involved are inlined.

## 6. The runtime: green threads on capabilities, and the FFI

**The idea.** `forkIO` creates a Haskell thread. A thread is a heap object, the **TSO** (thread
state object), plus a separate **STACK** object. Neither is an OS thread. The RTS runs threads on
**capabilities**. A capability is a virtual CPU: one register table, one run queue, one nursery.
`+RTS -N4` makes four capabilities. Each capability is driven by an OS thread (a **Task**) that
holds it. The struct is `struct Capability_` in `rts/Capability.h`. It has the register table `r`,
the capability number `no`, `running_task`, and the run queue `run_queue_hd/tl`.

- `createThread` (`Threads.c:61`) allocates the stack and the TSO with the ordinary allocator. The
  default size of both together is 1 KB (`initialStkSize = 1024 / sizeof(W_)` words,
  `RtsFlags.c:152`). When a stack fills up, a new 32 KB chunk is linked on (`stkChunkSize`,
  `RtsFlags.c:153`).
- `schedule()` (`Schedule.c:201`) pops a thread, runs it, and handles why it came back:
  `HeapOverflow` (nursery full: GC), `StackOverflow` (add a chunk), `ThreadYielding`, or
  `ThreadBlocked` (`Schedule.c:567-586`).
- **Preemption** is cooperative at the machine level: a timer (20 ms, `RtsFlags.c:269`) sets a flag,
  and the running thread sees it at its next heap check, when it allocates. A loop that never
  allocates cannot be preempted. This is a known GHC trap, and `-fno-omit-yields` is the fix.

**Safe vs unsafe foreign calls.** An `unsafe` FFI call is a plain C call. The capability, and so
every Haskell thread on it, is stuck until it returns. A `safe` call first runs `suspendThread`
(`Schedule.c:2481`). This saves the thread's state and releases the capability, so another OS
thread can take the capability and keep running Haskell code. After the call, `resumeThread`
(`Schedule.c:2540`) waits to get a capability back.

```mermaid
sequenceDiagram
    participant H1 as Haskell thread A (OS thread 1)
    participant Cap as capability 0
    participant OS2 as OS thread 2
    participant H2 as Haskell thread B
    participant C as C function
    H1->>Cap: suspendThread: save state, release
    H1->>C: safe call, may block for 0.5 s
    OS2->>Cap: acquire the free capability
    Cap->>H2: schedule() runs thread B
    C-->>H1: returns
    H1->>Cap: resumeThread: wait for the capability
    Note over H1,H2: with an unsafe call, Cap is never released and B starves
```

### Experiment: safe vs unsafe FFI calls

`-threaded`, `+RTS -N1`. A Haskell thread increments a counter every 1 ms while the main thread
calls C `usleep(500000)`. Separately, 10⁶ calls to C `abs`, 3 runs:

| | ns per call to `abs` | ticks of the other thread during a 0.5 s C call |
|---|---|---|
| `foreign import ccall unsafe` | 4–31 | **0** |
| `foreign import ccall safe` | 202–223 | **341** |

A safe call costs about 200 ns more (release and re-acquire the capability). In return, the
rest of the program keeps running. (341 instead of about 500 ticks is the loaded VM and the
1 ms timer resolution.)

### Experiment: memory and spawn time per thread

`Fork2.hs` forks N threads that each block in `readMVar gate`, lets them all run once, then runs
`performMajorGC` and reads `gcdetails_live_bytes` from `GHC.Stats` (`+RTS -T -N1 -A16m`). Two
runs each:

| N | Live bytes per thread | Spawn time per thread | Max RSS |
|---|---|---|---|
| 10,000 | **1,048** | 0.46–0.49 µs | 26 MB |
| 100,000 | **1,048** | 3.2–3.6 µs | 246 MB |
| 1,000,000 (`Fork.hs`, `-M350m`) | | "Heap exhausted" after 12.2 s CPU | 409 MB |

1,024 of the 1,048 bytes are the TSO plus the initial stack. The other 24 B are probably the MVar
blocking-queue entry (an inference, I did not print sizes). The spawn time grows with N because
blocked threads are heap objects: every GC copies all their stacks again. With the default 1 MB
nursery, 100k threads took 8.5 µs each. With `-A64m`, 2.4 µs. The RSS is more than twice the live
data, because the copying collector needs a to-space as large as what it copies (section 8).
1M threads would need about 1 GB live, which does not fit on this VM.

Against the same experiment in the other notes:

| Runtime | Memory per parked unit | Spawn time | Stack |
|---|---|---|---|
| GHC thread (this note) | 1,048 B live (RSS about 2.4 KB at 100k) | 0.5 µs at 10k, 3.4 µs at 100k | 1 KB, grows in 32 KB chunks |
| Tokio task ([33-tokio.md](33-tokio.md)) | 256 B heap, ~465 B RSS | 0.6–0.7 µs | none: the future is the state |
| BEAM process ([30-beam.md](30-beam.md)) | 2,666 B (858 B hibernated) | 1.5 µs | inside the per-process heap |
| Go goroutine ([09-go-runtime.md](09-go-runtime.md)) | ~2,759 B | 5.6–6.5 µs at 100k | 2 KiB, copied when it grows |

GHC threads are about 2.6× smaller than goroutines or BEAM processes, but they are scanned by a
GC that copies them. The others do not have that cost. BEAM collects each process heap
separately, and Go's collector marks goroutine stacks in place (it copies a stack only to grow
or shrink it). Unlike Tokio tasks, GHC threads have
a real stack and are preempted, so no "async" function colouring is needed. Compare with
CPython's GIL and its OS threads in [28-cpython.md](28-cpython.md).

## 7. MVars and STM

**MVar** is a box that is either empty or full. `takeMVar` on an empty box blocks the thread,
and `putMVar` on a full one blocks too. `stg_takeMVarzh` (`PrimOps.cmm:1858`) is hand-written Cmm.
A blocked thread is put on the MVar's FIFO queue and taken off the run queue. A `putMVar` hands
the value **directly** to the first waiter and wakes it, so the wake-up order is fair.

**STM** (software transactional memory, Harris et al. 2005) lets a thread run a block of
`readTVar`/`writeTVar` operations as one atomic step:

- `atomically` (`stg_atomicallyzh`, `PrimOps.cmm:1547`) pushes an `ATOMICALLY_FRAME` and starts a
  **TRec**, a transaction log (`stmStartTransaction`, `STM.c:901`). Reads and writes go to the log,
  not to the TVars (`stmReadTVar`/`stmWriteTVar`, `STM.c:1468`/`1509`).
- At the end, `stmCommitTransaction` (`STM.c:1256`) locks the TVars it wrote
  (`validate_and_acquire_ownership`, `STM.c:738`, fine-grained per-TVar locks in the threaded RTS,
  `STM_FG_LOCKS`, `STM.c:37`), checks that every TVar it read still has the value it saw, and then
  publishes the writes. If a check fails, the transaction is thrown away and re-run from the start.
  This is safe because the type system keeps `IO` out of `STM`.
- `retry` (`stg_retryzh`, `PrimOps.cmm:1633`) means "this transaction cannot proceed yet". The
  thread is queued on **every TVar it read** (`stmWait`, `STM.c:1375`) and sleeps until one of
  them is written. There is no polling and no explicit condition variable.
- A transaction can see an inconsistent state halfway through and loop forever. The scheduler
  validates running transactions when it switches threads (`Schedule.c:1078`, "trec found wasting
  its time") and aborts the bad ones.

### Experiment: a bank with `retry`, on one CPU

`Bank.hs`: K accounts of 100 each. T threads each make 20,000 transfers of 1–50 between
pseudo-random accounts, with `when (balance < amount) retry`. A helper thread adds 50 to every
account every 1 ms (from a `reserve` TVar, so the total stays constant). I count attempts with
`unsafeIOToSTM` on an `IORef`, which is not rolled back. conflict re-runs = attempts − commits −
retries. In the "yield" variant, each transaction calls `yield` between its read and its writes,
which forces other threads to run in the middle of it. `-threaded +RTS -N1`. On one CPU this
measures conflicts, not speed-up.

| Accounts | Threads | Variant | Commits | `retry` wake-ups | Conflict re-runs | Total money after |
|---|---|---|---|---|---|---|
| 4 | 2 | plain | 40,000 | 4,404 | 4 | 400 ✓ |
| 4 | 4 | plain | 80,000 | 14,399 | 6 | 400 ✓ |
| 4 | 8 | plain | 160,000 | 65,150 | 22 | 400 ✓ |
| 4 | 2 | yield | 40,000 | 7,247 | 10,521 | 400 ✓ |
| 4 | 4 | yield | 80,000 | 44,150 | 55,723 | 400 ✓ |
| 4 | 8 | yield | 160,000 | 234,553 | **211,828** | 400 ✓ |
| 64 | 2 | yield | 40,000 | 781 | 653 | 6,400 ✓ |
| 64 | 8 | yield | 160,000 | 15,221 | 12,632 | 6,400 ✓ |

- With one capability and short transactions, a thread is almost never preempted inside a
  transaction. Only 4–22 conflicts happened in 40k–160k commits. STM on one core is nearly free
  of aborts.
- When transactions interleave (the yield variant), conflicts grow faster than the thread count:
  0.26 re-runs per commit with 2 threads, 1.3 with 8. Spreading the same work over 64 accounts
  cuts them by about 17×.
- The money is always conserved, whatever the interleaving.
- My first version deadlocked. The last thread waited in `retry` for money that no other thread
  would ever send, and the RTS raised "thread blocked indefinitely". That is why the helper thread
  exists. The RTS detects this condition at GC time, when a blocked thread is no longer
  reachable.

## 8. Garbage collection: a generational copying GC, and the non-moving old generation

**The idea.** Haskell programs allocate very fast: 4–17 GB/s of MUT time in the experiments above.
Almost all of it dies young. GHC's default GC is **generational and copying**:

- New objects are bump-allocated in the **nursery** (`Hp = Hp + 24` in the Cmm). Each capability
  has its own nursery. The 9.0.2 binary uses **1 MB** (1,215 MB allocated / 1,144 young
  collections ≈ 1.06 MB). The current source's default is 4 MB (`RtsFlags.c:157`).
- When the nursery is full, a **minor GC** copies the live nursery objects into generation 1 and
  reuses the nursery. `evacuate` (`sm/Evac.c:697`) copies an object (`copy_tag`, line 232) and
  overwrites the original header with a **forwarding pointer**. With the parallel GC this is a
  CAS, so two GC threads cannot both copy it. Then the copied objects are scanned (Cheney style),
  and everything they point to is copied too. Only live data is touched, so the cost depends on
  the number of survivors, not on the amount of garbage.
- Old objects that are mutated (updated thunks, `IORef`s, `MVar`s, `TVar`s) are recorded on a
  **mutable list**, so a minor GC can find young objects reachable only from old ones (the
  `recordMutableCap` in `updateWithIndirection`, section 1).
- A **major GC** copies all of generation 1. The pause is proportional to the live heap. This is
  the problem for large heaps.

The **non-moving collector** (`+RTS --nonmoving-gc`, `sm/NonMoving.c:44`, design by Gamari and
Dietz) replaces the copying of the *oldest* generation with **concurrent mark and sweep**. The old
generation is split into size-class *segments* of fixed-size blocks, with one mark byte per block.
Objects there are never moved. A major collection takes a *snapshot*: a short pause collects the
roots, then a separate mark thread marks the heap while the program keeps running. A write
barrier (`updateRemembSetPushThunk_` in `updateWithIndirection`, the "update remembered set")
records old pointers that the program overwrites during marking, so nothing in the snapshot is
missed. Then segments are swept. The young generation is still copied.

```mermaid
flowchart TD
    alloc["mutator: bump-allocate<br/>Hp = Hp + n"] --> nur["nursery, per capability<br/>1 MB in 9.0.2, 4 MB now"]
    nur -->|"minor GC: copy survivors"| g1c["gen 1, copying<br/>(default)"]
    nur -->|"minor GC: copy survivors"| g1n["gen 1, non-moving segments<br/>(--nonmoving-gc)"]
    g1c -->|"major GC: stop the world,<br/>copy all live data"| g1c
    g1n -->|"short sync pause, then a concurrent<br/>mark thread plus sweep"| g1n
    old["mutated old objects"] -.->|"mutable list"| nur
```

### Experiment: pauses with a 44 MB live heap

`Gc.hs` builds a `Data.IntMap` of 150,000 `String` values (44 MB live with the copying GC). Then
it replaces 1,000,000 random values, allocating 1.2 GB in total. Built with
`-threaded -eventlog -O2`, run with `+RTS -N1 -M300m -s -l`. I wrote a 25-line `ghc-events`
program to compute every pause (`StartGC` to `EndGC`) from the eventlog. Runs 1 and 3 of each
(interleaved, copy first). Run 2 was disturbed by other workloads compiling (load average above 7)
and its maxima were 2–7× higher. I left it out of the table and mention it below.

| | Copying (default) | Non-moving |
|---|---|---|
| Young collections, CPU | 1,144, 0.82–0.88 s | 1,145–1,146, 1.23–1.35 s |
| Major collections, CPU in the pause | 18, 0.61–0.67 s = **34–37 ms each** | 16–17, 0.020–0.024 s = **1.3–1.4 ms each** |
| Concurrent mark, CPU (other thread) | none | 1.32–1.62 s |
| Total CPU | 2.25–2.50 s | 3.47–3.60 s |
| Eventlog pauses: median / p99 / **max** (wall) | 0.75–0.79 / 69–144 / **254–427 ms** | 1.16–1.27 / 25–34 / **46–65 ms** |
| "Max residency" in `-s` | 43.8 MB | 122–139 MB (counts unswept segments, not comparable) |

- The non-moving collector cuts the **major pause CPU about 25×** (35 ms → 1.4 ms) and the worst
  wall-clock pause about 6×. The work is not gone: about 1.3–1.6 s of marking runs on a separate
  thread. On this 1-CPU VM that thread competes with the program, so total CPU rises by about
  45%.
- Young collections get slower with non-moving (0.85 → 1.3 s), because promoting objects into the
  segment allocator costs more than bump-copying.
- Memory is the other price. RSS went from 177 MB to about 210–250 MB in an earlier, larger run,
  because segments fragment and are only freed after sweeping. That run (200k keys) brought the
  shared VM down to 47 MB of free memory, so I shrank the workload.
- Run 2 (noisy): copying max 568 ms, non-moving max 472 ms, with only 0.035 s of major-GC CPU.
  The wall-clock maximum then measures the machine, not the collector. The CPU columns stayed
  stable in all three runs.

Compare with Go's always-concurrent, non-moving, non-generational collector in
[09-go-runtime.md](09-go-runtime.md) and BEAM's per-process heaps in [30-beam.md](30-beam.md).
GHC's non-moving mode is close to Go's design for the old generation, but keeps a copying
nursery in front of it.

## Things that make GHC special

- **Laziness is a heap object, not a language feature in the runtime.** A thunk is 3 words with an
  info pointer. An update frame turns it into a value in place, and the GC later removes the
  indirection.
- **One pointer gives both the code and the metadata** (tables next to code), and pointer tagging
  skips most "is this evaluated?" jumps.
- **The optimiser removes laziness where it is not needed.** Demand analysis plus worker/wrapper
  turned a "lazy" accumulator into the same `Int#` loop as the strict one (`sumLazy = sumStrict`).
- **Library authors can program the optimiser.** `RULES` like `fold/build` and
  `stream/unstream` take `sum (map (*2) [1..n])` from 176 B per element to 0.
- **Green threads cost 1 KB** and are preempted at allocation points. Safe FFI calls hand the
  capability to another OS thread, for about 200 ns.
- **STM is a library on top of hand-written Cmm primops.** It is possible because the type system
  keeps I/O out of transactions. `retry` blocks on exactly the TVars the transaction read.
- **Two old-generation collectors**: copying for throughput, non-moving concurrent mark-sweep for
  latency. On the same program, the major pause went from 35 ms to 1.4 ms of CPU.

## Where to start reading

1. `rts/include/rts/storage/Closures.h` and `InfoTables.h`: what every heap object looks like.
2. `rts/Updates.h` (the long Note about the life of a thunk, from line 1) and `rts/Updates.cmm`.
3. Compile a 5-line program with `-ddump-simpl -ddump-stg-final -ddump-cmm -dsuppress-all`, then
   read `compiler/GHC/StgToCmm/Bind.hs` (`thunkCode` line 657, `emitUpdateFrame` line 797) next to
   the dump.
4. `compiler/GHC/StgToCmm/Closure.hs` (`getCallMethod`, line 506) and `Layout.hs` (`slowCall`,
   line 198), together with Marlow and Peyton Jones 2004 on eval/apply.
5. `compiler/GHC/Core/Opt/Pipeline.hs` (`getCoreToDo`, line 123) for the order of the
   optimisation passes, then `WorkWrap.hs` and the Notes at the top of `DmdAnal.hs`.
6. `libraries/ghc-internal/src/GHC/Internal/Base.hs` from line 1860: the fusion rules and their
   phase comments. Run `-ddump-rule-firings` on your own code.
7. `rts/Schedule.c` (`schedule`, line 201, `suspendThread`, line 2481) and `rts/Capability.h`.
8. `rts/STM.c` (the comment at the top and `stmCommitTransaction`, line 1256) with Harris et al.
   2005.
9. `rts/sm/GC.c` (`GarbageCollect`, line 282), `rts/sm/Evac.c`, then the long Note at the top of
   `rts/sm/NonMoving.c`.

---

[← 76. GPUs](76-gpus.md) · [Index](README.md) · [78. React →](78-react.md)

# The JVM (HotSpot): interpreter, tiered JITs, object headers, safepoints, G1, ZGC and virtual threads

Source read: `openjdk/jdk` at `83790083` (2026-11-03). That is the **JDK 28** development line:
`make/conf/version-numbers.conf` has `DEFAULT_VERSION_FEATURE=28`. I used a blobless sparse clone of
`src/hotspot/share/{interpreter,compiler,c1,opto,runtime,classfile,oops,gc/g1,gc/z}`, plus
`src/hotspot/cpu/x86/templateTable_x86.cpp`, `src/hotspot/cpu/x86/gc/z/`, and the Java sources
`java/lang/VirtualThread.java` and `jdk/internal/vm/Continuation.java`.
Experiments: **Eclipse Temurin 27.0.1+1** (`jdk-27.0.1.0.2+1`, the newest GA build on Adoptium,
tarball sha256 checked against the Adoptium API) unpacked in `/tmp`, with its own `javac`, `javap`
and `jcmd`. For one comparison I also used Debian's **OpenJDK 17.0.21** (already installed via apt).
Every run used `-Xmx256m` or less. The test machine is a VM: **1 CPU** shared with other workloads,
about 2 GB RAM, and `ulimit -u` of 7,910. Timings are noisy, so I give ranges where I ran twice.
The binary (27) is one release behind the source (28). Where the two differ I say so.

## What it is

The **Java Virtual Machine** runs `.class` files. A class file holds **bytecode**: compact
instructions for a stack machine (`iload`, `iadd`, `invokevirtual` ...). The same bytecode runs on
any OS and CPU that has a JVM. Java, Kotlin, Scala, Clojure and Groovy all compile to it.
**HotSpot** is the JVM from OpenJDK. Nearly every JDK you can download (Oracle, Temurin, Corretto,
Zulu, Microsoft) is a build of it.

HotSpot gets its name from its main trick: it starts by **interpreting** the bytecode, watches which
methods are *hot*, and compiles only those to machine code. As it does so it collects a profile
(which branches are taken, which classes reach each call site). The optimizing compiler then
**bets** on that profile. If a bet turns out to be wrong, HotSpot throws the compiled code away
and goes back to the interpreter. V8 does the same for JavaScript
([05-v8.md](05-v8.md)), and HotSpot did it first. (History, not from the code: V8's original lead, Lars Bak, had worked on HotSpot.)

Analogy: a translator at a conference. At first she translates sentence by sentence
(the interpreter). After hearing the same speaker repeat a talk a few times, she writes a full
prepared translation (the JIT). If the speaker suddenly changes the talk, she drops the script
and goes back to live translation (deoptimization).

The other big parts are the **garbage collectors** (G1 by default, ZGC for low pauses) and,
since JDK 21, **virtual threads**: millions of cheap threads that the JVM runs on a few OS threads,
much like Go's goroutines ([09-go-runtime.md](09-go-runtime.md)).

Size of the parts I read (`.cpp`/`.hpp` files under `src/hotspot/share` in the sparse checkout):
1,255 files. `opto/` (C2) alone has 165 files.

```mermaid
flowchart TD
    cf["Class file bytes<br/>(jar, directory, CDS archive)"] --> load["Class loading<br/>SystemDictionary, ClassFileParser<br/>creates an InstanceKlass in metaspace"]
    load --> link["Linking<br/>verify bytecode, prepare, resolve lazily"]
    link --> init["Initialization<br/>run static initializer once"]
    init --> interp["Template interpreter (tier 0)<br/>counts calls and loop back-edges"]
    interp -- "warm: about 200 calls" --> c1["C1 compiler (tiers 1-3)<br/>tier 3 adds full profiling"]
    c1 -- "hot: about 5,000 profiled calls" --> c2["C2 compiler (tier 4)<br/>sea of nodes, speculates on profile"]
    c2 -. "uncommon trap: deoptimize" .-> interp
    c1 --> cc["Code cache<br/>nmethods in 3 segments"]
    c2 --> cc
    interp --> heap["Java heap<br/>objects with mark word + klass pointer<br/>managed by G1 or ZGC"]
    cc --> heap
```

## 1. Class loading, bytecode and the template interpreter

### Loading and linking

When code first touches a class, the JVM asks a **class loader** for its bytes, parses them, and
builds an internal `InstanceKlass` (method table, field layout, constant pool) in **metaspace**,
which is native memory outside the Java heap. The path in the source:

- `SystemDictionary::resolve_or_fail` (`classfile/systemDictionary.cpp:370`) →
  `resolve_instance_class_or_null` (`:392`): look up (loader, name), else load.
- `ClassFileParser::parse_stream` (`classfile/classFileParser.cpp:6028`) reads the class file:
  constant pool, fields, then `parse_methods` (`:2849`).
- `InstanceKlass::link_class_impl` (`oops/instanceKlass.cpp:1144`) links superclasses first
  (`super_klass->link_class_impl`, `:1186`), then verifies the bytecode (`verify_code`, `:1071`).
- Static initializers (`<clinit>`) run on first active use, in `initialize_impl`.

Most JDK classes do not go through the parser at all on a normal start. They come pre-parsed from
the **CDS archive** (class data sharing), a memory-mapped file that ships with the JDK.

**Experiment: what Hello World loads.** `java -Xlog:class+load Hello` on JDK 27:

```
418 classes loaded, 415 of them "source: shared objects file"
[0.025s][info][class,load] Hello source: file:/tmp/jvm-exp/src/
```

So printing `hi` loads 418 classes, and only 3 of them (`Hello` and two others) are parsed from
class files. Start-up time with `/usr/bin/time` (10 ms resolution, 3 runs each): **0.02 s** with CDS,
**0.05–0.07 s** with `-Xshare:off`.

### Bytecode

`javap -c` on a method from my test program (`Hot.total`, which sums `s.area()` over an array of
`Shape` objects):

```
        11: iload         5
        13: iload         4
        15: if_icmpge     40
        18: aload_3
        19: iload         5
        21: aaload
        22: astore        6
        24: dload_1
        25: aload         6
        27: invokeinterface #7,  1            // InterfaceMethod Hot$Shape.area:()D
        32: dadd
        33: dstore_1
        34: iinc          5, 1
        37: goto          11
```

The JVM is a **stack machine** (operands are pushed and popped). Lua and V8's Ignition are
register machines ([22-lua.md](22-lua.md) compares the two). Remember two offsets: the loop head
is at **bci 11** (bci = bytecode index) and the interface call is at **bci 27**. Both come back in
the logs below.

### The template interpreter

HotSpot does not have an interpreter loop written in C (`switch (opcode) ...`). At start-up it
**generates** the interpreter: for each bytecode it emits a small piece of machine code, called a
*template* or *codelet*. Each template ends by loading the next bytecode and jumping through a
dispatch table to that bytecode's template. The table of templates is in
`interpreter/templateTable.cpp`, `TemplateTable::initialize` (`:218`):

```
def(Bytecodes::_iadd          , ____|____|____|____, itos, itos, iop2          , add      );   // :331
def(Bytecodes::_invokevirtual , ubcp|disp|clvm|____, vtos, vtos, invokevirtual , f2_byte  );   // :417
```

The `itos`/`vtos` columns are the **top-of-stack state**: "the top int is already in a register"
(`itos`) or "nothing cached" (`vtos`). This avoids a memory push/pop between bytecodes. The
generator for each template is per CPU: `TemplateTable::iop2` is at
`cpu/x86/templateTable_x86.cpp:1342`, `getfield` at `:2832`, `invokevirtual` at `:3515`,
`_new` at `:3768`.

**Experiment: `-XX:+UnlockDiagnosticVMOptions -XX:+PrintInterpreter`** prints the generated code:

```
Interpreter
code size        =    101K bytes
# of codelets    =    280
avg codelet size =    372 bytes

aaload         50 aaload         56 bytes
iadd           96 iadd           40 bytes
getfield      180 getfield      640 bytes
new           187 new           496 bytes
invokevirtual 182 invokevirtual 1288 bytes
```

(Columns trimmed; the address ranges are left out.) `iadd` is 40 bytes of x86. `invokevirtual` is
1,288 bytes, because it has to resolve the call site on first use, find the vtable entry, and
update the profile.

The interpreter also counts. Every method invocation and every backward branch bumps a counter.
Every 2^7 calls (`Tier0InvokeNotifyFreqLog=7`) or 2^10 back-edges (`Tier0BackedgeNotifyFreqLog=10`)
it calls `InterpreterRuntime::frequency_counter_overflow` (`interpreter/interpreterRuntime.cpp:1104`),
which asks the compilation policy whether to compile.

## 2. Tiered compilation: five levels, two compilers

The levels are an enum (`compiler/compilerDefinitions.hpp:54`):

```
CompLevel_none              = 0,         // Interpreter
CompLevel_simple            = 1,         // C1
CompLevel_limited_profile   = 2,         // C1, invocation & backedge counters
CompLevel_full_profile      = 3,         // C1, invocation & backedge counters + mdo
CompLevel_full_optimization = 4,         // C2
```

**C1** (`c1/`) is the fast "client" compiler: bytecode → HIR (`c1_GraphBuilder.cpp`) → LIR
(`c1_LIRGenerator.cpp`) → linear-scan register allocation (`c1_LinearScan.cpp`). At level 3 it puts
profiling code into the compiled method, which writes into a **MethodData object (MDO)**: branch
counts, and the receiver classes seen at each call site.

**C2** (`opto/`) is the slow "server" compiler. It parses bytecode into a **sea of nodes** graph:
data and control flow are both edges in one graph, and nodes float freely unless pinned by a
control edge. The comment above `class Node` (`opto/node.hpp:248-258`) says it directly:
*"Control and data are uniformly represented in the graph."* `Compile::Optimize`
(`opto/compile.cpp:3097`) then runs iterative global value numbering (`PhaseIterGVN`, `:3120`),
loop optimizations (`PhaseIdealLoop::optimize`, several times), escape analysis
(`ConnectionGraph::do_analysis`, `:3251`) and conditional constant propagation (`PhaseCCP`,
`:3328`). After that the matcher selects instructions, and a graph-coloring allocator assigns
registers. V8's Turbofan started with the same sea-of-nodes design and V8 has since moved away
from it (Turboshaft). That history is from published papers and V8 blog posts, not from code.

The policy is `compiler/compilationPolicy.cpp`. Its header comment (`compilationPolicy.hpp:105-160`)
is the best explanation in the code. The usual path is **0 → 3 → 4**. The rule to leave a level is
(`compilationPolicy.hpp:174`):

```
i > TierXInvocationThreshold * s || (i > TierXMinInvocationThreshold * s  && i + b > TierXCompileThreshold * s)
```

where `i` = invocations, `b` = back-edges, and `s` = a scale factor that grows with the compile
queue length. JDK 27 defaults (from `-XX:+PrintFlagsFinal`): Tier3 = 200 / 100 / 2,000, Tier4 =
5,000 / 600 / 15,000. Loops use **OSR** (on-stack replacement) when `b > Tier3BackEdgeThreshold`
(60,000) or `Tier4BackEdgeThreshold` (40,000). If the C2 queue is long (`Tier3DelayOn=5` methods
per C2 thread), the policy compiles at level **2** instead of 3, because, as the comment says,
*"level 2 is generally faster than level 3 by about 30%"*. Trivial methods (getters) go to level 1
and stay there (`is_trivial`, `compilationPolicy.cpp:307`).

```mermaid
stateDiagram-v2
    [*] --> L0
    L0: Level 0, interpreter<br/>counts and profiles
    L1: Level 1, C1 plain<br/>trivial methods
    L2: Level 2, C1 + counters<br/>when C2 queue is long
    L3: Level 3, C1 + full profile<br/>fills the MDO
    L4: Level 4, C2<br/>speculative, fastest
    L0 --> L3: about 200 calls<br/>or loop OSR
    L0 --> L2: C2 queue busy
    L2 --> L3: C2 load drops
    L3 --> L1: method is trivial
    L3 --> L4: about 5,000 profiled calls
    L4 --> L0: uncommon trap<br/>(deoptimize)
```

### Experiment: `-XX:+PrintCompilation` on a hot method

My test program `Hot` has three phases. Phase 1 calls `total(Shape[])` 20,000 times on an array
of 1,000 `Sq` objects. Phase 2 does the same with an array that mixes `Sq`, `Circ` and `Tri`.
Phase 3 runs a 100-million-iteration integer loop `sum`. Output, filtered to these methods
(columns: ms since start, compile id, `%` = OSR, tier, method, `@ bci` for OSR):

```
30   12 %     3       Hot::total @ 11 (42 bytes)
30   13       3       Hot::total (42 bytes)
31   14 %     4       Hot::total @ 11 (42 bytes)
39   12 %     3       Hot::total @ 11 (42 bytes)   made not entrant: OSR invalidation of lower level
39   15       4       Hot::total (42 bytes)
46   13       3       Hot::total (42 bytes)   made not entrant: not used
46   16       4       Hot$Sq::area (10 bytes)
46   11       2       Hot$Sq::area (10 bytes)   made not entrant: not used
phase1 done 6.65667E12
65   14 %     4       Hot::total @ 11 (42 bytes)   made not entrant: uncommon trap
65   15       4       Hot::total (42 bytes)   made not entrant: uncommon trap
65   48 %     3       Hot::total @ 11 (42 bytes)
65   49       3       Hot::total (42 bytes)
66   52 %     4       Hot::total @ 11 (42 bytes)
68   53       4       Hot::total (42 bytes)
phase2 done 1.5835478840039062E13
108   54 %     3       Hot::sum @ 4 (25 bytes)
108   56 %     4       Hot::sum @ 4 (25 bytes)
198   56 %     4       Hot::sum @ 4 (25 bytes)   made not entrant: uncommon trap
```

Reading it:

- The first call of `total` already runs a 1,000-iteration loop, so the **OSR** versions come
  first (`% ... @ 11`, bci 11 is the loop head). Level-3 OSR at 30 ms, level-4 OSR at 31 ms, and the
  normal level-4 method at 39 ms. When the higher tier lands, the lower one is marked
  "not entrant": no new calls go to it, and it is freed later.
- `Hot$Sq::area` went to level **2**, not 3. With one CPU, `CICompilerCount` is 2 (one C1 and one C2
  thread), and the C2 queue was busy, which is the `Tier3DelayOn` rule above.
- Phase 2 starts and, at 65 ms, both C2 versions of `total` die with **"uncommon trap"**. The
  method drops back to tier 3, collects a new profile, and is back at tier 4 three ms later.
- At the end, the OSR version of `sum` dies of an uncommon trap too: the loop exit was never taken
  while profiling, so C2 compiled it as a trap. Section 3 shows the reasons.

### Experiment: the same loop at each tier

`sum(n)` (a loop with a serial dependency, `s += i ^ (s >>> 3)`), best of 5 runs inside one JVM,
two separate JVM launches per setting:

| Setting | ns per iteration |
|---|---|
| `-Xint` (interpreter only) | 8.2–9.0 |
| `-XX:TieredStopAtLevel=1` (C1, no profiling) | 0.74–0.95 |
| `-XX:TieredStopAtLevel=2` (C1 + counters) | 0.75–0.89 |
| `-XX:TieredStopAtLevel=3` (C1 + full profiling) | 1.74–2.12 |
| default, ends in C2 | 0.76–0.85 |

The interpreter is about 10× slower than compiled code. Full profiling (level 3) costs about 2×
over plain C1 on this loop, more than the 30% the comment states, but this is one tiny loop.
C2 is no faster than C1 here: every iteration depends on the one before, so there is nothing to
vectorize or reorder. C2's gains come from inlining and from removing allocations and checks,
which the next experiment shows.

### Experiment: `-XX:+PrintInlining`

```
@ 27   Hot$Sq::area (10 bytes)   inline (hot)   ...  \-> TypeProfile (990250/990250 counts) = Hot$Sq
        (phase 2, tier 3 code)
@ 27   Hot$Shape::area (0 bytes)   failed to inline: no static binding
        (phase 2, C2 recompile)
@ 27   Hot$Sq::area (10 bytes)   inline (hot)   ...  \-> TypeProfile (1007160/1040268 counts) = Hot$Sq
```

The MDO said that 100% of the receivers at bci 27 were `Sq`. C2 therefore inlined `Sq.area`
(`s*s`) into the loop, behind a class check: "is this object's klass `Sq`?". C1 (tier 3) cannot
inline an interface call with no static binding, so it emits a real call. After the deopt the
profile at bci 27 still showed `Sq` for 96.8% of receivers, above
`TypeProfileMajorReceiverPercent=90`, so C2 inlined `Sq` again. My inference (the log does not
print it) is that this time the other classes take a normal virtual call instead of a trap,
because the MDO now records that this bci has trapped.

## 3. Deoptimization and uncommon traps

C2 does not compile code for cases the profile says never happen. In their place it emits an
**uncommon trap**: a call into the runtime with a packed (reason, action) pair.
`GraphKit::uncommon_trap` in `opto/graphKit.cpp` creates them. The reasons are listed in
`runtime/deoptimization.hpp:77-116`, for example:

```
Reason_null_check,            // saw unexpected null or zero divisor (@bci)
Reason_class_check,           // saw unexpected object class (@bci)
Reason_unstable_if,           // a branch predicted always false was taken
Reason_unloaded,              // unloaded class or constant pool entry
```

and the actions are at `:128-132`: `Action_none`, `Action_maybe_recompile`, `Action_reinterpret`,
`Action_make_not_entrant`, `Action_make_not_compilable`.

When the trap fires, `Deoptimization::uncommon_trap_inner` (`runtime/deoptimization.cpp:1844`)
updates the per-bci trap history in the MDO and decides what to do with the nmethod. Then
`fetch_unroll_info` (`:289`) turns the compiled frame back into interpreter frames: one per
inlined method. Objects that escape analysis had removed (kept only in registers) are allocated
again for real (`realloc_objects`, `:409`). The interpreter then continues at the exact bci.

### Experiment: `-Xlog:deoptimization=debug` on the type change

```
[0.053s] cid=  15     level=4 Hot.total([LHot$Shape;)D trap_bci=27 class_check maybe_recompile pc=...
[0.053s] cid=  14 osr level=4 Hot.total([LHot$Shape;)D trap_bci=27 osr_bci=11 class_check maybe_recompile pc=...
[0.053s] cid=  15     level=4 Hot.total([LHot$Shape;)D trap_bci=27 class_check maybe_recompile pc=...
[0.053s] cid=  14 osr level=4 Hot.total([LHot$Shape;)D trap_bci=27 osr_bci=11 class_check maybe_recompile pc=...
[0.053s] cid=  15     level=4 Hot.total([LHot$Shape;)D trap_bci=27 class_check maybe_recompile pc=...
[0.169s] cid=  56 osr level=4 Hot.sum(I)I trap_bci=6 osr_bci=4 unstable_if reinterpret pc=...
```

- **`trap_bci=27 class_check`**: the `invokeinterface` from the `javap` listing met a `Circ` where
  C2 had only allowed `Sq`.
- The action is **`maybe_recompile`**, the mildest one. In the source, it "allows the compiled code
  to stay around until enough traps are seen" (`deoptimization.cpp:2048-2050`). It trapped 5 times
  in the same millisecond. Then the rule at `:2141`, `this_trap_count >= (uint)PerBytecodeTrapLimit`
  (default **4**), forced the recompile, and that matches the "made not entrant: uncommon trap" in
  `PrintCompilation`.
- **`Hot.sum trap_bci=6 unstable_if reinterpret`**: bci 6 is `if_icmpge 23`, the loop exit test.
  The OSR code was compiled while the loop had never exited, so the exit branch was a trap. When
  the loop finished, the trap fired once, with the stronger `reinterpret` action.

```mermaid
sequenceDiagram
    participant C2 as C2 code for total()
    participant RT as Deoptimization runtime
    participant MDO as MethodData (profile)
    participant I as Interpreter
    participant P as CompilationPolicy
    C2->>C2: check klass of s is Sq, inline s*s
    Note over C2: a Circ arrives at bci 27
    C2->>RT: uncommon trap (class_check, maybe_recompile)
    RT->>MDO: record trap at bci 27
    RT->>RT: 5th trap, over PerBytecodeTrapLimit 4<br/>make nmethod not entrant
    RT->>I: rebuild interpreter frame, resume at bci 27
    I->>MDO: profile now sees Sq, Circ, Tri
    I->>P: counters overflow
    P->>C2: tier 3 then a new tier 4 compile with wider types
```

Compared with V8 ([05-v8.md](05-v8.md), section 4): the idea is the same. Speculate from feedback,
guard each guess, rebuild interpreter frames on failure. The differences I can see: V8 checks types
(Smi, hidden class) because JavaScript has no static types. HotSpot already knows the static types
from the bytecode and speculates mostly on **receiver class**, **branch never taken** and **null
never seen**. HotSpot also has a separate *lazy* path: when loading a new class breaks a
"this method has only one implementation" assumption (class hierarchy analysis), it makes the
dependent nmethods not entrant without waiting for a trap to fire.

## 4. The object header: mark word, klass pointer, compact headers

Every Java object starts with a header. In the source, the header is now only two fields
(`oops/oop.hpp:50-51`):

```
volatile markWord _mark;
narrowKlass _compressed_klass;
```

and `header_size()` (`:100`) returns one word if `UseCompactObjectHeaders` is on, else
`sizeof(oopDesc)` (12 bytes, rounded). The **klass pointer** points to the `Klass` in metaspace:
`_layout_helper` (instance size, or array element size, `oops/klass.hpp:119`), the superclass
display `_primary_supers[]` (`:147`) for fast `instanceof`, the vtable length (`:196`) and
`_java_mirror` (the `java.lang.Class` object, `:149`). It is a 32-bit `narrowKlass`
(`compressedKlass.hpp:99`): an offset into the class space. The **mark word** layout is in the
comment at `oops/markWord.hpp:44-50`:

```
64 bits (without compact headers):
unused:22  hash:31  valhalla:4  age:4  self-fwd:1  lock:2

64 bits (with compact headers):
klass:22   hash:31  valhalla:4  age:4  self-fwd:1  lock:2
```

| Bits | Use |
|---|---|
| `lock:2` | `01` unlocked, `00` fast-locked (owner is on the thread's lock stack), `10` has an `ObjectMonitor`, `11` GC-marked/forwarded (`markWord.hpp:55-58`) |
| `self-fwd:1` | GC failed to copy the object and "forwarded it to itself" |
| `age:4` | number of young collections survived; at most 15 |
| `valhalla:4` | bits for value classes and flat arrays (Project Valhalla, already in this main-line source) |
| `hash:31` | identity hash code, filled in lazily by `System.identityHashCode` |
| `klass:22` | with **compact object headers** (JEP 450 experimental, JEP 519 product, per the JEP pages), the klass id moves into the mark word itself (`klass_bits = 22`, `markWord.hpp:177`) |

**Locking** no longer writes a pointer into the header. With "lightweight" locking, `synchronized`
CASes the lock bits from `01` to `00` and pushes the object onto a small per-thread **lock stack**
(`LockStack::CAPACITY = 8`, `runtime/lockStack.hpp:46`). Who owns the lock is found by checking
that stack (`current->lock_stack().contains(obj)`, `runtime/synchronizer.cpp:368`). Only under
contention, or on `wait()`, does the object get a heavyweight `ObjectMonitor`. Monitors can live
in a side table (`ObjectMonitorTable`), so the header bits are not needed for a monitor pointer.
This makes the 64-bit compact header possible.

The source sets `UseCompactObjectHeaders` to **true** by default (`runtime/globals.hpp:135`), and
so does the 27 binary (`PrintFlagsFinal` shows `true {default}`). JDK 27 also removed
`-XX:-UseCompressedClassPointers`: *"Ignoring option UseCompressedClassPointers; support was
removed in 27.0"*.

### Experiment: bytes per object

No JOL in the VM, so I measured it by hand: allocate 1,000,000 objects of each kind into an
array, run `System.gc()` 3 times before and after with `-XX:+UseSerialGC`, and divide the
used-heap difference by 1,000,000 (the array of references is allocated before the first
measurement).

| Object | JDK 27 compact (default) | JDK 27 `-XX:-UseCompactObjectHeaders` | JDK 17 default | JDK 17 `-XX:-UseCompressedClassPointers` |
|---|---|---|---|---|
| `new Object()` | **8** | 16 | 16 | 16 |
| class with one `int` | 16 | 16 | 16 | 24 |
| class with one `long` | **16** | 24 | 24 | 24 |
| class with three `int`s | 24 | 24 | 24 | n/a |
| `new byte[0]` | 16 | 16 | 16 | n/a |
| `new byte[4]` | **16** | 24 | 24 | n/a |

The arithmetic: a legacy header is 8 (mark) + 4 (narrow klass) = 12 bytes; a compact header is 8.
Objects are 8-byte aligned. An empty object goes from 16 to 8 bytes, half the size. An object with
one `long` goes from 24 to 16, because the long no longer fits in the 4-byte gap after a 12-byte
header and had to start at 16. One `int` gains nothing: 12 + 4 = 16 and 8 + 4 = 12 → 16. Arrays
also save 4 bytes (the length now starts at offset 8), so `byte[4]` becomes 16 bytes.

```mermaid
xychart-beta
    title "Bytes/object, JDK 27 (C = compact, L = legacy header)"
    x-axis ["Object C", "Object L", "1 int C", "1 int L", "1 long C", "1 long L", "3 ints C", "3 ints L", "byte4 C", "byte4 L"]
    y-axis "bytes" 0 --> 28
    bar [8, 16, 16, 16, 16, 24, 24, 24, 16, 24]
```

## 5. Safepoints and handshakes

Some VM operations need every Java thread stopped at a known place: a stop-the-world GC phase,
throwing away code, a full thread dump. A **safepoint** is such a place. At a safepoint each
frame's live references are listed in an **oop map**, so the GC can find and update them.

How threads are stopped is described in `SafepointSynchronize::arm_safepoint`
(`runtime/safepoint.cpp:277-300`):

```
//  1. Running interpreted
//     When executing branching/returning byte codes interpreter
//     checks if the poll is armed, if so blocks in SS::block().
//  2. Running in native code
//     When returning from the native code, a Java thread must check
//     the safepoint _state to see if we must block.
//  3. Running compiled Code
//     Compiled code reads the local polling page that
//     is set to fault if we are trying to get to a safepoint.
```

Each thread has its own **poll word** (`_poll_word_armed_value` / `_poll_page_armed_value`,
`runtime/safepointMechanism.hpp:40-44`). Compiled code tests it at method returns and on loop
back-edges. `begin()` (`safepoint.cpp:334`) arms all threads and then waits in
`synchronize_threads` (`:191`) until each one has blocked or is in native code. `end()` (`:473`)
disarms them.

A **handshake** (`runtime/handshake.hpp`) uses the same per-thread poll for a single thread:
*"A handshake closure is a callback that is executed for a JavaThread while it is in a
safepoint/handshake-safe state"* (`:41-45`). Stack walking for one thread, biased-lock revocation
in the past, and many JVMTI operations use handshakes instead of stopping every thread.

```mermaid
sequenceDiagram
    participant VM as VMThread
    participant T1 as Java thread in C2 loop
    participant T2 as Java thread in native code
    VM->>VM: begin(), take Threads_lock
    VM->>T1: arm poll word
    VM->>T2: arm poll word
    Note over T2: in native, counts as safe already
    T1->>T1: next loop back-edge polls, sees armed
    T1->>VM: block in SafepointSynchronize::block
    Note over VM: all threads safe, run the VM operation (GC, deopt)
    VM->>T1: end(), disarm, wake up
    T2->>T2: returns from native, checks state, continues
```

### Experiment: `-Xlog:safepoint` and time-to-safepoint

A 6-second loop that builds and hashes strings, with `-Xlog:safepoint`: **335 safepoints**, almost
all `G1CollectForAllocation` (333). The other two came from my `jcmd Thread.print`
(`PrintThreads`, `FindDeadlocks`). Median "Reaching safepoint" was **3 µs**, median "At safepoint"
161 µs, total 75.5 ms. One line:

```
Safepoint "G1CollectForAllocation", Time since last: 31837318 ns, Reaching safepoint: 2429 ns,
At safepoint: 282983 ns, Leaving safepoint: 953 ns, Total: 286365 ns, Threads: 0 runnable, 10 total
```

Then the classic problem: a long **counted loop** (`for (int i = 0; i < n; i++)`) in C2 code. To
make such loops fast, C2 could leave out the poll, and a GC would then wait for the whole loop. C2
today *strip-mines* the loop into an inner loop of `LoopStripMiningIter=1000` iterations with a
poll outside it. My test runs `spin(1_500_000_000)` in one thread while `main` calls `System.gc()`
3 times:

| Flags | "Reaching safepoint" for the 3 `System.gc()` calls | `System.gc()` wall time |
|---|---|---|
| default (strip mining, poll every 1,000 iterations) | 0.10, 0.58, 5.1 ms | 4.0–8.9 ms |
| `-XX:-UseCountedLoopSafepoints` | **2,685, 2,645, 3,540 ms** | 2.65–3.55 s |

Without the poll, the GC waited for the loop to finish its 1.5 billion iterations. The same issue
existed in Go before 1.14 ([09-go-runtime.md](09-go-runtime.md), "a tight loop with no function
calls"). Go solved it with asynchronous preemption by signal. HotSpot solved it with polls that
the compiler places cheaply.

### Experiment: `jcmd <pid> Compiler.codecache`

On the same running program, after 4 seconds:

```
CodeHeap 'non-profiled nmethods': size=120036Kb used=15Kb max_used=15Kb free=120020Kb
 blobs=17, nmethods=17, adapters=0, full_count=0
CodeHeap 'profiled nmethods': size=120036Kb used=19Kb max_used=19Kb free=120016Kb
 blobs=18, nmethods=18, adapters=0, full_count=0
CodeHeap 'non-nmethods': size=5692Kb used=1282Kb max_used=1297Kb free=4410Kb
 blobs=299, nmethods=0, adapters=206, full_count=0
CodeCache: size=245764Kb, used=1316Kb, max_used=1331Kb, free=244446Kb
 total blobs=334, nmethods=35, adapters=206, full_count=0
```

The code cache is split into three segments (`SegmentedCodeCache=true`): tier 2/3 code
("profiled"), tier 1/4 code ("non-profiled"), and VM stubs (the interpreter's 101 KB, adapters
between interpreted and compiled calling conventions). 35 compiled methods use only 34 KB of a
240 MB reservation. The space is reserved virtual memory, committed only as it is used.
`Compiler.codecache` did not need a safepoint (none appears in the log at that time);
`Thread.print` did.

## 6. G1: regions, remembered sets, SATB

**G1** ("garbage first", the default collector) splits the heap into equal **regions**: 1 MB each
for my 256 MB heap (`Heap Region Size: 1M` from `-Xlog:gc+init`; `G1HeapRegion::GrainBytes`,
`gc/g1/g1HeapRegion.hpp:302`). Each region has a type (`gc/g1/g1HeapRegionType.hpp`): free, eden,
survivor, humongous (objects larger than half a region), or old. Young collections **copy** live
objects out of eden and survivor regions in a stop-the-world pause. A concurrent mark finds which
old regions are mostly garbage, and later "mixed" collections copy those too, emptiest first.
That is the "garbage first" in the name.

To collect a few regions without scanning the whole heap, G1 needs to know who points *into*
them. Each region has a **remembered set** (`G1HeapRegionRemSet`), stored as card sets with
several container types that coarsen as they fill: inline pointer, array of cards, bitmap, "howl",
full (`gc/g1/g1CardSet.hpp:90-108`). A card is 512 bytes of heap (`CardTable entry size: 512`).

Two barriers (code that the JIT adds to every reference store):

- **Post-write barrier**: dirty the card of the stored-to field when a store makes a cross-region
  pointer. The source has a newer design than older articles describe, with **two card tables**
  (`gc/g1/g1BarrierSet.hpp:38-55`): the mutator dirties one while refinement threads process the
  other, and G1 swaps them when there are too many dirty cards. *"This separation ... removes the
  need for any fine-grained (per mutator write) synchronization between them, keeping the write
  barrier simple."*
- **Pre-write barrier, SATB** ("snapshot at the beginning"): during concurrent marking, the *old*
  value of a reference field is pushed to a thread-local queue before it is overwritten
  (`G1BarrierSet::enqueue`, `gc/g1/g1BarrierSet.inline.hpp:50-59`: `if (!queue_set.is_active())
  return;` then load the old value and enqueue it). So everything reachable when marking started
  gets marked. This is the "deletion" half of Go's hybrid barrier; Go adds an "insertion" half
  ([09-go-runtime.md](09-go-runtime.md), "The write barrier").

```mermaid
flowchart TD
    store["Java code: obj.f = v"] --> pre{"marking active?"}
    pre -- "yes" --> satb["SATB pre-barrier<br/>push OLD value of obj.f<br/>to thread-local queue"]
    pre -- "no" --> write["write the field"]
    satb --> write
    write --> cross{"v in another region<br/>and not null?"}
    cross -- "yes" --> card["post-barrier: dirty card<br/>in the mutator card table"]
    cross -- "no" --> done["done"]
    card --> refine["refinement threads, later:<br/>swap tables, scan dirty cards,<br/>add them to the target region's remembered set"]
    refine --> pause["young or mixed pause:<br/>roots + remembered sets give<br/>all pointers into the collection set"]
```

## 7. ZGC: colored pointers, load barriers, concurrent relocation, generations

**ZGC** does almost all of its work, including **moving objects**, while the application runs.
Pauses do not grow with the heap size. It has been generational only since JDK 24 (JEP 490, from the docs; consistent with this:
`PrintFlagsFinal` on 27 has no `ZGenerational` flag). The source has `ZGenerationYoung` and `ZGenerationOld` (`gc/z/zGeneration.hpp:189`, `:268`).
Pages are multiples of a 2 MB granule (`ZGranuleSizeShift = 21`, `gc/z/zGlobals.hpp:35`).

The core idea is the **colored pointer**: every reference stored in the heap carries metadata bits
in its low 16 bits. The layout is in `gc/z/zAddress.hpp:53-73`:

```
// RRRRMMmmFFrr0000
// ****               : Used by load barrier
// **********         : Used by mark barrier
// ************       : Used by store barrier
...
// |     rr      | Remembered bits   | Remembered[0, 1]         |
// |     FF      | Finalizable bits  | Finalizable[0, 1]        |
// |     mm      | Marked young bits | MarkedYoung[0, 1]        |
// |     MM      | Marked old bits   | MarkedOld[0, 1]          |
// |    RRRR     | Remapped bits     | Remapped[00, 01, 10, 11] |
```

At each GC phase change, the set of "good" colors changes. Every reference that the application
**loads** from the heap goes through a **load barrier**: if the pointer's color is bad, take a slow
path. The slow path may mark the object, or, if the object is in a page being relocated, copy it
(or look up where another thread already copied it) and return the new address. Then it
**self-heals**: it writes the good pointer back into the field, so the next load takes the fast
path. In the source: `ZBarrier::load_barrier_on_oop_field_preloaded`
(`gc/z/zBarrier.inline.hpp:461`) calls `barrier(is_load_good_or_null_fast_path, ...)`, and the slow
path calls `relocate_or_remap` (`:303`). The fast path on x86 is two instructions: a `testl` of the
pointer against `ZPointerLoadBadMask` and a branch, then `shrq` to remove the color
(`cpu/x86/gc/z/zBarrierSetAssembler_x86.cpp:683` and `:705`). The comment at `zAddress.hpp:90-92`
explains that the bit layout was chosen so that *"the good bit check and unmasking"* combine into
*"a single speculative shift instruction"*.

Stores use a **store barrier** (with a buffer, `zStoreBarrierBuffer.hpp`). It keeps the young
generation's remembered set: old-to-young pointers are found through the "remembered" bits.

```mermaid
flowchart TD
    load["Java code: x = obj.f"] --> test{"testl pointer, LoadBadMask<br/>color bits good or null?"}
    test -- "yes, fast path" --> shift["shrq: strip the color<br/>use the address"]
    test -- "no, slow path" --> slow{"object's page in the<br/>relocation set?"}
    slow -- "yes" --> fwd{"already copied?<br/>look in ZForwarding table"}
    fwd -- "yes" --> newaddr["take the new address"]
    fwd -- "no" --> copy["copy the object now<br/>(this thread helps the GC)"]
    copy --> newaddr
    slow -- "no" --> remap["just recolor<br/>(mark if marking)"]
    newaddr --> heal["self-heal: CAS the good<br/>pointer back into obj.f"]
    remap --> heal
    heal --> shift
```

### Experiment: G1 vs ZGC on an allocation-heavy program

`Alloc`: 30 million allocations of a record plus a `byte[16..79]`. One in 8 is kept in a
300,000-slot array (random slot), so the live set is about 300,000 records with their arrays.
`-Xmx256m`, 1 CPU. I took pause numbers from `-Xlog:safepoint`, since it reports G1 and ZGC the
same way, and `-Xlog:gc` / `gc+phases` for detail.

| | G1 | ZGC (generational) |
|---|---|---|
| program time (run 1 / run 2) | **1.33 s** / 3.26 s | **4.40 s** / 8.90 s |
| safepoints | 37 | 62 |
| sum of pause time (run 1) | **713.5 ms** | **23.6 ms** |
| median pause | 22.9 ms | 0.07 ms |
| longest pause | 84.6 ms (`Pause Young`) | 18.3 ms, of which 18.25 ms was *reaching* the safepoint |
| ZGC's own phase pauses (`Pause Mark Start`, `Mark End`, `Relocate Start`) | n/a | 62 pauses, **0.85 ms in total**, max 0.052 ms |
| allocation stalls (thread waits for GC to free memory) | n/a | **127 stalls, 2,139 ms in total**, max 155 ms |
| max RSS | 303 MB | 328 MB |

Run 2 was slower overall because other workloads were busy, but the ratios held (G1 1,735 ms of
pauses, ZGC 48.7 ms of safepoints).

Sample lines:

```
G1:  GC(5) Pause Young (Normal) (G1 Evacuation Pause) 20M->7M(30M) 5.886ms
ZGC: GC(5) y: Pause Mark Start 0.012ms
     GC(5) y: Concurrent Mark 165.300ms
     GC(5) y: Pause Mark End 0.017ms
     GC(5) y: Pause Relocate Start 0.011ms
     GC(5) y: Concurrent Relocate 95.951ms
     Allocation Stall (main) 35.207ms
```

```mermaid
xychart-beta
    title "G1 vs ZGC, run 1: run time, pauses, stalls (ms)"
    x-axis ["time G1", "time ZGC", "pauses G1", "pauses ZGC", "stalls G1", "stalls ZGC"]
    y-axis "milliseconds" 0 --> 4500
    bar [1330, 4400, 714, 24, 0, 2139]
```

What this shows: ZGC's pauses really are tiny, 10–50 µs each. But ZGC is a *concurrent* collector,
and on **one CPU** "concurrent" means "competes with the application for the same core". The
program ran about 3× slower. The main thread spent 2.1 s in **allocation stalls**: the heap filled
before a concurrent cycle could free memory (`246M(96%)->...` in the log), so the thread waited.
The pause got shorter; the latency moved into the stalls. ZGC is built for many cores and heap
headroom. G1 does more work per pause but wins on total throughput here. This is one small test
on a starved machine, not a general ranking. Go makes the same trade-off with its pacer
([09-go-runtime.md](09-go-runtime.md), section 4), but Go never moves objects, so it needs no
load barrier at all.

## 8. Virtual threads: continuations on carrier threads

A **virtual thread** (JDK 21, Project Loom) is a `java.lang.Thread` that is not an OS thread. It
is a **continuation** (`jdk.internal.vm.Continuation`) run by a small pool of OS **carrier**
threads. The default scheduler is a `ForkJoinPool` (`VirtualThread.java:65`, `DEFAULT_SCHEDULER`)
with `parallelism = availableProcessors()` (`:1339`). Running a virtual thread is called
**mounting** it (`mount()`, `:492`: `setCarrierThread(carrier)`). When it blocks (sleep, socket
read, `LockSupport.park`, and, per JEP 491 in JDK 24, also `synchronized`), it calls
`yieldContinuation()` → `Continuation.yield(VTHREAD_SCOPE)` (`:546-549`), and the carrier picks up
another one.

The VM side is `runtime/continuationFreezeThaw.cpp`. **Freeze** copies the virtual thread's frames
from the carrier's stack into a heap object, a **stack chunk** (`stackChunkOop`, a GC-managed
object of class `InstanceStackChunkKlass`). **Thaw** copies them back, *lazily*: only the top few
frames are thawed, and a "return barrier" thaws more when the code returns into them
(`prepare_thaw_internal`, `thaw_internal` at `:223-224`). So a blocked virtual thread is just an
ordinary heap object. Go does it differently: each goroutine keeps its own growable stack and
the scheduler switches stack pointers ([09-go-runtime.md](09-go-runtime.md), section 2).

```mermaid
flowchart TD
    vt["Virtual thread = Thread object + Continuation"] --> sched["ForkJoinPool scheduler<br/>parallelism = CPU count"]
    sched --> mount["mount on a carrier OS thread<br/>thaw top frames from stack chunk"]
    mount --> run["run Java code on the carrier's stack"]
    run --> blk{"blocks?<br/>sleep, I/O, park, lock"}
    blk -- "no, returns" --> fin["virtual thread ends"]
    blk -- "yes" --> freeze["freeze: copy frames into a<br/>heap stack chunk, yield"]
    freeze --> park["parked: only heap objects<br/>carrier is free for others"]
    park -- "timer or I/O ready:<br/>resubmit to scheduler" --> sched
```

### Experiment: 100,000 sleeping virtual threads vs platform threads

Each thread does `latch.countDown(); Thread.sleep(2000)`. I read `VmRSS` and `Threads` from
`/proc/self/status` once all threads have started.

| Run | Start time (all started) | RSS while sleeping (baseline 39 MB) | OS threads | Total wall |
|---|---|---|---|---|
| 100,000 virtual | 696 ms (7 µs each) | 176.6 MB → **about 1.4 KB per thread** | 22 | 3.43 s |
| 4,000 virtual | 75 ms | 55.8 MB | 22 | 2.13 s |
| 2,000 virtual | 62 ms | 53.5 MB | 22 | 2.12 s |
| 2,000 platform | 173 ms (87 µs each) | 74.8 MB → **about 17.9 KB per thread** | 2,019 | 2.50 s |
| 4,000 platform | **failed** at thread 2,353 | | | |

- The 4,000-platform run died with `pthread_create failed (EAGAIN)` and
  `OutOfMemoryError: unable to create native thread`. The limit was not memory: it was
  `ulimit -u` = 7,910 processes+threads for my user, shared with the other workloads.
  100,000 platform threads were never possible on this VM. That limit is the point of virtual
  threads.
- 100,000 virtual threads needed only 5 more OS threads than the JVM's baseline 17 (the carrier
  plus scheduler/timer helpers; I did not identify each one). The heap in use
  was 120 MB (measured without a GC first, so it includes some garbage). Go's parked goroutine was
  about 2.7 KB in [09-go-runtime.md](09-go-runtime.md). Here a sleeping virtual thread costs about
  1.4 KB of RSS, but the units differ (RSS growth here, `Sys` there), so treat the comparison as
  rough.
- A platform thread reserves a 1 MB stack (`stacksize: 1024k` in the error message), but RSS grew
  only about 18 KB per thread, because untouched stack pages are never committed. Peak RSS for the
  2,000-platform run was 231 MB, as reported by `/usr/bin/time` at exit. I did not find out why the
  peak is so much higher than the 75 MB seen while the threads slept.

## Things that make HotSpot special

- **It generates its interpreter.** 280 codelets, 101 KB of machine code made at start-up, with
  top-of-stack caching. The interpreter is also the first profiler and the place deoptimized code
  falls back to.
- **Five tiers, two compilers, one policy.** Thresholds scale with compile-queue length, there is a
  level-2 detour when C2 is busy, and OSR enters compiled loops in the middle. Measured: 8.2–9.0 ns
  per iteration interpreted, about 0.8 ns compiled, and about 2 ns in the level-3 profiling code.
- **Speculation with a counted way back.** Uncommon traps carry a reason and an action. The MDO
  records traps per bci, so a recompile knows which bets failed. Measured: 5 `class_check` traps
  at bci 27, over `PerBytecodeTrapLimit=4`, recompiled 3 ms later.
- **An 8-byte object header.** Compact headers (on by default in 27 and 28) put a 22-bit klass id
  into the mark word. Locking moved to a per-thread lock stack and a monitor table, which freed
  those bits. Measured: `new Object()` 16 → 8 bytes, an object with one long 24 → 16 bytes.
- **Safepoint polls placed by the compiler.** Per-thread poll words and loop strip mining keep the
  time to reach a safepoint in microseconds. Measured: 3 µs median; 2.6–3.5 s with
  `-UseCountedLoopSafepoints`.
- **Two moving collectors with opposite trade-offs.** G1 uses regions, remembered sets, a SATB
  pre-barrier and now two card tables. ZGC uses colored pointers and a self-healing load barrier
  so it can relocate objects concurrently. Measured on 1 CPU: ZGC 0.85 ms of GC phase pauses vs
  G1's 713 ms, but 3× the run time and 2.1 s of allocation stalls.
- **Threads as heap objects.** Virtual threads freeze their frames into GC-managed stack chunks
  and thaw them lazily. Measured: 100,000 sleeping in 177 MB RSS, where this VM could not create
  even 2,400 OS threads.

## Where to start reading

1. `compiler/compilationPolicy.hpp:105-230`: the tiered policy explained in prose. Then
   `compilationPolicy.cpp`: `call_event` (`:1522`), `loop_event` (`:1543`), `common` (`:1378`).
2. `interpreter/templateTable.cpp:218` (the `def(...)` table), then one template in
   `cpu/x86/templateTable_x86.cpp` (`iop2` `:1342`, `invokevirtual` `:3515`).
3. `runtime/deoptimization.hpp:77-133` (reasons and actions), `deoptimization.cpp:1844`
   (`uncommon_trap_inner`) and `:2040-2160` (what each action does).
4. `opto/node.hpp:248` (the sea-of-nodes idea), then `opto/compile.cpp:3097` (`Compile::Optimize`).
5. `oops/markWord.hpp:36-86`, `oops/oop.hpp:47-110`, `runtime/lockStack.hpp`.
6. `runtime/safepoint.cpp:277-400` and `runtime/handshake.hpp:41-82`.
7. `gc/g1/g1BarrierSet.hpp:38-66`, `g1BarrierSet.inline.hpp`, `g1CardSet.hpp`.
8. `gc/z/zAddress.hpp:48-130` (the color table), `zBarrier.inline.hpp:299-470`, and
   `cpu/x86/gc/z/zBarrierSetAssembler_x86.cpp:670-710`.
9. `java/lang/VirtualThread.java` (`mount`, `yieldContinuation`, `createDefaultScheduler`) and
   `runtime/continuationFreezeThaw.cpp`.
10. Try it (any JDK 21+; these are the flags I used on 27):
    ```bash
    java -XX:+PrintCompilation Hot                         # tier transitions, OSR (%), "made not entrant"
    java -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining Hot
    java -Xlog:deoptimization=debug Hot                    # reason + action + bci of each trap
    java -XX:+UnlockDiagnosticVMOptions -XX:+PrintInterpreter -version | head -12
    java -Xmx256m -Xlog:gc -Xlog:safepoint Alloc           # then again with -XX:+UseZGC -Xlog:gc,gc+phases
    java -XX:-UseCompactObjectHeaders ...                  # compare object sizes
    jcmd <pid> Compiler.codecache ; jcmd <pid> Thread.print
    java -XX:+PrintFlagsFinal -version | grep -E 'Tier|CompactObject|LoopStrip'
    ```

---

[← 28. CPython](28-cpython.md) · [Index](README.md) · [30. BEAM →](30-beam.md)

# WebAssembly and Wasmtime: a sandbox made of types, guard pages and a fast compiler

Source read: `bytecodealliance/wasmtime` at `3cfc2d6` (2026-11-03), a blobless sparse clone of
`crates/wasmtime/src/runtime`, `crates/cranelift`, `cranelift/codegen`, `winch`, `crates/wasi`,
`crates/environ`, `crates/cli-flags` and `docs/`. The workspace version in `Cargo.toml` is
**51.0.0-dev**.
Experiments: the prebuilt **wasmtime 50.0.1** CLI (`c307ec81d 2026-10-29`) and **wasm-tools 1.263.0**
from the GitHub releases. Their sha256 sums matched the digests GitHub publishes for the assets
(`685466…98a5` and `21c036…5431`). I also used the Python **`wasmtime` 50.0.1** wheel in a venv
(sha256 `cc14c3a1…dac4`), which embeds the same runtime through its C API, plus **Node 26.12.1**
(V8 14.6.202.34) and **gcc 12.2** `-O2`. I wrote every small module by hand in WAT. As a real-world
module I used `sqlite3.wasm` (879,084 bytes) from the npm package `@sqlite.org/sqlite-wasm`
3.54.1-build1. The binary (50.0.1) is one release behind the source (51-dev). Where that could
matter I say so.
The test machine is a VM: **1 vCPU** shared with other workloads, ~2 GB RAM, Linux 6.1. Its speed
changed by about 2× between minutes (native C ran the same loop in 0.30 s and in 0.70 s). So every
comparison below comes from runs **interleaved in one script**, and I report the best of N.

## What it is

**WebAssembly (Wasm)** is a portable binary instruction format: a small, typed virtual machine
that compilers (Rust, C, C++, Go, Zig…) can target. A `.wasm` file is like a `.o` file for a
CPU that does not exist. A runtime translates it to real machine code for x86-64 or ARM64.

Wasm's real selling point is **isolation**. A Wasm module can only:

- read and write its own **linear memory** (one flat byte array, starting at address 0);
- call its own functions, and the functions the host chose to give it as **imports**.

It cannot form a pointer to the host's memory, jump to an arbitrary address, make a system
call, or open a file unless the host gives it a function that does that. So you can run code
you don't trust **inside your own process**, with function-call overhead, and no process,
container or VM around it.

**Wasmtime** is the Bytecode Alliance's standalone Wasm runtime, written in Rust. It is used
as a library for server-side plugins and edge functions, where a fresh instance per request is
the common pattern (that usage is from public descriptions, not from the code). It has:

- **Cranelift**, an optimizing compiler, and **Winch**, a fast baseline compiler;
- an instance allocator that can create a fresh sandbox in **a few microseconds**;
- **fuel** and **epoch** mechanisms to stop runaway guest code;
- **WASI** (a capability-based system interface) and the **component model** (typed
  interfaces between modules, described in WIT).

Analogy: [15-containers.md](15-containers.md) builds walls *around a process* (namespaces,
gVisor's user-space kernel, Firecracker's VM). Wasm builds walls *inside the code itself*: the
compiled program is unable to reach outside its sandbox, so the process can hold thousands of
sandboxes next to each other.

```mermaid
flowchart TD
    wasm[".wasm bytes<br/>(or .wat text)"] --> parse["wasmparser: parse + validate,<br/>one pass, per function"]
    parse --> env["wasmtime-environ<br/>Module: types, imports, exports,<br/>memory plans, VMContext offsets"]
    parse --> comp{"compiler"}
    comp -- "default" --> cl["Cranelift<br/>CLIF, e-graph, ISLE, regalloc2"]
    comp -- "-C compiler=winch" --> wi["Winch<br/>single pass, no IR"]
    cl --> obj["ELF object in memory<br/>(.cwasm when saved)"]
    wi --> obj
    obj --> mod["wasmtime::Module<br/>compiled once per Engine"]
    mod --> inst["Instance in a Store<br/>VMContext + linear memory + tables"]
    host["host: Linker, imports,<br/>WASI, fuel, epochs"] --> inst
```

| Concept | What it is | Lifetime |
|---|---|---|
| `Engine` | Global config + compiler + the type registry | process |
| `Module` | Validated, compiled code + metadata, shareable across threads | as long as you keep it |
| `Store<T>` | Owns all instances, memories, tables and host state `T` of one "world" | one request / one tenant |
| `Instance` | One instantiation of a module: its `VMContext`, memory, tables, globals | same as its Store |
| `Linker` | Name → host function map used to satisfy imports | reusable |

## 1. The module format: sections, a typed stack machine, one-pass validation

A module is a magic number, a version, and a list of **sections**, each `id, size, payload`.
All integers are LEB128-encoded. Here is the smallest useful module:

```wat
(module
  (func (export "add") (param i32 i32) (result i32)
    local.get 0
    local.get 1
    i32.add))
```

`wasm-tools parse` turns it into **41 bytes**:

```
00000000: 0061 736d 0100 0000 0107 0160 027f 7f01  .asm.......`....
00000010: 7f03 0201 0007 0701 0361 6464 0000 0a09  .........add....
00000020: 0107 0020 0020 016a 0b                   ... . .j.
```

`wasm-tools dump add.wasm` decodes it:

```
  0x0 | 00 61 73 6d | version 1 (Module)
      | 01 00 00 00
  0x8 | 01 07       | type section
  0xa | 01          | 1 count
  0xb | 60 02 7f 7f | [type 0] (func (param i32 i32) (result i32))
      | 01 7f
 0x11 | 03 02       | func section
 0x13 | 01          | 1 count
 0x14 | 00          | [func 0] type 0
 0x15 | 07 07       | export section
 0x18 | 03 61 64 64 | export Export { name: "add", kind: Func, index: 0 }
      | 00 00
 0x1e | 0a 09       | code section
 0x21 | 07          | size of function
 0x22 | 00          | 0 local blocks
 0x23 | 20 00       | local_get local_index:0
 0x25 | 20 01       | local_get local_index:1
 0x27 | 6a          | i32_add
 0x28 | 0b          | end
```

| Byte(s) | Meaning |
|---|---|
| `00 61 73 6d` `01 00 00 00` | magic `\0asm`, version 1 |
| section `01` type | `60` = func type, `02 7f 7f` = two `i32` params, `01 7f` = one `i32` result |
| section `03` function | function 0 has type 0 (signatures and bodies are stored apart) |
| section `07` export | name `add`, kind `00` = function, index 0 |
| section `0a` code | body size 7, 0 local groups, `20 00` `20 01` `6a` `0b` |

Other section ids in a real module: import (2), table (4), memory (5), global (6), start (8),
element (9, fills tables), data (11, fills memory), data count (12), plus custom sections (0)
for names and DWARF. `wasm-tools objdump` on `sqlite3.wasm` shows what matters in a real
binary: 94 types, 36 imports (`wasi_snapshot_preview1.fd_write`, …, and `env.memory`), **2,699
functions**, 267 exports, a 637-entry `funcref` table, a **769,401-byte code section** and
97,149 bytes of data in 428 segments.

### Structured control flow and typing

The bytecode is a **stack machine**, like JVM bytecode ([29-jvm-hotspot.md](29-jvm-hotspot.md)),
but with two big differences:

1. **No arbitrary jumps.** There is no `goto`. Control flow is `block`, `loop`, `if/else`,
   `br N` (break out to the N-th enclosing label) and `br_table`. A `br` to a `loop` jumps to
   its start, and a `br` to a `block` jumps to its end. Every program's control-flow graph is
   therefore reducible and known from the nesting.
2. **Every instruction has a fixed type signature**, and every block declares its input and
   output types. The validator only needs to track an abstract **stack of types**, and every
   join point has known types. So validation is a single forward pass with no fixpoint, much
   simpler than the JVM verifier's dataflow analysis (which later got StackMapTable frames for
   exactly this reason).

Wasmtime does not validate in a separate pass. While it translates a function to CLIF, it
calls the validator for every operator: `validator.op(pos, &op)?` in
`crates/cranelift/src/translate/func_translator.rs:394`. Module-level sections are validated
as they are parsed (`self.validator.type_section(&types)?`,
`crates/environ/src/compile/module_environ.rs:502`). Function bodies come in as
`Payload::CodeSectionEntry` (`:839`) and can be validated and compiled in parallel.

**Experiment.** Add an `i64` param to an `i32.add`:

```
$ wasm-tools validate bad.wasm
error: func 0 failed to validate
    0: type mismatch: expected i32, found i64 (at offset 0x24)
$ wasmtime compile bad.wasm
Error: failed to compile: wasm[0]::function[0]
    0: WebAssembly translation error
    1: Invalid input WebAssembly code at offset 36: type mismatch: expected i32, found i64
```

Both point at the same byte (0x24 = 36): the error came out of the translation loop itself.

## 2. The sandbox: linear memory, guard pages, typed indirect calls

### Linear memory and the 4 GiB trick

A 32-bit Wasm memory access is `base + zero_extend(index32) + offset`, where `offset` is a
32-bit constant in the instruction. So the effective address is below 2³² + 2³². If the runtime
**reserves 4 GiB of virtual address space** for the memory, plus a **guard region** after it,
and maps only the pages the module actually has as readable/writable, then *any* `index32`
lands either in valid memory or in `PROT_NONE` pages. Out-of-bounds accesses become page faults,
and the compiler can drop the explicit `if (index > bound) trap` on every load and store.

The defaults for 64-bit hosts are in `crates/environ/src/tunables.rs:336-337`:

```rust
            // A 32MiB default guard size is then allocated so we can remove
            // explicit bounds checks if any static offset is less than this
            // value. SpiderMonkey found, for example, that in a large corpus of
            // wasm modules 20MiB was the maximum offset so this is the
            // power-of-two-rounded up from that and matches SpiderMonkey.
            memory_reservation: 1 << 32,
            memory_guard_size: 32 << 20,
```

The condition for removing a check is in `crates/environ/src/types.rs:2436`
(`can_elide_bounds_check`: virtual memory usable, `i32` index, and
`reservation + guard_size >= 1 << 32`). It is applied per access in
`crates/cranelift/src/bounds_checks.rs:299`:

```rust
    if can_elide_bounds_check
        && u64::from(u32::MAX) <= memory_reservation + memory_guard_size - offset_and_size
```

That is: if every possible `index` is either in bounds or inside the guard region, then emit
just the address computation. Otherwise the file has a ladder of cheaper and costlier cases
(constant index, static heap size, a full dynamic check).

Note: `docs/contributing-architecture.md:388` still describes an "8GiB virtual memory
reservation -- 2GiB unmapped before linear memory, 4GiB for linear memory itself … and 2GiB
unmapped afterwards". The code (and my measurement below) uses 32 MiB guards, so that doc
paragraph is out of date.

```mermaid
flowchart LR
    g1["guard before<br/>32 MiB PROT_NONE<br/>(defense in depth)"] --- p0["64 KiB rw<br/>wasm page 0<br/>(first 4 KiB: CoW image)"]
    p0 --- rest["4 GiB minus 64 KiB<br/>PROT_NONE<br/>grows by mprotect"]
    rest --- g2["guard after<br/>32 MiB PROT_NONE<br/>covers static offsets"]
```

**Experiment: the reservation of one instance.** A module with `(memory 1)`, a 5-byte data
segment and an infinite loop, run under the CLI; then `/proc/PID/maps` (sizes computed with awk):

```
7f2818000000-7f281a000000 ---p     32.000 MiB
7f281a000000-7f281a001000 rw-p      0.004 MiB /memfd:wasm-memory-image
7f281a001000-7f281a010000 rw-p      0.059 MiB
7f281a010000-7f291c000000 ---p   4127.938 MiB
VmSize:	 4446936 kB
VmRSS:	   15256 kB
```

That is 32 MiB guard + 64 KiB of real memory + (4 GiB − 64 KiB + 32 MiB) guard/growth space =
**4,160 MiB of address space for a 64 KiB memory**, while the whole process is 15 MiB resident.
The first 4 KiB is mapped from a **memfd** that holds the data segment, so it is copy-on-write
(section 5). With `-O memory-reservation=65536,memory-guard-size=65536` the same run had
VmSize **254,716 kB**: the memory is then a 64 KiB guard, the 64 KiB page, and a 64 KiB guard.

In the Python embedding, 100 live instances took VmSize from 40 MiB to **416,106 MiB (406 GiB)**
with RSS still at **23 MiB**: 4,160 MiB each, as above. Virtual address space on x86-64 is
128 TiB per process, so the limit is about 30,000 such memories per process. That is one reason
the pooling allocator exists.

### What the compiler emits

```wat
(func (export "inc") (param $p i32)
  (i32.store offset=8 (local.get $p)
    (i32.add (i32.load offset=8 (local.get $p)) (i32.const 1))))
```

`wasmtime compile mem.wat` and `objdump -d` on the `.cwasm` (an ELF relocatable object):

```
<wasm[0]::function[0]>:              default: 4 GiB + 32 MiB guard
   push   %rbp
   mov    %rsp,%rbp
   mov    0x38(%rdi),%rsi            ; memory base from VMContext
   mov    %edx,%edi                  ; zero-extend the i32 index
   lea    (%rsi,%rdi,1),%r8          ; (unused leftover)
   addl   $0x1,0x8(%rsi,%rdi,1)      ; load + add + store in ONE instruction, no check
   mov    %rbp,%rsp
   pop    %rbp
   ret
```

The load, the add and the store became a single read-modify-write `addl` with the `offset=8`
folded into the addressing mode. Compiled with a 64 KiB reservation and no guard, the same
function gets a real check:

```
   mov    0x40(%rdi),%r8             ; current memory length
   mov    0x38(%rdi),%r10            ; memory base
   mov    %edx,%r11d
   sub    $0xc,%r8                   ; length - (offset 8 + size 4)
   xor    %rax,%rax
   lea    0x8(%r10,%r11,1),%r9       ; the address
   cmp    %r8,%r11
   cmova  %rax,%r9                   ; out of bounds -> address becomes 0 (null)
   addl   $0x1,(%r9)                 ; ... which then faults
```

Even here there is no branch. An out-of-bounds index is turned into a **null pointer with a
conditional move**, and the access to address 0 faults. A `cmov` is not predicted, so a CPU
speculating past the check cannot read out of bounds either. This is the Spectre v1
mitigation: `bounds_checks.rs:179` emits a `select_spectre_guard`, an instruction that
"prohibits all speculation on the controlling value" (`cranelift/codegen/src/opts/spectre.isle`).

### Traps are signals

Both paths end in a hardware fault. Wasmtime installs handlers for `SIGSEGV`, `SIGILL`, `SIGFPE`
(x86 division by zero) and `SIGBUS` (`crates/wasmtime/src/runtime/vm/sys/unix/signals.rs:74-87`).
`trap_handler` (`:131`) checks whether the faulting PC belongs to JIT code it knows. If yes, it
looks up the **trap code** for that PC (out of bounds, unreachable, …) and resumes at the entry
trampoline's handler. If not, it passes the signal on to the previous handler, so real host bugs
still crash.

```mermaid
sequenceDiagram
    participant H as Host (Rust)
    participant T as Entry trampoline
    participant W as Wasm code
    participant K as Linux kernel
    participant S as trap_handler
    H->>T: call export "store"
    T->>T: record frame pointer, SP, handler address
    T->>W: call wasm function
    W->>K: mov to base + index (guard page)
    K->>S: SIGSEGV, si_addr, saved registers
    S->>S: PC inside JIT code? look up trap code
    S->>T: resume at the recorded handler
    T->>H: Err(Trap: out of bounds memory access)
```

**Experiment: an out-of-bounds store.** `store(65532)` writes the last 4 bytes of page 0, then
`store(65533)` crosses the end:

```
Error: failed to run main module `oob.wat`
    0: failed to invoke command default
    1: error while executing at wasm backtrace:
    0:     0x39 - <unknown>!<wasm function 0>
    1:     0x49 - <unknown>!<wasm function 1>
    2: memory fault at wasm address 0x10000 in linear memory of size 0x10000
    3: wasm trap: out of bounds memory access
exit=134
```

The backtrace gives **bytecode offsets** in the `.wasm`. The runtime turned the faulting host
address back into the Wasm address 0x10000. With a 64 KiB reservation and no guard, the same
program still traps ("wasm trap: out of bounds memory access"), this time through the explicit
check. The CLI exited with 134 (128 + SIGABRT). That is what the CLI chose to report, not a
crash of the process.

### Indirect calls are type-checked

Function pointers in Wasm are indices into a **table** of `funcref`s. `call_indirect (type $t)`
takes an index, so the runtime must check that the slot is in range, not null, and holds a
function of type `$t`. Otherwise a module could call `f(i32)` as `f(i64, i64)` and confuse its
own stack.

Each `VMFuncRef` (`crates/environ/src/vmtypes.rs:142`) carries a `VMSharedTypeIndex`: types are
canonicalized across the whole `Engine`, so the check is one integer compare.
`check_indirect_call_type_signature` (`crates/cranelift/src/func_environ.rs:2312`) skips the
check when the table's static type already proves it (`StaticMatch`). Otherwise it loads the
callee's type index (letting a null `funcref` fault, which becomes
`TRAP_INDIRECT_CALL_TO_NULL`) and compares. This is control-flow integrity built into the
format: the targets are a fixed set of function entries, never mid-function addresses, and
the return addresses live on a stack the module cannot address.

### No ambient authority

Nothing in the instruction set talks to the OS. The only way out is an **import** the host
satisfies at instantiation. That is why a sandbox here needs no seccomp filter and no syscall
interposition, unlike gVisor's Sentry with its 352-entry syscall table
([15-containers.md](15-containers.md)): the guest *has no syscall instruction*. Section 7 shows
how WASI keeps this property for files and sockets.

## 3. Cranelift: CLIF, an e-graph mid-end, ISLE, regalloc2

Cranelift is Wasmtime's optimizing compiler, written for JIT use. Compare LLVM
([13-compilers-llvm-rust.md](13-compilers-llvm-rust.md)): Cranelift does far fewer
optimizations, but compiles much faster and was built to be verifiable. It also has no
speculation and no deoptimization, unlike V8's or HotSpot's top tiers. Wasm is already typed,
so there is nothing to guess.

```mermaid
flowchart TD
    w["Wasm function body"] -- "code_translator.rs:<br/>operand stack becomes SSA values" --> clif["CLIF<br/>SSA, blocks with parameters,<br/>typed values (i32, i64, f64, i8x16...)"]
    clif --> pre["cleanup: unreachable code,<br/>constant phis (context.rs:160)"]
    pre --> eg["e-graph mid-end (aegraph)<br/>GVN + rewrite rules (opts/*.isle),<br/>extraction by cost, LICM in elaboration"]
    eg --> isle["ISLE lowering<br/>isa/x64/lower.isle: CLIF to VCode<br/>(machine insts on virtual registers)"]
    isle --> ra["regalloc2<br/>Ion (backtracking) or Fastalloc"]
    ra --> emit["emit: bytes + relocations,<br/>trap tables, unwind info"]
```

### CLIF

CLIF is an SSA IR. Blocks take **parameters** instead of phi nodes. Memory accesses carry flags
that say what the optimizer may assume. `wasmtime compile --emit-clif DIR mem.wat` dumps it
for the `inc` function above:

```
block0(v0: i64, v1: i64, v2: i32):
@002a    v4 = load.i64 notrap aligned readonly can_move region2 v0+56
@002a    v3 = uextend.i64 v2
@002a    v5 = iadd v4, v3
@002a    v6 = iconst.i64 8
@002a    v7 = iadd v5, v6  ; v6 = 8
@002a    v8 = load.i32 little region4 v7
@002d    v9 = iconst.i32 1
@002f    v10 = iadd v8, v9  ; v9 = 1
@0030    store little region4 v10, v7
```

`v0` is the `VMContext` pointer and `v0+56` (0x38) is the memory base. That is the same `0x38`
as in the assembly. The base load is `notrap readonly`: it cannot fault and does not change.
The user-memory `load` and `store` have **no `notrap`**: Cranelift is told they *may* fault, and
must keep the order and record a trap site for each. Both use the same address `v7`, computed
once. The `@002a` prefixes are bytecode offsets: that is where the backtrace offsets come from.

### The e-graph mid-end

Traditional compilers run passes in sequence (GVN, then constant folding, then LICM…), and the
order matters. Cranelift instead builds an **acyclic e-graph ("aegraph")** inside the function's
data-flow graph (`cranelift/codegen/src/egraph/mod.rs:80-97`):

> - Performs a GVN-and-rule-application pass over all Values reachable from the skeleton,
>   potentially creating new Union nodes (i.e., an aegraph) so that some values have multiple
>   representations.
> - Does "extraction" on the aegraph: selects the best value out of the tree-of-Union nodes …
> - Does "scoped elaboration" on the aegraph: chooses one or more locations for pure nodes to
>   become instructions again …

Side-effecting instructions (loads, stores, calls, branches) stay in a fixed **skeleton**. Pure
operations float. Rewrite rules are written in ISLE, for example
`cranelift/codegen/src/opts/arithmetic.isle:8` (`x + 0 == x`) and `:50`:

```lisp
(rule (simplify (isub ty x x)) (subsume (all_zero ty)))
```

A rewrite doesn't replace a value. It adds an alternative form to its e-class, and a cost model
picks the cheapest form at extraction. Elaboration then places each pure value at the highest
point in the dominator tree that is still valid, and out of loops. GVN, constant folding,
algebraic simplification and loop-invariant code motion all come from this one pass. Hard
limits keep it fast: `MATCHES_LIMIT = 5`, `ECLASS_ENODE_LIMIT = 5`
(`egraph/mod.rs:128,131`) and `REWRITE_LIMIT = 5` (`:387`).

### ISLE instruction selection

ISLE ("instruction selection lowering expressions") is a small pattern-matching language
compiled to Rust at build time. Lowering rules for x86-64 live in `isa/x64/lower.isle`
(**5,367 lines**; aarch64's is 3,488). Rules have priorities. A higher-priority rule can fold a
load into the arithmetic instruction (`lower.isle:109`):

```lisp
(rule iadd_base_case_32_or_64_lea -5 (lower (iadd (ty_32_or_64 ty) x y))
      (x64_lea ty (to_amode_add (mem_flags_trusted_data) x y (zero_offset))))
...
(rule -4 (lower (iadd (fits_in_64 ty) x (sinkable_load y)))
      (x64_add ty x y))
```

That is how `load; iadd; store` became one `addl $0x1,0x8(%rsi,%rdi,1)` above. The
same ISLE language is used for the mid-end rules. `cranelift/codegen/src/spec/` holds ISLE
specifications of instructions, which I understand are used to verify lowering rules formally
(I did not read that tooling).

### regalloc2

After lowering, VCode still uses unlimited virtual registers. `regalloc2::run_with_ctx`
(`machinst/compile.rs:66`) assigns real ones, with two algorithms (`:62-63`):
`Backtracking => Algorithm::Ion` (the default, a backtracking allocator with live-range
splitting) and `SinglePass => Algorithm::Fastalloc`.

**Experiment: where compile time goes.** `WASMTIME_LOG=cranelift_codegen::timing=debug wasmtime
compile sqlite3.wasm` prints a start/end line per pass per function. I summed them with a small
script (3,697 compilations: 2,699 functions + trampolines):

| Pass | Ion (default) | Fastalloc |
|---|---|---|
| Register allocation | **974 ms** | 137 ms |
| E-graph optimizations | 773 ms | 659 ms |
| VCode lowering (ISLE) | 303 ms | 247 ms |
| Translate Wasm to CLIF (incl. validation) | 301 ms | 284 ms |
| VCode emission | 212 ms | 177 ms |
| All "Compilation passes" | 2,644 ms | 1,598 ms |

These are wall-clock spans on a busy 1-CPU machine, so read them as **shares**: register
allocation is the largest phase (37%), then the e-graph (29%). Fastalloc cuts regalloc by 7×.

## 4. Winch: the baseline compiler, and what code quality costs

Winch ("WebAssembly Intentionally Non-optimizing Compiler and Host") follows the principles
listed in `winch/README.md`: "Single pass over Wasm bytecode", "Machine code generation directly
from Wasm bytecode – no intermediate representation". It keeps a **value stack** at compile
time whose entries are `Val::I32/I64…` constants, `Val::Reg`, `Val::Local` or `Val::Memory`
(`winch/codegen/src/stack.rs:89`). It only emits code when it must. Its register allocator is a
bitset free list, and it spills the value stack when it runs out (`winch/codegen/src/regalloc.rs:9-19`):
"If a particular register is not available upon request the register allocation will perform a
'spill', essentially moving Local and Register values in the stack to memory." This is the same
design as V8's **Liftoff** and close to HotSpot's template interpreter idea of "no IR, emit
straight away" ([29-jvm-hotspot.md](29-jvm-hotspot.md)).

The `inc` function under `-C compiler=winch` is **29 instructions** instead of 9. It checks the
stack limit at entry, stores the parameter to the stack, reloads it, recomputes the address for
the store, and does a separate load, add and store:

```
   mov    0x8(%rdi),%r11
   mov    0x18(%r11),%r11
   add    $0x20,%r11
   cmp    %rsp,%r11            ; stack overflow check
   ja     6e                   ; -> ud2 (trap)
   ...
   mov    %edx,0xc(%rsp)       ; spill the param
   mov    0xc(%rsp),%eax
   mov    0x38(%r14),%rcx      ; memory base
   mov    %eax,%eax
   add    %rax,%rcx
   add    $0x8,%rcx
   mov    (%rcx),%eax          ; load, no bounds check
   add    $0x1,%eax
   ...                         ; recompute the address again
   mov    %eax,(%rdx)          ; store, no bounds check
```

It still has **no bounds check**: guard pages work for any compiler.

**Experiment: compile time on `sqlite3.wasm`** (879 KB, 2,699 functions), three interleaved
rounds, CPU (user) seconds because wall time was inflated 2–3× by the shared CPU:

| Compiler | user s (3 runs) | `.cwasm` size |
|---|---|---|
| Cranelift, default (`opt_level=speed`, Ion) | 1.12–1.16 | 3,111,080 B |
| Cranelift, `opt-level=0` | 0.91–0.99 | 3,361,208 B |
| Cranelift, Fastalloc regalloc | 0.72–0.77 | 4,691,456 B |
| **Winch** | **0.21–0.26** | 4,846,368 B |

```mermaid
xychart-beta
    title "Compile sqlite3.wasm (879 KB): CPU seconds, best of 3"
    x-axis ["Cranelift", "Cranelift O0", "Cranelift Fastalloc", "Winch"]
    y-axis "user seconds" 0 --> 1.3
    bar [1.12, 0.91, 0.72, 0.21]
```

Winch compiles about **5× faster** than default Cranelift. Its code is 56% bigger. `opt-level=0`
saves less than switching the register allocator, which matches the timing table: the e-graph
is not the biggest cost.

**Experiment: run time.** Two loops in one module (`loop.wat`, 294 bytes): `lcg`, 3×10⁸ steps of
a 64-bit linear congruential generator (a multiply-add dependency chain), and `mem`, 20,000
passes of `a[i] += a[(i*7) & 16383] + i` over 64 KiB of linear memory. The same loops in C
(gcc -O2) and the same `.wasm` in Node. All six configurations rotated in one script, six rounds,
best time. Wasmtime ran precompiled `.cwasm` via the CLI; a 1-iteration call took 5 ms, which
is included in its numbers below. Node timed in-process after a warm-up call.

| Runtime | `lcg` ms | `mem` ms |
|---|---|---|
| native C, gcc -O2 | 304 | **135** |
| Wasmtime + Cranelift | 306 | 235 |
| Node, TurboFan only (`--no-liftoff`) | 313 | 239 |
| Node, Liftoff only (`--liftoff-only`) | 314 | 328 |
| Wasmtime + Winch | 563 | 452 |

```mermaid
xychart-beta horizontal
    title "Loop time in ms, best of 6 (shorter bar is faster)"
    x-axis ["lcg: native C", "lcg: Cranelift", "lcg: V8 TurboFan", "lcg: V8 Liftoff", "lcg: Winch", "mem: native C", "mem: Cranelift", "mem: V8 TurboFan", "mem: V8 Liftoff", "mem: Winch"]
    y-axis "ms" 0 --> 600
    bar [304, 306, 313, 314, 563, 135, 235, 239, 328, 452]
```

The `lcg` loop is bound by a multiply's latency, so most compilers tie, and Winch is 1.8×
slower. On `mem`, Cranelift and TurboFan tie at ~1.7× native. Here is Cranelift's inner loop:

```
  6d: mov    %r8,%rcx
      shl    $0x2,%ecx              ; i*4 as a 32-bit wrap-around multiply
      mov    (%rax,%rcx,1),%edi     ; a[i]           no bounds check
      imul   $0x7,%r8d,%r9d
      and    $0x3fff,%r9d
      shl    $0x2,%r9d
      add    (%rax,%r9,1),%edi      ; + a[(i*7)&16383]
      add    %r8d,%edi
      mov    %edi,(%rax,%rcx,1)
      add    $0x1,%r8d
      cmp    $0x4000,%r8d
      jb     6d
```

gcc's loop is `movl (%rsi,%rax,4)` with a scaled index and `addl $7,%ecx` instead of `imul`.
No bounds checks cost anything here. The gap comes from Wasm's 32-bit address arithmetic: the
module computes `i << 2` as an `i32` that wraps, so the compiler cannot fold it into a `*4`
address mode, and Cranelift does no strength reduction of `i*7`. My reading is that
the instruction count, not memory safety, makes the 1.7×. Winch is slower than V8's Liftoff
here (452 vs 328 ms). Both are baseline compilers. I did not dig into why; a guess is that
Liftoff keeps more locals in registers across the loop than Winch's spill-on-demand stack.

## 5. Instantiation in microseconds: pooling allocator and copy-on-write images

Creating an instance means allocating a `VMContext` (the per-instance struct that compiled code
reaches through `%rdi`), linear memories, tables and globals, then running data segments,
element segments and the start function (`docs/contributing-architecture.md`, "Instantiating a module").
For a function-per-request platform this happens on every request, so Wasmtime optimizes it
hard.

**The `VMContext` layout** is generated from one declaration in
`crates/environ/src/vmctxtypes.rs`. Fixed fields such as `epoch_ptr` (`:152`) come first, then
memory pointers ("placed first as they are some of the most frequently accessed items … fit in
an 8-bit offset instead of needing a 32-bit offset"), imported functions, tables, globals, and
`func_refs`. That is why the memory base was `0x38(%rdi)`: a one-byte displacement.

**Copy-on-write memory images** (`crates/wasmtime/src/runtime/vm/cow.rs`). When a module is
compiled, its data segments are laid out as a page-aligned image of what linear memory should
look like. On Linux the image is either a region of the `.cwasm` file itself or an anonymous
**memfd** (`sys/unix/vm.rs:127`). Instantiation then does one
`mmap(base, len, READ|WRITE, MAP_PRIVATE|MAP_FIXED, memfd, offset)` (`sys/unix/vm.rs:195-199`)
over the start of the memory. No bytes are copied. The kernel shares the pages with every other
instance and copies one 4 KiB page only when an instance first writes to it. That was the
`/memfd:wasm-memory-image` line in `/proc/PID/maps` in section 2.

**The pooling allocator** (`vm/instance/allocator/pooling.rs`) reserves all the address space
up front: N slots for instances, memories, tables and stacks, each memory slot with its guard,
and with guards shared between neighbors. An instance takes a free slot. On drop,
`MemoryImageSlot::clear_and_remain_ready` (`cow.rs:600`) resets the slot. As the comment at
`cow.rs:344` puts it: "On Linux this is achieved with the `madvise(MADV_DONTNEED)` syscall. This
syscall will release the physical pages back to the OS but retain the original mappings". The
slot does not need to be unmapped and mapped again. Slots remember which module they last held
(`ModuleAffinityIndexAllocator`, `pooling/index_allocator.rs`), so the image mapping can often be
kept as is. With Intel MPK, memories can be packed closer with smaller guards
("ColorGuard", `pooling/memory_pool.rs:35`).

```mermaid
stateDiagram-v2
    [*] --> Reserved: Engine created, mmap PROT_NONE for all slots
    Reserved --> InUse: instantiate, map CoW image, mprotect initial pages rw
    InUse --> Dirty: instance dropped
    Dirty --> Warm: madvise DONTNEED, mappings kept
    Warm --> InUse: same module again, image already mapped
    Warm --> InUse: other module, remap image first
```

**Experiment: instance creation time.** Python `wasmtime` 50.0.1, a module with a 1 MiB memory,
a **256 KiB data segment**, a 100-entry `funcref` table filled by an element segment, and 100
functions (263,464 bytes). `Linker.instantiate_pre` resolves imports once. Then a loop of 2,000
× (`Store` + `instantiate`), best of 5, minus a loop that only creates and drops `Store`s
(2.6–3.2 µs, mostly Python/ctypes overhead). Each config reads `memory[4101]` to check that the
data segment really arrived (`155`). Two runs on a quiet minute:

| Allocator | `memory_init_cow` | µs per instance (run 1 / run 2) |
|---|---|---|
| **pooling** | on | **5.6 / 5.2** |
| on-demand (default) | on | 12.6 / 13.0 |
| pooling | off | 71.8 |
| on-demand | off | 75.6 |
| V8 `new WebAssembly.Instance` (Node, same `.wasm`) | | 154.7 / 156.8 |

A run during a slow minute gave 11.3 / 24.0 / 166 / 168 µs and V8 737 µs. Those are about 2× the
quiet-minute numbers, with the same order.

```mermaid
xychart-beta
    title "Microseconds per instance (lower is better)"
    x-axis ["pooling + CoW", "on-demand + CoW", "pooling, copy", "on-demand, copy", "V8 Instance"]
    y-axis "us per instance" 0 --> 170
    bar [5.6, 12.6, 71.8, 75.6, 154.7]
```

Turning CoW off costs ~65 µs: that is the copy of the 256 KiB segment into fresh memory. With
CoW the data segment costs nearly nothing. The pooling allocator halves what is left: it skips
the `mmap` of a 4 GiB region and its later `munmap`, which are mapping-table changes in the
kernel (my inference; I did not trace the syscalls). For scale: `runc run` took 27–39 ms and gVisor 49–108 ms in
[15-containers.md](15-containers.md). A fresh Wasm sandbox with its own memory is about
**5,000× cheaper** than a fresh container.

Address-space check: an Engine with a 100-slot pool raised VmSize from 106 MiB to 413,154 MiB
**at Engine creation**, before any instance, and creating 100 instances changed nothing further
(RSS 23→24 MiB). That is ~4,130 MiB per slot, slightly less than the 4,160 MiB of an on-demand
memory because neighbors share guards.

## 6. Stopping guest code: fuel and epochs

A sandbox that can't be stopped is a denial-of-service. Wasm has no preemption of its own, and
the host can't kill a thread inside its own process. So Wasmtime compiles **checks into the
code**, at exactly the places where a loop could run forever: function entry and every loop
header (`translate_loop_header`, `crates/cranelift/src/func_environ.rs:5382`, called from
`Operator::Loop` in `code_translator.rs:300`).

**Fuel** is deterministic: each operator costs units (`default_operator_cost`,
`crates/environ/src/tunables.rs:642`: `Nop`, `Drop`, `Block`, `Loop`, `End`… cost 0, everything
else 1). The translator adds up costs at compile time and emits one add per straight-line
stretch. The counter is a negative number that counts **up** ("our fuel is encoded as adding
positive values to a negative number. Whenever the negative number goes positive that means we
ran out of fuel", `func_environ.rs:786`), so the check is a sign test. It is kept in a register
and written back to `VMStoreContext` before calls. Fuel is good for "exactly N operations"
billing and for reproducible tests, at a cost.

**Epochs** are cheap and non-deterministic. A global `AtomicU64` counter lives in the `Engine`.
The host (or a timer thread) increments it. Each loop header loads the counter and compares it
with the Store's **deadline**, which is cached in a register (`epoch_check`, `:908`). If the
counter reached the deadline, the code calls `new_epoch`, which can trap, yield to an async
executor, or extend the deadline.

```mermaid
sequenceDiagram
    participant Timer as Host timer thread
    participant Eng as Engine epoch counter
    participant W as Wasm loop header
    participant RT as Runtime new_epoch
    Note over W: deadline = 1 (cached in a register)
    W->>Eng: load counter (0)
    Note over W: 0 below deadline, continue
    Timer->>Eng: increment_epoch() after 500 ms
    W->>Eng: load counter (1)
    Note over W: 1 reaches deadline
    W->>RT: call new_epoch(vmctx)
    RT-->>W: trap "interrupt" (or yield, or new deadline)
```

**Experiment: stopping an infinite loop** `(loop $l (br $l))`:

```
$ wasmtime run -W fuel=1000000 inf.wat         # 0.02 s wall
    2: wasm trap: all fuel consumed by WebAssembly
$ wasmtime run -W timeout=500ms inf.wat        # 0.51 s wall
    2: wasm trap: interrupt
```

`-W timeout` is the CLI's epoch-based timeout. `-W epoch-interruption=y` alone trapped
immediately, because the CLI then leaves the deadline at the current epoch.

**How exact is fuel?** A counting loop with 8 metered operators per iteration (`local.get`,
`i32.const`, `i32.add`, `local.set`, `local.get`, `local.get`, `i32.lt_u`, `br_if`). I
binary-searched the smallest `-W fuel=` that lets it finish: **74** for 10 iterations and
**7,994** for 1,000 iterations. The difference is 7,920 = 8 × 990: exactly 8 per iteration. The
constant is below 8·n because fuel is only *checked* at loop headers and function entry. The
last iteration runs past the budget and nobody looks.

**Experiment: what the checks cost.** Python embedding, the same `loop.wasm`, three Engines
(plain, `consume_fuel`, `epoch_interruption`) rotated, best of 7. `lcg` with 10⁸ steps, `mem` with
5,000 passes:

| Config | `lcg` ms (run 1 / run 2) | `mem` ms (run 1 / run 2) |
|---|---|---|
| plain | 100 / 121 | 57 / 69 |
| fuel | 116 / 183 | 56 / 116 |
| epoch | **198 / 391** | 60 / 85 |

Run 2 hit a noisy minute. In run 1, fuel adds 16% to the tight `lcg` loop and nothing visible to
`mem`. The surprise is that epochs, the "cheap" option, **doubled** `lcg`. The disassembly of the
epoch build explains it: the loop's accumulator `s` lives on the stack.

```
  af: mov    (%rsp),%rax          ; reload s
      add    %rcx,%rax
      mov    %rdx,%r14
      mov    %rax,(%rsp)          ; store s
      jmp    65                   ; back to the epoch check at the loop header
```

The epoch path keeps the epoch pointer, the VMContext and the store context live across the
loop. Because the cold `new_epoch` call clobbers the caller-saved registers, regalloc2 put
`x`, `n`, those pointers and `s` into the five callee-saved registers (rbx, r12–r15), ran out,
and spilled `s`. The store-to-load forwarding latency then sits in the loop's dependency chain.
That explanation is my inference from the assembly. The lesson is general: epoch checks are one
load and one compare, but they can change register allocation in a small hot loop.

## 7. WASI and the component model: capabilities, not ambient authority

**WASI** is the system interface: files, clocks, random numbers, sockets, stdio, all defined as
imports. Wasmtime's implementation (`crates/wasi`) starts with nothing granted. The
`WasiCtxBuilder::new` docs (`crates/wasi/src/ctx.rs:51-59`) list the defaults: "stdin is closed",
"stdout and stderr eat all input", "no env vars", "no arguments", "no preopens", and
"TCP/UDP are allowed but all addresses are denied by default". Filesystem access means
**preopened directories** (`preopened_dir`, `:296`). The guest receives a directory *handle* and
can only open paths relative to it. In the WIT for `wasi:filesystem`, `open-at` is a method on
a `descriptor` resource, and `get-directories` returns the preopens
(`src/p2/wit/deps/filesystem.wit:471,572`). This is capability security: you can only reach what
you hold a handle to, like `openat` + `O_BENEATH`, but enforced by the runtime.

**Experiment: a hand-written WASI preview1 module** that asks for preopen fd 3 and then calls
`path_open(fd 3, path)`, exiting with the errno it gets:

| Command | Path | Result |
|---|---|---|
| `wasmtime pre.wat` | (no fd 3) | `fd_prestat_get` → errno **8** `badf`: the guest has no directory at all |
| `wasmtime --dir /tmp::/ pre.wat` | `etc/passwd` | errno **44** `noent`: it looked in `/tmp/etc/passwd` |
| `wasmtime --dir /::/ pre.wat` | `etc/passwd` | 0, opened |
| `wasmtime --dir /tmp::/ esc.wat` | `../etc/passwd` | errno **63** `perm`: `..` cannot leave the preopen |
| `wasmtime --dir W::/ sym.wat`, with `W/etclink -> /etc` | `etclink/passwd` | errno **63** `perm`: a symlink cannot leave it either |

**The component model** sits on top of core Wasm. A core module only exchanges `i32/i64/f32/f64`
and raw memory. A **component** declares typed interfaces in **WIT** (strings, lists, records,
variants, `result`, resources with handles). The **canonical ABI** (`canon lift` / `canon
lower`) says how those types are laid out in each side's linear memory. Each component keeps its
own memory, and values are copied between them by generated adapter code: FACT, "Wasmtime's
Fused Adapter Compiler of Trampolines" (`crates/environ/src/fact.rs`), which emits the adapters
as a core Wasm module that is then compiled like any other. Components can't share memory by accident. WASI 0.2 (`p2`) and
0.3 (`p3`) are defined as WIT packages (`crates/wasi/src/p2/wit/deps/*.wit`); preview1 above is
the older, core-module ABI.

**Experiment: the smallest component.** WIT:

```wit
package demo:calc;
world calc { export add: func(a: u32, b: u32) -> u32; }
```

plus a 98-byte core WAT with `(func (export "add") (param i32 i32) (result i32) ...)`:

```
$ wasm-tools component embed c.wit core.wat -o core.wasm
$ wasm-tools component new core.wasm -o comp.wasm          # 261 bytes
$ wasmtime run --invoke 'add(2, 40)' comp.wasm
42
$ wasm-tools print comp.wasm
(component
  (core module $main (;0;) ... (export "add" (func 0)) ...)
  (core instance $main (;0;) (instantiate $main))
  (type (;0;) (func (param "a" u32) (param "b" u32) (result u32)))
  (alias core export $main "add" (core func $add (;0;)))
  (func $add (;0;) (type 0) (canon lift (core func $add)))
  (export $"#func1 add" (@name "add") (;1;) "add" (func $add))
)
```

The component wraps the core module, instantiates it, and **lifts** its `i32` function to a
typed `u32` export with named parameters. The CLI parsed `add(2, 40)` using those types.

## How it compares

| | Wasmtime | V8 running Wasm | HotSpot JVM | gVisor | Firecracker |
|---|---|---|---|---|---|
| Isolation boundary | the compiled code (SFI): bounds via guard pages, typed calls, no syscalls | same Wasm rules, inside a browser/Node process | type-safe bytecode + verifier; no memory isolation between code in one JVM | user-space kernel + seccomp | hardware VM (KVM) |
| Untrusted code shares a process with the host? | yes, thousands of instances | yes | yes | no | no |
| Compilers | Winch (baseline), Cranelift (optimizing), AOT `.cwasm` | Liftoff, TurboFan (tier-up) | interpreter, C1, C2 with profiling and deopt | n/a | n/a |
| Speculation / deopt | none, types are static | none for Wasm (JS: yes, see [05-v8.md](05-v8.md)) | heavy ([29-jvm-hotspot.md](29-jvm-hotspot.md)) | n/a | n/a |
| Fresh sandbox (measured here or in linked notes) | **5–13 µs** | ~155 µs (`new WebAssembly.Instance`, same module) | 0.02 s JVM start | 49–108 ms | spec ≤125 ms to guest init |
| Memory model | linear byte array per instance, no GC unless Wasm GC is used | same | GC heap of objects | Linux process | guest RAM |
| Stopping runaway code | fuel / epochs compiled into loops | terminate the isolate | safepoint polls in loops | kill the process | kill the VM |

The JVM and Wasm look alike (stack bytecode, verified before running), but they aim at
different things. JVM bytecode is high-level (objects, virtual calls, GC) and gets fast by
speculating. Wasm is a low-level target, already typed and laid out, so a non-speculative AOT
compiler gets within 1.0–1.7× of native C, as measured above. Wasm was also designed so that
memory isolation is cheap. A JVM keeps classes apart in one heap, but it has no cheap way to
give each tenant a separate memory with a hard limit.

## Things that make Wasmtime special

- **Bounds checks paid for with address space.** 4 GiB + 32 MiB guards per memory
  (4,160 MiB measured) make every 32-bit access either valid or a page fault, so Cranelift emits
  `addl $0x1,0x8(%rsi,%rdi,1)` with no check at all. When guards are off, the check is a
  branch-free `cmov` to null that is also safe under speculation.
- **Traps are signals.** Out-of-bounds, `unreachable` and division by zero become SIGSEGV,
  SIGILL and SIGFPE. The handler maps the PC to a trap code and a Wasm backtrace with bytecode
  offsets.
- **A sandbox in microseconds.** A copy-on-write `mmap` of a memfd replaces copying data
  segments, and a pooling allocator reuses pre-reserved slots reset with `madvise(DONTNEED)`.
  Measured: 5–6 µs per instance with a 256 KiB data segment, versus ~72 µs copying and ~155 µs in V8.
- **A compiler built for JITs.** One e-graph pass does GVN, folding, simplification and LICM.
  Instruction selection is declarative ISLE (5,367 lines for x64). regalloc2 is the largest
  single cost (37% of compile time on sqlite3.wasm).
- **Two tiers you choose, not a tier-up.** Winch compiles sqlite3.wasm about 5× faster
  (0.21 vs 1.12 CPU s) and runs loops about 1.8–1.9× slower. There is no speculation, so there
  is nothing to deoptimize.
- **Interruption compiled into the code.** Fuel is exact (8 units per 8-operator iteration,
  measured) and checked at loop headers. Epochs are a load and a compare, but in one tight loop
  they doubled the run time through a register spill.
- **No ambient authority.** The instruction set has no syscalls. WASI gives handles, not
  paths, so `..` and symlinks out of a preopen fail with `perm`. Components add typed interfaces
  between separately-isolated memories.

## Where to start reading

1. `docs/contributing-architecture.md`: the map (sections "Instantiating a module", "Traps",
   "Linear Memory"). Remember that the guard sizes in it are out of date; trust `tunables.rs`.
2. `crates/environ/src/tunables.rs`: `default_u64` (`:325`) for the memory defaults,
   `default_operator_cost` (`:642`) for fuel.
3. `crates/cranelift/src/bounds_checks.rs`: `bounds_check_and_compute_addr` (`:78`) and the
   comment ladder from `:223` to `:330`.
4. `crates/cranelift/src/func_environ.rs`: `fuel_check` (`:781`), `epoch_check` (`:908`),
   `check_indirect_call_type_signature` (`:2312`), `translate_loop_header` (`:5382`).
   Then `crates/cranelift/src/translate/code_translator.rs` for each Wasm operator.
5. `cranelift/codegen/src/context.rs` (`optimize`, `:160`), `egraph/mod.rs` (`:80-131`),
   `opts/arithmetic.isle`, `isa/x64/lower.isle` (`:84-112` for `iadd`),
   `machinst/compile.rs` (`:50-80`, regalloc2).
6. `crates/wasmtime/src/runtime/vm/cow.rs` (the slot diagram at `:293-323`, `clear_and_remain_ready`
   `:600`), `vm/sys/unix/vm.rs` (`:195`), `vm/instance/allocator/pooling.rs` and
   `pooling/memory_pool.rs`.
7. `crates/wasmtime/src/runtime/vm/sys/unix/signals.rs` (`trap_handler`, `:131`).
8. `winch/README.md`, `winch/codegen/src/stack.rs`, `winch/codegen/src/regalloc.rs`.
9. `crates/wasi/src/ctx.rs` and `crates/wasi/src/p2/wit/deps/filesystem.wit`.
10. Try it:
    ```bash
    gh release download -R bytecodealliance/wasmtime v50.0.1 -p '*x86_64-linux.tar.xz'
    wasm-tools parse add.wat -o add.wasm && wasm-tools dump add.wasm
    wasmtime compile mem.wat -o mem.cwasm && objdump -d mem.cwasm
    wasmtime compile --emit-clif clif/ mem.wat
    wasmtime compile -C compiler=winch mem.wat -o mem-winch.cwasm
    WASMTIME_LOG=cranelift_codegen::timing=debug wasmtime compile big.wasm
    wasmtime run -W fuel=1000000 inf.wat ; wasmtime run -W timeout=500ms inf.wat
    wasmtime --dir /tmp::/ app.wasm
    ```

---

[← 30. BEAM](30-beam.md) · [Index](README.md) · [32. LuaJIT →](32-luajit.md)

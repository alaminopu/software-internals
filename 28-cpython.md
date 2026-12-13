# CPython: a stack VM that rewrites its own bytecode

Source read: `python/cpython` `main` at `069aac9` (2026-11-03). `Include/patchlevel.h` says
`PY_VERSION "3.16.0a1+dev"`. It is a blobless sparse clone with `Python/` (`ceval.c`,
`bytecodes.c`, `generated_cases.c.h`, `executor_cases.c.h`, `specialize.c`, `gc.c`,
`gc_free_threading.c`, `optimizer*.c`, `jit.c`, `ceval_gil.c`, `compile.c`, `codegen.c`,
`flowgraph.c`), `Objects/` (`dictobject.c`, `obmalloc.c`, `object.c`, `typeobject.c`, `listobject.c`,
`longobject.c`, `mimalloc/`), `Include/internal/`, `Include/object.h`, `Include/refcount.h`,
`InternalDocs/` and `Tools/jit/`. Released versions differ from `main` in places that matter. For those
places I also fetched single files at the tags `v3.14.4`, `v3.14.7` and `v3.15.0rc2` from
raw.githubusercontent.com and say so in the text.

Experiments: prebuilt **python-build-standalone** interpreters, installed with **uv 0.12.9**
(`uv python install 3.14.7 3.14.7t 3.14.4 3.15.0rc2`) into `/tmp`, and deleted afterwards:

- **3.14.7**, the normal GIL build. It is built with clang 22, `--enable-optimizations --with-lto
  --enable-bolt --with-tail-call-interp --enable-experimental-jit=yes-off`, which means the JIT is
  compiled in but off unless `PYTHON_JIT=1`.
- **3.14.7t**, the free-threaded build (`--disable-gil`). It has no JIT.
- **3.14.4**, the last release with the incremental GC (section 4 explains why).
- **3.15.0rc2**, built the same way as 3.14.7.
- The VM's own **3.11.6** (`/usr/local/bin/python3.11`, gcc 12.2) as an older baseline.

The VM has 1 CPU, and other workloads were using it at the same time (load average 1.8). So I
report **CPU time** (`time.process_time()`) and use the best of 3–7 runs. Wall-clock numbers varied by up
to 3× between runs and I don't use them.

## What it is

CPython is the reference implementation of Python, the `python3` you normally run. It is a C
program that does three jobs:

1. **Compile** your `.py` source into **bytecode**: a compact list of instructions for a
   made-up machine.
2. **Interpret** that bytecode in a big loop, one instruction at a time.
3. **Manage memory**: every Python value is a heap object with a **reference count**, and a
   separate **cycle collector** finds garbage that reference counting cannot.

Python is very dynamic: `a + b` can mean integer addition, string concatenation or a call to a
user-defined `__add__`, and you only find out when it runs. A naive interpreter has to ask "what are
`a` and `b`?" on every single `+`. Since 3.11 CPython **watches what each instruction actually sees
and rewrites that instruction in place** into a specialized version (`BINARY_OP` becomes
`BINARY_OP_ADD_INT`). It is the same idea as V8's inline caches ([05-v8.md](05-v8.md)), but
it lives *inside the bytecode* instead of in a side table.

Analogy: a call center clerk who, after the third call about the same printer, tapes the answer
next to the phone. If the next caller asks about a different printer, the clerk takes the note down
and goes back to the manual for a while.

The big pieces, with the files that implement them:

```mermaid
flowchart TD
    src["source text"] --> comp["compiler<br/>tokenizer + PEG parser (Parser/) -> AST<br/>-> symbol table (symtable.c) -> codegen (codegen.c)<br/>-> CFG optimizer (flowgraph.c) -> assembler"]
    comp --> code["code object<br/>co_code + inline caches, co_consts,<br/>co_names, exception table"]
    code --> t1["tier 1: specializing interpreter<br/>Python/ceval.c + generated_cases.c.h<br/>(generated from bytecodes.c)"]
    t1 -- "hot loop: counter in<br/>JUMP_BACKWARD hits zero" --> t2["tier 2: micro-op trace + optimizer<br/>Python/optimizer*.c<br/>then copy-and-patch JIT: jit.c, Tools/jit/"]
    t1 --> mem["objects: refcount + cycle GC<br/>Objects/*.c, Python/gc.c<br/>allocator: Objects/obmalloc.c"]
```

## 1. Bytecode, the generated eval loop, and specialization

### The compiler

Unlike Lua's one-pass compiler ([22-lua.md](22-lua.md) section 1), CPython uses the classic
pipeline: PEG parser → AST → symbol table → codegen → CFG optimizer → assembler
(`InternalDocs/compiler.md`; `_PyAST_Compile` at `Python/compile.c:1683`, `compiler_codegen`
`:944`, `_PyCfg_OptimizeCodeUnit` at `Python/flowgraph.c:3800`). The result is a **code object**.

The same function that I compiled for Lua, on 3.14.7:

```python
def add(a, b):
    c = a + b * 2
    return c + 10
```

```
  1           RESUME                   0

  2           LOAD_FAST_BORROW_LOAD_FAST_BORROW 1 (a, b)
              LOAD_SMALL_INT           2
              BINARY_OP                5 (*)
              BINARY_OP                0 (+)
              STORE_FAST               2 (c)

  3           LOAD_FAST_BORROW         2 (c)
              LOAD_SMALL_INT          10
              BINARY_OP                0 (+)
              RETURN_VALUE
co_code bytes: 50 co_stacksize: 3 co_consts: (2,) co_varnames: ('a', 'b', 'c')
```

What to notice:

- It is a **stack machine**. `BINARY_OP` pops two values and pushes one. Lua does the same line
  in 2 register instructions (`MULK`, `ADD`). CPython needs 5 instructions, but one of them is
  a **superinstruction** (`LOAD_FAST_BORROW_LOAD_FAST_BORROW` pushes two locals at once) and
  small ints come from `LOAD_SMALL_INT` with the value in the oparg.
- Each instruction is a 16-bit code unit: 8-bit opcode and 8-bit oparg. Bigger opargs use
  `EXTENDED_ARG` prefixes (`InternalDocs/interpreter.md`, "Instruction decoding").
- The 9 instructions take **50 bytes**, not 18. Each `BINARY_OP` is followed by **5 cache
  entries** (10 bytes) that the compiler reserves and fills with zeros. They are explained below.
- `_FAST_BORROW` (new in 3.14) pushes a local *without* incrementing its reference count. The
  value on the stack is a tagged `_PyStackRef` with a "borrowed" bit, so closing it is a no-op
  (`InternalDocs/stackrefs.md`: "avoiding both INCREF and DECREF for the temporary lifetime on
  the evaluation stack").
- Constant folding happens in the AST/CFG stages: `x = 2*60*60` loads the constant `7200`.

Compile speed: `compile()` of a generated 100,000-line file (20,000 small functions, 1.92 MB)
took **595 ms CPU** on 3.14.7, about **0.17 M lines/s**. Lua compiled a similar file at about
1.7 M lines/s. Probably some of that factor of ten comes from the extra passes (AST, symbol table,
CFG), but I did not profile it.
`ast.parse` alone (which also builds the Python-level AST objects) took 655 ms, and
compiling that tree took 357 ms.

### The eval loop is generated

The interpreter is `_PyEval_EvalFrameDefault` (`Python/ceval.c:1204`), but you won't find the
opcodes in `ceval.c`. They are written once in a small DSL in **`Python/bytecodes.c`** (6,661
lines). `Tools/cases_generator` turns that file into:

- `Python/generated_cases.c.h` (13,843 lines): the tier 1 interpreter, one `TARGET(op)` per
  instruction;
- `Python/executor_cases.c.h` (24,810 lines): the tier 2 micro-op interpreter;
- metadata such as stack effects (`pycore_opcode_metadata.h`);
- at JIT build time, one C file per micro-op, compiled by LLVM into a machine-code **stencil**
  (section 7).

An instruction is defined by its **stack effect**, and big instructions are built by joining
small micro-ops (`op`) into a `macro`. From `bytecodes.c:712`:

```c
macro(BINARY_OP_ADD_INT) =
    _GUARD_TOS_INT + _GUARD_NOS_INT + unused/5 + _BINARY_OP_ADD_INT + _POP_TOP_INT + _POP_TOP_INT;
```

`_BINARY_OP_ADD_INT` (`:679`) is declared as `(left, right -- res, l, r)`. The generator works out
the stack pointer arithmetic from that, and `unused/5` skips the five cache words. Because the
interpreter and the JIT come from one definition, they cannot drift apart.

Three dispatch styles exist (`InternalDocs/interpreter.md`, "Interpreter types"): a `switch`,
**computed goto** (`DISPATCH_GOTO() goto *opcode_targets[opcode]`, `ceval_macros.h:133`), and
since 3.14 a **tail-calling interpreter**. In that one each opcode is its own small C function
that ends with a `musttail` call to the next one, using clang's `preserve_none` calling
convention. The builds I ran use the tail-calling one (`--with-tail-call-interp`).

Python-to-Python calls do not recurse in C (since 3.11). `CALL` pushes a new
`_PyInterpreterFrame` onto a per-thread **data stack** and jumps to the callee's first
instruction. `RETURN_VALUE` pops it. This is the same trick as Lua's `goto startfunc`.

### PEP 659: families, inline caches and counters

A **family** is a generic instruction plus its specialized forms. `LOAD_ATTR` has 13
(`bytecodes.c:2783`): `LOAD_ATTR_INSTANCE_VALUE`, `_MODULE`, `_WITH_HINT`, `_SLOT`, `_CLASS`,
`_PROPERTY`, `_METHOD_WITH_VALUES`, and so on. On 3.14.7, `opcode._specializations` lists **17
families with 84 specialized forms**. `CALL` has the most (20), then `BINARY_OP` (15) and `LOAD_ATTR`
(13). 3.11 had 71.

Every member of a family has the same number of inline cache entries. For `LOAD_ATTR` that is 9
code units, or 18 bytes (3.11 had 4). The first entry is always a 16-bit **backoff counter**.

The generic form starts with a "specializing" micro-op (`bytecodes.c:2799`):

```c
specializing op(_SPECIALIZE_LOAD_ATTR, (counter/1, owner -- owner)) {
    if (ADAPTIVE_COUNTER_TRIGGERS(counter)) {
        PyObject *name = GETITEM(FRAME_CO_NAMES, oparg>>1);
        next_instr = this_instr;
        _Py_Specialize_LoadAttr(owner, next_instr, name);
        DISPATCH_SAME_OPARG();
    }
    OPCODE_DEFERRED_INC(LOAD_ATTR);
    ADVANCE_ADAPTIVE_COUNTER(this_instr[1].counter);
}
```

`_Py_Specialize_LoadAttr` (`specialize.c:999`) looks at the actual object. If it finds a case it
knows, it writes the guard data into the cache and overwrites the opcode byte
(`specialize()`, `specialize.c:364`). Then the counter is set to a **cooldown** of 52
(`ADAPTIVE_COOLDOWN_VALUE`, `pycore_code.h:463`). If it fails, `unspecialize()` (`:378`) puts the
generic opcode back and grows the wait exponentially.

The specialized form is a list of **guards** followed by the fast path. `LOAD_ATTR_INSTANCE_VALUE`
(`bytecodes.c:2879`) is:

```c
macro(LOAD_ATTR_INSTANCE_VALUE) =
    unused/1 + // Skip over the counter
    _RECORD_TOS_TYPE +
    _GUARD_TYPE_VERSION +                  // type(owner)->tp_version_tag == cached version?
    _CHECK_MANAGED_OBJECT_HAS_VALUES +     // instance still uses inline values?
    _LOAD_ATTR_INSTANCE_VALUE +            // value = *(owner + cached offset)
    POP_TOP + unused/5 + _PUSH_NULL_CONDITIONAL;
```

The **type version tag** plays the role of V8's hidden class (Map). Every class gets a 32-bit
version number, and any change to the class (assigning a method, changing `__bases__`) gives it a
new one. So one integer compare proves "this object's class still has the same attribute lookup
rules". The second guard proves that the attribute values are still stored inline in the object
(section 3). After that, the load is a single read at a fixed byte offset.

A failed guard is a **deopt**. In the generated C, `DEOPT_IF` turns into
`JUMP_TO_PREDICTED(LOAD_ATTR)` (`generated_cases.c.h:8989`). That jumps into the *generic*
`LOAD_ATTR` body at the label `PREDICTED_LOAD_ATTR` (`:8677`), right before its counter check. So
each miss runs the slow path once **and** counts down the counter. After enough misses the
instruction re-specializes for whatever it is seeing now.

```mermaid
flowchart TD
    start["compiler emits LOAD_ATTR<br/>cache: counter = warmup 1, rest zero"] --> gen["generic LOAD_ATTR runs<br/>_SPECIALIZE_LOAD_ATTR checks counter"]
    gen -- "counter not zero" --> slow["slow path _LOAD_ATTR,<br/>counter - 1"]
    slow --> gen
    gen -- "counter zero" --> try{"_Py_Specialize_LoadAttr:<br/>known case?"}
    try -- "no" --> back["unspecialize: keep LOAD_ATTR,<br/>counter = next backoff value"]
    back --> gen
    try -- "yes" --> spec["opcode byte = LOAD_ATTR_INSTANCE_VALUE<br/>cache = type version + offset<br/>counter = cooldown 52"]
    spec --> run{"guards pass?<br/>type version, inline values valid"}
    run -- "yes" --> fast["fast path: one load at owner + offset"]
    run -- "no: deopt" --> miss["JUMP_TO_PREDICTED: run the generic<br/>body once, counter - 1"]
    miss -- "counter reaches zero" --> try
```

The counter format changed between versions. In 3.14 it is "a 12-bit unsigned 'value' and a 4-bit
'backoff' field" (`pycore_backoff.h` at `v3.14.7`). On `main` it is 13 + 3 bits, and the reset
values are primes minus one: `value_and_backoff_next[] = {1, 6, 30, 126, 508, 2052, 8190}`
(`pycore_backoff.h:48-57`). The comment says they are chosen so that "`x + 1` is near to `2**(2*b+1)`
and x + 1 is prime".

### Experiment: watching an instruction specialize

`dis.dis(f, adaptive=True)` shows the bytecode as it is *now*, after rewriting. On 3.14.7:

```python
class P:
    def __init__(self, x, y): self.x = x; self.y = y
def f(p, n):
    t = 0
    for i in range(n):
        t = t + p.x * i
    return t
```

| Instruction | cold | after `f(P(1,2), 100)` | after 200 calls with `Q()` (float `x`, other class) |
|---|---|---|---|
| `RESUME` | `RESUME` | `RESUME_CHECK` | `RESUME_CHECK` |
| `LOAD_GLOBAL range` | `LOAD_GLOBAL` | `LOAD_GLOBAL` | `LOAD_GLOBAL_BUILTIN` |
| `CALL 1` | `CALL` | `CALL` | `CALL_BUILTIN_CLASS` |
| `FOR_ITER` | `FOR_ITER` | `FOR_ITER_RANGE` | `FOR_ITER_RANGE` |
| `LOAD_ATTR x` | `LOAD_ATTR` | `LOAD_ATTR_INSTANCE_VALUE` | `LOAD_ATTR_INSTANCE_VALUE` (for `Q` now) |
| `p.x * i` | `BINARY_OP` | `BINARY_OP_MULTIPLY_INT` | `BINARY_OP_EXTEND` |
| `t + ...` | `BINARY_OP` | `BINARY_OP_ADD_INT` | `BINARY_OP_ADD_FLOAT` |
| `JUMP_BACKWARD` | `JUMP_BACKWARD` | `JUMP_BACKWARD_NO_JIT` | `JUMP_BACKWARD_NO_JIT` |

The instructions inside the loop specialized during the first call. `LOAD_GLOBAL range` and `CALL`
run once per call, so they specialized only on a later call. `float * int` has no dedicated
opcode, so it became `BINARY_OP_EXTEND`, which calls a function pointer stored in the cache.

To see the cache I read the raw bytes of `g.__code__._co_code_adaptive` for `def g(o): return
o.x`. The words after the opcode are `[counter, version_lo, version_hi, offset]`:

```
cold             LOAD_ATTR                [17, 0, 0, 0]        counter 17 = value 1, backoff 1
after P x10      LOAD_ATTR_INSTANCE_VALUE [832, 86, 2, 24]     832 = 52 << 4: cooldown 52
after +1 Q call  LOAD_ATTR_INSTANCE_VALUE [816, 86, 2, 24]     a miss: value 51
after +10 Q      LOAD_ATTR_INSTANCE_VALUE [656, 86, 2, 24]     value 41
after +52 Q      LOAD_ATTR_INSTANCE_VALUE [832, 87, 2, 24]     re-specialized: type version 86 -> 87
```

The type versions are `2<<16 | 86` = 131,158 for `P` and 131,159 for `Q`. Byte offset 24 is the
first inline value slot, just after the 16-byte object header and the 8-byte values header (section 3).

**Side finding: the slot order comes from the compiler, not from assignment order.** For
`class Q: def __init__(self): self.y = 0; self.x = 2`, `x` is cached at offset 24, which is slot 0,
even though `y` was assigned first. The compiler records `Q.__static_attributes__ == ('x', 'y')`
(sorted), and `_PyDict_NewKeysForClass` (`dictobject.c:7356`) pre-fills the class's shared keys from
that tuple (`:7377`). With `a, b, x` the offset was 40 (slot 2). In V8 the order of assignment
picks the hidden class ([05-v8.md](05-v8.md) section 2). In CPython the class decides the layout up
front, and instances that assign in a different order still share it. Section 3 measures this.

### Experiment: polymorphic call sites

The same `t += objs[i & 3].x` loop with 1, 2 or 4 classes that all have `x` in slot 0. Best of
5, 2M iterations, ns per iteration of the whole loop:

| | 1 class | 2 classes alternating | 4 classes |
|---|---|---|---|
| 3.14.7 | 22.1 | 29.9 | 27.1 |
| 3.15.0rc2 | 22.8 | 25.2 | 27.0 |
| 3.14.7t | 24.8 | 28.8 | 30.7 |

There is no polymorphic state as in V8 (which keeps up to 4 maps per site). A CPython site holds
**one** type version, and when it sees others it deopts and re-specializes again and again. In
this loop that costs 3–8 ns per iteration, which is small because the generic `LOAD_ATTR` is
itself decent. These numbers come from a shared CPU, so take them as rough.

## 2. Objects and reference counting

### The header

Every object starts with a `PyObject` header (`Include/object.h:127`). In the default build it is
16 bytes: a reference count and a type pointer. On 64-bit systems the refcount word is split:

```c
struct _object {
    union {
        int64_t ob_refcnt_full;
        struct {
            uint32_t ob_refcnt;
            uint16_t ob_overflow;
            uint16_t ob_flags;
        };
    };
    PyTypeObject *ob_type;
};
```

Objects that take part in the cycle GC also have a 16-byte `PyGC_Head` (two list pointers) *in
front of* the object. Instances of normal classes have two more pointers in front of that, for the
`__dict__` and the weakref list (`MANAGED_DICT_OFFSET` = -3 words, `MANAGED_WEAKREF_OFFSET` = -4
words, `pycore_object.h:911`; the pre-header size is computed in `_PyType_PreHeaderSize`, `:838`).

Measured on 3.14.7 with `sys.getsizeof`: `object()` 16, `int 1` 28, `2**64` 36, `float` 24, empty
list 56, empty tuple 48. On 3.14.7t the same objects are **16 bytes bigger** (`object()` 32,
float 40), because the free-threaded header is 32 bytes (see below).

### Immortal objects (PEP 683, since 3.12)

`None`, `True`, small ints, the empty string and the built-in types are used everywhere, so their
refcount fields used to be written all the time. Each write dirties a cache line, and after a
`fork()` it also forces a copy of the memory page. Since 3.12 these objects are **immortal**:
`Py_INCREF` and `Py_DECREF` see a special value and do nothing. `Include/refcount.h:24-47`:

> In 64+ bit systems, any object whose 32 bit reference count is >= `2**31` will be treated as
> immortal. ... we set the initial value near the middle of the range (`2**31`, `2**32`). That way the
> refcount can be off by ~1 billion without affecting immortality.

```c
#define _Py_IMMORTAL_INITIAL_REFCNT (3ULL << 30)
```

The incref (`refcount.h:286`) is `if (cur_refcnt >= _Py_IMMORTAL_INITIAL_REFCNT) return;
op->ob_refcnt = cur_refcnt + 1;`. The immortality test for decref is just "is the low 32-bit word
negative" (`_Py_IsImmortal`, `(int32_t)op->ob_refcnt < 0`).

**Experiment** (`sys.getrefcount`, which adds 1 for its own argument):

| object | 3.11.6 | 3.14.7 | 3.14.7t |
|---|---|---|---|
| fresh `object()` | 2 | 2 | 2 |
| after 3 refs from a list | 5 | 5 | 5 |
| `None` | 3,669 | **3,221,225,472** (`0xc0000000`) | 3,221,225,472 |
| `None` after `[None] * 1_000_000` | 1,003,667 | 3,221,225,472 (unchanged) | 3,221,225,472 |
| small int `7` | 1,000,000,016 | 3,221,225,472 | 3,221,225,472 |
| `''` | 1,000,000,048 | 3,221,225,472 | 3,221,225,472 |
| `int` (the type) | 71 | 3,221,225,472 | 3,221,225,472 |
| `sys` module | 57 | 72 | **1,152,921,504,606,847,047** |

`0xc0000000` is `3 << 30`. In 3.11, a million new references to `None` really did add a million.
In 3.14 the count does not move at all. 3.11 already gave static objects a fake count of about
10⁹ so that it could never reach zero, but it still wrote to the field on every incref.

The odd number for `sys` in 3.14t is **deferred reference counting**, a free-threading feature.
Modules, functions, code objects and some types get `_Py_REF_DEFERRED` (`PY_SSIZE_T_MAX / 8`,
`pycore_object.h:28`) added to their shared count (`_PyObject_SetDeferredRefcount`,
`object.c:2815`). The interpreter can then push them on the stack without touching the count, and
the GC adds up the real references when it runs. 0x0FFFFFFFFFFFFFFF + 72 = 0x1000000000000047,
which is exactly what was printed.

### Free-threaded objects: biased reference counting

Without the GIL, two threads may change the same refcount at the same moment. Making every
incref an atomic instruction would slow down all code, even code with one thread. PEP 703 uses
**biased reference counting** instead: most objects are only ever touched by the thread that
created them, so that thread gets a cheap non-atomic counter. The free-threaded header
(`object.h:156`) is 32 bytes:

```c
struct _object {
    uintptr_t ob_tid;           // owning thread id (or zero)
    uint16_t ob_flags;
    PyMutex ob_mutex;           // per-object lock
    uint8_t ob_gc_bits;         // gc-related state
    uint32_t ob_ref_local;      // local reference count
    Py_ssize_t ob_ref_shared;   // shared (atomic) reference count
    PyTypeObject *ob_type;
};
```

```mermaid
flowchart TD
    inc["Py_INCREF(op), free-threaded build<br/>refcount.h:271"] --> imm{"ob_ref_local + 1 == 0?<br/>(local is UINT32_MAX)"}
    imm -- "yes: immortal" --> done["do nothing"]
    imm -- "no" --> own{"op->ob_tid == my thread id?"}
    own -- "yes: owner" --> loc["plain store: ob_ref_local + 1<br/>no atomic instruction"]
    own -- "no: other thread" --> sh["atomic add to ob_ref_shared<br/>(count << 2, low 2 bits are flags)"]
    loc --> dec["on Py_DECREF by owner:<br/>local reaches 0"]
    dec --> merge["_Py_MergeZeroLocalRefcount:<br/>fold local into shared,<br/>ob_tid = 0, flags = MERGED"]
    sh --> neg["non-owner Py_DECREF: shared - 1, which may go negative.<br/>If shared was already 0: mark QUEUED and<br/>hand the object to the owner thread to merge<br/>(object.c:379, pycore_brc.h)"]
```

**Experiment** on 3.14.7t: I read the header with `ctypes` while two threads take references to
one list:

```
main thread ident 0x7f2006776740
  new list in main thread                 tid=0x7f2006776740 local=2 shared=0 (flags 0)  getrefcount=2
  +5 refs from main thread                tid=0x7f2006776740 local=7 shared=0 (flags 0)  getrefcount=7
  +7 refs taken in other thread           tid=0x7f2006776740 local=6 shared=8 (flags 1)  getrefcount=14
  back in main                            tid=0x7f2006776740 local=7 shared=7 (flags 1)  getrefcount=14
  other thread's refs dropped (from main) tid=0x0 local=0 shared=7 (flags 3)  getrefcount=7
  None (immortal)                         tid=0x0 local=4294967295 shared=0 (flags 0)  getrefcount=3221225472
  sys module (deferred)                   tid=0x7f2006776740 local=79 shared=1152921504606846975 ...
```

The references taken in the second thread went to `shared`, and the owner's went to `local`. When
the main thread dropped the 7 references the *other* thread had taken, `local` fell to 0. The
object was then **merged**: `ob_tid` became 0, the flags became 3 (`_Py_REF_MERGED`,
`refcount.h:88`), and from then on all refcounting on it is atomic. `getrefcount` (local + shared)
stayed correct the whole time.

## 3. Dicts, and how instances store attributes

### The compact ordered dict

Since 3.6 a dict has two arrays (`dictobject.c:9-50`):

- `dk_indices`: the real hash table. Each slot is an index into `dk_entries`, or `DKIX_EMPTY (-1)`,
  or `DKIX_DUMMY (-2)` for a deleted key. The index width grows with the table: 1 byte while
  `dk_size <= 128`, then 2, 4, 8 bytes.
- `dk_entries`: the `(hash, key, value)` triples, **appended in insertion order**. So iteration
  order is just array order, and that is why dicts are ordered.

Only `USABLE_FRACTION(n) = (n << 1)/3` (`:590`) entries exist for an index table of size `n`, so the
big 24-byte entries are allocated for 2/3 of the slots, not all of them. Collisions are resolved by
open addressing with `perturb` (`PERTURB_SHIFT 5`, `:338`): `j = (5*j) + 1 + perturb;
perturb >>= 5`. Over time every bit of the hash affects the probe sequence. When all keys are
strings, the dict uses `PyDictUnicodeEntry` (`pycore_dict.h:93`), which stores only key and value,
16 bytes, because strings cache their own hash.

```mermaid
flowchart TD
    d["PyDictObject<br/>ma_used = 3, ma_keys, ma_values"] --> k["PyDictKeysObject<br/>dk_log2_size = 3, dk_kind, dk_version, dk_usable, dk_nentries"]
    k --> idx["dk_indices: 8 slots of int8 (example values)<br/>[-1, 2, -1, 0, -1, -1, 1, -1]<br/>slot = hash and 7, then perturb probing"]
    k --> ent["dk_entries, insertion order<br/>0: key a, value 1<br/>1: key b, value 2<br/>2: key c, value 3<br/>3, 4: free (usable = 5)"]
    idx -. "index 0" .-> ent
```

`dk_version` (`pycore_dict.h:224`) is what makes `LOAD_GLOBAL_MODULE` cheap. The specializer
caches the module dict's keys version and an entry index. The guard is one compare, and any new
key resets the version to 0. The globals keys only change when a global is added or deleted.
Re-assigning an existing global only changes a value, so the version stays.

**Experiment: growth** (3.14.7, `sys.getsizeof` while inserting string keys):

```
n=0 64 | n=1 -> 184 | n=6 -> 272 | n=11 -> 464 | n=22 -> 832 | n=43 -> 1584 | n=86 -> 3328
n=171 -> 6576 | n=342 -> 13056 | n=683 -> 26032
5 int keys: 224 bytes    5 str keys: 184 bytes
```

The table grows to `GROWTH_RATE(d) = used*3` (`:637`) when the usable entries run out, so the
jumps come at 6, 11, 22, 43... The first is when the 6th key arrives, because a size-8 table holds 5.
The arithmetic for 184: a 64-byte dict object (including the GC header) plus a 120-byte keys
object (32 header + 8 one-byte indices + 5 × 16-byte unicode entries). With int keys the entries are
24 bytes, which gives 64 + 32 + 8 + 120 = 224 (my arithmetic, matches the measurement).

### Key-sharing dicts and inline values

PEP 412 (3.3) let all instances of a class share one **keys** object and keep only a values array
each. Since 3.13 the values live **inside the instance itself** (`Py_TPFLAGS_INLINE_VALUES`,
`object.h:472`), and the `__dict__` object is only created if someone asks for it. The class owns
the shared keys (`ht_cached_keys`), and each instance has a `_dictvalues` block right after its
header (`pycore_dict.h:273`):

```c
struct _dictvalues {
    uint8_t capacity;
    uint8_t size;
    uint8_t embedded;
    uint8_t valid;
    PyObject *values[1];
};
```

That is why `LOAD_ATTR_INSTANCE_VALUE` read offset 24: 16 bytes of `PyObject` header plus the
8-byte `_dictvalues` header (4 bytes plus padding), then `values[0]`. Each instance also keeps a
small insertion-order array, so `vars(o)` still lists keys in the order that instance assigned
them.

```mermaid
flowchart TD
    cls["class P<br/>tp_version_tag = 131158<br/>ht_cached_keys"] --> sk["shared keys, DICT_KEYS_SPLIT<br/>pre-filled from __static_attributes__<br/>slot 0: a, slot 1: b, slot 2: c<br/>max 30 keys"]
    i1["instance 1<br/>pre-header: weakrefs, dict ptr = NULL<br/>GC head, refcnt, type<br/>values header (valid = 1)<br/>values: 1, 2, 3"] --> cls
    i2["instance 2<br/>same layout<br/>values: 7, 8, 9"] --> cls
    i3["instance with vars(i3) called<br/>dict object created,<br/>still pointing at the inline values"] --> cls
```

**Experiment: bytes per object**, from `tracemalloc` for 20,000 objects with the list slot removed:

| What | 3.14.7 | 3.11.6 |
|---|---|---|
| instance of `P` (3 attrs set in `__init__`) | **96.8** | 96.8 |
| same, but half the instances assign in a different order | 96.8 | 96.8 |
| instance whose attrs are set from outside the class (`o = Dyn(); o.a = 1 ...`) | 96.8 | 96.8 |
| `P` instance after `vars(o)` (materializes a dict object) | 160.4 | 160.4 |
| half the instances also get one of 100 extra attribute names | **280.3** | 234.4 |
| plain `{"a": 1, "b": 2, "c": 3}` | **184.4** | 184.6 |
| `__slots__ = ("a","b","c")` instance (from an earlier run) | 56.5 | 56.5 |

An instance with three attributes costs about half of a dict with the same three keys. Unlike V8
([05-v8.md](05-v8.md) section 2), a different assignment order did **not** cost anything: the slots
are chosen by key, not by order. What does hurt is too many different attribute names. The shared
keys stop at `SHARED_KEYS_MAX_SIZE 30` (`pycore_dict.h:264`), and after that new instances get a full
private dict. With one object I saw `vars(b)` jump from 296 to 1,584 bytes when the 30th attribute
was added.

The header comment of `dictobject.c` (`:102-105`) still says "split keys have a maximum size of
16". The code says 30, so the comment is out of date, much like the old comment in Lua's `ltable.c`.

`sys.getsizeof` gives the wrong answer here. It reports 48 for a `P` instance, which leaves out the
inline values and the pre-header. For `vars(p)` it reports 296 bytes for any instance with 1 to 29
attributes. Use `tracemalloc` for real sizes.

## 4. The cycle collector: generations, and the incremental GC that was reverted

Reference counting frees most objects the moment the last reference goes away. It never frees
**cycles** (`a.other = b; b.other = a`). For those CPython runs a separate tracing collector over
**container objects only** (objects that can hold references: lists, dicts, instances...). Ints and
strings are not tracked.

### How it finds cycles without knowing the roots

CPython does not know where its roots are: C extensions hold `PyObject*` in places the GC can't
see. So it never marks from roots. It works out reachability from the refcounts instead
(`gc.c:165-200`, `deduce_unreachable` around `:1176-1216`):

1. `update_refs`: copy each tracked object's refcount into a scratch field `gc_refs`.
2. `subtract_refs`: for every reference *between* tracked objects in the generation, subtract 1
   from the target's `gc_refs`. What's left is the number of references from **outside** the
   generation: from C code, the stack, or older objects.
3. `move_unreachable`: objects with `gc_refs > 0` are reachable, and so is everything they point
   to. The rest are garbage cycles.
4. Run finalizers, handle weakrefs, then `tp_clear` the garbage. Reference counting frees the rest.

```mermaid
flowchart TD
    a["young generation:<br/>container objects allocated since the last collection"] --> u["update_refs:<br/>gc_refs = ob_refcnt"]
    u --> s["subtract_refs:<br/>for each pointer inside the set, target gc_refs - 1"]
    s --> m{"gc_refs > 0?"}
    m -- "yes: referenced from outside" --> r["reachable: mark it and everything<br/>it points to (move_unreachable)"]
    m -- "no" --> t["tentatively unreachable"]
    r --> p["survivors move to the next generation"]
    t --> f["finalizers, weakref callbacks,<br/>then tp_clear breaks the cycles"]
```

### Generations (3.13, and 3.14.5 onward)

Three generations. A collection of generation 0 starts when the allocations of tracked objects
minus deallocations exceed `threshold0` (`_PyObject_GC_Link`, `gc.c:1995`). The default became
**2000** in 3.13 (3.11 used 700: `gc.get_threshold()` gave `(700, 10, 10)` on 3.11.6 and
`(2000, 10, 10)` on 3.14.7). Every 10 young collections one generation-1 collection runs. A full
collection (generation 2) also needs a second condition, from `gc_select_generation`
(`gc.c:1318-1359`): it only runs when the objects waiting since the last full collection are at least
25% of the long-lived total ("This heuristic was suggested by Martin von Löwis on python-dev in
June 2008"). Without that rule, building a big list of objects would take quadratic time.

### The incremental GC: shipped in 3.14.0, reverted in 3.14.5

3.14.0 shipped an **incremental** collector with two generations. Each collection scanned the
young objects plus a slice of the old generation, and to make that safe it took the transitive
closure of everything reachable from the slice (`InternalDocs/garbage_collector.md` at `v3.14.4`,
"Optimization: incremental collection"). The goal was shorter pauses. It was reverted. I checked
`Python/gc.c` at each tag: the words `incremental`/`visited_space` appear 66 times in v3.14.0
through v3.14.4 and **0 times** in v3.14.5, v3.14.6, v3.14.7, v3.15.0rc2 and `main`. The revert is
PR gh-148687 (merged 2026-04-23, "Forward-port generational GC") for issue gh-142516, a memory leak
report against 3.14. The announcement on discuss.python.org ("Reverting the incremental GC in
Python 3.14 and 3.15", 2026-04-16) gives the reason: "a number of reports of significant memory
pressure in production environments". In the same thread Neil Schemenauer reports that his
benchmarks found smaller maximum pauses with the incremental GC, but "process memory use can be
dramatically higher (5x was the worst case I saw)" when much cyclic garbage is created. That is
what the docs and the discussion say. I did not test the 5× figure myself.

The free-threaded build has its own collector (`Python/gc_free_threading.c`). It has **no
generations**: every collection stops all threads and walks the whole heap by visiting the
mimalloc heaps (`gc_visit_heaps_lock_held`, `:370`). To avoid quadratic behaviour it waits until
new allocations reach a quarter of the live objects (`gc_should_collect`, `:2018`: `if (count <
gcstate->long_lived_total / 4) return false;`).

### Experiment: a cycle-heavy workload

2,000,000 iterations that each create a 2-object cycle plus a list, first with no other data, then
with 1,000,000 long-lived `[i, str(i)]` lists alive. GC time comes from `gc.callbacks` (start/stop),
measured in **CPU time**. Peak RSS is from `getrusage`. Two runs each, both shown:

| 1M live objects | 3.11.6 | 3.14.4 (incremental) | 3.14.7 (generational again) | 3.14.7t (free-threaded) |
|---|---|---|---|---|
| loop CPU time | 0.87 / 0.75 s | 1.61 / 1.73 s | 0.71 / 0.66 s | 1.27 / 1.14 s |
| collections | 7,051 gen0 + 641 gen1 | 2,998 (all reported as gen 1) | 2,644 gen0 + 240 gen1 | 11 |
| total GC CPU | 0.47 / 0.41 s | 1.27 / 1.44 s | 0.45 / 0.41 s | 0.90 / 0.80 s |
| longest pause | 0.3 / 0.3 ms | **163.5 / 195.8 ms** | 0.5 / 0.3 ms | 86.6 / 82.6 ms |
| pauses > 100 ms | 0 | **6** | 0 | 0 |
| peak RSS | 186 MB | 224 MB | 172 MB | 261 MB |

```mermaid
xychart-beta
    title "Longest GC pause, ms CPU (worse of 2 runs)"
    x-axis ["3.11.6", "3.14.4 incremental", "3.14.7 generational", "3.14.7t free-threaded"]
    y-axis "ms" 0 --> 200
    bar [0.3, 195.8, 0.5, 86.6]
```

With no long-lived data the versions were close: total GC CPU 0.40 s (3.11), 0.57 s (3.14.4), 0.48 s
(3.14.7), 0.43 s (3.14.7t), on a single wall-clock run.

What the numbers show:

- With a big live heap, the **incremental** GC of 3.14.4 was the *worst* on both counts here: 3×
  the GC CPU and six pauses over 100 ms. This is the opposite of its purpose. My guess at the
  reason (not verified in the code): the 1M live lists all hang off **one** big list. The
  increment must include the transitive closure of whatever it scans, so a slice that touches that
  list pulls in the whole million objects.
- The restored **generational** GC never paid for the live data: young collections only scan new
  objects, and the 25% rule kept generation 2 from running at all (`by_gen` had no gen 2).
- The **free-threaded** GC collected only 11 times, but each time it scanned the whole heap with
  all threads stopped, so every pause was 70–90 ms.
- 3.11 ran more collections than 3.14.7 (7,692 vs 2,884) because its threshold was 700, not 2,000.

Compare Go ([09-go-runtime.md](09-go-runtime.md) section 3). Go runs a concurrent mark phase,
because it has no reference counts to lean on. CPython does almost all of its freeing through
refcounts, and its tracing GC only has to find cycles. It runs with the world stopped, in the
thread that allocated.

## 5. The allocator: pymalloc arenas and pools, mimalloc in the free-threaded build

Most Python objects are small and short-lived. `pymalloc` (`Objects/obmalloc.c`) serves every
request of **512 bytes or less** (`SMALL_REQUEST_THRESHOLD 512`, `pycore_obmalloc.h:163`). Larger
ones go to the system `malloc`. The sizes on 64-bit (`pycore_obmalloc.h`):

| Level | Size | What it is |
|---|---|---|
| arena | **1 MiB** (`ARENA_BITS 20`, `:220`; 2 MiB with huge pages) | `mmap`ed chunk, given back to the OS when completely empty |
| pool | **16 KiB** (`POOL_BITS 14`, `:236`) | holds blocks of a single size class |
| block | 16, 32, 48 ... 512 bytes (`ALIGNMENT 16`, `:138`) | 32 size classes |

The table in the header comment (`:103-116`) still lists 8-byte steps (`1-8 -> 8`, `9-16 -> 16`),
which is the 32-bit layout. On 64-bit the classes are 16 bytes apart, as the `_debugmallocstats`
output below shows.

The fast path in `pymalloc_alloc` (`obmalloc.c:2503`) is a few lines:
`size = (nbytes - 1) >> ALIGNMENT_SHIFT; pool = usedpools[size + size]; bp = pool->freeblock;`.
New pools come from the **most-full** arena that still has room (`allocate_from_new_pool`, `:2367`,
which keeps arenas sorted by free pools in `nfp2lasta`). That leaves the emptier arenas a chance to
become completely empty, so they can be returned to the OS.

**Experiment:** `sys._debugmallocstats()` on 3.14.7 after making 100,000 `(i, i+1)` tuples and
100,000 floats:

```
Small block threshold = 512, in 32 size classes.
class   size   num pools   blocks in use  avail blocks
    1     32         589          300092           298     <- 100k floats (24 B) + ~200k ints (28 B)
    3     64         415          105742            83     <- 2-tuples: 48 B + 16 B GC header
# arenas allocated current         =                   18
18 arenas * 1048576 bytes/arena    =           18,874,368
# bytes in allocated blocks        =           17,393,968
# bytes lost to quantization       =               24,064
```

The free-threaded build replaces pymalloc with **mimalloc** (vendored in `Objects/mimalloc/`).
Each thread has its own heaps, so allocation needs no lock, and objects are split into four heaps
(`pycore_mimalloc.h:13-16`): `_Py_MIMALLOC_HEAP_MEM`, `_OBJECT` (non-GC), `_GC` and `_GC_PRE`. The
split is what lets the free-threaded GC find every container by walking the GC heaps, without a
linked list through the objects. On 3.14.7t `_debugmallocstats` prints mimalloc's view instead
(`Small block threshold = 16384, in 73 size classes`).

**Experiment: allocator speed.** Build 200,000 3-tuples in a list and free them, 10 times. Best of
5, ns per tuple including the list comprehension:

| | run 1 | run 2 |
|---|---|---|
| 3.14.7 `PYTHONMALLOC=pymalloc` (default) | 56.8 | 53.1 |
| 3.14.7 `PYTHONMALLOC=malloc` (glibc) | 84.2 | 70.9 |
| 3.14.7 `PYTHONMALLOC=mimalloc` | 39.6 | 35.1 |
| 3.14.7t (mimalloc) | 41.0 | 34.4 |

With a loop that frees each object right away (`x = (i, i)`), all three allocators were within 10%
of each other: 45–50 ns. Per-type **freelists** (tuples, floats, lists) catch those objects before
they reach any allocator. Mass allocation, as in the table, does reach the allocator, and there
mimalloc beat pymalloc on this machine.

## 6. The GIL, and the free-threaded build

### The GIL

In the default build, a thread must hold the **global interpreter lock** to run bytecode. The GIL
protects everything at once: refcounts, dicts, lists, the allocator. The protocol is described at the
top of `Python/ceval_gil.c` (`:20-50`). A thread that wants the GIL waits `interval` (default 5 ms,
`sys.getswitchinterval()` = 0.005). If it still doesn't have the GIL after that wait, it sets
`_PY_GIL_DROP_REQUEST_BIT` in the holder's **eval breaker** (`take_gil`, `:286`, `:335-362`). The
holder checks the eval breaker at `RESUME` and backward jumps (`_CHECK_PERIODIC` in the
`JUMP_BACKWARD` macro). It then drops the GIL and, with `FORCE_SWITCHING`, waits until another
thread has actually taken it.

### Free threading (PEP 703; 3.13 experimental, 3.14 supported)

The `t` builds remove the GIL. Three mechanisms take its place, all of them in the sources:

| Problem the GIL used to solve | Replacement in 3.14t |
|---|---|
| refcount races | biased refcounting (section 2), immortal objects, deferred refcounts for functions, modules, code |
| dict/list/set internal consistency | a 1-byte `PyMutex ob_mutex` **in every object header** and "critical sections": `Py_BEGIN_CRITICAL_SECTION(mp)` appears 51 times in `dictobject.c`, for example around `_PyDict_SetItem_Take2` (`:2892`) |
| readers seeing freed memory | lock-free reads for dict/list lookups (`_Py_TryIncrefCompare...`), plus **QSBR** (`InternalDocs/qsbr.md`) to delay freeing old arrays until every thread has passed a quiescent point |
| allocator thread safety | mimalloc with per-thread heaps |
| specialization races | since 3.14 specialization is on in free-threaded mode too (it was off in 3.13t, per the 3.14 What's New), using atomic loads of the version tags (`FT_ATOMIC_LOAD_UINT_RELAXED(tp->tp_version_tag)` in `_GUARD_TYPE_VERSION`) |

`PyMutex` (`pycore_lock.h`) is one byte with a `_Py_LOCKED` bit and a `_Py_HAS_PARKED` bit. A thread
that cannot get the lock spins up to `MAX_SPIN_COUNT = 40` times in free-threaded builds and then
**parks** in the "parking lot", a hash table of waiters (`Python/lock.c:20-29`). If a waiter has
waited longer than 1 ms, the unlocking thread hands the lock to it directly ("This avoids
starvation"). Critical sections are suspended when the thread would block
(`Include/cpython/critical_section.h:19-32`), which avoids deadlocks between two locked objects.

### Experiment: 1 vs 4 threads, GIL vs free-threaded, on one CPU

**This machine has one CPU.** Free threading cannot make anything faster here: four threads share
one core, so the best possible outcome is "the same total work in the same time". What one CPU
*can* show is the **overhead**: how much more CPU each unit of work costs with locks and atomics,
and how much the threads get in each other's way. Each job does 8M iterations in total, split across
the threads. Best of 5 CPU time per iteration, two separate runs (the chart shows their mean):

| workload | threads | 3.14.7 GIL (run 1 / 2) | 3.14.7t (run 1 / 2) | context switches GIL / t |
|---|---|---|---|---|
| private loop (`t += i*i % 7`) | 1 | 37.2 / 35.1 ns | 35.2 / 35.4 ns | 68 / 56 |
| | 4 | 40.6 / 37.8 ns | 35.2 / 35.1 ns | 387 / 129 |
| all threads write one dict | 1 | 27.5 / 27.9 ns | **33.2 / 33.2 ns** | 54 / 64 |
| | 4 | 27.9 / 27.8 ns | **39.0 / 41.1 ns** | 288 / **2,186** |
| allocate `[i, i]` lists | 1 | 22.2 / 22.3 ns | 22.9 / 22.0 ns | 39 / 41 |
| | 4 | 22.3 / 22.7 ns | 22.4 / 26.8 ns | 221 / 82 |

```mermaid
xychart-beta
    title "CPU ns/iteration: GIL (bars) vs free-threaded (line)"
    x-axis ["loop 1T", "loop 4T", "dict 1T", "dict 4T", "alloc 1T", "alloc 4T"]
    y-axis "ns per iteration" 0 --> 45
    bar [36.2, 39.2, 27.7, 27.9, 22.3, 22.5]
    line [35.3, 35.2, 33.2, 40.1, 22.5, 24.6]
```

Reading it:

- For pure computation on private data, the free-threaded build cost **nothing extra** here
  (35 ns vs 35–37 ns). The 3.14 What's New says "The performance penalty on single-threaded code in
  free-threaded mode is now roughly 5-10%". My loop is one simple case and doesn't contradict that.
  I did not test 3.13t.
- Writing to **one shared dict** costs +20% even with one thread (33.2 vs 27.7 ns): every
  `d[k] = v` now takes the dict's per-object lock. With 4 threads it costs +45%, and the context
  switches jump to about 2,000. The likely cause (an inference): when the OS preempts a thread
  while it holds the dict's mutex, the other threads park on it and must be woken later.
- With the GIL, 4 threads cost 8–9% more than 1 on the loop. That is the forced handover every
  5 ms (387 vs 68 switches). The free-threaded build lets the OS schedule the threads and switches
  less.
- `PYTHON_GIL=1` on the `t` build re-enables the GIL at startup. I ran it once, but only measured
  wall time, which was too noisy to use.

On a machine with several cores the "private loop" case is where free threading pays off: four
threads would finish in about a quarter of the wall time, while the GIL build would stay at one
core's worth. I could not measure that here.

## 7. Tier 2 and the copy-and-patch JIT

### From bytecode to micro-ops to machine code

A `JUMP_BACKWARD` that has run often enough (its own counter: `JUMP_BACKWARD_INITIAL_VALUE 4095` in
3.14, `4000` on `main`, `pycore_backoff.h:134`, chosen to be prime minus 1) starts **tier 2**. In
3.14 the optimizer **projects** a trace from the bytecode statically (`translate_bytecode_to_trace`
in `optimizer.c` at `v3.14.7`). 3.15 and `main` instead **record** the trace while the interpreter
runs it: `_JIT` (`bytecodes.c:3486`) calls `_PyJit_TryInitializeTracing` (`optimizer.c:1117`), and the
interpreter swaps in a tracing dispatch table (`InternalDocs/jit.md`, "The Trace Recorder").

Each bytecode becomes its **micro-ops** (the same `op`s the `macro`s were made of). Then
`_Py_uop_analyze_and_optimize` (`optimizer_analysis.c:805`) removes guards it can prove redundant,
inlines constants and drops unneeded uops. The result is an executor stored in `co_executors`, and
the `JUMP_BACKWARD` is overwritten with `ENTER_EXECUTOR`.

The JIT itself is **copy-and-patch**. At *build* time every micro-op from `executor_cases.c.h` is
dropped into `Tools/jit/template.c` and compiled by LLVM into a small object file with **holes**
(relocations) for runtime values such as the oparg, a cached pointer or the next jump target. The
result is `jit_stencils.h`. At *run* time `_PyJIT_Compile` (`jit.c:644`) copies each uop's stencil
into memory from `jit_alloc` (`mmap`, `:117`), fills in the holes (`patch_64`, `:326`), and makes the
memory executable with `mprotect(..., PROT_EXEC | PROT_READ)` (`:181`). No compiler runs at runtime.

```mermaid
sequenceDiagram
    participant I as tier 1 interpreter
    participant O as optimizer (optimizer.c)
    participant J as JIT (jit.c)
    participant X as machine code
    I->>I: JUMP_BACKWARD counter counts down from 4095
    I->>O: counter hit zero: build a trace of uops
    O->>O: guard elimination, constants inlined
    O->>J: _PyJIT_Compile(executor, uops)
    J->>J: copy one stencil per uop, patch holes, mprotect
    J-->>I: JUMP_BACKWARD replaced by ENTER_EXECUTOR
    I->>X: next iteration enters jitted code
    X->>X: loop runs in machine code (_JUMP_TO_TOP)
    X-->>I: guard fails: _EXIT_TRACE or _DEOPT back to tier 1
```

### Experiment: is it there, and does it help?

`sys._jit` exists in 3.14. On the uv builds: 3.14.7 `is_available() True, is_enabled() False`.
With `PYTHON_JIT=1`, `is_enabled()` is True. (`-I` mode ignores `PYTHON_*` variables, which cost me
one confusing run with the JIT silently off.) On 3.14.7t, `is_available()` is False.

`_opcode.get_executor(code, offset)` returns the executor. For
`for i in range(n): x = x * 0.5 + 1.25` on 3.14.7 it held **29 uops** and 4,096 bytes of machine
code (one page):

```
_START_EXECUTOR, _MAKE_WARM, _SET_IP, _CHECK_PERIODIC, _CHECK_VALIDITY,
_ITER_CHECK_RANGE, _GUARD_NOT_EXHAUSTED_RANGE, _ITER_NEXT_RANGE, _SET_IP, _STORE_FAST_2,
_LOAD_FAST_1, _CHECK_VALIDITY, _LOAD_CONST_INLINE, _GUARD_NOS_FLOAT, _BINARY_OP_MULTIPLY_FLOAT,
_LOAD_CONST_INLINE, _BINARY_OP_ADD_FLOAT, _SET_IP, _STORE_FAST_1, _JUMP_TO_TOP,
then stubs: _ERROR_POP_N, _DEOPT, _EXIT_TRACE ...
```

Guards are gone: there is one `_GUARD_NOS_FLOAT` for `x`, and none for the constants or for the
result of `x * 0.5`. The optimizer knows those are floats, so `_BINARY_OP_ADD_FLOAT` runs with no
guard at all. The 3.15.0rc2 trace for the same loop (35 uops) has `_BINARY_OP_ADD_FLOAT_INPLACE`,
which reuses the float object when nothing else references it. It also splits reference drops into
separate `_POP_TOP_FLOAT` uops, and the optimizer has turned several of them into `_POP_TOP_NOP`.

`objdump -D -b binary -mi386:x86-64` on `get_jit_code()` shows the stitched stencils. The patched
holes are visible as 64-bit constants:

```
  62:	48 b8 a0 44 40 e8 b8 	movabs $0x7fb8e84044a0,%rax    <- hole: instruction pointer for _SET_IP
  69:	7f 00 00
  6c:	49 89 44 24 38       	mov    %rax,0x38(%r12)        <- frame->instr_ptr = ...
  72:	49 8b 46 18          	mov    0x18(%r14),%rax        <- _CHECK_PERIODIC: read tstate eval_breaker
  76:	84 c0                	test   %al,%al
```

Timings, best of 7, CPU ms, two runs each (`PYTHON_JIT=0` / `1`):

| | 3.14.7 JIT off | 3.14.7 JIT on | 3.15.0rc2 JIT off | 3.15.0rc2 JIT on |
|---|---|---|---|---|
| int loop with `if`, 5M iterations | 153.7 / 152.4 | 157.5 / 161.3 | 166.4 / 164.2 | 155.9 / 172.5 |
| float loop, 5M | 86.2 / 94.8 | **111.5 / 104.4** | 80.3 / 95.6 | **57.7 / 59.1** |
| `fib(27)` (recursive calls) | 12.2 / 13.9 | 12.8 / 12.3 | 11.7 / 14.0 | 10.5 / 10.5 |

In **3.14** the JIT gave nothing here and made the float loop ~20% *slower*. That fits its
"experimental, off by default" status. In **3.15.0rc2** the float loop ran about **30% faster**
(58 vs 80–96 ms), while int code stayed the same. My guess at the reason, from the uops above and
not measured separately: the in-place float ops avoid allocating a new float on each iteration.
On `main` the stencils also pass three top-of-stack values in registers (`_tos_cache0.._tos_cache2`
in `Tools/jit/template.c`). That is not in the 3.14 code I read.

Compared with V8 ([05-v8.md](05-v8.md)), CPython's tier 2 is a much simpler design. It has no IR
and no register allocator, and the "compiler" is `memcpy` plus patching. Its guards come from the
same `bytecodes.c` definitions that tier 1 uses.

## Things that make CPython special

- **The interpreter is generated from one DSL file.** `bytecodes.c` defines each instruction as
  micro-ops with stack effects. The tier 1 interpreter, the tier 2 uop interpreter, the optimizer
  metadata and the JIT stencils are all generated from it.
- **Specialization lives inside the bytecode.** Instructions rewrite themselves (`LOAD_ATTR` →
  `LOAD_ATTR_INSTANCE_VALUE`) and keep their guard data in inline cache words. On a miss they go back
  to the generic body, a countdown from 52 decides when to re-specialize, and repeated failures back
  off exponentially. 84 specialized forms in 3.14.
- **The class decides the attribute layout, not the assignment order.** `__static_attributes__`
  pre-fills shared keys, the values live inline in the instance (96.8 bytes per 3-attribute
  instance vs 184 for a dict), and one type-version compare guards an attribute load.
- **Refcounting first, tracing second.** Most memory is freed the moment the last reference goes.
  The cyclic GC only finds cycles, and it works out reachability by *subtracting internal
  references from refcounts*, so it needs no root set. Immortal objects (refcount `0xc0000000`)
  skip refcount writes entirely.
- **The incremental GC was rolled back twice.** It was pulled just before 3.13.0, then shipped in
  3.14.0 and removed in a patch release, 3.14.5. In my test with a big live heap it was the slowest
  collector and had 160–196 ms pauses. The restored generational one stayed under 1 ms.
- **Free threading without a performance cliff.** Biased refcounts (owner thread non-atomic),
  1-byte per-object mutexes, QSBR and mimalloc. On one CPU, private-data code ran at the same speed
  as the GIL build, and a contended shared dict cost 20–45% more.
- **A JIT that is mostly `memcpy`.** Copy-and-patch stencils compiled by LLVM at build time. It
  was not faster in 3.14, but 30% faster on a float loop in 3.15.

## Where to start reading

1. `InternalDocs/README.md` and then `interpreter.md`, `compiler.md`, `garbage_collector.md`,
   `jit.md`, `qsbr.md`, `stackrefs.md`. These are recent and well written.
2. `Python/bytecodes.c`: search for `family(LOAD_ATTR` (`:2783`), `LOAD_ATTR_INSTANCE_VALUE`
   (`:2879`), `BINARY_OP_ADD_INT` (`:712`), `family(JUMP_BACKWARD` (`:3469`). Then look at the
   same instruction in `generated_cases.c.h` (`TARGET(LOAD_ATTR_INSTANCE_VALUE)`, `:8963`).
3. `Python/specialize.c`: `specialize`/`unspecialize` (`:364`, `:378`),
   `specialize_dict_access_inline` (`:634`), `_Py_Specialize_LoadAttr` (`:999`). Then
   `Include/internal/pycore_backoff.h`.
4. `Include/object.h` (`:127`, `:156`), `Include/refcount.h` (immortality `:24-47`, `Py_INCREF`
   `:255`), `Objects/object.c` (`_PyObject_SetDeferredRefcount`, `:2815`).
5. `Objects/dictobject.c` header comments (`:9-106`), `_PyDict_NewKeysForClass` (`:7356`),
   `Include/internal/pycore_dict.h` (`_dictvalues`, `:273`).
6. `Python/gc.c` (`:165-200` comment, `gc_select_generation` `:1318`), `Python/gc_free_threading.c`
   (`gc_should_collect` `:2018`).
7. `Objects/obmalloc.c` (`pymalloc_alloc` `:2503`) with `Include/internal/pycore_obmalloc.h`.
8. `Python/ceval_gil.c` (top comment, `take_gil` `:286`), `Include/internal/pycore_lock.h`,
   `pycore_critical_section.h`, `pycore_brc.h`.
9. `Python/optimizer.c`, `optimizer_analysis.c`, `jit.c`, `Tools/jit/template.c` and
   `Tools/jit/README.md`.
10. Try it:
    ```bash
    uv python install 3.14 3.14t 3.15
    python3.14 -c 'import dis; ...; dis.dis(f, adaptive=True)'   # before/after calling f
    python3.14 -c 'import sys; print(sys.getrefcount(None))'     # 3221225472: immortal
    python3.14 -c 'class Q:
        def __init__(s): s.y = 0; s.x = 1
    print(Q.__static_attributes__)'                              # ('x', 'y')
    python3.14 -c 'import sys; sys._debugmallocstats()'          # pymalloc arenas and pools
    PYTHON_JIT=1 python3.15 -c 'import sys; print(sys._jit.is_enabled())'
    python3.14t -c 'import sys; print(sys._is_gil_enabled())'    # False
    ```

---

[← 27. CRDTs](27-crdts.md) · [Index](README.md) · [29. JVM HotSpot →](29-jvm-hotspot.md)

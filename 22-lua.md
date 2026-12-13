# Lua: a classic gem in 30,000 lines of C

Source read: `lua/lua` (GitHub mirror of the Lua team's development repo) at `8cb93ba`
(2026-10-16). The code is Lua **5.5.1**: `lua.h:20-22` has `LUA_VERSION_MAJOR_N 5`,
`MINOR_N 5`, `RELEASE_N 1`.
Experiments: the official **lua-5.5.1** and **lua-5.4.8** tarballs from lua.org, built with
`make linux` (gcc 12.2, `-O2`; the 5.5.1 build took 9 s). I used the release tarballs because
the dev repo has no `luac.c`. The release core files match the repo: `lparser.c`, `ltable.c`,
`lstring.c`, `ldo.c`, `lapi.c` and `lopcodes.h` are identical, and `lvm.c`, `lcode.c` and `lgc.c`
differ by 5–20 diff lines. I also wrote small C programs linked against `liblua.a` to look at
internal structs. The test machine is a VM: 1 CPU shared with other jobs, so timings are best of
5–15 runs and still somewhat noisy.

## What it is

Lua is a small scripting language made to be **embedded inside a C program**. A game engine,
Redis, Neovim, nginx (OpenResty), Wireshark or a router firmware links Lua as a library. The
host program then lets users write scripts that call back into it. The whole implementation is
ANSI C. It has no dependencies beyond the C library.

The language itself has very few concepts:

- one data structure, the **table** (it serves as array, dictionary, object, module and namespace);
- first-class **functions with closures**;
- **coroutines** (functions that can pause and resume);
- **metatables**, which let you change what operators and indexing do for a table.

Analogy: most language runtimes are a full workshop. Lua is a Swiss army knife: one small
tool, and each part does several jobs.

Size check, `wc -l` on the repo (physical lines, comments included):

| Part | Files | Lines |
|---|---|---|
| Compiler | `llex`, `lparser`, `lcode`, `lopcodes` (+ `.h`, `lopnames.h`) | 5,846 |
| VM, calls, errors, metamethods, debug | `lvm`, `ldo`, `ltm`, `ldebug` (+ `.h`, `ljumptab.h`) | 5,033 |
| Objects: tables, strings, closures | `lobject`, `ltable`, `lstring`, `lfunc` (+ `.h`) | 3,928 |
| GC, memory, global state | `lgc`, `lmem`, `lstate` (+ `.h`) | 3,279 |
| C API, config, bytecode dump/undump, I/O streams | `lapi`, `lua.h`, `luaconf.h`, `llimits.h`, `ldump`, `lundump`, `lzio`, `lctype` ... | 4,335 |
| Standard library | `lauxlib`, `lbaselib`, `lstrlib`, `ltablib`, `liolib`, `loslib`, `lmathlib`, `lcorolib`, `ldblib`, `loadlib`, `lutf8lib`, `linit` | 8,287 |
| Standalone interpreter | `lua.c`, `onelua.c` | 931 |
| Internal test hooks | `ltests.c`, `ltests.h` | 2,414 |
| **Total** | 63 `.c`/`.h` files | **34,053** |

Without the test hooks the total is 31,639 lines. With blank lines and comment-only lines
removed it is about 22,800 (a rough `grep` filter, so the count is approximate). The largest
files are `ltests.c` (2,247), `lparser.c` (2,193), `lvm.c` (1,979), `lcode.c` (1,974),
`lstrlib.c` (1,900) and `lgc.c` (1,805).

```mermaid
flowchart TD
    host["Host program in C<br/>(game, editor, server)"] -- "lua_load, lua_call,<br/>push/pop on the C API stack" --> api["C API<br/>lapi.c"]
    api --> lex["Lexer<br/>llex.c"]
    lex -- "tokens, one at a time" --> parse["Parser + code generator, ONE pass<br/>lparser.c drives lcode.c<br/>no syntax tree"]
    parse -- "Proto: 32-bit instructions,<br/>constants, nested Protos" --> vm["Register VM<br/>luaV_execute, lvm.c"]
    vm --> objs["Values and objects<br/>TValue, Table, TString, closures, threads<br/>lobject.h, ltable.c, lstring.c, lfunc.c"]
    vm -- "calls C functions,<br/>resumes coroutines" --> ldo["Calls, errors, coroutines<br/>ldo.c (setjmp/longjmp)"]
    objs --> gc["Garbage collector<br/>incremental or generational, lgc.c"]
```

## 1. A one-pass compiler: no syntax tree

Most compilers parse source into an **abstract syntax tree (AST)** and then walk the tree to
emit code. SQLite does this: `parse.y` builds a tree and the planner walks it. V8 does it too.
Lua does not build a tree. The recursive-descent parser in `lparser.c` calls the code generator
in `lcode.c` **while it reads tokens**, so bytecode comes out as the source goes in.

What makes this work is a small struct, **`expdesc`** (`lparser.h`). It describes "the
expression I just parsed, which has not been put anywhere yet". Its kind (`expkind`) says where
the value is:

| kind | meaning |
|---|---|
| `VKINT`, `VKFLT`, `VKSTR`, `VNIL`, `VTRUE` ... | a constant, known at compile time, no code yet |
| `VLOCAL` | already sits in a register (`var.ridx`) |
| `VUPVAL` | is upvalue number `info` |
| `VINDEXED`, `VINDEXSTR`, `VINDEXI`, `VINDEXUP` | is `t[k]`: no instruction emitted yet, because the code doesn't yet know if it will be read or written |
| `VRELOC` | an instruction was emitted, but its destination register is not filled in yet |
| `VNONRELOC` | the value is in a fixed register |
| `VJMP` | is a comparison: a jump waiting to be patched |

So the "tree" is never stored. At any moment the parser holds just one `expdesc` per pending
operand on the C call stack. The code generator chooses the instruction as late as possible.
For example, it only decides between `GETFIELD` and `SETFIELD` once it sees whether an `=`
follows.

Key places:

- `luaY_parser` (`lparser.c:2171`) → `mainfunc` (`:2153`) → `statement` (`:2052`).
- Expressions use **precedence climbing**: `subexpr` (`lparser.c:1377`) with the `priority[]`
  table (`:1357`). The loop is "while the next operator binds tighter than `limit`":
  `luaK_infix(ls->fs, op, v)` before reading the right operand, then
  `luaK_posfix(ls->fs, op, v, &v2, line)` after.
- `luaK_code` (`lcode.c:384`) appends one instruction: `f->code[fs->pc++] = i;`.
- Registers are a stack inside the function frame. `luaK_reserveregs` (`lcode.c:488`) bumps
  `fs->freereg`, and `freereg` (`:499`) gives back a temporary only if it is above the local
  variables. Locals are simply the lowest registers. The limit is `#define MAXVARS 200`
  (`lparser.c:35`). My first generated test file hit it: `too many local variables (limit is
  200) in main function`.
- Constant folding happens in `constfolding` (`lcode.c:1419`), still inside the same pass.
- Name lookup: `singlevaraux` (`lparser.c:476`) searches the current function's locals, then
  recursively the enclosing functions. If a name is found in an outer function it becomes an
  upvalue (`newupvalue`, `:382`). If it is not found anywhere, it is a global, which is just
  `_ENV["name"]` (`buildglobal`).

### How `a.b.c = x` compiles

```mermaid
flowchart TD
    s1["read a: singlevar gives VLOCAL, register 0<br/>no code yet"] --> s2["read .b: fieldsel calls luaK_indexed<br/>expdesc becomes VINDEXSTR (table R0, key K0 = b)<br/>still no code"]
    s2 --> s3["read .c: fieldsel must use a.b as a table,<br/>so luaK_exp2anyregup discharges it<br/>emit GETFIELD R2 R0 K0"]
    s3 --> s4["expdesc becomes VINDEXSTR (table R2, key K1 = c)<br/>parser does not know yet: read or write?"]
    s4 --> s5["see '=' then parse x: VLOCAL R1"]
    s5 --> s6["luaK_storevar on VINDEXSTR<br/>emit SETFIELD R2 K1 R1"]
```

The real listing, `luac -l -l` (Lua 5.5.1), for `local function chain(a, x) a.b.c = x end`:

```
function <ex1.lua:6,8> (3 instructions at 0x56062c49c440)
2 params, 3 slots, 0 upvalues, 2 locals, 2 constants, 0 functions
	1	[7]	GETFIELD 	2 0 0	; "b"
	2	[7]	SETFIELD 	2 1 1	; "c"
	3	[8]	RETURN0
constants (2) for 0x56062c49c440:
	0	S	"b"
	1	S	"c"
locals (2) for 0x56062c49c440:
	0	a	1	4
	1	x	1	4
```

Two instructions, one temporary register (R2), and two string constants. If the right-hand
side is a constant, it goes straight into the `C` operand with the `k` flag set:
`t.x.y = "s"` compiles to `SETFIELD 3 1 2k ; "y" "s"`.

### Register allocation and constants

```lua
local function add(a, b)
  local c = a + b * 2
  return c + 10
end
```

```
function <ex1.lua:1,4> (8 instructions at 0x56062c49c050)
2 params, 4 slots, 0 upvalues, 3 locals, 1 constant, 0 functions
	1	[2]	MULK     	2 1 0	; 2
	2	[2]	MMBINK   	1 0 8 0	; __mul 2
	3	[2]	ADD      	2 0 2
	4	[2]	MMBIN    	0 2 6	; __add
	5	[3]	ADDI     	3 2 10
	6	[3]	MMBINI   	2 10 6 0	; __add
	7	[3]	RETURN1  	3
	8	[4]	RETURN0
constants (1) for 0x56062c49c050:
	0	I	2
locals (3) for 0x56062c49c050:
	0	a	1	9
	1	b	1	9
	2	c	5	9
```

What to notice:

- Parameters `a` and `b` are R0 and R1. The temporary for `b * 2` is R2. That temporary then
  **becomes** the local `c` (the `locals` table says `c` is live from pc 5), so no `MOVE` is
  needed.
- `b * 2` uses `MULK` (multiply by constant `K[0]`). `c + 10` uses `ADDI` with the integer 10
  inside the instruction. Only add and the shifts have an immediate form (`OP_ADDI`,
  `OP_SHLI`, `OP_SHRI` in `lopcodes.h`), so the `2` lands in the constant table.
- Each arithmetic op is followed by an `MMBIN*` instruction. `lopcodes.h:362` explains: "If
  the operation succeeds, it skips this next opcode. Otherwise, this opcode calls the
  corresponding metamethod." The fast path for numbers never runs it. The slow path (for
  example `__add` on a table) does not cost an extra branch in the fast path.
- Constant folding: `local k = 2 * 60 * 60` compiled to one `LOADI 2 7200`.

Globals are table accesses on the upvalue `_ENV`:

```
	1	[16]	GETTABUP 	0 0 0	; _ENV "print"
	2	[16]	LOADK    	1 1	; "hi"
	3	[16]	GETTABUP 	2 0 2	; _ENV "math"
	4	[16]	GETFIELD 	2 2 3	; "pi"
	5	[16]	CALL     	0 3 1	; 2 in 0 out
```

`print("hi", math.pi)` puts the function in R0 and the arguments in R1, R2, then
`CALL 0 3 1` means "function in R0, B-1 = 2 arguments, C-1 = 0 results". A call's arguments
are just the registers right above the function. The callee's frame starts there, so no
arguments are copied.

### Compile speed

A generated file with 20,000 small functions (120,002 lines, 3,457,802 bytes):

```
luac -p big.lua       0.08-0.14 s wall, 18 MB max RSS
load(src) in Lua      67-70 ms  ->  about 50 MB/s, about 1.7 million lines/s
```

The one-pass design keeps memory flat. Only one function's `FuncState` per nesting level is
alive at a time, and finished functions are already plain `Proto` objects.

## 2. The register VM and its 32-bit instructions

Lua 5.0 (2003) switched Lua from a stack VM to a register VM. The Lua 5.0 implementation paper
(Ierusalimschy, de Figueiredo, Celes, "The Implementation of Lua 5.0") describes the reasons.
I did not re-read the paper for this note; the reasons below are what the code shows.
"Registers" are just slots of the current function's frame on the Lua stack, so `R[A]` is
`base + A`.

Every instruction is one 32-bit word (`lopcodes.h:14-32`):

```
        3 3 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1 1 1 0 0 0 0 0 0 0 0 0 0
        1 0 9 8 7 6 5 4 3 2 1 0 9 8 7 6 5 4 3 2 1 0 9 8 7 6 5 4 3 2 1 0
iABC          C(8)     |      B(8)     |k|     A(8)      |   Op(7)     |
ivABC         vC(10)     |     vB(6)   |k|     A(8)      |   Op(7)     |
iABx                Bx(17)               |     A(8)      |   Op(7)     |
iAsBx              sBx (signed)(17)      |     A(8)      |   Op(7)     |
iAx                           Ax(25)                     |   Op(7)     |
isJ                           sJ (signed)(25)            |   Op(7)     |
```

- 7-bit opcode: there are **85 opcodes** (`NUM_OPCODES = 85`, which I printed from a C
  program built against the 5.5.1 headers).
- `A` is 8 bits, so a function can use up to 256 registers.
- `k` is one bit that changes the meaning of an operand. For `SETFIELD` it means "C is a
  constant index, not a register". For comparisons it means "jump when true or when false".
- Signed fields use "excess K" encoding: the value is stored plus half the range, and decoded
  by subtracting it (`OFFSET_sBx`, `OFFSET_sJ`).
- Large operands spill into a following `EXTRAARG` instruction (`NEWTABLE` always has one).

The main loop is `luaV_execute` (`lvm.c:1205`). It fetches with `vmfetch()` (`lvm.c:1192`):
`i = *(pc++);` and dispatches on `GET_OPCODE(i)`. With GCC, `LUA_USE_JUMPTABLE` (`lvm.c:39`)
includes `ljumptab.h`, which replaces the `switch` with **computed goto**
(`#define vmdispatch(x) goto *disptab[x];`). Each handler then ends with its own fetch and
jump, which helps the CPU's branch predictor.

A Lua-to-Lua call does **not** recurse in C. `OP_CALL` (`lvm.c:1727`) calls `luaD_precall`. If
the callee is a Lua function, it gets a new `CallInfo` and then `goto startfunc;` (`:1740`),
so the same C loop keeps running. Deep Lua recursion uses Lua stack slots, not C stack.

Fast paths are typed: `OP_GETFIELD` (`lvm.c:1345`) knows its key is a short string. It calls
`luaV_fastget(rb, key, s2v(ra), luaH_getshortstr, tag)` and only falls back to
`luaV_finishget` (metamethods) if the slot is empty.

### Comparing three bytecode VMs

| | Lua 5.5 | SQLite VDBE (see [`02-sqlite.md`](02-sqlite.md)) | V8 Ignition (see [`05-v8.md`](05-v8.md)) |
|---|---|---|---|
| Model | registers = frame slots | registers (`r1`, `r2`, ...) | registers + one implicit accumulator |
| Instruction size | fixed 32 bits | a struct with opcode, `p1`–`p3`, `p4` pointer, `p5` | variable length, 1-byte opcodes, prefix bytes for wide operands |
| Opcodes | 85 | about 190 | a few hundred (not counted here) |
| Dispatch | `switch` or computed goto in C | big `switch` in C (`sqlite3VdbeExec`) | handlers generated by V8's own assembler |
| Type knowledge | per-instruction variants (`ADDI`, `ADDK`, `GETFIELD`, `GETI`) chosen at compile time | per-opcode | feedback vector slots, filled at run time for the JIT |
| What is after it | nothing: Lua has no JIT (LuaJIT is a separate project) | nothing | Sparkplug, Maglev, TurboFan |

`local c = a + b * 2` in Lua is two real instructions (`MULK`, `ADD`). A classic stack VM
would need about six: push a, push b, push 2, mul, add, store c. I worked that out by hand;
it is not a measurement. Register code has fewer, bigger instructions. That means fewer trips
through dispatch, which is where an interpreter spends much of its time.

## 3. Values: a tag next to a value, and no NaN tricks

Every Lua value is a **`TValue`**: a union `Value` plus a one-byte tag (`lobject.h:49`, `:65`):

```c
typedef union Value {
  struct GCObject *gc;    /* collectable objects */
  void *p;         /* light userdata */
  lua_CFunction f; /* light C functions */
  lua_Integer i;   /* integer numbers */
  lua_Number n;    /* float numbers */
  ...
} Value;

#define TValuefields	Value value_; lu_byte tt_
```

The tag byte has three parts (`lobject.h:35-38`): "bits 0-3: actual tag (a LUA_T*
constant) / bits 4-5: variant bits / bit 6: whether value is collectable". The variants matter:

| Tag | Variants |
|---|---|
| number | `LUA_VNUMINT` (64-bit integer) and `LUA_VNUMFLT` (double), `lobject.h:337-338` |
| string | `LUA_VSHRSTR` (short, interned) and `LUA_VLNGSTR` (long), `:374-375` |
| function | `LUA_VLCL` Lua closure, `LUA_VLCF` light C function (a bare pointer, no allocation), `LUA_VCCL` C closure, `:641-643` |
| nil | `LUA_VNIL`, plus internal "empty slot" `LUA_VEMPTY` and "absent key" `LUA_VABSTKEY` |
| boolean | `LUA_VFALSE`, `LUA_VTRUE`, so the value part is not even read |

Measured sizes (`sizeof` from a C program against the 5.5.1 headers, x86-64):

```
sizeof(TValue)=16 Value=8 Node=24 Table=48 TString=48 UpVal=40 LClosure(1 upval)=40 lua_State=208
```

**Why no NaN-boxing?** Many fast engines (LuaJIT, JavaScriptCore, SpiderMonkey) hide the type
inside the unused bits of a NaN double, so a value fits in 8 bytes. I know this from general
knowledge; I did not read their code for this note. Lua keeps a separate tag instead. That
costs 16 bytes per `TValue` (8 value + 1 tag + 7 padding). In return:

- it is plain portable C (no assumptions about pointer width or the bits of a double);
- integers are full 64-bit `long long`, not squeezed into 48 or 51 bits;
- type checks are one byte compare: `#define checktag(o,t) (rawtt(o) == (t))`.

Lua wins back the padding where it matters, in tables:

- A hash **`Node`** is not two `TValue`s plus a `next` (that would be 40 bytes). The key's tag
  and the `next` offset are packed into the padding after the value (`lobject.h:752`):
  `TValuefields; lu_byte key_tt; int next; Value key_val;`. The measured size is **24 bytes**.
- In **5.5 the array part stores tags separately**. `ltable.h:96`: "The array part of a
  table is represented by an inverted array of values followed by an array of tags, to avoid
  wasting space with padding."

    ```
                 Values                              Tags
      --------------------------------------------------------
      ...  |   Value 1     |   Value 0     |unsigned|0|1|...
      --------------------------------------------------------
                                           ^ t->array
    ```

    `t->array` points into the middle. Values are at negative offsets
    (`getArrVal(t,k) ((t)->array - 1 - (k))`) and tags at positive ones (`getArrTag`,
    `ltable.h:113`). The `unsigned` between them is a hint for `#t`. That gives **9 bytes per
    array slot**, against 16 in Lua 5.4. The memory measurements in section 4 confirm it.

## 4. Tables: an array part and a hash part

A `Table` (`lobject.h:777`) has two parts:

```c
  unsigned int asize;  /* number of slots in 'array' array */
  Value *array;  /* array part */
  Node *node;
  lu_byte lsizenode;  /* log2 of number of slots of 'node' array */
```

Integer keys `1..asize` go to the **array part**: no hashing, just an index. Everything else
goes to the **hash part**, a power-of-two array of `Node`s.

### When does a table resize, and how big is the array part?

The table only resizes when a new key needs a hash node and **no free node is left**
(`luaH_newkey`, `ltable.c:913`: `if (!done) rehash(L, t, key);`). Then `rehash` (`:761`):

1. counts every integer key by power-of-two slice: `nums[i]` = keys in `(2^(i-1), 2^i]`
   (`countint`, `numusearray`, `numusehash`);
2. calls `computesizes` (`:446`) to pick the array size;
3. gives the hash part every other key (`nsize = ct.total - ct.na`, rounded up to a power
   of 2), plus 25% extra if the table had deleted entries;
4. calls `luaH_resize` (`:715`). It builds a new hash part, moves keys from a shrinking array
   slice into the hash, reallocates the array, then reinserts all old hash entries. Some of
   them now land in the array part.

**The rule changed in 5.5.** The task description and the header comment of `ltable.c`
(`:15-18`: "The actual size of the array is the largest 'n' such that more than half the
slots between 1 and n are in use") describe the classic **50% rule**. That is still exactly
what Lua 5.4.8 does:

```c
/* Lua 5.4.8 ltable.c:397 */
  /* loop while keys can fill more than half of total size */
    if (a > twotoi/2) {  /* more than half elements present? */
```

5.5.1 compares memory instead (`ltable.c:435`):

```c
/*
** Check whether it is worth to use 'na' array entries instead of 'nh'
** hash nodes. (A hash node uses ~3 times more memory than an array
** entry: Two values plus 'next' versus one value.)
*/
#define arrayXhash(na,nh)	(cast_sizet(na) <= cast_sizet(nh) * 3)
...
    if (nums > 0 &&  /* grows array only if it gets more elements... */
        arrayXhash(twotoi, a)) {  /* ...while using "less memory" */
      optimal = twotoi;
```

An array of size `n` is chosen if at least `n/3` of its slots would be used. So in 5.5 the
threshold is **one third**, not one half, and the header comment is out of date. The two
measurements below show the difference. (The ratio 3 follows from the sizes: a node is 24
bytes and an array slot is 9 bytes in 5.5, which is about 2.7×.)

**Experiment: density sweep.** For keys in `1..1024`, I inserted a given fraction of them
(evenly spread) and read `asize`, the node count, and the byte size (`luaH_size`) with a small
C inspector:

```
Lua 5.5.1                                  Lua 5.4.8
density present asize nodes  bytes         density present asize nodes  bytes
 20%      204     0    256    6200          20%      204     0    256    6200
 30%      307     0    512   12344          30%      307     0    512   12344
 33%      337     0    512   12344          33%      337     0    512   12344
 34%      348   512    256   10812          34%      348     0    512   12344
 40%      409   512    256   10812          40%      409     0    512   12344
 50%      512  1024      0    9268          50%      512     0    512   12344
 51%      522  1024      0    9268          51%      522  1024      0   16440
100%     1024  1024      0    9268         100%     1024  1024      0   16440
```

(The 5.4 byte column is computed from the struct sizes, as `sizeof(Table) + asize*16 +
nodes*24`, because 5.4 has no `luaH_size`.)

```mermaid
xychart-beta
    title "Table bytes for keys in 1..1024 at a given density: 5.5.1 (bars) vs 5.4.8 (line)"
    x-axis "fraction of keys 1..1024 present" ["20%", "30%", "33%", "34%", "40%", "50%", "51%", "60%", "100%"]
    y-axis "bytes" 0 --> 17000
    bar [6200, 12344, 12344, 10812, 10812, 9268, 9268, 9268, 9268]
    line [6200, 12344, 12344, 12344, 12344, 12344, 16440, 16440, 16440]
```

In 5.5 the switch to an array part happens at 34%. In 5.4 it happens at 51%, and a full
1024-slot array costs 16,440 bytes, against 9,268 in 5.5.

**Experiment: 100,000 keys, memory per key** (`collectgarbage("count")` before and after;
string keys were created beforehand, so only the table is counted):

| Keys | 5.5.1 | 5.4.8 | Where they live |
|---|---|---|---|
| `t[i]=i`, i = 1..N | 1,152 KB = 11.8 B/key | 2,048 KB = 21.0 B/key | array part, 131,072 slots (×9 vs ×16 bytes) |
| `t[i]=i`, i = N..1 (reverse) | 1,152 KB | 2,048 KB | ends in the array part too |
| `t[i*16]=i` (sparse) | 3,072 KB = 31.5 B/key | 3,072 KB | hash, 131,072 nodes × 24 B |
| `t["k"..i]=i` | 3,072 KB | 3,072 KB | hash |
| `t[i+0.5]=i` | 3,072 KB | 3,072 KB | hash |
| `table.create(N)` then `t[i]=i` | 879 KB = 9.0 B/key | (no `table.create`) | array, exact size |

`table.create(nseq, nrec)` is new in 5.5. It preallocates, so the table never resizes.

**Experiment: how the shape evolves** (5.5.1, printed whenever `asize`/nodes changed):

```
sequential 1..64: 7 resizes            reverse 64..1: 7 resizes
  after t[1]:  array=1  hash=0           after t[64]: array=0  hash=1
  after t[2]:  array=2  hash=0           after t[63]: array=0  hash=2
  after t[3]:  array=4  hash=0           after t[62]: array=0  hash=4
  after t[5]:  array=8  hash=0           after t[60]: array=0  hash=8
  after t[9]:  array=16 hash=0           after t[56]: array=0  hash=16
  after t[17]: array=32 hash=0           after t[48]: array=0  hash=32
  after t[33]: array=64 hash=0           after t[32]: array=64 hash=0
```

When inserting in reverse order, the keys sit in the hash until 33 of the 64 are present. Then
one rehash moves them all into a 64-slot array. Inserting 1,000,000 integers (best of 5):

| | sequential | reverse | sparse `i*16` | `table.create(N)` + sequential |
|---|---|---|---|---|
| 5.5.1 | 10 ms | 18 ms | 56 ms | 5 ms |
| 5.4.8 | 9 ms | 32 ms | 55 ms | n/a |

Reverse insertion is slower because of the hash phase. In 5.5 the move to an array happens
earlier, at 1/3 density instead of 1/2, which plausibly explains 18 ms vs 32 ms. That is an
inference; I did not profile it.

### The hash part: chained scatter with Brent's variation

The hash part does not use linked lists of separately allocated entries. Colliding keys are
chained **inside the same node array**, through the integer `next` offset in each `Node`.
`ltable.c:19-23` (the header comment):

> Hash uses a mix of chained scatter table with Brent's variation. A main invariant of these
> tables is that, if an element is not in its main position (i.e. the 'original' position
> that its hash gives to it), then the colliding element is in its own main position. Hence
> even when the load factor reaches 100%, performance remains good.

`insertkey` (`ltable.c:858`) enforces this invariant:

```mermaid
flowchart TD
    start["insert key K<br/>mp = main position of K"] --> free{"is mp empty?"}
    free -- "yes" --> put["store K at mp"]
    free -- "no" --> fp["f = getfreepos()<br/>search for an empty node"]
    fp --> none{"found a free node?"}
    none -- "no" --> rh["return 0, so the caller<br/>runs rehash() and grows the table"]
    none -- "yes" --> who{"is the node at mp<br/>in ITS OWN main position?"}
    who -- "no: it is a squatter" --> move["move the squatter to f,<br/>fix its chain, put K at mp"]
    who -- "yes: same chain" --> link["put K at f,<br/>link f into the chain of mp"]
```

The "squatter" case is the Brent part. A key that collided earlier and landed in someone
else's home slot gets moved away, so every key that hashes to that slot finds it at the head
of its own chain. There is no `lastfree` pointer in small tables. Below 8 nodes
(`LIMFORLAST 3`), `getfreepos` (`:828`) does a linear scan.

Hash functions by key type: strings use the cached `hash` with `& (size-1)` (`hashpow2`).
Pointers use `% ((size-1)|1)` (`hashmod`), "as they can have many 2 factors" (`ltable.c`
comment above `hashmod`).

**Experiment: does the invariant keep chains short at 100% load?** I walked every node in
tables of string keys and followed the chain from each key's main position:

```
  1024 string keys:   1024 nodes (load 100%), in main position  61.0%, avg probes 1.55, longest chain 5
  1500 string keys:   2048 nodes (load  73%), in main position  70.9%, avg probes 1.37, longest chain 5
  2048 string keys:   2048 nodes (load 100%), in main position  64.4%, avg probes 1.49, longest chain 6
 65536 string keys:  65536 nodes (load 100%), in main position  63.1%, avg probes 1.50, longest chain 9
```

A completely full table still finds a key in **1.5 probes** on average. That matches the
textbook figure for separate chaining at load 1 (1 + α/2 = 1.5; this comparison is my own
calculation). Lua gets it without allocating a list cell per entry.

## 5. Strings: short ones are interned, long ones are not

`luaS_newlstr` (`lstring.c:249`) splits on length:

```c
  if (l <= LUAI_MAXSHORTLEN)  /* short string? */
    return internshrstr(L, str, l);
  else { ... ts = luaS_createlngstrobj(L, l); memcpy(...); }
```

`LUAI_MAXSHORTLEN` is **40** (`lstring.h:29`). Its comment explains the lower bound: it
"Cannot be smaller than reserved words or tags for metamethods, as these strings must be
internalized".

- **Short strings** (≤ 40 bytes) go through `internshrstr` (`lstring.c:214`). It hashes the
  string with the state's `seed` (by default built from an address and the time, so it
  changes per run: `luai_makeseed`, `lauxlib.c:1168`), looks in the global string table `g->strt` (a
  chained hash table that doubles when `nuse >= size`), and returns the existing object if
  there is one. So two equal short strings are **the same object**. Equality is a pointer
  compare: `#define eqshrstr(a,b) ... ((a) == (b))` (`lstring.h:54`). Each table lookup with
  a string key compares pointers, not bytes. Reserved words are interned at startup with their
  token number in `extra` (`llex.c:82`), so after interning an identifier the lexer only
  checks that byte (`llex.c:570`) to know it is `while`.
- **Long strings** are created fresh every time and hashed **lazily**: `luaS_hashlongstr`
  (`lstring.c:61`) hashes only when the string is first used as a table key, then sets
  `extra = 1` ("has hash"). Equality uses `memcmp` (`luaS_eqstr`, `:44`).
- If a dead short string (not swept yet) is looked up again, interning revives it:
  `if (isdead(g, ts)) changewhite(ts);` (`lstring.c:225`).

The hash (`luaS_hash`, `:53`) is a simple shift-add-xor over every byte:
`h ^= ((h<<5) + (h>>2) + cast_byte(str[l - 1]));`

**Experiment.** 100,000 copies of the same string, each built at run time with
`base .. "y"`, plus timing `a == b` for two separately built equal strings:

```
len  10:    0.0 bytes per new string (100k identical copies)
len  40:    0.0 bytes per new string (100k identical copies)
len  41:   74.0 bytes per new string (100k identical copies)
len 100:  133.0 bytes per new string (100k identical copies)
a == b, len     40: 8.1 ns
a == b, len     41: 10.6 ns
a == b, len   1000: 21.9 ns
a == b, len 100000: 1233.9 ns
```

Up to 40 bytes, the 100,000 "new" strings are all the same object: zero extra bytes. At 41
bytes, each copy is a separate 74-byte object (41 + NUL + a 32-byte header; the header size is
inferred from 74 - 42). Equality of long strings grows with length because of `memcmp`. Short
strings compare in constant time.

## 6. Closures and upvalues: open, then closed

A Lua function value is an `LClosure` (`lobject.h:707`): a pointer to the shared `Proto` (the
compiled code) and an array of pointers to **`UpVal`** objects. An `UpVal` (`lobject.h:680`)
is how inner functions reach variables of outer functions:

```c
typedef struct UpVal {
  CommonHeader;
  union {
    TValue *p;  /* points to stack or to its own value */
    ptrdiff_t offset;  /* used while the stack is being reallocated */
  } v;
  union {
    struct {  /* (when open) */
      struct UpVal *next;  /* linked list */
      struct UpVal **previous;
    } open;
    TValue value;  /* the value (when closed) */
  } u;
} UpVal;
```

The trick: while the outer function is still running, the variable lives in its **stack
slot**, and the UpVal just points there ("open"). The outer function keeps using a plain
register. It does not know that a closure captured it. When the slot is about to die (the
block ends or the function returns), the value is copied into the UpVal itself, and `v.p` is
redirected to `&u.value` ("closed"). Code that reads through `v.p` does not notice the change:
`OP_GETUPVAL` (`lvm.c:1294`) is just `setobj2s(L, ra, cl->upvals[b]->v.p);`.

```mermaid
stateDiagram-v2
    [*] --> Open: OP_CLOSURE calls luaF_findupval for a stack slot
    Open --> Closed: luaF_closeupval at OP_CLOSE or RETURN with k set
    Closed --> [*]: collected when no closure points to it
    note right of Open
        v.p points into the Lua stack.
        Kept in L->openupval, sorted by stack level.
        A second closure over the same slot
        finds and shares this UpVal.
    end note
    note right of Closed
        value copied into u.value,
        v.p points to u.value.
    end note
```

- `pushclosure` (`lvm.c:841`): for each upvalue the compiler recorded either `instack` (it is
  a local of the enclosing function, so call `luaF_findupval(L, base + uv[i].idx)`) or not
  (it is already an upvalue of the enclosing function, so copy the pointer `encup[idx]`).
- `luaF_findupval` (`lfunc.c:87`) walks `L->openupval`, which is sorted by stack level. If an
  open UpVal for that slot already exists it is reused, which is how **two closures share one
  variable**.
- `luaF_closeupval` (`lfunc.c:197`): "`setobj(L, slot, uv->v.p); /* move value to upvalue
  slot */ uv->v.p = slot;`".
- The compiler knows which locals are captured (`markupval`), so it only emits a close when
  one is needed. You can see it in the listings: `RETURN 1 2 0k` in a function that created a
  closure (the `k` bit means "close upvalues first", `lopcodes.h:402`). Inside a loop body it
  becomes a per-iteration `CLOSE`:

```
for i = 1, 3 do fs[i] = function() return i end end

	8	[3]	CLOSURE  	4 0
	9	[3]	SETTABLE 	0 3 4
	10	[3]	CLOSE    	3          <- close the UpVal for 'i' every iteration
	11	[2]	FORLOOP  	1 4	; to 8
```

The inner function reads the captured variable with `GETUPVAL 0 0 ; n` and writes it with
`SETUPVAL 0 0 ; n`. The `counter()` example compiled to `GETUPVAL`, `ADDI`, `MMBINI`,
`SETUPVAL`, `GETUPVAL`, `RETURN1`.

**Experiment** (5.5.1):

```
get() =	12	 same UpVal object:	true
loop closures:	1	2	3	 distinct UpVals:	true
bytes per closure: 0 upvalues 32 | 1 shared upvalue 40 | 1 fresh upvalue 80
```

- `inc()` ran once while `n` was open, then `mk` itself did `n = n + 10` on the register, then
  `mk` returned (close), then `inc()` ran again on the closed copy: 1 + 10 + 1 = 12. Both
  closures see one variable (`debug.upvalueid` returns the same id).
- Each loop iteration gets its own `i` (a fresh UpVal), so the closures return 1, 2, 3.
- Memory: a closure is 32 bytes plus 8 per upvalue pointer. Capturing a *new* variable adds a
  40-byte `UpVal`.

## 7. Coroutines: a separate Lua stack, and longjmp to yield

A coroutine is a **`lua_State`** (a "thread", `lstate.h:285`). It has its own Lua value stack
and its own `CallInfo` list, and shares the `global_State` (heap, string table, registry)
with all other threads. A coroutine needs no OS thread and no separate C stack.

Why that is enough: Lua frames live in the Lua stack (heap memory), not on the C stack. Lua-
to-Lua calls `goto startfunc` instead of recursing in C (section 2). So when a coroutine
yields, there is nothing on the C stack that must survive, and Lua can simply throw away the
C frames with `longjmp`:

- `lua_resume` (`ldo.c:968`) runs `resume` (`:918`) under `luaD_rawrunprotected` (`:160`),
  which does `_setjmp` (`ldo.c:98-99`:
  `#define LUAI_TRY(L,c,f,ud) if (_setjmp((c)->b) == 0) ((f)(L, ud))`). The first time,
  `resume` calls the body. Later times, it finishes the pending C call and continues
  `luaV_execute` on the coroutine's saved `CallInfo`/`savedpc`.
- `coroutine.yield` is a C function that calls `lua_yieldk` (`ldo.c:1008`). It sets
  `L->status = LUA_YIELD`, saves the number of results and then calls
  `luaD_throw(L, LUA_YIELD)`, a `_longjmp` back to the `_setjmp` in `lua_resume`.
- Errors use the same mechanism. Coroutines and `pcall` share the machinery.
- The catch: if a **C function** is on the coroutine's stack between the resume and the yield,
  its C frame would be lost. Lua refuses: "attempt to yield across a C-call boundary"
  (`ldo.c`, `lua_yieldk`). C code that must allow yields passes a continuation function
  `k` (`lua_callk`, `lua_pcallk`, `lua_yieldk`), and `resume` calls it instead of returning
  into the lost frame (`n = (*ci->u.c.k)(L, LUA_YIELD, ci->u.c.ctx);`). The `nCcalls` field
  counts non-yieldable calls in its upper 16 bits (`lstate.h:95-114`).

```mermaid
sequenceDiagram
    participant M as main thread (Lua code)
    participant R as lua_resume (C, ldo.c)
    participant V as luaV_execute on the coroutine stack
    participant Y as coroutine.yield, lua_yieldk
    M->>R: coroutine.resume(co, x)
    R->>R: _setjmp saves the C registers
    R->>V: run the body or continue at savedpc
    V->>Y: call yield(v)
    Y->>Y: status = LUA_YIELD, save result count
    Y-->>R: luaD_throw is a _longjmp, skipping C frames
    R-->>M: return true, v (values copied between stacks)
    Note over V: Lua frames stay in the coroutine's heap stack,<br/>ready for the next resume
```

**Experiment** (best of 5, 2,000,000 iterations):

```
                       plain Lua call+return   wrap(): resume+yield   coroutine.resume+yield (pass a value)
5.5.1                  9 ns                    70-73 ns               75-77 ns
5.4.8                  9 ns                    68 ns                  74 ns
create: 764 ns each, 988 bytes each (thread + closure, before first resume)
after first resume (suspended in yield): 128 extra bytes each
```

A resume/yield round trip costs about **8 plain function calls**. It goes through two C API
calls, a `setjmp`, a `longjmp`, and a copy of values between two stacks. A new coroutine is
about 1 KB. My estimate of where it goes: the 216-byte `LX` (`lua_State` plus extra space)
plus the initial stack of `BASIC_STACK_SIZE + EXTRA_STACK` = 45 slots × 16 bytes = 720 bytes,
which makes 936. The rest is the closure and the slot in my table. The 128 bytes after the
first resume match two 64-byte `CallInfo` records (`sizeof(CallInfo)=64`), one for the body
and one for `yield`. That is also an inference from the sizes.

## 8. The garbage collector: incremental, or generational

Lua's GC is a **mark-and-sweep** collector that never moves objects. Every collectable object
starts with `CommonHeader` (`lobject.h:302`): `struct GCObject *next; lu_byte tt; lu_byte
marked`. All objects sit on singly linked lists (`allgc`, `finobj`, ...) that the sweeper
walks.

### Incremental mode: tri-color marking in small steps

`lgc.h` header comment: "Collectable objects may have one of three colors: white, which means
the object is not marked; gray, which means the object is marked, but its references may be
not marked; and black ... The main invariant of the garbage collector, while marking objects,
is that a black object can never point to a white one."

The collector runs **interleaved with the program**. Allocation creates "debt". When the
debt is positive, `luaC_step` → `incstep` (`lgc.c:1711`) does some work units of
`singlestep` (`:1618`) and stops. Defaults (`lgc.h:170-201`): `LUAI_GCPAUSE 250` (start a new
cycle when memory reaches 250% of what was live after the last one), `LUAI_GCMUL 200`, and
`LUAI_GCSTEPSIZE (200 * sizeof(Table))`.

Because the program keeps running while marking is half done, it can store a white object
into a black one. **Write barriers** fix that:

- `luaC_barrier_` (`lgc.c:246`), the forward barrier: mark the white object right away.
  Used for closures and upvalues (`OP_SETUPVAL` calls `luaC_barrier`).
- `luaC_barrierback_` (`lgc.c:268`), the backward barrier: turn the black object gray again
  and put it on `grayagain`. Used for tables, because a table may get many writes and it is
  cheaper to re-scan it once in the atomic phase. `luaH_newkey` calls
  `luaC_barrierback(L, obj2gco(t), key)`.

There are **two whites** (`WHITE0BIT`, `WHITE1BIT`). At the end of marking, the "current
white" flips. Objects created during sweep get the new white and survive, and anything still
carrying the old white is dead (`isdead`).

```mermaid
stateDiagram-v2
    [*] --> GCSpause
    GCSpause --> GCSpropagate: restartcollection marks roots gray
    GCSpropagate --> GCSpropagate: propagatemark, one gray object per step
    GCSpropagate --> GCSenteratomic: gray list empty
    GCSenteratomic --> GCSswpallgc: atomic() remarks grayagain, clears weak tables, flips white
    GCSswpallgc --> GCSswpfinobj: sweep regular objects in chunks
    GCSswpfinobj --> GCSswptobefnz
    GCSswptobefnz --> GCSswpend
    GCSswpend --> GCScallfin: shrink string table if needed
    GCScallfin --> GCSpause: run __gc finalizers one at a time
```

### Generational mode (also present in 5.4.8)

Most objects die young. In generational mode a **minor** collection only traverses young
objects plus old objects that were written to. Ages are 3 bits in `marked` (`lgc.h`):
`G_NEW`, `G_SURVIVAL`, `G_OLD0` (old because a barrier caught it), `G_OLD1`, `G_OLD`,
`G_TOUCHED1`, `G_TOUCHED2`. An object must survive two minor collections to become old. Old
objects that get a back barrier become "touched" and are re-scanned for two cycles.

- A minor collection starts after the heap grows `LUAI_GENMINORMUL` = **20%** over the base
  (`setminordebt`, `lgc.c:1417`).
- `checkminormajor` (`lgc.c:1323`): if the bytes promoted to old since the last major
  collection reach `LUAI_MINORMAJOR` = **70%** of that base, switch to a major collection.
- A major collection in 5.5 is an incremental cycle with `gckind = KGC_GENMAJOR`. After its
  atomic phase, `checkmajorminor` (`lgc.c:1471`) returns to minor mode only if the cycle
  freed more than `LUAI_MAJORMINOR` = 50% of the bytes added since the last one. Otherwise
  it stays incremental.

**Side finding.** With `collectgarbage("generational")` set first, building 1,000,000
long-lived tables flipped the collector to `KGC_GENMAJOR` after **187 allocations** (read
from `G(L)->gckind` with my C inspector), and it stayed there. If nothing dies, generational
mode is pointless, and Lua notices that quickly.

### Experiment: incremental vs generational on an allocation-heavy loop

The loop allocates 3,000,000 short-lived tables `{x = i, y = i}` while a set of long-lived
tables is kept alive. To make the comparison fair, I built the long-lived data first, ran a
full collection, and only then switched mode. That way the generational run starts with
everything old, and it does not start in major mode. A finalizer that re-arms itself counts
the collections.

| Live data | Mode | Time (2 runs) | Collections | Peak heap |
|---|---|---|---|---|
| none | incremental | 264, 264 ms | 13,562 | 0.1 MB |
| none | generational | 260, 253 ms | 83,333 | 0.0 MB |
| 7.8 MB (100k tables) | incremental | 347, 341 ms | 20 | 21.5 MB |
| 7.8 MB | generational | 247, 234 ms | 172 | 9.4 MB |
| 75.8 MB (1M tables) | incremental | 417, 421 ms | 1 | 208.5 MB |
| 75.8 MB | generational | 224, 257 ms | 17 | 91.2 MB |

Heap in MB, sampled every 200,000 iterations, with 75.8 MB live:

```mermaid
xychart-beta
    title "Heap MB, 75.8 MB live: incremental (bars), generational (line)"
    x-axis "iterations (x 200k)" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]
    y-axis "heap MB" 0 --> 220
    bar [94, 112, 131, 149, 167, 186, 204, 90, 108, 126, 144, 163, 181, 199, 85]
    line [79, 82, 85, 87, 90, 78, 81, 84, 87, 90, 77, 80, 83, 86, 89]
```

The sawtooth shows the trade-off. Incremental mode lets garbage pile up to 250% of the live
size and then marks **all** 75.8 MB of live data to free it. Generational mode collects after
about 15 MB of new allocation (20% of the 75.8 MB base) and does not traverse the old tables at all. With a big live heap it
was **~1.6–1.9× faster** and used **less than half the peak memory**. With no live data the two
modes are equal: there is nothing old to skip. (The "1 collection" for incremental means the
finalizer ran once. The heap graph shows a second drop near the end.)

## 9. The C API: everything goes through a stack

C code never holds a Lua value directly. Each C function gets a **window of the Lua stack**:
arguments are at indices `1..n`, it pushes results, and it returns how many it pushed. Indices
can be positive (from the frame base) or negative (from the top). Pseudo-indices reach the
registry and the C closure's upvalues. `index2value` (`lapi.c:58`) resolves all of them:

```c
  if (idx > 0) {
    StkId o = ci->func.p + idx;
    ...
  else if (!ispseudo(idx)) {  /* negative index */
    return s2v(L->top.p + idx);
  }
  else if (idx == LUA_REGISTRYINDEX)
    return &G(L)->l_registry;
  else {  /* upvalues */ ...
```

Pushing is two stores and an increment: `lua_pushinteger` (`lapi.c:530`) is
`setivalue(s2v(L->top.p), n); api_incr_top(L);`.

Why a stack and not handles or pointers? Because the GC must see every value C is holding.
Everything on the stack is a root, so the collector never frees a value C still uses, and C
code needs no reference counting or pinning. The same stack is the Lua function's register
file, so calling between C and Lua copies nothing.

**Experiment** (a C program, 5.5.1, `dump` prints the stack after each call):

```
fresh state                        top=0  [ ]
lua_getglobal("string")            top=1  [ 1:table ]
lua_getfield(-1, "rep")            top=2  [ 1:table 2:function ]
push "ab", 3                       top=4  [ 1:table 2:function 3:string 4:number ]
lua_call(L, 2, 1)                  top=2  [ 1:table 2:string ]
  result: ababab
lua_settop(L, 0)                   top=0  [ ]
```

```mermaid
flowchart TD
    a["stack: string-table"] -- "lua_getfield(L, -1, rep)" --> b["stack: string-table, rep"]
    b -- "lua_pushstring ab, lua_pushinteger 3" --> c["stack: string-table, rep, ab, 3"]
    c -- "lua_call(L, 2, 1): pops function + 2 args" --> d["stack: string-table, ababab"]
    d -- "lua_settop(L, 0)" --> e["stack: empty"]
```

Call costs, from a pure-Lua timing loop (best of 15, 3,000,000 calls, stable across runs):
a Lua function `lsum(i, 2, 3)` took **18.6–18.8 ns** per call, the C function
`math.max(i, 2, 3)` took **17.3 ns**, and the empty loop took 2.4 ns. So calling into C is as
cheap as calling Lua. The C-side loop (C → Lua with `lua_getglobal` + 3 pushes + `lua_call`)
gave anything from 19 to 42 ns across runs on this shared CPU, so I don't trust a single number
from it.

## Things that make Lua special

- **A one-pass compiler.** There is no AST. The `expdesc` "pending expression" delays every
  choice (register or constant, get or set) until the last moment. Source compiles at about
  50 MB/s with flat memory.
- **A register VM with fixed 32-bit instructions.** 85 opcodes, typed variants chosen at
  compile time (`ADDI`, `ADDK`, `GETFIELD`, `GETI`), metamethod fallbacks moved out of the
  fast path (`MMBIN`), and computed-goto dispatch. Lua calls never recurse in C.
- **Portable value representation.** A 1-byte tag plus an 8-byte union, with no NaN-boxing.
  The padding is recovered where it counts: 24-byte hash nodes, and in 5.5 a split
  value/tag array part at 9 bytes per slot (measured 11.8 vs 21.0 bytes per key against 5.4).
- **One data structure, tuned hard.** Tables pick their array size by counting keys in
  power-of-two slices. In 5.5 the threshold moved from 1/2 to about 1/3, based on the memory
  cost. The hash part keeps Brent's invariant: 1.5 probes at 100% load, measured.
- **Interned short strings.** Equality and table lookup for strings up to 40 bytes are pointer
  compares. Long strings are hashed only if someone uses them as a key.
- **Upvalues that move.** A captured variable stays a plain register until its scope ends,
  then it is copied into the heap. Closures share it without the outer function knowing.
- **Coroutines with no OS help.** One heap-allocated Lua stack each (~1 KB), switched in
  ~70 ns with `setjmp`/`longjmp`, with continuations for the C frames that can't be kept.
- **A GC with two modes and automatic fallback.** Tri-color incremental marking with
  forward and backward barriers. Generational mode switches itself to major collections when
  objects stop dying, and back again when they start.

## Where to start reading

1. `lopcodes.h`: the instruction formats (top comment), the opcode list with a one-line
   meaning for each (`:235-347`), and the notes after it (`:355-410`).
2. `lobject.h`: `Value`/`TValue` (`:49`, `:65`), tags (`:35-42`), `TString` (`:406`), `UpVal`
   (`:680`), `LClosure` (`:707`), `Node` (`:752`), `Table` (`:777`).
3. `lparser.h` (`expdesc`), then `lparser.c`: `statement` (`:2052`), `subexpr` (`:1377`),
   `singlevaraux` (`:476`). Read along with `lcode.c`: `luaK_indexed` (`:1357`),
   `luaK_storevar` (`:1105`), `exp2reg` (`:971`).
4. `lvm.c`: `luaV_execute` (`:1205`), `OP_GETFIELD` (`:1345`), `OP_CALL` (`:1727`),
   `pushclosure` (`:841`). Then `ljumptab.h`.
5. `ltable.c`: header comment, `computesizes` (`:446`), `rehash` (`:761`), `luaH_resize`
   (`:715`), `insertkey` (`:858`). Compare `computesizes` with 5.4's to see the new rule.
6. `lstring.c` (`internshrstr` `:214`), `lfunc.c` (`luaF_findupval` `:87`,
   `luaF_closeupval` `:197`), `ldo.c` (`lua_resume` `:968`, `lua_yieldk` `:1008`).
7. `lgc.h` (colors, ages, parameters) and `lgc.c` (`singlestep` `:1618`, `youngcollection`
   `:1335`, the barriers at `:246` and `:268`).
8. Try it:
   ```bash
   curl -sO https://www.lua.org/ftp/lua-5.5.1.tar.gz && tar xzf lua-5.5.1.tar.gz
   cd lua-5.5.1 && make linux            # about 10 s
   echo 'local t = {} ; t.a.b = 1' | src/luac -l -l -p -
   src/lua -e 'local t = {} for i = 1, 1e5 do t[i] = i end print(collectgarbage("count"))'
   src/lua -e 'print(collectgarbage("generational"), collectgarbage("incremental"))'
   ```

---

[← 21. Browser rendering](21-browser-rendering.md) · [Index](README.md) · [23. PostgreSQL →](23-postgresql.md)

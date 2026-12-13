# Linkers and loaders: from .o files to a running process

Sources read: `rui314/mold` at `331ac66` (2026-10-22, "Fix CI"), version **3.0.0**. This
release is a rewrite in **Rust**: the C++ files the task named (`src/passes.cc`,
`input-files.cc`, `output-chunks.cc`) no longer exist. Their successors are
`elf/passes.rs` (4,664 lines), `elf/input_files.rs` (3,749), `elf/driver.rs`,
`elf/symbol.rs`, `elf/chunks/{merged,got,plt}.rs`, `elf/arch/x86_64.rs`,
`common/{concurrent_map,hyperloglog,subprocess}.rs`. glibc: a blobless sparse clone of the
`bminor/glibc` mirror at `04e750e` (2026-01-20, master HEAD on the mirror). I read `elf/rtld.c`,
`dl-load.c`, `dl-lookup.c`, `dl-reloc.c`, `dl-runtime.c`, `dl-init.c`, `dl-map-segments.h`,
`sysdeps/x86_64/{dl-trampoline.h,dl-machine.h}` and `sysdeps/generic/dl-new-hash.h`.
(`workspace/glibc-malloc` is just four loose malloc files, not a clone, so I made a
new clone at `workspace/glibc`.) Kernel: `torvalds/linux` at `6628e7d` (v7.4-rc1,
2026-11-01). I added `fs/binfmt_elf.c`, `fs/exec.c` and `include/linux/binfmts.h` to the
existing sparse checkout.
Specs and docs: the *System V ABI AMD64 Architecture Processor Supplement* (psABI), §4.4
"Relocation" (Table 4.9, relocation types) and the PLT description in chapter 5, as published
at `gitlab.com/x86-psABIs/x86-64-ABI`. I read the draft PDF from `hjl-tools/x86-psABI`.
Background: Ian Lance Taylor's 20-part *Linkers* essay (airs.com/blog/archives/38–57, 2007).
I cite it as a doc. The mold README and Rui Ueyama's paper abstract *mold: A Massively
Parallel Linker* (arXiv 2608.23228) are cited for claims that I could not measure on one CPU.
Binaries run: gcc 12.2.0, GNU ld (bfd) 2.40, gold 1.16 (binutils 2.40), **Debian LLD 14.0.6**,
**mold 1.10.1** (Debian, the C++ version from 2023, so it is much older than the Rust source I
read), glibc **2.36** (Debian 2.36-9+deb12u14), gdb 13.1, strace, perf 6.1 (software events
only). The glibc source I read is about three years newer than the 2.36 loader I ran. The
code paths shown here (`_dl_fixup`, `do_lookup_x`, the trampoline) are the same in shape;
I did not diff them line by line. Machine: a test VM, 1 vCPU (Xeon @ 2.6 GHz, Ice Lake class),
2 GB RAM, shared with other workloads. Load average was 2–3 during the runs. Timings are medians
or minima of repeated, interleaved runs. I give CPU time where wall time was inflated by
neighbours. **mold is a parallel linker and here it had one core**, so the link-time
section measures its single-thread cost, not its design goal.

## What it is

A compiler turns one source file into one **object file** (`.o`). That file contains machine
code with holes in it: the code calls `printf` and reads `counter`, but the compiler does not
know where they will be. So the object file also contains a list of notes, "patch the 4 bytes
at offset 0x1e with the address of `printf`". These notes are **relocations**.

The **linker** (`ld`, `gold`, `lld`, `mold`) takes many object files and libraries. It picks
one definition for every name (**symbol resolution**), concatenates the code and data
(**section merging**), decides addresses (**layout**), and fills in the holes (**relocation
application**). The result is an executable or a shared library (`.so`).

If a name lives in a shared library, the hole cannot be filled at link time: nobody knows where
`libc.so.6` will be mapped until the program runs. Then the linker writes *dynamic*
relocations into the output, and a second program finishes the job at startup. That program
is the **dynamic loader**, `ld.so` (on x86-64 Linux, `/lib64/ld-linux-x86-64.so.2`). The kernel
starts it before your `main`. It maps the libraries, fills in the holes, runs constructors, and
only then jumps to your code.

Analogy: object files are chapters written by different authors with "see page ??" in the
text. The linker binds the book and fills in the page numbers it can. For references to
*other* books on the shelf (shared libraries), it leaves a table at the back, "look up `printf`
in libc". The loader fills in that table each time someone opens the book.

Both programs use one file format, **ELF** (Executable and Linkable Format).

```mermaid
flowchart TD
    src["main.c, lib.c"] -- "gcc -c (see 13-compilers)" --> obj["main.o, lib.o<br/>code with holes + relocations + symbol table"]
    obj --> ar["libfoo.a<br/>(archive = bag of .o files)"]
    obj -- "static link: ld / gold / lld / mold" --> exe["executable (ET_DYN PIE)<br/>holes for local names filled<br/>dynamic relocs for library names"]
    ar --> exe
    so["libc.so.6, libbump.so<br/>(shared objects)"] -. "only symbol tables read at link time" .-> exe
    exe -- "execve (see 14-linux-kernel)" --> kern["kernel binfmt_elf<br/>maps PT_LOAD segments + PT_INTERP"]
    kern --> ldso["ld.so<br/>maps DT_NEEDED libraries, applies dynamic relocs,<br/>runs constructors"]
    so --> ldso
    ldso --> mainfn["_start, __libc_start_main, main"]
```

Size of the parts I read (`wc -l`):

| File | Lines | Role |
|---|---|---|
| mold `elf/passes.rs` | 4,664 | every link pass: resolution, merging, layout, relocation scan |
| mold `elf/input_files.rs` | 3,749 | parsing `.o`/`.so`, symbol ranking |
| mold `elf/symbol.rs` | 1,972 | sharded symbol table |
| mold whole repo (`*.rs`) | 91,921 | ELF + Mach-O, 20 targets |
| glibc `elf/rtld.c` | 2,840 | `dl_main`: the loader's top level |
| glibc `elf/dl-load.c` | 2,305 | finding and mapping a library |
| glibc `elf/dl-lookup.c` | 887 | symbol lookup, GNU hash |
| glibc `elf/dl-reloc.c` | 405 | relocate one object, RELRO |
| glibc `elf/dl-runtime.c` | 348 | `_dl_fixup`, lazy binding |
| linux `fs/binfmt_elf.c` | 2,146 | `execve` for ELF files |

## 1. ELF: one file, two views

An ELF file starts with a 64-byte **ELF header** (type, machine, entry point, and where the two
tables below are). After that it can be read in two ways:

- **Sections** are the linker's view. They are named pieces: `.text` (code), `.data`
  (initialized writable data), `.bss` (zeroed data, which takes no file space), `.rodata`,
  `.symtab` (symbol table), `.strtab` (the names), `.rela.text` (relocations against `.text`).
  The **section header table** lists them.
- **Segments** are the loader's view. A **program header table** lists `PT_LOAD` ranges
  ("map file bytes X..Y at address A with permissions R-X"), plus `PT_INTERP` (path of the
  loader), `PT_DYNAMIC` (the loader's table of contents), `PT_TLS`, `PT_GNU_RELRO` and
  `PT_GNU_STACK`. The kernel and `ld.so` never look at section headers.

An object file (`ET_REL`) has only sections. An executable or `.so` has both. Many sections
are packed into a few segments, grouped by permission.

A **symbol** is a `(name, section, value, size, type, binding, visibility)` record. **Binding**
is `LOCAL` (file-private, like C `static`), `GLOBAL` or `WEAK`. A symbol with section `UND`
(undefined) is a reference to something defined elsewhere.

A **relocation** (`Elf64_Rela`, 24 bytes) is `(r_offset, r_info = symbol index << 32 | type,
r_addend)`. x86-64 always uses the `RELA` form, with an explicit addend (psABI §4.4).

```mermaid
flowchart LR
    subgraph file["ELF file on disk"]
        eh["ELF header"]
        ph["program headers<br/>(segments)"]
        t[".text"]
        ro[".rodata, .eh_frame"]
        d[".data, .got, .dynamic"]
        sy[".symtab, .strtab"]
        sh["section headers"]
    end
    subgraph mem["process memory"]
        L1["PT_LOAD R-X<br/>code"]
        L2["PT_LOAD R--<br/>read-only data"]
        L3["PT_LOAD RW-<br/>data, GOT<br/>(first part becomes RELRO)"]
    end
    eh --> ph
    eh --> sh
    t --> L1
    ro --> L2
    d --> L3
    sy -. "not loaded, linker and debugger only" .-> sh
```

**Experiment: what is in a tiny object file.**

```c
/* main.c */                              /* lib.c */
#include <stdio.h>                        int counter = 41;
extern int counter;                       int bump(int x) { return x + 1; }
int bump(int);
int main(void) { printf("hi %d\n", bump(counter)); return 0; }
```

`gcc -O1 -c main.c lib.c; readelf -hSrs main.o` shows `Type: REL`, 13 sections, and this
symbol table (trimmed):

| Num | Value | Size | Type | Bind | Ndx | Name |
|---|---|---|---|---|---|---|
| 3 | 0 | 0 | NOTYPE | LOCAL | 5 | `.LC0` (the format string) |
| 4 | 0 | 44 | FUNC | GLOBAL | 1 | `main` |
| 5 | 0 | 0 | NOTYPE | GLOBAL | UND | `counter` |
| 6 | 0 | 0 | NOTYPE | GLOBAL | UND | `bump` |
| 7 | 0 | 0 | NOTYPE | GLOBAL | UND | `printf` |

Every address is 0: an object file has no addresses yet, only section offsets.

Then `readelf -lW` on the linked program (`app`, built in section 2) gives 13 program headers.
The ones that matter:

| Segment | VirtAddr | FileSiz | MemSiz | Flags | Holds |
|---|---|---|---|---|---|
| `INTERP` | 0x318 | 0x1c | 0x1c | R | `/lib64/ld-linux-x86-64.so.2` |
| `LOAD` | 0x0 | 0x6a0 | 0x6a0 | R | headers, `.dynsym`, `.rela.*` |
| `LOAD` | 0x1000 | 0x181 | 0x181 | R E | `.plt`, `.text` |
| `LOAD` | 0x2000 | 0xdc | 0xdc | R | `.rodata`, `.eh_frame` |
| `LOAD` | 0x3db0 | 0x270 | 0x278 | RW | `.init_array`, `.dynamic`, `.got`, `.data`, `.bss` |
| `GNU_RELRO` | 0x3db0 | 0x250 | 0x250 | R | the part of the RW segment made read-only after relocation |

`MemSiz > FileSiz` in the RW segment is `.bss` (8 bytes). The loader zero-fills it.

## 2. What the compiler leaves for the linker: relocations

The psABI defines each relocation type as a formula. The letters are: **S** = the symbol's
address, **A** = the addend, **P** = the address of the place being patched, **L** = the
address of the symbol's PLT entry, **G** = the offset of the symbol's GOT entry, **GOT** = the
GOT address, **B** = the load base of the object (psABI Table 4.9):

| Type | # | Formula | Used for |
|---|---|---|---|
| `R_X86_64_64` | 1 | S + A | absolute 64-bit pointer in data |
| `R_X86_64_PC32` | 2 | S + A − P | `mov counter(%rip)`: PC-relative data access |
| `R_X86_64_PLT32` | 4 | L + A − P | `call bump` (the linker may use S if the callee is local) |
| `R_X86_64_COPY` | 5 | — | dynamic: copy a library variable into the executable |
| `R_X86_64_GLOB_DAT` | 6 | S | dynamic: fill a GOT slot |
| `R_X86_64_JUMP_SLOT` | 7 | S | dynamic: fill a PLT GOT slot (may be lazy) |
| `R_X86_64_RELATIVE` | 8 | B + A | dynamic: pointer inside the same object, needs only the load base |
| `R_X86_64_REX_GOTPCRELX` | 42 | G + GOT + A − P | `mov sym@GOTPCREL(%rip)`, which the linker may relax |

The addend is −4 in all of the `call`/`mov` cases below. On x86 the PC is the address of the
*next* instruction, which is 4 bytes after the 32-bit field.

**Experiment: relocations before and after linking.** In `main.o` (`readelf -rW`,
`objdump -dr`):

| Offset | Type | Symbol + addend | Instruction |
|---|---|---|---|
| 0x06 | `R_X86_64_PC32` | `counter − 4` | `mov 0x0(%rip),%edi` |
| 0x0b | `R_X86_64_PLT32` | `bump − 4` | `call` with a zero displacement |
| 0x14 | `R_X86_64_PC32` | `.LC0 − 4` | `lea 0x0(%rip),%rdi` |
| 0x1e | `R_X86_64_PLT32` | `printf − 4` | `call` with a zero displacement |

I linked the same `main.o` two ways:

| | `gcc main.o lib.o -o app_local` | `gcc main.o -L. -lbump -o app` (lib.c as `libbump.so`) |
|---|---|---|
| `mov counter` | `mov 0x2ed5(%rip)` → `0x4018 <counter>` in own `.data` | `mov 0x2ecd(%rip)` → `0x4020`, a **COPY** of the library's variable in own `.bss` |
| `call bump` | `call 1165 <bump>` (direct) | `call 1040 <bump@plt>` |
| `call printf` | `call 1030 <printf@plt>` | `call 1030 <printf@plt>` |
| `.rela.dyn` | — | 9 entries: 3 `RELATIVE`, 5 `GLOB_DAT`, 1 `COPY counter` |
| `.rela.plt` | — | 2 `JUMP_SLOT`: `printf@GLIBC_2.2.5`, `bump` |

So the linker turned every static relocation into either a final value or a dynamic
relocation for `ld.so`. The `COPY` relocation exists because `main.o` was compiled as if
`counter` were local (PC32, not through the GOT). The executable reserves space for the
variable, and `ld.so` copies the library's initial value 41 into it at startup. The library
then uses the executable's copy too. This is a classic trick with known problems (the
executable's copy gets the size the library had at link time).

**Relaxation.** With `-fPIC` the compiler cannot assume `counter` is local, so it emits
`mov counter@GOTPCREL(%rip),%rax` with `R_X86_64_REX_GOTPCRELX`. The "X" means "you may rewrite
this". When I linked that `.o` together with `lib.o` statically, both GNU ld and mold changed
the instruction:

| | instruction at `main+4` |
|---|---|
| `main_pic.o` | `mov 0x0(%rip),%rax` (load address from a GOT slot) |
| linked by GNU ld | `lea 0x2ed4(%rip),%rax # 4018 <counter>` |
| linked by mold | `lea 0x227c(%rip),%rax # 3950 <counter>` |

`mov` became `lea`: one memory load less, and no GOT slot. mold's table of byte patterns is
`relax_gotpcrelx` in `elf/arch/x86_64.rs:626`, for example `0x488b05 => 0x8d05 // mov
0(%rip), %rax -> lea 0(%rip), %rax`, and `ff15` → `e8` turns `call *GOT` into a direct `call`.
The psABI's Appendix B ("Optimize GOTPCRELX Relocations") is the spec for this.

## 3. Static linking: resolution, archives, COMDAT and weak symbols

The linker's steps (Ian Lance Taylor, parts 2 and 5; and mold's `elf/driver.rs`):

1. **Read inputs.** Object files are always included. An **archive** (`.a`) is a bag of
   `.o` files plus an index of the symbols they define. A member is pulled in only if it
   defines a symbol that is still undefined.
2. **Resolve symbols.** For each global name, pick one definition. Two strong definitions are
   an error. A strong definition beats a **weak** one. A **COMMON** symbol (old-style
   uninitialized C global) loses to any real definition.
3. **Drop duplicates.** C++ inline functions and templates are emitted into every object
   file that uses them, each in a **COMDAT group** (a `SHT_GROUP` section keyed by a
   signature). The linker keeps the first group with each key and discards the rest.
4. **Lay out.** Merge input sections by name and flags into output sections (all `.text.*`
   into `.text`), deduplicate mergeable strings (`SHF_MERGE|SHF_STRINGS`), sort, assign
   addresses and file offsets, and build synthetic sections (GOT, PLT, `.dynsym`, hash tables).
5. **Scan relocations** to learn which symbols need GOT/PLT entries or dynamic relocations.
6. **Copy and relocate.** Write each section to the output and apply each relocation.

mold encodes "who wins" as a rank (`elf/input_files.rs:3421-3452`, `symbol_rank_from_fields`):

| Rank | Definition |
|---|---|
| 1 | strong, in an object file |
| 2 | weak, in an object file |
| 3 | strong, in a DSO or a not-yet-extracted archive member |
| 4 | weak, in a DSO or archive member |
| 5 / 6 | COMMON (object / archive) |
| 7 | undefined |

Ties go to the file that comes first on the command line. The comment there says "the above
priorities are based on heuristics and not on exact science".

**Experiment: archive order.** `m.o` calls `a()` in `libA.a`, and `a()` calls `b()` in
`libB.a`.

| Linker | `m.o libA.a libB.a` | `m.o libB.a libA.a` |
|---|---|---|
| GNU ld 2.40 | links, exit 3 | `undefined reference to 'b'` |
| gold | links | `undefined reference to 'b'` |
| lld 14 | links | **links** |
| mold 1.10 | links | **links** |
| GNU ld with `--start-group libB.a libA.a --end-group` | — | links |

GNU ld and gold scan archives in one left-to-right pass. When they reach `libB.a`, nobody needs
`b` yet. When `libA.a` later adds that need, `libB.a` is already behind them. lld and mold
first load the symbol tables of *all* archives, then compute which members are reachable. mold
does it in two phases: a parallel `resolve_symbols_pass` over every file, including
unextracted members at a low rank, then `mark_live_objects`, a graph search from the
always-included files (`elf/passes.rs:210-354`, `661-735`). It then clears the symbols and
resolves again over only the live files. The paper abstract calls this "decoupling" symbol
resolution from archive processing. It is what makes the step parallel.

**Experiment: COMDAT and weak.** A header with `inline int sq(int x)` included by two C++
files gives each `.o` a group: `COMDAT group section [1] '.group' [_Z2sqi] contains 1 sections:
.text._Z2sqi`. Both `nm` outputs show `W _Z2sqi` (weak), and the final binary has exactly one
`sq(int)` at `0x1143`. In C, `__attribute__((weak)) void hook(void)` in `w1.c` printed
`default weak hook` when linked alone. Adding `w2.c` with a strong `hook` (`T`) printed
`strong hook from w2.o`, with no duplicate-symbol error.

```mermaid
flowchart LR
    subgraph res["resolve: which definitions, which files"]
        direction TB
        rd
        gs
        r1
        live
        r2
    end
    subgraph out["lay out and write"]
        direction TB
        merge
        osec
        scan
        copy
        bid
    end
    rd["read_input_files<br/>mmap every .o, .a member, .so in parallel<br/>hash every global name once"] --> gs["gather_symbols<br/>one thread per hash shard builds the table"]
    gs --> r1["resolve_symbols_pass (parallel per file)<br/>lowest rank wins, per-symbol spin lock"]
    r1 --> live["mark_live_objects<br/>graph search: which archive members are needed"]
    live --> r2["clear_symbols, then COMDAT selection,<br/>then resolve again over live files only"]
    res --> out
    merge["create_merged_sections<br/>dedupe strings in a concurrent hash map"]
    merge --> osec["create_output_sections, sort, set addresses"]
    osec --> scan["scan_relocations (parallel)<br/>decide GOT, PLT, dynamic relocs"]
    scan --> copy["copy_chunks (parallel)<br/>write each section and apply relocations into the mmapped output"]
    copy --> bid["build-id hash, close file<br/>parent process exits first (fork trick)"]
```

## 4. PIC, the GOT and the PLT: lazy binding, BIND_NOW and RELRO

A shared library can be mapped at any address, and its code pages are shared between
processes, so the code must not be patched. **Position-independent code** (PIC, `-fPIC`)
follows two rules:

- Reach your *own* things PC-relatively (`lea x(%rip)`). Their distance is fixed at link time.
- Reach things that *might be elsewhere* through a table of pointers in writable data, the
  **Global Offset Table** (GOT). The loader fills the GOT. Code reads `mov x@GOTPCREL(%rip)`.

A **PIE** (position-independent executable, gcc's default on Debian) is an executable built
the same way, so that ASLR can move it. Its ELF type is `ET_DYN`, like a library.

For function calls there is one more level, the **Procedure Linkage Table** (PLT). Each
external function gets a 16-byte stub in `.plt` and an 8-byte slot in `.got.plt`. The stub
jumps through the slot. Disassembly of `app` (`objdump -d -j .plt`):

```
0000000000001020 <.plt>:   push 0x2fca(%rip)  # GOT+8:  link_map of this object
                           jmp *0x2fcc(%rip)  # GOT+16: ld.so's resolver
0000000000001040 <bump@plt>:
    1040: jmp  *0x2fc2(%rip)  # 4008 <bump@got.plt>
    1046: push $0x1           # index of bump in .rela.plt
    104b: jmp  1020 <.plt>
```

In the file, `bump@got.plt` contains `0x1046`, the address of the `push` just after the
indirect `jmp` (`objdump -s -j .got.plt`: `4008 46100000 00000000`). So the first call jumps
through the slot to the next instruction, pushes the relocation index, and enters PLT0. PLT0
pushes `GOT[1]` and jumps to `GOT[2]`. That is **lazy binding**: nothing is looked up until a
function is first called.

`ld.so` fills `GOT[1]` and `GOT[2]` in `elf_machine_runtime_setup`
(`sysdeps/x86_64/dl-machine.h:70-120`): `*(got + 1) = l` ("Identify this shared object") and
`GOT[2]` = `_dl_runtime_resolve_{fxsave,xsave,xsavec}`. The variant is chosen by CPU features.
The trampoline (`sysdeps/x86_64/dl-trampoline.h:37-124`) saves the argument registers *and the
whole vector state* with `xsavec`, because the callee's arguments may be in `%xmm`/`%zmm`. It
calls `_dl_fixup(link_map, reloc_index)` (`elf/dl-runtime.c:41`), restores everything, and
does `jmp *%r11` to the real function. `_dl_fixup` finds the `Elf64_Rela` for that index,
reads the symbol and its version, calls `_dl_lookup_symbol_x`, and writes the answer into the
GOT slot with `elf_machine_fixup_plt`. Later calls do `jmp *slot` straight to the function.

```mermaid
sequenceDiagram
    participant M as main
    participant P as bump@plt
    participant G as GOT slot for bump
    participant T as _dl_runtime_resolve_xsavec
    participant F as _dl_fixup
    participant B as bump in libbump.so
    M->>P: call bump@plt
    P->>G: jmp *slot
    G-->>P: slot holds bump@plt+6
    P->>T: push 1, push GOT[1], jmp *GOT[2]
    T->>T: xsavec vector regs, save rdi..r9
    T->>F: _dl_fixup(link_map, 1)
    F->>F: _dl_lookup_symbol_x("bump")
    F->>G: write 0x7ffff7fbe0f9
    F-->>T: return address
    T->>B: restore regs, jmp *r11
    B-->>M: return 2
    Note over M,B: second call: jmp *slot goes straight to bump
```

**Experiment: the GOT slot before and after the first call** (gdb 13.1, ASLR off, break at
`main` and after the `call bump@plt`):

| `.got.plt` entry | at `main` entry | after first `bump()` |
|---|---|---|
| `GOT[0]` (0x…7fe8) | `0x3dc0` = link-time address of `.dynamic` | same |
| `GOT[1]` | `0x7ffff7ffe2e0` = `struct link_map *` of the executable (`l_name` = `""`) | same |
| `GOT[2]` | `0x7ffff7fdc290` = `_dl_runtime_resolve_xsavec` in ld.so | same |
| `printf` slot | `0x555555555036` = `bump@plt − 10`, i.e. `printf@plt+6` | same (printf not called yet) |
| `bump` slot | `0x555555555046` = `bump@plt + 6` | **`0x7ffff7fbe0f9` = `bump` in `libbump.so`** |

**Experiment: what the first call costs.** `firstcall.c` times `bump(1)` and then `bump(a)`
with `clock_gettime`. Median of 31 runs, in ns, including about 34 ns of timer overhead:

| Binary | first call | second call | empty timer pair |
|---|---|---|---|
| lazy (default) | 278 | 46 | 34 |
| `-Wl,-z,now` | 85 | 49 | 34 |

So a lazy resolution costs about 190 ns more than the first (cold-cache) call of a pre-bound
slot. A real program pays that once per imported function that it calls.

**BIND_NOW and RELRO.** With `-z now` (`DT_FLAGS = BIND_NOW`, `FLAGS_1 = NOW PIE`),
`_dl_relocate_object_no_relro` sets `lazy = 0` (`elf/dl-reloc.c:205-245`), and every
`JUMP_SLOT` is resolved at startup. `LD_BIND_NOW=1` does the same for every object. Then the GOT
never needs to be written again. In `app_now` the linker put the PLT slots into `.got` (0x50
bytes, no separate `.got.plt`) and made `GNU_RELRO` cover it (0x270 bytes vs 0x250 before).
After relocating, `_dl_protect_relro` (`dl-reloc.c:351`) `mprotect`s the RELRO range to
`PROT_READ`. You can see these calls in the strace in section 5:
`mprotect(0x55b7baef3000, 4096, PROT_READ)`. This is "full RELRO". An attacker who can write
memory can no longer redirect a GOT slot. With lazy binding the PLT part of the GOT has to
stay writable. `gcc -fno-plt` removes the stub completely: the call site becomes
`call *0x2ebf(%rip) # 3ff8 <bump@Base>`.

## 5. From execve to main: binfmt_elf and ld.so

```mermaid
sequenceDiagram
    participant Sh as shell
    participant K as kernel load_elf_binary
    participant L as ld.so (_dl_start, dl_main)
    participant Lib as libc.so.6, libbump.so
    participant A as app
    Sh->>K: execve("./app")
    K->>K: read program headers, find PT_INTERP
    K->>K: map app PT_LOADs at ELF_ET_DYN_BASE + random
    K->>K: load_elf_interp: map ld.so elsewhere
    K->>K: create_elf_tables: argv, envp, auxv (AT_PHDR, AT_ENTRY, AT_BASE)
    K->>L: START_THREAD at ld.so entry
    L->>L: relocate itself, read auxv, LD_PRELOAD
    L->>Lib: _dl_map_object_deps: open, mmap each DT_NEEDED
    L->>L: relocate every object, last dependency first
    L->>L: mprotect RELRO ranges
    L->>Lib: _dl_init: DT_INIT, DT_INIT_ARRAY (dependencies first)
    L->>A: jump to AT_ENTRY (_start)
    A->>A: __libc_start_main runs app constructors, then main
```

**Kernel side** (`fs/binfmt_elf.c`, `load_elf_binary` at `:829`). The loop at `:871-933` looks
for `PT_INTERP`. It reads the path, checks that it is NUL-terminated, and opens it with
`bprm_open_interpreter` (new in 7.4: `fs/exec.c:1451`, so a `binfmt_misc` entry can substitute
a different loader). For a PIE with an interpreter, the load bias is
`ELF_ET_DYN_BASE + arch_mmap_rnd()` (`:1139-1145`, the "DOC: PIE handling" comment). Each
`PT_LOAD` is mapped with `elf_load` (`:412`). The interpreter is mapped by `load_elf_interp`
(`:642`, called at `:1254`), and the entry point becomes the *interpreter's* `e_entry`.
`create_elf_tables` (`:165`) pushes argc, argv, envp and the **auxiliary vector** onto the new
stack: `AT_PHDR`, `AT_BASE` (where ld.so is), `AT_ENTRY` (the program's own entry), `AT_RANDOM`,
and others (`:252-263`). `START_THREAD` (`:1376`) sets the user registers. The kernel never
reads `DT_NEEDED`. Libraries are entirely the loader's job. [14-linux-kernel.md](14-linux-kernel.md)
covers the system call path into `execve`.

`LD_SHOW_AUXV=1 ./app`: `AT_PHDR 0x55c61a7b7040`, `AT_PHNUM 13`, `AT_BASE 0x7face19bb000`,
`AT_ENTRY 0x55c61a7b8060`. The file's entry is `0x1060`, so the load bias was
`0x55c61a7b7000`. ld.so's own type is `DYN` with entry `0x1ab70`.

**Loader side** (`elf/rtld.c`). `_dl_start` (`:518`) relocates ld.so itself before it can call
any of its own functions through a GOT. `dl_main` (`:1352`) then runs `handle_preload_list`
for `LD_PRELOAD` (`:850`, `:1824`) and reads `/etc/ld.so.preload` (`:1844`).
`_dl_map_object_deps` (`:1947`) does a breadth-first walk of `DT_NEEDED`. Each library is found
through `DT_RUNPATH`, `/etc/ld.so.cache` or default paths, and mapped by
`_dl_map_object_from_fd` (`dl-load.c:944`) and `_dl_map_segments`. Next, the loop at
`rtld.c:2269-2290` walks the objects in reverse (`while (i-- > 0)`), so dependencies are
relocated before the objects that use them, and calls `_dl_relocate_object` on each. Finally
`_dl_start_user` (asm in `dl-machine.h:136-170`) calls `_dl_init` (`dl-init.c:80`). That runs
each library's `DT_INIT` and `DT_INIT_ARRAY` (`call_init`, `:26`), dependencies first, and
jumps to the program's entry.

**Experiment: the startup syscalls.** `strace ./hello_dyn` shows the loader at work (35
syscalls in `strace -c`):

```
access("/etc/ld.so.preload", R_OK)  = -1 ENOENT
openat("/etc/ld.so.cache") ... mmap(50711 bytes) ... close
openat("/lib/x86_64-linux-gnu/libc.so.6")
read(832 bytes: ELF header) ; pread64(784 bytes: program headers)
mmap(NULL, 1974096, PROT_READ)                      # reserve the whole span
mmap(+0x26000,  1400832, PROT_READ|PROT_EXEC, MAP_FIXED)   # .text
mmap(+0x17c000, 339968,  PROT_READ, MAP_FIXED)              # .rodata
mmap(+0x1cf000, 24576,   PROT_READ|PROT_WRITE, MAP_FIXED)   # .data/.got
mmap(53072 anonymous)                                       # .bss
arch_prctl(ARCH_SET_FS) ; set_tid_address ; rseq             # TLS + thread setup
mprotect(libc RELRO, 16384, PROT_READ) ; mprotect(app RELRO) ; mprotect(ld.so RELRO)
munmap(ld.so.cache) ... write(1, "hello\n") ; exit_group
```

The "reserve then `MAP_FIXED`" pattern is `_dl_map_segments`. It makes sure that all segments
of one library keep their relative distances. The static binary skips everything from
`access` to the `mprotect`s and uses `brk` for its TLS block.

**Experiment: static vs dynamic hello.** `gcc -O2`, `-static` and `-static-pie`. Startup is
measured by fork+exec+wait from a small C harness (`bench.c`, 41 runs × 3 rounds, interleaved),
plus `perf stat -r 30`:

| Binary | File size | Syscalls | Median wall (3 rounds), µs | perf task-clock | page faults |
|---|---|---|---|---|---|
| C `hello_dyn` | 15,960 B | 35 | 752 / 763 / 748 | 0.74 ms | 50 |
| C `hello_static` | 762,424 B | 17 | 653 / 664 / 595 | 0.59 ms | 24 |
| C `hello_spie` (static-pie) | 808,008 B | 17 | 663 / 669 / 654 | 0.62 ms | 26 |
| C++ `hpp_dyn` (iostream) | 16,640 B | 65 | 1,185 / 1,173 / 1,150 | — | — |
| C++ `hpp_static` | 2,215,536 B | 18 | 600 / 596 / 605 | — | — |

```mermaid
xychart-beta
    title "Startup, median wall time (us)"
    x-axis ["C dyn", "C static", "C static-pie", "C++ dyn", "C++ static"]
    y-axis "microseconds" 0 --> 1300
    bar [752, 653, 663, 1173, 600]
```

Most of the ~600 µs floor is `fork`+`execve`+`exit` in this VM. Dynamic linking adds about
0.1 ms for C (libc only) and about 0.57 ms for C++ (libstdc++, libm, libgcc_s: 1,766 symbol
relocations plus 899 relative ones, according to `LD_DEBUG=statistics`). Static-pie costs a
little more than plain static because it relocates itself (`_dl_relocate_static_pie`, so
relative relocations are applied at startup even without `ld.so`).

**Experiment: where startup goes in a big dynamic program.** `ld.lld` links against the
110 MB `libLLVM-14.so.1` plus 13 more libraries. `readelf -r` on libLLVM counts 335,619
`R_X86_64_RELATIVE`, 15,749 `R_X86_64_64`, 3,309 `GLOB_DAT` and 477 `JUMP_SLOT`.
`perf record -e cpu-clock` over 40 runs of `ld.lld --version`:

| DSO / symbol | share of user samples |
|---|---|
| `ld-linux-x86-64.so.2` total | **77.7%** |
| `_dl_relocate_object` | 23.8% |
| `_dl_lookup_symbol_x` + `do_lookup_x` + `check_match` + `strcmp` | 38.9% |
| `intel_check_word` + `handle_intel` (cache-size detection via `cpuid`) | 8.6% |
| `libLLVM-14.so.1` | 11.6% |

So `ld.lld --version` (8.7 ms task-clock, 3,036 page faults) spends about three quarters of
its time in the loader before `main`. `LD_DEBUG=statistics` agrees on the share (88.5% of the
loader's time is relocation), but it reports only 1.97 M cycles total (≈0.76 ms at 2.6 GHz).
That is much less than perf's 6.7 ms. My guess, not verified, is that the 3,000 copy-on-write
page faults triggered by writing relocated pointers are charged to user IPs in `cpu-clock:u`
samples but not counted by rtld's `rdtsc` timer the same way, or that the TSC rate seen in
this VM is not 2.6 GHz. The `cpuid` cost is an inference too: `cpuid` traps to the hypervisor
in a VM.

**Experiment: lazy vs LD_BIND_NOW at startup** (`bench`, 7 runs × 3 rounds, interleaved, median
CPU µs):

| Program | lazy | `LD_BIND_NOW=1` | symbol relocs lazy → now (`LD_DEBUG=statistics`) | relative relocs |
|---|---|---|---|---|
| `ld.lld --version` | 8,078 / 8,030 / 8,203 | 8,364 / 8,321 / 8,334 | 12,605 → 15,144 | 365,316 |
| `python3 -c pass` | 7,204 / 7,133 / 7,109 | 7,172 / 7,239 / 7,161 | 402 → 786 | 22,683 |

Lazy binding saved about 0.25 ms (3%) for lld and nothing measurable for Python. The reason is
in the counts: `JUMP_SLOT`s are a small minority. The 365,316 `RELATIVE` relocations (C++
vtables and pointer tables, which need only `base + addend`) and the `GLOB_DAT`s for data are
never lazy. Lazy binding was designed when PLT calls dominated, and in C++ code they no longer
do. This is one reason several distributions' hardening flags (Fedora, Ubuntu, from memory)
link with `-z now` by default. Newer toolchains also shrink the relative relocations with
`DT_RELR`, a compact bitmap encoding. glibc 2.36's libc already defines a
`GLIBC_ABI_DT_RELR` version node (section 6), but none of the binaries here use `DT_RELR`.

## 6. Symbol lookup: GNU hash, interposition, versioning

At runtime, every symbolic relocation becomes a lookup: "find the first object in the
**search scope** that defines `bump` with a compatible version". The scope is the executable,
then `LD_PRELOAD` libraries, then `DT_NEEDED` libraries in breadth-first order. **The first
definition found wins**, even if the library making the reference has its own definition.
This rule is **interposition**, and it is why `LD_PRELOAD` works.

`_dl_lookup_symbol_x` (`elf/dl-lookup.c:762`) hashes the name once with the GNU hash, which is
DJB's `h = h*33 + c` starting from 5381 (`sysdeps/generic/dl-new-hash.h:30-32`; the fast path
unrolls it to `h *= 33*33`). Then `do_lookup_x` (`:339`) walks the scope. For each object:

1. **Bloom filter** (`:408-417`): read one 64-bit word of `l_gnu_bitmask`, test two bits
   derived from the hash (`hash % 64` and `(hash >> l_gnu_shift) % 64`). If either bit is 0,
   the object surely does not define the name. Skip it.
2. **Bucket**: `l_gnu_buckets[hash % nbuckets]` gives the first symbol index of a chain.
3. **Chain**: compare 31 bits of the stored hash (`(*hasharr ^ new_hash) >> 1 == 0`). Only on a
   match call `check_match`, which does the `strcmp` and the version check. The low bit marks
   the chain's end.

The old SysV `DT_HASH` path (`:440-460`) has no Bloom filter and must `strcmp` every chain
entry.

```mermaid
flowchart TD
    start["lookup name, e.g. bump<br/>h = djb hash (h*33+c)"] --> obj{"next object in scope?<br/>exe, LD_PRELOAD libs, DT_NEEDED libs"}
    obj -- "none left" --> undef["undefined symbol error<br/>(or weak reference = 0)"]
    obj -- "yes" --> bloom{"bloom word: bits h%64 and<br/>(h shift s)%64 both set?"}
    bloom -- "no (about 91% of foreign names)" --> obj
    bloom -- "yes" --> bucket["bucket = buckets[h % nbuckets]"]
    bucket --> chain{"walk chain: stored hash<br/>equals h (31 bits)?"}
    chain -- "no match, chain ends" --> obj
    chain -- "match" --> cm{"check_match: strcmp,<br/>symbol type, version"}
    cm -- "no" --> chain
    cm -- "yes" --> found["found: base + st_value<br/>first match wins = interposition"]
```

**Experiment: how good is the Bloom filter?** I parsed `.gnu.hash` with a small Python script
and tested names that each library does *not* define:

| Library | nbuckets | bloom words | shift | defined dynsyms | foreign names tested | pass the filter |
|---|---|---|---|---|---|---|
| `libc.so.6` | 1,009 | 256 | 14 | 2,782 | 44,459 (from libLLVM) | 3,716 (8.4%) |
| `libLLVM-14.so.1` | 32,771 | 4,096 | 18 | 44,459 | 2,782 (from libc) | 232 (8.3%) |
| `libstdc++.so.6` | 2,044 | 512 | 15 | 5,954 | 44,458 | 4,296 (9.7%) |

So for about 91% of the objects that do not define a name, the loader reads one cache line of
the filter and moves on. That matters because a symbol defined in the 14th library is searched
in the 13 before it first.

**Experiment: LD_DEBUG.** For the 2-library `app`, `LD_DEBUG=symbols` printed 274
`lookup in file=` lines, and `LD_DEBUG=bindings` printed 85 bindings. For example,
`printf` was looked up in `./app`, then `libbump.so`, then found in `libc.so.6`:

```
binding file ./app [0] to /tmp/linkers-exp/libbump.so [0]: normal symbol `bump'
binding file ./app [0] to /tmp/linkers-exp/libbump.so [0]: normal symbol `counter'
binding file ./app [0] to /lib/x86_64-linux-gnu/libc.so.6 [0]: normal symbol `printf' [GLIBC_2.2.5]
```

58 of the 85 bindings were libc binding to *itself*: libc's exported functions are
interposable even from inside libc, unless glibc binds them internally with hidden aliases.
`dlsym` timing (`dls.c`, best of 5 × 1M calls) shows the cost of a full scope walk:

| Name | `dlsym(RTLD_DEFAULT)` | `dlsym(libLLVM handle)` |
|---|---|---|
| `printf` | 76.7 ns | 109.3 ns |
| `memcpy` | 84.6 ns | 113.4 ns |
| `zzz_not_there` (misses everywhere) | 229.6 ns | 297.2 ns |
| an LLVM C++ symbol | 238.6 ns (not in scope) | 145.8 ns (found) |

**Experiment: interposition with LD_PRELOAD.** `fake.so` defines `clock_gettime`, calls the
real one via `dlsym(RTLD_NEXT, …)` (the next definition in search order), and then overwrites
`CLOCK_REALTIME` with 2000-01-01:

| Command | Output |
|---|---|
| `TZ=UTC date` | `Wed Nov  4 08:53:44 UTC 2026` |
| `TZ=UTC LD_PRELOAD=./fake.so date` | `Sat Jan  1 00:00:00 UTC 2000` |
| `LD_PRELOAD=./fake.so python3 -c 'print(time.time())'` | `946684800.0` |
| same, `time.gmtime()` | real 2026 date (this path goes through `time()`, not `clock_gettime`) |
| `LD_PRELOAD=./fake.so ./now_dyn` (prints `clock_gettime`, `time(NULL)`) | `946684800 1793782429` |
| `LD_PRELOAD=./fake.so ./now_static` | `1793782429 1793782429`: no effect |

`LD_DEBUG=bindings` shows the chain:
`date → fake.so: clock_gettime [GLIBC_2.17]` and `fake.so → libc.so.6: clock_gettime`.
Interposition works only on calls that go through the dynamic symbol table. libc's own
`time()` reaches the vDSO without calling the exported `clock_gettime`, and a static binary
has no loader at all. That is the limit of replacing `malloc` this way, which
[35-allocators.md](35-allocators.md) uses for jemalloc and mimalloc.

**Symbol versioning.** A library can export several definitions of one name, each tagged with
a version node (`.gnu.version_d`). Each executable records which version it linked against
(`.gnu.version_r`, plus a per-symbol index in `.gnu.version`). `_dl_fixup` reads that index
(`vernum[...] & 0x7fff`) and passes the version to the lookup. glibc 2.36's libc defines
**39** version nodes (`libc.so.6`, `GLIBC_2.2.5` … `GLIBC_ABI_DT_RELR`, `GLIBC_PRIVATE`), and
547 dynamic symbols are non-default (hidden) versions. `objdump -T` puts those in parentheses:

```
000000000009be70 g   iD  .text  0000000000000109  GLIBC_2.14  memcpy
00000000000a2d70 g    DF .text  0000000000000028 (GLIBC_2.2.5) memcpy
00000000000cf420 g    DF .text  000000000000006a  GLIBC_2.17  clock_gettime
00000000000cf420 g    DF .text  000000000000006a (GLIBC_2.2.5) clock_gettime
0000000000089380 g    DF .text  0000000000000eed  GLIBC_2.34  pthread_create
```

`memcpy@GLIBC_2.2.5` is the old one. Some programs copied overlapping buffers with it, and it
behaved like `memmove`. When glibc 2.14 shipped a faster `memcpy` that broke them, the new one
got a new version, and old binaries keep the old behaviour. The new one is `iD`: an **IFUNC**
(the `i` flag). The loader calls a resolver function that picks an AVX2 or EVEX variant for
this CPU (58 IFUNC symbols in this libc). `clock_gettime` shows the other use: same address
under two versions, because it moved from librt into libc in 2.17.

**Experiment: pick a version.** `ver.c` calls `memcpy`. Built normally, `objdump -T` shows
`*UND* (GLIBC_2.14) memcpy`. With `__asm__(".symver memcpy, memcpy@GLIBC_2.2.5")` it shows
`*UND* (GLIBC_2.2.5) memcpy`, and `LD_DEBUG=bindings` confirms
`normal symbol 'memcpy' [GLIBC_2.2.5]` vs `[GLIBC_2.14]`. This is how people build binaries
that run on older glibc: an executable needs the *newest* version node it references (here,
`GLIBC_2.34` from `__libc_start_main` in both builds).

## 7. Thread-local storage: four models

`__thread int tcount;` gives each thread its own copy. On x86-64 the `%fs` register points at
the thread's control block, and TLS blocks are at fixed offsets from it. How the code finds
`tcount` depends on what is known at compile and link time (psABI §4.4 TLS relocations; Ian
Lance Taylor part 7; Ulrich Drepper's *ELF Handling For Thread-Local Storage*, from memory):

| Model | Flag | Code for `++tcount` (`objdump` of `-O2` `tls.c`) | Relocations | When it works |
|---|---|---|---|---|
| General Dynamic | `-fPIC` (default) | `lea tcount@tlsgd(%rip),%rdi; call __tls_get_addr` | `TLSGD`, `PLT32 __tls_get_addr` | any module, including `dlopen`ed |
| Local Dynamic | `-ftls-model=local-dynamic` | one `__tls_get_addr` per function, then `DTPOFF32` offsets | `TLSLD`, `DTPOFF32` ×2 | variable in the same module |
| Initial Exec | `-ftls-model=initial-exec` | `mov tcount@gottpoff(%rip),%rdx; mov %fs:(%rdx),%eax` | `GOTTPOFF` | module loaded at startup |
| Local Exec | `-fPIE` | `mov %fs:tcount@tpoff,%eax` | `TPOFF32` ×2 | variable in the executable |

The linker **relaxes** these too. I linked the GD-compiled `tgd.o` into an executable, and the
call to `__tls_get_addr` was gone: `get` became `mov %fs:0x0,%rax; lea -0x4(%rax),%rax`
(Local Exec), because now the offset is known.

**Experiment: cost per access.** 10⁸ calls to `get()`, median CPU over 3 rounds of 3 runs
(wall time was inflated by neighbours, so CPU is the number to read):

| Build of `get()` | CPU ms per 10⁸ calls | ns per call |
|---|---|---|
| in the exe (GD code relaxed to LE) | 55.7 / 55.7 / 57.6 | 0.56 |
| `.so`, initial-exec | 63.3 / 63.4 / 62.7 | 0.63 |
| `.so`, general dynamic | 112.7 / 111.2 / 111.8 | 1.12 |
| `.so`, local dynamic | 111.5 / 114.1 / 115.3 | 1.14 |

```mermaid
xychart-beta
    title "TLS access, ns per call"
    x-axis ["exe (LE)", "so IE", "so GD", "so LD"]
    y-axis "ns" 0 --> 1.3
    bar [0.56, 0.63, 1.12, 1.14]
```

The calls also go through the PLT for the `.so` versions. The extra 0.5 ns of GD/LD is the
`__tls_get_addr` call (a DTV lookup, `elf/dl-tls.c`). With one variable per function, LD has
no advantage over GD. glibc also supports TLS descriptors (`-mtls-dialect=gnu2`,
`dl-tlsdesc.S`), which make the dynamic case nearly as cheap as IE. I did not measure it.

## 8. Why mold is fast

mold's README says it "links 4.9x faster than LLVM lld … at the median" (August 2026
benchmarks on a 64-core Threadripper). The paper abstract says the speedup comes "from the
cumulative effect of parallelizing all passes", and that "no single optimization dominates".
Reading the Rust source, the ideas are:

1. **Every pass is data-parallel over files or sections**, using rayon (`par_iter` appears in
   almost every function of `passes.rs`). GNU ld is single-threaded. gold can use threads for
   some passes (`--threads`). lld parallelizes some passes (relocation writing, string merging)
   but, per the paper, keeps a serial symbol resolution entangled with archive processing.
2. **Symbol resolution without a global lock.** While files are parsed, each worker hashes every
   global name once and records it in its own per-shard bins (`Bins`, `elf/symbol.rs:1361`).
   `gather_symbols` (`passes.rs:405`) then fills each shard of the symbol table from one
   thread: "no synchronization is needed, unlike interning symbols directly into a concurrent
   hash table". `resolve_symbols_pass` (`:447`) runs per file in parallel, and each `Symbol`
   has a byte-sized spin lock (`SymbolEditor::with_symbol`, `input_files.rs:3493`).
3. **Resolve first, then extract archive members** (section 3), so resolution is a parallel map
   plus a parallel graph search (`mark_live_files` spawns one task per newly live file,
   `passes.rs:206-221`).
4. **String merging with a sized lock-free hash map.** `common/concurrent_map.rs` is
   open-addressing, inserts by compare-and-swap on the key pointer, and "just aborts if it
   becomes full". So mold first *estimates* the number of distinct strings with a
   **HyperLogLog** sketch per section, merged across files (`chunks/merged.rs:276-294`), and
   allocates 1.5× that. Merging `.debug_str` and `.rodata.str` is one of the biggest costs in
   debug links.
5. **Avoid work.** Input files are `mmap`ped and never copied. Names are slices into the
   mapping. The output file is `mmap`ped too, and each section is written in place by
   `copy_chunks` in parallel (`driver.rs:537-560`). `scan_relocations` runs once per section
   and decides GOT/PLT needs up front.
6. **Hide exit time.** `fork_child` (`common/subprocess.rs:16-66`): "Exiting from a program with
   large memory usage is slow -- it may take a few hundred milliseconds. To hide the latency,
   we fork a child and let it do the actual linking work." The parent returns as soon as the
   child writes one byte to a pipe after closing the output. The child unmaps its memory in
   the background.

**Experiment: link git with four linkers.** I built git (`50fe5cc`, 2026-10-30) with
`make -j1 CFLAGS='-O1 -g'` and no curl/openssl/gettext. That took 2 min 33 s wall, 58 s CPU,
437 compiler calls. The final link has **132 `.o` files + `libgit.a` (303 members) + `-ldl
-lz -lpthread`**. I re-ran the exact `cc … -o git` command with `-fuse-ld=X`, 5 runs × 3
interleaved rounds. The table shows the median CPU time (user+sys of the gcc driver, collect2
and the linker, from `wait4` rusage):

| Linker | CPU ms, `-g` (3 rounds) | output, `-g` | CPU ms, `-Wl,-S` (no debug) (3 rounds) | output, `-S` |
|---|---|---|---|---|
| GNU ld 2.40 | 294 / 293 / 290 | 18,245,440 | 105 / 99 / 109 | 4,345,464 |
| gold | 204 / 205 / 174 | 18,315,896 | 63 / 66 / 67 | 4,375,120 |
| lld 14 | **118 / 123 / 111** | 18,325,376 | **54 / 68 / 60** | 4,384,600 |
| mold 1.10.1 `--no-fork` | 161 / 165 / 145 | 18,923,352 | 56 / 73 / 61 | 3,924,072 |

```mermaid
xychart-beta
    title "Link git -g, CPU ms (median)"
    x-axis ["GNU ld", "gold", "lld 14", "mold 1.10"]
    y-axis "CPU ms" 0 --> 320
    bar [293, 204, 118, 161]
```

Wall-clock medians in the quietest round were bfd 761 ms, gold 541 ms, lld 273 ms, mold
402 ms. Neighbours inflated all of them by 2–3x over CPU time. A trivial one-object link: bfd
52 ms, lld 74 ms, mold 51 ms wall.

What this shows, and what it does not:

- **On one core, lld 14 beat mold 1.10 by about 1.3x in CPU time** for the debug link, and they
  tied for the stripped link. Both were 2–2.5x faster than GNU ld, and gold was in between.
  mold's advantage is parallelism. With one vCPU, rayon has one worker and the design pays its
  bookkeeping (two resolution passes, HyperLogLog estimates) without the payoff. The README's
  4.9x-over-lld claim is for 64 cores, newer lld and the Rust mold 3.0. I could not test any
  of those here.
- `mold -Wl,--perf` for the debug link: `all` 0.612 s real but 0.101 s user + 0.026 s sys. The
  biggest pieces were `resolve_section_pieces` (string merging, 0.023 s user) and `copy` (0.053 s
  user). `resolve_symbols` with archive extraction took 0.001 s. For a 130-file program,
  symbol resolution is a rounding error, and debug-info bytes dominate.
- **The fork trick fools naive timing.** With mold's default fork, the measured CPU was
  22–24 ms. The child that does the work is not a waited-for descendant of the shell, so
  `rusage` misses it. The real cost with `--no-fork` was about 140 ms. Wall time also showed
  no saving here, because on 1 CPU the background exit still competes for the same core.
- mold's stripped output was 10% smaller (3.92 MB vs 4.35–4.38 MB) and its `-g` output 3.7%
  larger. I did not find out why. Plausible causes are different section padding, `.eh_frame`
  handling or string-merging choices. This is unverified.

## Things that make linkers and loaders special

- **Two programs, one contract.** The static linker computes everything it can, and leaves the
  rest as a typed list of formulas (`S + A − P`, `B + A`) for `ld.so`. All the tricks (GOT,
  PLT, COPY relocs, TLS models, relaxation) exist to move work from runtime to link time
  without losing position independence.
- **The kernel knows almost nothing.** It maps `PT_LOAD`s, maps the `PT_INTERP` program,
  pushes an auxv and jumps. Libraries, symbols and constructors are a user-space program's job.
- **"First definition wins" is a feature.** Interposition gives `LD_PRELOAD` (allocators,
  fault injection, fake clocks), and it also forces every exported call to be indirect. That
  cost is why `-fvisibility=hidden`, `-Bsymbolic` and `-fno-plt` exist.
- **Lazy binding is mostly history.** In C++-heavy programs, relative and data relocations
  outnumber PLT slots by 20–700x (lld: 365,316 relative vs ~2,500 lazily skipped), so
  BIND_NOW + full RELRO cost about 3% of startup and close a whole attack class.
- **Versioned symbols let glibc keep old bugs for old binaries** (`memcpy@GLIBC_2.2.5`)
  without breaking new ones, and they make "build on new, run on old" fail loudly.
- **mold's speed comes from restructuring the classic algorithm** (resolve before extract,
  sharded interning, estimate-then-allocate hash tables, mmap in and out, fork to hide exit)
  so that every pass parallelizes. On one core it is a good linker, not a magic one.

## Where to start reading

1. Ian Lance Taylor, *Linkers* parts 1–20 (airs.com/blog/archives/38–57). Parts 4–7
   (shared libraries, relocations, TLS) and 9 (symbol versions, relaxation) cover this note.
2. psABI §4.4 Table 4.9 (relocation formulas) and the PLT/GOT pictures in chapter 5; keep
   `readelf -rW` output next to it.
3. `linux/fs/binfmt_elf.c`: `load_elf_binary` (`:829`), PT_INTERP loop (`:871-933`), PIE
   comment (`:1110-1145`), `create_elf_tables` (`:165-290`).
4. `glibc/elf/rtld.c`: `dl_main` (`:1352`), preload (`:1814-1911`), relocation loop
   (`:2265-2290`); then `elf/dl-reloc.c` (`:205-370`).
5. `glibc/sysdeps/x86_64/dl-machine.h:70-120` (GOT[1]/GOT[2] setup), `dl-trampoline.h:37-124`,
   `elf/dl-runtime.c:41-165` (`_dl_fixup`).
6. `glibc/elf/dl-lookup.c:339-470` (`do_lookup_x` with the Bloom filter) and
   `sysdeps/generic/dl-new-hash.h`.
7. `mold/elf/driver.rs:90-600` (the whole link as a list of passes), then `elf/passes.rs`:
   `resolve_symbols` (`:661`), `mark_live_files` (`:210`), `create_merged_sections` (`:845`),
   `scan_relocations` (`:2511`); `elf/input_files.rs:3421-3452` (symbol ranks);
   `common/concurrent_map.rs` and `chunks/merged.rs`; `common/subprocess.rs` (fork trick);
   `elf/arch/x86_64.rs:626` (relaxation).
8. Try it:
   ```bash
   gcc -O1 -c main.c && readelf -rW main.o && objdump -dr main.o
   gcc main.o -L. -lbump -o app && readelf -lrdW app && objdump -d -j .plt app
   LD_DEBUG=bindings,statistics ./app ; LD_SHOW_AUXV=1 ./app ; strace ./app
   objdump -T /lib/x86_64-linux-gnu/libc.so.6 | grep -w memcpy
   gcc -fuse-ld=mold -Wl,--no-fork -Wl,--perf *.o -o prog
   ```

Related notes: [13-compilers-llvm-rust.md](13-compilers-llvm-rust.md) (what produces the `.o`
files; LTO happens inside the linker via a plugin, `elf/lto.rs`),
[14-linux-kernel.md](14-linux-kernel.md) (system calls, `execve`, the page cache that makes
`mmap` of libraries cheap), [35-allocators.md](35-allocators.md) (replacing `malloc` with
`LD_PRELOAD`), [34-cpu.md](34-cpu.md) (why an indirect `jmp *GOT` is nearly free once
predicted, and what a cache miss on a cold GOT/PLT line costs).

---

[← 52. llama.cpp](52-llama-cpp.md) · [Index](README.md) · [54. Debuggers →](54-debuggers.md)

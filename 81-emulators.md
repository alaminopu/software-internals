# Console emulators: rebuilding a Game Boy and a NES in software, one cycle at a time

Sources read: `LIJI32/SameBoy` at `ea667ad` (2026-11-02, version string 1.0.5): `Core/sm83_cpu.c`
(1,719 lines), `Core/display.c` (2,498), `Core/timing.c` + `timing.h` (583 + 60), `Core/memory.c`
(1,986), `Core/mbc.c` (292), `Core/apu.c` (2,772, skimmed), `Tester/main.c`, `BootROMs/dmg_boot.asm`.
`SourMesen/Mesen2` at `b9fa69d` (2026-06-04), sparse checkout of `Core/NES` and `Core/Shared`:
`NesCpu.cpp`, `NesPpu.cpp`. `fogleman/nes` (Go) at `3880f34` (2023-09-07): `nes/cpu.go` (975),
`nes/ppu.go` (744), `nes/mapper*.go`, `nes/apu.go`.
Docs: Pan Docs (gbdev.io, "Rendering overview", "Mode 3 length", "OBJ penalty algorithm", "Timer
and Divider Registers", "Power Up Sequence", "Audio"), the mooneye-test-suite sources
(`acceptance/call_timing.s`, `acceptance/ppu/intr_2_mode0_timing_sprites.s`), the dmg-acid2 README,
and the NESdev wiki (PPU frame timing, CPU unofficial opcodes). I quote Pan Docs where I fetched it.
Claims about the Cycle-Accurate Game Boy Docs and other NESdev pages come from memory, and I say so
where they appear.
Experiments: my own Game Boy core, **tinygb** (378 lines of C plus a 77-line Python generator that
writes the 256 opcode bodies), and my own 6502 core, **tiny6502** (159 lines of C). Both built with gcc
12.2 `-O2`. SameBoy's `tester` target and its core objects, built with clang 14.0.6 (`make -j1 tester
CONF=release`: 9.2 s wall, 4.6 s user, 103 MB peak RSS). SameBoy needs **rgbds** to assemble its own
boot ROMs, so I used the rgbds v1.0.4 Linux release binary. Test ROMs: Blargg's GB tests
(`retrio/gb-test-roms` mirror at `c240dd7`), mooneye-test-suite release `mts-20240926-1737-443f6e1`,
dmg-acid2 v1.0 and its reference PNG, and `nestest.nes` with `nestest.log` (8,991 lines) from
qmtpro.com. All are freely distributed test ROMs. I used no commercial games.
The test machine is a VM: 1 vCPU (Xeon, Ice Lake class), 2 GB RAM shared with other workloads, no
hardware perf counters. Timings are CPU time (`CLOCK_PROCESS_CPUTIME_ID`), best or median of 5-9
interleaved runs.

## What it is

A game console is a small computer with a fixed design: one CPU, some RAM, a cartridge holding the
program, and custom chips for graphics (the **PPU**, picture processing unit), sound (the **APU**,
audio processing unit), timers and input. A game is a program written for exactly that machine. It
often depends on exact timing: "after this many CPU cycles, the screen is on line 40".

An **emulator** is a program that behaves like that hardware, so the original game code runs
unchanged. It is not a port and it does not translate the game. It runs the console's machine code
one instruction at a time and makes every other chip move forward by the right amount of time.

Analogy: the emulator is a model railway that must keep to the timetable of the real railway, to
the minute. Getting each train (instruction) to the right station is easy. The hard part is that
the signals (PPU, timer, DMA) change while the train is moving, and some games look at a signal
exactly when it changes.

The core of every emulator in this note is the same loop:

```mermaid
flowchart TD
    fetch["CPU: fetch opcode at PC<br/>(one memory read = one M-cycle)"] --> decode["decode: jump to the handler<br/>switch, table or computed goto"]
    decode --> exec["execute: more reads and writes<br/>each one is another M-cycle"]
    exec --> irq{"interrupt pending<br/>and enabled?"}
    irq -- "yes" --> isr["push PC, jump to vector<br/>5 M-cycles"]
    irq -- "no" --> fetch
    isr --> fetch
    tick["tick(): on EVERY memory access<br/>advance 4 dots"] -.-> ppu["PPU<br/>modes 2, 3, 0, 1"]
    tick -.-> tim["timer and divider<br/>TIMA on a falling edge"]
    tick -.-> dma["OAM DMA<br/>one byte per M-cycle"]
    tick -.-> apu["APU<br/>frame sequencer 512 Hz"]
    exec -. "calls" .-> tick
    fetch -. "calls" .-> tick
```

The two consoles in this note:

| | Game Boy (DMG, 1989) | NES (NTSC, 1983/85) |
|---|---|---|
| CPU | Sharp SM83 (8080/Z80-like), 4.194304 MHz dot clock, 1 M-cycle = 4 dots | Ricoh 2A03 (6502 without decimal mode), 1.789773 MHz |
| Screen | 160x144, 4 shades, 154 lines x 456 dots per frame = 70,224 dots, 59.7 Hz | 256x240, 262 lines x 341 dots, 3 PPU dots per CPU cycle |
| Cartridge mapping | MBC chips (MBC1, MBC2, MBC3, MBC5 ...) | "mappers" (NROM, MMC1, MMC3 ...) |
| Sound | 2 square, 1 wave, 1 noise | 2 square (pulse), 1 triangle, 1 noise, 1 DPCM |

The Game Boy numbers come from Pan Docs ("A dot = one 2^22 Hz time unit", "154 scanlines",
mode durations). The NES numbers come from Mesen2's clock dividers (`NesCpu.cpp:123-124`: PPU
divider 4 and CPU divider 12 of the master clock, so 3 dots per CPU cycle) and from the 341-dot,
262-line counters in `fogleman/nes/ppu.go:13` and `:645-670`.

## 1. The CPU: fetch, decode, execute, and counting cycles

A CPU emulator keeps the guest's registers in host variables. It reads the byte at `PC` (the
program counter), decides which of 256 instructions it is, and does what that instruction does.
The SM83 has 8-bit registers A, F, B, C, D, E, H, L, which pair up as AF, BC, DE, HL, plus SP and PC.
F holds four flags: Z (zero), N (subtract), H (half carry, carry out of bit 3) and C (carry).

**Cycle counting** is the part that makes a console emulator different from an ISA simulator.
The real CPU does one memory access per **M-cycle** (machine cycle, 4 dots on the Game Boy). An
instruction such as `LD (HL),A` takes 2 M-cycles: the opcode fetch, then the write. Every other chip
runs during those cycles. So the simplest accurate design is to **tick the rest of the machine
inside every memory access**. That is what tinygb does:

```c
static inline void tick(void) { cycles += 4; timer_tick(); ppu_tick(); dma_tick(); }
static inline u8 rb(u16 a) { tick(); return rd(a); }          // read = 1 M-cycle
static inline void wb(u16 a, u8 v) { tick(); wr(a, v); }      // write = 1 M-cycle
```

Instructions with internal delays call `tick()` with no bus access. `PUSH rr` is `tick();
push(rr)`, and `JR` taken is `imm8(); tick(); PC += d`. Because every handler is built from `rb`,
`wb` and `tick`, cycle counts fall out of the code. There is no separate cycle table that can drift
out of sync with it.

SameBoy does the same thing with one refinement. `cycle_read()` (`sm83_cpu.c:85`) first runs the
**previous** access's 4 pending cycles (`GB_advance_cycles(gb, gb->pending_cycles)`) and then reads.
So the read happens at the *start* of its M-cycle, as on hardware. `cycle_write()` (`:113`)
looks up a per-register **conflict map** (`dmg_conflict_map`, `cgb_conflict_map`, ...). For some IO
registers the write lands 1 dot early or late (`GB_CONFLICT_READ_NEW` advances `pending_cycles -
1`, `GB_CONFLICT_WRITE_CPU` advances `+ 1`). The PPU therefore sees writes to SCX, WX, STAT and the
palettes at the dot where real hardware sees them. Dispatch is a 256-entry function-pointer table:
`opcodes[opcode](gb, opcode)` at `sm83_cpu.c:1715`.

Decoding uses the regular bit fields of the opcode. For the SM83 (and the Z80 it descends from) an
opcode is `xx yyy zzz`. `x=1` is `LD r,r'`, with `y` the destination and `z` the source (6 means
`(HL)`). `x=2` is ALU op `y` on register `z`. My generator `gen_ops.py` uses these fields to emit
256 C bodies like `OP(0x41, { B=C; })` and `OP(0x86, { alu(0,rb(HL())); })`. The same `ops.inc`
then compiles into a `switch`, a function table, or computed-goto labels (section 6).

```mermaid
sequenceDiagram
    participant CPU as CPU core
    participant Bus as rd and wr
    participant HW as PPU, timer, DMA
    Note over CPU: CALL nn is 6 M-cycles
    CPU->>Bus: M0 fetch opcode CD at PC
    Bus->>HW: tick 4 dots
    CPU->>Bus: M1 read low byte of nn
    Bus->>HW: tick 4 dots
    CPU->>Bus: M2 read high byte of nn
    Bus->>HW: tick 4 dots
    CPU->>HW: M3 internal delay, tick only
    CPU->>Bus: M4 write PC high to SP-1
    Bus->>HW: tick 4 dots
    CPU->>Bus: M5 write PC low to SP-2
    Bus->>HW: tick 4 dots
```

(The M-cycle breakdown of `CALL nn` is copied from the comment at the top of mooneye's
`call_timing.s`.)

Two SM83 quirks every core must get right:

- **EI is delayed by one instruction.** Interrupts become enabled only after the instruction that
  follows `EI`. tinygb sets `ei=2` and counts it down after each instruction.
- **The HALT bug.** If `HALT` runs with IME=0 while an interrupt is already pending, the CPU does not
  halt, and the next opcode byte is read twice because PC fails to increment. SameBoy:
  `sm83_cpu.c:1032-1050` sets `gb->halt_bug`, and the fetch at `:1711` does `gb->pc--`. tinygb's
  `fetch()` does the same.

The 6502 is simpler: A, X, Y, S (stack pointer, page 1), P (flags N V - B D I Z C) and PC. Its
opcodes are `aaa bbb cc`. `cc=01` is the ALU group (ORA AND EOR ADC STA LDA CMP SBC chosen by
`aaa`, addressing mode by `bbb`), and `cc=10` is the shift/INC/DEC/LDX group. The "unofficial"
opcodes with `cc=11` are the hardware literally running the `cc=01` and `cc=10` ops on the same
cycle: `LAX` = LDA+LDX, `DCP` = DEC+CMP, `ISB` = INC+SBC. tiny6502 decodes with exactly these fields
(`step()` in `nes6502.c`) instead of a 256-entry table. Its cycle cost depends on addressing mode and
access kind. A read through `abs,X` costs 4, plus 1 if adding X crosses a 256-byte page, because the
6502 first reads from the un-carried address. A write through `abs,X` always costs 5, and a
read-modify-write costs 7.

### Experiment: Blargg's cpu_instrs on tinygb

Blargg's tests print their results through the **serial port**. Writing `0x81` to SC (`$FF02`)
starts a transfer of the byte in SB (`$FF01`). tinygb appends that byte to a buffer and stops when it
sees `Passed` or `Failed`. There is no boot ROM. The registers are set to the documented post-boot
DMG values (Pan Docs, "Power Up Sequence": A=$01, F=$B0, BC=$0013, DE=$00D8, HL=$014D, SP=$FFFE,
PC=$0100).

```
python3 gen_ops.py > ops.inc && gcc -O2 -DDISPATCH=2 -o gb2 gb.c
for f in cpu_instrs/individual/*.gb; do ./gb2 "$f" 60; done
```

| Test ROM | Result | Emulated cycles (dots) | Instructions |
|---|---|---|---|
| 01-special | PASS | 9,831,412 | 1,353,522 |
| 02-interrupts | PASS | 2,106,720 | n/a (needs the timer) |
| 03-op sp,hl | PASS | 10,533,640 | 1,158,892 |
| 04-op r,imm | PASS | 11,938,132 | 1,334,225 |
| 05-op rp | PASS | 16,151,616 | 1,833,413 |
| 06-ld r,r | PASS | 2,808,968 | 313,268 |
| 07-jr,jp,call,ret,rst | PASS | 3,511,220 | 377,240 |
| 08-misc instrs | PASS | 2,808,980 | 306,579 |
| 09-op r,r | PASS | 38,623,400 | 4,481,548 |
| 10-bit ops | PASS | 58,286,176 | 6,814,401 |
| 11-op a,(hl) | PASS | 74,437,936 | 7,521,973 |
| `cpu_instrs.gb` (all 11, MBC1 cartridge) | "Passed all tests" | 224,717,892 | 24,853,292 |
| `instr_timing.gb` | Passed | 2,808,968 | |
| `mem_timing.gb` | "01:ok 02:ok 03:ok" Passed | 6,320,172 | |
| `mem_timing-2.gb`, `halt_bug.gb` | Passed (printed on screen, read from my framebuffer) | | |

All 11 sub-tests passed on the first run. The instruction counts come from a `-DCOUNT=1` build
with the peripherals switched off (`-DCPUONLY`). 02-interrupts fails in that build because it
needs the timer, so it has no count. Across the full ROM the average
instruction takes **9.04 dots** (2.26 M-cycles), so a real DMG runs about 464,000 instructions per
second. `instr_timing` checks every opcode's M-cycle count against the timer, so passing it means the
"tick on every access" rule produced the right counts for all 245 legal base opcodes and all 256
CB-prefixed ones.

### Experiment: nestest on tiny6502

`nestest.nes` has an "automation" mode: start at `$C000` instead of the reset vector and it runs
every official and unofficial opcode without needing a PPU. `nestest.log` is a trace from a known-good
emulator (Nintendulator). It has one line per instruction with PC, registers, the PPU position and
the CPU cycle count:

```
C000  4C F5 C5  JMP $C5F5                       A:00 X:00 Y:00 P:24 SP:FD PPU:  0, 21 CYC:7
```

tiny6502 prints the same fields for each instruction, and a 25-line Python script compares them:

```
gcc -O2 -o nes6502 nes6502.c && ./nes6502 nestest.nes 8991 > my.log
python3 -I cmp_nes.py nestest.log my.log
ref lines 8991 mine 8991
all 8991 lines match on PC, A,X,Y,P,SP and CYC        (PPU column also matches)
result bytes $02=00 $03=00                             (nestest's own error codes: 0 = no failure)
```

All 8,991 lines matched on the first full run, which ended at CYC 26,554. I then broke one rule at a
time to see which line catches it:

| Ablation | First diverging line | What differs there |
|---|---|---|
| none | never | |
| `PHP` pushes P without the B bit set | 73 | A=$6F instead of $7F after `PLA`: B and bit 5 are only real on the stack |
| zero-page pointer does not wrap at $FF | 1,101 | A=$04 instead of $5D: `LDA ($FF,X)` must read its pointer from $FF and $00 |
| no +1 cycle on page cross for indexed reads | 3,055 | CYC 8,798 instead of 8,799 |
| `JMP ($xxFF)` without the page-wrap bug | 3,349 | PC=$A900 instead of $0300 |
| no +1 cycle for a taken branch crossing a page | 7,956 | CYC 23,311 instead of 23,312 |
| unofficial `cc=11` opcodes removed | 5,260 | stops: unimplemented opcode. Lines 1-5,259 are the official-opcode part |

The order is informative. The value bugs (B flag, zero-page wrap, the indirect-JMP bug) show up as
wrong registers. Cycle bugs show up only in the CYC column, sometimes thousands of instructions
later. A log without cycle counts would not catch them.

## 2. Memory maps and bank switching

Both CPUs have a 16-bit address bus: 64 KiB of addresses. Everything is **memory-mapped**: ROM,
RAM, video RAM and the hardware registers all live at fixed addresses, and the emulator's `rd()` and
`wr()` are a chain of range checks. SameBoy uses a table indexed by the top 4 address bits
(`memory.c:758`, `read_map[]`: `read_rom` x4, `read_mbc_rom` x4, `read_vram` x2, `read_mbc_ram` x2,
`read_ram`, `read_banked_ram`, `read_ram`, `read_high_memory`).

```mermaid
flowchart TD
    r0["0000-3FFF cartridge ROM bank 0, fixed"] --> rx["4000-7FFF cartridge ROM bank N, switchable"]
    rx --> vr["8000-9FFF VRAM: tiles and tile maps"]
    vr --> er["A000-BFFF cartridge RAM bank, if enabled"]
    er --> wr["C000-DFFF WRAM, E000-FDFF echoes it"]
    wr --> oam["FE00-FE9F OAM: 40 sprites x 4 bytes"]
    oam --> io["FF00-FF7F IO: LCDC STAT SCX LY TIMA ..."]
    io --> hr["FF80-FFFE HRAM, FFFF IE"]
    mbc["MBC chip on the cartridge<br/>catches CPU writes to 0000-7FFF"] -. "selects N" .-> rx
    mbc -. "selects RAM bank, enable" .-> er
```

A cartridge can hold far more than the 32 KiB of ROM addresses (up to 2 MiB for MBC1). The trick is
**bank switching**: the upper 16 KiB window shows one bank at a time, and the game picks the bank
by **writing to ROM addresses**. ROM cannot be written, so the MBC (memory bank controller) chip on
the cartridge catches those writes. For MBC1 (Pan Docs, "MBC1"; SameBoy `mbc.c:45-64`):

| Write to | Register | Effect |
|---|---|---|
| 0000-1FFF | RAMG | `$A` in the low nibble enables external RAM |
| 2000-3FFF | BANK1 (5 bits) | ROM bank low bits. 0 is treated as 1 (`if ((mbc_rom_bank & 0x1F) == 0) mbc_rom_bank++`) |
| 4000-5FFF | BANK2 (2 bits) | ROM bank bits 5-6, or the RAM bank |
| 6000-7FFF | MODE | 0: BANK2 only affects 4000-7FFF. 1: BANK2 also remaps 0000-3FFF and the RAM |

The "0 means 1" rule is why MBC1 can never map banks $20, $40 and $60 into the upper window. tinygb
implements MBC1 in 10 lines (`wr()` for `a < 0x8000`, `rd()` for the two ROM windows).

The NES does the same thing, but the cartridge also supplies the **pattern tables** (tile graphics,
CHR) on the PPU's separate bus, and it can wire the nametable mirroring. These boards are called
**mappers**. fogleman/nes implements 7 of them (`mapper1.go` MMC1 with a serial shift register,
`mapper4.go` MMC3 with a scanline counter that fires IRQs, ...). MMC3's counter is clocked by the
PPU's address line A12 rising during sprite fetches (NESdev wiki, from memory). That means a mapper
can depend on PPU timing too. `nestest.nes` is NROM-128: 16 KiB PRG mirrored at $8000 and $C000, no
switching (`rd()` in `nes6502.c`: `prg[(a - 0x8000) % prgsize]`).

### Experiment: mooneye's MBC1 tests

| mooneye `emulator-only/mbc1` | SameBoy | tinygb |
|---|---|---|
| `bits_bank1`, `bits_bank2`, `bits_mode`, `bits_ramg` | pass | pass |
| `rom_512kb` ... `rom_16Mb` (7 sizes) | pass | pass |
| `ram_256kb` | pass | pass |
| `ram_64kb` | pass | **fail** |
| `multicart_rom_8Mb` | pass | **fail** |

tinygb fails `multicart_rom_8Mb` because it does not detect "MBC1M" multicarts, where BANK2 is wired
to ROM bit 4 instead of bit 5 (SameBoy handles this as `GB_MBC1M_WIRING`, `mbc.c:65`). The
`ram_64kb` failure is inferred to be my RAM-bank masking: I index external RAM as `bank2 * 0x2000`
masked to 32 KiB, without checking the RAM size in the header. I did not debug further.

## 3. The PPU: scanlines, modes, OAM search, the pixel FIFO

The Game Boy PPU draws the frame **while the beam moves**. It does not render a finished image.
Each of the 144 visible lines takes 456 dots and moves through three modes. Then 10 more lines of
**VBlank** (mode 1) give the CPU free access to video memory. Pan Docs ("PPU modes") gives the
durations:

```mermaid
stateDiagram-v2
    [*] --> Mode2
    Mode2: Mode 2, OAM scan, 80 dots
    Mode3: Mode 3, drawing, 172 to 289 dots
    Mode0: Mode 0, HBlank, 376 minus mode 3
    Mode1: Mode 1, VBlank, 10 lines of 456 dots
    Mode2 --> Mode3: pick up to 10 objects on this line
    Mode3 --> Mode0: 160 pixels pushed
    Mode0 --> Mode2: next line, LY under 144
    Mode0 --> Mode1: LY reaches 144, VBlank interrupt
    Mode1 --> Mode2: LY wraps to 0
```

- **Mode 2, OAM scan (80 dots).** The PPU walks the 40 entries of OAM (object attribute memory:
  Y, X, tile, flags for each sprite). It keeps the **first 10** whose Y range covers this line.
  SameBoy does this one entry per 2 dots in `add_object_from_index()` (`display.c:611`). It returns
  early when `n_visible_objs == 10` and insertion-sorts the kept objects by X (`:638-650`).
- **Mode 3, drawing.** A **fetcher** reads a tile number from the tile map, then the two bytes of
  that tile's row. It pushes 8 pixels into the **background FIFO** (a small first-in-first-out
  queue). Each dot, one pixel leaves the FIFO and goes to the LCD. If an object starts at the
  current X, the background fetch pauses, the object's row is fetched into a separate **OAM FIFO**,
  and the two FIFOs are mixed pixel by pixel (`render_pixel_if_possible`, `display.c:653`;
  `fifo_push_bg_row`, `:95`; the object loop at `:1946-1985`). VRAM and OAM are locked to the CPU.
- **Mode 0, HBlank.** The PPU idles until dot 456. Mode 3 can stretch, and the line length is fixed,
  so mode 0 is whatever is left.

SameBoy writes the PPU as a **resumable state machine**. `GB_STATE_MACHINE` and `GB_SLEEP`
(`timing.h:25-56`) are macros that store a state number and `return` when the cycle budget runs out.
The next call to `GB_display_run` does `switch(state) { case 27: goto display27; ...}` and jumps back
into the middle of the function (`display.c:1602-1640`), like a coroutine in C. That is how a 2,498-line
PPU can run for exactly 4 dots and stop mid-fetch. SameBoy also **batches**: if a line has no
objects, no window and no pending interrupts, `mode3_batching_length()` (`display.c:1471-1500`)
returns `167 + (SCX & 7)` and the whole line is drawn by the fast `render_line()` in one go.

tinygb takes the simple route: it computes mode 3's length at the start of the line with the Pan
Docs formula (section 4) and draws the whole line at once (`render_line()`), at the moment mode 3
starts. This is a **scanline renderer**. It is correct as long as the game does not change PPU
registers in the middle of mode 3.

The NES PPU (2C02) is different in one key way: it is driven by the TV signal and **never stalls**.
Each line is exactly 341 dots. Visible pixels come out on dots 1-256. Sprite evaluation for the next
line (up to **8 sprites**) runs on dots 65-256, and the next line's sprites are fetched on dots
257-320 (NESdev; Mesen2 tests `_cycle < 65` at `NesPpu.cpp:1007` and `257..320` at `:899`). Mesen2 runs secondary-OAM evaluation one byte per dot (`NesPpu.cpp:992-1080`, "Read a byte
from the primary OAM on odd cycles"). The CPU and PPU are both clocked from one master clock.
Mesen2 keeps a `_masterClock` and runs the PPU up to it in every CPU cycle (`StartCpuCycle` and
`EndCpuCycle`, `NesCpu.cpp:294-322`). It is the same "tick on every access" idea as on the Game Boy.

### Experiment: dmg-acid2, pixel by pixel

dmg-acid2 draws a face from background, window and objects. Each feature is placed so that one
specific PPU rule makes it correct (README: "A simple line based renderer is sufficient", no mid-line
register writes). tinygb dumps its framebuffer as a PGM after 5 emulated seconds. ImageMagick
compares it with the reference PNG:

```
./gb2 dmg-acid2.gb 5 acid.pgm
magick compare -metric AE acid.pgm reference-dmg.png null:     ->  0
```

**0 of 23,040 pixels differ.** Then I turned off one rule at a time (compile-time flags) to see what
each one is worth:

| Variant | Pixels different | Face part that breaks (from the README's failure table) |
|---|---|---|
| tinygb as is | **0** | |
| no 10-objects-per-line limit (`-DSPRLIM=40`) | 28 | the "!" in "Hello World!" is covered by an 11th, white object |
| no X-coordinate priority between objects (`-DNOXPRIO=1`) | 12 | the "moles" next to the mouth appear |
| window uses `LY - WY` instead of its own line counter (`-DWINLY=1`) | 818 | the eye is drawn again where the right half of the chin should be |

The window counter case is the biggest. The window has its own internal line counter that only
advances on lines where the window was actually drawn. When acid2 hides the window for some lines
and shows it again, the window resumes where it stopped, not at `LY - WY`.

## 4. Why cycle accuracy matters: mode 3 is not a constant

On the Game Boy, mode 3 stretches. Pan Docs ("Mode 3 length"):

> the minimum Mode 3 length is 160 + 12 = 172 dots ... Background scrolling: ... paused for SCX % 8
> dots ... Window: ... a 6-dot penalty ... Objects: Each object drawn during the scanline (even
> partially) incurs a 6- to 11-dot penalty.

The object penalty algorithm, condensed: find the background tile under the object's leftmost pixel.
If no earlier object has used that tile, wait for the background fetch to finish:
`max(0, pixels of that tile to the right of the object - 2)`. Then add 6 dots to fetch the object.
The 12 extra dots of the minimum come from two tile fetches at the start of the line, one of them
thrown away.

Why a game cares: the **STAT interrupt** can fire at the start of mode 0 (HBlank), and HBlank is when
games safely write VRAM or change scroll for a "wavy" raster effect. If mode 3 is 60 dots longer
than the emulator thinks, the game's HBlank code runs while the PPU is still drawing. On hardware,
writes to VRAM during mode 3 are ignored. On the emulator they might land. Either way, the emulated
picture differs from the console's.

### Experiment: mode 3 length on every line of an acid2 frame

tinygb logs its computed mode 3 length per line (`./gb2 dmg-acid2.gb 1 - 40`, frame 40). A debug
build also printed SCX, whether the window was active and the object count:

```mermaid
xychart-beta
    title "dmg-acid2 mode 3 length per line"
    x-axis "LY" 0 --> 143
    y-axis "dots" 150 --> 300
    line [282, 282, 282, 282, 282, 282, 282, 282, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 172, 215, 215, 215, 215, 215, 215, 215, 215, 215, 215, 215, 215, 215, 215, 215, 215, 172, 172, 172, 172, 172, 172, 172, 172, 194, 194, 220, 220, 220, 220, 220, 220, 220, 220, 194, 194, 194, 194, 194, 194, 172, 172, 172, 172, 172, 172, 172, 172, 260, 260, 260, 260, 260, 260, 260, 260, 260, 260, 260, 260, 260, 260, 260, 260, 172, 172, 172, 172, 172, 172, 172, 172, 178, 178, 178, 178, 178, 178, 178, 178, 178, 178, 178, 178, 178, 178, 178, 178, 178, 172, 175, 175, 175, 175, 175, 175, 175, 175, 175, 175, 175, 175, 175, 175]
```

| Lines | Mode 3 (dots) | Cause |
|---|---|---|
| 0-7 | 282 | "Hello World!": 10 objects (the limit) |
| 8-39, 56-63, 80-87, 104-111, 129 | 172 | nothing, the minimum |
| 40-55 | 215 | window active (+6) and 4 objects (the eyes) |
| 64-65, 74-79 | 194 | 2 objects |
| 66-73 | 220 | 6 objects (nose) |
| 88-103 | 260 | 8 objects (mouth) |
| 112-128 | 178 | window only (+6) |
| 130-143 | 175 | SCX = 243, and 243 mod 8 = 3 (+3) |

So in one frame, HBlank ranges from 94 to 204 dots.

### Experiment: the formula against hardware-verified numbers

mooneye's `intr_2_mode0_timing_sprites.s` contains 105 test cases. Each places 1-10 objects at
chosen X positions and states how many extra M-cycles (each one 4 dots) mode 3 takes, verified
on DMG, MGB, SGB, SGB2, CGB, AGB and AGS. I evaluated the Pan Docs algorithm on each case in
Python (`m3b.py`, an offline formula check, not an emulator run):

| Rounding of dots to M-cycles | Pan Docs rule "X=0 always costs 11" | Same rule, X=0 counted as tile -1 like any other |
|---|---|---|
| ceil | 44 / 105 | 44 / 105 |
| round half up | 53 / 105 | 58 / 105 |
| floor | 95 / 105 | **105 / 105** |

With `floor(dots / 4)` and the general tile rule, the formula reproduces **all 105** hardware
results. The literal "always 11 dots for X=0" reading fails exactly the 10 cases with several
objects at X=0. For 10 objects at X=0 it predicts 110 dots, but the hardware measures 16 M-cycles,
which is 64-67 dots. The general rule gives 5 + 6 = 11 for the first object at X=0 and 6 for each
additional one: 65 dots, floor = 16 M-cycles. I changed tinygb to the general rule. acid2 stays at
0 different pixels.

tinygb **still fails** `intr_2_mode0_timing_sprites` and the other `intr_2_*` tests. Those tests
time the STAT interrupt to the exact M-cycle relative to the mode 2 start. tinygb advances the PPU
in 4-dot steps and switches modes only at those step boundaries, and it raises the mode 2 interrupt
on a slightly different edge. SameBoy passes all 12 mooneye PPU tests. Doing that needs a real
dot-level state machine like `display.c`, not a formula.

### The NES version: the skipped dot on odd frames

On the NTSC NES, a frame is 262 x 341 = 89,342 dots, except that when rendering is enabled, every
other frame is **one dot shorter**. Both emulators implement it at the same spot, the last dots of the
pre-render line:

```cpp
// Mesen2 Core/NES/NesPpu.cpp:950
if(_scanline == -1 && _cycle == 339 && (_frameCount & 0x01) && _region == ConsoleRegion::Ntsc ...) {
    //"With rendering enabled, each odd PPU frame is one PPU clock shorter than normal" (skip from 339 to 0, going over 340)
    _cycle = 340;
}
```

```go
// fogleman/nes nes/ppu.go:655
if ppu.f == 1 && ppu.ScanLine == 261 && ppu.Cycle == 339 { ppu.Cycle = 0; ppu.ScanLine = 0; ... }
```

```mermaid
stateDiagram-v2
    Visible: lines 0 to 239, 341 dots each
    Post: line 240, idle
    VBlank: lines 241 to 260, NMI at 241 dot 1
    Pre: pre-render line 261, 341 dots
    PreOdd: pre-render line 261, 340 dots
    [*] --> Visible
    Visible --> Post
    Post --> VBlank
    VBlank --> Pre: even frame, or rendering off
    VBlank --> PreOdd: odd frame and rendering on
    Pre --> Visible
    PreOdd --> Visible: dot 339 jumps to line 0 dot 0
```

Arithmetic from those numbers: an even frame is 89,342 dots = 29,780.67 CPU cycles, and an odd frame
is 89,341 dots. Two frames average 89,341.5 dots = 29,780.5 CPU cycles. NESdev explains (from memory)
that the skipped dot shifts the NTSC colour subcarrier phase between frames, so the "dot crawl"
artefacts on a TV cancel out. A game that counts cycles from NMI to the middle of the screen to change
scroll for a split status bar sees its split move by a third of a CPU cycle per frame. An emulator
that skipped this dot would drift by one dot every two frames compared with hardware. Mesen2 also
special-cases the side effect at `NesPpu.cpp:1405`: the dot-0 read on line 0 "doesn't happen on
scanline 0 if the last dot of the previous frame was skipped". I did not run a NES PPU, so this
subsection is from source reading only.

## 5. Timers, interrupts, OAM DMA, and the APU that shares their clock

Everything time-based on the Game Boy hangs off one **16-bit divider** counting dots. `DIV`
($FF04) is its top byte. Writing any value to DIV resets the whole counter to 0. **TIMA** ($FF05)
counts up when a selected divider bit goes from 1 to 0: bit 9, 3, 5 or 7 for TAC=0..3, which gives
4096, 262144, 65536 or 16384 Hz. On overflow TIMA reloads from TMA and requests the timer
interrupt. SameBoy says the same in `timing.c:11` (`TAC_TRIGGER_BITS[] = {512, 8, 32, 128}`, as
masks) and in `GB_set_internal_div_counter()` (`:271`): "TIMA increases when a specific high-bit
becomes a low-bit". The same function clocks the **serial port** and the **APU frame sequencer**
(`apu_bit = 0x1000` in single speed, `:284`). The frame sequencer is a falling edge every 8,192 dots,
or 512 Hz, and it steps the length counters, the volume envelopes and the sweep.

Because it is a falling edge, odd things follow and test ROMs check them. Writing DIV when the
selected bit is 1 makes it fall, so TIMA increments. Changing TAC can do the same. tinygb models
this in 3 lines:

```c
static int timer_sig(void) { static const int b[4] = {9, 3, 5, 7}; u8 t = io[7];
  return (t & 4) && ((divc >> b[t & 3]) & 1); }
static void timer_tick(void) { int o = timer_sig(); divc += 4; if (o && !timer_sig()) tima_inc(); }
// DIV write: o = timer_sig(); divc = 0; if (o && !timer_sig()) tima_inc();
```

**Interrupts.** IF ($FF0F) holds 5 request bits (VBlank, STAT, timer, serial, joypad) and IE
($FFFF) the enable mask. If IME is set and `IE & IF` is non-zero, the CPU spends 5 M-cycles: 2 idle,
2 to push PC, 1 to jump to `$40 + 8*n` (SameBoy: `sm83_cpu.c:1653-1700`, "Call interrupt"; tinygb: `irq()`). The
STAT interrupt is the OR of four sources (LY=LYC, mode 2, mode 1, mode 0) and fires only on a
**rising edge** of that OR. This is "STAT blocking", tinygb's `statline` variable.

**OAM DMA.** Writing `$XX` to $FF46 copies 160 bytes from `$XX00` to OAM, one byte per M-cycle
(160 M-cycles). During that time the CPU cannot read most memory, so games run a tiny wait loop from
HRAM. My first version copied all 160 bytes instantly.

The **APU** is four sound generators, each with a length counter and a volume envelope (Pan Docs,
"Audio"; SameBoy `apu.c`). Channels 1 and 2 are square waves with four duty cycles. The table is at
`apu.c:141`: 12.5%, 25%, 50%, 75%, as 8-step bit patterns. Channel 1 also has a frequency sweep. Channel 3 plays 32
4-bit samples from wave RAM. Channel 4 is noise from a 15-bit (or 7-bit) LFSR (linear-feedback shift
register). The emulator runs these generators at their own rates. SameBoy updates them in
`GB_apu_run` and `update_square_sample` (`:462`), mixes them, and resamples the result to the
host's audio rate. tinygb has **no APU**, so I did not run Blargg's `dmg_sound` tests. The NES APU
(fogleman `apu.go`, 866 lines) has the same shape: 2 pulse channels, a triangle, noise and a DPCM
sample channel, plus a frame counter that can raise an IRQ.

### Experiment: what timed OAM DMA is worth on mooneye

Many of mooneye's CPU-timing tests (`call_timing`, `jp_timing`, `ret_timing`, `add_sp_e_timing`,
...) use OAM DMA as a stopwatch. `call_timing.s` copies a `CALL` instruction to just before OAM. It
starts a DMA and lines up the operand read so that it happens "exactly one cycle before the OAM DMA
end, so high byte of nn = $FF". On the DMG, during DMA the CPU sees the byte that DMA is moving on
the same bus, and reads from OAM return $FF. To pass, an emulator needs instruction timing, DMA timing
and bus behaviour to all be right at the same time. I replaced the instant copy with a timed DMA
(`dma_tick()`, one byte per M-cycle after a start delay). I added bus conflicts in steps:

| tinygb DMA model | mooneye DMG tests passed (of 79) |
|---|---|
| instant copy | 43 |
| timed, start delay 0, CPU reads $FF everywhere except HRAM | 42 |
| timed, delay 1 | 42 |
| timed, delay 2 | 44 |
| delay 2, IO registers readable during DMA | 45 |
| delay 2, and the CPU sees the DMA byte only when it reads **the same bus** as the DMA source (VRAM bus vs external bus), OAM reads $FF | **54** |

The last step turned 9 timing tests from FAIL into PASS at once: `call`, `call_cc`, `jp`, `jp_cc`,
`ret`, `ret_cc`, `reti`, `add_sp_e`, `ld_hl_sp_e`. `oam_dma_restart` and `oam_dma_timing` had passed
at the delay-2 step. The instruction timing was already right. Those 9 tests had failed because their
stopwatch, DMA, was wrong. With the X=0 mode-3 fix the total stays at 54.

## 6. Interpreter vs dynamic recompilation

Everything above is an **interpreter**: decode each guest instruction every time it runs. A
**dynamic recompiler** (dynarec, JIT) translates a block of guest code into host machine code once,
caches it, and runs the host code. QEMU's TCG is the general-purpose example
([38-qemu-kvm.md](38-qemu-kvm.md), section 5). Console emulators for the N64, GameCube/Wii (Dolphin),
PS2 and later use JITs (from memory). Game Boy and NES emulators almost never do:

1. **The guest is slow.** A DMG executes about 464,000 instructions per second (section 1). Even a
   naive interpreter on a modern CPU is far ahead (table below).
2. **Timing is per access, not per block.** A JIT wins by running a whole block without stopping.
   But a Game Boy game can read STAT or LY inside a block and expect the PPU to have advanced by
   exactly the right number of dots. A JIT must either call back into the PPU on every memory access,
   which loses most of the gain, or prove that a block touches no IO, which is hard on self-modifying
   8-bit code that runs from RAM.
3. **Code changes.** Games copy routines to RAM (the HRAM DMA loop above) and bank-switch ROM under
   the same addresses, so translated blocks must be invalidated on writes and bank changes.

Inside an interpreter, the one design choice is **dispatch**: how to get from the opcode byte to its
handler. [22-lua.md](22-lua.md) (section 2) and [32-luajit.md](32-luajit.md) (section 1) cover this
for language VMs, and [31-wasmtime.md](31-wasmtime.md) covers the compile-instead route. The three
forms, all built from the same `ops.inc`:

```mermaid
flowchart LR
    subgraph sw["DISPATCH=0 switch"]
        a1["fetch op"] --> a2["bounds check,<br/>jump table: ONE indirect jmp<br/>shared by all opcodes"] --> a3["handler"] --> a4["back to loop top"] --> a1
    end
    subgraph ft["DISPATCH=1 function table"]
        b1["fetch op"] --> b2["call optab[op]<br/>ONE indirect call"] --> b3["handler returns"] --> b1
    end
    subgraph cg["DISPATCH=2 computed goto"]
        c1["handler N"] --> c2["fetch op,<br/>goto *tab[op]<br/>an indirect jmp in EVERY handler"] --> c3["handler M"] --> c2
    end
```

The usual argument for computed goto: with one indirect jump per handler, the branch predictor
(see [34-cpu.md](34-cpu.md), section 3) learns "after `LD A,(HL+)` usually comes `CP`" separately for
each handler. `objdump` confirms the shapes: the switch build has 27 indirect jumps in the whole
binary, the table build 26, and the computed-goto build **518**.

### Experiment: emulation speed, and what dispatch is worth

Same ROMs, CPU time, interleaved runs. "x real" = emulated dots per second / 4,194,304.

| Configuration | ROM, emulated time | Median CPU s | x real time | ns per instruction |
|---|---|---|---|---|
| tinygb CPU only, switch | 09+10+11 sub-tests, 172 M dots | 0.133 | 308x | 7.07 |
| tinygb CPU only, function table | same | 0.130 | 316x | 6.91 |
| tinygb CPU only, computed goto | same | 0.123 | **333x** | 6.54 |
| tinygb full (timer, PPU, DMA), switch | same | 0.775 | 53x | 41.2 |
| tinygb full, function table | same | 0.740 | 55x | 39.3 |
| tinygb full, computed goto | same | 0.763 | 54x | 40.6 |

CPU-only rows are medians of 9 runs. Best runs: 0.130 / 0.121 / 0.113 s.

Computed goto beats the switch by **8%** when only the CPU runs (6.5 vs 7.1 ns per guest
instruction, about 15 host cycles). With the hardware ticked on every M-cycle, the gap is inside
the noise, because **about 84% of the time goes to `tick()`**, not to dispatch (1 - 0.123/0.763).
Removing the rest of the machine makes the interpreter 6.2x faster. That cost is what cycle accuracy costs, and it is why SameBoy
adds batching.

```mermaid
xychart-beta
    title "Speed, multiples of a real DMG"
    x-axis ["tinygb CPU only", "tinygb no render", "tinygb full", "SameBoy no render", "SameBoy full"]
    y-axis "x real time" 0 --> 350
    bar [333, 120, 58, 39, 35]
```

The last four bars use one workload: `cpu_instrs.gb`, 20 emulated seconds, best of 5 interleaved
runs. tinygb full: 0.345 s (58x). tinygb with the timer running but line rendering skipped
(`NOPPU=1`): 0.166 s (120x). SameBoy through my 30-line harness against its release core (`-O3
-flto`, real DMG boot ROM, turbo mode): 0.563 s (35x), and 0.510 s (39x) with
`GB_set_rendering_disabled`. So SameBoy is about 1.6x slower than tinygb. It also passes 22 more mooneye tests (section 7), has
an APU, and runs the PPU as a dot-level FIFO state machine. Peak RSS: tinygb 1.7 MB, SameBoy harness
2.9 MB. Even the slowest configuration is 35x faster than the console, on a shared 1-vCPU VM.

## 7. How accuracy is tested: test ROMs

Real hardware is the specification, and nobody has a complete written one. The community's answer
is **test ROMs**: small programs that run on a real console, measure some behaviour, and report the
result. Each suite reports results differently, so the harness has to read each style:

```mermaid
flowchart TD
    rom["test ROM runs in the emulator"] --> ser["Blargg: prints text through the serial port<br/>harness captures SB on SC=81h"]
    rom --> regs["mooneye: executes LD B,B<br/>B C D E H L = 3 5 8 13 21 34 means pass<br/>all 42h means fail"]
    rom --> scr["acid2 and many others: draw a picture<br/>harness diffs the framebuffer with a reference PNG"]
    rom --> log["nestest: no output needed<br/>harness diffs a per-instruction trace with a known-good log"]
    ser --> verdict["pass or fail, automatable"]
    regs --> verdict
    scr --> verdict
    log --> verdict
```

The mooneye tests embed a "verified results" header (e.g. "pass: DMG, MGB, SGB, SGB2, CGB, AGB, AGS")
because each test was run on real consoles of each model. That is why the file name suffixes matter:
`-dmgABCmgb` tests only apply to those models, and `-GS` tests to DMG, MGB, SGB and SGB2. SameBoy's
own `sameboy_tester` (`Tester/main.c`) runs a ROM for a fixed time and saves a BMP screenshot. It also
contains per-game hacks for pressing Start in commercial games (`:491-520`), which shows it is
meant for regression testing whole game libraries. It writes no pass/fail verdict, so I wrote a small
harness that links SameBoy's core and checks mooneye's register signature after each `GB_run()`.

### Experiment: tinygb vs SameBoy on 79 mooneye tests

I selected the 79 tests in `acceptance/` and `emulator-only/mbc1/` that apply to a DMG (dropping
`-S`, `-dmg0`, `-mgb`, `-sgb`, `-sgb2`, `-C`, `-A`, `-cgb` variants). Each runs for at most 10
emulated seconds.

| Category | Tests | SameBoy | tinygb (final) |
|---|---|---|---|
| CPU instruction and interrupt timing (top level of `acceptance/`) | 32 | 30 | 24 |
| timer | 13 | 13 | 10 |
| PPU | 12 | 12 | 4 |
| MBC1 | 13 | 13 | 11 |
| OAM DMA (`oam_dma/`) | 3 | 3 | 2 |
| bits (`mem_oam`, `reg_f`, `unused_hwio`) | 3 | 3 | 2 |
| `instr/daa`, `interrupts/ie_push`, `serial/boot_sclk_align` | 3 | 2 | 1 |
| **Total** | **79** | **76** | **54** |

SameBoy fails exactly three: `boot_div-dmgABCmgb`, `boot_hwio-dmgABCmgb` and
`serial/boot_sclk_align-dmgABCmgb`. Those check the machine state that Nintendo's boot ROM leaves
behind, down to the divider phase. SameBoy ships its **own** open-source boot ROM
(`BootROMs/dmg_boot.asm`, "SameBoy DMG bootstrap ROM", assembled with rgbds). My inference is that it
does not leave the exact same divider phase as Nintendo's. tinygb fails these as well (it skips the
boot ROM).

tinygb's remaining failures, grouped by what they need:

| Failing in tinygb | Missing mechanism |
|---|---|
| `intr_2_*` (4), `lcdon_timing`, `lcdon_write_timing`, `stat_lyc_onoff`, `vblank_stat_intr` | dot-exact PPU mode and STAT edges, LCD-on timing |
| `tima_reload`, `tima_write_reloading`, `tma_write_reloading` | the 1-M-cycle window after TIMA overflows, when TIMA reads 0 and writes are special (SameBoy: `tima_reload_state`, `timing.c:206-213`) |
| `call_timing2`, `call_cc_timing2`, `push_timing`, `rst_timing`, `oam_dma_start`, `sources-GS` | finer DMA conflicts during pushes, DMA from echo RAM and $FExx sources |
| `ei_sequence`, `ie_push` | interrupt dispatch corner cases: IE changing during the push of PC |
| `unused_hwio-GS` | exact read-back masks of unused IO bits |
| `multicart_rom_8Mb`, `ram_64kb` | MBC1M wiring and RAM-size masking |

This list is what an accurate emulator is made of. Each line is a few dozen lines of special cases,
and each one was found by someone running a test like this on real hardware.

## Things that make console emulators special

- **The clock is the API.** A CPU emulator that gets every register right still fails games if
  writes land one dot early. SameBoy's per-register conflict maps (`sm83_cpu.c`, `cycle_write`)
  exist because a write to SCX is seen by the PPU on a different dot than a write to BGP.
- **"Tick on every memory access"** is the core design of both SameBoy (`cycle_read` running
  `pending_cycles`) and Mesen2 (`StartCpuCycle` and `EndCpuCycle` running the PPU up to the master
  clock). In tinygb it makes 9 timing tests pass unchanged once DMA is timed.
- **The Game Boy PPU can pause, the NES PPU cannot.** Mode 3 on the DMG varied from 172 to 282 dots
  in a single acid2 frame. The NES varies by one dot, every other frame.
- **Hardware errata are part of the spec**: the HALT bug, the 6502's `JMP ($xxFF)` page wrap, MBC1's
  "bank 0 means 1", the 10-object limit. nestest found each of my deliberately broken errata
  within 73-3,349 instructions.
- **Interpreters are enough, and dispatch barely matters.** Computed goto is 8% faster on the bare
  CPU (6.5 vs 7.1 ns per instruction), and that disappears once the PPU and timer are ticked.
  Accuracy work, not dispatch, decides the speed.
- **Testing culture: hardware-verified ROMs.** 105 mode-3 cases in one mooneye test pinned down
  a detail that the prose documentation states differently.

## Where to start reading

1. Pan Docs, "Rendering overview", "Mode 3 length", "OAM DMA", "Timer obscure behaviour" and
   "Interrupts" (gbdev.io/pandocs). Then the source of any mooneye test you fail: the header comment
   says what is measured and on which hardware.
2. SameBoy `Core/sm83_cpu.c`: `cycle_read` and `cycle_write` (`:85-260`), `halt` (`:1032`), and
   `GB_cpu_run` (`:1606-1719`).
3. SameBoy `Core/timing.h:25-56` (the `GB_STATE_MACHINE` and `GB_SLEEP` coroutine macros), then
   `Core/timing.c`: `GB_set_internal_div_counter` (`:271`) and `GB_advance_cycles` (`:472`).
4. SameBoy `Core/display.c`: `add_object_from_index` (`:611`), `render_pixel_if_possible` (`:653`),
   `advance_fetcher_state_machine` (`:916`), `mode3_batching_length` (`:1471`), then the mode-3 loop
   from `mode_3_start:` (`:1845`).
5. SameBoy `Core/memory.c:758` (`read_map`) and `Core/mbc.c:45` (`GB_update_mbc_mappings`).
6. fogleman/nes `nes/cpu.go` (the 5 opcode tables at `:37-140`, `Step`) and `nes/ppu.go:645-744`
   (tick, odd-frame skip, the per-dot render loop). It is the shortest complete NES emulator to read.
7. Mesen2 `Core/NES/NesCpu.cpp:167-330` (`Exec`, `IRQ`, `StartCpuCycle` and `EndCpuCycle`, NMI edge
   detection with its NESdev quotes) and `Core/NES/NesPpu.cpp:900-1100` (fetches, the odd-frame
   skip, sprite evaluation).
8. Try it: write a CPU core that passes Blargg's `cpu_instrs` through serial output, then nestest
   for the 6502. With the bit-field decoding above, each took about 300-400 lines here.

Related notes: [38-qemu-kvm.md](38-qemu-kvm.md) (TCG: what a dynamic translator does instead of
this interpreter loop), [22-lua.md](22-lua.md) and [32-luajit.md](32-luajit.md) (interpreter
dispatch in language VMs), [31-wasmtime.md](31-wasmtime.md) (ahead-of-time and baseline compilation
instead of interpretation), [34-cpu.md](34-cpu.md) (branch prediction, which the dispatch loop
exercises), [49-doom-quake.md](49-doom-quake.md) (software rendering of a whole frame, the opposite
of a PPU that draws while the beam moves).

---

[← 80. Stockfish](80-stockfish.md) · [Index](README.md) · [82. Map routing →](82-map-routing.md)

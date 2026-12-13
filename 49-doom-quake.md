# Doom (1993) and Quake (1996): id Software's software renderers

Source read: `id-Software/DOOM` at `a77dfb9` (2024-01-16; the code is the 1997 `linuxdoom-1.10`
release) and `id-Software/Quake` at `bf4ac42` (2012-01-31; `WinQuake/`, `QW/` and the `qw-qc/`
QuakeC sources). For the experiments I also read `ozkl/doomgeneric` at `e257a09` (2026-10-11).
All `path:LINE` references are to linuxdoom or WinQuake unless I name doomgeneric.
Experiments: **doomgeneric**, a Chocolate Doom-derived port that draws into a plain framebuffer.
I built it with gcc 12.2 `-O2` (8 s), gcc `-O0` and clang 14 `-O2`, using my own 90-line
headless platform file that writes PPM frames and a CSV of per-frame counters. I added the counters
to a scratch copy of `r_bsp.c`, `r_segs.c`, `r_draw.c`, `d_main.c`, `g_game.c` and `z_zone.c`. The
data is the shareware **DOOM1.WAD v1.9** (4,196,020 bytes, SHA-1 `5b2e249b…`, which matches
doomwiki.org) and the shareware **Quake 1.06** `quake106.zip` from id's idstuff mirror. I
unpacked its LHA `resource.1` with `lhasa` (apt) to get `id1/pak0.pak` (md5 `5906e599…`, which
matches the 1.06 entry on quakewiki.org). I parsed the WAD, the PAK, the BSP and `progs.dat`
with small Python 3.11 scripts (standard library only). I did **not** run Quake itself. All Quake
numbers come from parsing its files. The VM has 1 shared CPU, so frame rates jump around between
runs (789 to 1,832 fps for the same demo). Per-frame counts are exact. Times are medians.

Secondary sources, cited where used: Michael Abrash, *Graphics Programming Black Book* (1997,
free online; chapters 64, 66, 67, 68 and 70 are about Quake), and Fabien Sanglard's 2010 article
"Doom engine code review" (fabiensanglard.net/doomIphone/doomClassicRenderer.php). Sanglard
expanded that article into the *Game Engine Black Book: DOOM* (2018). I cite only the article,
because I read it and not the book.

## What it is

Doom and Quake are first-person shooters. The interesting part is that they drew a 3D world
**in software** on a PC with no graphics card: every pixel was written by C or assembly code
running on the CPU. Doom targeted a 386 or 486 at 320x200 with 256 colors. Quake targeted a
Pentium.

Both engines follow one rule: **do the expensive work offline and keep the per-frame work
proportional to what is on screen.** The map tools ran for minutes or hours on id's NeXT
workstations and saved their results in the level file: a BSP tree, a visibility table and
precomputed lighting. At run time the engine walks those structures and touches only a small
part of the level each frame.

Analogy: a librarian who indexes the books once, so that every later question is answered by
going straight to the right shelf.

Then the two engines take different paths:

| | Doom (1993) | Quake (1996) |
|---|---|---|
| World | 2.5D: a flat map of lines, each area has a floor and a ceiling height | true 3D polygons |
| Visibility | BSP walk front to back + a screen-column occlusion list | precomputed PVS + BSP walk + an edge list sorted per scan line |
| Pixels | vertical wall columns and horizontal floor spans, constant depth along each | perspective-correct spans, one divide every 16 pixels |
| Lighting | per-sector light level and a 34-entry colormap | lightmaps baked into a "surface cache" |
| Numbers | 16.16 fixed point, lookup tables for trigonometry | floats (Pentium FPU) |
| Game logic | C, deterministic 35 Hz tics | QuakeC bytecode run by a VM |
| Network | peer-to-peer lockstep: everyone exchanges input | client/server, deltas, client-side prediction in QuakeWorld |

Size check with `wc -l` (physical lines, comments included):

| Code base | Files | Lines | Largest parts |
|---|---|---|---|
| `linuxdoom-1.10` | 124 `.c`/`.h` | **54,640** | game logic `p_*` 15,170, renderer `r_*` 6,811, `info.c/h` (state tables) 6,010, `tables.c/h` 2,230, zone `z_*` 553, WAD `w_*` 666 |
| `WinQuake` | 216 `.c`/`.h`/`.s` | **98,377** C + 9,711 asm | `gl_*` 13,883, `vid_*` 10,311, `net_*` 9,160, `r_*` 8,273, `d_*` 3,916, `pr_*` (QuakeC VM) 3,888, `sv_*` 3,873 |
| `QW` (QuakeWorld) | | 98,402 C/H | |
| `qw-qc` (game logic in QuakeC) | | 10,912 | |
| doomgeneric | | 73,140 | Chocolate Doom heritage: more portability and compatibility code |

Binary sizes: my headless doomgeneric is **547,392 bytes** with gcc `-O2` (`size`: text 381,739,
data 82,224, bss 271,456), 602,744 at `-O0`, and 570,968 with clang `-O2`. The shareware
DOS `quake.exe` 1.06 in the zip is **404,480 bytes**.

```mermaid
flowchart LR
    subgraph offline["Offline, on id's workstations"]
        direction TB
        ed["Map editor<br/>Doom: 2D lines + heights<br/>Quake: 3D brushes"] --> bsp["BSP builder<br/>splits the level into convex pieces"]
        bsp --> vis["Quake only: vis<br/>which leaf can see which leaf (PVS)"]
        vis --> light["Quake only: light<br/>bakes lightmaps"]
        light --> file["Level file<br/>Doom: map lumps in a WAD<br/>Quake: .bsp in a PAK"]
    end
    subgraph runtime["Every frame, on the player's PC"]
        direction TB
        walk["Walk the BSP from the eye<br/>front to back, cull boxes"] --> occl["Hidden-surface removal<br/>Doom: solidsegs, column clips<br/>Quake: sorted edge list"]
        occl --> pix["Draw pixels<br/>Doom: columns + spans<br/>Quake: 16-pixel perspective spans"]
        pix --> sprites["Things and models<br/>Doom: sprites back to front<br/>Quake: z-buffered models"]
    end
    offline -- "level file loaded once" --> runtime
```

---

## 1. Doom: the WAD file, and the zone allocator that holds it in memory

A **WAD** ("Where's All the Data") is a very simple archive: a 12-byte header, the lump data,
then a directory. Each directory entry is 16 bytes: offset, size and an 8-byte name (`w_wad.h:38-49`):

```c
    char		identification[4];  // "IWAD" or "PWAD"
    int			numlumps;
    int			infotableofs;
...
    int			filepos;
    int			size;
    char		name[8];
```

There are no folders and no compression. Lumps are grouped only by position: a map is a marker
lump `E1M1` followed by ten lumps in a fixed order. Sprites sit between `S_START` and `S_END`.
`W_AddFile` (`w_wad.c:141`) appends the directory of every WAD to one global array.
`W_CheckNumForName` (`:351`) searches that array **from the end** ("so patch lump files take precedence", `:376`), so a later PWAD (a "patch WAD")
replaces any lump with the same name. That is the whole modding system: a user WAD with an
`E1M1` replaces the map.

```mermaid
flowchart TD
    hdr["Header, 12 bytes<br/>IWAD, numlumps = 1264, infotableofs = 4,175,796"] --> data["Lump data, 4.17 MB<br/>no compression, no alignment"]
    data --> dir["Directory at the end of the file<br/>1264 x 16 bytes: filepos, size, name[8]"]
    dir --> m["Marker E1M1, size 0<br/>then THINGS, LINEDEFS, SIDEDEFS, VERTEXES,<br/>SEGS, SSECTORS, NODES, SECTORS, REJECT, BLOCKMAP"]
    dir --> ns["Namespace markers<br/>S_START ... S_END = sprites<br/>F_START ... F_END = flats"]
    dir --> one["Single lumps<br/>PLAYPAL, COLORMAP, TEXTURE1, DEMO1 ..."]
```

**Experiment: list the shareware WAD** (`wad.py`, 40 lines of `struct.unpack`):

```
b'IWAD' 1264 lumps, directory at 4175796 file 4196020
  sprites            483 lumps    825576 bytes
  other              327 lumps    689648 bytes   (menu/status graphics, PLAYPAL, COLORMAP, TEXTURE1 ...)
  patches            165 lumps    763612 bytes   (wall texture pieces)
  map data            90 lumps    848149 bytes   (9 maps x 10 lumps)
  pc speaker DP*      55 lumps      3055 bytes
  sound DS*           55 lumps    535127 bytes
  flats               54 lumps    221184 bytes   (floor textures, 64x64 = 4096 bytes each)
  music D_*           13 lumps    245179 bytes
  map markers          9 lumps         0 bytes
  demos                3 lumps     44026 bytes
first lumps: ['PLAYPAL', 'COLORMAP', 'ENDOOM', 'DEMO1', 'DEMO2', 'DEMO3', 'E1M1', 'THINGS', ...]
  PLAYPAL 10752 bytes   (14 palettes x 768: pain/pickup tints are whole-palette swaps)
  COLORMAP 8704 bytes   (34 x 256: light level -> remapped palette index)
```

`COLORMAP` explains how Doom does lighting with 8-bit color. A lit pixel is
`colormap[light][texel]`: one table lookup per pixel and no arithmetic. That is the
`dc_colormap[dc_source[...]]` in the inner loop shown in section 3.

**The zone allocator** (`z_zone.c`, 553 lines together with `z_zone.h`) manages one big block
that it gets at startup (`I_ZoneBase` returns `mb_used*1024*1024` with `mb_used = 6`,
`i_system.c:51,78`). Every allocation carries a **purge tag** (`z_zone.h:36-44`): `PU_STATIC`
(lives forever), `PU_LEVEL` (freed when the level ends with one `Z_FreeTags` call), and
`PU_CACHE` (may be thrown away whenever memory is needed). `W_CacheLumpNum(lump, tag)`
(`w_wad.c:476`) takes the tag from the caller, and most graphics are loaded as `PU_CACHE`, so the
zone also works as a cache of the WAD (with no LRU: whatever the rover meets first is purged). `Z_Malloc` (`z_zone.c:184`) is a
first-fit search with a roving pointer around a circular list. When it meets a purgeable block it
simply frees it (`:223-238`):

```c
	if (rover->user)
	{
	    if (rover->tag < PU_PURGELEVEL)
		// hit a block that can't be purged, so move base past it
		base = rover = rover->next;
	    else
	    {   // free the rover block (adding the size to base)
		...
		Z_Free ((byte *)rover+sizeof(memblock_t));
```

The `user` field points back at the owner's pointer. Purging sets that pointer to NULL, so the
owner knows to reload the lump. Compare the general-purpose allocators in
[35-allocators.md](35-allocators.md): here, lifetime classes stand in for `free()`.

**Experiment: dump the zone after DEMO1.** I added a 10-line walker to the scratch `z_zone.c`
that prints the blocks by tag at exit. doomgeneric renumbers the tags (Chocolate Doom adds
`PU_FREE = 4`), so I mapped the numbers back to names:

```
ZONE size 6291456 blocks 1649: tag1=601/280KB tag4=131/3665KB tag5=209/283KB tag6=14/1KB tag8=694/1913KB
```

| tag | blocks | KB | what |
|---|---|---|---|
| `PU_STATIC` | 601 | 280 | tables, status-bar graphics, menus |
| `PU_LEVEL` | 209 | 283 | the map arrays plus 198 live `mobj_t` (I counted 198 mobjs at the same moment) |
| `PU_LEVSPEC` | 14 | 1 | moving floors, doors, lights |
| `PU_CACHE` | 694 | 1,913 | WAD lumps cached for drawing, purgeable |
| free | 131 | 3,665 | |

So after 2½ minutes of play, about a third of the 6 MB zone is cached graphics that can be
dropped at any time. Only about 560 KB is pinned.

---

## 2. Doom: a 2.5D map, and a BSP tree built offline

A Doom map is **2D**. Heights only exist per area:

- **vertices**: x, y as 16-bit integers (`mapvertex_t`, `doomdata.h:60`);
- **linedefs**: a line between two vertices, with flags and a special-action number (`:84`).
  A linedef has one or two **sidedefs**;
- **sidedefs**: the textures (upper, middle, lower) and offsets for one side of a line, and the
  **sector** on that side (`:69`);
- **sectors**: a floor height, a ceiling height, a floor and a ceiling flat, a light level, and
  a tag (`mapsector_t`, `:150`).

A one-sided linedef is a solid wall. A two-sided one (`ML_TWOSIDED`, `:108`) is a step, a
window or an invisible border between two sectors. Because walls are always vertical,
floors are always flat and the player cannot look up or down at all (Heretic and later ports
fake it by shearing the image), the drawing in section 3 is cheap.

The **node builder** (idbsp, written in Objective-C on NeXTSTEP, per Sanglard's article) picks a
linedef, extends it into a splitting line, and recurses on both halves. It stops when every
piece is a **convex subsector**. Lines that cross a split are cut into **segs**. Each node keeps
the bounding box of both children (`mapnode_t`, `doomdata.h:180`). A child index with bit 15 set
(`NF_SUBSECTOR 0x8000`, `:178`) is a leaf. Two more offline tables ship with each map:
`BLOCKMAP` (a 128x128-unit grid of lines, for collision) and `REJECT` (a sector x sector bit
matrix of "can never see": monsters skip line-of-sight checks with it).

**Experiment: decode E1M1 and E1M5 and draw the splits** (`map.py`). It reads the lumps, walks
the BSP from the root, clips each partition line to its node's bounding box, and writes an SVG:

```
E1M1 {'THINGS': 138, 'LINEDEFS': 475, 'SIDEDEFS': 648, 'VERTEXES': 467, 'SEGS': 732,
      'SSECTORS': 237, 'NODES': 236, 'SECTORS': 85} REJECT 904 BLOCKMAP 6922 total bytes 55714
E1M1 leaves 237 depth min/median/max 5 9 18 one-sided 302 two-sided 173 extent 4576 2816
E1M5 {... 'LINEDEFS': 825, 'SIDEDEFS': 1053, 'SEGS': 1141, 'SSECTORS': 384, 'NODES': 383, 'SECTORS': 143}
E1M5 leaves 384 depth min/median/max 4 9.0 19
```

What the numbers say:

- 236 nodes for 237 subsectors: a binary tree with n leaves has n-1 inner nodes.
- 648 sidedefs became 732 segs, so the splits cut **84** extra pieces (13%). The builder
  trades tree balance against splits. The median leaf depth is 9, close to log2(237) = 7.9.
- The whole of E1M1 is 55,714 bytes, BSP included.

![E1M1 with its BSP partition lines](images/49-doom-quake-e1m1-bsp.svg)

The thick red line is the root split. The orange and green lines are the next two levels. The
dashed lines are deeper levels, colored by depth. The level is 4,576 x 2,816 map units, with 1
unit = 1 texel.

---

## 3. Doom: drawing one frame

`R_RenderPlayerView` (`r_main.c:870`) does four steps, with `NetUpdate()` in between so the
network keeps moving even while drawing on a slow PC:

```c
    R_ClearClipSegs (); R_ClearDrawSegs (); R_ClearPlanes (); R_ClearSprites ();
    NetUpdate ();
    R_RenderBSPNode (numnodes-1);   // walls, and records floor/ceiling areas
    NetUpdate ();
    R_DrawPlanes ();                // floors and ceilings
    NetUpdate ();
    R_DrawMasked ();                // sprites and see-through walls, back to front
```

**Front-to-back BSP walk** (`R_RenderBSPNode`, `r_bsp.c:552`): it visits the child on the
eye's side first. It visits the far child only if `R_CheckBBox` (`:381`) says that child's
bounding box could still show through a gap. That check is where whole parts of the map get
skipped:

```c
    side = R_PointOnSide (viewx, viewy, bsp);
    R_RenderBSPNode (bsp->children[side]);          // near side first
    if (R_CheckBBox (bsp->bbox[side^1]))            // far side only if not fully hidden
	R_RenderBSPNode (bsp->children[side^1]);
```

**solidsegs**: occlusion in 1D. Doom keeps a sorted list of screen-column ranges that a solid
wall already covers (`cliprange_t solidsegs[MAXSEGS]`, `r_bsp.c:88-92`). It starts with two
sentinels outside the screen (`R_ClearClipSegs`, `:245`). Because walls arrive near to far,
anything that falls inside a covered range is behind something. `R_AddLine` (`:259`) projects a
seg's two endpoints to angles, turns them into screen columns with the `viewangletox` table, and
then chooses:

```mermaid
flowchart TD
    a["R_AddLine(seg)<br/>project both ends to angles"] --> b{"back-facing or<br/>outside the 90 degree view?"}
    b -- yes --> skip["skip"]
    b -- no --> c["screen columns x1..x2<br/>via viewangletox[]"]
    c --> d{"one-sided wall, or the back sector<br/>closes the opening (door shut)?"}
    d -- yes --> s["R_ClipSolidWallSegment<br/>draw the visible parts,<br/>merge x1..x2 into solidsegs"]
    d -- no --> e{"same floor, ceiling, light<br/>and textures on both sides?"}
    e -- yes --> skip2["skip: an invisible trigger line"]
    e -- no --> p["R_ClipPassWallSegment<br/>draw upper/lower parts,<br/>solidsegs unchanged"]
    s --> w["R_StoreWallRange<br/>one drawseg + per-column loop"]
    p --> w
```

Once `solidsegs` covers the whole screen width, every later `R_CheckBBox` fails and the walk
stops early. That is the reason why the frame cost hardly depends on map size.

**Wall columns.** For a vertical wall, every pixel in one screen column has **the same depth**,
so the texture step down a column is constant. Without a per-pixel divide, the inner loop is a
DDA (`R_DrawColumn`, `r_draw.c:105-150`):

```c
    do
    {
	// Re-map color indices from wall texture column
	//  using a lighting/special effects LUT.
	*dest = dc_colormap[dc_source[(frac>>FRACBITS)&127]];
	dest += SCREENWIDTH;
	frac += fracstep;
    } while (count--);
```

One load, one table lookup, one store and two adds per pixel. Wall textures are stored
column-major, so `dc_source` walks memory in order. Sanglard points out that this lets one
cache-line fill serve the next texels (see [34-cpu.md](34-cpu.md), section 1, on cache lines).

**Visplanes.** While `R_RenderSegLoop` (`r_segs.c:206`) draws a wall column, it also writes the
gap above the wall into the current ceiling **visplane** and the gap below into the floor
visplane (`ceilingplane->top[rw_x] = top`, `:238`). A visplane is the screen area of one
(height, flat, light level) triple, stored as a top and bottom row per column (`r_defs.h:458-480`,
"Now what is a visplane, anyway?"). `R_FindPlane` (`r_plane.c:218`) looks up an existing
visplane with a **linear search**. There is a fixed limit, `MAXVISPLANES 128` (`:52`). Going past
it is the famous `R_FindPlane: no more visplanes` crash that mappers knew well. Later,
`R_MakeSpans` (`:331`) turns the per-column top and bottom arrays into **horizontal** runs.
Along a horizontal line on a flat floor the depth is constant too, so `R_DrawSpan` is also a
linear DDA.

**Sprites.** Things in visible subsectors become `vissprite_t` entries (`MAXVISSPRITES 128`).
`R_SortVisSprites` (`r_things.c:787`) sorts them by scale, a selection sort into a linked list.
`R_DrawMasked` then draws them **far to near**. Each sprite gets its own per-column clip arrays:
`R_DrawSprite` (`:842`) scans the `drawsegs` "from end to start for obscuring segs" (`:857`) and
copies their silhouette clips wherever a wall is in front of the sprite (`:886-930`). So walls
and floors are drawn with no overdraw, and only sprites overdraw.

```mermaid
sequenceDiagram
    participant B as BSP walk + solidsegs
    participant W as R_RenderSegLoop
    participant V as visplanes, R_DrawPlanes
    participant M as R_DrawMasked
    B->>B: next seg near to far, clip to uncovered columns
    B->>W: visible column runs only
    W->>W: draw wall columns (constant depth per column)
    W->>V: gap above wall goes to ceiling plane, below to floor plane
    W->>M: save a drawseg with sprite clip arrays
    B->>B: stop when solidsegs covers the screen
    V->>V: per visplane, turn columns into rows (R_MakeSpans)
    V->>V: draw floor and ceiling spans
    M->>M: sort vissprites, draw far to near, clipped by drawsegs
```

**Experiment: counters per frame during DEMO1.** DEMO1 plays on E1M5 (383 nodes, 384
subsectors, 1,141 segs). It runs as a `-timedemo`, which draws one frame per tic: 5,025 frames.
The 3D view is 320x168 (the 32-pixel status bar is excluded), so 53,760 pixels:

| per frame | median | p95 | max | the level has / the limit is |
|---|---|---|---|---|
| BSP nodes visited | 30 | 58 | 89 | of 383 nodes |
| far children culled by `R_CheckBBox` | 15 | 29 | 40 | |
| subsectors visited | 15 | 33 | 51 | of 384 |
| segs tested (`R_AddLine`) | 49 | 109 | 173 | of 1,141 |
| wall ranges stored (drawsegs) | 21 | 41 | 65 | limit 256 |
| visplanes | 12 | 22 | 33 | limit 128 |
| vissprites | 10 | 31 | 54 | limit 128 |
| columns drawn (walls, sky, sprites) | 798 | 1,457 | 2,112 | |
| pixels from columns | 39,151 | 54,769 | 85,818 | |
| floor/ceiling spans | 156 | 353 | 556 | |
| pixels from spans | 19,450 | 36,185 | 43,469 | |
| **pixels written / 53,760** | **1.076** | 1.254 | 2.247 | min exactly 1.000 |
| `R_RenderPlayerView` time | 70 µs | 105 µs | 581 µs | on this VM, at `-O2` |
| `P_Ticker` (all game logic for one tic) | 9.1 µs | 18.8 µs | 79 µs | |

What this shows:

- Per frame, the renderer touches about **4–8%** of the level (30/383 nodes = 7.8%,
  15/384 subsectors = 3.9%, 49/1141 segs = 4.3%)'s BSP. That is the
  "proportional to the screen" rule, measured.
- The **minimum of pixels written per view pixel is exactly 1.000** and the median is 1.076:
  every pixel is drawn at least once (no gaps) and walls and flats are not overdrawn. The extra
  7.6% is sprites, the weapon and see-through middle textures. The 2.25x worst case is a crowd of
  monsters.
- The hard limits were far away for the original maps (33 of 128 visplanes at most). Custom
  maps with complex floors did hit them.
- A whole 3D view renders in about 70 µs on this VM's 2.6 GHz Xeon core. A 66 MHz 486 has 1/40
  of the clock and does much less work per clock. Outside `-timedemo`, Doom draws at most one frame per tic
  (`TryRunTics` waits for a new tic), so 35 fps is its ceiling on any machine. I did not measure
  a 486. In my build, the frame loop's total of 331 µs per frame is mostly
  doomgeneric's 2x upscale to a 640x400 32-bit framebuffer plus my CSV logging, not Doom.

Frames saved from the headless build (frames 50, 400 and 1200 of DEMO1, converted to PNG and
checked by eye): the E1M5 start room with the nukage floor, a corridor with "PICKED UP AN ARMOR
BONUS", and the yellow-keycard room. The status bar and the HUD messages render correctly.

---

## 4. Doom: 16.16 fixed point and the trigonometry tables

In 1993 most 386 and 486SX machines had no FPU, so Doom does almost all math in integers.
`fixed_t` is an `int` read as 16 integer bits and 16 fraction bits (`FRACBITS 16`, `FRACUNIT 1<<16`).
Angles are **BAMs** (binary angle measurement): a 32-bit unsigned integer in which 2^32 is a full
turn, so wraparound is free. `m_fixed.c:44-90`:

```c
fixed_t FixedMul (fixed_t a, fixed_t b)
{
    return ((long long) a * (long long) b) >> FRACBITS;
}

fixed_t FixedDiv (fixed_t a, fixed_t b)
{
    if ( (abs(a)>>14) >= abs(b))
	return (a^b)<0 ? MININT : MAXINT;
    return FixedDiv2 (a,b);
}
```

Note that in this Linux release, `FixedDiv2` divides with **`double`** (`m_fixed.c:80`). The
`#if 0` block above it is the 64-bit integer version. The DOS build used assembly routines that
are not in this repo (the 1997 release notes and ports describe them, and I did not read them).
The `double` divide still gives the same integer result, because both inputs fit exactly in a
`double`'s 53-bit mantissa. The truncation to `fixed_t` is my reading of the code, not a test.

Trigonometry is done with tables generated offline (`tables.c`, 2,130 lines of numbers):
`finesine[10240]`, `finetangent[4096]` and `tantoangle[2049]`. A BAM angle becomes a table index
with `>> ANGLETOFINESHIFT` (19), which leaves 13 bits = 8,192 angles per turn. `finesine` has
5/4 of a turn, so `finecosine` is just `&finesine[FINEANGLES/4]`: the same table, offset by a
quarter turn.

**Experiment** (`persp.py`, `tab.py`, Python with explicit 32-bit wrapping):

```
FixedMul(1.5, 2.25) = 3.375  raw 0x36000
FixedMul(-1/65536, 0.5) raw = -1  FixedMul(+1/65536, 0.5) raw = 0  (>> rounds toward -inf)
smallest step 1/65536 = 1.52587890625e-05  max value 32767.99998474121
FixedMul(300.0, 300.0) = 24464.0  (overflow: 90000 > 32767.99)
FixedDiv(1, 0.0001) = 9362.29   (0.0001 is stored as 7/65536 = 0.000107, so 1/that = 9362)
lengths finesine 10240 finetangent 4096 tantoangle 2049
 finesine[i] vs sin((i+0)*2pi/8192):   max abs err 0.0003986
 finesine[i] vs sin((i+0.5)*2pi/8192): max abs err 0.0000154
 finesine[0..3] [25, 75, 125, 175]  finesine[2048] (=cos 0) 65535
```

What this shows:

- The range is ±32,768 with a resolution of 1/65,536. Doom maps are about 4,500 units wide (my
  E1M1 measurement above), so products of two map coordinates can overflow. This is why the code
  shifts down by `FRACBITS` or `>> 4` before many multiplies.
- Small values lose relative precision fast. 0.0001 is stored as 7/65536, a 7% error. The
  saturation guard `abs(a)>>14 >= abs(b)` returns `MAXINT` instead of overflowing whenever the
  quotient would not fit.
- **The sine table is sampled at half-steps**: `finesine[0]` is 25, not 0. Measured against
  `sin((i+0.5)·2π/8192)`, the error is 1.5e-5, which is the 16-bit rounding. This avoids an
  exact zero, which matters because `finetangent` and its inverse are used for divides in
  projection. That reason is my inference, not a code comment. One table step is 0.044°.

See [34-cpu.md](34-cpu.md) for what integer multiply and divide cost now compared with FP. The
commonly cited 386 figures are 9–38 cycles for a 32-bit `imul` and about 90 for an `fdiv` on the
optional 387. I quote those from memory of Intel's manuals; I did not measure them.

---

## 5. Doom: 35 Hz tics, deterministic game logic, demos, and lockstep networking

The game logic runs at a fixed **35 tics per second** (`TICRATE 35`, `doomdef.h:122`), separate
from the frame rate. Each tic, every player's input is a **`ticcmd_t`** (`d_ticcmd.h:36-44`):

```c
    char	forwardmove;	// *2048 for move
    char	sidemove;	// *2048 for move
    short	angleturn;	// <<16 for angle delta
    short	consistancy;	// checks for net game
    byte	chatchar;
    byte	buttons;
```

`P_Ticker` runs `P_PlayerThink` for every player, then `P_RunThinkers` (`p_tick.c:101`): a walk
over one circular linked list of thinkers (monsters, doors, lights) that calls each one's function
pointer. All randomness comes from **one 256-byte table** with an index (`m_random.c:57-61`):

```c
int P_Random (void)
{
    prndindex = (prndindex+1)&0xff;
    return rndtable[prndindex];
}
```

There is a second index, `rndindex`, for `M_Random`, which is used for things that must not
affect the game state (menus, screen wipes). The game state uses only integers, fixed point and
tables, so **the next state is a pure function of (state, ticcmds)**. Two results follow:

- **Demos are input recordings.** A demo lump is a 13-byte header (version, skill, episode, map,
  players) followed by 4 bytes per player per tic, ending with `0x80` (`G_ReadDemoTiccmd`,
  `g_game.c:1491-1502`). Recording rounds `angleturn` to 8 bits (`(cmd->angleturn+128)>>8`,
  `:1512`). Then it immediately reads the command back out of the demo buffer,
  `G_ReadDemoTiccmd (cmd); // make SURE it is exactly the same` (`:1522`), so the live game
  runs on exactly the rounded input that playback will see.
- **Networking is lockstep peer-to-peer.** Each node sends its ticcmds to all the others
  (`NetUpdate`, `d_net.c:368`). `TryRunTics` (`:636`) runs a tic only when every node's commands
  for it have arrived: "a gametic cannot be run until nettics[] > gametic for all players"
  (`:55`). Packets carry up to `BACKUPTICS 12` commands, so a lost packet is covered by resending
  (`retransmitfrom`, `d_net.h:67`). Desync detection is cheap: each ticcmd carries
  `consistancy`, which is the player's `mo->x` (or `rndindex`), and a mismatch aborts with
  `"consistency failure"` (`g_game.c:683-692`).

```mermaid
sequenceDiagram
    participant A as Node A (player 1)
    participant B as Node B (player 2)
    Note over A,B: both nodes hold the same state at tic N
    A->>A: G_BuildTiccmd for tic N+1 (keys, mouse)
    B->>B: G_BuildTiccmd for tic N+1
    A->>B: doomdata_t with cmds N-k..N+1 (resend window)
    B->>A: doomdata_t with cmds N-k..N+1
    Note over A,B: TryRunTics waits until nettics of every node is past N+1
    A->>A: G_Ticker with both cmds, then P_Ticker
    B->>B: G_Ticker with both cmds, then P_Ticker
    Note over A,B: same inputs and same code give the same state at tic N+1
    A-->>B: consistancy field carries mo->x, mismatch means desync and abort
```

The cost of lockstep: the game runs at the speed of the **slowest link**, and one player who
stalls freezes everyone. The bandwidth is tiny and does not grow with the number of monsters.
See [04-tigerbeetle-dst.md](04-tigerbeetle-dst.md) for the same "deterministic state machine
fed by recorded inputs" idea used for testing.

**Experiment: decode the demos, then play them back and checksum the end state.** My platform
file hashes (FNV-1a) every `mobj_t`'s position, angle, health, type and tic counter, plus the
player's stats, `gametic` and `prndindex`, at exit:

```
DEMO1: version 109 skill 3 E1M5 players 1 tics 5026 = 143.6 s, 20118 bytes, last byte 0x80
    first 5 ticcmds (forward, side, angleturn<<8, buttons): [(0,0,0,0), (33,0,3,0), (2,0,254,0), (0,0,0,1), (11,0,0,1)]
DEMO2: version 109 skill 3 E1M3 players 1 tics 3836 = 109.6 s, 15358 bytes, last byte 0x80
DEMO3: version 109 skill 3 E1M7 players 1 tics 2134 = 61.0 s, 8550 bytes, last byte 0x80

$ doomgeneric -iwad DOOM1.WAD -timedemo demo1 -nogui      (run 1, gcc -O2)
timed 5026 gametics in 101 realtics (1741.683228 fps)
STATE gametic=5026 mobjs=198 player x=1333.395 y=1287.295 health=0 kills=61 prndindex=181 checksum=953123e3dc5c922f
(run 2)  timed 5026 gametics in 223 realtics (788.834106 fps)   ... checksum=953123e3dc5c922f
(run 3)  timed 5026 gametics in 223 realtics (788.834106 fps)   ... checksum=953123e3dc5c922f
```

| build | DEMO1 | DEMO2 | DEMO3 |
|---|---|---|---|
| gcc 12 `-O2` | `953123e3dc5c922f` | `fb056d8d71d6b9d7` | `2f0a66d74f697ade` |
| gcc 12 `-O0` | `953123e3dc5c922f` | `fb056d8d71d6b9d7` | `2f0a66d74f697ade` |
| clang 14 `-O2` | `953123e3dc5c922f` | `fb056d8d71d6b9d7` | `2f0a66d74f697ade` |

Then I changed **one** input: the hook adds 256 to `angleturn` at a single tic, which is the
smallest turn a demo can store (2^24 BAM = 1.4°):

```
flip at tic 1000: mobjs=216 player x=-286.547 y=-482.251 health=100 kills=0  prndindex=160 checksum=21bafb35147d4990
flip at tic 3000: mobjs=194 player x=-1047.892 y=1007.117 health=27 kills=46 prndindex=249 checksum=4d25facd838d3b7e
```

What this shows:

- **Same input, same result**: identical checksums across repeated runs, two compilers and two
  optimization levels. The game state uses no floating point, so the compiler has nothing to
  reorder. 5,026 tics of play are stored in **20,118 bytes**, which is 140 bytes per second.
- **One 1.4° turn at tic 1000 changes everything.** In the original run the player kills 61
  monsters and dies. In the perturbed run the remaining recorded inputs walk the player into
  walls: 0 kills, full health, a different place, and a different random-table index. Demos are
  chaotic, which is why a demo from Doom 1.2 desyncs on 1.9, and why ports such as Chocolate
  Doom reproduce the old code's bugs exactly (doomgeneric prints "Emulating the behavior of the
  'Doom 1.9' executable").
- Timing: the same demo ran at 789–1,832 fps across runs. The "realtics" timer counts in 1/35 s
  steps, and the CPU is shared. I trust the per-frame medians in section 3 more.

I could not compare against an original DOS `DOOM.EXE` run. "doomgeneric's playback matches the
original game" is therefore supported only by the demos ending in a plausible way (player
death in DEMO1, 61 kills on E1M5) and by Chocolate Doom's reputation, not by a measurement.

---

## 6. Quake: a true 3D BSP, the PVS, and the edge list

Quake levels are real 3D: brushes (convex solids) are merged by the `qbsp` tool into a BSP tree
of planes. Its leaves are convex volumes of empty space, solid, water or lava. Two more tools
run offline: `vis` computes which leaves can see which leaves (the **potentially visible set**,
PVS), and `light` bakes lightmaps. The `.bsp` format (`bspfile.h`, `BSPVERSION 29`) is a header
with 15 lumps.

**Experiment: parse pak0.pak and maps/e1m1.bsp** (`pak.py`, `bsp.py`):

```
b'PACK' 339 files 18689235 bytes
  sound 190 files 2850092 | progs 64 files (models) 2850332 | maps 21 files 10780856 | progs.dat 413116 | demo1..3.dem
maps_e1m1.bsp version 29 size 1365176
   0 ENTITIES         26284 bytes          8 LIGHTING        168590 bytes
   1 PLANES           36200 bytes   1810   9 CLIPNODES        43264 bytes   5408 records
   2 TEXTURES        544168 bytes          10 LEAFS           42868 bytes   1531
   3 VERTEXES         88296 bytes   7358   11 MARKSURFACES    14146 bytes   7073
   4 VISIBILITY       40843 bytes          12 EDGES           53988 bytes  13497
   5 NODES            66000 bytes   2750   13 SURFEDGES      106808 bytes  26702
   6 TEXINFO          19560 bytes    489   14 MODELS           3712 bytes     58
   7 FACES           110320 bytes   5516
```

A Quake level is 25x bigger than a Doom level (1.37 MB against 55 KB), and 40% of the file is
texture pixels. `CLIPNODES` is a second, simpler BSP that is used only for collision.

**The PVS.** For each leaf there is one bit per leaf of the level: "could anything in that leaf
ever be seen from anywhere in this leaf?" Stored naively, this is n²/8 bytes. Quake
**run-length encodes runs of zero bytes**: a `0x00` byte is followed by a count of zero bytes
(`Mod_DecompressVis`, `model.c:115-150`):

```c
	if (*in)
	{
		*out++ = *in++;
		continue;
	}
	c = in[1];
	in += 2;
	while (c)
	{
		*out++ = 0;
		c--;
	}
```

Every frame, `R_MarkLeaves` (`r_main.c:491`) decompresses the PVS of the leaf the eye is in and
marks those leaves and all their parent nodes with the current `r_visframecount`.
`R_RecursiveWorldNode` (`r_bsp.c:448`) then skips any node whose `visframe` is out of date
(`:460`). The server uses the same PVS to decide which entities to send to each client
(`SV_FatPVS`, `sv_main.c:410`).

**Experiment: decode the PVS of every leaf of E1M1, and of the start leaf.** I found the start
leaf by pushing `info_player_start`'s origin down the BSP planes:

```
  visleafs 1148 (leaf structs 1531), faces 5516, PVS row 144 bytes uncompressed
  visible leaves per leaf: median 107.0 mean 117.5 max 303  -> median hidden 90.7%
  faces potentially visible per leaf: median 9.9% max 22.6%
  PVS compressed 40843 bytes vs uncompressed 165312 bytes = 4.0x; per-leaf compressed median 38.0 bytes
  info_player_start at [480.0, -352.0, 88.0] is in leaf 1141 (depth 14): PVS 20 bytes compressed,
      78/1148 leaves visible (93.2% hidden), 358/5516 faces (93.5% hidden)
  first PVS bytes: 00 6a f8 fe ff ff 39 7f 00 09 e0 00 0f 40 25 f8 7f ff ff 0f
start.bsp: start leaf 234/1128 leaves visible (79.3% hidden), 1020/5556 faces (81.6% hidden); PVS 4.6x smaller
```

Decoding the start leaf by hand: `00 6a` means "106 zero bytes", which skips 848 invisible
leaves in two bytes. Then come literal bytes such as `f8 fe ff ff` for a cluster of nearby
visible leaves. (The other 383 leaf structs belong to the 57 brush models such as doors and
lifts. They are not part of the world PVS.)

```mermaid
xychart-beta
    title "E1M1: number of leaves (of 1148) whose PVS sees a given share of the level"
    x-axis ["0-5%", "5-10%", "10-15%", "15-20%", "20-25%", "25-30%", "over 30%"]
    y-axis "leaves" 0 --> 400
    bar [240, 370, 273, 209, 53, 3, 0]
```

No leaf in E1M1 can see more than 26% of the level (303 of 1148 leaves). The PVS is
conservative: "potentially" visible. It still includes everything behind the next corner of a
visible room. That is why Quake needs a second, exact pass per frame.

**The edge list: zero overdraw by sorting spans.** Abrash's chapters 64 to 67 describe how Quake
moved through z-buffer, beam-tree and span-sorting designs. The code shipped with an **edge
list** (`r_edge.c`). Every potentially visible polygon is clipped and projected, and its left and
right edges are put into per-scan-line buckets (`newedges[v]`, `removeedges[v]`). `R_ScanEdges`
(`r_edge.c:663`) sweeps the screen top to bottom while keeping an active-edge list sorted by x.
At each edge, `R_LeadingEdge` (`:460`) pushes the surface onto a stack sorted by **key**, and
`R_TrailingEdge` pops it. Only the top surface of the stack emits a span. Each pixel is
therefore assigned to exactly one surface **before** any texel is read.

The key is the BSP visit order: `R_RecursiveWorldNode` hands out `r_currentkey++` as it walks
front to back (`r_bsp.c:524-525`, `:633`). Abrash, chapter 67: "it's become clear: We're back to
sorting spans by BSP order". The 1/z comparison is used only for surfaces with equal keys inside a
submodel (`surf->insubmodel && (surf->key == surf2->key)`, `r_edge.c:487-504`). It uses a
±1% band (`newzi * 0.99`, `* 1.01`) so that coplanar surfaces don't flicker.

```mermaid
flowchart LR
    subgraph visib["Which surface owns each pixel"]
        direction TB
        leaf["Eye's leaf, from the BSP"] --> pvs["Decompress its PVS<br/>R_MarkLeaves: mark about 100<br/>of 1148 leaves"]
        pvs --> walk["R_RecursiveWorldNode<br/>front to back, frustum cull,<br/>key = visit order"]
        walk --> clip["R_RenderFace: clip, project,<br/>emit edges per scan line"]
        clip --> scan["R_ScanEdges per scan line:<br/>edges sorted by x,<br/>surface stack sorted by key"]
    end
    subgraph pixels["Drawing the pixels"]
        direction TB
        spans["Spans: only the front surface,<br/>zero overdraw"] --> cache["D_CacheSurface:<br/>texture x lightmap, cached"]
        cache --> draw["D_DrawSpans16:<br/>perspective-correct every 16 px,<br/>fills the z-buffer"]
        draw --> models["Entities: alias models,<br/>z-tested, affine triangles"]
    end
    visib -- "spans per surface" --> pixels
```

The world is drawn without a z-test. While the spans are drawn, they *fill* a z-buffer, and the
monster and weapon models (`.mdl`) are then drawn with a z-test against it (Abrash, chapter 66).
A browser compositor does the opposite: it rasterizes layers and lets the GPU blend them, with
plenty of overdraw ([21-browser-rendering.md](21-browser-rendering.md), section 7). Quake spends
CPU time up front to write each pixel once, because in 1996 a written pixel was the most expensive
thing it did.

---

## 7. Quake: perspective-correct spans with one divide every 16 pixels, and the surface cache

On a Quake floor, depth changes **along** a horizontal span. Texture coordinates are not linear
in screen x. But `1/z`, `s/z` and `t/z` *are* linear in screen space. So per pixel the exact
texel is `s = (s/z) / (1/z)`, which needs one divide per pixel. Quake instead computes exact
s and t at the start of a span and every 16 pixels, and interpolates linearly in between. In C
this is `D_DrawSpans8` (8 pixels, `d_scan.c:257`). The shipping version is assembly,
`D_DrawSpans16` (`d_draw16.s:96`), selected by `d_subdiv16` (`d_init.c:149-152`). The core of the C
version (`d_scan.c:304-320`):

```c
			if (count >= 8)
				spancount = 8;
			...
				sdivz += sdivz8stepu;
				tdivz += tdivz8stepu;
				zi += zi8stepu;
				z = (float)0x10000 / zi;	// prescale to 16.16 fixed-point
				snext = (int)(sdivz * z) + sadjust;
```

The trick is in the asm: it **starts the `fdiv` for the next 16-pixel segment and then draws the
current 16 pixels with integer instructions while the divide runs**:

```
	flds	fp_64k
	fdiv	%st(1),%st(0)	// this is what we've gone to all this trouble to
							//  overlap
	jmp		LFDIVInFlight1
```

(`d_draw16.s:234-237`.) After that come the unrolled integer texel loads and stores
(`movb (%esi),%al` from `:405` on), which run while the divide is in flight.
On the Pentium the x87 FPU and the integer pipes run in parallel. Intel's documented `fdiv`
latency is 39 cycles at extended precision and 19 at single precision. Quake switches the FPU to
single precision for the whole frame (`Sys_LowFPPrecision ()`, `r_main.c:974`, which does
`fldcw single_cw` in `sys_wina.s:70`), so the divide is the 19-cycle kind. The cycle counts are
from Intel's documentation as I remember it, not measured.
Abrash (chapter 70): "the FDIV to calculate the reciprocal of 1/z is overlapped with drawing 16
pixels ... so the FDIV effectively takes only one cycle." This is out-of-order execution done by
hand, in 1996. The modern CPU does it for you; see [34-cpu.md](34-cpu.md), section 4, on latency
against throughput and independent chains.

**Experiment: how big is the error?** I simulated a 320-pixel span with exact s/z and 1/z, and
compared the exact texel with affine interpolation over the whole span, with subdivision every
16 and every 8 pixels, and with a divide per pixel. The error is reported in texels and, more
usefully, in **screen pixels**: the texel error divided by the local texels-per-pixel rate, which
says "how many pixels off the texture appears".

```
wall receding, near 1 to 4     affine whole span   max   128.00 texels, max 161.21 px, mean 99.373 px, divides 2
wall receding, near 1 to 4     divide every 16 px  max     2.09 texels, max   0.50 px, mean 0.182 px, divides 21
wall receding, near 1 to 4     divide every 8 px   max     0.54 texels, max   0.14 px, mean 0.045 px, divides 41
long corridor floor, 1 to 20   affine whole span   max  1543.12 texels, max 920.78 px, mean 528.653 px, divides 2
long corridor floor, 1 to 20   divide every 16 px  max   190.82 texels, max   2.61 px, mean 0.395 px, divides 21
long corridor floor, 1 to 20   divide every 8 px   max    65.25 texels, max   0.62 px, mean 0.096 px, divides 41
nearly face-on, 2 to 2.5       affine whole span   max     3.57 texels, max  18.00 px, mean 11.925 px, divides 2
nearly face-on, 2 to 2.5       divide every 16 px  max     0.01 texels, max   0.05 px, mean 0.029 px, divides 21
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#d62728"}}}}%%
xychart-beta
    title "Wall from z=1 to z=4: error in screen pixels along the span, divide every 16 px"
    x-axis "screen x (pixels)" 0 --> 316
    y-axis "error (pixels)" 0 --> 0.55
    line [0.0, 0.116, 0.153, 0.114, 0.0, 0.121, 0.16, 0.118, 0.0, 0.126, 0.166, 0.123, 0.0, 0.131, 0.173, 0.129, 0.0, 0.137, 0.181, 0.134, 0.0, 0.144, 0.19, 0.141, 0.0, 0.151, 0.199, 0.148, 0.0, 0.159, 0.21, 0.155, 0.0, 0.168, 0.221, 0.164, 0.0, 0.178, 0.234, 0.173, 0.0, 0.19, 0.249, 0.184, 0.0, 0.202, 0.265, 0.196, 0.0, 0.217, 0.284, 0.209, 0.0, 0.234, 0.306, 0.225, 0.0, 0.254, 0.332, 0.244, 0.0, 0.277, 0.362, 0.265, 0.0, 0.306, 0.398, 0.291, 0.0, 0.34, 0.442, 0.322, 0.0, 0.384, 0.497, 0.361, 0.0, 0.4, 0.492, 0.305]
```

What this shows:

- Affine mapping is far off: 161 pixels at the worst point of a receding wall. This is the
  PlayStation-style texture "swimming". The divide every 16 pixels brings that down to **at most
  half a pixel** and 0.18 px on average, with 21 divides per span instead of 320. That is the
  "only a small ripple" Abrash describes.
- The error is a sawtooth: zero at every 16th pixel, where the value is exact, and largest in
  the middle of each segment. It grows toward the far end, where depth changes fastest.
- 8-pixel subdivision cuts the error about 4x (it is quadratic in the segment length) for twice
  the divides. That is Quake's `d_subdiv16 0` option.
- In the extreme case (a floor from z=1 to z=20 in one span) 16-pixel segments are off by up to
  2.6 px. Real Quake spans are clipped per polygon and are rarely that deep.

**The surface cache.** Quake's lighting is a **lightmap**: one light sample per 16x16 texels,
baked by `light`. Instead of blending texture and light for every pixel of every frame, Quake
builds a **lit copy of the whole surface** once and caches it: `D_CacheSurface` (`d_surf.c:264`)
returns the cached copy if nothing changed (`:280-288`):

```c
	cache = surface->cachespots[miplevel];
	if (cache && !cache->dlight && surface->dlightframe != r_framecount
			&& cache->texture == r_drawsurf.texture
			&& cache->lightadj[0] == r_drawsurf.lightadj[0]
			...
		return cache;
```

Otherwise `R_DrawSurface` (`r_surf.c`) tiles the texture into the cache block and multiplies it by
a bilinearly interpolated lightmap (`R_BuildLightMap`, `:149`, which also adds dynamic lights from
rockets and muzzle flashes). The span drawer then reads this pre-lit, already-tiled surface, so
its inner loop is just "texel to pixel". The cache is `SURFCACHE_SIZE_AT_320X200 600*1024`
(`d_local.h:35`) plus 3 bytes per extra pixel at higher resolutions (`d_surf.c:45-49`). Surfaces
far away are built at mip level 1–3 (1/4, 1/16, 1/64 of the size), chosen by `D_MipLevelForScale`
(`d_edge.c:55`).

**Experiment: how big are the surfaces?** I computed each face's texture extents from its
texinfo vectors, the way `CalcSurfaceExtents` in `model.c` does (rounded to 16 texels), and
skipped sky and water (`TEX_SPECIAL`):

```
  whole map: 5149 cacheable faces, mip0 surfaces 24577 KB, lightmap samples 149110 (LIGHTING lump 168590 bytes)
  start-leaf PVS: 358 cacheable faces, mip0 surfaces 1353 KB, mip1 ~338 KB; texture lump 531 KB
```

A check that my extents are right: the lightmap sample count I derived from them (149,110) is
close to the size of the `LIGHTING` lump (168,590 bytes). The difference should be the faces
with more than one light style. Lit copies of all of E1M1 at full resolution would be **24 MB**,
about 46x the 531 KB of source textures. Even the faces visible from the start position are 1.35
MB at mip 0, more than the 600 KB cache. It works because the edge list sends only surfaces that
actually own pixels to the cache, and distant ones are built at a lower mip. That is my inference
from the code. I did not instrument a running Quake. This is where Quake leaned on the
Pentium's caches: building a surface walks a 64x64 texture tile that "fits nicely in the
processor cache" (Abrash, chapter 68).

---

## 8. Quake: QuakeC, client/server, and QuakeWorld's prediction

**QuakeC.** Game rules (weapons, monsters, triggers) are not C. They are written in QuakeC, a
small C-like language compiled by `qcc` into `progs.dat` and run by a VM in the engine
(`pr_exec.c`, `pr_edict.c`). Mods ship a new `progs.dat` and no executable, so they run on every
platform and can't crash the machine with a wild pointer. The VM is a **memory-to-memory
three-address machine**: every instruction is `op a, b, c` with three 16-bit offsets into one
global float array (`dstatement_t`, `pr_comp.h:121-125`). There are no registers and no stack
for expressions. The dispatch loop (`PR_ExecuteProgram`, `pr_exec.c:361`) is a `switch`
(`pr_exec.c:394-412`):

```c
	st = &pr_statements[s];
	a = (eval_t *)&pr_globals[st->a];
	b = (eval_t *)&pr_globals[st->b];
	c = (eval_t *)&pr_globals[st->c];
	if (!--runaway)
		PR_RunError ("runaway loop error");
	...
	switch (st->op)
	{
	case OP_ADD_F:
		c->_float = a->_float + b->_float;
		break;
```

Built-in functions (written in C: `precache_sound`, `traceline`, `random`) have a **negative**
`first_statement` and are dispatched through `pr_builtins[]` (`pr_exec.c:620-633`, the call is at `:631`). Entities are
fixed-layout records of fields that both the C engine and QuakeC can read.

**Experiment: disassemble the shareware progs.dat** (`progs.py`):

```
version 6 crc 5927 statements 20940 globaldefs 4287 fielddefs 218 functions 2091 strings 88336 bytes, globals 11471 (x4 bytes), entityfields 195
top opcodes: STORE_V 4414, DONE 2026, STATE 1610, ADDRESS 1580, CALL1 1457, IFNOT 1141, LOAD_F 1055, CALL0 966, STOREP_F 946, CALL2 487, RETURN 451, LOAD_V 363
opcodes defined 66 used 58
functions: builtins (negative first_statement) 65 QuakeC 2026
crandom in weapons.qc first_statement 3424 parms 0 locals 0
    3424 CALL0    a=452  (random) b=0    (-) c=0    (-)
    3425 SUB_F    a=1    (0) b=1485 (0.5) c=2614 (0)
    3426 MUL_F    a=216  (FL_SWIM) b=2614 (0) c=2615 (0)
    3427 RETURN   a=2615 (0) b=0    (-) c=0    (-)
    3428 DONE     a=0    (-) b=0    (-) c=0    (-)
```

The source is `return 2*(random() - 0.5);`. The repo only has the QuakeWorld QuakeC, and I
read it there (`qw-qc/weapons.qc:52-55`). The shareware `progs.dat` was compiled from the
single-player QuakeC, so other functions may differ, but this one matches instruction for
instruction. Things to notice:

- `random()`'s result lands in global 1 (`OFS_RETURN`, `pr_comp.h:30`). Arguments go into the
  fixed globals from `OFS_PARM0` (4) upward. Temporaries such as 2614 and 2615 are just more
  globals. That is why the VM is not reentrant in general.
- The constant `2` reads as global 216, named `FL_SWIM`: qcc **merges identical constants**,
  and the flag `FL_SWIM = 2` came first.
- `STORE_V` (copy 3 floats) is the most common opcode because a call's arguments are copied in
  as vectors. `STATE` (1,610 uses) is a special opcode for monster animation frames: one
  instruction sets the frame, the next think time and the next function.

Compared with Lua's register VM ([22-lua.md](22-lua.md)) this is simpler and slower: no
register allocation, all values are floats or offsets, and dispatch is a plain `switch`. It did
not need to be faster. Game logic runs once per server frame, not once per pixel.

**NetQuake: client/server.** Quake replaced Doom's lockstep with an **authoritative server**,
even in single player: the client sends `usercmd`s and the server simulates and sends back
entity states. `SV_WriteEntitiesToClient` (`sv_main.c:427`) sends only entities inside the
client's fat PVS (`:438`). For each entity it sends only the fields that differ from that
entity's **baseline**, the state from when it spawned. The `U_ORIGIN1<<i`, `U_ANGLE...` bits say
which fields follow (`:476-493`). The client draws what the server last said, so on a modem with
200 ms of latency your own movement lagged 200 ms.

**QuakeWorld (1996): delta against the last acknowledged frame, plus prediction.** In QW the
server keeps `UPDATE_BACKUP 64` frames per client (`QW/client/protocol.h:246`) and deltas each new
packet against the **last frame the client acknowledged** (`client->delta_sequence`,
`QW/server/sv_ents.c:260-267`). A lost packet therefore costs bandwidth but no correctness. On
the client, `CL_PredictMove` (`QW/client/cl_pred.c:112`) takes the last state from the server and
**re-runs the player's own unacknowledged commands** through `PlayerMove`. That is the same
`pmove.c` the server runs: `QW/Makefile.Linux:196` builds `server/pmove.o` from
`$(CLIENT_DIR)/pmove.c`. The loop is at `cl_pred.c:168-177`:

```c
	for (i=1 ; i<UPDATE_BACKUP-1 && cls.netchan.incoming_sequence+i <
			cls.netchan.outgoing_sequence; i++)
	{
		to = &cl.frames[(cls.netchan.incoming_sequence+i) & UPDATE_MASK];
		CL_PredictUsercmd (&from->playerstate[cl.playernum]
			, &to->playerstate[cl.playernum], &to->cmd, cl.spectator);
```

```mermaid
sequenceDiagram
    participant C as QW client
    participant S as QW server
    C->>S: usercmd seq 101 (move forward)
    C->>S: usercmd seq 102
    C->>C: CL_PredictMove: last server state + replay 101..102 with pmove.c
    Note over C: player sees own movement with no network delay
    S->>S: SV_RunCmd 101 with the same pmove.c
    S->>C: frame acks seq 101, entities as delta vs frame client acked
    C->>C: drop 101, replay only 102 from the new server state
    Note over C,S: if the server disagrees (hit a door), the next replay corrects the position
    C->>S: usercmd seq 103 (also says: I got frame 101)
```

The pattern is: same deterministic movement code on both sides, the server is authoritative,
and the client replays its unacknowledged inputs. Doom's determinism idea moved from "the whole
game" to "just my own player", and every network shooter since has used it. Other players are
not predicted. They are drawn where the last packet put them.

---

## Things that make Doom and Quake special

- **Expensive work moved offline.** Doom's BSP, BLOCKMAP and REJECT, and Quake's BSP, PVS and
  lightmaps. Per frame, DEMO1 touched a median of 30 of 383 BSP nodes. Quake's PVS hides a
  median 90.7% of E1M1's leaves before the frame starts, stored in 40,843 bytes (4x RLE).
- **Restricted geometry made pixels cheap.** Vertical walls and flat floors give constant
  depth along every Doom column and span: no divide per pixel and no z-buffer. Measured: every
  view pixel written once, with a 1.076x median including sprites.
- **Integer math with exact semantics.** 16.16 fixed point and table trigonometry (sampled at
  half steps, error 1.5e-5) made the game state bit-exact. The same demo gave the same
  checksum with gcc `-O0`, gcc `-O2` and clang. One 1.4° change made a completely different game.
- **Inputs, not state, on the wire and on disk.** A 143-second demo is 20 KB. Lockstep netcode
  sends a few bytes per player per tic no matter how many monsters there are.
- **Hand-scheduled FPU overlap.** Quake hides a single-precision `fdiv` behind 16 integer texel
  writes. The resulting perspective error is ≤0.5 px for a typical receding wall (simulated).
- **Zero overdraw by sorting spans, not pixels.** The edge list decides who owns every pixel
  before any texel is read. BSP order is the sort key, and 1/z is only a tie-breaker.
- **A cache of lit surfaces.** Lighting is paid once per surface rather than per pixel per
  frame. Without the cache, E1M1 would need 24 MB of lit surfaces at mip 0.
- **Moddable by design.** WAD lumps override by name. QuakeC (2,026 functions and 20,940
  statements in shareware `progs.dat`) runs in a sandboxed VM. QuakeWorld's shared `pmove.c` and
  input replay are the start of modern client-side prediction.

## Where to start reading

1. Doom renderer: `r_main.c` `R_RenderPlayerView` (`:870`) → `r_bsp.c` `R_RenderBSPNode`
   (`:552`), `R_AddLine` (`:259`), `R_ClipSolidWallSegment` (`:104`), `R_CheckBBox` (`:381`) →
   `r_segs.c` `R_StoreWallRange` (`:375`), `R_RenderSegLoop` (`:206`) → `r_plane.c`
   `R_FindPlane` (`:218`), `R_MakeSpans` (`:331`) → `r_things.c` `R_DrawSprite` (`:842`) →
   `r_draw.c` `R_DrawColumn` (`:105`), `R_DrawSpan` (`:520`).
2. Doom data and memory: `w_wad.h`, `w_wad.c` (`W_AddFile` `:141`), `doomdata.h` (map lump
   structs), `p_setup.c` (loading a map), `z_zone.c` (`Z_Malloc` `:184`).
3. Doom determinism: `d_ticcmd.h`, `m_random.c`, `p_tick.c` (`P_RunThinkers` `:101`),
   `g_game.c` (`G_Ticker`, `G_ReadDemoTiccmd` `:1491`), `d_net.c` (`TryRunTics` `:636`).
4. Quake renderer: `r_main.c` `R_MarkLeaves` (`:491`), `r_bsp.c` `R_RecursiveWorldNode`
   (`:448`), `r_edge.c` (the comment at `:42` and `R_ScanEdges` `:663`, `R_LeadingEdge` `:460`),
   `d_scan.c` `D_DrawSpans8` (`:257`) next to `d_draw16.s`, then `d_surf.c` `D_CacheSurface`
   (`:264`) and `r_surf.c`.
5. Quake data and VM: `bspfile.h`, `model.c` (`Mod_DecompressVis` `:115`), `pr_comp.h`,
   `pr_exec.c` (`PR_ExecuteProgram` `:361`), and any `qw-qc/*.qc` file.
6. Networking: `sv_main.c` `SV_WriteEntitiesToClient` (`:427`), `QW/server/sv_ents.c`
   (`SV_EmitPacketEntities` `:250`), `QW/client/cl_pred.c`, `QW/client/pmove.c`.
7. Abrash's *Graphics Programming Black Book*, chapters 64, 66, 67, 68 and 70 (free online, for
   example the `jagregory/abrash-black-book` markdown on GitHub), and Sanglard's Doom code review.
8. Try it:
   ```bash
   git clone --depth 1 https://github.com/ozkl/doomgeneric
   # write a doomgeneric_<yours>.c with DG_Init/DG_DrawFrame/DG_GetTicksMs/DG_SleepMs/DG_GetKey,
   # swap it into the Makefile in place of doomgeneric_xlib.o, drop -lX11, then:
   make CC=gcc            # about 8 s
   ./doomgeneric -iwad DOOM1.WAD -timedemo demo1 -nogui     # prints "timed N gametics in M realtics"
   python3 -c "import struct;d=open('DOOM1.WAD','rb').read();print(struct.unpack_from('<4sii',d))"
   sudo apt install lhasa && unzip quake106.zip && lha x resource.1   # -> id1/pak0.pak
   ```

---

[← 48. Language servers](48-rust-analyzer.md) · [Index](README.md) · [50. TeX →](50-tex.md)

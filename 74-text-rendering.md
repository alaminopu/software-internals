# Text rendering: how a string of code points becomes pixels

Sources read: `harfbuzz/harfbuzz` at `b269f9e` (2026-11-03, "[font] Copy the default font-functions
environment value"), version **15.0.0** in `src/hb-version.h`. Files read: `src/hb-ot-shape.cc`,
`src/hb-ot-layout-gsub-table.hh`, `src/OT/Layout/GSUB/Ligature.hh`, `src/hb-ot-layout-gsubgpos.hh`
(`ligate_input`), `src/hb-ot-shaper-arabic.cc`, `src/hb-ot-shaper-indic.cc`, `src/hb-ot-shaper.hh`,
`src/hb-buffer.cc`, `src/hb-buffer.h`, `src/hb-ot-font.cc`. `freetype/freetype` (freedesktop GitLab) at
`c4a3c18` (2026-11-03, "[cache] Use unsigned zero-based ref_count."), version **2.15.0** in
`include/freetype/freetype.h`. Files read: `src/smooth/ftgrays.c`, `src/smooth/ftsmooth.c`,
`src/base/ftoutln.c`, `src/base/ftlcdfil.c`, `src/truetype/ttinterp.c`, `src/autofit/{aflatin.c,
afhints.c}`, `src/sdf/{ftsdf.c, ftsdfcommon.c, ftsdfcommon.h}`, `include/freetype/{ftdriver.h,
ftlcdfil.h, config/ftoption.h}`.
Specs and docs: the Microsoft OpenType specification (table chapters `cmap`, `glyf`, `hmtx`, `GSUB`,
`GPOS`, `fvar`, `gvar`); Unicode Standard Annexes UAX #9 (bidi), #14 (line breaking), #15
(normalization) and #29 (text segmentation). The latest revisions on unicode.org are for Unicode 18.0.0
(tr9-52, tr14-57, tr15-58, tr29-49). Also Behdad Esfahbod, *State of Text Rendering 2024*
(behdad.org/text2024), and Eric Lengyel, *A Decade of Slug* (terathon.com, 2026-03-17), for the Slug
algorithm. I did not read the Slug source or the JCGT paper; that part is from docs and from memory, and
I mark it as such.
Experiments: a Python 3.11.6 venv with **uharfbuzz 0.57.0** (it bundles HarfBuzz 15.0.0, the same
version as the source I read), **freetype-py 2.5.1**, which bundles **FreeType 2.13.2**. That is older
than the 2.15.0 source, and the bundled library is built *without* `FT_CONFIG_OPTION_SUBPIXEL_RENDERING`
(see section 7). Also **fontTools 4.68.0**, numpy 2.4.6, `regex` 2026.9.29 (grapheme clusters),
`uniseg` 0.10.1 (UAX #14, Unicode 16.0 data), `python-bidi` 0.6.12, and Python's own `unicodedata`
(Unicode 14.0). Fonts: **DejaVu Sans** 2.37 from the Debian package `fonts-dejavu-core`, and three
variable TTFs from the `google/fonts` GitHub repo: Noto Sans Arabic, Noto Sans Devanagari and
**Roboto Flex**. `apt install fonts-noto-core` (42 MB) failed while unpacking (the downloaded `.deb`
vanished, probably cleaned by another agent's apt run), so I downloaded the single files instead.
The test machine is a VM: 1 shared vCPU, about 2 GB RAM shared with other workloads, and no GPU. Times
are CPU time (`time.process_time`), median of 5 interleaved runs, and include Python call overhead
(about 0.26 µs per HarfBuzz buffer). The GPU section therefore measures CPU-side proxies (atlas bytes,
reconstruction error), not GPU frame times. Peak RSS of any experiment was 53 MB.

## What it is

On screen, "text" looks like the simplest thing a computer shows. In fact it is a pipeline of five
separate problems, each with its own standard and its own library:

1. **Encoding and segmentation** (Unicode). A string is a sequence of *code points*, numbers like
   U+0915. These are stored as UTF-8 bytes or UTF-16 units. What a reader calls one "character"
   (a *grapheme cluster*) can be 1 to 7+ code points. Mixed Arabic and English text is stored in
   reading order, and someone must decide its display order (the *bidi* algorithm).
2. **Fonts** (OpenType). A font file is a small database of tables. One table maps code points to
   *glyph ids*. Another holds outlines made of Bézier curves, another advance widths, and two more
   hold programs of substitution and positioning rules.
3. **Shaping** (HarfBuzz). Shaping turns code points into a list of positioned glyphs. It forms
   ligatures (`f`+`i` → `ﬁ`), picks the right contextual form of an Arabic letter, reorders an Indic
   vowel sign, kerns `AV` and puts accents on bases. The output is (glyph id, x/y advance, x/y
   offset, cluster) per glyph.
4. **Line breaking and layout**. Shaping says how wide each word is. UAX #14 says where a line *may*
   break. A paragraph algorithm (greedy, or Knuth–Plass as in TeX) chooses where it *does* break.
5. **Rasterization** (FreeType, or the GPU). Each glyph outline is scaled to the pixel size,
   optionally *hinted* (nudged onto the pixel grid), and then turned into an 8-bit *coverage* bitmap:
   for each pixel, how much of it the shape covers. The bitmap is blended onto the screen, ideally in
   linear light. GPUs either cache those bitmaps in an *atlas*, store distance fields, or evaluate the
   curves per pixel.

Analogy: Unicode is the manuscript, the font is a box of movable type with a rulebook, the shaper is
the compositor who picks and arranges the type, line breaking is the page layout, and the rasterizer
is the printing press. Each one can be swapped without touching the others. That is why a browser
([21-browser-rendering.md](21-browser-rendering.md)), a terminal
([56-terminals-ptys-shells.md](56-terminals-ptys-shells.md)) and a game can share HarfBuzz and
FreeType but render very differently.

```mermaid
flowchart TD
    str["string in memory<br/>UTF-8 or UTF-16"] --> seg["itemize: split into runs<br/>by script, direction (UAX #9), font"]
    seg --> shp["shape each run (HarfBuzz)<br/>cmap, GSUB, GPOS"]
    font["font file<br/>cmap glyf hmtx GSUB GPOS fvar gvar"] --> shp
    shp -- "glyph ids + advances + offsets + clusters" --> brk["line breaking<br/>UAX #14 opportunities, greedy or Knuth-Plass"]
    brk --> reord["reorder lines to visual order<br/>(bidi rule L2)"]
    reord --> rast["rasterize each glyph (FreeType)<br/>scale, hint, coverage bitmap"]
    font --> rast
    rast --> cache["glyph cache or GPU atlas<br/>bitmap, SDF, or curves"]
    cache --> blend["blend onto the surface<br/>gamma, subpixel LCD"]
```

Size of the code I read (`wc -l`):

| File | Lines | Role |
|---|---|---|
| `harfbuzz/src/hb-ot-shape.cc` | 1,346 | the shaping driver: unicode props, normalize, GSUB, GPOS, cleanup |
| `harfbuzz/src/hb-buffer.cc` | 2,453 | the glyph buffer, cluster merging, UTF-8/16/32 input |
| `harfbuzz/src/hb-ot-shaper-arabic.cc` | 805 | Arabic/Syriac joining state machine, stretching |
| `harfbuzz/src/hb-ot-shaper-indic.cc` | 1,541 | Indic syllables, reph, pre-base matra reordering |
| `harfbuzz/src/OT/Layout/GSUB/*.hh` | 3,021 | the six GSUB lookup types |
| `freetype/src/smooth/ftgrays.c` | 2,181 | the anti-aliasing rasterizer |
| `freetype/src/truetype/ttinterp.c` | 7,631 | the TrueType bytecode interpreter |
| `freetype/src/autofit/aflatin.c` | 5,102 | the auto-hinter for Latin-like scripts |
| `freetype/src/sdf/ftsdf.c` | 3,907 | signed distance fields from outlines |

## 1. Unicode: code points, three ways to count, graphemes, normalization, bidi

A **code point** is a number from 0 to 0x10FFFF. **UTF-8** stores it in 1–4 bytes (ASCII stays
1 byte). **UTF-16** stores it in one 16-bit unit, or in two (a *surrogate pair*, D800–DFFF) when it
is above U+FFFF, which is true of every emoji. A **grapheme cluster** (UAX #29) is what a user thinks of
as one character: a base plus combining marks, a flag made of two *regional indicators*, or an emoji
joined by ZWJ (U+200D ZERO WIDTH JOINER). The cursor should move by graphemes. Backspace usually
deletes one code point. Neither is the same as "string length" in most languages.

**Experiment: four lengths.** (`regex.findall(r"\X", s)` gives the UAX #29 grapheme clusters.)

```python
for s in samples:
    print(len(s), len(s.encode("utf-8")), len(s.encode("utf-16-le")) // 2, len(regex.findall(r"\X", s)))
```

| String | Code points (Python `len`) | UTF-8 bytes (Rust, Go `len`) | UTF-16 units (JS `.length`, LSP) | Graphemes |
|---|---|---|---|---|
| `hello` | 5 | 5 | 5 | 5 |
| `e` + U+0301 combining acute | 2 | 3 | 2 | 1 |
| `é` precomposed U+00E9 | 1 | 2 | 1 | 1 |
| Vietnamese `ệ` in NFD | 3 | 5 | 3 | 1 |
| 👨‍👩‍👧‍👦 family (4 people + 3 ZWJ) | 7 | 25 | 11 | 1 |
| 👍🏽 thumbs up + skin tone | 2 | 8 | 4 | 1 |
| 🇩🇪 flag (2 regional indicators) | 2 | 8 | 4 | 1 |
| 🏴 Scotland flag (black flag + 5 tag chars + cancel tag) | 7 | 28 | 14 | 1 |
| Devanagari `क्षत्रिय` | 8 | 24 | 8 | 3 (`क्ष`, `त्रि`, `य`) |
| Hangul `한` in NFD (3 jamo) | 3 | 9 | 3 | 1 |

The family emoji in UTF-16 is `D83D DC68 200D D83D DC69 200D D83D DC67 200D D83D DC66`: 11 units, of
which 8 are surrogate halves. A JavaScript editor that moves the cursor by `.length` can land between
`D83D` and `DC68` and split the pair. This is why editors keep a UTF-16 index next to the byte index
([57-text-editors.md](57-text-editors.md), "Line/column ↔ offset").
The Devanagari row depends on the Unicode version. `क्ष` (ka, virama, ssa) is one grapheme only
under rule GB9c, which was added in Unicode 15.1. Older segmenters split after the virama
(my inference from the rule text; I did not run an old segmenter).

**Normalization (UAX #15).** The same visible text can be stored in more than one way. **NFC**
composes (`e`+U+0301 → U+00E9). **NFD** decomposes. **NFKC/NFKD** also fold *compatibility* variants,
such as the ligature `ﬁ` → `fi` or the superscript `²` → `2`.

| Text | NFC cps | NFD cps | NFKC cps | NFC == NFD? |
|---|---|---|---|---|
| `café` | 4 | 5 | 4 | no |
| `ệ` | 1 | 3 | 1 | no |
| `한국어` | 3 | 8 | 3 | no |
| `ﬁ` (U+FB01) | 1 | 1 | 2 | yes |
| `Å` U+212B ANGSTROM SIGN | 1 (→ U+00C5) | 2 | 1 | no |

Normalization matters to rendering in a quiet way. A font may have a glyph for `é` but not a good
mark attachment for U+0301, or the reverse. HarfBuzz's normalizer (`_hb_ot_shape_normalize`, called from
`hb_ot_substitute_default`, `hb-ot-shape.cc:882`) picks whichever form the font supports. Measured:
`e`+U+0301 shaped with DejaVu gives the single precomposed glyph `eacute` (id 171). `q`+U+0301 has no
precomposed form, so it gives `q` plus `acutecomb` placed by GPOS (section 3).

**Bidi (UAX #9).** Text is stored in *logical* (typing) order. Every character has a bidi class:
Python's `unicodedata.bidirectional` gives `L` for Latin, `AL` (Arabic letter) for `مرحبا`, `EN`
(European number) for digits and `WS` for spaces. The algorithm resolves embedding *levels* (even =
left-to-right, odd = right-to-left). Neutral characters take the direction of their neighbours. After
line breaking, each line is reordered by reversing runs from the highest level down (rule L2).
Measured with `python-bidi`:

| Logical (as stored) | Visual (left to right on screen) |
|---|---|
| `abc مرحبا 123 def` | `abc 123 ابحرم def` |
| `مرحبا (abc) 123!` | `!123 )abc( ابحرم` |

In the second line the base direction is RTL (the first strong character is Arabic). The parentheses
are mirrored (rule L4: `(` displays as `)` in an RTL run), and the number `123` keeps its digits
left to right inside the RTL line. Bidi runs *before* shaping in the sense that it splits text into
same-direction runs. HarfBuzz shapes each run in its direction and reverses RTL output itself
(`hb_ot_position`, `hb-ot-shape.cc:1094`: `if (HB_DIRECTION_IS_BACKWARD (...)) hb_buffer_reverse`).
HarfBuzz does not implement bidi. Callers use ICU, fribidi, or their own.

HarfBuzz also needs enough grapheme logic of its own that shaping RTL text cannot split a grapheme.
`hb_set_unicode_props` (`hb-ot-shape.cc:471-548`) flags combining marks, emoji skin-tone modifiers
(U+1F3FB–1F3FF), the second regional indicator of a pair, ZWJ + Extended_Pictographic, and tag
characters (E0020–E007F, used by the Scotland flag) as *continuations*. `hb_form_clusters`
(`:581`) then merges each grapheme into one cluster.

## 2. The font file: a database of tables, and variable fonts

An OpenType font (`.ttf`/`.otf`) starts with a table directory of four-letter tags, offsets and
lengths. The renderer reads only the tables it needs, usually by `mmap`. The main ones:

- **`cmap`**: code point → glyph id. It has several subtables. Format 4 is a segment array for the
  Basic Multilingual Plane, and format 12 holds 32-bit groups for everything above it.
- **`glyf` + `loca`** (TrueType outlines) or **`CFF `/`CFF2`** (PostScript outlines). `loca` is an
  array of offsets into `glyf`. A `glyf` entry has contours of points. Each point is flagged
  *on-curve* or *off-curve*. Off-curve points are control points of **quadratic** Béziers. CFF uses
  **cubic** Béziers, and a small stack-based charstring program draws them.
- **`hmtx` + `hhea`**: the advance width and left side bearing of each glyph, in font units
  (`head.unitsPerEm`, often 1000 or 2048 per em).
- **`GSUB`**: glyph substitution lookups (single, multiple, alternate, ligature, contextual,
  chaining, reverse-chaining). They are grouped under *features* (`liga`, `init`, `rphf`...), which
  are grouped under *scripts* and *languages*.
- **`GPOS`**: positioning lookups: single and pair adjustment (kerning), cursive attachment, and
  mark-to-base, mark-to-ligature and mark-to-mark attachment. **`GDEF`** classifies glyphs as base,
  ligature, mark or component.
- **`kern`**: the older pair-kerning table. HarfBuzz uses it only when the font has no GPOS kerning.
- **`fpgm`, `prep`, `cvt `, per-glyph instructions**: TrueType hinting bytecode (section 7).
- **`fvar`, `gvar`, `HVAR`, `avar`**: variable fonts (end of this section).
- **`gasp`**: at which sizes to hint and smooth.

```mermaid
flowchart TD
    cp["code point U+0066"] --> cmap["cmap<br/>format 4 or 12"]
    cmap -- "glyph id 73" --> gsub["GSUB lookups<br/>may replace ids"]
    gsub -- "glyph id 5044 (ffi)" --> hmtx["hmtx<br/>advance, lsb"]
    gsub --> gpos["GPOS<br/>kerning, marks"]
    hmtx --> pos["positioned glyph"]
    gpos --> pos
    pos --> loca["loca<br/>offset of glyph 5044"]
    loca --> glyf["glyf<br/>contours, on/off points, bytecode"]
    fvar["fvar axes + gvar deltas"] -.-> glyf
    fvar -.-> hvar["HVAR advance deltas"]
    hvar -.-> hmtx
```

**Experiment: DejaVu Sans with fontTools.** (`TTFont(path, lazy=True)`, then `f.reader.tables`,
`f.getBestCmap()`, `f["glyf"][name].getCoordinates(f["glyf"])`, `f["hmtx"][name]`.)

The file is 759,720 bytes, has 6,253 glyphs and `unitsPerEm` = 2048. The largest tables:

| Table | Bytes | Share |
|---|---|---|
| `glyf` | 557,508 | 73% |
| `post` (glyph names) | 62,052 | 8% |
| `GPOS` | 40,586 | 5% |
| `loca` | 25,016 | 3% |
| `hmtx` | 24,982 | 3% |
| `kern` | 16,380 | 2% |
| `cmap` | 7,056 | 1% |
| `GSUB` | 5,598 | 0.7% |
| `prep` / `cvt ` / `fpgm` | 1,384 / 510 / 171 | hinting programs |

- `cmap` has five subtables: (0,3) and (3,1) format 4 with 5,370 entries, (0,4) and (3,10) format 12
  with 5,918 entries, and an old Mac (1,0) format 6 with 227. `'f'` → glyph `f`, `'€'` → `Euro`.
- `hhea.numberOfHMetrics` = 6,238 of 6,253 glyphs. The last 15 glyphs share the last advance, a size
  trick in the `hmtx` format.
- Glyph `o`: 2 contours, 24 points, **8 on-curve and 16 off-curve**, advance 1253, lsb 113, and 74
  bytes of hinting instructions. Its outer contour:
  `(627,991 on) (479,991 off) (307,760 off) (307,559 on) (307,358 off) (478,127 off) (627,127 on) ...`.
  Two off-curve points in a row mean an *implied* on-curve point halfway between them. FreeType
  creates it while walking the outline (`FT_Outline_Decompose`, `ftoutln.c:200`:
  `v_middle.x = ( v_control.x + vec.x ) / 2`). So this contour is 8 quadratic curves.
- Glyph `a`: 2 contours, 38 points (18 on, 20 off) and 188 bytes of instructions. Disassembled, its
  37 opcodes are `MIRP`, `MDRP`, `SHP`, `IP`, `IUP`, `DELTAP1`... (section 7).
- GSUB has 13 feature tags (`aalt case ccmp dlig fina hlig init liga locl medi rlig salt` + ` RQD`)
  and 40 lookups. GPOS has `kern`, `mark`, `mkmk`, with 16 lookups of types 2 (pair), 4 (mark-to-base),
  5 (mark-to-ligature) and 6 (mark-to-mark).
- **The `fi` ligature**: feature `liga` → lookup 18, type 4 (ligature substitution). It has five
  rules, all starting at `f`: `f f l → uniFB04`, `f f i → uniFB03`, `f l → fl`, `f i → fi`,
  `f f → uniFB00`. The longer rules come first, because the first match wins. HarfBuzz tries them in
  that order in `LigatureSet::apply` (`OT/Layout/GSUB/LigatureSet.hh:93`).
- The old `kern` table has 2,727 pairs. `(A, V)` = −131 units.

**Compression for the web.** Web fonts ship as WOFF (zlib per table) or WOFF2 (Brotli, plus a
transform that splits `glyf` into separate streams of flags, coordinates and instructions, which
Brotli models better). The codecs are in [62-compression.md](62-compression.md). Measured with
fontTools (`f.flavor = "woff2"; f.save(...)`):

| Font | TTF | WOFF | WOFF2 | WOFF2 encode time |
|---|---|---|---|---|
| DejaVu Sans | 759,720 | 379,400 (50%) | 258,812 (34%) | 1.92 s |
| Noto Sans Devanagari (variable) | 641,944 | 346,736 (54%) | 263,496 (41%) | 1.61 s |
| Roboto Flex (variable) | 1,787,292 | 1,020,960 (57%) | 791,824 (44%) | 4.47 s |

### Variable fonts: `fvar` axes and `gvar` deltas

A variable font stores *one* set of outlines (the default master) plus, for each point, how far it
moves along each design axis. `fvar` lists the axes. `avar` can remap them non-linearly. For each
glyph, `gvar` holds *tuple variations*: a region in normalized axis space (−1..0..+1) and an (x, y)
delta for every point. To build an instance, the renderer computes a scalar for each tuple (how far
inside its region the current location is), multiplies the deltas by it, and adds them. `HVAR` does
the same for advance widths, so a shaper can get widths without touching outlines (HarfBuzz caches
these per font: `hb_ot_font_advance_cache_t`, `hb-ot-font.cc:65`).

**Experiment: Roboto Flex.** The file has 948 glyphs and 13 axes (`opsz wght GRAD wdth slnt XOPQ YOPQ
XTRA YTUC YTLC YTAS YTDE YTFI`) with 20 named instances. `wght` runs 100..1000 with default 400.
**`gvar` is 1,584,120 bytes, 89% of the file. `glyf` is only 46,080.** The deltas, not the
outlines, are the font. Glyph `a` has 46 points and 70 tuple variations. I subset the font to the
string "Hamburgefonstiv" (81 KB, to keep memory low). For each weight I then called
`instancer.instantiateVariableFont(font, {"wght": w})` and read `hmtx`. I also shaped the same
string with HarfBuzz using `font.set_variations({"wght": w})`:

| wght | advance `a` | advance `m` | `i` stem (xMax−xMin) | text width, fontTools hmtx | text width, HarfBuzz | instancer time |
|---|---|---|---|---|---|---|
| 100 | 1090 | 1798 | 150 | 15340 | 15322 | 170 ms |
| 200 | 1095 | 1787 | 177 | 15424 | 15406 | 152 ms |
| 300 | 1101 | 1775 | 205 | 15512 | 15493 | 135 ms |
| 400 | 1106 | 1764 | 232 | 15596 | 15577 | 124 ms |
| 500 | 1135 | 1792 | 271 | 15926 | 15907 | 126 ms |
| 600 | 1164 | 1820 | 310 | 16261 | 16242 | 159 ms |
| 700 | 1193 | 1848 | 349 | 16593 | 16575 | 134 ms |
| 800 | 1221 | 1875 | 388 | 16919 | 16901 | 192 ms |
| 900 | 1250 | 1903 | 427 | 17254 | 17236 | 140 ms |

- The `i` stem gets 2.85× thicker from 100 to 900, but the whole string gets only 12.5% wider.
- The slope changes at the default (400). `m` even gets *narrower* from 100 to 400 (1798 → 1764) and
  then wider. These are two separate regions in `gvar`/`HVAR`, one on each side of the default, which
  is the piecewise-linear model.
- HarfBuzz is always 18–19 units narrower than the plain `hmtx` sum. With `kern` disabled, HarfBuzz
  gives exactly 15340 / 15596 / 17254, the fontTools numbers. So the difference is GPOS kerning.
- HarfBuzz applies variations at shaping time with no instancing step: 1.4 µs at `wght`=400 (the
  default, no deltas) vs 1.5 µs at 650 for the 15-character string. fontTools spends 124–192 ms
  making a static instance, because it rewrites every table.

```mermaid
xychart-beta
    title "Roboto Flex: width vs wght"
    x-axis "wght" [100, 200, 300, 400, 500, 600, 700, 800, 900]
    y-axis "font units" 0 --> 1300
    bar [450, 531, 615, 696, 813, 930, 1047, 1164, 1281]
    line [1090, 1095, 1101, 1106, 1135, 1164, 1193, 1221, 1250]
```

(Bars: the stem width of `i` multiplied by 3, so it fits on the same axis. Line: the advance of `a`. Both
bend at the default, 400.)

## 3. Shaping with HarfBuzz: from code points to positioned glyphs

`hb_shape()` takes a buffer of code points, each with a *cluster* value (by default its index in the
input), plus a font and a list of features. It returns, for each output glyph, the glyph id,
`x_advance`, `y_advance`, `x_offset`, `y_offset` and `cluster`. The cluster value links glyphs back
to text. When glyphs merge or split, clusters are merged (`hb_buffer_t::merge_clusters_impl`,
`hb-buffer.cc:569`: take the minimum cluster, extend to neighbours with the same cluster, assign it to
all). Then a cursor, a selection or a hit test can map a pixel back to a character range.

The whole OpenType path is `hb_ot_shape_internal` (`hb-ot-shape.cc:1171-1202`):

```cpp
hb_set_unicode_props (c->buffer, ...);   // general category, continuation bits (:471)
hb_insert_dotted_circle (c->buffer, c->font);  // a mark with no base gets a ◌
hb_form_clusters (c->buffer);            // one cluster per grapheme (:581)
hb_ensure_native_direction (c->buffer);  // e.g. digits in Arabic are shaped LTR
c->plan->shaper->preprocess_text (...);  // script-specific (Hangul, Thai...)
hb_ot_substitute_pre (c);   // rotate chars, normalize, cmap, then GSUB lookups
hb_ot_position (c);         // hmtx advances, then GPOS, mark zeroing, reverse if RTL
hb_ot_substitute_post (c);  // variation selectors, hide default-ignorables (ZWJ, ZWNJ)
hb_propagate_flags (c->buffer);  // unsafe-to-break flags per cluster
```

The *shape plan* is computed once per (face, script, language, direction, features) and cached. It
holds the ordered list of GSUB/GPOS lookups and the bit masks that switch features on per glyph.
`hb_ot_shaper_categorize` (`hb-ot-shaper.hh`) picks a *shaper* per script. Arabic, Indic, Khmer,
Myanmar, Hangul, Thai, Hebrew and USE (the Universal Shaping Engine) have their own, and Latin and most
others use the default.

```mermaid
flowchart TD
    in["code points + clusters"] --> props["hb_set_unicode_props<br/>category, continuation bits"]
    props --> clus["hb_form_clusters<br/>merge each grapheme"]
    clus --> norm["normalize + cmap<br/>prefer glyphs the font has"]
    norm --> mask["setup masks<br/>which feature applies to which glyph"]
    mask --> gsub["GSUB stages from the plan<br/>ccmp locl ... liga calt, pauses between"]
    gsub --> adv["default positions<br/>hmtx or HVAR advances"]
    adv --> gpos["GPOS<br/>kern, mark, mkmk, cursive"]
    gpos --> fin["zero mark widths, reverse if RTL<br/>hide ZWJ ZWNJ"]
    fin --> out["glyph id, advance, offset, cluster"]
```

The GSUB ligature step is `Ligature::apply` (`OT/Layout/GSUB/Ligature.hh:105`). `match_input`
checks the next glyphs against the components, skipping glyphs the lookup flags say to ignore (for
example marks). Then `ligate_input` (`hb-ot-layout-gsubgpos.hh:2081`) starts with
`buffer->merge_clusters (buffer->idx, match_end)` and replaces the run with one glyph. It also
records a *ligature id* and component index on following marks, so GPOS mark-to-ligature can put
each mark on the right part of the ligature.

**Experiment: `office`, kerning, and marks** (DejaVu Sans, upem 2048; `hb.shape(font, buf,
{"liga": False})` to turn a feature off):

| Input | Features | Glyphs (name, cluster, x_advance, x_offset) | Total advance |
|---|---|---|---|
| `office` | default | `o`/0/1253, **`uniFB03` (ffi)/1/1980**, `c`/4/1126, `e`/5/1260 | 5619 |
| `office` | `liga` off | `o`/0, `f`/1/721, `f`/2/721, `i`/3/569, `c`/4, `e`/5 | 5650 |
| `AVATAR Wo` | default | `A` 1270, `V` 1270, `A` 1242, `T` 1092, `A` 1401, `R` 1423, space 651, `W` 1905, `o` 1253 | 11507 |
| `AVATAR Wo` | `kern` off | `A` 1401, `V` 1401, `A` 1401, `T` 1251, ... `W` 2025 | 12207 |
| `q`+U+0301 | default | `q`/0/1300, `acutecomb`/0/0/**−165** | 1300 |
| `q`+U+0301 | `mark` off | `q`/0/1300, `acutecomb`/0/0/0 | 1300 |
| `f`+ZWNJ+`i` | default | `f`/0/721, `space`/1/**0**, `i`/2/569 | 1290 |

- The ligature keeps cluster 1 and the next glyph has cluster 4. A caret inside "ffi" must be
  placed by dividing the ligature (HarfBuzz exposes `hb_ot_layout_get_ligature_carets` from GDEF for
  that), because no glyph exists for clusters 2 and 3.
- Kerning shrinks `AVATAR Wo` by 700 units, 5.7%. The `A`→`V` adjustment is −131, the same value as
  in the old `kern` table. HarfBuzz used GPOS here (the font has both tables). Kerning is applied
  as a change to the first glyph's advance.
- The mark gets zero advance (`zero_mark_widths_by_gdef`, `hb-ot-shape.cc:988`) and an `x_offset`
  that moves it back over the `q`. GPOS mark-to-base computes it from an *anchor* on the base and one
  on the mark. With `mark` off it is not moved.
- ZWNJ (U+200C) blocks the ligature. Because it is a *default-ignorable* character, it is not deleted
  (that would break cluster mapping). `hb_ot_hide_default_ignorables` replaces it with the font's
  space glyph at zero advance.

**Experiment: shaping cost.** I shaped one word and a 1000-character paragraph 2000 and 100 times,
interleaving fonts, 5 rounds, using CPU time:

| Font / script | Word | Word time (median) | ns per char | 1000-char paragraph | ns per char |
|---|---|---|---|---|---|
| DejaVu / Latin | `office` | 1.0 µs | 171 | 31.9 µs | 32 |
| Noto / Arabic | `مرحبا` | 1.3 µs | 262 | 74.8 µs | 75 |
| Noto / Devanagari | `क्षत्रिय` | 3.0 µs | 374 | 236.8 µs | 237 |

A Python call costs about 0.26 µs just to build a buffer, so the per-word numbers are mostly fixed
cost. In paragraphs, Devanagari costs 7× more per character than Latin: syllable segmentation, two
reordering passes and many more per-syllable lookups. Browsers and editors therefore cache shaped
*words* (Chromium has a word-shape cache; the cache is from memory, not read here) and rely on the
`UNSAFE_TO_BREAK` flag, which HarfBuzz sets on glyph boundaries where re-shaping a substring could give
a different result.

```mermaid
xychart-beta
    title "HarfBuzz cost per character"
    x-axis ["Latin word", "Arabic word", "Deva word", "Latin para", "Arabic para", "Deva para"]
    y-axis "ns per char (CPU)" 0 --> 400
    bar [171, 262, 374, 32, 75, 237]
```

## 4. Complex scripts: Arabic joining and Devanagari reordering

### Arabic: a 7-state joining machine, then one GSUB feature per form

Each Arabic letter has up to four shapes: isolated, initial, medial and final. The shape depends on
whether its neighbours join. Unicode gives every character a *joining type*: `R` (joins only to the
right, e.g. alef, reh), `D` (dual, e.g. beh, meem), `U` (non-joining), `T` (transparent: marks, which
are skipped). `arabic_joining` (`hb-ot-shaper-arabic.cc:302`) walks the buffer once with a
7×6 table (`arabic_state_table`, `:136-184`). Each entry says which action to give the *previous*
letter, which to give the *current* one, and the next state. The action is one of the features
`isol fina fin2 fin3 medi med2 init` (`arabic_features`, `:104`). It is stored on each glyph, and
`collect_features_arabic` (`:187`) adds each feature as a separate GSUB stage with a pause in between,
then `rlig`, `calt`, `liga`, `mset`. The table also handles Syriac Alaph and Dalath/Rish, which is
why it has more states than Arabic alone needs.

```mermaid
stateDiagram-v2
    S0: 0 prev U, will not join
    S1: 1 prev R or ISOL, will not join
    S2: 2 prev D or L in ISOL form, wants to join
    S3: 3 prev D in FINA form, wants to join
    S0 --> S2: D gets ISOL
    S0 --> S1: R gets ISOL
    S1 --> S2: D gets ISOL
    S2 --> S3: D, prev becomes INIT, cur FINA
    S2 --> S1: R, prev becomes INIT, cur FINA
    S3 --> S3: D, prev becomes MEDI, cur FINA
    S3 --> S1: R, prev becomes MEDI, cur FINA
    S2 --> S0: U
    S3 --> S0: U
```

(States 4–6, for Syriac Alaph and Dalath/Rish, are left out.) The trick is that the current letter is
always first given its "last" form (FINA or ISOL), and the *previous* letter is upgraded once we know
something joins after it.

**Experiment: `مرحبا` (marhaban: meem, reh, hah, beh, alef)** with Noto Sans Arabic (upem 1000).
HarfBuzz returns glyphs in visual (left-to-right) order, so the cluster numbers run backwards:

| i | Glyph name | Cluster | x_advance | x_offset, y_offset |
|---|---|---|---|---|
| 0 | `uni0627.fina` (alef, final) | 4 | 291 | 0, 0 |
| 1 | `dotbelowar` | 3 | 0 | 94, −3 |
| 2 | `uni066E.medi` (dotless beh, medial) | 3 | 343 | 0, 0 |
| 3 | `uni062D.init` (hah, initial) | 2 | 589 | 0, 0 |
| 4 | `uni0631.fina` (reh, final) | 1 | 356 | −40, 0 |
| 5 | `uni0645.init` (meem, initial) | 0 | 525 | 0, 0 |

- Meem is `init`, reh is `fina`. Reh is type `R`, so it does not join to the left, and hah after it
  starts a new joined group and is `init` again. Beh is `medi`, alef `fina`. This matches the
  table: reh sends the machine to state 1.
- Noto's `ccmp` splits beh into a *dotless* body (U+066E's glyph) plus a separate dot that GPOS
  places. Even isolated, `ب` shapes to 2 glyphs: `['dotbelowar', 'uni066E']`. Both keep cluster 3.
- With `init`, `medi` and `fina` all turned off, every letter is isolated. The word grows from 2104 to
  2721 units (+29%), and the beh body alone goes from 343 to 993.
- Lam + alef `لا` → `uni0644.init.rlig` + `uni0627.fina.rlig`. The mandatory lam-alef is done by
  `rlig` as two contextual glyphs designed to overlap, not as one ligature glyph (DejaVu, in
  contrast, has a true `uniFEFB` ligature in its `rlig` lookup 16).
- `بِسْمِ` (with kasra and sukun): marks get zero advance and offsets such as (−35, −191) for a kasra
  under the initial beh.

### Devanagari: syllables, reordering, conjuncts

Indic scripts write a consonant cluster plus a vowel as one *syllable*. Some vowel signs are typed
after the consonant but drawn before it (the short i, `ि`). A consonant followed by virama (`्`)
loses its inherent vowel and usually becomes a *half form* or part of a *conjunct*. A leading `र्`
becomes a *reph* mark drawn above the end of the syllable. HarfBuzz's Indic shaper
(`hb-ot-shaper-indic.cc`) finds syllables with a Ragel state machine (`hb-ot-shaper-indic-machine.rl`).
It runs `initial_reordering_consonant_syllable` (`:463`), which finds the base consonant, moves pre-base
matras and reph and assigns per-glyph masks. Then it applies the "basic" features one at a time in
order: `nukt akhn rphf rkrf pref blwf abvf half pstf vatu cjct` (`indic_features`, `:170`). After that,
`final_reordering_syllable_indic` (`:999`) moves reph and the pre-base matra to their final places,
and the "presentation" features `init pres abvs blws psts haln` are applied together.

**Experiment: `क्षत्रिय` (kṣatriya)**: code points `U+0915 U+094D U+0937 U+0924 U+094D U+0930 U+093F
U+092F`, 8 code points, with Noto Sans Devanagari:

| i | Glyph | Cluster (default) | Cluster (`CHARACTERS` level) | x_advance |
|---|---|---|---|---|
| 0 | `uni0915094D0937` (conjunct क्ष) | 0 | 0 | 717 |
| 1 | `uni093F.04` (i-matra, variant 4) | 3 | **6** | 259 |
| 2 | `uni0924094D0930` (conjunct त्र) | 3 | 3 | 552 |
| 3 | `uni092F` (य) | 7 | 7 | 580 |

- 8 code points → 4 glyphs. Ka+virama+ssa and ta+virama+ra each became one conjunct glyph.
- The i-matra was typed after `त्र` (code point 6) but is drawn *first*. The font picked variant `.04`,
  whose hook is wide enough to cover the conjunct after it.
- In the default cluster level (`MONOTONE_GRAPHEMES`), HarfBuzz merges clusters so they never
  decrease, so the matra and `त्र` share cluster 3. At `HB_BUFFER_CLUSTER_LEVEL_CHARACTERS`
  (`hb-buffer.h:441`) the matra keeps its own cluster 6, and the clusters come out non-monotone
  (0, 6, 3, 7). This is what a cursor-positioning client must handle.
- `कि` (ka + i) alone: `uni093F.04` first, then `uni0915`, both cluster 0.

## 5. Line breaking: UAX #14 opportunities, then a paragraph algorithm

UAX #14 gives every character a line-break class (`AL` alphabetic, `BA` break-after like hyphen,
`OP`/`CL` open/close punctuation, `GL` glue like NO-BREAK SPACE, `ID` ideographic, `NU` numeric,
and so on) and an ordered list of rules (LB1–LB31). The rules say where a break is *allowed*, *forced*
(after a newline) or *prohibited*. It does not choose breaks. Unicode 17 split a new class `HH`
(unambiguous hyphen) off `BA` (from the Unicode 17.0 release notes). A 2026 UTC proposal
(L2/26-135) would add an official DFA form of the rules, because hand-written pair tables kept drifting
out of date.

**Experiment: break opportunities** (`uniseg.linebreak.line_break_units`, Unicode 16 data; `/` marks
an allowed break):

| Text | Units between break opportunities |
|---|---|
| `don't stop (now)-ok` | `don't ` / `stop ` / `(now)-` / `ok` |
| `e.g. 100 km/h, $5.00!` | `e.g. ` / `100 ` / `km/` / `h, ` / `$5.00!` |
| `東京都に行く。` | `東` / `京` / `都` / `に` / `行` / `く。` |
| `a`+NBSP+`b well-known` | `a b ` / `well-` / `known` |
| `https://ex.org/a-b?c=d` | `https://` / `ex.org/` / `a-` / `b?` / `c=d` |

Japanese may break between any two ideographs, but not before `。` (class `CL`, rule LB13). NBSP glues
(`GL`). `$5.00!` stays whole: rules keep prefix currency, numbers and closing `!` together. URLs break
after `/` and `-`, which is legal but rarely what you want, so browsers tailor it.

**Choosing breaks.** Given the opportunities and shaped widths, a *greedy* breaker fills each line
as far as it can. A *total-fit* breaker (Knuth–Plass in TeX, see [50-tex.md](50-tex.md) section 4)
chooses all breaks of a paragraph together to minimize a cost such as the sum of badness. I measured
a simplified version: dynamic programming minimizing the sum of squared slack (no stretchable glue,
no hyphenation, last line free) on HarfBuzz widths at 16 px, line width 300 px, for a 61-word paragraph:

| Breaker | Lines | Σ slack² (all but last) | Worst slack | CPU time |
|---|---|---|---|---|
| greedy | 10 | 10,427 | 76.6 px (line 4: "ligatures, combining marks,") | 0.01 ms |
| min-raggedness DP | 10 | 8,169 | 53.7 px | 0.11 ms |

The DP moves "a" and "pixels." to earlier lines so the 4th line is not short. It costs 11× more but
is still 0.1 ms per paragraph here. Browsers have `text-wrap: pretty` for a similar balancing pass
(from memory, not read here).

Line breaking and shaping depend on each other. Widths come from shaping, but a break can change
shaping (an Arabic letter at the end of a line has a different form, a ligature may cross the break
point). So engines shape the whole paragraph once, use `UNSAFE_TO_BREAK` to know where the shaped
glyphs can be cut and reused, and reshape only near breaks where the flag is set. Bidi reordering (rule
L2) happens per line, *after* breaking.

## 6. Rasterization: from Bézier outlines to coverage

A glyph is scaled from font units to pixels (`size_px / unitsPerEm`). FreeType stores the result in
26.6 fixed point (1/64 px). The outline is a set of closed contours of lines and quadratic (TrueType)
or cubic (CFF) Béziers. The filled region is decided by the *nonzero winding* rule: a point is inside
if a ray from it crosses more contours going one way than the other. That is how the hole of `o`
(drawn in the opposite direction) stays empty.

An anti-aliased rasterizer computes **coverage**: the exact fraction of each pixel square inside the
shape, 0–255. FreeType's `smooth` module (`ftgrays.c`) does this without supersampling. The top
comment says it "computes the _exact_ coverage of the outline on each pixel cell by straight segments".
The idea, from Raph Levien's LibArt:

1. **Flatten curves** into lines. `gray_render_conic` (`ftgrays.c:1014`) measures how far the curve
   bends: `ax = p0.x + p2.x − 2·p1.x`. If that is at most `ONE_PIXEL/4` it draws one line. Otherwise
   each split cuts the deviation exactly 4×, so the number of segments can be computed up front:
   `do { dx >>= 2; shift--; } while ( dx > ONE_PIXEL / 4 ); count = 0x10000U >> shift;`.
2. **Accumulate cells.** Each line walks the pixel cells it crosses (`gray_render_line`, `:737`).
   For each cell it adds two numbers to a `TCell` (`:454`): `cover`, the signed vertical extent of
   the line inside the cell, and `area`, that extent times the horizontal position, so the part of the
   cell to the right of the edge can be computed. Internal precision is `PIXEL_BITS 8` (`:332`), so
   1/256 px.
3. **Sweep.** `gray_sweep` (`:1751`) goes along each row in x order. It keeps a running sum `cover`.
   A visited cell gets `coverage = cover − cell->area`. The span between visited cells gets the
   running `cover` as a solid run (`FT_GRAY_SET`). `FT_FILL_RULE` (`:408`) scales to 8 bits and
   applies nonzero or even-odd.

Only cells the outline touches are stored, as linked lists per row, on the stack for small glyphs.
The inside of a big glyph costs nothing until the final span fill.

```mermaid
flowchart TD
    ol["outline in 26.6<br/>lines, conics, cubics"] --> dec["FT_Outline_Decompose<br/>implied on-points"]
    dec --> fl["flatten<br/>split until bend under 1/4 px"]
    fl --> cells["gray_render_line<br/>per cell: cover and area"]
    cells --> rows["cells kept per row<br/>sorted by x"]
    rows --> sweep["gray_sweep<br/>running cover sum"]
    sweep --> bm["8-bit coverage bitmap"]
```

**Experiment: my own coverage rasterizer vs FreeType.** I wrote a signed-area accumulation
rasterizer (the same family as `ftgrays` and Levien's `font-rs`). Each line segment adds signed area
into an accumulation buffer, and a prefix sum along each row turns it into coverage. Quadratics are
flattened with the same "split until the bend is ≤ 1/4 px" rule. The core:

```python
def draw_line(a, w, h, p0, p1):           # a: rows of floats, w+3 wide; y grows downward
    (x0, y0), (x1, y1) = p0, p1
    if y0 == y1: return
    d0 = 1.0
    if y0 > y1: (x0, y0), (x1, y1), d0 = (x1, y1), (x0, y0), -1.0
    dxdy = (x1 - x0) / (y1 - y0); x = x0
    for y in range(max(0, int(y0)), min(h, math.ceil(y1))):
        dy = min(y + 1, y1) - max(y, y0); xn = x + dxdy * dy; d = dy * d0
        lo, hi = min(x, xn), max(x, xn); i0, i1 = int(math.floor(lo)), int(math.ceil(hi)); row = a[y]
        if i1 <= i0 + 1:                    # inside one column: split at the mean x
            xm = 0.5 * (x + xn) - i0; row[i0] += d - d * xm; row[i0 + 1] += d * xm
        else:                               # several columns: trapezoid pieces
            s = 1.0 / (hi - lo); f0 = lo - i0; a0 = 0.5 * s * (1 - f0) ** 2
            f1 = hi - i1 + 1; am = 0.5 * s * f1 * f1; row[i0] += d * a0
            if i1 == i0 + 2: row[i0 + 1] += d * (1 - a0 - am)
            else:
                a1 = s * (1.5 - f0); row[i0 + 1] += d * (a1 - a0)
                for xi in range(i0 + 2, i1 - 1): row[xi] += d * s
                row[i1 - 1] += d * (1 - (a1 + (i1 - i0 - 3) * s) - am)
            row[i1] += d * am
        x = xn

def flatten_quad(p0, p1, p2, tol=0.25):   # same rule as gray_render_conic
    dev = max(abs(p0[0] - 2*p1[0] + p2[0]), abs(p0[1] - 2*p1[1] + p2[1])); n = 1
    while dev > tol: dev /= 4; n *= 2
    return [((1-t)**2*p0[0] + 2*(1-t)*t*p1[0] + t*t*p2[0],
             (1-t)**2*p0[1] + 2*(1-t)*t*p1[1] + t*t*p2[1]) for t in (i / n for i in range(1, n + 1))]

def rasterize(segments, w, h):
    a = [[0.0] * (w + 3) for _ in range(h)]
    for p0, p1 in segments: draw_line(a, w, h, p0, p1)
    return np.minimum(np.abs(np.cumsum(np.array(a), axis=1)[:, :w]), 1.0)  # nonzero, clamped
```

Segments come from `face.glyph.outline.decompose(...)` of the unhinted DejaVu outline, shifted by
FreeType's `bitmap_left`/`bitmap_top` so both bitmaps share a grid. SAD is the sum of absolute
differences in 0–255 units, over the whole bitmap:

| Glyph | px | Bitmap | Conics / lines | My segments | SAD vs FreeType | Mean per pixel | Max pixel diff |
|---|---|---|---|---|---|---|---|
| `a` | 12 | 7×8 | 20 / 8 | 44 | 10 | 0.18 | 1 |
| `o` | 12 | 7×8 | 16 / 0 | 32 | 14 | 0.25 | 1 |
| `g` | 12 | 7×10 | 24 / 5 | 49 | 27 | 0.39 | 4 |
| `&` | 12 | 9×10 | 28 / 7 | 47 | 20 | 0.22 | 1 |
| `@` | 12 | 12×12 | 48 / 5 | 90 | 60 | 0.42 | 11 |
| `a` | 48 | 24×28 | 20 / 8 | 80 | 84 | 0.12 | 2 |
| `@` | 48 | 42×43 | 48 / 5 | 175 | 254 | 0.14 | 4 |

So about 50 lines of Python reproduce FreeType to within 1/255 on most pixels. The remaining
differences come from FreeType's integer arithmetic (1/256 px coordinates, `area >> 9` rounding) and
from where exactly each flattening lands.

Two controls show what matters:

| `a` at 12 px, variant | Segments | SAD vs FreeType |
|---|---|---|
| no curve subdivision (tolerance 16 px: each conic → 1 line) | 28 | 444 |
| tolerance 0.25 px (FreeType's rule) | 44 | **10** |
| tolerance 0.05 px | 80 | 152 |
| tolerance 0.01 px (≈ the true curve) | 192 | 189 |
| point sampling, 1×1 per pixel (aliased) | 192 | 2176 |
| supersampling 2×2 | 192 | 1206 |
| supersampling 4×4 | 192 | 369 |
| supersampling 16×16 | 192 | 201 |

- A *finer* flattening moves *away* from FreeType. FreeType's output is the exact area of a
  1/4-px-tolerance polygon, not of the true curve. Against the true curve FreeType's own error is about
  189/56 ≈ 3.4 units (1.3%) per pixel on average, small but measurable.
- Supersampling converges slowly. 4×4 (16 samples per pixel, like 16× MSAA) is 37× further from
  FreeType than my exact-area version (369 vs 10), and 16×16 (256 samples) still differs from my
  exact-area result by 60 units. That is the case for analytic coverage.
- Time: 0.07–0.30 ms per glyph for my pure Python. FreeType does load + render of a 12 px glyph in
  about 2.7 µs through Python (section 7), roughly 50–100× faster.

## 7. Hinting, subpixel rendering and gamma

At 12 px, an em is 12 pixels, and a stem 1.3 px wide covers two columns at 65% each. That looks
grey and blurry. **Hinting** moves outline points *before* rasterization so that stems, x-height and
baseline land on pixel boundaries. FreeType has three ways to do it:

1. **TrueType bytecode** (`ttinterp.c`). The font contains programs for a small stack machine: `fpgm`
   (function definitions), `prep` (run on each size change, sets up the *control value table*
   `cvt `), and one program per glyph. `TT_RunIns` (`:6857`) is a classic fetch-decode `switch`. Before
   each opcode it checks the stack from the `Pop_Push_Count` table, and it stops a program after
   `TT_CONFIG_OPTION_MAX_RUNNABLE_OPCODES` = 1,000,000 instructions (`ftoption.h:803`). `LOOPCALL` and
   negative jumps are limited by heuristics based on the number of points and CVT entries (`:7549-7580`),
   because fonts are untrusted input. Typical glyph code: `MIRP` (move indirect relative point: set a
   distance from a reference point, rounded, with a CVT value as the target stem width) at `:5619`,
   `MDAP`, `IP` (interpolate) and `IUP` (`:6307`, interpolate untouched points between touched ones).
   FreeType's default is *interpreter v40*, "minimal" subpixel hinting like DirectWrite ClearType
   (`ftdriver.h:657`). It sets `backward_compatibility` and ignores most x-direction moves, so the
   hints only snap vertically. Fonts can opt out (`:4772-4777`, "Native ClearType fonts sign a waiver ...
   lets them program points to the grid like it's 1996"). v35 is the old full-grid Windows 98 behaviour.
2. **The auto-hinter** (`src/autofit`). It ignores the font's bytecode and works out the hints
   itself. For Latin it measures *blue zones* (heights of flat tops and bottoms of reference
   characters like `x`, `H`, `o`; `af_latin_metrics_init_blues`, `aflatin.c:311`) and standard stem
   widths (`af_latin_metrics_init_widths`, `:55`) once per font and size. Per glyph it finds
   *segments* (runs of points along nearly horizontal or vertical lines, `:1557`), links opposite
   segments into stems, groups them into *edges* (`:2154`), snaps edges to blue zones and the grid
   (`af_latin_hint_edges`, `:4220`), and interpolates every other point (`af_glyph_hints_align_strong_points`
   and `_weak_points`, `afhints.c:1414`, `:1688`). *Light* mode does this only vertically.
3. **No hinting**: the scaled outline as is. It is faithful to the design and best when glyphs are also
   positioned at fractional pixel offsets (subpixel positioning), which macOS does.

```mermaid
flowchart TD
    load["FT_Load_Glyph at 12 px"] --> q{"load flags"}
    q -- "NO_HINTING" --> raw["scaled outline only"]
    q -- "FORCE_AUTOHINT" --> af["autofit: blue zones, stems, edges<br/>LIGHT = vertical only"]
    q -- "default, TrueType font" --> tt["bytecode VM v40<br/>fpgm, prep, cvt, glyph program"]
    tt --> bc{"backward_compatibility set?"}
    bc -- "yes, most fonts" --> ysnap["x moves mostly ignored<br/>y snapped to grid"]
    bc -- "no, native ClearType font" --> full["full x and y grid fitting"]
    raw --> r["ftgrays coverage, or mono, or LCD"]
    af --> r
    ysnap --> r
    full --> r
```

**Experiment: `a` and `g` at 12 px, five ways.** ASCII ramp ` .:-=+*#%@` (each pixel is drawn
two characters wide). `ink` is the total coverage in whole pixels, `full` the number of pixels at 255:

```text
   none              light-auto        normal-auto       tt-bytecode(v40)  tt-mono           tt-v35
 7   --****++          ++%%@@%%::        --%%@@##..        ##@@@@##..          @@@@@@@@        ..**@@@@**
 6   ==::::++%%        --    --@@        ::    ****              ==%%        @@        @@      %%::    ++**
 5       ....%%..              %%..            ::%%                %%..                @@                %%
 4   ++%%####@@::      --##%%%%@@::      --%%@@@@@@        ==%%@@@@@@::        @@@@@@@@@@      ::##@@@@@@@@
 3 ..@@      %%::    ..@@..    %%::      @@::  ::@@      ..@@::    %%::      @@        @@      %%--      @@
 2 ::@@    --@@::    ..%%    --@@::      @@..  **@@      ..@@..  ==@@::      @@      @@@@      @@--  ..**@@
 1   **%%##**%%::      ++%%##++%%::      ++@@%%==@@        ++@@%%++%%::        @@@@@@  @@      ::%%@@%%==@@
 0     ....
```

| Mode (`a`, 12 px) | Bitmap | Advance | Ink (px) | Full pixels | Partial pixels |
|---|---|---|---|---|---|
| no hinting | 7×8 | 7.36 px | 19.38 | 1 | 41 |
| light auto-hint | 7×7 | 7.0 | 19.27 | 1 | 35 |
| normal auto-hint | 6×7 | 7.0 | 19.16 | 1 | 33 |
| TrueType bytecode, v40 | 7×7 | 7.0 | 20.19 | 4 | 32 |
| TrueType bytecode, mono target | 6×7 | 8.0 | 21.00 | 21 | 0 |
| TrueType bytecode, v35 | 6×7 | 8.0 | 21.48 | 5 | 33 |

- Unhinted, the bowl's bottom spills into row 0 (`....`) and the bitmap is 8 rows tall. Every hinted
  mode snaps the baseline and x-height, so the glyph is exactly 7 rows.
- Hinting rounds the advance to whole pixels: 7.36 → 7.0 (v40, auto) or 8.0 (v35, mono). Over a line of
  text that rounding adds up, which is why hinted layout and unhinted layout differ in line width.
- v40 changes only the vertical. Its columns look like the unhinted ones, but the rows are sharp
  (`@@` along the top). v35 and mono move points horizontally too: stems become 1 px wide solid
  columns, as in Windows 98.
- For `g` the results agree: no hinting advance 7.625 px, all hinted modes 8.0, and mono gives 31 solid
  pixels and no grey.

**Experiment: cost per glyph.** Load + render of 94 ASCII glyphs at 12 px, median of 5 interleaved
rounds, through freetype-py (FreeType 2.13.2):

| Mode | `FT_Load_Glyph` | load + `FT_Render_Glyph` |
|---|---|---|
| no hinting | 0.8 µs | 2.7 µs |
| light auto-hint | 2.3 µs | 4.4 µs |
| normal auto-hint | 2.9 µs | 4.6 µs |
| TrueType bytecode v40 | 2.6 µs | 3.6 µs |
| TrueType mono | 2.3 µs | 5.6 µs (includes my bit-unpacking in Python) |
| no hinting at 48 px / 200 px | — | 4.2 µs / 10.9 µs |

Hinting roughly triples load time (0.8 → 2.3–2.9 µs). Running a bytecode program is as fast as
the auto-hinter's analysis. The auto-hinter also caches per-size metrics, so the first glyph at a new
size costs more (not measured separately). Rendering grows only about 4× from 12 px to 200 px (≈ 280×
more pixels), because `ftgrays` stores only edge cells and fills interior spans in runs.

### Subpixel (LCD) rendering

An LCD pixel is three vertical stripes, R, G and B. Rendering at 3× horizontal resolution and sending
each third to one stripe triples horizontal resolution, at the cost of colour fringes. A 5-tap FIR
filter reduces them (`default_weights = { 0x08, 0x4d, 0x56, 0x4d, 0x08 }`, `ftlcdfil.c:74`). FreeType
has two implementations. "ClearType-style" (`FT_CONFIG_OPTION_SUBPIXEL_RENDERING`) renders 3× wide and
filters. **Harmony**, the default build, renders the outline three times, shifted by the subpixel
geometry: `sub[0].x = -21; sub[2].x = 21` in 26.6 units, i.e. ±1/3 px (`ftsmooth.c:98-103`).

The freetype-py wheel uses Harmony. `FT_Library_SetLcdFilter` returned error 7
(`Unimplemented_Feature`, `fterrdef.h:73`), and all three filter settings gave the same bitmap. For `a`
at 12 px, `FT_RENDER_MODE_LCD` gives 21 subpixels × 7 rows. The middle row as RGB:
`(0,0,11) (52,105,159) (194,218,233) (242,249,254) (255,255,255) (255,255,236) (148,64,0)`. The left
edge is bluer and the right edge redder, by up to 152 levels between channels and 70 on average over
inked pixels. These are the colour fringes, made sharp on purpose: they put the edge one third of a
pixel more precisely. LCD rendering does not work with rotated text, transparency or OLED panels with
other subpixel layouts, and it needs per-channel blending. That is why phones and macOS (since 10.14,
from memory) use greyscale only.

### Gamma

Coverage is an *area*: 50% coverage should emit half the light. But 8-bit screen values are sRGB
encoded, not linear: byte 128 is about 21% of white, not 50%. A naive blender writes
`out = bg·(1−c) + fg·c` directly on sRGB bytes. For black text on white this makes every edge pixel
darker than it should be, so text looks heavier. White on black looks thinner.

**Experiment: the unhinted 12 px `a`** (41 partial pixels), converting with the sRGB transfer function:

| Coverage | Naive sRGB byte | Its real luminance | Correct luminance | Correct sRGB byte |
|---|---|---|---|---|
| 0.25 | 191 | 0.523 | 0.750 | 225 |
| 0.50 | 128 | 0.214 | 0.500 | 188 |
| 0.75 | 64 | 0.051 | 0.250 | 137 |

| Whole glyph | Naive blending | Linear blending | Ratio |
|---|---|---|---|
| black on white: light removed | 26.17 px | 19.38 px | **1.35×** heavier |
| white on black: light emitted | 12.65 px | 19.38 px | **0.65×** lighter |

So the same coverage bitmap is 35% bolder on white and 35% thinner on black. This is why dark-mode text
looks thinner, and why renderers apply a "gamma" or contrast tweak to coverage. Skia and DirectWrite
do so (from docs and memory; Skia not read here). FreeType only produces coverage. Correct blending is
the caller's job.

## 8. Text on the GPU: atlases, distance fields, and curves

A GPU draws triangles and samples textures. There are three ways to draw text with it:

1. **Glyph atlas.** Rasterize each (glyph, size, subpixel offset) once on the CPU with FreeType, pack
   the bitmaps into one texture, and draw each glyph as a textured quad. Most terminals do this
   ([56-terminals-ptys-shells.md](56-terminals-ptys-shells.md) section 7, Alacritty's row-packed
   atlas), and so do browsers (Skia's glyph cache, from memory). It gives the best small-size quality,
   because hinting and exact coverage happen on the CPU. But each size is a new set of bitmaps, and
   scaling a bitmap blurs.
2. **Signed distance field (SDF).** Store, per texel, the signed distance to the nearest outline edge
   (Valve, Green 2007, from memory). Bilinear filtering of a *distance* is close to the true distance,
   so the shader can threshold at 0 with a 1-pixel ramp at any scale. Sharp corners round off because
   one distance cannot represent two edges. **MSDF** (Chlumský 2015) stores three channels, one per
   edge colour, and takes their median to keep corners. FreeType has a single-channel SDF renderer
   (`src/sdf/ftsdf.c`, "The basic idea ... is taken from Viktor Chlumsky's research paper ... this
   implementation only generates single-channel SDF", `:43-45`). Output is 8-bit: 128 is the edge,
   values above are inside (`map_fixed_to_sdf`, `ftsdfcommon.c:47`), and the *spread* (default 8,
   range 2–32, `ftsdfcommon.h:46-50`) sets how many pixels the field reaches.
3. **Curves on the GPU.** Send the Bézier curves themselves and compute coverage per pixel in the
   fragment shader. **Slug** (Lengyel, JCGT 2017) casts horizontal and vertical rays from each pixel,
   solves the quadratic for each curve in the glyph's bands, and computes a winding number and
   fractional coverage. Its root-classification trick avoids cracks and double counts where curves
   meet. Per the 2026 blog post, that core is unchanged since 2017, and on 2026-03-17 the patent
   (granted 2019) was dedicated to the public domain. I did not run Slug. This is from the blog post and
   my memory of the paper. Other GPU approaches include GLyphy (Behdad, SDF from arcs) and the compute
   rasterizers in Vello/Pathfinder (from *State of Text Rendering 2024*).

**Experiment: ASCII atlas at 16 px.** I rendered the 95 printable ASCII glyphs of DejaVu Sans, sorted
by height, and packed them on shelves with 1 px padding, choosing the smallest power-of-two texture.
Then I did the same for FreeType SDFs (`FT_RENDER_MODE_SDF`, setting `spread` with
`FT_Property_Set(lib, "sdf", "spread", ...)`):

| Atlas (R8, one byte per texel) | Glyph texels | Texture | Bytes | Fill | Render time per glyph |
|---|---|---|---|---|---|
| coverage bitmap | 9,010 | 64×256 | 16,384 | 55% | 15 µs |
| SDF, spread 2 | 17,966 | 64×512 | 32,768 | 55% | 243 µs |
| SDF, spread 4 | 29,930 | 64×1024 | 65,536 | 46% | 597–709 µs |
| SDF, spread 8 (default) | 62,882 | 64×2048 | 131,072 | 48% | 2,036 µs |

An SDF glyph is padded by `spread` texels on each side, so at 16 px the atlas is 2–8× bigger. And
FreeType's outline-to-SDF is 16–135× slower than coverage, because for every texel near the outline it
finds the nearest point on each curve (Newton iterations, `ftsdf.c:1439`; Newton is the default per the comment at `:126-131`). That is fine for an atlas
built once. (The bitmap-to-SDF renderer `bsdf` is the faster path; not measured.)

**Experiment: scale 16 px glyphs to 64 px.** The reference is FreeType's own 64 px coverage. For each
64 px pixel centre I sampled the 16 px bitmap (nearest or bilinear) or the 16 px SDF (bilinear
distance in source pixels, ×4, then `clamp(0.5 + d, 0, 1)`). MAE is the mean absolute error in
coverage (0..1) over the bitmap. Six glyphs: `a R g & @ W`, spread 4:

| Method | MAE | Pixels on the wrong side of 50% | Pixels off by > 0.25 |
|---|---|---|---|
| bitmap, nearest (blocky) | 0.155 | 1,640 | 3,311 |
| bitmap, bilinear (blurry) | 0.182 | 667 | 4,235 |
| SDF, bilinear distance | **0.040** | 420 | 688 |

Per glyph, the SDF MAE was 0.025 (`R`) to 0.057 (`a`), and bilinear bitmap was 0.159–0.222. Spread 2
and 8 gave the same SDF quality (0.040, 0.041): only the distance close to the edge matters for this
test. Spread matters for effects such as outlines and glows. Controls: at 1:1 scale both bitmap
methods have error 0 and the SDF still has 0.016–0.018. That is the SDF's own floor: its edge ramp
is not exact area coverage, and corners are rounded. At 32 → 64 px, the SDF error falls to
0.007–0.009 while bilinear bitmap stays at 0.09–0.11.

```mermaid
xychart-beta
    title "16 px source drawn at 64 px"
    x-axis ["bitmap nearest", "bitmap bilinear", "SDF spread 4"]
    y-axis "mean abs error (0..1)" 0 --> 0.2
    bar [0.155, 0.182, 0.040]
```

The trade-off: an SDF atlas costs 4× the texture and about 40× the build time of a coverage atlas,
but one 16 px SDF serves every size with 4–5× less error than a stretched bitmap. At small sizes a
hinted coverage bitmap is still sharper (error 0 vs 0.017 at 1:1). That is why many engines use
coverage atlases for UI text and SDF or curves for text in 3D scenes or under zoom.

## Things that make text rendering special

- **Four different "lengths" for one string.** One family emoji is 1 grapheme, 7 code points, 11
  UTF-16 units and 25 UTF-8 bytes. Every layer (editor, JS, LSP, shaper, terminal) picks one, and
  the bugs live in the conversions.
- **The font is a program.** GSUB/GPOS are a small rule language, TrueType hints are a bytecode VM
  with a million-instruction limit, and variable fonts are 89% delta tables (Roboto Flex). A renderer
  executes untrusted code from every font it opens.
- **Shaping is per script and must be cached.** One Arabic word goes through a 7-state joining
  machine and seven pause-separated GSUB stages. Devanagari reorders a vowel sign over a conjunct and
  costs 7× Latin per character (237 vs 32 ns). Clusters keep the link back to the text.
- **Exact area, not samples.** FreeType's `ftgrays` computes exact coverage of a 1/4-px-flattened
  outline from per-cell `cover`/`area` sums. Fifty lines of Python reproduce it to 10/255 summed over
  a whole 12 px glyph, while 16-sample supersampling is 37× further off.
- **Pixels are not linear.** The same coverage bitmap is 35% heavier on white and 35% lighter on black
  unless blended in linear light. Hinting snaps rows and rounds advances (7.36 → 7.0 px). LCD rendering
  triples horizontal resolution and adds colour fringes.
- **Three GPU strategies with clear trade-offs.** A 16 KB coverage atlas for ASCII at one size, a
  64 KB SDF that scales 4× with 4.5× less error, or curves in the shader (Slug, now patent-free).

## Where to start reading

1. Behdad Esfahbod, *State of Text Rendering* (2009) and *2024* (behdad.org/text2024) for the map of the
   stack and who uses what.
2. `harfbuzz/src/hb-ot-shape.cc`: `hb_ot_shape_internal` (`:1171`), then `hb_set_unicode_props`
   (`:471`), `hb_ot_substitute_default` (`:882`), `hb_ot_position_plan` (`:1029`). Run
   `hb-shape --show-flags --cluster-level=1 font.ttf 'office'` (or uharfbuzz) next to it.
3. `harfbuzz/src/OT/Layout/GSUB/Ligature.hh` (`apply`, `:105`) and `hb-ot-layout-gsubgpos.hh`
   (`ligate_input`, `:2081`), then `hb-buffer.cc` `merge_clusters_impl` (`:569`) and the cluster-level
   comment in `hb-buffer.h:418-460`.
4. `harfbuzz/src/hb-ot-shaper-arabic.cc`: `arabic_state_table` (`:136`), `arabic_joining` (`:302`),
   `collect_features_arabic` (`:187`). Then `hb-ot-shaper-indic.cc`: `indic_features` (`:170`),
   `initial_reordering_consonant_syllable` (`:463`), `final_reordering_syllable_indic` (`:999`).
5. The OpenType spec chapters for `cmap`, `glyf`, `hmtx`, `GSUB` (lookup type 4), `GPOS` (types 2 and 4),
   `fvar`/`gvar`. Dump a real font with `ttx -l font.ttf` and `ttx -t GSUB font.ttf` as you read.
6. `freetype/src/smooth/ftgrays.c`: the top comment, `TCell` (`:454`), `gray_render_conic` (`:1014`),
   `gray_render_line` (`:737`), `gray_sweep` (`:1751`). `src/base/ftoutln.c` `FT_Outline_Decompose`
   (`:43`) for implied on-curve points.
7. `freetype/src/truetype/ttinterp.c`: `TT_RunIns` (`:6857`), `Ins_MIRP` (`:5619`), `Ins_IUP`
   (`:6307`), and the `backward_compatibility` comment (`:4770`). Read with `include/freetype/ftdriver.h`
   (interpreter versions, `:640-760`). Then `src/autofit/aflatin.c` `af_latin_hints_apply` (`:4843`).
8. Unicode UAX #29 (graphemes), UAX #15 (normalization), UAX #9 (bidi, rules W1–L4), UAX #14 (line
   breaking, rules LB1–LB31). Then [50-tex.md](50-tex.md) section 4 for how TeX chooses among the
   break opportunities.
9. `freetype/src/sdf/ftsdf.c` (top comment, `:30-110`) and Chlumský's msdfgen for distance fields.
   Lengyel's JCGT 2017 paper and *A Decade of Slug* for curve rendering in shaders.
10. Try it:
    ```bash
    python3 -m venv v && v/bin/pip install uharfbuzz freetype-py fonttools
    v/bin/python -c "import uharfbuzz as hb; f=hb.Font(hb.Face(hb.Blob.from_file_path(
      '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf'))); b=hb.Buffer(); b.add_str('office');
      b.guess_segment_properties(); hb.shape(f,b,{}); print([(i.codepoint,i.cluster) for i in b.glyph_infos])"
    ```

---

[← 73. Sandboxes](73-sandboxes.md) · [Index](README.md) · [75. Image formats →](75-image-formats.md)

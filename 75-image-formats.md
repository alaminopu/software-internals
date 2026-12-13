# Still image formats: how JPEG, PNG, WebP, AVIF and JPEG XL turn pixels into bytes

Sources read (shallow or blobless sparse clones, all fetched 2026-11-04):
`libjpeg-turbo/libjpeg-turbo` at `0103036` (2026-11-03): `src/jcparam.c`, `jccolor.c`, `jcsample.c`,
`jfdctint.c`, `jcdctmgr.c`, `jchuff.c`, `jdhuff.c`/`jdhuff.h`, `jutils.c`, `simd/jsimd.c`,
`simd/x86_64/jidctint-avx2.asm`. `pnggroup/libpng` at `a70313d` (2026-10-28): `pngwutil.c`
(filter selection), `pngrutil.c` (unfiltering), `pngpread.c`. `webmproject/libwebp` at `46b6884`
(2026-11-03): `src/enc/{quant_enc,vp8l_enc,backward_references_enc}.c`, `src/dec/{vp8_dec,tree_dec,quant_dec,common_dec}.*`,
`src/dsp/{enc,dec,lossless}.c`, `src/utils/color_cache_utils.h`. `libjxl/libjxl` at `feb17e3` (2026-11-04), outline only:
`lib/jxl/ac_strategy.h`, `encode.cc`, `enc_patch_dictionary.cc`, `modular/options.h`,
`jpeg/jpeg_data.h`. `mozilla/mozjpeg` at `0826579` (2025-06-23): `jcparam.c`.
Specs: ITU-T T.81 (JPEG, 1992), W3C PNG Specification Third Edition (Recommendation, 24 June 2025),
RFC 9649 (WebP, 2024), the AV1 bitstream spec and AOM's AVIF spec (HEIF, ISO/IEC 23008-12),
ISO/IEC 18181-1:2024 (JPEG XL core, edition 2), IEC 61966-2-1 (sRGB), SMPTE ST 2084 (PQ). I used the
specs for concepts and constants, not as line-by-line references.
Binaries run, all from Debian bookworm unless noted: **libjpeg-turbo 2.1.5** (`cjpeg`/`djpeg`),
**mozjpeg 5.0.0** (built by me from `0826579`, static `cjpeg`, `make -j1`), **cwebp/dwebp 1.2.4**,
**avifenc/avifdec 0.11.1** (aom 3.6.0 encoder, dav1d 1.0.0 decoder), **cjxl/djxl 0.7.0**,
optipng 0.7.7, pngcrush 1.8.13, zopflipng 1.0.3, ImageMagick 7.1.2, ffmpeg 5.1.9 (unused in the end),
Python 3.11 with numpy 2.4.6 and Pillow 13.0. **The source trees are newer than the binaries**:
libjpeg-turbo source is 3.x (it moved into `src/`), libjxl source is ~0.12 vs a 0.7 binary, libwebp
source is ~1.6 vs a 1.2.4 binary. I point this out where it matters. I wrote these tools myself: a JPEG marker
parser and baseline Huffman decoder (`jpg.py`, 150 lines), a hand JPEG encoder in numpy, a PNG
chunk/filter analyser, an ISO-BMFF box dumper, and an SSIM in numpy. Corpus: Kodak `kodim03`, `kodim05`,
`kodim23` (768×512, freely distributed), an 800×600 terminal screenshot that I rendered with headless
Chrome, and a 768×512 synthetic gradient. Machine: a test VM, 1 vCPU (Xeon @ 2.6 GHz, Ice Lake class,
AVX2 + AVX-512), 2 GB RAM shared with other workloads. Timings are `perf stat` task-clock CPU time
(best and median of N, single thread), and they are noisy.

## What it is

A photo straight off a sensor is a grid of numbers: 3 bytes per pixel, so 1.2 MB for a 768×512
image. Every image format is a recipe for storing that grid in fewer bytes. There are two families:

- **Lossless** formats (PNG, WebP lossless, JPEG XL modular mode) store the exact pixels. They
  *predict* each pixel from its neighbours and store only the small leftover error, then squeeze
  those errors with a general-purpose compressor (DEFLATE, LZ77 + Huffman, or ANS; see
  [62-compression.md](62-compression.md)).
- **Lossy** formats (JPEG, WebP lossy, AVIF, JPEG XL VarDCT) throw away what the eye will not miss.
  They change the colour space so brightness and colour are separate. They often halve the colour
  resolution. They cut the image into blocks and apply a **transform** (the DCT, a cousin of the
  Fourier transform) that turns pixels into "how much of each spatial frequency". Then they
  **quantize**: divide by a step size and round, so fine detail becomes zero. The zeros and small
  numbers are then entropy coded. Video codecs do exactly this for their key frames (see
  [51-ffmpeg-video.md](51-ffmpeg-video.md)). WebP lossy *is* a VP8 key frame, and AVIF *is* an AV1 key frame.

Analogy: lossless coding is like writing down "same as the pixel above, plus 2". Lossy coding is like
describing a block as "mostly mid-grey, a soft gradient to the right, a bit of texture". Then you round
the description so it fits on a postcard.

| Format | Year | Lossy core | Lossless core | Entropy coder | Container |
|---|---|---|---|---|---|
| JPEG (T.81) | 1992 | 8×8 DCT, fixed quant tables | (rarely used lossless mode) | Huffman (or arithmetic) | markers (FF xx) |
| PNG | 1996 | none | 5 per-row filters | DEFLATE (LZ77 + Huffman) | chunks with CRC |
| WebP | 2010/2012 | VP8 intra: 4×4 DCT/WHT, 16×16 and 4×4 prediction | VP8L: transforms + LZ77 + colour cache | boolean arithmetic (lossy), Huffman (lossless) | RIFF |
| AVIF | 2019 | AV1 intra: 4×4..64×64 DCT/ADST, many predictors | AV1 lossless (WHT) | multi-symbol arithmetic | HEIF / ISO-BMFF boxes |
| JPEG XL | 2021-22 | VarDCT: 2×2..256×256 DCTs in XYB | modular: MA-tree predictors | ANS or Huffman, with LZ77 | naked codestream or boxes |

```mermaid
flowchart TD
    px["RGB pixels"] --> cs["colour transform<br/>YCbCr, YUV or XYB"]
    cs --> sub["chroma subsampling<br/>4:2:0 in JPEG and WebP"]
    sub --> pred["prediction from neighbours<br/>WebP, AVIF, JXL"]
    pred --> tx["block transform<br/>DCT 8x8 in JPEG, 4x4 in VP8,<br/>up to 64x64 AV1, 256x256 JXL"]
    tx --> q["quantize<br/>divide and round"]
    q --> ec["entropy code<br/>Huffman, arithmetic, ANS"]
    px --> lp["lossless predictor<br/>PNG filters, VP8L, JXL modular"]
    lp --> lz["LZ77 matches plus entropy code<br/>DEFLATE, VP8L, JXL"]
    ec --> box["container<br/>markers, chunks, RIFF, ISO-BMFF"]
    lz --> box
```

## 1. JPEG, step by step: YCbCr, 4:2:0, the 8×8 DCT, and quantization

**Colour conversion.** The eye is much sharper for brightness than for colour. So JPEG first turns RGB
into **Y** (luma, a weighted brightness) and two colour-difference channels **Cb** and **Cr**. The
formula is in the comment at `jccolor.c:46-48`:

```
 *      Y  =  0.29900 * R + 0.58700 * G + 0.11400 * B
 *      Cb = -0.16874 * R - 0.33126 * G + 0.50000 * B  + _CENTERJSAMPLE
 *      Cr =  0.50000 * R - 0.41869 * G - 0.08131 * B  + _CENTERJSAMPLE
```

The code does this with 16-bit fixed-point lookup tables (`SCALEBITS 16`, `FIX(x)` at `:70-73`,
`rgb_ycc_tab` built at `:228`), not with floats.

**Chroma subsampling.** "4:2:0" keeps Y at full size and stores Cb and Cr at half width and half height.
That is ¼ of the colour samples, so the image has 1.5 samples per pixel instead of 3. libjpeg's
`h2v2_downsample` (`jcsample.c:265`) averages each 2×2 square: `(a+b+c+d+bias)>>2`, with `bias`
alternating 1,2,1,2 so the rounding does not always go the same way.

**The DCT.** Each 8×8 block of samples (minus 128) is rewritten as a weighted sum of 64 cosine
patterns. Coefficient (0,0) is the block average, the **DC** coefficient. The other 63 are **AC**
coefficients: (0,1) is "left half brighter than right half", and (7,7) is a fine checkerboard. Smooth
image areas put almost all their energy in the top-left corner. libjpeg-turbo's default `-dct int`
is `jpeg_fdct_islow` (`jfdctint.c`). It is the Loeffler-Ligtenberg-Moschytz factorisation, in the variant with
12 multiplies and 32 adds per 8-point 1-D DCT (`jfdctint.c:19-23`), in 13-bit fixed point (`CONST_BITS 13`, `PASS1_BITS 2`,
`:81-82`). It does rows first (`:152`), then columns (`:216`).

**Quantization.** Each coefficient is divided by its entry in a 64-entry **quantization table**
and rounded. The tables are the only place where JPEG loses information, apart from chroma
subsampling and rounding. The "quality" number 1-100 is not part of the format at all. It is a libjpeg
convention for scaling the example tables in T.81 Annex K (`jcparam.c:75-95`):

```c
  if (quality < 50)
    quality = 5000 / quality;          // jcparam.c:148-151 jpeg_quality_scaling
  else
    quality = 200 - quality * 2;
  ...
    temp = ((long)basic_table[i] * scale_factor + 50L) / 100L;   // :56 jpeg_add_quant_table
    if (temp <= 0L) temp = 1L;
    if (force_baseline && temp > 255L) temp = 255L;
```

So quality 50 is the Annex K table as printed, quality 75 halves it, and quality 100 makes every
entry 1. The encoder never divides at run time. `start_pass_fdctmgr` precomputes a reciprocal, a rounding
correction and a shift for each entry (`compute_reciprocal`, `jcdctmgr.c:165`). `quantize()` (`:417`)
is then a multiply and a shift, which SIMD can do 16 at a time (`jsimd_set_quantize`, `:733`).

```mermaid
flowchart TD
    rgb["RGB rows"] -- "jccolor.c rgb_ycc_convert<br/>fixed-point tables" --> ycc["Y, Cb, Cr planes"]
    ycc -- "jcsample.c h2v2_downsample<br/>2x2 average" --> s420["Y full size, Cb and Cr quarter size"]
    s420 -- "convsamp: minus 128" --> blk["8x8 blocks"]
    blk -- "jfdctint.c jpeg_fdct_islow<br/>or AVX2 jsimd_fdct_islow" --> dct["64 DCT coefficients"]
    dct -- "jcdctmgr.c quantize<br/>multiply by reciprocal" --> qz["quantized integers<br/>mostly zero"]
    qz -- "jchuff.c encode_one_block<br/>zigzag, run and size, Huffman" --> bits["entropy-coded segment"]
```

**Experiment: one block by hand, compared with cjpeg.** `hand.py` takes `kodim23` (the parrots),
converts it with the formulas above, does 4:2:0 with libjpeg's alternating bias, and computes a float
DCT with the T.81 formula (`F = C · (block−128) · Cᵀ`). It quantizes with the Annex K tables scaled for
quality 50 and 90. Then it runs `cjpeg -dct int -quality Q` on the same pixels and decodes every
quantized coefficient from the file with my own Huffman decoder. Block (row 20, column 50), from the
parrot's head:

```
luma pixels                         float DCT (rounded)
[103 126 126 112 102  95  92  89]   [-256  84   7 -11 -20 -14  -9  -2]
[107 118 118 109 101  96  88  91]   [  45 -12 -20 -11  -4  -6  -1  -1]
[100 118 107 100  98  95  89  89]   [   7  11  -4  -7   3   3   7  -2]
[105 118  93  86  89  88  89  84]   [  12   4 -12 -10  -5   6   1   6]
[103 114  98  88  90  84  87  81]   [  -9   2  13   6  -2  -6  -7  -1]
[105 115 114  96  87  84  86  76]   [  -2  -3  -2   0   0   2  -1   0]
[107 103 101  93  83  80  78  76]   [   5   3  -1  -3  -7  -2  -2   0]
[115 115  91  79  74  76  73  75]   [  -2  -5  -4  -1   3  -1   0   0]
```

| | quality 50 | quality 90 |
|---|---|---|
| luma table, first row | 16 11 10 16 24 40 51 61 | 3 2 2 3 5 8 10 12 |
| block in zigzag order | `-16 8 4 0 -1 1 -1 -1 1 1 0 0 0 -1 -1 0 0 0 -1 EOB` | `-85 42 22 2 -6 4 -4 -7 4 4 -2 1 -1 -3 -4 -2 -1 -1 -3 0 0 0 0 2 -2 0 0 -1 0 0 0 0 1 EOB` |
| zeros in this block | 52 / 64 | 41 / 64 |
| zero coefficients, whole image | 92.0 % of Y, 96.6 % of Cb | 78.1 % of Y, 92.3 % of Cb |
| PSNR of this block after decode | 34.34 dB | 38.96 dB |
| PSNR of whole Y plane: my numpy codec / `djpeg` | 37.77 / 37.77 dB | 43.34 / 43.34 dB |
| file size from `cjpeg` | 27,754 B (0.56 bits/pixel) | 77,329 B (1.57 bpp) |
| my tables == the tables in cjpeg's DQT | yes, both | yes, both |
| Y coefficients where my float DCT ≠ cjpeg's integer DCT | 220 of 393,216 (3.5 % of blocks) | 2,626 (35 % of blocks) |
| largest difference | 1 | 1 |

At quality 50 my block matches cjpeg's exactly. At quality 90 one coefficient differs, (2,6): my
float DCT gives 6.953, and the step is 14, so 6.953/14 = **0.4967**. That rounds to 0, but the 13-bit
integer DCT landed at or above 0.5 and stored 1. Every mismatch I saw was this kind of near-tie, off by
one. They are more common at high quality because the steps are smaller. Decoding cjpeg's coefficients
with my float IDCT gives pixels within ±1 of `djpeg -dct int`.

**Experiment: what 4:2:0 buys** (`cjpeg -quality 75 -optimize -sample ...`, kodim23):

| sampling | bytes | PSNR Y | PSNR Cb | PSNR Cr |
|---|---|---|---|---|
| 1×1 (4:4:4) | 52,482 | 40.07 | 46.33 | 46.02 |
| 2×1 (4:2:2) | 45,897 | 40.06 | 44.57 | 44.19 |
| 2×2 (4:2:0, default) | 40,958 | 40.00 | 42.95 | 42.74 |

4:2:0 is 22 % smaller than 4:4:4. Luma is unchanged, and the colour error that it adds is still smaller
than the luma error.

## 2. JPEG entropy coding and the file: zigzag, run/size, Huffman, markers, progressive

**Zigzag and run/size symbols.** The 63 AC coefficients are read in **zigzag** order (`jpeg_natural_order`,
`jutils.c:59`), from low to high frequency, so the zeros collect at the end. In baseline JPEG the DC
value is coded as the difference from the previous block's DC. Each non-zero AC is one Huffman symbol
`RRRRSSSS`: R = number of zeros before it (0-15) and S = how many bits its magnitude needs. The
magnitude bits follow the symbol. Two special symbols exist: `0xF0` (ZRL, 16 zeros) and `0x00`
(**EOB**, "the rest are zero"). In libjpeg-turbo the loop is unrolled 63 times, one `kloop(k)` per zigzag
position (`jchuff.c:595-631`):

```c
#define kloop(jpeg_natural_order_of_k) { \
  if ((temp = block[jpeg_natural_order_of_k]) == 0) { \
    r += 16; \                                     /* run kept pre-shifted into the R nibble */
  } else { \
    nbits = temp >> (CHAR_BIT * sizeof(int) - 1); temp += nbits; nbits ^= temp; \
    nbits = JPEG_NBITS_NONZERO(nbits); \
    while (r >= 16 * 16) { r -= 16 * 16; PUT_BITS(actbl->ehufco[0xf0], actbl->ehufsi[0xf0]) } \
    r += nbits; \
    PUT_CODE(actbl->ehufco[r], actbl->ehufsi[r]) \
    r = 0; \
  } }
```

Because `0xFF` starts a marker, a `0xFF` byte inside the coded data must be written as `FF 00`
("byte stuffing", `jchuff.c:339-347`). The default Huffman tables are the T.81 Annex K examples
(`jstdhuff.c`). `-optimize` runs a counting pass first (`htest_one_block`, `:795`) and then builds
tables from the real counts (`jpeg_gen_optimal_table`, `:930`).

**Experiment: the markers of a real file.** My parser on `cjpeg -quality 75 kodim23` (41,907 B):

```
 offset  marker  contents
      0  FFD8 SOI
      2  FFE0 APP0  JFIF
     20  FFDB DQT   67 B, 1 table (luma)
     89  FFDB DQT   67 B, 1 table (chroma)
    158  FFC0 SOF0  768x512, 3 comps id1:2x2,q0 id2:1x1,q1 id3:1x1,q1
    177  FFC4 DHT   31 B   (DC luma: 12 symbols)
    210  FFC4 DHT   181 B  (AC luma: 162 symbols)
    393  FFC4 DHT   31 B
    426  FFC4 DHT   181 B
    609  FFDA SOS   header 12 B, entropy-coded data 41282 B
  41905  FFD9 EOI
```

The headers take 609 bytes, and 98.5 % of the file is entropy-coded data. "Y is 2×2, Cb and Cr are 1×1"
in SOF0 is how 4:2:0 is signalled. One **MCU** (minimum coded unit) is then 4 Y blocks + 1 Cb + 1 Cr.
`-optimize` (custom Huffman tables) made it **40,958 B (−2.3 %)**. Here are the quantization tables
read back from the DQT segments (luma; chroma is the same scaling of the Annex K chroma table, whose
entries away from the top-left are all 99 at quality 50):

| q | luma row 0 | luma row 7 | chroma row 0 | chroma beyond top-left |
|---|---|---|---|---|
| 50 | 16 11 10 16 24 40 51 61 | 72 92 95 98 112 100 103 99 | 17 18 24 47 99 99 99 99 | 99 |
| 75 | 8 6 5 8 12 20 26 31 | 36 46 48 49 56 50 52 50 | 9 9 12 24 50 50 50 50 | 50 |
| 95 | 2 1 1 2 2 4 5 6 | 7 9 10 10 11 10 10 10 | 2 2 2 5 10 10 10 10 | 10 |

**Decoding the Huffman codes fast.** `jdhuff.c` builds a 256-entry `lookup` table indexed by the next
8 bits (`HUFF_LOOKAHEAD 8`, `jdhuff.h:25`; table built at `jdhuff.c:232-242`). Each entry stores
`(code length << 8) | symbol`, so most symbols are decoded with one table load. Only codes longer than
8 bits fall back to `jpeg_huff_decode`. `decode_mcu` (`:770`) uses `decode_mcu_fast` (`:663`) when at
least 512 bytes per block remain in the buffer, so no bounds checks are needed inside an MCU.

**Progressive mode** (SOF2) sends the same coefficients in several **scans**. Each scan is a band of
zigzag positions (Ss..Se) and/or a range of bits (successive approximation: Ah/Al = bit position before
and after). The decoder can show a blurry image after the first scan. `jpeg_simple_progression`
(`jcparam.c:477`) defines libjpeg's 10-scan script. Progressive files always get optimized Huffman
tables.

**Experiment: decode a progressive file after each scan.** I cut `cjpeg -progressive -quality 75`
(41,006 B) after scan k, appended EOI, decoded it with `djpeg`, and measured the RGB PSNR against the original:

| after scan | components | Ss-Se | Ah/Al | bytes so far | PSNR |
|---|---|---|---|---|---|
| 1 | Y Cb Cr | 0-0 (DC) | 0/1 | 5,423 (13 %) | 25.49 dB |
| 2 | Y | 1-5 | 0/2 | 10,165 (25 %) | 27.79 |
| 3 | Cr | 1-63 | 0/1 | 11,191 (27 %) | 28.30 |
| 4 | Cb | 1-63 | 0/1 | 12,210 (30 %) | 29.14 |
| 5 | Y | 6-63 | 0/2 | 14,623 (36 %) | 32.43 |
| 6 | Y | 1-63 | 2/1 | 22,046 (54 %) | 34.05 |
| 7 | Y Cb Cr | 0-0 | 1/0 | 23,216 (57 %) | 34.40 |
| 8 | Cr | 1-63 | 1/0 | 24,618 (60 %) | 34.77 |
| 9 | Cb | 1-63 | 1/0 | 26,072 (64 %) | 35.32 |
| 10 | Y | 1-63 | 1/0 | 41,004 (100 %) | 37.12 |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1f4e9e"}}}}%%
xychart-beta
    title "Progressive JPEG: PSNR after each scan"
    x-axis "scan (cumulative % of file)" ["1 13%", "2 25%", "3 27%", "4 30%", "5 36%", "6 54%", "7 57%", "8 60%", "9 64%", "10 100%"]
    y-axis "PSNR dB" 24 --> 38
    line [25.49, 27.79, 28.30, 29.14, 32.43, 34.05, 34.40, 34.77, 35.32, 37.12]
```

The last scan, the lowest bit of every luma AC coefficient, is 36 % of the file and adds 1.8 dB. The
progressive file is also 2.1 % smaller than the baseline one (41,006 vs 41,907 B). That gain is
almost all from the optimized Huffman tables: baseline with `-optimize` was 40,958 B.

## 3. Decoding fast: libjpeg-turbo's SIMD, and what mozjpeg and jpegli change

libjpeg-turbo is the IJG libjpeg API with hand-written SIMD for colour conversion, (up/down)sampling,
DCT/IDCT, quantization and Huffman encoding. `init_simd` (`simd/jsimd.c:55`) asks the CPU what it has
(`jpeg_simd_cpu_support`). Environment variables can lower that: `JSIMD_FORCESSE2`, `JSIMD_FORCENONE`
(`:75-95`). Each `jsimd_set_*` function installs a function pointer. `jsimd_set_idct_islow` (`:1152`)
picks `jsimd_idct_islow_avx2`, then SSE2, then falls back to C. The AVX2 IDCT
(`simd/x86_64/jidctint-avx2.asm`, 426 lines) is the same LL&M algorithm with the same 13-bit
constants (`F_0_541 equ 4433`), so its output is bit-exact with the C code. Huffman *decoding*
has no SIMD path: it is a serial chain where each code's length decides where the next one starts.

```mermaid
flowchart TD
    f["JPEG bytes"] --> h["Huffman decode<br/>jdhuff.c decode_mcu_fast<br/>scalar, 8-bit lookahead"]
    h --> dq["dequantize + IDCT<br/>jsimd_idct_islow_avx2<br/>8 rows per register"]
    dq --> up["chroma upsample<br/>jdsample, AVX2 h2v2 fancy"]
    up --> cc["YCbCr to RGB<br/>jdcolor-avx2.asm"]
    cc --> out["RGB rows<br/>one MCU row at a time"]
```

**Experiment: SIMD on and off.** Decoding a 1536×1024 (1.57 MP) baseline q85 file
(kodim23 tiled 2×2), `perf stat -e task-clock`, best/median of 7:

| djpeg 2.1.5 | CPU time | throughput |
|---|---|---|
| `JSIMD_FORCENONE=1` (plain C) | 8.5 / 8.6 ms | 185 MP/s |
| `JSIMD_FORCESSE2=1` | 6.2 / 6.3 ms | 252 MP/s |
| default (AVX2) | 5.5 / 5.6 ms | 283 MP/s |
| `cjpeg -quality 85`, plain C vs AVX2 | 19.5 ms vs 4.5 ms | 4.3× |

Decoding speeds up only 1.55× because Huffman decoding is serial and stays scalar. With SIMD off,
`perf record -e cpu-clock` over 20 decodes put **32.9 %** of samples in `jpeg_idct_islow`. With SIMD on,
the top named functions were `memmove` and `fwrite` (writing the 4.7 MB PPM). The Debian library is
stripped, so the static SIMD and Huffman functions show up only as addresses. Encoding gains more (4.3×), because colour
conversion, downsampling, the forward DCT and quantization all vectorise. Measured with
`/usr/bin/time`, `djpeg`'s peak RSS was **2.3 MB** while it decoded a 6.3 MP image. It streams one row of MCUs at
a time and never holds the whole image. (For SIMD in general, see [34-cpu.md](34-cpu.md) section 5.)

**mozjpeg** (Mozilla, a fork of libjpeg-turbo) makes the same format smaller at encode time, and
any JPEG decoder can read its files. With default settings (the `JCP_MAX_COMPRESSION` profile,
`jcparam.c:498-512` in mozjpeg) it turns on:
**progressive mode with a scan search** (`optimize_scans`), **trellis quantization** (`trellis_quant`).
Trellis quantization chooses each coefficient's rounding by rate-distortion cost instead of nearest
rounding, so it often rounds down to zero, or to an earlier EOB, when that saves bits. It also uses
**quantization table 3** instead of Annex K (`quant_tbl_master_idx = 3`). The source comment credits that table to an
ImageMagick forum post. I confirmed it in the file: mozjpeg's q75 luma table starts `8 8 8 9 13 19 28 43`
and ends `... 119 156 209`. It is flatter at low frequencies and much coarser at high ones than Annex K's
`8 6 5 8 12 20 26 31`. The file had 5 SOS scans, not libjpeg's 10. The cost is encode time: 119 ms vs 12 ms
on 1.57 MP (section 7).

**jpegli** (Google, from the JPEG XL team; it is no longer in `libjxl/lib/`, and from memory it now lives in
its own `google/jpegli` repository) is another libjpeg-compatible encoder and decoder. From its documentation
and announcement (not verified here, and not packaged in bookworm): it uses adaptive quantization
(different effective steps per block, from a visual model), JPEG XL-derived quant tables, optional XYB
colour inside an ICC profile, and float/16-bit internal precision. The encoder claims about 35 % smaller
files at high quality. The decoder also outputs >8-bit results from ordinary JPEGs. I did not build
it: it pulls in Highway and a C++ toolchain build that I judged too heavy for this shared 1-CPU VM.

## 4. PNG: per-row filters, DEFLATE, chunks, interlacing

A PNG file is an 8-byte signature followed by **chunks**: 4-byte length, 4-byte type, data, CRC-32. A
lowercase first letter in the type means "ancillary, safe to ignore" (`PNG_CHUNK_ANCILLARY`,
`pngrutil.c:271`). `IHDR` gives size, bit depth, colour type and interlace. `PLTE` holds a palette.
The pixels are in one or more `IDAT` chunks, which concatenate into a single zlib stream. `IEND` closes the file.
Colour information is in `gAMA`, `cHRM`, `sRGB`, `iCCP`, and in the third edition also `cICP` (used
for HDR) and `mDCV`/`cLLI`.

**Filters.** Before compression, each row gets a 1-byte filter type and is replaced by its difference
from a prediction. Let *a* be the byte one pixel to the left, *b* the byte above and *c* the byte above-left:

| type | name | prediction |
|---|---|---|
| 0 | None | 0 |
| 1 | Sub | a |
| 2 | Up | b |
| 3 | Average | ⌊(a+b)/2⌋ |
| 4 | Paeth | whichever of a, b, c is closest to a+b−c |

Paeth, from the decoder (`png_read_filter_row_paeth_1byte_pixel`, `pngrutil.c:4188`):

```c
      p = b - c;
      pc = a - c;
      pa = abs(p);  pb = abs(pc);  pc = abs(p + pc);   /* |p-a|, |p-b|, |p-c| with p = a+b-c */
      if (pb < pa) { pa = pb; a = b; }
      if (pc < pa) a = c;
```

The format lets the encoder choose any filter per row and says nothing about how. libpng's
`png_write_find_filter` (`pngwutil.c:2651`) uses a cheap heuristic. It applies every allowed filter,
sums the bytes *as signed values* (`sum += (v < 128) ? v : 256 - v`), and keeps the smallest
("minimum sum of absolute differences"). The comment there notes that trying zlib on each candidate
would be better but is "VERY computationally expensive". By default palette images and images with
less than 8 bits per sample get `PNG_FILTER_NONE`, and all others get all five (`pngwutil.c:845-853`).
After filtering, the rows go to zlib, i.e. DEFLATE ([62-compression.md](62-compression.md) section 4).

```mermaid
flowchart TD
    rows["raw rows<br/>3 bytes per RGB pixel"] --> f["per row: try 5 filters<br/>png_write_find_filter"]
    f -- "filter byte + residuals" --> z["zlib DEFLATE<br/>LZ77 in a 32 KiB window<br/>then Huffman"]
    z --> idat["IDAT chunks<br/>length, type, data, CRC"]
    hdr["IHDR, gAMA, sRGB, iCCP, cICP"] --> file["PNG file"]
    idat --> file
    iend["IEND"] --> file
```

**Experiment: which filters encoders pick, and what forcing one costs.** `png.py` inflates the IDAT
stream and counts each row's filter byte. Then it re-filters the image with every row forced to one
filter, compresses with `zlib.compress(level=9)`, and also runs my reimplementation of libpng's
heuristic:

| image (writer) | filter bytes in the file | my libpng-heuristic picks |
|---|---|---|
| kodim23 (from r0k.us) | Avg 267, Up 134, Paeth 109, Sub 1, None 1 | **identical** |
| screenshot (ImageMagick 7 → libpng) | Up 348, Paeth 192, Sub 59, Avg 1 | **identical** |
| gradient (Pillow 13) | Paeth 366, Up 145, Sub 1 | **identical** |
| kodim03, kodim05 | Sub on all 512 rows | (an older encoder) |

Three different writers all choose filters with exactly the same heuristic. Sizes of the IDAT zlib stream:

| image | None | Sub | Up | Average | Paeth | heuristic | optipng -o2 | pngcrush | zopflipng |
|---|---|---|---|---|---|---|---|---|---|
| kodim23 (photo) | 775,900 | 593,400 | **564,633** | 584,653 | 588,279 | 573,505 | 557,584 file | 547,451 | **539,666** |
| screenshot | **93,104** | 118,610 | 128,521 | 146,484 | 127,708 | 121,184 | 93,373 | 93,367 | **80,940** |
| gradient | 256,067 | **12,381** | 18,675 | 26,870 | 16,630 | 18,574 | 18,629 | 16,867 | **11,119** |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1f4e9e"}}}}%%
xychart-beta
    title "kodim23 PNG size by filter (KB)"
    x-axis ["None", "Sub", "Up", "Avg", "Paeth", "heuristic", "optipng", "pngcrush", "zopflipng"]
    y-axis "KB" 0 --> 800
    bar [776, 593, 565, 585, 588, 574, 558, 547, 540]
```

On the photo the heuristic is 1.6 % worse than "Up everywhere". On the screenshot it is **30 % worse
than no filter at all**. Anti-aliased text is not smooth, so differences are not small numbers, but
the raw rows repeat exactly, which LZ77 likes. optipng (0.5 s) and pngcrush (0.3 s) find "None" by
trial compression. zopflipng (4.6 s, `zopfli`'s exhaustive DEFLATE) gets another 13 %. Running time
matters: zopflipng took 13 s on the gradient.

**Experiment: the 32 KiB window is the real limit on the screenshot.** One 800-pixel row is 2,401 bytes,
and one 18-pixel line of text is 43,218 bytes. So when the same word appears on the next text line, it
is already outside DEFLATE's 32 KiB window. The same None-filtered bytes compress to **93,104 B with zlib -9 but
18,964 B with xz** (8 MiB window): 4.9× smaller. That also explains a surprise. **Adam7 interlacing**
(7 passes over a sparse 8×8 grid, `png_pass_start`/`png_pass_inc` in `pngpread.c:38-40`) normally costs space:
kodim23 641,914 B vs 557,584, and the gradient 32,312 vs 18,629 (optipng with `-i1`). On the screenshot it *saved* 35 %:
60,964 vs 93,373 B. My inference: the last pass holds every second row at full width, so neighbouring
text lines are about half as far apart in the byte stream, and they fall back inside the window.
WebP lossless and JPEG XL have much longer windows, which is one reason they win on screenshots (section 7).

## 5. WebP: a VP8 key frame (lossy), and a separate lossless codec (VP8L)

**Lossy WebP** is one intra frame of the VP8 video codec in a RIFF container. Everything is 4:2:0
YUV in 16×16 **macroblocks**. Unlike JPEG, each block is first **predicted** from already-decoded
pixels above and to the left, and only the residual is transformed. Luma uses either one 16×16
prediction (DC, V, H, or TM "TrueMotion") or sixteen 4×4 predictions with 10 modes
(`B_DC_PRED ... B_HU_PRED`, `src/dec/common_dec.h:18-42`). The transform is a 4×4 integer DCT
approximation. Here is the forward one (`FTransform_C`, `src/dsp/enc.c:161`), which uses the constants
2217 and 5352 (≈ 4096·√2·sin(π/8) and ·cos(π/8)):

```c
    tmp[1 + i * 4] = (a2 * 2217 + a3 * 5352 + 1812) >> 9;
    tmp[3 + i * 4] = (a3 * 2217 - a2 * 5352 + 937) >> 9;
```

In 16×16 mode the 16 DC values get a second 4×4 **Walsh-Hadamard** transform (`FTransformWHT_C`,
`:201`). Quantizer indices 0-127 map to step sizes through `kDcTable`/`kAcTable`
(`src/dec/quant_dec.c:25-36`). The macroblocks are split into up to 4 **segments** with different
quantizers and loop-filter strengths. Coefficients and modes are coded with VP8's **boolean arithmetic
coder** (`VP8GetBit` with an 8-bit probability, `src/dec/vp8_dec.c:438-447`), not Huffman. Then an
in-loop deblocking filter smooths block edges. The `-q` scale is tuned to imitate libjpeg's.
`QualityToCompression` (`src/enc/quant_enc.c:302`) says: "We want to emulate jpeg-like behaviour
where the expected 'good' quality is around q=75". It maps quality through a cube root, because "file
size roughly scales as pow(quantizer, 3.)". For each macroblock the encoder tries both prediction sizes
(`PickBestIntra16` `:982`, `PickBestIntra4` `:1052`) with a rate-distortion cost.

**Experiment: `cwebp -v -q 75 kodim23`** (23,544 B, Y/U/V PSNR 40.31/43.50/43.34):

```
block count:  intra4:   994 (64.71%)   intra16: 542 (35.29%)   skipped: 36 (2.34%)
bytes used:   header: 101 (0.4%)   mode-partition: 4617 (19.6%)
 segment         1    2    3    4
 macroblocks:    3%  12%  27%  59%
 quantizer:     36   32   27   23
 filter level:  11    6   24   30
```

Prediction modes alone take 19.6 % of the file. That is a cost JPEG does not pay. The encoder gave the
busy 59 % of macroblocks the finest quantizer (23) and the flat areas a coarser one.

**Lossless WebP (VP8L)** is a different codec, designed for WebP by Jyrki Alakuijala. It works on
32-bit ARGB pixels. Before coding it applies up to four reversible **transforms**:

1. **Predictor**: 14 predictors (`VP8LPredictor0_C`..`13_C`, `src/dsp/lossless.c:114-182`),
   such as left, top, averages, a Paeth-like `Select` and `ClampedAddSubtractHalf`. One predictor is
   chosen per tile (2^bits × 2^bits), and the choices are stored as a small image.
2. **Cross-colour**: predict red and blue from green, with per-tile multipliers.
3. **Subtract green**: R−G and B−G. This is a cheap decorrelation, similar to what YCbCr does.
4. **Colour indexing**: a palette when there are 256 colours or fewer. Several pixels are packed into one when the palette is small.

Then **LZ77** (backward references; `VP8LHashChainFill` in `backward_references_enc.c:254`). A distance
code is a 2-D offset, so "the pixel 1 row up" is a short code. Next comes a **colour cache**: a small hash
table of recently seen colours (`kHashMul = 0x1e35a7bd`, `color_cache_utils.h:38`), so a repeated colour costs
one cache index. Finally there are **Huffman codes**, in five alphabets per meta-block (green + length + cache
index, red, blue, alpha, distance). The image can be split into regions with their own Huffman sets.

```mermaid
flowchart TD
    argb["ARGB pixels"] --> t1["subtract green"]
    t1 --> t2["predictor transform<br/>14 modes, one per tile"]
    t2 --> t3["cross-colour transform"]
    argb -. "256 colours or fewer" .-> pal["colour indexing<br/>palette + packing"]
    t3 --> lz["LZ77 with 2-D distance codes"]
    pal --> lz
    lz --> cc["colour cache hit?<br/>emit cache index"]
    cc --> hf["5 Huffman alphabets<br/>per region"]
```

**Experiment: what `cwebp -lossless -v` chose:**

| image | output | transforms used | colour cache bits |
|---|---|---|---|
| kodim23 | 426,464 B | PREDICTION, CROSS-COLOR, SUBTRACT-GREEN | 0 (off) |
| screenshot | 17,556 B | SUBTRACT-GREEN only | 10 (1,024 entries) |

The encoder runs `EncoderAnalyze` (`vp8l_enc.c:350`, which calls `AnalyzeEntropy` `:108`, with modes `kSpatial`, `kSpatialSubGreen`,
`kPalette`, `kPaletteAndSpatial` at `:46-50`) to estimate entropy per strategy. On the screenshot it
correctly turned prediction off and turned the colour cache on, which is the right call for text.

## 6. AVIF and JPEG XL

**AVIF** stores one AV1 intra frame as an item in a HEIF file. HEIF uses the ISO-BMFF box format of
MP4. AV1's intra tools are a superset of VP8's (from the AV1 spec, not from code I read). It has square and rectangular transform blocks from 4×4
to 64×64 (DCT, ADST, flipped ADST, identity), 56 directional intra angles plus smooth and Paeth
predictors, "chroma from luma" prediction, a multi-symbol arithmetic coder, and in-loop
deblocking/CDEF/loop-restoration filters. [51-ffmpeg-video.md](51-ffmpeg-video.md) section 8
compares these tools. The image part is the container.

**Experiment: the boxes of an AVIF** (`avifenc --min 30 --max 30 kodim23`, 17,877 B, my box dumper):

```
ftyp 32 B major=avif compat=['avif', 'mif1', 'miaf', 'MA1A']
meta 242 B
  hdlr 40 B pict
  pitm 14 B                (primary item id)
  iloc 30 B                (where the item's bytes are in the file)
  iinf 40 B
    infe 26 B              (item type av01)
  iprp 106 B
    ipco 75 B
      ispe 20 B 768x512
      pixi 16 B channels=3 bits=[8, 8, 8]
      av1C 12 B profile=1 level=4 hi_bitdepth=0 mono=0 subsampling_x=0 y=0
      colr 19 B nclx primaries=1 transfer=13 matrix=6 full_range=1
    ipma 23 B              (which properties belong to which item)
mdat 17603 B               (the AV1 OBUs)
```

The overhead is 282 bytes, less than JPEG's 609 bytes of headers. `avifenc` 0.11 defaults to 4:4:4,
hence AV1 **profile 1** ("High"). Pass `-y 420` for profile 0, the most widely supported one (from memory). Colour is signalled
as CICP code points in `colr nclx`: primaries 1 = BT.709/sRGB, transfer 13 = sRGB, matrix 6 = BT.601.

**JPEG XL** has two separate coding modes and a container that can carry a JPEG's metadata.

- **VarDCT** (lossy). Pixels are converted to **XYB**, an opsin-absorbance colour space modelled on
  the cone responses. It is roughly a cube root of linear LMS, so it is perceptually uniform. Each
  8×8 region is then covered by one of 27 **block types** (`AcStrategyType`, `lib/jxl/ac_strategy.h:35-78`; `kNumValidStrategies` = `DCT128X256 + 1` = 27):
  DCT from 2×2 up to 256×256 (`DCT256X256 = 24`), rectangular 4×8, 8×16 and so on, IDENTITY for
  pixel-art-like content, and AFV, which cuts a corner off a block. The DC coefficients form a 1:8
  image that is coded on its own, with modular mode. Adaptive quantization (`enc_adaptive_quantization.cc`)
  sets a step per block from a butteraugli-style visual model. The quality knob is a **distance**, in
  butteraugli units. `JxlEncoderDistanceFromQuality` (`encode.cc:1828`) maps "quality" to distance:
  `quality >= 30 ? 0.1 + (100 - quality) * 0.09 : ...`, so q90 is d1.0. Extra tools: **patches**
  (copy a repeated region from a dictionary, `FindTextLikePatches`, `enc_patch_dictionary.cc:231`),
  **splines**, **noise synthesis**, and the **Gaborish** and **edge-preserving** (EPF) restoration filters.
- **Modular** (lossless or lossy). This mode is integer-only. It applies reversible transforms (RCT colour
  transforms, palette, and **Squeeze**, a Haar-like pyramid that makes it progressive). Then it predicts
  with one of 14 predictors (`enum class Predictor`, `modular/options.h:21-40`). Among them is
  `Weighted`, a self-correcting mix of four sub-predictors. A **meta-adaptive (MA) tree** chooses the
  predictor and context per pixel from properties such as position, neighbour gradients and the
  previous error. The tree is learned by the encoder and sent in the file.
- **Entropy coding**: either rANS (asymmetric numeral systems) or prefix codes, optionally with LZ77,
  with clustered contexts. See [62-compression.md](62-compression.md) section 3 for ANS.
- **Lossless JPEG recompression.** A JPEG's quantized DCT coefficients map directly onto VarDCT's
  8×8 DCT blocks, and JXL's context modelling + ANS compresses them better than Huffman does. A `jbrd`
  box stores everything else needed to rebuild the *original file byte for byte*: the Huffman tables,
  marker order, APP segments, padding bits, and any data after EOI (`struct JPEGData`,
  `jpeg/jpeg_data.h:167-202`).

```mermaid
flowchart TD
    in["input"] --> d{"lossless?"}
    d -- "no" --> xyb["XYB colour"]
    xyb --> ac["choose block types<br/>DCT2x2 to DCT256x256, AFV, IDENTITY"]
    ac --> aq["adaptive quantization<br/>butteraugli distance"]
    aq --> dcimg["DC image, coded with modular"]
    aq --> acc["AC coefficients<br/>context-modelled"]
    d -- "yes" --> mod["modular: RCT, palette, squeeze"]
    mod --> ma["MA tree picks predictor and context"]
    in -. "is already a JPEG" .-> jr["reuse its DCT coefficients<br/>plus jbrd box for exact rebuild"]
    jr --> acc
    dcimg --> ans["ANS or prefix codes, optional LZ77"]
    acc --> ans
    ma --> ans
```

**Experiment: patches on the screenshot.** At distance 2, `cjxl` 0.7 wrote **16,739 B**. With `--patches=0`
it wrote **59,492 B**, 3.6× larger. With patches the encoder finds the repeated glyphs, stores each one once
in a dictionary, and pastes them. This is close to what OCR-free text compression in JBIG2 does.

**Experiment: JPEG → JXL → JPEG, byte for byte** (`cjxl x.jpg x.jxl --lossless_jpeg=1`, then `djxl x.jxl back.jpg`):

| input JPEG | JPEG bytes | JXL bytes | saved | sha256 of input / of rebuilt file (first 16 hex) |
|---|---|---|---|---|
| kodim23 q75 baseline (libjpeg-turbo) | 41,907 | 35,368 | 15.6 % | f3a8d912fc1cf7db / f3a8d912fc1cf7db ✔ |
| kodim23 q75 progressive | 41,006 | 35,270 | 14.0 % | 4d8109a23156740e / 4d8109a23156740e ✔ |
| kodim05 q95 baseline | 214,582 | 185,382 | 13.6 % | 4baf6c89e968efe4 / 4baf6c89e968efe4 ✔ |
| kodim05 mozjpeg q85 | 120,697 | 110,749 | 8.2 % | effca98c5c809358 / effca98c5c809358 ✔ |

All four came back identical. In the q75 baseline case the JXL file is a 12-byte signature box, `ftyp`,
`jxlp` codestream parts, and a **480-byte `jbrd`** reconstruction box. mozjpeg files save the least,
because trellis quantization and optimized scans have already removed some of the redundancy JXL exploits.

## 7. Head to head: bytes vs quality, lossless, and speed

**Method.** Every encoder runs at its default effort: `cjpeg -optimize -quality Q`, mozjpeg `cjpeg -quality Q`,
`cwebp -q Q`, `avifenc -s 6 -j 1 --min Q --max Q`, and `cjxl -d D` (effort 7). I decode with each
format's own tool and compute SSIM (Wang et al. 2004, 11×11 Gaussian with σ 1.5, in numpy) and PSNR on the
**luma** plane only. SSIM-Y ignores colour errors, and it is a weak proxy for what people see. I did
not have butteraugli or ssimulacra2 binaries (bookworm's libjxl-tools 0.7 ships neither). JPEG and WebP
are 4:2:0, while AVIF here is 4:4:4 (the `avifenc` default), which favours AVIF on colour, not on luma.

kodim23 (parrots, smooth):

| codec | setting | bytes | bpp | SSIM-Y | PSNR-Y |
|---|---|---|---|---|---|
| libjpeg-turbo | q50 / q70 / q85 | 26,159 / 36,757 / 57,854 | 0.53 / 0.75 / 1.18 | 0.9438 / 0.9568 / 0.9691 | 37.73 / 39.44 / 41.72 |
| mozjpeg | q50 / q70 / q85 | 20,892 / 29,336 / 54,213 | 0.43 / 0.60 / 1.10 | 0.9315 / 0.9483 / 0.9642 | 36.38 / 38.25 / 40.69 |
| WebP | q50 / q70 / q85 | 16,794 / 21,786 / 37,088 | 0.34 / 0.44 / 0.76 | 0.9366 / 0.9471 / 0.9633 | 37.59 / 38.87 / 41.48 |
| AVIF | qp 40 / 30 / 20 | 9,422 / 17,877 / 30,419 | 0.19 / 0.36 / 0.62 | 0.9236 / 0.9488 / 0.9631 | 36.06 / 39.15 / 41.59 |
| JPEG XL | d5 / d3 / d2 / d1 | 15,071 / 21,748 / 29,442 / 52,340 | 0.31 / 0.44 / 0.60 / 1.07 | 0.9369 / 0.9521 / 0.9620 / 0.9770 | 36.63 / 38.79 / 40.58 / 43.65 |

Bytes needed to reach a target SSIM-Y, interpolated (in log bytes) between my measured points:

| target | libjpeg-turbo | mozjpeg | WebP | AVIF | JPEG XL |
|---|---|---|---|---|---|
| kodim23, SSIM 0.95 | 30.8 KB | 31.3 KB | 24.0 KB | **18.7 KB** | 20.7 KB |
| kodim05 (motorbikes, busy), SSIM 0.95 | 93.2 KB | 94.6 KB | 65.7 KB | **62.2 KB** | 66.3 KB |
| screenshot, SSIM 0.99 | 120.3 KB | 109.3 KB | 41.0 KB | 31.9 KB | **≤ 11.4 KB** (its lowest setting, d5, already scored 0.9990) |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1f4e9e"}}}}%%
xychart-beta
    title "KB to reach SSIM-Y 0.95 on kodim23"
    x-axis ["libjpeg-turbo", "mozjpeg", "WebP", "AVIF", "JPEG XL"]
    y-axis "KB" 0 --> 35
    bar [30.8, 31.3, 24.0, 18.7, 20.7]
```

On these two photos AVIF needs 33-39 % fewer bytes than libjpeg-turbo for the same luma SSIM, JXL 29-33 % fewer, and WebP 22-30 % fewer.
**mozjpeg did not beat libjpeg-turbo on SSIM-Y**: it is smaller at each `-q`, but its SSIM drops by the
same amount. mozjpeg's trellis is tuned for a different metric by default (`-tune-hvs-psnr (default)` in its `cjpeg.c:251` usage text),
and its table 3 deliberately spends bits differently. My single metric cannot show whether that looks
better. On the screenshot every DCT-based format at JPEG-like sizes rings around text. JXL wins by a
wide margin because of patches.

**Lossless** (bytes; encode CPU time from `/usr/bin/time`, in seconds; all decodes verified pixel-exact against the source):

| image | PNG optipng -o2 | PNG zopflipng | WebP lossless default | WebP `-z 9` | JXL `-d 0` (e7) | JXL `-d 0 -e 9` | AVIF lossless |
|---|---|---|---|---|---|---|---|
| kodim23 | 557,584 | 539,666 (4.0 s) | 426,464 (0.21 s) | 424,078 (8.6 s) | **382,058** (0.74 s) | 383,504 (8.3 s) | 511,386 (0.41 s) |
| screenshot | 93,373 | 80,940 (4.6 s) | 17,556 (0.04 s) | 15,048 (1.0 s) | 12,426 (0.17 s) | **11,738** (1.6 s) | 196,573 (0.27 s) |
| gradient | 18,629 | 11,119 (13 s) | 16,480 (0.11 s) | 14,578 (5.7 s) | 12,253 (0.21 s) | **7,543** (2.6 s) | 56,329 (0.08 s) |

Best PNG vs best JXL: −29 % on the photo, −86 % on the screenshot. AVIF's lossless mode is poor:
it is twice as big as PNG on the screenshot. AV1 lossless must run its YUV-oriented tools on RGB with
an identity matrix and a Walsh-Hadamard transform.

**Speed.** On 1.57 MP (kodim23 tiled 2×2), single thread, `perf stat` task-clock. Encode is the best
of 2 runs, decode the best/median of 5. `mozjpeg` files are decoded with libjpeg-turbo's `djpeg`.

| codec, setting | bytes | encode CPU | decode CPU | decode MP/s |
|---|---|---|---|---|
| libjpeg-turbo q85 baseline | 230,242 | 12 ms | 5.8 / 5.8 ms | 270 |
| libjpeg-turbo q85 progressive | 224,481 | 21 ms | 13.1 / 13.3 ms | 120 |
| mozjpeg q85 (progressive) | 215,115 | 119 ms | 11.1 / 12.6 ms | 142 |
| WebP q85 | 147,090 | 144 ms | 14.4 / 14.7 ms | 109 |
| AVIF qp 20, speed 6 (aom → dav1d) | 120,288 | 478 ms | 23.1 / 23.6 ms | 68 |
| JPEG XL d2, effort 7 | 114,783 | 455 ms | 45.5 / 48.7 ms | 35 |

Progressive JPEG decodes 2.3× slower than baseline, because the coefficients must be held for the whole
image and revisited in each scan. JPEG XL decode is ~8× slower than baseline JPEG on one thread. Its
format is designed for parallel decoding in 256×256 groups, and I gave it no threads. Memory: on a 6.3 MP
image `cjxl` 0.7 peaked at **563 MB** of RSS and `avifenc` at 187 MB, against 35 MB for `cwebp` and 2.3 MB for
`djpeg`. So I measured speed on the smaller tile.

## 8. Colour: sRGB's transfer function, gamma, ICC profiles, and HDR

The numbers in an 8-bit image are not proportional to light. They are **encoded** with a transfer
function so the 256 steps are spread evenly *to the eye*, which is far more sensitive to differences
between dark tones. sRGB (IEC 61966-2-1) decodes a value v in 0..1 to linear light as
`v/12.92` for v ≤ 0.04045 and `((v+0.055)/1.055)^2.4` above. Overall this is close to a pure power of 2.2
("gamma 2.2"), but it is linear near black. The newest libwebp commit in my clone is literally "Fix libsharpyuv sRGB
transfer function", which shows how easy this is to get wrong. Every format above compresses the *encoded* values.

**Experiment: averaging black and white.** One code is shared by both cases below: a 50 % blend, and a
2× downscale of a 1-pixel black/white checkerboard.

| method | stored value | light actually emitted (fraction of white) |
|---|---|---|
| average the encoded values, (0+255)/2 | 127.5 → **128** | **21.6 %** |
| decode to linear, average, re-encode | 0.5 linear → 187.52 → **188** | 50.3 % |
| Pillow `resize(BOX)` | 128 | 21.6 % |
| ImageMagick `-filter box -resize 50%` | 128 | 21.6 % |
| ImageMagick `-colorspace RGB -filter box -resize 50% -colorspace sRGB` | 188 | 50.3 % |

Most image tools average in encoded space, so a fine black/white pattern gets darker when it is
downscaled. Text rendering has the same problem when it blends glyph coverage into the background
(see [74-text-rendering.md](74-text-rendering.md)). The difference between the exact sRGB curve and a
pure 2.2 power is small in mid-tones (code 128: 21.59 % vs 21.95 %). It is large near black (code 10:
0.304 % vs 0.080 %), where the linear segment is.

**ICC profiles** describe what the numbers *mean*: primaries, white point, and transfer curve. Each
format embeds them differently: JPEG in `APP2 "ICC_PROFILE"` segments (split into 64 KB pieces;
libjpeg-turbo's `jcicc.c`/`jdicc.c`), PNG in `iCCP` (zlib-compressed), WebP in an `ICCP` RIFF chunk,
AVIF in a `colr` box of type `prof` (or `nclx` code points as above), and JPEG XL in its header, with a
compact encoding of common spaces (`enc_icc_codec.cc`). An image with no profile is assumed to be
sRGB. The Kodak PNGs carry `gAMA` + `sRGB` chunks. My screenshot, after ImageMagick re-saved it without alpha, carries `cHRM` and `bKGD`.

**HDR.** SDR sRGB peaks at roughly 80-200 cd/m². HDR formats use the **PQ** transfer function (SMPTE ST 2084),
which maps the signal to absolute luminance up to 10,000 cd/m², or HLG (relative). PQ is signalled
with CICP transfer code 16 in AVIF `nclx`, in PNG's `cICP` chunk (third edition), or natively in JPEG XL.
JPEG has no standard field for it. "Ultra HDR"/gain-map JPEGs add a second image in metadata (from memory, not tested). I
computed the PQ curve from the ST 2084 constants:

| PQ signal | 0.10 | 0.25 | 0.50 | 0.58 | 0.75 | 0.90 | 1.00 |
|---|---|---|---|---|---|---|---|
| cd/m² | 0.3 | 5.2 | 92.2 | 201.7 | 983.4 | 3,906 | 10,000 |

Half the code range covers 0-92 cd/m². That is the same idea as sRGB's curve (spend codes where the eye
is sensitive), stretched over five orders of magnitude. 0.58 ≈ 203 cd/m² is the "reference white"
that ITU-R BT.2408 recommends (from the document, not measured).

## Things that make image formats special

- **The format fixes the decoder, not the encoder.** JPEG's "quality" is a libjpeg convention
  (`200 - 2q`), PNG's filter choice is a heuristic that three encoders share exactly, and mozjpeg,
  jpegli and Guetzli all produce standard JPEGs. A lot of progress came from better encoders for an old
  format.
- **Most of the loss is one division.** My short numpy JPEG matched `cjpeg`'s coefficients
  exactly in 96.5 % of blocks at q50, with every mismatch an off-by-one near-tie, and gave the same
  37.77 dB.
- **Prediction + transform + context modelling** is the progression from JPEG (1992) to AVIF and JPEG
  XL. AVIF and JXL saved 29-39 % at equal SSIM-Y on the two photos here. On text and UI images, tools that are not
  transforms (patches, palettes, colour caches, long LZ77 windows) matter more than the transform.
- **The DEFLATE window is PNG's ceiling.** One terminal screenshot compressed 4.9× better with xz's
  window than with zlib's 32 KiB. WebP lossless and JXL were 5-7× smaller than the best PNG.
- **JPEG XL can wrap an existing JPEG** and save 8-16 %. The rebuilt file had the same sha256 in all
  four of my tests.
- **Decode cost still favours JPEG.** libjpeg-turbo decodes at ~270 MP/s on one core in 2.3 MB of RAM,
  about 4× faster than AVIF via dav1d and 8× faster than single-threaded JXL here.
- **The numbers are not light.** Averaging sRGB codes of black and white gives 21.6 % brightness, not 50 %.

## Where to start reading

1. ITU-T T.81 Annex A (DCT and quantization), Annex F (baseline Huffman coding), Annex G (progressive),
   and Annex K (the example tables). Then `libjpeg-turbo/src/jcparam.c:32-170` for quality scaling.
2. `libjpeg-turbo/src/jfdctint.c` (whole file, 288 lines, LL&M DCT) and `jcdctmgr.c`
   (`compute_reciprocal` `:165`, `quantize` `:417`, `forward_DCT` `:499`).
3. `libjpeg-turbo/src/jchuff.c:546-640` (`encode_one_block`, the unrolled zigzag) and `jdhuff.c`
   (`jpeg_make_d_derived_tbl` lookahead `:232`, `decode_mcu_fast` `:663`). Then `simd/jsimd.c` dispatch
   and `simd/x86_64/jidctint-avx2.asm`.
4. PNG third edition sections 7-9 (filters, compression, interlacing). Then `libpng/pngwutil.c:2651`
   (`png_write_find_filter`) and `pngrutil.c:4188-4318` (unfilter and dispatch).
5. RFC 9649 (WebP container, VP8L bitstream). Then `libwebp/src/dsp/lossless.c:114-214` (predictors),
   `src/enc/vp8l_enc.c` (`EncoderAnalyze`, `ApplyPredictFilter` `:1131`), `src/dsp/enc.c:161`
   (VP8 4×4 transform), and `src/enc/quant_enc.c:302-400` (quality mapping, segments).
6. The AVIF spec and ISO-BMFF box list. Run a box dumper on a real file. For AV1 intra tools see
   [51-ffmpeg-video.md](51-ffmpeg-video.md).
7. libjxl: `lib/jxl/ac_strategy.h`, `modular/options.h`, `enc_patch_dictionary.cc`, `jpeg/jpeg_data.h`.
   For the design, read the JPEG XL white paper and ISO/IEC 18181-1.
8. Try it:
   ```bash
   sudo apt install libjpeg-turbo-progs webp libavif-bin libjxl-tools optipng zopfli
   cjpeg -quality 75 -outfile a.jpg in.ppm && djpeg -outfile /dev/null a.jpg
   JSIMD_FORCENONE=1 perf stat -e task-clock djpeg -outfile /dev/null a.jpg
   cwebp -v -q 75 in.png -o a.webp; cwebp -v -lossless in.png -o b.webp
   cjxl a.jpg a.jxl --lossless_jpeg=1 && djxl a.jxl back.jpg && cmp a.jpg back.jpg
   cjxl shot.png s.jxl -d 2 ; cjxl shot.png s2.jxl -d 2 --patches=0
   ```

Related notes: [51-ffmpeg-video.md](51-ffmpeg-video.md) (the same transforms in video, AV1),
[62-compression.md](62-compression.md) (DEFLATE, Huffman, ANS), [34-cpu.md](34-cpu.md) (SIMD),
[21-browser-rendering.md](21-browser-rendering.md) (the rendering pipeline that ends up calling these
decoders), [74-text-rendering.md](74-text-rendering.md) (gamma-correct blending of glyphs).

---

[← 74. Text rendering](74-text-rendering.md) · [Index](README.md) · [76. GPUs →](76-gpus.md)

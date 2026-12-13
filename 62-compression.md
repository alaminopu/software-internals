# Lossless compression: LZ77 matching, entropy coding, and what DEFLATE, LZ4, Zstandard, Brotli and xz actually do

Sources read: `facebook/zstd` at `49cf517` (2026-10-05; `lib/zstd.h` says **1.6.0**, the dev branch), files
`lib/compress/{zstd_compress.c, clevels.h, zstd_fast.c, zstd_double_fast.c, zstd_lazy.c, zstd_opt.c, zstd_ldm.c,
zstd_compress_sequences.c, zstd_compress_internal.h, huf_compress.c, fse_compress.c}`, `lib/common/{fse.h,
fse_decompress.c, huf.h}`, `lib/decompress/zstd_decompress_block.c` and `doc/zstd_compression_format.md`;
`lz4/lz4` at `ebf8859` (2026-11-03): `lib/lz4.c`, `lib/lz4hc.c`, `doc/lz4_Block_format.md`; `madler/zlib` at
`757f052` (2026-11-03, `ZLIB_VERSION "1.3.2.1-motley"`): `deflate.c`, `deflate.h`, `trees.c`, `inflate.c`,
`inffast.c`; `google/brotli` at `d89c4b1` (2026-10-28): `c/enc/{encode.c, quality.h, static_dict.c}`,
`c/common/{context.h, dictionary.c, dictionary.bin, transform.c}`; `tukaani-project/xz` at `9af2540`
(2026-10-28): `src/liblzma/rangecoder/*`, `lzma/lzma_common.h`, `lzma/lzma_encoder_presets.c`,
`lz/lz_encoder_mf.c`. All are shallow or sparse clones.
Specs and papers: RFC 1951 (DEFLATE), RFC 8878 (Zstandard, which matches `zstd_compression_format.md`), RFC 7932
(Brotli). Also J. Duda, *Asymmetric numeral systems: entropy coding combining speed of Huffman coding with
compression rate of arithmetic coding* (arXiv:1311.2540, 2013), and Yann Collet's FSE posts on
fastcompression.blogspot.com: "Finite State Entropy - A new breed of entropy coder" (2013-12-16), "FSE decoding:
how it works" (2014-01-09), "FSE: distributing symbol values" (2014-02-09, also cited in `fse_compress.c`) and
"FSE encoding: how it works" (2014-02-19).
Experiments: Debian packages **zstd 1.5.4**, **lz4 1.9.4**, **brotli 1.0.9**, **xz-utils 5.4.1**, gzip 1.12 (pigz 2.6
was installed but not used). In-process benchmarks use Python 3.11 with `zstandard` 0.25.0 (bundles
**libzstd 1.5.7**), `lz4` 4.4.5 (liblz4 1.9.4), `brotli` 1.2.1, and the stdlib `zlib` (1.2.13) and `lzma` (liblzma
5.4.1). The source I read is newer than every binary I ran. This matters most for zstd (1.6.0-dev source,
1.5.4/1.5.7 binaries) and Brotli (1.0.9 CLI). I note it where it matters. I also wrote my own Python order-0 entropy
counter, canonical Huffman coder, tANS coder, zstd frame parser, DEFLATE header reader and LZ4 block dumper.
Corpora: a 6.1 MB tar of `linux/kernel` + `linux/mm` (from the existing kernel checkout at `6628e7d`), 10.3 MB of
generated JSON service logs, an 18.1 MB tar of three Silesia corpus files (`xml`, `ooffice`, `reymont`), and 8 MB
from `/dev/urandom`. The test machine is a VM: 1 vCPU (Xeon @ 2.60 GHz, Ice Lake class), 2 GB RAM, shared with
other workloads. During the main benchmark my process got only 49% of the CPU. I therefore report **CPU time**
(`time.process_time`, best of 2 interleaved rounds), not wall time. Cache contention from neighbours still adds
noise of roughly ±20%. Ratios are exact and repeatable.

## What it is

A lossless compressor finds **redundancy** in bytes and writes a shorter description from which the exact
bytes can be rebuilt. Almost every general-purpose codec in use today does this in two stages:

1. **Modeling by matching (LZ77).** "This next stretch of 37 bytes is a copy of what appeared 1,204 bytes
   ago." The output is a stream of **literals** (bytes with no match) and **matches** (offset, length).
2. **Entropy coding.** The literals, lengths and offsets are not uniformly distributed: `e` is more common than
   `Q`, and short offsets are more common than long ones. An entropy coder gives frequent symbols short codes
   and rare symbols long ones. It uses Huffman codes, arithmetic/range coding, or ANS.

Analogy: stage 1 is noticing that a contract repeats "the party of the first part" and replacing each
repeat with "see line 3". Stage 2 is shorthand: frequent words get one-letter abbreviations.

The codecs differ in how hard they search in stage 1 and how clever stage 2 is:

| Codec | Year | Matcher (window) | Entropy stage | Design point |
|---|---|---|---|---|
| DEFLATE (gzip, zlib, PNG, HTTP) | 1993 | hash chains, lazy, 32 KiB | Huffman (canonical, ≤15 bits) | everywhere, slow decode by today's standards |
| LZ4 | 2011 | 1 hash probe (fast) / chains / optimal (HC), 64 KiB | **none**: byte-aligned tokens | decode at GB/s |
| xz / LZMA2 | 1998/2009 | hash chains or binary trees, up to 1.5 GiB | adaptive binary **range coder** | maximum ratio, slow decode |
| Brotli | 2013-16 | many hashers, binary tree + optimal at q10-11, 4 MiB-16 MiB | Huffman with **context modeling**, built-in 120 KiB dictionary | web content, small text |
| Zstandard | 2016 | fast/dfast/lazy/row hash/binary tree/optimal, 512 KiB-128 MiB (more with `--long`) | **Huffman** literals + **FSE (tANS)** for sequences | DEFLATE ratio at LZ4-like speed |

```mermaid
flowchart TD
    src["input bytes"] --> mf["match finder: hash table,<br/>chains, rows, or binary tree"]
    mf --> parse["parser: greedy, lazy, or optimal<br/>(this is what the level changes)"]
    parse --> lits["literal bytes"]
    parse --> seqs["sequences<br/>(literal run, match length, offset)"]
    lits --> ec1["entropy coder for literals<br/>Huffman or range coder (LZ4: none)"]
    seqs --> ec2["entropy coder for sequences<br/>Huffman, FSE, or range coder"]
    ec1 --> blk["blocks and frame<br/>headers, checksums"]
    ec2 --> blk
    blk -.-> dec["decoder: rebuild literals, then replay<br/>sequences as copies from history"]
```

The asymmetry is the important part. The **encoder** decides everything: where the matches are and which of
several valid encodings to emit. The **decoder** only follows instructions. That is why `zstd -19` compressed
145-370× slower than `zstd -1` in my runs, yet decompressed at about the same speed (−20% to +38%). Decode speed is a property of
the *format*. Compression speed is a property of the *search*.

Related notes: columnar formats apply lightweight encodings (dictionary, RLE, bit-packing, FSST) *before* a
general codec. See [11-columnar-analytics.md](11-columnar-analytics.md), section 3. The Loki codec comparison on
real log chunks is in [26-log-trace-storage.md](26-log-trace-storage.md), section 3. Video codecs use the same
entropy ideas, with CABAC as their arithmetic coder: [51-ffmpeg-video.md](51-ffmpeg-video.md), section 4. The
CPU effects behind fast decoders (branch prediction, wide copies, SIMD) are measured in [34-cpu.md](34-cpu.md).

## 1. Entropy: the floor, and why random data does not compress

**The idea.** Shannon's **entropy** of a source is the average number of bits per symbol that *any* lossless
code needs, given a model of the source. The simplest model is **order-0**: each byte is drawn independently
with its observed frequency `p(b)`. Then `H0 = −Σ p(b)·log2 p(b)` bits per byte. A byte with probability 1/2
deserves 1 bit; one with probability 1/1024 deserves 10 bits.

Two consequences:

- **Better models beat better coders.** Order-0 entropy ignores order: it would rate "abcabc…" and a shuffled
  version the same. LZ77 is a model that captures *repeats*, and that is where most of the gain is. The
  entropy coder only gets you close to whatever the model predicts.
- **Random data is incompressible.** For uniform random bytes `H0 = 8` bits. A counting argument makes this
  exact: there are 2^n inputs of n bits but only 2^n − 1 shorter outputs. So any compressor that shrinks some
  inputs must grow others. Good codecs grow incompressible input by only a few bytes per block. They do it by
  falling back to a "stored/raw" block type.

**Experiment: order-0 entropy of the corpora.** `ec.py` counts byte frequencies on the first 1 MiB of each file:

```python
def entropy_bits(data):
    n = len(data); c = Counter(data)
    return -sum(f * math.log2(f / n) for f in c.values())
```

| first 1 MiB of | distinct bytes | H0 (bits/byte) | order-0 bound | best real codec on the whole file (section 8) |
|---|---|---|---|---|
| linux.tar | 101 | 5.244 | 1.53× | 5.29× (brotli 11) |
| logs.json | 61 | 5.079 | 1.58× | 8.12× (brotli 11) |
| silesia.tar (start of `xml`) | 85 | 5.350 | 1.50× | 4.32× (xz 6) |
| random.bin | 256 | 7.9998 | 1.00× | 1.00× |

Real codecs beat the order-0 bound by 3-5× because LZ77 sees repeats that order-0 statistics cannot.

**Experiment: compressing what cannot be compressed.** Same harness as section 8. Growth on 8,000,000 random
bytes, and on files that are already compressed (`linux.tar` after `zstd -19` = 1,171,626 B, and after `xz -6` =
1,154,224 B):

| codec | 8 MB random: bytes added | where the bytes go (my arithmetic) | on .zst input | on .xz input |
|---|---|---|---|---|
| zstd (all levels) | +195 to +196 | 62 raw blocks × 3-byte header (128 KiB each) + frame header | +36 (CLI, `--no-check`) | +36 |
| lz4 frame | +511 | 4-byte size per 64 KiB block (python-lz4 default) + header + end mark | +19 (`lz4 -9`) | +19 |
| zlib 1/6/9 | +2,441 to +2,451 | stored blocks of 16 KiB × 5-byte header (`lit_bufsize`) + 6 | +198 (`gzip -9`) | +198 |
| brotli 1-11 | +9 to +28 | "uncompressed meta-block" flag, very large blocks | +8 | +8 |
| xz 0/6 | +460 | LZMA2 uncompressed chunks + xz container (index, CRC64) | +118 | +120 |

Every codec grows the input, as the counting argument says it must, but by at most 0.03%. Decoding a
"compressed" random file is mostly `memcpy`: zstd decoded raw blocks at 11.7-14.2 GB/s in the same run. The
speed of compressing random data shows a second trick. zstd level 1 ran at 4,445 MB/s and LZ4 at 1,686 MB/s
on random input, versus 365-445 MB/s on Silesia. Both match finders **accelerate** after a stretch with no match:
in `zstd_fast.c` the step grows every `kStepIncr` bytes, and in `lz4.c:1105`
`step = (searchMatchNb++ >> LZ4_skipTrigger)`. They give up probing positions that are unlikely to pay off.

## 2. LZ77: matches, windows, and how match finders search

**The idea.** LZ77 (Ziv and Lempel, 1977) replaces a stretch of input with a pointer back into the already-seen
data: `(offset, length)`. "Copy 18 bytes starting 3 bytes back." The **window** is how far back an offset may
reach: 32 KiB for DEFLATE, 64 KiB for LZ4, 4 MiB-16 MiB for Brotli (`lgwin`), and 8 MiB for zstd at level
19 (128 MiB at `--ultra -22` or with `--long`). A match may **overlap** its own output (`length > offset`).
"Copy 63 bytes from 1 back" is how run-length encoding falls out of LZ77 for free.

**Experiment: LZ4 sequences of a tiny input** (`lz4dump.py`, which calls `lz4.block.compress(store_size=False)`
and decodes by hand following `doc/lz4_Block_format.md`):

```
input 59 B -> block 31 B: 3e 61 62 63 03 00 69 20 68 65 6c 6c 6f 06 00 63 77 6f 72 6c 64 2c 13 00 60 77 6f 72 6c 64 21
token 0x3e  literals=3 b'abc'  offset=3  matchlen=18
token 0x69  literals=6 b' hello'  offset=6  matchlen=13
token 0x63  literals=6 b'world,'  offset=19  matchlen=7
token 0x60  literals=6 b'world!'  (last sequence: literals only)
hand decode OK

input 70 B -> block 12 B: 1f 61 01 00 2c 60 78 79 7a 78 79 7a
token 0x1f  literals=1 b'a'  offset=1  matchlen=63
token 0x60  literals=6 b'xyzxyz'  (last sequence: literals only)
```

The input was `"abc"×7 + " hello hello hello world, hello world!"`. The first sequence copies 18 bytes from
offset 3, an overlapping copy. In the second input, 64 `a`s become one literal plus a match with offset 1. The
trailing `xyzxyz` stays literal even though `xyz` repeats. The format requires the last 5 bytes to be literals
and the last match to start at least 12 bytes before the end (`lz4.c:245-246`, `LASTLITERALS 5`, `MFLIMIT 12`).
This lets the decoder's fast loop copy in wide chunks without checking the end every time.

**Finding matches.** The format says nothing about *how* to find matches. That is the encoder's job, and the
whole speed/ratio range comes from it. Four designs are in use:

1. **Single hash table** (LZ4 fast, zstd `fast`). Hash the next 4-8 bytes and look up the *one* most recent
   position with that hash. Check that it really matches, then extend it. LZ4 uses `sequence * 2654435761U >>
   (32-hashLog)` (`lz4.c:834`, Knuth's multiplicative hash) with a 16 KiB table (`LZ4_MEMORY_USAGE_DEFAULT 14`).
   zstd's `ZSTD_compressBlock_fast_noDict_generic` (`zstd_fast.c:192`) pipelines this. It hashes `ip1` while
   checking `ip0`, and it checks the **repeat offset** at `ip2` before anything else.
2. **Hash chains** (zlib, zstd `greedy`/`lazy`/`lazy2`, LZ4HC, xz `hc4`). Besides `head[hash]`, keep a
   `prev[pos & mask]` array that links each position to the previous one with the same hash. zlib's
   `INSERT_STRING` (`deflate.c:160`) is two stores: `prev[str & w_mask] = head[h]; head[h] = str`.
   `longest_match` (`deflate.c:1418`) walks the chain until `chain_length` runs out. zstd's
   `ZSTD_insertAndFindFirstIndex_internal` (`zstd_lazy.c:632`) is the same idea with `NEXT_IN_CHAIN`.
3. **Row hash** (zstd 1.5+). It is the default for greedy, lazy and lazy2 whenever the window is above 16 KiB
   (`ZSTD_resolveRowMatchFinderMode`, `zstd_compress.c:251`). Each hash bucket is a *row* of 16-64 recent
   positions plus a row of 1-byte tags. SIMD compares all tags at once (`ZSTD_row_getMatchMask`,
   `zstd_lazy.c:1098`; `ZSTD_RowFindBestMatch` at `:1185`). This replaces a pointer-chasing walk with one
   vector compare.
4. **Binary trees** (zstd `btlazy2`/`btopt`/`btultra`, xz `bt4`, Brotli q10-11). Each hash bucket roots a binary
   search tree of earlier positions, ordered by the *suffix* that starts there. Inserting a position walks
   down the tree. Because the tree is ordered, the longest matches are on the walk path, and you get *all* of
   them at increasing lengths in one descent (`ZSTD_insertBt1`, `zstd_opt.c:442`; `ZSTD_btGetAllMatches_internal`,
   `:832`). Costly to maintain, but it is what optimal parsing needs.

```mermaid
flowchart TD
    cur["current position 1000<br/>hash the next 3-4 bytes = h"] --> head["head[h] = 900<br/>(most recent position with hash h)"]
    head --> p900["pos 900: compare bytes<br/>match length 3"]
    p900 -- "prev[900 & wmask]" --> p512["pos 512: match length 11<br/>(best so far)"]
    p512 -- "prev[512 & wmask]" --> p77["pos 77: match length 5"]
    p77 -- "prev[77 & wmask]" --> stop["stop: chain_length steps used,<br/>nice_length reached, or out of window"]
    cur -. "INSERT_STRING: prev[1000] = 900, then head[h] = 1000" .-> head
```

**Parsing: greedy, lazy, optimal.** Given a match finder, the **parser** decides which matches to take.

- **Greedy:** take the longest match at the current position and jump past it.
- **Lazy** (zlib `deflate_slow`, `deflate.c:1991`; zstd `lazy`/`lazy2`): before committing, also search at
  `ip+1` (and `ip+2` for `lazy2`). Emit a literal instead if the later match is better. zstd scores the
  candidates by an estimated cost, not by raw length: `gain = matchLength*4 - ZSTD_highbit32(offBase)`
  (`zstd_lazy.c:1701`, and `:1737` for depth 2). A long offset costs bits, so a slightly shorter but much
  closer match can win.
- **Optimal parsing** (zstd `btopt`/`btultra`/`btultra2`, LZ4HC 10-12, Brotli q10-11 "Zopfli", xz normal mode).
  This is a shortest-path problem over the next few hundred positions. The edge weights are **prices in
  fractional bits** taken from the current symbol statistics. `ZSTD_compressBlock_opt_generic`
  (`zstd_opt.c:1077`) fills `opt[cur].price` forward (`:1199` "check further positions"). `ZSTD_getMatchPrice`
  (`:323-351`) adds offset-code bits, match-length bits, and a small heuristic surcharge "to favor less
  sequences -> faster decompression speed". `btultra2` runs the first block twice so the statistics are
  primed before the real pass.

**Experiment: same tables, only the strategy changes.** zstd 1.5.7 via `ZstdCompressionParameters(window_log=21,
hash_log=20, chain_log=20, search_log=4, min_match=5, target_length=32, strategy=s)` on silesia.tar (18.1 MB),
best CPU time of 2:

| strategy | match finder / parser | ratio | compress MB/s (CPU) |
|---|---|---|---|
| 1 fast (`target_length=32`) | 1 hash probe; TL = skip step 33 | 1.881 | 316.5 |
| 1 fast (`target_length=0`) | 1 hash probe, step 1 | 3.051 | 150.4 |
| 2 dfast | 2 hash tables (short + long hash) | 3.275 | 122.4 |
| 3 greedy | row hash (window > 2^14), 16 candidates | 3.421 | 103.0 |
| 4 lazy | + try ip+1 | 3.529 | 76.7 |
| 5 lazy2 | + try ip+2 | 3.575 | 70.4 |
| 6 btlazy2 | binary tree + lazy2 | 3.669 | 14.3 |
| 7 btopt | binary tree + optimal parse | 3.819 | 7.2 |
| 8 btultra | + finer prices | 3.834 | 6.3 |
| 9 btultra2 | + 2-pass first block | 3.834 | 5.9 |

The parameters mean different things per strategy. For `fast`, `targetLength` is an acceleration factor
(`stepSize = targetLength + !targetLength + 1`, `zstd_fast.c:200`). With TL=32 it skipped most positions and
made the output 62% larger. From greedy to btultra2, the ratio goes up 12% and the speed drops 17×. The last
steps cost the most for the least gain: btopt to btultra2 adds 0.4% for about 18% less speed.

**Experiment: xz with a hash chain vs a binary tree** (`xz -T1 --lzma2=preset=6,mf=…` on linux.tar):
`mf=hc4` 1,242,412 B in 2.75 s CPU, `mf=bt4` (the default for presets 4-9) 1,154,224 B in 2.42 s. The binary tree
gives 7% smaller output and was not slower. The times come from one noisy run, and I did not investigate why
hc4 was not faster.

## 3. Entropy coders: Huffman, arithmetic coding, and ANS

**Huffman.** Build a binary tree by repeatedly merging the two least frequent symbols. A symbol's code is its
path from the root. This gives the best possible **prefix code** (no code is a prefix of another), but every
code is a whole number of bits. A symbol with p = 0.95 deserves 0.074 bits and gets 1.

**Canonical codes.** A decoder does not need the tree. It needs only the **code length** of each symbol. The
codes are then assigned in a fixed order: sort by (length, symbol) and count upward, shifting left whenever the
length grows. zlib's `gen_codes` (`trees.c:203-230`) does exactly this:
`code = (code + bl_count[bits-1]) << 1; next_code[bits] = code`. DEFLATE (RFC 1951 3.2.2), zstd and Brotli
all transmit only lengths (zstd as "weights", themselves FSE-compressed). Lengths are capped: 15 bits in DEFLATE
(`gen_bitlen` fixes overflow, `trees.c:540-590`), and 11 by default in zstd (`HUF_TABLELOG_DEFAULT 11`,
`huf.h:38`; `HUF_setMaxHeight` at `huf_compress.c:377`). The cap keeps the decoder's lookup table at 2^11
entries in L1 cache. Decoding is then one table lookup on the next 11 bits per symbol.

**Arithmetic and range coding.** Represent the whole message as one number inside an interval. Each symbol
narrows the interval in proportion to its probability, and the final width is ∏p. Writing a number inside the
interval takes `−log2 ∏p = Σ −log2 p` bits: fractional bits per symbol, at the entropy. A **range coder** is the
integer version that renormalizes a byte at a time. In LZMA every decision is a *binary* event with an adaptive
11-bit probability (`RC_BIT_MODEL_TOTAL_BITS 11`, `range_common.h`). Decoding one bit
(`rc_if_0`/`rc_update_0`/`rc_update_1`, `range_decoder.h:181-215`) is:

```c
rc_bound = (rc.range >> 11) * prob;          // split the range by the probability of 0
if (rc.code < rc_bound) { rc.range = rc_bound;  prob += (2048 - prob) >> 5; }   // bit 0: adapt up
else { rc.range -= rc_bound; rc.code -= rc_bound; prob -= prob >> 5; }           // bit 1: adapt down
if (rc.range < (1u << 24)) { rc.range <<= 8; rc.code = (rc.code << 8) | *in++; } // renormalize
```

Every bit costs a multiply, a data-dependent branch, and a serial dependency on `range`. That is why LZMA
decodes at ~60-130 MB/s here and DEFLATE at 200-550 MB/s. CABAC in H.264 is the same machine, with table
lookups instead of the multiply ([51-ffmpeg-video.md](51-ffmpeg-video.md), section 4).

**ANS / tANS / FSE.** Duda's **asymmetric numeral systems** (arXiv:1311.2540) get arithmetic-coding precision
with Huffman-like speed. The whole coder state is one integer `x`. Encoding symbol `s` maps `x` to a new `x'`
that is about `x / p(s)`, so `log2 x` grows by `−log2 p(s)` bits, which is fractional. Low bits are flushed to keep
`x` in a fixed range. **tANS** ("tabled ANS") puts the whole transition function into a table of `L = 2^R`
states. **FSE** is Yann Collet's implementation of tANS, used for zstd's sequences and Huffman weights. The
decoder (`FSE_decodeSymbol`, `fse.h:540`) has no multiply and no branch on the symbol:

```c
FSE_decode_t const DInfo = table[state];          // {newState, symbol, nbBits}
size_t const lowBits = BIT_readBits(bitD, DInfo.nbBits);
state = DInfo.newState + lowBits;
return DInfo.symbol;
```

A symbol with probability p occupies about `p·L` of the `L` table cells. From each cell it reads `R − floor(log2
n)` bits, so one symbol costs 2 bits from some states and 3 from others: fractional on average. The cells are
spread around the table with an odd stride, `FSE_TABLESTEP(L) = L/2 + L/8 + 3` (`fse.h:623`, used by
`FSE_buildCTable_wksp`, `fse_compress.c:68`). Each symbol's states are therefore scattered rather than clumped,
which keeps the coding loss small (Collet, "distributing symbol values"). One catch: ANS is **last-in,
first-out**. The encoder must run backwards over the input so the decoder can run forwards. zstd's encoder
emits sequences in reverse for that reason (`ZSTD_encodeSequences_body`, `zstd_compress_sequences.c:292`).

**Experiment: a tiny tANS table.** Alphabet {A:9, B:5, C:2}, L = 16 (R = 4), built by my `build()` with the FSE step:

| state | sym | bits read | next state range |  | state | sym | bits read | next state range |
|---|---|---|---|---|---|---|---|---|
| 0 | A | 1 | 2-3 | | 8 | A | 1 | 10-11 |
| 1 | A | 1 | 4-5 | | 9 | B | 2 | 12-15 |
| 2 | B | 2 | 4-7 | | 10 | A | 1 | 12-13 |
| 3 | C | 3 | 0-7 | | 11 | A | 1 | 14-15 |
| 4 | A | 1 | 6-7 | | 12 | B | 1 | 0-1 |
| 5 | B | 2 | 8-11 | | 13 | A | **0** | 0 |
| 6 | C | 3 | 8-15 | | 14 | A | **0** | 1 |
| 7 | A | 1 | 8-9 | | 15 | B | 1 | 2-3 |

`A` (p = 9/16, ideal 0.83 bits) costs 0 or 1 bits depending on the state. `B` (5/16, 1.68 bits) costs 1 or 2,
and `C` (2/16, 3 bits) costs exactly 3. The 10-symbol message `AABACABAAB` encoded to 13 payload bits plus the
4-bit initial state. Its ideal cost is 13.01 bits.

```mermaid
stateDiagram-v2
    direction TB
    s13: state 13 emits A, reads 0 bits
    s0: state 0 emits A, reads 1 bit
    s3: state 3 emits C, reads 3 bits
    s2: state 2 emits B, reads 2 bits
    s13 --> s0: next = 0 + 0
    s0 --> s3: next = 2 + bit (bit=1)
    s3 --> s2: next = 0 + 3 bits (010)
    s2 --> s4to7: next = 4 + 2 bits
    s4to7: one of states 4..7
    note right of s3
        decoder step is table[state] then read nbBits
        then state = newState + bits
        no branch depends on the symbol
    end note
```

(Decoding `AACB…` from state 13: each step is one table read plus `nbBits` from the stream. State 2 can only
lead to states 4-7, so the decoder never checks which transitions are legal. The table encodes them.)

**Experiment: Huffman vs tANS vs the entropy bound.** `ec.py` (90 lines) has a canonical Huffman coder with
length-limited peek-table decoding, and a tANS coder with R = 11 (2,048 states) using the FSE spread. Both
round-trip-verify. The core of the tANS coder:

```python
def build(norm, R):
    L = 1 << R; step = (L >> 1) + (L >> 3) + 3          # FSE_TABLESTEP
    spread, pos = [None] * L, 0
    for s in sorted(norm):
        for _ in range(norm[s]):
            spread[pos] = s; pos = (pos + step) & (L - 1)
    enc = {s: [] for s in norm}; nxt = dict(norm); dec = []
    for x in range(L):
        s = spread[x]; enc[s].append(L + x)
        n = nxt[s]; nxt[s] += 1; nb = R - (n.bit_length() - 1)
        dec.append((s, nb, (n << nb) - L))                 # (symbol, bits to read, next-state base)
    return enc, dec

def tans_encode(data, norm, R):
    enc, _ = build(norm, R); L = 1 << R; x = L; chunks = []
    for s in reversed(data):                               # LIFO: encode backwards
        f = norm[s]; nb = 0
        while (x >> nb) >= 2 * f: nb += 1                  # bring x into [f, 2f)
        if nb: chunks.append(format(x & ((1 << nb) - 1), f"0{nb}b"))
        x = enc[s][(x >> nb) - f]
    chunks.append(format(x - L, f"0{R}b"))                 # final state = decoder's first state
    return "".join(reversed(chunks))
```

Payload sizes in bytes, without the table headers (about 100-300 bytes for either coder):

| input (first 1 MiB) | order-0 bound | Huffman | tANS R=11 | Huffman max code length |
|---|---|---|---|---|
| linux.tar | 687,358 | 690,464 (+0.45%) | 688,591 (+0.18%) | 19 |
| logs.json | 665,723 | 669,456 (+0.56%) | 665,952 (+0.03%) | 12 |
| silesia.tar (xml) | 701,219 | 704,255 (+0.43%) | 701,763 (+0.08%) | 16 |
| random.bin | 1,048,552 | 1,048,576 | 1,048,577 | 8 |
| 200k symbols, p = 0.95 / 0.05 | 7,201 | **25,000** (1 bit/symbol) | **7,202** | 1 |

On byte-oriented text, Huffman is within half a percent of the bound. This is why zstd and Brotli still
Huffman-code literals: Huffman decodes faster, and several streams can be decoded in parallel. On a skewed
source, Huffman's whole-bit lengths cost 3.5×, and tANS lands within one byte of the bound. zstd's
match-length, literal-length and offset codes are skewed like that, so they use FSE. (My Huffman lengths are
not limited. A real coder would cap linux.tar's 19-bit codes at 11 or 15 bits and lose a little more.)

**Experiment: how real codecs handle that skewed source** (200,000 bytes of `a`/`b` with p(b) = 0.05;
order-0 bound 7,201 B):

```mermaid
xychart-beta
    title "200 KB of a/b with p(b)=0.05: output bytes"
    x-axis ["bound", "my tANS", "xz -9e", "brotli 11", "zstd 19", "gzip -9", "lz4 -12", "Huffman"]
    y-axis "bytes" 0 --> 26000
    bar [7201, 7202, 9100, 9308, 9878, 10625, 14097, 25000]
```

The general-purpose codecs land 26-96% above the bound. LZ77 parsing is the wrong model for i.i.d. noise: it
spends bits on match lengths and offsets for "matches" that are coincidences. xz comes closest because its
adaptive binary range coder gets fractional bits on its literals.

## 4. DEFLATE and zlib: the 1993 baseline

**The format** (RFC 1951). A stream of blocks, each starting with 3 bits: `BFINAL` and `BTYPE` (00 stored,
01 fixed Huffman, 10 dynamic Huffman). Literals and match lengths share **one** alphabet of 286 symbols: 0-255 are
bytes, 256 ends the block, and 257-285 are length codes for 3-258 (with extra bits). A second alphabet of 30
distance codes covers 1-32,768. A dynamic block sends its two code-length tables, themselves Huffman-coded by a
third, 19-symbol code. Its lengths are sent in the order 16, 17, 18, 0, 8, 7, 9, 6 … (`bl_order`, `trees.c:71`),
so trailing zeros can be dropped. Every symbol is bit-packed LSB-first.

```mermaid
flowchart TD
    b["block header: BFINAL (1 bit), BTYPE (2 bits)"] --> t{"BTYPE"}
    t -- "00 stored" --> s["align to byte, LEN, NLEN (one's complement),<br/>LEN raw bytes (at most 65,535)"]
    t -- "01 fixed" --> f["symbols with the RFC's built-in code<br/>(lit/len 7-9 bits, distance 5 bits)"]
    t -- "10 dynamic" --> d["HLIT (5), HDIST (5), HCLEN (4)<br/>code-length code lengths (3 bits each)<br/>lit/len + distance code lengths, RLE'd by codes 16/17/18"]
    d --> sy["Huffman symbols"]
    f --> sy
    sy --> c{"symbol"}
    c -- "0-255" --> lit["output literal byte"]
    c -- "257-285" --> len["length = base + extra bits, then<br/>distance symbol + extra bits, copy from history"]
    c -- "256" --> eob["end of block: next header or stop"]
    lit --> sy
    len --> sy
```

**Experiment: which block type does zlib choose?** `deflatehdr.py` compresses with `zlib.compressobj(6,
DEFLATED, -15)` (raw DEFLATE) and decodes the first block header bit by bit:

```
tiny text (45 B)   ->     38 B  BFINAL=1 BTYPE=01 (fixed Huffman)
logs 64 KB         ->  12398 B  BFINAL=1 BTYPE=10 (dynamic Huffman) HLIT=283 HDIST=30 HCLEN=15
random 64 KB       ->  65556 B  BFINAL=0 BTYPE=00 (stored)
```

`_tr_flush_block` (`trees.c:997`) computes the exact bit cost of all three encodings for each block and emits
the cheapest one. Sending a dynamic table would cost more than it saves on 45 bytes, so zlib uses the fixed
code. On random data, stored wins.

**Levels in zlib** are a table of four search limits (`configuration_table`, `deflate.c:112-125`):

| level | good | lazy | nice | chain | function |
|---|---|---|---|---|---|
| 1 | 4 | 4 | 8 | 4 | `deflate_fast` (greedy) |
| 3 | 4 | 6 | 32 | 32 | `deflate_fast` |
| 6 (default) | 8 | 16 | 128 | 128 | `deflate_slow` (lazy) |
| 9 | 32 | 258 | 258 | 4096 | `deflate_slow` |

`chain` is the maximum number of chain steps per search. `nice` stops early when a match is long enough. If the
previous match is already `good` long, the chain is cut to a quarter (`chain_length >>= 2`, `deflate.c:1453`).
On silesia.tar, level 9 searches up to 32× more than level 6 and gains 1.3% (5,649,807 → 5,574,716 B) at 2.3×
the CPU time. The 32 KiB window and the 258-byte maximum match cap what any amount of search can find.

**Decoding** (`inflate_fast`, `inffast.c:50`) looks up `lenbits` bits in a first-level table (9 bits for
literals/lengths and 6 for distances, `inflate.c:899,908`; `here = lcode + (hold & lmask)`) and falls back to a sub-table for longer codes. It is tight code, but every
symbol is a variable-length lookup followed by a dependent branch on the symbol type. Measured zlib decode here:
212-555 MB/s, which is 4-5× slower than zstd -1 on the same data.

## 5. LZ4: the minimal format, and why decoding runs at GB/s

**The format** (`doc/lz4_Block_format.md`) has no entropy coder at all. A block is a list of sequences, each:

```
token (1 byte: 4 bits literal length | 4 bits match length − 4)
[255, 255, …, n] extra literal-length bytes if the nibble was 15
literals (raw bytes)
offset (2 bytes, little-endian, 1..65535)
[255, …, n] extra match-length bytes if the nibble was 15
```

Everything is byte-aligned. There are no bit-level reads and no tables. The cost: the compressed size is close to "number of matches × 3 bytes + literals". On the JSON
logs, LZ4 reached 3.27× and zstd -1 6.06×, at about the same compression speed (867 vs 853 MB/s).

**Why decoding is > GB/s.** The fast loop in `LZ4_decompress_generic` (`lz4.c:2211`, fast path from about
`:2268`) is built for out-of-order CPUs:

- **Copy too much, on purpose.** Short literal runs (≤14) are copied with one unconditional 16-byte
  `LZ4_memcpy(op, ip, 16)` (comment: "Literals can only be <= 14, but hope compilers optimize better when copy
  by a register size"). Longer runs use `LZ4_wildCopy32/64`, which copies in 32- or 64-byte chunks past the
  end. The decoder needs `FASTLOOP_SAFE_DISTANCE` of slack at the end of the output, and the format's
  end-of-block rules (5 trailing literals, last match ≥12 bytes before the end) guarantee it. The comment says
  the design is "copying reliably 32-bytes is preferable to an unpredictable branch."
- **Predictable branches.** Most tokens have both nibbles < 15. The branches on `== RUN_MASK` are almost
  always not taken, so the predictor learns them ([34-cpu.md](34-cpu.md), section 3).
- **Short matches are one fixed copy.** If the match length fits in the token (≤18) and the offset is ≥8, the
  decoder copies exactly 18 bytes with three `LZ4_memcpy` calls and moves on (`lz4.c:2360-2370`). Offsets
  below 16 go through `LZ4_memcpy_using_offset`, which replicates the short pattern. Everything else uses
  32- or 64-byte wild copies.

Measured decode (CPU time, best of 3, python-lz4 frame API):

| corpus | lz4 fast decode | lz4hc 12 decode | zstd 1 decode | zlib 6 decode | xz 6 decode |
|---|---|---|---|---|---|
| linux.tar | 2,611 MB/s | 2,884 MB/s | 1,683 MB/s | 333 MB/s | 130 MB/s |
| logs.json | 3,314 MB/s | 4,049 MB/s | 2,357 MB/s | 540 MB/s | 114 MB/s |
| silesia.tar | 1,386 MB/s | 870 MB/s | 1,131 MB/s | 256 MB/s | 89 MB/s |

LZ4HC output decodes as fast as LZ4 fast or faster: fewer, longer matches mean fewer tokens to parse. The HC
levels (`k_clTable`, `lz4hc.c:97-110`) are hash chains with 4 to 256 attempts (levels 3-9) and an optimal
parser for 10-12 (`LZ4HC_compress_optimal`, `:1437`). They raised the ratio from 2.07× to 2.85× on Silesia,
and compression ran 40× slower. Silesia decode is slower overall because `ooffice` and `reymont` have short
matches (an inference).

## 6. Zstandard: sequences, FSE, repeat offsets, long matching and dictionaries

**The frame.** A zstd frame is `magic 0xFD2FB528 | frame header (2-14 B) | blocks | optional 4-byte checksum`
(RFC 8878, `zstd_compression_format.md:107-140`). Blocks hold at most 128 KiB of output (`ZSTD_BLOCKSIZELOG_MAX
17`). They are Raw, RLE, or Compressed, with a 3-byte header: last-block bit, 2-bit type, 21-bit size. A
compressed block has two sections:

- **Literals section**: all literal bytes of the block, concatenated. They are Raw, RLE, Huffman with a new
  table, or **Treeless** (Huffman reusing the previous table). Large ones are split into **4 Huffman streams**
  with a jump table, so the decoder can run four independent bit readers at once and use more of the CPU's
  out-of-order capacity ([34-cpu.md](34-cpu.md), section 4).
- **Sequences section**: `Number_of_Sequences`, then a mode byte that picks one of Predefined, RLE,
  FSE_Compressed or Repeat for each of the literal-length, offset and match-length codes. Then a single
  backward bitstream that interleaves the three FSE states and the extra bits.

```mermaid
flowchart TD
    fr["frame: magic FD2FB528, FHD byte,<br/>window or content size, optional dict ID"] --> b1["block header (3 B)<br/>last bit, type, size"]
    b1 --> lit["literals section<br/>header, Huffman table or Treeless,<br/>1 or 4 streams"]
    b1 --> sq["sequences section<br/>count, modes byte (LL, OF, ML),<br/>FSE tables unless Predefined or Repeat"]
    sq --> bs["one backward bitstream:<br/>3 FSE states + extra bits"]
    lit --> ex["execute each sequence:<br/>copy LL literals, then copy ML bytes from offset"]
    bs --> ex
    ex --> rep["update repeat offsets 1, 2, 3"]
    rep --> ex
    ex --> nb["next block, or checksum (low 32 bits of XXH64)"]
```

**Sequences.** A sequence is `(literal_length, match_length, offset)`. Each value is turned into a **code**
plus **extra bits**, like DEFLATE's length codes: 36 literal-length codes, 53 match-length codes, and offset
codes that equal the number of extra bits (the offset's log2). Only the codes are FSE-coded. The extra bits are
written raw. `ZSTD_decodeSequence` (`zstd_decompress_block.c:1237`) shows the decoder's whole inner step. It
loads three table entries `{baseValue, nbAdditionalBits, nextState, nbBits}`, adds the raw extra bits, and
advances three FSE states. Then `ZSTD_execSequence` (`:1009`) copies literals with an unconditional
`ZSTD_copy16` and the match with `ZSTD_wildcopy`, the same over-copy idea as LZ4.

**Repeat offsets.** Structured data repeats at the *same distance* over and over: columns, fixed-size
records, the same field in every JSON line. zstd keeps the last 3 offsets. Offset values 1-3 mean "repeat
offset 1/2/3" and cost almost nothing. If the literal length is 0 they are shifted by one, and 3 means "repeat1
− 1" (`zstd_compression_format.md:924-990`). The decoder code (`zstd_decompress_block.c:1290-1321`) does the
rotation without a table. Encoders try the repeat offset first, before any hash lookup (`zstd_fast.c`, "check
repcode at ip[2]").

**Experiment: a frame by hand.** `zstd -19` on the 49-byte string `"abc"×8 + " hello hello hello world\n"`,
then my `zstdparse.py`:

```
00000000: 28b5 2ffd 2431 bd00 0078 6162 6320 6865  (./.$1...xabc he
00000010: 6c6c 6f77 6f72 6c64 0a02 0029 47f1 7343  lloworld...)G.sC
00000020: 120c e7a6                                ....
magic 0xFD2FB528  FHD=0x24: FCS_flag=0 single_segment=1 checksum=1 dictID_flag=0
frame content size 49 (1 bytes)
@6: block header bd0000 last=1 type=Compressed size=23
   literals: type=Raw regenerated=15 compressed=15 header=1B streams=0
   sequences: count=2  LL=Predefined OF=Predefined ML=Predefined; sequence bitstream+tables=5 B
@32: content checksum 120ce7a6 (low 32 bits of XXH64)
```

The 15 literals are `abc helloworld\n`. From the lengths, the two sequences must be (LL 3, offset 3, ML 21)
and (LL 6 `" hello"`, offset 6, ML 13), followed by the 6 trailing literals `world\n`. I inferred this from the
sizes and did not decode the 5-byte FSE bitstream by hand. With only two sequences, the encoder chose the
**Predefined** FSE tables (`ZSTD_selectEncodingType`, `zstd_compress_sequences.c:158`). Sending a table would
cost more than the whole bitstream. `zstd -lv tiny.zst` agrees: `Window Size: 49 B`, `Compressed Size: 36 B`, `Check: XXH64 a6e70c12` (the
bytes `12 0c e7 a6` read little-endian). The same input
with `--no-check` is 32 bytes.

On a 300 KB slice of the JSON logs at level 3, the first block (128 KiB) has 21,928 literals (16.7% of the
bytes), Huffman-coded in 4 streams to 11,692 B (4.27 bits per literal). It also has 4,389 sequences, all three
fields `FSE_Compressed`, in 11,960 B (21.8 bits per sequence, average match about 25 bytes). The last block uses
**Treeless** literals: it reuses the previous Huffman table.

**Experiment: one parameter, minMatch.** Section 8 found that on the JSON logs zstd -1 (6.056×) beats
-2, -3, -4 and -5. The level table explains it. `clevels.h:29-33` gives level 1 `minMatch` (column L) 7, and
levels 3-5 get 5. I tested by overriding only that parameter with zstd 1.5.4 (`--zstd=mml=N`):

| setting | logs.json bytes | linux.tar bytes |
|---|---|---|
| `-1` (mml 7) | 1,695,950 | 1,763,198 |
| `-1 --zstd=mml=5` | 1,780,396 | not run |
| `-3` (mml 5) | 1,773,071 | 1,556,920 |
| `-3 --zstd=mml=7` | 1,709,385 | 1,603,471 |
| `-5 --zstd=mml=7` | 1,620,911 (vs 1,713,153) | not run |
| `-12 --zstd=mml=7` | 1,447,996 (vs 1,540,551) | not run |

Each log line carries 48 random hex digits (trace and span IDs). In the hex, 5- and 6-byte "matches" happen by
chance. A non-optimal parser takes them, and each costs more bits than the Huffman-coded hex literals it
replaces. My inference: with minMatch 7 those chance matches are skipped. On C source the effect reverses
(+3% with mml 7). Levels are tuned on a mix of corpora. For one known data shape, a single parameter can be worth
several levels: `-5 --zstd=mml=7` (1,620,911 B) is as small as plain `-7` (1,618,026 B in the `zstd -b` run).

**Long-distance matching (`--long`).** The normal match finders only see the window: 512 KiB to 8 MiB for
levels 1-19 (column W in `clevels.h`). `zstd_ldm.c` adds a second matcher for far repeats. A **gear rolling hash**
selects about one position in 2^7 (`LDM_HASH_RLOG 7`) as an anchor, and the hash of the 64 bytes there
(`LDM_MIN_MATCH_LENGTH 64`) goes into a bucketed table. Long matches found this way are handed to the regular
block compressor as pre-made sequences (`ZSTD_ldm_blockCompress`, `:685`). `--long` defaults to a 128 MiB
window (`ZSTD_LDM_DEFAULT_WINDOW_LOG` = `ZSTD_WINDOWLOG_LIMIT_DEFAULT 27`). The decoder must also allocate that
window. Decoders refuse frames above 2^27 unless told otherwise (`--long=31` or `--memory`).

**Experiment: distant repeats.** `twice.tar` = silesia.tar concatenated with itself (36.3 MB; the repeat is 18 MB
away):

```mermaid
xychart-beta
    title "18 MB repeated at distance 18 MB: ratio"
    x-axis ["gzip -6", "brotli 5", "zstd 3", "xz -6", "zstd 19", "zstd 3 long", "brotli 5 lw26", "zstd 19 long"]
    y-axis "ratio" 0 --> 9
    bar [3.209, 3.534, 3.165, 4.319, 4.117, 6.357, 7.068, 8.234]
```

| command | bytes | CPU s | window |
|---|---|---|---|
| `zstd -3` | 11,458,625 | 0.24 | 2 MiB |
| `zstd -3 --long=27` | 5,705,773 | 0.17 | 34.6 MiB (= content size) |
| `zstd -19` | 8,809,240 | 17.1 | 8 MiB |
| `zstd -19 --long=27` | 4,404,715 | 7.5 | 34.6 MiB |
| `gzip -6` | 11,302,307 | 1.48 | 32 KiB |
| `xz -6` | 8,397,800 | 14.6 | 8 MiB dictionary |
| `brotli -q 5` | 10,264,125 | 0.98 | 4 MiB (lgwin 22) |
| `brotli -q 5 --large_window=26` | 5,131,643 | 0.68 | 64 MiB |

With `--long` the ratio doubles, and level 19 even gets 2.3× *faster*. The second half becomes a few huge
matches, and the optimal parser has nothing left to search. Each line's ratio for one copy matches its single-file
ratio, so none of the default windows saw the repeat. Brotli's "large window" mode (not part of RFC 7932) works
the same way.

**Dictionaries for small data.** A 200-byte message has no history to match against, and a fresh Huffman or FSE
table costs more than it saves. A **dictionary** pre-loads both. It is a blob of typical content that the encoder
and decoder treat as already-seen history, plus pre-built entropy tables and starting repeat offsets.
`zstd --train` builds one from samples. The CLI offers the COVER, fastCover and legacy trainers
(`--train-cover`, `--train-fastcover`, `--train-legacy`). Frames that used a dictionary carry its 32-bit ID.

**Experiment: 1,000 training messages, 200 test messages** (generated JSON events, 189.8 B average; each test
message compressed as its own frame; `zstd --train train/*.json --maxdict=16384`):

| codec | total bytes for 200 messages | per message | ratio |
|---|---|---|---|
| raw | 37,960 | 189.8 | 1.00 |
| lz4 (CLI frame) | 41,710 | 208.6 | 0.91 |
| gzip -9 | 34,009 | 170.0 | 1.12 |
| raw DEFLATE level 9 (no header) | 30,409 | 152.0 | 1.25 |
| zstd -3 (no checksum) | 32,231 | 161.2 | 1.18 |
| zstd -19 | 31,634 | 158.2 | 1.20 |
| brotli -q 11 | 28,163 | 140.8 | 1.35 |
| **zstd -3 + dictionary** | **13,402** | **67.0** | **2.83** |
| **zstd -19 + dictionary** | **12,841** | **64.2** | **2.96** |

```mermaid
xychart-beta
    title "200-byte JSON messages: bytes per message"
    x-axis ["raw", "lz4", "gzip -9", "zstd 19", "brotli 11", "zstd 3 + dict", "zstd 19 + dict"]
    y-axis "bytes" 0 --> 220
    bar [189.8, 208.6, 170.0, 158.2, 140.8, 67.0, 64.2]
```

Parsing one dictionary frame shows where the savings come from:

```
FHD=0x23: single_segment=1 checksum=0 dictID_flag=3   dictionary id 82527981
block: Compressed size=58
   literals: type=Treeless regenerated=58 compressed=36 header=3B streams=1
   sequences: count=7  LL=Repeat OF=Repeat ML=Repeat; sequence bitstream+tables=17 B
```

The block reuses the dictionary's Huffman table (`Treeless`) and all three FSE tables (`Repeat`), so no
table is sent. 7 sequences copy the JSON skeleton out of the dictionary. What remains is 58 literal bytes: mostly
the random UUID and numbers. The 4-byte dictionary ID is overhead; `--no-dictID` takes the frame from 71 to 67
bytes. This is the case dictionaries were built for: many small records of the same shape, such as
RocksDB's per-file dictionaries or RPC payloads.

## 7. Brotli and xz: context modeling, a built-in dictionary, and the range coder

**Brotli's static dictionary.** RFC 7932 Appendix A defines a 122,784-byte dictionary that every decoder
contains (`c/common/dictionary.bin`). It holds 13,504 words of length 4-24. For each length L there are
2^`size_bits_by_length[L]` words (`dictionary.c:21-27`): 1,024 four-letter words, 512 thirteen-letter ones,
and so on. I read it with Python:

```
len 4:  ['time', 'down', 'life', 'duke', ...]          len 9:  ['resources', 'countries', 'questions', ...]
len 13: ['entertainment', 'understanding', ' = function()', ...]
len 24: ['<script type="text/javas', '" style="display:none;">', 'document.getElementById(', ...]
words 13504 bytes 122784
```

A match may point *past* the window into this dictionary. The distance encodes the word index and one of 121
**transforms** (`kTransformsData`, `transform.c:40`, 121 entries; RFC 7932 Appendix B). Examples:
uppercase the first letter, add a suffix such as `"ing "` or `". "`, drop the last k letters. The encoder finds candidates with
`BrotliFindAllStaticDictionaryMatches` (`static_dict.c:497`).

**Experiment: small text with and without a built-in dictionary** (single strings, no custom dictionaries):

| input | raw | DEFLATE 9 (raw) | zstd 19 (6 B frame header + 3 B block header) | brotli 11 |
|---|---|---|---|---|
| English sentence | 117 | 89 | 91 | **40** |
| small HTML page | 139 | 114 | 120 | **49** |
| JSON event from section 6 | 191 | 150 | 155 | 141 |

On English and HTML, Brotli is 2.3× smaller than zstd: the words and tags are already in every decoder. On my
JSON event the field names are not English words, and Brotli gains little. That case calls for a trained zstd
dictionary (64 B).

**Context modeling.** Huffman codes one symbol at a time with one table. Brotli keeps up to 256 literal
Huffman tables and picks one for each literal from a **context**: a 6-bit value computed from the previous two
bytes. `context.h` defines four context modes. `CONTEXT_UTF8` classifies the last byte as space, punctuation,
digit, upper/lowercase vowel or consonant, and so on (16 classes). The byte before it falls into 4 classes. The
context is `lut[p1] | lut[p2 + 256]` (`BROTLI_CONTEXT`, `context.h:110`). A **context map** then merges
similar contexts onto shared tables. After a space, the next byte is likely a lowercase consonant; after `"`, it
is likely a letter or `:`; each case gets its own table. The encoder enables this from quality 5
(`MIN_QUALITY_FOR_CONTEXT_MODELING 5`, `quality.h:27`; `DecideOverLiteralContextModeling`, `encode.c:433`). It
chooses `CONTEXT_SIGNED` instead of UTF-8 for non-text only at quality ≥ 10 (`ChooseContextMode`, `encode.c:495`).
Distances get a cache of the last 4 used and 16 "short codes" relative to them (`BROTLI_NUM_DISTANCE_SHORT_CODES
16`), a richer form of zstd's repeat offsets. Quality 10-11 switch the hasher to a binary tree (`ChooseHasher`:
`quality > 9 → type 10`, `quality.h:177`) and run the Zopfli-style optimal parser. That is why brotli 11 was the
slowest compressor measured (0.6-0.7 MB/s). It produced the smallest output on logs.json (8.12×) and linux.tar
(5.29×).

**xz / LZMA.** LZMA codes *everything* as binary decisions through the adaptive range coder from section 3:
"is this a match?", "is it a repeat?", each bit of the literal, each bit of the length. Every decision has its
own probability, chosen by context:

- a 12-state machine of what came recently, such as literal after match or rep after literal (`STATES 12`,
  `lzma_common.h:72`);
- the position modulo 2^`pb` (default `pb=2`, 4-byte alignment for binary data; defaults from `man xz`);
- for literals, the top `lc=3` bits of the previous byte. Right after a match, the literal is coded *against the
  byte at rep0* ("matched literal", `literal_matched`, `lzma_encoder.c:23`). That byte is known to differ from
  the byte at rep0, or the match would have continued, but it often shares its high bits;
- 4 repeat distances (`REPS 4`) and a minimum match of 2 (`MATCH_LEN_MIN 2`).

The presets (`lzma_encoder_presets.c`) map the level to dictionary size and search. Presets 0-3 are "fast
mode" with hash chains (`hc3`/`hc4`, depth 4-48) and dictionaries of 256 KiB-4 MiB. Presets 4-9 are "normal
mode" (an optimal-style parser with price tables, `lzma_encoder_optimum_normal.c`) with `bt4` and dictionaries
of 4 MiB-64 MiB (`dict_pow2[] = {18, 20, 21, 22, 22, 23, 23, 24, 25, 26}`). `xz -lvv` on my linux.tar.xz showed
`--lzma2=dict=8MiB`, "Memory needed: 9 MiB". I did not run `-9` in the benchmark: its 64 MiB binary-tree match
finder needs 674 MiB to compress (the preset table in `man xz` 5.4.1), which exceeds this VM's 500 MB budget.

The result is xz's place on the chart: the best ratio on Silesia (4.32×, ahead of brotli 11's 4.25× and zstd
-19's 4.13×) at 2.4 MB/s, with decode at 58-130 MB/s, 13-21× slower than zstd -1. The decoder spends
one serial range-coder step per *bit* of every literal and length.

## 8. Levels are search effort: the speed/ratio frontier

**Every level changes only the encoder's search.** Each codec's "level" picks parameters from a table:

| codec | table | what grows with the level |
|---|---|---|
| zlib | `configuration_table` (`deflate.c:112`) | chain steps 4→4096, lazy matching from level 4 |
| LZ4HC | `k_clTable` (`lz4hc.c:97`) | 2→256 chain attempts, optimal parser at 10-12 |
| zstd | `ZSTD_defaultCParameters` (`clevels.h`) | window 2^19→2^27, hash/chain tables 2^13→2^27, search 1→9 (log2 attempts), strategy fast → dfast → greedy → lazy → lazy2 → btlazy2 → btopt → btultra → btultra2; 4 tables by input size (> 256 KiB, ≤ 256 KiB, ≤ 128 KiB, ≤ 16 KiB) |
| Brotli | `quality.h` | hasher type, block splitting (q4+), context modeling (q5+), Zopfli + binary tree (q10-11) |
| xz | `lzma_encoder_presets.c` | dictionary 256 KiB→64 MiB, hc3/hc4 → bt4, fast → normal parser, `nice_len` |

The decoder is identical at every level. In the table below, decode speed moves much less than compression
speed, and for LZ4HC, Brotli and xz it rises with the level: higher levels emit fewer, longer sequences.

**Experiment: the full matrix.** `bench.py`: 4 corpora × 18 codec settings, in-process, CPU time per call, best
of 2 interleaved rounds for compression and of 3 calls for decompression. Every output was round-trip-verified.
Peak RSS was 327 MB.

| codec | level | linux.tar ratio | c MB/s | d MB/s | logs.json ratio | c MB/s | d MB/s | silesia.tar ratio | c MB/s | d MB/s |
|---|---|---|---|---|---|---|---|---|---|---|
| lz4 | fast | 2.406 | 454 | 2,611 | 3.267 | 867 | 3,314 | 2.072 | 445 | 1,386 |
| lz4hc | 9 | 3.363 | 37 | 2,591 | 4.592 | 56 | 3,842 | 2.821 | 21 | 972 |
| lz4hc | 12 | 3.395 | 19 | 2,884 | 4.616 | 30 | 4,049 | 2.851 | 11 | 870 |
| zstd | -5 | 2.379 | 519 | 2,148 | 3.661 | 1,178 | 2,947 | 2.080 | 440 | 1,634 |
| zstd | 1 | 3.458 | 435 | 1,683 | 6.056 | 853 | 2,357 | 2.825 | 365 | 1,131 |
| zstd | 3 | 3.921 | 255 | 1,546 | 5.789 | 393 | 2,292 | 3.182 | 190 | 1,013 |
| zstd | 6 | 4.413 | 98 | 1,644 | 6.195 | 134 | 2,169 | 3.456 | 77 | 1,117 |
| zstd | 12 | 4.685 | 28 | 1,515 | 6.663 | 45 | 2,001 | 3.700 | 28 | 1,267 |
| zstd | 19 | 5.203 | 3.0 | 1,353 | 7.948 | 2.3 | 3,255 | 4.125 | 2.5 | 930 |
| zlib | 1 | 3.168 | 117 | 306 | 4.626 | 204 | 498 | 2.733 | 87 | 212 |
| zlib | 6 | 3.932 | 36 | 333 | 5.760 | 86 | 540 | 3.210 | 27 | 256 |
| zlib | 9 | 3.950 | 22 | 320 | 6.008 | 26 | 556 | 3.253 | 12 | 297 |
| brotli | 1 | 3.501 | 222 | 380 | 5.605 | 455 | 782 | 2.827 | 258 | 348 |
| brotli | 5 | 4.502 | 40 | 528 | 6.448 | 75 | 655 | 3.547 | 49 | 415 |
| brotli | 9 | 4.819 | 12 | 592 | 6.816 | 20 | 681 | 3.779 | 7.2 | 371 |
| brotli | 11 | **5.291** | 0.7 | 589 | **8.117** | 0.6 | 629 | 4.246 | 0.7 | 302 |
| xz | 0 | 3.819 | 28 | 86 | 5.319 | 41 | 129 | 3.322 | 19 | 58 |
| xz | 6 | 5.279 | 2.7 | 130 | 7.518 | 3.2 | 114 | **4.319** | 2.4 | 89 |

The Pareto view on Silesia, ordered by compression speed. Each bar is the ratio, and the label gives the
codec, level and compression MB/s (CPU):

```mermaid
xychart-beta horizontal
    title "silesia.tar: ratio, fastest at top"
    x-axis ["lz4 fast, 445 MB/s", "zstd 1, 365", "brotli 1, 258", "zstd 3, 190", "zlib 1, 87", "zstd 6, 77", "brotli 5, 49", "zstd 12, 28", "zlib 6, 27", "xz 0, 19", "brotli 9, 7.2", "zstd 19, 2.5", "xz 6, 2.4", "brotli 11, 0.7"]
    y-axis "compression ratio" 0 --> 4.5
    bar [2.07, 2.83, 2.83, 3.18, 2.73, 3.46, 3.55, 3.70, 3.21, 3.32, 3.78, 4.13, 4.32, 4.25]
```

A real scatter plot with a log-scale speed axis, both corpora, generated from the same JSON results:

![Ratio vs compression speed (CPU), silesia.tar and logs.json](images/62-compression-pareto.svg)

What the frontier shows:

- **zstd and brotli form the frontier** from about 20 to 450 MB/s. zlib is dominated at every point: zstd -1
  beats zlib -9's ratio on logs.json (6.06× vs 6.01×) while compressing 32× faster, and decompresses 4×
  faster. Brotli 1-5 sits just under or on the zstd line.
- **At the slow end**, xz -6 (on Silesia) and brotli 11 (on text) have the best ratios. zstd -19 is close, and it
  decodes 10× faster than xz.
- **At the fast end**, on Silesia, LZ4 and zstd -5 are equal on compression (440-445 MB/s, 2.07-2.08×). LZ4 keeps the decode lead on text-like data (2.6-3.3 GB/s vs 1.7-2.4 for zstd -1).
- **Ratios depend on the data**: the logs compress 6-8×, the binary-heavy Silesia mix 2-4×. The order of codecs
  stays mostly the same. The zstd 1-vs-3 inversion on logs (section 6) is the exception.

The Loki chunk measurements in [26-log-trace-storage.md](26-log-trace-storage.md) show the same ranking on real
log chunks: snappy < lz4 < gzip < zstd.

## Things that make modern compressors special

- **Two separable problems.** LZ77 matching finds structure. Entropy coding prices it. Every codec is a choice
  of matcher (hash, chain, row, tree), parser (greedy, lazy, optimal) and coder (none, Huffman, range, ANS).
- **The decoder is fixed. The encoder is a search.** Levels only buy search: zstd 1 → 19 was 145-370× slower to
  compress here for +31-50% ratio, while decode speed moved by −20% to +38%.
- **ANS made fractional bits cheap.** tANS reached 0.288 bits per symbol on a 95/5 source where Huffman is stuck
  at 1.0, and its decoder is a table lookup plus a bit read with no multiply. zstd uses Huffman for literals
  (close to optimal there and faster) and FSE for the skewed sequence codes.
- **Formats built for wide copies.** LZ4's end-of-block rules and zstd's `WILDCOPY_OVERLENGTH` let the decoder
  copy 16-64 bytes without checking the length, because the format guarantees slack. That is how decoding
  reaches 1-4 GB/s on one core.
- **Repeat offsets** turn "same field, same distance" into near-zero-cost matches. Brotli generalizes them with
  a distance cache and short codes. LZMA keeps 4.
- **Priors for small inputs.** Brotli's 122 KB built-in dictionary (2.3× smaller than zstd on a 117-byte English
  sentence) and zstd's trained dictionaries (2.4-2.5× smaller on 190-byte JSON) both supply history and tables
  that a small message cannot carry itself.
- **Incompressible input costs almost nothing.** Every format has a raw or stored escape: zstd adds 196 bytes to
  8 MB of random data, and the match finders speed up when nothing matches.

## Where to start reading

1. `zstd/doc/zstd_compression_format.md` (RFC 8878): frames (`:107`), blocks, literals (`:449`), sequences
   (`:647`), repeat offsets (`:924`), FSE tables (`:1067`). It is readable end to end and explains the ideas
   behind the code.
2. Collet's FSE posts ("FSE decoding: how it works", then "distributing symbol values", "FSE encoding: how it
   works"), and then `zstd/lib/common/fse.h:428-565` (encode and decode inline functions) and
   `lib/compress/fse_compress.c:68` (`FSE_buildCTable_wksp`). Duda's arXiv:1311.2540 for the theory.
3. `lz4/doc/lz4_Block_format.md` (one page), then `lz4/lib/lz4.c`: `LZ4_compress_generic_validated` (`:999`) and the
   fast decode loop in `LZ4_decompress_generic` (`:2211`).
4. `zstd/lib/compress/zstd_fast.c:192` (the simplest match finder, with pipelined hashing), `zstd_lazy.c:1560`
   (lazy parsing, the gain formula at `:1701`), `zstd_opt.c:1077` (optimal parsing with prices), and `clevels.h`
   (what each level means).
5. `zstd/lib/decompress/zstd_decompress_block.c`: `ZSTD_decodeSequence` (`:1237`) and `ZSTD_execSequence`
   (`:1009`).
6. RFC 1951 and `zlib/deflate.c` (`configuration_table` `:112`, `longest_match` `:1418`, `deflate_slow` `:1991`),
   `trees.c` (`gen_codes` `:203`, `_tr_flush_block` `:997`), `inffast.c:50`.
7. RFC 7932 and `brotli/c/common/context.h` (the context table comment), `c/enc/quality.h`, `c/enc/encode.c:433-505`.
8. `xz/src/liblzma/rangecoder/range_decoder.h:144-260` (the range coder in 20 lines of macros) and
   `lzma/lzma_encoder_presets.c`.
9. Try it:
   ```bash
   zstd -b1 -e19 -i1 yourfile               # built-in benchmark of levels 1..19
   zstd -19 -f x -o x.zst && zstd -lv x.zst # frame info
   zstd --train samples/* -o dict && zstd -D dict small.json
   zstd -3 --long=27 big.tar                # far repeats
   zstd -3 --zstd=mml=7 logs.json           # tune one parameter
   ```

---

[← 61. LMDB and bbolt](61-lmdb-bbolt.md) · [Index](README.md) · [63. Flink →](63-stream-processing-flink.md)

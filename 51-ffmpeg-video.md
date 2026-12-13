# FFmpeg and video compression: how H.264 squeezes 415 MB into 3.6 MB (with notes on HEVC and AV1)

Source read: `FFmpeg/FFmpeg` at `200a98d` (2026-11-03; `libavcodec/version_major.h` says
libavcodec **63**, `version.h` minor 26; the `RELEASE` file says `8.0.git`). It is a blobless sparse
checkout of `libavcodec/h264*`, `libavcodec/x86/h264*`, `cabac*`, `hevc/`, `allcodecs.c`,
`pthread_frame.c`, `libavformat/{demux,mov,seek}.c`, `libavutil/{buffer,frame,cpu}.c`,
`libavfilter/{avfiltergraph,vf_codecview}.c`, `fftools/ffmpeg*.c`, and `tests/checkasm/h264*`. I also
read `videolan/x264` at `0480cb0` (2025-09-10, shallow clone): `encoder/{analyse,me,rdo,ratecontrol}.c`
and `common/base.c`. Concepts follow the H.264 spec (ITU-T H.264) and Iain Richardson's *The H.264
Advanced Video Compression Standard*. Where I rely on them rather than code, I say so.

Experiments: Debian bookworm's **ffmpeg 5.1.9** (libavcodec 59.37.100), with **libx264 0.164.3095**,
**libx265 3.5**, **SVT-AV1 1.4.1**, **libaom 3.6.0** and **dav1d 1.0.0** (all already installed in the
VM). I also used **PyAV 18.1.0** (pip, in a venv; it bundles its own libavcodec 62.28) to read motion
vectors, and `perf` with the `libavcodec59-dbgsym` package (added temporarily from `debian-debug`,
removed afterwards) for symbol names. The test clip is **Big Buck Bunny, 720p, 10 s**
(CC-BY Blender Foundation; the `Big_Buck_Bunny_720_10s_5MB.mp4` file from test-videos.co.uk). It is
H.264 High profile, 300 frames at 30 fps, 4.0 Mb/s. I decoded it once to a raw `ref.y4m`
(414,721,861 bytes). Every encode reads that file, and every PSNR/SSIM is measured against it.
Caveat: the "original" is itself a lossy H.264 decode, so its artifacts count as content.
**Version gap:** the source I read is about 3.5 years and three major versions newer than the binary
I ran. The H.264 decoder core has barely changed. The `ffmpeg` command-line tool changed a lot
(see section 1). The VM has **1 vCPU** shared with other jobs (one was compiling llama.cpp during
my runs), so I report **CPU time** (user+sys from `/usr/bin/time`, or `-benchmark` utime, best of
3 for decodes), not wall time. CPU times still moved by about ±12% between repeats.

## What it is

**FFmpeg** is the Swiss army knife of audio and video. It is a set of C libraries plus a
command-line tool. Almost every video you have watched passed through it, or through code that
learned from it: YouTube's and Netflix's encode farms, VLC, Chrome's and Firefox's software
decoders, OBS, Handbrake, Jellyfin. It contains its own decoders for hundreds of formats. It
wraps outside encoders such as x264, x265, SVT-AV1 and libaom. And it does all the plumbing:
containers, timestamps, pixel formats and filters.

| Library | Job | Example from this note |
|---|---|---|
| `libavformat` | containers: split a file into **packets** (demux), and write them back (mux) | `mov.c` reads MP4's `stts`/`ctts`/`stss` tables |
| `libavcodec` | **codecs**: packets → **frames** (decode) and frames → packets (encode) | `h264dec.c`, `h264_cabac.c`, `x86/h264_idct.asm` |
| `libavfilter` | graphs of filters on frames (scale, crop, overlay, `psnr`, `codecview`) | `avfiltergraph.c` |
| `libavutil` | shared basics: refcounted buffers, `AVFrame`, pixel formats, rational time bases, CPU flags | `buffer.c`, `frame.c`, `cpu.c` |
| `libswscale`, `libswresample` | pixel-format and audio-sample conversion | (auto-inserted by filter graphs) |
| `fftools/ffmpeg*.c` | the `ffmpeg` CLI: wires the above into a transcode pipeline | `ffmpeg_sched.c` |

`allcodecs.c` lists **882** `extern const FFCodec` entries (decoders and encoders, native and wrapped).

**Video compression** is the other half of this note. A raw 720p frame in the usual YUV 4:2:0
format is 1280 × 720 × 1.5 = 1,382,400 bytes. At 30 frames per second that is 41 MB/s, so my
10-second clip is 415 MB. The x264 encode at default settings is **3.6 MB, a factor of 115**.
And at 39 dB PSNR it is hard to tell from the source by eye. Where do the 115× come from?

- **Throw away what eyes don't see**: colour detail (chroma subsampling, 2×) and fine detail
  in busy areas (quantization).
- **Predict, then send only the error**: from neighbouring pixels in the same frame (intra
  prediction), and above all from other frames (motion compensation). In my clip, temporal
  prediction alone is worth **11×**.
- **Squeeze the remaining symbols with an adaptive entropy coder** (CABAC). It is a cousin of
  the dictionary and bit-packing tricks in [11-columnar-analytics.md](11-columnar-analytics.md),
  but it learns probabilities bit by bit.

Analogy: a codec is a flip-book artist who, instead of redrawing each page, writes "same as page
4, but move this 16×16 patch 3 pixels left, and add this small correction". The decoder redraws
the flip-book from those instructions. It must get **bit-exactly** the same pictures as the
encoder had in mind, or the errors pile up from frame to frame.

```mermaid
flowchart TD
    file["input.mp4 (container)"] --> demux["Demuxer, libavformat<br/>mov.c parses the moov tables<br/>av_read_frame()"]
    demux -- "AVPacket: compressed bytes,<br/>pts, dts, time_base, key flag" --> dec["Decoder, libavcodec<br/>avcodec_send_packet()<br/>avcodec_receive_frame()"]
    dec -- "AVFrame: YUV planes, pts, pict_type<br/>(refcounted buffers from libavutil)" --> filt["Filter graph, libavfilter<br/>buffersrc, scale/crop/..., buffersink"]
    filt -- "AVFrame" --> enc["Encoder, libavcodec<br/>native, or a wrapper around x264/x265/SVT-AV1<br/>avcodec_send_frame()<br/>avcodec_receive_packet()"]
    enc -- "AVPacket" --> mux["Muxer, libavformat<br/>av_interleaved_write_frame()"]
    mux --> out["output.mp4 / .mkv / .ts"]
    demux -. "stream copy (-c copy):<br/>packets skip decode and encode" .-> mux
```

## 1. The pipeline: packets, frames, timestamps, and refcounted buffers

**Packets and frames.** Two structs carry everything. An `AVPacket` is a piece of *compressed*
data for one stream, usually one coded picture. An `AVFrame` is a *decoded* picture: up to 8
plane pointers and line strides (`libavutil/frame.h:500` `uint8_t *data[AV_NUM_DATA_POINTERS]`,
`:524` `int linesize[...]`). Packets come with two timestamps (`libavcodec/packet.h:595-609`):

> `pts`: "Presentation timestamp in AVStream->time_base units; the time at which the
> decompressed packet will be presented to the user."
> `dts`: "Decompression timestamp ... the time at which the packet is decompressed."
> "pts MUST be larger or equal to dts as presentation cannot happen before decompression, unless
> one wants to view hex dumps."

Timestamps are integers in a per-stream **time base**, a rational number (`AVRational`). This
MP4's video time base is 1/15360 s, so one frame at 30 fps is 512 ticks. Integers plus a rational
base avoid float drift over hours of video. In MP4, `mov.c` builds both timestamps from tables
in the `moov` box: `stts` (time-to-sample, the DTS deltas; `mov_read_stts`, `mov.c:3830`), `ctts`
(composition offset, PTS − DTS; `:3999`), `stss` (which samples are keyframes; `:3682`) and
`elst` (edit list, which shifts the timeline; `:6774`). They are all registered in the atom
table at `mov.c:10306-10347`.

**Experiment: PTS vs DTS in the downloaded clip.** `ffprobe -show_entries packet=pts,dts,size,flags`:

```
pts   dts    size    flags        what it is (from -show_frames)
0     -1024  329246  K_           I frame
3072  -512   38232   __           P frame, shown 6th
1536  0      3776    __           B frame used as a reference (B-pyramid)
512   512    882     __           B
1024  1024   1115    __           B
2048  1536   1923    __           B
2560  2048   1887    __           B
5632  2560   50589   __           next P
```

Packets arrive in **decode order**. The P frame that is *shown* sixth is *decoded* second, because
the B frames between them need it as a reference. DTS starts at −1024 (two frames early), so
that PTS can start at 0 while DTS ≤ PTS always holds. The decoder has to hold frames back and
reorder them. FFmpeg's H.264 decoder does it in `h264_select_output_frame`
(`h264_slice.c:1313`): it keeps `delayed_pic[]` sorted by picture order count (POC) and outputs
the lowest one once more than `has_b_frames` frames are waiting. Here `ffprobe` reports
`has_b_frames=2`. This is why every decoder has **latency**: send a packet, and you may get
nothing back yet. That is also why the API is two calls in a loop, not one function. The CLI does
it in `fftools/ffmpeg_dec.c:719` (`avcodec_send_packet`) and `:749`
(`avcodec_receive_frame_flags`, looped "until done"). Encoders mirror it at `ffmpeg_enc.c:722`
and `:734`.

**Refcounted buffers.** Video frames are big (1.4 MB here). They are passed around by reference
counting, not by copying. `AVBuffer` (`libavutil/buffer_internal.h:38-60`) holds `data`, `size`,
an `atomic_uint refcount` and a `free` callback. Each user holds an `AVBufferRef`.
`av_buffer_ref` (`buffer.c:104-115`) mallocs a new small ref and does
`atomic_fetch_add_explicit(&buf->buffer->refcount, 1, memory_order_relaxed)`. Unref
(`buffer_replace`, `:118-137`) does a `fetch_sub` with `acq_rel`, and whoever drops it to zero
calls `free`. A buffer is writable only if you hold the only reference
(`av_buffer_is_writable`, `:148-154`: `refcount == 1`). So `av_frame_ref` (`frame.c:281`) just
refs each plane's buffer (`:315-323`), and `av_frame_make_writable` (`frame.c:555`) copies only
when someone else still holds a reference. That is **copy-on-write**. Decoders get their
picture memory from `AVBufferPool`s (`avcodec_default_get_buffer2` in `get_buffer.c:122-196`), so the same few 1.4 MB buffers are reused for the whole file.
In the H.264 decoder, a reference picture stays alive as long as the DPB (decoded picture
buffer) *or* any downstream consumer holds a ref. This is the same refcount-and-pool pattern as
in [35-allocators.md](35-allocators.md).

**Filter graphs** negotiate formats before any frame flows. `avfilter_graph_config`
(`avfiltergraph.c:1480`) runs `query_formats` (`:551`). If two linked filters have no pixel
format in common, it inserts the filter's `conversion_filter` (normally `scale`) automatically
(`:598-627`). This is why `ffmpeg -i x.mp4 -vf something out.png` "just works" across
YUV and RGB.

**The CLI is a graph of threads now.** In the 2026 source, `fftools/ffmpeg_sched.h:30-77`
explains the design. Demuxers, decoders, filter graphs, encoders and muxers each run in their
own thread. They "communicate only with the scheduler and not with each other", the graph "is a
directed acyclic graph (absence of cycles is checked at startup)", and the scheduler keeps
outputs "in sync (i.e. at the same DTS)" by throttling the reads from each demuxer. The queues
between nodes are short: `DEFAULT_PACKET_THREAD_QUEUE_SIZE 2` and `DEFAULT_FRAME_THREAD_QUEUE_SIZE 2`
(`:257`, `:262`). The 5.1.9 binary I ran predates this. The threaded CLI shipped in FFmpeg 7.0,
according to its release announcement (I did not check that in code history). In 5.1, one
thread ran the transcode loop, and only the codecs had internal threads.

## 2. Spatial redundancy: YUV 4:2:0, intra prediction, integer transform, quantization

The pixel format is the first, and free, compression step. `AV_PIX_FMT_YUV420P` is "planar YUV
4:2:0, 12bpp, (1 Cr & Cb sample per 2x2 Y samples)" (`libavutil/pixfmt.h:73`). Y is brightness.
Cb and Cr are colour differences, stored at half resolution in each direction, because the eye
resolves brightness detail much better than colour detail. So 12 bits per pixel instead of 24
for RGB: 1,382,400 bytes per 720p frame instead of 2,764,800. All the coding below works on
**macroblocks** (MBs): 16×16 luma plus two 8×8 chroma blocks. 1280×720 is 80 × 45 = 3,600 MBs.
The SPS dump in section 5 shows `pic_width_in_mbs_minus1 = 79` and `pic_height_in_map_units_minus1 = 44`.

Each block is coded as **prediction + residual**:

```mermaid
flowchart TD
    src["Source macroblock<br/>16x16 Y + 2 x 8x8 chroma"] --> sub(("minus"))
    pred["Prediction<br/>intra: from decoded neighbours<br/>inter: motion-compensated block<br/>from a reference frame"] --> sub
    sub -- "residual" --> dct["4x4 or 8x8 integer transform<br/>(DCT-like, exact in integers)"]
    dct --> q["Quantize: divide by Qstep(QP)<br/>Qstep doubles every 6 QP<br/>THE lossy step"]
    q --> zz["Zigzag scan + entropy coding<br/>(CAVLC or CABAC)"]
    zz --> bits["NAL units in the bitstream"]
    q --> dq["Dequantize + inverse transform<br/>+ prediction = reconstruction<br/>(the encoder runs the decoder too)"]
    dq --> dbk["In-loop deblocking filter"]
    dbk --> dpb["Decoded picture buffer<br/>(reference frames)"]
    dpb -. "used to predict<br/>the next blocks and frames" .-> pred
```

The lower half matters. The encoder predicts from *reconstructed* pixels, the same ones the
decoder will have, never from the original. Otherwise quantization errors would drift. That is
why the decoder must be bit-exact. It is also why the inverse transform is specified in
integers.

**Intra prediction.** Before coding a block, guess it from the already-decoded pixels to its
left and above, then code only the difference. H.264 has nine 4×4 (and 8×8) modes and four
16×16 modes. FFmpeg names them in `h264pred.h:38-51`: `VERT_PRED 0`, `HOR_PRED 1`, `DC_PRED 2`,
`DIAG_DOWN_LEFT_PRED 3`, `DIAG_DOWN_RIGHT_PRED 4`, `VERT_RIGHT_PRED 5`, `HOR_DOWN_PRED 6`,
`VERT_LEFT_PRED 7`, `HOR_UP_PRED 8`, plus edge variants (`LEFT_DC_PRED`, `TOP_DC_PRED`,
`DC_128_PRED`) for blocks at picture or slice borders. The 16×16 set adds `PLANE_PRED8x8`, a
fitted gradient. The simplest mode is four 4-byte stores (`h264pred_template.c:34-45`):

```c
const pixel4 a= AV_RN4PA(src-stride);   // the 4 pixels above
AV_WN4PA(src+0*stride, a);  AV_WN4PA(src+1*stride, a);
AV_WN4PA(src+2*stride, a);  AV_WN4PA(src+3*stride, a);
```

All of them are function pointers in `H264PredContext`. `ff_h264_pred_init` fills them with C
versions, then calls `ff_h264_pred_init_x86` (or the aarch64, ARM, MIPS or LoongArch version,
`h264pred.c:590-600`), which overwrites them with assembly where it exists.

**The transform.** Residuals of natural images are smooth. A DCT moves the energy into a few
low-frequency coefficients. H.264 uses an integer approximation, with rows like (1, 1, 1, 1),
(2, 1, −1, −2), (1, −1, −1, 1), (1, −2, 2, −1) (Richardson ch. 7). It is exactly invertible in
16-bit arithmetic, and the scaling is folded into quantization. The decoder side is
`ff_h264_idct_add` (`h264idct_template.c:33`): two 1-D butterflies, only adds and `>>1`, then
`+32 >> 6` and clip:

```c
const SUINT z0=  block[i + 4*0]     +  (unsigned)block[i + 4*2];
const SUINT z1=  block[i + 4*0]     -  (unsigned)block[i + 4*2];
const SUINT z2= (block[i + 4*1]>>1) -  (unsigned)block[i + 4*3];
const SUINT z3=  block[i + 4*1]     + (unsigned)(block[i + 4*3]>>1);
```

**Quantization** is where information is thrown away. The quantizer parameter QP (0–51 at 8 bits)
picks a step size that **doubles every 6 QP**. FFmpeg builds its dequantization table once per
PPS (`h264_ps.c:623-647`): `shift = ff_h264_quant_div6[q] + 2`, and the multiplier comes from
`ff_h264_dequant4_coeff_init[qp % 6]` (`h264data.c:152-159`: `{10,13,16}`, `{11,14,18}` ... `{18,23,29}`,
three values for the three classes of coefficient position). So the table is six rows and a shift.

**Zigzag.** Coefficients are read from low to high frequency (`h->zigzag_scan`, set up in
`h264_slice.c:760-781`), so the many high-frequency zeros come last, and the entropy coder can say
"the rest are zero" cheaply.

**Experiment: how much of the 115× is intra and how much is temporal?** Same quantizer everywhere
(`-qp 26 -x264-params ipratio=1:pbratio=1`), x264 medium, once with `keyint=1` (every frame is an I
frame) and once normally:

| encode | bytes | ratio vs raw | PSNR-Y |
|---|---|---|---|
| raw `ref.y4m` | 414,721,861 | 1× | ∞ |
| all-intra, QP 26 | 42,781,938 | **9.7×** | 38.31 dB |
| normal I/P/B, QP 26 | 3,844,343 | **108×** | 37.81 dB |

Spatial tools alone (prediction, transform, quantization, CABAC) give about 10×. Using other
frames gives **another 11×** at about the same quality. Video codecs are motion codecs first.

## 3. Temporal redundancy: motion compensation, I/P/B frames, GOPs

**Motion compensation.** For each block of the current frame, the encoder searches a reference
frame for a similar block and sends a **motion vector** (MV) plus the residual. Vectors have
**quarter-pixel** precision: the reference is interpolated between pixels. In the decoder,
`mc_dir_part` (`h264_mb.c:206`) splits the MV into an integer part and a fraction:

```c
const int luma_xy = (mx & 3) + ((my & 3) << 2);          // which of 16 sub-pel positions
ptrdiff_t offset  = (mx >> 2) * (1 << pixel_shift) + (my >> 2) * sl->mb_linesize;
```

`luma_xy` then picks one of 16 `qpel_mc_func`s. Half-pel samples use the spec's 6-tap filter
(1, −5, 20, 20, −5, 1)/32. It is visible in `h264qpel_template.c:88`:
`OP(dst[0], (src[0]+src[1])*20 - (src[-1]+src[2])*5 + (src[-2]+src[3]));`. Quarter-pel samples
average two neighbouring integer or half-pel samples. When an MV points outside the picture,
`emulated_edge_mc` builds a padded copy (the `full_mx < 0 - extra_width ...` test at
`h264_mb.c:236-239`).

**Frame types.** An **I** frame uses only intra prediction. A **P** frame may predict each block
from one earlier frame (list 0). A **B** frame may use list 0, list 1 (usually a *later* frame in
display order) or the average of both. Each list can hold several reference frames (x264 medium:
`ref=3`). A **GOP** (group of pictures) runs from one keyframe (IDR) to the next. An IDR frame
empties the reference list, so decoding can start there.

```mermaid
flowchart LR
    I0["I0<br/>decode 1st<br/>255 KB avg"] --> B2["B2 (reference B)<br/>decode 3rd"]
    P4["P4<br/>decode 2nd<br/>33 KB avg"] --> B2
    I0 --> P4
    I0 --> B1["B1<br/>decode 4th<br/>2.5 KB avg"]
    B2 --> B1
    B2 --> B3["B3<br/>decode 5th"]
    P4 --> B3
```

(Arrows point from a reference to the frame that predicts from it. Display order is
I0 B1 B2 B3 P4. The decode order comes from the x264 encode's packets in section 5.)

**Experiment: frame types and sizes.** `ffprobe -show_frames` on my x264 medium CRF 23 encode
(`bframes=3 b_pyramid=2 keyint=250`, from the SEI options string x264 writes into the stream). The
display-order type string starts `IBBBPBBBPBBBP...`:

| type | count | average size | share of bytes |
|---|---|---|---|
| I | 2 | 257,972 B | 14% |
| P | 76 | 33,214 B | 70% |
| B | 222 | 2,481 B | 15% |

The downloaded source (a different encoder, with up to 5 B frames in a row) has the same shape:
I 336,763 B, P 69,355 B, B 3,176 B on average. **An I frame costs about 8 P frames or 100 B
frames.** The second I frame in my encode is at 8.33 s. That is a scene cut that x264 detected,
not the `keyint=250` limit.

```mermaid
xychart-beta
    title "x264 medium CRF 23: average coded size per frame type (KB)"
    x-axis ["I frame (2)", "P frame (76)", "B frame (222)"]
    y-axis "KB per frame" 0 --> 270
    bar [258, 33.2, 2.5]
```

B frames are cheap for three reasons. They can average two predictions, which cancels noise.
Nothing predicts from a non-reference B, so the encoder gives it a coarser quantizer (the slice
headers in section 5 show QP 23 for I, 24 for P, 27 for a B). And many of their blocks are
"direct": the MV is inferred from neighbours, so nothing is sent but a flag.

**Experiment: macroblock types** (`ffmpeg -debug mb_type`, all 300 frames, counted with awk; the
letter legend is in `mpegutils.c:102-130`):

| frame type | macroblock mix |
|---|---|
| I | 99.6% intra 4×4/8×8, 0.4% intra 16×16 |
| P | 89.1% inter with an L0 vector, 10.8% **skip** (copy the predicted block, no residual) |
| B | **45.7% direct-skip**, 24.3% L0-only, 25.9% L1-only, 4.0% bi-predicted, 0.1% direct with residual |

**Experiment: motion vectors.** `-flags2 +export_mvs` makes the decoder attach every MV to the
frame as side data. `codecview` draws them as arrows (`vf_codecview.c:291-318`). I rendered frame
4 (a P frame) with `codecview=mv=pf+bf+bb`. Most of the frame shows dots (vectors of 0–1 px). The
lit grass in the lower right shows short arrows, all pointing right, a few pixels long, where
the patch of sunlight drifts across the ground. To get numbers, a small PyAV script read the
side data of all 300 frames:

| | P frames | B frames |
|---|---|---|
| vectors (one per partition) | 531,386 | 1,154,931 |
| partition sizes | 16×16 137,568; 16×8 78,966; 8×16 70,868; 8×8 243,984 | 16×16 1,025,693 (89%) |
| points to a past / future frame | 100% / 0% | 49% / 51% |
| exactly zero | 0.9% | 28.1% |
| median / 90th percentile / max length | 1.5 / 3.7 / 26.3 px | 0.5 / 1.3 / 23.9 px |
| x component at integer / ¼ / ½ / ¾ pel | 31% / 23% / 23% / 23% | 51% / 12% / 25% / 12% |

**69% of P-frame vectors use a fractional position**, so the 6-tap interpolation is not an edge
case: it runs for most blocks. This slow-moving scene needs only short vectors. P frames are
farther apart (every 4th frame) than B frames are from their references, which is part of why
their vectors are longer.

**Experiment: GOP length vs seek cost.** Seeking means decoding from the previous keyframe.
x264 medium CRF 23 with `-g 30` (an I frame every second) vs `-g 300 -sc_threshold 0` (one I
frame in 10 s). Seek cost is the best-of-3 CPU time of `ffmpeg -threads 1 -ss T -i f -frames:v 1`:

| GOP | bytes | PSNR-Y | seek to 0.5 s | seek to 9.5 s |
|---|---|---|---|---|
| 30 frames | 5,056,739 | 39.21 dB | 0.067 s | 0.071 s |
| 300 frames | 3,393,112 | 39.09 dB | 0.066 s | **0.716 s** |
| x264 default (250 + scene cut at 8.33 s) | 3,595,613 | 39.21 dB | 0.055 s | 0.136 s |

Keyframes every second cost **49% more bytes**. Without them, a seek to the end of the clip
costs **10×** more decode work, because about 285 frames must be decoded to show one. Streaming
services pick 2–6 s GOPs, so that segments can start on a keyframe. That is a trade-off between
these two columns.

## 4. Entropy coding and the in-loop deblocking filter

**CAVLC vs CABAC.** After quantization, the stream is a list of syntax elements: MB types,
prediction modes, MV differences, coefficient levels. H.264 has two ways to code them.
Headers use **Exp-Golomb** codes either way (`get_ue_golomb`, `golomb.h:53`).

- **CAVLC** (Baseline and up) uses fixed variable-length code tables. The table choice depends
  on the neighbours' coefficient counts. Every symbol is a whole number of bits.
- **CABAC** (Main and High profiles) first turns each element into binary decisions ("bins"),
  then codes each bin with a **binary arithmetic coder** under an adaptive probability. A bin
  can cost much less than 1 bit when it is very predictable.

The core is about ten lines. `get_cabac_inline` (`cabac_functions.h:116-137`) keeps a `range`
and `low`, looks up the size of the "less probable symbol" interval from a 6-bit state, updates
the state through a transition table, and renormalizes:

```c
int RangeLPS= ff_h264_lps_range[2*(c->range&0xC0) + s];
c->range -= RangeLPS;
lps_mask= ((c->range<<(CABAC_BITS+1)) - c->low)>>31;   // branchless: did we hit the LPS?
...
*state= (ff_h264_mlps_state+128)[s];                    // adapt the probability
```

On x86, `x86/cabac.h:218` replaces it with inline assembly (`get_cabac_inline_x86`). The
"context" is what gives CABAC its power: each bin has its own probability state, chosen from
what is already known. Example: the skip flag. `decode_cabac_mb_skip` (`h264_cabac.c:1336-1370`)
adds 1 to the context index for each of the left and top neighbours that is *not* skipped, and
13 more in B slices. So "skip next to skips" gets its own, very confident, probability.
There are 1024 context states. Each slice resets them from the init tables
(`cabac_context_init_I[1024][2]` at `:50` and three `_PB` sets at `:362`), as a linear function of
the slice QP (`:1264-1282`).

The price is speed. Each bin depends on the previous one through `range` and `low`, so CABAC is
one long serial dependency chain. You cannot SIMD it, and it stalls on unpredictable branches
(see [34-cpu.md](34-cpu.md), section 3).

**Experiment: CABAC vs CAVLC** (x264 medium, fixed `-qp 26`):

| | bytes | PSNR-Y | decode CPU (300 frames, 1 thread) |
|---|---|---|---|
| CABAC | 3,078,369 | 37.76 dB | 0.773 s |
| CAVLC (`cabac=0`) | 3,360,471 (**+9.2%**) | 37.59 dB | 0.558 s (**−28%**) |

CAVLC also lost 0.17 dB, because x264's mode decisions price bits differently with a weaker coder.

**The deblocking filter.** Quantizing each block on its own leaves visible edges at block
boundaries. H.264 smooths them *inside the loop*: the filtered picture is the one stored as a
reference, so the encoder and decoder both predict from it. The filter is adaptive, so that it
does not blur real edges. Each edge gets a boundary strength bS (4 at intra macroblock edges,
lower for inter, 0 when both sides have no residual and the same motion). It is filtered only if
`|p0−q0| < α` and `|p1−p0| < β` and `|q1−q0| < β` (`h264dsp_template.c:126-128`), where α and β
grow with QP (`alpha_table`, `beta_table`, `tc0_table` at `h264_loopfilter.c:37`, `:53`, `:69`).
A big step across a block edge at low QP is probably a real edge, so it is left alone. A small
step at high QP is probably an artifact, so it is smoothed. `filter_mb_edgev`
(`h264_loopfilter.c:100-119`) picks the normal or the strong intra filter and calls the DSP function
pointer `h->h264dsp.h_loop_filter_luma`, which is AVX assembly on this CPU.

**Experiment: deblocking on vs off** (`-x264-params no-deblock=1`):

| QP | deblock | bytes | PSNR-Y | SSIM |
|---|---|---|---|---|
| 26 | on | 3,078,369 | 37.76 | 0.9619 |
| 26 | off | 3,052,613 | 37.76 | 0.9627 |
| 36 | on | 740,591 | 31.28 | 0.8591 |
| 36 | off | 746,347 | 31.31 | 0.8661 |
| 44 | on | 313,972 | **27.38** | 0.7180 |
| 44 | off | 343,945 (**+9.5%**) | 27.25 | 0.7184 |

On this fine-textured CGI grass, deblocking made no difference to PSNR or SSIM at QP 26 and 36. SSIM
even slightly prefers it off, because the filter softens texture. Only at QP 44 does it pay
off in the numbers: a 9.5% smaller file with +0.13 dB, because smoother references predict
better. By eye it is clearer. I put frame 150 of both QP 44 encodes side by side (a 400×300 crop
around the rabbit hole). Without the filter, the dark hole and the blue bushes show a grid of
square 8–16 px blocks. With it, the same area looks smooth, slightly blurred. Metrics like PSNR
undervalue the thing deblocking is for.

## 5. The bitstream: NAL units, SPS, PPS and slice headers

An H.264 stream is a sequence of **NAL units** (network abstraction layer). Each has a 1-byte
header: `forbidden_zero_bit`, `nal_ref_idc` (0 means "nobody references me, you may drop me"),
and `nal_unit_type`. In MP4 they are length-prefixed (`avcC`). In `.ts`/`.h264` files they are
separated by `00 00 01` start codes. `decode_nal_units` (`h264dec.c:639`) loops over them and
switches on the type (`:694-818`): `H264_NAL_IDR_SLICE`/`H264_NAL_SLICE` queue a slice for
decoding, `SPS` and `PPS` update parameter sets, `SEI` holds side information. The
`trace_headers` bitstream filter prints every field with its bit offset, using the `cbs_h264`
"coded bitstream" parser.

**Experiment:** `ffmpeg -loglevel debug -i x264_medium.mp4 -c copy -bsf:v trace_headers -frames:v 3 -f null -`.
Trimmed, with my annotations:

```
Sequence Parameter Set                      (in the avcC extradata, before any packet)
8    profile_idc                 01100100 = 100   High profile
24   level_idc                   00011111 = 31    level 3.1: caps on MB/s, DPB size, bitrate
33   chroma_format_idc                010 = 1     4:2:0
41   pic_order_cnt_type                 1 = 0     POC is sent explicitly in each slice
45   max_num_ref_frames             00101 = 4     DPB holds 4 frames (ref=3 + B-pyramid)
51   pic_width_in_mbs_minus1  0000001010000 = 79  80 MBs = 1280 px
64   pic_height_in_map_units_minus1 00000101101 = 44  45 MBs = 720 px
92   num_units_in_tick                  ... = 1
124  time_scale                     ... = 60      60 / (2*1) = 30 fps
178  max_num_reorder_frames           011 = 2     decoder must hold back 2 frames (has_b_frames)
Picture Parameter Set
10   entropy_coding_mode_flag           1 = 1     CABAC
13   num_ref_idx_l0_default_active_minus1  011 = 2   3 refs in list 0
17   weighted_pred_flag                 1 = 1     fades: explicit weights for P
20   pic_init_qp_minus26            00111 = -3    base QP 23
26   chroma_qp_index_offset         00101 = -2    chroma gets a slightly finer quantizer
34   transform_8x8_mode_flag            1 = 1     High profile 8x8 transform allowed
Packet: 222325 bytes, key frame, pts 0, dts -1024
  nal_unit_type: 6(SEI)   (x264's version and full option string, as text)
  nal_unit_type: 5(IDR)   Slice Header
9    slice_type                   0001000 = 7     I (7 = I, "all slices of this picture are I")
22   pic_order_cnt_lsb             000000 = 0
30   slice_qp_delta                     1 = 0     QP 23
31   disable_deblocking_filter_idc      1 = 0     deblocking on
Packet: 10636 bytes, pts 2048, dts -512
  nal_unit_type: 1, nal_ref_idc: 2   Slice Header
9    slice_type                     00110 = 5     P
15   frame_num                       0001 = 1
19   pic_order_cnt_lsb             001000 = 8     POC 8 = display frame 4 (POC counts fields: 2 per frame)
26   num_ref_idx_l0_active_minus1       1 = 0     only 1 ref is possible so far
34   slice_qp_delta                   010 = 1     QP 24
Packet: 1511 bytes, pts 1024, dts 0
  nal_unit_type: 1, nal_ref_idc: 2   Slice Header      <- a B frame that IS a reference (pyramid)
9    slice_type                     00111 = 6     B
19   pic_order_cnt_lsb             000100 = 4     display frame 2
25   direct_spatial_mv_pred_flag        1 = 1     direct MVs inferred from spatial neighbours
33   slice_qp_delta               0001000 = 4     QP 27
```

The values are Exp-Golomb: `1` is 0, `010` is 1, `011` is 2, `00111` is 6 (read as unsigned) or
−3 (as signed). Small numbers get short codes. The POC numbers confirm the reference diagram in
section 3: decode order I0, P4, B2, then B1 and B3.

## 6. Encoder decisions: rate-distortion, motion search, rate control, presets

The decoder is fixed by the spec. **All the quality is in the encoder's choices**: which mode,
which vector, which QP. x264 makes them by minimizing **J = D + λ·R**: distortion plus λ times
the bits. λ follows the QP, so that more expensive bits mean coarser choices.
`common/tables.c:96` says `/* lambda = pow(2,qp/6-2) */`. At cheap settings D is SATD (a
Hadamard-transformed sum of differences that approximates the post-DCT cost). From
`subme >= 6`, `a->i_mbrd = (subme>=6) + (subme>=8) + (...>=10)` (`analyse.c:301`) turns on real
**RD mode decision**. `rd_cost_mb` (`rdo.c:162-195`) actually encodes the candidate MB
(`x264_macroblock_encode`), measures SSD against the source, and counts the exact CABAC bits by
running the coder on a copy of its state (`COPY_CABAC; macroblock_size_cabac(...)`). That is
expensive and accurate.

**Motion search** looks for the vector with the lowest `SAD/SATD + λ·bits(mv − predicted mv)`.
The `COST_MV` macro (`me.c:63-70`) is `fpelcmp(...) + BITS_MVD(mx,my)`. Searching every
position in ±16 px is 1089 comparisons per block. The algorithms (`me.c:320-`) cut that down:

| `--me` | idea | used by |
|---|---|---|
| `dia` | step to the best of 4 neighbours (`COST_MV_X4_DIR( 0,-1, 0,1, -1,0, 1,0 ...)`, `me.c:322-343`) until the centre wins | ultrafast–veryfast |
| `hex` | hexagon of 6 points at radius 2 (`hex2[8][2]`, `me.c:55`), then a square refine (`square1`, `:56`) | faster–slow (default) |
| `umh` | "Uneven-cross Multi-Hexagon-grid Search, as in JM" (`me.c:424`): a long cross, then multi-scale hexagons, to catch big motions | slower, veryslow |
| `esa`/`tesa` | exhaustive (Hadamard-transformed for `tesa`) | placebo |

All of them start from **predicted vectors** (the median of neighbours, the co-located MV, and so
on). Most motion is coherent, so a good start plus a small local search finds most minima. After
the integer search, `refine_subpel` (`me.c:865`) tries half and quarter positions.

**Rate control** decides QP per frame (and, with AQ and mb-tree, per MB).

- **CQP** (`-qp`): fixed QP. Simple, and wasteful.
- **CRF** (the default, `rc.f_rf_constant = 23`, `base.c:409`): "constant quality". The per-frame
  qscale is `pow(complexity, 1 - qcompress) / rate_factor` (`get_qscale`, `ratecontrol.c:2011-2022`),
  with `qcompress = 0.6`. Complex, high-motion frames get a *coarser* quantizer, because errors
  hide better there. `rate_factor` is derived from the CRF number through
  `qp2qscale(qp) = 0.85 * 2^((qp-12)/6)` (`:203-205`, `:636-646`). The comment there is honest:
  "Arbitrary rescaling to make CRF somewhat similar to QP". **mb-tree** lowers QP for blocks
  that many later frames copy from. It uses the 40-frame lookahead (`rc_lookahead=40`).
- **ABR / CBR with VBV**: a target bitrate, plus a model of the decoder's buffer
  (`-maxrate`, `-bufsize`) that must never under- or overflow. This is for streaming.
- **2-pass**: pass 1 records each frame's complexity to a stats file. Pass 2 spreads the
  bit budget over the whole file to hit an exact size at the best quality. (Not measured here.)

**Experiment: CRF vs VBV bitrate over time** (x264 medium, kbit per second of video):

```
CRF 28 (1,683,245 B):            1922 1123 1254 1136 1259 1134 1236 1154 2345  862
VBV 2000k, bufsize 1000k (2,299,583 B): 1850 1539 1813 1788 1975 1844 2024 1684 2201 1638
```

CRF varies by 2.7× from second to second. The spikes are the I frames at 0 s and at the
8.33 s scene cut. VBV keeps it within 1.4×, at the cost of quality where the scene is hard.

**Presets** are bundles of these knobs (`x264_param_apply_preset`, `common/base.c:496-605`).
`medium` is the defaults (`base.c:384-444`: `ref=3`, `bframes=3`, `me=hex`, `subme=7`,
`me_range=16`, CABAC, `rc_lookahead=40`). `ultrafast` turns almost everything off: no CABAC, no
B frames, no deblocking, `dia`, `subme 0`, no AQ, no mb-tree. `veryslow` sets `me=umh`,
`subme=10`, `ref=16`, `bframes=8`, trellis quantization and `b-adapt=2`.

**Experiment: presets at the same CRF 23.**

| preset | CPU s | bytes | PSNR-Y | SSIM |
|---|---|---|---|---|
| ultrafast | 1.7 | 18,642,913 | 36.80 | 0.9469 |
| superfast | 2.4 | 3,771,744 | 37.35 | 0.9613 |
| veryfast | 3.7 | 2,424,237 | 36.65 | 0.9569 |
| faster | 8.2 | 3,078,256 | 38.22 | 0.9686 |
| fast | 9.6 | 3,486,631 | 38.69 | 0.9739 |
| medium | 12.5 | 3,595,613 | 39.21 | 0.9759 |
| slow | 17.9 | 3,616,350 | 39.35 | 0.9767 |
| slower | 28.1 | 3,630,344 | 39.68 | 0.9781 |
| veryslow | 49.6 | 3,479,665 | **41.24** | 0.9839 |

```mermaid
xychart-beta
    title "x264 at CRF 23: encode CPU seconds per preset (300 frames, 720p)"
    x-axis ["ultrafast", "superfast", "veryfast", "faster", "fast", "medium", "slow", "slower", "veryslow"]
    y-axis "CPU seconds" 0 --> 55
    bar [1.7, 2.4, 3.7, 8.2, 9.6, 12.5, 17.9, 28.1, 49.6]
```

The same CRF does **not** give the same quality across presets: size and PSNR both move. To
compare speed fairly, I ran a CRF sweep for four presets and interpolated (in log size) the size
each needs to reach a given PSNR-Y:

| encoder | CRF points | mean CPU s | size at 37 dB | size at 39 dB |
|---|---|---|---|---|
| x264 ultrafast | 18/23/28 | 1.7 | 19.20 MB | 25.75 MB |
| x264 veryfast | 18/23/28 | 3.9 | 2.65 MB | 4.39 MB |
| x264 medium | 18/23/28/33 | 11.3 | 2.20 MB | 3.43 MB |
| x264 veryslow | 18/23/28 | 53.8 | 1.80 MB | 2.46 MB |

From medium to veryslow costs **4.8× the CPU and saves 28%** of the bytes at 39 dB. From veryfast to
medium costs 2.9× and saves 22%. Ultrafast is in a different class (6–7× the bytes of veryfast),
because it drops CABAC, B frames and deblocking. Veryslow gains a lot on this clip; my guess
(not tested knob by knob) is that its 16 references and 8 B frames suit a slow, textured CGI pan.

**CRF sweep, x264 medium:**

| CRF | bytes | PSNR-Y | SSIM |
|---|---|---|---|
| 18 | 7,606,385 | 42.47 | 0.9880 |
| 23 | 3,595,613 | 39.21 | 0.9759 |
| 28 | 1,683,245 | 35.81 | 0.9488 |
| 33 | 841,665 | 32.49 | 0.8972 |

```mermaid
xychart-beta
    title "x264 medium: file size in MB per CRF (+5 CRF halves it)"
    x-axis ["CRF 18 (42.5 dB)", "CRF 23 (39.2 dB)", "CRF 28 (35.8 dB)", "CRF 33 (32.5 dB)"]
    y-axis "MB" 0 --> 8
    bar [7.61, 3.60, 1.68, 0.84]
```

**+5 CRF halves the file** (ratios 0.47, 0.47, 0.50) and costs about 3.3 dB. That is close to
what the quantizer design suggests: Qstep doubles every 6 QP.

## 7. Decoder speed: frame threads, slice threads, and hand-written assembly

**Two kinds of decoder threading.** The H.264 decoder advertises both
(`AV_CODEC_CAP_SLICE_THREADS | AV_CODEC_CAP_FRAME_THREADS`, `h264dec.c:1203-1205`).

- **Slice threads.** A picture may be cut into independent slices (the encoder decides). With
  several slices queued, `ff_h264_execute_decode_slices` calls `avctx->execute(avctx, decode_slice,
  h->slice_ctx, ...)` (`h264_slice.c:2938`), one slice per worker. The deblocking across slice
  edges is postponed and done afterwards (`postpone_filter`, `:2945-2960`). This adds no latency,
  but it only works if the stream has many slices, and slices cost bits.
- **Frame threads** (`pthread_frame.c`). Thread k decodes frame N+k. The catch is that frame N+1
  predicts from frame N while N is still being decoded. So after each MB row, `decode_finish_row`
  calls `ff_thread_report_progress(&h->cur_pic_ptr->tf, top + height - 1, ...)`
  (`h264_slice.c:2660`). Before motion compensation reads a reference, `await_references`
  (`h264_mb.c:97`, the waits at `:166-200`) calls `ff_thread_await_progress` (`pthread_frame.c:645`) for the
  lowest row the motion vectors touch. Works on any stream, but adds N−1 frames of latency.

```mermaid
sequenceDiagram
    participant T1 as Thread 1: frame N (P)
    participant T2 as Thread 2: frame N+1 (B, refs N)
    participant M as Main: send_packet / receive_frame
    M->>T1: packet N
    M->>T2: packet N+1 (setup done, slice headers parsed)
    T1->>T1: decode MB rows 0..10, deblock
    T1-->>T2: report_progress(row 10 done)
    T2->>T2: MB row 0: MVs reach row 3 of N, OK
    T2->>T1: await_progress(row 14)
    Note over T2: blocks until T1 reaches row 14
    T1-->>T2: report_progress(row 16 done)
    T2->>T2: continue
    T1-->>M: frame N complete, refcounted AVFrame
```

**Hand-written SIMD assembly.** Every hot pixel kernel is a function pointer in a DSP context
(`H264DSPContext`, `H264PredContext`, `H264QpelContext`, `H264ChromaContext`, `VideoDSPContext`).
The init code fills them with the C template versions, then lets the architecture override
them, based on `av_get_cpu_flags()`. From `x86/h264dsp_init.c`:

```c
int cpu_flags = av_get_cpu_flags();                          // :183
...
        if (EXTERNAL_SSE2(cpu_flags)) { ... c->idct_add = ff_h264_idct_add_8_sse2;   // :228
        if (EXTERNAL_AVX(cpu_flags))  { ... c->idct_add = ff_h264_idct_add_8_avx;    // :255
```

The assembly is NASM with FFmpeg's `x86inc.asm` macros. One macro body is assembled once per
instruction set: `cglobal h264_idct_add_8, 3, 3, 8, dst_, block_, stride_` /
`IDCT4_ADD dst_q, block_q, stride_q` (`x86/h264_idct.asm:734-736`), and `IDCT4_ADD` (`:87`) uses
`mmsize` to choose between 64-bit MMX and 128-bit XMM code paths. The x86 directory has 12
`h264_*.asm` files for 8- and 10-bit (deblock, IDCT, intra prediction, qpel, chroma MC, weighted
prediction). The CABAC hot path is separate: it is *inline* asm chosen at compile time
(`x86/cabac.h:218`, and `decode_significance_x86` in `x86/h264_cabac.c:46`), not through CPU flags.

**checkasm** keeps the assembly honest. `tests/checkasm/h264dsp.c:217-234` shows the pattern:
`check_func(idct, ...)` picks each assembly version in turn, fills random inputs, runs the C
version (`call_ref`) and the asm version (`call_new`) on copies, `memcmp`s the outputs (`fail()`
on any difference), and `bench_new` times it. `checkasm.c:116-125` registers the `h264chroma`,
`h264dsp`, `h264pred` and `h264qpel` groups. There is the same pattern for every other codec.
So the C code is both the fallback and the reference spec for each kernel. (I did not build
checkasm: that needs a full FFmpeg build.)

**Experiment: SIMD on vs off.** `-cpuflags 0` calls `av_force_cpu_flags` (`opt_common.c:1077-1087`,
`cpu.c:81`), so every init function keeps its C version. Decode to `-f null`, `-threads 1`, best
of 3:

| stream | SIMD | C only (`-cpuflags 0`) | speedup |
|---|---|---|---|
| x264 medium CRF 23 (CABAC, B frames, 3.6 MB) | 0.880 s | 1.696 s | **1.93×** |
| downloaded source (High profile, 5.0 MB) | 1.116 s | 2.376 s | 2.13× |
| x264 ultrafast (CAVLC, no B, no deblock, 18.6 MB) | 0.607 s | 0.925 s | 1.52× |
| x265 medium CRF 28 (HEVC, FFmpeg's native decoder) | 0.900 s | 3.361 s | **3.73×** |

300 frames in 0.88 s is 340 frames per second on one core, for 720p H.264. A later re-run of
the first row gave 0.772 s, so treat differences under about 15% as noise on this shared vCPU.

```mermaid
xychart-beta horizontal
    title "Decode CPU s, 300 frames, 1 thread: SIMD vs C only"
    x-axis ["H.264 x264-medium, SIMD", "H.264 x264-medium, C", "H.264 source, SIMD", "H.264 source, C", "H.264 ultrafast, SIMD", "H.264 ultrafast, C", "HEVC x265, SIMD", "HEVC x265, C"]
    y-axis "CPU seconds" 0 --> 3.5
    bar [0.88, 1.70, 1.12, 2.38, 0.61, 0.93, 0.90, 3.36]
```

**Where the time goes.** `perf record` on the x264-medium decode, with symbols grouped by
function name:

| work | SIMD on | C only |
|---|---|---|
| entropy decoding and MB parsing (CABAC, `*decode_mb*`) | 41% | 21% |
| motion compensation (qpel, chroma MC, weighted pred) | 20% | **44%** |
| deblocking | 14% | **24%** |
| inverse transform | 2% | 4% |
| intra prediction | 1.5% | 1% |
| other (caches, kernel, dynamic loader) | 22% | 7% |

The top symbols with SIMD are `decode_cabac_residual_nondc_internal` (12.7%),
`ff_h264_decode_mb_cabac`, `decode_significance_x86`, `get_cabac_noinline`, and then
`ff_deblock_v_luma_8_avx`, `ff_put_h264_qpel16_h_lowpass_l2_ssse3`. Without SIMD, the top is
`put_h264_qpel8_hv_lowpass_8` (9.8%), `h264_v_loop_filter_luma_8_c` (7.7%) and
`put_h264_chroma_mc8_8_c` (7.0%). The assembly removes most of the cost of the pixel work. What
remains is the serial CABAC chain, which SIMD cannot help. This is why the CAVLC ultrafast file
gains least from SIMD: it spends relatively more time parsing bits, and it has no deblocking.
HEVC gains most, because its 8-tap interpolation and bigger transforms are even more
pixel-heavy (inferred from the ratios, not profiled).

**Experiment: frame threads on one CPU.** `-threads 4 -thread_type frame`: 0.892 s CPU against
0.880 s with 1 thread. The overhead is about 1%, and on 1 vCPU there is no speedup to gain. On a
multi-core machine, frame threading is what makes 4K software decode real-time (inferred, not
measured here).

## 8. HEVC and AV1: same recipe, bigger tools

Both newer codecs keep the section 2 loop (predict, transform, quantize, entropy code, in-loop
filter). They change the size and number of the tools:

| | H.264 (2003) | HEVC / H.265 (2013) | AV1 (2018) |
|---|---|---|---|
| largest block | 16×16 macroblock | 64×64 CTU, quadtree split (`HEVC_MAX_LOG2_CTB_SIZE = 6`, `hevc/hevc.h:131`) | 128×128 superblock, 10 partition shapes |
| intra modes | 9 (4×4/8×8), 4 (16×16) | 35: planar, DC, 33 angles (`INTRA_PLANAR` … `INTRA_ANGULAR_34`, `hevcdec.h:125-159`) | 56 directional + smooth + paeth, chroma-from-luma, palette |
| transforms | 4×4, 8×8 integer DCT | 4×4 to 32×32, plus a DST for 4×4 intra | 4×4 to 64×64, DCT/ADST/flip-ADST/identity per direction |
| luma interpolation | 6-tap | 8-tap (`ff_hevc_qpel_filters`, `hevc/dsp.c:105-108`: `{-1, 4, -11, 40, 40, -11, 4, -1}`) | 8-tap, with switchable filters |
| in-loop filters | deblocking | deblocking + **SAO** (sample adaptive offset, `SAO_BAND`/`SAO_EDGE`) | deblocking + **CDEF** + loop restoration (+ film-grain synthesis after decode) |
| entropy coding | CAVLC or CABAC | CABAC only | multi-symbol adaptive arithmetic coder (up to 16 symbols per step) |
| parallel decode tools | slices | slices, tiles, **WPP** (`hls_decode_entry_wpp`, `hevcdec.c:2836`: each CTU row waits for the row above to be 2 CTUs ahead) | tiles |

The HEVC and AV1 rows not cited to code come from the specs and their overview papers. I did not
read AV1 code here (dav1d and libaom are separate projects).

**Experiment: x264 vs x265 vs SVT-AV1 at the same quality.** Same clip, three CRF points each,
interpolated as in section 6:

| encoder | settings | mean CPU s | size at 37 dB | size at 39 dB |
|---|---|---|---|---|
| x264 | medium | 11.3 | 2.20 MB | 3.43 MB |
| x264 | veryslow | 53.8 | 1.80 MB | 2.46 MB |
| x265 | medium, CRF 23/28/33 | 16.6 | 1.68 MB | 2.92 MB |
| SVT-AV1 1.4 | preset 8, CRF 30/38/46 | 19.7 | **1.01 MB** | **1.99 MB** |

```mermaid
xychart-beta horizontal
    title "MB needed for 39 dB PSNR-Y (lower is better)"
    x-axis ["x264 veryfast, 3.9 CPU s", "x264 medium, 11.3 s", "x265 medium, 16.6 s", "x264 veryslow, 53.8 s", "SVT-AV1 preset 8, 19.7 s"]
    y-axis "MB" 0 --> 4.6
    bar [4.39, 3.43, 2.92, 2.46, 1.99]
```

At 39 dB, SVT-AV1 at a fast preset needs **42% fewer bytes than x264 medium** for 1.7× the CPU.
x265 medium saves 15%. At 37 dB the gaps widen: AV1 −54%, x265 −24%. Two cautions. PSNR rewards
smoothing, and x264's defaults (psy-rd, AQ) deliberately trade PSNR for perceived detail, so
this metric flatters the newer encoders somewhat. And it is one 10-second clip.

Decoding the AV1 file shows that the decoder implementation matters as much as the format:
**dav1d 0.677 s vs libaom 2.012 s** CPU, 1 thread, for the same 300 frames. That is 3× apart.
This is why browsers ship dav1d. They also hand video to hardware decoders when they can, and
composite the decoded frames as their own layer
([21-browser-rendering.md](21-browser-rendering.md), section 4: video is a "foreign layer").

## Things that make FFmpeg and modern codecs special

- **Everything is prediction plus a small correction.** Intra prediction from neighbours,
  motion compensation from other frames, MV prediction from neighbouring MVs, CABAC probability
  from neighbouring flags. Measured: intra coding gives about 10×, using other frames another
  11×, so 108× at QP 26.
- **The encoder simulates the decoder.** Predictions come from reconstructed, deblocked pixels.
  This needs a bit-exact integer transform and a fully specified decoder. The encoder is free:
  x264's presets span 1.7 to 50 CPU seconds on the same clip.
- **Rate-distortion everywhere.** Mode, vector, partition and quantizer choices all minimize
  `D + λ·R`. With `subme ≥ 6`, x264 encodes each candidate macroblock and counts exact CABAC bits.
- **Decode order is not display order.** B frames make packets arrive out of order (DTS < PTS).
  The decoder buffers `max_num_reorder_frames` pictures, which is why the codec API is a
  send/receive loop.
- **Context-adaptive arithmetic coding** saved 9.2% over CAVLC. It is also a serial chain that
  takes 41% of decode time once the pixel work is vectorized.
- **Hand-written assembly, checked against C.** Function-pointer DSP contexts, NASM macros that
  emit MMX/SSE2/AVX variants from one body, and checkasm comparing each against the C
  version. It is worth 1.9× for H.264 and 3.7× for HEVC decode on this CPU.
- **Refcounted, pooled buffers.** Frames are shared by atomic refcount and copied only on write.
  The pipeline (in the newer CLI, one thread per stage with 2-deep queues) moves pointers, not
  pictures.
- **Keyframe spacing is a trade-off:** 49% more bytes for 1-second GOPs, against 10× slower
  seeks with 10-second GOPs.

## Where to start reading

1. `libavcodec/packet.h` (`AVPacket`, around `:587`) and `libavutil/frame.h` (`AVFrame`, `:500`, `:656`),
   then `libavutil/buffer.c:104-154` for refcounting.
2. `doc/examples/decode_video.c` and `transcode.c` in the FFmpeg repo (not in my sparse checkout)
   for the send/receive API, then `fftools/ffmpeg_sched.h:30-77` for the CLI's architecture.
3. The H.264 decoder from the top: `h264dec.c` (`h264_decode_frame` `:1104`, `decode_nal_units`
   `:639`) → `h264_slice.c` (`decode_slice` `:2676`, `h264_select_output_frame` `:1313`) →
   `h264_cabac.c` (`ff_h264_decode_mb_cabac`) → `h264_mb_template.c` / `h264_mb.c` (`mc_dir_part` `:206`)
   → `h264_loopfilter.c`.
4. The DSP layer: `h264pred_template.c`, `h264idct_template.c`, `h264qpel_template.c`,
   `h264dsp_template.c`, then their x86 twins (`x86/h264dsp_init.c`, `x86/h264_idct.asm`,
   `x86/h264_deblock.asm`), then `tests/checkasm/h264dsp.c`.
5. x264: `common/base.c:384-605` (defaults and presets), `encoder/me.c:320-470` (motion search),
   `encoder/rdo.c:162` (RD cost), `encoder/ratecontrol.c:636` and `:2003` (CRF).
6. Try it:
   ```bash
   ffprobe -v error -show_entries packet=pts,dts,size,flags -of csv=p=0 in.mp4 | head
   ffprobe -v error -show_entries frame=pict_type -of csv=p=0 in.mp4 | tr -d '\n' | head -c 80
   ffmpeg -i in.mp4 -c copy -bsf:v trace_headers -frames:v 3 -f null - 2>&1 | less
   ffmpeg -flags2 +export_mvs -i in.mp4 -vf codecview=mv=pf+bf+bb -frames:v 5 mv%d.png
   ffmpeg -debug mb_type -i in.mp4 -frames:v 5 -f null - 2>&1 | less
   ffmpeg -benchmark -threads 1 -i in.mp4 -f null -
   ffmpeg -benchmark -cpuflags 0 -threads 1 -i in.mp4 -f null -
   ffmpeg -i ref.y4m -c:v libx264 -preset veryslow -crf 23 out.mp4
   ffmpeg -i out.mp4 -i ref.y4m -lavfi "[0][1]psnr" -f null -
   ```

---

[← 50. TeX](50-tex.md) · [Index](README.md) · [52. llama.cpp →](52-llama-cpp.md)

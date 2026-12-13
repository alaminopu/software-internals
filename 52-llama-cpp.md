# llama.cpp: how an LLM actually runs on a CPU

Source read: `ggml-org/llama.cpp` at `149f564` (2026-11-03, "mtmd: accurate support for qwen3-vl
video prompt format"). The CMake output reports **ggml 0.28.0** and **libllama 0.8.0**. Files read:
`ggml/include/ggml.h`, `ggml/include/gguf.h`, `ggml/src/ggml.c`, `ggml/src/ggml-common.h`,
`ggml/src/ggml-quants.c`, `ggml/src/gguf.cpp`, `ggml/src/ggml-cpu/{ggml-cpu.c, ops.cpp, repack.cpp,
tiled/tiled.cpp, arch/x86/quants.c}`, `src/models/llama.cpp` (the graph for the llama
architecture; it moved out of `llama-model.cpp`), `src/llama-graph.cpp`, `src/llama-kv-cache.cpp`,
`src/llama-sampler.cpp`, `src/llama-vocab.cpp`, `src/llama-quant.cpp`, `src/llama-mmap.cpp`,
`tools/completion/completion.cpp`.
Architecture background comes from papers, not from code: Vaswani et al., *Attention Is All You
Need* (2017), and Touvron et al., *LLaMA* (2023) and *Llama 2* (2023). Those papers introduced
or adopted RMSNorm, SwiGLU, RoPE, and, in Llama 2 70B, grouped-query attention.
Experiments: I built that same commit CPU-only (`cmake -DGGML_NATIVE=ON -DLLAMA_CURL=OFF
-DLLAMA_BUILD_SERVER=OFF`, gcc 12.2, `make -j1` with only `llama-bench llama-completion
llama-quantize llama-perplexity llama-tokenize llama-gguf`). The build took 18 min 32 s of wall
time but only 6 min 45 s of CPU time, because the VM was shared. The model is
**SmolLM2-135M-Instruct** in F16 GGUF from `bartowski/SmolLM2-135M-Instruct-GGUF` (271 MB), plus its
`.imatrix`. I quantized it myself to Q8_0, Q4_K_M, Q4_0, Q4_0+imatrix and IQ4_NL+imatrix. Other
tools: Python 3.11 `struct` for a GGUF parser, numpy 2.4.6 in a venv for Q4_0, `perf 6.1` with
software events only (`cpu-clock`; no hardware counters in this VM), and a small AVX-512 C
bandwidth probe. The test machine is a VM: 1 vCPU (Xeon, Ice Lake class, AVX-512 + VNNI,
48 KiB L1d, 1.3 MiB L2, 54 MiB L3), 2 GB RAM, shared with other workloads. Speeds swing by 3-5x
when a neighbour runs. I report runs from quiet windows and also show one noisy run.

## What it is

A large language model is a function. It takes a list of integer token ids and returns, for the
**next** position, a score ("logit") for each of the ~50,000 words in its vocabulary. You pick
one token from those scores, append it, and call the function again. That loop is all of text
generation.

The function itself is a fixed recipe of matrix multiplications, plus a few cheap element-wise
steps. Its "knowledge" is in the weights: here 134.5 million numbers. For Llama 3 70B it is
70 billion. Running the model ("inference") means streaming all those weights through the CPU
once per generated token.

**llama.cpp** is a C/C++ program that does this on ordinary hardware, without Python or PyTorch.
Its foundation is **ggml**, a small tensor library in the same repository. ggml builds a
compute graph and runs it with hand-written SIMD kernels for each CPU family. Three ideas
make it work on a laptop:

1. **Quantization.** Weights are stored as 4-8 bit integers in small blocks, each with its own
   scale. 16-bit weights become about 4.5 bits, so the model is 3.5x smaller and 3.5x less data
   has to cross the memory bus.
2. **Memory-mapped model files** (GGUF). The file layout *is* the in-memory layout, so loading
   is `mmap` and nothing is parsed or copied.
3. **A KV cache**, so each new token costs one matrix-*vector* pass, not a re-run of the whole
   prompt.

Analogy: the weights are a 90 MB phone book. To write each word, the model must read the
whole book once. So the main speed limit is not arithmetic. It is how fast your RAM can hand
over the book (see [34-cpu.md](34-cpu.md), sections 1-2). Making the book smaller (quantization)
is the main tool.

Size of the parts I read (`wc -l`):

| File | Lines | Role |
|---|---|---|
| `ggml/src/ggml.c` | 8,310 | tensor structs, graph building, op constructors |
| `ggml/src/ggml-cpu/ggml-cpu.c` | 3,962 | CPU backend: thread pool, `mul_mat` driver, type traits |
| `ggml/src/ggml-cpu/ops.cpp` | 12,532 | every other op on CPU (norm, rope, softmax, flash attention ...) |
| `ggml/src/ggml-cpu/arch/x86/quants.c` | 4,172 | AVX/AVX2/AVX-512 dot-product kernels per quant type |
| `ggml/src/ggml-quants.c` | 5,665 | reference quantize/dequantize for all block formats |
| `ggml/src/gguf.cpp` | 1,731 | GGUF reader/writer |
| `src/llama-graph.cpp` | 4,420 | shared graph pieces: attention, FFN, norms, inputs |
| `src/llama-kv-cache.cpp` | 3,100 | KV cache cells, K-shift, cache quantization |
| `src/llama-vocab.cpp` | 4,964 | tokenizers (BPE, SentencePiece, WordPiece ...) |
| `src/llama-sampler.cpp` | 4,415 | sampler chain |

`src/models/` has 174 per-architecture files. The llama one is 248 lines.

```mermaid
flowchart TD
    gguf["GGUF file on disk<br/>header + metadata + tensor data"] -- "mmap, no copy" --> loader["llama_model_loader<br/>tensors point into the mapping"]
    text["prompt text"] --> tok["tokenizer<br/>llama-vocab.cpp (BPE)"]
    tok -- "token ids" --> bld["build graph for this batch<br/>src/models/llama.cpp"]
    loader --> bld
    bld -- "ggml_cgraph (one node per op)" --> cpu["ggml CPU backend<br/>threads walk nodes, SIMD kernels"]
    kv["KV cache<br/>K and V of all past tokens"] <--> cpu
    cpu -- "logits[n_vocab]" --> samp["sampler chain<br/>top-k, top-p, min-p, temp, dist"]
    samp -- "next token id" --> bld
    samp -- "detokenize" --> out["output text"]
```

## 1. The transformer decoder, as a list of tensor operations

The model is **SmolLM2-135M**, a llama-architecture model. My GGUF parser (section 4) reads its
shape from the metadata:

| Key | Value | Meaning |
|---|---|---|
| `llama.block_count` | 30 | layers |
| `llama.embedding_length` | 576 | `n_embd`, width of the hidden vector |
| `llama.attention.head_count` | 9 | query heads, so `head_dim` = 576/9 = 64 |
| `llama.attention.head_count_kv` | 3 | K/V heads (grouped-query attention, 3 query heads share one K/V head) |
| `llama.feed_forward_length` | 1536 | MLP hidden width |
| `llama.vocab_size` | 49152 | tokens |
| `llama.rope.freq_base` | 100000.0 | RoPE base |
| `llama.context_length` | 8192 | trained context |

The whole forward pass is written in `src/models/llama.cpp:99-246`, the constructor of
`llama_model_llama::graph`. Every line calls a ggml function that only **records** an operation
(section 2). Condensed, with the line numbers:

```cpp
inpL = build_inp_embd(model.tok_embd);                         // :108  ggml_get_rows: one row per token
const float kq_scale = ... 1.0f/sqrtf(float(n_embd_head)) ...; // :122  1/sqrt(64)
for (int il = 0; il < n_layer; ++il) {
    cur = build_norm(inpL, model.layers[il].attn_norm, NULL, LLM_NORM_RMS, il);   // :132
    auto [Qcur, Kcur, Vcur] = build_qkv(model.layers[il], cur, n_embd_head, n_head, n_head_kv, il); // :143
    Qcur = ggml_rope_ext(ctx0, Qcur, inp_pos, ...);            // :146  rotate by position
    Kcur = ggml_rope_ext(ctx0, Kcur, inp_pos, ...);            // :152
    cur = build_attn(inp_attn, model.layers[il].wo, ..., Qcur, Kcur, Vcur, ..., kq_scale, il); // :169
    ggml_tensor * ffn_inp = ggml_add(ctx0, cur, inpSA);        // :178  residual 1
    cur = build_norm(ffn_inp, model.layers[il].ffn_norm, NULL, LLM_NORM_RMS, il); // :184
    cur = build_ffn(cur, ffn_up, ..., ffn_gate, ..., ffn_down, ..., LLM_FFN_SILU, LLM_FFN_PAR, il); // :189
    cur = ggml_add(ctx0, cur, ffn_inp);                        // :220  residual 2
    inpL = cur;
}
cur = build_norm(cur, model.output_norm, NULL, LLM_NORM_RMS, -1);  // :231
cur = build_lora_mm(model.output, cur, model.output_s);            // :240  lm_head -> logits
```

Each step, in plain terms. Shapes are for one token. With a batch of T tokens, every vector
becomes a T-row matrix.

- **Token embedding.** Row `id` of a `[49152 x 576]` table (`ggml_get_rows`,
  `src/llama-graph.cpp:2713`). This step is a lookup, not a multiplication.
- **RMSNorm** (Zhang & Sennrich 2019; used by LLaMA instead of LayerNorm). It divides the
  vector by its root-mean-square, then multiplies by a learned per-channel weight. The CPU
  kernel is `ops.cpp:4110-4140`: `sum += x*x`, `scale = 1.0f/sqrtf(mean + eps)`,
  `y = x*scale*w`. The `*w` part is fused into the same loop (`GGML_RMS_NORM_FUSE_OP_MUL`).
- **Q/K/V projections.** Three matrix multiplications: Q = x·Wq `[576->576]`, K = x·Wk
  `[576->192]`, V = x·Wv `[576->192]`. K and V are only 192 wide = 3 heads x 64. This is
  **grouped-query attention** (GQA): the 9 query heads are split into 3 groups, and each group
  shares one K/V head. That makes the KV cache 3x smaller (section 6).
- **RoPE** (rotary position embedding, Su et al. 2021; adopted by LLaMA). It treats the 64
  numbers of each head as 32 2-D points. Point *i* is rotated by angle `pos * base^(-2i/64)`.
  Because Q and K are both rotated, the dot product Q·K depends only on the *distance*
  between two positions. The KV cache relies on this in section 6.
- **Attention:** `softmax(Q·Kᵀ / sqrt(d) + mask) · V` (Vaswani et al. 2017). Q of the new
  token is dotted with K of every earlier token. The causal mask hides future tokens. Softmax
  turns the scores into weights, and the output is the weighted sum of the V vectors. In ggml
  without flash attention this is literally `kq = ggml_mul_mat(k, q)`, then
  `ggml_soft_max_ext(kq, kq_mask, kq_scale, ...)`, then `kqv = ggml_mul_mat(v, kq)`
  (`src/llama-graph.cpp:3076-3121`). Then the output projection Wo `[576->576]`.
- **Residual add.** `x = x + attention(x)`. Every sub-block adds to a running "residual
  stream" instead of replacing it.
- **SwiGLU MLP** (Shazeer 2020; used by LLaMA). `down( silu(gate(x)) * up(x) )`, with gate and up
  `[576->1536]` and down `[1536->576]`. In `build_ffn`, `LLM_FFN_SILU` with `LLM_FFN_PAR`
  produces `ggml_swiglu_split(ctx0, cur, tmp)` (`llama-graph.cpp:2063`).
- **Output head.** A final RMSNorm, then logits = x·Wout `[576->49152]`. SmolLM2 has **no**
  `output.weight` tensor. Then `models/llama.cpp:44-46` uses the embedding table instead:
  `// if output is NULL, init from the input tok embed`. These are "tied embeddings". This
  detail matters for speed in section 3.

```mermaid
flowchart TD
    ids["token id"] --> emb["get_rows(token_embd)<br/>x: 576 floats"]
    emb --> qkv["RMSNorm(x) * attn_norm, then<br/>Q = x Wq (576), K = x Wk (192), V = x Wv (192)"]
    qkv --> att["RoPE on Q and K, append K and V to the KV cache<br/>per head: softmax(q K^T / 8 + mask) V, 9 q-heads share 3 kv-heads<br/>then x Wo, and x = x + attention"]
    att --> mlp["RMSNorm(x) * ffn_norm, then<br/>down( silu(gate x) * up x ): 576 to 1536 to 576<br/>x = x + mlp"]
    mlp -- "repeat for 30 layers" --> qkv
    mlp --> fin["final RMSNorm, logits = x Wout (tied to token_embd)<br/>sampler picks the next token"]
```

**Where the parameters are.** From the tensor shapes: attention projections are
576·576·2 + 576·192·2 = 884,736 weights per layer. The MLP is 3·576·1536 = 2,654,208 per layer,
so **75%** of each layer. 30 layers give 106,168,320 weights. The embedding (and output head)
has 28,311,552 weights, which is **21%** of this small model. In a 7B model the embedding share
is a few percent. Small models are dominated by their vocabulary.

## 2. ggml: tensors with strides, a static graph, and a thread pool

### Tensors

A ggml tensor is a fixed C struct (`ggml/include/ggml.h:690-722`). It holds the type, four
element counts `ne[4]`, four byte strides `nb[4]`, the op that produces it, up to
`GGML_MAX_SRC` source pointers, and a `data` pointer:

```c
int64_t ne[GGML_MAX_DIMS]; // number of elements
size_t  nb[GGML_MAX_DIMS]; // stride in bytes:
                           // nb[0] = ggml_type_size(type)
                           // nb[1] = nb[0]   * (ne[0] / ggml_blck_size(type)) + padding
                           // nb[i] = nb[i-1] * ne[i-1]
```

`ne[0]` is the **innermost** (contiguous) dimension. Watch out: ggml writes shapes in the
opposite order from numpy. A 576-in, 192-out weight is `ne = [576, 192]`. For quantized types
`nb[0]` is the size of one *block* (18 bytes for Q4_0), not of one element. Because strides are
explicit, `ggml_permute`, `ggml_view_4d` and `ggml_transpose` only change `ne`/`nb` and copy no
data. Attention uses that to split heads (`llama-graph.cpp:3010-3014`).

### The graph is built first, run later

`ggml_mul_mat` does no math. It allocates a result tensor and links it to its inputs
(`ggml/src/ggml.c:3401-3416`):

```c
const int64_t ne[4] = { a->ne[1], b->ne[1], b->ne[2], b->ne[3] };
struct ggml_tensor * result = ggml_new_tensor(ctx, GGML_TYPE_F32, 4, ne);
result->op     = GGML_OP_MUL_MAT;
result->src[0] = a;
result->src[1] = b;
```

Then `ggml_build_forward_expand(gf, logits)` (`ggml.c:7478`) does a depth-first walk from the
output back through `src[]` (`ggml_visit_parents_graph`, `ggml.c:7377`). It appends nodes in
dependency order, so `cgraph->nodes[]` is a topological order. llama.cpp rebuilds this graph
for each batch shape, but the shape only changes between prefill and decode. A scheduler
(`ggml_backend_sched`) assigns nodes to backends (CPU, GPU) and plans memory: the
"`CPU compute buffer size = 102.14 MiB`" line in section 6 is that plan.

### The CPU backend: every thread walks every node

`ggml_graph_compute_thread` (`ggml-cpu.c:3120-3186`) is the same loop on each thread. There is
no task queue per node. All threads take part in every node, each doing slice `ith` of
`nth`, and a barrier separates nodes:

```c
for (int node_n = 0; node_n < cgraph->n_nodes && ...; node_n++) {
    ...
    const int n_fused = ggml_cpu_try_fuse_ops(cgraph, node_n, &params, cplan);
    if (n_fused > 0) { node_n += n_fused; } else { ggml_compute_forward(&params, node); }
    ...
    if (node_n + 1 < cgraph->n_nodes) {
        ggml_barrier(state->threadpool);
    }
}
```

For `MUL_MAT` the work split is dynamic (`ggml-cpu.c:1426-1477`). The output is cut into chunks
of 16 rows x 16 columns, or 64 when one side is 1, as in decode. Each thread starts on chunk
`ith`, then grabs the next one with an atomic counter:
`current_chunk = atomic_fetch_add_explicit(&params->threadpool->current_chunk, 1, ...)`. If
there would be fewer than 4 chunks per thread, it falls back to one slice per thread:
`// If the chunking is poor for the number of threads on this setup, scrap the whole plan.
Re-chunk it by thread.` Before the split, the *activations* (`src1`) are converted to the
weight type's `vec_dot_type`, Q8_0 for Q4_0 (section 3). This conversion is also split across
threads, and a barrier waits for it (`ggml-cpu.c:1393`).

```mermaid
sequenceDiagram
    participant T0 as thread 0
    participant T1 as thread 1
    participant C as atomic current_chunk
    Note over T0,T1: node k = MUL_MAT (weights x activations)
    T0->>T0: quantize my share of activations to Q8_0
    T1->>T1: quantize my share of activations to Q8_0
    T0->>C: store nth (first free chunk)
    Note over T0,T1: ggml_barrier
    T0->>T0: chunk 0 via vec_dot / gemv
    T1->>T1: chunk 1
    T1->>C: fetch_add, gets 2
    T0->>C: fetch_add, gets 3
    Note over T0,T1: ggml_barrier, then node k+1 (e.g. RMS_NORM, rows ith, ith+nth ...)
```

On this 1-vCPU VM `nth = 1`, so all of this collapses to one thread walking the graph. All my
speed numbers are single-thread (`-t 1`). The barrier cost (a spin on an atomic, see
[34-cpu.md](34-cpu.md) section 6) only shows up with several cores.

Two later layers sit on top of the plain `vec_dot` loop. Both showed up in my profiles:

- **Repacking** (`ggml-cpu/repack.cpp:4979-4983`). At load time, Q4_0 weights with
  `ne[1] % 8 == 0` on an AVX2 machine are rearranged into `q4_0_8x8`. Blocks from 8 rows are
  interleaved, so one SIMD pass computes 8 output rows at once
  (`gemv_q4_b32_8x8_q8_0_lut_avx` in the profile). That is why `llama-bench` has a `--repack`
  switch.
- **Tiled K-quant matmul** (`ggml-cpu/tiled/tiled.cpp:1209`). It is used only when the batch
  has `rows >= 8` (`ggml_tiled_min_batch`), so only in prefill.

## 3. Prefill vs decode: why tokens/s ≈ bandwidth / model size

There are two phases with different bottlenecks:

- **Prompt processing (prefill, "pp").** All T prompt tokens go through the graph in one
  batch. Every weight matrix is multiplied by a T-column activation matrix
  (**matrix-matrix**, GEMM). Each weight byte loaded from RAM is reused T times, so this phase
  is **compute-bound**.
- **Token generation (decode, "tg").** One token at a time, so each weight matrix meets a
  single column (**matrix-vector**, GEMV). Every weight is read once and used for exactly
  one multiply-add. One token needs about 2 FLOP per weight, against 0.56 bytes per weight
  at Q4_0. That is roughly 3.5 FLOP/byte, far below what a core can do per byte of DRAM
  traffic. So this phase is **memory-bandwidth-bound**, and

    > tokens/s ≈ effective memory bandwidth / bytes of weights read per token.

### Experiment: llama-bench at -t 1 for each quantization

`llama-bench -m <model> -t 1 -p 128 -n 64 -r 3`. These are three interleaved rounds with the
bandwidth probe. I report round 1, the quietest. Rounds 2-3 were 10-35% lower for tg.

| Model file | Weight bytes (parser) | pp128 t/s | tg64 t/s | tg x bytes = effective GB/s |
|---|---|---|---|---|
| F16 | 269.10 MB | 344.2 ± 4.6 | 34.9 ± 0.9 | **9.4** |
| Q8_0 | 143.03 MB | 329.6 ± 9.0 | 52.8 ± 1.8 | **7.6** |
| Q4_K_M | 103.67 MB | 380.9 ± 8.3 | 102.4 ± 4.8 | **10.6** |
| Q4_0 | 89.94 MB | 540.6 ± 9.3 | 159.1 ± 4.1 | **14.3** |

My AVX-512 probe sums a 256 MiB array, best of 5 passes. In the same windows it read
**13.9-15.1 GB/s**. [34-cpu.md](34-cpu.md) measured 17.5 GB/s scalar and 28 GB/s with SIMD on
an earlier day, so the host was busier today. **Q4_0 decode runs at 14.3 GB/s, the same as the
raw DRAM probe.** The model reads its 90 MB of weights once per token about as fast as the
memory system can deliver them. The model (86 MiB) is bigger than the 54 MiB L3, so it really
streams from DRAM. Going from F16 to Q4_0 cut the bytes by 3.0x and raised tg by 4.6x.

The other formats do *not* reach the bandwidth limit on one core. The profiles show why:

```
perf record -e cpu-clock  llama-bench -m smol-f16.gguf -t 1 -p 0 -n 128
    93.26%  libggml-cpu.so  ggml_vec_dot_f16                 <- fp16 -> fp32 convert + FMA, one core
     1.46%  libggml-cpu.so  ggml_compute_forward_flash_attn_ext
     1.22%  libggml-cpu.so  ggml_compute_forward_mul_mat

perf record -e cpu-clock  llama-bench -m smol-Q4_0.gguf -t 1 -p 0 -n 128
    58.95%  gemv_q4_b32_8x8_q8_0_lut_avx<block<4, 8> >      <- the 30 layers, repacked Q4_0
    24.93%  ggml_vec_dot_q8_0_q8_0                          <- the output head (tied Q8_0 embedding)
     4.16%  ggml_compute_forward_flash_attn_ext             <- attention over the KV cache
     0.63%  ggml_compute_forward_rms_norm_mul_fused
     0.36%  ggml_vec_swiglu_f32
```

- For F16, 93% of the time is in one dot-product kernel, and only 9.4 GB/s comes in. My
  reading (an inference, without hardware counters): one core cannot convert fp16 to fp32
  and do the FMAs fast enough, so it is compute-bound. More threads would help.
- Q8_0 at 7.6 GB/s is the slowest per byte. The verbose load log says
  `tensor 'token_embd.weight' (q8_0) (and 272 others) cannot be used with preferred buffer type
  CPU_REPACK, using CPU instead`. So Q8_0 runs the plain one-row-at-a-time
  `ggml_vec_dot_q8_0_q8_0` and misses the 8-row repacked kernel that Q4_0 gets.
- In the Q4_0 file, the Q8_0 output head is **30.08 MB of the 89.94 MB** read per token
  (33%), and it took **25%** of decode time. The tied embedding is fully read for every
  token, even though the input lookup touches only one row.
- **Attention vs MLP at short context.** Attention arithmetic (flash attention, softmax, rope)
  was about 5% of decode time. The MLP's share is not split out by `perf`, because all
  matmuls go through the same kernel. But by bytes it is 75% of the layer weights, so roughly
  75% of the 59% spent in the layer matmuls. Section 6 shows attention taking over at long
  context.

Prefill is a different story: pp128 for Q4_0 is 541 t/s, **3.4x** its tg. Each prompt token
costs about 2 x 106 M FLOP in the layers, so 541 t/s is about 115 GFLOP/s. If the output head
also ran for every prompt token, it would be about 145 GFLOP/s. That is close to one AVX-512
core's fp32 FMA peak (2 units x 16 lanes x 2 FLOP x 2.6 GHz = 166 GFLOP/s, from the spec, not
measured). The int8 VNNI dot products can exceed it. The pp profile is a GEMM:
`66.72% gemm_q4_b32_8x8_q8_0_lut_avx` and `21.02% ggml_compute_forward_flash_attn_ext_tiled`.

Noise check: one earlier `llama-bench` run (pp512/tg128, `-r 3`) ran while a neighbour's
`ffmpeg` held the CPU. It gave tg F16 17.1, Q8_0 22.6, Q4_K_M 22.7, Q4_0 30.7 t/s and a
"192.15 ± 66.62" pp. The probe read 6.8-7.8 GB/s during that window. The *ratio* tg/bandwidth
held. The absolute numbers did not.

```mermaid
xychart-beta
    title "Decode speed tg64 at -t 1 (bars, tokens/s) vs effective GB/s x 10 (line)"
    x-axis ["F16 269 MB", "Q8_0 143 MB", "Q4_K_M 104 MB", "Q4_0 90 MB"]
    y-axis "tokens/s  |  GB/s x 10" 0 --> 170
    bar [34.9, 52.8, 102.4, 159.1]
    line [94, 76, 106, 143]
```

## 4. Quantization: blocks with their own scale, and integer dot products

### The formats

A quantized tensor is a row of fixed-size **blocks**. Each block carries one or two scales and
a few bits per weight (`ggml/src/ggml-common.h`):

```c
#define QK4_0 32
typedef struct {
    ggml_half d;           // delta
    uint8_t qs[QK4_0 / 2]; // nibbles / quants
} block_q4_0;              // :194-198   2 + 16 = 18 bytes / 32 weights = 4.5 bits

#define QK8_0 32
typedef struct {
    ggml_half d;       // delta
    int8_t  qs[QK8_0]; // quants
} block_q8_0;          // :251-255   2 + 32 = 34 bytes / 32 weights = 8.5 bits
```

**Q4_0**: weight ≈ `d * (q - 8)`, with q a 4-bit value 0..15. Quantizing a block
(`ggml-quants.c:110-145`, `quantize_row_q4_0_ref`) finds the value with the largest
magnitude, keeps its sign, and sets `d = max / -8`. That one value maps exactly to `-8`, the
end of the asymmetric range [-8, +7] that has one more step. Every other value becomes
`MIN(15, (int8_t)(x*id + 8.5f))`. Element *j* goes into the low nibble of byte *j*, and
element *j+16* into the high nibble. **Q8_0** is the same with int8 values and `d = amax/127`.

**K-quants** (Q2_K..Q6_K) use a 256-weight **super-block** made of 8 or 16 sub-blocks. The
sub-block scales are themselves quantized against one fp16 super-scale:

```c
// 4-bit quantization
// 8 blocks of 32 elements each
// weight is represented as x = a * q + b
// Effectively 4.5 bits per weight
typedef struct {
    ... ggml_half d;    // super-block scale for quantized scales
        ggml_half dmin; // super-block scale for quantized mins
    uint8_t scales[K_SCALE_SIZE]; // scales and mins, quantized with 6 bits
    uint8_t qs[QK_K/2];           // 4--bit quants
} block_q4_K;    // ggml-common.h:322-337  2+2+12+128 = 144 bytes / 256 = 4.5 bits
```

So Q4_K spends the same 4.5 bits as Q4_0, but it gets a separate scale **and** offset (min)
for each 32 weights. The cost of those is spread over 256 weights: 6-bit scales instead of
fp16. Q6_K is 210 bytes per 256 (6.5625 bits).

**`Q4_K_M` is a recipe, not a type.** `llama-quant.cpp` picks a type per tensor. `attn_v` and
some `ffn_down` layers get Q6_K (`use_more_bits(...)`, `:647`, `:705`), and the rest get Q4_K.
On this model almost none of that happened. Q4_K needs rows divisible by 256, and SmolLM2 rows
are 576 wide. `tensor_type_fallback` (`llama-quant.cpp:438-490`) logged **180** warnings like

```
warning: blk.0.attn_q.weight  - ncols 576 not divisible by 256 (required for type q4_K) -> falling back to q5_0
```

**IQ-quants and the importance matrix.** An *imatrix* is a file of per-input-channel weights,
the average squared activation seen on calibration text. With one, `quantize_row_q4_0_impl`
(`ggml-quants.c:2080-2105`) no longer just scales to the max. It weights each element by
`qw[j] * sqrtf(sigma2 + xb[j]*xb[j])` and lets `make_qx_quants` search for the scale that
minimizes the *weighted* squared error. Weights that meet large activations get quantized more
carefully. IQ4_NL keeps the Q4_0 block shape but maps the 16 codes through a non-uniform table
(`kvalues_iq4nl`, `ggml-common.h:1120`) instead of an even grid.

### Experiment: sizes and bits per weight

I quantized the F16 file with `llama-quantize` (1.2-4.3 s each, ~218 MB max RSS). Then I parsed
every output with my GGUF reader and summed the bytes per type:

| File | File size | Per-type breakdown (from the tensor infos) | Avg bits/weight |
|---|---|---|---|
| F16 | 270,885,952 | 211 F16 + 61 F32 (norm vectors) | 16.004 |
| Q8_0 | 144,811,072 | 211 Q8_0 | 8.506 |
| Q4_K_M | 105,454,144 | 166 Q5_0, 16 Q4_K, 14 Q6_K, 15 Q8_0 | 6.165 |
| Q4_0 | 91,726,912 | 210 Q4_0 + **token_embd Q8_0** | 5.349 |
| Q4_0 + imatrix | 91,893,056 | 207 Q4_0, **3 Q4_1** (first `n_layer/8` ffn_down, `llama-quant.cpp:717-722`), 1 Q8_0 | 5.359 |
| IQ4_NL + imatrix | 91,727,168 | 210 IQ4_NL + 1 Q8_0 | 5.349 |

The per-type bits come out exactly as the struct sizes predict: Q4_0 and IQ4_NL **4.500**,
Q5_0 5.500, Q6_K 6.562, Q8_0 8.500. Q4_0 averages 5.35, not 4.5, because of one tensor: the
embedding. Its 576-wide rows are not a multiple of 256, so it took the Q6_K->Q8_0 fallback
(`warning: token_embd.weight ... -> falling back to q8_0`). In this model it is 21% of the
weights.

### The dot product: quantize the activations too, then use integer SIMD

The CPU never dequantizes a whole weight matrix to floats. For each weight type,
`type_traits_cpu` names a `vec_dot_type`. For `GGML_TYPE_Q4_0` it is
`.vec_dot = ggml_vec_dot_q4_0_q8_0, .vec_dot_type = GGML_TYPE_Q8_0` (`ggml-cpu.c:243-246`). The
float activation vector is quantized once to Q8_0 (`from_float`, section 2). Then each block
pair is an **int8 x int4 dot product**, scaled by the product of the two fp16 scales. The AVX2
path (`ggml-cpu/arch/x86/quants.c:765-807`, helpers at `:90-133`):

```c
// Unpack 32 4-bit fields into 32 bytes
static inline __m256i bytes_from_nibbles_32(const uint8_t * rsi) {
    const __m128i tmp = _mm_loadu_si128((const __m128i *)rsi);
    const __m256i bytes = MM256_SET_M128I(_mm_srli_epi16(tmp, 4), tmp);   // high nibbles | low nibbles
    const __m256i lowMask = _mm256_set1_epi8( 0xF );
    return _mm256_and_si256(lowMask, bytes);
}
...
for (; ib < nb; ++ib) {
    /* Compute combined scale for the block */
    const __m256 d = _mm256_set1_ps( GGML_CPU_FP16_TO_FP32(x[ib].d) * GGML_CPU_FP16_TO_FP32(y[ib].d) );
    __m256i qx = bytes_from_nibbles_32(x[ib].qs);
    const __m256i off = _mm256_set1_epi8( 8 );
    qx = _mm256_sub_epi8( qx, off );                          // [0..15] -> [-8..7]
    __m256i qy = _mm256_loadu_si256((const __m256i *)y[ib].qs);
    const __m256 q = mul_sum_i8_pairs_float(qx, qy);          // 32 int8 products -> 8 floats
    /* Multiply q with scale and accumulate */
    acc = _mm256_fmadd_ps( d, q, acc );
}
sumf = hsum_float_8(acc);
```

`mul_sum_i8_pairs_float` (`:122-133`) works around the fact that x86's byte multiply
`_mm256_maddubs_epi16` needs one *unsigned* operand. It takes `|x|` with `_mm256_sign_epi8(x, x)`
and moves x's sign onto y with `_mm256_sign_epi8(y, x)`. On CPUs with AVX-512 VNNI, like
this VM, the multiply-and-add becomes one `_mm256_dpbusd_epi32` (`:106-109`). Q4_K's kernel
(`:2102-2181`) is the same idea with one extra trick. Q8_K blocks carry `bsums`, the sums of
each group of 16 activations. The `min * sum(activations)` term is then computed once per
sub-block (`acc_m`), not once per weight.

```mermaid
flowchart TD
    w["block_q4_0: d (fp16) + 16 bytes<br/>32 weights as nibbles"] --> un["load 16 bytes, shift copy by 4,<br/>AND 0x0F: 32 bytes 0..15"]
    un --> sub["subtract 8: int8 -8..7"]
    a["activation row (fp32)"] --> q8["quantize once to block_q8_0<br/>d (fp16) + 32 int8"]
    sub --> mul["int8 x int8 multiply, add pairs<br/>maddubs + madd, or dpbusd (VNNI)"]
    q8 --> mul
    mul --> f["8 int32 partial sums to float"]
    f --> fma["acc += (d_w x d_a) x sums<br/>one FMA per block"]
    fma -- "next block" --> w
    fma --> h["horizontal add: one output value"]
```

### Experiment: Q4_0 in 40 lines of numpy, checked against llama.cpp

```python
def quantize_q4_0(x):                      # x: float32[n], n % 32 == 0 (port of quantize_row_q4_0_ref)
    x = x.astype(np.float32).reshape(-1, 32)
    idx = np.argmax(np.abs(x), axis=1)     # first index of the largest |v|, like the C loop with '<'
    mx = x[np.arange(len(x)), idx]         # signed value with the largest magnitude
    d = (mx / np.float32(-8)).astype(np.float32)
    inv = np.where(d != 0, np.float32(1) / np.where(d != 0, d, 1), 0).astype(np.float32)
    q = np.trunc(x * inv[:, None] + np.float32(8.5)).astype(np.int8)  # (int8_t)(x*id + 8.5f)
    q = np.minimum(q, 15).astype(np.uint8)
    qs = q[:, :16] | (q[:, 16:] << 4)       # element j in low nibble, element j+16 in high nibble
    return d.astype(np.float16), qs

def to_bytes(d16, qs):                     # block_q4_0 = { ggml_half d; uint8_t qs[16]; } = 18 bytes
    out = np.zeros((len(d16), 18), np.uint8)
    out[:, :2] = d16.view(np.uint8).reshape(-1, 2)
    out[:, 2:] = qs
    return out.tobytes()

def dequantize_q4_0(raw):
    b = np.frombuffer(raw, np.uint8).reshape(-1, 18)
    d = b[:, :2].copy().view(np.float16).astype(np.float32)   # shape (nb, 1)
    lo = (b[:, 2:] & 0x0F).astype(np.int8) - 8
    hi = (b[:, 2:] >> 4).astype(np.int8) - 8
    return (np.concatenate([lo, hi], axis=1) * d).reshape(-1)
```

The test harness reads the first 1,024 blocks of a tensor from the F16 file and the same
tensor's bytes from the `llama-quantize` Q4_0 file (using the parser below). It compares the
bytes, then calls the real `dequantize_row_q4_0` in `libggml-base.so` through `ctypes`:

```
tensor blk.0.attn_q.weight ne [576, 576] types 1 -> 2
numpy quantize vs llama-quantize: 1024/1024 blocks byte-identical
numpy dequantize vs libggml dequantize_row_q4_0: max |diff| = 0.0
block 0 raw bytes: b0 b0 99 67 79 9d 80 89 d7 a3 87 78 8a 9d bb 87 79 84
block 0 d = -0.146484375
block 0 original : [-0.0752   0.16211 -0.09912 -0.73047  1.17188 -0.11865  0.08057  0.68359]
block 0 dequant  : [-0.14648  0.14648 -0.14648 -0.73242  1.17188 -0.14648  0.14648  0.73242]
RMS error over 32768 weights: 0.025924  (RMS weight 0.259445)
(blk.10.ffn_up.weight: also 1024/1024 identical, max diff 0.0, RMS error 0.017518 vs 0.200859)
```

Reading block 0 by hand: `b0 b0` is fp16 `-0.1465`. The block's largest value is `+1.17188`
(element 4), so `d = 1.17188 / -8`. Byte 4 of `qs` is `0x80`: low nibble 0 means
`(0-8) x -0.1465 = +1.1719`. The extreme value is exact, and the small ones collapse onto
the ±0.146 grid. The RMS error is about **10% of the RMS weight**. Section 5 measures what
that costs.

## 5. Experiment: what quantization costs in quality (perplexity)

Perplexity is `exp(mean negative log-likelihood)` of the true next token: "how many choices
the model is effectively torn between". Lower is better. I ran `llama-perplexity -c 256 -b 256
-t 1` on the first 24,000 bytes of *Pride and Prejudice* (Project Gutenberg #1342, public
domain). That gives 23 chunks of 256 tokens. The book is almost certainly in the training
data, so the absolute values are optimistic. Only the comparison between quantizations
matters here.

| Weights | Bits/weight | PPL | Δ vs F16 | Time / max RSS (KiB) |
|---|---|---|---|---|
| F16 | 16.00 | 17.955 ± 0.879 | — | 49.5 s / 354,464 |
| Q8_0 | 8.51 | 18.011 ± 0.882 | +0.3% | 45.1 s / 230,308 |
| Q4_K_M (mostly Q5_0 here) | 6.17 | 18.892 ± 0.919 | +5.2% | 43.8 s / 201,476 |
| IQ4_NL + imatrix | 5.35 | 19.543 ± 0.963 | +8.8% | 30.6 s / 238,368 |
| Q4_0 + imatrix | 5.36 | 20.342 ± 1.011 | +13.3% | 34.1 s / 236,912 |
| Q4_0 | 5.35 | 22.254 ± 1.142 | **+23.9%** | 33.3 s / 237,568 |

The ± is llama-perplexity's own error estimate for the absolute value. The differences between
rows are much more certain than that, because all rows score the same tokens. Even so, 6k tokens
is a small sample. Findings:

- **8 bits is free** (+0.3%). Q8_0 is the "safe" choice.
- **At the same 4.5 bits, smarter quantization recovers most of the loss.** Plain Q4_0 is +24%.
  The imatrix-weighted scale search alone brings it to +13%, and the non-linear IQ4_NL grid to
  +9%, with identical file sizes.
- Tiny models suffer more. With 576-wide rows, every weight carries more of the function than
  in a 4096-wide 7B model. The commonly quoted "Q4_K_M ≈ +1-3% PPL" comes from 7B+ models
  (llama.cpp README and PR discussions, not measured here).

```mermaid
xychart-beta
    title "Perplexity, 5.9k tokens of Pride and Prejudice (lower is better)"
    x-axis ["F16", "Q8_0", "Q4_K_M", "IQ4_NL+im", "Q4_0+im", "Q4_0"]
    y-axis "perplexity" 16 --> 23
    bar [17.95, 18.01, 18.89, 19.54, 20.34, 22.25]
```

## 6. GGUF: a file you can mmap

The format is documented at the top of `ggml/include/gguf.h:1-30`:

```
// 1. File magic "GGUF" (4 bytes).
// 2. File version (uint32_t).
// 3. Number of ggml tensors in file (int64_t).
// 4. Number of key-value-pairs in file (int64_t).
// 5. For each KV pair: key (string), value type (gguf_type), value (or array type + count + elements)
// 6. For each ggml tensor: name, n_dims (uint32_t), ne[] (int64_t each), type (ggml_type), offset (uint64_t)
// 7. The tensor data binary blob (optional, aligned).
// Strings are serialized as the string length (uint64_t) followed by the C string without the null terminator.
// If the special key "general.alignment" (uint32_t) is defined it is used for alignment,
//   otherwise GGUF_DEFAULT_ALIGNMENT is used.
```

`GGUF_VERSION 3`, `GGUF_DEFAULT_ALIGNMENT 32` (`gguf.h:41-46`). Everything a runtime needs is in
the metadata: hyperparameters, the whole tokenizer (vocab, merges, token types), the chat
template, the special token ids. A GGUF file is self-contained, unlike a PyTorch checkpoint
plus `config.json` plus `tokenizer.json`.

### Experiment: parse it with `struct`

The parser is 60 lines of Python (`struct.unpack` for each field). Output for the F16 file,
trimmed:

```
magic=b'GGUF' version=3 n_tensors=272 n_kv=33
  kv general.architecture                          'llama'
  kv llama.block_count                             30
  kv llama.embedding_length                        576
  kv llama.attention.head_count                    9
  kv llama.attention.head_count_kv                 3
  kv general.file_type                             1
  kv tokenizer.ggml.model                          'gpt2'
  kv tokenizer.ggml.pre                            'smollm'
  kv tokenizer.ggml.tokens                         [array of 49152: ['<|endoftext|>', '<|im_start|>', '<|im_end|>', ...
  kv tokenizer.ggml.merges                         [array of 48900: ['Ġ t', 'Ġ a', 'i n', 'h e', 'Ġ Ġ']...]
  kv tokenizer.chat_template                       "{% for message in messages %}..."
header+metadata+tensor infos = 1785664 bytes; data blob starts at 1785664 (align 32)
  token_embd.weight            ne=[576, 49152]       F16    offset=0        (abs 1785664,  %32=0)
  blk.0.attn_norm.weight       ne=[576]              F32    offset=56623104 (abs 58408768, %32=0)
  blk.0.ffn_down.weight        ne=[1536, 576]        F16    offset=56625408 (abs 58411072, %32=0)
  blk.0.attn_k.weight          ne=[576, 192]         F16    offset=61936128 (abs 63721792, %32=0)
type   tensors       params        bytes bits/weight
F16        211  134,479,872  268,959,744      16.000
F32         61       35,136      140,544      32.000
total params 134,515,008  tensor bytes 269,100,288  avg 16.004 bits/weight
```

The header is 1.79 MB, and **1.7 MB of it is the tokenizer** (49,152 tokens + 48,900 merges as
strings). 272 tensors = 1 embedding + 30 x 9 per layer + 1 `output_norm`. There is no
`output.weight`, which confirms the tied head. Offsets are relative to the aligned start of the
blob, and every tensor lands on a 32-byte boundary. 32 is the AVX2 vector width.

Loading is `mmap(NULL, file->size(), PROT_READ, MAP_SHARED, fd, 0)` (`src/llama-mmap.cpp:485-495`,
plus `MAP_POPULATE` when prefetching and `posix_madvise` hints). The loader refuses mmap if the
data offset is not aligned (`llama-model-loader.cpp:695`). The log line
`load_tensors: CPU_Mapped model buffer size = 136.40 MiB` means the Q8_0 weights are **page
cache pages of the file**: no heap allocation, no copy. They are shared between processes, and
the kernel can drop them under memory pressure (see [35-allocators.md](35-allocators.md) on
`mmap` vs heap and what RSS counts). Repacked Q4_0 is the exception: rearranged weights must
live in an anonymous buffer.

```mermaid
flowchart TD
    m["magic GGUF, version 3<br/>n_tensors 272, n_kv 33"] --> kvs["33 metadata KV pairs<br/>architecture, hyperparameters,<br/>tokenizer vocab + merges, chat template<br/>(1.7 MB of the 1.79 MB header)"]
    kvs --> ti["272 tensor infos<br/>name, n_dims, ne[], ggml_type, offset"]
    ti --> pad["padding to general.alignment (32)"]
    pad --> blob["tensor data blob<br/>each tensor at blob + offset, 32-byte aligned<br/>raw blocks exactly as in memory"]
    blob -. "mmap PROT_READ MAP_SHARED" .-> mem["tensor->data points into page cache<br/>CPU_Mapped buffer, zero copy"]
```

## 7. The KV cache: memory, quantization, and context shifting

In decode, the new token's query must attend to the keys and values of all earlier tokens.
Those do not change once computed: K and V depend only on the token and its position. So
llama.cpp stores them, one K and one V tensor per layer (`llama-kv-cache.cpp:232-233`):

```cpp
ggml_tensor * k = has_k ? ggml_new_tensor_3d(ctx, type_k, n_embd_k_gqa, kv_size, n_stream) : nullptr;
ggml_tensor * v = has_v ? ggml_new_tensor_3d(ctx, type_v, n_embd_v_gqa, kv_size, n_stream) : nullptr;
```

`n_embd_k_gqa` is `n_head_kv x head_dim` = 3 x 64 = 192. GQA shrinks the cache here. Size:

> KV bytes = 2 (K and V) x n_layer x n_head_kv x head_dim x n_ctx x bytes per element
> = 2 x 30 x 3 x 64 x n_ctx x 2 (f16) = **23,040 bytes per token**

### Experiment: measured KV size, RSS, and q8_0 cache

`llama-completion -m smol-Q8_0.gguf -c {512,4096} -ctk {f16,q8_0} -ctv {f16,q8_0} -n 4 -v`:

| n_ctx | cache type | formula | `llama_kv_cache: size =` | max RSS (KiB) |
|---|---|---|---|---|
| 512 | f16 | 11.25 MiB | `11.25 MiB (512 cells, 30 layers), K (f16): 5.62 MiB, V (f16): 5.62 MiB` | 186,624 |
| 512 | q8_0 | 11.25 x 34/64 = 5.98 MiB | `5.98 MiB ... K (q8_0): 2.99 MiB, V (q8_0): 2.99 MiB` | 182,052 |
| 4096 | f16 | 90.00 MiB | `90.00 MiB (4096 cells, 30 layers), K (f16): 45.00 MiB, V (f16): 45.00 MiB` | 267,372 |
| 4096 | q8_0 | 47.81 MiB | `47.81 MiB ... K (q8_0): 23.91 MiB, V (q8_0): 23.91 MiB` | 225,068 |

The formula matches to the last digit. Q8_0 costs 34 bytes per 32 values, so a Q8_0 cache is
53% of f16. RSS rose by 80,748 KiB (78.9 MiB) from 512 to 4096 with f16, against 78.75 MiB
predicted, so the cache really is resident memory. The compute buffer grew a little too
(102.14 -> 106.77 MiB), because the attention scratch scales with n_ctx. Context sizes are
rounded up to a multiple of 256 (`GGML_PAD(cparams.n_ctx, 256)`, `llama-context.cpp:410`).

Two details showed up in the q8_0 log:

- `enabling flash_attn since it is required for quantized V cache`. Without flash attention, V
  is used transposed in a plain `mul_mat` (section 1), which needs a float layout. The flash
  attention kernel (`ops.cpp:8957-9030`) reads one K row and one V row at a time and keeps an
  **online softmax**: a running max `M` and sum `S`. When a new max appears it rescales the
  accumulator (`ms = expf(Mold - M)`), so the full `[n_q x n_kv]` score matrix never exists.
- `init_rotation: CPU rotation buffer size = 0.94 MiB`. For quantized K/V, this commit
  multiplies head vectors by a **Hadamard rotation** before quantizing
  (`llama-kv-cache.cpp:310-336`, opt out with `LLAMA_ATTN_ROT_DISABLE`). Rotation spreads
  outlier channels across all 64 values, so one big value no longer ruins a block's scale. This
  is the QuaRot/QuIP idea applied to the cache.

### Experiment: decode slows down as the cache fills

`llama-bench -m smol-Q4_0.gguf -t 1 -n 32 -d 0,512,2048,4096` (`-d` pre-fills the cache to that
depth first):

| depth | tg32 t/s | KV bytes read per token (f16) | weights read per token |
|---|---|---|---|
| 0 | 129.5 | 0 | 89.9 MB |
| 512 | 76.6 | 11.8 MB | 89.9 MB |
| 2048 | 32.0 | 47.2 MB | 89.9 MB |
| 4096 | 15.7 (flash attn on) / 24.6 (flash attn off) | 94.4 MB | 89.9 MB |

At 4096 tokens of context, the cache this model reads per token is *bigger than the model*.
Speed drops 8x, much more than the 2x that bytes alone predict. So at this depth attention is
compute-bound on one core: 9 heads x 4096 dot products of 64, fp16 conversions, and `expf`.
With `-fa 1` the run was 14.5 t/s. With `-fa 0` it was 24.6 t/s: on this CPU, single thread,
the non-flash path (two big `mul_mat`s plus a vectorized softmax) beat the row-at-a-time
online-softmax loop. On GPUs flash attention wins. The CPU result is my measurement, and the
reason is my reading of the two code paths.

```mermaid
xychart-beta
    title "Q4_0 decode tokens/s vs tokens already in the KV cache (-t 1, flash attn auto)"
    x-axis "context depth" [0, 512, 2048, 4096]
    y-axis "tokens/s" 0 --> 140
    bar [129.5, 76.6, 32.0, 15.7]
```

### Context shifting

When the cache is full, `llama-completion` throws away half of the old tokens and slides the
rest down (`tools/completion/completion.cpp:579-587`):

```cpp
const int n_discard = n_left/2;
llama_memory_seq_rm (mem, 0, params.n_keep            , params.n_keep + n_discard);
llama_memory_seq_add(mem, 0, params.n_keep + n_discard, n_past, -n_discard);
n_past -= n_discard;
```

`seq_add` with a negative delta does not recompute anything. The cached K vectors were
RoPE-rotated for their *old* positions. Rotations compose, so rotating by `-n_discard` gives
exactly the K for the new position. `build_graph_shift` / `build_rope_shift`
(`llama-kv-cache.cpp:2089-2160`) runs `ggml_rope_ext_inplace` on the cache with the shift as
the "position". For a quantized cache it first casts to f32 (`// dequantize to f32 -> RoPE ->
quantize back`). V has no position and is untouched. This is the payoff of RoPE's "relative
only" property from section 1.

Run with `-c 256 -n 400 --context-shift --ignore-eos -v`:

```
 that  D n_past = 255
 caused D context full, swapping: n_past = 255, n_left = 255, n_ctx = 256, n_keep = 0, n_discard = 127
        D after swap: n_past = 128
```

Generation continued to 400 tokens in a 256-slot cache, with two shifts. The model has
"forgotten" the discarded half: this is a sliding window, not memory.

```mermaid
stateDiagram-v2
    [*] --> Filling: prompt prefill
    Filling --> Filling: decode, write K,V at n_past
    Filling --> Full: n_past == n_ctx - 1
    Full --> Shift: seq_rm(n_keep .. n_keep+n_discard)
    Shift --> Rerope: seq_add(rest, -n_discard)
    Rerope --> Filling: RoPE K by -n_discard in place, n_past -= n_discard
```

## 8. Tokenizer and samplers: the two ends of the loop

### BPE tokenization

The GGUF says `tokenizer.ggml.model = 'gpt2'`, i.e. byte-level BPE, with pre-tokenizer
`'smollm'`. Two stages (`src/llama-vocab.cpp`):

1. **Pre-split with regexes** (`:366-378`). For SmolLM the list is `"\\p{N}"` (every digit on
   its own), then the GPT-2 pattern `'s|'t|'re|'ve|'m|'ll|'d| ?\\p{L}+| ?\\p{N}+|
   ?[^\\s\\p{L}\\p{N}]+|\\s+(?!\\S)`. A leading space sticks to the following word.
2. **Merge within each piece** (`llm_tokenizer_bpe_session`, `:700-790`). Start from single
   UTF-8 characters. Push every adjacent pair that appears in the merges list onto a priority
   queue keyed by **merge rank**, earliest learned first (`llm_bigram_bpe::comparator`,
   `:265-270`). Pop the best pair and merge it. Then push the two new pairs with its
   neighbours. Stale entries are skipped (`// Skip this bigram if it's outdated`). Repeat
   until no pair is in the table, then map each remaining symbol to its id.

`llama-tokenize -m smol-f16.gguf -p "The KV cache doesn't grow: llama.cpp runs 135M params at
1,234 tok/s on a CPU."` gives 34 tokens:

```
[504, 659, 70, 13842, 2761, 982, 1075, 42, 303, 4130, 81, 30, 35392, 7313, 216, 33, 35, 37, 61,
 9340, 418, 216, 33, 28, 34, 35, 36, 45395, 31, 99, 335, 253, 17756, 30]
'The' ' K' 'V' ' cache' ' doesn' ''t' ' grow' ':' ' l' 'lam' 'a' '.' 'cpp' ' runs' ' ' '1' '3' '5' 'M'
' params' ' at' ' ' '1' ',' '2' '3' '4' ' tok' '/' 's' ' on' ' a' ' CPU' '.'
```

Common words are one token, with their leading space (`' cache'`, `' CPU'`). "llama" is not in
the vocabulary and becomes `' l' 'lam' 'a'`. Every digit is its own token because of the
`\p{N}` rule, so `1,234` costs 5 tokens. `"unbelievably Schwarzschild"` became
`'un' 'belie' 'v' 'ably' ' Schwarz' 's' 'child'`.

### The sampler chain

The model outputs 49,152 logits. A **chain** of samplers filters and reshapes them, and the
last one draws a token. The default order is in `common/common.h:266-276`: penalties, DRY,
top-n-sigma, **top-k**, typical-p, **top-p**, **min-p**, XTC, **temperature**, then `dist`
draws. Defaults (`common.h:230-241`): `top_k = 40`, `top_p = 0.95f`, `min_p = 0.05f`,
`temp = 0.80f`.

| Sampler | What it does | Code |
|---|---|---|
| top-k | keep the k highest logits | `llama_sampler_top_k_impl`, `llama-sampler.cpp:322` |
| top-p (nucleus) | softmax, sort, keep the smallest prefix whose probability sum ≥ p | `:1556-1610`; partial-sorts only the top 256 first if the vocab is large |
| min-p | keep tokens with p ≥ min_p x p_max. Done in logit space: `min_logit = max_logit + logf(ctx->p)` | `:1756-1800` |
| temperature | `logit /= temp`. `temp <= 0` keeps only the argmax (greedy) | `llama_sampler_temp_impl`, `:266-292` |
| dist | softmax, then one uniform draw from a seeded `std::mt19937` | `llama_sampler_dist_apply`, `:1157` |

Temperature divides logits *before* the softmax. Low T sharpens the distribution and high T
flattens it. In this chain, the truncation samplers run *before* temperature, so a high
temperature only reshuffles among the tokens that survived top-k/top-p/min-p.

### Experiment: temperature and seed

`llama-completion -m smol-Q8_0.gguf -p "The old lighthouse keeper opened the door and saw" -n 24`:

| Settings | Continuation |
|---|---|
| `--temp 0` | the ship's captain, a grizzled old man with a thick beard, standing at the helm, his eyes fixed intently |
| `--temp 0.7 --seed 42` | the ship slowly drift closer. He knew she was a different one, not just a ship, but a vessel on a |
| `--temp 0.7 --seed 42` (again) | *identical to the line above* |
| `--temp 0.7 --seed 7` | the sea from the windows. He looked out at the waves crashing against the rocks, the sun beating down on the hull |
| `--temp 1.5 --seed 42` | his friend walking along the beach. He was relieved to find that his friend had fallen asleep and that he was back in |
| `--temp 1.5 --seed 42 --top-k 0 --top-p 1.0 --min-p 0` | Anderson flattered… nearly as bad as it looks! Images testify! fallopian calcares! Houseworan like |

Greedy and fixed-seed runs are fully deterministic on one thread. Temperature 1.5 is still
fluent *with* the default filters, because min-p 0.05 and top-p 0.95 already cut the tail. The
same temperature with all filters off samples from the whole 49k-token tail and produces word
salad. Filters, not temperature, are what keep output sane.

## Things that make llama.cpp special

- **One small C library under everything.** ggml is a few files: tensors with explicit byte
  strides, an op graph, and one hand-written kernel per (op, type, ISA). There is no autograd
  framework, no Python, and no BLAS requirement. The CPU loop has every thread walk every node,
  split the work, and meet at a barrier.
- **Quantization designed for the dot product.** Blocks of 32 or 256 weights with their own
  scale. Activations are quantized to Q8 on the fly, and the inner loop is int8 SIMD
  (`maddubs`/`dpbusd`) with one float FMA per block. My numpy port of Q4_0 matched
  `llama-quantize` byte for byte.
- **Decode is a memory benchmark.** Q4_0 decode on one core pulled 14.3 GB/s, the same as a
  raw AVX-512 streaming read (14-15 GB/s). Tokens/s ≈ bandwidth / bytes per token held. Formats
  that did not reach it were compute-bound on a single core (F16 conversion, un-repacked Q8_0).
- **Smart 4-bit beats plain 4-bit at equal size.** Same 5.35 bits/weight: Q4_0 +24% perplexity,
  Q4_0+imatrix +13%, IQ4_NL+imatrix +9%. Q8_0 costs 0.3%.
- **Weight layout tuned per CPU at load time.** Q4_0 is repacked into 8-row interleaved blocks
  for AVX2 GEMV/GEMM. Separate tiled K-quant kernels are used for batches of 8 or more.
- **A file format that is the memory layout.** GGUF = header + metadata (including the whole
  tokenizer and chat template) + 32-byte-aligned raw blocks. Loading is one `mmap`.
- **A KV cache that you can shrink, quantize and slide.** GQA makes it 3x smaller here. A Q8_0
  cache halves it (Hadamard-rotated first). Because RoPE is relative, context shifting is one
  in-place re-rotation of K. At 4k context the cache is bigger than this model.

## Where to start reading

1. `src/models/llama.cpp:99-246`: the whole llama forward pass in 150 lines. Then
   `src/llama-graph.cpp`: `build_attn_mha` (`:2990`), `build_ffn` (SwiGLU at `:2063`),
   `build_inp_embd` (`:2669`).
2. `ggml/include/ggml.h:690` (`struct ggml_tensor`) and `:391` (`enum ggml_type`). Then
   `ggml/src/ggml.c`: `ggml_mul_mat` (`:3401`) and `ggml_visit_parents_graph` (`:7377`).
3. `ggml/src/ggml-common.h:180-380`: every block struct with a `static_assert` on its size.
4. `ggml/src/ggml-quants.c`: `quantize_row_q4_0_ref` (`:110`), `dequantize_row_q4_0` (`:462`),
   `quantize_row_q4_0_impl` with imatrix (`:2080`), `make_qkx2_quants` (`:808`).
5. `ggml/src/ggml-cpu/arch/x86/quants.c`: `ggml_vec_dot_q4_0_q8_0` (`:765`),
   `ggml_vec_dot_q4_K_q8_K` (`:2102`). Compare the AVX2, AVX and SSSE3 branches.
6. `ggml/src/ggml-cpu/ggml-cpu.c`: `type_traits_cpu` (`:215-415`), `ggml_compute_forward_mul_mat`
   (`:1264-1480`), `ggml_graph_compute_thread` (`:3120`). Then `ops.cpp` flash attention (`:8834`).
7. `ggml/include/gguf.h` (format comment) and `src/llama-mmap.cpp:485`.
8. `src/llama-kv-cache.cpp` (`:232`, `:2089`), `src/llama-sampler.cpp`,
   `src/llama-vocab.cpp:700-790`, `src/llama-quant.cpp` (per-tensor type rules, `:438` fallback).
9. Try it (CPU only; about 7 CPU-minutes to build these targets):
   ```bash
   git clone --depth 1 https://github.com/ggml-org/llama.cpp && cd llama.cpp
   cmake -B build -DGGML_NATIVE=ON -DLLAMA_CURL=OFF -DLLAMA_BUILD_SERVER=OFF
   make -C build -j1 llama-bench llama-quantize llama-perplexity llama-tokenize llama-completion
   curl -LO https://huggingface.co/bartowski/SmolLM2-135M-Instruct-GGUF/resolve/main/SmolLM2-135M-Instruct-f16.gguf
   build/bin/llama-quantize SmolLM2-135M-Instruct-f16.gguf q4_0.gguf Q4_0
   build/bin/llama-bench -m q4_0.gguf -t 1 -p 128 -n 64 -d 0,2048
   build/bin/llama-tokenize -m q4_0.gguf -p "llama.cpp costs 1,234 tokens"
   perf record -e cpu-clock build/bin/llama-bench -m q4_0.gguf -t 1 -p 0 -n 128 && perf report
   ```

Related notes: [34-cpu.md](34-cpu.md) (memory bandwidth, caches, SIMD), [35-allocators.md](35-allocators.md)
(mmap vs heap memory, RSS), [51-ffmpeg-video.md](51-ffmpeg-video.md) (another hand-tuned SIMD
codebase, with per-ISA kernels selected at runtime).

---

[← 51. FFmpeg and video compression](51-ffmpeg-video.md) · [Index](README.md) · [53. Linkers and loaders →](53-linkers-loaders.md)

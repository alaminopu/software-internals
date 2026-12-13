# Vector search: HNSW graphs, IVF lists, product quantization and pgvector

Sources read: `nmslib/hnswlib` at `ca42672` (2026-09-14, "Merge pull request #682 from
nmslib/f/v0.10.0-rc.2"): `hnswlib/hnswalg.h`, `space_l2.h`, `hnswlib.h`.
`facebookresearch/faiss` at `9acf8b0` (2026-11-03): `faiss/impl/HNSW.cpp`, `impl/HNSW.h`,
`IndexHNSW.cpp`, `IndexIVF.cpp`, `IndexIVFPQ.cpp`, `impl/ProductQuantizer.cpp`,
`utils/distances_simd.cpp`, `utils/distances.cpp`, `Clustering.cpp`.
`pgvector/pgvector` at `b0665dc` (2026-11-03, version 0.8.7 in `vector.control`): `src/hnsw.h`,
`hnsw.c`, `hnswbuild.c`, `hnswinsert.c`, `hnswscan.c`, `hnswutils.c`, `ivfflat.c`,
`ivfkmeans.c`, `ivfscan.c`, `CHANGELOG.md`. For the Lucene part I read the existing clone
`apache/lucene` at `c1eb27b` (2026-11-04): `util/hnsw/HnswGraphBuilder.java`,
`FilteredHnswGraphSearcher.java`, `search/AbstractKnnVectorQuery.java`.
Papers cited: Malkov & Yashunin, *Efficient and robust approximate nearest neighbor search using
Hierarchical Navigable Small World graphs* (arXiv 2016, IEEE TPAMI 2018); Jégou, Douze & Schmid,
*Product quantization for nearest neighbor search* (IEEE TPAMI 2011); Subramanya et al.,
*DiskANN: Fast Accurate Billion-point Nearest Neighbor Search on a Single Node* (NeurIPS 2019);
Patel et al., *ACORN* (2024, cited in the Lucene source). I describe the papers from memory and
from what the code says about them. I did not re-read them for this note.
Experiments: Python 3.11.6 venv with the pip wheels **numpy 2.4.6, faiss-cpu 1.15.1,
hnswlib 0.8.0**. The wheels are older than the source I read: hnswlib 0.8.0 is behind the
v0.10.0-rc source, and the faiss 1.15.1 wheel is older than `9acf8b0`. The algorithms I
describe are the same in both, but line numbers refer to the source. pgvector **0.8.7** was
built from the clone with PGXS (`make`, default `-march=native`) against Debian's **PostgreSQL
15.19** (`postgresql-server-dev-15` from apt). It ran in a private cluster with
`shared_buffers=128MB`, `maintenance_work_mem=256MB`, no parallel workers, and `fsync=off`.
The data is **GloVe 6B 100-d** word vectors (`fse/glove-wiki-gigaword-100` on Hugging Face). I
fetched only the first 101,000 rows (the most frequent words, 40 MB) with an HTTP range request.
I normalized them to unit length, shuffled them, and split them into 100,000 base vectors and
1,000 queries. The ground truth is the exact top-10 from `IndexFlatL2`. The test machine is a VM:
1 vCPU (Xeon @ 2.60 GHz, AVX-512), 2 GB RAM shared with three other workloads, and no hardware
perf counters. All Python timings are best-of-3 CPU time (`time.process_time`) with 1 thread. The
Postgres timings are best-of-3 wall time. Neighbours were busy during several runs, so QPS
values can be off by about ±20 %. Recall numbers are exact.

## What it is

An **embedding** is a list of numbers (a vector) that a model produces for a piece of text, an
image or a word. The model is trained so that similar things get nearby vectors (see
[52-llama-cpp.md](52-llama-cpp.md) for how a model computes such vectors). "Find documents
similar to this one" then becomes "find the vectors closest to this query vector". This is
**k-nearest-neighbour (k-NN) search**. "Closest" usually means Euclidean (L2) distance, inner
product, or cosine. For unit-length vectors all three give the same ranking, because
`|x−q|² = 2 − 2·x·q`.

The exact answer needs one distance per stored vector, so the cost is O(n·d): n vectors of d
dimensions. That is fine for 100,000 vectors (≈ 1.8 ms here). For a billion vectors it is not.
**Approximate nearest-neighbour (ANN)** indexes give up a few true neighbours for
100–1000x fewer distance computations. The quality measure is **recall@k**: the fraction of
the true top-k that the index returns. "Recall 0.95 at 20,000 queries per second (QPS)" is a
typical way to state a result. Every ANN index has a knob that trades one for the other.

Analogy: exact search means asking every person in a city for their address. **HNSW** works like
asking for directions. Start anywhere, ask "who do you know who lives closer to my target?",
and walk that way. Long-distance contacts sit in sparse upper layers for the first big jumps.
**IVF** splits the city into districts and searches only the few districts nearest the target.
**Product quantization** stores each address as a short code, so the whole city fits in your
pocket. The price is that each address is a little blurred.

There are four families, and real systems combine them:

| Family | Idea | Knob at query time | Examples |
|---|---|---|---|
| flat / brute force | compare with every vector | none | faiss `IndexFlatL2`, Postgres seq scan |
| graph | greedy walk on a k-NN-like graph | `ef_search` (beam width) | HNSW (hnswlib, faiss, pgvector, Lucene), DiskANN/Vamana |
| partition (IVF) | k-means cells, scan the nearest few | `nprobe` / `probes` | faiss `IndexIVF*`, pgvector `ivfflat` |
| compression | short codes, approximate distances | re-rank depth | PQ, scalar (int8/int4), binary |

```mermaid
flowchart TD
    q["query vector q (d floats)"] --> choice{"index type"}
    choice -- "flat" --> flat["scan all n vectors<br/>n x d multiply-adds"]
    choice -- "HNSW" --> top["enter at top layer<br/>greedy hops, 1 neighbour list per hop"]
    top --> l0["layer 0: beam search, ef candidates"]
    choice -- "IVF" --> cq["coarse quantizer: distance to nlist centroids"]
    cq --> lists["scan nprobe inverted lists"]
    lists -- "codes are floats" --> ivff["IVF-Flat: exact distances"]
    lists -- "codes are PQ bytes" --> adc["IVF-PQ: table lookups (ADC)"]
    adc --> rr["optional: re-rank top candidates with full vectors"]
    flat --> heap["top-k heap"]
    l0 --> heap
    ivff --> heap
    rr --> heap
    heap --> res["k ids + distances"]
```

## 1. Exact search, the curse of dimensionality, and recall@k

### Why brute force is O(n·d), and how fast it is anyway

Brute force computes `|x_i − q|²` for every `i` and keeps the k smallest in a heap. faiss's
`IndexFlatL2` does this in two ways (`utils/distances.cpp`). For few queries it runs SIMD
kernels one query at a time: `fvec_L2sqr_ny`, built once per instruction set from
`utils/simd_impl/distances_avx2.cpp` and `distances_avx512.cpp`, with the generic version in
`utils/distances_simd.cpp:102`. When `nx·d ≥ distance_compute_blas_threshold` (`= 128000`,
`distances.cpp:705`), it switches to `exhaustive_L2sqr_blas` (`:545`). That uses the identity
`|x−q|² = |x|² + |q|² − 2·x·q` and turns the whole batch into one matrix multiply (`sgemm_`).

**Experiment** (`exp1.py`): 100k × 100-d float32, top-10, 1 thread.

```python
idx = faiss.IndexFlatL2(d); idx.add(xb)
[idx.search(xq[i:i+1], 10) for i in range(200)]   # one query per call
idx.search(xq, 100)                               # 1000 queries in one call (BLAS path)
```

| Method | QPS | ms/query | multiply-adds/s |
|---|---|---|---|
| numpy `((xb - q)**2).sum(1)` + `argpartition` | 83 | 12.1 | 0.8 G |
| numpy `‖x‖² − 2·xb@q` | 136–165 | 6.1–7.4 | 1.4–1.7 G |
| faiss `IndexFlatL2`, 1 query per call | 552–565 | 1.8 | 5.5 G |
| faiss `IndexFlatL2`, 1000 queries per call (BLAS) | 525–682 | 1.5–1.9 | 5.3–6.8 G |
| Postgres 15 seq scan `ORDER BY v <-> q LIMIT 10` (pgvector) | 42 | 23.7 | 0.4 G |

The 100k vectors are 40 MB, which is less than this CPU's 54 MiB L3. So the single-query
faiss loop runs from cache at 18 ns per 100-d distance. That is about 22 GB/s of vector data. At a
few million vectors the data falls out of cache and the scan becomes bound by memory bandwidth (see
[34-cpu.md](34-cpu.md), sections 1–2). The first numpy version allocates a 40 MB temporary per
query. Its peak RSS was 455 MB, against 115 MB for faiss, until I made the loop keep
only the 10 result ids.

### The curse of dimensionality

A tree index (k-d tree, R-tree) prunes a branch when the query's ball cannot reach it. In high
dimensions almost every ball reaches almost every branch. The reason is that distances
concentrate: the nearest and farthest points end up at nearly the same distance.

**Experiment**: mean of (nearest distance / median distance) over 100 queries, against 20,000
points.

| Data | nearest / median | farthest / median |
|---|---|---|
| Gaussian, d = 2 | 0.009 | 3.32 |
| Gaussian, d = 10 | 0.307 | 1.83 |
| Gaussian, d = 100 | 0.759 | 1.25 |
| Gaussian, d = 1000 | 0.922 | 1.08 |
| GloVe-100 (unit vectors) | 0.627 | 1.18 |

Real embeddings are more clustered than Gaussian noise (0.63 vs 0.76 at d = 100). That
structure is what ANN indexes exploit. Their guarantees are empirical, not worst-case.

### recall@k, and a ground-truth trap

`recall@10 = |returned ∩ true top-10| / 10`, averaged over queries. Two details matter:

- **Ties.** In my first ground-truth run some queries had several neighbours at exactly the same
  distance (1.0), so "the" top-10 was not unique. The cause was 9 all-zero rows in a broken
  first version of my base file. I never found out why they were there. Regenerating the file
  fixed it, and the minimum norm is now 0.99999976. Real data with duplicate vectors has the
  same problem: recall can be below 1.0 even for exact search.
- **The ground truth must use the same data as the index.** The vectors I loaded into Postgres
  were printed as text with 6 significant digits. So for the Postgres experiments I computed
  the ground truth with a Postgres seq scan, not with faiss.

## 2. HNSW: a navigable graph with express layers

### The structure

HNSW (Hierarchical Navigable Small World, Malkov & Yashunin) is a graph. Each vector is a node
with up to `M` links to nearby nodes, or `2·M` on layer 0. Each node also gets a random
**level** `l = floor(−ln(U) · mL)` with `mL = 1/ln(M)`. In hnswlib that is `getRandomLevel`
(`hnswalg.h:227`) with `mult_ = 1 / log(1.0 * M_)` (`:152`). faiss stores the same
distribution as a table (`HNSW::set_default_probas`, `impl/HNSW.cpp:80`). pgvector has
`HnswGetMl(m) (1 / log(m))` (`hnsw.h:131`) and `HnswInitElement` (`hnswutils.c:257`). A node at
level `l` appears in layers 0..l. With M = 16, a fraction 1/16 of the nodes reach layer 1,
1/256 reach layer 2, and so on. This is a skip list made of proximity graphs.

```mermaid
flowchart TB
    subgraph L2["layer 2: about n/256 nodes"]
        direction LR
        a2(("E")) --- b2(("B"))
    end
    subgraph L1["layer 1: about n/16 nodes"]
        direction LR
        a1(("E")) --- c1(("C")) --- b1(("B")) --- d1(("D"))
    end
    subgraph L0["layer 0: all n nodes, up to 2M links each"]
        direction LR
        a0(("E")) --- c0(("C")) --- f0(("F")) --- b0(("B")) --- d0(("D")) --- g0(("G")) --- q0(("near q"))
    end
    L2 -- "greedy: jump far, drop down at the same node" --> L1
    L1 -- "drop down" --> L0
```

Measured with faiss (`hnsw.levels`, M = 16, 100k vectors):

| Top layer of node | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Nodes | 93,626 | 6,003 | 351 | 19 | 1 |
| Fraction | 93.6 % | 6.0 % | 0.35 % | 0.02 % | — |

This matches the expected 1 − 1/16 = 93.75 % and 1/16 − 1/256 = 5.9 %.

### Search: greedy descent, then a beam on layer 0

`searchKnnNoExceptions` (`hnswalg.h:1416`) starts at the single entry point on the top layer.
On each upper layer it moves to any neighbour closer than the current node until no neighbour
is closer. That is a pure greedy walk with a beam of 1. On layer 0 it calls
`searchBaseLayerST` (`:337`) with `ef = max(ef_, k)`. This is a best-first search with two
heaps: `candidate_set` (a min-heap of nodes still to expand) and `top_candidates` (a max-heap
of the best `ef` nodes found). The search stops when the closest unexpanded candidate is
farther than the worst of the `ef` results (`flag_stop_search = candidate_dist > lowerBound`).
A visited-tag array (`visited_list_pool.h`) makes sure each node's distance is computed at most
once. The search loop prefetches the next neighbour's vector with `_mm_prefetch` because every
hop goes to a random place in memory.

`efSearch` sets the beam width: a larger `ef` explores more and gives higher recall.
`efConstruction` is the same beam, used while inserting. `M` sets the out-degree. A larger `M`
gives a better-connected graph, but more memory and more distances per hop.

### Insert and the neighbour-selection heuristic

Insert (`addPointWithLevel`, `hnswalg.h:1279`) runs the same search for the new point with
`ef = efConstruction` on every layer from its level down. From the candidates it picks `M`
neighbours with `getNeighborsByHeuristic2` (`:475`). This is Algorithm 4 of the paper. It walks
candidates from nearest to farthest and keeps a candidate `e` only if `e` is closer to the new
point than to every neighbour already kept:

```cpp
for (second_pair : return_list) {
    curdist = fstdistfunc_(getDataByInternalId(second_pair.second), getDataByInternalId(curent_pair.second), ...);
    if (curdist < dist_to_query) { good = false; break; }   // e is "covered" by a kept neighbour
}
```

The effect is that the links point in different directions. A cluster of 10 near-duplicates
gets one link, not ten, and the remaining links can reach other regions. Without this rule a
greedy walk gets stuck inside dense clusters. `mutuallyConnectNewElement` (`:538`) then adds
the reverse links. If a neighbour's list is full (`Mcurmax`), the heuristic runs again on that
neighbour's old links plus the new one, and some old link is dropped. faiss has the same rule in
`HNSW::shrink_neighbor_list` (`impl/HNSW.cpp:245`) and pgvector in `SelectNeighbors` /
`CheckElementCloser` (`hnswutils.c:1237-1261`). The pgvector comment says "Algorithm 4 from
paper".

### Memory per vector

hnswlib stores layer 0 as one flat array, `data_level0_memory_`. Each element is
`size_links_level0_ + data_size_ + sizeof(labeltype)` (`hnswalg.h:126-127`). That is
`4 + 2M·4` bytes of links, then `4·d` bytes of vector, then an 8-byte label. Nodes with a higher
level also get a separate `malloc` of `level · (M·4 + 4)` bytes (`linkLists_`, `:1344`).

| M | Formula, layer 0 (bytes) | File size / vector (measured) | RSS growth (measured) |
|---|---|---|---|
| 8 | 4 + 64 + 400 + 8 = 476 | 485 B | 58.8 MB |
| 16 | 4 + 128 + 400 + 8 = 540 | 548 B | 59.0 MB |
| 32 | 4 + 256 + 400 + 8 = 668 | 676 B | 63.7 MB |

At d = 100 the vector itself is 75 % of the index. The graph overhead is 4·2M bytes on layer
0, whatever d is. I think the RSS columns barely change because hnswlib `malloc`s `max_elements ×
size` up front, and RSS only counts the pages written. This is an inference, I did not check it.

## 3. Experiment: HNSW recall vs QPS, build time vs M, and distance counts

`exp2.py`: hnswlib with `ef_construction=100`, 1 thread. faiss `IndexHNSWFlat(d, 16)` with
`efConstruction=100`. All 1,000 queries, k = 10.

```python
p = hnswlib.Index(space='l2', dim=100); p.init_index(max_elements=nb, M=M, ef_construction=100, random_seed=1)
p.set_num_threads(1); p.add_items(xb)
for ef in [10, 20, 40, 80, 160, 320]: p.set_ef(ef); I, D = p.knn_query(xq, k=10)
```

Recall@10 / QPS:

| efSearch | hnswlib M=8 | hnswlib M=16 | hnswlib M=32 | faiss HNSW M=16 |
|---|---|---|---|---|
| 10 | 0.670 / 73,258 | 0.795 / 60,662 | 0.839 / 45,174 | 0.793 / 52,207 |
| 20 | 0.784 / 46,881 | 0.880 / 38,683 | 0.915 / 28,667 | 0.880 / 31,437 |
| 40 | 0.875 / 28,084 | 0.940 / 23,194 | 0.961 / 16,749 | 0.939 / 19,285 |
| 80 | 0.932 / 16,636 | 0.972 / 13,172 | 0.985 / 9,597 | 0.971 / 10,306 |
| 160 | 0.965 / 8,504 | 0.989 / 7,208 | 0.995 / 4,997 | 0.989 / 5,288 |
| 320 | 0.984 / 4,948 | 0.996 / 3,832 | 0.998 / 2,508 | 0.996 / 2,778 |
| **build (CPU s)** | **8.8** | **12.9** | **15.4** | **13.7** |

Brute force on the same machine runs at about 550 QPS. HNSW M=16 at `ef=40` is **42x faster,
at recall 0.94**. At `ef=320` it is still 7x faster, at recall 0.996. hnswlib and faiss build
the same graph (their recalls agree to ±0.002). hnswlib is 16–38 % faster per query. I guess
the reason is the template-specialized `bare_bone_search` path and the prefetching, but I did
not profile it.

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2b6cb0"}}}}%%
xychart-beta
    title "hnswlib M=16: QPS vs recall@10"
    x-axis "recall@10 (efSearch 10 to 320)" ["0.795", "0.880", "0.940", "0.972", "0.989", "0.996"]
    y-axis "queries per second" 0 --> 65000
    line [60662, 38683, 23194, 13172, 7208, 3832]
```

pgvector with M=16 (section 7) gets the same recall as hnswlib M=16, to within ±0.02 at every ef.


A larger M makes every query step more expensive, but at equal recall it still wins at the
high-recall end. At recall ≈ 0.985, M=32 runs at 9.6k QPS (ef 80), M=16 at about 8.6k
(interpolated between ef 80 and 160), and M=8 at 4.9k (ef 320). M=8 cannot get past 0.984
with ef ≤ 320.

### Counting distance computations

hnswlib counts `metric_distance_computations` only when built with `collect_metrics`
(`hnswalg.h:391`), and the Python binding does not expose it. faiss keeps a global
`hnsw_stats` (`HNSWStats`, `impl/HNSW.h:369`) with `ndis` and `nhops`:

```python
faiss.cvar.hnsw_stats.reset(); ix.search(xq, 10); st = faiss.cvar.hnsw_stats
st.ndis / len(xq), st.nhops / len(xq)
```

| efSearch | distances / query | hops / query | recall@10 | vs. brute force (100,000 distances) |
|---|---|---|---|---|
| 10 | 348 | 21.7 | 0.793 | 287x fewer |
| 40 | 814 | 50.7 | 0.939 | 123x fewer |
| 160 | 2,379 | 169.7 | 0.989 | 42x fewer |
| 320 | 4,190 | 329.2 | 0.996 | 24x fewer |

At ef = 40 HNSW does 123x fewer distance computations but runs only 35x faster in faiss (19.3k
vs 552 QPS). Per distance, brute force costs 18 ns (a sequential SIMD scan of a contiguous
array). HNSW costs 64 ns (52 µs / 814), because each distance loads a vector from a random
address and also does heap and visited-set work. This is the cache-miss and memory-latency
cost from [34-cpu.md](34-cpu.md), section 1. It is why DiskANN (section 6) and pgvector care so
much about how many hops a search takes. Note also that hops ≈ ef: layer 0 expands about one
node per beam slot.

The distance kernel itself is small. hnswlib's `L2SqrSIMD16ExtAVX512` (`space_l2.h:26`) loads 16
floats at a time, subtracts and squares them, and does a horizontal sum at the end. The
`L2Space` constructor (`:214`) picks the AVX-512, AVX or SSE version at runtime and, by
`d % 16` or `d % 4`, a variant with a scalar tail. Here d = 100 has `d % 4 == 0`, so it uses
`L2SqrSIMD4Ext` (`:166`), a 4-wide SSE loop, even on this AVX-512 machine. In the AVX-512
kernel the source comments out `_mm512_fmadd_ps` and keeps a separate multiply and add.

## 4. IVF: k-means cells and nprobe

**IVF** (inverted file) borrows the idea from text search's inverted index (see
[59-lucene-elasticsearch.md](59-lucene-elasticsearch.md)). It trains `nlist` centroids with
k-means and puts each vector in the list of its nearest centroid. A query computes its
distance to all `nlist` centroids (the "coarse quantizer", itself a flat index) and scans only
the `nprobe` nearest lists. In faiss, `IndexIVF::search` (`IndexIVF.cpp:433`) calls
`quantizer->search(n, x, nprobe, ...)` and then `search_preassigned` (`:529`). That takes
`cur_nprobe = min(nlist, params->nprobe)` and runs an `InvertedListScanner` over each list. In
pgvector, `GetScanLists` (`ivfscan.c:48`) reads the centroid pages, keeps the `probes` nearest
in a pairing heap, and then scans those lists' pages. k-means training uses Elkan's
triangle-inequality acceleration (`ElkanKmeans`, `ivfkmeans.c:247`) on a sample of rows. faiss
also subsamples, to at most `max_points_per_centroid = 256` points per centroid
(`Clustering.cpp:170`).

The failure mode is the cell boundary. A true neighbour just across the boundary of the
query's cell is missed unless that neighbouring cell is probed too.

**Experiment** (`exp3.py`): `IndexIVFFlat(IndexFlatL2(100), 100, nlist=256)`, trained on 50k
vectors. Training took 0.90 s and adding 0.21 s. List sizes: min 73, median 379, max 807 (k-means
cells are not balanced). `faiss.cvar.indexIVF_stats.ndis` counts the codes scanned.

| nprobe | recall@10 | QPS | vectors scanned / query | % of base |
|---|---|---|---|---|
| 1 | 0.549 | 50,329 | 454 | 0.45 % |
| 2 | 0.690 | 28,775 | 878 | 0.9 % |
| 4 | 0.803 | 15,378 | 1,717 | 1.7 % |
| 8 | 0.888 | 8,624 | 3,374 | 3.4 % |
| 16 | 0.945 | 4,561 | 6,648 | 6.6 % |
| 32 | 0.975 | 2,351 | 13,108 | 13 % |
| 64 | 0.991 | 1,356 | 25,886 | 26 % |

Each scanned list is contiguous, so the scan runs at brute-force speed per vector. But it needs
8x more vectors than HNSW for the same recall: 6,648 + 256 centroids at 0.945, against 814 for
HNSW at 0.939. On this data IVF-Flat at recall 0.94 is 4–5x slower than HNSW. The upside is
build cost: 1.1 s against 13 s, and almost no memory beyond the vectors (8-byte ids, plus
one centroid table). In faiss, IVF lists can also be appended to without rebuilding a graph.

## 5. Quantization: PQ, ADC tables, IVF-PQ, scalar and binary

### Product quantization in one picture

A 100-d float32 vector is 400 bytes. **Product quantization** (Jégou et al. 2011) cuts it into
`M` sub-vectors of `dsub = d/M` dimensions (`ProductQuantizer::set_derived_values`,
`ProductQuantizer.cpp:65-75`). It trains a separate k-means codebook of `ksub = 2^nbits = 256`
centroids for each sub-space (`ProductQuantizer::train`, `:134`, one `Clustering(dsub, ksub)`
per sub-space). It then stores each sub-vector as the 1-byte id of its nearest centroid. With
M = 20 a vector becomes **20 bytes, 20x smaller**. The codebooks hold only
`M · 256 · dsub` floats (100 KB here), yet together they describe 256²⁰ distinct points.

```mermaid
flowchart LR
    x["x: 100 floats = 400 B"] --> split["split into M=20 sub-vectors of 5 floats"]
    split --> s1["sub 1"] --> c1["nearest of 256 centroids in codebook 1"] --> b1["byte 73"]
    split --> s2["sub 2"] --> c2["nearest in codebook 2"] --> b2["byte 6"]
    split --> s20["sub 20"] --> c20["nearest in codebook 20"] --> b20["byte 131"]
    b1 --> code["code: 20 bytes"]
    b2 --> code
    b20 --> code
```

### Asymmetric distance computation (ADC)

The query is *not* quantized. That is what "asymmetric" means. For each query, compute once a
table `T[m][j] = |q_m − c_{m,j}|²`: the distance from query sub-vector m to every centroid j of
codebook m (`compute_distance_table`, `ProductQuantizer.cpp:479`). That costs `M × 256 × dsub`
multiply-adds, the same as 256 full distances. After that, the distance to any stored code
costs **M table lookups and M adds** and no floating-point multiplications:
`d(q, code) = Σ_m T[m][code[m]]`. The scan kernels in `impl/pq_code_distance/` (AVX2, AVX-512,
NEON) gather from this table.

**Experiment** (`exp4.py`): one ADC distance computed by hand and checked against faiss.

```python
pq = faiss.ProductQuantizer(100, 20, 8); pq.train(xb[:50000])
cent  = faiss.vector_to_array(pq.centroids).reshape(20, 256, 5)
codes = pq.compute_codes(xb[:5]); q = xq[0]
tab = ((q.reshape(20, 1, 5) - cent) ** 2).sum(-1)       # (20, 256) table
adc = tab[np.arange(20), codes[0]].sum()                # 20 lookups
```

| Quantity | Value |
|---|---|
| code of vector 0 | `[73, 6, 31, 9, 240, 117, 46, 83, 124, 255, 50, 104, 104, 73, 167, 16, 40, 164, 108, 131]` |
| max \|numpy table − `pq.compute_distance_table`\| | 5.96e-08 |
| ADC by hand (sum of 20 lookups) | **2.079108** |
| faiss `IndexPQ` search distance | **2.079108** |
| \|q − decode(code)\|² | 2.079108 |
| exact \|q − x\|² | 2.098992 (ADC error −0.9 %) |

The ADC value equals the distance from q to the *reconstructed* vector, by construction. The
error comes only from the codebook, not from the query.

### IVF-PQ: PQ on residuals

`IndexIVFPQ` combines the two. The coarse quantizer picks lists, and PQ encodes the
**residual** `x − centroid` (`by_residual = true`, `IndexIVFPQ.cpp:64`). Residuals are
smaller and more alike than the raw vectors, so the same 20 bytes describe them more precisely.
The cost is that the distance table depends on the list. The comment at `IndexIVFPQ.cpp:377-406`
splits it into three terms: `|x−y_C|²` (already computed by the coarse search),
`|y_R|² + 2⟨y_C, y_R⟩` (query-independent, so it can be precomputed into an `nlist·M·ksub`
table when `use_precomputed_table` is set), and `−2⟨x, y_R⟩` (one table per query).

```mermaid
sequenceDiagram
    participant Q as query q
    participant CQ as coarse quantizer
    participant T as distance tables
    participant L as inverted lists
    participant H as top-k heap
    Q->>CQ: distances to all centroids
    CQ-->>Q: nprobe nearest lists and |q - c|²
    Q->>T: build inner-product table, M x 256
    loop each probed list
        T->>L: per-list term (precomputed or computed)
        L->>H: per code, sum of M lookups, push if better
    end
    H-->>Q: top-k (approximate)
    Q->>H: optional re-rank of top k·k_factor with full float vectors
```

**Experiment** (`exp3.py`): nlist = 256, 8-bit codebooks, 1,000 queries.

| Index | bytes / vector | nprobe 1 | nprobe 4 | nprobe 16 | nprobe 64 | train + add (s) |
|---|---|---|---|---|---|---|
| IVF-Flat | 400 | 0.549 | 0.803 | 0.945 | 0.991 | 1.1 |
| IVF-PQ M=50 (dsub 2) | 50 | 0.537 | 0.769 | 0.881 | 0.908 | 43.9 |
| IVF-PQ M=20 (dsub 5) | 20 | 0.456 | 0.609 | 0.666 | 0.678 | 6.1 |
| IVF-PQ M=10 (dsub 10) | 10 | 0.368 | 0.464 | 0.493 | 0.497 | 4.1 |

QPS for IVF-PQ M=20: 29.9k, 18.5k, 7.7k and 2.4k at nprobe 1, 4, 16 and 64. The serialized
indexes are 2.0 MB (M=10), 3.0 MB (M=20) and 6.0 MB (M=50), against 40 MB for the raw
vectors. M=50 training is slow because faiss runs 50 separate k-means.

Recall with PQ **levels off**. With 20-byte codes it never passes 0.68, however many lists
are scanned: once the right list is scanned, ranking errors from the code dominate. The standard
fix is to **re-rank**. Fetch `k × k_factor` candidates by ADC, then recompute their exact
distances from the full vectors, which are kept elsewhere, often on disk:

| IVF-PQ M=20, nprobe 16, + `IndexRefineFlat` | recall@10 | QPS |
|---|---|---|
| no re-rank | 0.666 | 7,725 |
| re-rank 20 | 0.841 | 9,422 |
| re-rank 50 | 0.925 | 8,917 |
| re-rank 100 | 0.941 | 8,022 |

(The re-rank rows came out *faster* than the plain row. That is machine noise from the shared
CPU: the plain row ran during a busy period. The extra work is only 20–100 exact distances.)

### Scalar and binary quantization, without IVF

Scalar quantization (SQ) stores each dimension as an 8-bit or 4-bit integer with a
per-dimension range (`IndexScalarQuantizer`). Binary quantization keeps only the sign bit of each
dimension and compares codes by Hamming distance (`popcount(a XOR b)`). I did it by hand: 100
bits padded to 13 bytes, searched with `IndexBinaryFlat`, then re-ranked exactly in numpy.

| Flat index (100k, no IVF) | bytes / vector | recall@10 | QPS |
|---|---|---|---|
| float32 (`IndexFlatL2`) | 400 | 1.000 | 568 |
| SQ8 | 100 | 0.988 | 87 |
| SQ4 | 50 | 0.845 | 67 |
| PQ M=20 | 20 | 0.649 | 1,486 |
| PQ M=10 | 10 | 0.431 | 1,502 |
| binary, Hamming top-10 | 13 | 0.310 | 3,536 |
| binary top-100 + exact re-rank | 13 (+400 for re-rank) | 0.675 | 3,223 |
| binary top-500 + exact re-rank | 13 (+400) | 0.861 | 1,800 |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2b6cb0"}}}}%%
xychart-beta
    title "Flat recall@10 vs bytes per vector"
    x-axis "code" ["bin 13B", "PQ 10B", "PQ 20B", "SQ4 50B", "SQ8 100B", "f32 400B"]
    y-axis "recall@10" 0 --> 1
    bar [0.310, 0.431, 0.649, 0.845, 0.988, 1.0]
```

The trade-offs I read from these numbers:

- **SQ8 is almost free in recall** (0.988) and saves 4x memory. That is why Lucene (the
  `Lucene104HnswScalarQuantizedVectorsFormat` codec), pgvector's `halfvec` (16-bit) and most
  vector databases offer it. In this faiss wheel the flat SQ scan is *slower* than float32 (87
  vs 568 QPS). My guess is that the SQ path decodes and compares one code at a time, while the
  float path gets BLAS or a tight SIMD loop. I did not profile it. Inside an HNSW graph, where
  memory traffic dominates, SQ usually helps.
- **PQ trades recall for 20–40x less memory.** It is useful at billions of vectors, where only
  the codes fit in RAM. It almost always needs re-ranking.
- **Binary is the cheapest filter**: 31x smaller, and Hamming distance is one XOR and a popcount
  per 64 bits. 100-d GloVe is too low-dimensional for it, though. It only works as a first stage with
  a deep re-rank. With high-dimensional embeddings (1024+ dims) the sign bits carry more
  information. That is a claim from vendor documentation, not measured here.

This is the same idea as weight quantization in [52-llama-cpp.md](52-llama-cpp.md), section 4,
with one difference. LLM weights are dequantized and multiplied, while ANN codes are compared
through a lookup table built for each query.

## 6. Filtering, build cost and DiskANN

### Pre-filtering vs post-filtering

Real queries have a WHERE clause: "nearest products *in stock in Germany*". There are three
strategies:

```mermaid
flowchart TD
    q["kNN query + filter"] --> pre{"how selective is the filter?"}
    pre -- "very selective (few rows match)" --> preF["pre-filter: find matching rows (B-tree), then exact distances<br/>exact, cost is proportional to matching rows"]
    pre -- "mild" --> post["post-filter: ANN returns ef candidates, drop non-matching<br/>fast, but can return fewer than k rows"]
    post --> short{"fewer than k rows left?"}
    short -- "yes" --> iter["iterative: resume graph search for more candidates<br/>pgvector iterative_scan, Lucene visitedLimit"]
    short -- "no" --> ok["return k rows"]
    pre -- "in between" --> inG["in-graph filter: walk the whole graph, only collect matches<br/>hnswlib isIdAllowed, faiss IDSelector, Lucene ACORN-style"]
```

- **Post-filtering** is what a plain HNSW index scan in Postgres does. The index produces
  `ef_search` candidates in distance order, and the executor drops those that fail the WHERE
  clause. With a 1 % filter and `ef_search = 40`, the expected number of surviving rows is 0.4.
  Section 7 measures exactly that.
- **In-graph filtering**: the graph walk still traverses every node but only adds allowed ones
  to the result. hnswlib's `searchBaseLayerST<false>` takes an `isIdAllowed` functor
  (`hnswalg.h:438-440`), and faiss IVF and HNSW take an `IDSelector` (`IndexIVF.cpp:553`). The
  graph stays navigable, but with a very selective filter the walk visits many nodes for every
  match it finds.
- **Lucene** combines both (I read the source, but did not run it). `AbstractKnnVectorQuery`
  computes the filter's matching-doc count (`cost`). If `cost <= k` it does an exact search over
  those docs. Otherwise it runs the HNSW search with `visitedLimit = cost + 1`. If the graph walk
  would visit more nodes than there are matching docs, it falls back to exact search
  (`AbstractKnnVectorQuery.java:282-301`). For selective filters, `FilteredHnswGraphSearcher` (an
  ACORN-1-inspired searcher) also expands two-hop neighbourhoods. The reason is that a node's
  direct neighbours may all fail the filter. Lucene's HNSW defaults are `M = 16` and beam width
  (efConstruction) `100` (`HnswGraphBuilder.java:52-57`). Each segment has its own graph. A
  merge must build one graph for the new segment. `MergingHnswGraphBuilder` copies the largest
  input graph and inserts the nodes of the others with cheaper, seeded searches. That is one more reason why segment merges are
  expensive (see [59-lucene-elasticsearch.md](59-lucene-elasticsearch.md), section 4).

### Build time and memory

Measured on this data. Graph builds cost about 10x more than IVF and need random access to
all vectors.

| Index | build CPU (s) | extra memory beyond the 40 MB vectors |
|---|---|---|
| IVF-Flat nlist 256 | 1.1 | 0.8 MB ids + 0.1 MB centroids |
| IVF-PQ M=20 | 6.1 | codes replace vectors: 3.0 MB total |
| hnswlib M=8 / 16 / 32 | 8.8 / 12.9 / 15.4 | 8.5 / 14.8 / 27.6 MB |
| faiss HNSW M=16 | 13.7 | 14.4 MB |
| pgvector HNSW M=16, efC=64 (in memory) | 29.7 (wall) | 71 MB index on disk (holds its own copy of the vectors) |
| pgvector HNSW, graph larger than `maintenance_work_mem` | 156.5 (wall) | same 71 MB |

### DiskANN, briefly

Not run here. This is from the paper. **DiskANN** (Subramanya et al. 2019) builds a flat graph
(**Vamana**) instead of a hierarchy. Its pruning rule has a relaxation factor α > 1, so it keeps
some longer edges, and greedy search from a fixed medoid reaches any region in few hops. The
full-precision vectors and the graph sit together on SSD, one 4 KB sector per node. RAM holds
only the PQ codes of all vectors. A search uses the in-RAM PQ codes to choose which nodes to read,
then fetches those sectors with parallel reads. The full vectors that arrive in the same reads are
used to re-rank. The paper reports a billion vectors on one 64 GB machine at > 95 % recall@1 and
under 5 ms. The design follows from the costs in section 3: each hop is a random access, so
the goal is fewer, wider hops.

## 7. pgvector: HNSW as a Postgres index access method

### Plugging into Postgres

pgvector adds a `vector(d)` type (a varlena with a `uint16 dim`, then `float x[]`), distance
operators (`<->` L2, `<#>` negative inner product, `<=>` cosine), and two **index access
methods** (index AMs; see [23-postgresql.md](23-postgresql.md), section 7). `hnswhandler`
(`hnsw.c:468`) fills an `IndexAmRoutine` with `amcanorderbyop = true`. This tells the planner
that the index can return rows ordered by an operator, so `ORDER BY v <-> $1 LIMIT k` becomes an
index scan. An index with no ORDER BY gets infinite cost (`hnswcostestimate`, `hnsw.c:144`).
`hnsw.ef_search` and `hnsw.iterative_scan` are custom GUC settings (`hnsw.c:102-111`). Defaults
in `hnsw.h:65-73`: m = 16 (2–100), ef_construction = 64, ef_search = 40 (1–1000).

### The graph on 8 KB pages

The in-memory graph of hnswlib becomes tuples on buffer-managed pages. Block 0 is a metapage
(`HnswMetaPageData`, `hnsw.h:347`: magic, dimensions, m, efConstruction, entry point block/offset/
level, insert page). Each vector has two tuples, usually on the same page:

```mermaid
flowchart LR
    meta["block 0: metapage<br/>m, ef_construction, entry point TID, entry level"] --> p1
    subgraph p1["element page (8 KB)"]
        et["element tuple: type, level, deleted, version<br/>heaptids[10], neighbortid<br/>vector: 4 + 4 + 400 B"]
        nt["neighbor tuple: count<br/>indextids[(level + 2) x m]<br/>6-byte TIDs, layer 0 gets 2m"]
        et -- "neighbortid" --> nt
    end
    nt -- "index TID of a neighbour element" --> p2["other element pages"]
    et -- "heaptids" --> heap["table heap rows"]
```

`HnswElementTupleData` (`hnsw.h:371`) holds up to `HNSW_HEAPTIDS = 10` heap TIDs. Identical
vectors share one graph node. `HnswNeighborTupleData` (`:385`) holds `(level + 2) · m` index
TIDs, which is `2m` for layer 0 plus `m` for each upper layer. Every graph hop is therefore a
`ReadBuffer` + `LockBuffer` on a page, not a pointer dereference. `HnswGetMaxLevel` (`hnsw.h:134`)
caps the level so that a neighbour tuple fits on one page.

**Experiment** (`pg1.sql`, `pg2.sql`): `COPY` of 100k rows took 4.06 s. The heap is 43 MB (5,556
pages).

```sql
CREATE INDEX items_hnsw ON items USING hnsw (v vector_l2_ops) WITH (m = 16, ef_construction = 64);
-- Time: 29652.926 ms
SELECT pg_relation_size('items_hnsw')/8192;   -- 9092 pages = 71 MB = 745 B per vector
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), :'lsn0'));   -- 67 MB of WAL
```

745 B per vector compares with 540 B in hnswlib. My accounting from the struct definitions
(an estimate, not measured): the element tuple is 4 + 60 (10 heap TIDs) + 6 + 2 + 408 ≈ 480 B,
the layer-0 neighbour tuple is 4 + 32 × 6 = 196 B, two line pointers add 8 B, and the rest is
page free space.

### Build: in memory first, WAL at the end

The comment at the top of `hnswbuild.c:1-35` describes two phases. While the graph fits in
`maintenance_work_mem`, it is built in backend memory, or in shared memory for parallel builds,
with relative pointers. When it stops fitting, `FlushPages` (`:297`) writes it out and the build
continues with one insert per tuple on disk, "just like on INSERT", except that the individual
inserts are not WAL-logged. At the end `log_newpage_range` (`:1154`) writes every index page to
the WAL once, as full-page images. That is why the WAL (67 MB) ≈ the index size (71 MB).

**Experiment** (`pg8.log`): the same index with `SET maintenance_work_mem = '16MB'`:

```
NOTICE:  hnsw graph no longer fits into maintenance_work_mem after 14228 tuples
DETAIL:  Building will take significantly more time.
HINT:  Increase maintenance_work_mem to speed up builds.
Time: 156453.456 ms (02:36.453)        -- vs 29.7 s in memory: 5.3x slower; same 9092 pages, 67 MB WAL
```

A normal `INSERT` goes through `hnswinsert.c`. It finds neighbours with `HnswFindElementNeighbors`
(`hnswutils.c:1477`), writes the new tuples, and rewrites the neighbour lists of up to `2m`
existing elements. All of it is logged as **generic WAL** records (`GenericXLogStart` /
`GenericXLogRegisterBuffer` / `GenericXLogFinish`, `hnswinsert.c:243-315`). Those store the
changed byte ranges of each page, or a full image for a new page. Measured with `pg_walinspect`
on 2,000 inserts into the indexed table:

| Measurement | Generic (HNSW) WAL / row | of which full-page images | Heap WAL / row | B-tree (PK) / row |
|---|---|---|---|---|
| insert just after `CHECKPOINT` | 926 B | 871 B | 473 B | 69 B |
| second batch after another `CHECKPOINT` | 751 B | 699 B | 474 B | 72 B |
| no checkpoint in between (total LSN diff, with vs without the index) | ≈ 61 B | — | — | — |

Without a checkpoint, the HNSW delta records are small (≈ 55–61 B per row). Right after a
checkpoint, every page an insert touches must be logged in full once (full-page writes, see
[23-postgresql.md](23-postgresql.md), section 6). Graph inserts touch neighbours scattered all
over the index, so they touch many pages. The insert cost is also visible: 2,000 rows took 1.29 s
with the HNSW index (0.65 ms per row) and 4.7 ms without it.

### Query: EXPLAIN, and recall vs ef_search

```
Limit  (cost=255.17..261.20 rows=10 width=12) (actual time=4.010..4.113 rows=10 loops=1)
  Buffers: shared hit=1114 read=8
  ->  Index Scan using items_hnsw on items  (cost=255.17..60592.00 rows=100000 width=12)
        Order By: (v <-> '[-0.0267538,...]'::vector)
Execution Time: 4.140 ms
```

One top-10 query at `ef_search = 40` touched **1,122 buffers**. That is one page per
expanded element plus its neighbour reads. 1,122 × 8 KB = 9 MB of page accesses, almost all
of them shared-buffer hits. The sweep (`pg4.sql`) runs 200 queries per setting through a
`LATERAL` join. The ground truth is an exact seq scan in the same database.

| hnsw.ef_search | recall@10 | ms / query | QPS | hnswlib M=16 at the same ef |
|---|---|---|---|---|
| 10 | 0.816 | 0.238 | 4,207 | 0.795 / 60,662 |
| 20 | 0.891 | 0.302 | 3,312 | 0.880 / 38,683 |
| 40 | 0.941 | 0.457 | 2,188 | 0.940 / 23,194 |
| 80 | 0.975 | 0.830 | 1,205 | 0.972 / 13,172 |
| 160 | 0.993 | 1.461 | 685 | 0.989 / 7,208 |
| 320 | 0.998 | 2.617 | 382 | 0.996 / 3,832 |

Recall matches hnswlib, so the algorithm is the same. pgvector is about **10x slower per query**.
I attribute this to the buffer manager (pin, lock and hash lookup per page), `Datum`
distance calls through fmgr, `palloc`'d candidates, and the executor's per-row overhead. That is
an inference: I did not profile the backend. It is still 52x faster than the 23.7 ms seq scan.
pgvector's IVFFlat in the same database (`lists = 256`, built in 2.66 s, 5,393 pages, 41 MB WAL)
gave recall 0.503 / 0.755 / 0.921 / 0.989 at `ivfflat.probes` 1 / 4 / 16 / 64, at 3,658 /
1,046 / 287 / 78 QPS.

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2b6cb0"}}}}%%
xychart-beta
    title "QPS at recall@10 near 0.94"
    x-axis ["flat", "hnswlib", "faissHNSW", "IVFFlat", "IVFPQ+rr", "pg hnsw", "pg ivf"]
    y-axis "queries per second (1 thread)" 0 --> 25000
    bar [552, 23194, 19285, 4561, 8022, 2188, 287]
```

(Recall for each bar: flat 1.0, hnswlib M=16 ef 40 0.940, faiss HNSW 0.939, IVF-Flat nprobe 16
0.945, IVF-PQ M=20 + re-rank 100 0.941, pgvector HNSW ef 40 0.941, pgvector IVFFlat probes 16
0.921.)

### Filtered queries: the recall problem and iterative scans

Each row has `cat = random 0..99`, so `WHERE cat = 7` keeps about 1 % of the rows (979 for query 1).

```
-- hnsw.iterative_scan = off (default), ef_search = 40
Limit (actual time=10.438..10.439 rows=0 loops=1)
  ->  Index Scan using items_hnsw on items (actual rows=0 loops=1)
        Filter: (cat = 7)
        Rows Removed by Filter: 40
```

**Zero rows** were returned for a `LIMIT 10` query, even though 979 rows match. The planner chose
this plan even after I created a B-tree on `cat` (estimated cost 255..882). The scan returns the
40 nearest candidates and the filter removes all of them. pgvector 0.8.0 (2024-10-30, per
`CHANGELOG.md`) added **iterative index scans**. When the candidate list `w` is empty,
`hnswgettuple` (`hnswscan.c:258-300`) calls `ResumeScanItems` (`:67`). That restarts the layer-0
search from the `discarded` pairing heap: candidates that were pushed out of the `ef` result
heap but are still close. It returns another `ef_search`-sized batch, and repeats until it has
visited `hnsw.max_scan_tuples` (default 20,000) or reached the memory limit. `strict_order`
additionally drops any tuple whose distance is smaller than the last one returned (`:320`), so
the output stays sorted.

`pg5.sql`, 200 queries, ground truth = exact filtered top-10:

| Setting | rows returned / query (want 10) | recall@10 | ms / query |
|---|---|---|---|
| iterative off, ef_search 40 | 0.35 | 0.035 | 0.48 |
| iterative off, ef_search 400 | 3.79 | 0.379 | 3.86 |
| `relaxed_order`, ef_search 40 | 10 | 0.958 | 11.3 |
| `strict_order`, ef_search 40 | 10 | 0.883 | 24.8 |
| exact: B-tree on `cat` → bitmap heap scan → top-N sort (`enable_indexscan = off`) | 10 | 1.0 | 2.3 |

At 1 % selectivity, the "dumb" pre-filter plan (979 distances) beats every HNSW variant by 5–10x,
and it is exact. EXPLAIN for the relaxed iterative scan shows why it is slower: `Rows Removed by
Filter: 476` and 8,141 buffers, against 896 for the bitmap plan. I suspect `strict_order` has
lower recall than `relaxed_order` because it discards true neighbours that are found late with a
smaller distance than one already returned. That is an inference from `hnswscan.c:320`, not
verified per query. The lesson for Postgres users: with selective filters, check `EXPLAIN`. Then
use `iterative_scan`, a partial index (`WHERE cat = 7`), partitioning, or force the B-tree plan.

## Things that make vector search special

- **Approximation is the contract.** Every index has a knob (ef_search, nprobe, re-rank depth)
  that trades recall for speed. Recall has to be measured against a brute-force ground truth on
  your own data. The index cannot tell you its recall.
- **It is a memory-latency problem, not a FLOP problem.** HNSW computes 123x fewer distances than
  brute force but is only 35–42x faster. Each graph distance costs 3.5x more than a scanned one,
  because it lands on a random cache line.
- **The neighbour-selection heuristic is the core of HNSW.** Keeping only links that are not
  "covered" by a closer kept neighbour makes the graph navigable. All four implementations I
  read (hnswlib, faiss, pgvector, Lucene) implement the paper's Algorithm 4.
- **Compression levels off.** With PQ, recall stops at a ceiling (0.68 for 20 B here) that more
  probing cannot pass. Only re-ranking with full vectors gets it back. SQ8 costs almost nothing in recall.
- **Asymmetric distances.** Quantize the database but not the query. One table per query, then M
  lookups per vector.
- **Filters break the simple index.** Post-filtering returned 0.35 of 10 rows at 1 % selectivity.
  Iterative scans, in-graph filters, Lucene's exact-search fallback, or a plain B-tree pre-filter
  are the fixes, and the right choice depends on selectivity.
- **In a database, the graph lives on pages.** pgvector pays about 10x per query for buffer-managed
  pages, MVCC heap TIDs and generic WAL, and gets crash safety, replication and SQL joins in return.

## Where to start reading

1. Malkov & Yashunin, HNSW paper: Algorithms 1–5. Then `hnswlib/hnswalg.h`: the constructor
   (`:100-155`), `getRandomLevel` (`:227`), `searchBaseLayerST` (`:337`),
   `getNeighborsByHeuristic2` (`:475`), `mutuallyConnectNewElement` (`:538`), `addPointWithLevel`
   (`:1279`), `searchKnnNoExceptions` (`:1416`). The whole library is about 3,300 lines of headers.
2. `hnswlib/space_l2.h`: four versions of one distance kernel (scalar, SSE, AVX, AVX-512) and the
   runtime dispatch (`:208-238`).
3. faiss `impl/HNSW.cpp`: `set_default_probas` (`:80`), `shrink_neighbor_list` (`:245`),
   `HNSWStats` in `HNSW.h:369`. Compare it with hnswlib.
4. Jégou et al. PQ paper (ADC vs SDC, IVFADC). Then faiss `impl/ProductQuantizer.cpp` (`train`
   `:134`, `compute_distance_table` `:479`) and the residual decomposition comment in
   `IndexIVFPQ.cpp:377-406`.
5. faiss `IndexIVF.cpp`: `search` (`:433`) and `search_preassigned` (`:529`, nprobe, max_codes,
   IDSelector).
6. pgvector `src/hnsw.h` (tuple layouts `:347-395`, constants `:43-93`), then `hnswbuild.c` (the
   header comment, `FlushPages` `:297`, `log_newpage_range` `:1154`), `hnswutils.c`
   (`HnswSearchLayer` `:1013`, `SelectNeighbors` `:1261`), `hnswscan.c` (iterative scan
   `:197-330`), `hnswinsert.c` (generic WAL).
7. pgvector `ivfkmeans.c` (`ElkanKmeans` `:247`) and `ivfscan.c` (`GetScanLists` `:48`).
8. Lucene `search/AbstractKnnVectorQuery.java:270-305` (exact-search fallback) and
   `util/hnsw/FilteredHnswGraphSearcher.java`. DiskANN paper, sections 2–3 (Vamana, α-pruning,
   SSD layout).
9. Try it (about 5 CPU-minutes, peak RSS under 250 MB):
   ```bash
   python3 -m venv v && v/bin/pip install numpy faiss-cpu hnswlib
   curl -L -r 0-40400127 -o glove.part https://huggingface.co/fse/glove-wiki-gigaword-100/resolve/main/glove-wiki-gigaword-100.model.vectors.npy
   # rows: np.fromfile('glove.part','<f4',offset=128).reshape(-1,100); normalize; split
   v/bin/python -c "import faiss; ix=faiss.IndexHNSWFlat(100,16); ..."   # sweep ix.hnsw.efSearch, read faiss.cvar.hnsw_stats
   sudo apt install postgresql-server-dev-15 && git clone --depth 1 https://github.com/pgvector/pgvector && make -C pgvector && sudo make -C pgvector install
   # CREATE EXTENSION vector; CREATE INDEX ... USING hnsw (v vector_l2_ops); SET hnsw.iterative_scan = relaxed_order;
   ```

Related notes: [23-postgresql.md](23-postgresql.md) (index AMs, WAL and full-page writes, the
planner), [34-cpu.md](34-cpu.md) (cache misses, bandwidth, SIMD), [52-llama-cpp.md](52-llama-cpp.md)
(where embeddings come from, quantization of weights),
[59-lucene-elasticsearch.md](59-lucene-elasticsearch.md) (inverted indexes, segments and merges
that rebuild Lucene's per-segment HNSW graphs).

---

[← 59. Lucene and Elasticsearch](59-lucene-elasticsearch.md) · [Index](README.md) · [61. LMDB and bbolt →](61-lmdb-bbolt.md)

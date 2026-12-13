# Lucene and Elasticsearch: how full-text search works inside

Sources read: `apache/lucene` at `c1eb27b` (2026-11-04, "Cleanup: Remove unused CharBlockArray
class", `main` = 12.0.0-dev), blobless sparse clone of `lucene/core/src/java/org/apache/lucene/`:
`index/` (`IndexWriter.java`, `DocumentsWriter.java`, `SegmentInfos.java`, `TieredMergePolicy.java`,
`IndexWriterConfig.java`, `FreqAndNormBuffer.java`), `codecs/lucene104/` (`Lucene104PostingsFormat.java`,
`Lucene104PostingsWriter.java`, `Lucene104PostingsReader.java`, `ForUtil.java`, `PForUtil.java`),
`codecs/lucene103/blocktree/` (`Lucene103BlockTreeTermsWriter.java`, `TrieBuilder.java`,
`TrieReader.java`, `SegmentTermsEnum.java`), `util/fst/` (`FST.java`, `FSTCompiler.java`),
`search/` (`similarities/BM25Similarity.java`, `WANDScorer.java`, `MaxScoreBulkScorer.java`,
`BooleanScorerSupplier.java`, `ImpactsDISI.java`, `TopScoreDocCollector.java`, `IndexSearcher.java`,
`ExactPhraseMatcher.java`). Also `elastic/elasticsearch` at `c1b4cec` (2026-11-04), sparse:
`index/IndexSettings.java`, `index/translog/{Translog,TranslogWriter}.java`,
`index/engine/InternalEngine.java`, `cluster/routing/IndexRouting.java`,
`action/search/{SearchQueryThenFetchAsyncAction,FetchSearchPhase,SearchPhaseController}.java`.
Papers and docs: Robertson and Zaragoza, *The Probabilistic Relevance Framework: BM25 and Beyond*
(2009) and Robertson et al., *Okapi at TREC-3* (1994) for BM25. Broder et al., *Efficient Query
Evaluation using a Two-Level Retrieval Process* (2003, WAND). Ding and Suel, *Faster Top-k Document
Retrieval Using Block-Max Indexes* (2011). Turtle and Flood (1995) for MaxScore. Both of the last
two are cited in the Lucene javadoc. Also the Lucene codec javadocs (`package-info.java`) and the
Elasticsearch reference pages for refresh, translog and search types (from memory, where I say so).
Experiments: **Lucene 10.6.0** jars from Maven Central (`lucene-core`, `lucene-analysis-common`,
`lucene-queryparser`). 10.6.0 is the newest release. It needs Java 21, so I ran it on a Temurin
**JDK 21.0.13** unpacked into `/tmp`, with `-Xmx256m`, not on the installed Java 17. Release 10.6.0
uses the same `Lucene104` codec and `lucene103` block tree as `main`, so the source I read matches the
on-disk format I measured. The corpus is **Simple English Wikipedia** (`wikimedia/wikipedia`
`20231101.simple` Parquet from Hugging Face, 157 MB). I converted it to TSV with pyarrow in a temp
venv and cut it to the first **149.3 MB of text, 109,527 articles**. I did not run Elasticsearch or
OpenSearch (section 7 explains why). The test machine is a VM: 1 vCPU, 2 GB RAM shared with
other workloads, ext4 on a virtio disk. Timings are CPU time or medians, but they are still noisy.

## What it is

A **full-text search engine** answers "which documents contain these words, best first?" over
millions of documents in milliseconds. You cannot scan every document per query. So you build an
**inverted index**: for every word ("term"), a sorted list of the documents that contain it (its
**postings list**). It works like the index at the back of a book. A query reads a few short
lists instead of all the text.

**Apache Lucene** is the Java library that does this for Elasticsearch, OpenSearch, Solr and many
others. Its design:

1. **Analysis.** Text is cut into tokens, lowercased, maybe stemmed. The same chain runs on the
   query, so `Running` in a query finds `running` (or `run`) in a document.
2. **Immutable segments.** New documents are buffered in RAM and written out as a small
   self-contained index (a **segment**). A segment is never changed in place. Segments are
   merged in the background. This is the same idea as an LSM tree ([08-lsm-trees.md](08-lsm-trees.md)),
   but with posting lists instead of key-value pairs.
3. **Compressed postings.** Doc IDs are stored as gaps, bit-packed 256 at a time (or as a
   bitset). Positions are stored for phrase queries.
4. **Scoring with BM25**, plus **dynamic pruning**. The engine keeps a per-block "best possible
   score" (an **impact**), so it can skip whole blocks that cannot reach the top-k.

**Elasticsearch** (and its fork OpenSearch) split one logical index into **shards**. Each shard is
one Lucene index. ES adds a **translog** (a write-ahead log) for durability between Lucene commits,
a **refresh** every second that makes new documents searchable, replicas, and a two-phase
**query-then-fetch** search across shards.

```mermaid
flowchart TD
    client["client: index doc / search"] --> coord["ES coordinating node"]
    coord -- "hash(_id) mod shards" --> p0["primary shard 0<br/>one Lucene IndexWriter"]
    coord --> p1["primary shard 1"]
    p0 -- "replicate op" --> r0["replica of shard 0"]
    subgraph shard ["inside one shard"]
      an["analyzer<br/>text to tokens"] --> buf["in-RAM buffer<br/>DocumentsWriterPerThread"]
      tl["translog<br/>fsync per request"]
      buf -- "refresh 1s: flush" --> seg["immutable segments<br/>terms, postings, stored fields, doc values"]
      seg -- "TieredMergePolicy" --> merged["bigger merged segments"]
    end
    p0 --> an
    p0 --> tl
    coord -- "search: query phase on every shard<br/>then fetch phase for winners" --> shard
```

Sizes of the main files I read (`wc -l`):

| File | Lines | Role |
|---|---|---|
| `index/IndexWriter.java` | 6,993 | add/delete/update, flush, commit, NRT readers, merges |
| `codecs/lucene104/Lucene104PostingsReader.java` | 1,494 | decode postings, skip data, impacts |
| `index/SegmentInfos.java` | 1,274 | the `segments_N` commit point |
| `util/fst/FST.java` + `FSTCompiler.java` | 2,466 | finite state transducers |
| `codecs/lucene103/blocktree/Lucene103BlockTreeTermsWriter.java` | 1,153 | `.tim`/`.tip` terms dictionary |
| `index/TieredMergePolicy.java` | 999 | which segments to merge |
| `codecs/lucene104/Lucene104PostingsWriter.java` | 734 | encode `.doc`/`.pos`/`.pay` |
| `search/WANDScorer.java` | 688 | WAND for disjunctions |
| `search/MaxScoreBulkScorer.java` | 574 | MaxScore for top-k disjunctions |
| `search/similarities/BM25Similarity.java` | 374 | BM25 |

## 1. Analysis and the inverted index

A `Document` is a list of fields. A `TextField` is run through an **Analyzer**: a tokenizer
followed by filters. `StandardAnalyzer` uses Unicode word-break rules (UAX#29) and lowercases.
In current Lucene it removes no stop words (`StandardAnalyzer.java:52` passes
`CharArraySet.EMPTY_SET`). `EnglishAnalyzer` adds the English stop list, a possessive filter and
the Porter stemmer. Every token gets a **position** (its word number) and character **offsets**.

**Experiment: what each analyzer produces** (`Query.java`, `tokens()`):

```
"The Wi-Fi routers' speeds: 3.5GB/s at O'Reilly's NYC office, running quickly!"
StandardAnalyzer: the@0 wi@1 fi@2 routers@3 speeds@4 3.5gb@5 s@6 at@7 o'reilly's@8 nyc@9 office@10 running@11 quickly@12
EnglishAnalyzer:  wi@1 fi@2 router@3 speed@4 3.5gb@5 s@6 o'reilli@8 nyc@9 offic@10 run@11 quickli@12
```

The English chain drops `the` and `at`, but it keeps their position numbers (there is no 0 or 7).
So the phrase query `"router speed"` still checks for adjacency correctly. The stems (`offic`,
`quickli`) are not words. They only have to be the same on the index side and the query side.

Each segment then stores, per field:

| Structure | Files | What it is |
|---|---|---|
| terms index | `.tip` | a trie over term **prefixes**, pointing into `.tim` blocks |
| terms dictionary | `.tim`, `.tmd` | sorted terms in blocks of 25–48, each with docFreq, totalTermFreq, file pointers |
| postings | `.doc` | doc IDs + term frequencies + skip data + impacts |
| positions | `.pos` (`.pay`) | word positions (payloads, offsets) per occurrence |
| norms | `.nvd` | one byte per doc per field: the encoded field length, for BM25 |
| stored fields | `.fdt`, `.fdx` | the original field values, LZ4-compressed chunks, for display |
| doc values | `.dvd`, `.dvm` | **columnar** per-field values for sorting, facets, aggregations |
| live docs | `.liv` | bitset of not-deleted docs (only once a segment has deletes) |
| segment info | `.si`, `.fnm`, `segments_N` | segment metadata, field infos, the commit point |

```mermaid
flowchart TD
    q["query term: einstein"] --> tip[".tip trie<br/>prefix e, ei ... to block fp"]
    tip --> tim[".tim block of 25-48 terms<br/>einstein: docFreq=185<br/>docFP, posFP"]
    tim --> doc[".doc postings<br/>256-doc blocks: gaps + freqs<br/>skip data + impacts per block"]
    tim --> pos[".pos positions<br/>for phrase and span queries"]
    doc --> nvd[".nvd norms<br/>field length byte per doc"]
    doc --> fdt[".fdt stored fields<br/>fetch title for top hits"]
    doc --> dvd[".dvd doc values<br/>column per field for sort and aggs"]
```

**Experiment: index 109,527 Wikipedia articles** (`Index.java`). Each document has an `id`
`StringField`, `title` and `body` `TextField`s (all stored), a numeric doc value `bytes` and a sorted
doc value `title_dv`. I used defaults (16 MB RAM buffer, `TieredMergePolicy`, codec `Lucene104`)
but turned off compound files so each file type is visible:

```
java -Xmx256m -cp classes:jars/* Index corpus/wiki150.tsv idx info.log
docs=109527 chars=149336191 wall=20.4s commit=0.55s mainThreadCpu=9.4s processCpu=14.9s docs/s(wall)=5373
Maximum resident set size: 150 MB
```

| File type | Bytes | Share | Per-unit |
|---|---|---|---|
| `.fdt` stored fields | 95,039,457 | 60.3% | 0.64 of the raw text (LZ4) |
| `.pos` positions | 30,758,488 | 19.5% | ≈1.28 B per body position (24.0 M positions) |
| `.doc` postings | 18,466,449 | 11.7% | ≈1.5 B per (doc, freq) pair (12.0 M body postings) |
| `.tim` terms dict | 11,329,708 | 7.2% | 1.0 M unique body terms over 9 segments |
| `.dvd` doc values | 1,670,940 | 1.1% | 2 columns |
| `.nvd` norms | 219,585 | 0.1% | ≈1 byte per doc per field |
| `.tip` terms index | 199,791 | 0.1% | |
| everything else | ≈40,000 | 0.0% | metadata |
| **total** | **157,717,085** | | **1.06 × raw text (149.3 MB)** |

So the searchable index (`.tim + .tip + .doc + .pos`) is 60.8 MB, **41% of the raw text**.
Most of the disk goes to the stored copy of the text. Elasticsearch stores `_source` the same
way. Field stats from the reader: body `docCount=109527`, `sumDocFreq=11,952,218`,
`sumTotalTermFreq=24,047,432`, average length 219.6 tokens. Indexing ran at 5,373 docs/s, or
7.3 MB of text per second, on one shared vCPU. Process CPU (14.9 s) was 1.6× the main thread's
9.4 s: the background merge thread and the JIT compiler.

## 2. Postings encoding: gaps, 256-doc blocks, FOR/PFOR or a bitset

A postings list is a sorted list of doc IDs. Lucene stores the **gaps** between them ("d-gaps"),
because the gaps are small. Then it packs the gaps in fixed blocks.

- `ForUtil.BLOCK_SIZE = 256` (`ForUtil.java:34`). The javadoc says "currently 256 as a tradeoff"
  (`Lucene104PostingsFormat.java:116-121`). Older formats, up to Lucene 9.x's `Lucene99`, used 128.
  The brief for this note said 128. That is out of date for the current codec.
- **FOR** (frame of reference): every value in the block gets the same bit width, the width of the
  largest value. `flushDocBlock` takes the OR of all 256 gaps to find it
  (`Lucene104PostingsWriter.java:428-433`).
- **Bitset instead of FOR.** If storing the doc IDs as a bitset over the block's doc range is no
  larger than FOR at *one more* bit per value, the block becomes a bitset. A single byte
  `-numLongs` marks this (`:437-460`). If the 256 docs are exactly consecutive, the block is one
  byte, `0`.
- **PFOR** (patched FOR) for frequencies and position gaps (`PForUtil.encode`, `PForUtil.java:51-105`).
  It picks a smaller bit width and stores up to `MAX_EXCEPTIONS = 7` outliers separately, as
  (index, high bits) byte pairs. A block where all values are equal is one token byte plus a vInt.
- The leftover tail (fewer than 256 docs) and short lists are **vInt blocks**: one variable-length
  integer per gap, with the low bit saying "freq is 1" (`Lucene104PostingsFormat.java:187-199`).
  Example from the javadoc: doc 7 freq 1, doc 11 freq 3 → `15, 8, 3`.
- **Skip data.** Level 0 is written before every packed block, level 1 before every 32 blocks
  (8,192 docs) (`LEVEL1_FACTOR = 32`, `Lucene104PostingsFormat.java:348-353`). Each level carries
  the block's doc range, file pointers and **impacts** (section 5). This is what used to be a
  separate multi-level skip list (`MultiLevelSkipListWriter`). Now the data sits inline next to
  the blocks.

```mermaid
flowchart TD
    t["term the: 16213 docs in segment _4"] --> l1["level-1 skip<br/>every 32 blocks = 8192 docs<br/>impacts for the range"]
    l1 --> b0["level-0 skip + impacts"]
    b0 --> d0["doc block 256 gaps<br/>FOR k bits, or bitset, or 1 byte if dense"]
    d0 --> f0["freq block<br/>PFOR k bits + up to 7 exceptions"]
    f0 --> b1["next level-0 block ..."]
    b1 --> tail["tail under 256 docs<br/>vInt gap*2 + freq"]
```

**Experiment: which encoding real postings get.** `BlockSim.java` reads the postings of the largest
segment (`_4`, 19,186 docs) and reapplies the writer's choice rule from `flushDocBlock` and
`PForUtil.encode` to each full 256-doc block. Then it compares that with plain vInt coding. This is
my reimplementation of the decision rule, not a reading of the bytes on disk, and it leaves out
skip data and impacts.

| Term | docFreq | full blocks | FOR | bitset | dense (1 byte) | avg freq bits | est. B/posting (blocks) | vInt B/posting |
|---|---|---|---|---|---|---|---|---|
| the | 16,213 | 63 | 0 | 53 | 10 | 5.3 | 0.84 | 1.79 |
| in | 16,135 | 63 | 0 | 43 | 20 | 4.3 | 0.69 | 1.86 |
| of | 13,945 | 54 | 0 | 54 | 0 | 4.4 | 0.78 | 1.57 |
| france | 4,936 | 19 | 1 | 18 | 0 | 1.4 | 0.54 | 1.06 |
| united | 4,299 | 16 | 1 | 15 | 0 | 2.3 | 0.88 | 1.20 |
| history | 1,222 | 4 | 4 | 0 | 0 | 2.8 | 1.31 | 1.23 |
| music | 649 | 2 | 2 | 0 | 0 | 4.0 | 1.79 | 1.66 |
| einstein | 12 | 0 | – | – | – | – | (all vInt) | 2.25 |

Findings: terms that appear in more than roughly one doc in 5 get **bitsets**, not FOR. In 30 of the
126 blocks of `the` and `in`, the 256 docs were consecutive, and the whole doc block is one byte.
For mid-frequency terms like `history` and `music`, FOR with 7–10 bits is no better than vInt.
The gain there is decode speed (SIMD-friendly, no branches), not size. Most terms are rare, so in
the real index most postings sit in vInt tails. The measured `.doc` average of about 1.5 B/posting
reflects that.

## 3. The terms dictionary: block tree, a trie index, and where FSTs went

To find a term's postings you look it up in the **terms dictionary**. Lucene's design is a
**block tree**. Terms are sorted and grouped into on-disk blocks of 25–48 entries that share a
prefix (`DEFAULT_MIN_BLOCK_SIZE = 25`, `DEFAULT_MAX_BLOCK_SIZE = 48`,
`Lucene103BlockTreeTermsWriter.java:217,223`). A block stores the shared prefix once, then the
suffixes, the stats (docFreq, totalTermFreq) and the postings file pointers. Large blocks are
split into "floor blocks". The in-memory part, the **terms index** (`.tip`), maps only the block
**prefixes** to block file pointers.

For about ten years (Lucene 4 to 10.2) that `.tip` index was an **FST**, a finite state transducer
(`util/fst`). It is a minimal automaton that shares both prefixes and suffixes of the keys, and
"outputs" (here file pointers) are added up along the arcs. **In the current source it no longer
is.** `Lucene104PostingsFormat` uses `codecs/lucene103/blocktree`. There the `.tip` file is a
custom prefix **trie** (`TrieBuilder.java`, "A builder to build prefix tree (trie) as the index of
block tree"). Each node stores its children with one of three strategies, `BITS`, `ARRAY` or
`REVERSE_ARRAY`, depending on how the labels are spread (`TrieBuilder.java:485-639`). `TrieReader`
walks it with `lookupChild` (`SegmentTermsEnum.java:411`). A `grep` finds no `util.fst` import
anywhere in `codecs/`, `index/` or `search/` of core. The 10.6.0 jar contains the same
`lucene103/blocktree/Trie*` classes. So the format I measured is the trie, not an FST. The
package name suggests the switch came with Lucene 10.3. That is an inference from the name. I did
not check the changelog. FSTs remain in Lucene for synonym maps (`SynonymMap`, `SynonymGraphFilter`
in `analysis-common`), suggesters, and the Kuromoji/Nori dictionaries.

**Experiment: FST over all terms vs the block-tree index.** For segment `_4`, I fed every body term
in sorted order into `FSTCompiler` with its ordinal as output, as in the `util/fst` javadoc example
(`Query.java`):

```
FST(_4 body terms): terms=101285 rawTermBytes=747711 fstBytes=657015 nodes=68791 arcs=143799 build=0.54s
lookup('music')=62059 lookup('zzzz')=null
```

| Structure for segment `_4` | Bytes | What it indexes |
|---|---|---|
| raw body term bytes | 747,711 | 101,285 terms |
| FST of all body terms → ordinal | 657,015 | every term (12% smaller than raw, because outputs differ per key) |
| `.tip` (trie, title + body) | 22,394 | only block prefixes |
| `.tim` (title + body) | 1,264,138 | all terms + stats + pointers |

The point of the block tree: the index you keep hot is **30× smaller** than even a compact FST of
every term. You pay for it with one block read and a short scan in `.tim` per lookup. The trie
also answers "this term cannot exist" without touching `.tim` (the `.tip` javadoc, `:182-184`).

## 4. Segments: flush, commit, NRT reopen, deletes, merges

`IndexWriter.addDocument` hands the document to a `DocumentsWriterPerThread` (DWPT), which inverts
it into RAM hash tables. When the RAM buffer reaches `ramBufferSizeMB` (default 16 MB,
`IndexWriterConfig.java:83`), the DWPT **flushes**: it writes a new segment's files. The segment is
written but not yet *durable* and not yet *visible* to searchers. Two separate actions do that:

- **commit** (`IndexWriter.commit`, `:4212` → `prepareCommitInternal`, `:3773`) fsyncs every new
  file. It writes `pending_segments_N`, then renames it to `segments_N`, the list of live segments.
  After a crash, Lucene opens the newest `segments_N`.
- **NRT reopen** (`DirectoryReader.open(writer)` / `openIfChanged`, which use `IndexWriter.getReader`,
  `:516`) flushes the buffer to a segment and opens a reader over it *without* fsync and *without*
  a new `segments_N`. This is "near-real-time" search. It is what an Elasticsearch **refresh** does.

A **delete** (`deleteDocuments(Term)`, `:1864`) is buffered as a term. At flush time it is resolved
to doc IDs and recorded per segment as a **live-docs bitset**, written as a new
`_<seg>_<gen>.liv` file. The segment's own files are not changed. An update is a delete plus an
add. Deleted docs still take space and are still visited by queries (then filtered), until a
**merge** rewrites the segment without them.

`TieredMergePolicy` (the default) defaults: `segsPerTier = 8`, `floorSegmentBytes = 16 MB`,
`maxMergedSegmentBytes = 5 GB`, `deletesPctAllowed = 20%` (`TieredMergePolicy.java:77-83`). It
computes an allowed segment count ("budget") from the total size. When over budget, it picks the
lowest-cost merge, scoring candidates by skew (largest/smallest segment), size, and the share of
deletes reclaimed (class javadoc, `:35-40`). Unlike LevelDB's levels ([08-lsm-trees.md](08-lsm-trees.md)),
it may merge segments that are not adjacent.

```mermaid
stateDiagram-v2
    [*] --> Buffered: addDocument
    Buffered --> Flushed: RAM buffer full, or NRT reopen
    Flushed --> Visible: NRT reader opened (refresh)
    Flushed --> Durable: commit fsyncs files and writes segments_N
    Visible --> Durable: commit
    Durable --> HasDeletes: delete then flush writes _seg_gen.liv
    HasDeletes --> Merging: TieredMergePolicy picks it
    Durable --> Merging: over budget
    Merging --> Deleted: merged segment committed, old files removed
    Deleted --> [*]
```

**Experiment: segment count over time.** I re-ran the indexer with a 2 MB RAM buffer so that the
merge policy has work to do, and parsed the `IndexWriter` infoStream log (`timeline.py`, counting
`flushed: segment=` and `commitMerge:` lines):

```
java -Xmx256m -cp ... Index corpus/wiki150.tsv idx2 info2.log 2000000000 2
docs=109527 wall=52.7s processCpu=29.1s  -> 138 flushes, 19 merges, 4 segments at the end
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1f4e9e"}}}}%%
xychart-beta
    title "Live segments, 2 MB RAM buffer"
    x-axis "seconds" [1, 4, 7, 10, 13, 15, 18, 21, 24, 26, 29, 32, 34, 37, 40, 42, 45, 48, 50, 54]
    y-axis "segments" 0 --> 20
    line [1, 9, 15, 12, 10, 14, 12, 12, 11, 10, 11, 12, 14, 13, 5, 13, 9, 18, 7, 4]
```

| Merge end (s) | Inputs | Docs | Merged size MB |
|---|---|---|---|
| 6.8 | 9 | 2,759 | 10.7 |
| 25.7 | 8 | 20,720 | 49.3 |
| 39.6 | 8 | 47,908 | 78.4 |
| 53.9 | 8 | 59,684 | 67.1 |

Almost every merge takes 8 inputs (= `segsPerTier`), in a sawtooth like an LSM. The flushed
segments add up to 166.4 MB, while the final index is 154.4 MB. The total written was larger
still, because the docs were rewritten by about 2–3 levels of merges. Compare this with the 16 MB
buffer run: 9 flushes, no merges, 5,373 docs/s, versus 2,078 docs/s here. Small buffers cost
indexing throughput through write amplification.

**Experiment: deletes and reclaiming them** (`Deletes.java` on a copy of the 9-segment index). I
deleted every 4th doc by its `id` term, then committed, then called `forceMergeDeletes()`:

| Step | Index size | `.liv` files | Segments | maxDoc / numDocs |
|---|---|---|---|---|
| start | 150.4 MB | 0 | 9 | 109,527 / 109,527 |
| delete 27,382 docs + commit (1.36 s) | 151.1 MB | 9, 14,259 bytes in total | 9 | 109,527 / 82,145 |
| `forceMergeDeletes()` returned (4.4 s) | **206.2 MB** | 9 | 9 | 108,459 / 82,145 |
| all merges finished + commit (12.7 s) | 110.5 MB | 0 | 2 | 82,145 / 82,145 |

- A `.liv` file is a bitset: 14,259 bytes ≈ 109,527 bits / 8 plus headers. Deleting 25% of the
  corpus wrote only 14 KB. The postings were not touched.
- The commit after the deletes made the *normal* merge policy fire. Its log says it merged 8
  segments of 98.3 MB (`nonDelRatio=0.750`). My inference: pro-rating by deletes shrank the
  segment sizes, so the budget changed. `forceMergeDeletes` then merged only `_0`, the one
  segment over the 10% `forceMergeDeletesPctAllowed` that was not already being merged
  (`TieredMergePolicy.java:925-975`).
- While a merge runs, old and new segments both exist: the index peaked at 206 MB, 1.37× the
  start. Merges need free disk.
- Afterwards the index is 110.5 MB = 73% of the original, for 75% of the docs.

**Experiment: NRT reopen vs commit after adding one doc** (15 rounds each, interleaved). I ran this
three times:

| Run | NRT reopen median (min–max) | commit median (min–max) |
|---|---|---|
| 1 | 24.4 ms (5.6–87.3) | 27.1 ms (13.8–89.2) |
| 2 | 36.3 ms (8.7–128.0) | 39.1 ms (31.0–128.1) |
| 3 | 17.8 ms (9.7–85.1) | 18.9 ms (11.8–29.9) |

A new doc was invisible before the reopen and visible after it (`hits before reopen=0 after=1`). On
this disk, commit is only slightly slower than a reopen. Both flush a tiny segment and run the
merge policy, which kept merging the one-doc segments (`_b … _i` → `_j` in the log). Commit adds
about 16 small fsyncs. On a disk with slow fsync (network block storage, HDD) the gap would be
much larger. That is inferred, not measured here.

## 5. Scoring: BM25, and skipping docs that cannot make the top-k

**BM25** (Robertson et al.) scores one term in one document as

```
score = boost · idf · f / (f + k1 · (1 − b + b · dl / avgdl))
idf   = ln(1 + (N − n + 0.5) / (n + 0.5))
```

Here f is the term frequency in the doc, dl the field length, avgdl the average field length, N
the docs with the field, n the docs with the term. Defaults are k1 = 1.2 and b = 0.75. The `1 +`
inside the log is Lucene's change: it keeps idf positive even for terms in more than half of the
docs (`BM25Similarity.java:138-141`). Two implementation tricks:

- dl is not stored exactly. The **norm** is one byte per doc (`SmallFloat.intToByte4`, a 4-bit
  mantissa float), so `scorer()` precomputes all 256 possible values of `1 / (k1·(1−b+b·dl/avgdl))`
  into a `cache[256]` (`:210-221`).
- `doScore` computes `weight − weight / (1 + f · normInverse)` instead of `f/(f+norm)`. The comment
  explains why: in float arithmetic this form is guaranteed **monotonic** in both f and the norm.
  Pruning depends on that (`:276-289`).

**Experiment: BM25 by hand vs `explain()`.** The postings of `einstein` begin (per segment, local
doc IDs) `seg _0: doc=0 freq=1 pos=[1846] doc=23 freq=1 pos=[583] doc=121 freq=2 pos=[101,201] …`.
The doc with the highest freq is global doc 524 (freq 50; it is the *Albert Einstein* article,
inferred from the frequency):

| Quantity | Value | Source |
|---|---|---|
| N | 109,527 | `collectionStatistics("body").docCount()` |
| n | 185 | `docFreq` |
| encoded norm → dl | 104 → 4,120 | `SmallFloat.byte4ToInt(104)` (true length is near but not exactly 4,120) |
| avgdl | 219.5571 | `sumTotalTermFreq / docCount`, cast to float |
| idf | 6.380881 | ln(1 + (109527 − 185 + 0.5)/185.5) |
| tf part | 0.744174 | 50 / (50 + 1.2·(0.25 + 0.75·4120/219.5571)) |
| **score by hand** | **4.748489** | |
| **Lucene `explain()`** | **4.7484884** | `weight(body:einstein in 524) [BM25Similarity]` |

They agree to the float precision.

**Dynamic pruning.** For top-10 you do not need the exact score of every match. You only need to
know that a doc cannot beat the 10th best score so far (`minCompetitiveScore`). Lucene keeps, per
skip block, a set of **impacts**: the Pareto-optimal (freq, norm) pairs in that block, so that no
pair has both a smaller freq and a longer doc than another. The writer computes them with
`CompetitiveImpactAccumulator` and stores them in level-0 and level-1 skip data
(`Lucene104PostingsWriter.java:398-402, 505`). Since BM25 is monotonic, the best score in a block is
the max over those few pairs. Readers use it like this:

- **single term**: `ImpactsDISI` jumps to the next block whose max score ≥ `minCompetitiveScore`
  (`ImpactsDISI.java:74-96`). This is block-max pruning (Ding and Suel).
- **OR (disjunction)** of top-score clauses: `MaxScoreBulkScorer` (`BooleanScorerSupplier.java:328`).
  Clauses are sorted by max score. The low ones whose sum cannot reach the threshold become
  "non-essential", and only the essential clauses drive which docs are tried. With
  `minShouldMatch > 1`, `WANDScorer` is used instead (Broder's WAND plus block-max, `WANDScorer.java:31-53`).
- **AND**: `BlockMaxConjunctionBulkScorer` (`BooleanScorerSupplier.java:438`) skips windows where the
  sum of block maxes is too low.
- The collector feeds the threshold back: `TopScoreDocCollector` raises `minCompetitiveScore` once it
  has k hits and has counted `totalHitsThreshold` hits. That threshold is 1,000 by default in
  `IndexSearcher` (`IndexSearcher.java:100`). After that the hit count is reported as a lower bound,
  `GREATER_THAN_OR_EQUAL_TO` (`TopScoreDocCollector.java:149,163`).

```mermaid
flowchart TD
    start["next candidate doc from essential clauses"] --> bm{"sum of block-max scores<br/>of clauses in this block<br/>at least minCompetitive?"}
    bm -- "no" --> skip["skip to end of block<br/>advance(upTo + 1)"]
    skip --> start
    bm -- "yes" --> sc["decode freqs, score doc with BM25"]
    sc --> coll{"score beats 10th best?"}
    coll -- "yes" --> heap["insert in top-k heap<br/>raise minCompetitiveScore"]
    coll -- "no" --> start
    heap --> start
```

**Experiment: matched vs collected, with and without pruning** (`Query.java`). I wrapped each
`TopScoreDocCollector` (k = 10) in a counter, then ran with `totalHitsThreshold = 1000` (default,
pruning on) and `Integer.MAX_VALUE` (exact count, so no pruning), interleaved. Single thread.
Median thread-CPU of 15 runs after 3 warm-up runs:

| Query | Matches | Collected (pruned) | TotalHits (pruned) | Collected (exact) | ms pruned | ms exact | top-10 equal |
|---|---|---|---|---|---|---|---|
| `einstein` | 185 | 185 | = 185 | 185 | 0.41 | 0.38 | yes |
| `music` | 6,963 | 1,022 | ≥ 1022 | 6,963 | 0.80 | 0.91 | yes |
| `the` | 99,936 | 1,042 | ≥ 1042 | 99,936 | 0.99 | 3.41 | yes |
| `+united +states` | 16,407 | 1,964 | ≥ 1964 | 16,407 | 2.04 | 2.04 | yes |
| `united states` (OR) | 21,809 | 1,960 | ≥ 1960 | 21,809 | 1.55 | 2.47 | yes |
| `"united states"` | 16,177 | 1,043 | ≥ 1043 | 16,177 | 1.44 | 3.15 | yes |
| `the united states` (OR) | 100,488 | 1,074 | ≥ 1074 | 100,488 | 1.21 | 3.42 | yes |
| `+history +of +france` | 1,341 | 1,010 | ≥ 1010 | 1,341 | 0.86 | 0.87 | yes |
| `history of france` (OR) | 92,293 | 1,081 | ≥ 1081 | 92,293 | 0.92 | 1.84 | yes |
| `"history of france"` | 29 | 29 | = 29 | 29 | 1.22 | 1.12 | yes |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#a8c0f0, #1f4e9e"}}}}%%
xychart-beta
    title "Docs collected per query (thousands)"
    x-axis ["the", "music", "OR 2", "phrase", "OR 3+the", "OR 3"]
    y-axis "thousand docs" 0 --> 105
    bar [99.9, 6.96, 21.8, 16.2, 100.5, 92.3]
    bar [1.04, 1.02, 1.96, 1.04, 1.07, 1.08]
```
(First bar per query: exact count, all matches collected. Second: with pruning.)

With pruning, the collector saw only about 1,000–2,000 docs, never all 100,000, and the top 10 were
identical every time. The time saved is smaller than the doc counts suggest: `the` went from 3.41 to
0.99 ms. Pruning still has to decode the skip data and impacts, and part of the cost is fixed
per segment (9 segments). For the AND queries the time did not change. The conjunction already
visits few docs, because the rarer clause leads. With fewer than 1,000 matches nothing is pruned
(`einstein`, the 3-word phrase).

## 6. Phrase queries: positions

`"united states"` must match docs where `states` is at position p+1 for some position p of `united`.
`PhraseQuery` first runs a conjunction on doc IDs (both terms present). Then, for each candidate
doc, `ExactPhraseMatcher.nextMatch` (`ExactPhraseMatcher.java:149`) takes the **lead** term's next
position and advances every other term's position iterator to `leadPos + offset` with
`advancePosition` (`:135`). If all land exactly, it is a match, and the phrase frequency counts the
matches. Positions live in `.pos`, delta- and PFOR-encoded in 256-position blocks. That is why `.pos`
is 1.7× bigger than `.doc` here: it holds one entry per *occurrence* (24.0 M), not per document
(12.0 M). For top-k, the matcher builds impacts from the terms' impacts with `maxFreq()` (`:97`) as an
upper bound on phrase freq, so phrases are pruned too. That is why the phrase row above collects
1,043 docs out of 16,177. `SloppyPhraseMatcher` allows a slop (words in between or out of order).

From the table: the phrase `"united states"` (16,177 matches) costs 1.44 ms pruned and 3.15 ms
exact, versus 2.04 ms for the plain AND. 99% of docs with both words have them adjacent, a sign of
how often the phrase occurs in this corpus.

## 7. Elasticsearch: shards, translog, refresh, query-then-fetch

**I did not run Elasticsearch or OpenSearch.** Even with a 256 MB heap, an ES node also uses
direct buffers, metaspace and JIT code cache outside the heap. From memory (not measured here), a
minimal single node uses about 600–900 MB RSS. That is more than the 500 MB peak-RSS budget for this shared VM, which had about
1.1 GB available across four workloads. Instead I read the source and reproduced the two mechanisms that
matter, refresh and fsync per request, with plain Lucene and plain Java.

**Shards and routing.** An index has a fixed number of primary shards. Each shard is a full Lucene
index, with its own `IndexWriter` and segments. A document goes to
`shardNum(murmur3(_routing or _id))` (`IndexRouting.java:241, 397`). In indices created by recent
versions this is plain modulo of the shard count (`RoutingFunction.moduloNumberOfShards`,
`:68-71`), and older ones use `routingNumShards`/`routingFactor` so that split works. Each primary has
**replicas** on other nodes. The primary indexes the op, then forwards it to the replicas.

**Translog.** Lucene's commit is expensive (fsync every new file), so ES does not commit per write.
Every index/delete is appended to the shard's **translog** first (`translog.add(...)`,
`InternalEngine.java:1413, 2451`). With `index.translog.durability = REQUEST` (the default,
`IndexSettings.java:121-127`), the translog is fsynced before the request is acknowledged. With
`ASYNC`, it is fsynced every `index.translog.sync_interval` (default 5 s, minimum 100 ms, `:107-113`),
and a crash can lose up to that much. An ES **flush** is a Lucene commit
(`commitIndexWriter`, `InternalEngine.java:3911`). It stores the translog UUID and the local
checkpoint (sequence number) in the commit's user data, so recovery replays only the translog ops
after it. Flushes are triggered when the translog exceeds `index.translog.flush_threshold_size`
(10 GB default in this source, `IndexSettings.java:394-400`).

**Refresh.** Every `index.refresh_interval` (default 1 s, `IndexSettings.java:329`), ES calls
`refresh` (`InternalEngine.java:2876`), which reopens the NRT reader. This is section 4's
`openIfChanged`: new docs become searchable, but nothing is fsynced. A shard that has not been
searched for `index.search.idle.after` (30 s) skips scheduled refreshes. So in ES, **searchable**
(refresh, ~1 s) and **durable** (translog fsync, per request) are separate, and both are separate
from **committed** (flush).

```mermaid
sequenceDiagram
    participant C as client
    participant P as primary shard
    participant T as translog
    participant L as Lucene IndexWriter
    participant R as replica
    C->>P: index doc
    P->>L: addDocument (RAM buffer)
    P->>T: append op (seqNo)
    P->>R: forward op
    R-->>P: ack (also in its translog)
    T->>T: fsync (durability=REQUEST)
    P-->>C: 201 created (durable, not yet searchable)
    Note over L: refresh every 1 s<br/>NRT reopen, no fsync
    Note over L,T: flush = Lucene commit<br/>old translog trimmed
```

**Experiment: what fsync per request costs** (`Fsync.java`, 2,000 appends of 300 bytes to one file,
`FileChannel.force(false)` every N ops, three rounds):

| fsync every | µs/op (3 rounds) | ops/s (best) |
|---|---|---|
| 1 op (like `REQUEST` with 1-doc requests) | 285, 325, 336 | 3,504 |
| 10 ops (like a 10-doc bulk) | 37.8, 36.8, 36.5 | 27,433 |
| 100 ops | 7.1, 5.6, 5.9 | 178,200 |
| never (like `ASYNC`) | 5.7, 3.4, 3.0 | 337,786 |

One fsync costs about 0.3 ms on this virtio disk. That is why ES tells you to use `_bulk`: with
`REQUEST` durability, one fsync per bulk request is spread over all its docs.

**Experiment: refresh interval vs indexing speed** (`Refresh.java`). I indexed the first 20,000
articles (`id` + `body` only), opening an NRT reader every R docs, as a stand-in for
`refresh_interval`. Two rounds:

| Reopen every | docs/s (round 1, 2) | time in reopen | segments at end |
|---|---|---|---|
| never (`refresh_interval: -1`) | 1,220, 1,186 | 0 | 3 |
| 1,000 docs | 1,081, 965 | 7.0, 8.0 s | 6 |
| 100 docs | 597, 654 | 21.0, 19.3 s | 14 |
| 10 docs | 347, 236 | 49.1, 72.7 s | 7, 6 |

Each refresh flushes a small segment, and the merge policy then has to merge it. Reopening every
10 docs cuts throughput by 4×. This is why the ES docs advise `refresh_interval: -1` or `30s` for
bulk loads. (These first 20,000 articles are the long ones, so docs/s is lower than in section 1.)

**Query-then-fetch.** A search goes to one copy (primary or replica) of every shard, in two rounds
(`SearchQueryThenFetchAsyncAction`, `FetchSearchPhase`):

1. **Query phase.** Each shard runs the Lucene query and returns only `(shard, docID, score)` for
   its local top `from + size`, plus hit counts and aggregations. Each shard computes BM25 with
   its *own* N, n and avgdl. `dfs_query_then_fetch` (`SearchDfsQueryThenFetchAsyncAction`,
   `DfsQueryPhase`) adds a round before this to collect global term stats, so the scores can be
   compared.
2. The coordinator merges the shard top lists (`SearchPhaseController.sortDocs`, `:100`). Then it
   works out which docs each shard must load (`fillDocIdsToLoad`, `:204`; used in
   `FetchSearchPhase.java:143`).
3. **Fetch phase.** Only the shards holding the global top hits load `_source`/stored fields
   (`.fdt`) and highlights for those docs. With 20 shards and `size=10`, 200 IDs come back but at
   most 10 documents are read. Deep pagination (`from=10000`) makes every shard sort 10,010 hits.
   That is why ES caps `from + size` at 10,000 by default (from the ES docs, from memory).

```mermaid
sequenceDiagram
    participant C as coordinator
    participant S0 as shard 0
    participant S1 as shard 1
    participant S2 as shard 2
    C->>S0: query phase (top from+size)
    C->>S1: query phase
    C->>S2: query phase
    S0-->>C: docIDs + scores, counts, aggs
    S1-->>C: docIDs + scores
    S2-->>C: docIDs + scores
    Note over C: merge-sort to global top 10<br/>fillDocIdsToLoad per shard
    C->>S0: fetch docs 17, 902
    C->>S2: fetch docs 5
    S0-->>C: _source, highlight
    S2-->>C: _source
    Note over S1: no winners, not asked to fetch
```

The `RankFeaturePhase` between query and fetch in `SearchQueryThenFetchAsyncAction.java:236-240` is
newer: it is an optional reranking step on the top hits.

## 8. Stored fields vs doc values

Postings answer "which docs contain term t". They are useless for "sort these 16,407 hits by date"
or "sum `bytes` per category", which need "the value of field f for doc d". Lucene has two
row/column stores for that:

- **Stored fields** (`.fdt`): whole documents in LZ4 chunks of many docs. Fine for loading 10
  documents for display. Slow per doc, since each lookup decompresses a chunk. This is
  Elasticsearch's `_source`. Here it is 60% of the index.
- **Doc values** (`.dvd`): one **column** per field, in doc ID order (`Lucene90DocValuesFormat`,
  the file names say `_Lucene90_0.dvd`). Numerics are bit-packed with GCD/delta tricks, and strings
  are stored as ordinals into a sorted terms dictionary. This is a columnar layout, as in
  [11-columnar-analytics.md](11-columnar-analytics.md), and ES sorting and aggregations run on it.
  In this index the two columns, an int per doc and a title per doc, take 1.67 MB, and the 100 MB
  of stored text is not touched by sort queries.

For contrast, Loki ([26-log-trace-storage.md](26-log-trace-storage.md)) skips the inverted index
entirely and greps compressed chunks. It trades query speed for not paying the 41%-of-raw postings
and constant merges measured here. Lucene also stores vectors for approximate nearest-neighbour
search (HNSW graphs, `codecs/hnsw`, the `Lucene104HnswScalarQuantizedVectorsFormat` in the codec
directory). That is covered in [60-vector-search.md](60-vector-search.md).

## Things that make Lucene special

- **Write-once segments.** Everything (postings, stored fields, doc values, norms) is in immutable
  per-segment files. Deletes are a separate bitset. Readers need no locks, caches never go
  stale, and the OS page cache does the caching (`MMapDirectory`).
- **Three separate moments**: flushed, visible (NRT reopen, about 18–36 ms here), durable (commit).
  Elasticsearch adds a fourth, translog-durable, so that it can acknowledge a write without a
  Lucene commit.
- **Choosing an encoding per block.** For each 256-doc block, the writer picks FOR, a bitset or a
  single byte, whichever is smallest. 30 of 126 blocks of `the`/`in` were one byte.
- **Impacts in the skip data.** A few (freq, norm) pairs per block are enough to bound BM25. Top-10
  over a 100,000-match query looked at about 1,000 docs and returned the same top 10.
- **A small terms index.** The trie over block prefixes was 22 KB for a segment whose full-term
  FST would be 657 KB.
- **Monotonic float math in BM25** (`weight − weight/(1 + f·normInv)`), so that the pruning bounds
  are exact upper bounds.

## Where to start reading

1. `codecs/lucene104/Lucene104PostingsFormat.java`: the javadoc at the top (lines 40–330) is the
   on-disk spec for `.doc`/`.pos`/`.pay` and skip levels.
2. `codecs/lucene104/Lucene104PostingsWriter.java`: `startDoc` (`:257`), `addPosition` (`:301`),
   `flushDocBlock` (`:389`, the FOR-vs-bitset rule), then `PForUtil.encode`.
3. `codecs/lucene103/blocktree/Lucene103BlockTreeTermsWriter.java` javadoc (`.tim`/`.tip`/`.tmd`),
   then `TrieBuilder.java` (`ChildSaveStrategy`, `:485`) and `SegmentTermsEnum.seekExact`.
4. `search/similarities/BM25Similarity.java`: `idf` (`:139`), `scorer` (`:210`), `doScore`.
5. `search/ImpactsDISI.java` (123 lines), then `search/MaxScoreBulkScorer.java`, then the class
   comment of `search/WANDScorer.java`, then `BooleanScorerSupplier.java` to see which one is picked.
6. `index/IndexWriter.java`: `getReader` (`:516`), `deleteDocuments` (`:1864`), `prepareCommitInternal`
   (`:3773`), `commit` (`:4212`). Then `index/TieredMergePolicy.java` class comment and `findMerges`.
7. Elasticsearch: `index/engine/InternalEngine.java` (`index` → `translog.add`, `refresh` `:2876`,
   `commitIndexWriter` `:3911`), `index/translog/TranslogWriter.java` (`sync`), and
   `action/search/SearchQueryThenFetchAsyncAction.java` → `FetchSearchPhase.java`.
8. Try it (needs JDK 21):
   ```bash
   curl -sO https://repo1.maven.org/maven2/org/apache/lucene/lucene-core/10.6.0/lucene-core-10.6.0.jar
   # IndexWriterConfig.setInfoStream(new PrintStreamInfoStream(System.out)) shows every flush and merge
   # IndexSearcher.explain(query, doc) prints the BM25 arithmetic
   ```

---

[← 58. Booting Linux](58-boot.md) · [Index](README.md) · [60. Vector search →](60-vector-search.md)

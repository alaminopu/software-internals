# Cheap log and trace storage: Loki, Tempo, and a ClickHouse contrast

Source read: `grafana/loki` at `d8342c8` (2026-11-03, blobless sparse clone: `pkg/chunkenc`,
`pkg/ingester`, `pkg/logql`, `pkg/storage/stores/shipper/indexshipper/tsdb`, `pkg/storage/chunk`,
`pkg/querier/queryrange`, `pkg/validation`) and `grafana/tempo` at `4d18799` (2026-11-03, sparse:
`tempodb/encoding`, `tempodb/backend`, `pkg/traceql`, `pkg/parquetquery`, `modules/livestore`).
Experiments: **Loki 3.7.9** and **Tempo 3.1.1** single-binary releases from GitHub (both sha256
checked against the release `SHA256SUMS`), with local filesystem storage under `/tmp` and
`GOMEMLIMIT=350MiB`. I ran them one at a time (Loki peaked at about 270 MB RSS, Tempo at about
120 MB). Logs went in through Loki's HTTP push API. Spans went in through OTLP/HTTP JSON. I read
the Tempo block with **pyarrow 26.0.1** in a temporary venv and traced file reads with
**strace 6.1**. For the contrast I used **clickhouse-local 26.10.2.103** (the official
`clickhouse-common-static` tarball, sha512 checked). The data was synthetic: 120,000
logfmt-style log lines (20,081,824 bytes of raw text) and 3,000 traces with 21,044 spans. The
binaries are older than the source I read, and I say where the difference matters.

## What it is

Logs and traces are a lot of data that people seldom read. A busy service writes gigabytes of
log lines a day. Someone searches them only when something breaks, and then only a few hours of
them. Loki and Tempo are Grafana's answer to one question: **how cheaply can we keep all of it
and still find things?**

Their answer is to **index very little** and to keep the data in **compressed files in object
storage** (S3, GCS, Azure, or a local directory).

- **Loki** indexes only the **labels** of a log stream (`{app="api", env="prod"}`), never the
  text of the lines. All lines with the same label set form one **stream**. The lines are
  compressed into **chunks** of about 1.5 MB. A query finds streams through the small label
  index, downloads their chunks, decompresses them, and greps them. It is the Prometheus
  data model ([10-prometheus-tsdb.md](10-prometheus-tsdb.md)) with log lines in place of
  float samples.
- **Tempo** stores traces in Parquet files ([11-columnar-analytics.md](11-columnar-analytics.md)),
  one row per trace. Each file (a **block**) has a bloom filter over its trace IDs. Lookup by
  trace ID asks each block's bloom filter "could this trace be here?" and opens only the blocks
  that say yes. **TraceQL** searches use Parquet's column layout: a query reads only the columns
  it names.
- **ClickHouse-style log tables** are the other way to store logs. Every field is a column, the
  whole table is sorted, and optional **skip indexes** (min/max, bloom filters over tokens) let
  a query skip blocks of rows. The cost goes into ingest and storage, and queries get faster.

Analogy: Loki is a warehouse with shelves labeled by shop and department. The labels are cheap
to keep up to date. To find one receipt you go to the right shelf and read every box on it.
ClickHouse is a warehouse with a card catalogue for every box. It costs more to run, but you
open far fewer boxes. Tempo is a filing cabinet for whole orders: if you know the order number,
a bloom filter on each drawer says "not here" without opening it.

```mermaid
flowchart TD
    app["Apps and collectors<br/>OTLP, Loki push API"] --> dist["Distributor<br/>validate, rate-limit, hash"]
    dist --> ing["Loki ingester<br/>one stream per label set<br/>WAL plus in-memory chunks"]
    dist --> ls["Tempo live-store<br/>WAL block per tenant"]
    ing -- "flush: chunk full, idle, or too old" --> objL[("Object storage<br/>chunks/tenant/fingerprint/key")]
    ing -- "index of labels to chunk refs" --> idx[("TSDB index files<br/>one per day")]
    ls -- "block complete after 30 s or 50 MiB" --> objT[("Object storage<br/>blockID/data.parquet,<br/>bloom-N, meta.json")]
    q["Query frontend<br/>split by time, shard by stream hash"] --> qr["Queriers"]
    qr --> idx
    qr --> objL
    qr --> objT
```

## 1. Streams and label cardinality

**The idea.** In Loki a **stream** is the unit of everything. The ingester keeps one
`stream` object per distinct label set. Each stream has its own list of chunks, and every chunk
on disk belongs to exactly one stream. The index maps label matchers to stream fingerprints,
and fingerprints to chunk references. The label set is the only thing indexed. That keeps the
index tiny, but it also means **each new label value multiplies the number of streams**. More
streams mean more, smaller chunks, more index entries, and more objects to fetch per query.
This is the same cardinality problem Prometheus has
([10-prometheus-tsdb.md](10-prometheus-tsdb.md), section 5), only worse, because a log chunk
needs a few hundred KB of lines to compress well.

Evidence from the source:

- `instance.Push` (`pkg/ingester/instance.go:231`) loops over the streams in the request and
  calls `i.streams.LoadOrStoreNew(reqStream.Labels, ...)`. A label string that has not been seen
  before creates a new stream (`createStream`, `:283`). Then it calls `s.Push`, and after all
  streams it writes one WAL record (`i.wal.Log(record)`, `:265`).
- A stream's identity is its **fingerprint**, a hash of the label set. Chunks are stored under
  that fingerprint, so the object key carries the stream (you can see it in the experiment
  below).
- The TSDB index stores, per series, a list of `ChunkMeta`
  (`pkg/storage/stores/shipper/indexshipper/tsdb/index/chunk.go:13`): `Checksum`,
  `MinTime, MaxTime`, `KB` ("Bytes stored, rounded to nearest KB") and `Entries`. Those sizes
  are what the query planner later uses to decide how many shards to make (section 5).

**Experiment: the same lines, two label schemes.** I generated 120,000 lines spread over 3 hours
from 3 apps. About 5% are errors, and each line carries a `user_id` (500 distinct values) and a
random 128-bit `trace_id`:

```
ts=1793724699000 level=info app=api msg="request done" method=GET path=/login status=304 duration_ms=53 user_id=u012 trace_id=23b8c1e9392456de3eb13b9046685257
```

I pushed the same lines twice, as two tenants (`X-Scope-OrgID`). Tenant `good` used the labels
`{app, level, env}`. Tenant `bad` also had `user_id` as a label. Then I forced a flush
(`POST /flush`) and parsed every chunk file with a small Python reader for the chunk format
(section 3):

| | tenant `good` | tenant `bad` (+ `user_id` label) |
|---|---|---|
| streams created (`loki_ingester_streams_created_total`) | **6** | **2,970** |
| label bytes held in memory (`memory_streams_labels_bytes`) | 357 | 224,565 (includes `good`'s 357) |
| chunk files on disk | 18 | 2,970 |
| average chunk file | 439,614 B | 3,174 B (median 4,126 B) |
| total chunk bytes | 7,913,056 | 9,429,416 |
| raw line bytes / chunk bytes | **2.54×** | **2.13×** |

The bad tenant has 165 times more objects to store and fetch, for the same data. Each chunk
holds only about 40 lines. Compression is worse, because a block of 40 lines has little
repetition to exploit. The fixed cost per chunk also grows in relative terms: about 230 bytes
of snappy-compressed JSON metadata in front of every object, plus the per-block checksums and
the footer.

Loki also adds labels of its own. Every stream got `service_name` (copied from `app`), and the
query results showed a `detected_level` label. In the TSDB index symbol table I found
`service_name` but no `detected_level`. So `detected_level` is probably stored per line as
**structured metadata** (the 39-byte section in each chunk) and not as a stream label. That last
point is my inference from the file contents. I did not trace it in the code.

## 2. The ingester write path: WAL, head block, chunk cuts

**The idea.** The ingester appends each line to the newest chunk of its stream. A chunk has
**cut blocks** (already compressed) and one **head block** (uncompressed, in memory). The head
block is compressed into a new block when its uncompressed size reaches `chunk_block_size`
(256 KiB). The chunk is closed when its compressed size would pass `chunk_target_size`
(1.5 MB). Closed chunks wait for the flush loop, which also flushes chunks that are idle or too
old. A WAL makes all of this survive a crash.

Evidence from the source:

- **WAL.** `newWAL` (`pkg/ingester/wal.go:97`) is the Prometheus TSDB WAL package:
  `wlog.NewSize(..., cfg.Dir, walSegmentSize, compression.None)`. That is the same segmented
  log as in [10-prometheus-tsdb.md](10-prometheus-tsdb.md), section 1, here with compression
  turned off. A checkpoint of all in-memory chunks is written every 5 minutes
  (`ingester.checkpoint-duration`, `wal.go:53`), so replay does not need the whole log.
- **Head block.** With chunk format v4 the head block is an `unorderedHeadBlock`
  (`pkg/chunkenc/unordered.go:56`), a range tree keyed by timestamp ("Opted for range tree over
  skiplist for space reduction"). So lines may arrive a little out of order. How far out of
  order is set in the stream: `cutoff := highestTs.Add(-s.cfg.MaxChunkAge / 2)`
  (`pkg/ingester/stream.go:444`). With the default `max_chunk_age` of 2 h, a line may be up to
  1 h older than the newest line in its stream.
- **Block cut.** `MemChunk.Append` (`pkg/chunkenc/memchunk.go:866`):
  `if c.head.UncompressedSize() >= c.blockSize { return false, c.cut() }` (`:883`). `cut`
  (`:960`) calls `c.head.Serialise(...)`, which writes each entry as varint timestamp, uvarint
  length, line bytes, and structured-metadata symbol references (`unordered.go:397`, `:422`–`:449`),
  and pushes the result through the codec.
- **Chunk cut.** `stream.storeEntries` (`stream.go:354`) starts a new chunk when
  `chunk.closed || !chunk.chunk.SpaceFor(&entries[i]) || s.cutChunkForSynchronization(...)`.
  `SpaceFor` (`memchunk.go:802`) checks the target size against "the uncompressed lines ...
  which is not a great check, but it will guarantee we are always under the target size". With
  `chunk_target_size: 0` it falls back to a fixed `blocksPerChunk = 10` (`:37`).
- **Synchronized cuts.** `cutChunkForSynchronization` (`stream.go:540`) cuts a chunk when the
  line timestamp crosses a `sync_period` boundary (default 1 h, `ingester.go:159`), but only if
  the chunk is more than 10% full. The boundary is offset by the stream's fingerprint
  (`cts := (uint64(entryTimestamp.UnixNano()) + uint64(s.fp)) % ...`), so the streams don't all
  cut at the same instant. The reason given in the flag help is so that replicas "cut chunks at
  the same moment". Replicas then produce identical chunks, which share one object key and are
  stored once.
- **Flush reasons.** `shouldFlushChunk` (`pkg/ingester/flush.go:523`): a closed chunk flushes as
  `full` or `synced`. An open one flushes if idle for `chunk_idle_period` (30 m, `ingester.go:155`)
  or if it spans more than `max_chunk_age` (2 h, `:162`). The flush loop runs every 30 s with
  jitter (`:149`).

```mermaid
flowchart TD
    new["First line of a new stream"] --> head["Head block in memory<br/>range tree of lines"]
    head -- "256 KiB uncompressed" --> blk["Compress the head into a block,<br/>append it to the chunk, start an empty head"]
    blk --> head
    head -- "SpaceFor false: about 1.5 MB compressed,<br/>or a sync_period boundary" --> closed["Chunk closed<br/>a new chunk takes the next lines"]
    head -- "idle 30 min, spans over 2 h,<br/>or POST /flush" --> fl["Flushing"]
    closed -- "next flush tick, every 30 s" --> fl
    fl --> st["chunk.Encode, PutOne to the object store,<br/>chunk ref into the TSDB head index"]
    st --> gone["Dropped from memory<br/>after chunk_retain_period"]
```

**Experiment: WAL size, cut reasons, and synchronized boundaries.** After both tenants were
pushed (240,000 entries, 40.2 MB of raw lines), the WAL was a single uncompressed segment of
**48,562,176 bytes**, 1.21× the raw text. The flush counted
`chunks_flushed_total{reason="forced"} 2050` and `{reason="max_age"} 938`. The `max_age` chunks
were bad-tenant chunks that spanned all 3 hours. I decoded the chunk keys of the `good` tenant.
Each key is base64 of `from:through:checksum` in hex milliseconds. The cuts show the sync rule:

```
stream 1c81365489c6350b  16:32:28-17:15:58  603,262 B
                         17:15:58-18:15:58  831,289 B
                         18:15:58-19:15:58  833,052 B
                         19:15:58-19:32:27  230,058 B
stream cc215c329e38a8c0  16:32:28-16:59:29  377,417 B
                         16:59:29-17:59:29  834,399 B   ...
```

None of these chunks reached the 1.5 MB target. Each one was cut at the hourly sync boundary, and
each stream has its own minute and second offset (`:15:58` and `:59:29`) because the
fingerprint shifts it. With snappy at about 2.65×, one hour of this stream (about 2.2 MB of
uncompressed lines) gives a chunk of about 830 KB. I re-ran the ingest with other codecs (next
section). The number of chunks moved between 25 and 31, because the data was timestamped
relative to "now" and the boundaries fell in different places.

## 3. The chunk format: blocks plus compression

**The idea.** A chunk is a small self-describing file: a header, the compressed blocks one after
another, and at the end an index of the blocks. The block index (time range, offset and length
of each block) lets a reader skip blocks outside the query's time range. Each block is
compressed **separately**, so a reader decompresses only what it needs. There is no index of
the text inside a block.

Evidence from the source:

- The layout is drawn in `pkg/chunkenc/README.md` ("Chunk v4 format"), and the writer is
  `MemChunk.writeTo` (`memchunk.go:616`): `eb.putBE32(magicNumber)` (`0x12EE56A`, `:97`), the
  format byte, the encoding byte, then the structured-metadata symbol table (v4), then each
  block followed by its CRC32 (`crc32Hash.Sum(b.b)`), then `putUvarint(len(c.blocks))` and per
  block `numEntries, mint, maxt, offset, uncompressedSize, len`, then the offsets and lengths of
  the metadata sections as big-endian uint64s.
- The writer comment explains why the head block is never written into a stored chunk: "This
  decision notably enables WAL checkpointing, which would otherwise result in different content
  addressable chunks in storage based on the timing of when they were checkpointed". Chunks are
  content-addressed: the object key includes a checksum.
- In object storage the chunk is wrapped once more. `Chunk.EncodeTo`
  (`pkg/storage/chunk/chunk.go:236`) writes a 4-byte length, the chunk's metadata as
  snappy-compressed JSON (labels, from, through, fingerprint), a 4-byte length, and then the
  `MemChunk` bytes.
- The codec list (from `-help` of the 3.7.9 binary): `none, gzip, lz4-64k, snappy, lz4-256k,
  lz4-1M, lz4, flate, zstd`, **default "gzip"** (`ingester.go:158`).

```mermaid
flowchart TD
    obj["Object key: chunks/good/1c81365489c6350b/base64(from:through:crc)"] --> m["4 B length + snappy JSON metadata<br/>labels, fingerprint, from, through: 228 B"]
    m --> d["4 B length, then the MemChunk bytes:"]
    d --> h["Header: magic 0x012EE56A, version 4, codec byte"]
    h --> sm["Structured metadata symbols, compressed, plus CRC32: 39 B here"]
    sm --> blks["Block 1 ... block N, each codec(varint ts, len, line, ...) plus CRC32<br/>about 1,500 lines: 262 KB in, 99 KB out"]
    blks --> metas["Block metas: count, then per block<br/>entries, mint, maxt, offset, uncompressed size, length"]
    metas --> foot["Footer: length and offset of symbols and of metas, big-endian uint64"]
```

**Experiment: parse a chunk, then compare codecs.** My reader (`struct.unpack` plus a uvarint
decoder, about 60 lines of Python) gave this for the first chunk of one stream:

```
key=1a1a2414214:1a1a26914b0:c03973ea file=603262B meta=228B data=603030B v4 snappy blocks=7 sm=39B unc=1600023 comp=602716 ratio=2.65
   block entries=1505 span=427s offset=49 uncompressed=262247 compressed=98755 (2.66x)
   block entries=1504 span=426s offset=98808 uncompressed=262311 compressed=98754 (2.66x)
```

Then I wiped the data directory and pushed the same 120,000 lines (tenant `good`) once for each
codec:

| codec | chunk bytes on disk | raw line bytes / chunk bytes |
|---|---|---|
| none | 21,894,428 | 0.92× |
| snappy | 7,913,056 | 2.54× |
| lz4 | 7,427,052 | 2.70× |
| gzip (the default) | 5,155,552 | 3.90× |
| zstd | 4,968,781 | 4.04× |

```mermaid
xychart-beta
    title "Loki chunks: raw line bytes / chunk bytes, same 120k lines, 6 streams"
    x-axis ["none", "snappy", "lz4", "gzip", "zstd"]
    y-axis "compression ratio" 0 --> 4.5
    bar [0.92, 2.54, 2.70, 3.90, 4.04]
```

These ratios are low for logs. That is my synthetic data: every line has a random 32-hex-digit
trace ID and a random user ID, about 16 bytes of pure entropy per 170-byte line. Real logs with
long repeated messages often compress much better (that part is an expectation, not measured).
I ran one metric query against each codec's data, once each. Wall times were 0.54 s for gzip
and 0.11 to 0.17 s for the others, which fits gzip being slow to decompress. With one run on a
shared CPU, though, that is a hint and not a measurement.

## 4. The query path: index → chunk refs → fetch → line filter → parser

**The idea.** A LogQL query has a **stream selector** and a **pipeline**:
`{app="api"} |= "status=503" | logfmt | duration_ms > 100`. Only the selector touches the
index. The querier turns the selector into postings, the postings into chunk references
(filtered by time), downloads the chunks in batches, and runs the pipeline over every line of
every block that overlaps the time range. Line filters (`|=`, `!=`, `|~`) are plain byte
searches. Parsers (`logfmt`, `json`, `pattern`, `regexp`) pull labels out of a line at query
time, and label filters then work on those extracted labels.

Evidence from the source:

- The index is the Prometheus TSDB index format, copied into Loki:
  `pkg/storage/stores/shipper/indexshipper/tsdb/index/index.go` starts with
  "Copyright 2017 The Prometheus Authors" and has `MagicIndex = 0xBAAAD700` (`:48`), the same
  magic as the Prometheus block index in [10-prometheus-tsdb.md](10-prometheus-tsdb.md). Loki
  changes what a series points to (`ChunkMeta` with KB and entry counts) and adds `FormatV3`
  paging and `FormatV4` (`:56`, `:59`).
- `TSDBIndex.GetChunkRefs` (`single_file_index.go:321`) runs `forPostings` (`:295`), which
  calls `PostingsForMatchers`. That is the same intersect-and-merge over sorted postings lists
  as in Prometheus.
- `LokiStore.SelectLogs` (`pkg/storage/store.go:531`) gets lazy chunk refs and returns
  `newLogBatchIterator(..., s.cfg.MaxChunkBatchSize, matchers, pipeline, ...)` (`:576`).
  Chunks are fetched and decoded a batch at a time (`batch.go:111`).
- Inside a block, `entryBufferedIterator.Next` (`memchunk.go:1819`) calls
  `e.pipeline.Process(e.currTs, e.currLine, ...)` for **every decompressed line** and drops it if
  `!matches`.
- A substring filter ends up as `bytes.Contains(line, substr)` (`pkg/logql/log/filter.go:425`).
  A regex filter is first passed through `RegexSimplifier.Simplify` (`:678`), which turns things
  like `|~ "foo|bar"` into OR-ed contains filters when it can, because `bytes.Contains` is much
  faster than Go's regexp engine.

```mermaid
sequenceDiagram
    participant U as User
    participant F as Query frontend
    participant Q as Querier
    participant I as TSDB index
    participant S as Object store
    U->>F: LogQL query, 4 h range
    F->>F: split by 1 h, shard factor from index stats
    F->>Q: one sub-query per split and shard
    Q->>I: PostingsForMatchers, then chunk refs
    I-->>Q: fingerprints plus ChunkMeta
    Q->>S: GET chunk objects in batches
    S-->>Q: compressed chunks
    Q->>Q: decompress blocks, bytes.Contains per line,<br/>parse only lines that pass
    Q-->>F: partial counts per step
    F-->>U: merged result plus stats
```

**Experiment: label selector versus line filter.** Every response carries a `stats` object. Here
are two queries that count the same error lines, run on both tenants (4 h range, default 1 h
splitting):

| query | tenant | totalBytesProcessed | totalLinesProcessed |
|---|---|---|---|
| `sum(count_over_time({env="prod", level="error"} [5m]))` | good | 3,241,040 | 11,731 |
| `sum(count_over_time({env="prod"} \|= "level=error" [5m]))` | good | 31,440,002 | 143,320 |
| `sum(count_over_time({env="prod", level="error"} [5m]))` | bad | 4,208,100 | 15,230 |
| `sum(count_over_time({env="prod"} \|= "level=error" [5m]))` | bad | 126,441,020 | 585,640 |

Same answer, but when `level` is a label the index picks the 3 error streams, and Loki reads
**9.7× fewer bytes** (good tenant). With a line filter, Loki must decompress and scan every line
of every prod stream. A filter that matches more or fewer lines does not change the cost:
`|= "status=503"` processed 31,448,282 bytes, almost exactly the same as `|= "level=error"`.

A log query with a parser:

```
sum by (path) (count_over_time({app="api"} |= "status=503" | logfmt | duration_ms > 100 [1h]))
  result: series=6   totalBytesProcessed=16,132,421   totalLinesProcessed=74,251
```

The line filter runs before `logfmt`, so only the 664 lines with `status=503` are parsed. You
should put the cheap filters first, and LogQL lets you do that.

A detail I could not fully explain: the per-component stats came back in two buckets
(`querier.store` and `ingester.store`), and both reported chunk downloads even after the
ingester's in-memory chunk count had gone to 0. The `ingester` bucket alone accounts for every
stored line once (for example 986 chunks and 39,991 lines for the 40,000 `api` lines in the bad
tenant). The `querier` bucket adds a partial second read. I use the summary totals, which
include both buckets, so they count some lines twice.

## 5. Query splitting and sharding

**The idea.** Grep only gets fast through parallelism. The **query frontend** cuts a query two
ways before sending it to queriers:

1. **By time.** `split_queries_by_interval` (default `1h`, `pkg/validation/limits.go:529`)
   turns a 24 h query into 24 sub-queries. They can run in parallel, and their results can be
   cached one hour at a time.
2. **By stream hash.** The `ShardMapper` rewrites a query into N copies that each see only the
   streams whose fingerprint has a given bit prefix, and then merges the partial results. N is
   chosen from index statistics, so that each shard reads about `tsdb_max_bytes_per_shard`
   (default 600 MB) of chunks.

Evidence from the source:

- `SplitByIntervalMiddleware` (`pkg/querier/queryrange/split_by_interval.go:78`) and `Do`
  (`:236`) build `intervals` and feed them to a fixed number of goroutines.
- `ShardAnnotation.Match` (`tsdb/index/shard.go:46`): "A shard only matches a fingerprint when
  they both start with the same prefix": `uint64(shard.Shard) == uint64(fp)>>(64-requiredBits)`.
  Shard counts must be powers of 2.
- `GuessShardFactor` (`tsdb/sharding/power.go:77`): `minShards := float64(bytes) / float64(maxBytesPerShard)`,
  rounded up to a power of 2, capped by `max_shards`. A factor of 1 is turned into 0 ("same as
  no sharding"). `DefaultTSDBMaxBytesPerShard = 600 << 20` (`:13`).
- Only some operations can be sharded, and the mapper rewrites them into mergeable forms
  (`pkg/logql/shardmapper.go`): `sum(x) -> sum(sum(x, shard=1) ++ sum(x, shard=2)...)` (`:251`),
  `avg(x) -> sum(x)/count(x), which is parallelizable` (`:286`), `count(x) -> sum(count(...)...)`
  (`:310`).

```mermaid
flowchart TD
    q["sum(count_over_time({env=prod} |= ... [5m]))<br/>range: 4 h"] --> split["split_queries_by_interval = 1h<br/>5 time ranges (unaligned edges)"]
    split --> s1["16:00-17:00"]
    split --> s2["17:00-18:00"]
    split --> s3["... 3 more"]
    s1 --> stats["index stats for this range:<br/>bytes of matching chunks"]
    stats --> f["GuessShardFactor: bytes / max_bytes_per_shard,<br/>round up to power of 2"]
    f --> sh0["shard 0_of_4: fingerprints 00..."]
    f --> sh1["shard 1_of_4: fingerprints 01..."]
    f --> sh2["shards 2 and 3"]
    sh0 --> merge["merge: sum of sums, per step"]
    sh1 --> merge
    sh2 --> merge
    s2 --> merge
    s3 --> merge
```

**Experiment: sharding kicks in.** My data is tiny (20 MB uncompressed per tenant), far under
the 600 MB per shard default. So every query showed `shards` equal to `splits` (5 and 5), which
means one unsharded query per split. I restarted Loki with `tsdb_max_bytes_per_shard: 2MB`.
The same metric query on the good tenant then reported **`shards=29`** across its 5 splits, and
the log query `{app="api"} |= "status=503"` reported `shards=13`. The lines processed stayed the
same (143,382 against 143,350). Sharding spreads the work, it doesn't reduce it.

**Experiment: splitting re-reads long chunks.** A split decompresses every chunk that
*overlaps* its hour. So a chunk that spans 3 hours is read by 3 or 4 splits. I ran
`sum(count_over_time({env="prod"} |= "status=503" [5m]))` with the default 1 h splitting, and
again after restarting with `-querier.split-queries-by-interval=0`. Both tenants hold exactly
120,000 lines:

| tenant | chunks | lines processed, 1 h splits | lines processed, no split |
|---|---|---|---|
| good (chunks about 1 h long) | 18 | 143,350 (1.19×) | 125,010 (1.04×) |
| bad (chunks about 3 h long) | 2,970 | 587,882 (**4.90×**) | 236,053 (1.97×) |

```mermaid
xychart-beta
    title "Lines decompressed per line stored, 4 h metric query"
    x-axis ["good, 1h splits", "good, no split", "bad, 1h splits", "bad, no split"]
    y-axis "lines processed / 120,000 lines stored" 0 --> 5
    bar [1.19, 1.04, 4.90, 1.97]
```

High cardinality hurts twice. Small streams fill chunks slowly, so the chunks span hours. Then
time splitting decompresses each of those chunks once per hour of overlap. The good tenant's
chunks were cut hourly by `sync_period`, which lines up with the split interval and keeps the
re-reading low. The 1.97× in the bad tenant's no-split run is probably the double read from
the two-bucket issue in section 4, which I could not explain.

## 6. Tempo: Parquet blocks, trace-ID bloom filters, dedicated columns, TraceQL

**The idea.** Tempo has two very different queries to serve. "Give me trace X" must be fast
over months of data. "Find traces where `http.status_code = 500` and the DB call took > 1 s" is
a scan. Tempo writes one Parquet file per block, with **one row per trace**. The spans are
nested inside the row as repeated groups (resource spans → scope spans → spans → attributes).
Rows are **sorted by trace ID**. Next to the Parquet file sit a sharded **bloom filter** over the
block's trace IDs, a tiny `index` file, and a small JSON `meta.json`. The blocklist (all `meta.json` files, polled
every 5 minutes) gives each block's time range.

- **By ID.** For each block whose time range fits, read `bloom-<shard>`. If the bloom says no,
  stop. If it says maybe, open the Parquet file, find the row group whose TraceID min/max
  contains the ID, use the page index to find the page, and read that one row.
- **By TraceQL.** Turn the query's conditions into **predicates on specific columns**, and
  let the Parquet iterators skip row groups, pages and dictionary entries that cannot match.
  Then evaluate the full expression on the surviving spans (a "second pass").

**Write path (Tempo 3.x).** Tempo 3 replaced ingesters with a **live-store**. In a distributed
setup, the distributor writes to Kafka, the **live-store** serves recent data, and a
**block-builder** writes the backend blocks. In single-binary mode, the distributor pushes
directly to the live-store, which cuts a WAL block every `max_block_duration` (30 s) or
`max_block_bytes` (50 MiB) (`modules/livestore/config.go:111`–`:112`). In this mode the
live-store also "flushes completed blocks in the background" to the backend
(`complete_block_lifecycle.go:60`–`:79`).

Evidence from the source (`tempodb/encoding/vparquet5`, the default encoding:
"The default is vParquet5", `tempodb/encoding/versioned.go:96`–`:100`):

- **The row.** `type Trace struct` (`schema.go:279`): `TraceID []byte`, `TraceIDText`,
  `StartTimeUnixNano`, `EndTimeUnixNano`, `DurationNano`, `RootServiceName`, `RootSpanName`,
  `ServiceStats`, `ResourceSpans []ResourceSpans` (column name `rs`). A `Span` (`:204`) has
  `SpanID`, `ParentSpanID`, `NestedSetLeft/Right` (for structural queries such as `>>`),
  `Name` (`snappy,dict`), `StartTimeUnixNano` and `DurationNano` (`delta`), `Attrs
  []Attribute`, and `DedicatedAttributes`.
- **Generic attributes** are key/value rows: `Attribute{Key (dict), Value []string,
  ValueInt, ValueDouble, ValueBool, ...}` (`:117`). A query on `span.customer.tier` has to read
  the `Key` column and the `Value` column, and line them up.
- **Dedicated columns** (`DedicatedAttributes`, `:129`) are spare typed slots, `String01` ...
  `String20` and `Int01` ... `Int05`. Each block's `meta.json` records which attribute lives in
  which slot. The defaults (`tempodb/backend/block_meta.go:151`) are `k8s.cluster.name`,
  `k8s.namespace.name`, `k8s.pod.name`, `k8s.container.name` (resource), and
  `http.request.method`, `http.response.status_code`, `url.path`, `url.route`,
  `server.address`, `server.port`, plus 4 legacy HTTP names (span). A query on a dedicated
  attribute reads one dictionary-encoded column.
- **Bloom.** `NewBloom(fp, shardSize, estimatedObjects)` (`tempodb/encoding/common/bloom.go:25`)
  estimates bits and hash functions for the target false-positive rate and then makes
  `ceil(m / (shardSize*8))` shards, each `bloom.New(shardSize*8, k)`. The defaults are
  `DefaultBloomFP = .01` and `DefaultBloomShardSizeBytes = 100 * 1024`
  (`common/config.go:12`–`:13`). A trace ID goes to shard
  `TokenForTraceID(traceID) % shardCount` (`:83`). A lookup reads one shard object, so it never
  needs the whole filter.
- **Find by ID.** `backendBlock.FindTraceByID` (`block_findtracebyid.go:104`):
  `checkBloom` (`:37`) → `checkIndex` (`:66`) → `openForSearch` → `findTraceByID` (`:155`),
  which uses `findRowGroupByStats` (`:256`, footer min/max of the TraceID column) and then
  `preloadPageIndexes` + `FindRowByColumnIndex` ("the page containing a value is found by binary
  search", `:276`). The separate `index` file (the last trace ID of each row group,
  `index.go:33`) is used only if the environment has `VPARQUET_INDEX=1`
  (`block_findtracebyid.go:33`, `:67`). Otherwise it is skipped.
- **TraceQL.** The engine compiles the query into a `FetchSpansRequest` with `Conditions`
  (`pkg/traceql/storage.go:87`) and a `SecondPass` closure that evaluates the full pipeline
  (`engine.go:132`). `backendBlock.Fetch` (`block_traceql.go:1130`) builds a tree of Parquet
  column iterators from the conditions. Each iterator carries a `Predicate` with `KeepValue` and
  `KeepRange` (`pkg/parquetquery/predicates.go:17`). `keepColumnChunk`
  (`predicate_pruning.go:43`) skips a whole column chunk using footer statistics, the column
  index, or the **dictionary**: "on a dictionary-encoded chunk the filter is evaluated once per
  dictionary entry, and rows match by their integer index" (`dict_pushdown.go`).

```mermaid
flowchart TD
    req["GET /api/v2/traces/ID"] --> bl["Blocklist from polled meta.json<br/>keep blocks whose time range fits"]
    bl --> shard["shard = TokenForTraceID(ID) mod bloomShards"]
    shard --> bloom["Read bloom-shard object<br/>100 KiB per shard by default"]
    bloom -- "no: 99% or more of absent IDs<br/>at the design load" --> skip["Skip block<br/>no Parquet read"]
    bloom -- "maybe" --> ftr["Open data.parquet: footer<br/>row group whose TraceID min/max covers ID"]
    ftr --> pidx["Column index of TraceID column<br/>binary search for the page"]
    pidx --> row["Offset index: seek to that row<br/>read every column for one row"]
    row --> comb["Combine partial traces from all blocks<br/>and from the live-store"]
```

**Experiment: one block on disk.** I pushed 3,000 traces (21,044 spans) as 30 OTLP/HTTP JSON
requests, 8,776,070 bytes of JSON in total. Each trace has a `frontend` root span, an `api`
child, and 2 to 8 `db` spans. About 40 seconds later the live-store had completed and flushed
one block:

```
tempo-data/blocks/single-tenant/f1e0baa0-.../data.parquet   1,439,440 B
                                           .../bloom-0         102,424 B
                                           .../index                42 B   {"rowGroups":["//vOTQSsvQ3lfP6g00DnRA=="]}
                                           .../meta.json           745 B   "format":"vParquet5","totalObjects":3000,"bloomShards":1,"footerSize":13831,...
```

That is **6.1× smaller than the OTLP JSON** it came from. pyarrow on `data.parquet`:

```
rows (traces): 3000  row groups: 1  leaf columns: 92  serialized footer: 13831 B
TraceID sorted ascending: True  first: 000ddeff95d5...  last: fffbce4d04ac...
trace 6513270e269e0d37f2a74de452e6b438 is row 1213: root=frontend GET /api/v1/orders duration=6.9ms
```

| column (largest first) | compressed bytes | share | codec / encodings |
|---|---|---|---|
| `rs.ss.Spans.SpanID` | 174,724 | 12.3% | none, DELTA_LENGTH_BYTE_ARRAY |
| `rs.ss.Spans.ParentSpanID` | 163,755 | 11.5% | none |
| `rs.ss.Spans.StartTimeUnixNano` | 94,446 | 6.6% | none, DELTA_BINARY_PACKED |
| `TraceIDText` | 91,077 | 6.4% | snappy |
| `rs.ss.Spans.DurationNano` | 81,838 | 5.8% | none, DELTA_BINARY_PACKED |
| `TraceID` | 48,276 | 3.4% | none |
| 35 generic `Attrs.*` columns | 343,120 | 24% | snappy, dictionary |
| 14 `DedicatedAttributes.*` columns | 125,913 | 9% | snappy, dictionary |

Random IDs don't compress, so Tempo doesn't try to compress them (codec `UNCOMPRESSED`). The
index file holds the *largest* trace ID of each row group (`//vO...` decodes to `fffbce4d...`,
the last row). Reading the row back showed the attributes split by name:

```
service=frontend resource.Dedicated={'String02': ['shop'], 'String03': ['frontend-7d9f-1']}
   span 'GET /api/v1/orders' Dedicated={'String01': ['GET'], 'String03': ['/api/v1/orders'], 'Int01': [404]}
                             generic Attrs=[('customer.tier', ['enterprise'])]
service=db ... span 'SELECT' Dedicated={}  generic Attrs=[('db.system', ['postgresql']), ('db.statement', [...])]
```

`k8s.namespace.name` went to resource `String02`, `url.route` to span `String03`, and
`http.response.status_code` to span `Int01`. `customer.tier` and `db.*` went to the generic
key/value columns. The block has only as many dedicated columns as are configured (14 leaf
columns, not 25). But the default columns that my spans never used still cost about 7.9 KB
each, mostly for null markers: 7 of them add up to about 56 KB, 44% of the dedicated bytes.

**Experiment: bloom filter hit and miss.** I restarted Tempo without the live-store's local
copy, so lookups had to go to the backend block. Then I ran `strace -e openat,read,pread64,close`
on the Tempo process during one lookup each:

```
MISS  GET /api/v2/traces/00000000000000000000000000000001   HTTP 200 0.004s
  bloom-0        opens=1   bytes_read~102424
HIT   GET /api/v2/traces/6513270e269e0d37f2a74de452e6b438   HTTP 200 0.024s
  bloom-0        opens=1   bytes_read~102424
  data.parquet   opens=124 bytes_read~1696798
```

A miss costs one small object read. A hit costs 124 range reads totalling 1,696,798 bytes,
exactly the `inspectedBytes` that Tempo reported in the response. That is *more* than the
1,439,440-byte file. With a single row group, the lookup apparently reads the footer, the page
indexes and the row's column pages, some of them more than once (my inference, I did not trace
which ranges). The `index` file was never opened, which matches the `VPARQUET_INDEX` gate in the
source. With 250 MB row groups in production (`cfg.RowGroupSizeBytes = 250_000_000`,
`common/config.go:38`), the page index is what keeps a hit from reading a whole row group.

The bloom here is far bigger than it needs to be. For 3,000 IDs at 1% false positives, the
standard formula gives m = 28,756 bits and k = 7, but the shard size sets a floor of
100 KiB = 819,200 bits. So the real false-positive rate is about 7×10⁻¹². One 100 KiB shard
reaches 1% at about 85,000 traces. I computed these numbers with the textbook formulas and did
not read the `bits-and-blooms` code.

**Experiment: TraceQL search and bytes read.** `GET /api/search?q=...` returns `metrics` with
`inspectedBytes`. I checked the result counts independently by reading the whole Parquet file
with pyarrow and counting in Python. All four that I checked matched exactly.

| TraceQL | traces | inspectedBytes (of 1,439,440) | pyarrow count |
|---|---|---|---|
| `{ duration > 200ms }` | 58 | 475,684 | 58 |
| `{ trace:id = "6513270e..." }` | 1 | 482,872 | |
| `{ resource.service.name = "db" } \| count() > 6` | 863 | 484,193 | 863 |
| `{ span.url.route = "/api/v1/cart" }` (dedicated) | 734 | 493,176 | |
| `{ span.http.response.status_code = 500 }` (dedicated int) | 105 | 499,225 | 105 |
| `{ span.customer.tier = "pro" }` (generic) | 1,058 | 536,413 | |
| `{ span.customer.tier = "enterprise" && status = error }` | 34 | 548,296 | 34 |
| `{ span.url.route = "/api/v1/cart" } >> { name = "SELECT" }` | 734 | 548,389 | |

Every search read about a third of the block. The roughly 475 KB floor is probably the columns
needed to build results for matching spans (TraceID, TraceIDText, span IDs, start times,
durations add up to about 490 KB in the table above). That is an inference from the column sizes,
not something I traced. Above the floor, a dedicated string column added about 17 KB, and a
generic attribute added about 60 KB (the `Key` and `Value` columns). I expect that with
production-sized blocks the floor grows with the number of *matching* rows, not with the block
size, so the share of the block that is read would be much smaller. I could not test that with
one small block.

## 7. Contrast: ClickHouse-style log tables

**The idea.** A ClickHouse log table stores each field as a column in a MergeTree part, sorted by
an `ORDER BY` key. The sparse primary index holds one entry per **granule** (8,192 rows by
default), so a filter on the leading key columns skips granules the way Loki's label index skips
streams. Unlike Loki, ClickHouse can add **data-skipping indexes** on any column. A
`tokenbf_v1` index keeps a bloom filter of the tokens in each granule, so `hasToken(body, 'x')`
can skip granules where x never appears. You pay for this with heavier ingest (sorting, merging,
building indexes) and with schema work. The column storage itself is the one described in
[11-columnar-analytics.md](11-columnar-analytics.md).

**Experiment: the same 120,000 lines.** I loaded the same generated lines (same seed, so the same
text) into two MergeTree tables `ORDER BY (app, level, ts)`, with `body String CODEC(ZSTD(1))`.
`logs_skip` adds `INDEX body_tokens body TYPE tokenbf_v1(32768, 3, 0) GRANULARITY 1`. Storage
after `OPTIMIZE FINAL`:

```
table       rows    parts  compressed  uncompressed  skip index
logs_plain  120000  1      3,873,305   22,362,626    0
logs_skip   120000  1      3,873,305   22,362,626    482,452
```

That is 3.87 MB against 4.97 MB for Loki with zstd. Sorting by `(app, level)` puts similar lines
next to each other, and ClickHouse compresses larger blocks (I did not isolate which factor
matters more). The token index costs another 12%. Queries, with ClickHouse's profile events:

| query | table | rows read | granules | compressed bytes read |
|---|---|---|---|---|
| `hasToken(body, '74aaed03...')` (one trace ID) | plain | 120,000 | 15 of 15 | 3,841,501 |
| same | skip | **8,192** | **1 of 15** | 745,808 |
| `body LIKE '%status=503%'` (2,007 rows match) | skip | 120,000 | 15 of 15 | 4,324,083 |
| `app='api' AND body LIKE '%status=503%'` | plain | 40,960 | 5 of 15 | 1,315,424 |
| `app='api' AND level='error'` (count only) | plain | 8,192 | 1 of 15 | 1,610 |

For comparison, Loki's `{env="prod"} |= "74aaed0336e9c4e7473194c5cb7811ec"` on the good tenant
processed **150,116 lines** (33.3 MB decompressed) to return 1 line.

```mermaid
xychart-beta
    title "Rows or lines scanned to find one trace ID among 120,000 log lines"
    x-axis ["Loki", "ClickHouse plain", "ClickHouse tokenbf"]
    y-axis "rows or lines scanned" 0 --> 160000
    bar [150116, 120000, 8192]
```

What this shows:

- **For rare tokens, skip indexes win by orders of magnitude.** Trace IDs and request IDs are
  the typical "needle" searches. ClickHouse read 1 granule out of 15. Loki has to grep everything
  under the selected labels.
- **For common tokens they cost extra.** `status=503` appears in every granule, so the bloom
  filter prunes nothing and reading it adds 482 KB. A skip index only helps if the value is
  rare per granule.
- **The sort key is ClickHouse's version of Loki's labels.** `app='api' AND level='error'` read
  1 granule and, because `count()` needs only the key columns, 1,610 bytes. Choosing
  `ORDER BY` is the same decision as choosing Loki labels, but high-cardinality columns in it do
  not create millions of tiny objects.
- **Loki's advantage is operational.** No schema, chunks are immutable blobs in a bucket, the
  index is a few hundred KB per day (340,647 bytes here for 2,976 streams and 2,988 chunks), and
  ingest is append plus compress.

## Things that make Loki and Tempo special

- **Index the metadata, not the data.** Loki's index is a Prometheus TSDB index with chunk refs
  in place of samples (same `0xBAAAD700` magic). Here it was 340 KB for 2,976 streams. All the
  cost moves to query time, where it is paid only when someone actually searches.
- **Labels are a performance contract.** Adding `user_id` as a label turned 6 streams into
  2,970, chunks from 440 KB to 3 KB, compression from 2.54× to 2.13×, and query re-reads under
  1 h splitting from 1.19× to 4.90×.
- **Chunks are cut by clock as much as by size.** `sync_period` cuts every stream once an hour
  (shifted by its fingerprint), so replicas produce identical, content-addressed chunks that are
  stored once. Here no chunk reached the 1.5 MB target.
- **Grep scales by splitting and sharding.** Time splits (1 h) and power-of-2 fingerprint shards
  sized from index statistics (600 MB per shard by default) turn one scan into many. The rewrite
  rules (`avg → sum/count`) make the partial results mergeable.
- **Tempo makes lookup by ID nearly free.** One row per trace, sorted by trace ID, and a sharded
  bloom filter per block. A miss read 102 KB of bloom and no Parquet at all.
- **Tempo makes search columnar.** TraceQL conditions become per-column predicates with
  statistics and dictionary pruning. Dedicated columns turn hot attributes into their own
  dictionary-encoded columns, so they are not part of a generic key/value pile. The block was
  6.1× smaller than the OTLP JSON, and searches read about a third of it.
- **ClickHouse is the counterpoint.** Full columns plus token bloom skip indexes found a trace
  ID by reading 8,192 rows where Loki read 150,116 lines. That is the trade: more work at ingest
  and more schema, against much less work at query time.

## Where to start reading

1. `loki/pkg/chunkenc/README.md` (the chunk layout), then `memchunk.go`: `Append` (`:866`),
   `cut` (`:960`), `writeTo` (`:616`), `SpaceFor` (`:802`), and the iterator that calls
   `pipeline.Process` (`:1819`). `unordered.go:397` for how a block is serialized.
2. `loki/pkg/ingester/instance.go:231` (`Push`), `stream.go:341` (`storeEntries`) and `:540`
   (`cutChunkForSynchronization`), `flush.go:523` (`shouldFlushChunk`), `wal.go:92`.
3. `loki/pkg/storage/stores/shipper/indexshipper/tsdb/index/index.go` side by side with
   Prometheus's `tsdb/index/index.go`. Then `index/chunk.go` (`ChunkMeta`) and `index/shard.go`.
4. `loki/pkg/logql/log/filter.go` (`contains` `:425`, `RegexSimplifier` `:659`),
   `pkg/logql/shardmapper.go`, `pkg/querier/queryrange/split_by_interval.go` and
   `shard_resolver.go`.
5. `tempo/tempodb/encoding/vparquet5/schema.go` (the whole row type from `:117` to `:295`), then
   `block_findtracebyid.go` and `tempodb/encoding/common/bloom.go`.
6. `tempo/pkg/traceql/engine.go` (`SecondPass`, `:132`), `vparquet5/block_traceql.go:1130`
   (`Fetch`), `pkg/parquetquery/predicate_pruning.go` and `dict_pushdown.go`.
7. `tempo/modules/livestore/config.go` and `complete_block_lifecycle.go` for the Tempo 3 write
   path without Kafka.
8. Try it:
   ```bash
   gh release download v3.7.9 -R grafana/loki -p loki-linux-amd64.zip && unzip loki-linux-amd64.zip
   ./loki-linux-amd64 -config.file=loki.yaml          # filesystem storage, tsdb schema v13
   curl -XPOST localhost:3100/loki/api/v1/push -H 'Content-Type: application/json' \
     -d '{"streams":[{"stream":{"app":"api"},"values":[["'$(date +%s%N)'","hello status=503"]]}]}'
   curl -XPOST localhost:3100/flush && find /tmp/loki/chunks -type f
   curl -G localhost:3100/loki/api/v1/query_range --data-urlencode 'query={app="api"} |= "503"' \
     | jq .data.stats.summary
   gh release download v3.1.1 -R grafana/tempo -p 'tempo_3.1.1_linux_amd64.tar.gz'
   curl -XPOST localhost:4318/v1/traces -H 'Content-Type: application/json' -d @spans.json
   python -c 'import pyarrow.parquet as pq; print(pq.ParquetFile("data.parquet").metadata)'
   curl -G localhost:3200/api/search --data-urlencode 'q={ span.http.response.status_code = 500 }'
   ```

---

[← 25. Copy-on-write filesystems](25-cow-filesystems.md) · [Index](README.md) · [27. CRDTs →](27-crdts.md)

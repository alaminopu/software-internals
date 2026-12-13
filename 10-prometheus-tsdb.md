# Prometheus TSDB: a time-series database built for append-only metrics

Source read: `prometheus/prometheus` at `4a933f8` (2026-11-03), a blobless sparse checkout
of `tsdb/` and `model/labels/`.
Experiments: the prebuilt **Prometheus 3.15.1** release (`prometheus` and `promtool`,
linux-amd64). I backfilled synthetic OpenMetrics data with
`promtool tsdb create-blocks-from openmetrics`, let Prometheus scrape itself every second
for about 3 minutes, ran Prometheus on copies of the backfilled blocks to watch compaction
and retention, and wrote a small Python script that copies the XOR encoder from
`tsdb/chunkenc/xor.go` and prints the bits it writes.

## What it is

Prometheus collects **metrics**: numbers such as "requests served", "memory used" or
"queue length", read from every target every 15 seconds or so. Each metric with a
particular set of labels is a **series**, for example
`http_requests_total{job="api", code="500", instance="h3"}`, and each reading is a
**sample**: a millisecond timestamp and a 64-bit float.

That workload is very unlike a normal database:

- Writes are almost all **appends at "now"**, for hundreds of thousands to millions of
  series at once.
- Old data is never updated. It is only read, and after the retention period it is
  deleted all at once.
- Queries choose series **by label** (`{job="x", code=~"5.."}`) and then read a time range.
- Consecutive samples of a series look alike: timestamps are evenly spaced and values
  change slowly.

The TSDB (`tsdb/`) is designed around these facts. Recent data lives in memory in the
**head**, protected by a write-ahead log. Every 2 hours, a time slice of the head is
written out as an immutable **block** directory. Blocks are merged into bigger blocks
over time and deleted as whole directories when they age out. Inside every chunk, samples
are packed with **Gorilla** compression (from a 2015 Facebook paper), so a steady series
costs well under one byte per sample instead of 16.

Analogy: a ship's logbook. You write today's page in pencil (the head) and keep a carbon
copy (the WAL) in case the page is lost. Every few hours the page is inked and filed in a
binder (a block). Small binders are merged into bigger ones, and the oldest are thrown out
whole.

```mermaid
flowchart TD
    scrape["Scrape / remote write<br/>(series labels, t, v)"] --> app["Appender.Commit()"]
    app --> wal[("wal/<br/>write-ahead log<br/>128 MiB segments")]
    app --> head["Head block (memory)<br/>memSeries: one open chunk each<br/>+ MemPostings index"]
    app -. "out-of-order samples" .-> wbl[("wbl/<br/>write-behind log")]
    head -- "full chunks" --> mm[("chunks_head/<br/>mmapped head chunks")]
    head -- "head spans more than 1.5 x 2h" --> compact["Compact head range<br/>into a block"]
    compact --> blk[("Block dir, 2h<br/>chunks/ index meta.json tombstones")]
    blk -- "3 blocks fill a 6h range" --> big[("Bigger block<br/>6h, 18h, ...")]
    big -- "older than retention" --> del["Whole directory deleted"]
    blk -- "older than retention" --> del
```

## 1. The head: memory, a WAL, and mmapped chunks

The head is the only writable part of the database. It holds every active series as a
`memSeries`: its labels, a list of chunks, and the encoder ("appender") for the chunk
that is open now. Series are kept in `stripeSeries`, a hash map split into
`DefaultStripeSize = 1 << 14` stripes, each with its own lock, so that concurrent appends
seldom wait on each other (`tsdb/head.go:122`, `:2540`). The head also keeps an
in-memory inverted index, `postings *index.MemPostings` (`head.go:135`, see section 5).

**Write path.** `Commit()` writes the batch to the WAL *first* and only then changes
memory (`tsdb/head_append.go:1772`):

```go
if err := a.log(); err != nil {
    _ = a.Rollback() // Most likely the same error will happen again.
    return fmt.Errorf("write to WAL: %w", err)
}
```

The WAL (`tsdb/wlog/wlog.go`) is a directory of numbered segment files,
`DefaultSegmentSize = 128 * 1024 * 1024`, written in `pageSize = 32 * 1024` pages
(`wlog.go:41-42`). A record that crosses a page boundary is split into
`recFirst / recMiddle / recLast` fragments (`wlog.go:624-627`). The record types are
`Series = 1`, `Samples = 2`, `Tombstones = 3`, `Exemplars = 4`, `MmapMarkers = 5`, plus
histogram and metadata types (`tsdb/record/record.go:42-50`). A series' labels are
written once in a `Series` record, and later `Samples` records only refer to its numeric
ID.

**Out-of-order samples.** If `OutOfOrderTimeWindow` is set (`tsdb/db.go:201`), samples
older than the head's current time are accepted into separate out-of-order chunks.
They are logged to a second log, the **WBL** (write-behind log, directory `wbl`,
`wlog.go:44`), after the in-order commit (`h.wbl.Log(acc.oooRecords...)`,
`head_append.go:1858`).

**Chunks are cut by count and by time.** A chunk targets
`DefaultSamplesPerChunk = 120` samples (`head.go:266`). When a chunk reaches a quarter
of that, `appendPreprocessor` predicts an end time so the remaining samples of the 2h
range spread evenly over the chunks. It cuts early at `samplesPerChunk*2` if the
rate went up, and always at the 2h range boundary (`head_append.go:2087-2096`).

**Full chunks leave the heap.** When a new chunk is cut, the old one stays in a linked
list on the heap. Later, the DB's background loop calls `db.head.mmapHeadChunks()`
("We attempt mmapping of head chunks regularly", `db.go:1319`). For each series,
`mmapChunks` then writes "all but first chunk on s.headChunks list" to `chunks_head/`
and keeps only a file reference (`head_append.go:2271-2300`). The file
starts with `MagicHeadChunks = 0x0130BC91` and is at most 128 MiB
(`tsdb/chunks/head_chunks.go:42`, `:59`). The kernel pages that data in when a query
reads it. So the Go heap holds only one open chunk per series, which is usually under 1 KiB (my inference: 120 random samples come to about 980 bytes in section 2).

```mermaid
sequenceDiagram
    participant S as Scrape loop
    participant A as headAppender
    participant W as wal/ segment
    participant M as memSeries
    participant D as chunks_head/ (mmap)
    S->>A: Append(ref, t, v) for each sample
    S->>A: Commit()
    A->>W: log(): Series + Samples records
    W-->>A: ok (or Rollback on error)
    A->>M: append to open chunk (XOR encoder)
    alt chunk full or 2h boundary
        M->>M: cutNewHeadChunk()
    end
    Note over M,D: later, background loop
    M->>D: mmapHeadChunks(): write old chunks, keep file refs
    Note over A,M: out-of-order samples go to an OOO chunk<br/>and are logged to wbl/ instead
```

### Experiment: Prometheus scraping itself

I started Prometheus 3.15.1 with `scrape_interval: 1s` on its own `/metrics`. To see a
block appear within a few minutes instead of hours, I used the hidden flags
`--storage.tsdb.min-block-duration=1m --storage.tsdb.max-block-duration=1m`, so the
"2h" in this section became 1 minute.

After about 56 s: 681 series, 34,004 samples appended, 1,362 head chunks, nothing
mmapped yet, and a single `wal/00000000` of 189,760 bytes. At 17:29:27 the first minute
boundary had passed: `prometheus_tsdb_mmap_chunks_total` = 681 (one finished chunk per
series), and `chunks_head/000001` had appeared.

The samples' timestamps were exactly 1.000 s apart (`up[10s]` returned `...969.803`,
`...970.803`, ...). The timestamp encoder in section 2 depends on that regularity.

At the moment I measured it, the WAL was 634,538 bytes (3 segments) for 111,421 appended
samples, so **about 5.7 bytes per sample in the WAL**. That count includes the `Series`
records. I did not check whether this binary compresses WAL records. The library default
is `WALCompression: compression.None` (`db.go:92`), but the server may set its own default.

## 2. Gorilla XOR chunks: delta-of-delta timestamps, XOR values

`tsdb/chunkenc/xor.go` is the float chunk encoding. The file says it was "largely
written by Damian Gryski as part of https://github.com/dgryski/go-tsz". The chunk is a
bit stream: a 2-byte big-endian sample count, then the samples.

**Timestamps** (`xorAppender.Append`, `xor.go:161`):

- Sample 0: the full timestamp as a varint.
- Sample 1: the delta `t1 - t0` as a uvarint.
- Sample 2 and later: the **delta of the delta** (`dod`), in buckets
  (`xor.go:194-209`):

| dod | bits written |
|---|---|
| 0 | `0` (1 bit) |
| fits in 14 bits | `10` + 14 bits |
| fits in 17 bits | `110` + 17 bits |
| fits in 20 bits | `1110` + 20 bits |
| anything else | `1111` + 64 bits |

The source explains why these buckets are bigger than in the paper: "Gorilla has a max
resolution of seconds, Prometheus milliseconds. Thus we use higher value range steps with
larger bit size." It also has a TODO: "This seems to needlessly jump to large bit sizes
even for very small deviations from zero."

**Values** (`xorWrite`, `xor.go:466`): XOR the new float's 64 bits with the previous
value's bits.

- XOR is 0 (same value): write `0`.
- Otherwise write `1`, then:
    - `0` + the meaningful bits, if they fit in the previous window of leading and trailing
      zeros (reuse the window), or
    - `1` + 5 bits for the number of leading zeros + 6 bits for the length + the meaningful
      bits (a new window).

```mermaid
flowchart TD
    s["Next sample (t, v)"] --> dd{"dod = (t - t1) - (t1 - t2)"}
    dd -- "0" --> t0["write 0<br/>1 bit"]
    dd -- "small" --> t14["write 10 + 14 bits"]
    dd -- "larger" --> t17["110 + 17 / 1110 + 20 / 1111 + 64"]
    t0 --> x{"x = bits(v) XOR bits(prev)"}
    t14 --> x
    t17 --> x
    x -- "x == 0" --> v0["write 0<br/>1 bit"]
    x -- "fits previous<br/>leading/trailing window" --> v10["write 10 + meaningful bits"]
    x -- "new window" --> v11["write 11 + 5b leading + 6b length<br/>+ meaningful bits"]
```

### Experiment: the bits for steady and noisy series

My script (`xorbits.py`, a Python copy of `Append` and `xorWrite`) encodes 120 samples
every 15 s. Its output, first samples:

```
== constant 1.0: 120 samples, 365 bits = 0.38 bytes/sample
  t=1793491200000 v=1.0  112 bits  varint t (48) + raw float (64)
  t=1793491215000 v=1.0   17 bits  uvarint delta=15000 | xor=0 '0'
  t=1793491230000 v=1.0    2 bits  dod=0 '0' | xor=0 '0'
== counter +15 each scrape: 120 samples, 1860 bits = 1.94 bytes/sample
  t=1793491230000 v=45.0  22 bits  dod=0 '0' | '11' lead=9 trail=47, 8 sig bits  xor=0078800000000000
  t=1793491245000 v=60.0  11 bits  dod=0 '0' | '10' reuse window, 8 sig bits  xor=0008800000000000
== noisy gauge uniform(0,100) 6 dp: 120 samples, 7834 bits = 8.16 bytes/sample
  t=1793491230000 v=37.470302  66 bits  dod=0 '0' | '11' lead=11 trail=1, 52 sig bits
== constant 1.0, timestamps jittered +-5ms: 120 samples, 2060 bits = 2.15 bytes/sample
  t=1793491230002 v=1.0   17 bits  dod=-8 '10'+14b | xor=0 '0'
```

What the output shows:

- A **steady** sample costs **2 bits**: one for "same interval", one for "same value".
- A counter that goes up by the same amount still pays 10-22 bits for its value. Its
  *difference* is constant, but the XOR of two floats is not, because the bit patterns of
  45.0 and 60.0 differ in about 8 mantissa bits. The XOR encoder saves leading and trailing
  zeros. It does not compute arithmetic deltas.
- **Random** values cost about 66 bits each: nothing is saved, plus a few bits of
  overhead.
- **±5 ms of timestamp jitter** makes a constant series 5.7 times larger (0.38 → 2.15
  B/sample), because every `dod` now needs the 16-bit bucket. That is the reason the
  regular timestamps seen in section 1 matter.

Cross-check against the real files: the constant chunks in section 3 measure exactly 54
bytes each. My script gives 365 bits = 46 bytes + 2-byte count = 48 bytes. The on-disk
framing adds a 1-byte uvarint length, a 1-byte encoding and a 4-byte CRC: 48 + 6 = 54.

On `main` there is also a newer `XOR2Chunk` (`chunkenc/xor2.go`) with combined control
bits for timestamp and value ("`0` → dod=0 AND value unchanged (1 bit)") and dod buckets
that end on byte boundaries. It is optional. `DefaultOptions()` still sets
`FloatChunkEncoding: chunkenc.EncXOR` (`db.go:101`).

## 3. Blocks: 2-hour immutable directories

`DefaultBlockDuration = int64(2 * time.Hour / time.Millisecond)` (`db.go:57`). When the
head spans more than 1.5 block lengths, `compactable()` returns true
(`h.MaxTime()-h.MinTime() > h.chunkRange.Load()/2*3`, `head.go:2276-2281`). The oldest
aligned 2h range is then written out as a block, and the head drops it ("Head GC").
The extra half block leaves time for late samples to arrive.

A block is a directory named by a ULID (sortable by creation time):

| File | Content | Measured (one 2h block of the "mixed" data: 144 series, 69,120 samples) |
|---|---|---|
| `chunks/000001` | Chunks of every series, back to back. Segments up to 512 MiB (`DefaultChunkSegmentSize`, `chunks/chunks.go:303`). Magic `85bd40dd`. | 135,925 bytes |
| `index` | Symbols, series, label indexes, postings, offset tables, TOC. Magic `baaad700`, version byte 2. | 10,530 bytes |
| `meta.json` | ULID, minTime, maxTime, stats, compaction level and sources | 302 bytes |
| `tombstones` | Deleted time ranges per series. An empty one is magic `0130ba30` + version + CRC. | 9 bytes |

In `chunks/000001`, the first chunk starts with bytes `df01 01 0078`: uvarint length 223,
encoding 1 (XOR), and a sample count of 0x78 = 120.

`meta.json` as written by the backfill:

```json
{ "ulid": "01M6H791ETSRYJ6XYQZBBZTN9T",
  "minTime": 1793491200000, "maxTime": 1793498385001,
  "stats": { "numSamples": 69120, "numFloatSamples": 69120,
             "numSeries": 144, "numChunks": 576 },
  "compaction": { "level": 1, "sources": ["01M6H791ETSRYJ6XYQZBBZTN9T"] },
  "version": 1 }
```

576 chunks / 144 series = 4 chunks per series per 2h. At 15 s that is 480 samples, so
exactly 120 samples per chunk, as section 1 predicts. `maxTime` is exclusive: the last
sample is at 01:59:45, and the time is stored as last + 1 ms.

### Experiment: bytes per sample

I generated 12 hours of samples every 15 s, with 48 series per data set (job × 4 codes ×
12 instances; 144 series for "mixed"), and backfilled each set. Each backfill took
0.55-1.5 s and used about 130 MB RSS, and made six 2h blocks. Bytes per sample:

| Data | Samples | `chunks/` bytes | B/sample (chunks) | B/sample (chunks + index) |
|---|---|---|---|---|
| constant `1` | 138,240 | 62,256 | **0.45** | 0.62 |
| counter, +15 every scrape | 138,240 | 282,384 | **2.04** | 2.21 |
| counter, random +0..30 (mixed) | 414,720 | 812,718 | **1.96** | 2.11 |
| random gauge, 6 decimals | 138,240 | 1,104,470 | **7.99** | 8.16 |
| Prometheus self-scrape, 1-minute block | 33,323 | 35,174 | **1.06** | 3.66 |
| raw (int64 t + float64 v) | | | 16 | |

```mermaid
xychart-beta
    title "Measured bytes per sample in block chunks"
    x-axis ["constant", "self-scrape", "random counter", "+15 counter", "random gauge", "raw 16B"]
    y-axis "bytes per sample" 0 --> 16
    bar [0.45, 1.06, 1.96, 2.04, 7.99, 16]
```

Real metrics are mostly constant gauges and slow counters. The self-scrape came to
1.06 B/sample, even though its 1-minute chunks held only about 49 samples
(33,323 / 681), so the fixed per-chunk cost counted for more. In that small block the
**index (86,668 bytes) was 2.5 times larger than the chunks**. With 2h blocks and
120-sample chunks, the index cost is shared by far more samples (an inference; I did
not run a 2h self-scrape).

## 4. Compaction: 2h → 6h → 18h ...

Blocks are immutable, so "compaction" means writing a *new* block from several old ones
and deleting the old ones. The block sizes form a series:
`rngs = ExponentialBlockRanges(opts.MinBlockDuration, 10, 3)` (`db.go:995`) gives
2h, 6h, 18h, 54h, ... The upper limit is `MaxBlockDuration`. The server sets that option
in `cmd/prometheus`, which I did not check out.

The planner (`LeveledCompactor.planClass`, `compact.go:350`) works in this order:

1. Overlapping blocks first (`selectOverlappingDirs`), for example after a backfill or
   out-of-order data.
2. Otherwise **skip the newest block**: "This gives users a window of a full block size to
   piece-wise backup new data" (`dms = dms[:len(dms)-1]`, `compact.go:373`).
3. Pick a group that fills a whole range, aligned to the epoch
   (`maxt-mint == iv || maxt <= highTime`, `compact.go:431`).
4. Otherwise rewrite a large block that has more than 5% tombstones (`compact.go:393`).

```mermaid
stateDiagram-v2
    [*] --> HeadChunk: samples appended
    HeadChunk --> MmappedChunk: chunk cut<br/>(120 samples or range end)
    MmappedChunk --> Level1Block: head spans more than 1.5 x 2h<br/>write 2h block, head GC
    Level1Block --> Level2Block: 3 blocks fill a 6h range
    Level2Block --> Level3Block: 3 blocks fill an 18h range
    Level1Block --> Deleted: beyond retention
    Level2Block --> Deleted: beyond retention
    Level3Block --> Deleted: beyond retention
    Deleted --> [*]
```

### Experiment: watching a compaction

I started Prometheus (empty scrape config, default 15d retention) on a copy of the six
2h "mixed" blocks. About a minute later:

```
msg="compact blocks" count=3 mint=1793491200000 maxt=1793512785001
  ulid=01M6H7GFCCPEFB3WABA0328G8D sources="[01M6H791ET... 01M6H791M9... 01M6H791TF...]" duration=29.692082ms
msg="Deleting obsolete block" block=01M6H791ETSRYJ6XYQZBBZTN9T   (x3)
```

`promtool tsdb list` afterwards:

```
01M6H7GFCCPEFB3WABA0328G8D  2026-11-01 00:00  2026-11-01 05:59:45  5h59m45s  207360  1728  144  417KiB
01M6H7921AP66VV1SR8ZDKA371  2026-11-01 06:00  2026-11-01 07:59:45  1h59m45s   69120   576  144  141KiB
01M6H7927Y2TP0FVCB6XEGZW18  2026-11-01 08:00  2026-11-01 09:59:45  1h59m45s   69120   576  144  144KiB
01M6H792GXCTDGWPWWE1TCX4A7  2026-11-01 10:00  2026-11-01 11:59:45  1h59m45s   69120   576  144  142KiB
```

- Only 00:00-06:00 was compacted. 10:00-12:00 is the newest block, so the planner skips
  it. The 06:00-10:00 blocks do not fill a 6h range without it.
- The new block has `level: 2` with 3 sources.
- **The chunks were copied, not re-encoded.** The three source `chunks/` files summed to
  407,480 bytes. The new one is 407,464, exactly 16 bytes smaller: two fewer 8-byte
  segment headers. 1,728 = 3 × 576 chunks.
- **The index got smaller.** It went from 31,590 bytes in three indexes to 19,758 in one,
  because symbols and series are stored once instead of three times.

The self-scrape in section 1 compacted the head in the same way. At 17:29:42 it wrote
block `01M6H7BAMR...` (17:28:11-17:29:00, 681 series, 33,323 samples) in 20 ms, then
"Head GC". A second block followed at 17:30:31.

On disk, the WAL is truncated after a head compaction: `truncateWAL` starts a new segment
(`head.go:1747`) and checkpoints the first two-thirds of the older segments
(`last = first + (last-first)*2/3`, `:1758`). In my run there were only 3 segments, so
that formula did not reach any segment yet: `prometheus_tsdb_wal_truncations_total` stayed 0
and the three segment files remained.

## 5. The inverted index and postings lists

Inside a block's `index`, series are sorted by their labels, and "the ID for a series is
the `offset/16`" of its entry, so "a sorted list of series IDs implies a lexicographically
sorted list of series label sets" (`tsdb/docs/format/index.md:68`). For every label pair
such as `code="500"` there is a **postings list**: the sorted IDs of all series that have
that label pair, 4 bytes each (`index.md:164`). The head has the same structure in memory:
`MemPostings.m map[string]map[string][]storage.SeriesRef`, label name → value → IDs
(`index/postings.go:60`).

`PostingsForMatchers` (`tsdb/querier.go:276`) turns a selector into set operations on
those lists:

- `l="v"`: the list for that pair (`ix.Postings`).
- `l=~"a|b"`: a regex that is just a set of literal strings uses the lists for those values
  directly (`m.SetMatches()`, `querier.go:434`).
- Any other regex, such as `code=~"5.."`: scan the *values* of label `code` and merge the
  lists of the values that match (`PostingsForLabelMatching`).
- `!=` and `!~`: computed as lists to *subtract*. Matchers are sorted so that the
  intersecting ones come first (`querier.go:323`).
- Result: `index.Intersect(its...)`, then `index.Without(it, n)` for each negative
  matcher (`querier.go:415-418`).

Because every list is sorted, the intersection is a merge walk. `intersectPostings.Next`
advances the first list, then calls `Seek(target)` on the others until all of them agree
on one ID (`index/postings.go:615-680`). It never builds a hash set.

```mermaid
flowchart TD
    q["{job=x, code=~5..}"] --> m1["job=x<br/>postings: 48 IDs"]
    q --> vals["label values of code:<br/>200, 404, 500, 503"]
    vals -- "regex 5.. matches" --> p500["code=500<br/>36 IDs"]
    vals -- "regex 5.. matches" --> p503["code=503<br/>36 IDs"]
    p500 --> merge["Merge (sorted union)<br/>72 IDs"]
    p503 --> merge
    m1 --> inter["Intersect: Next / Seek<br/>on sorted lists"]
    merge --> inter
    inter --> res["24 series IDs"]
    res --> chunks["Read series entry → chunk refs<br/>→ only chunks overlapping [mint, maxt]"]
```

### Experiment: the index of the "mixed" block

`promtool tsdb analyze` on one block:

```
Total Series: 144
Label names: 4
Postings (unique label pairs): 20
Postings entries (total label pairs): 576
Most common label pairs:
144 __name__=http_requests_total
48 job=y   48 job=x   48 job=z
36 code=500   36 code=503   36 code=200   36 code=404
12 instance=h11 ...
```

So `{job="x",code=~"5.."}` is 48 ∩ (36 ∪ 36) = 48 ∩ 72. I checked it with
`promtool tsdb dump --match='{job="x",code=~"5.."}'` at one timestamp: **24 lines**, the 12
instances × codes 500 and 503. Only those 24 series' chunks are read. The other 120 series
are excluded using the postings lists alone.

## 6. Retention: deleting whole blocks

Retention works on blocks, not on samples. `deletableBlocks` (`db.go:2255`) sorts blocks
from newest to oldest, then joins three sets:

- blocks already marked `Compaction.Deletable` (the sources of a finished compaction),
- `BeyondTimeRetention` (`db.go:2290`): every block whose maxTime is at least the
  retention period older than **the newest block's maxTime**,
  `blocks[0].Meta().MaxTime-block.Meta().MaxTime >= retentionDuration` (`:2301`).
  The newest block's time is the reference, not the wall clock.
- `BeyondSizeRetention` (`db.go:2314`): starting from the newest block, add up block sizes,
  beginning with `db.Head().Size()` (WAL and head chunks count too, `:2341`). Once the
  total passes `MaxBytes`, that block and every older one are deleted. `MaxPercentage`
  (a percentage of the filesystem) takes precedence over `MaxBytes` if set (`db.go:141`).

The default is `RetentionDuration: 15 days` (`db.go:87`). In 3.15.1, `--help` marks the
`--storage.tsdb.retention.*` flags as deprecated in favour of the config file.

Deleting data inside a block (the admin delete API, `Block.Delete`, `block.go:615`)
does not rewrite the block. It adds intervals to `tombstones`, queries skip them, and
compaction later rewrites the block (the 5% rule in section 4).

```mermaid
flowchart TD
    newest["Newest block<br/>10:00-12:00, maxT = 11:59:45"] --> b5["08:00-10:00<br/>2h older → keep"]
    b5 --> b4["06:00-08:00<br/>4h older → keep"]
    b4 --> b3["04:00-06:00<br/>6h older, at least 5h → DELETE"]
    b3 --> b2["02:00-04:00 → DELETE<br/>(everything after the first match)"]
    b2 --> b1["00:00-02:00 → DELETE"]
```

### Experiment: 5h retention on 12h of old data

I started a second Prometheus on another copy of the six blocks with
`--storage.tsdb.retention.time=5h`. At startup:

```
msg="Deleting obsolete block" block=01M6H791ETSRYJ6XYQZBBZTN9T
msg="Deleting obsolete block" block=01M6H791TFMMKH9Z88SSCTV5DJ
msg="Deleting obsolete block" block=01M6H791M93T4TAYRTW6JQ3GZA
msg="TSDB retention updated" duration=5h size=0B percentage=0
```

The three newest blocks (06:00-12:00, so 6h of data) stayed. Two results confirm the code:

- **Granularity is one block.** 6h were kept with a 5h setting, because the 06:00-08:00
  block is only 4h older than the newest one.
- **Retention is relative to the newest block.** The data was from 2026-11-01, more than
  2.5 days before the run. If the cutoff were "now − 5h", all six blocks would have been
  deleted.

## Things that make the Prometheus TSDB special

- **The data layout follows the workload.** Appends go only to memory and the WAL. Disk
  holds immutable blocks that only need `mmap` to read. Old data is deleted with a
  directory removal. There is no B-tree, no in-place update, no vacuum.
- **Compression fits typical metrics.** A sample with the same interval and value costs
  2 bits. Measured: 0.45 B/sample for constant series, about 2 B for counters, about 1 B for
  Prometheus' own metrics, against 16 raw. It gives almost nothing for random floats
  (about 8 B) and is sensitive to timestamp jitter.
- **Search-engine indexing for labels.** Selectors become sorted postings-list
  intersections, the same method full-text search engines use, with series IDs that
  are byte offsets in the index file.
- **Most decisions are per block.** Retention deletes blocks, compaction merges blocks
  (chunks copied, not re-encoded), and backups can copy block directories.
- **The heap stays small.** Full chunks are mmapped from `chunks_head/`, so the Go heap
  has only one open chunk per series.

## Where to start reading

1. `tsdb/docs/format/*.md`: on-disk formats for index, chunks, head chunks, WAL and
   tombstones, with diagrams. Read these before the code.
2. `tsdb/chunkenc/xor.go`: `Append` (`:161`) and `xorWrite` (`:466`); about 570 lines
   for the whole Gorilla encoder and decoder. `bstream.go` is the bit writer.
3. `tsdb/head_append.go`: `Commit` (`:1772`), `appendPreprocessor` (`:2041`),
   `cutNewHeadChunk` (`:2194`), `mmapChunks` (`:2272`).
4. `tsdb/querier.go`: `PostingsForMatchers` (`:276`); `tsdb/index/postings.go`:
   `Intersect`, `Merge`, `Without`.
5. `tsdb/compact.go`: `planClass` and `selectDirs`; `tsdb/db.go`: `deletableBlocks`,
   `BeyondTimeRetention`, `BeyondSizeRetention`.
6. Try it:
   - `promtool tsdb create-blocks-from openmetrics data.om out/` (end the file with `# EOF`)
   - `promtool tsdb list -r out/`
   - `promtool tsdb analyze out/ <ULID>`
   - `promtool tsdb dump --match='{job="x"}' out/`
   - `xxd -l 16 out/<ULID>/chunks/000001` (look for the magic `85bd40dd`, then the first
     chunk's length, encoding and sample count)

---

[← 09. Go runtime](09-go-runtime.md) · [Index](README.md) · [11. Columnar analytics →](11-columnar-analytics.md)

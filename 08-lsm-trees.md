# LSM trees: LevelDB and RocksDB

Source read: `google/leveldb` at `bb74ef7` (2026-10-08), the main source. `facebook/rocksdb` at
`75e965d` (2026-11-02), a sparse checkout of `db/`, `table/` and `include/`, for the extensions.
Experiments: Python 3 with `plyvel-ci 1.5.1` (bundles **LevelDB 1.23**) and `rocksdict 0.3.29`
(bundles RocksDB) from pip, plus `rocksdb-tools 7.8.3` (apt). Keys are `key%012d` (15 bytes),
values are 100 random bytes, compression is off. Line numbers refer to the clones above.

## What it is

An **LSM tree** (log-structured merge tree) is a way to store sorted key-value data on disk that
turns every write into a **sequential append**. It never updates a file in place:

- New writes go into a sorted table **in memory** and are also appended to a log on disk.
- When the in-memory table is full, it is written out as an **immutable sorted file** (an SSTable).
- Background **compaction** merges these files into bigger sorted files, throwing away
  overwritten and deleted keys.

A B-tree (SQLite, see [`02-sqlite.md`](02-sqlite.md)) keeps one sorted structure and edits pages in place.
An LSM tree keeps many sorted files and merges them later. Writes become cheap. Reads get
harder, because a key can be in any of several places.

Analogy: a librarian with a "new arrivals" cart. New books go on the cart in order. When the
cart is full, it becomes a shelf. Once in a while, shelves are merged into bigger, fully sorted
bookcases. To find a book you check the cart first, then the newest shelves, then the bookcases.

**LevelDB** (Google, 2011, by Jeff Dean and Sanjay Ghemawat) is a small, readable LSM library.
**RocksDB** (Meta) is a fork that adds many features. It is the storage engine inside MyRocks,
CockroachDB (before Pebble), TiKV, Kafka Streams and many more.

```mermaid
flowchart TD
    put["Put(key, value)"] --> wal["1. Append to the log (WAL)<br/>sequential, on disk"]
    wal --> mem["2. Insert into the memtable<br/>sorted skiplist, in RAM"]
    mem -- "memtable full (4 MB)" --> imm["Immutable memtable<br/>(read-only, waiting)"]
    imm -- "background flush" --> l0["Level 0 SSTables<br/>(may overlap each other)"]
    l0 -- "compaction" --> l1["Level 1: 10 MB<br/>sorted, no overlaps"]
    l1 -- "compaction" --> l2["Level 2: 100 MB"]
    l2 -- "compaction" --> ln["... Level 6"]
    get["Get(key)"] -.-> mem
    get -.-> imm
    get -.-> l0
    get -.-> l1
```

## 1. The write path: log first, then memtable

`DBImpl::Write` (`db/db_impl.cc:1206`) does three things per batch of writes:

1. `MakeRoomForWrite` (`:1222`): make sure the memtable has space (this may wait, see below).
2. `log_->AddRecord(...)` (`:1236`): append the batch to the write-ahead log (`NNNNNN.log`),
   and `fsync` it only if `options.sync` is set.
3. `WriteBatchInternal::InsertInto(write_batch, mem_)`: insert into the memtable.

Each write gets a **sequence number**. Concurrent writers queue up, and the writer at the
front writes a whole group of them as one log record (`BuildBatchGroup`). The log is the only
thing that makes a write durable. If the process crashes, the log is replayed into a new
memtable at the next open. (I saw this happen: `LOG` said `Recovering log #3` and then
`Level-0 table #5: 116440 bytes OK`.)

The log is written in 32 KB blocks (`kBlockSize = 32768`, `db/log_format.h:27`). Each record
has a 7-byte header (`kHeaderSize = 4 + 2 + 1`: checksum, length, type). A record that crosses
a block boundary is split into FIRST/MIDDLE/LAST fragments.

### The memtable is a skiplist

The memtable (`db/memtable.cc`) is a **skiplist**: a sorted linked list with extra "express
lane" pointers. Each node gets a random height: it moves up one level with probability 1 in 4
(`kBranching = 4`), up to `kMaxHeight = 12` (`db/skiplist.h:100,242`). Search, insert and
ordered iteration are all O(log n). Readers need no lock, because nodes are never removed
and pointers are published with release/acquire memory ordering.

Every entry is one arena-allocated buffer (`MemTable::Add`, `db/memtable.cc:78`):

```
key_size (varint) | user key | tag = (sequence << 8) | type | value_size (varint) | value
```

`type` is `kTypeValue = 0x1` or `kTypeDeletion = 0x0` (`db/dbformat.h:54`). **A delete is
just another write**: a "tombstone" entry with a newer sequence number. Sequence numbers are
56 bits (`kMaxSequenceNumber = (1 << 56) - 1`). Entries are sorted by user key, then by
**descending** sequence number, so the newest version of a key comes first.

### Memtable to immutable memtable to SSTable

When the memtable passes `write_buffer_size` (4 MB by default, `include/leveldb/options.h:83`),
`MakeRoomForWrite` (`db/db_impl.cc:1331`) swaps it out:

```cpp
      logfile_number_ = new_log_number;
      log_ = new log::Writer(lfile);
      imm_ = mem_;
      ...
      mem_ = new MemTable(internal_comparator_);
      ...
      MaybeScheduleCompaction();
```

A background thread then writes `imm_` to a level-0 SSTable (`WriteLevel0Table`, `:505`).
After that, the old log file can be deleted. This is also where **backpressure** lives:

| Condition | What `MakeRoomForWrite` does |
|---|---|
| 8 or more L0 files (`kL0_SlowdownWritesTrigger`) | sleep 1 ms, once per write |
| memtable full and `imm_` still flushing | wait |
| 12 or more L0 files (`kL0_StopWritesTrigger`) | stop all writes until compaction catches up |

```mermaid
stateDiagram-v2
    [*] --> Mutable: new MemTable + new .log file
    Mutable --> Mutable: Put / Delete (after the log append)
    Mutable --> Immutable: size > write_buffer_size<br/>(imm_ = mem_)
    Immutable --> Flushing: background thread<br/>WriteLevel0Table
    Flushing --> L0File: new .ldb file, recorded in the MANIFEST
    L0File --> [*]: old .log file deleted
```

```mermaid
sequenceDiagram
    participant C as Caller
    participant W as DBImpl::Write
    participant L as .log file (WAL)
    participant M as Memtable (skiplist)
    participant B as Background thread
    participant S as SSTable (.ldb)
    C->>W: Put("key42", value)
    W->>W: MakeRoomForWrite()
    W->>L: AddRecord(batch), fsync only if sync=true
    W->>M: InsertInto(batch), with sequence number
    W-->>C: OK
    Note over M: later: memtable over 4 MB
    W->>W: imm_ = mem_, new memtable, new log
    W->>B: MaybeScheduleCompaction()
    B->>S: WriteLevel0Table(imm_)
    B->>B: MANIFEST: add the file to L0 (or as deep as L2 if it overlaps nothing)
```

### Experiment: files over time

I wrote 400,000 random keys (46 MB of keys and values) with LevelDB and sampled the directory
and the `leveldb.num-files-at-level<N>` property every 25,000 keys (selected rows):

| Keys written | `.log` files | `.ldb` files | Files in L0 / L1 / L2 |
|---|---|---|---|
| 25,000 | 1 | 0 | 0 / 0 / 0 (all still in the memtable) |
| 50,000 | 1 | 1 | 0 / 0 / **1** |
| 100,000 | 1 | 3 | 1 / 1 / 1 |
| 175,000 | 1 | 8 | **4** / 1 / 1 |
| 200,000 | 2 | 15 | 0 / 8 / 1 |
| 225,000 | 1 | 11 | 1 / 0 / 10 |
| 400,000 | 1 | 22 | 4 / 5 / 12 |
| 400,000, 3 s later | 1 | 23 | 0 / 5 / 18 |

What it shows:

- There is always one live log file; for a moment at 200,000 there are two (the old one is
  waiting for its memtable to be flushed).
- The first flush went straight to **level 2**, not level 0. If a new file overlaps nothing,
  LevelDB pushes it down as far as `kMaxMemCompactLevel = 2` (`PickLevelForMemTableOutput`,
  `db/db_impl.cc:536`), so a later compaction has less to do.
- L0 grows to **4** files, then a compaction merges them into L1 (`kL0_CompactionTrigger = 4`).
- The whole run took 1.7 s, and compaction kept going after the last write.

## 2. The SSTable format

An SSTable ("sorted string table", `.ldb` in LevelDB, `.sst` in RocksDB) is an immutable file
of sorted key-value pairs. `doc/table_format.md` gives the layout:

```mermaid
flowchart TD
    d1["Data block 1 (about 4 KB)<br/>sorted entries + restart array"]
    d2["Data block 2 ... data block N"]
    f["Filter block (meta block)<br/>one bloom filter per 2 KB of file offset"]
    mi["Metaindex block<br/>filter.leveldb.BuiltinBloomFilter2 → handle"]
    ix["Index block<br/>one entry per data block:<br/>separator key → (offset, size)"]
    ft["Footer, 48 bytes, fixed<br/>metaindex handle + index handle<br/>+ padding + magic 0xdb4775248b80fb57"]
    d1 --> d2 --> f --> mi --> ix --> ft
    ft -. "points to" .-> ix
    ft -. "points to" .-> mi
    mi -. "points to" .-> f
    ix -. "points to" .-> d1
```

To open a table, a reader reads the **footer** at the end of the file
(`Footer::kEncodedLength = 2 * BlockHandle::kMaxEncodedLength + 8`, `table/format.h:53`).
The footer points to the index, and the index points to the data blocks. Every block is
followed by a 5-byte trailer: 1 byte compression type and 4 bytes CRC (`kBlockTrailerSize = 5`,
`table/format.h:79`).

Inside a data block, keys use **prefix compression** (`table/block_builder.cc:10-22`): each
entry stores `shared_bytes`, `unshared_bytes`, `value_length` and only the new suffix of the
key. Every 16th entry (`block_restart_interval = 16`) is a **restart point** that stores the
full key. An array of restart offsets at the end of the block allows binary search inside
the block.

The index key for a block does not have to be a real key. `FindShortestSeparator`
(`table/table_builder.cc:104`) picks the shortest string that is at least the last key of the
block and less than the first key of the next block, which keeps the index small.

### Experiment: decoding a real table byte by byte

I wrote 1,000 keys with a 10-bit bloom filter, reopened the database (which flushes the
replayed log into one table), and decoded `000005.ldb` with a 60-line Python parser that
follows `table_format.md`:

```
file size 116440; footer: metaindex @115367 size 50, index @115422 size 965, magic ok
metaindex: filter.leveldb.BuiltinBloomFilter2 -> @113828 size 1534
  filter block: 56 filter slots (28 non-empty), base 2^11 bytes, filter 0: 48 bytes, k=6
index block: 28 entries (one per data block)
  index key b'key000000000036' seq/type=37/1 -> data block @0 size 4205
  index key b'key000000000073' seq/type=74/1 -> data block @4210 size 4206
  index key b'l' seq/type=72057594037927935/1 -> data block @113689 size 134
data block 0: 37 entries, 3 restart points, trailer type byte=0
  key b'key000000000000' shared_prefix=0 tag seq=1 type=1 vlen=100
  key b'key000000000001' shared_prefix=14 tag seq=2 type=1 vlen=100
```

Things to notice:

- 1,000 entries of 115 bytes went into **28 data blocks of about 4.2 KB** (`block_size = 4096`
  is a target; a block is closed after it passes 4 KB). Each block holds 37 entries.
- 37 entries with a restart every 16 gives **3 restart points**. The second key shares
  **14** bytes (`key00000000000`) with the first one, so only 1 byte of it is stored.
- The **last index key is just `"l"`**: `FindShortSuccessor` found that `"l"` is greater
  than `key000000000999`, and that is enough.
- The filter block has 56 slots for 28 blocks. A filter covers 2 KB of file offset
  (`base_lg = 11`), and a block is about 4 KB, so every second slot is empty.
- The footer's last 8 bytes are `57fb 808b 2475 47db`: the magic number, little-endian.

RocksDB's `sst_dump` (7.8.3) refused this file: `is not a valid SST file`. RocksDB started from
this format, but it now uses its own footer and magic number. Current RocksDB rejects the
LevelDB magic explicitly (`table/format.cc:426`): `"Unsupported legacy magic number for
block-based SST format. Load with RocksDB >= 4.6.0 and < 11.0.0 and run full compaction to
upgrade."` That is why I wrote the parser.

## 3. Bloom filters: skipping files that cannot contain the key

A **bloom filter** is a bit array that answers "is this key in the set?" with either
**"definitely not"** or **"maybe"**. To add a key, set `k` bits chosen by hashing it. To test
a key, check whether all `k` bits are set. It never gives a false "no". It sometimes gives a
false "maybe" (a false positive).

LevelDB's version is `util/bloom.cc`, 92 lines:

```cpp
    k_ = static_cast<size_t>(bits_per_key * 0.69);  // 0.69 =~ ln(2)
    ...
      const uint32_t delta = (h >> 17) | (h << 15);  // Rotate right 17 bits
      for (size_t j = 0; j < k_; j++) {
```

- `k = bits_per_key × ln 2` is the number of probes that gives the lowest false-positive rate.
  With 10 bits per key, `k = 6.9`, truncated to **6**. The decoded table above shows `k=6`,
  stored as the last byte of every filter.
- It does not compute 6 hashes. It computes **one** hash and adds a rotated copy of it
  (`delta`) 6 times ("double hashing"; the comment cites `[Kirsch,Mitzenmacher 2006]`).
- 37 keys × 10 bits = 370 bits = 47 bytes, plus 1 byte for `k` = the **48-byte** filter 0 above.

On a lookup, `Table::InternalGet` checks the filter before reading the data block
(`table/table.cc:225`): `if (filter != nullptr && ... !filter->KeyMayMatch(handle.offset(), k))`,
then the key is not found and the block is never read.

RocksDB replaced this with a "full filter" per file (or partitioned filters), and its
default is `FastLocalBloom`. Its comment says the trailer used to store the "number of cache
lines in the Bloom filter" (`table/block_based/filter_policy.cc:44-47`). It puts all of a key's
probes in **one 64-byte cache line**, so a check costs one cache miss. (The algorithm itself is
in `util/bloom_impl.h`, which I did not clone.)

### Experiment: reads of missing keys

I loaded 300,000 even-numbered keys into RocksDB, compacted, then ran 100,000 `get`s of
present keys (even) and 100,000 of missing keys (odd). RocksDB's statistics count every data
block lookup and every filter result:

| 100,000 gets | Data block lookups (cache hit + miss) | Filter said "no" | Filter said "maybe" | Time per get |
|---|---|---|---|---|
| present keys, no filter | 100,000 | n/a | n/a | 2.9 µs |
| present keys, 10 bits/key | 100,000 | 0 | 100,000 (all true) | 3.3 µs |
| missing keys, no filter | **99,996** | n/a | n/a | 2.2 µs |
| missing keys, 10 bits/key | **984** | 99,012 | 984 (all false) | **0.5 µs** |

The filter removed 99% of the block reads for missing keys. The false-positive rate was
984 / 100,000 = **0.98%**. For an ideal bloom filter with 10 bits per key and 6 probes the
formula gives (1 − e^(−6/10))^6 = 0.84%. Cache-local filters trade a little accuracy for
speed, so a measured value slightly above that is expected. Present keys still need their data block, so the
filter only costs a little there.

Here the whole database (34 MB) fits in the OS page cache, so a block "read" is only a memory
copy. On a real disk each of those 99,000 reads could be a disk seek, which is where filters
matter most. I ran the same test with LevelDB. Its times were noisy: missing keys took
2.16 vs 1.12 µs in one run, and 1.32 vs 1.89 µs in the next. So I only use the RocksDB
counters as evidence.

```mermaid
xychart-beta
    title "Data blocks read for 100,000 missing-key gets (RocksDB)"
    x-axis ["no bloom filter", "bloom, 10 bits/key"]
    y-axis "data block lookups" 0 --> 100000
    bar [99996, 984]
```

## 4. Levels, compaction and the MANIFEST

Flushed files pile up in **level 0**. L0 files can overlap each other, because each one is a
memtable from a different time. In every other level, the files **do not overlap** and
together form one sorted run. Each level is allowed **10 times** more data than the one above
(`MaxBytesForLevel`, `db/version_set.cc:41`):

```cpp
  double result = 10. * 1048576.0;   // L1 = 10 MB
  while (level > 1) {
    result *= 10;                    // L2 = 100 MB, L3 = 1 GB, ...
```

There are 7 levels (`kNumLevels = 7`) and SSTables are about 2 MB (`max_file_size`).
`VersionSet::Finalize` (`:1030`) gives each level a **score**. For L0 it is
`files / 4`. For the others it is `bytes / MaxBytesForLevel`. The level with the highest
score ≥ 1 is compacted next. LevelDB also compacts a file that is **read too often without
a hit**: each file gets `allowed_seeks = file_size / 16 KB` (minimum 100, `:663`). The comment
explains why: one disk seek costs about as much as compacting 40 KB.

A compaction picks a file in level N, adds all **overlapping** files in level N+1, merge-sorts
them, and writes new files to level N+1. While merging, `DoCompactionWork` drops
(`db/db_impl.cc:951-980`):

- older versions of a key that no snapshot can still see (`drop = true; // (A)`);
- a **tombstone**, if no deeper level can contain the key (`IsBaseLevelForKey`), because
  then there is nothing left for it to hide.

### Leveled vs tiered compaction

```mermaid
flowchart TD
    lev["LEVELED (LevelDB, RocksDB default)"] --> a0["L0: a few overlapping files"]
    a0 --> a1["L1: ONE sorted run, 10 MB"]
    a1 --> a2["L2: ONE sorted run, 100 MB"]
    a2 --> a3["L3: ONE sorted run, 1 GB"]
    tier["TIERED / UNIVERSAL (RocksDB option, Cassandra STCS)"] --> b0["Many small sorted runs"]
    b0 --> b1["Merge runs of similar size<br/>into one bigger run"]
    b1 --> b2["A few large runs"]
    b2 --> b3["Full merge when<br/>space amp > 200%"]
```

- **Leveled**: each byte is rewritten about 10 times per level as it moves down (a 1 MB file
  meets about 10 MB of overlapping data below it). High write amplification, low space and
  read amplification.
- **Tiered** (RocksDB calls it "universal"): wait until there are several sorted runs of similar
  size, then merge them together. Each byte is rewritten fewer times, but there are more runs
  to search and more stale data on disk. RocksDB's defaults are `size_ratio = 1`,
  `min_merge_width = 2` and `max_size_amplification_percent = 200`
  (`include/rocksdb/universal_compaction.h:134-137`). The size-amplification check is
  `PickCompactionToReduceSizeAmp` (`db/compaction/compaction_picker_universal.cc:193`).

### Versions and the MANIFEST

Which files belong to which level is the **Version**. A compaction never changes files; it
produces a **VersionEdit** ("add file 91 to L2, delete files 33 and 34 from L1") and appends it
to the `MANIFEST-NNNNNN` log. `CURRENT` is a one-line file that names the current MANIFEST.
The edit record tags are `kComparator = 1`, `kLogNumber = 2`, `kNextFileNumber = 3`,
`kLastSequence = 4`, `kCompactPointer = 5`, `kDeletedFile = 6`, `kNewFile = 7`
(`db/version_edit.cc:14-23`).

The hex dump of my 1,000-key database's MANIFEST shows them directly:

```
... 1a "leveldb.BytewiseComparator"                    tag 1: comparator
02 06  09 00  03 07  04 e807                           log #6, prev log 0, next file 7, last seq 1000
07 00 05 d88d07 17 "key000000000000" 01 01 00..        tag 7: new file in level 0: file #5,
            17 "key000000000999" 01 e8 03 00..                 116440 bytes, smallest and largest key
```

(`d88d07` is varint 116,440, the size of `000005.ldb`.) Readers hold a reference to a
Version, so a compaction can delete files only when no reader is still using them.

## 5. The read path

`DBImpl::Get` (`db/db_impl.cc:1121`) looks in order from newest to oldest and stops at the
first entry for the key, which may be a tombstone:

```cpp
    if (mem->Get(lkey, value, &s)) {
      // Done
    } else if (imm != nullptr && imm->Get(lkey, value, &s)) {
      // Done
    } else {
      s = current->Get(options, lkey, value, &stats);
```

`Version::Get` → `ForEachOverlapping` (`db/version_set.cc:281`) checks **every L0 file whose
key range contains the key, newest first** (`std::sort(..., NewestFirst)`), then **at most one
file per deeper level**, found by binary search on the files' key ranges (`FindFile`). Inside a
file: bloom filter, then index block, then one data block. A scan (`NewIterator`) cannot stop
early, so it builds a **merging iterator** over the memtables, every L0 file and one
iterator per level (`NewMergingIterator`, `:1099`).

```mermaid
flowchart TD
    q["Get(key) at snapshot seq S"] --> m{"In memtable?"}
    m -- "found value or tombstone" --> done["Return the newest version"]
    m -- "no" --> i{"In immutable memtable?"}
    i -- "found" --> done
    i -- "no" --> z["L0: every file whose range<br/>covers key, newest first"]
    z --> lv["L1 ... L6: binary search the file list,<br/>at most ONE file per level"]
    lv --> bf{"Bloom filter:<br/>may contain key?"}
    bf -- "definitely not:<br/>try the next level" --> lv
    bf -- "maybe" --> ix["Index block → data block<br/>(block cache, else disk)"]
    ix -- "found" --> done
    ix -- "false positive:<br/>try the next level" --> lv
```

## 6. Read, write and space amplification

These three costs are the main trade-off in LSM design. You can lower any two of them, but
the third goes up.

| Amplification | Definition | Leveled | Tiered |
|---|---|---|---|
| **Write** | bytes written to disk ÷ bytes the user wrote | high (about 10 per level) | lower |
| **Read** | places checked (or blocks read) per lookup | low: about 1 file per level | higher: more runs |
| **Space** | bytes on disk ÷ size of the live data | low (about 1.1×) | higher (up to 2× before a full merge) |

### Experiment: write amplification in LevelDB

I inserted 1,000,000 random keys, then overwrote all of them in a new random order: 230 MB of
logical writes, 115 MB of live data at the end. I measured all bytes the process wrote with
`wchar` in `/proc/self/io` (this includes the log, the SSTables, the MANIFEST and the `LOG` text
file; the writes are buffered, so they are not all on disk yet).

```
logical MB 230.0 written MB 1724.0 WA 7.5
live data MB 115.0 on disk MB 138.8

Level  Files Size(MB) Time(sec) Read(MB) Write(MB)
  0        0        0         2        0       215
  1        7       10         3      352       352
  2       50       99         6      872       789
  3       11       20         0       29        26
```

Write amplification was **7.5**. The `leveldb.stats` table shows where it comes from:
215 MB of flushes to L0, plus 352 + 789 + 26 = 1,167 MB of compaction writes, plus the WAL
(about 230 MB of data plus record headers; I estimated this, I did not measure it on its own).
Space amplification at the end was 138.8 / 115 = **1.21**, because some overwritten
versions had not been compacted away yet.

Write amplification **grows as the tree gets deeper**, because each new level means another
rewrite of every byte:

```mermaid
xychart-beta
    title "LevelDB write amplification while writing (cumulative)"
    x-axis "puts so far, thousands (1M inserts, then 1M overwrites)" [200, 400, 600, 800, 1000, 1200, 1400, 1600, 1800, 2000]
    y-axis "bytes written / logical bytes" 0 --> 8
    line [3.28, 3.59, 4.78, 5.41, 5.88, 6.36, 6.73, 6.96, 7.14, 7.25]
```

(Every sample is from the same run. 7.25 is the value right after the last `put`, and 7.5 is
the value after 5 s of background compaction.) With only 3 levels in use, WA stays under 10.
A database with 6 full levels would be expected to reach 20 to 30. That is an inference from
the ×10 fanout; I did not measure it.

### Experiment: leveled vs universal in RocksDB

The same workload at half size: 500,000 inserts, then 500,000 overwrites (115 MB logical,
57.5 MB live), with 4 MB memtables, 2 MB files and a 10 MB L1, to match LevelDB. RocksDB
statistics count WAL, flush and compaction bytes separately:

| Style | WAL MB | Flush MB | Compaction write MB | Write amp | Live SST MB | Space amp |
|---|---|---|---|---|---|---|
| leveled | 132.0 | 114.3 | 306.8 | **4.81** | 78.2 | **1.36** |
| universal | 132.0 | 114.3 | 256.4 | **4.37** | 87.2 | **1.52** |

```mermaid
xychart-beta
    title "RocksDB, 1M writes: leveled vs universal compaction"
    x-axis ["WA leveled", "WA universal", "3xSA leveled", "3xSA universal"]
    y-axis "ratio" 0 --> 6
    bar [4.81, 4.37, 4.08, 4.56]
```

(WA = write amplification, SA = space amplification. The SA bars are multiplied by 3 so
they show up on the same axis.)
Universal wrote 16% fewer compaction bytes and used 11% more disk, as the theory says. The
difference is small at this size, because the data only covered two or three levels.
Do not compare these numbers with the LevelDB run: that one wrote twice as much data.

The leveled RocksDB tree ended up with files only in **L0, L5 and L6**, not L1 to L4. That is
`level_compaction_dynamic_level_bytes = true` (the current default,
`include/rocksdb/advanced_options.h:666`). RocksDB sizes the levels from the **bottom** up,
so the last level holds most of the data and the empty upper levels are skipped.

## 7. What RocksDB adds

From `include/rocksdb/` and the `db/compaction/` file list:

| Feature | LevelDB | RocksDB |
|---|---|---|
| Default memtable | 4 MB, 1 immutable | 64 MB, `max_write_buffer_number = 2` |
| L0 triggers (compact / slow / stop) | 4 / 8 / 12 | 4 / 20 / 36 |
| Compaction styles | leveled | leveled, universal (tiered), FIFO (`compaction_picker_*.cc`) |
| Compaction threads | 1 background thread | many, plus subcompactions of one job |
| Bloom filter | per 2 KB of file, 1 hash + rotation | full or partitioned, cache-line local |
| Key spaces | one | column families (several LSM trees, one WAL) |
| Other | | merge operator, transactions, BlobDB (large values outside the LSM), statistics |

The larger triggers trade read amplification (more L0 files to check) for fewer write stalls.

## Things that make LSM trees special

- **Nothing is ever overwritten.** Logs and SSTables are append-only and immutable, so a crash
  can only lose the unflushed tail of the log. Recovery means "replay the log". Snapshots are
  just a sequence number to stop at.
- **Deletes are writes.** A tombstone has to travel down to the deepest level that might
  contain the key before it can be dropped. Many deletes followed by a range scan is a known
  slow case.
- **Sequential I/O.** Every disk write is a large append, which is good for SSDs (fewer small
  random writes) and for spinning disks.
- **Tunable trade-offs.** Fanout, compaction style, filter bits and memtable size all move the
  balance between read, write and space amplification. The same code can be tuned for a
  write-heavy log store or for a read-heavy index.
- **Small core.** LevelDB's main path (`db_impl.cc`, `version_set.cc`, `skiplist.h`, `table/`)
  is readable in an afternoon.

## Where to start reading

1. `leveldb/doc/impl.md` and `doc/table_format.md`: the authors' own short design notes.
2. `db/db_impl.cc`: `Write` (`:1206`), `MakeRoomForWrite` (`:1331`), `Get` (`:1121`),
   `DoCompactionWork` (the drop rules near `:951`).
3. `db/skiplist.h`: the whole lock-free-reader skiplist in 380 lines.
4. `table/block_builder.cc`, `table/table_builder.cc`, `table/table.cc`: the SSTable format.
5. `util/bloom.cc`: the bloom filter in 92 lines.
6. `db/version_set.cc`: `MaxBytesForLevel`, `Finalize` (compaction scores), `PickCompaction`.
7. RocksDB: `db/compaction/compaction_picker_level.cc` and `compaction_picker_universal.cc`.
8. Try it:
   ```bash
   pip install plyvel-ci rocksdict
   python -c "import plyvel; db = plyvel.DB('/tmp/t', create_if_missing=True); \
     [db.put(b'%08d' % i, b'x' * 100) for i in range(300000)]; \
     print(db.get_property(b'leveldb.stats').decode())"
   ls /tmp/t; cat /tmp/t/LOG
   ```

---

[← 07. Redis](07-redis.md) · [Index](README.md) · [09. Go runtime →](09-go-runtime.md)

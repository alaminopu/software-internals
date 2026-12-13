# LMDB and bbolt: a whole database in one mmap, with copy-on-write B+trees

Sources read: **LMDB** from the GitHub mirror `LMDB/lmdb` (a mirror of the OpenLDAP repo), on two
branches. Line numbers below are from the release branch `mdb.RE/0.9` at `a69ce88`
(2026-10-20, "ITS#10643 lmdb: more for del DUPSORT"), whose `lmdb.h` says **0.9.36**. The default
branch `mdb.master3` at `ba47717` (same day) is the development line: it reports 0.9.90 and adds
page encryption (`crypto.c`, `chacha8.c`). I only skimmed it. Files read in
`libraries/liblmdb/`: `mdb.c` (10,532 lines on the 0.9 branch), `lmdb.h`, `midl.c`, `mdb_stat.c`.
**bbolt** from `etcd-io/bbolt` at `a4ef197` (2026-10-16, "Update changelog for bucket related
protection"); `version/version.go` says 1.5.0. Files read: `db.go`, `tx.go`, `node.go`,
`bucket.go`, `cursor.go`, `internal/common/{page.go, meta.go}`,
`internal/freelist/{array.go, hashmap.go, shared.go}`, `README.md`.
Docs: Howard Chu, *MDB: A Memory-Mapped Database and Backend for OpenLDAP* (LDAPCon 2011 paper,
openldap.org/pub/hyc/mdb-paper.pdf) and *The Lightning Memory-Mapped Database* (SNIA SDC 2015
slides, lmdb.tech/media/20150921-SDC-LMDB.pdf). The `mdb.c` header says LMDB is "derived from
btree.c written by Martin Hedenfalk", an append-only B-tree. The bbolt README says Bolt "was
originally a port of LMDB".
Experiments: liblmdb **0.9.36** built from the release branch above (`make liblmdb.a mdb_stat
mdb_copy`, gcc 12.2, `-O2`), used for `mdb_stat` and a small C program. Python 3.11 with
**py-lmdb 3.0.0** (it bundles LMDB 0.9.36: `lmdb.version()` returns `(0, 9, 36)`), Python's
`sqlite3` (SQLite **3.40.1**), and **plyvel 1.5.1** (LevelDB **1.22**), all in a venv. Debian's
`lmdb-utils` 0.9.24 was installed too, but I used my 0.9.36 build. **Go 1.26.9** from a go.dev
tarball, a `bbolt` CLI built from the clone (`go build ./cmd/bbolt`), and a 170-line Go program
linked against the clone with a `replace` directive.
Machine caveat: this VM is a 1-vCPU Firecracker VM (Xeon @ 2.60 GHz, 54 MiB L3) with 2 GB
RAM, shared with three other workloads. The disk is a virtio block device with ext4. `fdatasync` of
one 4 KiB page takes a median **0.086 ms** (p99 0.49 ms, 500 calls). I expect a real flush on a
consumer SSD to be much slower (from experience, not measured here), so every "with fsync" number
below is optimistic. Timings are CPU time or the
best of several runs, and they still move by about 2x between runs.

## What it is

LMDB (Lightning Memory-Mapped Database, Howard Chu, 2011) and bbolt (the etcd team's fork of Ben
Johnson's BoltDB, a Go port of LMDB's design) are **embedded key-value stores**. They are libraries
inside your process, not servers. Each stores sorted keys in a **B+tree**: a tree of fixed-size
pages where all key/value pairs sit in the leaves and the inner ("branch") pages only hold
separator keys and child page numbers. OpenLDAP uses LMDB as its main backend, and many other projects use it too (Monero, for one, from
memory). etcd keeps its
whole MVCC key space in a bbolt file ([16-raft-etcd.md](16-raft-etcd.md), section 7), and so does
everything built on etcd, such as Kubernetes ([19-kubernetes.md](19-kubernetes.md)).

The design has four ideas:

1. **The whole file is one memory map.** The database file is mapped into the address space with
   `mmap`. Page *n* is at `map + n * 4096`. A read follows pointers through mapped memory and
   hands the caller a pointer into the map. Nothing is copied and there is no cache of its own.
   The OS page cache is the cache.
2. **Copy-on-write, never overwrite.** A write transaction never modifies a page that a committed
   snapshot uses. It copies the leaf, then the leaf's parent (which must point to the new copy),
   and so on up to the root. The old tree is still intact on disk.
3. **Two meta pages.** Pages 0 and 1 each hold a root pointer and a transaction id. A commit
   writes the new pages, flushes them, then writes the *older* of the two meta pages. On open,
   the meta with the higher transaction id wins. There is no write-ahead log (WAL) and no recovery
   step. This is the same "shadow paging" idea as ZFS and Btrfs
   ([25-cow-filesystems.md](25-cow-filesystems.md), section 1), at the scale of one file.
4. **One writer, many readers who never block.** Writers take one mutex. Readers just record "I
   am reading snapshot *t*". A page freed by a later transaction is not reused until no reader
   needs it. This is MVCC (multi-version concurrency control) for free: old versions are simply
   the old pages.

Analogy: the database is a binder whose pages are never erased. To change a page, you write a
new copy of it on a blank sheet, plus new copies of the index pages that point to it. Then you
update a sticky note on the cover that says "the current index starts on sheet 812". Anyone still
reading an older version keeps their own sticky note, and the old sheets are not recycled
until they are done.

Compare the other designs in these notes. SQLite updates B-tree pages in place and protects them
with a rollback journal or a WAL ([02-sqlite.md](02-sqlite.md), section 4). PostgreSQL also
updates pages in place behind a WAL, and keeps old row versions inside the heap
([23-postgresql.md](23-postgresql.md)). LSM trees make the opposite trade: they turn every write
into sequential appends and pay for it on reads and in compaction
([08-lsm-trees.md](08-lsm-trees.md)).

Size of the code (`wc -l`):

| Part | Lines | Role |
|---|---|---|
| LMDB `mdb.c` (0.9 branch) | 10,532 | everything: B+tree, transactions, reader table, freelist, I/O |
| LMDB `lmdb.h` | 1,608 | public API and its documentation |
| LMDB `midl.c` + `midl.h` | 547 | sorted page-number lists ("ID lists") used for free and dirty pages |
| bbolt top-level `*.go` (no tests) | 5,647 | `db.go` 1,455, `bucket.go` 1,084, `tx.go` 903, `node.go` 534, `cursor.go` 432 ... |
| bbolt `internal/common` + `internal/freelist` (no tests) | 1,847 | page and meta layouts, two freelist variants |

```mermaid
flowchart LR
    r1["reader A, started at txn 2<br/>reads by pointer chasing, no copy"]
    r2["reader B, started at txn 3<br/>reads by pointer chasing, no copy"]
    w["single writer<br/>txn 4"]
    subgraph file["data file, mapped read-only with mmap"]
        direction TB
        m0["page 0: meta<br/>txnid 2, root = page 3"] --> p3["tree of snapshot 2"]
        m1["page 1: meta<br/>txnid 3, root = page 5"] --> p5["tree of snapshot 3<br/>shares unchanged pages with 2"]
        fr["free pages<br/>listed in the free DB"]
    end
    lock["lock file (shared memory)<br/>reader table:<br/>pid, tid, txnid per slot"]
    r1 --> p3
    r2 --> p5
    w -- "1. write copied pages, fdatasync" --> fr
    w -- "2. then write meta page 0 (4 is even)" --> m0
    r1 -. "slot: txnid 2" .-> lock
    r2 -. "slot: txnid 3" .-> lock
    w -. "oldest txnid?" .-> lock
```

## 1. One mmap, and reads that are pointer chasing

In LMDB, `mdb_env_open` maps the file once with the full **map size** that the application chose
(`mdb_env_set_mapsize`, `mdb.c:4200`). The map is read-only by default, so a stray write
from a bug crashes the process instead of corrupting the file (the 2015 slides list this as a
design point). Finding a page is one multiplication, in `mdb_page_get` (`mdb.c:5573`):

```c
if (pgno < txn->mt_next_pgno) {
    level = 0;
    p = (MDB_page *)(env->me_map + env->me_psize * pgno);    // mdb.c:5612
}
```

A write transaction first checks its own dirty list (pages it has already copied). A read
transaction goes straight to the map. `mdb_page_search_root` then walks down the branch pages,
binary-searching the sorted offsets `mp_ptrs[]` at the start of each page. `mdb_get` returns an
`MDB_val` whose `mv_data` points *into the map*. The value stays valid until the read
transaction ends, because nobody will overwrite that page while you hold the snapshot (section 4).

A page is a 16-byte header plus slots (`MDB_page`, `mdb.c:847`). The header holds the page number,
flags (`P_BRANCH 0x01`, `P_LEAF 0x02`, `P_OVERFLOW 0x04`, `P_META 0x08`, ...), and `mp_lower` /
`mp_upper`, the bounds of the free gap in the middle. The sorted 2-byte slot offsets grow from the
front, and the nodes themselves grow from the back. Each leaf node has an 8-byte header (`MDB_node`,
`mdb.c:957`) with the data size, flags and key size, followed by the key and the data. So a
16-byte key with a 32-byte value costs 2 + 8 + 16 + 32 = **58 bytes** of a 4,080-byte usable page.

bbolt is the same in Go. `db.page(id)` is `(*common.Page)(unsafe.Pointer(&db.data[pos]))`
(`db.go:1130`), where `db.data` is the mapped byte array. The page header is also 16 bytes
(`id`, `flags`, `count`, `overflow`; `internal/common/page.go:31`). A leaf element is a 16-byte
`leafPageElement` (flags, pos, ksize, vsize, each `uint32`), and `Get` returns a slice that points
into the map. The bbolt docs say such slices are only valid while the transaction is open.

The two differ in how the map grows. LMDB maps the maximum size up front and returns
`MDB_MAP_FULL` when a transaction needs a page past it (`mdb.c:2370`). bbolt maps a smaller
region and remaps when it runs out. Its `mmapSize` (`db.go:581`) doubles from 32 KiB up to 1 GiB,
then grows by 1 GiB steps. A remap must wait until every reader has finished (section 6).

### Experiment: 1M small keys, page counts and tree depth

1,000,000 keys `"%016d" % (i*7)` (16 bytes) with 32-byte values, in one transaction. "rand"
inserts them in shuffled order. "seq" inserts them sorted with `MDB_APPEND`. Then
`mdb_stat -ef` (0.9.36):

```python
env = lmdb.open(path, map_size=1<<30)
with env.begin(write=True) as txn:
    for k in keys: txn.put(k, (k*2)[:32], append=(mode == "seq"))
```

| Build | Depth | Branch pages | Leaf pages | Overflow | Pages used | File | Keys per leaf | Leaf fill |
|---|---|---|---|---|---|---|---|---|
| LMDB, random order | 4 | 212 | 20,794 | 0 | 21,008 | 86.0 MB | 48.1 | 68% |
| LMDB, sorted + `MDB_APPEND` | 3 | 93 | 14,286 | 0 | 14,381 | 58.9 MB | 70.0 | 99.5% |
| bbolt, random order, 100 txns of 10k | 4 | 268 | 22,860 | 4 (one 20 KB value) | 31,431 (HWM) | 139.0 MB | 43.7 | 68% (`bbolt stats`) |

The raw data is 48 MB. Full leaves hold 4,080 / 58 = 70 entries, which is what `MDB_APPEND`
achieves. With `MDB_APPEND`, `mdb_page_split` does not split in the middle: it leaves the old page
full and starts the new page with just the new key (`mdb.c:8885-8888`, `split_indx = newindx`).
Random inserts split full pages in half (`split_indx = (nkeys+1) / 2`, `mdb.c:8892`), so each page
sits between half full and full. The average is the classic ~69% (ln 2) for B-trees under random
inserts, and I measured 68%.

The bbolt file is larger than its live pages: 8,279 of its 31,431 pages are free. They were left
over from the 100 fill transactions and from the free-page rules in section 4. The freelist itself
is one page plus 16 overflow pages (8,279 page ids x 8 bytes). `bbolt pages` and `bbolt page`
show it:

```
$ bbolt pages b.db | head          $ bbolt page b.db 3          (the root bucket's leaf)
ID       TYPE       ITEMS  OVRFLW   "big":   <pgid=495,seq=0>
0        meta       0               "kv":    <pgid=31412,seq=0>
1        meta       0               "small": <pgid=0,seq=0>      <- pgid 0: inline bucket
2        leaf       51
...                                 page counts: leaf 22861, branch 268, free 8279,
495      leaf       1      4                     meta 2, freelist 1 (+16 overflow)
31081    freelist   8279   16
```

## 2. Copy-on-write: every write copies the path to the root

To change a leaf, LMDB calls `mdb_page_touch` (`mdb.c:2494`) on every page from the root down.
If the page is not yet dirty in this transaction, it:

1. allocates a new page number with `mdb_page_alloc` (from the freelist if possible, otherwise
   `mt_next_pgno++`) and a `malloc`'d 4 KiB buffer;
2. copies the old page into it (`mdb_page_copy` copies only the used parts);
3. appends the *old* page number to `txn->mt_free_pgs`. That page becomes free, but only once
   this transaction commits;
4. rewrites the pointer in the parent (already a copy, because the walk is top-down) with
   `SETPGNO`, or sets `md_root` if this was the root.

So one 48-byte insert into a depth-4 tree dirties 4 pages, plus pages of the free DB (section 3).
A second change under the same parent in the same transaction costs nothing extra, because the
page is already dirty. This is why big transactions are cheap per key and tiny ones are expensive.

```mermaid
flowchart TD
    subgraph old["snapshot t (committed, untouched)"]
        R["root 900"] --> B1["branch 410"]
        R --> B2["branch 77"]
        B2 --> L1["leaf 1203"]
        B2 --> L2["leaf 5050<br/>holds key k"]
    end
    subgraph neu["txn t+1: put k"]
        R2["root 31 (copy)"] --> B1
        R2 --> B22["branch 32 (copy)"]
        B22 --> L1
        B22 --> L22["leaf 33 (copy + new k)"]
        FL["new free DB leaf 34<br/>record t+1: pages 900, 77, 5050"]
    end
    M["meta page (t+1) % 2<br/>root = 31"] --> R2
```

bbolt does the same in two passes. While you call `Put`, it turns each touched page into a Go
`node` struct (`node.read`, `node.go:162`) with a slice of `inode`s. At `Commit`
(`tx.go:170`) it first calls `tx.root.rebalance()` (merge underfull nodes, section 5), then
`tx.root.spill()`. `node.spill` (`node.go:295`) splits each node that is too large, allocates new
page ids for it (`tx.allocate`), writes it with `node.write`, frees the old page id, and updates
the parent. So bbolt materializes nodes as Go objects, while LMDB edits copied pages directly.

### Experiment: bytes written per commit

Starting from a copy of the random 1M-key LMDB database (depth 4), I inserted new random keys
that fall inside the existing key range. I measured `/proc/self/io` before and after.
`wchar` counts bytes passed to `write`-family syscalls. `write_bytes` counts bytes the kernel
actually sent to the block device.

```python
for i in range(ncommit):
    with env.begin(write=True) as t:
        for k in ks[i*per_txn:(i+1)*per_txn]: t.put(k, (k*2)[:32])
```

| LMDB configuration | keys/s | wall per commit | `wchar` per commit | per key | write syscalls per commit |
|---|---|---|---|---|---|
| 1 txn, 100,000 keys, sync | 155,234 | 644 ms | 88.7 MiB | 930 B | 356 |
| 100 keys per txn, sync | 31,871 | 3.14 ms | 746 KiB | 7,643 B | 184 |
| 1 key per txn, sync | 4,340-4,537 | 0.22 ms | 20.2 KiB | 20,676 B | 6 |
| 1 key per txn, `MDB_NOMETASYNC` | 7,417 | 0.135 ms | 20.2 KiB | 20,676 B | 6 |
| 1 key per txn, `MDB_NOSYNC` | 50,596-111,713 | 0.009-0.020 ms | 20.2 KiB | 20,692 B | 6 |

A single-key commit writes on average 20,676-20,692 B, in 6 write syscalls. That is **5 pages**
(20,480 B): the 4 copied path pages plus one free DB leaf. Then comes a **120-byte meta write**:
LMDB writes only `MDB_meta` from `mm_mapsize` to `mm_txnid` with `pwrite`
(`mdb_env_write_meta`, `mdb.c:3935`). The remaining ~80 B per commit on average is my inference:
an occasional page split, roughly one extra 4 KiB page per 50 inserts. Storing 48 bytes of
user data costs 20,676 bytes: **430x write amplification**. With 100 keys per transaction, each key
lands on a different leaf, but they share the branch pages, so the cost drops to 1.9 pages per key.
The 100,000-key transaction rewrote 88.7 MiB, which is more than the 86 MB file: 100,000 random
inserts touch 1 - e^(-100000/20794) = 99% of the leaves, and the pages that split add more.

bbolt, same experiment on its 1M-key file (2,000 single-key commits per configuration):

| bbolt configuration | commits/s | `wchar` per commit | `write_bytes` per commit |
|---|---|---|---|
| sync, freelist written each commit (default, array freelist) | 690-1,346 | 92.1 KiB | 92.0 KiB |
| sync, freelist written, `FreelistType: hashmap` | 223-283 | 92.1 KiB | 92.1 KiB |
| sync, `NoFreelistSync: true` | 1,200-3,711 | 24.1 KiB | 24.1 KiB |
| `NoSync: true` | 3,076 | 92.1 KiB | 4.5 KiB |

bbolt writes **6 pages** per commit (24.1 KiB): the 4 pages on the path inside bucket `kv`, the
root bucket's leaf (page 3 in section 1, which stores `kv`'s new root page id), and one whole
4 KiB meta page. It does not write a free-DB leaf like LMDB. In the default mode it also writes the **entire freelist** on every commit
(`tx.commitFreelist`, `tx.go:285`). Here that is 8,279 page ids = 17 pages, which is 68 KiB of
92 KiB. `NoFreelistSync` skips that and stores `PgidNoFreelist` in the meta (`tx.go:219-227`).
The price is that `Open` must rebuild the freelist by scanning every page of the database
(`db.freepages()` in `loadFreelist`, `db.go:422-431`). The source warns about this at `tx.go:334`.
I did not time that scan. etcd opens its backend with `NoFreelistSync: true` by default; that
claim comes from my memory of etcd's code, not from a file I read here.

With `NoSync`, both engines still issue the same writes (`wchar`), but almost nothing reaches the
disk (`write_bytes` 2.7 KiB for LMDB, 4.5 KiB for bbolt). Commits reuse the same few free pages
(section 4), so the page cache absorbs the rewrites and flushes only the last version.

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2b6cb0"}}}}%%
xychart-beta
    title "Bytes written per single-key commit (KiB)"
    x-axis ["LMDB", "bbolt nofl", "bbolt default", "LMDB 100/txn per key"]
    y-axis "KiB" 0 --> 100
    bar [20.2, 24.1, 92.1, 7.5]
```

## 3. Commit: two meta pages, two flushes, no log

`_mdb_txn_commit` (`mdb.c:3562`) ends with:

```c
rc = mdb_freelist_save(txn);                 // :3763  write this txn's freed pages into the free DB
...
if ((rc = mdb_page_flush(txn, 0)) ||         // :3775  pwritev all dirty pages, sorted by pgno
    (rc = mdb_env_sync(env, 0)) ||           // :3776  fdatasync(data file)
    (rc = mdb_env_write_meta(txn)))          //        write meta page (txnid & 1)
```

`mdb_page_flush` (`mdb.c:3394`) writes runs of contiguous pages with `pwritev`, up to
`MDB_COMMIT_PAGES = 64` pages per call (`mdb.c:1393`). Then `mdb_env_write_meta` (`mdb.c:3935`)
picks `toggle = txn->mt_txnid & 1` and writes the meta through `me_mfd`. That is a second file
descriptor on the same file, opened with `O_DSYNC` (`MDB_O_META`, `mdb.c:4358`), so the meta
write itself waits for the disk and no separate `fsync` is needed. Last, it publishes the new id in
the lock file: `env->me_txns->mti_txnid = txn->mt_txnid` (`mdb.c:4068`). From then on, new readers
see the new snapshot.

On open, `mdb_env_pick_meta` (`mdb.c:4078`) is a single line:

```c
return metas[ metas[0]->mm_txnid < metas[1]->mm_txnid ];
```

There is nothing to replay. If the process or the machine dies before the meta write completes,
the older meta still points to a complete, older tree, because no page of that tree was
overwritten. A torn meta write is the remaining risk. LMDB 0.9 keeps no checksum in `MDB_meta`
(`mdb.c:1097`). It writes only the 120 bytes from `mm_mapsize` to `mm_txnid`, so it presumably
relies on that small write landing in one sector (my inference, I found no comment saying so). bbolt
adds an FNV-64a checksum over the meta (`Meta.Sum64`, `internal/common/meta.go:61`). `db.meta()`
(`db.go:1141`) takes the higher txid *if it validates*, and otherwise falls back to the other meta.

bbolt's sequence is the same: `tx.write()` (`tx.go:520`) sorts the dirty pages by id, writes each
with `WriteAt`, then calls `fdatasync`. `tx.writeMeta()` (`tx.go:595`) writes the meta into page
`txid % 2` (`Meta.Write`, `meta.go:51`), then calls `fdatasync` again.

```mermaid
sequenceDiagram
    participant W as writer txn 4
    participant F as data file
    participant M0 as meta page 0
    participant M1 as meta page 1
    participant L as lock file
    Note over M0,M1: page 0 holds txnid 2, page 1 holds txnid 3 (current)
    W->>F: pwritev dirty pages (new copies only, at free or new page numbers)
    W->>F: fdatasync
    W->>M0: write meta: root, free DB root, last_pg, txnid 4 (O_DSYNC fd)
    Note over M0: crash before this completes: page 1 (txnid 3) still wins on open
    W->>L: mti_txnid = 4
    Note over M0,M1: page 0 holds txnid 4 (current), page 1 holds txnid 3 (previous snapshot)
```

The `MDB_NOMETASYNC` flag skips only the `O_DSYNC` on the meta. The meta then becomes durable at the
next commit's `fdatasync`, so a crash can lose the last transaction but not corrupt the file.
`MDB_NOSYNC` skips both syncs, and the OS decides when pages reach disk. The `lmdb.h` docs
(`lmdb.h:556-569`) say that a system crash can then "corrupt the database or lose the last
transactions". If the filesystem keeps write order and `MDB_WRITEMAP` is off, only durability is
lost. A process crash is harmless either way, because the kernel still holds the written pages.
bbolt's `NoSync` is the same trade.

### Experiment: the two meta pages in a hexdump

A fresh database, then three commits of one key each. I decoded `MDB_meta` with `struct`: magic
at offset 16, the main `MDB_db` at 0x80-0x87 (root), `mm_last_pg` at 0x88, `mm_txnid` at 0x90.

| After | page 0 txnid | page 0 root | page 0 last_pg | page 1 txnid | page 1 root | page 1 last_pg |
|---|---|---|---|---|---|---|
| create | 0 | none | 1 | 0 | none | 1 |
| commit 1 | 0 | none | 1 | **1** | 2 | 2 |
| commit 2 | **2** | 3 | 4 | 1 | 2 | 2 |
| commit 3 | 2 | 3 | 4 | **3** | 5 | 6 |

The writes alternate, odd ids go to page 1 and even ids to page 0. Each meta still describes a full
snapshot. Raw bytes after commit 3 (`hexdump -C`; `de c0 ef be` is `MDB_MAGIC 0xBEEFC0DE` in little
endian):

```
00000000  00 00 00 00 00 00 00 00  00 00 08 00 00 00 00 00  |  pgno 0, flags 0x08 = P_META
00000010  de c0 ef be 01 00 00 00  ...                      |  magic, version 1
00000050  04 00 00 00 00 00 00 00  ...                      |  free DB root = page 4
00000080  03 00 00 00 00 00 00 00  04 00 00 00 00 00 00 00  |  main root = 3, last_pg = 4
00000090  02 00 00 00 00 00 00 00                           |  txnid = 2
00001080  05 00 00 00 00 00 00 00  06 00 00 00 00 00 00 00  |  page 1: main root = 5, last_pg = 6
00001090  03 00 00 00 00 00 00 00                           |  txnid = 3
```

Each commit used two new pages: a new root leaf and a new free DB leaf that records "txn N freed
the previous root". With continued commits, `last_pgno` went 2, 4, 6, 7, 7, 7, 7, 7. After commit 4
the file stops growing at 8 pages, because pages freed two transactions back are reused (next
section).

### Experiment: kill -9 in the middle of bbolt writes

A Go loop commits forever. Each transaction adds 1,000 keys to bucket `c` and sets `~count` to
the number of committed batches, then prints `committed N`. I killed it with `kill -9` after a
random 0.5-2.5 s, reopened the file, and checked that `count x 1000 == keys` and that `tx.Check()`
and `bbolt check` report no errors. The next run continues from the stored count.

| Run | last line printed | reopened: txid | count | keys | consistent | `bbolt check` |
|---|---|---|---|---|---|---|
| 1 | committed 844 | 845 | 844 | 844,000 | yes | OK |
| 2 | committed 1485 | 1486 | 1485 | 1,485,000 | yes | OK |
| 3 | committed 1822 | 1823 | 1822 | 1,822,000 | yes | OK |
| 4 | committed 2459 | 2460 | 2459 | 2,459,000 | yes | OK |
| 5 | committed 2671 | 2672 | 2671 | 2,671,000 | yes | OK |
| 6 | committed 2739 | 2741 | **2740** | 2,740,000 | yes | OK |

Every reopen landed on a committed snapshot, and no batch was half there. In run 6, commit 2740
finished but the process died before it printed. That is the expected race between "durable"
and "acknowledged". My first version of this test restarted the counter at 0 after each crash and
looked inconsistent. That was a bug in the test, not in bbolt. One limit: `kill -9` kills the
process, but the kernel's page cache survives. So this shows atomic commits under a process
crash. It does not test power loss, which depends on the `fdatasync` ordering above and on the
disk honouring flushes.

## 4. Readers, MVCC, and when a freed page can be reused

**LMDB's reader table.** The lock file (`lock.mdb`) is a shared memory map holding an
`MDB_txninfo` (`mdb.c:797`): the writer mutex, a reader mutex, `mti_txnid` (last committed id),
and an array of `MDB_reader` slots. Each slot (`mdb.c:744`) holds `pid`, `tid` and `txnid`, and is
padded to a cache line so that readers on different cores do not share a line. A thread claims a
slot once, under the reader mutex, and then keeps it in thread-local storage. After that, starting
a read transaction is just this (`mdb_txn_renew0`, `mdb.c:2822-2824`):

```c
do /* LY: Retry on a race, ITS#7970. */
    r->mr_txnid = ti->mti_txnid;
while(r->mr_txnid != ti->mti_txnid);
...
meta = env->me_metas[r->mr_txnid & 1];
```

It takes no lock and makes no syscall: one store into shared memory. The reader then copies the two
root `MDB_db` records from the meta and walks pages as they were at that id. Ending the
transaction stores `-1` into the slot.

**Freed pages wait for readers.** When txn *t* replaces a page, the old page number goes into a
record in the **free DB**. The free DB is a second B+tree (`FREE_DBI = 0`) whose keys are
transaction ids and whose values are lists of page numbers (`mdb_freelist_save`, `mdb.c:3169`).
`mdb_page_alloc` (`mdb.c:2231`) reads free DB records oldest first, but only records with an id
below the oldest snapshot anyone might still use, `mdb_find_oldest` (`mdb.c:2179`):

```c
txnid_t mr, oldest = txn->mt_txnid - 1;          // the previous snapshot is always kept
for (i = ti->mti_numreaders; --i >= 0; )
    if (r[i].mr_pid) { mr = r[i].mr_txnid; if (oldest > mr) oldest = mr; }
```

A page freed by txn *t* belongs to snapshot *t-1*. With no readers, txn *t+2* may reuse it. That
is the "8 pages" steady state above: two snapshots, plus the pages in flight. With a reader on
snapshot *r*, nothing freed after *r* can be reused. The writer then takes new pages from the end
of the file instead (`txn->mt_next_pgno`).

**bbolt** keeps the freelist in memory. `freelist.Free(txid, page)` puts a page into
`pending[txid]` (`internal/freelist/shared.go:56`). Each read transaction adds its txid to
`readonlyTXIDs` in `beginTx` (`db.go:792`), under the short `metalock` mutex, so a bbolt reader
does take a Go mutex at begin and end. At the start of each write transaction,
`ReleasePendingPages` (`shared.go:141`) frees everything pending before the oldest reader. It
also calls `releaseRange` for gaps *between* readers: a page allocated and freed entirely between
two open readers is invisible to both, so it can be reused. LMDB 0.9 only looks at the oldest
reader.

```mermaid
stateDiagram-v2
    [*] --> Live: written by some txn
    Live --> Pending: txn t replaces it (CoW)
    Pending --> Waiting: a reader is older than t
    Waiting --> Free: that reader ends
    Pending --> Free: no older reader, t+1 committed
    Free --> Live: reused by a later txn
```

### Experiment: a long-running reader makes the file grow

100,000 keys with 100-byte values (13 MB of live data). Each round is one transaction that
rewrites 5,000 random values. After 20 rounds, a second process opens a read transaction and
holds it. 40 rounds later it closes, followed by 40 more rounds. `mdb_stat -r` shows the reader
slot:

```
Reader Table Status
    pid     thread     txnid
   1531408 7f067e78eb80 21
```

| Phase | after round | txnid | last_pgno | file | free pages (`mdb_stat -f`) |
|---|---|---|---|---|---|
| no reader | 1 | 2 | 5,863 | 22.9 MiB | 2,607 |
| no reader | 10 | 11 | 8,441 | 33.0 MiB | 5,180 |
| no reader | 20 | 21 | 8,447 | 33.0 MiB | 5,186 |
| reader on txn 21 | 10 | 31 | 31,503 | 123.1 MiB | 28,190 |
| reader on txn 21 | 20 | 41 | 57,175 | 223.3 MiB | 53,805 |
| reader on txn 21 | 40 | 61 | 108,396 | 423.4 MiB | 104,917 |
| reader closed | 1 | 62 | 108,396 | 423.4 MiB | 104,917 |
| reader closed | 40 | 101 | 108,396 | 423.4 MiB | 104,905 |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2b6cb0"}}}}%%
xychart-beta
    title "LMDB file size, MiB, while a reader holds txn 21"
    x-axis "write txn id" [2, 11, 21, 31, 41, 51, 61, 71, 81, 91, 101]
    y-axis "MiB" 0 --> 450
    line [22.9, 33.0, 33.0, 123.1, 223.3, 323.2, 423.4, 423.4, 423.4, 423.4, 423.4]
```

Without a reader, the file stops at 33 MiB: the live tree plus about two rounds of freed pages.
With the reader, each round adds ~2,560 pages (10 MiB) that cannot be reused. After the reader
leaves, growth stops at once because the 104,917 free pages are reused. The file **never
shrinks**, though. `mdb_copy -c` (compacting copy) wrote a 13.3 MB file (3,250 pages) from the
423 MiB one. bbolt has `bbolt compact` and etcd has `etcdctl defrag` for the same job. A reader
leaked by a crashed process would block reuse forever. `mdb_reader_check` (`mdb_reader_check0`,
`mdb.c:10403`) clears slots whose pid is dead, and `mdb_stat -rr` runs it (`mdb_stat.c:140-143`).

## 5. Splits, merges, fill factor, and overflow pages

**Splits.** A page splits when a new node does not fit. LMDB's `mdb_page_split` (`mdb.c:8813`)
normally splits at the middle key, adjusts the split point so that the new node fits, and pushes a
separator key into the parent. If the parent is full too, it splits recursively, and a new root
adds a level. bbolt splits at commit time, in `node.splitTwo` (`node.go:229`). It fills each page
up to `FillPercent x pageSize` (`node.go:237-246`), and `Bucket.FillPercent` defaults to 0.5
(`bucket.go:27`). For append-only keys, setting `FillPercent = 1.0` packs pages full, which is
bbolt's version of `MDB_APPEND`.

**Merges.** After a delete, LMDB calls `mdb_rebalance` (`mdb.c:8447`). A leaf below
`FILL_THRESHOLD = 250` (25.0%, in tenths of a percent, `mdb.c:922`) is merged with a neighbour
or borrows a key from it. A branch page is only rebalanced when it has fewer than 2 keys
(`thresh = 1`, `minkeys = 2`). bbolt rebalances once per commit, before `spill`, every node that
had a deletion. A node below `pageSize x FillPercent / 2` = 1,024 bytes (25%) or with too few keys
is merged into a sibling (`node.rebalance`, `node.go:361-372`).

### Experiment: delete 90% of the keys in one transaction

| | Depth | Branch pages | Leaf pages | Leaf fill | File after |
|---|---|---|---|---|---|
| LMDB before | 4 | 212 | 20,794 | 68% | 86.0 MB |
| LMDB after deleting 900,000 | 4 | **212** | 5,194 | ~27% (19 keys x 58 B) | **108.4 MB** |
| bbolt before | 4 | 268 | 22,860 | 68% | 139.0 MB |
| bbolt after deleting 900,000 | **3** | 64 | 3,717 | 43% | 139.0 MB |

LMDB merges leaves only until they are just above 25% full, and it leaves branch pages alone, so the
tree stays 4 levels deep. The file *grew*: the database was built in one transaction, so it had no
free pages, and copying 5,400 pages had to append them. The free DB then held a single record with
21,006 page numbers, which itself needed 42 overflow pages. bbolt's commit-time rebalance went
further: it removed a level and kept leaves 43% full. Its file did not grow, because it had 8,279
free pages to use.

**Overflow pages.** A value that is too big for a leaf goes into a run of contiguous pages
(`P_OVERFLOW`). The leaf node then stores only the first page number and sets `F_BIGDATA`
(`mdb.c:971`). The cut-off is `me_nodemax` = (4096 - 16)/2 rounded even, minus 2 = **2,038 bytes per
node** (`mdb.c:4595`), so that a leaf always holds at least 2 nodes. The run length is
`OVPAGES(size) = (16 - 1 + size) / 4096 + 1` (`mdb.c:936`). Only the first page has a header.

| Value size (8-byte keys, 100 values) | Leaf pages | Overflow pages per value |
|---|---|---|
| 1,000 B | 33 | 0 |
| 2,000 B | 99 | 0 (one value per leaf: half of each page is empty) |
| 2,020 B | 99 | 0 |
| 2,030 B | 1 | 1 |
| 4,000 B | 1 | 1 |
| 4,096 B | 1 | 2 (the 16-byte header does not fit) |
| 10,000 B | 1 | 3 |
| 100,000 B | 1 | 25 |

8 + 8 + 2,020 = 2,036 bytes fits, and 8 + 8 + 2,030 = 2,046 does not. Values just under the cut-off
are the worst case for space. Overflow runs need *contiguous* free pages, so `mdb_page_alloc` must
search the free list for a run (`mop[i-n2] == pgno+n2`). It gives up after `num * 60` tries and
appends to the end of the file. Updating one byte of a 100 KB value rewrites all 25 pages. bbolt
does the same with `Page.overflow`. Its 20,000-byte value took 1 + 4 pages in section 1. The
bbolt's maximum key size is 32,768 bytes (`MaxKeySize`, `bucket.go:14`). LMDB's
`mdb_env_get_maxkeysize` returned 511, the compile-time default.

## 6. bbolt specifics: buckets, the freelist variants, and remapping

**Buckets.** A bbolt bucket is a named B+tree. Its root page id is stored as the *value* of a key
in the parent bucket's tree, starting from `meta.root` (`InBucket{root, sequence}`). Buckets nest.
A small bucket is **inlined**: its whole leaf is stored inside the parent's value, with
`root = 0`. That saves a page for each of the many tiny buckets. `Bucket.inlineable`
(`bucket.go:879`) allows it when the root is a single leaf with no sub-buckets and its elements
total at most `pageSize/4` = 1,024 bytes (`maxInlineBucketSize`, `bucket.go:904`). In the fill experiment, `small` (10 keys) is inline
(`<pgid=0>`); `bbolt stats` reports 1 inlined bucket using 226 bytes. LMDB has the same idea
without inlining: named databases (`mdb_dbi_open`) are records in the main DB whose values are
`MDB_db` structs (`mdb.c:1066`), and they need `mdb_env_set_maxdbs`.

```mermaid
flowchart TD
    meta["meta page (txid % 2)<br/>root bucket = pgid 3, freelist = pgid 31081"] --> rb["page 3: root bucket leaf"]
    rb -- "key kv: pgid 31412" --> kv["kv bucket root (branch)<br/>4 levels, 22,860 leaves"]
    rb -- "key big: pgid 495" --> big["page 495 leaf + 4 overflow pages<br/>one 20,000 B value"]
    rb -- "key small: pgid 0" --> inl["inline bucket<br/>its leaf lives inside the value bytes"]
    meta --> fl["freelist page 31081 + 16 overflow<br/>8,279 free page ids, rewritten every commit"]
```

`tx.Commit` (`tx.go:170`) does six steps in order: `rebalance` (merge nodes under 25%), `spill`
(split, allocate new page ids, write nodes into page buffers), `commitFreelist` (unless
`NoFreelistSync`), `db.grow` if the high-water mark moved (truncate + fsync, `db.go:1223`),
`write` + `fdatasync`, and `writeMeta` + `fdatasync`.

**Two freelist types.** The default `array` (`internal/freelist/array.go`) keeps a sorted slice
of free page ids. `Allocate(n)` scans it for `n` contiguous ids (`array.go:21-61`), which is
O(free pages) per allocation. The `hashmap` type (`hashmap.go:14-20`) indexes free *spans*:
`freemaps[size]` is a set of span start ids, and `forwardMap` / `backwardMap` merge neighbours. It
finds a span of the right size in O(1), which matters when the freelist has millions of entries.
But writing the freelist page needs the ids sorted. `hashMap.freePageIds` (`hashmap.go:119`)
rebuilds and sorts them on every commit, and `Copyall` merges in the pending ids
(`shared.go:207`). In my run, with only 8,279 free pages and the freelist synced every commit,
hashmap was **3-4x slower** (223-283 vs 690-1,346 commits/s). With `NoFreelistSync` the freelist is
never written, and hashmap ran at 1,200-3,711 commits/s. The type is an option of
`bolt.Open` (`db.go:62-67`).

**A long reader blocks the remap.** `beginTx` takes `db.mmaplock.RLock()` (`db.go:801`) and holds
it until the transaction closes (`removeTx`, `db.go:875-877`). When a writer needs more space
than the current map, `db.allocate` calls `db.mmap`, which takes `mmaplock.Lock()` (`db.go:457`).
So the writer waits for every open read transaction. LMDB avoids this by mapping the maximum size
once, at the cost of choosing a map size in advance.

### Experiment: writer stall behind a reader

A fresh bbolt file. One read transaction stays open for 3 s while the writer commits 400
transactions of 1,000 x 100-byte values (`NoSync`).

```
400 commits in 5.81s, slowest commit #0 took 3.0036s, file 112.7 MiB
```

The very first commit needed to grow the map past its initial 32 KiB, and it waited exactly until
the reader closed. In an etcd member, a long range read could stall writes the same way when the
backend must grow. I infer this from the locking code. I did not test it in etcd.

## 7. Reads vs SQLite and an LSM, on the same data

The same 1M keys and values in three engines, all files in the page cache (86 MB LMDB, 59 MB
SQLite `WITHOUT ROWID` table with the key as primary key, 39 MB LevelDB after `compact_range`;
LevelDB uses Snappy compression). 200,000 random point reads (existing keys, fixed seed) and a full
ordered scan. CPU time per operation, best and median of 5 interleaved rounds, from Python:

```python
with env.begin(buffers=True) as t:          # LMDB: buffers=True returns memoryviews into the map
    for k in probe: t.get(k)
cur.execute("select v from kv where k=?", (k,)).fetchone()   # SQLite
ldb.get(k)                                                    # LevelDB (plyvel)
```

| Engine | random get, best | median | full scan per row, best | median |
|---|---|---|---|---|
| Python loop + `dict.get` (overhead floor) | 45 ns | 56 ns | - | - |
| LMDB 0.9.36 (py-lmdb) | **956 ns** | 1,105 ns | **227 ns** | 264 ns |
| SQLite 3.40.1 | 5,809 ns | 6,636 ns | 350 ns | 406 ns |
| LevelDB 1.22 (plyvel) | 8,428 ns | 9,654 ns | 261 ns | 273 ns |

The same LMDB reads from C (`mdb_get` / `MDB_NEXT` on a cursor, 1M random keys, 3 rounds, with the
`snprintf` cost of building the key subtracted):

| C, LMDB | random `mdb_get` | cursor `MDB_NEXT` |
|---|---|---|
| random-order file (depth 4) | 594-807 ns | 20-22 ns |
| sorted file (depth 3) | 594-671 ns | 12 ns |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2b6cb0"}}}}%%
xychart-beta
    title "Random point read, ns per get (Python, best of 5)"
    x-axis ["LMDB", "SQLite", "LevelDB"]
    y-axis "ns" 0 --> 9000
    bar [956, 5809, 8428]
```

Why LMDB wins point reads by 6-9x here (an inference from the code paths, not a profile):
an LMDB get is a binary search on 4 mapped pages and returns a pointer. SQLite runs a prepared
VDBE program through its pager. Its own page cache is only 2,000 KiB by default, so most pages are
re-read with `pread` from the OS cache and copied ([02-sqlite.md](02-sqlite.md), sections 1-2).
LevelDB checks the memtable and the per-file indexes, reads 4 KiB blocks into its 8 MB default block
cache, and decompresses them ([08-lsm-trees.md](08-lsm-trees.md), section 5). The SQLite number also
includes Python's statement binding, which is the largest per-call cost of the three bindings. Scans
are much closer because all three read sequentially and the Python per-row cost dominates. In C,
an LMDB cursor step is 12-22 ns.

In C, the random get costs ~600 ns for 4 page visits. The 86 MB tree is larger than the 54 MiB L3,
so the leaf visit is usually a cache miss and often a TLB miss too. The branch pages (212 x 4 KiB =
0.85 MB) stay in cache. The sorted file is a level shallower and 30% smaller, and it was 10-20%
faster.

What the LSM wins in exchange: its file is 2.2x smaller (39 vs 86 MB, with compression and full
blocks), and its random writes are sequential appends. An LMDB commit rewrites a whole root-to-leaf
path in place of free pages (section 2). I did not run a write comparison against LevelDB.

## Things that make LMDB and bbolt special

- **No recovery code at all.** Crash safety comes from never overwriting live pages and from
  writing the meta page last. Opening the file means reading two meta pages and picking the newer
  one (`mdb_env_pick_meta` is one line).
- **Zero-copy reads.** A get returns a pointer into the mmap. In C, a cursor step costs 12-22 ns
  and a random get ~600 ns on a 1M-key tree that is larger than L3.
- **Readers never wait and never cause waits in LMDB.** Starting a read is one store into a
  cache-line-padded slot in shared memory. bbolt readers take a mutex briefly, and they block a
  writer that needs to remap (3.0 s stall measured).
- **MVCC without version chains.** Old versions are just the old pages. The cost is that a
  forgotten reader pins every page freed after it: +10 MiB per write round in the test, and the
  file never shrinks.
- **Write amplification is the price.** One 48-byte insert wrote 20.2 KiB (LMDB) or 24-92 KiB
  (bbolt) to disk. Batching many keys per transaction is the main remedy. etcd batches many Raft
  entries into one bbolt commit ([16-raft-etcd.md](16-raft-etcd.md), section 2).
- **Small code.** LMDB is one 10.5k-line C file. bbolt is about 7.5k lines of Go without tests.

## Where to start reading

1. Howard Chu, *MDB: A Memory-Mapped Database and Backend for OpenLDAP* (LDAPCon 2011 paper).
   It covers the design reasons: single-level store, copy-on-write, the reader table, and the free DB.
2. `lmdb.h` in the 0.9 branch: the top comment explains the locking rules and caveats, including
   long-lived readers, `MDB_NOSYNC` and the map size.
3. `mdb.c`: `MDB_page`, `MDB_meta` and `MDB_txninfo` (lines 744-1110), then `mdb_txn_renew0`
   (2758), `mdb_page_get` (5573), `mdb_page_touch` (2494), `mdb_page_alloc` with
   `mdb_find_oldest` (2179-2400), and `_mdb_txn_commit` / `mdb_env_write_meta` (3562-4075).
4. `mdb_page_split` (8813) and `mdb_rebalance` (8447), for the B+tree mechanics.
5. bbolt `README.md`, sections "LMDB" and "Caveats & Limitations".
6. bbolt `tx.go` `Commit` (170) and `db.go` `beginTx` / `beginRWTx` / `mmap` / `meta`.
7. bbolt `node.go` (`spill`, `splitTwo`, `rebalance`), then `internal/freelist/shared.go` (pending
   pages and readers) and `array.go` vs `hashmap.go`.
8. For context: [25-cow-filesystems.md](25-cow-filesystems.md) (the same idea for whole
   filesystems), [02-sqlite.md](02-sqlite.md) (in-place B-tree plus journal or WAL), and
   [08-lsm-trees.md](08-lsm-trees.md) (the opposite trade-off).

---

[← 60. Vector search](60-vector-search.md) · [Index](README.md) · [62. Compression →](62-compression.md)

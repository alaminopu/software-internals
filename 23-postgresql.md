# PostgreSQL: processes, a heap of row versions, and a log of every change

Source read: `postgres/postgres` (GitHub mirror of the official git repo) at `eaa5961`
(2026-11-03). `configure.ac` says `20devel`, so this is the development branch after the
PostgreSQL 19 branch was cut. It was a blobless sparse clone of `src/backend/access/{heap,transam,
nbtree,common}`, `src/backend/storage/{buffer,page,ipc,lmgr}`, `src/backend/commands`,
`src/backend/optimizer`, `src/backend/postmaster`, `src/backend/tcop`, `src/backend/utils/{time,adt}`
and `src/include`.
Experiments: **PostgreSQL 15.19** from Debian 12 apt (`postgresql` + `postgresql-contrib`). I ran
it as a user-owned cluster made with `initdb` in `/tmp`, started with `pg_ctl` on port 55432 (Unix
socket only), with `shared_buffers = 64MB` and `max_parallel_workers_per_gather = 0`, so plans and
buffer counts are not split across parallel workers. Tools: the contrib extensions `pageinspect`,
`pg_buffercache`, `pg_visibility` and `pg_walinspect`, plus `pgbench`, `pg_resetwal` and `vacuumdb`.
The VM has 1 shared CPU and the data fit in RAM, so millisecond timings are warm-cache and noisy.
Cost estimates, page counts and WAL byte counts do not depend on that noise.
**Version gap:** the binary is 15 and the source is 20devel. I point out the places where the code
I read differs from what I ran.

## What it is

PostgreSQL is a client-server relational database. Many programs connect to one server over a
socket and send SQL. The server keeps the data in files of 8 KB pages and guarantees ACID
transactions. SQLite ([02-sqlite.md](02-sqlite.md)) is a library inside your process. PostgreSQL
is a separate server that many clients share at once, and nearly every internal choice comes from
that:

- **One OS process per connection.** No threads. The processes share memory: a page cache called
  **shared buffers**, a lock table, and the WAL buffers.
- **MVCC by keeping old row versions in the table.** An `UPDATE` does not overwrite the row. It
  writes a new version next to the old one and stamps the old one "deleted by transaction X". Each
  query takes a **snapshot** that says which transaction IDs it may see. Readers never block
  writers.
- **VACUUM** removes the old versions later. Because transaction IDs are 32-bit counters that wrap
  around, VACUUM must also **freeze** old rows before the counter catches up with them.
- **A write-ahead log (WAL)** records every page change before the page itself is written back.
  After each checkpoint, the first change to a page logs the whole page (a **full-page write**).
- **B-tree indexes** (Lehman & Yao style) and a **cost-based planner** that uses table statistics
  to choose among seq scan, index scan, bitmap scan and join methods.

Analogy: a ledger you never erase. To change a line, you strike it through, write down who struck
it, and add the new line under it. Each reader holds a note saying "ignore anything written after
entry 749". Once nobody is reading the old pages any more, a clerk (VACUUM) tidies them up.

Compared with the other storage designs in these notes:

| | SQLite ([02](02-sqlite.md)) | PostgreSQL | LSM: LevelDB/RocksDB ([08](08-lsm-trees.md)) |
|---|---|---|---|
| Table storage | clustered B-tree keyed by rowid | **unordered heap** of pages; every index points to (page, slot) | sorted runs (SSTables) |
| Update | rewrite the cell in its B-tree page | **append a new version** to the heap, mark the old one dead | append a new key version, merge later |
| Old versions | none in the file (journal/WAL holds page images) | **stay in the heap** until VACUUM | stay in older SSTables until compaction |
| Garbage collection | none needed | VACUUM (and on-page pruning) | compaction |
| Concurrency | one writer per file | many writers, row-level locks, snapshots | one writer queue per DB, snapshots by sequence number |
| Log | WAL of whole 4 KB pages | WAL of logical-ish records, a full page only the first time after a checkpoint | log of key/value records |

PostgreSQL sits in an odd middle position. Its heap is "update-in-place pages", like SQLite's.
Its MVCC is "append and clean up later", like an LSM. VACUUM plays the part of compaction.

```mermaid
flowchart TD
    cl["Clients<br/>psql, apps, pgbench"] -- "connect" --> pm["postmaster<br/>ServerLoop: accept, then fork"]
    pm -- "fork() per connection" --> be1["backend 1<br/>parse, plan, execute"]
    pm -- "fork()" --> be2["backend 2"]
    pm -- "fork()" --> aux["auxiliary processes<br/>checkpointer, background writer,<br/>walwriter, autovacuum launcher"]
    be1 --> shm[("Shared memory<br/>shared buffers 64 MB, buffer descriptors,<br/>WAL buffers, lock table, proc array")]
    be2 --> shm
    aux --> shm
    shm -- "dirty pages, after the WAL is flushed" --> files[("Data files<br/>base/DBOID/RELFILENODE, 8 KB pages")]
    shm -- "WAL records" --> wal[("pg_wal/<br/>16 MB segments")]
```

## 1. Processes and shared buffers

**The idea.** The **postmaster** is the parent process. It allocates the shared memory segment,
starts the helper processes, and then waits on its listen sockets. For each new connection it
`fork()`s a **backend**, and that backend serves this one client until it disconnects. The
backends do not share address space, so any state they share has to live in the shared memory
segment. The biggest part of it is **shared buffers**, PostgreSQL's own page cache, which sits on
top of the OS page cache.

Evidence:

- `ServerLoop` (`postmaster/postmaster.c:1677`) waits in `WaitEventSetWait` (`:1691`). On
  `WL_SOCKET_ACCEPT` it calls `AcceptConnection(...)` and then `BackendStartup(&s)` (`:1726`).
- `BackendStartup` (`:3599`) → `postmaster_child_launch` (`postmaster/launch_backend.c:205`), whose
  core is `pid = fork_process();` (`:222`). The child closes the postmaster's listen sockets
  (`ClosePostmasterPorts`). On Windows (`EXEC_BACKEND`) it re-execs the binary instead.
- The child ends up in `PostgresMain` (`tcop/postgres.c:4364`). Its `for (;;)` loop (`:4696`)
  reads one protocol message at a time (`firstchar = ReadCommand(&input_message);`, `:4878`).

Live, on a fresh cluster (PG 15.19). Under the postmaster:

```
    PID    PPID   RSS COMMAND
 135076  135075  5964 postgres: checkpointer
 135077  135075  5972 postgres: background writer
 135079  135075  5972 postgres: walwriter
 135080  135075  7336 postgres: autovacuum launcher
 135081  135075  7068 postgres: logical replication launcher
```

Three `psql -c "select pg_backend_pid()"` runs in a row gave PIDs 135244, 135246 and 135248: a new
process each time. The largest entries in `pg_shmem_allocations`:

| Allocation | Size |
|---|---|
| Buffer Blocks (the 8,192 pages of 8 KB) | 64 MB |
| XLOG Ctl (WAL buffers etc.) | 2,060 kB |
| Buffer Descriptors | 512 kB = 8,192 × 64 bytes (`BUFFERDESC_PAD_TO_SIZE 64`, `buf_internals.h:381`) |
| total of all allocations | 72 MB |

**What a connection costs.** pgbench `-S` (select-only) with 4 clients reached **35,658 tps** on
persistent connections. With `-C` (open a new connection for every transaction) it reached
**327 tps**, and pgbench reported an average connection time of **3.05 ms**. That makes a new
connection about 100 times more expensive than a primary-key lookup. From the code path (I did not
profile it), the cost is the fork plus backend startup: authentication, loading the catalog
caches, building a new process's memory.
This is why production setups put a pooler (PgBouncer) in front. Envoy and nginx keep
upstream connections open for a similar reason ([18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md)).

### Clock sweep: how a buffer gets evicted

Every buffer has a descriptor with a **pin count** (how many backends are using it right now) and a
**usage count** from 0 to 5 (`#define BM_MAX_USAGE_COUNT 5`, `buf_internals.h:144`). Both fields
are packed into one atomic `state` word, which is a `pg_atomic_uint64` in this source
(`buf_internals.h:344`). Pinning a buffer raises its usage count by one, up to the cap
(`PinBuffer`, `bufmgr.c:3297`; "Default case: increase usagecount unless already max", `:3338`).
When a backend needs a free buffer, it runs the clock (`StrategyGetBuffer`, `freelist.c:184`):

```mermaid
flowchart TD
    start["Need a buffer for page P"] --> tick["ClockSweepTick: atomic fetch_add on nextVictimBuffer<br/>freelist.c:110"]
    tick --> pinned{"refcount > 0?<br/>(pinned by someone)"}
    pinned -- "yes" --> tick
    pinned -- "no" --> uc{"usage_count > 0?"}
    uc -- "yes: CAS usage_count - 1" --> tick
    uc -- "no" --> take["Victim found: pin it"]
    take --> dirty{"dirty?"}
    dirty -- "yes" --> flush["FlushBuffer: XLogFlush up to the page LSN first,<br/>then write the page (bufmgr.c:4591)"]
    dirty -- "no" --> reuse["Read page P into it"]
    flush --> reuse
```

A page that is read often keeps a usage count near 5, so the clock hand has to pass it five times
before it can be evicted. That makes clock sweep a cheap approximation of LRU with frequency
counting. In the source I read, the clock is the only path: `grep firstFreeBuffer` finds nothing.
PG 15, which I ran, still checks a free list of never-used buffers before it runs the clock
(`StrategyControl->firstFreeBuffer`, REL_15_STABLE `freelist.c:182`), and its descriptor `state`
is a 32-bit atomic, not a 64-bit one.

**Ring buffers protect the cache from big scans.** A seq scan of a table larger than a quarter of
shared buffers (`scan->rs_nblocks > NBuffers / 4`, `heapam.c:398`) uses a private **ring** of
buffers (`BAS_BULKREAD`, `ring_size_kb = 256`, `freelist.c:461`; in the newer source the ring
can grow for async I/O). Pages read through a ring get usage count at most 1 ("Ring buffers
shouldn't evict others from pool", `bufmgr.c:3346`). Measured after a restart:

| Workload | Buffers it left in the 8,192-buffer cache | Usage counts |
|---|---|---|
| 3 × `count(*)` on a 116 MB table (14,894 pages) | **96** (32 per scan) | all 1 |
| 6 × `count(*)` on a 3.5 MB table (443 pages) | 443 (the whole table) | all **5** |

`EXPLAIN (BUFFERS)` for the three big scans showed `read=14894`, then `hit=32 read=14862`, then
`hit=64 read=14830`. Each scan reuses its own 32-buffer ring (256 kB / 8 kB) and finds the
leftover ring pages of the earlier scans. A full table scan cannot push the hot pages of a small
table out of the cache.

## 2. The heap page and the tuple header

**The idea.** A table is a plain array of 8 KB pages with no order (a **heap**). A row is found by
its **TID** or `ctid` = (page number, line pointer number). Indexes store TIDs. Each page has a
small header, then an array of 4-byte **line pointers** that grows from the front, then free space,
then the tuples, which are filled in from the end. SQLite pages use the same "pointers grow down,
cells grow up" layout ([02-sqlite.md](02-sqlite.md), section 2). The difference is that a
PostgreSQL TID never changes while the row version exists, so indexes can point straight at it.

| Part | Definition | Size |
|---|---|---|
| `PageHeaderData` | `pd_lsn` (last WAL record that changed this page), `pd_checksum`, `pd_lower`, `pd_upper`, `pd_special`, `pd_prune_xid` (`bufpage.h:184`) | 24 B |
| `ItemIdData` (line pointer) | `lp_off:15, lp_flags:2, lp_len:15` (`itemid.h:25`); flags `LP_UNUSED`, `LP_NORMAL`, `LP_REDIRECT`, `LP_DEAD` (`:38-41`) | 4 B each |
| `HeapTupleHeaderData` | `t_xmin`, `t_xmax`, `t_cid`, `t_ctid`, `t_infomask2`, `t_infomask`, `t_hoff` (`htup_details.h:122-181`, comment: `/* ^ - 23 bytes - ^ */`) | 23 B, padded to 24 |
| special space | empty for heap pages. B-tree pages keep their sibling links here | 0 B for heap |

On a real page with two rows of `(id int primary key, owner text, balance int)`, `page_header()`
reports `lower=32` (24-byte header + 2 line pointers), `upper=8112` and `special=8192`. Line
pointer 1 is (offset 8152, length 40) and line pointer 2 is (8112, 36). The tuples fill in from
the end of the page. Tuple 1 is 40 bytes: a 24-byte header, a 4-byte int, `'alice'` as a 1-byte varlena
header plus 5 bytes, 2 bytes of alignment padding, and a 4-byte int. So the per-row overhead is
24 + 4 = **28 bytes** before any data. A table of narrow rows is mostly headers.

The fields that matter for MVCC:

- **`t_xmin`**: the transaction that inserted this version.
- **`t_xmax`**: the transaction that deleted or updated it (0 if none). A row lock also uses it.
- **`t_ctid`**: the TID of this version itself, or of the **newer version** if the row was updated.
  Following `t_ctid` gives the update chain.
- **`t_infomask` hint bits**: `HEAP_XMIN_COMMITTED 0x0100`, `HEAP_XMIN_INVALID 0x0200`,
  `HEAP_XMAX_COMMITTED 0x0400`, `HEAP_XMAX_INVALID 0x0800` (`htup_details.h:204-208`). They cache
  "did that transaction commit?" so later readers don't have to look it up in `pg_xact`.
- **`t_infomask2`**: `HEAP_HOT_UPDATED 0x4000`, `HEAP_ONLY_TUPLE 0x8000` (`:295-296`), see section 4.

### Experiment: xmin, xmax and ctid on UPDATE

`heap_page_items(get_raw_page('acct', 0))` from `pageinspect`, right after the two inserts (xid 731):

```
 lp | lp_off | lp_flags | lp_len | t_xmin | t_xmax | t_ctid |    t_infomask
----+--------+----------+--------+--------+--------+--------+------------------
  1 |   8152 |        1 |     40 |    731 |      0 | (0,1)  | 0000100000000010
  2 |   8112 |        1 |     36 |    731 |      0 | (0,2)  | 0000100000000010
```

`t_infomask` bit 0x0800 = `HEAP_XMAX_INVALID`: nobody has deleted these rows. Then
`update acct set balance = balance - 10 where id = 1` ran as xid 733 (my `txid_current()` call used
732):

```
 lp | lp_off | lp_flags | lp_len | t_xmin | t_xmax | t_ctid | hot_upd | heap_only
----+--------+----------+--------+--------+--------+--------+---------+-----------
  1 |   8152 |        1 |     40 |    731 |    733 | (0,3)  | t       | f
  2 |   8112 |        1 |     36 |    731 |      0 | (0,2)  | f       | f
  3 |   8072 |        1 |     40 |    733 |      0 | (0,3)  | f       | t
```

The old version (lp 1) is still there. It now has `xmax = 733`, and its `ctid` points to the new
version at (0,3). The new version has `xmin = 733`. The row has two physical copies until VACUUM
or pruning removes the old one. SQLite would have rewritten the cell in place.

## 3. Snapshots and visibility: `HeapTupleSatisfiesMVCC`

**The idea.** A **snapshot** is three things (`utils/snapshot.h:153-165`):

- `xmin`: "all XID < xmin are visible to me" (if they committed);
- `xmax`: "all XID >= xmax are invisible to me";
- `xip[]`: the XIDs between them that were still running when the snapshot was taken.

`GetSnapshotData` (`storage/ipc/procarray.c:2114`) builds it by scanning the shared array of running
transactions. `XidInMVCCSnapshot` (`utils/time/snapmgr.c:1933`) answers "was this XID still
running as far as my snapshot is concerned?". It does two range checks first (`< xmin` means
no, `>= xmax` means yes, `:1944-1948`), and only then searches `xip[]`.

`HeapTupleSatisfiesMVCC` (`access/heap/heapam_visibility.c:939`) applies that to a tuple. Simplified:

```mermaid
flowchart TD
    a["tuple: xmin, xmax, hint bits"] --> b{"xmin committed?<br/>hint bit, else pg_xact lookup"}
    b -- "aborted" --> inv["invisible"]
    b -- "it is my own transaction" --> own["visible if inserted by an earlier command (cmin < curcid)<br/>and not deleted by an earlier command"]
    b -- "committed" --> c{"XidInMVCCSnapshot(xmin)?<br/>(still running for me)"}
    c -- "yes" --> inv
    c -- "no" --> d{"xmax set and not just a lock?"}
    d -- "no" --> vis["VISIBLE"]
    d -- "yes" --> e{"deleted before my snapshot?<br/>xmax committed and<br/>not in my snapshot"}
    e -- "yes" --> inv
    e -- "no" --> vis
```

When the code first finds out that `xmin` committed or aborted, it stores the answer as a hint bit
on the tuple (`SetHintBitsExt(tuple, buffer, HEAP_XMIN_COMMITTED, ...)`, `:1008`). That is why a
plain `SELECT` can dirty pages. (`SetHintBitsExt` and the batched `HeapTupleSatisfiesMVCCBatch`
at `:1692` are newer than PG 15, but the logic is the same.) A **frozen** tuple has both
XMIN bits set (`HEAP_XMIN_FROZEN`, `htup_details.h:206`) and counts as "committed long ago" with
no XID check at all (`:1021`).

### Experiment: two sessions, two snapshots

I ran two `psql` sessions at the same time, sequenced with `pg_sleep`. `txid_current_snapshot()`
prints `xmin:xmax:xip-list`.

```mermaid
sequenceDiagram
    participant A as Session A (REPEATABLE READ)
    participant H as Heap page of acct
    participant B as Session B
    A->>H: t=0 BEGIN, snapshot 749:749:, reads balance 70
    B->>H: t=0.5 BEGIN, xid 749, UPDATE balance=999
    Note over H: old version (0,5) gets xmax=749<br/>new version (0,4) has xmin=749
    B->>H: COMMIT
    A->>H: t=2 same snapshot 749:749:, still reads 70
    Note over A: xid 749 >= snapshot xmax,<br/>so the new version is invisible<br/>and the old one is still visible
    A->>H: COMMIT, new transaction, snapshot 750:750:, reads 999
```

The real output from session A:

```
            who            |   snap   | bal
---------------------------+----------+-----
 A t=0                     | 749:749: |  70
 A t=2 (after B committed) | 749:749: |  70
 A t=2 new txn             | 750:750: | 999
```

Inside A's transaction, `select ctid, xmin, xmax` showed it reading `(0,5) | 735 | 749 | 70`. It
was looking at the old version, whose `xmax` is the committed transaction 749. That is fine,
because 749 is "in the future" for A's snapshot.

Second run, with a transaction still in progress. Session B (xid 750) updated the row and slept
1.5 s before committing. Session C took xid 751 and committed at once. A ran in READ COMMITTED
mode, which takes a new snapshot for every statement:

```
A RC stmt1|750:752:750|999     <- xmin 750, xmax 752, xip = {750}: B running, C (751) visible
A RC stmt2|752:752:|500        <- B committed: new snapshot, new value
```

So READ COMMITTED and REPEATABLE READ use the same visibility function. The difference is when
the snapshot is taken: once per statement, or once per transaction. No reader took a lock, and
B's writer never waited. SQLite in WAL mode gets "readers don't block the writer" by letting readers
keep reading old *pages* from the WAL. PostgreSQL gets it by keeping old *rows* in the table
itself. LevelDB does the same thing with sequence numbers on keys
([08-lsm-trees.md](08-lsm-trees.md)).

## 4. HOT: updates that don't touch the indexes

**The idea.** With a new version for every update, each `UPDATE` would also need a new entry in
**every index**, pointing to the new TID. **Heap-Only Tuples** avoid that when (a) no indexed
column changed, and (b) the new version fits on the **same page**. The index keeps pointing to
the old line pointer. The old version is marked `HEAP_HOT_UPDATED`, the new one `HEAP_ONLY_TUPLE`,
and readers follow `t_ctid` along the chain inside the page. README.HOT: "The Heap Only Tuple (HOT)
feature eliminates redundant index entries and allows the re-use of space taken by DELETEd or
obsoleted UPDATEd tuples without performing a table-wide vacuum."

Evidence: `heap_update` (`heapam.c:3269`) works out the modified columns
(`HeapDetermineColumnsInfo`, `:3454`). Then:

```c
if (newbuf == buffer)                        /* heapam.c:4080 */
{
    ...
    if (!bms_overlap(modified_attrs, hot_attrs))
    {
        use_hot_update = true;
```

**Pruning** is the second half. When a backend reads a page whose free space is under
`Max(fillfactor target, BLCKSZ / 10)`, `heap_page_prune_opt` (`pruneheap.c:272`, `:319-323`)
removes dead chain members right away. The chain's root line pointer becomes an `LP_REDIRECT` to
the live member, so the index entry stays valid without any index work.

### Experiment: a HOT chain and its redirect

The same `acct` table after two more balance updates (xids 734 and 735):

```
 lp | lp_off | lp_flags | lp_len | t_xmin | t_xmax | t_ctid | hot_upd | heap_only
----+--------+----------+--------+--------+--------+--------+---------+-----------
  1 |   8152 |        1 |     40 |    731 |    733 | (0,3)  | t       | f
  2 |   8112 |        1 |     36 |    731 |      0 | (0,2)  | f       | f
  3 |   8072 |        1 |     40 |    733 |    734 | (0,4)  | t       | t
  4 |   8032 |        1 |     40 |    734 |    735 | (0,5)  | t       | t
  5 |   7992 |        1 |     40 |    735 |      0 | (0,5)  | f       | t
```

The primary key index still has only two entries, `(0,1)` for id 1 and `(0,2)` for id 2
(`bt_page_items('acct_pkey', 1)`). After `VACUUM acct`:

```
 lp | lp_off | lp_flags | lp_len | t_xmin | t_xmax | t_ctid
----+--------+----------+--------+--------+--------+--------
  1 |      5 |        2 |      0 |        |        |          <- LP_REDIRECT to lp 5
  2 |   8152 |        1 |     36 |    731 |      0 | (0,2)
  3 |      0 |        0 |      0 |        |        |          <- LP_UNUSED, reusable
  4 |      0 |        0 |      0 |        |        |
  5 |   8112 |        1 |     40 |    735 |      0 | (0,5)
```

```mermaid
flowchart TD
    idx["B-tree entry: key 1 points to TID (0,1)"] --> lp1["lp 1: LP_REDIRECT, points to lp 5<br/>(was: xmin 731, xmax 733)"]
    lp1 --> lp5["lp 5: live tuple, xmin 735<br/>HEAP_ONLY_TUPLE, balance 70"]
    gone["lp 3, lp 4: LP_UNUSED<br/>dead versions 733 and 734 removed by pruning"]
    lp1 -. "chain members in between were freed" .-> gone
    idx2["B-tree entry: key 2 points to (0,2)"] --> lp2["lp 2: normal tuple, bob"]
```

Then `update acct set id = 3 where id = 2` changes an indexed column. It is not HOT: the new tuple
(lp 3) has `heap_only = f`, and the index gained a third entry `(0,3) | 03 00 ...`.

### How much HOT matters: fillfactor

Below, each run updates every row of a 100,000-row table (`id int primary key, v int, pad text`)
once, changing only `v`. The `fillfactor` table option leaves free space on each page for HOT:

| fillfactor | HOT updates (of 100,000) | heap pages after | index pages after | WAL written |
|---|---|---|---|---|
| 100 | 0 | 3,077 | 551 | 30.1 MB |
| 90 | 10,170 | 3,218 | 551 | 27.7 MB |
| 70 | 41,306 | 3,450 | 551 | 21.0 MB |
| 50 | **100,000** | 3,125 | **276** | **7.2 MB** |

At fillfactor 50 every update stayed on its page. The index did not grow, and the WAL was 4.2
times smaller. At 100 every update moved to a new page, the heap doubled, and the index doubled
(276 to 551 pages). Under pgbench (section 8), 88.5% of `pgbench_accounts` updates and 100% of the
`branches`/`tellers` updates were HOT, even at the default fillfactor 100. My explanation: pgbench
updates the same rows over and over, so pruning keeps freeing room on the same pages.

## 5. VACUUM, the visibility map, and transaction ID wraparound

**The idea.** VACUUM is PostgreSQL's garbage collector for row versions. `heap_vacuum_rel`
(`vacuumlazy.c:624`) → `lazy_scan_heap` (`:1278`) runs in three phases:

1. **Scan the heap.** Prune each page and collect the TIDs of dead items (`lazy_scan_prune`,
   `:2034`, which calls `heap_page_prune_and_freeze`, `pruneheap.c:1147`).
2. **Vacuum the indexes.** Delete every index entry that points at a collected TID. This means a
   full scan of each index (`lazy_vacuum`, `:2382`).
3. **Vacuum the heap again.** Mark those line pointers `LP_UNUSED` (`lazy_vacuum_heap_rel`, `:2653`).

Phase 2 is skipped when under 2% of pages have dead items (`BYPASS_THRESHOLD_PAGES 0.02`, `:187`).
Plain VACUUM does not give space back to the OS, except for empty pages at the very end of the file
(`should_attempt_truncation`, `:3171`). The freed space is reused by later inserts.
`VACUUM FULL` rewrites the whole table under an exclusive lock.

**Autovacuum** starts a VACUUM when `n_dead_tup > vac_base_thresh + vac_scale_factor * reltuples`
(`postmaster/autovacuum.c:3288`), which with the defaults is 50 + 0.2 × rows. The newer source can
also cap this with `autovacuum_vacuum_max_threshold` (`:3289`). PG 15 has no such cap.

### Experiment: dead tuples grow, VACUUM reclaims them

A 100,000-row table with `autovacuum_enabled = off` and fillfactor 100, then `update t set v = v + 1`
(every row) three times, then VACUUM, then one more full update:

| Step | `n_dead_tup` | heap | heap pages | pkey index |
|---|---|---|---|---|
| after insert + VACUUM | 0 | 12 MB | 1,539 | 2,208 kB |
| update #1 | 100,000 | 24 MB | 3,077 | 4,408 kB |
| update #2 | 200,000 | 36 MB | 4,615 | 4,408 kB |
| update #3 | 299,971 | 48 MB | 6,153 | 5,448 kB |
| `VACUUM` | 0 | 48 MB | 6,153 | 5,448 kB |
| update #4 | 100,000 | **48 MB** (reused free space) | 6,153 | 5,448 kB |
| `VACUUM` | 0 | 48 MB | 6,153 | 5,448 kB |
| `VACUUM FULL` | 0 | **12 MB** | 1,539 | 2,208 kB |

`VACUUM (VERBOSE)` after update #3 (0.10 s elapsed, everything in cache):

```
tuples: 100000 removed, 100000 remain, 0 are dead but not yet removable
removable cutoff: 762, which was 0 XIDs old when operation ended
index scan needed: 4615 pages from table (75.00% of total) had 299937 dead item identifiers removed
WAL usage: 12987 records, 0 full page images, 1979546 bytes
```

"100000 removed" but "299937 dead item identifiers": my reading is that the other ~200,000 versions
had already been pruned to `LP_DEAD` stubs by on-access pruning during updates #2 and #3, so
VACUUM only needed to remove their index entries and line pointers. This is an inference from the
counters, not something I traced. The same UPDATE pattern on a SQLite table would leave the file at
its original size, because SQLite rewrites cells in place. In an LSM tree each overwrite costs space
until compaction, which is the same "space amplification" as this 4× bloat
([08-lsm-trees.md](08-lsm-trees.md), section 6).

### The visibility map

The **visibility map** (VM) is a separate file fork that stores 2 bits per heap page
(`BITS_PER_HEAPBLOCK 2`, `VISIBILITYMAP_ALL_VISIBLE 0x01`, `VISIBILITYMAP_ALL_FROZEN 0x02`,
`visibilitymapdefs.h:17-21`). That is 32,768 heap pages per 8 KB VM page. VACUUM sets the bits. Any
change to a page clears them. Two features depend on it: **index-only scans** skip the heap fetch
for all-visible pages, and VACUUM skips all-visible pages (and aggressive VACUUM skips
all-frozen ones).

Measured with `pg_visibility` on a 50,000-row, 222-page table with an index:

| Step | VM fork | all-visible pages | all-frozen pages | `select id where id < 20000` |
|---|---|---|---|---|
| after insert | 0 bytes | 0 | 0 | Bitmap Heap Scan, `Heap Blocks: exact=89` |
| after `VACUUM` | 8,192 bytes | 222 | 0 | **Index Only Scan, `Heap Fetches: 0`** |
| after updating 2 rows | | 219 | 0 | |
| after `VACUUM (FREEZE)` | | 220 | 220 | |

After the freeze, two pages stayed not all-visible. The VERBOSE output says why: `index scan
bypassed: 2 pages from table (0.90% of total) have 2 dead item identifiers`. That is the 2% bypass
rule at work. The dead line pointers stay until a later VACUUM, and pages that hold them can't be
all-visible.

### Freezing and wraparound

**The idea.** XIDs are 32-bit (`typedef uint32 TransactionId;`, `c.h:859`) and compared **modulo
2³²**: `diff = (int32) (id1 - id2); return (diff < 0);` (`TransactionIdPrecedes`,
`access/transam.h:264-276`). Every XID therefore sees about 2.1 billion XIDs as "the past" and 2.1
billion as "the future". A row whose `xmin` falls more than 2³¹ behind the current XID would
suddenly look like it came from the future, and it would vanish. **Freezing** prevents this. VACUUM
sets `HEAP_XMIN_FROZEN` on old tuples, which means "older than every snapshot, forever". It then
moves the table's `pg_class.relfrozenxid` forward. The limits are computed in `SetTransactionIdLimit`
(`access/transam/varsup.c`):

```c
xidWrapLimit = oldest_datfrozenxid + (MaxTransactionId >> 1);   /* :384 */
xidStopLimit = xidWrapLimit - 3000000;                           /* :400 */
xidWarnLimit = xidWrapLimit - 100000000;                         /* :414, PG 15: 40000000 */
xidVacLimit  = oldest_datfrozenxid + autovacuum_freeze_max_age;  /* :433, default 200M */
```

Freeze on a real tuple (`pageinspect`, before and after `VACUUM (FREEZE)`):

```
 lp | t_xmin |    t_infomask    | frozen
  1 |    765 | 0000100100000000 | f        <- 0x0900: XMAX_INVALID | XMIN_COMMITTED
  1 |    765 | 0000101100000000 | t        <- 0x0B00: XMIN_COMMITTED | XMIN_INVALID = FROZEN
```

`t_xmin` stays 765. Freezing only sets the two bits, which keeps the original XID around for
debugging. `relfrozenxid` moved 765 → 768, and `age(relfrozenxid)` went from 3 to 0.

### Experiment: driving a cluster into wraparound protection

On the stopped cluster I used `pg_resetwal -x 2144484343` to move the next XID to just before the
stop limit. That needs a zeroed `pg_xact/07FD` segment first, because one segment covers 1,048,576
XIDs. The oldest `datfrozenxid` was 716, so `xidWrapLimit` = 716 + 2,147,483,647 = 2,147,484,363.
There are four stages:

| Stage | XID age | What happens |
|---|---|---|
| normal | below `autovacuum_freeze_max_age` (200M) | regular autovacuum |
| forced | past `xidVacLimit` | "start trying to force autovacuum cycles" (`varsup.c:105`). The docs say this happens even with `autovacuum = off` |
| warn | past `xidWarnLimit` | every new XID logs a WARNING |
| stop | within 3M of wrap | new XIDs refused. VACUUM still works and moves `datfrozenxid` forward |

Restarting showed `WARNING: database "template1" must be vacuumed within 3000020 transactions`.
That number is 2,147,484,363 − 2,144,484,343. I then ran 25 one-row insert transactions: **19**
succeeded, each with a warning counting down from 3,000,019 to 3,000,001, and the rest failed with:

```
ERROR:  database is not accepting commands to avoid wraparound data loss in database "template1"
HINT:  Stop the postmaster and vacuum that database in single-user mode.
```

That is exactly the `- 3000000` stop limit. `vacuumdb --all --freeze` still works in this state,
because VACUUM doesn't need an XID. It took 1.1 s on these small databases. Afterwards every
`datfrozenxid` was 2,144,484,363 (age 0), and inserts worked again. `template0` does not accept
connections, but it was frozen too. I assume the anti-wraparound autovacuum did that, since it
also processes databases that don't allow connections. The 20devel source has changed the HINT to
"Execute a database-wide VACUUM in that database." (`varsup.c:149`). Single-user mode is no longer
the advice.

## 6. The WAL, checkpoints and full-page writes

**The idea.** Before a dirty page may be written to its data file, the WAL records describing its
changes must be flushed to `pg_wal`. Each page stores the LSN of the last record that changed it
(`pd_lsn`). `FlushBuffer` calls `XLogFlush(recptr)` up to that LSN before writing the page
(`bufmgr.c:4591`). The comment above it names the "rule that log updates must hit disk before any of
the data-file changes they describe do". A commit flushes its commit record (`XLogFlush(XactLastRecEnd)`,
`xact.c:1548`), and that flush is the moment the commit becomes durable. The data pages can be
written much later by the background writer or the checkpointer.

A WAL record (`XLogRecord`, `access/xlogrecord.h:41`) has a 24-byte header: `xl_tot_len`, `xl_xid`,
`xl_prev`, `xl_info`, `xl_rmid` and `xl_crc`. Block references and the operation's data follow.
Each record belongs to a **resource manager** (Heap, Heap2, Btree, Transaction ...), which knows how
to replay it.

**Checkpoints and full-page writes.** A checkpoint (`CreateCheckPoint`, `xlog.c:7692`) writes out
all dirty buffers (`CheckPointBuffers` → `BufferSync`, `bufmgr.c:3577`). It records a **redo
pointer**, the place where crash recovery starts. The danger is a *torn page*: an 8 KB page written
as 2 × 4 KB OS pages, with only one half on disk when the power fails. A delta record cannot be
replayed onto a half-old, half-new page. So after each checkpoint, the first record that touches a
page includes the whole page image (`xloginsert.c:698`):

```c
needs_backup = (page_lsn <= RedoRecPtr);
```

The rule: the page was last changed before the current checkpoint's redo point, so this is its
first change since then. Log the full image.

```mermaid
sequenceDiagram
    participant B as Backend
    participant WB as WAL buffers
    participant W as pg_wal on disk
    participant SB as Shared buffer of page 4
    participant D as Data file
    Note over SB,D: CHECKPOINT: redo pointer = R, all dirty pages written
    B->>SB: UPDATE row on page 4, page LSN is before R
    B->>WB: Heap UPDATE record plus FULL PAGE IMAGE about 7 KB
    B->>SB: set page LSN to the new record
    B->>WB: second UPDATE on page 4, LSN after R, delta only about 70 B
    B->>W: COMMIT record, XLogFlush, fsync
    Note over B,W: the transaction is now durable
    SB->>D: later: bgwriter or next checkpoint writes the page,<br/>after XLogFlush up to its LSN
```

### Experiment: WAL bytes per change, before and after a checkpoint

I measured each change with `pg_current_wal_lsn()` before and after, and checked records with
`pg_get_wal_records_info()` from `pg_walinspect`.

**Single-row inserts** into a table that already had 1,000 rows, starting right after `CHECKPOINT`:

| | WAL bytes | records |
|---|---|---|
| insert #1 after checkpoint | **10,840** | Heap2 PRUNE of a `pg_proc` page with FPW (7,187 B), Heap INSERT **with FPW** (3,578 B, of which a 3,524 B page image), COMMIT (34 B) |
| insert #2 | 112 | Heap INSERT 65 B + COMMIT 34 B, plus alignment |
| insert #3 | 112 | same |

The page image is 3,524 bytes, not 8,192. The record leaves out the empty "hole" between
`pd_lower` and `pd_upper` (`hole: offset: 412, length: 4668`). Something in that first statement
also pruned a page of the system catalog `pg_proc` (rel 1255), and that cost its own full-page
image. My guess is a catalog lookup while parsing or planning, which would trigger on-access
pruning. Either way, reading a page can generate WAL.

**Updating 2,000 rows spread over all 274 pages** of a 20,000-row table (only a non-indexed int
changes, so all updates are HOT):

| Run | WAL bytes | full-page images |
|---|---|---|
| 1st update after `CHECKPOINT` | **2,184,624** | 274 images, 2,034,176 bytes |
| same update again, no checkpoint in between | **168,632** | 0 (2,000 HOT_UPDATE records of 71 B + 274 PRUNE) |
| 1st after checkpoint, `wal_compression = lz4` | 453,568 | 274, compressed |
| 1st after checkpoint, `full_page_writes = off` | 171,504 | 0 |

```mermaid
xychart-beta
    title "WAL bytes, one 2,000-row UPDATE"
    x-axis ["after checkpoint", "repeat", "after ckpt + lz4", "after ckpt, fpw off"]
    y-axis "WAL bytes" 0 --> 2300000
    bar [2184624, 168632, 453568, 171504]
```

Full-page images made the first pass **13 times** larger than the second. That is why a short
`checkpoint_timeout` costs WAL volume, and why a write-heavy system sees a WAL spike right after
each checkpoint. Caveat: my `pad` column is 60 copies of one letter, so lz4's 4.8× is better than
real data would get. A bulk `INSERT ... SELECT` of 100,000 rows of `(int, int, 60-char text)` cost
**128.4 WAL bytes per row**.

Compared with SQLite's WAL, which always logs whole pages (8 frames of 4 KB for a 1,000-row update in
[02-sqlite.md](02-sqlite.md)): PostgreSQL logs small deltas and pays for a full page only once per
page per checkpoint. Unlike an LSM tree's log, PostgreSQL's WAL is not the final home of the data.
It is truncated once a checkpoint has made the data files consistent.

## 7. B-tree indexes

**The idea.** `nbtree` is a **Lehman & Yao** B+tree. README: "Compared to a classic B-tree, L&Y adds
a right-link pointer to each page, to the page's right sibling. It also adds a "high key" to each
page, which is an upper bound on the keys that are allowed on that page." If a reader arrives at
a page after a concurrent split, it sees `search key > high key` and moves right
(`_bt_moveright`, `nbtsearch.c:244`). So a descent holds at most one page lock at a time. Leaf
entries are `(key, heap TID)`. In B-tree version 4 (PG 12 and later, per the release notes;
`bt_metap` below shows `version 4`) the heap TID is part of the key, so even duplicate keys are
unique, sorted entries.

Key functions: `_bt_search` (`nbtsearch.c:102`) descends, `_bt_binsrch` (`:346`) searches within a
page, `_bt_doinsert` (`nbtinsert.c:105`) inserts, `_bt_split` (`:1487`) splits a page, and
`_bt_findsplitloc` (`nbtsplitloc.c:130`) picks the split point. Leaves are filled to
`BTREE_DEFAULT_FILLFACTOR 90` (`nbtree.h:201`), or 96 when all keys are equal. Before splitting a
full leaf, the insert code tries three ways to make room: delete entries already known to be dead
(`_bt_simpledel_pass`, `nbtinsert.c:2857`), **bottom-up deletion** of old versions that piled up
from non-HOT updates (`_bt_bottomupdel_pass`, `nbtdedup.c:309`), and **deduplication**
(`_bt_dedup_pass`, `nbtdedup.c:59`), which merges equal keys into one posting-list tuple.

### Experiment: the shape of a 1-million-row index

`create index on b(id)` for `id` = 1..1,000,000 (int4):

```
bt_metap:      root 290, level 2              -> 3 levels: root, 1 internal level, leaves
root page:     type r, 10 items, btpo_level 2
leaf page 1:   type l, 367 live items, avg 16 B each, 808 B free, next = page 2
size:          2,745 pages, 21 MB
```

```mermaid
flowchart TD
    meta["Meta page 0<br/>root = 290, level = 2"] --> root["Root page 290, level 2<br/>10 downlinks: minus-infinity, 103945, 207889, ..."]
    root --> i1["Internal page 3, level 1<br/>about 273 downlinks"]
    root --> i2["Internal page 289, level 1"]
    i1 --> l1["Leaf page 1<br/>high key 367, then 366 entries (1, TID 0,1) ... (366, TID ...)"]
    i1 --> l2["Leaf page 2<br/>keys 367 ..."]
    l1 -- "right-link btpo_next" --> l2
    l2 -- "right-link" --> l3["next leaf ..."]
```

Item 1 of each non-rightmost page is the **high key**. On leaf 1 it is `6f 01 00 00` = 367, the
first key that belongs on the next page. The root's first item has no key (`itemlen 8`): it is the
"minus infinity" downlink. "About 273" is my arithmetic: 2,745 pages − meta − root − 10 internal
pages = 2,733 leaves over 10 internal pages. The other root keys are taken from the `data` bytes (`09 96 01 00` =
103,945). A point lookup `where id = 777777` read 3 index pages and 1 heap page (`Buffers: shared
hit=1 read=2` on the index node).

**Deduplication**, on a column with only 10 distinct values in 1,000,000 rows:

| Index | Pages | Size |
|---|---|---|
| `b(k)`, deduplication on (default since PG 13) | 850 | 6.8 MB |
| `b(k) with (deduplicate_items = off)` | 2,749 | 21 MB |

The deduplicated leaf tuples are 808 bytes, each holding a key and a posting list of **132 heap
TIDs** (`cardinality(tids)` in `bt_page_items`). That is 3.2× smaller. SQLite indexes are also
B-trees, but a SQLite index entry holds the rowid, while a PostgreSQL entry holds a physical TID.
This is why PostgreSQL must touch every index when a row moves (non-HOT update), and why
VACUUM must clean every index.

## 8. The cost-based planner: statistics, EXPLAIN ANALYZE, and plan flips

**The idea.** For each table the planner builds *paths* (seq scan, index scan, bitmap scan, index-only
scan), then join paths. It costs each one in abstract units: `seq_page_cost = 1`,
`random_page_cost = 4`, `cpu_tuple_cost = 0.01`, `cpu_operator_cost = 0.0025`, and keeps the cheapest.
The inputs are `pg_class.relpages/reltuples` and the per-column **statistics** in `pg_statistic`
(the `pg_stats` view). ANALYZE samples `300 × statistics_target` rows (`analyze.c:2024`),
which is 30,000 rows by default, and stores the null fraction, `n_distinct`, the **most common
values** with their frequencies (MCV), a 100-bucket **histogram**, and the **correlation**
between value order and physical order.

Evidence:

- `cost_seqscan` (`optimizer/path/costsize.c:271`): `disk_run_cost = spc_seq_page_cost * baserel->pages;`
  and `cpu_run_cost = cpu_per_tuple * baserel->tuples;`.
- `cost_index` (`:546`) estimates heap page fetches with the Mackert–Lohman formula (`:647`). It
  then blends a worst case (every fetch random) and a best case (sequential) by the squared
  correlation: `run_cost += max_IO_cost + csquared * (min_IO_cost - max_IO_cost);` (`:787`).
- Selectivity: `var_eq_const` (`utils/adt/selfuncs.c:368`) uses the MCV list.
  `ineq_histogram_selectivity` (`:1115`) handles `<` and `>`. When there are no statistics, it
  falls back to `DEFAULT_EQ_SEL 0.005` and `DEFAULT_INEQ_SEL 0.3333` (`selfuncs.h:34-37`).

### Experiment: seq scan vs bitmap vs index scan as selectivity changes

The table `p` has 1,000,000 rows and 12,346 pages. `r` is a random int in 0..1M (correlation 0.004),
`id` is 1..1M in physical order (correlation 1). Query: `select count(pad) from p where r < X`. For
each X I recorded the plan the planner chose, then forced each scan type with `enable_*` to get its
cost and actual time:

| X (≈ rows) | chosen plan | Seq cost / ms | Index cost / ms | Bitmap cost / ms |
|---|---|---|---|---|
| 1 | **Index Scan** | 24,846 / 72 | **8** / 0.0 | 8 / 0.0 |
| 100 | **Bitmap** | 24,846 / 53 | 398 / 1.0 | **372** / 0.4 |
| 10,000 | **Bitmap** | 24,871 / 59 | 28,643 / 22.6 | **12,562** / 11.9 |
| 100,000 | **Bitmap** | 25,098 / 68 | 52,372 / 156 | **15,612** / 58 |
| 300,000 | **Bitmap** | 25,594 / 75 | 58,249 / 441 | **22,035** / 99 |
| 500,000 | **Seq Scan** | **26,094** / 94 | 64,182 / 783 | 28,518 / 132 |
| 800,000 | **Seq Scan** | **26,841** / 120 | 73,028 / 1,196 | 38,184 / 190 |

The seq scan cost checks out by hand: 12,346 pages × 1 + 1,000,000 × (0.01 + 0.0025) = **24,846**.

```mermaid
xychart-beta
    title "Cost: bars = Seq Scan, line = Bitmap Scan"
    x-axis "rows matched" ["1", "100", "10k", "100k", "300k", "500k", "800k"]
    y-axis "estimated cost" 0 --> 40000
    bar [24846, 24846, 24871, 25098, 25594, 26094, 26841]
    line [8, 372, 12562, 15612, 22035, 28518, 38184]
```

The lines cross between 300k and 500k rows (30–50% of the table), and that is where the plan flips
to a seq scan. With everything cached, the real crossover was lower: bitmap was faster at 100k
(58 vs 68 ms) and slower at 300k (99 vs 75 ms). That's what `random_page_cost = 4` does when
"random" reads come from RAM. SSD and cached setups often lower it to 1.1–2. A plain Index Scan on
uncorrelated `r` became terrible quickly (783 ms at 500k), because each row is a random heap fetch.
On the perfectly correlated `id` column, the planner picked Index Scan at every X up to 300,000,
with costs 9 → 12,969 vs the seq scan's 24,846. The correlation term in `cost_index` is what makes
the difference.

**The same query with a different constant, flipped by the MCV list.** Column `s` is 1 in 90% of
rows, and the rest are spread over 999 values. `pg_stats`: `most_common_vals {1,453,463}`, freqs
`{0.901, 0.00037, 0.00033}`, `n_distinct 945`.

```
where s = 1    -> Seq Scan on p  (cost=0.00..25834.00 rows=901133) (actual rows=900000)   93 ms
where s = 500  -> Index Scan using p_s on p (cost=0.42..153.85 rows=104) (actual rows=100)  0.34 ms
```

For a value that is not in the MCV list, the estimate is (1 − Σ MCV freqs) / (n_distinct − 3) =
0.0982 / 942 × 1M ≈ **104**. `where s = 1500`, which matches no rows at all, also gets 104. The
planner only knows the averages. SQLite's planner ([02-sqlite.md](02-sqlite.md), section 3) also
picks between a full scan and an index, but without `ANALYZE` (`sqlite_stat1`) it relies on fixed
guesses, and it has no bitmap scans that sort TIDs into page order.

### pgbench

`pgbench -i -s 5` (500,000 accounts, 82 MB database), 10 s per run, 1 CPU:

| Run | tps | avg latency |
|---|---|---|
| TPC-B-like, 1 client | 2,418 | 0.41 ms |
| TPC-B-like, 4 clients | 2,741 | 1.46 ms |
| TPC-B-like, 8 clients | 2,135 | 3.75 ms |
| select-only (`-S`), 4 clients | 35,658 | 0.11 ms |
| select-only, new connection per transaction (`-C`) | 327 | 12.2 ms |

During the three TPC-B runs: 72,824 updates per table, HOT ratio 88.5% on `pgbench_accounts` and
100% on `branches` and `tellers`, and about **443 WAL bytes per transaction** (31 MB of WAL over
~72,900 commits). My reading of the client counts, which I did not profile: on 1 CPU, more clients
mostly add queueing. 4 clients slightly beat 1 because a backend waiting on its commit `fsync`
leaves the CPU free for others. At 8 clients, contention on the 5 `pgbench_branches` rows (row
locks) and the context switches cost more than they gain.

## Things that make PostgreSQL special

- **Process per connection, with shared memory as the only shared state.** A bug in one backend
  can't scribble over another backend's private memory. If a backend crashes, the postmaster still
  restarts all of them, because shared memory might be damaged. The model is simple to reason
  about. The price is 3 ms and several
  MB per connection (327 vs 35,658 tps measured), which is why poolers exist.
- **Clock sweep with a usage count capped at 5, and ring buffers for bulk work.** A 116 MB seq scan
  occupied 32 buffers. A small hot table kept usage count 5.
- **MVCC in the heap.** Every row carries a 24-byte header with `xmin`/`xmax`/`ctid`, and snapshots
  are just `xmin:xmax:xip`. Readers never block writers, and old versions stay right next to new
  ones. The cost is bloat (12 → 48 MB after three full updates) and the need for VACUUM.
- **HOT and pruning.** These avoid index updates and reclaim space inside a single page without
  VACUUM. With room on the page, 100% of updates were HOT, the index stayed the same size, and WAL
  dropped 4.2×.
- **32-bit XIDs plus freezing.** VACUUM is mandatory: the cluster stops assigning XIDs 3,000,000
  before wraparound. Measured, the shutdown came exactly 3M before.
- **Physiological WAL with full-page writes.** Small per-record deltas (112 B per one-row insert
  transaction), but the first change to a page after a checkpoint costs a whole page image (13×
  more WAL in the test).
- **Lehman & Yao B-trees with deduplication and bottom-up deletion.** 3 levels for 1M keys, 367
  entries per leaf, and a 3.2× smaller index on low-cardinality data.
- **A real cost model.** It is driven by MCVs, histograms and correlation, and you can see all of
  it in `pg_stats` and `EXPLAIN (ANALYZE, BUFFERS)`.

## Where to start reading

1. `src/backend/access/heap/README.HOT`: HOT and pruning, explained in prose.
   `src/include/access/htup_details.h:122-300`: the tuple header and its flag bits.
   `src/include/storage/bufpage.h:184`: the page header.
2. `src/backend/access/heap/heapam_visibility.c:939` (`HeapTupleSatisfiesMVCC`), together with
   `src/backend/utils/time/snapmgr.c:1933` (`XidInMVCCSnapshot`) and
   `src/backend/storage/ipc/procarray.c:2114` (`GetSnapshotData`).
3. `src/backend/access/heap/heapam.c`: `heap_update` (`:3269`) and the HOT decision (`:4080`).
   `pruneheap.c:272` (`heap_page_prune_opt`).
4. `src/backend/access/heap/vacuumlazy.c`: the header comment, then `heap_vacuum_rel` (`:624`) and
   `lazy_scan_heap` (`:1278`). `src/backend/access/transam/varsup.c:384-443` for the wraparound
   limits.
5. `src/backend/storage/buffer/README` (the clock sweep and ring sections), `freelist.c:184`
   (`StrategyGetBuffer`), and `bufmgr.c:3297` (`PinBuffer`).
6. `src/backend/access/transam/README` (WAL rules) and `xloginsert.c:625` (`XLogRecordAssemble`, the
   full-page decision at `:698`).
7. `src/backend/access/nbtree/README` (Lehman & Yao, deduplication, deletion), then
   `nbtsearch.c:102` and `nbtinsert.c:1487`.
8. `src/backend/optimizer/README`, `path/costsize.c:271` and `:546`, and `utils/adt/selfuncs.c`.
9. Try it, as an ordinary user, on Debian:
   ```bash
   sudo apt-get install -y postgresql postgresql-contrib
   export PATH=/usr/lib/postgresql/15/bin:$PATH
   initdb -D /tmp/pgdata -U pg --auth=trust
   pg_ctl -D /tmp/pgdata -o "-p 55432 -k /tmp -c listen_addresses=''" -l /tmp/pg.log start
   psql -h /tmp -p 55432 -U pg postgres
     create extension pageinspect;
     create table t (id int primary key, v int);  insert into t values (1, 0);
     update t set v = 1;
     select lp, lp_flags, t_xmin, t_xmax, t_ctid from heap_page_items(get_raw_page('t', 0));
     select txid_current_snapshot();
     explain (analyze, buffers) select * from t where id = 1;
   pg_ctl -D /tmp/pgdata stop && rm -rf /tmp/pgdata
   ```

---

[← 22. Lua](22-lua.md) · [Index](README.md) · [24. FoundationDB →](24-foundationdb.md)

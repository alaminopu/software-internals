# Copy-on-write filesystems: Btrfs and ZFS, compared with ext4 and its journal

Source read: `torvalds/linux` at `6628e7d` (2026-11-01, version 7.4-rc1; sparse: `fs/btrfs`,
`fs/ext4`, `fs/jbd2`, `include/uapi/linux/btrfs_tree.h`, `include/linux/jbd2.h`) and
`openzfs/zfs` at `3028351` (2026-11-02, `META` says 2.4.99; sparse: `module/zfs`, `include/sys`).
Experiments: the VM's own kernel (6.1.158) is built with `# CONFIG_BTRFS_FS is not set` and has
no loadable modules, so I ran **User-mode Linux** instead: Debian's `user-mode-linux` package
(kernel **6.1.176**, built with `CONFIG_BTRFS_FS=y`). It runs as an ordinary process, with the
host root as its root filesystem (hostfs). Its block devices (`ubda`, `ubdb`, `ubdc`) were three
loop devices on the host, each backed by a 400 MB file in `/tmp`. Tools: **btrfs-progs 6.2**,
**xfsprogs 6.1.0**, e2fsprogs and **fio 3.33**, all from Debian 12 apt. The kernel I ran (6.1) is
much older than the source I read (7.4-rc1). Where a message or default could differ, I say so.
ZFS: `zfsutils-linux` has no install candidate in this apt setup, and it needs a kernel module
(DKMS) that this kernel could not load anyway. So the ZFS sections are mostly source reading. I
did run **zfs-fuse 0.7.0** (Debian `zfs-fuse 0.7.0-25+b1`), a FUSE port of about 2010-era Solaris
ZFS (pool version 23), for a few on-disk checks. It is not OpenZFS 2.x, and I note where it
behaves differently. The VM has 1 CPU shared with other jobs, so the timings are noisy.

## What it is

A filesystem turns "write these bytes at offset X of file F" into writes to fixed-size blocks
on a disk. The hard part is a **crash in the middle**. One `write()` can touch several blocks:
the data, the inode (size, mtime), the block bitmap, a directory. If the power goes out after
some of these reach the disk and before others do, the on-disk structures disagree.

There are two families of answer:

- **Update in place, plus a journal** (ext4, XFS, NTFS). Every block has one home. Before
  changing a home location, the filesystem writes the change to a **journal** (a log) first.
  After a crash it replays the journal. This is the same idea as a database write-ahead log,
  explained in [02-sqlite.md](02-sqlite.md) section 4.
- **Copy-on-write (CoW)** (ZFS, Btrfs, also APFS and bcachefs). A live block is **never
  overwritten**. A change goes to a free block. Then the parent block, which must now point to
  the new location, is also copied, and so on up to the root. At the end, one small **root
  record** (the ZFS *uberblock*, the Btrfs *superblock*) is switched to the new root. Before the
  switch the disk shows the old tree, and after it shows the new one. There is never a
  half-state, so no journal replay and no `fsck` are needed for consistency.

Analogy: a journal is like editing a printed document with a pen, after first noting each edit
in a notebook so you can redo it if interrupted. CoW is like a wiki: every edit makes a new
revision, and the "current" pointer moves to it at the end. Old revisions stay intact for as
long as something points at them. That makes **snapshots** almost free: a snapshot is just "keep
pointing at this old root". It is the same trick Git uses for commits
([03-git.md](03-git.md) section 2).

CoW filesystems also add a **checksum to every block**, so they can tell when the disk returned
wrong data. ZFS stores each block's checksum **in the parent pointer**, which turns the whole
pool into a Merkle tree. That is again Git's idea ([03-git.md](03-git.md) section 1).

The costs: a small change rewrites a path of metadata blocks (write amplification), and
files that are rewritten at random spots get scattered across the disk (fragmentation).
Sections 6 and 7 measure both.

```mermaid
flowchart TD
    w["Application: write 4 KiB into the middle of a file, then fsync"] --> q{"Which design?"}
    q -->|"in place + journal (ext4)"| j1["1. write the changed metadata blocks to the journal<br/>(data too, in data=journal mode)"]
    j1 --> j2["2. write a commit block with FLUSH+FUA"]
    j2 --> j3["3. later: write the same blocks to their home locations<br/>(checkpoint), then free the journal space"]
    q -->|"copy-on-write (Btrfs, ZFS)"| c1["1. write the new data to a FREE block"]
    c1 --> c2["2. write new copies of every parent block on the path to the root<br/>each new parent points to the new child"]
    c2 --> c3["3. flush, then overwrite the one root record<br/>(superblock / uberblock) to point at the new root"]
    c3 --> c4["old blocks become free, unless a snapshot still points to them"]
```

## 1. Never overwrite live data: the CoW tree and the atomic root swap

**The idea.** Both filesystems are trees of blocks. A change to a leaf goes like this:

1. allocate a fresh block, write the new leaf there;
2. the parent must now point to the new leaf, so copy the parent too (with the pointer updated);
3. repeat up to the root;
4. write the root record with the new root's address.

Many changes are batched into one such pass: a **transaction group** (ZFS, every few seconds) or
a **transaction** (Btrfs, every 30 s by default or on `sync`). So the cost of copying the path
up to the root is shared by everything that changed in that window.

```mermaid
flowchart TD
    sb1["root record, generation 31<br/>points to root A"] --> A["root A"]
    A --> B["node B"]
    A --> C["node C"]
    C --> D["leaf D: old data"]
    C --> E["leaf E"]
    B --> F["leaf F"]
    sb2["root record, generation 32<br/>points to root A2<br/>(written last, after a flush)"] --> A2["root A2 (new copy)"]
    A2 --> B
    A2 --> C2["node C2 (new copy)"]
    C2 --> D2["leaf D2: new data"]
    C2 --> E
```

Only the path A → C → D was copied. Nodes B, E and F are shared by both versions. Until the
generation-32 root record is on disk, a crash brings back generation 31 complete. If nothing else
holds root A, then A, C and D are freed after the switch. If a snapshot holds A, they stay.

**Evidence, Btrfs.**

- The superblock is the root record: `struct btrfs_super_block` has `generation`, `root`,
  `chunk_root` and `log_root` (`include/uapi/linux/btrfs_tree.h:674`). It lives at a fixed
  place: `BTRFS_SUPER_INFO_OFFSET SZ_64K` (`fs/btrfs/fs.h:87`), and up to
  `BTRFS_SUPER_MIRROR_MAX 3` copies (`disk-io.h:27`). `btrfs_sb_offset()` (`disk-io.h:38`)
  puts the mirrors at `SZ_16K << (12 * mirror)`, which is 64 MiB and 256 GiB.
- Every tree block starts with `struct btrfs_header` (`btrfs_tree.h:488`): its own checksum,
  `bytenr` ("Which block this node is supposed to live in") and `generation` (the transaction
  that wrote it).
- When is a block copied? `should_cow_block()` (`fs/btrfs/ctree.c:603`):
  `if (btrfs_header_generation(buf) != trans->transid) return true;`. A block that was already
  copied in the current transaction is changed in memory and not copied again. That is the
  batching. The copy itself is `btrfs_cow_block()` (`ctree.c:648`).
- Commit: `btrfs_commit_transaction()` (`transaction.c:2251`) first writes all dirty tree
  blocks (`btrfs_write_and_wait_transaction`) and then calls `write_all_supers(trans)`
  (`transaction.c:2617`). That sends each device an empty `REQ_PREFLUSH` write
  (`write_dev_flush`, `disk-io.c:3997-4004`) so the tree blocks are really on stable storage,
  then writes the superblock. Only the first copy gets `REQ_FUA` ("We FUA only the first super
  block. The others we allow to go down lazy", `:3915-3922`).
- The periodic commit: `transaction_kthread()` (`disk-io.c:1542`) sleeps
  `commit_interval`, default `BTRFS_DEFAULT_COMMIT_INTERVAL (30)` seconds (`fs.h:349`).

**Evidence, ZFS.**

- The root record is the **uberblock**: `ub_magic`, `ub_txg` ("txg of last sync") and
  `ub_rootbp` (the block pointer to the Meta Object Set) (`include/sys/uberblock_impl.h:113-118`).
  The magic is `0x00bab10c` with the comment `/* oo-ba-bloc! */` (`:36`).
- ZFS does not overwrite one uberblock. Each device has `VDEV_LABELS 4` labels
  (`include/sys/vdev_impl.h:551`), and each label has a 128 KiB uberblock **ring**
  (`VDEV_UBERBLOCK_RING (128 << 10)`, `:471`). Each txg writes the next slot. On import, ZFS
  picks the valid uberblock with the highest txg.
- The ordering is spelled out in `vdev_config_sync()` (`module/zfs/vdev_label.c:2163`). First it
  flushes every disk written in this txg, "to ensure that all blocks written in this txg will be
  committed to stable storage before any uberblock that references them". Then it writes the even
  labels (`:2223`), then the uberblocks (`:2241`), then the odd labels (`:2268`). The comments
  explain why a crash at any step leaves a consistent pool: "If none of the new uberblocks made
  it to disk, then the previous uberblock will be the newest".

**Experiment: watch the Btrfs root move.** In UML, on a fresh Btrfs, I wrote a few bytes, ran
`sync`, and read the superblock with `btrfs inspect-internal dump-super`. I did this three times:

```
generation  31   root  35700736
generation  32   root  35815424      # after: echo hello > small; sync
generation  33   root  35913728      # after: echo hello2 >> small; sync
```

Each commit is a new generation, and the root tree is at a **new address** each time. The old
root block was not overwritten. It was abandoned.

**Experiment: the ZFS uberblock** (zfs-fuse 0.7.0, pool on a 256 MB loop device):

```
$ zdb -uuu cowpool
Uberblock:
	magic = 0000000000bab10c
	version = 23
	txg = 6
	rootbp = DVA[0]=<0:30000:1000> DVA[1]=<0:3030000:1000> DVA[2]=<0:6021000:1000>
	         [L0 DMU objset] fletcher4 lzjb LE contiguous unique triple size=800L/200P
	         birth=6L/6P fill=26 cksum=f27a27948:619d6f1c7fe:13f5d012ef8b6:2c38b86b5726b9
```

The root pointer has **three** addresses (DVAs, "data virtual addresses") on a one-disk pool:
ZFS keeps extra copies ("ditto blocks") of pool metadata. It also carries the checksum of the
block it points to (section 2).

## 2. Checksums in the parent pointer: the Merkle tree idea

**The idea.** Disks and cables sometimes return wrong data without reporting an error: bit rot,
firmware bugs, a write that went to the wrong sector, or a write that was acknowledged but
never happened. A checksum stored **inside** the block catches random bit flips. It does not
catch a write that went to the wrong place or was lost: in that case the block on disk is an
older, perfectly valid block with a correct checksum of its own.

ZFS stores each block's checksum **in the pointer that refers to it**, in the parent block. The
parent is itself checksummed by its parent, and so on up to the uberblock. So the uberblock's
256-bit checksum covers the whole pool, the same way a Git commit hash covers the whole tree
([03-git.md](03-git.md) section 1). A stale or misplaced block fails the check, because the parent
expected different contents.

Btrfs does it differently, and this is often blurred in comparisons:

| | ZFS | Btrfs |
|---|---|---|
| Where a metadata block's checksum lives | in the parent's `blkptr_t.blk_cksum` | in the block's own header (`btrfs_header.csum`) |
| What the parent stores | address (up to 3 DVAs) + checksum + birth txg | address (`blockptr`) + `generation` |
| How a stale or misplaced block is caught | checksum mismatch | header `bytenr` ≠ expected, or generation ≠ the parent's (`parent transid verify failed`) |
| Where data checksums live | in the parent block pointer, same as metadata | in a separate **checksum tree** keyed by disk address |
| Default algorithm | fletcher4 (sha256 and others optional) | crc32c (xxhash, sha256, blake2b optional) |

**Evidence.**

- ZFS: `typedef struct blkptr` (`include/sys/spa.h:389`) holds
  `dva_t blk_dva[SPA_DVAS_PER_BP]` (3 copies, `:354`), the birth txg words, and
  `zio_cksum_t blk_cksum; /* 256-bit checksum */` (`:396`). On read, `zio_checksum_verify()`
  (`module/zfs/zio.c:5694`) calls `zio_checksum_error()`, which compares with
  `ZIO_CHECKSUM_EQUAL(actual_cksum, expected_cksum)` (`zio_checksum.c:525`). The expected value
  comes from the bp, that is, from the parent.
- Btrfs: `struct btrfs_key_ptr { key; __le64 blockptr; __le64 generation; }`
  (`btrfs_tree.h:577`). There is no checksum in it. The checksum is the first field of the child's
  header (`:488`). `btrfs_validate_extent_buffer()` (`fs/btrfs/disk-io.c:367`) checks it and logs
  `"checksum verify failed on logical %llu mirror %u wanted ... found ..."` (`:407`). The parent
  generation is checked separately (`"parent transid verify failed"`, `:129`, `:426`).
- Btrfs data: `btrfs_csum_one_bio()` (`file-item.c:818`) computes one checksum per 4 KiB sector
  at write time and inserts it into the csum tree (objectid `BTRFS_EXTENT_CSUM_OBJECTID -10ULL`,
  `btrfs_tree.h:104`). `btrfs_lookup_bio_sums()` (`file-item.c:348`) fetches them for a read.
  `btrfs_check_read_bio()` (`bio.c:275`) verifies each sector with `btrfs_bio_data_csum_ok()`
  (`inode.c:3479`). On a mismatch it tries the next mirror (`next_repair_mirror`, `bio.c:145`),
  and if that copy is good it writes it back over the bad one.

```mermaid
sequenceDiagram
    participant App as read()
    participant FS as Btrfs or ZFS
    participant M1 as copy 1 on disk
    participant M2 as copy 2 on disk
    App->>FS: read block X
    FS->>FS: expected checksum of X<br/>ZFS: from the parent blkptr<br/>Btrfs data: from the csum tree
    FS->>M1: read X
    M1-->>FS: bytes (silently corrupted)
    FS->>FS: checksum mismatch, log it, count it in device stats
    alt a second copy exists (mirror, DUP, ditto block)
        FS->>M2: read X
        M2-->>FS: bytes, checksum OK
        FS->>M1: rewrite the good bytes (self-heal)
        FS-->>App: correct data
    else only one copy (single profile)
        FS-->>App: EIO, never the wrong bytes
    end
```

**Experiment: corrupt a data block on a single-copy Btrfs.** The filesystem was made with
`mkfs.btrfs -m dup -d single`: two copies of metadata, one copy of data. In UML I wrote a 4 MiB
file of `precious data line` repeated, and ran `filefrag -v` to get its Btrfs logical address
(block 64768, so byte 265289728). On the host, `btrfs-map-logical` translated block 100 of the
file to a device offset:

```
mirror 1 logical 265699328 physical 307642368 device /dev/loop0
```

I overwrote 8 bytes there with `XXXXXXXX` using `dd ... conv=notrunc`, behind the
filesystem's back. Then I booted UML again and read the file:

```
md5sum: /mnt/b/precious: Input/output error
dd: error reading '/mnt/b/precious': Input/output error
409600 bytes (410 kB, 400 KiB) copied             # exactly 100 good 4 KiB blocks, then EIO
BTRFS warning (device ubda): csum failed root 5 ino 271 off 409600 csum 0x0e8c2d09
                             expected csum 0xbc13901c mirror 1
BTRFS error (device ubda): bdev /dev/ubda errs: wr 0, rd 0, flush 0, corrupt 5, gen 0
```

Btrfs never returns the wrong bytes. The read stops at the bad 4 KiB block. ext4 would have
returned `XXXXXXXX` with no error. `btrfs scrub` reads every block and checks it:

```
Total to scrub:   399.00MiB
Error summary:    csum=1
  Corrected:      0
  Uncorrectable:  1
BTRFS warning (device ubda): checksum error at logical 265699328 on dev /dev/ubda,
  physical 307642368, root 5, inode 271, offset 409600, length 4096, links 1 (path: precious)
```

Scrub names the file, and it cannot fix the block because `-d single` keeps only one copy.

**Experiment: corrupt one copy of a metadata block (DUP).** I dumped the filesystem tree's root
leaf (`dump-tree -t 5`: leaf at logical 30720000). `btrfs-map-logical` showed its two copies,
`mirror 1 ... physical 39108608` and `mirror 2 ... physical 72663040`. I zeroed 64 bytes of
mirror 1 and mounted. `ls` worked normally. The kernel log showed the bad copy being skipped:

```
BTRFS warning (device ubda): checksum verify failed on logical 30720000 mirror 1
                             wanted 0x368f3470 found 0xf2ba1307 level 0
```

The read went on to mirror 2. Because the mount itself changed the tree, that leaf was
copied-on-write to a new address (logical 30408704, generation 55) at the next commit, so the
damaged copy was simply abandoned. I repeated it on the new leaf with a `noatime` mount: the same
warning appeared, and afterwards the zeroed bytes at mirror 1 had been overwritten. I could not
tell from the outside whether that was read-repair or the block being reused. Scrub's summary
still listed only the one data error.

## 3. ZFS: transaction groups, and the ZIL for sync writes

**The idea.** ZFS collects every change in memory into the **open** transaction group (txg).
Every few seconds, or when enough dirty data builds up, the txg moves to **quiescing** (waiting
for in-flight operations to finish) and then **syncing**. In the syncing state, `spa_sync()`
writes the whole batch as one big CoW tree update and ends with a new uberblock. Up to three txgs
are active at once, one in each state, so new writes keep flowing while the previous batch is
written.

The catch: `fsync()` cannot wait up to 5 seconds for the next txg. So ZFS also has an
**intent log**, the **ZIL**: a per-dataset chain of log blocks that records just the system
calls (`write`, `create`, `rename`...) since the last txg. `fsync` writes only the ZIL records
for that file and waits for them. After a crash, the ZIL is replayed on mount. In normal
operation the ZIL is **never read**: the txg will write the same changes anyway, and then the
ZIL blocks are dropped. It is a redo log only for the gap between the last txg and the crash.

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Quiescing: zfs_txg_timeout (5 s) or dirty data limit or admin task
    Quiescing --> Syncing: all transactions assigned to this txg finished
    Syncing --> Synced: spa_sync - write data, then metadata passes until nothing new is allocated, flush, write uberblocks
    Synced --> [*]
    note right of Open
        dmu_tx_assign puts every change into the open txg.
        A new txg opens as soon as the old one starts quiescing,
        so at most 3 txgs are active: open, quiescing, syncing.
    end note
```

**Evidence.**

- The big comment at the top of `module/zfs/txg.c` (`:30` onward) describes the three states.
  On syncing: "The process of writing out modified data can, in turn modify more data ... ZFS
  iterates, writing out data until it converges". Writing new blocks allocates space, and
  recording the allocation dirties the space maps, which must be written too. The loop stops
  after a pass with no new allocation. "To ensure convergence, after a certain number of passes
  ZFS begins overwriting locations on stable storage that had been allocated earlier in the
  syncing state". That is the one controlled exception to "never overwrite".
- `uint_t zfs_txg_timeout = 5; /* max seconds worth of delta per txg */` (`txg.c:106`).
  `TXG_SIZE 4` (`include/sys/txg.h:32`): per-txg arrays are indexed by `txg & TXG_MASK`.
  The threads are `txg_sync_thread()` (`txg.c:510`) and `txg_quiesce_thread()` (`:611`).
- The size trigger is dirty data: `zfs_dirty_data_max_percent = 10` (% of RAM,
  `dsl_pool.c:95`) and `zfs_dirty_data_sync_percent = 20` (% of that, `:110`), after which a
  sync starts early.
- The ZIL comment (`module/zfs/zil.c:50-80`): "there is one ZIL per dataset", made of "a single,
  per-dataset, ZIL header; which points to a chain of zero or more ZIL blocks; each of which
  contains zero or more ZIL records". The blocks are allocated from the pool like any other, "though
  they can be preferentially allocated from a dedicated 'log' vdev". That is the SLOG device
  people add to speed up sync writes.
- `zfs_fsync()` (`zfs_vnops.c:106`) is just `zil_commit(zfsvfs->z_log, zp->z_id)` (`:113`).
- Big writes are not copied into the log. `zil_write_state()` (`zil.c:2280`) chooses
  `WR_INDIRECT` when `size >= zfs_immediate_write_sz` (32768, `:2258`) and the write covers at
  least half a block. In that case the data block is written to its final place right away, and
  the log record only holds a pointer to it. Smaller writes are copied into the log record
  (`WR_COPIED` / `WR_NEED_COPY`). With a separate log device ("slogs"), ZFS always copies.

```mermaid
sequenceDiagram
    participant App
    participant ZPL as ZFS file layer
    participant DMU as DMU, open txg
    participant ZIL as ZIL of the dataset
    participant Disk
    App->>ZPL: write(fd, 4 KiB)
    ZPL->>DMU: dirty the block in the open txg (memory only)
    ZPL->>ZIL: add an in-memory log record (itx)
    App->>ZPL: fsync(fd)
    ZPL->>ZIL: zil_commit for this file
    ZIL->>Disk: write a log block holding the records, then flush
    Disk-->>ZIL: done
    ZIL-->>App: fsync returns
    Note over DMU,Disk: up to 5 s later, spa_sync writes the real blocks and a new uberblock
    Note over DMU,Disk: then the log blocks for that txg are freed
```

**Experiment: how often does the uberblock change?** With zfs-fuse I appended a line to a file
every 0.5 s and polled `zdb -u` every second for 55 s:

```
t=0s  txg=7
t=2s  txg=8
t=33s txg=9
t=63s txg=10
```

Under a steady trickle of writes, zfs-fuse committed a txg every **30 seconds**. Current
OpenZFS uses 5 s (`txg.c:106`). The 30 s value is the old Solaris default, and I infer that this
2010-era code still has it. So with that old code, an `fsync`-free application could lose up to
about 30 s of writes in a crash. It never loses consistency.

**Experiment: block birth times in a snapshot.** I wrote a 32 MiB file (records are 128 KiB),
took `zfs snapshot cowpool@s1`, overwrote 4 MiB at offset 8 MiB, and waited for the txg. `zdb
-ddddd` lists each block with its address and its birth txg `B=`. For the live file:

| file offset | before the overwrite | after |
|---|---|---|
| `7e0000` (just before the change) | `0:860000` B=14 | `0:860000` B=14 (same block) |
| `800000` (first changed record) | `0:880000` B=14 | `0:2139000` B=29 (new block) |
| `be0000` (last changed record) | `0:c80000` B=17 | `0:2520000` B=29 |
| `c00000` (just after) | `0:ca0000` B=17 | `0:ca0000` B=17 |
| level-1 indirect block for 0–16 MiB | `0:10a0000` B=17 | `0:2540000` B=29 (parent copied too) |
| level-1 indirect block for 16–32 MiB | `0:2100000` B=23 | `0:2100000` B=23 (untouched) |

Exactly 32 level-0 blocks had `B=29`: 4 MiB / 128 KiB = 32. The parent of the changed blocks got
a new address, and its sibling did not. Space accounting:

```
NAME         USED  REFER  USEDSNAP
cowpool     36.8M  32.2M     4.10M
cowpool@s1  4.10M  32.2M         -
```

The snapshot "uses" exactly the 4 MiB that only it still references. This accounting is
cheap because of birth times. When a block is freed, `dsl_dataset_block_kill()`
(`dsl_dataset.c:264`) checks `if (BP_GET_BIRTH(bp) > dsl_dataset_phys(ds)->ds_prev_snap_txg)`
(`:304`). If the block was born after the latest snapshot, no snapshot can reference it, and it
is freed. Otherwise it goes on the dataset's **deadlist** ("putting on dead list", `:334`), to be
freed when the snapshots that hold it are destroyed. ZFS needs no reference counts for this.

## 4. ZFS: the ARC, a cache with ghosts

**The idea.** ZFS does not use the Linux page cache ([14-linux-kernel.md](14-linux-kernel.md)
section 4) for file data. It has its own cache, the **Adaptive Replacement Cache**
(Megiddo & Modha, FAST 2003, cited at `arc.c:34`). Plain LRU has one weakness: one big
sequential scan (a backup, a `grep -r`) pushes the whole hot working set out. ARC keeps two lists:

- **MRU**: blocks seen once recently;
- **MFU**: blocks seen at least twice.

A scan only fills MRU, so MFU survives. How much space goes to each list is decided by two more
lists, the **ghosts**. A ghost list holds only the headers (the identity) of blocks recently
evicted from MRU or MFU, without their data. If a read misses the cache but hits the MRU ghost
list, then a bigger MRU would have turned that miss into a hit, so the MRU target grows. A hit in
the MFU ghost list grows MFU. The cache tunes itself from its own mistakes.

```mermaid
flowchart TD
    miss["read miss, block not known"] -->|"insert"| mru["MRU<br/>seen once recently<br/>(data in RAM)"]
    mru -->|"read again, at least 62 ms later"| mfu["MFU<br/>seen two or more times<br/>(data in RAM, stays here on reads)"]
    mru -->|"evicted: drop data, keep header"| mrug["MRU ghost<br/>(header only)"]
    mfu -->|"evicted: drop data, keep header"| mfug["MFU ghost<br/>(header only)"]
    mrug -->|"ghost hit<br/>MRU target grows"| mfu
    mfug -->|"ghost hit<br/>MFU target grows"| mfu
    mrug -->|"ghost list full"| gone["forgotten"]
    mfug -->|"ghost list full"| gone
```

**Evidence.**

- The states: `ARC_mru`, `ARC_mru_ghost`, `ARC_mfu`, `ARC_mfu_ghost`
  (`module/zfs/arc.c:489-492`), plus `arc_anon` (dirty, not yet written) and `arc_uncached`.
- `arc_access()` (`arc.c:5384`) is called on every access. For a block in MRU, "If more than
  ARC_MINTIME have passed from the previous hit, promote the buffer to the MFU state"
  (`:5466`). `#define ARC_MINTIME (hz>>4) /* 62 ms */` (`:1329`). The 62 ms delay keeps two
  quick reads of the same block (for example a read that is split in two) from counting as
  "frequently used".
- An MRU ghost hit bumps `arcstat_mru_ghost_hits` (`:5480`) and adds to the ghost-hit counter
  for that list.
- The eviction transitions are listed above `arc_evict_hdr` (`:3798`): `arc_mru -> arc_mru_ghost`,
  `arc_mfu -> arc_mfu_ghost`, ghosts `-> deleted` (or `-> arc_l2c_only` if the block also lives on
  an L2ARC cache device).
- Current OpenZFS adapts more than the paper. `arc_evict()` (`:4502`) reads the ghost hits since
  the last run and calls `arc_evict_adj()` (`:4448`) three times: to split metadata against data
  (`arc_meta`), and to split MRU against MFU separately for data (`arc_pd`, `:4538`) and for
  metadata (`arc_pm`).

I did not measure the ARC: the zfs-fuse build has no `arcstats` file I could find. On a real
OpenZFS system, `/proc/spl/kstat/zfs/arcstats` exposes `mru_ghost_hits`, `mfu_ghost_hits`, `p`
and the sizes, and `arc_summary` prints them.

## 5. Btrfs: B-trees, extents, snapshots, reflinks, send/receive

**The idea.** Btrfs stores everything in **CoW B-trees** made of 16 KiB nodes (the
`Node size: 16384` that `mkfs.btrfs` printed). Every item in every tree has a key
`(objectid, type, offset)`. Several trees share one code path:

| Tree | What it holds |
|---|---|
| root tree | where every other tree's root is, one `ROOT_ITEM` per tree, including each subvolume |
| fs tree (one per subvolume or snapshot) | inodes, directory entries, and **file extent items** that map file ranges to disk ranges |
| extent tree | every allocated extent on disk and **who references it** (back references, reference counts) |
| csum tree | crc32c per 4 KiB data sector, keyed by disk address |
| chunk / device trees | how logical addresses map to physical devices (RAID profiles, DUP) |
| log tree (per subvolume, temporary) | fast `fsync` records, replayed after a crash (section 6) |

Data is stored in **extents**: contiguous runs up to 128 MiB (`BTRFS_MAX_EXTENT_SIZE SZ_128M`,
`fs.h:73`). A file extent item points into an
extent and can use only part of it (`struct btrfs_file_extent_item`, `btrfs_tree.h:1078`:
`disk_bytenr`, `disk_num_bytes`, `offset`, `num_bytes`). Extents are **immutable**. An overwrite
writes a new extent and points the file at it. The old extent is freed only when **nothing at
all** references any part of it.

That gives three cheap features, all built on the extent tree's reference counts:

- **Snapshot** = a new fs tree whose root is a copy of the subvolume's root node. All lower
  nodes and all extents are shared. The first change below a shared node copies it, and the
  reference counts of its children go up (`update_ref_for_cow`, `ctree.c:349`;
  `btrfs_inc_ref`, `extent-tree.c:2639`). The snapshot itself is made during commit in
  `create_pending_snapshot()` (`transaction.c:1685`).
- **Reflink** (`cp --reflink`, the `FICLONE` ioctl) = new file extent items in another file that
  point to the same disk extents. `btrfs_remap_file_range()` (`reflink.c:934`) →
  `btrfs_clone()` (`reflink.c:396`). No data is read or written.
- **send/receive** = compare two read-only snapshots' trees and emit the differences as a stream
  of commands (`write`, `unlink`, `rename`, `clone`...). `btrfs_compare_trees()` (`send.c:7558`):
  "If shared tree blocks are encountered, whole subtrees are skipped, making the compare pretty
  fast on snapshotted subvolumes". The test is `if (left_blockptr == right_blockptr && ...)`
  (`:7815`). This is the same trick as comparing two Git trees by subtree hash
  ([03-git.md](03-git.md) section 2). ZFS has the same feature, using birth txgs instead:
  `zfs send -i` only visits blocks born after the older snapshot (from the ZFS docs; I did not
  read the ZFS send code).

**Experiment: shared vs exclusive space after a snapshot.** Subvolume `vol`, one 64 MiB file of
random data, then `btrfs subvolume snapshot vol snap`, then 8 MiB overwritten at offset 10 MiB
in `vol/big` (`conv=notrunc`):

```
$ btrfs filesystem du vol snap
     Total   Exclusive  Set shared  Filename
  64.00MiB     8.00MiB           -  vol/big
  64.00MiB       0.00B           -  snap/big
$ btrfs qgroup show /mnt/b
Qgroupid    Referenced    Exclusive   Path
0/256         72.02MiB      8.02MiB   vol
0/257         64.02MiB     16.00KiB   snap
```

The 8 MiB of new data is the only thing `vol` owns alone. Everything else is shared. Two details
are worth a closer look:

- `qgroup` says `vol` **references 72 MiB** although its file is 64 MiB. `filefrag -v` explains
  why:

    ```
    vol/big   0..2559   -> 15616..18175  shared   # front part of the ORIGINAL extent
              2560..4607 -> 22672..24719          # the new 8 MiB extent
              4608..7055 -> 20224..22671  shared  # back part of the SAME original extent
              7056..16383 -> 27904..37231 shared
    snap/big  0..7055   -> 15616..22671  shared   # the original extent, whole
              7056..16383 -> 27904..37231 shared
    ```

    The original 27.6 MiB extent (disk blocks 15616–22671) is still referenced by `vol` at both
    ends, so the whole extent stays allocated, including the 8 MiB in the middle that `vol` no
    longer uses. Qgroups count whole extents, so they report 64 + 8 = 72. My inference from how
    extents work, not measured: even after deleting `snap`, those 8 MiB stay allocated until
    `vol/big` is rewritten or defragmented. Some call these "bookend extents". It is a real space
    cost of immutable extents.

- The snapshot owns 16 KiB exclusively: its own root node.

**Experiment: `cp --reflink` vs a full copy.** A 128 MiB random file, the page cache dropped
before each copy, the time includes `sync`. Three runs each, in UML (so the absolute times include
UML overhead):

| Filesystem | `--reflink=always` (3 runs) | `--reflink=never` (3 runs) |
|---|---|---|
| Btrfs | 25.2, 26.0, 22.9 ms | 886, 811, 923 ms |
| XFS (`reflink=1`, the mkfs default) | 30.6, 32.9, 27.0 ms | 1071, 873, 896 ms |
| ext4 | `failed to clone ... Operation not supported` | 1058, 1023, 1045 ms |

```mermaid
xychart-beta
    title "Copy a 128 MiB file: median ms (reflink vs full copy; ext4 cannot reflink)"
    x-axis ["btrfs reflink", "btrfs full", "xfs reflink", "xfs full", "ext4 full"]
    y-axis "milliseconds" 0 --> 1100
    bar [25, 886, 31, 896, 1045]
```

The ~25 ms for a reflink is mostly starting `cp` and running `sync` in UML: no file data is
read or written. After three reflinks, `df` showed 135 MiB used and `btrfs filesystem du` said
`Total 512.00MiB, Set shared 128.00MiB`: four 128 MiB files in 128 MiB of data. XFS (in-place,
not CoW for normal writes) also supports reflinks, by adding reference counts to shared blocks
and using CoW only for blocks that are shared. ext4 has no reflink support at all.

**Experiment: incremental send.** A subvolume with 200 files of 200 KB, a read-only snapshot,
then: rewrite `f7` to 8 bytes, delete `f8`, rename `f9`, add a 1 MB file `new`, take a second
snapshot.

```
full send:        40,086,432 bytes in 200 ms
incremental send:  1,001,579 bytes in  21 ms     # btrfs send -p snap1 snap2
$ btrfs receive --dump < inc.stream          (paths shortened)
snapshot ./snap2 ... transid=83
write    f7 offset=0 len=8
truncate f7 size=8
unlink   f8
link     f9-renamed dest=f9
unlink   f9
mkfile   o457-83-0
rename   o457-83-0 dest=new
write    new offset=0 len=49152
...
```

The incremental stream is about the size of the new data (1 MB) plus a few hundred bytes of
commands. It took 21 ms, because the tree compare skipped every shared subtree without reading
the 199 unchanged files. The rename travels as `link` + `unlink`, and the new file is created
under a temporary name (`o<inode>-<gen>-0`) and then renamed. Receive can replay that order
without knowing the final name in advance.

## 6. ext4 for contrast: journal modes, and what fsync costs

**The idea.** ext4 keeps metadata in fixed places. Its journal, **jbd2**, is a circular log
with three kinds of blocks: descriptor blocks, copies of whole metadata
blocks, and a commit block. A transaction commits when it is 5 seconds old
(`JBD2_DEFAULT_MAX_COMMIT_AGE 5`, `include/linux/jbd2.h:48`) or when someone calls `fsync`.
Later, **checkpointing** writes the blocks to their home locations, and the journal space is
reused. Three `data=` modes decide what happens to **file data**:

| Mode | File data | After a crash | Notes |
|---|---|---|---|
| `data=ordered` (default) | written in place, **before** the metadata that points to it commits | no stale garbage in files; recent data may be old or missing | `journal_submit_data_buffers()` at commit, "Data blocks go first" (`fs/jbd2/commit.c:568-572`) |
| `data=writeback` | written in place, no ordering with metadata | a file can show old blocks or garbage at its end after a crash | fastest |
| `data=journal` | written to the journal too, then again to its home | strongest; every data block is written twice | write cost about 2x |

Even `data=journal` does not give what CoW gives for free: checksums on data, snapshots, or an
overwrite that is atomic for a whole range. A torn 16 KiB overwrite in ordered mode can leave
half old and half new data.

**Evidence.**

- The mount options: `{"journal", EXT4_MOUNT_JOURNAL_DATA}`, `{"ordered", ...}`,
  `{"writeback", ...}` (`fs/ext4/super.c:1773-1775`). The default is ordered, when the journal
  supports revoke records (`:5052-5058`).
- `jbd2_journal_commit_transaction()` (`fs/jbd2/commit.c:376`). The commit record is written
  by `journal_submit_commit_record()` (`:114`) with `write_flags |= REQ_PREFLUSH | REQ_FUA;`
  (`:153`). Same role as the Btrfs superblock write: flush everything before, and make this block
  durable.
- `ext4_sync_file()` (`fs/ext4/fsync.c:128`). ext4 also has an optional **fast commit** feature
  (`fs/ext4/fast_commit.c`, `ext4_fc_commit` at `:1567`) that logs small logical changes
  instead of whole blocks, similar to the ZIL and the Btrfs log tree. It is not on by default,
  and I did not test it.

**How Btrfs does `fsync`.** A full transaction commit (rewriting tree paths up to the
superblock) for every `fsync` would be very slow. Like ZFS, Btrfs has a separate log: the
**log tree**. `btrfs_sync_file()` (`fs/btrfs/file.c:1526`) calls `btrfs_log_dentry_safe()`
(`:1688`) to copy the inode's changed items into a per-subvolume log tree, then
`btrfs_sync_log()` (`:1726`) writes the log tree and points the superblock's `log_root` at it.
If that is not possible, it falls back to a full commit (`BTRFS_LOG_FORCE_COMMIT`, `:1701`). But
the log tree is itself a CoW B-tree of 16 KiB nodes, metadata is DUP by default, and the
superblock is rewritten, so one small `fsync` still writes several 16 KiB blocks.

**Experiment: 4 KiB appends, each followed by `fdatasync`** (`fio --rw=write --bs=4k --size=4M
--fdatasync=1`, 1024 writes), inside UML, two rounds. I also read the device's
sectors-written counter from `/sys/block/ubdX/stat` before and after. Cells with two values
are round 1 / round 2:

| Filesystem | fsync p50 | fsync p99 | writes/s | device KiB written per 4 KiB write | device write requests per fsync |
|---|---|---|---|---|---|
| ext4 `data=ordered` | 48 / 55 µs | 297 / 208 µs | 11,907 / 13,299 | 7.0 | 3.0 |
| ext4 `data=writeback` | 55 / 52 µs | 169 / 171 µs | 13,653 / 14,027 | 7.0 | 3.0 |
| ext4 `data=journal` | 62 / 62 µs | 220 / 216 µs | 11,253 / 11,506 | 11.0 | 3.0 |
| Btrfs (DUP metadata) | 204 / 210 µs | 2,769 / 2,507 µs | 3,495 / 3,282 | **115.1** | 5.0 |
| XFS | 32 / 37 µs | 118 / 123 µs | 22,261 / 18,963 | 5.0 | 2.0 |

**A big caveat on the latencies.** The same fio job on the host's own ext4, on the same loop
device, gave fsync p50 **391 / 322 µs**, which is *slower* than inside UML. So UML's flush is
apparently not reaching the real disk's cache flush, and the µs numbers above show the
**software path** of each filesystem, not disk latency. The bytes-written column does not depend
on that, and it is the robust result.

```mermaid
xychart-beta
    title "Bytes the device received per 4 KiB append + fdatasync (KiB, measured)"
    x-axis ["xfs", "ext4 writeback", "ext4 ordered", "ext4 journal", "btrfs"]
    y-axis "KiB per 4 KiB write" 0 --> 120
    bar [5.0, 7.0, 7.0, 11.0, 115.1]
```

How I read these numbers (the per-block breakdown is my inference, from block sizes and request
counts, not traced block by block):

- **ext4 ordered/writeback: 7 KiB, 3 requests per fsync.** The 4 KiB data block, plus a
  journal transaction for the inode's new size: at least a descriptor block, the inode table
  block and a commit block. Some fsyncs evidently batched, because the average is under 4 blocks
  of journal. Ordered and writeback are the same here: an appending write must commit metadata
  either way.
- **ext4 data=journal: 11 KiB.** The data block also goes through the journal (+4 KiB). Its
  second write, to its home location at checkpoint time, mostly fell outside the measured window.
- **XFS: 5 KiB, 2 requests.** XFS logs the changed parts of an inode as small log items instead
  of whole blocks (from XFS documentation; I did not read the XFS code).
- **Btrfs: 115 KiB, 5 requests.** About 7 16-KiB metadata blocks per fsync: log-tree leaf and
  node, the log-root tree, each written twice because of DUP, plus the superblock.
  That is **16x ext4's bytes** and about **4x its CPU time per fsync**.
  This is the pattern behind "Btrfs is slow for databases": a workload of many small `fsync`s
  pays a CoW metadata path every time. ZFS makes the same trade with its ZIL, and a separate fast
  SLOG device is the usual fix there.

## 7. The costs: fragmentation and write amplification

**The idea.** CoW turns every overwrite into a write somewhere else. That is good for
consistency and for snapshots. It is bad in two cases:

- **Random overwrites of a big file** (databases, VM images, BitTorrent). Each overwrite
  moves that piece of the file to a new place. Logically sequential data ends up scattered, so a
  later sequential read becomes many random reads. On an SSD that matters less; on a spinning
  disk a lot.
- **Write amplification.** Every changed leaf also rewrites its parents (bounded by the tree's
  height and shared across a transaction), and checksums and extent references must be updated
  too. Compare with LSM trees, which accept similar costs on purpose
  ([08-lsm-trees.md](08-lsm-trees.md) section 6).

Btrfs has an escape hatch: `chattr +C` (**nodatacow**) on an empty file makes it update data in
place, like ext4. The price is that data checksums are turned off for that file and that a
snapshot forces CoW again for the shared blocks. ZFS has no such switch. Its answers are a large
ARC, a `recordsize` matched to the database page size, and a SLOG for sync writes. Both also
offer **defragmentation**. On Btrfs, defragmenting a file that is shared with a snapshot or
reflink breaks the sharing and duplicates the data.

**Experiment: 16 MiB of random 4 KiB overwrites into a 64 MiB file** (4096 writes,
`fio --rw=randwrite --bs=4k --io_size=16M --fsync=32`), then drop caches and read the file
sequentially. One run each, in UML:

| Filesystem | extents before → after | device KiB written for 16,384 KiB of writes | cold sequential read of 64 MiB |
|---|---|---|---|
| ext4 | 4 → 4 | 16,424 (1.00x) | 79 ms |
| XFS | 2 → 2 | 16,399 (1.00x) | 87 ms |
| Btrfs (default CoW) | 2 → **6,783** | 67,212 (**4.10x**) | **309 ms** |
| Btrfs file with `chattr +C` (nodatacow) | 2 → 2 | 25,188 (1.54x) | 59 ms |

```mermaid
xychart-beta
    title "Cold read of 64 MiB after 4096 random 4K overwrites (ms)"
    x-axis ["ext4", "xfs", "btrfs CoW", "btrfs nodatacow"]
    y-axis "milliseconds" 0 --> 350
    bar [79, 87, 309, 59]
```

- The CoW file went from 2 extents to 6,783 extents. With 4096 writes, some of which land next
  to each other, that is about one new extent per write, plus the old extents split around them.
  Its sequential read became 4x slower, even on a loop device backed by a host file. On a real
  hard disk each extent boundary would be a seek, and the gap would be much larger (inference).
- The 4.1x write amplification is, I infer, the CoW metadata path: per `fsync` (every 32 writes, 128 KiB of
  data), Btrfs rewrote file extent items, checksum items and extent tree entries for
  32 new extents, through the log tree and DUP metadata. The nodatacow file still paid 1.54x,
  for the inode updates and the log tree (inference). ext4 and XFS overwrote in place, and their
  journal traffic for the 128 `fsync`s (inode timestamps) was under 0.3% of the bytes.
- Btrfs has `autodefrag` (a mount option) and `btrfs filesystem defragment` for this. Neither
  was tried here.

## Things that make copy-on-write filesystems special

- **Consistency without a journal.** Changes go to free space, and one root record is
  switched last, after a cache flush. A crash shows the previous commit, complete. Measured: the
  Btrfs root moved to a new address at every commit (generations 31 → 32 → 33).
- **The pool is a Merkle tree (ZFS) or a self-checking tree (Btrfs).** ZFS keeps a 256-bit
  checksum of every block in its parent pointer. Btrfs checksums every block in its own header,
  stores data checksums in a csum tree, and checks the generation of each child. Measured: 8
  corrupted bytes gave `EIO` at exactly the bad 4 KiB, plus a scrub report with the file name.
  With DUP metadata the bad copy was skipped transparently.
- **Snapshots and clones in O(1).** A snapshot is a kept root. Measured: snapshot + 8 MiB
  overwrite = 8 MiB exclusive. In ZFS, 4.10 MiB `USEDSNAP` matched 32 rewritten 128 KiB records,
  using nothing but birth-txg comparisons. A reflink copy of 128 MiB took ~25 ms against ~890 ms
  for a full copy.
- **Diffs for free.** Since unchanged subtrees are physically shared, comparing two snapshots
  skips them (Btrfs pointer compare, ZFS birth txg). Measured: an incremental send of 1 MB of
  changes out of 40 MB took 21 ms.
- **Batching, then a separate log for sync writes.** ZFS txgs (every 5 s, 30 s in the old
  zfs-fuse I ran) and Btrfs transactions (30 s) group writes. `fsync` takes a shortcut through
  the ZIL or the Btrfs log tree. Measured: Btrfs still wrote 115 KiB per 4 KiB `fdatasync`,
  against 7 KiB for ext4.
- **An adaptive cache (ZFS).** MRU + MFU, with ghost lists that move the split toward whichever
  side would have had more hits. It resists scans.
- **The costs are real.** Random overwrites fragment files (2 → 6,783 extents, 4x slower
  sequential reads, 4.1x bytes written in the test). Partially overwritten extents keep their
  dead parts allocated (72 MiB "referenced" for a 64 MiB file). Btrfs `nodatacow` gives up
  checksums to avoid it.

## Where to start reading

1. `include/uapi/linux/btrfs_tree.h`: `btrfs_header` (`:488`), `btrfs_key_ptr` (`:577`),
   `btrfs_super_block` (`:674`), `btrfs_file_extent_item` (`:1078`). Most of Btrfs follows from
   these four structs.
2. `fs/btrfs/ctree.c`: `should_cow_block` (`:603`), `btrfs_cow_block` (`:648`),
   `update_ref_for_cow` (`:349`). Then `fs/btrfs/transaction.c`: `btrfs_commit_transaction`
   (`:2251`), and `disk-io.c`: `write_all_supers` (`:4114`), `btrfs_validate_extent_buffer`
   (`:367`).
3. Btrfs features: `reflink.c` (`btrfs_clone` `:396`), `send.c` (`btrfs_compare_trees` `:7558`),
   `file.c` (`btrfs_sync_file` `:1526`) together with `tree-log.c`, and `bio.c`
   (`btrfs_check_read_bio` `:275`, the repair code at `:145-200`).
4. ZFS: the comment at the top of `module/zfs/txg.c`, then `include/sys/spa.h` (`blkptr_t`
   `:389`), `include/sys/uberblock_impl.h`, and `vdev_config_sync` in `vdev_label.c` (`:2163`)
   for the commit order.
5. ZFS ZIL and ARC: the comment at the top of `zil.c`, then `zil_commit` (`:4062`) and
   `zil_write_state` (`:2280`). In `arc.c`: the comment at the top, `arc_access` (`:5384`),
   `arc_evict` (`:4502`).
6. ZFS snapshots: `dsl_dataset_block_born` and `dsl_dataset_block_kill` (`dsl_dataset.c:155`,
   `:264`).
7. ext4 for contrast: `fs/jbd2/commit.c` (`jbd2_journal_commit_transaction` `:376`) and the
   `data=` handling in `fs/ext4/super.c`.
8. Try it. If your kernel has Btrfs (most distros do), loop devices are enough. Without Btrfs,
   Debian's `user-mode-linux` package boots a kernel that has it, as an ordinary process:

   ```bash
   truncate -s 400M /tmp/b.img && LOOP=$(sudo losetup -f --show /tmp/b.img)
   sudo mkfs.btrfs -m dup -d single $LOOP && sudo mount $LOOP /mnt
   sudo btrfs subvolume create /mnt/vol
   sudo dd if=/dev/urandom of=/mnt/vol/big bs=1M count=64 && sync
   sudo btrfs subvolume snapshot /mnt/vol /mnt/snap
   sudo dd if=/dev/urandom of=/mnt/vol/big bs=1M count=8 seek=10 conv=notrunc && sync
   sudo btrfs filesystem du /mnt/vol /mnt/snap
   sudo filefrag -v /mnt/vol/big
   sudo btrfs inspect-internal dump-super $LOOP | grep -E '^generation|^root'
   sudo btrfs inspect-internal dump-tree -t 5 $LOOP | less
   sudo btrfs scrub start -B /mnt
   sudo umount /mnt && sudo losetup -d $LOOP && rm /tmp/b.img
   ```

---

[← 24. FoundationDB](24-foundationdb.md) · [Index](README.md) · [26. Log and trace storage →](26-log-trace-storage.md)

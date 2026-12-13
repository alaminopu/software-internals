# Memory allocators: glibc malloc (ptmalloc2), jemalloc, mimalloc, tcmalloc

Source read:

- **glibc** `malloc/malloc.c` and `malloc/arena.c`, fetched as single files from the `bminor/glibc`
  GitHub mirror at master `04e750e75b` (2026-01-20; the newest commit touching `malloc.c` there is
  `c9188d3337`, 2026-01-15). I also fetched the same two files at tag `glibc-2.36`, because that is
  the version that runs in this VM.
- **jemalloc** `jemalloc/jemalloc` at `afb801f` (2026-11-01): `src/{arena,tcache,extent,pac,pages,sz,decay}.c`,
  `src/arenas_management.c`, `include/jemalloc/internal/{sc,tcache,arena,pac,decay,cache_bin}.h`.
- **mimalloc** `microsoft/mimalloc` at `dcd6f09` (2026-10-30, branch `main3`, `MI_MALLOC_VERSION 30601`
  = v3.6.1): `src/alloc/{alloc,free,page}.c`, `src/arena/`, `src/heap/page-map.c`,
  `include/mimalloc/types.h`, `src/prim/unix/prim.c`. I also fetched the v2.0.9 files
  (`src/{alloc,page,segment,options}.c`, `include/mimalloc-types.h`), because that is the version
  Debian packages.
- **tcmalloc** `google/tcmalloc` at `f246239` (2026-11-03), blobless sparse checkout of `tcmalloc/`
  and `docs/`: `internal/percpu_tcmalloc.h`, `internal/percpu.h`, `cpu_cache.h`, `transfer_cache.h`,
  `central_freelist.h`, `huge_page_filler.h`, `huge_page_aware_allocator.h`, `common.h`,
  `size_classes.cc`, `docs/design.md`, `docs/temeraire.md`, `docs/gperftools.md`.

Experiments: about ten small C programs, built with **gcc 12.2.0** `-O2 -fno-builtin-malloc
-fno-builtin-free` (so gcc can't remove a malloc/free pair) and run under five allocators with
`LD_PRELOAD`:

| name in this note | what it is | where from |
|---|---|---|
| glibc | glibc **2.36** (Debian `2.36-9+deb12u14`) | the system C library |
| jemalloc | jemalloc **5.3.0** (`libjemalloc2 5.3.0-1`) | apt |
| mimalloc-2.0.9 | mimalloc **2.0.9** (`libmimalloc2.0 2.0.9+ds-2`) | apt |
| mimalloc-3.6.1 | mimalloc **v3.6.1** at `dcd6f09` | I built it from the clone: one `gcc -O2 -shared src/static.c`, 9 s |
| gperftools tcmalloc | **gperftools 2.10** `libtcmalloc_minimal.so.4` | apt |

**The tcmalloc I ran is not the tcmalloc I read.** gperftools is Google's 2005 open-source
release. Google's own allocator then diverged from it (`docs/gperftools.md`: *"our internal
implementation diverged from the code externally. This project eventually was adopted by the
community as gperftools"*). gperftools has **per-thread** caches and the old page heap. It has no
rseq per-CPU caches and no hugepage-aware back end. Building google/tcmalloc needs Bazel and
Abseil, which is too big for this VM. So the per-CPU and hugepage parts are from source and docs
only, and every tcmalloc number below is the older design.

Other tools: `strace 6.1`, `/usr/bin/time -v`, `python3 3.11.6`, `sqlite3 3.40.1`. The machine is this
VM: **1 vCPU** (Intel Xeon @ 2.60 GHz, KVM guest), Linux 6.1.158, about 2 GB RAM, THP set to
`madvise`. Other jobs share the host. Timings are best-of-N, and I ran each one at least 3 times. In
noisy periods the same binary ran 2–3× slower, so compare numbers only within one table. Only one
CPU means two threads never run at the same time (section 6).

## What it is

The kernel hands out memory in **pages** (4 KiB here) through `mmap` and `brk`. Each call is a
system call costing about a microsecond, plus a page fault the first time each page is touched.
Programs ask for something else: millions of 24-byte nodes, 100-byte strings, and a 1 MiB buffer
now and then, freed in any order, often by a different thread than the one that allocated them.
A **memory allocator** (`malloc`/`free`, `new`/`delete`) sits between the two. It takes big pieces
from the kernel, cuts them into small blocks, keeps track of which blocks are free, and decides
when to give pages back.

Analogy: the kernel is a timber yard that only sells whole planks. The allocator is the workshop
that cuts planks into pieces of the sizes customers ask for. It keeps offcuts in labelled bins so
the next order is served from a bin without a trip to the yard. Sometimes it has to admit that a
bin full of offcuts is never going to be used and take it back to the yard.

All four allocators in this note are built from the same layers. They differ in how much of each
layer is per-thread or per-CPU (no lock) and how much is shared (lock or atomics):

```mermaid
flowchart TD
    app["application: malloc(n), free(p)"] --> sc["1. round n up to a size class<br/>16, 32, 48, 64, 80 ... (table lookup)"]
    sc --> fe["2. front end, no lock<br/>glibc: tcache per thread<br/>jemalloc: tcache per thread<br/>mimalloc: free list of a page owned by this thread<br/>tcmalloc: per-CPU slab (rseq) / gperftools: per thread"]
    fe -- "empty or full: move a batch" --> mid["3. shared middle, lock or CAS<br/>glibc: arena bins (one mutex per arena)<br/>jemalloc: arena bins + slabs<br/>mimalloc: page queues, cross-thread free list<br/>tcmalloc: transfer cache, central free list"]
    mid -- "need a new run of pages" --> be["4. page level<br/>glibc: top chunk, heaps<br/>jemalloc: extents (PAC) or HPA<br/>mimalloc: arenas of 64 KiB slices<br/>tcmalloc: page heap / hugepage-aware allocator"]
    be -- "mmap / brk" --> os["kernel"]
    be -. "madvise(DONTNEED or FREE), munmap" .-> os
```

The fast path (steps 1–2) is a size-class lookup and a pop from a singly linked list or an array:
about 2–6 ns per malloc+free pair here (section 6). Everything below step 2 is there to keep that
path fast without wasting too much memory.

## 1. Size classes and fragmentation

Allocators don't keep blocks of every possible size. A request is **rounded up to a size class**.
All blocks of one class sit together, so a free block of class 64 can serve any request from 49
to 64 bytes. Two kinds of waste follow from this:

- **Internal fragmentation**: the rounding. A 65-byte request in an 80-byte class wastes 15 bytes.
  Finer classes mean less of it.
- **External fragmentation**: free memory that exists but can't be used or returned. Examples are
  a 64 KiB page with one live 16-byte object in it, or a free hole between two live chunks that
  is too small for the next request. More classes and bigger pages make this worse, because each
  class keeps its own partly-filled pages.

jemalloc describes its classes in `include/jemalloc/internal/sc.h`. Each power-of-two range
(base, 2·base] is split into `SC_NGROUP` equal steps, and *"currently SC_NGROUP is always 4"*
(`#define SC_LG_NGROUP 2`, `sc.h:173`). So the classes are 16, 32, 48, 64, 80, 96, 112, 128, 160,
192, 224, 256, 320 and so on. The worst case wastes just under 25%. In the binary, `mallctl("arenas.bin.N.size")`
gave exactly that series (8, 16, 32, 48, 64, 80, 96, 112, 128, 160, 192, 224, ...). The same file
fixes the tiny class (`SC_LG_TINY_MIN 3`, i.e. 8 bytes). tcmalloc has a hand-tuned table instead.
`size_classes.cc:66-70` lists `{ 8, 8192, 32}`, `{16, ...}`, `{24, ...}`, `{32, ...}`, `{48, ...}`:
bytes, span size, batch size, with a comment column giving the measured waste of each class.
glibc has no classes as such. A chunk is the request plus 8 bytes, rounded up to 16 (section 2).

**Experiment: what size do I actually get?** `malloc_usable_size(malloc(n))` under each allocator:

| request | glibc | jemalloc | mimalloc 2.0.9 / 3.6.1 | gperftools |
|---:|---:|---:|---:|---:|
| 1 | 24 | 8 | 8 | 8 |
| 17 | 24 | 32 | 32 | 32 |
| 25 | 40 | 32 | 32 | 32 |
| 33 | 40 | 48 | 48 | 48 |
| 65 | 72 | 80 | 80 | 80 |
| 100 | 104 | 112 | 112 | 112 |
| 129 | 136 | 160 | 160 | 144 |
| 200 | 200 | 224 | 224 | 208 |
| 257 | 264 | 320 | 320 | 288 |
| 513 | 520 | 640 | 640 | 576 |
| 1025 | 1032 | 1280 | 1280 | 1152 |
| 4097 | 4104 | 5120 | 5120 | 4608 |
| 33000 | 33000 | 40960 | 40960 | 40960 |
| 100000 | 100008 | 114688 | 114688 | 106496 |

Over every request size from 1 to 1024:

| | distinct usable sizes | average waste (usable − requested) |
|---|---:|---:|
| glibc | 64 | 1.5% |
| jemalloc | 21 | 8.3% |
| mimalloc 2.0.9 and 3.6.1 | 21 | 8.3% |
| gperftools | 31 | 5.7% |

mimalloc and jemalloc gave **identical** answers for every size in the list: both use four classes
per doubling. glibc's "1.5%" leaves out that every glibc chunk also carries an 8-byte size header
before the user data, and a request of 1 byte still costs a 32-byte chunk. The other three keep
no header in front of small blocks. They find a block's class from the address (section 4).

## 2. glibc malloc (ptmalloc2): chunks, bins, arenas, top

glibc's allocator is Doug Lea's dlmalloc with per-thread arenas added by Wolfram Gloger
(ptmalloc2). Everything is a **chunk** with a **boundary tag**. The `malloc.c` header comment
credits *"a 'boundary tag' method as described in e.g., Knuth or Standish"*, and the struct is
(`malloc.c:1083`):

```c
struct malloc_chunk {
  INTERNAL_SIZE_T      mchunk_prev_size;  /* Size of previous chunk (if free).  */
  INTERNAL_SIZE_T      mchunk_size;       /* Size in bytes, including overhead. */
  struct malloc_chunk* fd;         /* double links -- used only if free. */
  struct malloc_chunk* bk;
  /* Only used for large blocks: pointer to next larger size.  */
  struct malloc_chunk* fd_nextsize; /* double links -- used only if free. */
  struct malloc_chunk* bk_nextsize;
};
```

An allocated chunk only uses `mchunk_size`. The user pointer starts right after it, and
`fd`/`bk`/... live inside the user area once the chunk is free. Chunks are 16-byte aligned, so the
low three bits of the size are flags: `PREV_INUSE 0x1` (`:1297`), `IS_MMAPPED 0x2` (`:1304`),
`NON_MAIN_ARENA 0x4` (`:1313`). If the previous chunk is free, its size is also stored at its end
(in this chunk's `mchunk_prev_size`). That is what lets `free` merge with the left neighbour in O(1).

**Experiment: the header, printed.** `((size_t*)p)[-1]` for a few sizes (glibc 2.36):

```
malloc(     0)  ((size_t*)p)[-1]=    0x21  chunk=    32  bits: A=0 M=0 P=1  usable=24
malloc(    24)  ((size_t*)p)[-1]=    0x21  chunk=    32  bits: A=0 M=0 P=1  usable=24  gap from previous p: 32
malloc(    25)  ((size_t*)p)[-1]=    0x31  chunk=    48  bits: A=0 M=0 P=1  usable=40  gap from previous p: 32
malloc(    41)  ((size_t*)p)[-1]=    0x41  chunk=    64  bits: A=0 M=0 P=1  usable=56  gap from previous p: 48
malloc(   100)  ((size_t*)p)[-1]=    0x71  chunk=   112  bits: A=0 M=0 P=1  usable=104 gap from previous p: 64
malloc(  1000)  ((size_t*)p)[-1]=   0x3f1  chunk=  1008  bits: A=0 M=0 P=1  usable=1000
malloc(131048)  ((size_t*)p)[-1]= 0x1fff1  chunk=131056  bits: A=0 M=0 P=1  usable=131048
malloc(131049)  ((size_t*)p)[-1]= 0x20001  chunk=131072  bits: A=0 M=0 P=1  usable=131064
malloc(200000)  ((size_t*)p)[-1]= 0x31002  chunk=200704  bits: A=0 M=1 P=0  usable=200688
```

The chunk is `request + 8`, rounded up to 16, with a minimum of 32. A 24-byte request fits in 32
because it borrows the next chunk's `prev_size` word (that word is only meaningful while this chunk
is free). The address gaps are exactly the chunk sizes: consecutive mallocs are cut off the end of
the heap one after another. The 200,000-byte request has `M=1`. It got its own `mmap` with
200,704 bytes = 49 pages, header included.

### Where a free chunk goes: tcache, fastbins, bins

```mermaid
flowchart TD
    m["malloc(n): nb = n + 8 rounded to 16"] --> tc{"tcache bin for nb<br/>non-empty?<br/>(per thread, no lock)"}
    tc -- yes --> r1["pop, return"]
    tc -- no --> lock["lock this thread's arena"]
    lock --> fb{"2.36 only: nb up to 128 B<br/>and fastbin non-empty?"}
    fb -- yes --> r2["pop fastbin, refill tcache, return"]
    fb -- no --> sb{"nb below 1024 B and<br/>small bin non-empty?"}
    sb -- yes --> r3["take exact-size chunk"]
    sb -- no --> us["walk the unsorted list:<br/>exact fit: return it<br/>otherwise: sort chunk into its bin"]
    us --> lb["best fit from large bins (binmap),<br/>split, remainder to unsorted"]
    lb -- "nothing fits" --> top{"top chunk big enough?"}
    top -- yes --> r4["split off the top"]
    top -- no --> sys["sysmalloc:<br/>nb at least mmap_threshold: own mmap<br/>else grow heap with brk (main arena)<br/>or the mmapped heap (other arenas)"]
```

- **tcache** (since 2.26): a per-thread array of singly linked lists, one per 16-byte size step.
  No lock. In 2.36, `TCACHE_MAX_BINS 64` and `TCACHE_FILL_COUNT 7` (`2.36-malloc.c:309, :328`), so
  it holds at most 7 chunks of each size up to 1032 bytes. The `next` pointers are mangled with
  **safe-linking**: `#define PROTECT_PTR(pos, ptr) ((__typeof (ptr)) ((((size_t) pos) >> 12) ^ ((size_t) ptr)))`
  (`malloc.c:333`). This makes a heap overflow that overwrites a free-list pointer much harder to
  exploit.
- **fastbins** (2.36): singly linked, never merged with neighbours, for chunks up to
  `DEFAULT_MXFAST (64 * SIZE_SZ / 4)` = 128 bytes (`2.36-malloc.c:852`). They were a speed trick
  that tcache made mostly redundant.
- **unsorted bin**: *"All remainders from chunk splits, as well as all returned chunks, are first
  placed in the 'unsorted' bin ... malloc gives them ONE chance to be used before binning"*
  (`malloc.c:1632-1639`).
- **small bins**: 62 doubly linked lists of one exact size each, below `MIN_LARGE_SIZE` = 64 × 16
  = 1024 bytes on 64-bit (`:1542-1546`). Note that the comment at `:1521` still says "spaced 8
  bytes apart", which is the 32-bit layout.
- **large bins**: the remaining 64 lists, each covering a range of sizes ("32 bins of size 64, 16 bins of size
  512 ..."), sorted by size via `fd_nextsize`, searched best-fit.
- **top chunk**: the free space at the end of the heap. It *"is never included in any bin, is used
  only if no other chunk is available, and is released back to the system if it is very large"*
  (`:1648-1653`).

**glibc master is different.** In December 2025 (after 2.42) a run of commits removed fastbins
completely. `bb5a4f5295 malloc: Remove fastbin infrastructure`, `e3062b06c5 malloc: remove
malloc_consolidate` and `0b9210bd76 malloc: set default tcache fill count to 16` are among them.
`grep -c -i fastbin` gives 0 in master's `malloc.c` and 105 in 2.36's. Master has
`TCACHE_FILL_COUNT 16` and `TCACHE_LARGE_BINS 12 /* Up to 4M chunks */` (`malloc.c:296-317`), so
tcache now also caches big chunks. Its fast path, `__libc_malloc` (`:3300`), is just: compute
`tc_idx`, and `if (tcache->entries[tc_idx] != NULL) return tag_new_usable (tcache_get (tc_idx));`.

**Experiment: the tcache and fastbin limits show up in timing.** I kept B blocks of 64 bytes live
(B mallocs, then B frees in LIFO order) and timed the pairs. Below are min-of-3-runs, each run
best-of-9, ns per malloc+free:

```mermaid
xychart-beta
    title "64 B, B blocks live: glibc 2.36 (starts 7.6) vs jemalloc 5.3 (starts 4.9), ns"
    x-axis "B (blocks live at once)" ["4", "7", "8", "16", "64", "120", "128", "136", "200", "1024"]
    y-axis "ns" 0 --> 12
    line [7.6, 7.5, 9.4, 9.8, 9.4, 9.2, 9.1, 9.3, 9.2, 9.4]
    line [4.9, 5.0, 5.0, 4.7, 4.0, 3.8, 3.8, 7.5, 8.8, 10.4]
```

glibc steps up between B=7 and B=8 (7.5 → 9.4 ns). That is `TCACHE_FILL_COUNT 7`: the 8th free
goes to a fastbin under the arena lock. An earlier run showed the same step (7.2 → 9.1). By size,
with 1000 live blocks freed in random order: 16–64 B cost 9.7–10.3 ns, while 128 and 256 B cost
**21.5–21.9 ns**. A 128-byte request is a 144-byte chunk, which is past the 128-byte fastbin
limit, so it goes the slow way through the unsorted and small bins. jemalloc's step is in
section 3.

### Arenas: one lock per group of threads

The main arena uses `brk`. Other threads get their own arenas, so threads don't fight over one
mutex. Each arena is a list of mmapped "heaps" aligned to `HEAP_MAX_SIZE` (64 MiB on 64-bit,
`arena.c:30`), so `heap_for_ptr` can find the heap of a chunk by masking its address. A thread
remembers its arena in `static __thread mstate thread_arena` (`arena.c:89`). The number of arenas
is capped at `NARENAS_FROM_NCORES(n) ((n) * (sizeof (long) == 4 ? 2 : 8))` (`malloc.c:1827`), so 8
per core on 64-bit, computed in `arena_get2` (`arena.c:808`).

**Experiment:** 12 threads, each holding one `malloc(100)` until all 12 have one, then
`malloc_stats()`. Result: **9 arenas** (`Arena 0` to `Arena 8`), i.e. the main arena plus 8 = 8 × 1
CPU. With `MALLOC_ARENA_MAX=2` (or `GLIBC_TUNABLES=glibc.malloc.arena_max=2`) I got 2. Many arenas
times big free holes in each is the usual reason a multithreaded glibc program's RSS grows, and
`MALLOC_ARENA_MAX=2` is the usual fix.

### The mmap threshold moves

Chunks of at least `mmap_threshold` (default 128 KiB, `DEFAULT_MMAP_THRESHOLD_MIN (128 * 1024)`,
`:890`) get their own `mmap`. When such a chunk is freed, glibc *raises* the threshold to that
size and sets the trim threshold to twice that (`malloc.c:4404-4409`):

```c
    if (!mp_.no_dyn_threshold
        && chunksize_nomask (p) > mp_.mmap_threshold
        && chunksize_nomask (p) <= DEFAULT_MMAP_THRESHOLD_MAX)
      {
        mp_.mmap_threshold = chunksize (p);
        mp_.trim_threshold = 2 * mp_.mmap_threshold;
```

The idea is that a program which keeps allocating and freeing 256 KiB buffers shouldn't pay for
an mmap/munmap and 64 page faults every time.

**Experiment:** `strace -e mmap,munmap,brk` on malloc(256 KiB), free, malloc(256 KiB), malloc(4 MiB):

```
A: first malloc(256 KiB)
mmap(NULL, 266240, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7f2491453000
   p=0x7fd9def23010 header=0x41002 (M bit set: mmapped)
B: free it
munmap(0x7f2491453000, 266240)          = 0
C: second malloc(256 KiB)
brk(0x55c220227000)                     = 0x55c220227000
   p=0x55b35bb282b0 header=0x40011 (M bit clear)
D: malloc(4 MiB)
mmap(NULL, 4198400, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7f2491093000
   p=0x7fd9deb63010 header=0x401002 (M bit set: mmapped)
```

The first 256 KiB request is mmapped (266,240 = 65 pages, `M` set). After the free, the identical
request comes from the `brk` heap (`M` clear, P set). The 4 MiB request is still mmapped. The
dynamic threshold stops at `DEFAULT_MMAP_THRESHOLD_MAX` = `4 * 1024 * 1024 * sizeof(long)` = 32 MiB
on 64-bit (`:901`), and this run had only raised it to 260 KiB. (The pointer values differ from
the strace lines because they come from two separate runs.)

## 3. jemalloc: size classes, tcache, arenas, extents, decay

jemalloc (Jason Evans, 2005; FreeBSD's libc malloc, then Facebook's) gives up boundary tags
entirely. Small objects (up to 14 KiB with 4 KiB pages) live in **slabs**: runs of pages that
hold objects of one size class, with a bitmap of free slots. Large objects are whole **extents**.
Metadata is kept outside the objects, in an `edata_t` per extent, found through a radix tree
(`emap`) keyed by address.

- **Thread cache (tcache).** One `cache_bin_t` per class: a stack of pointers (`void
  **stack_head`, `cache_bin.h`). malloc pops and free pushes. The capacity per class is
  `tcache_ncached_max_compute` (`src/tcache.c:718`): `bin_infos[szind].nregs <<
  TCACHE_LG_NSLOTS_MUL`, clamped to `[TCACHE_NSLOTS_SMALL_MIN 20, TCACHE_NSLOTS_SMALL_MAX 200]`
  (`tcache.h:65-68`). That is twice the number of objects in one slab, at most 200. When the stack
  is full, free flushes part of it back to the arena (half, in 5.3.0: `opt_lg_tcache_flush_small_div = 1`). When it is empty, malloc fills a batch from
  the arena. Objects up to `opt_tcache_max = 1 << 15` (32 KiB) are cached.
- **Arenas.** Each has its own bins (one lock per size class) and its own page allocator. Threads
  are spread over them round-robin by load (`arena_choose_hard`, `src/arenas_management.c:226`).
  The default count is `ncpus × opt_narenas_ratio` (4) when `ncpus > 1`, and 1 otherwise
  (`malloc_narenas_default`, `src/jemalloc_init.c:391`).
- **Extents and the PAC.** Under the arena is the page allocator. The classic one is the PAC
  ("page allocator classic") with three caches of free extents (`pac.h:120-123`): `ecache_dirty`
  (free, still resident), `ecache_muzzy` (lazily purged with `MADV_FREE`) and `ecache_retained`
  (purged; the virtual address range is kept so it can be reused). An experimental hugepage
  allocator (`hpa.c`) also exists but is off by default (`bool opt_hpa = false;`,
  `src/jemalloc.c:197`).
- **Decay-based purging.** Free pages are not returned the moment they become free. Each state
  has a decay time, `DIRTY_DECAY_MS_DEFAULT ZD(10 * 1000)` and `MUZZY_DECAY_MS_DEFAULT (0)`
  (`arena.h:31-32`). The `decay_t` comment says it *"computes the number of pages we should purge
  at any given time"*. It keeps a backlog over `SMOOTHSTEP_NSTEPS` epochs and purges along a
  smoothstep curve, so memory freed in a burst trickles back to the OS over ~10 s instead of being
  purged and refaulted immediately. Muzzy = 0 means dirty pages skip the `MADV_FREE` stage and go
  straight to `MADV_DONTNEED` (`pages_purge_forced`, `src/pages.c:170-181`).

```mermaid
stateDiagram-v2
    [*] --> active: extent handed to a slab or a large object
    active --> dirty: all objects freed (pages still resident)
    dirty --> active: reused by a later allocation (no page faults)
    dirty --> muzzy: decay, dirty_decay_ms (10 s), MADV_FREE
    muzzy --> retained: decay, muzzy_decay_ms, MADV_DONTNEED
    dirty --> retained: muzzy_decay_ms is 0 (default), MADV_DONTNEED
    dirty --> retained: oversize shortcut, merged extent at least 8 MiB, purged at once
    retained --> active: reused, address range kept, pages fault in again
```

The last-but-one arrow is something I found while chasing an RSS drop I didn't expect (below). In
`extent_record` (`src/extent.c:1089-1098`):

```c
		if (ecache == &pac->ecache_dirty
		    && edata_size_get(edata) >= atomic_load_zu(
		        &pac->oversize_threshold, ATOMIC_RELAXED)
		    && !background_thread_enabled()
		    && extent_may_force_decay(pac)) {
			/* Shortcut to purge the oversize extent eagerly. */
```

`OVERSIZE_THRESHOLD_DEFAULT (8 << 20)` (`arena.h:40`). So a freed range that merges with its
neighbours into at least 8 MiB is purged at once, with no decay. The `!background_thread_enabled()`
condition is new: 5.3.0's `extent.c:940-942` has the same shortcut without it.

**Experiment: what the binary is configured to do.** `mallctl` on Debian's 5.3.0:

```
version 5.3.0-0-g54eaed1d8b56b1aa528be3bdd1877e59c56fa90c
opt.dirty_decay_ms 10000   opt.muzzy_decay_ms 0   opt.narenas 1   opt.background_thread 0
opt.tcache_max 32768   arenas.page 4096   arenas.nbins 36
bin 1 size 16 nregs 256 slab 4096    bin 4 size 64 nregs 64 slab 4096
bin 3 size 48 nregs 256 slab 12288   bin 7 size 112 nregs 256 slab 28672
```

One arena, because this VM has one CPU. A 64-byte slab is one page holding 64 objects, so the
64-byte tcache holds 64 << 1 = **128** objects. The chart in section 2 shows exactly that step:
jemalloc costs 3.8 ns per pair with 120 or 128 blocks live, and **7.5 ns with 136** (an earlier run
gave 3.6 → 7.0). From 136 on, every round trip flushes to the arena bin and refills from it under
its lock. Slab sizes are chosen so the slab divides evenly: the 48-byte class uses 3 pages for 256
objects, the 112-byte class 7 pages for 256 objects.

**Experiment: decay needs a clock tick.** In the fragmentation test (section 7) jemalloc purged
nothing during a 12-second wait, even though the default decay time is 10 s. The wait loop did
240,000 malloc(64)/free pairs, all served by the tcache. Decay only advances when the arena is
touched or when a background thread runs, and both were missing here. With
`MALLOC_CONF=background_thread:true` the same run went from 135.1 MiB to **111.1 MiB** during the
wait (random pattern) and from 82.3 to **24.0 MiB** (oldest pattern). Without it, RSS stayed at
135.1 and went from 82.3 to only 80.3.

## 4. mimalloc: free-list sharding per page

mimalloc (Daan Leijen, Microsoft Research, 2019) is the allocator CPython's free-threaded build
uses ([28-cpython.md](28-cpython.md) section 5). Its main idea, from the paper (*"Mimalloc:
Free List Sharding in Action"*, 2019; the claim is from the paper, not the code), is to have **no
size-class-wide free list**. Every **page** (64 KiB for small objects) has its own free lists,
and it has three of them (`include/mimalloc/types.h:505-544`):

```c
  _Atomic(mi_thread_id_t)   xthread_id;   // thread this page belongs to
  mi_block_t*               free;         // list of available free blocks (`malloc` allocates from this list)
  mi_block_t*               local_free;   // list of deferred free blocks by this thread (migrates to `free`)
  ...
  // next cache line
  _Atomic(mi_thread_free_t) xthread_free; // list of deferred free blocks freed by other threads
```

- `malloc` pops from `free` only. The comment on `mi_page_malloc_zero` (`src/alloc/alloc.c:75-77`)
  says *"in release mode the (inlined) routine is about 7 to 10 instructions with a single test"*.
- A free by the **owning** thread pushes onto `local_free` with plain stores
  (`mi_free_block_local`, `src/alloc/free.c:45-80`). It does not go onto `free`. Because `free`
  only shrinks, the fast path can be "pop until NULL", and the code runs a slow path at a
  predictable moment: when `free` is empty. That is where it collects other lists, handles
  deferred work and checks timers.
- A free by **another** thread CASes the block onto `xthread_free` (`mi_free_block_mt`,
  `free.c:89-117`): `} while(!mi_atomic_cas_weak_acq_rel(&page->xthread_free, &tf_old, tf_new));`.
  That field is on the next cache line, so remote frees don't bounce the line the owner's fast
  path uses (false sharing, [34-cpu.md](34-cpu.md) section 6).
- When `free` runs dry, `_mi_page_free_collect` (`src/alloc/page.c:380`) atomically swaps
  `xthread_free` to NULL, appends it to `local_free`, then simply does `page->free =
  page->local_free; page->local_free = NULL;`.
- `mi_free` decides which case it is with one XOR (`free.c:297-299`): `xtid = (_mi_prim_thread_id()
  ^ ptid)`. Zero means "my page, no flags set", so it takes the local path.

```mermaid
sequenceDiagram
    participant A as thread A (owns page P)
    participant P as page P (64 KiB, one size class)
    participant B as thread B
    A->>P: malloc pops P.free (plain load and store)
    A->>P: free(x) pushes x on P.local_free (plain store)
    B->>P: free(y) CAS pushes y on P.xthread_free (other cache line)
    A->>P: malloc finds P.free empty, slow path
    P-->>A: swap xthread_free to NULL, append to local_free
    P-->>A: P.free = local_free, local_free = NULL
    A->>P: malloc pops P.free again
```

How does `free(p)` find the page? In v2 (the binary I ran), memory came in 32 MiB **segments**
(`MI_SEGMENT_SHIFT ( 9 + MI_SEGMENT_SLICE_SHIFT) // 32MiB`, `v2.0.9 mimalloc-types.h:145`), and
`_mi_ptr_segment(p)` is just `((uintptr_t)p - 1) & ~MI_SEGMENT_MASK`: the segment header is at
the aligned start. v3 drops segments. Pages are carved from **arenas** of 64 KiB slices
(`MI_ARENA_SLICE_SIZE`, `types.h:246`) tracked by concurrent bitmaps (`src/arena/readme.md`), and
`free` finds the page through a 2-level **page map** (`src/heap/page-map.c`), much like tcmalloc's
pagemap. Small pages are 64 KiB, medium 512 KiB, large 4 MiB (`types.h:260-262`).

**Experiment: a v2 slow path on the simplest pattern.** In the size sweep, mimalloc 2.0.9 took
**5.3–5.5 ns** for `p = malloc(n); free(p);` in a loop, but only 2.2–2.7 ns for the same loop when
one other block of the same size was kept alive. mimalloc 3.6.1 took 2.1–2.8 ns either way. The
v2.0.9 source explains it (`src/alloc.c:457-461`):

```c
    page->local_free = block;
    page->used--;
    if mi_unlikely(mi_page_all_free(page)) {
      _mi_page_retire(page);
```

With only one live block, every `free` empties the page, so every free runs `_mi_page_retire`
(which then decides to keep the page, `page.c:443-453`). v3 added a guard, with a comment that
describes this exact benchmark (`src/alloc/free.c:71-72`):

```c
    if (page->retire_expire==0) { // no need to re-retire retired pages (happens when we alloc/free one block repeatedly in an empty page)
      _mi_page_retire(page);
```

## 5. tcmalloc: per-CPU caches with rseq, transfer cache, hugepage-aware back end

Google's tcmalloc has three tiers (`docs/design.md`): a **front end** (per-CPU caches), a **middle
end** (transfer cache and central free list, *"one transfer cache and one central free list per
size-class ... each protected by a mutex"*, `design.md:263-266`) and a **back end** (the page
heap, now the hugepage-aware allocator "Temeraire"). The default build has 8 KiB TCMalloc pages
(`TCMALLOC_PAGE_SHIFT 13`, `common.h:107`), 85 base size classes and `kMaxSize = 256 * 1024`
(`common.h:157-161`). The Go allocator copied this layout: P-local `mcache`, shared `mcentral`,
`mheap` ([09-go-runtime.md](09-go-runtime.md) section 5).

```mermaid
flowchart TD
    f["malloc(n) / free(p)"] --> cpu["per-CPU slab: for each size class an array of pointers<br/>Pop / Push inside an rseq critical section<br/>no lock, no atomic instruction"]
    cpu -- "array empty or full: batch" --> tcache["transfer cache, one per size class (mutex)<br/>array of pointers, lets objects freed on CPU 1<br/>flow to CPU 2 without touching spans"]
    tcache -- "miss" --> cfl["central free list per class (mutex)<br/>spans sorted into 8 lists by how full they are"]
    cfl -- "need a span / span fully free" --> pageheap["page heap = HugePageAwareAllocator"]
    pageheap --> filler["HugePageFiller: requests below 2 MiB,<br/>packed into the fewest hugepages"]
    pageheap --> region["HugeRegion: just over 2 MiB, e.g. 2.1 MiB"]
    pageheap --> hcache["HugeCache: whole hugepages"]
    filler -.-> osys["mmap 2 MiB-aligned / MADV_DONTNEED"]
    region -.-> osys
    hcache -.-> osys
```

**rseq.** A per-CPU cache needs "pop from *this CPU's* array" without a lock. Without help, the
thread could be migrated between reading its CPU number and updating the array. Restartable
sequences (`rseq(2)`, Linux 4.18+) solve this: the thread registers a struct with the kernel. If
the thread is preempted or migrated while its instruction pointer is inside a registered
`[start_ip, start_ip + post_commit_offset)` range, the kernel moves it to `abort_ip` on return.
The section must end in a single committing store. Google's x86 push
(`internal/percpu_tcmalloc.h:739-775`):

```
      "movq %[rseq_slabs_addr], %[scratch]\n"          // cached address of this CPU's slab
      "btrq $%c[cached_slabs_bit], %[scratch]\n"       // tag bit clear: kernel moved us, slow path
      "jnc %l[overflow_label]\n"
      "movl (%[scratch], %[size_class], 4), %[tmp]\n"  // header: current, remaining_capacity
      "movzwq %w[tmp], %[current]\n"
      "addl $0xffff0001, %[tmp]\n"                     // current++, remaining_capacity--
      "jnc %l[overflow_label]\n"
      "movq %[item], (%[scratch], %[current], 8)\n"    // store the pointer
      "movl %[tmp], (%[scratch], %[size_class], 4)\n"  // Commit: one 32-bit store
      "5:\n"
```

`TCMALLOC_RSEQ_PROLOGUE` emits the `__rseq_cs` descriptor `.quad 4f / .quad 5f - 4f / .quad 2f`
(start, length, abort; `percpu_tcmalloc.h:596-612`). The first instruction uses a trick explained
in `internal/percpu.h:135-177`. tcmalloc caches the address of the current CPU's slab in TLS,
placed so that its top 4 bytes overlap `__rseq_abi.cpu_id_start`. *"When a thread is rescheduled
the kernel overwrites cpu_id_start with the current CPU number, which gives us the signal that
the cached address is not valid anymore."* A rescheduled thread finds the tag bit (bit 63) clear
and takes the slow path, which recomputes the slab address. The fast path never reads the CPU
number at all.

**Experiment: rseq on this machine.** glibc 2.35+ registers an rseq area for every thread, so a
program can see it: `__rseq_size=20 __rseq_offset=2336`, and the area read `cpu_id=0`, which
matched `sched_getcpu()`. The kernel side works. I couldn't run Google's tcmalloc on it.

**Per-CPU vs per-thread.** With per-thread caches (gperftools, glibc, jemalloc), cached memory
grows with the number of threads: 1,000 mostly idle threads mean 1,000 caches of free objects.
With per-CPU caches it is bounded by the number of CPUs (`design.md:145-146`: *"the total amount
of cached memory depends on the number of active per-cpu caches"*). Capacity is moved between size
classes on one CPU at run time ("steal", `design.md:155-169`).

**The transfer cache** is the middle tier: *"The transfer cache gets its name from situations where
one CPU (or thread) is allocating memory that is deallocated by another CPU (or thread)"*
(`design.md:277-279`). A producer CPU's overflow batch lands there as an array of pointers, and a
consumer CPU's refill takes the same batch. Neither has to touch span metadata.

**The central free list** keeps spans in `kNumLists = 8` lists by how many objects are allocated
in each (`central_freelist.h:77-78`). It allocates from the **fullest** spans first, so nearly
empty spans get a chance to drain completely and go back to the page heap.

**Temeraire (hugepage-aware allocator).** `docs/temeraire.md` says the old page heap's
`MADV_DONTNEED` calls *"in practice prevent most fleet RAM from remaining as intact hugepages"*.
On x86 a hugepage is 2 MiB (`kHugePageShift = 21`, `internal/config.h:159`). With one, a single TLB
entry covers 512 times as much memory ([34-cpu.md](34-cpu.md) section 1 measured the TLB miss cost).
The `HugePageFiller` (`huge_page_filler.h:509`) packs allocations below 2 MiB into as few hugepages
as possible. The rule is to order hugepages by **longest free range** first (*"if a hugepage has a
free range of length 8, we never allocate from it for a smaller request"*), then by number of
allocations, preferring fuller ones. The reason given: *"we're better off hoping for 1 10-page
allocation to become free (with some probability P) than 5 1-page allocations (with probability
P^5)"* (`temeraire.md:138-154`). Empty hugepages are released whole. Breaking up a partly used
hugepage is the last resort.

gperftools 2.10 (what I ran) has the older layers: per-thread `ThreadCache`, central free list,
and a page heap of spans that releases with `MADV_DONTNEED` at a configurable rate.

## 6. Measured: single-thread speed and cross-thread frees

**Small sizes, one thread.** Three patterns, min over 3 runs × best-of-7, 2,000,000 pairs each,
ns per malloc+free:

- *pair*: `p = malloc(n); p[0] = i; free(p);` in a loop
- *pair+live*: the same loop with one more block of that size kept alive
- *batch*: malloc 1000 blocks, then free them in a fixed random order

| allocator | pair 16 / 64 / 256 B | pair+live 16 / 64 / 256 B | batch 16 / 64 / 128 / 256 B |
|---|---|---|---|
| glibc 2.36 | 6.5 / 6.4 / 6.4 | 6.4 / 6.4 / 6.4 | 9.7 / 10.3 / 21.5 / 21.9 |
| jemalloc 5.3.0 | 3.0 / 3.2 / 3.6 | 3.0 / 3.1 / 3.5 | 8.2 / 8.7 / 10.7 / 17.3 |
| mimalloc 2.0.9 | 5.3 / 5.4 / 5.5 | 2.2 / 2.7 / 2.7 | 2.7 / 4.2 / 5.0 / 5.6 |
| mimalloc 3.6.1 | 2.2 / 2.4 / 2.8 | 2.0 / 2.5 / 2.6 | 2.5 / 3.9 / 5.5 / 6.0 |
| gperftools 2.10 | 2.9 / 3.0 / 2.9 | 3.0 / 2.9 / 3.0 | 3.4 / 4.5 / 5.2 / 5.5 |

```mermaid
xychart-beta
    title "ns per malloc+free, 64 B, 1000 live, random order"
    x-axis ["glibc 2.36", "jemalloc 5.3", "mimalloc 2.0.9", "mimalloc 3.6.1", "gperftools 2.10"]
    y-axis "ns per pair" 0 --> 12
    bar [10.3, 8.7, 4.2, 3.9, 4.5]
```

What the numbers mean:

- At **pair**, everyone hits its per-thread cache. The 2–6 ns spread is the length of each fast
  path. glibc's is the slowest at 6.4 ns, even though it is a tcache hit. The two mimalloc
  pair numbers differ because of the v2 retire call in section 4.
- At **batch** (1000 live), each allocator's per-thread cache depth matters. glibc's 7-entry
  tcache and jemalloc's 128/200-entry bins overflow, so most frees go to the shared tier.
  mimalloc and gperftools stay flat. mimalloc's free is always "push on this page's
  `local_free`" with no capacity limit, and gperftools' thread cache is sized in bytes (up to
  several MiB) rather than in object counts.
- These are microbenchmarks on one CPU. They say nothing about lock contention.

**Cross-thread frees (producer/consumer).** Thread P mallocs 10,000,000 64-byte objects and passes
them through a 4096-slot ring. Thread C frees them. Every free is a remote free: the memory
belongs to P's tcache/arena/page. *local* runs the same fill-ring/drain-ring loop in one thread.
Three runs, ns per object (range):

| allocator | local (1 thread) | producer/consumer | ratio |
|---|---:|---:|---:|
| glibc 2.36 | 8.9–10.1 | 28.7–41.7 | ~3–4× |
| jemalloc 5.3.0 | 10.7–12.6 | 56.4–59.2 | ~5× |
| mimalloc 2.0.9 | 4.6–4.8 | 18.2–20.1 | ~4× |
| mimalloc 3.6.1 | 3.6–4.2 | 26.3–31.8 | ~7× |
| gperftools 2.10 | 4.1–4.9 | 29.2–32.6 | ~7× |

On 1 CPU the two threads never run at the same time, so this does **not** show lock contention or
cache-line ping-pong between cores. `/usr/bin/time` counted ~5,000 involuntary context switches
per run (the threads `sched_yield` when the ring is full or empty, ~2 per 4096 objects). That is
well under 1 ns per object. What remains is the extra *work* of the remote-free path, run by one
core:

- **glibc**: C's tcache fills up (7) and the rest goes to P's arena (`NON_MAIN_ARENA` chunk →
  `arena_for_chunk` → lock P's arena). Meanwhile P's tcache is always empty, so every malloc takes
  the arena path too.
- **jemalloc**: C's tcache fills and flushes batches into the one arena's bins. P's tcache is
  always empty and refills from slabs. With one arena there is only one lock, so any contention is
  between the two threads' time slices. The 5× is the bitmap work of fill and flush, by
  inference. I didn't profile it (no PMU in this guest, see [34-cpu.md](34-cpu.md)).
- **mimalloc**: C's frees are CAS pushes onto `xthread_free`. P collects a whole list with one
  atomic swap when its `free` list runs dry. 2.0.9 had the lowest cross-thread cost here (18 ns).
  I can't explain from the source why 3.6.1 is slower on this test (26–32 ns). v3 has a new
  abandoned-page and "owned" bit protocol in `mi_free_block_mt`, which may be the cause, but that is
  a guess.
- **gperftools**: per-thread caches, so the same as glibc in shape: C's cache overflows to the
  central list, P's underflows from it. Google's tcmalloc's transfer cache is built for this
  pattern. I couldn't measure it.

On a real multicore machine the ranking can change, because then atomics and lock handoffs
cross cores. Treat this table as "cost of the code path", not "scalability".

## 7. Giving memory back: fragmentation, trim, decay, madvise

Freeing memory to the allocator is not freeing it to the OS. Pages go back only when the
allocator decides so, and only whole pages that hold no live object can go back.

**`MADV_DONTNEED` vs `MADV_FREE`.** Both keep the virtual range mapped and drop the physical
pages. `DONTNEED` drops them immediately: RSS falls and the next touch faults in a zero page.
`FREE` (Linux 4.5+) only marks them. The kernel reclaims them under memory pressure, and a write
before that cancels the free. It is cheaper to reuse, but RSS doesn't fall, which confuses anyone
watching `top`. mimalloc's Linux code chooses `DONTNEED` for exactly this reason (`src/prim/unix/prim.c:604`):
*"use MADV_DONTNEED as it decreases rss immediately (unlike MADV_FREE)"*. jemalloc uses
`MADV_FREE` for its muzzy stage, but the default muzzy decay is 0, so in practice it uses
`DONTNEED`. tcmalloc uses `MADV_DONTNEED` (`internal/system_allocator.cc:108-112`; it tries
`MADV_DONTNEED_LOCKED` first).

**Experiment:** mmap 64 MiB, `MADV_NOHUGEPAGE`, touch every page, madvise, read back, re-touch:

```
MADV_FREE      RSS before 66512 KiB, after 66512 KiB, LazyFree 65520 KiB, p[4096] reads 7, ... 0 page faults
MADV_DONTNEED  RSS before 67056 KiB, after 1588 KiB, LazyFree 0 KiB, p[4096] reads 0, ... 16384 page faults
```

After `MADV_FREE`, RSS doesn't move. The pages show up in `/proc/self/smaps_rollup` as `LazyFree`,
the old data (7) is still readable, and re-touching costs **0** page faults. After `DONTNEED`,
RSS drops by 64 MiB, the data reads as 0, and re-touching costs **16,384** faults (one per 4 KiB
page). In the quietest run the re-touch took 9.4 ms after FREE vs 17.9 ms after DONTNEED. Other
runs were noisier (up to 140 ms), so the fault count is the reliable number.

```mermaid
stateDiagram-v2
    [*] --> resident: first touch, page fault, zeroed page
    resident --> lazyfree: MADV_FREE, RSS unchanged
    lazyfree --> resident: write, no fault
    lazyfree --> gone: reclaimed under pressure
    resident --> gone: MADV_DONTNEED, RSS drops
    gone --> resident: touch, fault, zero page
```

**Experiment: fragmentation.** Allocate 400,000 objects (98% uniform in 16–512 B, 2% in 512–4096 B,
116.6 MiB requested), memset each, then free 90% of them:

- **random**: each object is freed with probability 0.9. The survivors are scattered everywhere.
- **oldest**: free the first 90% allocated. The survivors are packed together at the end.

Then wait 12 s doing small malloc/free pairs, then call the allocator's explicit release
(`malloc_trim(0)`, `mallctl("arena.4096.purge")`, `mi_collect(true)`,
`MallocExtension_ReleaseFreeMemory()`). RSS growth over the start, MiB:

| allocator | after alloc | after free | after 12 s | after explicit release |
|---|---:|---:|---:|---:|
| live bytes | 116.6 | 11.5 / 11.7 | 11.5 / 11.7 | 11.5 / 11.7 |
| **random 90%** | | | | |
| glibc 2.36 | 129.2 | 129.2 | 129.2 | **98.1** (malloc_trim) |
| jemalloc 5.3.0 | 135.1 | 135.1 | 135.1 | 111.0 |
| jemalloc + background_thread | 135.1 | 135.1 | 111.1 | 110.9 |
| mimalloc 2.0.9 | 134.5 | 134.6 | 134.6 | 134.6 |
| mimalloc 3.6.1 | 132.6 | 132.6 | 132.6 | 132.6 |
| gperftools 2.10 | 131.6 | 131.6 | 131.6 | 113.5 |
| **oldest 90%** | | | | |
| glibc 2.36 | 129.1 | 129.1 | 129.1 | **20.3** |
| jemalloc 5.3.0 | 135.1 | **82.3** | 80.3 | 21.9 |
| jemalloc + background_thread | 135.1 | 82.3 | **24.0** | 21.9 |
| mimalloc 2.0.9 | 134.5 | 134.6 | 134.6 | 70.7 |
| mimalloc 3.6.1 | 130.1 | 130.1 | **48.4** | 32.4 |
| gperftools 2.10 | 131.7 | 131.7 | 131.7 | 43.7 |

```mermaid
xychart-beta
    title "RSS MiB after explicit release, random 90% freed (live: 11.5)"
    x-axis ["glibc 2.36", "jemalloc 5.3", "mimalloc 2.0.9", "mimalloc 3.6.1", "gperftools 2.10"]
    y-axis "MiB" 0 --> 140
    bar [98.1, 111.0, 134.6, 132.6, 113.5]
```

What happened, with the syscalls counted by `strace -f -e madvise,munmap,brk,mmap`:

- **Scattered survivors pin almost everything.** With random frees, a page is reclaimable only if
  none of its objects survived. A 4 KiB page holds about 15 objects of ~270 B, so 0.9^15 ≈ 20% of
  pages are empty (my estimate). glibc's `malloc_trim` got back 31 MiB of 129 (24%) and jemalloc's
  purge got back 24 MiB, both close to that. mimalloc's small pages are **64 KiB**, and a 64 KiB page
  holds hundreds of objects, so none of them were empty and nothing came back, even with
  `mi_collect(true)`. That is the cost of bigger pages and per-page free lists (an inference from
  the page sizes in section 4, consistent with the 1 `madvise` call strace saw).
- **glibc keeps everything until asked.** `free` only trims the *top* of the heap
  (`_int_free_maybe_trim`, `malloc.c:4545`, and only when the freed chunk is at least 64 KiB).
  Holes in the middle stay resident. `malloc_trim` walks every bin and `madvise(DONTNEED)`s the
  whole pages inside free chunks (`mtrim`, `malloc.c:4772-4809`): **5,687** `MADV_DONTNEED` calls
  for the random run, 220 for oldest. Building the 129 MiB heap took **957** `brk` calls (about
  138 KiB each).
- **jemalloc's oversize shortcut.** In the oldest run, RSS fell from 135 to 82 MiB *during the
  free loop*. With `strace -tt` I saw six `madvise(..., 8–10 MiB, MADV_DONTNEED)` calls within
  23 ms, before the "after free" line was printed: freed slabs merging into extents ≥ 8 MiB and
  hitting the eager-purge path quoted in section 3. The rest waited for decay, which never ran
  without a background thread.
- **mimalloc 3.6.1 purges on a timer, 2.0.9 only on activity.** v3's `purge_delay` default is
  `1000` ms (`src/util/options.c:148`). During the 12 s wait it went from 130 to 48 MiB with 49
  `MADV_DONTNEED` calls and 2 `munmap`s. 2.0.9 (decommit_delay 25 ms in `v2.0.9 options.c:88`)
  released nothing until `mi_collect`. Then it dropped to 70.7 MiB through `munmap` of whole 32 MiB
  segments (4 munmaps, 1 madvise).
- **gperftools** released only when asked: 1,522 and 1,359 `MADV_DONTNEED` calls.

## Real programs under each allocator

`/usr/bin/time -f "%e %M"`, best time of 3 and the peak RSS range (MiB):

- **python3 3.11** running a script that builds 200,000 dicts with lists of strings, `json.dumps` →
  32 MB string → `json.loads`, keeps 10%, then makes 100,000 strings of 10–3000 bytes. It ran
  twice: once with the default **pymalloc**, which serves every object of 512 bytes or less from
  its own arenas ([28-cpython.md](28-cpython.md) section 5), and once with `PYTHONMALLOC=malloc`,
  which sends every object to the allocator under test.
- **sqlite3 3.40** in-memory: insert 400,000 rows with random hex text, build an index, then
  run a GROUP BY and a COUNT DISTINCT.

| allocator | python, pymalloc | python, PYTHONMALLOC=malloc | sqlite3 |
|---|---|---|---|
| glibc 2.36 | 1.88 s, 356 MiB | **2.80 s**, 380 MiB | 0.95 s, 81 MiB |
| jemalloc 5.3.0 | 1.99 s, 390 MiB | 2.34 s, 423–453 MiB | 0.99 s, 98 MiB |
| mimalloc 2.0.9 | 1.89 s, 375 MiB | 1.91 s, 388 MiB | 0.96 s, 98 MiB |
| mimalloc 3.6.1 | 2.09 s, 436–439 MiB | 1.93 s, 385–389 MiB | 0.96 s, 114 MiB |
| gperftools 2.10 | 2.08 s, 393 MiB | 2.01 s, 368 MiB | 1.02 s, 98 MiB |

The clearest result is in the middle column. Without pymalloc, glibc makes this script **49%
slower** (1.88 → 2.80 s), while mimalloc 2.0.9 makes it 1.6% slower (1.89 → 1.91 s). That is why
CPython has had pymalloc since 2.3, and why the free-threaded build could replace pymalloc with
mimalloc. With pymalloc on, the system allocator only sees objects over 512 bytes plus pymalloc's
own 1 MiB arenas, so the time spread across allocators shrinks to ~10%, which is about the noise
on this machine. For sqlite3 all five are within noise on time. glibc had the lowest peak RSS
(81 MiB vs 98–114 MiB). sqlite3 has its own lookaside allocator and page cache, so it calls
malloc less often than its workload suggests. Peak RSS differences of 10–20% between allocators,
in either direction, are normal. They come from each allocator's page size, cache sizes and purge
timing, not from "leaks".

## Things that make memory allocators special

- **The fast path is a list pop.** All four reduce a common malloc to "size class index, pop a
  thread-local or CPU-local list", 2–6 ns here. All the complexity is in deciding *when* to leave
  that path, and what to do then.
- **No header vs header.** glibc keeps an 8-byte boundary tag in front of every chunk, so free
  needs no lookup and neighbours merge in O(1). jemalloc, mimalloc and tcmalloc keep metadata
  per page, slab or span and find it from the address (radix tree, page map, or aligned segment
  mask). Small objects pack tightly, and a buffer overflow lands in another object instead of
  allocator metadata.
- **Cache depth is a design choice you can measure.** The step in the throughput chart sits at the
  cache size: glibc at 7 (2.36; 16 in master), jemalloc at 2 × objects per slab (128 for 64 B).
- **Free-list sharding.** mimalloc gives every 64 KiB page three free lists, so allocation never
  has to merge lists, remote frees go to a separate cache line, and slow-path work happens at a
  predictable moment.
- **rseq per-CPU caches.** tcmalloc updates a per-CPU array with plain loads and stores. The
  kernel restarts the sequence if the thread is moved off the CPU. tcmalloc even reuses the
  kernel's `cpu_id_start` write as an "address cache invalid" flag.
- **Fragmentation is about who survives.** The same 90% free gave back 24% of RSS when the survivors were
  scattered and 85% when they were packed (glibc, after trim). Bigger pages (mimalloc's
  64 KiB) gave back nothing when the survivors were scattered.
- **Returning memory is a policy, and most policies need a clock.** glibc: only the top, unless
  you call `malloc_trim`. jemalloc: 10 s smoothstep decay, but only when something ticks it
  (enable `background_thread`), plus an eager path for ≥ 8 MiB extents. mimalloc v3: 1 s
  `purge_delay`. tcmalloc: hugepage-granular, built so that it does not break THP.
- **glibc is still changing.** Fastbins and `malloc_consolidate` were removed in December 2025,
  and tcache grew to 16 entries per bin plus 12 large bins.

## Where to start reading

1. **glibc** `malloc/malloc.c`: the big header comment, then `struct malloc_chunk` (`:1083`) and the
   chunk diagram after it, bins (`:1515-1560`), unsorted and top (`:1632-1666`), `__libc_malloc`
   (`:3300`), `_int_malloc` (`:3807`), the dynamic mmap threshold (`:4395-4412`), `mtrim`
   (`:4772`). `malloc/arena.c`: `arena_get2` (`:808`), `heap_trim` (`:526`). Read
   the 2.36 file next to it to see fastbins.
2. **jemalloc** `include/jemalloc/internal/sc.h` (size classes, top comment), `cache_bin.h` (the
   tcache stack), `src/tcache.c:718` (capacity), `src/arena.c` (`arena_slab_alloc` `:707`),
   `include/jemalloc/internal/decay.h`, `src/pac.c`, `src/extent.c:1089` (oversize shortcut),
   `src/pages.c:151-190`. The `TUNING.md` file in the repo explains the options.
3. **mimalloc** `include/mimalloc/types.h` (`mi_page_t` `:505`, sizes `:246-262`, `:567-570`),
   `src/alloc/alloc.c:77` (fast path), `src/alloc/free.c` (`mi_free_nonnull` `:292`, local `:45`,
   remote `:89`), `src/alloc/page.c:361-410` (collect), `src/arena/readme.md`. The 2019 tech report
   "Mimalloc: Free List Sharding in Action" is short and readable.
4. **tcmalloc** `docs/design.md`, `docs/rseq.md`, `docs/temeraire.md`, then
   `tcmalloc/internal/percpu_tcmalloc.h:596-940` (the rseq push and pop) and `internal/percpu.h:135`,
   `transfer_cache.h`, `central_freelist.h:77`, `huge_page_filler.h:509`.
5. Try it:
   ```bash
   sudo apt-get install -y libjemalloc2 libmimalloc2.0 libtcmalloc-minimal4
   LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libjemalloc.so.2 MALLOC_CONF=stats_print:true ls >/dev/null
   MIMALLOC_SHOW_STATS=1 LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libmimalloc.so.2 ls >/dev/null
   MALLOC_ARENA_MAX=2 python3 -c 'import ctypes; ctypes.CDLL(None).malloc_stats()'
   strace -e trace=brk,mmap,munmap,madvise python3 -c 'b = bytearray(300000); del b; b = bytearray(300000)'
   PYTHONMALLOC=malloc LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libmimalloc.so.2 python3 your_script.py
   # build mimalloc v3 without cmake:
   gcc -O2 -DNDEBUG -DMI_MALLOC_OVERRIDE -DMI_SHARED_LIB -DMI_SHARED_LIB_EXPORT -fPIC -shared \
       -fvisibility=hidden -ftls-model=initial-exec -I mimalloc/include mimalloc/src/static.c \
       -o libmimalloc3.so -lpthread
   ```

---

[← 34. The CPU](34-cpu.md) · [Index](README.md) · [36. xv6 →](36-xv6.md)

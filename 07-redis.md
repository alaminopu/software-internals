# Redis: one thread, compact encodings, and fork for snapshots

Source read: `redis/redis` at `8e2ba8c` (2026-11-03), the `unstable` branch (8.10 development).
Experiments: **Redis 7.0.15** from Debian apt (`redis-server`, `redis-tools`), on port 6390 with
data in `/tmp`, on this VM (1 CPU, shared with other jobs). The source is newer than the
binary, so some details differ. Where they differ, I say so.

## What it is

Redis is an **in-memory key-value server**. Values are not only strings. They can be lists,
hashes, sets, sorted sets, streams and more, and each type has its own commands (`LPUSH`,
`HINCRBY`, `ZADD` ...). All data lives in RAM, so most commands finish in microseconds.
Disk is used only to survive restarts.

People use it as a cache, a session store, a rate limiter, a queue, or a leaderboard.

Analogy: a database is a warehouse with a loading dock. Redis is a workbench next to you:
everything is within reach, but space is limited. A lot of Redis internals is about using that
space well.

Three design choices explain most of the code:

1. **One thread runs every command.** No locks on data, and each command is atomic.
2. **Small values use compact encodings.** Many small objects use much less memory than
   general-purpose structures would.
3. **Persistence uses `fork()`.** A child process writes a snapshot while the parent keeps
   serving. The kernel's copy-on-write keeps the child's view frozen.

```mermaid
flowchart TD
    clients["Many clients<br/>(TCP, RESP protocol)"] --> loop["Main thread: event loop<br/>ae.c, aeProcessEvents"]
    io["Optional I/O threads<br/>read sockets, parse, write replies"] <--> loop
    loop --> exec["Run the command<br/>call() in server.c"]
    exec --> ks[("Keyspace: hash tables<br/>dict.c, kvstore.c")]
    ks --> enc["Values in compact encodings<br/>listpack, intset, embstr ..."]
    exec --> aof["AOF buffer<br/>flushed in beforeSleep"]
    loop -- "serverCron, 10 times/s" --> cron["Expire keys, resize tables,<br/>start BGSAVE / AOF rewrite"]
    cron -- "fork()" --> child["Child process<br/>writes dump.rdb or a new AOF base"]
```

## 1. The event loop: one thread, many clients

Redis has its own tiny event library, `ae` ("a simple event-driven programming library").
`main()` ends with `aeMain(server.el)` (`src/server.c:8729`), and `aeMain` is just:

```c
while (!eventLoop->stop) {
    aeProcessEvents(eventLoop, AE_ALL_EVENTS|AE_CALL_BEFORE_SLEEP|AE_CALL_AFTER_SLEEP);
}
```
(`src/ae.c:497`)

One turn of `aeProcessEvents` (`src/ae.c:365`) does this:

1. Calls `beforesleep` (`:382`). For the server this is `beforeSleep()` (`server.c:1966`).
2. Works out how long it may sleep: until the next timer.
3. Calls `aeApiPoll` (`:403`), which is `epoll_wait` on Linux (`ae.c` includes `ae_epoll.c`,
   `ae_kqueue.c`, `ae_evport.c` or `ae_select.c`, whichever the OS has). INFO on the VM
   says `multiplexing_api:epoll`.
4. Calls `aftersleep`, then, for each ready socket, the read handler and then the write
   handler. A comment explains the order: "sometimes we may be able to serve the reply of a
   query immediately after processing the query". The `AE_BARRIER` flag reverses it so that
   an `fsync` can happen before the reply goes out.
5. Runs due timers. There is really one: `serverCron`, registered at `server.c:3240`, which
   runs `hz` times per second (default 10).

```mermaid
flowchart TD
    bs["beforeSleep()<br/>fast expire cycle, flush AOF,<br/>write pending replies,<br/>hand clients to I/O threads"] --> poll["aeApiPoll() = epoll_wait<br/>sleep until a socket is ready<br/>or the next timer is due"]
    poll --> as["afterSleep()"]
    as --> fe{"For each ready socket"}
    fe -- "readable" --> rd["readQueryFromClient<br/>parse RESP, then call() the command"]
    fe -- "writable" --> wr["sendReplyToClient"]
    rd --> te
    wr --> te
    fe -- "none left" --> te["Time events:<br/>serverCron at hz=10<br/>slow expire, rehash, BGSAVE checks"]
    te --> bs
```

Because one thread runs all commands, `INCR` needs no lock, and `MULTI`/`EXEC` and Lua
scripts are atomic for free. The price: one slow command (`KEYS *` on a big database, a
long Lua script) blocks every client.

"Single-threaded" means one thread *for commands*. On the running 7.0 server, `ps -T`
shows five threads:

```
  SPID COMMAND
  22962 redis-server      <- the event loop
  22964 bio_close_file    <- background jobs ("bio"): close/unlink big files,
  22965 bio_aof_fsync     <-   fsync the AOF,
  22966 bio_lazy_free     <-   free big values (UNLINK, FLUSHALL ASYNC)
  22967 jemalloc_bg_thd   <- the allocator's own thread
```

### I/O threads

Reading sockets, parsing the protocol and writing replies take a lot of CPU when there are
many clients. I/O threads take over that part. The command still runs on the main thread.

The source has a new design (`src/iothread.c`, copyright 2024). Each I/O thread has **its
own event loop** and owns a set of clients:

- A new client goes to the I/O thread with the fewest clients
  (`assignClientToIOThread`, `iothread.c:349`).
- The I/O thread reads and parses. When a command is complete it can't run it. In
  `processInputBuffer` (`networking.c:3951`): "If we are in the context of an I/O thread,
  we can't really execute the command here. All we can do is to flag the client as one
  that needs to process the command." The client is put on a list for the main thread.
- The main thread takes the list (`processClientsFromIOThread`, `iothread.c:626`), runs
  the commands, and sends the clients back. The I/O thread writes the replies
  (`processClientsFromMainThread`, `:799`).
- Some clients always stay on the main thread: pub/sub, MONITOR, blocked clients, client
  tracking, Lua debugging (`isClientMustHandledByMainThread`, `:293`).

```mermaid
sequenceDiagram
    participant C as Client
    participant T as I/O thread (own epoll loop)
    participant M as Main thread
    C->>T: SET k v (bytes on the socket)
    T->>T: read + parse RESP
    T->>M: client has a pending command<br/>(list + eventNotifier)
    M->>M: call(): run SET on the keyspace
    M->>T: client goes back with the reply buffered
    T->>C: +OK (write from the I/O thread)
```

In 7.0 the design was different. In the 7.0.15 source (fetched from GitHub), the main thread
hands out reads or writes to the I/O threads on each loop turn, does its own share, then
spins until all of them are done ("Wait for all the other threads to end their work",
`networking.c:4274`). It also switches the threads off when there is little work: when
`pending < (server.io_threads_num*2)` (`networking.c:4201`).

**Experiment.** I started a second server with `--io-threads 4 --io-threads-do-reads yes`.
`ps -T` showed the new threads `io_thd_1`, `io_thd_2`, `io_thd_3` (the main thread counts
as the fourth). After `redis-benchmark` with 50 clients and then 200 clients, INFO said
`io_threaded_reads_processed:0` and `io_threaded_writes_processed:0`. Throughput was
about the same as with one thread (121k–133k GET/s). My guess: with 1 CPU shared by the
benchmark and the server, fewer than 8 clients were ever waiting for a reply in one loop
turn, so 7.0 never turned the threads on. In any case, I/O threads need spare CPU cores.

## 2. The dict: a hash table that grows a little at a time

The keyspace is a hash table, and so are big hashes, sets and the expiry index. The
implementation is `src/dict.c`: chaining (each bucket is a linked list), power-of-two sizes,
and **two tables** in every dict:

```c
dictEntry **ht_table[2];
long rehashidx; /* rehashing not in progress if rehashidx == -1 */
```
(`src/dict.h:165`, `:168`)

The problem: doubling a table with 100 million keys at once would block the one thread
for seconds. So Redis grows the table **incrementally**:

- **When to grow.** When the number of entries reaches the number of buckets (1:1), the
  dict allocates a table twice as large as `ht_table[1]` (`dictExpandIfNeeded`,
  `dict.c:1704`). It shrinks when fill drops to 1/8 (`HASHTABLE_MIN_FILL 8`, `dict.h:53`;
  `dictShrinkIfNeeded`, `dict.c:1743`).
- **Moving buckets.** `dictRehash(d, n)` (`dict.c:406`) moves `n` buckets from table 0 to
  table 1, starting at `rehashidx`. It gives up after visiting `n*10` empty buckets, so one
  call has bounded cost.
- **Who calls it.** (a) Every lookup, insert or delete moves one bucket (`_dictRehashStep`,
  `:471`; the newer `_dictRehashStepIfNeeded` moves the bucket it just touched, because it
  is already in the CPU cache). (b) `serverCron` → `databasesCron` (`server.c:1325`)
  spends about 1 ms per call in `dictRehashMicroseconds` (`dict.c:449`), so idle tables
  also finish.
- **During rehashing** new keys go into table 1 (`int htidx = dictIsRehashing(d) ? 1 : 0;`,
  `dict.c:552`). Lookups check both tables.

```mermaid
flowchart TD
    full["Table 0 has 4 buckets and 4 keys<br/>(fill reached 1:1)"] --> alloc["Allocate table 1 with 8 buckets<br/>rehashidx = 0"]
    alloc --> step["Each GET/SET/DEL on this dict<br/>moves one bucket: 0 to 1"]
    alloc --> cron["serverCron: up to 1 ms of<br/>dictRehash(d, 100) per call"]
    step --> moved{"Table 0 empty?"}
    cron --> moved
    moved -- "no" --> lookups["Lookups check table 0, then table 1.<br/>Inserts go to table 1 only."]
    lookups --> step
    moved -- "yes" --> done["Free table 0, table 1 becomes table 0<br/>rehashidx = -1"]
```

### Rehashing and fork

`updateDictResizePolicy` (`server.c:812`) changes the rules while a child process exists:

```c
if (server.in_fork_child != CHILD_TYPE_NONE) dictSetResizeEnabled(DICT_RESIZE_FORBID);
else if (hasActiveChildProcess())            dictSetResizeEnabled(DICT_RESIZE_AVOID);
else                                         dictSetResizeEnabled(DICT_RESIZE_ENABLE);
```

With `AVOID`, a table only grows once it has 4 times more entries than buckets
(`dict_force_resize_ratio = 4`, `dict.c:46`). The comment explains why: "we use
copy-on-write and don't want to move too much memory around when there is a child
performing saving operations". Moving every entry would copy every memory page (see
section 5).

### Experiment: watching the bucket array double

Each bucket is an 8-byte pointer. I added keys one by one and read `used_memory`:

| Step | `used_memory` change |
|---|---|
| 65,535 → 65,536 keys | +80 bytes (one more key) |
| 65,536 → 65,537 keys | **+1,048,656 bytes**: a new table of 131,072 × 8 = 1,048,576 bytes, plus the key |
| a few seconds later | −524,288 bytes: the old 65,536-bucket table freed after rehashing |

At 131,073 keys, `used_memory` jumped by 2,097,232 bytes (the new 2 MB table), and it
dropped back to +1,048,656 about 1.5 s later (I polled every ~40 ms). Nothing else was
touching the database, so the cron's ~1 ms steps did all the work: by my estimate, about
15 cron calls for 131,072 buckets.

## 3. Compact encodings

Every value is a `robj` with a `type` (string, list, hash ...) and an `encoding` (how it is
stored, `src/object.h:76-92`). `OBJECT ENCODING key` shows the encoding. Small values use a
compact encoding. Redis converts them when they pass a configured threshold.

| Encoding | What it is | Used for |
|---|---|---|
| `int` | the number stored in the pointer field itself | strings like `"12345"` |
| `embstr` | object header and string bytes in **one** allocation | strings ≤ 44 bytes |
| `raw` | header and a separate `sds` string buffer | longer or modified strings |
| `listpack` | one contiguous byte array: a 6-byte header (total bytes, count), entries, `0xFF` end byte (`listpack.c:27`, `:76`) | small hashes, sets, sorted sets, lists |
| `quicklist` | a doubly linked list of listpack nodes, each ≤ 8 KB by default | big lists |
| `intset` | a sorted array of 16-, 32- or 64-bit integers, upgraded when a bigger number arrives (`intset.c:41-43`, `intsetUpgradeAndAdd` `:165`) | sets of integers only |
| `hashtable` | a full `dict` | big hashes and sets |
| `skiplist` / `btree` | an ordered index: skiplist + dict in 7.0, a B+ tree ("Sorted set as a packed B+ tree", `object.h:81`) in the source | big sorted sets |

Why 44? The comment at `object.c:346`: "the biggest string object we allocate as EMBSTR
will still fit into the 64 byte arena of jemalloc". In the classic layout (my arithmetic, not
from the source): 16 bytes of object header + 3 bytes of `sds` header + 44 bytes + a NUL
byte = 64.

A listpack has no pointers at all. Each entry stores its own length at both ends, so you
can walk it forward and backward. Lookups are linear scans. That is fast when the whole
thing fits in a few cache lines, and too slow when it has thousands of entries, which is why
there are limits.

The thresholds are configs (defaults from `config.c:4308-4404`; read back from the server
with `CONFIG GET`):

| Config | Default | Meaning |
|---|---|---|
| `hash-max-listpack-entries` / `-value` | 512 / 64 | more fields, or a field/value longer than 64 bytes → `hashtable` |
| `zset-max-listpack-entries` / `-value` | 128 / 64 | → `skiplist` (7.0) or `btree` (source) |
| `set-max-intset-entries` | 512 | more members → `hashtable` |
| `set-max-listpack-entries` / `-value` | 128 / 64 | source only (added in 7.2); not in 7.0 |
| `list-max-listpack-size` | −2 | negative = size limit: −2 means 8 KB per node (`optimization_level[] = {4096, 8192, ...}`, `quicklist.c:49`) |

```mermaid
stateDiagram-v2
    state "String (chosen when the value is set)" as S {
        [*] --> int: looks like an integer
        [*] --> embstr: up to 44 bytes
        [*] --> raw: over 44 bytes
        embstr --> raw: APPEND or SETRANGE
    }
    state "Hash" as H {
        h_lp: listpack
        h_ht: hashtable
        h_lp --> h_ht: more than 512 fields<br/>or a value over 64 bytes
    }
    state "Set" as SE {
        intset --> s_lp: a non-integer member<br/>(7.2+ and source)
        intset --> s_ht: more than 512 integers
        s_lp: listpack
        s_ht: hashtable
        s_lp --> s_ht: more than 128 members
    }
    state "List" as L {
        l_lp: listpack
        l_ql: quicklist
        l_lp --> l_ql: over 8 KB
        l_ql --> l_lp: one node, under half<br/>the limit (7.2+)
    }
```

Most conversions only go one way. The list is the exception in newer versions:
`listTypeTryConvertQuicklist` (`t_list.c:67`) converts back only when the list is below
**half** the limit, "to avoid frequent conversions of quicklist and listpack due to frequent
insertion and deletion".

### Experiment: watching the encodings flip

I filled each key from a Lua script and read `OBJECT ENCODING` and `MEMORY USAGE key
SAMPLES 0` (exact size, the key name included):

| Key | Encoding | MEMORY USAGE |
|---|---|---|
| string `12345` | int | 48 |
| string of 44 `a`s | embstr | 96 |
| string of 45 `a`s | raw | 112 |
| the 44-byte string after `APPEND b` | raw | (now 45 bytes) |
| hash, 512 fields `fN`→`vN` | listpack | 6,192 |
| hash, **513** fields | **hashtable** | **28,816** (4.7×) |
| hash with one 64-byte value | listpack | |
| hash with one 65-byte value | hashtable | |
| set, 512 integers | intset | 1,328 |
| set, **513** integers | **hashtable** | **24,712** (18.6×) |
| set, 10 integers | intset | 80 |
| same set + `"hello"` | hashtable | 584 |
| sorted set, 128 members | listpack | 1,072 |
| sorted set, **129** members | **skiplist** | **14,808** (13.8×) |
| list, 10 / 1,000 / 100,000 items | quicklist | 176 / 6,272 / 794,496 |

One extra field makes the hash 4.7 times bigger: about 12 bytes per field in a listpack
versus 56 in a hashtable. I then deleted the 513-field hash down to 10 fields, and it
stayed a `hashtable`.

```mermaid
xychart-beta
    title "Hash MEMORY USAGE (bytes) by number of fields"
    x-axis "fields" [128, 256, 384, 512, 513, 640, 768, 896, 1024]
    y-axis "bytes" 0 --> 50000
    bar [1584, 3120, 5168, 6192, 28816, 33896, 39016, 44136, 49256]
```

Things that differ between the 7.0 binary and the source:

- 7.0 lists are **always** `quicklist`. Even a 10-item list is a quicklist. In the source
  (since 7.2), a small list is a plain `listpack` (`t_list.c:23-55`).
- 7.0 sets jump straight from `intset` to `hashtable` when a string arrives. The source has
  a `listpack` step for small sets (`set-max-listpack-entries 128`).
- In the source, a big sorted set becomes `btree`, not `skiplist`
  (`zsetTypeCreate`, `t_zset.c:1442`, calls `createZsetBtreeObject()`). `object.h` also lists
  new encodings: `sliced-array`, `tmpl` hashes with shared field templates, and roaring
  bitmaps. I did not study them.

## 4. Expiry (lazy + active) and eviction (sampling)

### Expiry

A key with a TTL is also stored in a second table, `db->expires`, which maps it to its
expiry time. Redis deletes expired keys in two ways:

**Lazy:** each key lookup calls `expireIfNeeded` (`db.c:3137`, called from `lookupKey` at
`db.c:325`). If the key is past its time, it is deleted and the command sees "no such key".
On a replica, it is only *reported* as missing. The replica waits for the master's `DEL`,
so the two stay consistent.

**Active:** lazy expiry alone would leave keys that nobody reads in memory forever. So
`activeExpireCycle` (`expire.c:303`) samples keys from the `expires` table:

```c
#define ACTIVE_EXPIRE_CYCLE_KEYS_PER_LOOP 20     /* Keys for each DB loop. */
#define ACTIVE_EXPIRE_CYCLE_FAST_DURATION 1000   /* Microseconds. */
#define ACTIVE_EXPIRE_CYCLE_SLOW_TIME_PERC 25    /* Max % of CPU to use. */
#define ACTIVE_EXPIRE_CYCLE_ACCEPTABLE_STALE 10  /* % of stale keys after which we do extra efforts. */
```
(`expire.c:96-99`)

- It checks 20 keys with a TTL. If more than 10% of them were expired, it repeats
  (`expire.c:463`). Otherwise it moves on: probably few expired keys are left.
- **Slow cycle**: from `serverCron` (`server.c:1330`), 10 times a second, at most 25% of
  CPU. With `hz 10` that is `25*1000000/10/100` = 25,000 µs per call (`expire.c:363`).
- **Fast cycle**: from `beforeSleep` (`server.c:2028`), at most 1 ms, and only when the
  last slow cycle ran out of time or the estimated share of expired keys is above 10%.

This is a probabilistic design. Redis does not guarantee that every expired key is deleted
on time. It keeps the share of expired keys still in memory near 10%, without unbounded work.

**Experiment.** 200,000 keys with the same absolute expiry (`SET ... PXAT t`) plus 50,000
keys without a TTL. Then I polled `DBSIZE` without reading any key:

```mermaid
xychart-beta
    title "DBSIZE after 200k keys expire at t=0 (no reads)"
    x-axis "ms after expiry time" [28, 143, 260, 378, 498, 618, 732]
    y-axis "keys" 0 --> 260000
    bar [250000, 204897, 157181, 108147, 63756, 50149, 50000]
```

- At +28 ms all 200,000 keys were expired but still counted in `DBSIZE`. They stay in
  memory until something deletes them.
- The active cycle removed 199,851 of them between +28 ms and +618 ms, about 340,000 keys
  per second, and the rest by +732 ms.
- `expired_time_cap_reached_count` went from 0 to 15: 15 cycles stopped at their time limit
  and left the rest for later. The counter is shared by slow and fast cycles
  (`expire.c:502`). 15 capped slow cycles alone would need 1.5 s at hz=10, so the 1 ms fast
  cycles in `beforeSleep` probably did part of the work (an inference).

### Eviction

With `maxmemory` set, every command first checks memory (`performEvictions()`,
`server.c:4861`, called from `processCommand`). If memory is over the limit, Redis evicts
keys according to `maxmemory-policy`: `noeviction` (the default), `allkeys-` or `volatile-`
(keys with a TTL only) combined with `lru`, `lfu`, `random`, `ttl` (volatile only), and,
in the source, a new `lrm` (`config.c:39-51`).

Exact LRU would need a linked list through every key, two pointers per key. Redis
**approximates** it:

- Every object has a 24-bit `lru` field (`LRU_BITS 24`, `object.h:94`), a clock with 1 s
  resolution (`LRU_CLOCK_RESOLUTION 1000`).
- To evict, it samples `maxmemory-samples` keys (default 5) and puts the best ones into a
  16-entry **eviction pool** sorted by idle time (`EVPOOL_SIZE 16`, `evict.c:36`;
  `evictionPoolPopulate`, `:139`). Then it evicts the best key in the pool. Because the
  pool persists between evictions, each eviction benefits from earlier samples.
- **LFU** reuses the same 24 bits: 16 bits for "last decrement time" in minutes, and an
  8-bit **logarithmic counter**. `LFULogIncr` (`evict.c:292`) increments with probability
  `1/((counter-5)*lfu_log_factor+1)`. With the default factor of 10, a key at counter 15
  has a 1-in-101 chance per access. So 255 can stand for millions of hits. New keys start at
  `LFU_INIT_VAL 5` (`server.h:4699`) so they are not evicted at once. Counters go down by 1
  per `lfu-decay-time` minutes (`LFUDecrAndReturn`, `:312`).

**Experiment.** I loaded 50,000 "old" keys with 100-byte values (~10 MB), waited 2 s, read
keys 1–10,000 twice (the "hot" keys), set `maxmemory 11mb`, then wrote 30,000 new keys.
About 23,400 keys had to go each time. Which survived?

| Policy | samples | hot old keys kept | cold old keys kept | new keys kept |
|---|---|---|---|---|
| allkeys-random | 5 | 6,594 / 10,000 | 26,351 / 40,000 | 23,276 / 30,000 |
| allkeys-lru | **1** | 6,658 / 10,000 | 26,421 / 40,000 | 23,134 / 30,000 |
| allkeys-lru | 5 | **10,000 / 10,000** | 16,175 / 40,000 | 30,000 / 30,000 |
| allkeys-lru | 10 | 10,000 / 10,000 | 16,166 / 40,000 | 30,000 / 30,000 |
| allkeys-lfu | 5 | 10,000 / 10,000 | 25,361 / 40,000 | 20,794 / 30,000 |

- With 1 sample, "LRU" behaves like random. With 5 samples and the pool, it kept every hot
  key and evicted only cold ones, the same result as with 10 samples.
- LFU also kept all hot keys, but it evicted ~9,200 *new* keys. My explanation: new keys
  and never-read old keys both had counter 5, and no minute had passed for decay, so LFU
  could not tell them apart. LRU could: the new keys were more recent.

## 5. Persistence: RDB snapshots with fork, and the AOF

### RDB: fork + copy-on-write

`BGSAVE` → `rdbSaveBackground` (`rdb.c:2352`) → `redisFork` (`server.c:7814`), which calls
plain `fork()` (`:7826`). The child sets its title to `redis-rdb-bgsave` and writes every
key to a temp file, then renames it to `dump.rdb`. The parent goes back to the event loop.

`fork()` does not copy memory. Parent and child share all pages, marked read-only. When the
parent writes to a page, the kernel copies that 4 KB page first, so the child still sees
the old page. The child sees the database **exactly as it was at the moment of fork**,
with no locks.

The parent's costs:

1. **`fork()` itself** must copy the page tables, which takes longer as memory grows. Redis
   stores it as `latest_fork_usec` (`server.stat_fork_time = ustime()-start;`,
   `server.c:7857`).
2. **Copy-on-write memory**: every page the parent changes during the save is duplicated.
   The child reports this back (`sendChildCowInfo`, shown as `rdb_last_cow_size`). This is
   why rehashing is avoided during a save (section 2).

```mermaid
sequenceDiagram
    participant P as Parent (event loop)
    participant K as Kernel
    participant C as Child (redis-rdb-bgsave)
    P->>K: fork()
    Note over P,K: copy page tables only<br/>(latest_fork_usec: 0.6–1.7 ms here)
    K-->>C: same pages, all marked read-only
    P->>P: keeps serving clients
    C->>C: walk every key, write temp RDB file
    P->>K: SET key:1 ... writes to a shared page
    K->>K: page fault: copy this 4 KB page for the parent
    Note over C: still sees the old page
    C->>C: rename temp file to dump.rdb, exit
    C-->>P: CoW size via pipe, exit status
```

**Experiment.** Keys `key:N` → `value-N`, then `BGSAVE` and `INFO`:

| Keys | used_memory | latest_fork_usec | rdb_last_cow_size | dump.rdb |
|---|---|---|---|---|
| 100,000 | 9.97 MB | 635 µs | 462,848 B | 2,277,888 B |
| 300,000 | 30.23 MB | 1,050 µs | 483,328 B | 7,277,888 B |
| 600,000 | 59.12 MB | 1,675 µs | 516,096 B | 14,777,888 B |

- Fork time grows with memory: about 28 µs per MB at 59 MB. Taken linearly, a 50 GB
  instance would stall around 1.4 s (an extrapolation, not measured). This is a real
  production problem.
- When the database is idle during the save, copy-on-write is about 0.5 MB.
- Then I ran `BGSAVE` and **overwrote 300,000 keys** while the child was writing:
  `rdb_last_cow_size` = **40,574,976 bytes** (38.7 MiB). Half of the keys were rewritten,
  but about two-thirds of the 59 MiB was copied: one write copies a whole 4 KB page, with
  all the other objects on it. This is why the advice is to keep RAM free on machines that save.

### AOF: a log of write commands

With `appendonly yes`, every write command is appended to `server.aof_buf` in RESP format
(`feedAppendOnlyFile`, `aof.c:1671`). `beforeSleep` writes the buffer to disk
(`flushAppendOnlyFile`, `aof.c:1409`) **before replies are sent**. `appendfsync` controls
the `fsync`: `always` (fsync before replying), `everysec` (default: the `bio_aof_fsync`
thread fsyncs once a second, so you can lose about 1 s of writes), or `no`.

The start of the log on the VM was the commands themselves:

```
*2  $6 SELECT  $1 0
*3  $3 set  $3 s44  $44 aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
```

The log only grows. `BGREWRITEAOF` (`rewriteAppendOnlyFileBackground`, `aof.c:3291`)
compacts it. Since 7.0 the AOF is a **directory** of files listed in a manifest:

1. The parent flushes, then opens a new **incr** file for new writes
   (`openNewIncrAofForAppend`, `aof.c:3312`).
2. It forks (`aof.c:3333`). The child writes the current data as a new **base** file. With
   `aof-use-rdb-preamble yes` (the default), the base is in RDB format.
3. When the child is done, the parent updates the manifest and deletes the old base and incr
   files.

**Experiment.** After my loading runs, the incr file was **47,804,928 bytes** (every `SET`,
including the overwritten ones). After `BGREWRITEAOF`, the directory held a
**15,377,888-byte** `appendonly.aof.2.base.rdb` and an empty `appendonly.aof.2.incr.aof`.
The log timestamps show the rewrite took 0.33 s (17:29:39.218 → 17:29:39.545), and the
child reported `Fork CoW for AOF rewrite: current 0 MB, peak 0 MB`. The manifest:

```
file appendonly.aof.2.base.rdb seq 2 type b
file appendonly.aof.2.incr.aof seq 2 type i
```

## 6. Pipelining: why one thread is fast enough

Each request is small, so a lot of the cost is outside Redis: the network round trip and
one `read`/`write` system call per command. Pipelining sends many commands without waiting
for each reply. The server reads them all in one `read`, runs them in a row, and sends
the replies in one `write`.

`redis-benchmark -t set,get -n 100000 -c 50 -P <N>` on this 1-CPU VM, where the benchmark
and the server compete for the same CPU. I ran it three times, and the numbers were noisy
(other jobs share the VM):

| Pipeline depth | SET req/s (median of 3, range) | GET req/s (median of 3, range) |
|---|---|---|
| 1 | 112,108 (71,685–131,406) | 110,619 (57,208–132,100) |
| 4 | 420,168 (296,736–442,478) | 268,097 (262,467–307,692) |
| 16 | 781,250 (549,451–1,030,928) | 854,701 (588,235–1,162,791) |
| 64 | 671,356 (584,982–1,695,458) | 1,333,760 (909,382–1,408,901) |

```mermaid
xychart-beta
    title "GET requests/s by pipeline depth (median of 3 runs)"
    x-axis "commands per round trip" ["1", "4", "16", "64"]
    y-axis "requests per second" 0 --> 1400000
    bar [110619, 268097, 854701, 1333760]
```

From 1 to 64 commands per round trip, GET throughput went up about 12 times, with the
same single thread. At depth 64 the p50 latency grew from 0.18 ms to 3–5 ms, because each
batch waits for the whole batch. Most of the cost at depth 1 was per-request overhead
(system calls, wakeups), not the commands themselves.

## DEBUG commands

`CONFIG GET enable-debug-command` returned `no` on the apt build, and
`DEBUG OBJECT x` answered:

```
ERR DEBUG command not allowed. If the enable-debug-command option is set to "local", you
can run it from a local connection, otherwise you need to set this option in the
configuration file, and then restart the server.
```

So I used `OBJECT ENCODING`, `MEMORY USAGE`, `MEMORY STATS` and `INFO` instead. With DEBUG
enabled, `DEBUG HTSTATS-KEY` would show the two hash tables during a rehash, and
`DEBUG SET-ACTIVE-EXPIRE 0` would turn off active expiry, leaving only lazy expiry.

## Things that make Redis special

- **One thread for all data, on purpose.** No locks, simple code, atomic commands and
  scripts. Threads are used only for I/O and background jobs that never touch the keyspace
  in parallel with commands.
- **Every slow operation is cut into small pieces.** Rehashing moves one bucket per
  command plus 1 ms per cron call. Active expiry samples 20 keys and has a time budget.
  Eviction samples 5 keys. Nothing walks the whole dataset on the main thread.
- **Memory layout depends on size.** A 512-field hash is a flat 6 KB byte array, and one
  more field makes it a 28 KB hash table. Most real-world keys are small, so most of a
  real database is listpacks, intsets and embstrs.
- **Approximate algorithms are fine.** LRU, LFU and expiry are all probabilistic. With 5
  samples, approximate LRU kept 10,000 of 10,000 hot keys in my test, at zero
  per-key bookkeeping beyond 24 bits.
- **The kernel does the snapshotting.** `fork()` + copy-on-write gives a consistent
  snapshot without locks or versioning. The price is fork latency and duplicated pages, both
  of which grow with memory size.

## Where to start reading

1. `src/ae.c`: the whole event library in ~500 lines. Read `aeProcessEvents` (`:365`).
2. `src/server.c`: `main` (`:8369`), `beforeSleep` (`:1966`), `serverCron` (`:1581`),
   `processCommand` (`:4672`), `call` (`:4163`).
3. `src/networking.c`: `readQueryFromClient` (`:4004`), `processInputBuffer` (`:3801`),
   then `src/iothread.c`.
4. `src/dict.c`: `dictRehash` (`:406`), `dictExpandIfNeeded` (`:1704`).
5. `src/object.c` (encodings, `createStringObject` `:349`), `src/listpack.c` (its header
   comment describes the format), `src/t_hash.c`, `src/t_set.c`, `src/t_list.c`.
6. `src/expire.c` (`activeExpireCycle`, its long header comment) and `src/evict.c`
   (`evictionPoolPopulate`, the LFU comment block before `LFUGetTimeInMinutes`).
7. `src/rdb.c` (`rdbSaveBackground` `:2352`) and `src/aof.c`
   (`rewriteAppendOnlyFileBackground` `:3291`).
8. Try it (`sudo apt install redis-server redis-tools`):
   ```bash
   redis-server --port 6390 --dir /tmp/r --appendonly yes --daemonize yes
   redis-cli -p 6390 hset h f v ; redis-cli -p 6390 object encoding h
   redis-cli -p 6390 memory usage h samples 0
   redis-cli -p 6390 bgsave ; redis-cli -p 6390 info stats | grep fork
   redis-benchmark -p 6390 -t get -n 100000 -P 16 -q
   redis-cli -p 6390 shutdown nosave
   ```

---

[← 06. Linux eBPF](06-ebpf.md) · [Index](README.md) · [08. LSM trees →](08-lsm-trees.md)

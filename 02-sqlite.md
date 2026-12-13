# SQLite: a whole database in one library

Source read: `sqlite/sqlite` (GitHub mirror) at `3044c8b` (2026-11-01).
Experiments: Python's built-in `sqlite3` module (SQLite 3.40.1), 100,000-row table.

## What it is

SQLite is a full SQL database that is **a library, not a server**. There is no
separate process to install or connect to: your program links SQLite and calls
functions, and the whole database is **one ordinary file** on disk.

It runs inside every phone, browser, Mac, and countless apps. For example, Chrome's
history and the iOS contacts list are SQLite files.

Analogy: PostgreSQL is a restaurant you send orders to; SQLite is a kitchen
built into your own house.

```mermaid
flowchart LR
    subgraph cs["Client-server database (PostgreSQL, MySQL)"]
        app1["Your app"] -- "SQL over the network" --> srv["Database server process"]
        srv --> files1[("Many data files")]
    end
    subgraph emb["SQLite"]
        app2["Your app + SQLite library<br/>(same process)"] -- "plain file reads/writes" --> file2[("app.db<br/>one file")]
    end
```

## The layers (top to bottom)

| Layer | What it does | Source |
|---|---|---|
| Tokenizer + parser | Turns SQL text into a syntax tree. The grammar is compiled by SQLite's own parser generator, Lemon. | `tokenize.c`, `parse.y` |
| Planner / code generator | Picks how to run the query (scan, or which index) and emits **bytecode**. | `where.c` (`sqlite3WhereBegin` :6929, `wherePathSolver` :5937), `select.c` |
| VDBE (virtual machine) | Runs the bytecode, one opcode at a time: a big `switch` with ~190 opcodes. | `vdbe.c` (`sqlite3VdbeExec` :903) |
| B-tree | Stores rows and indexes as B-trees made of fixed-size pages. | `btree.c` (`sqlite3BtreeTableMoveto` :5840, `balance` :9166) |
| Pager | Caches pages in memory, and makes commits atomic with a journal or WAL. | `pager.c`, `wal.c` |
| VFS (OS layer) | Reads, writes, and locks files on each operating system. | `os_unix.c`, `os_win.c` |

Each layer only talks to the one below it. That is why SQLite is a good codebase to
learn database internals from: every concept sits in its own file.

```mermaid
flowchart TD
    sql["SELECT name FROM users WHERE id = 42"] --> parser["Tokenizer + parser<br/>tokenize.c, parse.y"]
    parser -- "syntax tree" --> planner["Planner / code generator<br/>where.c, select.c"]
    planner -- "bytecode program" --> vdbe["VDBE virtual machine<br/>vdbe.c"]
    vdbe -- "seek, read, insert rows" --> btree["B-tree<br/>btree.c"]
    btree -- "get page N" --> pager["Pager: page cache + journal/WAL<br/>pager.c, wal.c"]
    pager -- "read/write/lock bytes" --> vfs["VFS: OS layer<br/>os_unix.c, os_win.c"]
    vfs --> disk[("app.db")]
```

## 1. SQL becomes a tiny program (bytecode)

SQLite doesn't interpret SQL directly. It **compiles** each statement into bytecode
for its own virtual machine, the VDBE. `EXPLAIN` shows that program.

`EXPLAIN SELECT name FROM users WHERE id = 42`:

```
0 Init        jump to 7
7 Transaction start a read transaction
8 Goto        jump to 1
1 OpenRead    open a cursor on the table B-tree (root page 2)
2 Integer     r1 = 42
3 SeekRowid   move the cursor to rowid r1 (jump to 6 if not found)
4 Column      r2 = column 1 (name) of the current row
5 ResultRow   hand r2 back to the caller
6 Halt
```

Each opcode is one `case` in `vdbe.c` (`OP_SeekRowid` :5663, `OP_Column` :3047,
`OP_ResultRow` :1807). `ResultRow` pauses the VM and returns from `sqlite3_step()`;
the next `step()` call resumes it. That is how SQLite streams rows without
building the full result in memory.

```mermaid
sequenceDiagram
    participant App
    participant SQLite as SQLite API
    participant VM as VDBE
    App->>SQLite: sqlite3_prepare("SELECT ...")
    SQLite-->>App: statement (compiled bytecode)
    loop until SQLITE_DONE
        App->>SQLite: sqlite3_step()
        SQLite->>VM: run from where it paused
        VM-->>SQLite: hit ResultRow → pause
        SQLite-->>App: SQLITE_ROW (read columns)
    end
    App->>SQLite: sqlite3_finalize()
```

## 2. The file is a set of B-trees made of pages

- The file is split into **pages** (4096 bytes by default).
- The first 100 bytes are the file header, starting with `"SQLite format 3\0"`;
  the page size and page count follow (format documented in `btreeInt.h`).
- **Every table and every index is its own B-tree** inside the same file,
  identified by its root page number (stored in `sqlite_schema.rootpage`).
- Tables are B+trees keyed by `rowid`: rows live only in the leaves, while interior
  pages hold keys and child page pointers. Indexes are B-trees keyed by
  (column values, rowid).

Measured on the 100,000-row table:

| Fact | Value |
|---|---|
| Pages for `users` | 828 (825 leaf + 3 interior) |
| Tree depth | 3 levels |
| Root page type byte | 5 = interior table page (13 would be a leaf) |

So finding any one of 100,000 rows by `id` reads **3 pages**. Lookup cost grows
with log(rows), which is why it stays fast at millions of rows.

The measured shape of the `users` table B-tree (from SQLite's `dbstat` table):

```mermaid
flowchart TD
    root["Page 2: root (interior)<br/>1 key, 2 children"]
    root --> i1["Interior page<br/>413 children"]
    root --> i2["Interior page<br/>412 children"]
    i1 --> l1["Leaf: rows 1–152"]
    i1 --> l2["Leaf: rows 153–292"]
    i1 --> l3["... 411 more leaves<br/>(~140 rows each)"]
    i2 --> l4["... 412 leaves<br/>up to row 100,000"]
```

Looking up `id = 42`: read page 2 → read the left interior page → read leaf
"rows 1–152" → find row 42 inside it. Three page reads.

Inside every B-tree page, cell pointers grow from the front and cells grow from the
back, so a page can insert in sorted order without moving the cell data:

```mermaid
flowchart LR
    h["Page header<br/>8-12 bytes:<br/>type, cell count"] --> ptr["Cell pointer array<br/>2 bytes per cell,<br/>sorted by key"]
    ptr --> free["Free space"]
    free --> cells["Cells (row data),<br/>packed from the<br/>end of the page"]
```

When a page fills up, `balance()` (`btree.c:9166`) splits it and redistributes
cells across neighbor pages. Large rows spill into overflow pages.

## 3. Why indexes matter: the planner

```
WHERE email = 'user77777@x.com'
  no index:    SCAN users                                  -> reads all 825 leaves
  with index:  SEARCH users USING INDEX idx_email (email=?) -> ~3 pages in the index + ~3 in the table
```

The planner (`where.c`) estimates the cost of each possible plan, including join
orders (`wherePathSolver`), and emits the bytecode for the cheapest one.

```mermaid
flowchart LR
    subgraph scan["Without index: SCAN"]
        t1["Table B-tree"] --> all["Read all 825 leaves,<br/>check email on every row"]
    end
    subgraph search["With index: SEARCH"]
        ix["Index B-tree<br/>(email, rowid), sorted by email"] -- "find 'user77777@x.com'<br/>→ rowid 77778<br/>~3 pages" --> t2["Table B-tree<br/>seek rowid 77778<br/>~3 pages"]
    end
```

## 4. Crash safety: journal and WAL

A commit must be all-or-nothing, even if the power fails mid-write. The pager
offers two ways.

**Rollback journal (the default).** Before changing a page, copy its *original*
contents to `db-journal`, then write the new page into the database file. On crash,
`pager_playback()` (`pager.c:2872`) copies the originals back. Deleting the journal
is the moment of commit.

```mermaid
sequenceDiagram
    participant W as Writer
    participant J as app.db-journal
    participant D as app.db
    W->>J: 1. copy ORIGINAL page 7
    W->>J: fsync (originals are safe)
    W->>D: 2. overwrite page 7 with new data
    W->>D: fsync
    W->>J: 3. delete journal = COMMIT
    Note over W,D: Crash before step 3? On next open, the journal still exists,<br/>so the originals are copied back (rollback).
```

**WAL (`PRAGMA journal_mode=WAL`).** Do the reverse: append the *new* page versions
to `db-wal` and leave the database file unchanged. Readers check the WAL first
(`sqlite3WalFindFrame`, `wal.c:3737`), using the `-shm` index. A **checkpoint**
later copies WAL pages back into the main file (`walCheckpoint`, `wal.c:2282`).

```mermaid
sequenceDiagram
    participant W as Writer
    participant R as Reader
    participant L as app.db-wal
    participant D as app.db
    W->>L: append NEW page 7 as a frame
    W->>L: last frame of the transaction is marked "commit", fsync = COMMIT
    R->>L: need page 7? newest committed copy is in the WAL
    R->>D: other pages: read from the main file
    Note over W,D: Later, a checkpoint copies WAL frames into app.db<br/>and the WAL starts over.
    W->>D: checkpoint: write page 7
```

Measured: updating 1,000 rows produced a WAL of **32,992 bytes**
= 32-byte header + 8 frames × (24-byte frame header + 4096-byte page).
So the update touched exactly 8 pages. After `wal_checkpoint(TRUNCATE)` the WAL
was 0 bytes.

```mermaid
flowchart LR
    hdr["WAL header<br/>32 bytes"] --> f1["Frame 1<br/>24 B header +<br/>4096 B page"] --> f2["Frame 2"] --> dots["..."] --> f8["Frame 8<br/>(commit flag set)"]
```

Why WAL is popular: readers never block the writer and the writer never blocks
readers, because readers keep seeing the old pages until they finish.
Appending to one file is also faster than random writes.

## 5. Things that make SQLite special

- **One file, one library**: about 180k lines of C in `src/` (including comments, excluding tests), shipped as a single
  `sqlite3.c` "amalgamation" file, which also lets the compiler optimize across it.
- **Dynamic typing**: a column's type is only a preference ("type affinity"); any
  value can be stored in any column.
- **Testing**: the project reports 100% branch test coverage and far more test code
  than library code (per sqlite.org).
- **Locking**: one writer at a time for the whole file, with many concurrent
  readers. This is simple and enough for most embedded uses. File locks live in
  the VFS (`unixLock`, `os_unix.c:1866`).

## Where to start reading

1. `btreeInt.h` header comment: the file format, explained in prose.
2. `vdbe.c`: pick an opcode from `EXPLAIN` output and read its `case`.
3. `wal.c` header comment: the WAL format and checkpoint rules.

---

[← 01. Parca](01-parca.md) · [Index](README.md) · [03. Git →](03-git.md)

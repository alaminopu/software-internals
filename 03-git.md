# Git: a content-addressed filesystem with history on top

Source read: `git/git` at `50fe5cc` (2026-10-30). Format docs: `Documentation/gitformat-*.adoc`.
Experiments: a scratch repository with Git 2.39.5 (to get stable hashes, the dates are fixed at
`2026-11-01T12:00:00Z` and the author is `Demo <d@x>`).

## What it is

Git looks like a version control tool, but underneath it is a small **key-value
store** where the key is the hash of the value. Everything else (commits, branches,
merges) is built from a few simple pieces on top of that store.

Linus Torvalds called it "a stupid content tracker": it doesn't store *changes*,
it stores *snapshots* of the whole project, and makes them cheap by never storing
the same content twice.

The four ideas to understand:

1. **Objects**: every file, folder, and commit is an object named by the hash of its content.
2. **The commit graph**: commits point to their parents, forming history.
3. **Refs**: branches and tags are just files containing a commit hash.
4. **The index**: a staging file that holds the next commit you're building.

```mermaid
flowchart LR
    wt["Working tree<br/>files you edit"] -- "git add" --> idx["Index (staging)<br/>.git/index"]
    idx -- "git commit" --> repo[("Object store<br/>.git/objects")]
    repo -- "git checkout / restore" --> wt
    refs["Refs<br/>.git/HEAD, .git/refs/"] -. "point into" .-> repo
```

## 1. Objects: content addressing

Every object is stored under the hash of its own bytes. The bytes are a short
header (`<type> <size>\0`) followed by the content.

Checked by hand: the file `hello.txt` containing `hello\n` (6 bytes):

```
$ printf 'blob 6\0hello\n' | sha1sum
ce013625030ba8dba906f756967f9e9ca394464a
$ git hash-object hello.txt
ce013625030ba8dba906f756967f9e9ca394464a      ← same
```

That's the whole trick: the **name is computed from the content**. Same content →
same name, anywhere in the world. Change one byte → a different name.

```mermaid
flowchart LR
    c["Content<br/>hello + newline (6 bytes)"] --> h["Prepend header<br/>'blob 6' + NUL byte + content"]
    h --> sha["SHA-1<br/>ce013625…"]
    h --> z["zlib compress<br/>21 bytes"]
    sha --> path[".git/objects/ce/013625…<br/>(first 2 hex chars = folder)"]
    z --> path
```

The header is written by `format_object_header` (`object-file.c:102`); loose objects
are written by `write_loose_object` (`odb/source-loose.c:759`). Git uses a hardened
SHA-1 that detects known collision attacks (`sha1dc/`), and new repositories can opt
into SHA-256 (`Documentation/technical/hash-function-transition.adoc`).

### The four object types

| Type | Holds | Example from the experiment |
|---|---|---|
| **blob** | A file's bytes. No name, no permissions. | `ce01362` = `hello\n` |
| **tree** | A directory: list of (mode, type, hash, name) | `100644 blob ce01362 hello.txt` |
| **commit** | One tree + parent commit(s) + author + message | see below |
| **tag** | A named, annotated pointer to another object | `object e82aee7… type commit tag v1` |

A real commit object, printed with `git cat-file -p`:

```
tree 0c05e5fd2e65b63a31838e653c0724a877d525b5
parent e82aee7243549ef2d7354a9114181c883ebf29d9
author Demo <d@x> 1793534400 +0000
committer Demo <d@x> 1793534400 +0000

Second commit
```

It is just text. Because the commit includes its parent's hash, and the parent
includes *its* parent's hash, a commit hash fingerprints **the entire history**
behind it. Changing an old commit changes every hash after it; that's why
rewriting history is visible.

## 2. Snapshots that share everything unchanged

The experiment made two commits:

1. Commit 1: `hello.txt` (`hello`) and `src/app.py`.
2. Commit 2: append `world` to `hello.txt`.

Commit 1 created **5 objects**. Commit 2 created only **3 more** (8 total): a new
blob for the changed file, a new root tree, and the commit. The `src` tree and
`app.py` blob were reused as-is, because their content (and so their hash) didn't change.

```mermaid
flowchart TD
    c2["commit 3294063<br/>Second commit"] -- parent --> c1["commit e82aee7<br/>First commit"]
    c2 --> t2["tree 0c05e5f<br/>(root)"]
    c1 --> t1["tree 452af30<br/>(root)"]
    t1 -- "hello.txt" --> b1["blob ce01362<br/>hello"]
    t2 -- "hello.txt" --> b2["blob 94954ab<br/>hello world"]
    t1 -- "src/" --> ts["tree 212c4fd<br/>src (shared)"]
    t2 -- "src/" --> ts
    ts -- "app.py" --> ba["blob b80e322<br/>print(&quot;hi&quot;)"]
```

So each commit is a **full snapshot**, but an unchanged directory costs nothing:
both root trees point at the same `src` tree. This is also why `git diff` between
two commits is fast: if two subtree hashes are equal, Git skips that whole folder
without looking inside.

## 3. Refs: branches are 41-byte files

A branch is a file containing a commit hash. `HEAD` says which branch you're on.

```
$ cat .git/HEAD
ref: refs/heads/main
$ cat .git/refs/heads/main
32940631adacbbc38f493cf357e8d1924fa83aa1
```

```mermaid
flowchart LR
    HEAD["HEAD<br/>ref: refs/heads/main"] --> main["refs/heads/main"]
    main --> c3["commit C"]
    feature["refs/heads/feature"] --> c2
    tag["refs/tags/v1"] --> tagobj["tag object v1"] --> c2
    c3 -- parent --> c2["commit B"] -- parent --> c1["commit A"]
```

- **Creating a branch** writes one small file. Nothing is copied.
- **Committing** writes new objects, then moves the current branch's file to the new
  commit (`refs_update_ref`, `refs.c:1579`).
- **"Detached HEAD"** means `.git/HEAD` contains a commit hash directly instead of
  `ref: refs/heads/…`.
- In large repositories, refs are also collected into one `packed-refs` file (or the
  newer *reftable* format), but the idea is the same: a name → a hash.

What `git commit` does, step by step:

```mermaid
sequenceDiagram
    participant U as You
    participant I as Index
    participant O as Object store
    participant R as refs/heads/main
    U->>I: git add (blobs are written now)
    U->>O: git commit: write tree objects from the index
    O-->>U: root tree hash
    U->>R: read current commit (becomes the parent)
    U->>O: write commit object (tree + parent + message)
    U->>R: update main → new commit hash
```

Note that `git add` already writes the blob into `.git/objects`. The commit only adds
trees and the commit object.

## 4. The index: the staging area as a file

`.git/index` is a binary file listing every tracked path with its blob hash and
**cached file metadata** (size, modification time, inode…). From the experiment:

```
$ xxd .git/index | head -1
00000000: 4449 5243 0000 0002 0000 0001 ...    "DIRC", version 2, 1 entry
```

`DIRC` stands for "dircache", Git's original name for the index
(`Documentation/gitformat-index.adoc`).

```mermaid
flowchart LR
    hdr["Header<br/>DIRC · version · entry count"] --> e["Entries, sorted by path<br/>stat data · mode · blob hash · path"]
    e --> ext["Extensions<br/>e.g. TREE cache"]
    ext --> sum["Checksum<br/>of the whole file"]
```

Why store file metadata? **Speed.** `git status` doesn't hash every file. For each
entry it compares the file's current size and timestamps with the cached ones
(`ie_match_stat`, `read-cache.c:380`). Only files whose metadata changed get re-hashed.
On a huge repo, that's the difference between milliseconds and minutes.

There's a subtle edge case Git handles: a file modified in the same second the index
was written looks unchanged by timestamp. Git marks such entries "racy" and re-checks
their content (`is_racy_timestamp`, `read-cache.c:365`).

## 5. Packfiles: where the real compression happens

New objects start as **loose** files: one zlib-compressed file per object. That's
simple but wasteful when a big file changes a little: each version is a full copy.

`git gc` (and `git push`/`fetch`) packs objects into a **packfile** and stores
similar objects as **deltas** against each other.

Measured: a 143 KB text file, committed, then edited 50 times (one character each):

| | Objects | Size on disk |
|---|---|---|
| Loose (before `git gc`) | 158 | **643.5 KiB** |
| Packed (after `git gc`) | 158 | **23.8 KiB** (27× smaller) |

Inside the pack (from `git verify-pack -v`):

- The **newest** version of the file is stored in full: 142,890 bytes → 5,475 compressed.
- Each **older** version is a delta of about **31 bytes**: "copy these ranges from the
  base, insert this byte."
- Deltas chain: the oldest version sat 48 deltas away from the full copy (the default
  limit is `depth = 50`, `builtin/pack-objects.c:230`).

```mermaid
flowchart LR
    full["Newest version<br/>stored in full<br/>142,890 B → 5,475 B"] --> d1["edit 49<br/>delta ~31 B"]
    d1 --> d2["edit 48<br/>delta ~31 B"]
    d2 --> dots["… "]
    dots --> d50["oldest version<br/>delta ~31 B<br/>(48 hops from full)"]
```

The newest is stored in full **on purpose**: you usually check out recent versions,
so they should be fastest to read. The sort that picks delta candidates says so in
a comment, `/* newest first */` (`type_size_sort`, `builtin/pack-objects.c:2648`).

How Git picks delta pairs, since comparing every object with every other is too slow:

```mermaid
flowchart TD
    all["All objects to pack"] --> sort["Sort by type, then by a hash of the<br/>file NAME, then by size (largest first)"]
    sort --> win["Slide a window of 10 objects<br/>(window = 10)"]
    win --> try["try_delta: compute a delta against<br/>each object in the window"]
    try --> keep["Keep the smallest result,<br/>if it's smaller than storing in full"]
```

Sorting by file name puts every version of `big.txt` next to each other, so they
land in the same window (`find_deltas`, `builtin/pack-objects.c:2986`).

Reading an object back: look up its offset in the `.idx` file (a sorted hash table
with a 256-entry fan-out, `find_pack_entry_one`, `packfile.c:1815`), read the base,
then apply each delta in the chain (`patch_delta`, `patch-delta.c:15`).

```mermaid
flowchart TD
    want["Need object 8a016ff"] --> idx[".idx file<br/>fan-out table +<br/>binary search"]
    idx --> off["offset 18560<br/>in .pack"]
    off --> dlt["It's a delta →<br/>follow base pointer"]
    dlt --> base["…until a full object"]
    base --> apply["apply deltas back<br/>up the chain"]
    apply --> out["Original bytes"]
```

The pack files in the experiment: `.pack` 18,916 B (the data), `.idx` 5,496 B (hash →
offset), `.rev` 684 B (offset → position, for reverse lookups).

## 6. How common commands map to these pieces

| Command | What actually happens |
|---|---|
| `git add f` | Hash `f`, write a blob, update its entry in the index |
| `git commit` | Write trees from the index, write a commit, move the branch ref |
| `git branch x` | Create `.git/refs/heads/x` containing the current commit hash |
| `git checkout x` | Change `HEAD`; update index + working tree to x's tree (`unpack_trees`, `unpack-trees.c:1886`) |
| `git status` | Compare working tree ↔ index (stat data first), index ↔ HEAD's tree |
| `git merge` | Find the common ancestor commit, combine the two sides' changes, write a commit with **two parents** |
| `git gc` | Pack loose objects with deltas, drop unreachable ones |
| `git push` | Find commits the remote lacks, send them as one packfile, update the remote ref |

## Things that make Git special

- **Integrity for free**: since every name is a hash of the content, corruption or
  tampering is detectable just by re-hashing.
- **Cheap branches**: a branch is a 41-byte file.
- **Dedup everywhere**: identical files across commits, branches, even forks are one object.
- **Snapshots in the model, deltas in storage**: the logical model is simple
  (full snapshots); the physical storage is compact (packs with deltas).

## Where to start reading

1. `Documentation/gitformat-loose.adoc`, `gitformat-index.adoc`, `gitformat-pack.adoc`: the formats in prose.
2. `object-file.c`: hashing and object headers.
3. `builtin/pack-objects.c`: `type_size_sort`, `find_deltas`, `try_delta`.
4. `patch-delta.c`: the whole delta format decoder in about 80 lines.
5. Try it yourself: `git cat-file -p HEAD`, `git cat-file -p HEAD^{tree}`,
   `git verify-pack -v .git/objects/pack/*.idx`.

---

[← 02. SQLite](02-sqlite.md) · [Index](README.md) · [04. TigerBeetle →](04-tigerbeetle-dst.md)

# Text editor buffers: gap buffers, piece trees, ropes, and Vim's swap-file B-tree

Sources read: `microsoft/vscode` at `aace354` (2026-11-04; `src/vs/editor/common/model/pieceTreeTextBuffer/`:
`pieceTreeBase.ts`, `rbTreeBase.ts`, `pieceTreeTextBufferBuilder.ts`, `pieceTreeTextBuffer.ts`, plus a look at
`model/intervalTree.ts`), `zed-industries/zed` at `8a41a5c` (2026-11-04; `crates/rope/src/{rope.rs,chunk.rs}`,
`crates/sum_tree/src/{sum_tree.rs,cursor.rs}`, `crates/text/src/{text.rs,anchor.rs,locator.rs,undo_map.rs}`),
`cessen/ropey` at `1992665` (2026-09-09, version 1.6.1; `src/tree/`, `src/rope.rs`), `neovim/neovim` at `b4d549f`
(2026-11-03; `src/nvim/memline.c`, `memfile.c`, `memfile.h`, `undo.c`, `undo_defs.h`, `marktree.c`), and GNU Emacs
from `emacs-mirror/emacs` at `9996719` (2026-11-04; `src/insdel.c`, `src/buffer.h`, `src/buffer.c`).
Docs cited: Peng Lyu, *Text Buffer Reimplementation* (VS Code blog, 2018-03-23), and Raph Levien's *Rope science*
series for xi-editor (parts 1, 2, 4 and 5, 2016) and the *xi CRDT details* page (xi-editor.io/docs).
Experiments: my own gap buffer, piece table and rope in plain JavaScript (Node 26.12.1); VS Code's real piece tree,
bundled from the source above with esbuild 0.25 (I did not use the npm package `vscode-textbuffer`: its only version
is 1.0.0 from 2018); ropey 1.6.1 built from the clone with a minimal rustup toolchain (rustc 1.99.1, release build in
9.4 s); the **Neovim 0.12.6** release binary (Debian's apt package is 0.7.2, too old); and **GNU Emacs 28.2** from
Debian's `emacs-nox`. The Emacs and Neovim sources I read are newer than those binaries. I did not build or run Zed:
it is far too big for this machine, so all Zed claims come from reading the source. Test files: Linux kernel `.c`
files (`kernel/ mm/ fs/ net/`), filtered to printable ASCII, cut to 10 MB (354,122 lines) and repeated to 100 MB
(3,611,952 lines). The test machine is a VM: 1 vCPU shared with other workloads, 2 GB RAM. Timings are best of 2 runs
and still swing up to 2.6x between runs.

## What it is

A text editor holds a document in memory and changes it a few characters at a time, thousands of times a minute.
At the same time it must answer questions about the text very fast: "what is on line 51,234?" (to draw the screen),
"which byte offset is line 12, column 7?" (to apply a compiler error or an LSP edit), "where did my cursor go after
someone else's edit?". The **buffer** is the data structure that stores the text. Every editor picks one:

| Editor | Buffer | Index for lines | Where in the source |
|---|---|---|---|
| Emacs | **gap buffer**: one array with a hole at the cursor | none in the buffer (it scans for newlines, with a cache) | `src/insdel.c` |
| VS Code | **piece tree**: piece table + red-black tree | line-feed counts in every tree node | `pieceTreeBase.ts` |
| Zed | **rope** on a generic **SumTree** (a B-tree with summaries), plus a CRDT layer | `TextSummary` in every node | `crates/rope`, `crates/sum_tree`, `crates/text` |
| Helix, many Rust tools | **ropey** rope | `TextInfo` in every node | `ropey/src/tree` |
| Vim, Neovim | **memline**: a B-tree of 4 KB line blocks stored in a swap file | line counts in pointer blocks | `memline.c`, `memfile.c` |

Analogy: a gap buffer is a notebook where you keep a blank page open at the place you are writing. A piece table is
a film editor's cut list: the original reel never changes, and the list says which parts of which reel to play. A
rope is a library index: shelves of short text chunks, and the catalogue at each level says how many lines each
shelf holds, so you can jump to line one million without reading what comes before it.

Around the buffer sit the other parts this note covers: **markers/anchors** (positions that move with edits), the
**line/column ↔ offset** conversion, **undo**, **syntax highlighting** (which needs to know exactly what changed),
and **multiple cursors** (many edits at once).

```mermaid
flowchart TD
    keys["Key press or LSP edit<br/>replace range with text"] --> buf["Buffer<br/>gap buffer, piece tree, rope, memline"]
    buf -- "edit delta: old range, new range" --> marks["Markers and anchors<br/>cursors, selections, diagnostics"]
    buf -- "edit delta" --> syn["Syntax layer<br/>tree-sitter re-parse or per-line tokenizer state"]
    buf -- "inverse edit or edit id" --> undo["Undo history<br/>list, tree (Vim), or CRDT undo counts (Zed)"]
    buf -- "line N to offset, offset to line and column" --> view["View: draw visible lines<br/>LSP positions in UTF-16"]
    marks --> view
    syn --> view
    disk[("File on disk")] -- "load in chunks" --> buf
    buf -- "Vim: blocks spill to swap file" --> swap[("Swap file<br/>4 KB blocks")]
```

## 1. Why a plain string fails

The simplest buffer is one string. Inserting one character at position *p* means building a new string: copy *p*
bytes, the new character, then the rest. That is O(n) per keystroke. For 10 MB that is a 10 MB copy every time you
type.

The other simple design is **an array of lines**. VS Code used it until version 1.21. The 2018 blog post explains why
they dropped it: one user could not open a 35 MB file with **13.7 million lines**. Every line was a `ModelLine`
object of about 40-60 bytes, so the array alone used about **600 MB** (numbers from the blog, not measured by me).
Splitting the file into one string per line also made opening slow.

**Experiment: the naive string.** `Naive` in my `structs.js` is
`this.s = this.s.slice(0, p) + x + this.s.slice(p)`. V8 builds a *cons string* (a lazy concatenation, really a tiny
rope) for `+`, but the next `slice` flattens it, so every insert copies the whole 10 MB. The benchmark inserts 1
character at a time (every 40th is a newline) for 15 s, then looks up random line starts.

| 10 MB file, Node 26 | inserts/s, local typing | inserts/s, random position | line starts/s |
|---|---|---|---|
| Naive string | 105 | 101 | 128-286 (`indexOf` from the top) |

About 100 inserts per second is 10 ms per keystroke, or about 1 GB/s of copying. That is just usable for one person
typing, but any batch edit (replace-all, a formatter, multi-cursor) will freeze the editor. Every structure below
avoids copying the whole text.

## 2. The gap buffer (Emacs): one array with a hole at the cursor

A **gap buffer** is one array holding the whole text with a single empty region, the **gap**, in it. The text is
`[0, gap_start)` plus `[gap_end, size)`. Typing writes into the gap and moves `gap_start` right by one: O(1), no
copy. To edit somewhere else, the editor first **moves the gap**: it `memmove`s the bytes between the old gap and the
new position to the other side of the gap. This is cheap when edits are close to each other, which is how people
type.

```mermaid
flowchart LR
    subgraph before["Before: gap at position 5"]
        a1["H e l l o"] --- g1["gap: 2000 free bytes"] --- b1["  w o r l d"]
    end
    subgraph after["Insert at position 2: move the gap left by 3"]
        a2["H e"] --- g2["gap"] --- b2["l l o   w o r l d"]
    end
    before -- "gap_left: memmove the 3 bytes l l o<br/>to just after the gap" --> after
```

The Emacs code is short:

- `struct buffer_text` (`buffer.h:240`) holds `beg` (the array), `gpt`/`gpt_byte` (gap start as a char and a byte
  position, because Emacs stores UTF-8-like multibyte text) and `gap_size`. `GPT_ADDR` (`buffer.h:81`) is
  `beg + gpt_byte - BEG_BYTE`.
- `gap_left` (`insdel.c:110`) moves the gap toward the start with `memmove`, in steps of at most 32,000 bytes so a
  quit (C-g) can interrupt it. The comment calls that 32 KB step "dates back to before 1991". `gap_right`
  (`insdel.c:173`) is the mirror image.
- `make_gap` (`insdel.c:578`) grows the gap by `max(nbytes_added, (Z - BEG) / 64)`, and `make_gap_larger`
  (`insdel.c:467`) adds `GAP_BYTES_DFL` = 2000 more (`buffer.h:205`). So the gap grows by at least 1/64 of the
  buffer. The comment explains why: growing by a fixed amount made `set-buffer-multibyte` on a 224 MB file O(n²).
- **Markers** (saved positions) are a plain linked list. `adjust_markers_for_insert` (`insdel.c:288`) walks every
  marker of the buffer on every insert and shifts the ones after the insertion point. That is O(number of markers)
  per edit.

**Experiment: watching the gap in Emacs 28.2.** `emacs -Q --batch -l gap.el` on the 10 MB file, printing
`(gap-position)` and `(gap-size)`:

```
after find-file                    point=1         gap-position=10000001  gap-size=2000
insert at 1000                     point=1001      gap-position=1001      gap-size=1999
insert again (no move)             point=1002      gap-position=1002      gap-size=1998
goto middle (gap stays)            point=5000001   gap-position=1002      gap-size=1998
insert at middle (gap moved)       point=5000002   gap-position=5000002   gap-size=1997
insert 5000 chars (gap grew)       point=5005002   gap-position=5005002   gap-size=155247
1000 local inserts:  (0.052974037 1 0.03146899300000001)
1000 random inserts: (0.441352656 0 0.0)
1000 random goto-line (forward-line): (26.374408717999998 0 0.0)
```

What this shows:

- After loading, the gap sits at the **end** with 2000 bytes (`GAP_BYTES_DFL`).
- Moving the cursor does not move the gap. Only an edit does (`goto middle` leaves it at 1002).
- The 5000-character insert did not fit in the 1997-byte gap, so `make_gap` grew it by 10,000,003 / 64 = 156,250
  plus 2000. 1997 + 156,250 + 2000 − 5000 = **155,247**, exactly what Emacs printed. My source is newer than 28.2,
  but this rule clearly already existed in 28.2.
- 1000 inserts at the cursor took 53 ms, and 31 ms of that was one garbage collection (the third number). 1000 inserts
  at random places took 441 ms: **0.44 ms each**, which is the cost of moving the gap about 3.3 MB on average.
- Going to a random line with `forward-line` from the top took **26 ms per jump** on 10 MB. The gap buffer has no
  line index. Emacs has a newline cache (`cache-long-scans`, from memory, not checked in source), but it did not help
  for random jumps here.

On the 100 MB file: `find-file-literally` took 693 ms, and moving the gap across the whole file (insert at the start,
then at the end) took 60 ms, about 1.7 GB/s. The first of those inserts took 156 ms because 54 ms of GC ran during it.

**Experiment: my JS gap buffer.** `GapBuffer` in `structs.js` is about 30 lines: a `Uint8Array`, `copyWithin` to move
the gap, and a growth step of 64 KB + 1/8 of the size.

| 10 MB file, Node 26, best of 2 | local typing | random position | bytes moved by the gap | line starts/s |
|---|---|---|---|---|
| Gap buffer | 3.65 M inserts/s | 4,285 inserts/s (1,641 in the other run) | 5 MB in total (local), 217 GB (random, 64k inserts) | 47-67 |

For local typing the gap buffer is as fast as anything here. At random positions it is about 40x faster than the
naive string, but still 3 orders of magnitude slower than a tree. With no line index, a line lookup is a full scan.
This is why Emacs is excellent for typing, and why it struggles with very long lines and huge files.

## 3. Piece tables and VS Code's piece tree

A **piece table** never changes the loaded text. It keeps:

- the **original buffer** (the file, read-only);
- an **add buffer** that only grows (everything ever typed is appended to it);
- a list of **pieces**, each `(which buffer, start, length)`. Reading the pieces in order gives the document.

Inserting in the middle of a piece splits it into a left piece, a new piece pointing at the add buffer, and a right
piece. Deleting only shortens or removes pieces. No text is ever copied. Undo is easy because old pieces still point
at valid text. The weakness is lookup: a flat list of pieces must be walked from the start.

VS Code's version (the blog calls it "Multiple buffer piece table with red-black tree, optimized for line model")
makes four changes:

1. **Many original buffers, no concatenation.** The file arrives in 64 KB chunks from `fs.readFile`. Each chunk
   becomes its own `StringBuffer` (`pieceTreeBase.ts:143`) instead of being joined into one huge string.
   `_buffers[0]` is the shared change buffer (`:270`, "0 is change buffer, others are readonly original buffer").
2. **Line starts per buffer, not per piece.** Each `StringBuffer` has a `lineStarts` array, a `Uint32Array` or
   `Uint16Array` when possible (`createLineStartsFast`, `:37`). Buffers are read-only or append-only, so these offsets
   never move. A `Piece` (`:127`) stores its start and end as `BufferCursor {line, column}` *inside its buffer*, plus
   `length` and `lineFeedCnt`. The blog says this change alone made the buffer 3x faster.
3. **A red-black tree of pieces.** `TreeNode` (`rbTreeBase.ts:8`) stores `size_left` and `lf_left`: the length and
   the line-feed count of its **left subtree**. To find offset *o* or line *L*, you walk down from the root and
   subtract as you go right. Rotations fix these two fields (`leftRotate`, `rbTreeBase.ts:125`), and
   `updateTreeMetadata` (`:378`) adds a delta up the parent chain after an edit. Lookup by offset is `nodeAt`
   (`pieceTreeBase.ts:1495`). Lookup by line is in `getLineRawContent` (`:1253`).
4. **Caches for the common case.** `_lastChangeBufferPos` (`:276`): if you type at the end of the piece that was the
   last thing appended to the change buffer, `insert` (`:849`) just extends that piece (`appendToNode`). No new node.
   `_lastVisitedLine` (`:278`) remembers the last `getLineContent` result. `PieceTreeSearchCache` (`:207`) remembers
   the last node found by offset or line.

```mermaid
flowchart TD
    root["root: piece in buffer 1, bytes 30000 to 65536<br/>size_left = 30000, lf_left = 700"]
    l["piece in buffer 1, bytes 0 to 30000<br/>size_left = 0, lf_left = 0"]
    r["piece in buffer 2, bytes 0 to 65536<br/>size_left = 5, lf_left = 0"]
    rl["piece in buffer 0, the change buffer<br/>5 typed chars, lineFeedCnt = 0"]
    root -- left --> l
    root -- right --> r
    r -- left --> rl
    bufs["Buffers, never edited in place:<br/>0 = change buffer, append-only, own lineStarts<br/>1, 2, ... = 64 KB chunks of the file, read-only, own lineStarts"]
    rl ~~~ bufs
```

The in-order walk (file bytes 0-30000, file bytes 30000-65536, the 5 typed chars, then the second file chunk) is the
document: here the user typed 5 characters at the end of the first 64 KB chunk. To find line 1000 you compare with `lf_left` at each node,
the same way you would search a binary search tree by key, but the "key" is computed from subtree sums. The blog
explains why the stored values are *left-subtree* sums and not absolute positions: absolute values would have to be
updated in every node after the edit point, which is O(n) again.

**Experiment: VS Code's real piece tree.** I bundled `pieceTreeTextBufferBuilder.ts` and its imports with
`esbuild entry.ts --bundle --platform=node`. That gives a 243 KB `pt.js` with the real `PieceTreeBase`. Then I
loaded each file the way VS Code does, in 64 KB `acceptChunk` calls, and called `pt.insert(offset, ch, true)` and
`tb.getLineContent(line)`:

| VS Code piece tree, Node 26 | 10 MB | 100 MB |
|---|---|---|
| load (CPU time; wall time was 1.5-2.6 s for 100 MB on the busy VM) | 62 ms | 519 ms |
| tree nodes after load | 153 | 1,526 (one per 64 KB chunk) |
| JS heap added by the load | 10 MB | **103 MB** (1.03 bytes per byte) |
| RSS after load (process baseline 43 MB) | 76 MB | 188 MB |
| 100k inserts at one cursor | 180k/s, nodes 153 → 155 | 180k/s, nodes 1,526 → 1,528 |
| 100k inserts at random positions | 31k/s, nodes → **197,775** | 46k/s, nodes → 199,940 |
| `getLineContent`, random lines, before edits | 483k-526k/s | 224k-261k/s |
| `getLineContent` after 100k random inserts | 86k/s | 134k/s |
| heap after 100k random inserts | 51 MB | 145 MB |

(I counted nodes with the class's own `iterate`, which also calls back for the SENTINEL leaves, so the raw count is
2n+1. The table shows n.)

What this shows:

- **Local typing creates no nodes.** 100k keystrokes at one cursor added 2 nodes in total: the first insert split one
  piece, and the rest went through the `appendToNode` fast path.
- **Random edits create 2 nodes per insert** (left/new/right split). After 100k random inserts the tree has 200k
  nodes, and line lookups get 3-6x slower. This is the "Achilles heel" the blog describes.
- **Memory is about the file size.** For ASCII text V8 keeps one byte per character, so the heap grew by 103 MB for
  100 MB. A file with any non-Latin-1 character would be stored as UTF-16, 2 bytes per character (V8 behaviour, from
  memory, not measured here).
- My 60-line `PieceTable` with a *flat array* of pieces does local typing at 4.6-5.7 M/s (it is simpler) but random
  inserts drop to 3-4.5k/s as the array of pieces grows, and line lookups to 2.6k/s with 91k-133k pieces. The tree is
  what makes VS Code's version scale.

## 4. Ropes: balanced trees of chunks with summaries (ropey, xi, Zed)

A **rope** stores text as a balanced tree whose leaves are short strings (**chunks**) and whose internal nodes store a
**summary** of their subtree: byte length, char count, newline count, UTF-16 length, and so on. Two ideas make it
work:

1. **Every query is a descent.** To find line *L*, look at the children's newline counts, skip whole subtrees, and
   descend. Depth is O(log n).
2. **Summaries combine.** Raph Levien's *Rope science, part 1* frames this as MapReduce: the summary of a node is the
   "sum" of its children's summaries, and the sum operation is a **monoid** (an associative operation with an
   identity). After an edit you recompute only the nodes on the path to the root, "O(log n), so we're talking
   microseconds". Part 4 shows that even bracket matching fits: store `(total nesting, minimum nesting)` per node,
   combined as `(t1 + t2, min(m1, t1 + m2))`, and you can find the matching bracket in O(log n). Part 2 adds
   **metrics**: each unit you might index by (bytes, chars, lines, UTF-16 units) is a different metric on the same
   tree, so converting between them is one descent.

Ropes are usually **persistent**: nodes are reference-counted and never modified while shared. Cloning a rope is
copying one pointer. This gives cheap snapshots for background work (saving, syntax highlighting, LSP sync) while the
user keeps typing.

### ropey

`Node` (`src/tree/node.rs:13`) is either `Leaf(NodeText)` or `Internal(NodeChildren)`. Every child slot carries a
`TextInfo` (`text_info.rs:7`) with `bytes`, `chars`, `utf16_surrogates` and `line_breaks`. Node sizes are computed so
each node is about `TARGET_TOTAL_SIZE = 1024` bytes (`tree/mod.rs:37`). Children are `Arc<Node>`, and edits call
`Arc::make_mut` (`rope.rs:374`): copy-on-write, so a node is copied only if a clone still shares it.

### Zed: one generic SumTree for everything

Zed generalizes the rope into **`SumTree<T>`** (`sum_tree.rs:213`), a B-tree of any `Item` type with a `Summary`:

- `Item::summary()` maps an item to its summary, and `Summary::add_summary` combines them (`sum_tree.rs:34-55`).
- `Node` (`:1269`) is `Internal { child_summaries, child_trees }` or `Leaf { items, item_summaries }`, with up to
  `2 * TREE_BASE` = 12 entries (`TREE_BASE = 6`, `:18`). Each node is behind an `Arc`.
- A **`Dimension`** (`:95`) is anything that can be accumulated from summaries: a byte offset, a `Point`
  (row/column), a UTF-16 offset. A `Cursor` (`cursor.rs`) seeks by one dimension and reports the position in
  others, e.g. `Dimensions<usize, Point>`. That is the general version of xi's metrics.

The rope (`crates/rope`) is just `SumTree<Chunk>`. A `Chunk` (`chunk.rs:17`) holds at most **128 bytes**
(`MAX_BASE = u128::BITS`) and four 128-bit bitmaps: which bytes start a char, where UTF-16 units start, where the
newlines are, where the tabs are. Converting an offset inside a chunk to `(row, column)` is three bit operations
(`chunk.rs:408`):

```rust
let mask = (1 as Bitmap).unbounded_shl(offset as u32).wrapping_sub(1);
let row = (self.newlines & mask).count_ones();
let newline_ix = Bitmap::BITS - (self.newlines & mask).leading_zeros();
```

`Rope::offset_to_point` (`rope.rs:397`) is then one tree search by byte offset that also accumulates `Point`, plus
that bit trick in the last chunk. `TextSummary` (`rope.rs:1280`) has `len`, `chars`, `len_utf16`, `lines`, the
first/last line lengths and the **longest row** (for the horizontal scrollbar, the same example as xi's part 1).

```mermaid
flowchart TD
    root["Internal node<br/>summary: len 640, lines 14, len_utf16 640, longest_row 7"]
    n1["Internal<br/>len 300, lines 6"]
    n2["Internal<br/>len 340, lines 8"]
    c1["Chunk, max 128 bytes<br/>text + 4 u128 bitmaps:<br/>chars, chars_utf16, newlines, tabs"]
    c2["Chunk"]
    c3["Chunk"]
    c4["Chunk"]
    root --> n1
    root --> n2
    n1 --> c1
    n1 --> c2
    n2 --> c3
    n2 --> c4
    q["seek to row 9 with Dimensions of usize and Point:<br/>skip n1 because its lines = 6,<br/>descend n2, then popcount in one chunk"] -.-> n2
```

### Line/column ↔ offset, and why UTF-16 shows up everywhere

Editors need four coordinate systems: byte offsets (storage, regex, tree-sitter), char or grapheme offsets (cursor
movement), `(line, column)` (people and compilers), and **UTF-16 offsets**. The LSP protocol and JavaScript count
columns in UTF-16 code units by default. That is why ropey stores `utf16_surrogates`, Zed stores `len_utf16` and a
`chars_utf16` bitmap, and VS Code needs nothing extra (JS strings already are UTF-16). Every conversion is "descend by
one dimension, accumulate the others". In a gap buffer or a plain string it is a scan.

**Experiment: my 60-line JS rope vs ropey.** `Rope` in `structs.js` is a B-tree with leaves of up to 1024 chars and
up to 16 children, each node caching `(len, nl)`. Edits are in place (no persistence). Same benchmark as above:

| 10 MB, best of 2 | local typing | random position | line starts/s after random edits | memory |
|---|---|---|---|---|
| JS rope (mine) | 1.16 M/s | 693k/s (338k in the other run) | 640k/s | +9 MB heap after edits (V8 shares leaf text with the source string until edited) |
| ropey 1.6.1 (Rust) | 4.81 M/s | 1.02 M/s | 888k `line()`/s | RSS +12 MB on load: **1.24 bytes per byte** |
| ropey, 100 MB | 3.15 M/s | 194k/s | 307k/s | RSS +111 MB: **1.16 bytes per byte**, load 279 ms |

ropey's `rope.clone()` took 56-134 ns on 10 MB or 100 MB (one `Arc` increment), and the first edit after the clone
took 4-10 µs because it copied the root-to-leaf path. The random-insert rate on 100 MB (194k/s) is much lower than on
10 MB, probably because the tree no longer fits in cache. That is an inference: this VM has no hardware counters to
check it.

```mermaid
xychart-beta
    title "Random inserts, 10 MB (log10 ops/s)"
    x-axis ["naive", "gap buf", "piece tbl", "VS Code", "JS rope", "ropey"]
    y-axis "log10 inserts per second" 0 --> 7
    bar [2.00, 3.63, 3.65, 4.49, 5.84, 6.01]
```

```mermaid
xychart-beta
    title "Line lookups after edits (log10/s)"
    x-axis ["naive", "gap buf", "piece tbl", "VS Code", "JS rope", "ropey"]
    y-axis "log10 lookups per second" 0 --> 7
    bar [2.11, 1.82, 3.42, 4.93, 5.81, 5.95]
```

The two charts use a log scale because the values span 4 orders of magnitude. Raw numbers: random inserts 101,
4,285, 4,466, 30.7k, 693k, 1.02M per second. Line lookups 128, 66, 2,634, 86k (`getLineContent`, which also builds a
string), 640k, 888k per second. "piece tbl" is my flat-array version. VS Code's piece tree with its red-black tree is
the fourth bar.

## 5. Neovim's memline: a B-tree of 4 KB blocks in a swap file

Vim was designed in 1991 for machines where the file might not fit in RAM. Its buffer, kept unchanged in Neovim, is a
**B-tree of fixed-size blocks** managed by a tiny virtual-memory layer. The comment at the top of `memline.c:5`
describes it, and then jokes (`:34`):

```
// "Mom, can we get ropes?"
// "We have ropes at home."
// Ropes at home:
```

It really is a rope, with lines as the unit instead of bytes:

- **memfile** (`memfile.c`) is "a sort of virtual memory": numbered blocks of `MEMFILE_PAGE_SIZE` = 4096 bytes
  (`memfile.c:69`), kept in a hash table (`mf_hash`) and written to the **swap file** when memory runs low or on
  sync. New blocks get negative numbers until they get a place in the file (`mf_trans`).
- **Block 0** holds recovery info: Vim version, page size, file name, PID, user, host and byte-order magic numbers.
- **Pointer blocks** (`PointerBlock`, `memline.c:126`, id `"pt"`) hold up to `PB_COUNT_MAX` entries
  `PointerEntry {pe_bnum, pe_line_count, pe_old_lnum, pe_page_count}` (`:117`). `pe_line_count` is the number of
  lines below that pointer: the summary.
- **Data blocks** (`DataBlock`, `:148`, id `"da"`) store an index of line starts at the front and the text at the
  back, growing toward each other. "The text of the first line in the block is put at the end", so the free space is
  in the middle. A line longer than a page gets a multi-page block.
- Lookup is `ml_find_line` (`:3023`). It keeps a **stack** of the last path (`ml_stack`) and the last locked data
  block with its line range (`ml_locked_low` / `ml_locked_high`), so reading line N+1 after line N touches no tree
  nodes. Byte offsets (`line2byte`, `:goto`) use a separate chunk-size cache of 400-800 lines per entry
  (`MLCS_MAXL`/`MLCS_MINL`, `:3851`).
- A line is edited as a plain C string: `ml_get_buf_mut` copies it out, the change is made, and `ml_replace` puts it
  back (`ML_LINE_DIRTY`). Inside a line, Vim is a naive-string editor. That is why one 50 MB line is slow in Vim.

**Experiment: 100 MB in headless Neovim 0.12.6.** A Lua script runs `:edit`, 100k random `getline()`, 10k random
1-char inserts with `nvim_buf_set_text`, then `:preserve` (write all blocks to the swap file):

| Neovim 0.12.6 | 10 MB (354k lines) | 100 MB (3.6M lines) |
|---|---|---|
| `:edit` | 32 ms wall, 27 ms CPU | 204 ms wall, 190 ms CPU |
| RSS after load (empty nvim: 10.5 MB) | 22.8 MB | 129.2 MB (**1.19 bytes per byte**) |
| 100k random `getline()` | 83 ms (1.2 M/s) | 111 ms (0.9 M/s) |
| 10k random 1-char inserts | 26 ms (385k/s) | 65 ms (154k/s) |
| `:preserve` | 20 ms | 548 ms |
| swap file size | 13.0 MB | 118.4 MB |

Then I parsed the 100 MB swap file with a 25-line Python script (block type = first 2 bytes, little-endian ids):

```
block0 id b'b0' version b'VIM 8.1' page_size 4096 fname b'/tmp/te-exp/data/f100.txt'
{'pointer': 320, 'data': 28591}
data blocks: avg lines 126.3, avg free bytes 69 of 4096
pointer blocks (count, max): [(3, 170), (50, 170), (170, 170), (25, 170), (170, 170), (169, 170)] ... total 320
root block 1 entries: bnum 300 lines 1,015,016 | bnum 5326 lines 1,284,010 | bnum 301 lines 1,312,926
```

The three root entries add up to 1,015,016 + 1,284,010 + 1,312,926 = **3,611,952**, exactly the file's line count.
Neovim 0.12.6 still writes `VIM 8.1` into block 0, so Vim can recover Neovim's swap files. The swap file is 18% bigger
than the text: each line costs a 4-byte `db_index` entry and a NUL terminator (3.6M × 5 bytes = 18 MB), and blocks
are on average 69 bytes from full.

```mermaid
flowchart TD
    b0["block 0: recovery header<br/>VIM 8.1, page 4096, file name, pid"]
    root["block 1: root pointer block<br/>3 of max 170 entries"]
    p1["pointer block<br/>170 entries"]
    p2["pointer block<br/>..."]
    p3["pointer block<br/>..."]
    d1["data block, 4 KB<br/>index of line starts at front<br/>text from the back, about 126 lines"]
    d2["data block"]
    root -- "1,015,016 lines" --> p1
    root -- "1,284,010 lines" --> p2
    root -- "1,312,926 lines" --> p3
    p1 --> d1
    p1 --> d2
    b0 ~~~ root
```

Neovim has 3 levels of pointer blocks above 28,591 data blocks for 3.6M lines: depth 4 with fan-out 170.

## 6. Anchors, markers, syntax highlighting and multiple cursors

A position stored as a number is wrong as soon as someone edits before it. Editors use three strategies:

| Approach | Who | Cost per edit | How it works |
|---|---|---|---|
| Update every marker | Emacs (`adjust_markers_for_insert`, `insdel.c:288`) | O(markers) | linked list, each marker shifted if after the edit |
| Tree with relative offsets | VS Code decorations (`intervalTree.ts`, a red-black tree with a lazy `delta` per node, `:154`), Neovim extmarks (`marktree.c`, a B-tree with branch factor 10, "inspired by the design of the marker tree data structure of the Atom editor") | O(log n) | store positions relative to the parent, so an edit shifts a whole subtree by changing one number |
| Anchor to the text itself | Zed (`anchor.rs`) | O(0): anchors never change | an anchor names *which insertion* and an offset in it |

Zed's `Anchor` (`anchor.rs:11`) is `(timestamp of the insertion that created the text, offset into that insertion,
bias)`. It does not depend on the current document at all. To resolve it, `offset_for_anchor` (`text.rs:2544`) finds
the fragment that holds that part of that insertion (the `insertions` SumTree is keyed by `(timestamp,
split_offset)`), then seeks the `fragments` tree to sum the visible length before it. If the text was deleted, the
anchor resolves to where the deleted fragment would be. `bias` decides whether it sticks to the character before or
after, e.g. when text is typed exactly at a cursor.

**Multiple cursors** are just a set of selections, each a pair of anchors (`selection.rs`). An edit with N cursors is
one call that takes N ranges: Zed's `Buffer::edit(edits)` (`text.rs:870`) or VS Code's `applyEdits`. Applying all
ranges in one pass matters because the ranges are given in the *old* coordinates. Doing them one by one would need
re-mapping after each, and it would also give N undo steps instead of one (inference about the design, consistent
with both APIs).

**Syntax highlighting** needs to know exactly what changed, in bytes and in points:

- tree-sitter's `ts_tree_edit` takes start byte, old end byte, new end byte, and the same three as `(row, column)`
  points. Then it re-parses only the damaged parts ([20-ripgrep-tree-sitter.md](20-ripgrep-tree-sitter.md), section
  7). A rope with byte and point dimensions can produce all six numbers in one descent. Zed's buffer records
  `Edit<D> { old, new }` ranges (`text.rs:527`) in a `Patch`, and the syntax layer consumes them. I did not read
  Zed's syntax crate, so the exact pipeline is from the type names only.
- VS Code's classic TextMate tokenizer works line by line and stores the tokenizer state at each line end. After an
  edit it re-tokenizes from the edited line until the end state equals the stored one (from memory of the VS Code
  design, not checked in this source). Newer VS Code also has a tree-sitter backend (`model/tokens/treeSitter/`).
  xi's *Rope science part 11/12* discuss the same "invalidate minimally" problem.
- rust-analyzer's syntax trees (rowan) are another kind of summarized tree, with lengths at every node so offsets
  are computed, not stored. See [48-rust-analyzer.md](48-rust-analyzer.md).

## 7. Undo: a list, a tree, or a CRDT

**Linear undo** keeps a stack of inverse edits. If you undo three steps and then type, the three undone steps are
lost. **Vim's undo tree** keeps them. In `undo.c` every change is a `u_header` (`undo_defs.h`), linked by `uh_next` /
`uh_prev` along one branch and `uh_alt_next` / `uh_alt_prev` to sibling branches (diagram at `undo.c:34`). Each
header has a sequence number `uh_seq`, a time `uh_time`, the saved lines (`u_entry` with `ue_top`, `ue_bot` and the
line array) and the cursor and extmark positions to restore. So undo works on **whole lines**, which fits memline: an
undo entry stores copies of the changed lines.

**Experiment: branching edits in Neovim 0.12.6.** Change 1 = "one", 2 = "+ two", 3 = "+ three", undo, 4 = "+ THREE-B",
undo twice, 5 = "+ TWO-C" (each change separated with `let &undolevels = &undolevels`):

```
--- :undolist (one line per leaf)
number changes  when               saved
     3       3  0 seconds ago
     4       3  0 seconds ago
     5       2  0 seconds ago
--- text now: one TWO-C
seq_last=5 seq_cur=5
seq 1
seq 5
  seq 2
  seq 4
    seq 3
:undo 3 -> one two three
:undo 4 -> one two THREE-B
:undo 2 -> one two
:undo 5 -> one TWO-C
from 5, g- -> one two THREE-B
from 5, u -> one
```

`:undolist` lists the **leaves** (3, 4, 5): three versions of the text, none lost. The `undotree()` walk shows the
shape (the printing is Vim's: the main branch first, with `alt` lists for the older branches). `u` from state 5 goes
to its parent ("one"). `g-` goes to the previous *sequence number*, state 4, on a different branch. `:earlier 10m`
uses `uh_time` the same way (`undo_time`, `undo.c:1959`).

```mermaid
stateDiagram-v2
    s0: 0 empty
    s1: 1 one
    s2: 2 one two
    s3: 3 one two three
    s4: 4 one two THREE-B
    s5: 5 one TWO-C
    s0 --> s1
    s1 --> s2
    s2 --> s3
    s2 --> s4: after 1 undo
    s1 --> s5: after 2 undos
    s5 --> s4: g- jumps here
```

Emacs takes another route (from memory, not read in this source): undo is itself recorded as an edit in
`buffer-undo-list`, so the history is linear but nothing is ever lost. Undoing an undo is a redo.

**Zed: undo in a CRDT.** In a collaborative buffer you cannot undo by "apply the inverse edit at offset X":
another user may have changed the text before X, or edited inside the text you want to remove. Zed's buffer is a CRDT
(see [27-crdts.md](27-crdts.md) for the general idea) and its undo is part of it:

- The document is a `SumTree<Fragment>` (`text.rs:569`). A fragment is a piece of one insertion with a `Locator` id
  (a dense ordered position, `locator.rs:52`), its `timestamp` (the insertion's Lamport clock), the list of
  `deletions` that removed it, and `visible`. Deleted text is not removed. It moves from the `visible_text` rope to
  the `deleted_text` rope (`BufferSnapshot`, `text.rs:113`), and the fragment stays as a tombstone.
- Undo is an **operation** like any edit: `UndoOperation { timestamp, version, counts }` (`text.rs:633`), where
  `counts` maps edit ids to an undo count. The `UndoMap` (`undo_map.rs`) is itself a SumTree keyed by
  `(edit_id, undo_id)`. An edit is undone when its count is **odd**: `is_undone` returns `undo_count % 2 == 1`
  (`undo_map.rs:68`). Redo just increments the count again (`undo_or_redo`, `text.rs:1423`).
- Visibility is computed, not stored per user: a fragment is visible if its insertion is not undone and every
  deletion of it *is* undone (`Fragment::is_visible`, `text.rs:3151`). `apply_undo` (`text.rs:1221`) re-checks the
  affected fragments and moves their text between the two ropes.
- Because counts only go up and "max count wins", two users undoing and redoing the same edit at the same time
  converge, in any delivery order.
- Local undo granularity: edits less than **300 ms** apart are grouped into one undo step (`group_interval`,
  `text.rs:229`).

```mermaid
sequenceDiagram
    participant A as Replica A
    participant B as Replica B
    A->>A: edit e1 inserts hello (Lamport 1.5)
    A->>B: EditOperation e1
    B->>B: edit e2 deletes ell (Lamport 2.7)
    B->>A: EditOperation e2
    A->>A: undo e1: counts e1 = 1, odd means undone
    A->>B: UndoOperation (counts e1 = 1)
    Note over A,B: both mark the e1 fragments invisible,<br/>anchors into hello still resolve to that spot
    B->>B: redo e1: counts e1 = 2, even means visible again
    B->>A: UndoOperation (counts e1 = 2)
    Note over A,B: e2's deletion is still applied, so the text is h + o
```

## 8. Large files: what each design costs at 100 MB

All measured on the same 100 MB, 3.6M-line ASCII file:

| Structure (binary) | Load time | Memory added | Bytes per text byte | Random 1-char inserts |
|---|---|---|---|---|
| Emacs gap buffer (28.2) | 693 ms wall | RSS 41 → 140 MB | **0.98** | moving the gap across the whole file: 60 ms |
| VS Code piece tree (bundled source, Node 26) | 519 ms CPU | JS heap +103 MB, RSS 43 → 188 MB | 1.03 (heap) | 46k/s |
| ropey 1.6.1 | 279 ms wall | RSS +111 MB | 1.16 | 194k/s |
| Neovim memline (0.12.6) | 204 ms wall | RSS 10.5 → 129 MB, plus a 118 MB swap file | 1.19 | 154k/s (`nvim_buf_set_text`) |

Notes on the numbers:

- All four keep memory close to the file size. The 600 MB-for-35 MB line-array problem from the VS Code blog is gone
  in every one of them. The main remaining differences are speed for random edits and line lookups.
- The gap buffer is the most compact (one array plus a gap) but pays for distance: moving the gap across 100 MB took
  60 ms, which is a visible stutter when you jump from the top to the bottom and type.
- The piece tree never copies the file. It is a set of 64 KB strings, created once while reading.
- Neovim reads the file into blocks once and can push blocks out to the swap file. Here nothing was pushed out: RSS
  stayed at 129 MB because the machine had enough memory.
- Very long lines are a separate problem for line-based designs. memline stores a 50 MB line as one multi-page block
  edited as a C string, and Emacs's display code has its own long-line limits (from memory). Byte- or char-based ropes
  and piece trees do not care where the newlines are.

## Things that make text editor buffers special

- **They all end up as "a tree of chunks with sums in the nodes".** VS Code's piece tree stores left-subtree
  length and line-feed count. Ropes store full summaries. Neovim's pointer blocks store line counts. Even Neovim's
  extmarks and VS Code's decorations use the same relative-offset trick.
- **The gap buffer is still the fastest for typing.** It reached 3.65 M local inserts/s in my test, and Emacs moves
  a 100 MB gap in 60 ms. It is only bad at random edits (0.44 ms each on 10 MB in Emacs) and line lookups.
- **Locality wins benchmarks.** VS Code's piece tree adds 0 nodes for 100k keystrokes in one place, and 200k nodes
  for 100k scattered ones.
- **Persistence is cheap with trees.** Cloning a ropey rope took about 100 ns, and Zed snapshots its whole buffer the
  same way to hand it to background tasks.
- **Zed's SumTree is one structure for everything.** The rope, the CRDT fragments, the insertions index and the undo
  map are all `SumTree`s with different `Item`s and `Dimension`s.
- **Undo that works with others is a counter, not an inverse edit.** In Zed, odd means undone, and concurrent
  undo/redo converge.
- **Vim's buffer is also a crash-recovery format.** The swap file is the B-tree itself, readable by a different
  editor (Vim) after a crash.

## Where to start reading

1. Peng Lyu, *Text Buffer Reimplementation* (code.visualstudio.com/blogs/2018/03/23), then
   `vscode/src/vs/editor/common/model/pieceTreeTextBuffer/rbTreeBase.ts:8-30` (`TreeNode`) and
   `pieceTreeBase.ts`: `Piece` (`:127`), `StringBuffer` (`:143`), `insert` (`:849`), `getLineRawContent` (`:1253`),
   `nodeAt` (`:1495`).
2. `emacs/src/insdel.c`: `gap_left` (`:110`), `make_gap` (`:578`) with its /64 comment, `adjust_markers_for_insert`
   (`:288`), then `struct buffer_text` in `buffer.h:240`.
3. Raph Levien, *Rope science* parts 1, 2 and 4 (xi-editor.io/docs), for the monoid idea.
4. `ropey/src/tree/mod.rs` (node size constants), `text_info.rs`, `node.rs`. ropey is the smallest complete rope to
   read.
5. `zed/crates/sum_tree/src/sum_tree.rs:34-150` (`Item`, `Summary`, `Dimension`, `SeekTarget`), `cursor.rs`
   (`seek`, `slice`), then `zed/crates/rope/src/chunk.rs:1-110` (the bitmaps) and `rope.rs:397` (`offset_to_point`).
6. `zed/crates/text/src/text.rs`: `BufferSnapshot` (`:113`), `Fragment` (`:569`), `apply_undo` (`:1221`),
   `offset_for_anchor` (`:2544`), then `anchor.rs`, `locator.rs`, `undo_map.rs`.
7. `neovim/src/nvim/memline.c:1-200` (the big comment and the block structs), `ml_find_line` (`:3023`), then
   `memfile.c:1-40` and the diagram at the top of `undo.c`.
8. Try it:
   ```bash
   nvim --headless --clean -c 'edit big.txt' -c 'preserve' -c 'qa!'   # then parse the .swp blocks
   emacs -Q --batch --eval '(progn (find-file-literally "big.txt") (goto-char 1000) (insert "x") (print (list (gap-position) (gap-size))))'
   cargo new rb && cd rb && cargo add ropey && cargo build --release
   ```

Related notes: [20-ripgrep-tree-sitter.md](20-ripgrep-tree-sitter.md) (incremental re-parsing after an edit),
[27-crdts.md](27-crdts.md) (Yjs and Automerge, the other CRDT text designs), [48-rust-analyzer.md](48-rust-analyzer.md)
(rowan syntax trees with lengths in the nodes), [56-terminals-ptys-shells.md](56-terminals-ptys-shells.md) (how the
key press reaches a terminal editor like Neovim).

---

[← 56. Terminals, ptys and shells](56-terminals-ptys-shells.md) · [Index](README.md) · [58. Booting Linux →](58-boot.md)

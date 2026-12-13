# CRDTs: merging without a leader (Yjs and Automerge)

Source read: `yjs/yjs` at `1ac2eb2` (2026-11-02, version 14.0.0-rc.29), plus the `src/` folder that ships
inside the npm package **yjs 13.6.33** (the version I ran, which still has `DeleteSet.js`); and
`automerge/automerge` at `09aeeab` (2026-11-03, sparse checkout of `rust/automerge/src`, crate version 0.12.0).
Experiments: Node 26.12.1 with npm **yjs 13.6.33** (lib0 0.2.119) and **@automerge/automerge 3.5.0** (the
Rust core compiled to WebAssembly), my own G-Counter / PN-Counter / LWW-Register / OR-Set in plain JS, and the
`automerge-paper` editing trace from `josephg/editing-traces`. Line numbers for Yjs refer to the 13.6.33 source
unless I say "main". Yjs main has moved on: `DeleteSet.js` is gone and replaced by a generic `IdSet`
(`src/utils/ids.js:197` on main), and `Item.integrate` moved to `Item.js:168` on main. The core rule I quote is the
same in both. I don't know which Rust commit the npm 3.5.0 wasm was built from, so the Automerge source and the binary may
differ in details. The VM has 1 shared CPU, so timings are noisy. I give ranges where reruns differed.

## What it is

Several people edit the same document. Each person has a full copy, edits it locally with no
network delay, and the copies exchange changes whenever they can: at once, an hour later, or after
a week on a plane. The question is how all the copies end up **identical** without anyone deciding
who goes first.

[16-raft-etcd.md](16-raft-etcd.md) answers this with **consensus**: elect a leader, send every write
through it, and commit only once a majority has it. Everyone agrees on one order of operations. The cost
is that you need a majority online, and every write waits a round trip to the leader.

A **CRDT** (conflict-free replicated data type) answers it the other way around: design the data type
so that **the order does not matter**. Any replica accepts any write at once. Replicas exchange
states or operations in any order, possibly more than once, and every replica that has seen the same
set of updates has the same state. This is called *strong eventual consistency*. There is no leader,
no quorum and no rollback. The price is that you cannot enforce rules that need to know what others
are doing *right now* (section 7).

Analogy: a shared shopping list on paper that everyone copies. Consensus is "only the person holding
the pen may write". A CRDT is "everyone writes on their own copy, and the rules for combining copies
are designed so that it does not matter whose copy you combine first".

```mermaid
flowchart TD
    subgraph raft["Consensus: Raft, etcd"]
        direction TB
        c1["client write"] --> L["leader orders it<br/>term 3, index 42"]
        L --> F["followers append,<br/>majority acks"]
        F --> Q["committed: one total<br/>order everywhere"]
    end
    subgraph crdt["CRDT: Yjs, Automerge"]
        direction TB
        e1["A and B edit offline,<br/>applied locally at once"] --> X["exchange updates in any<br/>order, any number of times"]
        X --> M["deterministic merge:<br/>same updates, same state"]
    end
```

Two real libraries are covered here. **Yjs** (JavaScript, also ported to Rust as `yrs`) powers many
collaborative editors. **Automerge** (Rust core, wasm in the browser) is a JSON-like document with
full history, built by the Ink & Switch "local-first" group.

## 1. The math, and the simple CRDTs

There are two families of CRDT:

- **State-based** (CvRDT): replicas send their *whole state*, and the receiver computes
  `merge(mine, theirs)`. The network can lose, duplicate and reorder messages, because sending the
  state again repairs everything.
- **Operation-based** (CmRDT): replicas send *operations* ("insert x after item 7"). Messages are
  small, but the rules are stricter: every operation must be delivered (usually exactly once, or made
  idempotent by unique IDs), and in causal order or buffered until its dependencies arrive.

Yjs and Automerge are hybrids. They send operations, but each operation has a globally unique ID, so
applying it twice is a no-op. A peer can also send "everything you have not seen yet", which works like
state-based sync. They are sometimes called delta-state CRDTs.

For state-based CRDTs the theory is short. The states form a **join-semilattice**: a partial order
where any two states have a least upper bound (the "join", ⊔). If `merge` is the join, then it is:

| Property | Law | Why it matters on a network |
|---|---|---|
| commutative | a ⊔ b = b ⊔ a | order of delivery does not matter |
| associative | (a ⊔ b) ⊔ c = a ⊔ (b ⊔ c) | grouping (who relays to whom) does not matter |
| idempotent | a ⊔ a = a | duplicates do not matter |

Local updates must only move a state *up* in the order (they must be "inflations"). Under those
conditions, two replicas that have received the same updates in any order and any number of times
are equal. This is the result of Shapiro, Preguiça, Baquero, Zawirski, "Conflict-free Replicated Data
Types" (2011); I cite it from memory, not re-read.

The **G-Counter** (grow-only counter) is the standard example. Each replica keeps one slot per
replica and only increments its own slot. Merge is element-wise `max`. The value is the sum.

```mermaid
flowchart TD
    s0["start: A=0 B=0<br/>value 0"] --> sa["replica A: inc 3<br/>A=3 B=0"]
    s0 --> sb["replica B: inc 2<br/>A=0 B=2"]
    sa --> j["join = element-wise max<br/>A=3 B=2, value 5"]
    sb --> j
    j --> d["B's state arrives again<br/>max(A=3 B=2, A=0 B=2) = A=3 B=2<br/>still 5: idempotent"]
```

Why `max` and not `+`? If you add the incoming counts, a duplicated message counts twice. Each slot
has a single writer, so `max` is safe: nobody else can increase A's slot.

### Experiment: checking the laws on my own implementations

I wrote the four classic types in about 50 lines of JS (scratch file, deleted after) and checked the
three laws on 10,000 random triples of states each:

```
G-Counter: commutative 10000/10000, associative 10000/10000, idempotent 10000/10000
OR-Set: commutative 10000/10000, associative 10000/10000, idempotent 10000/10000
broken counter (sum instead of max): commutative 10000/10000, associative 10000/10000, idempotent 0/10000
```

The "broken counter" merges by adding. It is commutative and associative, but never idempotent, so a
re-delivered message corrupts it. That one missing law is exactly what separates a CRDT from an
ordinary merge function.

### The simple ones: counters, registers, sets

| Type | State | Merge | Concurrent conflict outcome |
|---|---|---|---|
| G-Counter | map replica → count | element-wise max | increments add up |
| PN-Counter | two G-Counters P and N, value = ΣP − ΣN | merge P and N separately | increments and decrements add up |
| LWW-Register | (value, timestamp, replica id) | keep the larger (timestamp, id) | the later write wins, the other is lost |
| OR-Set (observed-remove) | element → set of unique add-tags, plus removed tags | union both | add wins over a concurrent remove |

The OR-Set is the interesting one. A naive set with "add" and "remove" cannot decide what
`add(x) ‖ remove(x)` means. The OR-Set gives every add a unique tag. A remove deletes only the tags
**it has seen**. A concurrent add has a new tag the remover never saw, so it survives:

```
G-Counter A+3, B+2, B delivered twice -> 5 {"A":3,"B":2}
PN-Counter 10, then A -3 and B -4 concurrently -> 3
LWW: (red, t=5, A) vs (blue, t=5, B) -> blue ; reversed args -> blue
OR-Set: alice removes milk, bob concurrently re-adds -> [ 'milk' ] [ 'milk' ]
```

Each line is the output of my scratch file. The LWW tie at the same timestamp is broken by replica id, so
both argument orders pick `blue`. That tie-break is what makes the merge commutative. Real
LWW registers usually use a Lamport clock or a hybrid logical clock rather than wall time, because skewed
wall clocks would let a stale write win. Automerge's map uses exactly this rule (section 3).

The tombstones in the OR-Set (`rems`) grow forever unless replicas can agree that everyone has seen
them. The same problem appears again for text in section 5.

## 2. Yjs: a doubly linked list of items with two origins

A Yjs text is a **linked list of `Item`s**. Each item holds a run of characters. Every item has an
`ID = (client, clock)`: `client` is a random 32-bit number chosen per document session (`generateNewClientId = random.uint32`, `src/utils/Doc.js:23`), and `clock` counts
the characters (not operations) that client has inserted so far. A 5-character insert uses clocks
`n..n+4`, so any single character can be named by an ID even after the run is split.

The `Item` constructor (`src/structs/Item.js:261`) takes:

```js
constructor (id, left, origin, right, rightOrigin, parent, parentSub, content) {
  ...
  /** The item that was originally to the left of this item. */
  this.origin = origin
  /** The item that is currently to the left of this item. */
  this.left = left
  ...
  /** The item that was originally to the right of this item. */
  this.rightOrigin = rightOrigin
```

`left`/`right` are pointers that change as other items get inserted. `origin`/`rightOrigin` are the IDs of
the neighbours **at the moment of insertion**. They never change, and they are what gets sent over the wire.
This is the YATA algorithm (Nicolaescu, Jahns, Derntl, Klamma, "Near Real-Time Peer-to-Peer Shared
Editing on Extensible Data Types", 2016; I know the paper by name, I read the code).

All items live in the **`StructStore`** (`src/utils/StructStore.js:10`), grouped by client:
`this.clients = new Map()` of type `Map<number,Array<GC|Item>>`. Each client's array is sorted by
clock and has no gaps. `addStruct` (`:88`) throws if a struct does not start exactly where the previous
one ended. So a whole client history is "clock 0 up to N", and **the state of a document is one
number per client**, the state vector (`getStateVector`, `:37`):
`sm.set(client, struct.id.clock + struct.length)`. Finding the item for an ID is a binary search
(`findIndexSS`, `:111`) that first guesses the position by interpolation:
`midindex = math.floor((clock / (midclock + mid.length - 1)) * right) // pivoting the search`.

### Integration: where does a remote item go?

`Item.integrate` (`Item.js:419`) puts a remote item between its `origin` and `rightOrigin`. If other
items were inserted concurrently into the same gap, it scans them and decides by fixed rules:

```js
while (o !== null && o !== this.right) {
  itemsBeforeOrigin.add(o)
  conflictingItems.add(o)
  if (compareIDs(this.origin, o.origin)) {
    // case 1
    if (o.id.client < this.id.client) {
      left = o
      conflictingItems.clear()
    } else if (compareIDs(this.rightOrigin, o.rightOrigin)) {
      // this and o are conflicting and point to the same integration points. The id decides which item comes first.
      break
    }
  } else if (o.origin !== null && itemsBeforeOrigin.has(getItem(transaction.doc.store, o.origin))) {
    // case 2
    if (!conflictingItems.has(getItem(transaction.doc.store, o.origin))) {
      left = o
      conflictingItems.clear()
    }
  } else {
    break
  }
  o = o.right
}
```

```mermaid
flowchart TD
    s["remote item X arrives<br/>with origin and rightOrigin"] --> q0{"is anything between<br/>origin and rightOrigin now?"}
    q0 -- "no" --> put["link X right after origin"]
    q0 -- "yes" --> scan["o = first item after origin<br/>left = origin"]
    scan --> c1{"same origin as X?"}
    c1 -- "yes, o.client lower" --> skip["X will go after o<br/>left = o"]
    c1 -- "yes, o.client higher,<br/>same rightOrigin" --> stop["stop scanning"]
    c1 -- "yes, o.client higher,<br/>other rightOrigin" --> keep["keep scanning,<br/>left unchanged"]
    c1 -- "no" --> c2{"is o's origin among the<br/>items already scanned?"}
    c2 -- "yes, and not a<br/>conflicting item" --> skip
    c2 -- "yes, but conflicting" --> keep
    c2 -- "no: o belongs further left" --> stop
    skip --> nxt["o = o.right<br/>until rightOrigin is reached"]
    keep --> nxt
    nxt --> c1
    stop --> put2["link X right after left"]
```

Two more rules keep this cheap:

- **Runs merge back.** `Item.mergeWith` (`Item.js:571`) glues an item to its right neighbour when that
  neighbour's `origin` is this item's last ID, the client is the same, the clocks are consecutive, and both
  have the same deleted flag. Typing 10,000 characters one by one ended as **1 struct** in the store
  (measured in section 5).
- **Higher client IDs are written first.** `writeClientsStructs` (`src/utils/encoding.js:97`):
  "Write items with higher client ids first / This heavily improves the conflict algorithm."

### Experiment: decode an update

Doc A types `Hello` (client 1). Doc B (client 2) receives it, inserts `XY` at index 2 and deletes the `H`.
The update B sends, computed against A's state vector:

```
update bytes: 17 01010200c4010101020258590101010001
Item id=2:0 len=2 origin=1:1 rightOrigin=1:2 content="XY"
delete set: [[1,[{"clock":0,"len":1}]]]
b item list: 1:0(del) "#1" -> 1:1 "e" -> 2:0 "XY" -> 1:2 "llo"
```

```mermaid
flowchart TD
    h["1:0 H<br/>deleted, now ContentDeleted len 1"] --> e["1:1 e"]
    e --> xy["2:0-2:1 XY<br/>origin 1:1, rightOrigin 1:2"]
    xy --> llo["1:2-1:4 llo<br/>split off from Hello"]
    ds["delete set sent alongside:<br/>client 1, clock 0, len 1"] -.-> h
```

17 bytes in total. The insert is described only by its neighbours' IDs, and the delete is a
`(client, clock, length)` range. The original `Hello` item was split into three, `H`, `e` and `llo`,
so that `XY` and the delete could point into it.

### Experiment: concurrent edits converge

Base `Hello world`. Offline, A (client 10) inserts ` brave` at 5 and replaces `H` by `J`. B
(client 20) inserts ` new` at 5 and deletes `world`. Then I merged the updates in every order, including
the base update arriving *last* (Yjs keeps it pending until its dependencies arrive), and applied
one update twice:

```
Yjs A local: Jello brave world
Yjs B local: Hello new
Yjs merged A: "Jello brave new "
Yjs merged B: "Jello brave new "
Yjs base,A,B: "Jello brave new "
Yjs B,A,base: "Jello brave new "
Yjs after re-applying uA twice: "Jello brave new "
Yjs tie, brave by client 20, new by client 10: "Hello new brave world"
```

All orders give the same text. At the tie (both inserted after `o`), the **lower client ID goes
first** (case 1). Swapping the client IDs swaps the order of the two words.

## 3. Automerge: an op set ordered by Lamport timestamps

Automerge stores a document as a set of **operations**. Each op has an `OpId = (counter, actor)`
(`rust/automerge/src/types.rs:431`): `pub(crate) struct OpId(u32, u32);`. The counter is a
**Lamport timestamp**: a new change starts at one more than the highest counter seen in the whole
document (`automerge.rs:871`):
`let start_op = NonZeroU64::MIN.saturating_add(self.change_graph.max_op());`. So if op X has seen op Y,
X's counter is larger. The order is total: compare counters, then actors (`types.rs:446`):

```rust
impl Ord for OpId {
    fn cmp(&self, other: &Self) -> Ordering {
        self.0.cmp(&other.0).then(self.1.cmp(&other.1))
    }
}
```

(The comment above it notes that the `u32` is an *index* into an actor table kept in lexicographic
order, so comparing indices equals comparing actor IDs.)

Ops are grouped into **changes**, which work like git commits (see [03-git.md](03-git.md)). A change has a
hash, the hashes of the changes it depends on, an actor and a sequence number. History is a DAG.
The "heads" of a document are the hashes with no children.

**Text and lists are RGA-like.** Each insert op names the element it goes *after* (`ElemId`, which
is just the `OpId` of the insert that created it, `types.rs:656`; `ElemId::head()` means the start).
Elements inserted after the same reference are ordered by **descending OpId**, so a newer insert comes
first, closer to its reference. In the current `op_set2` design, ops are stored in document order in columns.
When a batch of remote changes is applied, `walk_list` / `untangle_inserts`
(`op_set2/change/batch.rs:164`, `:324`) walk the existing ops and place each new insert by
binary-searching a stack sorted by OpId:
`.binary_search_by(|n| self.change_ops[*n].id().cmp(&id))`. A delete does not remove anything. It
adds the deleting op as a **successor** (`succ`) of the deleted op, and an op with a successor is
invisible. So the tombstone is the op itself.

**Maps are multi-value registers with a deterministic winner.** Two concurrent `put`s on the same
key are both kept. The one with the highest OpId is the visible value. `op_set2/op_set.rs:1593`: "the
first one in the found ops ... is ordered by lamport timestamp and thus is the winner". `lib.rs:60`
calls it "a random but deterministic way", and the losers stay readable through `get_all()`
(`getConflicts` in JS).

### Experiment: the same edits in Automerge

Same base and edits as in section 2, actors `aaaa…` (A) and `bbbb…` (B):

```
AM A local: Jello brave world | B local: Hello new
AM merge(A,B): "Jello new brave "
AM merge(B,A): "Jello new brave "
AM heads equal: true
AM apply A,B: "Jello new brave "  B,A,B(dup): "Jello new brave "
```

The result converges, but the order is the opposite of Yjs. Both inserts have the same counter, so the higher actor
(`bb…`) has the higher OpId and comes first. Neither result is "right". Each library just has to
be deterministic.

### Experiment: concurrent writes to the same map key

Each replica sets `color` without having seen the other's write:

```
Yjs  red by client 1, blue by client 2: winner=blue (both=blue)
Yjs  red by client 2, blue by client 1: winner=red (both=red)
Yjs  sequential (client 1 overwrites after seeing client 2): red
AM   red by actor aa.., blue by actor bb..: winner=blue conflicts={"2@aaaa…":"red","2@bbbb…":"blue"}
AM   red by actor bb.., blue by actor aa..: winner=red conflicts={"2@aaaa…":"blue","2@bbbb…":"red"}
AM   actor aa made 2 earlier changes then red, actor bb blue: winner=red conflicts={"2@bbbb…":"blue","4@aaaa…":"red"}
AM   Counter: +5 and +3 concurrently -> 8; plain number n=n+5 / n=n+3 -> 3
```

(Actor IDs are shortened here. The real ones are 32 hex characters.)

- **Yjs**: the higher client ID wins. A map key is a short list of items for that key. Concurrent
  items are ordered by the same YATA rule (lower client to the left), and the rightmost item is the
  value. `integrate` deletes every item that has a right neighbour: "delete if ... this is not the
  current attribute value of parent" (`Item.js:525`). The loser is deleted, so it is gone.
- **Automerge**: the higher OpId wins. That is the higher Lamport counter first, so the replica that had done more
  work (`4@aa`) beats a higher actor (`2@bb`). The actor only breaks ties. The loser is kept as a conflict.
- Wall-clock time plays no part in either library. In the first Yjs run, blue was set *before* red in real
  time and still won.
- **Counters**: `d.n = d.n + 5` is a read-then-write on a register, so one increment is lost (result 3). Automerge's
  `Counter` type is a PN-Counter: concurrent `increment`s are ops that add up (result 8).

## 4. Interleaving anomalies

Convergence alone is not enough for text. A CRDT can converge on garbage. If Alice types `alice`
and Bob types `BOB` at the same place, a merged `aBlOiBce` is "consistent" but useless. The literature
calls this **interleaving** (Kleppmann, Gomes, Mulligan, Beresford, "Interleaving anomalies in
collaborative text editors", PaPoC 2019; and the Fugue paper by Weidner and Kleppmann, 2023. I am citing
both from memory).

### Experiment: forward, backward and random typing

Two replicas start from `[]`. Each types its word inside the brackets one character per
transaction or change, without seeing the other. "Backward" means typing the last letter first and
always inserting at index 1.

```
forward  Yjs      : [aliceBOB]
forward  Automerge: [BOBalice]
backward Yjs      : [aliceBOB]
backward Automerge: [alBiOcBe]
fwd/bwd  Yjs      : [aliceBOB]
fwd/bwd  Automerge: [BOBalice]
```

Then a fuzz. Each replica builds its 5-letter word by typing the letters in a random order, each at
its correct place within its own word:

```
300 random typing orders: Yjs interleaved 0, Automerge interleaved 152
examples [merged, alice typing order, bob typing order]: {"a":["[aVWXYZbcde]","bdace","VYZXW"]}
```

Why Automerge interleaves on backward typing: every backward-typed letter has the **same reference
element**, `[`. In RGA, siblings are ordered only by OpId, descending. Alice's 5 inserts and Bob's 3
inserts use counters from the same starting value, so they alternate. I worked the order out by hand from the
rule, and it matches the output exactly.

All 8 inserts name `[` as their left neighbour, so they are siblings sorted by OpId, highest first
(`k` is the first counter either replica used):

| Position | Letter | OpId (counter, actor) |
|---|---|---|
| 1 | a | k+4, aa |
| 2 | l | k+3, aa |
| 3 | B | k+2, bb |
| 4 | i | k+2, aa |
| 5 | O | k+1, bb |
| 6 | c | k+1, aa |
| 7 | B | k, bb |
| 8 | e | k, aa |

Reading the letters down gives `alBiOcBe`.

Forward typing is safe in both: each letter's reference is the previous letter of the *same*
author, so a run forms a chain that the other author's chain cannot enter. Yjs's `rightOrigin` adds
the missing information for backward typing. Each backward-typed letter's `rightOrigin` is the letter
typed before it, and case 2 of the integration loop skips the whole run. In my 300 trials Yjs never
interleaved. That is a sample, not a proof: the Fugue paper reports that YATA does not satisfy their
strongest non-interleaving property in some corner cases. I did not reproduce such a case.

## 5. Deletes, tombstones, garbage collection and encoding

A deleted character cannot simply vanish. A concurrent insert may still name it as its `origin` or
reference element, and a replica that has not seen the delete must be able to place that insert. So
deletes leave **tombstones**.

**Yjs** keeps the item but can drop its *content*. When a transaction ends and `doc.gc` is true,
`tryGcDeleteSet` (`src/utils/Transaction.js:199`) calls `struct.gc(store, false)` on deleted items.
That replaces their content with a length (`Item.js:634`):

```js
gc (store, parentGCd) {
  ...
  if (parentGCd) {
    replaceStruct(store, this, new GC(this.id, this.length))
  } else {
    this.content = new ContentDeleted(this.length)
  }
```

So a deleted run of 90 characters costs one item header plus the number 90, whatever the text was.
Deletes are not stored as operations at all. The **delete set** is computed from the store when needed
(`createDeleteSetFromStructStore`, `DeleteSet.js:188`). It is a per-client list of `(clock, len)` ranges,
sorted and merged (`sortAndMergeDeleteSet`, `DeleteSet.js:116`:
`if (left.clock + left.len >= right.clock)` → extend). `gc: false` keeps the deleted text, which is
what you need for version history and snapshots.

**Automerge** never garbage-collects: the full history is the document. It makes that affordable
through its storage format.

### Encoding tricks: merging runs and columns

- **Run merging in memory (Yjs).** Consecutive keystrokes by one client merge into one item
  (`mergeWith`). A 10,000-character document typed one key at a time is the same 10,011-byte update as
  one paste of the same text.
- **Columnar + RLE + delta (Yjs V2).** `UpdateEncoderV2` (`src/utils/UpdateEncoder.js:162`) writes
  separate columns: `keyClockEncoder`, `clientEncoder` (`UintOptRleEncoder`), `leftClockEncoder` and
  `rightClockEncoder` (`IntDiffOptRleEncoder`), `infoEncoder` (`RleEncoder`), `stringEncoder`,
  `lenEncoder`, etc. V1 writes each struct field after field.
- **Columnar + RLE + delta + DEFLATE (Automerge).** The op set *is* columns, in memory and on disk
  (`op_set2/columns.rs:628-643`): `ID_ACTOR` (actor), `ID_COUNTER` (**delta**), `OBJ_ID_*`,
  `KEY_ACTOR`/`KEY_COUNTER` (delta)/`KEY_STR`, `SUCC_COUNT` (group)/`SUCC_ACTOR`/`SUCC_COUNTER`,
  `INSERT` (boolean), `ACTION`, `VALUE_META`, `VALUE`, `MARK_NAME`, `EXPAND`. Typed text gives counters
  `n, n+1, n+2…`, which delta-encode to `1,1,1…` and then run-length-encode to "N times 1". On save, any column
  over `DEFLATE_MIN_SIZE: usize = 256` bytes (`storage/change.rs:17`) is DEFLATE-compressed. The same
  column idea is explained for analytics in [11-columnar-analytics.md](11-columnar-analytics.md).

### Experiment: per keystroke vs batched

10,000 characters of ASCII text (gzip of the plain text: 2,010 B), typed one character per
transaction or change:

| | Per-keystroke message | Sum of all 10,000 messages | Whole document afterwards | Same text in one batch |
|---|---|---|---|---|
| Yjs, V1 updates | avg 12.0 B (10–12) | 119,744 B | 10,011 B (1 struct) | update 10,011 B |
| Yjs, V2 updates | avg 23.6 B | not measured | 10,025 B | not measured |
| Automerge | avg 108.1 B (101–109) | 1,081,490 B | `save()` 2,210 B, 10,001 changes in history | change 10,126 B, `save()` 2,189 B |

```mermaid
xychart-beta
    title "Bytes sent per keystroke: Yjs V1, Yjs V2, Automerge change"
    x-axis ["Yjs V1 update", "Yjs V2 update", "Automerge change"]
    y-axis "bytes per keystroke" 0 --> 120
    bar [12.0, 23.6, 108.1]
```

- A Yjs keystroke is about 12 bytes: client, clock, origin, a length and the character. V2 is *bigger*
  for tiny updates because it writes about 10 column headers. Columns only pay off for large updates.
- An Automerge change is about 108 bytes. My inference from the format, not something I dissected byte
  by byte: each change has its own header with a checksum, the 32-byte hash of its parent change, the
  actor ID and a sequence number. That is a fixed cost per *change*, so applications should batch
  keystrokes into one change. The batched sync in section 6 shows the effect.
- The **saved** Automerge document holds all 10,001 changes of history and is still only 2,210 B, about the
  size of the gzipped plain text. The columns compress the history away: typing 10,000 changes or
  pasting once give nearly the same file (2,210 vs 2,189 B).

### Experiment: the cost of tombstones

Delete 90% of the 10,000 characters in 100 contiguous runs:

```
Yjs gc=true: before delete 10011 B; after deleting 90% (10000 -> 1000 chars) 2308 B; same visible text as a fresh doc 1011 B; structs 201
Yjs gc=false: before delete 10011 B; after deleting 90% (10000 -> 1000 chars) 11308 B; same visible text as a fresh doc 1011 B; structs 201
AM: after deleting 90% (10000 -> 1000 chars) save() 2257 B (before 2210); fresh doc with same text 551 B
```

With gc, 9,000 deleted characters cost about 1.3 KB in 100 runs. Without gc they cost their full text.

The worst case is many small, separate deletes, because they break the runs. Deleting **every second
character** (5,000 one-character deletes):

```
Yjs gc=true  -> 5000 chars, structs 10000, delete-set ranges 5000
   V1: 69817 B (gzip 35058 B)
   V2: 35037 B (gzip 2074 B)
Yjs gc=false -> 5000 chars, structs 10000, delete-set ranges 5000
   V1: 74817 B (gzip 37283 B)
   V2: 20036 B (gzip 2134 B)
AM delete every 2nd char -> 5000 chars (230 ms)
   AM save(): 2289 B (gzip 2297 B)
   AM load 115.4 ms, text ok true
```

```mermaid
xychart-beta
    title "KB after deleting every 2nd of 10k chars (undeleted: 10 KB)"
    x-axis ["Yjs V1 gc", "Yjs V1 no-gc", "Yjs V2 gc", "Yjs V2 no-gc", "Yjs V2 gc gzip", "Automerge save"]
    y-axis "KB" 0 --> 80
    bar [69.8, 74.8, 35.0, 20.0, 2.1, 2.3]
```

- In V1 the document grew **7×** (10,011 → 69,817 B) while the visible text halved. The one item split into
  10,000 items, and each surviving item must carry its own `origin` and `rightOrigin` IDs.
- The V2 columns are highly repetitive (clocks +2, +2, +2…), so V2 plus gzip brings it back to 2,074 B.
  V1 plus gzip stays at 35 KB because the repetition is spread over interleaved fields.
- V2 with gc (35,037 B) is *bigger* than without gc (20,036 B). My guess, not verified: with gc the
  structs alternate between string content and `ContentDeleted`, which breaks the RLE runs in the info
  and length columns.
- Automerge's columns plus DEFLATE absorb the same pattern (2,289 B, about the same as before the
  deletes).

### Experiment: a real editing trace

`automerge-paper.json.gz` from `josephg/editing-traces` (901,823 B gzipped, 16 MB of JSON) is the
keystroke history of writing an academic paper in LaTeX: 259,778 edits, 182,315 characters inserted,
77,463 deleted, 104,852 characters at the end. I replayed it into each library (one Yjs transaction
or one Automerge change per edit) and checked that the final text matches `endContent`:

| | Replay | Structs or changes | Encoded size | Load from bytes |
|---|---|---|---|---|
| Yjs gc=true | 1.2–3.9 s | 10,971 items | V1 223,411 B (gzip 102,273), V2 159,918 B | 44–58 ms (V1), 49–80 ms (V2) |
| Yjs gc=false | 1.2–3.1 s | 10,971 items | V1 300,874 B (gzip 125,557), V2 226,970 B | 23–26 ms (V1), 42–47 ms (V2) |
| Automerge | 42 s | 259,779 changes | `save()` 129,333 B | 2.4 s |

Automerge's process peaked at **595 MB RSS** (heap 127 MB, the rest is wasm memory and Node), so I ran
it only once. Automerge's file is the smallest and also contains the **full** history, every deleted
character included. Yjs gc=true is bigger but loads about 40× faster, because a Yjs update is already
the list of items, while Automerge has to rebuild the change graph and indexes on load. The
per-edit replay is unfair to Automerge, because every edit pays the per-change cost (hash, header).
Real apps commit one change per burst of typing.

## 6. Sync: state vectors (Yjs) vs heads and Bloom filters (Automerge)

**Yjs.** Because each client's history is a gap-free range of clocks, "what do you have?" is answered
by one number per client. The `y-protocols` sync handshake builds on that: send my state vector, and
the other side replies with `encodeStateAsUpdate(doc, theirStateVector)`. That calls
`writeClientsStructs` (`encoding.js:81`), which writes, for each client, only the structs at or above
the given clock (slicing the first one if needed), plus the **whole** delete set
(`writeStateAsUpdate`, `encoding.js:504`). Deletes have no clock of their own, so the delete set is always
sent in full. It is small because it is ranges.

```mermaid
sequenceDiagram
    participant A as Doc A, client 1
    participant B as Doc B, client 2
    Note over A,B: both had 10,000 chars, then edited offline
    A->>B: sync step 1: state vector {1: 10020}, 4 bytes
    B->>A: sync step 1: state vector {2: 30, 1: 10000}, 6 bytes
    B->>A: sync step 2: structs of client 2 from clock 0, plus delete set, 48 bytes
    A->>B: sync step 2: structs of client 1 from clock 10000, plus delete set, 32 bytes
    Note over A,B: 90 bytes in total, texts identical
```

Measured (A typed 20 characters, B typed 30 and deleted 10, document 10,000 characters):

```
Yjs state vectors: A 4 B [[1,10020]], B 6 B [[2,30],[1,10000]]
Yjs diff A->B 32 B, diff B->A 48 B, full state 10041 B
Yjs total sync bytes: 90 B in 2 round-trip messages each way
Yjs empty diff (B already up to date): 2 B
Yjs diffUpdate(stored, svB) without loading a Doc: 7 B
Yjs state vector with 10 writers: 39 B
Yjs state vector with 100 writers: 399 B
Yjs state vector with 1000 writers: 4735 B
```

`Y.diffUpdate` (`updates.js:467`) does the same on raw bytes without building a `Doc`. A server can
keep only the stored update and answer sync requests. The cost: every client that has ever written
stays in the state vector forever, about 4.7 bytes per client in my test (client ID and clock as varints; my test IDs were below 8 million,
so 4-byte varints; real random 32-bit IDs usually take 5). A document edited in 1,000 sessions has a
state vector of about 5 KB.

**Automerge.** Changes are identified by hash, not by (actor, seq) ranges, and history is a DAG. So the
sync protocol (`rust/automerge/src/sync.rs`, the module doc cites Kleppmann and Howard, "Byzantine
Eventual Consistency and the Fundamental Limits of Peer-to-Peer Databases", arXiv 2012.00472) works
like git's negotiation. Each message has `heads`, `need` (hashes explicitly requested) and `have`: a
**Bloom filter** of every change added since the last sync (`make_bloom_filter`, `sync.rs:310`;
`Have`, `sync/state.rs:84`). The filter uses `BITS_PER_ENTRY: u32 = 10` and `NUM_PROBES: u32 = 7`
(`sync/bloom.rs:9-10`), "a 1% false positive rate". The sender sends every change the
filter says the peer does *not* have, plus everything that depends on such a change (`sync.rs:354`).
If a false positive hides a change, the peer later finds a missing dependency and asks for it in
`need`. The `sync::State` per peer (`shared_heads`, `their_heads`, `sent_hashes`, `in_flight`) can be
saved, so the next session starts from the last common point.

```mermaid
sequenceDiagram
    participant P as peer P, saved sync state
    participant Q as peer Q, saved sync state
    P->>Q: heads, Bloom of new changes, P's new changes
    Note over Q: apply, then test own changes<br/>against P's Bloom filter
    Q->>P: heads, Bloom, changes P is missing
    P->>Q: heads only, nothing new
    Note over P,Q: no more messages, sync done
```

Measured on the same 10,000-character document:

```
AM initial sync (already identical): 2 msgs, 373 B
AM sync after offline edits (20 + 31 changes), with saved sync state:
  p->q msg 2283 B
  q->p msg 4032 B
  p->q msg 138 B
AM: 3 msgs, 6453 B total, converged true
AM same edits, fresh sync state: 4 msgs, 7030 B
AM batched (1 change each side): 3 msgs, 764 B   (messages 329, 297, 138 B)
```

The same edits cost Yjs 90 bytes. Automerge sent about 110 bytes per change, because each
change travels with its own header and hashes. Batched into one change per side, Automerge falls to
764 B. The trade-off is that Automerge's hash DAG gives you verifiable history, any past version and
git-like branching, while Yjs's state vector gives you tiny sync messages and no history unless you set
`gc: false`.

## 7. What CRDTs cannot do

A CRDT accepts every write locally, without asking anyone. So it cannot enforce any rule that depends on
writes it has not seen yet. The classic case is an invariant like **balance ≥ 0**:

```
balance 100; atm1 sees 100 and withdraws 80 (local 20), atm2 sees 100 and withdraws 70 (local 30) -> merged balance -50
```

(That is my PN-Counter.) Each ATM checked the rule against its own state and was right to accept. The
merge is still mathematically correct, and the invariant is still broken. There is no way to fix this
inside the merge function: undoing one withdrawal would mean picking a loser after both users
were told "success".

In general (from the literature, e.g. the "I-confluence" analysis by Bailis et al., 2014, cited from
memory): an invariant can be kept without coordination only if merging two valid states always gives a
valid state. "Balance ≥ 0" under decrements is not like that. "Unique username" and "at most N seats sold"
aren't either. The options are:

- **Coordinate for that operation only**: run withdrawals through consensus
  ([16-raft-etcd.md](16-raft-etcd.md)) or a ledger with strict serial order ([04-tigerbeetle-dst.md](04-tigerbeetle-dst.md)
  enforces exactly `debits ≤ credits` on one leader). Everything else can stay a CRDT.
- **Escrow / bounded counters**: hand each replica a share of the budget in advance (ATM1 may spend 50,
  ATM2 50). Each replica can then decide locally, and moving budget between replicas needs coordination.
- **Accept and repair**: let the merge happen, then detect the violation and compensate (an overdraft
  fee, an apology email). This is how banks handle offline card payments in practice. That is general
  knowledge, not something I measured.

Other things that are hard or impossible:

- **Semantic conflicts.** Text merges character by character. Two people fixing the same typo in two
  different ways give "teh" → "thee" or similar. Map keys silently pick a winner (Yjs drops the loser,
  Automerge keeps it as a conflict for the app to show).
- **Moving things.** Move = delete + insert, so two concurrent moves of the same list item duplicate it.
  Move operations need extra machinery. Neither experiment here covers it.
- **Unbounded metadata.** Tombstones, client IDs in state vectors and Automerge's full history only
  grow, unless all replicas agree that nobody still needs them, and that agreement is consensus again.
- **Access control and validation.** Any replica can write anything into its copy. Rejecting an invalid
  update after others have built on it is the same problem as the bank balance.

## Things that make CRDTs special

- **No leader, no quorum, no rollback.** Writes are local and instant. Updates can arrive in any order, any number
  of times, over any transport (WebSocket, WebRTC, a USB stick). This is the opposite trade-off to Raft.
- **The whole design is a merge function with three laws.** Commutative, associative, idempotent. My
  fuzz showed that dropping idempotence (summing instead of `max`) fails 10,000 out of 10,000 checks.
- **Positions are IDs, not indexes.** Yjs names a character by `(client, clock)` and stores its insert-time neighbours
  (`origin`, `rightOrigin`). Automerge names it by a Lamport `OpId` and its left reference.
  Indexes are only a view.
- **The same convergence, different choices.** Concurrent inserts: Yjs puts the lower client first,
  Automerge the higher OpId. Map keys: Yjs's higher client wins and the loser is deleted, Automerge's higher
  Lamport counter wins and the loser is kept as a conflict.
- **Interleaving is a real, measurable difference.** Automerge's RGA ordering interleaved 152 of 300
  random typing patterns and `[alBiOcBe]` for backward typing. Yjs's YATA with `rightOrigin` interleaved
  none in my sample.
- **Encoding is half the engineering.** Run merging turns 10,000 keystrokes into 1 Yjs item. Columns +
  delta + RLE + DEFLATE store Automerge's 10,001-change history in 2,210 B, and 259,779 changes of a real paper
  in 129 KB. Fragmentation can blow Yjs V1 up 7× while V2 + gzip stays near 2 KB.
- **Sync by summary.** Yjs needs about 5 bytes per writer (state vector) and sent 90 B for a small offline
  merge. Automerge uses heads + Bloom filters over a hash DAG: more bytes, but full verifiable history.

## Where to start reading

1. Yjs `src/structs/Item.js` (13.6.x): the constructor (`:261`), `integrate` (`:419`, the YATA loop at
   `:463-486`), `mergeWith` (`:571`), `gc` (`:634`). On main: `integrate` is at `:168`.
2. Yjs `src/utils/StructStore.js`: `getStateVector` (`:37`), `addStruct` (`:88`), `findIndexSS`
   (`:111`). Then `src/utils/DeleteSet.js` (13.6.x) or `src/utils/ids.js` (main) for the delete set.
3. Yjs `src/utils/encoding.js`: `writeClientsStructs` (`:81`), `writeStateAsUpdate` (`:504`); then
   `UpdateEncoder.js` (`UpdateEncoderV2`, `:162`) and `updates.js` (`diffUpdateV2`, `:467`) for working on
   raw updates.
4. Automerge `rust/automerge/src/types.rs`: `OpId` and its `Ord` (`:431-450`), `ElemId` (`:656`);
   `automerge.rs:871` for the Lamport start op.
5. Automerge `op_set2/columns.rs:628-643` (the column list), `op_set2/change/batch.rs` (`untangle_inserts`
   `:164`, `walk_list` `:324`), `op_set2/op_set/insert.rs` (local insert position query).
6. Automerge `sync.rs` (module doc, `generate_sync_message` `:167`, `make_bloom_filter` `:310`),
   `sync/state.rs`, `sync/bloom.rs`.
7. Try it:
   ```bash
   mkdir /tmp/crdt && cd /tmp/crdt && npm init -y && npm i yjs @automerge/automerge
   node --input-type=module -e '
   import * as Y from "yjs"
   const a = new Y.Doc(), b = new Y.Doc()
   a.getText("t").insert(0, "hello"); b.getText("t").insert(0, "world")
   const ua = Y.encodeStateAsUpdate(a), ub = Y.encodeStateAsUpdate(b)
   Y.applyUpdate(a, ub); Y.applyUpdate(b, ua)
   console.log(a.getText("t").toString(), b.getText("t").toString(), Y.encodeStateVector(a))'
   curl -sLO https://github.com/josephg/editing-traces/raw/master/sequential_traces/automerge-paper.json.gz
   ```

---

[← 26. Log and trace storage](26-log-trace-storage.md) · [Index](README.md) · [28. CPython →](28-cpython.md)

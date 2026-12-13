# Language servers: rust-analyzer and salsa

Source read: `rust-lang/rust-analyzer` at `5c7b55f` (2026-11-03; sparse: `crates/rust-analyzer`,
`ide`, `ide-db`, `ide-diagnostics`, `ide-completion`, `hir`, `hir-def`, `hir-ty`, `hir-expand`,
`base-db`, `syntax`, `parser`, `vfs`, `load-cargo`, `lib/lsp-server`, `docs/book`), and
`salsa-rs/salsa` at `30c8093` (2026-11-02; `src/`, mainly `function/`). The protocol is the
[LSP 3.17 specification](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/).
Experiments: the prebuilt **rust-analyzer 0.3.3105-standalone** (GitHub release `2026-11-02`,
`rust-analyzer-x86_64-unknown-linux-gnu.gz`). This release is one day older than the source I
read. I installed a minimal **rustc 1.99.1** toolchain with `rust-src` under `/tmp` (rustup
`--profile minimal`, 672 MB), because rust-analyzer reads the std sources. I wrote a Python
stdio LSP client of about 120 lines and a 100-line toy salsa in Python. The test project is a
cargo binary with no dependencies, 4 files and 1,598 lines: `main.rs`, `shapes.rs` (a trait and 2
structs), `stats.rs`, and a generated `gen.rs` with 300 functions `f0..f299`. Each `f{i}` calls
`f{i-1}`. `main.rs` has one deliberate error (`Rect { w: 1.0 }`, a missing field). For salsa
query counts I ran the server with `RA_LOG=salsa=info`, which logs one line `X: executing query`
per real execution (`salsa/src/function/execute.rs:48`). The test machine is a VM: **1 CPU** shared
with other workloads and ~2 GB RAM, so latencies vary by 2–3x between runs. I give ranges over 4–5
runs.

## What it is

A **language server** is the program behind "go to definition", hover, completion and the red
squiggles in your editor. Before LSP, each editor needed its own plugin for each language
(M editors × N languages). The **Language Server Protocol** (Microsoft, 2016) turns this into
M + N: the editor (the *client*) starts the server as a child process and talks JSON-RPC to it
over stdin/stdout. The server knows the language. The client knows how to draw.

A **compiler is not a language server**, even though both parse and type-check the same code:

| | Batch compiler (rustc) | Language server (rust-analyzer) |
|---|---|---|
| Input | all files, once | one file changes every ~100 ms |
| Question | "compile everything" | "what is the type at line 17, column 9, *now*" |
| Invalid code | stop at the first errors | the normal case: half-typed code all the time |
| Latency budget | seconds to minutes | ~10–100 ms per request |
| Work done | everything, in order of phases | only what the request needs, on demand |
| State | thrown away at exit | kept in memory for hours, updated incrementally |

Analogy: a compiler is a printer that prints the whole book. A language server is a librarian
who has read the book and answers one question at a time. When a page changes, the librarian
re-reads only that page and remembers which answers depended on it.

rust-analyzer gets there with three ideas:

1. A **lossless, error-tolerant syntax tree** (rowan). Any text, valid or not, parses to a tree
   that keeps every byte. The tree's nodes are immutable and shared between versions.
2. **Everything is a query** in a [salsa](https://github.com/salsa-rs/salsa) database:
   `parse(file)`, `item_tree(file)`, `crate_def_map(crate)`, `infer(function)`. Results are
   memoized. When an input changes, salsa checks which memos are still valid instead of
   recomputing everything. When a recomputed result equals the old one, salsa stops the
   change there ("early cutoff").
3. **Firewalls** in the query graph. Typing inside a function body changes the file's syntax
   tree, but not its `ItemTree` (the list of items and signatures). So name resolution for the
   crate is not redone, and only that one function body is type-checked again.

```mermaid
flowchart TD
    ed["Editor (LSP client)<br/>VS Code, Neovim, Helix"] -- "JSON-RPC over stdin/stdout<br/>didOpen, didChange, hover, completion" --> ml["Main loop thread<br/>main_loop.rs: select over channels"]
    ml -- "file text changes" --> vfs["VFS<br/>FileId to bytes, change log"]
    vfs -- "process_changes: one batch per loop turn" --> db["salsa database (RootDatabase)<br/>inputs: file_text, crate graph, source roots"]
    ml -- "snapshot plus request" --> pool["Worker threads<br/>task_pool, fmt_pool"]
    pool -- "read queries" --> db
    db --> layers["Query layers<br/>syntax (parse) to hir-def (ItemTree, DefMap, Body)<br/>to hir-ty (infer) to ide (hover, completion, diagnostics)"]
    pool -- "Task::Response, Task::Diagnostics" --> ml
    ml -- "responses, publishDiagnostics" --> ed
    cargo["cargo metadata, build scripts,<br/>proc-macro server, cargo check (flycheck)"] -. "crate graph, extra diagnostics" .-> ml
```

## 1. The protocol: JSON-RPC over stdio

Each message is an HTTP-like header plus a JSON body:

```
Content-Length: 123\r\n
\r\n
{"jsonrpc":"2.0","id":7,"method":"textDocument/hover","params":{...}}
```

There are three kinds of message. A **request** has an `id` and needs a response. A
**notification** has no `id` and gets no reply. A **response** echoes the `id`. Both sides send
requests: the server asks the client for `workspace/configuration`, and it sends progress and
refresh requests. My client has to answer these, or the server waits.

A session, as my client ran it (times from run 3):

```mermaid
sequenceDiagram
    participant C as Python client
    participant S as rust-analyzer
    C->>S: initialize (capabilities, rootUri)
    S-->>C: result: textDocumentSync change=2 (Incremental), diagnosticProvider, ...
    C->>S: initialized
    S->>C: workspace/configuration (request)
    C-->>S: checkOnSave false
    C->>S: textDocument/didOpen main.rs, gen.rs, shapes.rs (full text)
    Note over C,S: server runs cargo metadata, loads the sysroot, builds the crate graph, indexes
    S->>C: experimental/serverStatus quiescent=true (about 3.7 to 13 s)
    S->>C: textDocument/publishDiagnostics main.rs: E0063 missing field
    C->>S: textDocument/hover (id 5)
    S-->>C: result for id 5: fn total_area(...) -> f64
    C->>S: textDocument/didChange range plus new text (version 1)
    C->>S: textDocument/diagnostic (pull, id 6)
    S-->>C: result for id 6: full report, items
    S->>C: textDocument/publishDiagnostics (push, only if they changed)
```

**Document sync.** After `didOpen` the client owns the file. The server must use the editor's
buffer, not the disk. The spec defines `TextDocumentSyncKind`:
`Full = 1` ("always sending the full content") and `Incremental = 2` ("full content on open.
After that only incremental updates"). rust-analyzer asks for incremental
(`crates/rust-analyzer/src/lsp/capabilities.rs:38`: `change: Some(TextDocumentSyncKind::Incremental)`).
My `initialize` response had `"change": 2`. Each `didChange` carries `{range, text}` edits. The
handler applies them to its own copy and puts the whole new text into the VFS
(`handlers/notification.rs:105-135`):

```rust
let new_contents = apply_document_changes(..., std::str::from_utf8(data).unwrap(), params.content_changes)
    .into_bytes();
if *data != new_contents {
    ...
    state.vfs.write().0.set_file_contents(path, Some(new_contents));
```

So incremental sync saves bytes on the pipe. It does not make the server's analysis
incremental by itself. Salsa does that.

**Requests.** `textDocument/hover`, `definition` and `completion` take a `{uri, position}`.
Positions are zero-based line and UTF-16 character by default, so the server keeps a
`line_index` per file to convert offsets.

**Diagnostics: push vs pull.** The original model is push. The server sends
`textDocument/publishDiagnostics`. The spec says: "When a file changes it is the server's
responsibility to re-compute diagnostics and push them ... Newly pushed diagnostics always replace
previously pushed diagnostics." LSP 3.17 added **pull**: the client sends
`textDocument/diagnostic` for the file the user is looking at. The spec gives the reason: in the
push model "the server can't prioritize the computation for the file in which the user types".
rust-analyzer supports both. It advertises `diagnosticProvider` with `inter_file_dependencies: true`
(`capabilities.rs:167-170`). It pushes only when the client does not use pull
(`main_loop.rs:569-573`: `!self.config.text_document_diagnostic() && self.config.publish_diagnostics(None)`).

**Cancellation.** The spec has two error codes for this:

- `RequestCancelled = -32800`: "The client has canceled a request and a server has detected the
  cancel." The client sends `$/cancelRequest {id}`.
- `ContentModified = -32801`: the server detected that the content changed. "If clients receive a
  `ContentModified` error, it generally should not show it in the UI for the end-user."
- 3.17 also added `ServerCancelled = -32802`, which pull diagnostics may return.

All three appear in rust-analyzer. Section 6 shows them live.

## 2. The front end: VFS, crate graph, and a lossless syntax tree

### VFS and crate graph

The VFS (`crates/vfs/src/lib.rs`) maps paths to `FileId`s (interned paths) and records changes.
The module doc says it "only ever stores changes ... retrieved via `take_changes` ... The pack of
changes is then pushed to `salsa` and triggers incremental recomputation." It does no I/O. A
separate loader thread (`VfsLoader`, plus a `notify-rs inotify` thread) reads and watches
directories.

The **crate graph** comes from `cargo metadata` plus the sysroot (`core`, `alloc`, `std`,
`proc_macro`, `test`, ...). `rust-analyzer/analyzerStatus` printed for my project:

```
Loaded 27 packages across 1 workspace.
Crate: demo(Crate(Id(400)))
    Edition: 2021
    Dependencies: core=Crate(Id(401)), alloc=Crate(Id(403)), std=Crate(Id(410)), proc_macro=Crate(Id(412)), test=Crate(Id(414))
```

27 packages for a project with no dependencies: the other 26 are the standard library's own
crates. This is why a "small" project costs hundreds of MB (section 7).

### rowan: green and red trees

The syntax tree design is described in `docs/book/src/contributing/syntax.md`. It has three
layers: "GreenNodes, SyntaxNodes (aka RedNode), AST. Of these, only GreenNodes store the actual
data, the other two layers are (non-trivial) views into green tree." The names come from
Roslyn, C#'s compiler.

| Layer | Holds | Properties |
|---|---|---|
| **Green node** (rowan) | kind, text length, children. Leaves hold the token text | immutable, no parent pointer, no absolute offset, so identical subtrees can be shared (`Arc`) and deduplicated |
| **Red node** = `SyntaxNode` (rowan) | pointer to a green node + parent + absolute offset | created lazily while you walk down, cheap and thrown away (`Rc`, thread-local free list) |
| **AST** (`syntax/src/ast/generated`) | typed wrappers: `ast::Fn`, `ast::LetStmt` | generated from a grammar; accessors return `Option` because any child can be missing |

The design doc gives the reason for parent-free green nodes: "both copies of the `x + 2`
expression are representing by equal (and, with interning in mind, actually the same) green
nodes." Because a green node does not know its position, an edit *can* be applied by building
new nodes only on the path from the edited token up to the root and reusing every other subtree by
pointer. `Parse::reparse` does exactly this. The diagram shows its result. The database's own
`parse` query does a full re-parse instead (see below).

```mermaid
flowchart TD
    r1["SOURCE_FILE, version 1"] --> f0["FN f0<br/>shared by both versions"]
    r1 --> o150["FN f150, version 1"]
    r1 --> f299["FN f299<br/>shared by both versions"]
    o150 --> ob["BLOCK: k * 150 + 1"]
    r2["SOURCE_FILE, version 2<br/>(new node)"] --> f0
    r2 --> n150["FN f150, version 2<br/>(new node)"]
    r2 --> f299
    n150 --> nb["BLOCK: k * 150 + 7<br/>(new node)"]
```

**Lossless and error-tolerant.** The tree keeps every byte, including whitespace and comments.
Broken code still produces a full tree, with `ERROR` nodes where the parser gave up.
`rust-analyzer parse` on `fn f(a: u32 {\n    let x = ;\n    // hi\n}` (missing `)` and a missing
expression):

```
SOURCE_FILE@0..40
  FN@0..39
    FN_KW@0..2 "fn"
    ...
    PARAM_LIST@4..11              <- no R_PAREN, the list just ends
      L_PAREN@4..5 "("
      PARAM@5..11 ...
    BLOCK_EXPR@12..39
      STMT_LIST@12..39
        LET_STMT@18..27
          LET_KW@18..21 "let"
          ...
          EQ@24..25 "="
          ERROR@26..27
            SEMICOLON@26..27 ";"
        WHITESPACE@27..32 "\n    "
        COMMENT@32..37 "// hi"
        R_CURLY@38..39 "}"
```

The function, its parameter and its `let` all still exist, so hover on `a` still works. The
parser (`crates/parser`) is a hand-written recursive-descent parser. It emits a flat stream of
`Start(kind)`/`Token`/`Finish` events, and a separate step builds the green tree from them. This
keeps the parser independent of rowan. The doc lists the goal "Keep the parser and the syntax
tree isolated from each other".

**Incremental re-parsing exists, but the database barely uses it.** `syntax/src/lib.rs:153`
has `Parse::reparse`, which tries `reparse_token` (re-lex one token) or `reparse_block` (re-parse
the smallest enclosing `{}` block) before falling back to a full parse
(`syntax/src/parsing/reparsing.rs:21-97`). The salsa query that the rest of the analysis reads
re-parses the whole file every time (`base-db/src/editioned_file_id.rs:22-27`):

```rust
#[salsa::tracked(lru = 128, returns(clone))]
pub fn parse(self, db: &dyn SourceDatabase) -> syntax::Parse<ast::SourceFile> {
    ...
    let text = db.file_text(file_id).text(db);
    ast::SourceFile::parse(text, edition)
}
```

`reparse` is called from completion (`ide-completion/src/context.rs:774`, to insert a fake
identifier at the cursor) and from on-type handling in `ide/src/typing.rs`. Full parsing of a
1,500-line file is fast enough. The incremental part that matters is *after* parsing, in salsa.
Compare tree-sitter, where incremental re-parsing is the main feature
([20-ripgrep-tree-sitter.md](20-ripgrep-tree-sitter.md), section 7).

## 3. From syntax to semantics: ItemTree, DefMap, Body, infer

rust-analyzer's semantic layers are close to rustc's (see
[13-compilers-llvm-rust.md](13-compilers-llvm-rust.md), section 7 for rustc's HIR and MIR). The
difference is that every step is a salsa query with a deliberately chosen *key*: per file, per
crate, or per function.

| Query (as named in the salsa log) | Key | What it computes | Crate |
|---|---|---|---|
| `EditionedFileId::parse_` | file | green tree + syntax errors | base-db / syntax |
| `HirFileId::ast_id_map_` | file | stable ids for items ("3rd fn named f150"), so later layers don't store offsets | hir-expand |
| `file_item_tree_query` | file | **ItemTree**: items and signatures, no bodies | hir-def |
| `MacroCallId::parse_macro_expansion_` | macro call | expanded tokens, parsed into a tree of their own | hir-expand |
| `crate_local_def_map` | crate | **DefMap**: module tree, every name visible in every module, after imports and macro expansion | hir-def |
| `FunctionSignature::of_`, `StructSignature::of_` | item | lowered signature | hir-def |
| `Body::with_source_map_`, `Body::of_` | function | body lowered to an expression arena + a map back to syntax | hir-def |
| `InferenceResult::for_body_` | function | the type of every expression and pattern in the body | hir-ty |

**ItemTree is the firewall.** From `hir-def/src/item_tree.rs:12-14`: "One important purpose of
this layer is to provide an "invalidation barrier" for incremental computations: when typing
inside an item body, the `ItemTree` of the modified file is typically unaffected, so we don't have
to recompute name resolution results or item data." The ItemTree keeps no function bodies. A
body edit changes `parse`, but the new ItemTree equals the old one, so everything that read only
the ItemTree stays valid.

**DefMap is per crate.** `hir-def/src/nameres.rs:1-9`: "The result of this module is `DefMap`:
a data structure which contains: a tree of modules for the crate, for each module, a set of items
visible in the module (directly declared or imported). Note that `DefMap` contains fully macro
expanded code." Name resolution and macro expansion run together to a fixed point, because a
macro can define the import that another macro needs.

**Type inference is per function.** `hir-ty/src/infer.rs:1089-1094`:

```rust
#[salsa::tracked]
impl<'db> InferenceResult<'db> {
    #[salsa::tracked(returns(ref), cycle_result = infer_cycle_result)]
    fn for_body(db: &dyn HirDatabase, def: DefWithBodyId) -> InferenceResult<'_> {
```

Rust's design helps here. A function's signature is fully written out, so inferring one body
needs the *signatures* of callees, never their bodies. Hovering on a variable infers one
function, not the crate.

```mermaid
flowchart TD
    ft["file_text(file)<br/>INPUT, durability LOW for workspace files"] --> parse["parse(file)<br/>full green tree"]
    parse --> astid["ast_id_map(file)"]
    parse --> it["file_item_tree(file)<br/>items and signatures only<br/>FIREWALL: equal after a body edit,<br/>so DefMap is not recomputed"]
    it --> dm["crate_def_map(crate)<br/>modules, imports, macro expansion"]
    it --> sig["FunctionSignature::of(fn)"]
    parse --> body["Body::with_source_map(fn)<br/>then Body::of(fn)"]
    dm --> body
    body --> inf["InferenceResult::for_body(fn)"]
    sig --> inf
    dm --> inf
    inf --> ide["hover, completion,<br/>semantic diagnostics"]
```

The scale of this, from the salsa log of my project with priming on: when the server became
quiescent it had executed **136,666 queries** (136,028 in a second run). The top ones were
`AttrFlags::query_` (37,118), `ImplSignature::of_` (13,744), `impl_self_ty_with_diagnostics`
(13,744), `impl_trait_with_diagnostics` (12,429), `ast_id_map_` (8,602), `file_item_tree_query`
(7,873) and `parse_macro_expansion_` (7,743). Almost all of them are for std, which has 9,716
impls, according to `analysis-stats` below.

### `analysis-stats`: the batch view

`rust-analyzer analysis-stats .` loads the project like the server, then type-checks every
body once. This is the "compiler mode" of the same database:

```
Database loaded:     539.55ms, 51mb
  dependency lines of code: 1_471_252, item trees: 2_951
  dependency item stats: traits: 854, impl: 9_716, mods: 2_972, macro calls: 5_593, macro rules: 1_052
Item Tree Collection: 2.42s, 459mb
    crates: 1, mods: 4, decls: 320, bodies: 313, adts: 3, ...
    lines of code: 1_598, item trees: 4
Item Collection:     1.31s, 182mb
Crate lang items:    272.56ms, 32mb
  exprs: 9009, ??ty: 0 (0%), ?ty: 0 (0%), !ty: 0
Inference:           600.90ms, 49mb
Total:               4.68s, 708mb
	Maximum resident set size (kbytes): 867932
```

A second run gave 4.34 s and 870 MB max RSS. My 1,598 lines sit on **1,471,252 lines of
std/core/alloc**. Item trees for std alone take 2 s and 459 MB. Inference of my 313 bodies takes
0.55–0.60 s, and every one of the 9,009 expressions gets a type (`??ty: 0`).

With `--no-sysroot` the same command takes **46 ms total, 0.39 s wall, 36 MB RSS**, but then
`exprs: 8899, ??ty: 4807 (54%)`: half the expressions have unknown type, because `Vec`, `Iterator`
and `HashMap` don't exist. A language server for Rust is mostly a server for the standard library.

## 4. salsa: memoized queries and red-green verification

salsa ("a generic framework for on-demand, incrementalized computation") began inside
rust-analyzer. rustc's query system uses a similar design. The pieces:

- **Inputs** (`#[salsa::input]`): values the outside world sets, such as `FileText`
  (`base-db/src/lib.rs:217-222`), `SourceRootInput`, and the crate graph. Setting one starts a new
  **revision**.
- **Tracked functions** (`#[salsa::tracked]`): pure functions of the database. They are memoized
  per key. While one runs, salsa records every query it reads, in order. These are the
  dependency **edges**.
- **Interned** values (`#[salsa::interned]`) map a value to a small `Id` and back. They have
  durability `NEVER_CHANGE` (`durability.rs` doc).
- **Tracked structs**: entities created inside a query, with identity that survives
  re-execution.

A **revision** is a counter (`revision.rs:17`). Each memo stores (`function/memo.rs:116-214`,
`zalsa_local.rs:474`):

| Field | Meaning |
|---|---|
| `value` | the cached result (may be evicted by LRU) |
| `verified_at` | last revision in which this memo was checked to be valid |
| `revisions.changed_at` | last revision in which the *value* actually changed |
| `revisions.durability` | the minimum durability of everything it read |
| `revisions.origin` | the list of edges (queries read, in execution order) |

### fetch: hot path, cold path

`fetch` (`function/fetch.rs:16`) first calls `zalsa.unwind_if_revision_cancelled` (section 6),
then `refresh_memo`, which tries `fetch_hot` and then `fetch_cold` (`:53-73`). The comment there
says they keep "the hot and cold probes in distinct control-flow blocks ... making hot hits
[not] pay for the cold path's stack frame".

1. **Hot**: a memo exists and `verified_at == current_revision`. Return it.
   (`maybe_changed_after.rs:358-363`: `if verified_at == revision_now { return ShallowUpdate::Verified; }`)
2. **Shallow verify by durability** (`maybe_changed_after.rs:371-389`):
   ```rust
   let last_changed = zalsa.last_changed_revision(self.revisions.durability);
   if last_changed <= verified_at {
       // No input of the suitable durability has changed since last verified.
       ShallowUpdate::HigherDurability
   ```
   If the memo only depends on HIGH-durability inputs (std) and only LOW inputs (my files)
   changed, the memo is valid without looking at a single edge.
3. **Deep verify** (`deep_verify_memo`, `:463`, and `deep_verify_edges`, `:578`): walk the
   recorded edges in order and ask each dependency `maybe_changed_after(verified_at)`. This
   recurses: a dependency that is a tracked function first verifies itself the same way, and may
   re-execute. If all edges are unchanged, mark the memo verified ("green") and return it. The
   order matters (`:589-594`): "if the value of some input I0 is no longer valid, then some
   later input I1 might never have executed at all, so verifying it is still up to date is
   meaningless."
4. **Re-execute** (`function/execute.rs`), then **backdate**.

This is the "red-green" algorithm. A memo is *green* once it is verified in the current revision
and *red* if a dependency changed.

### Backdating: early cutoff

After re-executing a query, salsa compares the new value with the old memo
(`function/backdate.rs:15-30`):

```rust
if old_memo.header.can_backdate(revisions)
    && old_memo.value().is_some_and(|old_value| C::values_equal(old_value, value))
{
    old_memo.header.backdate(index, revisions);   // revisions.changed_at = old changed_at
}
```

If the value is equal, `changed_at` stays at the old revision. Every query that depends on this
one sees "not changed after my `verified_at`" during its own deep verify and stays green. The
change stops propagating. `can_backdate` (`:33-46`) refuses when the query is in a cycle, or when
"the value became less durable than it used to be, that is a "breaking change" that our
consumers must be aware of."

```mermaid
flowchart TD
    q["fetch(query, key)"] --> hot{"memo exists and<br/>verified_at == now?"}
    hot -- "yes" --> ret["return cached value"]
    hot -- "no" --> dur{"no input of this memo's<br/>durability changed since verified_at?"}
    dur -- "yes: shallow verify" --> mark["verified_at = now"] --> ret
    dur -- "no" --> deep["deep verify: for each edge in order,<br/>dep.maybe_changed_after(verified_at)<br/>(recursive, may re-execute deps)"]
    deep -- "all unchanged" --> mark
    deep -- "some edge changed" --> exec["re-execute the function,<br/>record new edges"]
    exec --> eq{"new value == old value?"}
    eq -- "yes: BACKDATE<br/>keep old changed_at" --> stop["dependents stay green<br/>(early cutoff)"]
    eq -- "no" --> red["changed_at = now<br/>dependents will re-execute"]
```

### Durability

`salsa/src/durability.rs` defines `LOW`, `MEDIUM`, `HIGH` and `NEVER_CHANGE`. The doc says
"Typically, one assigns low durabilities to inputs that the user is frequently editing. Medium
or high durabilities are used for configuration, the source from library crates". salsa keeps one
"last changed" revision per durability level. That makes step 2 above a single comparison.
rust-analyzer sets them in `base-db/src/change.rs:93-99`:

```rust
fn source_root_durability(source_root: &SourceRoot) -> Durability {
    if source_root.is_library { Durability::MEDIUM } else { Durability::LOW }
}
fn file_text_durability(source_root: &SourceRoot) -> Durability {
    if source_root.is_library { Durability::HIGH } else { Durability::LOW }
}
```

The crate graph is MEDIUM (`base-db/src/input.rs:665-759`). So after typing in `gen.rs`, the
std memos, which are most of the ~136,000 queries from startup, are each validated by one
integer compare. They don't need a walk of their edges. That is what the source says. I did not
measure it: I could not count shallow vs deep verifications, because those
events are only logged with salsa's `detailed-trace` feature, which the release binary does not
have. The salsa log did show that **none** of the std queries re-executed after any of my edits.

### LRU

Memoized values stay forever unless the query has an LRU capacity
(`function/eviction/lru.rs:15-19`: "When the number of memoized values exceeds the configured
capacity, the least recently accessed values are evicted at the start of each new revision.").
Only the value is dropped. The memo keeps its edges, so it can still be verified and
re-executed. rust-analyzer puts LRUs on the big, cheap-to-rebuild results: `parse` (128 files),
`Body` lowering (512, `hir-def/src/expr_store/body.rs:89`), macro expansion parse (512 and 1024,
`hir-expand/src/lib.rs:491,1754`), some attribute queries (50–250).

## 5. Experiment: what one edit re-executes

My client (Python, `subprocess` + a reader thread; 120 lines) opens the project, waits for
`experimental/serverStatus {quiescent: true}`, then makes edits with incremental `didChange`. It
pulls diagnostics, hovers, waits 2 s, and counts `executing query` lines in the salsa log
between the edit and the end of the wait.

| Edit | Queries re-executed | `InferenceResult::for_body_` re-run | Pull diagnostics for the edited file |
|---|---|---|---|
| add one space inside `f150`'s body (`k * 150  + 1`) | **1,215** | **0** | 68–287 ms |
| change a constant inside `f150`'s body (`+ 1` → `+ 7`) | **1,217** | **1** (f150) | 36–135 ms |
| change `f150`'s return type `u64` → `u32` | **926** | **3** (f150, f151, sum_all) | 44–121 ms, 3 errors |
| revert the return type | **922** | **3** | 38–52 ms |
| add field `pub d: f64` to `struct Rect` (shapes.rs) | **64** | **4** | 54–63 ms |
| edit `main`'s body (`total_area(&v) * 2.0`) | **30** | **1** (main) | 48–57 ms, 2 errors |

Pull-diagnostics times are from 4 runs. Two of those ran with salsa logging, which adds
overhead. The query counts were identical in both salsa-logged runs (runs 2 and 5). The
breakdown explains them:

- **Whitespace in a body:** 1 `parse`, 1 `file_item_tree_query`, 1 `ast_id_map`, then
  `Body::with_source_map_` ×301, `FunctionSignature::with_source_map_` ×301, `AttrFlags::query_`
  ×302, `Body::of_` ×151, `FunctionSignature::of_` ×150. **Zero inference.** Every lowering with
  source map re-runs because `parse` produced a new tree. The source maps of `f0..f149` are
  unchanged, so they are backdated. The ones from `f150` on hold shifted offsets, so they changed,
  and `Body::of_` (the body without the source map) re-ran for exactly those **151** functions
  (f150..f299 + `sum_all`). Each re-ran `Body::of_` produced an equal body, so it was backdated,
  and no `infer` ran. This is my reading of the counts: two levels of early cutoff, first on the
  source map, then on the body.
- **Constant in a body:** the same, plus one `for_body_` (f150). Its result type is still `u64`,
  so `f151` (which calls f150) is not re-inferred: it reads f150's *signature*, not its body.
- **Signature change:** `for_body_` ×3: f150 itself, `f151` (calls f150) and `sum_all` (calls
  f150). Plus `fn_sig_for_fn` ×1 and `FunctionSignature::of_` ×1. Diagnostics: three E0308
  type mismatches (`expected u32, found u64` in f150, `expected u64, found u32` in the two
  callers). No `Body::of_` re-ran: `u64` → `u32` has the same length, so no offset shifted.
- **Struct field:** a small file. `StructSignature`, `VariantFields`, `field_types` ×1, impl
  signatures ×2, `crate_local_def_map` ×1 (cheap: it is local to my crate, std's DefMaps are
  untouched), and `for_body_` ×4: the bodies that construct `Rect`. Diagnostics: main.rs now has
  2 errors instead of 1. The push arrived **56–66 ms** after the edit.

```mermaid
xychart-beta
    title "salsa queries re-executed per edit (bars); startup executed 136,666"
    x-axis ["space in body", "body const", "signature", "revert sig", "struct field", "main body"]
    y-axis "queries" 0 --> 1300
    bar [1215, 1217, 926, 922, 64, 30]
```

The edits with the most re-executed queries are not the expensive ones. Body lowering is cheap
and inference is expensive: `analysis-stats` reports `Expression Store Lowering: 11.64ms` but
`Inference: 600.90ms` for all 313 bodies. Inference re-ran for only 0–4 of the 313 functions.

**Diagnostics are only pushed when they change.** After the signature edit, the push for
`gen.rs` arrived **47–52 ms** after the `didChange` without salsa logging, and 49–124 ms with
it. After the body edits I received no `publishDiagnostics` at all within 2 s. The diagnostics
were the same as before, and the main loop drops equal diagnostic sets
(`rust-analyzer/src/diagnostics.rs:214-222`):

```rust
if existing_diagnostics.len() == diagnostics.len()
    && iter_eq_by(&diagnostics, &*existing_diagnostics, |new, existing| { ... })
{
    // don't signal an update if the diagnostics are the same
    continue;
}
```

### Request latencies

Five calls each, after the server became quiescent. These are three runs (2, 3, 4), with
priming on or off:

| Request | First call | Calls 2–5 |
|---|---|---|
| hover on `total_area` (main.rs) | 15.5–48.5 ms | 0.2–28 ms, usually < 1 ms |
| hover on `st` (a `let`) | 0.8–3.5 ms | 0.1–0.3 ms |
| goto-definition `from_slice` | 0.4–2.6 ms | 0.1 ms |
| completion after `s.` | 30–68 ms | 4–14 ms |
| hover in gen.rs | 0.5–3.0 ms | 0.1–1.7 ms |

Hover and definition become sub-millisecond on repeat: every query they need is memoized and
green. Completion never gets that fast, because completion re-parses the file with a fake
identifier inserted at the cursor (`ide-completion/src/context.rs:774`: `parse.reparse(...,
COMPLETION_MARKER, ...)`). That makes a new, un-memoized syntax tree each time.

Time from `didOpen` to the first non-empty diagnostics on main.rs varied a lot: **3.7, 6.8, 12.1
and 13.3 s** with cache priming on, and **4.6 and 10.5 s** with priming off. Most of that is
`cargo metadata`, loading 1.47 M lines of std, and the shared CPU. After that, the server's RSS
was **546–590 MB**, and the peak over a whole run was **557–628 MB**.

### A 100-line toy salsa

`/tmp/ra-exp/scripts/toy_salsa.py` (deleted after the run). It reproduces the idea with Python dicts. Core (slightly
simplified):

```python
def _refresh(self, key, fn, args):
    m = self.memos.get(key)
    if m and m["verified_at"] == self.rev:
        return                               # green this revision already
    if m and self._deep_verify(m):
        m["verified_at"] = self.rev          # all deps unchanged: reuse
        return
    self.stack.append([])                    # record edges while running
    value = fn(self, *args)
    deps = self.stack.pop()
    changed_at = self.rev
    if m and m["value"] == value:
        changed_at = m["changed_at"]         # BACKDATE: early cutoff
    self.memos[key] = dict(value=value, deps=deps, verified_at=self.rev, changed_at=changed_at)

def _deep_verify(self, m):
    for dep in m["deps"]:                    # in execution order, like salsa
        if dep not in self.inputs:
            self._refresh(dep, QUERIES[dep[0]], tuple(dep[1:]))
        if self.changed_at(dep) > m["verified_at"]:
            return False
    return True
```

The "compiler" has the same shape as rust-analyzer: `parse(file)` → `item_tree(file)`
(signatures only) → `names(file)`, `signature(file, fn)`. Separately `body(file, fn)`, and
`infer(file, fn)` reads `body`, `names` and the callee `signature`s. Three functions: `f`, then
`g` calls `f`, then `h` calls `g`. Output:

```
initial                            re-executed: ['parse', 'body(f)', 'item_tree', 'names', 'infer(f)', 'body(g)', 'signature(f)', 'infer(g)', 'body(h)', 'signature(g)', 'infer(h)']
nothing changed                    re-executed: []
edit inside body of f              re-executed: ['parse', 'body(f)', 'item_tree', 'infer(f)', 'body(g)', 'body(h)']
edit signature of f                re-executed: ['parse', 'body(f)', 'item_tree', 'names', 'body(g)', 'signature(f)', 'infer(g)', 'body(h)', 'signature(g)']
```

A body edit re-runs `item_tree`, but it comes out equal and is backdated. So `names` and the
signatures are not re-run, and neither are `infer(g)` and `infer(h)`. A signature edit re-runs
`infer(g)` (the caller) but not `infer(h)`, because `signature(g)` was re-run, came out equal, and
was backdated. This is the same pattern as the 1 vs 3 inference counts measured above.

## 6. Cancellation: new input beats old work

salsa has a single writer and many readers. Workers hold **snapshots** (clones of the database
handle). To apply a change, the main thread needs exclusive access. `Storage::cancel_others`
(`salsa/src/storage.rs:160-180`) sets a cancellation flag and waits until every clone is dropped:

```rust
let mut clones = self.handle.coordinate.clones.lock();
while *clones != 1 {
    clones = self.handle.coordinate.cvar.wait(clones);
}
```

Workers notice the flag on their next query call. `fetch` begins with
`zalsa.unwind_if_revision_cancelled(zalsa_local)` (`fetch.rs:23`, `zalsa.rs:302-310`), which
calls `Cancelled::PendingWrite.throw()` (`zalsa_local.rs:450-451`). That is a `panic::resume_unwind` with a `Cancelled`
payload. The comment says "We use resume and not panic here to avoid running the panic hook"
(`cancelled.rs:25-29`). The worker's stack unwinds, dropping its snapshot. The cost of
cancellation is bounded by the longest stretch of work between two query calls.

On the rust-analyzer side, the dispatcher catches the unwind (`handlers/dispatch.rs:261-272`):

```rust
match thread_result_to_response::<R>(req.id.clone(), result) {
    Ok(response) => Task::Response(response),
    Err(_cancelled) if ALLOW_RETRYING => Task::Retry(req),
    Err(_cancelled) => {
        let error = on_cancelled();          // content_modified_error(): -32801
```

Each request type is registered as `RETRY` or `NO_RETRY` in `main_loop.rs:1350-1420`.
Completion, semantic tokens, document symbols and workspace symbols are retried silently on the
new revision. Definition, inlay hints and signature help return `ContentModified`. Pull diagnostics
return `ServerCancelled` with `retrigger_request: true` (`main_loop.rs:1386-1392`).

`$/cancelRequest` from the client is a different path. `handle_cancel` → `GlobalState::cancel` →
`req_queue.incoming.cancel(id)` (`lib/lsp-server/src/req_queue.rs:44-52`) removes the request
from the pending table and answers `RequestCanceled` (-32800, "canceled by client") at once. As I
read it, the worker thread is not interrupted. Its result is dropped when it arrives, because the
id is no longer pending.

Measured (run 6, 3 trials each, on `gen.rs` with 300 functions):

| Scenario | Result | Time to response |
|---|---|---|
| `textDocument/inlayHint` alone, after an edit | result | 120–280 ms |
| `inlayHint`, then `didChange` 20 ms later (`NO_RETRY`) | `{"code": -32801, "message": "content modified"}` | **21–35 ms** |
| `completion`, then `didChange` 5 ms later (`RETRY`) | result, 243 items | 87–237 ms |
| `semanticTokens/full`, then `$/cancelRequest` 5 ms later | `{"code": -32800, "message": "canceled by client"}` | **5–7 ms** |
| `semanticTokens/full` / `documentSymbol` / `workspace/symbol` + `didChange` (`RETRY`) | result | about as long as alone |

The inlay-hint request died 1–15 ms after the edit arrived. That gap is how quickly the worker
reached its next salsa call and unwound.

A side effect shows in the log: a run with ~30 edits logged **79–81 `new_revision`** lines.
rust-analyzer cancels by doing a *synthetic write* (`ide/src/lib.rs:209-224`):
`self.db.synthetic_write(Durability::LOW)`, with the comment "`trigger_cancellation` is
currently bugged wrt to cancellation" (with fixpoint cycles). Garbage collection does the same.
So one keystroke can cost more than one revision.

## 7. The main loop: how a keystroke becomes diagnostics

`main_loop.rs` runs one thread that owns `GlobalState` (the VFS, the salsa `AnalysisHost`, the
diagnostics collection, and the request queue). It never computes semantics itself.
`next_event` (`main_loop.rs:274-313`) is a crossbeam `select!` over channels: LSP messages,
`task_pool` results, the VFS loader, `cargo check` (flycheck), test results, and project
discovery. `handle_event` (`:315`) then does the following:

1. Handle the event. A `didChange` only updates `mem_docs` and the VFS. Several events of the
   same kind that arrive within 50 ms are batched into one loop turn (`:346`, "Coalesce
   multiple task events into one loop turn").
2. `process_changes()` (`:509`, `global_state.rs:338`): take the VFS change log, start
   `trigger_cancellation` on a separate `cancellation_pool` thread "allowing us to do meaningful
   work while waiting" (`global_state.rs:355-358`), normalize line endings, then
   `analysis_host.apply_change(change)` (`:447`). That sets the salsa inputs, with the
   durabilities from section 4, and the revision bumps.
3. If the server is quiescent and something changed, `update_diagnostics()` (`:668`) spawns
   tasks on the pool with `ThreadIntent::LatencySensitive` ("Diagnostics are triggered by the
   user typing"). Each task sends **syntax** diagnostics first, then **semantic** ones, as two
   `Task::Diagnostics` messages.
4. When the server is idle and the revision changed, it runs garbage collection (`:579-588`).
5. Changed diagnostics are sent with `publishDiagnostics` (`:594-605`).

Requests go to `on_request` (`:1324`), where each LSP method is assigned a thread. Methods that
mutate state run `on_sync_mut` on the main thread. Cheap syntax-only ones (`onEnter`,
`matchingBrace`, `selectionRange`) run `on_sync` on the main thread "to reduce latency".
Formatting has its own `fmt_pool` thread, "as the editor might wait on it". Semantic requests go
to `task_pool` with a snapshot. The pools are sized in `global_state.rs:239-249`:
`main_loop_num_threads()` (= physical cores) for `task_pool`, 1 for `fmt_pool`, 1 for
`cancellation_pool`.

Threads I counted in `/proc/<pid>/task` after startup: **15**. By name: `ra` (main), `LspServer`,
`LspServerReader`, `LspServerWriter`, `LspMessageDropp`, `VfsLoader`, `notify-rs inoti`,
`Flycheck0`, `RayonWorker0`, `Worker0` ×3 (my reading: the three pools, 1 thread each on this 1-CPU machine),
and three "dropper" threads: `ParseNodeDroppe`, `SpanMapDropper`, `AstIdMapDropper`. The droppers
exist so that freeing big old syntax trees doesn't add latency to the request that replaced them.
That last point is my inference from the names. I didn't read their code.

```mermaid
sequenceDiagram
    participant E as Editor
    participant M as Main loop thread
    participant X as cancellation_pool
    participant W as Worker (task_pool)
    participant D as salsa db
    W->>D: inlayHint running on snapshot (revision R)
    E->>M: didChange gen.rs (range, new text)
    M->>M: apply edit to mem_docs, VFS set_file_contents
    M->>X: trigger_cancellation (synthetic write)
    X->>D: set cancellation flag, wait for snapshots
    D-->>W: next fetch unwinds with Cancelled
    W-->>M: Task::Response error -32801 (NO_RETRY) or Task::Retry
    X-->>M: exclusive access, revision R+1
    M->>D: apply_change: file_text(gen.rs) = new text
    M->>W: update_diagnostics, LatencySensitive, new snapshot
    W->>D: parse, item_tree (equal, backdated), body, infer(f150)
    W-->>M: Task::Diagnostics Syntax, then Semantic
    M->>M: compare with previous set
    M-->>E: publishDiagnostics, only if changed (about 50 ms)
```

### Memory, and the two status commands

- `rust-analyzer/analyzerStatus` answered in 1–7 ms. In this version it reports the workspaces
  and the crate data (`ide/src/status.rs`). I expected per-query counts, and they are not
  there: the function only formats the crate info. For query counts I used the salsa log
  instead.
- `rust-analyzer/memoryUsage` returned an error in the release binary:
  `-32603 "Memory profiling is not enabled for this build of rust-analyzer. To build
  rust-analyzer with profiling support, pass --features dhat ..."`
  (`handlers/request.rs:129-139`).

RSS is the useful number: **546–590 MB** at first diagnostics, **557–628 MB** peak per LSP run,
and **868–870 MB** max RSS for batch `analysis-stats` (it type-checks every body). Without the
sysroot the batch run needs **36 MB**. The LRUs bound parse trees and bodies, but item trees,
DefMaps and signatures for all of std stay resident.

## Things that make rust-analyzer (and salsa) special

- **Queries all the way down.** There is no "compile phase". Every fact (a parse, an item tree,
  a crate's name resolution, one function's types) is a memoized function of the inputs, with
  its dependencies recorded automatically. The first run executed ~136,000 queries. An edit
  re-executed 30–1,217 of them, and only 0–4 type inferences.
- **Early cutoff by design of the keys.** The ItemTree firewall, per-function bodies, and
  signature-only dependencies between functions mean that most edits stop at the first equal
  result. Measured: whitespace in a body caused zero inference. A body edit re-inferred 1
  function. A signature edit re-inferred exactly the function and its 2 callers.
- **Durability for libraries.** std is HIGH durability, so its memos (most of the ~136,000)
  are revalidated with one integer compare per memo, not a graph walk.
- **Lossless, shared syntax trees.** rowan's green nodes are immutable and position-free, so
  versions share subtrees. Any text gives a full tree with `ERROR` nodes, which is what an editor
  needs mid-keystroke.
- **Cancellation by unwinding.** A pending write sets a flag. Readers unwind at their next query
  call and either retry on the new revision or answer `ContentModified`. Measured: a stale
  inlay-hint request ended 1–15 ms after the edit arrived.
- **Push only on change.** Diagnostics equal to the previous set are not sent. A real change
  reached the client in ~50 ms on a 1-CPU machine.
- **Same database, two front ends.** `analysis-stats` and the LSP server share all of it. The
  batch mode is just "call every query once".

Related notes: incremental *parsing* in tree-sitter ([20-ripgrep-tree-sitter.md](20-ripgrep-tree-sitter.md)),
rustc's own pipeline ([13-compilers-llvm-rust.md](13-compilers-llvm-rust.md)), and build-level
incremental computation and caching ([47-bazel-nx.md](47-bazel-nx.md)). Bazel and Nx key cached
actions by input hashes. salsa keys memos by query and verifies them by revision numbers, then
gets early cutoff by comparing values.

## Where to start reading

1. `docs/book/src/contributing/architecture.md` and `syntax.md` (green/red trees, the parser's
   event design).
2. `crates/rust-analyzer/src/main_loop.rs`: `next_event` (`:274`), `handle_event` (`:315`),
   `update_diagnostics` (`:668`), `on_request` (`:1324`, the table of thread assignments). Then
   `global_state.rs`: `process_changes` (`:338`), `snapshot` (`:572`).
3. `crates/rust-analyzer/src/handlers/dispatch.rs:236-310` (cancellation → retry or
   `ContentModified`), and `lib/lsp-server/src/req_queue.rs` (`$/cancelRequest`).
4. `crates/base-db/src/lib.rs` (the inputs), `change.rs:93-99` (durabilities),
   `editioned_file_id.rs:22` (the `parse` query).
5. `crates/hir-def/src/item_tree.rs` (top comment: the firewall), `nameres.rs` (DefMap),
   `crates/hir-ty/src/infer.rs:1089` (`InferenceResult::for_body`).
6. salsa: `src/function/fetch.rs` (`fetch`, `fetch_hot`, `fetch_cold`),
   `function/maybe_changed_after.rs` (`shallow_verify_memo` `:347`, `deep_verify_memo` `:463`,
   `deep_verify_edges` `:578`), `function/backdate.rs`, `durability.rs`, `storage.rs:160`
   (`cancel_others`), `function/eviction/lru.rs`.
7. Try it:
   ```bash
   curl -sL https://github.com/rust-lang/rust-analyzer/releases/latest/download/rust-analyzer-x86_64-unknown-linux-gnu.gz | gunzip > ra && chmod +x ra
   rustup component add rust-src
   echo 'fn f(a: u32 { let x = ; }' | ./ra parse          # lossless tree with ERROR nodes
   ./ra analysis-stats .                                  # batch: every body, timings and memory
   ./ra analysis-stats --no-sysroot .                     # how much of that is std
   RA_LOG=salsa=info ./ra --log-file ra.log               # then drive it from an editor; grep "executing query"
   ```

---

[← 47. Build caching](47-bazel-nx.md) · [Index](README.md) · [49. Doom and Quake →](49-doom-quake.md)

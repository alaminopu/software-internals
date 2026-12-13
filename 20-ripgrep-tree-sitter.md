# Developer tools: ripgrep and tree-sitter

Source read: `BurntSushi/ripgrep` at `91f5d22` (2026-10-27; `crates/ignore`, `crates/searcher`,
`crates/regex`, `crates/core`), `rust-lang/regex` at `94ac45b` (2026-10-28; `regex-automata/src`:
`meta/strategy.rs`, `meta/wrappers.rs`, `hybrid/`, `nfa/thompson/`, `util/prefilter/`), and
`tree-sitter/tree-sitter` at `9632b56` (2026-11-02; `lib/src/parser.c`, `subtree.c`,
`get_changed_ranges.c`, `query.c`, `language.h`, plus `crates/generate/src/build_tables/`).
Experiments: **ripgrep 14.1.0** (already in the VM at `/usr/local/bin/rg`, built without the
`simd-accel` feature but with runtime SSE2/SSSE3/AVX2 detection) and **ripgrep 13.0.0** from
Debian apt (`/usr/bin/rg`), against **GNU grep 3.8** in the `C.UTF-8` locale; `strace`. For
tree-sitter: **py-tree-sitter 0.26.0**, **tree-sitter-c 0.24.2**, **tree-sitter-python 0.25.0**
from pip in a throwaway venv (all grammars ABI 15). The VM has **1 CPU** shared with other jobs,
so I report the median of 7–9 runs after a warm-up run, and I report CPU time (user+sys) next
to wall time. The files were in the page cache for every run, so these numbers measure CPU work,
not disk I/O.

The search corpus is 9 checkouts already in the workspace (`v8 go-src duckdb kafka gvisor envoy
linux llvm-project rust`): **7,995 files, 117 MB** as counted by `rg --stats --no-ignore`. I also
concatenated the C, C++, Go, Java, Rust, Python and JS files into one **98.7 MB, 2.68 M-line**
file (`big.txt`) for single-file tests.

## What it is

Both tools solve a "read a lot of source code quickly" problem, from opposite ends.

**ripgrep (`rg`)** is a `grep -r` replacement. You give it a pattern and a directory. It walks the
tree, skips what your `.gitignore` says to skip, and prints every matching line. It is fast for
three reasons that stack:

1. **Do less I/O.** By default it skips ignored files, hidden files and binary files. In a
   project with a `target/` or `node_modules/`, that is usually most of the bytes.
2. **Scan bytes with SIMD, not with a regex engine.** Most patterns contain a literal string
   that every match must include. ripgrep (through the `regex` crate) finds that literal with
   vectorized `memchr`/`memmem`/Teddy routines and only runs the real regex on the few lines
   where the literal appears.
3. **When the regex engine must run, use a DFA.** A *lazy* DFA does one table lookup per input
   byte. It builds its states during the search and caches them.

Analogy: looking for the word "Moriarty" in a library. grep reads every page of every book. ripgrep
first skips the shelves the librarian marked as junk. Then it flips through each book looking only
for capital "M"s, and reads a sentence closely only when it finds one.

**tree-sitter** is a parser generator and an incremental parsing library. Editors (Neovim, Helix,
Zed, GitHub's code view) use it to get a real syntax tree for highlighting, folding, code
navigation and structural search. The hard requirement is that the tree must update **on every
keystroke** and must still be usable while the code is half-typed and broken. So it:

- generates a table-driven **LR(1) parser** from a JavaScript grammar file and lets that parser
  fork (**GLR**) where the grammar is ambiguous;
- **recovers from syntax errors** by choosing the cheapest repair (skip tokens, or insert a
  `MISSING` token) instead of stopping at the first error;
- **re-parses incrementally**: after an edit it reuses every old subtree that the edit could not
  have changed, so typing one character in a 15,000-line file costs a few milliseconds;
- offers a **query language** (S-expressions with captures) to pull patterns out of the tree.

```mermaid
flowchart TD
    subgraph RG["ripgrep: grep a directory tree"]
        direction TB
        a["rg PATTERN dir"] --> w["ignore crate: parallel walker<br/>applies .gitignore, .ignore, hidden, binary rules"]
        w --> s["grep-searcher: one file at a time<br/>read into a 64 KiB roll buffer, or mmap"]
        s --> m["grep-regex matcher<br/>prefilter finds candidate lines"]
        m --> e["regex-automata meta engine<br/>lazy DFA, full DFA or PikeVM confirms"]
        e --> p["printer: path, line number, match"]
    end
    subgraph TS["tree-sitter: keep a syntax tree up to date"]
        direction TB
        g["grammar.js"] --> gen["tree-sitter generate<br/>LR(1) parse table and lexer in parser.c"]
        gen --> rt["runtime parser, GLR stack"]
        ed["editor keystroke"] --> te["tree.edit: shift byte offsets,<br/>mark the edited path as changed"]
        te --> rt
        rt --> nt["new tree, reusing unchanged subtrees"]
        nt --> cr["changed_ranges: what to re-highlight"]
        nt --> q["queries: captures for highlights, tags, folds"]
    end
```

## 1. ripgrep: literal extraction and SIMD prefilters

**The idea.** A regex such as `[a-z_]+_lock\(` can only match where the bytes `_lock(` appear.
Searching for a fixed string is a job for SIMD: load 16 or 32 bytes at once, compare them all
with the first byte of the needle in a single instruction, and only look closer at the positions
that hit. That is much faster than stepping a regex automaton one byte at a time. So the regex
engine first extracts literals from the pattern and builds a **prefilter** from them. The
prefilter jumps to candidate positions, and a real regex engine checks each one.

Evidence from the source:

- The prefilter module explains the trade-off at the top (`regex-automata/src/util/prefilter/mod.rs:6`):
  "A prefilter can be created by building ... to very quickly find candidate locations in a
  haystack where a regex _could_ match." It also warns that "if a prefilter has a high false
  positive rate ... a prefilter can overall make a regex search slower" (`:12`–`:18`).
- The prefilter **choice ladder** is `Choice::new` (`util/prefilter/mod.rs:584`). It tries, in
  order: `Memchr` (one 1-byte needle), `Memchr2`, `Memchr3`, `Memmem` (one longer needle),
  `Teddy` (a small set of needles), `ByteSet`, and `AhoCorasick` (`:606`–`:633`).
- Each prefilter reports whether it believes it is **fast**. `memchr`/`memmem` always say yes
  (`util/prefilter/memchr.rs:64`, `memmem.rs:89`). `ByteSet` always says no (`byteset.rs:59`).
  Teddy says yes only if its shortest literal is at least 3 bytes: `self.minimum_len >= 3`
  (`util/prefilter/teddy.rs:161`), because 1- or 2-byte literals give too many false positives.
- **Teddy** is the SIMD multi-literal search from Intel's Hyperscan, implemented in the
  `aho-corasick` crate's `packed` module (`teddy.rs:66` builds `aho_corasick::packed`). I did not
  clone that crate. Per its documentation, Teddy uses the low and high nibbles of the first 1–3
  bytes of each input position as indexes into small lookup tables (`pshufb`), which gives a
  bitmask of which "buckets" of literals might start there. A full comparison runs only for
  those buckets. That lets it check up to 64 literals at roughly memchr speed.
- The meta regex tries to **skip the regex engine entirely**. If the extracted prefixes are exact
  and cover the whole regex, then `Pre::from_prefixes` returns a strategy that is just the
  prefilter (`meta/strategy.rs:118`–`:124`, "the regex can be broken down to a literal search,
  avoiding the regex engine entirely"). A big alternation of plain literals goes straight to
  Aho-Corasick (`:138`–`:144`).
- If a regex has no good prefix but has a good **suffix**, `ReverseSuffix` (`:1127`) searches
  for the suffix literal and then runs a DFA *backwards* from it to find where the match starts
  (`try_search_half_start`, `:1240`). It only does this when the suffix prefilter is fast
  (`:1221`). `ReverseInner` (`:1526`) does the same for a literal in the middle.

ripgrep adds one more layer on top, because it searches **lines**, not whole files. In
`crates/regex/src/literal.rs:11` the comment says: "we can pluck literals out of the regex,
search for them, find the bounds of the line in which that literal occurs and then run the
original regex on only that line." It skips this when the regex engine already says it is
accelerated (`literal.rs:75`). It also gives up on literal sets that look slow
("throwing away inner literals because they might be slow").

The searcher core uses this in `find_by_line_fast` (`crates/searcher/src/searcher/core.rs:476`).
It asks the matcher for a candidate line (`find_candidate_line`, `crates/regex/src/matcher.rs:491`).
The matcher returns either `Confirmed(i)`, meaning a real match, or `Candidate(i)`, meaning "a
literal hit somewhere here". The searcher finds the line around that offset with
`lines::locate` (`lines.rs:135`). For a candidate, it runs the full regex on that one line
(`core.rs:505`–`:514`).

```mermaid
flowchart TD
    re["pattern from the command line"] --> hir["parse to HIR<br/>regex-syntax"]
    hir --> pre{"exact prefix literals<br/>cover the whole regex?"}
    pre -- "yes" --> lit["Pre strategy: prefilter only<br/>no regex engine at all"]
    pre -- "no" --> alt{"big alternation<br/>of plain literals?"}
    alt -- "yes" --> ac["Aho-Corasick only"]
    alt -- "no" --> core["Core: build NFA, then<br/>full DFA or lazy DFA, OnePass,<br/>backtracker, PikeVM"]
    core --> ra{"anchored at end with $ ?"}
    ra -- "yes" --> rav["ReverseAnchored"]
    ra -- "no" --> rs{"fast prefix prefilter exists?<br/>if not: fast suffix literal?"}
    rs -- "fast suffix" --> rsv["ReverseSuffix<br/>memmem suffix, then reverse DFA"]
    rs -- "no" --> ri{"fast inner literal?"}
    ri -- "yes" --> riv["ReverseInner"]
    ri -- "no" --> plain["Core with optional prefilter"]
```

The ladder above is `meta/strategy.rs:81`–`:191`. Each optimization returns `Err(core)` when
it does not apply, which passes the engines on to the next check.

**Experiment: what rg chose.** `rg --trace` prints ripgrep's own decisions, but not the debug
messages inside `regex-automata`. I infer that the Debian/prebuilt binary is built without that
crate's `logging` feature. Trimmed output:

```
$ rg --trace -c 'kMaxSafeInteger' big.txt
DEBUG|grep_regex::config|crates/regex/src/config.rs:175: assembling HIR from 1 fixed string literals
TRACE|grep_regex::literal|crates/regex/src/literal.rs:75: skipping inner literal extraction, existing regex is believed to already be accelerated
TRACE|grep_searcher::searcher|crates/searcher/src/searcher/mod.rs:671: Some("big.txt"): searching via memory map
TRACE|grep_searcher::searcher::core|crates/searcher/src/searcher/core.rs:65: searcher core: will use fast line searcher

$ rg --trace -c '[a-z_]+_lock\(' big.txt
TRACE|grep_regex::matcher|...: final regex: "(?:[_a-z]+(?:_lock\\())"
TRACE|grep_regex::literal|...: skipping inner literal extraction, existing regex is believed to already be accelerated

$ rg --trace -c '[A-Z]{3}[0-9]{3}' big.txt
TRACE|grep_regex::literal|...: extracted inner literals: Seq[I("0"), I("1"), ..., I("9")]
TRACE|grep_regex::literal|...: throwing away inner literals because they might be slow
```

So the literal and the "required literal" patterns are both accelerated inside the regex
engine. For `[a-z_]+_lock\(` the prefix is a character class with 27 members, so there is no
prefix literal. By the code above, "accelerated" must then mean `ReverseSuffix` with a memmem
search for `_lock(` (inferred: the binary does not log the strategy name). The third pattern has
no useful literal. The best candidates are the ten digits, which would hit on almost every line,
so ripgrep drops them and the lazy DFA has to look at every byte.

**Experiment: rg vs grep.** CPU time (user+sys), median of 7 runs, all files in the page cache.
"rg" is 14.1.0. "DIR" means `rg --no-ignore PAT <9 dirs>` against
`grep -r --exclude-dir=.git PAT <9 dirs>`, so both read the same 7,995 files.

| pattern | kind | rg 14.1 file | rg 13.0 file | grep file | rg DIR | grep DIR |
|---|---|---|---|---|---|---|
| `kMaxSafeInteger` | literal | 22 ms | 24 ms | 52 ms | 58 ms | 94 ms |
| `-i kmaxsafeinteger` | case-insensitive literal | 49 ms | 35 ms | 80 ms | 63 ms | 138 ms |
| `[a-z_]+_lock\(` | regex with a required literal | 17 ms | 17 ms | 57 ms | 55 ms | 101 ms |
| `[A-Z]{3}[0-9]{3}` | no usable literal, ASCII | 158 ms | 159 ms | 119 ms | 226 ms | 210 ms |
| `\w{3}[0-9]{3}` | no literal, Unicode `\w` | 165 ms | 170 ms | 158 ms | 243 ms | 320 ms |
| `spin_lock_irqsave\|kMaxSafeInteger\|EXPORT_SYMBOL_GPL\|DuckDBException` | 4 literals | 54 ms | – | 143 ms | – | – |

Match counts agreed between rg and grep (45 lines for the literal in `big.txt`, 1,023 for
`_lock(`, 294 for the 4-literal alternation). In DIR mode grep counted 4,310 lines for
`[A-Z]{3}[0-9]{3}` and rg 4,233. My inference is that grep also counts matches inside the 5
binary files it reported as "binary file matches", while rg stops searching a file when it sees
a NUL byte.

```mermaid
xychart-beta
    title "CPU ms to search one 98.7 MB file (median of 7)"
    x-axis ["literal rg", "literal grep", "req-lit rg", "req-lit grep", "4 literals rg", "4 literals grep", "no-lit rg", "no-lit grep"]
    y-axis "CPU milliseconds" 0 --> 170
    bar [22, 52, 17, 57, 54, 143, 158, 119]
```

What this shows:

- When there is a literal, rg is **2.4–3.4× faster than grep** on the same bytes. The single
  file is 98.7 MB in 22 ms, about 4.5 GB/s of CPU throughput. The regex with a required literal
  (17 ms) is no slower than the plain literal, which is the prefilter at work.
- When there is **no literal**, the picture flips. GNU grep's DFA was 25% faster than rg's lazy
  DFA on `[A-Z]{3}[0-9]{3}` (119 vs 158 ms). The speed of ripgrep comes from avoiding the regex
  engine, not from the regex engine itself being faster than grep's. This does not match the
  common belief that "rg is always faster".
- The DIR column adds roughly 35–70 ms of per-file overhead for 7,995 files (open, read, close,
  binary detection) on top of the scan.
- The one regression: case-insensitive literals got slower from 13.0 to 14.1 (35 → 49 ms). I did
  not find why. With `-i`, the HIR becomes `[KkK][Mm]...[Ssſ]...` (from `--trace`; note the
  Kelvin sign `K` and long s `ſ` from Unicode case folding), and both versions turn that into a
  set of literals. Unverified guess: the two versions pick different prefilters for that set.

## 2. regex-automata: lazy DFA versus PikeVM

**The idea.** A regex compiles to an **NFA** (Thompson construction): a graph where several states
can be active at once. You can run an NFA directly. The **PikeVM** keeps a set of active
threads and moves all of them forward one byte at a time. That handles everything, including
capture groups, but each byte costs work proportional to the number of active states. A **DFA**
merges each *set* of NFA states into one state ahead of time, so each byte is one table lookup.
The catch is that the number of DFA states can grow exponentially. Unicode classes like `\w`
are the classic cause.

The **lazy (hybrid) DFA** gets the best of both. It starts with an empty transition table, and
the first time it needs `state × byte → next`, it computes it from the NFA (subset construction
for one step) and caches it. Real text only visits a small part of the full DFA. If the cache
fills up, it is cleared and rebuilt. If that happens too often, the lazy DFA **gives up** and the
meta engine falls back to an NFA engine.

Evidence from the source:

- The hybrid module doc (`hybrid/mod.rs:1`): "The key feature of a lazy DFA is that it builds
  itself incrementally during search, and never uses more than a configured capacity of memory."
- The meta engine builds all its engines in `Core::new` (`meta/strategy.rs:465`): the Thompson
  NFA, a PikeVM, a bounded backtracker, a one-pass DFA, and then a full DFA if it is small
  enough. Otherwise it builds a lazy DFA ("skipping lazy DFA because we have a full DFA",
  `:532`). Both DFAs need a **reverse NFA** too, because a forward DFA finds only the *end* of a
  match. The start comes from a second scan backwards (`:508`–`:524`).
- Search order: `try_search_mayfail` uses the full DFA, then the lazy DFA (`:557`–`:565`). If they
  are absent or fail, `search_nofail` uses OnePass, then the BoundedBacktracker, then the PikeVM
  (`:578`–`:595`).
- Give-up rule: the meta wrapper configures the lazy DFA with
  `.minimum_cache_clear_count(Some(3)).minimum_bytes_per_state(Some(10))`
  (`meta/wrappers.rs:586`–`:587`). After 3 cache clears, if the DFA is producing fewer than 10
  bytes of search progress per new state, it returns `MatchError::gave_up`
  (`hybrid/dfa.rs:2360`, `try_clear_cache`).
- ripgrep's sizes (`crates/regex/src/config.rs:253`–`:256`): full DFA at most 1 MiB and
  `dfa_state_limit(Some(1_000))` (the regex crate's defaults are smaller: 30 states,
  `meta/regex.rs:3273`), and the lazy-DFA cache is set by `--dfa-size-limit`, default
  `1000 * (1 << 20)` (`config.rs:59`). The regex crate's own default cache is 2 MiB
  (`meta/regex.rs:3239`).

```mermaid
flowchart TD
    b["next input byte"] --> hit{"transition for<br/>current state and byte<br/>already in the cache?"}
    hit -- "yes" --> step["one table lookup<br/>move to next state"]
    step --> b
    hit -- "no" --> comp["compute it from the NFA:<br/>one subset-construction step,<br/>store the new state"]
    comp --> full{"cache over capacity?"}
    full -- "no" --> step
    full -- "yes" --> clr{"3 or more clears and<br/>under 10 bytes searched<br/>per state built?"}
    clr -- "no" --> wipe["clear the cache, keep going"]
    wipe --> step
    clr -- "yes" --> gu["MatchError::gave_up"]
    gu --> pv["meta engine retries this search<br/>with the backtracker or PikeVM"]
```

**Experiment: starve the lazy DFA.** `rg --dfa-size-limit` sets the lazy-DFA cache size. On
`big.txt`, 5 runs each, median wall time:

| pattern | default (1000 MiB) | 1M | 10K | 1K |
|---|---|---|---|---|
| `\w{3}\d{3}` (Unicode `\w`, `\d`) | 355 ms | 347 ms | **12,125 ms** | **8,830 ms** |
| `[A-Z]{3}[0-9]{3}` (ASCII) | 329 ms | – | – | 335 ms |

With a 10 KB cache the Unicode pattern got **34× slower**. That is the cost of falling back to
the NFA engines. The ASCII pattern did not change at all. My reading of the code: the ASCII
pattern fits in a *full* DFA (under ripgrep's fixed 1 MiB / 1,000-state limits), so the lazy
DFA is never built and its cache size does not matter. The Unicode `\w` makes the DFA too big
for that, so the lazy DFA does the work. Why 10K was slower than 1K is a guess: at 1K the lazy
DFA probably cannot be built at all, so the PikeVM runs from the start, while at 10K it keeps
building states, clearing the cache and giving up, over and over. Also note that this run had a
lot of noise: the default `\w{3}\d{3}` here was 355 ms against 165 ms CPU in the earlier table,
because other jobs were running.

## 3. The parallel directory walker and gitignore filtering

**The idea.** For a typical code search, most of the time goes into the per-file cost: open,
read, check whether it is binary, close. The walk is parallel: N worker threads each take a
directory, list it, apply the ignore rules to every entry, search files directly, and push
sub-directories as new work. Ignore rules are **inherited**: each directory has a matcher with a
pointer to its parent's matcher, so a `.gitignore` is compiled once and shared by every
directory below it.

Evidence from the source (`crates/ignore/src/walk.rs`, `dir.rs`):

- Work-stealing stacks: each thread owns a `crossbeam_deque` worker deque, created with
  `Deque::new_lifo` so each thread goes **depth-first**. The comment says why: "a breadth first
  traversal on wide directories with a lot of gitignores is disastrous (for example, searching
  a directory tree containing all of crates.io)" (`walk.rs:1662`–`:1668`). This keeps the number
  of live ignore matchers small.
- `pop` takes local work first and otherwise steals: `self.deque.pop().or_else(|| self.steal())`
  (`walk.rs:1697`). `steal` tries the other threads in order `index+1 ...` and wraps around, "for
  fairness", using `steal_batch_and_pop` (`:1702`–`:1714`).
- Termination: a thread with no work decrements an atomic `active_workers`. If it hits 0,
  "every worker's local deque must be simultaneously empty, meaning there is no more work left
  at all" (`walk.rs:1964`–`:1971`), and the thread sends `Quit`. Otherwise it sleeps 1 ms and
  polls again (`:1985`–`:1987`).
- Per-entry filtering: `should_skip_entry` (`walk.rs:2085`) logs
  `"ignoring {}: {:?}"` with the rule that matched. Precedence is in `Ignore::matched`
  (`dir.rs:530`): overrides (`-g`) first, then ignore files, then file types, then hidden files.
- Inheritance: `IgnoreInner` has `parent: Option<Arc<IgnoreInner>>` (`dir.rs:133`) and a shared
  cache `compiled: Arc<RwLock<HashMap<OsString, Weak<IgnoreInner>>>>` (`dir.rs:122`). That cache
  "avoids needing to rebuild glob sets for parent directories".
- Each gitignore compiles into one `GlobSet` (`gitignore.rs:82`). A `GlobSet` sorts globs into
  cheap strategies before falling back to regex: `Literal`, `BasenameLiteral`, `Extension`,
  `Prefix`, `Suffix`, `RequiredExtension`, `Regex` (`crates/globset/src/lib.rs:675`–`:682`). So
  `*.log` is a hash lookup on the extension, not a regex.
- Thread count: `available_parallelism().min(12)`, but forced to 1 for `--sort` or a single file
  (`crates/core/flags/hiargs.rs:168`–`:174`). With 1 thread, `main.rs:87` runs the plain
  sequential `search` instead of `search_parallel`.

```mermaid
flowchart TD
    root["root path pushed onto thread 0's stack"] --> pop["worker: pop own stack, LIFO<br/>depth-first"]
    pop -- "empty" --> steal["steal a batch from thread i+1, i+2, ...<br/>crossbeam_deque"]
    steal -- "nothing anywhere" --> dec["active_workers -= 1<br/>if 0: send Quit to everyone<br/>else sleep 1 ms and retry"]
    steal -- "got work" --> one
    pop -- "got work" --> one{"entry is a directory?"}
    one -- "no, a file" --> vis["visitor: search the file<br/>with this thread's searcher and printer"]
    one -- "yes" --> rd["read_dir, then build child Ignore:<br/>parent matcher plus this dir's<br/>.gitignore, .ignore, .rgignore"]
    rd --> filt["for each child: should_skip_entry?<br/>overrides, ignore globs, types, hidden"]
    filt -- "kept" --> push["push child onto own stack"]
    filt -- "ignored" --> drop["drop, never opened"]
    push --> pop
    vis --> pop
```

**Experiment: gitignore skipping.** I made a fake project in `/tmp`: `src/` with a copy of the
kernel's `kernel/` directory (5.4 MB), `target/debug/` with a copy of V8's `src/` (46 MB),
`node_modules/fake/` with DuckDB's `src/` (16 MB), 200 `app*.log` files containing the search
string, and a `.gitignore` of `target/`, `node_modules/`, `*.log`, inside a `git init` repo.

| command | files |
|---|---|
| `find . -path ./.git -prune -o -type f` | 3,631 |
| `rg --files` (default) | **150** |
| `rg --files --no-ignore` | 3,628 |
| `rg --files -uu` (also hidden, so it includes `.git/`) | 3,649 |

Searching for `kMaxSafeInteger` (which appears in the V8 copy and in the 200 logs):

| command | files searched | bytes searched | CPU (median of 9) | matching files |
|---|---|---|---|---|
| `rg` | 150 | 5.3 MB | 6 ms | 0 |
| `rg --no-ignore` | 3,628 | – | 30 ms | 219 |
| `grep -r --exclude-dir=.git` | – | – | 47 ms | – |

`--debug` shows each skip and the exact rule:

```
DEBUG|ignore::walk|crates/ignore/src/walk.rs:1799: ignoring ./app56.log: Ignore(IgnoreMatch(Gitignore(Glob {
  from: Some("./.gitignore"), original: "*.log", actual: "**/*.log", is_whitelist: false, is_only_dir: false })))
```

Note `actual: "**/*.log"`: a gitignore pattern with no slash matches at any depth, so the
crate rewrites it to `**/`. In this layout, the gitignore made rg **5× cheaper than
`--no-ignore`** and **8× cheaper than grep**, mostly because it read 5 MB instead of about 67 MB.
It also gave a different answer: 0 matches, because the only matches were in ignored files.
That is the trade-off ripgrep makes on purpose.

In the real workspace, the 9 checkouts have almost nothing ignored (8,056 files with `find`,
8,006 with `rg --files`). For the whole the workspace directory the counts were 29,635 files by
default against 51,257 with `--no-ignore --hidden`.

**Experiment: threads on 1 CPU.** `rg -jN --no-ignore kMaxSafeInteger <9 dirs>`, 9 runs each:

| threads | wall median | CPU median |
|---|---|---|
| `-j1` | 67 ms | 63 ms |
| `-j2` | 75 ms | 63 ms |
| `-j4` | 70 ms | 65 ms |
| `-j8` | 75 ms | 65 ms |
| default | 68 ms | 63 ms |

`rg --debug` printed `using 1 thread(s)` for the default, because `available_parallelism()` is 1
here. Extra threads cost almost nothing (the CPU time stayed flat) and gained nothing, as
expected with one core. The no-literal pattern was also the same with `-j4` and `-j1` (232 vs
246 ms CPU). The parallel walker only pays off on multi-core machines. I could not measure that
here.

## 4. mmap versus read

**The idea.** There are two ways to get file bytes into memory. `read()` copies them from the
page cache into a buffer that ripgrep owns. `mmap()` maps the page cache pages into the address
space, so there is no copy. But setting up and tearing down a mapping costs a few system calls
plus page-table work and TLB flushes. For many small files that overhead is larger than the copy
it saves. ripgrep therefore uses a simple heuristic.

Evidence from the source:

- The rule is in `crates/core/flags/hiargs.rs:234`–`:245`: in `MmapMode::Auto`, use mmap only
  if `paths.paths.len() <= 10 && paths.paths.iter().all(|p| p.is_file())`, that is, "If we're
  only searching a few paths and all of them are files, then memory maps are probably faster."
  A directory search therefore never uses mmap by default.
- macOS never uses mmap: `if cfg!(target_os = "macos") { ... return None; }`
  (`crates/searcher/src/searcher/mmap.rs:73`–`:78`, "I guess memory maps on macOS aren't great").
- Constructing the choice is `unsafe` (`mmap.rs:49`) because if another process truncates the
  file during the search, the process gets `SIGBUS`. The comment in `hiargs.rs:223` accepts that
  risk: "the worst thing that can happen is a SIGBUS ... which will cause ripgrep to abort".
- With mmap the whole file is one slice ("slice reader: searching via slice-by-line strategy",
  `searcher/mod.rs:792`). Without it, the "roll buffer" (`mod.rs:762`) reads 64 KiB at a time:
  `DEFAULT_BUFFER_CAPACITY: usize = 64 * (1 << 10)` (`line_buffer.rs:6`), keeps the incomplete
  last line, and slides it to the front before the next `read`.

**Experiment.** One 98.7 MB file, `kMaxSafeInteger`, 9 runs each (two rounds; first round had a
noisy outlier):

| mode | wall median | CPU median | syscalls (`strace -f -c`) |
|---|---|---|---|
| default (mmap, since it is 1 file) | 20–23 ms | 19–22 ms | 4 `read`, 10 `mmap`, 6 `munmap` |
| `--no-mmap` | 23–24 ms | 21–23 ms | **1,513 `read`** |
| 9 dirs, default (read) | 61 ms | 56 ms | – |
| 9 dirs, `--mmap` forced | 86 ms | 79 ms | – |

1,513 reads is the file size divided by 64 KiB (98.7 MB / 65,536 B ≈ 1,506), plus a few. For one
big file, mmap saved about 10% CPU. For 7,995 small files, forcing mmap cost **41% more CPU**
(79 vs 56 ms). Both directions match the heuristic. The kernel side was invisible here because
the files were already cached.

`rg --trace` on the `linux` directory shows the directory path: all 387 files went
"searching using generic reader" → "generic reader: searching via roll buffer strategy".

## 5. tree-sitter: generated LR(1) tables and a GLR runtime

**The idea.** You write a grammar in `grammar.js`. `tree-sitter generate` turns it into a C file
with an **LR(1) parse table**: for each parser state and each next token (the "lookahead"), the
table says what to do. The actions are **shift** (push the token and go to state S), **reduce**
(pop N nodes and wrap them in a parent node for rule R), **accept**, or **recover**. LR parsing
is linear time and needs no backtracking. Real languages have constructs that one token of
lookahead cannot decide. Grammar authors can declare those conflicts as expected. Then the table
cell keeps **several actions**, and at runtime the parser **forks its stack** and runs both
alternatives side by side until one dies or they merge. That is **GLR** (generalized LR).

Evidence from the source:

- Generator conflict handling (`crates/generate/src/build_tables/build_parse_table.rs:937`):
  "For any symbol with multiple actions, perform conflict resolution. This will either choose
  one action over the others using precedence or associativity, keep multiple actions if this
  conflict has been whitelisted in the grammar, fail, terminating the parser generation
  process." The whitelist is `syntax_grammar.expected_conflicts` (`:558`). After that,
  `minimize_parse_table` (`minimize_parse_table.rs:98`) merges compatible states.
- Table layout (`crates/generate/src/render.rs:346`–`:353`, `lib/src/language.h:83`): states with
  many actions go into a dense `ts_parse_table[LARGE_STATE_COUNT][SYMBOL_COUNT]` array. The rest
  ("small" states, threshold `SMALL_STATE_THRESHOLD = 64`, `render.rs:26`) use a compressed list
  of `(value, symbols...)` groups that `ts_language_lookup` scans linearly.
- Runtime main step: `ts_parser__advance` (`lib/src/parser.c:1598`) gets a lookahead (reused
  node, cached token, or a fresh lex), looks up the table entry, and loops over
  `table_entry.action_count` actions: `Shift` (`:1665`), `Reduce` (`:1686`), `Accept` (`:1702`),
  `Recover` (`:1708`). The comment: "If there are multiple actions, then this is an ambiguous
  state. REDUCE actions always create a new stack version" (`:1654`–`:1658`).
- A reduce done in an ambiguous state is marked **fragile**: `bool is_fragile =
  table_entry.action_count > 1;` (`parser.c:1687`). This flag matters later for reuse.
- The stack is a graph with several **versions** (`stack.c`). Versions that reach the same state
  are merged (`ts_stack_merge`, `parser.c:1041`, `:1151`), and there are at most
  `MAX_VERSION_COUNT = 6` (`parser.c:77`). `ts_parser__condense_stack` (`:1814`) prunes versions
  that have a much higher error cost and merges equal ones. When two versions build different
  trees for the same text, `ts_parser__select_tree` (`:842`) picks one: lower error cost first,
  then dynamic precedence.

**Experiment: table sizes.** From py-tree-sitter (`Language.parse_state_count`,
`node_kind_count`):

| grammar | parse states | symbols (node kinds) | fields |
|---|---|---|---|
| tree-sitter-c 0.24.2 | 2,015 | 363 | 39 |
| tree-sitter-python 0.25.0 | 2,786 | 274 | 32 |

A dense table for Python would be 2,786 × 274 × 2 bytes ≈ 1.5 MB. The small-state compression is
why it is not (inferred from the layout code; I did not measure the `.so` sections).

```mermaid
flowchart TD
    gj["grammar.js<br/>rules, precedence, conflicts list"] --> pg["prepare_grammar<br/>extract tokens, flatten, expand repeats"]
    pg --> lr["build_parse_table<br/>LR(1) item sets"]
    lr --> c{"cell has more than one action?"}
    c -- "precedence or associativity decides" --> one["keep one action"]
    c -- "listed in conflicts" --> many["keep all actions: GLR fork at runtime"]
    c -- "neither" --> err["generate fails with ConflictError"]
    one --> min["minimize_parse_table<br/>merge compatible states"]
    many --> min
    min --> lex["build_lex_table<br/>lex mode per parse state"]
    lex --> render["render parser.c<br/>dense large states, compressed small states"]
```

## 6. tree-sitter: error recovery

**The idea.** In an editor the code is broken most of the time, because you are in the middle of
typing it. A parser that stops at the first error would give no highlighting below the cursor.
tree-sitter keeps going. When no action fits, it explores repairs in parallel stack versions and
gives each one an **error cost**:

- **insert a MISSING token** (cost 110) when one invented token would let a reduce happen;
- **skip** tokens by wrapping them in an `ERROR` node (100 per skipped tree, plus 1 per byte and
  30 per line);
- **pop back** to an earlier state on the stack that can accept the next token (cost 500 per
  recovery).

The cheapest version wins. All costs are in `lib/src/error_costs.h:5`–`:9`:
`ERROR_COST_PER_RECOVERY 500`, `ERROR_COST_PER_MISSING_TREE 110`,
`ERROR_COST_PER_SKIPPED_TREE 100`, `ERROR_COST_PER_SKIPPED_LINE 30`,
`ERROR_COST_PER_SKIPPED_CHAR 1`.

Evidence from the source:

- `ts_parser__handle_error` (`parser.c:1480`) first does "any reductions that can happen in this
  state, regardless of the lookahead" (`:1487`). Then, for each stack version, it tries every
  token symbol as a missing token. If inserting it leads to a state with a reduce action for the
  real lookahead, it pushes a `ts_subtree_new_missing_leaf` onto a copied version
  (`:1501`–`:1546`, log `recover_with_missing`). Finally it pushes an `ERROR_STATE` marker.
- `ts_parser__recover` (`parser.c:1291`) tries to pop back to an earlier stack entry whose state
  can continue. The cost of each choice is
  `entry.depth * ERROR_COST_PER_SKIPPED_TREE + bytes * ERROR_COST_PER_SKIPPED_CHAR + rows *
  ERROR_COST_PER_SKIPPED_LINE` (`:1340`–`:1342`). Otherwise it skips the lookahead into an
  `ERROR` node, but not if "the result would clearly be worse than some existing stack version"
  (`:1399`–`:1405`, `ts_parser__better_version_exists`).
- Versions are cut at `MAX_COST_DIFFERENCE = 18 * ERROR_COST_PER_SKIPPED_TREE` (`parser.c:80`).

**Experiment.** Three broken inputs, printed with `str(tree.root_node)`:

```
C:  "int x = 1\nint y = 2;\n"
(translation_unit
  (declaration type: (primitive_type) declarator: (init_declarator ... value: (number_literal)) (MISSING ";"))
  (declaration ...))

C:  "int f(void) { return g(1, 2; }\n"
(... (call_expression function: (identifier)
       arguments: (argument_list (number_literal) (number_literal) (MISSING ")"))))

Python: "def f(x):\n    return x +\n\ndef g(y):\n    return y * 2\n"
(module
  (function_definition name: (identifier) parameters: (parameters (identifier))
     (ERROR (identifier)) body: (block))
  (function_definition name: (identifier) parameters: (parameters (identifier))
     body: (block (return_statement (binary_operator left: (identifier) right: (integer))))))
```

In the first two cases, inserting one token was the cheapest repair: one `MISSING ";"` and one
`MISSING ")"`. The rest of the tree is normal. In the Python case, the broken `return x +` is
contained in the first function, and the **second function parses perfectly**. That is the
property an editor needs. The repair is not always this clean: `x = foo(1, 2\ny = 3\n` became
one flat `(module (ERROR ...))`, so highlighting would be degraded for those two lines.

A real-world note: the Linux file `kernel/sched/fair.c` parsed with `has_error=True`. The C
grammar does not run the preprocessor, so some macro uses do not parse as C. The rest of the
file still gave a usable tree.

```mermaid
stateDiagram-v2
    [*] --> Parsing
    Parsing --> NoAction: table has no action for this lookahead
    NoAction --> TryMissing: do all reductions possible,<br/>then try each token as MISSING
    TryMissing --> Versions: fork version with MISSING leaf,<br/>cost 110
    NoAction --> ErrorState: push ERROR_STATE marker
    ErrorState --> PopBack: recover to an earlier stack state,<br/>cost 500 plus skipped size
    ErrorState --> Skip: wrap lookahead in ERROR,<br/>cost 100 plus bytes plus 30 per line
    PopBack --> Versions
    Skip --> Versions
    Versions --> Parsing: condense stack: drop versions far costlier,<br/>merge equal states, at most 6
    Parsing --> [*]: accept, pick the tree with the lowest cost
```

## 7. tree-sitter: incremental re-parsing and changed ranges

**The idea.** After an edit, the editor does two things:

1. **`tree.edit(...)`** with the byte and row/column positions of the change. This does not
   parse anything. It walks down the path from the root to the edit, adjusts sizes, and marks
   those nodes `has_changes`. Nodes store their **padding and size relative to the previous
   sibling**, not absolute positions, so every node after the edit is still valid and untouched.
2. **`parser.parse(new_text, old_tree)`**. The parser runs from the start of the file as usual,
   but before lexing each token it checks the old tree. If an old subtree starts exactly at the
   current position, has no changes, and is safe to reuse in the current parse state, the
   parser **shifts the whole subtree as one token**. A 300-line unchanged function becomes a
   single step.

Then **`old_tree.changed_ranges(new_tree)`** walks both trees together and returns the ranges
where the syntax differs. The editor re-highlights only those ranges.

Evidence from the source:

- `ts_subtree_edit` (`lib/src/subtree.c:646`): the comments go through the cases: "If the edit
  is entirely within the space before this subtree, then shift this subtree over ... without
  changing its size", "If the edit is within this subtree, resize the subtree", and for
  children: "If this child ends before the edit, it is not affected. Keep editing child nodes
  until a node is reached that starts after the edit." The flag is set by
  `ts_subtree_set_has_changes` (`:637`–`:643`).
- `ts_parser_parse` (`parser.c:2124`) with an old tree does
  `reusable_node_reset(&self->reusable_node, old_tree->root)` and logs `parse_after_edit`
  (`parser.c:2161`).
- `ts_parser__reuse_node` (`parser.c:753`) walks the old tree with a cursor. If the old node starts
  before the current position, it descends or skips it (`past_reusable_node`). If it starts at
  the position, it refuses reuse for these reasons (`:790`–`:803`): `has_changes`, `is_error`,
  `is_missing`, `is_fragile` (built in an ambiguous GLR state, see section 5), or a different
  included range. On refusal it descends into the children and tries again with smaller pieces.
- Even a clean node must pass `ts_parser__can_reuse_first_leaf` (`parser.c:470`): its first
  token must have been lexed in a state with the **same lex mode** ("If the token was created in
  a state with the same set of lookaheads, it is reusable"). Otherwise the same bytes might lex
  as a different token here.
- Nodes also store `lookahead_bytes`: how far past its end the lexer peeked when building it
  (`subtree.c:455`). An edit within that distance also invalidates it, because the token
  boundaries might change.
- `ts_subtree_get_changed_ranges` (`get_changed_ranges.c:413`) walks the old and new trees with
  two cursors and adds a range (`ts_range_array_add`) wherever the visible node structure differs.

```mermaid
sequenceDiagram
    participant E as Editor
    participant T as old tree
    participant P as Parser
    participant N as new tree
    E->>T: tree.edit(start, old_end, new_end)
    Note over T: ts_subtree_edit: resize nodes on the path,<br/>set has_changes, siblings untouched
    E->>P: parse(new_text, old_tree)
    loop each position
        P->>T: reuse_node at this byte offset?
        alt unchanged, not fragile, same lex mode
            T-->>P: whole subtree
            P->>P: shift it as one token
        else changed or unsafe
            T-->>P: refuse, descend to children
            P->>P: lex a fresh token, normal LR step
        end
    end
    P-->>N: new root, sharing most old subtrees
    E->>T: changed_ranges(new tree)
    T-->>E: only the ranges whose syntax changed
    E->>E: re-highlight those ranges
```

**Experiment.** I renamed one function in two files: `cfs_rq_throttled(` → `cfs_rq_throttled_x(`
in `linux/kernel/sched/fair.c` (C, 444,615 bytes, 15,973 lines), and `def die(msg):` →
`def die(message):` in `git/git-p4.py` (Python, 172,869 bytes, 4,628 lines). Each incremental
parse uses a freshly parsed and edited old tree. 7 runs each:

| file | full parse (min / median) | incremental parse (min / median) | changed_ranges |
|---|---|---|---|
| fair.c (C) | 48.7 / 49.4 ms | **3.38 / 3.60 ms** | 1 range: row 6476, columns 6–37, 31 bytes |
| git-p4.py (Python) | 16.3 / 17.0 ms | **1.35 / 1.39 ms** | 1 range: row 187, columns 3–17, 14 bytes |

(A full parse of the *new* text gave 33.7 / 40.7 ms for C and 15.4 / 17.6 ms for Python. The C
full-parse numbers moved a lot between runs on the shared CPU.) So the incremental parse was
about **12–14× faster** than a full parse. `changed_ranges` reduced the whole file to one range
on one line. Rows are 0-based, so row 6476 is line 6477, a forward declaration
`static inline int cfs_rq_throttled(struct cfs_rq *cfs_rq);`. That is the first occurrence of the
string in the file.

To see *why* it is fast, I attached a logger (`parser.logger`) to the Python run and counted the
debug messages that `parser.c` emits:

| log event | full parse of new text | incremental parse |
|---|---|---|
| all log lines | 536,007 | 41,224 |
| `lexed_lookahead` (tokens lexed) | 30,787 | **1,582** |
| `reduce` | 41,221 | 3,030 |
| `reuse_node` | – | 1,613 |
| `cant_reuse_node_is_fragile` | – | 810 |

The incremental parse lexed **5% of the tokens** that a full parse lexed. The most-reused symbols
were `_indent` (193), `identifier` (148), `_right_hand_side` (138) and **`block` (97)**. A
reused `block` is a whole function body taken over in one step. There were also 810 refusals
for fragile nodes: Python's grammar has GLR conflicts, and nodes built in those states cannot
be trusted in a new context, so the parser had to go down to their children.

Finally, I walked both trees and compared node ids (the id is the address of the subtree
in memory). Of 39,430 nodes, **36,233 (92%) had the same id in the old and new tree**, so they are
literally the same objects in memory and not copies. Caveat: leaf nodes small enough to be stored
inline have ids derived from their contents, so a few of those matches could be identical
contents and not real sharing. Even so, the conclusion holds.

```mermaid
xychart-beta
    title "Full vs incremental parse after renaming one function (ms, min of 7)"
    x-axis ["fair.c full", "fair.c incremental", "git-p4.py full", "git-p4.py incremental"]
    y-axis "milliseconds" 0 --> 50
    bar [48.7, 3.38, 16.3, 1.35]
```

## 8. tree-sitter queries

**The idea.** Highlighting, code navigation ("tags"), folds and indentation are all written as
**queries**: S-expression patterns over the tree, with `@name` captures and predicates such as
`#eq?` and `#match?`. A query is compiled into a flat array of **steps**, one per node in the
pattern, with a depth and optional alternatives. The cursor walks the tree once, depth-first,
and keeps a list of in-progress partial matches (**states**). For each node it starts new states
for patterns whose root symbol matches the node, and advances existing states whose next step
matches. It is like a PikeVM over a tree instead of over bytes.

Evidence from the source (`lib/src/query.c`):

- `QueryStep` (`query.c:45`): "Each node within a query S-expression corresponds to one of these
  steps. An entire pattern is represented as a sequence of these steps", with `symbol`, `field`,
  `capture_ids`, `depth`, and `alternative_index` for alternation and repetition: "When a query
  state reaches a step with an alternative index, the state is duplicated".
- `pattern_map` (`query.c:1228`): "a mapping from TSSymbol values to indices in the `steps`
  array ... sorted by the patterns' root symbols, and lookups use a binary search", so starting
  matches costs `log(#patterns)` per node.
- At query creation, `ts_query__analyze_patterns` (`query.c:1657`) runs the grammar's parse
  table over each pattern to find steps that can never match and patterns that are impossible.
  That is how tree-sitter reports a "structure" error for a query that is valid syntax but can
  never match this grammar.
- The cursor loop is `ts_query_cursor__advance` (`query.c:4040`). The public functions are
  `ts_query_cursor_next_match` (`:4659`) and `ts_query_cursor_next_capture` (`:4743`). The
  second one returns captures in document order across patterns, which is what a highlighter
  needs.

**Experiment.** On the parsed `fair.c` tree, this query finds functions that start with a local
variable initialized from `cpu_of(...)`:

```scheme
(function_definition
  declarator: (function_declarator declarator: (identifier) @fn.name)
  body: (compound_statement
     (declaration
        declarator: (init_declarator
           declarator: (identifier) @local
           value: (call_expression function: (identifier) @callee
                    (#match? @callee "^cpu_of$"))))))
```

Result (9.15 ms over the whole 15,973-line file):

```
capture counts: {'fn.name': 5, 'local': 5, 'callee': 5}
match: {'fn.name': ['list_add_leaf_cfs_rq'], 'local': ['cpu'], 'callee': ['cpu_of']} line 323
match: {'fn.name': ['update_misfit_status'], 'local': ['cpu'], 'callee': ['cpu_of']} line 6286
match: {'fn.name': ['sched_fair_update_stop_tick'], 'local': ['cpu'], 'callee': ['cpu_of']} line 7874
match: {'fn.name': ['__update_idle_core'], 'local': ['core'], 'callee': ['cpu_of']} line 8798
total matches: 5
```

A simpler query, `(call_expression function: (identifier) @f (#eq? @f "rcu_read_lock"))`, found
13 calls in 7.88 ms. Compare with `rg rcu_read_lock`: rg also finds the string in comments and
in other identifiers, while the query only matches real call expressions. The two tools fit
together: rg to find files fast, tree-sitter to understand the structure inside them.

## Things that make ripgrep and tree-sitter special

- **ripgrep avoids the regex engine whenever it can.** On one 98.7 MB file, a literal took 22 ms
  of CPU and a regex with a required literal took 17 ms, against 52 and 57 ms for GNU grep. With
  no literal to extract, rg was *slower* than grep (158 vs 119 ms). The speed is in literal
  extraction plus SIMD (memchr, memmem, Teddy), and in the line-oriented trick of confirming a
  candidate on one line only.
- **A lazy DFA is a cache, and the meta engine has a ladder of fallbacks.** Full DFA → lazy DFA →
  OnePass → backtracker → PikeVM, plus reverse-suffix and reverse-inner tricks. Starving the
  lazy-DFA cache (`--dfa-size-limit 10K`) made a Unicode `\w` search 34× slower (355 ms →
  12.1 s). The same setting did nothing to an ASCII pattern that fit in a full DFA.
- **The cheapest file is the one you never open.** With a normal `.gitignore`, rg searched 150
  files instead of 3,628 and used 6 ms instead of 30 ms of CPU. The ignore crate shares compiled
  matchers through parent pointers and walks depth-first with work stealing. On this 1-CPU VM,
  `-j1` through `-j8` cost the same (63–65 ms CPU).
- **mmap is a heuristic, not a rule.** One big file: mmap saved about 10% CPU and replaced 1,513
  `read` calls with one mapping. 7,995 small files: forcing mmap cost 41% more CPU. ripgrep's
  rule is "at most 10 paths, all files, not macOS".
- **tree-sitter is an LR(1) parser that can fork.** Generated tables (2,015 states for C, 2,786
  for Python) handle the common case in linear time. Declared conflicts become GLR forks with at
  most 6 stack versions, and the parser picks between them by error cost and precedence.
- **Error recovery is a cost search.** MISSING tokens cost 110, skipped trees 100 plus 1 per byte
  and 30 per line, and recoveries 500. In my tests a missing `;` or `)` became a single
  `MISSING` node, and a broken Python function did not damage the next one.
- **Incremental parsing shares structure.** Renaming one function: 1.35 ms instead of 16.3 ms
  (Python) and 3.38 ms instead of 48.7 ms (C). Only 5% of the tokens were lexed again, 92% of the
  nodes were the same objects in memory, and `changed_ranges` returned a single 14-byte range.

## Where to start reading

1. ripgrep's line search: `crates/searcher/src/searcher/core.rs` → `find_by_line_fast` (`:476`),
   then `crates/regex/src/matcher.rs` → `find_candidate_line` (`:491`) and
   `crates/regex/src/literal.rs` (the long comment at the top).
2. regex-automata's engine choice: `regex-automata/src/meta/strategy.rs` → `new` (`:81`),
   `Core::new` (`:465`), `ReverseSuffix::new` (`:1133`). Then `meta/wrappers.rs` for how each
   engine is configured.
3. Prefilters: `regex-automata/src/util/prefilter/mod.rs` (doc at the top, `Choice::new` at
   `:584`), then `teddy.rs`. For Teddy itself, the `aho-corasick` crate's `src/packed/teddy/`
   (not read here).
4. Lazy DFA: `regex-automata/src/hybrid/mod.rs` (overview), `hybrid/dfa.rs` → `cache_next_state`
   (`:2119`) and `try_clear_cache` (`:2360`). PikeVM: `nfa/thompson/pikevm.rs` → `search_imp`
   (`:1224`), `nexts` (`:1467`), `epsilon_closure` (`:1611`).
5. Walker: `crates/ignore/src/walk.rs` → `WalkParallel::visit` (`:1452`), `Stack` (`:1649`),
   `get_work` (`:1942`); `dir.rs` → `IgnoreInner` (`:115`), `matched` (`:530`).
6. mmap: `crates/core/flags/hiargs.rs:222` and `crates/searcher/src/searcher/mmap.rs`.
7. tree-sitter parser: `lib/src/parser.c` → `ts_parser_parse` (`:2124`), `ts_parser__advance`
   (`:1598`), `ts_parser__reuse_node` (`:753`), `ts_parser__handle_error` (`:1480`),
   `ts_parser__recover` (`:1291`); `error_costs.h`; `subtree.c` → `ts_subtree_edit` (`:646`);
   `get_changed_ranges.c` (`:413`).
8. tree-sitter generator: `crates/generate/src/build_tables/build_parse_table.rs` (conflict
   handling at `:937` and `:1078`), `minimize_parse_table.rs`, `render.rs`.
9. Queries: `lib/src/query.c` → the `QueryStep` comment (`:45`), `pattern_map` (`:1228`),
   `ts_query_cursor__advance` (`:4040`).
10. Try it:
    ```bash
    rg --trace -c '[A-Z]{3}[0-9]{3}' bigfile 2>&1 | grep literal   # see literal extraction decide
    rg --debug PATTERN 2>&1 | grep ignoring | head                # which gitignore rule skipped what
    rg --files | wc -l; rg --files --no-ignore | wc -l
    strace -c rg PATTERN bigfile; strace -c rg --no-mmap PATTERN bigfile
    rg --dfa-size-limit 10K '\w{3}\d{3}' bigfile                   # starve the lazy DFA
    python3 -m venv /tmp/v && /tmp/v/bin/pip install tree-sitter tree-sitter-python
    # then: Parser(Language(tsp.language())).parse(src); tree.edit(...);
    #       parser.parse(new_src, tree); tree.changed_ranges(new_tree)
    #       parser.logger = lambda t, m: print(m)   # watch reuse_node / lexed_lookahead
    ```

---

[← 19. Kubernetes](19-kubernetes.md) · [Index](README.md) · [21. Browser rendering →](21-browser-rendering.md)

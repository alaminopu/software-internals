# Stockfish: how a chess engine searches a million positions a second

Source read: `official-stockfish/Stockfish` at `ff7cee4` (2026-10-28, "Update NNUE architecture to
SFNNv19 and net nn-d1ee674a62ca.nnue"), shallow clone. Files read: `src/bitboard.h`,
`src/attacks.{h,cpp}`, `src/types.h`, `src/misc.h` (PRNG), `src/movegen.cpp`, `src/position.{h,cpp}`
(`do_move`, Zobrist, `legal`, `see_ge`), `src/perft.h`, `src/search.cpp`, `src/movepick.cpp`,
`src/history.h`, `src/tt.cpp`, `src/thread.cpp`, `src/evaluate.cpp`, `src/benchmark.cpp`,
`src/uci.cpp`, and in `src/nnue/`: `nnue_architecture.h`, `nnue_common.h`,
`nnue_feature_transformer.h`, `nnue_accumulator.{h,cpp}`, `network.cpp`, `nnue_misc.cpp`,
`features/{k32h3,full_threats,pp_3wide}.{h,cpp}`, `layers/affine_transform_sparse_input.h`,
`simd.h`. Older commit messages were read through the GitHub API (hashes are given where used).
Docs: the Chess Programming Wiki (CPW) pages on magic bitboards, hyperbola quintessence and
perft; `official-stockfish/nnue-pytorch` `docs/nnue.md`; the fishtest wiki pages "Creating my
first test" and "Fishtest mathematics"; fishtest's `server/fishtest/stats/LLRcalc.py`.
Experiments: I built that same commit six times with g++ 12.2 (`make -j1 build ARCH=<arch>
EXTRACXXFLAGS=-DNNUE_EMBEDDING_OFF`, for x86-64 (SSE2 only), sse41-popcnt, avx2, bmi2, avx512 and
avx512icl). The flag keeps the 136 MB network out of the binary, so the engine loads it from a
file and peak RSS stays at 264-271 MB instead of ~400 MB. I also made one instrumented avx2 build
with counters added (section 5 and 6). Other tools: Python 3.11 for a port of Stockfish's magic
number search and for a re-implementation of fishtest's LLR, a small C benchmark (gcc -O2), and
`perf 6.1` with software events only. The test machine is a VM: 1 vCPU (Xeon @ 2.6 GHz, Ice Lake
class: AVX-512, VNNI, VBMI2, BMI2), 2 GB RAM, shared with other workloads. Load average went up to 6
during some runs. Wall-clock numbers swing by 2-3x. I report the best of several interleaved runs
and say where I used CPU time instead. Node counts are exact and repeatable on one thread.

**Note: the code has moved on from the textbook picture.** Three things that most write-ups
(and the brief for this note) still describe are no longer in the source:
(1) PEXT is no longer used for slider attacks (removed 2026-07-03, `99489f57`). AVX2 builds use a
SIMD "hyperbola quintessence" instead, and the rest use magic numbers.
(2) The move generator emits only **legal** moves (2026-10-11, `400c23f9`). It no longer
generates pseudo-legal moves and filters them.
(3) Killer moves and countermoves are gone (2024-07, `2343f71f` "Remove Killers"). Move
ordering is history tables only. The NNUE inputs are now "K32H3" king-bucketed piece-squares
plus **threat** features and **pawn-pair** features. They are no longer HalfKAv2_hm alone. I
describe what the code does now and give the older design for context.

## What it is

A chess engine answers one question: in this position, which move is best? It answers by
looking ahead. It tries a move, then each reply, then each reply to that, and builds a **game
tree**. At the leaves it calls an **evaluation function** that scores the position ("white is
0.3 pawns better"). Then it backs the scores up the tree. It assumes each side picks the move
that is best for itself. That is **minimax**.

The tree is enormous. Chess has about 35 legal moves per position. Looking 20 moves ahead
("depth 20", one move by one side = one **ply**) would be 35^20 ≈ 10^31 positions. Stockfish
reaches depth 20 in this note's middlegame test after visiting **722,807** positions. It gets
there in three ways:

1. **Prune.** Alpha-beta search skips branches that cannot change the result. Dozens of
   heuristics then cut or shorten branches that probably will not matter.
2. **Remember.** A hash table (the **transposition table**, TT) stores results for positions
   already seen. Different move orders often reach the same position.
3. **Be fast at the bottom.** Positions are 64-bit **bitboards**, so "which squares does this
   rook attack?" takes a few instructions. The neural-network evaluation (**NNUE**) is updated
   incrementally after each move. It is not recomputed from scratch.

Analogy: a chess player does not read every line. They look first at the move they already
like (TT move), then at captures, then at quiet moves that worked before (history). They stop
reading a line as soon as it is clearly bad (cutoff). Stockfish does the same, at about a
million positions per second per core.

```mermaid
flowchart TD
    uci["uci.cpp<br/>position + go depth 20"] --> pool["ThreadPool<br/>one Worker per thread"]
    pool --> id["iterative_deepening<br/>depth 1, 2, 3 ... with aspiration windows"]
    id --> s["search: negamax alpha-beta + PVS<br/>pruning, reductions, extensions"]
    s --> tt[("Transposition table<br/>32-byte clusters, Zobrist key index")]
    s --> mp["MovePicker<br/>TT move, captures, quiets by history"]
    mp --> mg["movegen.cpp<br/>legal moves from bitboards"]
    s --> dm["Position::do_move<br/>XOR Zobrist key, threats, dirty list"]
    dm --> acc["NNUE AccumulatorStack<br/>add and subtract weight rows"]
    s --> q["qsearch at depth 0<br/>captures only"]
    q --> ev["evaluate: NNUE<br/>int8/int16 SIMD, 32 layer stacks"]
    acc --> ev
    s --> h["History tables<br/>main, capture, continuation, pawn, correction"]
```

Size of the parts I read (`wc -l`):

| File | Lines | Role |
|---|---|---|
| `src/search.cpp` | 2,403 | iterative deepening, `search`, `qsearch`, stats updates |
| `src/position.cpp` | 1,638 | board state, `do_move`/`undo_move`, Zobrist, SEE, threats |
| `src/nnue/nnue_accumulator.cpp` | 934 | incremental accumulator updates and refreshes |
| `src/nnue/nnue_feature_transformer.h` | 454 | first layer, int16 to uint8 transform |
| `src/nnue/layers/affine_transform_sparse_input.h` | 445 | 1024 to 32 layer that skips zero inputs |
| `src/thread.cpp` | 461 | thread pool, Lazy SMP best-thread vote |
| `src/movepick.cpp` | 362 | staged move ordering |
| `src/attacks.{h,cpp}` | 541 | slider attacks: magics, HQ, dual HQ |
| `src/tt.cpp` | 311 | transposition table |
| `src/movegen.cpp` | 310 | legal move generation |
| `src/history.h` | 261 | history table types |

## 1. Bitboards, and three ways to find where a rook can go

A **bitboard** is a `uint64_t` with one bit per square (bit 0 = a1, bit 63 = h8). `Position`
keeps one per piece type and one per color (`position.h:218-219`, `byTypeBB`, `byColorBB`), plus
a `board[64]` array for "what is on e4?". Set operations are one instruction each. "White
knights that are not pinned" is `pieces(WHITE, KNIGHT) & ~blockers_for_king(WHITE)`. Loops over
pieces use `pop_lsb` (`bitboard.h:264`), which is count-trailing-zeros plus `b &= b - 1`.
`popcount` is the POPCNT instruction when the build has it (`bitboard.h:174`).
[34-cpu.md](34-cpu.md) covers what these instructions cost.

Knights, kings and pawns have fixed attack patterns, so they use a lookup table indexed by
square (`PseudoAttacks`, built at compile time, `attacks.h:262`). **Sliding pieces** (rook,
bishop, queen) are harder. Their attacks stop at the first piece in each direction, so the
answer depends on the **occupancy** (which squares are filled). `attacks_bb(pt, s, occupied)`
(`attacks.h:291`) hides three implementations, chosen at compile time:

| Build | Method | Table size | Where |
|---|---|---|---|
| no AVX2 (sse2, sse41-popcnt) | **magic bitboards**: `table[((occ & mask) * magic) >> shift]` | 107,648 entries × 8 B = 841 KiB | `attacks.h:147`, `attacks.cpp:104-160` |
| AVX2 and up (incl. bmi2, avx512) | **dual hyperbola quintessence**: subtract-and-reverse trick on 4 lines in one 256-bit register, plus a 512-byte rank table | 512 B | `attacks.h:92-140`, `attacks.cpp:74-99` |
| ARM64, LoongArch | hyperbola quintessence with a bit-reverse instruction | none | `attacks.h:72-86` |

**Magic bitboards** (CPW "Magic Bitboards"). For a rook on a square, only the blockers on the
inner squares of its lines matter. Edge squares never change the answer. That is at most 12
relevant bits. Multiplying `occ & mask` by a well-chosen 64-bit "magic" constant gathers those
scattered bits into the top 12 bits of the product, with no harmful collisions. A shift then
gives a dense table index. Stockfish does not hard-code its magics. It **searches for them at
startup** with a seeded xorshift PRNG (`misc.h:443`, `sparse_rand` = AND of three randoms, so
about 1/8 of bits are set). There is one seed per rank (`attacks.cpp:106-107`). It checks each
candidate against all 2^n occupancies with an "epoch" trick, so the table never needs clearing.

**PEXT** (BMI2 "parallel bit extract") does the gather in hardware: `pext(occ, mask)` packs the
masked bits into the low bits. Stockfish switched to it in 2014 (`da2f8880`). In May 2026,
"HQ attacks for AVX2" (`77a8f6cc`) reported +3.1% nps in a maintainer's local benchmark over the
previous code. The commit's explanation: "This LUT is much smaller which is why this seems to be
faster than standard magics". In July 2026, "Simplify out pext attacks" (`99489f57`)
removed PEXT. It passed non-regression tests on bmi2 and avx512icl machines. Today `USE_PEXT`
only adds " BMI2" to the `compiler` output (`misc.cpp:267`).

**Hyperbola quintessence** (CPW): for one line through the slider at bit `s`, with
`o = occ & lineMask`, the attacks in the "up" direction are `o - 2s`. Subtracting borrows through
the empty squares up to the first blocker. The "down" direction is the same trick on the
bit-reversed board. AVX2 has no 64-bit bit-reverse, but a file or diagonal has at most one
square per byte, so a **byte** swap (`_mm256_shuffle_epi8`) is enough. Ranks are the
exception, and they use the small table instead. One 256-bit register holds
file/diagonal/antidiagonal at once, so a queen's attacks cost about one batch of SIMD ops.

```mermaid
flowchart LR
    occ["occupancy bitboard"] --> m1["& mask (inner squares)"]
    m1 --> m2["* magic, then shift right"]
    m2 --> m3["load RookTable[index]<br/>841 KiB, L2 hits"]
    occ --> p1["pext(occ, mask)<br/>BMI2, 1 instruction"]
    p1 --> m3
    occ --> h1["AND with file, diag, antidiag masks<br/>4 lanes of a 256-bit register"]
    h1 --> h2["o - 2s and bswap(bswap(o) - 2r)<br/>XOR, AND mask"]
    occ --> h3["rank: 6 inner bits index<br/>512-byte RankAttacks table"]
    h2 --> out["attack bitboard"]
    h3 --> out
    m3 --> out
```

### Experiment: Stockfish's magic search, ported to Python

`/tmp/stockfish-exp/magic.py` (80 lines) ports `PRNG`, `sparse_rand`, the per-rank seeds
`{728, 10316, 55013, 32803, 12281, 15100, 16645, 255}` and the search loop from
`attacks.cpp:104-155` for rooks. It then checks the resulting tables against a plain ray scan:

```
$ python3 -I magic.py rmagics.h
random-board check: 0 mismatches out of 20000
table entries: 102400 used of 102400 slots
found 64 rook magics in 4.3 s CPU; tries per square: min 7, median 1388, max 29858, total 158190
sq 0: mask 0x000101010101017e bits 12 magic 0x0a80004000801220
sq 27: mask 0x0008080876080800 bits 10 magic 0x0000100080080080
sq 63: mask 0x7e80808080808000 bits 12 magic 0x4048240043802106
```

The rook table has 102,400 = `0x19000` entries. That is exactly `RookTable`'s size in
`attacks.cpp:159`, because a "fancy" magic table packs each square's 2^bits slice back to back.
The seeds are tuned so the search is quick in C++. One square still needed 29,858 candidates.
Because these are the same seeds and PRNG, these should be the magics an sse41 build computes.
That is an inference: I did not dump them from the binary.

### Experiment: magic vs PEXT vs hyperbola, in C

`slide.c` uses the magics above, builds a magic table, a PEXT-indexed table, and the
file-HQ + rank-table scheme. It checks all three against the ray scan on 4,096 random
(square, occupancy) pairs ("all three agree"). Then it times them. "Throughput" means
independent lookups. "Dependent" means each lookup's occupancy depends on the previous result,
as in a real move generator walking a list. Best of 7 rounds, CPU time, gcc -O2 -mavx2 -mbmi2:

| Method | Throughput (ns/lookup) | Dependent (ns/lookup) |
|---|---|---|
| magic multiply + 800 KB table | 1.46 | 6.18-6.39 |
| PEXT + 800 KB table | **0.95** | 5.65-5.68 |
| hyperbola (file) + 512 B rank table | 1.93 | **2.78-2.87** |
| naive ray loop | 32.1-32.7 | 29.7-29.8 |

This explains the history. In isolation PEXT is the fastest, because loads can overlap. But a
chain of dependent lookups pays the load latency of an 800 KB table that does not fit in L1
(48 KiB here). Stockfish's own tables (rook + bishop, 841 KiB) would compete with the NNUE weights
for L2 (1.3 MiB here). Hyperbola costs a few more ALU ops, which overlap well, and almost no
memory. The engine-level effect is what the commit measured (+3.1% nps), not these micro numbers.

## 2. Legal move generation, and perft

**Pseudo-legal** moves obey piece movement but may leave your own king in check. For decades
Stockfish generated pseudo-legal moves and called `Position::legal()` before searching each
one. Since `400c23f9` (2026-10-11) `generate<CAPTURES|QUIETS|EVASIONS>` returns only legal
moves (`movegen.cpp:282-300`). The commit passed STC at +1.85 normalized Elo and was neutral
at LTC. It needs four facts the position already knows:

- **Pinned pieces.** `update_slider_blockers` (`position.cpp:627`) finds enemy sliders on a line
  with our king ("snipers"). If exactly one piece stands between them, that piece is a
  **blocker**. Our blockers are pinned. A pinned slider may move only along `line_bb(ksq, from)`
  (`movegen.cpp:213-221`). A pinned knight cannot move at all. Pinned pawns use
  `pushable`/`canCaptureLeft/Right` masks (`movegen.cpp:120-127`).
- **King moves.** `Position` keeps `threats_by(...)`: all squares the opponent attacks,
  computed with **x-rays through our own king**. A king cannot step back along the checking
  ray. King targets are `attacks & ~threats` (`movegen.cpp:261-264`).
- **Check evasions.** With one checker, non-king moves must land on
  `between_bb(ksq, checker)`, which includes the checker's square. With two checkers, only
  king moves are generated (`movegen.cpp:236-246`).
- **En passant.** `do_move` sets the e.p. square **only if a legal e.p. capture exists**
  (`position.cpp:910-930`). That covers the case where the pawn's double push gives
  discovered check. So the generator never has to test the rare horizontal-pin case. As a
  side effect, Zobrist keys only change when e.p. is really possible, which matters for
  repetition detection.

On AVX-512 VBMI2 (`avx512icl`) `splat_moves` turns a target bitboard into 16-bit moves with one
`vpcompressb` of the 64 square numbers. It writes up to 32 moves per store and does not loop
over bits (`movegen.cpp:38-64`).

### Experiment: perft

**Perft** (CPW) counts the leaf nodes of the full legal-move tree to depth N. The numbers are
known exactly, so it is the standard test for a move generator. `go perft N` (`perft.h:33-55`)
uses **bulk counting**: at depth 2 it makes each move and adds `MoveList.size()` of the
replies, without making those last moves.

| Position | Depth | Expected (CPW) | Stockfish | Best wall time: sse2 / sse41 / avx2 / avx512 / avx512icl |
|---|---|---|---|---|
| start | 5 | 4,865,609 | 4,865,609 ✓ | 0.04-0.07 s |
| start | 6 | 119,060,324 | 119,060,324 ✓ | 0.59 / 0.60 / 0.65 / 0.63 / **0.52** s |
| Kiwipete | 4 | 4,085,603 | 4,085,603 ✓ | 0.04-0.05 s |
| Kiwipete | 5 | 193,690,690 | 193,690,690 ✓ | 0.66 / 0.68 / 0.71 / 0.70 / **0.47** s |

(Kiwipete = `r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq -`. It has castling,
e.p., promotions and pins everywhere. Times are the best of the two quiet rounds of three.
The first round was 2-3x slower for every build because of a neighbour's load.)

Start-position perft 6 makes 5,072,212 moves (perft 1..5 summed) and generates as many move
lists. That is ~9.8 M make+generate steps per second, producing 229 M counted leaves per second
on avx512icl. All builds without VBMI2 compress land within noise of each other. Move generation
is mostly scalar bit work, and the `vpcompressb` splat is the visible 15-30% gain. The SSE2
build is not slower even without POPCNT. My guess is that the generic path barely uses
`popcount`; I did not check this.

## 3. The search: negamax alpha-beta, PVS, iterative deepening, aspiration windows

**Negamax** is minimax written once: a position's score for the side to move is the maximum
over moves of `-score(child)`. **Alpha-beta** passes a window `(alpha, beta)` down. Alpha is
the score we are already guaranteed. Beta is the score the opponent will not allow. As soon as
one move scores `>= beta`, the opponent would avoid this position, so the remaining moves need
not be searched. That is a **beta cutoff** or **fail high**. With perfect move ordering,
alpha-beta visits about `b^(d/2)` leaves instead of `b^d` (Knuth and Moore 1975). The effective
**branching factor** (EBF) drops from 35 to about √35 ≈ 6.

`Search::Worker::search<NodeType>` (`search.cpp:742`) is a template over three node types:

- **PV nodes** are on the expected best line and have a real window, `beta - alpha > 1`.
- **Non-PV nodes** use a **null window** `(alpha, alpha+1)`. That only answers "is this move
  better than alpha, yes or no?", and such searches are much cheaper.
- **Principal variation search** (PVS) combines them. The first move of a PV node gets the full
  window. Every later move gets a null window first, at reduced depth (LMR, section 5). Only if
  that search says "better than alpha" is it searched again with the full window (Steps 18-20,
  `search.cpp:1344-1458`). Node types also predict behavior: a non-PV node is a `cutNode`
  (expected to fail high) or an `allNode` (expected to fail low), and many heuristics key off
  that.

**Iterative deepening** (`iterative_deepening`, `search.cpp:282`) searches depth 1, then 2,
then 3, and so on. That looks wasteful but is the reverse. Each iteration fills the TT and
history tables, so the next, deeper iteration searches the best move first. The search can
also stop at any time with a complete answer, which is how time control works.

**Aspiration windows** (`search.cpp:388-455`). Each iteration starts with a narrow window
around the previous iteration's average score: `delta = 5 + threadIdx % 8 + meanSquaredScore /
10193`, about ±5-13 centipawns. Narrow windows cut more. If the result falls outside, the
search fails low or high. The window then widens by `delta += 47 * delta / 128` (×1.37) on the
failing side, and the search runs again. After a fail high, the re-search also uses less depth
(`failedHighCnt`).

```mermaid
flowchart TD
    start["rootDepth + 1"] --> win["window = avg score ± delta<br/>delta about 5-13 cp"]
    win --> srch["search root with alpha, beta"]
    srch --> res{"result?"}
    res -- "inside window" --> done["iteration done<br/>next depth, unless stop"]
    res -- "fail low: at or below alpha" --> low["lower alpha by delta<br/>delta x 1.37"]
    res -- "fail high: at or above beta" --> high["raise beta by delta<br/>re-search 1 ply shallower<br/>delta x 1.37"]
    low --> srch
    high --> srch
    done --> start
```

### Experiment: one iterative-deepening run, and the effective branching factor

Position (a middlegame from the bench set): `r3r1k1/2p2ppp/p1p1bn2/8/1q2P3/2NPQN2/PPP3PP/R4RK1 b - -
2 15`, avx512icl build, Threads 1, Hash 64, `go depth 22`. It has 48 legal moves
(`go perft 1`). Node counts are exact and repeatable (three runs gave 1,030,902 at depth 22).
Timing is from the quietest of the three runs. `nodes` is cumulative since the search started,
and the ratio column is `nodes(d) / nodes(d-1)`.

| Depth | Seldepth | Nodes | Ratio | Time (ms) | NPS | Score (cp, Black) | PV start |
|---|---|---|---|---|---|---|---|
| 1 | 3 | 52 | - | 1 | - | -12 | b4b2 |
| 4 | 4 | 346 | 2.20 | 1 | - | 9 | b4b2 d3d4 f6g4 |
| 5 | 10 | 2,138 | 6.18 | 2 | - | -21 | b4b2 d3d4 c6c5 f1b1 c5d4 |
| 8 | 8 | 3,802 | 1.06 | 4 | 950,500 | -24 | b4b2 e3d2 a8b8 e4e5 |
| 10 | 11 | 4,577 | 1.09 | 4 | 1,144,250 | -27 | b4b2 e3d2 h7h6 h2h3 b2a3 |
| 12 | 19 | 24,407 | 4.07 | 26 | 938,730 | -24 | b4b2 e3d2 a8b8 h2h3 b2a3 |
| 14 | 19 | 33,464 | 1.30 | 34 | 984,235 | -23 | b4b2 e3d2 a8b8 h2h3 b2a3 |
| 16 | 23 | 78,721 | 1.31 | 80 | 984,012 | -19 | b4b2 e3d2 a8b8 a2a4 b2b4 |
| 17 | 21 | 126,107 | 1.60 | 127 | 992,968 | -16 | b4b2 e3d2 b2b6 g1h1 f6d7 |
| 18 | 26 | 302,438 | 2.40 | 313 | 966,255 | -23 | b4b2 e3c5 a8d8 f1d1 b2b6 |
| 19 | 27 | 526,507 | 1.74 | 552 | 953,817 | -27 | b4b2 c3e2 f6d7 e2d4 c6c5 |
| 20 | 30 | 722,807 | 1.37 | 773 | 935,067 | -18 | b4b2 e3c5 b2b6 c5b6 c7b6 |
| 21 | 31 | 873,721 | 1.21 | 954 | 915,850 | -26 | b4b2 c3e2 b2c2 f3d4 c2b2 |
| 22 | 37 | 1,030,902 | 1.18 | 1,130 | 912,302 | -20 | b4b2 c3e2 b2c2 f3d4 c2b2 |

(Depths 2, 3, 6, 7, 9, 11, 13, 15 are omitted. Their ratios were 2.08, 1.45, 1.35, 1.25, 1.11,
1.31, 1.06, 1.79.)

```mermaid
xychart-beta
    title "Nodes(d) / nodes(d-1), depth 2-22"
    x-axis [2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22]
    y-axis "ratio" 0 --> 7
    bar [2.08, 1.45, 2.20, 6.18, 1.35, 1.25, 1.06, 1.11, 1.09, 1.31, 4.07, 1.06, 1.30, 1.79, 1.31, 1.60, 2.40, 1.74, 1.37, 1.21, 1.18]
```

The geometric-mean EBF from depth 1 to 22 is (1,030,902 / 52)^(1/21) = **1.60**. From depth 10
to 22 it is **1.57**. Compare: full minimax with 48 legal moves would be 48 per ply, and perfect
alpha-beta about √48 ≈ 7 per ply. The gap between 7 and 1.6 is the pruning and reductions of
section 5. Stockfish searches far fewer moves than "depth 22" suggests, but it **extends**
forcing lines: `seldepth` (the deepest ply reached) is 37. The jumps (depth 5, 12, 18) are
iterations where the best line changed or an aspiration window failed. Small ratios
(1.06-1.09) are iterations that mostly re-read the TT. The score stays between -16 and -28 cp,
and the best move `Qxb2` never changes.

## 4. The transposition table and Zobrist hashing

**Zobrist hashing** (Zobrist 1970). Each (piece, square) pair, each castling-rights value, each
e.p. file and the side to move gets a random 64-bit number (`Position::init`,
`position.cpp:119-137`, `PRNG rng(1070372)`). A position's key is the XOR of the numbers for
everything present. A move changes the key by XOR-ing out the old square and in the new one
(`do_move`, `position.cpp:793`, `:890`). No rehash is needed. `do_move` keeps more keys:
`pawnKey`, `minorPieceKey`, `nonPawnKey[2]` and `materialKey`. They index the correction
histories (section 5) and the pawn history. `Position::init` also fills a **cuckoo table** of the
keys of all reversible moves, so `upcoming_repetition` can see one move ahead whether a draw by
repetition is available (`position.cpp:139-158`).

**The table** (`tt.cpp`). A 64-bit key picks a **cluster** with `mul_hi64(key, clusterCount)`
(`tt.cpp:305`), the high half of a 128-bit product. That maps the key evenly onto any table size
without a modulo. A cluster is 32 bytes, so two fit in a cache line:

```mermaid
flowchart LR
    subgraph Cluster["Cluster: 32 bytes (tt.cpp:103)"]
        K["keys: u64<br/>3 x 21-bit key fragments"]
        E0["entry 0: 8 bytes"]
        E1["entry 1: 8 bytes"]
        E2["entry 2: 8 bytes"]
    end
    E0 --> F["depth8 | gen5 + bound2 + pv1<br/>move16 | value16 | eval16"]
    key["64-bit Zobrist key"] -- "mul_hi64(key, clusters)" --> Cluster
    key -- "low 21 bits, matched with<br/>one SWAR subtract" --> K
```

`probe` (`tt.cpp:271-301`) compares the key's low 21 bits against all three stored fragments at
once. It XORs, then uses the classic "has zero lane" bit trick on 21-bit lanes. This is
**SWAR**, SIMD within a register. A 21-bit check plus the cluster index rejects most aliasing,
but not all of it. Stockfish accepts rare false hits and tolerates them: a TT move is always
checked with `pos.legal()` before use (`movepick.cpp:166`), and values are treated as hints.
Entries carry a 5-bit **generation** (search number). On a miss, `probe` returns the slot
to replace: the one with the lowest `depth - 8 × age`. `write` keeps the old entry when it is
deeper and from the same search, unless the new one is exact (`tt.cpp:116-145`). Threads share
the table with **no locks**. Fields are relaxed atomics, and a torn read can at worst give a
bad hint (`tt.cpp:290` comment: "This gap is the main place for read races").

What a hit buys (`search.cpp:835-947`): the stored move is searched first. The stored static
eval saves an NNUE call. At non-PV nodes, a deep-enough entry with the right bound type
returns immediately (Step 6). Before returning at depth ≥ 7, it checks that the TT move's child
also agrees. The TT also feeds `ttPv` (was this position ever on a PV), singular extensions and
several reduction terms.

### Experiment: hash size, warm table, cleared table

Same position, `go depth 20`. For each size: `ucinewgame`, search, search again with the table
warm, `Clear Hash`, search again. `hashfull` is per mille of entries used by this search.

| Hash | Cold search nodes | Time (ms) | hashfull | Warm second search nodes | After Clear Hash |
|---|---|---|---|---|---|
| 1 MB | 415,242 | 468 | 994 | 135,831 | 415,242 |
| 4 MB | 296,459 | 344 | 434 | 217,965 | 296,459 |
| 16 MB | 456,569 | 528 | 177 | 495,388 | 456,569 |
| 64 MB | 722,807 | 875 | 78 | 411,737 | 722,807 |

At depth 25, Hash 1 took 1,628,591 nodes (table 100% full) and Hash 64 took 2,129,450 nodes
(21.5% full). The `bench` positions (51 of them) at depth 16 gave: Hash 1 11.5 M, Hash 4 9.37 M,
Hash 16 16.2 M, Hash 64 9.53 M nodes.

Three things show up. (a) **Clearing the table makes the search repeat exactly.** Same node count
every time, so the table is the only state carried between searches. (b) **A warm table helps.**
Searching again, Hash 64 needs 43% fewer nodes. (c) **A bigger table does not mean fewer nodes
to a fixed depth.** It changes the tree. With more stored entries, more nodes count as `ttPv`
and get smaller reductions. More TT moves qualify for singular extensions. More cutoffs happen,
and they move the search elsewhere. "Depth 20" is not the same amount of work or the same quality
across hash sizes. The node count jumps by ±40% for no simple reason, so fixed-depth node
counts cannot measure TT value. Stockfish measures it the only reliable way: games (section 8).
This is my interpretation of the mechanisms in `search.cpp`. I did not instrument it.

## 5. Move ordering, pruning, reductions, extensions, quiescence

Alpha-beta is only as good as its move ordering. Pruning then removes most of what is left.

**MovePicker** (`movepick.cpp:280-345`) is a lazy, staged generator:

```mermaid
flowchart TD
    tt["1. TT move<br/>if legal"] --> ic{"in check?"}
    ic -- "yes" --> ev["EVASION<br/>captures of checker first, then history"]
    ic -- "no" --> gc["2. GOOD_CAPTURE<br/>sorted by victim value + capture history<br/>only if SEE is not too negative"]
    gc --> gq["3. GOOD_QUIET<br/>generated only now, sorted by histories<br/>score above -14000"]
    gq --> bad["4. BAD_MOVES<br/>losing captures, then poor quiets"]
    gc -. "SEE fails: park it" .-> bad
    gq -. "low score: park it" .-> bad
```

- **Captures** are scored `captureHistory[piece][to][victim] + 7 × value(victim)`
  (`movepick.cpp:215-217`). That is MVV (most valuable victim) plus learned history. The attacker
  is not in the score (no "LVA"). A capture is "good" if **SEE**, the static exchange evaluation,
  says it does not lose material beyond a history-dependent margin (`see_ge`,
  `position.cpp:1353`). SEE plays out the capture sequence on one square, least valuable attacker
  first, and includes x-rays and pins. Losing captures go to `BAD_MOVES`.
- **Quiet moves** are scored by histories (`movepick.cpp:219-245`). The terms are
  `2×mainHistory[color][from-to]`, `2×pawnHistory[pawn structure][piece][to]`, and
  `continuationHistory` for the moves 1, 2, 3, 4 and 6 plies back ("after the opponent's Nf3, my
  ...Bg4 tends to be good"). There is a bonus for safe checks, a penalty for moving onto a square
  attacked by a lesser piece, and a `lowPlyHistory` near the root.
- **History tables** (`history.h:128-146`) are int16 arrays updated by **gravity**:
  `v += bonus - v × |bonus| / D` (`history.h:70-77`). Values stay in [-D, D] and old information
  decays as new information arrives. After a cutoff, `update_all_stats` (`search.cpp:1991`) gives
  the best move a bonus of about `133 × depth`. Each quiet move searched before it gets a
  penalty ("malus") that shrinks geometrically down the list.
- **No killers.** The "killer move" (a quiet move that caused a cutoff at the same ply) was
  removed in July 2024 (`2343f71f`, `985b9fd7`). There is no countermove table in the source
  either. My reading: the continuation histories cover what both used to do.
- **Correction history** (`history.h:157-194`, `correction_value`). Tables keyed by the pawn,
  minor-piece and non-pawn Zobrist keys learn how far NNUE's static eval was from search results
  in similar structures. The static eval is then adjusted before pruning decisions use it.

**Pruning and reductions** in `search` (the "Step" comments in `search.cpp`):

| Step | Name | Rule (simplified) | Line |
|---|---|---|---|
| 6 | TT cutoff | deep-enough entry with matching bound returns | 893 |
| 8 | Razoring | all-node and eval < alpha − 342·depth: return qsearch | 1016 |
| 9 | Reverse futility | eval − margin(depth) ≥ beta: return a blend of beta and eval | 1021 |
| 10 | **Null-move pruning** | skip our move (`do_null_move`), search at depth − (7 + depth/3 + ...). If it still fails high, the position is too good: cut | 1037 |
| 11 | Internal iterative reduction | no TT move at depth ≥ 6: depth − 1 | 1084 |
| 12 | ProbCut | a capture whose qsearch, then a shallow search, beats beta + 241: cut | 1090 |
| 15 | Move-count / futility / SEE pruning | skip late quiets, quiets whose eval + margin ≤ alpha, losing captures | 1196 |
| 16 | **Singular extension** | if every move except the TT move fails low against ttValue − margin at half depth, the TT move is "singular": extend +1..+3. If another move fails high: **multi-cut**, return. Otherwise a negative extension (−3) | 1265 |
| 18 | **Late move reductions** | later moves searched at reduced depth with a null window. `r` comes from `reductions[d]·reductions[moveCount]` (log-log, `search.cpp:79`) with ~15 history and node-type terms in 1/1024 ply units | 1344 |
| 19-20 | PVS re-search | full depth if LMR fails high, full window at PV nodes | 1429-1458 |

**Quiescence search** (`qsearch`, `search.cpp:1690`) runs when depth reaches 0. Stopping in the
middle of a capture sequence would give nonsense evals (the "horizon effect"). So qsearch takes
the static eval as a floor ("stand pat"). If that already beats beta, it returns (`:1781`).
Otherwise it searches only captures, queen promotions and, in check, evasions. It prunes
captures that cannot reach alpha (`futilityBase = eval + 306`) and captures with SEE < −74.

### Experiment: counting what fires (instrumented build)

I added counters to `search.cpp` and `nnue_accumulator.cpp` in a scratch copy and built it as
avx2. The counters are printed by a static destructor. `bench` (51 positions, depth 13, Hash 16)
still printed `Nodes searched: 1556650`, so the counters did not change the search:

| Counter | Count | Ratio |
|---|---|---|
| `search()` entries | 1,203,393 | |
| `qsearch()` entries | 479,721 | 28% of all node visits |
| fail highs (beta cutoffs) | 237,779 | |
| ... on the first move searched | 207,246 | **87.2%** of cutoffs |
| null-move searches / cutoffs | 39,057 / 20,778 | 53% succeed |
| reverse futility returns (Step 9) | 587,804 | 49% of `search()` entries |
| razoring returns | 19,487 | 1.6% |
| ProbCut returns | 34,653 | 2.9% |
| LMR reduced searches / re-searched at full depth | 808,455 / 19,381 | 2.4% re-searched |
| PVS full-window re-searches | 4,676 | |
| singular tests / extended / multi-cut / negative ext. | 34,284 / 15,638 / 12,397 / 5,904 | 46% / 36% / 17% |

87% of cutoffs come from the first move tried. That is what lets 49% of nodes return on the
static eval alone and lets reduced searches be trusted 97.6% of the time. Together these give
the EBF of ~1.6 in section 3.

## 6. NNUE: an efficiently updatable neural network

Stockfish's classical hand-written evaluation was removed in 2023 (`af110e02`, "Remove
classical evaluation"). The only evaluation is now a
neural network (`Eval::evaluate`, `evaluate.cpp:48`), followed by small search-dependent scaling
(`scale_evaluation`, `:60-88`). The scaling adds optimism, material scaling and 50-move-rule
damping. NNUE ("ƎUИИ", introduced by Yu Nasu in 2018 for shogi; from memory) is fast because of two ideas (nnue-pytorch
`docs/nnue.md`):

1. **Huge, sparse, binary first layer.** Inputs are features like "white knight on f3, with our
   king in bucket 13". Each is 0 or 1, and only ~30-150 of ~132,000 are on. The first layer is a
   sum of the weight **rows** of the active features: no multiplications.
2. **A move changes only a few features.** So the first layer's output, the **accumulator**, is
   updated by subtracting the rows that turned off and adding the rows that turned on. The
   expensive layer becomes a few vector adds. The layers after it are tiny.

**The architecture now** (`nnue_architecture.h`, "SFNNv19"; the engine prints `(131952, 1024, 32,
32, 1)`):

| Part | Size | Type | Notes |
|---|---|---|---|
| K32H3 piece-square features | 3 × 32 × 704 = 67,584 | int8 weights | own king square in one of 32 buckets (board mirrored so the king is on files e-h) × 704 piece-squares (10 piece planes + 1 shared king plane, × 64) × 3 "heavy material" blocks: no rook or queen, rook or queen, enemy queen present (`features/k32h3.h`) |
| FullThreats features | 59,808 | int8 weights | (attacker, its square, attacked piece, its square) pairs: "the knight on f3 attacks the pawn on e5" (`features/full_threats.h`), added in SFNNv10, 2025-11 (`8e5392d7`) |
| PP_3Wide pawn-pair features | 96·95/2 = 4,560 | int8 weights | pairs of pawns near each other (`features/pp_3wide.h`) |
| Accumulator | 2 perspectives × 1,024 | int16 | one for the side to move, one for the other side |
| Transform | 2 × 1,024 int16 → 1,024 | uint8 | per view: clamp both 512-halves to [0,255], multiply pairwise, ÷512 (`nnue_feature_transformer.h:419-427`) |
| Layer stacks | 32 | | picked by (pieces − 1)/4 × 4 + which sides have a queen |
| fc_0 | 1,024 → 32 | int8 × uint8 → int32 | sparse input: skips zero chunks |
| activations | 32 → 64 | | squared clipped ReLU and clipped ReLU, concatenated |
| fc_1, fc_2 | 64 → 32, 128 → 1 | int8 | plus a skip term from fc_0 |

The parameter count matches the file. 69,206,016 + 61,243,392 + 4,669,440 int8 first-layer
weights + 2,048 bias bytes + 32 × 35,204 bytes for the stacks = 136,247,424 bytes. The `.nnue`
file is 136,247,652 bytes; the 228-byte difference is headers and the description string.

```mermaid
flowchart TD
    pos["position + side to move"] --> f1["K32H3: about 30 active piece-square features"]
    pos --> f2["FullThreats: about 30-100 active attack pairs"]
    pos --> f3["PP_3Wide: active pawn pairs"]
    f1 --> accw["accumulator, our view<br/>int16 x 1024"]
    f2 --> accw
    f3 --> accw
    f1 --> accb["accumulator, their view<br/>int16 x 1024"]
    f2 --> accb
    f3 --> accb
    accw --> tr["clamp 0..255, pairwise multiply<br/>uint8 x 1024 (512 per view)"]
    accb --> tr
    tr --> sel{"layer stack 0..31<br/>by piece count and queens"}
    sel --> l1["fc_0 1024 to 32<br/>int8 weights, VNNI dpbusd, skip zero inputs"]
    l1 --> a1["SqrCReLU + CReLU: 64"]
    a1 --> l2["fc_1 64 to 32"]
    l2 --> l3["fc_2 128 to 1, + skip from fc_0"]
    l3 --> v["eval in internal units, then scale_evaluation"]
```

**Quantization** (cf. [52-llama-cpp.md](52-llama-cpp.md), which uses the same int8 dot-product
idea with per-block scales). First-layer weights are int8 and are widened to int16 when added
(`apply_feature_single`, `nnue_accumulator.cpp:349`). The nnue-pytorch docs say storing threat
weights as int8 sped accumulation up by ~5% on x86 and ~10% on ARM, because accumulation is
memory-bound. The later layers multiply uint8 activations by int8 weights into int32 sums
with `vpdpbusd` (AVX-512 VNNI) or `vpmaddubsw` + `vpmaddwd` (AVX2) (`simd.h:341-380`). The
1024 → 32 layer first lists which 4-byte input chunks are nonzero and only touches those
weight columns (`affine_transform_sparse_input.h:203-245`). After the clamp and pairwise
multiply, many activations are 0.

**The accumulator stack** (`nnue_accumulator.{h,cpp}`). Each `do_move` records a `DirtyPiece`
(what moved), a `DirtyThreats` list (threat pairs that appeared or vanished, built by
`Position::update_piece_threats`) and pawn-pair changes (`types.h:299-358`). Nothing is
computed yet. That happens **lazily** in `evaluate`. `find_last_usable_accumulator` walks back to
the newest computed accumulator. It stops early at a move where the king changed bucket and so
every feature changed. It then applies the diffs forward ply by ply. For each 1,024-wide tile it
loads the old int16 values into registers once, subtracts and adds all changed rows, and stores
once (`apply_combined`, `:533`). If a refresh is needed, it uses an **AccumulatorCache** ("Finny
tables", after Koivisto's author Luecx). This keeps, per (block, king square, perspective), the
last accumulator computed there and its board. A refresh then only diffs against that board
(`update_accumulator_refresh_cache`, `:891`). Threat features are re-added from scratch.

```mermaid
sequenceDiagram
    participant S as search
    participant P as Position
    participant A as AccumulatorStack
    participant N as Network
    S->>P: do_move(e2e4)
    P->>A: push: DirtyPiece, DirtyThreats, pawn pairs (no math yet)
    S->>P: do_move(c7c5)
    P->>A: push
    S->>N: evaluate(pos)
    N->>A: find last computed accumulator
    A->>A: apply diffs forward: subtract and add int8 rows, int16 sums
    A-->>N: two int16 x 1024 accumulators
    N->>N: transform, pick stack, 3 small layers
    N-->>S: score
    S->>P: undo_move: pop, nothing to recompute
```

### Experiment: the `eval` command

The `eval` command no longer prints the old per-piece breakdown. With no PSQT term left, the
network outputs one number per layer stack. The table shows what each of the 32 stacks would
say. Same middlegame position, Black to move, 25 pieces, both queens on:

```
|  2         |  + 15.24   |
|  25        |  -  2.57   |
|  26        |  +  0.20   |
|  27        |  -  1.37   | <-- this bucket is used        (27 = (25-1)/4 * 4 + 3)
|  30        |  +  1.54   |
NNUE evaluation          -414 (side to move, internal units)
NNUE evaluation        +1.37 (white side)
Final evaluation      +1.66 (white side) [with scaled NNUE, ...]
```

(Excerpt of 32 rows.) Stacks trained for other material counts give nonsense (+15 for an
endgame stack). The selection matters. `scale_evaluation` moved +1.37 to +1.66. The search
(section 3) settled at −0.20 for Black, i.e. +0.20 for White: the static eval was too optimistic
about White here.

### Experiment: how much work is one incremental update?

The instrumented build counted, over `bench` (1.56 M nodes):

| Event | Count | Per event |
|---|---|---|
| incremental updates (one perspective, one ply) | 1,591,577 | 1.01 rows added + 1.40 removed (piece-square), 3.45 added + 4.69 removed (threats) |
| refreshes (king changed bucket or block) | 167,979 (9.5% of updates) | 6.0 piece-square rows from the Finny cache diff + 13.5 threat rows from scratch |

So a typical update touches **~10.5 rows of 1,024 int8 = ~10.5 KB of weights**, plus the 2 KB
accumulator in and out, for each perspective. Threats dominate: 77% of the changed rows. A
quiet move on a 1-2 piece-square diff disturbs about 8 attack relations. On AVX-512, one row is
16 zmm loads. Most of the cost is memory traffic over a 136 MB weight file that does not fit in
any cache.

### Experiment: where the time goes (`perf`, cpu-clock)

`perf record -e cpu-clock -g ./sf-avx512icl bench 16 1 13`, flat profile by symbol:

| Symbol | Self % |
|---|---|
| `apply_combined` (incremental accumulator update) | 22.6 |
| `NetworkArchitecture::propagate` (layers after the accumulator) | 8.8 |
| `search<NonPV>` | 8.1 |
| `update_accumulator_refresh_cache` | 6.3 |
| `Search::Worker::clear` (zeroing histories per `ucinewgame`, a bench artifact) | 3.8 |
| `MovePicker::generate_and_score<QUIETS>` | 3.1 |
| `hash_bytes` (network checksum at load, a bench artifact) | 3.0 |
| `Position::update_piece_threats<true>` | 2.9 |
| `update_accumulator_incremental_both`, `Network::evaluate` | 2.8, 2.8 |
| `partial_insertion_sort`, `Position::do_move` | 2.5, 2.5 |
| `TranspositionTable::probe` | 2.0 |
| `Position::see_ge` | 1.8 |

The NNUE functions add up to **~45%** of samples. Including the threat bookkeeping in
`Position` it is ~50%. About 8% is start-up work that a real game does once. Search logic,
move generation, ordering and the TT share the remaining ~40%. `perft` (no evaluation) runs at
~10 M make+generate steps/s, but search runs at ~1 M nodes/s. That 10x gap is everything a search node
does beyond making a move and listing replies. By this profile, NNUE is about half of it.

### Experiment: what SIMD buys, `bench` per ARCH

`stockfish bench` = 51 built-in positions, depth 13, Hash 16, 1 thread. Six interleaved rounds.
All six builds printed **Nodes searched: 1556650**, identical, and also the `Bench: 1556650`
recorded in the commit message. "Best" is the lowest `Total time` the engine reported. "CPU" is
the median user CPU time of the process, ~0.13 s of which is start-up.

| ARCH | SIMD used by NNUE | Slider attacks | Best time (ms) | Nodes/s (best) | Median CPU (s) | vs SSE2 |
|---|---|---|---|---|---|---|
| x86-64 | SSE2 | magic | 3,342 | 465,800 | 3.70 | 1.00 |
| sse41-popcnt | SSE4.1, SSSE3 | magic | 2,035 | 764,900 | 2.29 | 1.64 |
| avx2 | AVX2 | dual HQ | 1,699 | 916,200 | 1.95 | 1.97 |
| bmi2 | AVX2 (+BMI2 codegen) | dual HQ | 1,653 | 941,700 | 1.88 | 2.02 |
| avx512 | AVX-512 | dual HQ | 1,452 | 1,072,100 | 1.62 | 2.30 |
| avx512icl | AVX-512 + VNNI + VBMI2 | dual HQ | 1,373 | 1,133,800 | 1.56 | **2.43** |

```mermaid
xychart-beta
    title "bench nodes per second (thousands)"
    x-axis ["sse2", "sse41", "avx2", "bmi2", "avx512", "avx512icl"]
    y-axis "k nodes/s" 0 --> 1200
    bar [466, 765, 916, 942, 1072, 1134]
```

The same search gets 2.4x faster from instruction-set choices alone. SSE2 lacks `pmaddubsw` and
POPCNT. AVX2 doubles vector width and brings the SIMD slider attacks. AVX-512 doubles width again
for accumulator updates, and VNNI fuses the int8 dot product. avx2 vs bmi2 is within noise:
since `99489f57` the bmi2 build differs only in compiler code generation (`-mbmi2`), not in
algorithm.

## 7. Lazy SMP: threads that share only a hash table

Stockfish's parallel search is **Lazy SMP**. Every thread runs the **whole** iterative-deepening
search on the same root position (`Worker::start_searching` for each thread, `thread.cpp:410`).
They do not divide the tree. They cooperate only through shared state: the TT, and, per NUMA
node, the pawn and correction histories (`SharedHistories`, `history.h:206`). A thread that has
searched a subtree leaves TT entries that let the other threads cut it instantly. Threads drift
apart on purpose. The aspiration window uses `threadIdx % 8` (`search.cpp:389`), and odd threads
reduce null-move searches one ply less (`:1046`). Timing jitter does the rest. At the end,
`get_best_thread` (`thread.cpp:354-404`) has the threads **vote**. Each thread's best move gets
weight `score − minScore + 14`, with special cases for proven mates. This is not a classic
parallel alpha-beta such as YBWC with split points. It works because the search is so
TT-driven. By CPW's "Lazy SMP" page and Stockfish's own SMP tests it scales well across many
cores, which I could not check on one vCPU. It is also simple and has no locks.

### Experiment: 1, 2 and 4 threads on one vCPU

Same position, Hash 64, `go depth 22`, two rounds:

| Threads | Nodes to depth 22 | Time (ms) | Score (cp) | CPU user (s) |
|---|---|---|---|---|
| 1 | 1,030,902 / 1,030,902 | 1,250 / 1,429 | −20 / −20 | 1.37 / 1.44 |
| 2 | 1,812,424 / 1,669,772 | 1,840 / 2,064 | −28 / −23 | 1.99 / 2.18 |
| 4 | 3,627,682 / 3,346,866 | 4,654 / 4,423 | −27 / −23 | 4.03 / 3.98 |

On one CPU the threads time-slice, so there is no speedup, only overhead: 1.6-1.8x the nodes
with 2 threads, ~3.4x with 4, and time to depth grows with them. Two other effects show. With
threads, results are **no longer deterministic**: node counts and scores differ between the two
rounds. And total nodes per second stays at ~0.8-0.9 M, the single core's rate. On a real
multi-core machine those extra nodes run in parallel. The helpers fill the TT ahead of the main
thread, and the vote picks the deepest, best-scoring result. That is the expected source of
speedup (from the docs and CPW, not measured here).

## 8. Testing: the bench signature, fishtest and SPRT

Stockfish's main test is not unit tests. It is **playing games**, then deciding with statistics
whether a change makes the engine stronger. Contrast this with [04-tigerbeetle-dst.md](04-tigerbeetle-dst.md).
TigerBeetle replays a seeded, deterministic simulation to prove **correctness**. Stockfish already
gets correctness from perft, CI and the `bench` signature. Fishtest exists to measure
**strength**, which no single deterministic run can show.

**The bench signature.** `bench` runs a fixed search over 51 positions. On one thread, node
counts are deterministic, so the total is a fingerprint of the search's behavior. Every commit
message ends with `Bench: <nodes>` or "No functional change". CI checks that the signature
matches on many compilers and platforms. Here all six builds gave 1,556,650, and so did the
instrumented one, which proves the counters did not alter the search.

**Fishtest** (tests.stockfishchess.org) is a volunteer cluster. A patch is pushed to a branch and
submitted. Workers play pairs of games from the same opening, with each side once, between
patch and master. The time controls are **STC** 10 s + 0.1 s per move, then **LTC** 60 s + 0.6 s
(fishtest wiki). Results are counted as a **pentanomial**: the score of each game pair, 0, 0.5,
1, 1.5 or 2. That cancels most opening bias and needs fewer games than counting wins, draws and
losses ("Fishtest mathematics").

**SPRT** (sequential probability ratio test). Rather than playing a fixed number of games, it
updates a log-likelihood ratio (LLR) after each batch. H0 is "the patch is worth elo0" and H1 is
"it is worth elo1". It stops when LLR reaches ln((1−β)/α) = **+2.94** (accept H1) or −2.94
(accept H0), with α = β = 0.05. Elo bounds are in **normalized Elo**, which makes test length
independent of draw rate. Typical bounds, from the commit messages: gainers `<0.00, 2.00>` at
STC and `<0.50, 2.50>` at LTC, and simplifications `<-1.75, 0.25>` ("not worse").

### Experiment: recomputing fishtest's LLR from commit messages

I re-implemented `LLR_normalized_alt` from fishtest's `LLRcalc.py` (12 lines, no scipy) and fed it
the pentanomial counts printed in the commit messages:

| Test | Games | Mean score | Normalized Elo (naive MLE) | My LLR | Reported LLR |
|---|---|---|---|---|---|
| SFNNv19 net, STC `<0,2>` | 46,144 | 0.5035 | +4.84 | 2.94 | 2.94 |
| SFNNv19 net, LTC `<0.5,2.5>` | 41,256 | 0.5039 | +5.80 | 2.94 | 2.94 |
| SFNNv19 cleanups, STC `<-1.75,0.25>` | 72,704 | 0.5011 | +1.70 | 2.95 | 2.95 |
| legal movegen, STC `<0,2>` | 207,232 | 0.5013 | +1.85 | 2.93 | 2.93 |
| legal movegen, LTC `<-1.75,0.25>` | 163,212 | 0.5002 | +0.34 | 2.94 | 2.94 |

All five match to two decimals. Note the scale. The new network won **0.35%** more points over
46,144 games. Legal move generation needed 207,232 games to show +0.13%. Most of Stockfish's
progress is many such small steps, each accepted only after tens of thousands of games. That is
why "speedups" also go through fishtest: per the wiki, about 0.25% more nodes/s gives a 50%
chance to pass STC.

## Things that make Stockfish special

- **Hand-tuned constants, all tested by games.** `search.cpp` holds hundreds of integers
  (`342 * depth`, `47 * delta / 128`, `-14000`). Each was tuned with SPSA on fishtest and kept
  only if SPRT passed. The comments mark parameters known to scale with time control ("(*Scaler)").
- **A deterministic fingerprint for every commit.** `Bench: 1556650` ties the source to its exact
  search tree. It is reproduced here by six differently compiled builds.
- **The data structures follow the hardware, and change when it does.** PEXT arrived in 2014 and
  went out in 2026 for a 512-byte table plus SIMD. The TT keeps three entries per 32-byte cluster
  with 21-bit keys matched by SWAR. The int8 weights exist because accumulation is memory-bound.
- **A search that mostly does not search.** EBF ~1.6 against 48 legal moves. 87% of cutoffs come
  on the first move, half of all nodes return on a static-eval test, and 98% of reduced searches
  are trusted.
- **An evaluation designed around the move.** The 136 MB network's first layer is never
  computed in full. Each move adds and subtracts ~10 rows, which is half the CPU time.
- **Parallelism by sharing, not splitting.** Lazy SMP threads each run the whole search and
  cooperate only through a lock-free hash table and a vote.

## Where to start reading

1. `src/search.cpp:742-1690`: `search()`. Read the "Step N" comments in order, then `qsearch`
   (`:1690`) and `iterative_deepening` (`:282`, aspiration windows at `:388-455`).
2. `src/movepick.cpp:186-345`: how moves are scored and staged. Then `src/history.h:55-146`.
3. `src/position.cpp`: `do_move` (`:787`), `update_slider_blockers` (`:627`), `legal` (`:669`),
   `see_ge` (`:1353`), Zobrist init (`:119`).
4. `src/movegen.cpp:106-276`: legal generation with pin masks. Then `src/perft.h`.
5. `src/attacks.h:72-170` and `src/attacks.cpp`: the three slider-attack schemes.
6. `src/tt.cpp:38-145` (entry layout, `write`) and `:271-306` (`probe`, SWAR match).
7. `src/nnue/nnue_architecture.h`, then `nnue_accumulator.cpp:99-175` (lazy stack) and
   `:533-608` (`apply_combined`), `nnue_feature_transformer.h:263-430` (transform), and
   `features/k32h3.h`, `features/full_threats.h`.
8. `src/thread.cpp:354-404` (`get_best_thread`).
9. Docs: nnue-pytorch `docs/nnue.md` (the clearest NNUE explanation anywhere), CPW pages on
   alpha-beta, PVS, LMR, null move, Lazy SMP and magic bitboards, and the fishtest wiki
   ("Creating my first test", "Fishtest mathematics").
10. Try it (~45 CPU-seconds per build, peak 383 MB during the LTO link):
    ```bash
    git clone --depth 1 https://github.com/official-stockfish/Stockfish && cd Stockfish/src
    make -j1 build ARCH=x86-64-avx2          # downloads the 136 MB net and embeds it
    ./stockfish bench                         # Nodes searched must equal the commit's Bench:
    printf 'position startpos\ngo perft 6\nquit\n' | ./stockfish | tail -2
    printf 'position fen r3r1k1/2p2ppp/p1p1bn2/8/1q2P3/2NPQN2/PPP3PP/R4RK1 b - - 2 15\neval\n' | ./stockfish
    ```

Related notes: [34-cpu.md](34-cpu.md) (POPCNT/PEXT-class instructions, caches, SIMD, branch
prediction), [52-llama-cpp.md](52-llama-cpp.md) (int8 quantized dot products, VNNI),
[04-tigerbeetle-dst.md](04-tigerbeetle-dst.md) (a testing culture built on deterministic
simulation instead of statistics), [35-allocators.md](35-allocators.md) (large pages and RSS).

---

[← 79. PyTorch](79-pytorch.md) · [Index](README.md) · [81. Emulators →](81-emulators.md)

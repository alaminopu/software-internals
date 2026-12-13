# TeX: one Pascal program, frozen since 1990, that still sets type better than most

Source read: `tex.web` from CTAN (`systems/knuth/dist/tex/tex.web`, Last-Modified 2021-02-05,
sha256 `c62ab513ef16…`). It is TeX **3.141592653**: `tex.web:193` (§2) has
`@d banner=='This is TeX, Version 3.141592653'`. TeX's source is cited by **section number**
(§), the way Knuth cites it himself, plus the line in `tex.web`. I also read the TeX Live change
file `texk/web2c/tex.ch` and `texk/web2c/web2c/{convert,README}` from `TeX-Live/texlive-source`
at `7390075` (2026-11-02). For the algorithms I used Knuth & Plass, "Breaking Paragraphs into
Lines", *Software—Practice and Experience* 11 (1981) 1119–1184; Liang's thesis "Word
Hy-phen-a-tion by Com-put-er" (Stanford, 1983); and Knuth's "The Future of TeX and METAFONT"
(*TUGboat* 11:4, 1990, p. 489).
Experiments: Debian bookworm `texlive-binaries` 2022.20220321 and `texlive-base` 2022.20230122
(13 packages, about 96 MB installed). The binary prints `TeX 3.141592653 (TeX Live 2022/Debian)`,
the same TeX version as the `tex.web` I read. The C glue around it comes from the 2022 `tex.ch`,
not the 2026 one I read. I also used `tangle`, `weave`, `dvitype`, `tftopl` and `luatex 1.15.0`
from the same package, plus Python 3.11 for my reimplementations. The VM has 1 shared CPU, so
times are best of 5 runs.

## What it is

TeX is a program that turns a text file with markup into a page description. You write
`\hsize=390pt In olden times...` or `$\sum_{k=1}^n k^2$`. TeX decides where every character,
line and page goes, to 1/65536 of a point, and writes a **DVI** ("device independent") file that
lists "put character 65 of font cmr10 at (h, v)". A separate driver turns DVI into PDF,
PostScript or pixels.

Donald Knuth started it in 1977 because the second edition of *The Art of Computer Programming*
came back from phototypesetting looking worse than the first. The version everyone runs, TeX82,
is **one Pascal program of 1,380 numbered sections**. It has not changed in substance since
about 1990. LaTeX, ConTeXt, pdfTeX, XeTeX and LuaTeX are all macro packages on top of it or extended
copies of it.

Analogy: a print shop that gets a manuscript and a style sheet. TeX is the compositor. It reads
the text, follows the macros (the style sheet), puts letters into words and words into lines,
lines into pages, and sends each finished page to the press (DVI). The interesting bit is how
the compositor chooses: **line breaks are chosen for the whole paragraph at once**, while page
breaks are chosen one page at a time.

Size check:

| Thing | Measured |
|---|---|
| `tex.web` (program + documentation interleaved) | 25,010 lines, 1,031,999 bytes, 55 parts, 1,380 sections |
| `tangle` output `tex.p` (the Pascal program) | 6,122 lines, 356,839 bytes, plus `tex.pool` (1,045 strings, 25,916 bytes) |
| `weave` output `tex.tex`, typeset with plain TeX | 37,635 lines, **536 pages** |
| TeX Live's change file `tex.ch` | 5,170 lines, 326 `@x…@y…@z` change blocks |
| `plain.fmt` (dumped memory image with plain macros, 50 fonts, patterns) | 303,344 bytes |

Knuth's own nickname for the parts (*The TeXbook*, ch. 7, and the comments in `tex.web`): the
**eyes** read characters, the **mouth** makes tokens, the **gullet** expands macros, the
**stomach** executes commands and builds lists, and the **bowels** break lines and pages and
write DVI. `tex.web:7108` (§332) says `get_next` "really acts as \TeX's eyes and mouth", and
`tex.web:11819` (§592): "After considering \TeX's eyes and stomach, we come now to the bowels."

```mermaid
flowchart TD
    file["Input file<br/>lines of bytes"] --> eyes["EYES and MOUTH: get_next §341<br/>catcode of each char, state machine<br/>gives tokens: cmd + chr"]
    eyes --> gullet["GULLET: get_x_token §380, expand §366<br/>macros, conditionals, \the, \csname<br/>replaced until only unexpandable tokens remain"]
    gullet --> stomach["STOMACH: main_control §1030<br/>case abs(mode)+cur_cmd<br/>chars, glue, boxes go onto lists in mem"]
    stomach -- "\par" --> lb["line_break §815<br/>Knuth-Plass: best breaks for the whole paragraph"]
    lb -- "line boxes + interline glue + penalties" --> pb["build_page §994<br/>greedy: best break of the current page"]
    pb -- "\box255" --> out["\output routine<br/>user macros: headers, footnotes"]
    out -- "\shipout" --> dvi["ship_out §638, hlist_out §619<br/>DVI commands to file"]
    tfm[("TFM files<br/>widths, kerns, ligatures")] -.-> stomach
    pat[("Hyphenation trie<br/>Liang patterns")] -.-> lb
```

## 1. Literate programming: WEB, tangle, weave, web2c

**The idea.** Knuth wrote TeX as a **literate program**. The file `tex.web` is a sequence of
numbered sections. Each section has some TeX-formatted prose, then optional macro definitions
(`@d`), then a piece of Pascal. Pieces of code have names like
`@<Compute the demerits, |d|, from |r| to |cur_p|@>` and can be used before they are defined,
so the program is written in the order that best explains it, not the order a compiler wants.
Two tools read the same file:

- **tangle** pulls out the code, puts the named pieces in place, expands macros, and writes
  compact Pascal `tex.p`. All string constants go into a separate pool file, because Pascal of
  1982 had no good strings.
- **weave** writes `tex.tex`: the prose and pretty-printed code, with cross-references and an
  index. TeX then typesets it. This is how the book *TeX: The Program* (Volume B) is made.

You do not edit `tex.web`. The header says (`tex.web:3-5`): "Modifications are permitted, but
only if the resulting file is not named tex.web. (The WEB system provides for alterations via
an auxiliary file; the master file should stay intact.)" That auxiliary file is a **change file**:
blocks of `@x old lines @y new lines @z`. tangle and weave apply them on the fly.

TeX Live does not use a Pascal compiler. `tex.ch` (5,170 lines) adapts TeX to C and adds
dynamic memory sizes, file-name searching (kpathsea), `\write18` and so on. Then **web2c**
translates the tangled Pascal into C. Its README: "The convert shell script is the thing that
actually gets invoked from the Makefile. It runs web2c, fixwrites, and splitup in turn, plus
various sed nonsense. web2c parses Pascal and outputs C".

```mermaid
flowchart TD
    web["tex.web<br/>25,010 lines, 1,380 sections"] --> tangle["tangle"]
    ch["tex.ch, TeX Live change file<br/>326 @x @y @z blocks"] --> tangle
    tangle --> p["tex.p (Pascal)<br/>+ tex.pool (strings)"]
    p --> conv["web2c/convert:<br/>web2c (Pascal to C), fixwrites, splitup"]
    conv --> c["C files"] --> cc["C compiler + kpathsea library"] --> bin["tex binary"]
    web --> weave["weave"]
    ch -.-> weave
    weave --> doc["tex.tex<br/>37,635 lines"] --> tex2["tex + webmac.tex"] --> book["536-page DVI:<br/>TeX: The Program"]
```

**Experiment.** I ran both tools on the CTAN `tex.web` with no change file:

```
$ tangle tex.web            # 0.02 s
1045 strings written to string pool file.
(No errors were found.)
$ head -c 300 tex.p
{4:}{9:}{$C-,A+,D-}{[$C+,D+]}{:9}program TEX;label{6:}1,9998,9999;
{:6}const{11:}memmax=30000;memmin=0;bufsize=500;errorline=72;
halferrorline=42;maxprintline=79;stacksize=200;maxinopen=6;fontmax=75;
$ weave tex.web             # 0.04 s
$ tex -fmt=plain tex.tex    # 0.20 s user
Output written on tex.dvi (536 pages, 2832168 bytes).
```

Things to notice:

- The tangled Pascal is unreadable on purpose: no line structure, underscores removed
  (`mem_max` becomes `memmax`). The `{4:}{9:}…{:9}` comments are **section numbers**, so an
  error in `tex.p` can be traced back to a § in the book.
- The constants are tiny: `memmax=30000` words of main memory, `bufsize=500`. These are the
  1982 defaults in §11. TeX Live's `tex.ch` turns them into runtime variables
  (`@!inf_main_memory = 3000;` and `@!sup_main_memory = 256000000;`, `tex.ch:242-243`).
  `kpsewhich -var-value main_memory` gives **5000000** on this install.
- TeX typesets its own 536-page source in 0.2 s of CPU.

## 2. Data structures: one big `mem` array of boxes, glue, kerns and penalties

**The idea.** TeX does not use Pascal's `new`. All dynamic data lives in one array,
`mem : array[mem_min..mem_max] of memory_word` (`tex.web:2566`, §116). A `memory_word` (§113) is
a variant record: an integer, a glue ratio, two halfwords, or four quarterwords. A "pointer" is
an index into `mem`. The array has two areas (§116):

- **low memory**, variable-size nodes, allocated by `get_node` (§125) with a rover over a
  free list;
- **high memory**, one-word nodes, allocated from an `avail` stack. **Character nodes** live here:
  one word holds font, character and `link`. `is_char_node(#) == (#>=hi_mem_min)` (§134), so the
  type test is a single compare, with no type field.

Knuth measured the cost (§116): "the present implementation of \TeX\ tends to spend about 9% of
its running time allocating nodes, and about 6% deallocating them".

Everything on a page is a node in a linked list. These are the ones that matter for this note:

| Node | type | Size (words) | Fields | Section |
|---|---|---|---|---|
| char | none (in high mem) | 1 | font, character, link | §134 |
| hlist / vlist (a box) | 0 / 1 | 7 (`box_node_size`) | width, depth, height, shift, list_ptr, glue_order, glue_sign, glue_set | §135, §137 |
| rule | 2 | 4 | width, depth, height | §138 |
| ins (insertion) | 3 | 5 | box number, height, split_top_skip, ins_ptr | §140 |
| ligature | 6 | 2 | the ligature char + the list of original chars | §143 |
| disc (discretionary) | 7 | 2 | pre_break, post_break, replace_count | §145 |
| glue | 10 | 2 | pointer to a shared **glue_spec** (width, stretch, shrink, orders, ref count; 4 words) | §149, §150 |
| kern | 11 | 2 | width; subtype normal (from the font) or explicit | §155 |
| penalty | 12 | 2 | penalty value; 10000 = never break, −10000 = must break | §157 |

The design idea from Knuth & Plass is that **three primitives describe all of typesetting**:
*boxes* (things with fixed size), *glue* (space with a natural width that can stretch and
shrink) and *penalties* (the cost of breaking at a point). Kerns are glue that can't stretch.
A discretionary is "here is a possible break, with different text if you break here".

Glue specs are **shared and reference counted**: `glue_ref_count(#) == link(#)` (§150). Every
interword space in a paragraph points to the same spec, so 100 spaces cost 100 two-word glue
nodes and one spec.

```mermaid
flowchart TD
    box["hlist node, 7 words<br/>width 60pt, height 8.14pt<br/>glue_set 21.46523, glue_order fil"] -- list_ptr --> O["char node: cmr10 O<br/>1 word"]
    O -- link --> lig["ligature node: cmr10 char 14 (ffi)<br/>keeps the original f, f, i"]
    lig -- link --> c["char c"] --> e["char e"]
    e -- link --> g["glue node, 2 words"]
    g -- glue_ptr --> spec["glue_spec, 4 words, shared<br/>3.33333pt plus 1.66666pt minus 1.11111pt<br/>ref count = number of users"]
    g -- link --> m["math node (mathon)"] --> rest["... x, superscript box, mathoff,<br/>glue 0pt plus 1fil"]
```

**Experiment: `\showbox`.** `\tracingonline=1` sends diagnostics to the terminal, and
`\showboxdepth`/`\showboxbreadth` control how much of the tree is printed:

```tex
\tracingonline=1 \showboxdepth=5 \showboxbreadth=100
\setbox2\hbox to 60pt{Office $x^2$\hfil}  \showbox2
```

```
> \box2=
\hbox(8.14003+0.0)x60.0, glue set 21.46523fil
.\tenrm O
.\tenrm ^^N (ligature ffi)
.\tenrm c
.\tenrm e
.\glue 3.33333 plus 1.66666 minus 1.11111
.\mathon
.\teni x
.\hbox(4.51111+0.0)x4.48613, shifted -3.62892
..\sevenrm 2
.\mathoff
.\glue 0.0 plus 1.0fil
```

"ffi" became one ligature character (code 14 in cmr10), as the font's lig/kern program says.
The superscript is a box in the 7-point font, shifted up 3.63pt. The box is 60pt wide because I
asked for that, and the `\hfil` glue stretched by 21.47pt to fill it.

The same at the paragraph level, `\showboxdepth=1`, for a paragraph set at `\hsize=120pt`:

```
\vbox(42.94444+0.0)x120.0
.\hbox(6.94444+0.0)x120.0, glue set - 1.0 []
.\penalty 250
.\glue(\baselineskip) 5.05556
.\hbox(6.94444+1.94444)x120.0, glue set 1.2039 []
.\glue(\baselineskip) 3.11111
.\hbox(6.94444+1.94444)x120.0, glue set 0.94997 []
.\penalty 250
.\glue(\baselineskip) 3.11111
.\hbox(6.94444+0.0)x120.0, glue set 21.83318fil []
```

A paragraph becomes a vertical list: one hbox per line, `\baselineskip` glue chosen so the
baselines are 12pt apart, and penalties between lines. The `250` is plain's `\clubpenalty=150`
(after the first line) or `\widowpenalty=150` (before the last) plus `\brokenpenalty=100`,
because those lines end with a hyphen ("wish-", "daugh-"). "glue set - 1.0" on line 1 means the
glue shrank by its full amount and still did not fit. That line is overfull. Section 4 shows why
TeX accepted it.

## 3. Eyes, mouth and gullet: catcodes and macro expansion

**The idea.** TeX has no fixed syntax. Each of the 256 characters has a **category code**
(catcode, §207) that the mouth looks up while it reads:

| catcode | meaning | plain TeX default |
|---|---|---|
| 0 | escape (starts a control sequence) | `\` |
| 1 / 2 | begin / end group | `{` `}` |
| 3 | math shift | `$` |
| 4 | alignment tab | `&` |
| 5 | end of line | `^^M` (return) |
| 6 | macro parameter | `#` |
| 7 / 8 | superscript / subscript | `^` `_` |
| 9 | ignored | `^^@` |
| 10 | space | space, tab |
| 11 | letter | `A`–`Z`, `a`–`z` |
| 12 | other | digits, punctuation |
| 13 | active (a one-character macro) | `~` |
| 14 | comment | `%` |
| 15 | invalid | `^^?` |

`get_next` (§341) is a small state machine with three states (§303): `mid_line`,
`skip_blanks` and `new_line`. The comment there explains the trick: "if we add the state code
to the next character's command code, we get distinct values. For example, `mid_line+spacer`
stands for the case that a blank space character occurs in the middle of a line". So one
`case` over `state+cat` handles all combinations.

```mermaid
flowchart LR
    NL(["new_line<br/>start of a line, spaces ignored<br/>an end of line here (empty line) emits \par"])
    ML(["mid_line<br/>normal state"])
    SB(["skip_blanks<br/>spaces ignored"])
    NL -- "letter or other char" --> ML
    ML -- "space: emits ONE space token<br/>or a control word was read" --> SB
    ML -- "end of line:<br/>emits a space" --> NL
    SB -- "letter or other char" --> ML
    SB -- "end of line:<br/>emits nothing" --> NL
```

This is why two spaces count as one, a blank line means `\par`, and the space after `\foo` is
swallowed.

A **token** is a packed integer: `cmd*256+chr` for a character, or `cs_token_flag+` the
control sequence's hash location (§289). Once a character becomes a token, its catcode is
fixed. Changing `\catcode` later does not change tokens already read. That is the root of most
"catcode puzzles" in LaTeX (`\verb` can't be used inside a macro argument, for example).

The **gullet** is `get_x_token` (§380). It calls `get_next` and, while the token is
expandable, calls `expand` (§366). `expand` handles conditionals, `\expandafter`, `\csname`,
`\the`, `\noexpand`, `\input`, and calls `macro_call` (§389) for user macros. `macro_call`
matches the parameter text, collects the arguments, and pushes the macro body on the input
stack as a token list. The stomach (`main_control`, §1030) only sees what comes out of the
gullet:

```pascal
big_switch: get_x_token;
reswitch: @<Give diagnostic information, if requested@>;
case abs(mode)+cur_cmd of
hmode+letter,hmode+other_char,hmode+char_given: goto main_loop;
```

`mode` is vertical, horizontal or math (negative for "inner" versions). Adding it to the command
code again gives one big `case` over (mode, command).

**Experiment.**

```tex
\tracingonline=1
\def\twice#1{#1#1}
\edef\x{\twice{ab}\twice c}\show\x
{\tracingmacros=1 \tracingcommands=2 \setbox0\hbox{\twice{ok}}}
\catcode`\|=0 |show|x
|catcode`|[=1 |catcode`|]=2 |def|y[brackets work as braces]|show|y
\def\z{\catcode`\Q=13 Q}\show\z
\message{catcode of Q is \the\catcode`\Q, of backslash \the\catcode`\\, ...}
\show~
```

```
> \x=macro:
->ababcc.
{vertical mode: \setbox}
\twice #1->#1#1
#1<-ok
{restricted horizontal mode: the letter o}
{end-group character }}
> \x=macro:                      <- shown with | as the escape char
->ababcc.
> \y=macro:
->brackets work as braces.
> \z=macro:
->\catcode `\Q =13 Q.
catcode of Q is 11, of backslash 0, of percent 14, of tilde 13
> ~=macro:
->\penalty \@M \ .
```

- `\edef` runs the gullet at definition time, so `\x` stores `ababcc`, not the call.
- `\tracingmacros` shows the gullet (`#1<-ok`). `\tracingcommands` shows what reaches the
  stomach: `the letter o`, `end-group character }`.
- After ``\catcode`\|=0``, `|` works as an escape character. After making `[` and `]` catcode 1
  and 2, they delimit a macro body. The syntax really is data.
- In `\z`, the `Q` was read as a **letter** token (catcode 11) when `\def` read the body. Running
  `\z` later changes the catcode table, but the `Q` token stored in `\z` stays a letter.
- `~` is an active character. plain.tex defines it as a no-break space: `\penalty10000` and
  then a space.

## 4. Line breaking: Knuth–Plass total fit

This is TeX's best-known algorithm, in parts 38–39 (§813–890). §813 says: "the line-breaking
problem can be regarded as a special case of the problem of computing the shortest path in an
acyclic network". The paper (Knuth & Plass 1981) has the long version. It uses the Grimm "Frog
King" paragraph as its running example, so I used the same text.

### The model

A paragraph is a list of boxes, glue and penalties. A **legal breakpoint** is (§866):

- glue, if the node before it is not discardable (a char, box or discretionary);
- a penalty below 10000;
- a discretionary (a hyphenation point, or an explicit `-`);
- a math-off node or an explicit kern followed by glue.

If you break a line between breakpoints *a* and *b*, the line's natural width *L*, its total
stretch *Y* and shrink *Z* are known. The **adjustment ratio** is r = (hsize − L)/Y when
stretching, or (L − hsize)/Z when shrinking. The **badness** is about 100·r³. TeX computes it in
integers so every machine gets the same result (§108):

```pascal
begin if t=0 then badness:=0
else if s<=0 then badness:=inf_bad
else  begin if t<=7230584 then  r:=(t*297) div s {$297^3=99.94\times2^{18}$}
  ...
  if r>1290 then badness:=inf_bad {$1290^3<2^{31}<1291^3$}
  else badness:=(r*r*r+@'400000) div @'1000000;
```

A line that has to shrink more than its shrink is "infinitely bad" (`inf_bad+1`, overfull).
Every line also gets a **fitness class** (§817): `very_loose_fit=0` (b > 99, stretching),
`loose_fit=1` (b > 12, stretching), `decent_fit=2`, and `tight_fit=3` (b > 12, shrinking).

The cost of a line is its **demerits**, `tex.web:16900` (§859):

```pascal
begin d:=line_penalty+b;
if abs(d)>=10000 then d:=100000000@+else d:=d*d;
if pi<>0 then
  if pi>0 then d:=d+pi*pi
  else if pi>eject_penalty then d:=d-pi*pi;
if (break_type=hyphenated)and(type(r)=hyphenated) then
  if cur_p<>null then d:=d+double_hyphen_demerits
  else d:=d+final_hyphen_demerits;
if abs(fit_class-fitness(r))>1 then d:=d+adj_demerits;
end
```

So the cost is (10 + b)² + penalty², plus 10000 for two hyphenated lines in a row
(`\doublehyphendemerits`), plus 10000 if a very loose line sits next to a decent or tight one
(`\adjdemerits`). Squaring makes one awful line cost more than several mediocre ones. TeX picks
the breaks with the **fewest total demerits** over the whole paragraph. Only lines with
b ≤ threshold are allowed (feasible). The threshold is `\pretolerance=100` on the first pass
and `\tolerance=200` on the second (section 5).

### The algorithm: an active list and dynamic programming

TeX walks the paragraph once, left to right. It keeps an **active list** of breakpoints that
could still start the next line. Each active node stores (§819) the position, the line number,
the fitness class of the line that ended there, and the best total demerits to get there, plus
a pointer to a **passive node** that remembers where the previous break was. At every legal
breakpoint `cur_p`, `try_break` (§829):

1. For each active node *r*: compute the line from *r* to `cur_p` and its badness *b*.
2. If the line is overfull (b > 10000), *r* can never start a feasible line to the right
   either, so **deactivate** it.
3. If b ≤ threshold, the break is feasible. Compute demerits *d*. Keep the best
   `total(r) + d` **separately for each fitness class** (`minimal_demerits[fit_class]`, §855).
4. After the loop, create up to four new active nodes at `cur_p`, one per fitness class whose
   best is within `\adjdemerits` of the overall best (§836).

That is dynamic programming over states (position, fitness class). It keeps 4 states per
position, not 1, because the next line's `\adjdemerits` depend on the class of this line.
Widths are not stored as absolute sums. TeX keeps **delta nodes** between active nodes with
width differences (§813: "arithmetic overflow is avoided by using 'delta distances' instead of
keeping track of the total distance from the beginning of the paragraph"). At the end,
`try_break(eject_penalty,hyphenated)` (§873) forces a final break, TeX takes the active node
with the fewest total demerits, and `post_line_break` (§877) follows the passive pointers back
and cuts the list into lines.

### Experiment: annotate a real `\tracingparagraphs` trace

```tex
\tracingparagraphs=1 \tracingonline=0
\hsize=390pt
\input frog.txt    % "In olden times when wishing still helped one, ..." 112 words
\par\bye
```

The log, with my annotations (`<-`):

```
@firstpass                                          <- \pretolerance=100, no hyphenation yet
[]\tenrm In olden times when wishing still helped one, there lived a king whose
 daughters                                          <- text up to the next feasible break
@ via @@0 b=49 p=0 d=3481                           <- line from the start (@@0) to here:
@@1: line 1.1 t=3481 -> @@0                            badness 49, (10+49)^2 = 3481 demerits.
were                                                   New active node @@1: after line 1,
@ via @@0 b=5 p=0 d=225                                fitness 1 (loose), total 3481
@@2: line 1.2 t=225 -> @@0                          <- "were" fits too, by shrinking: b=5, decent
all beautiful; and the youngest was so beautiful that the sun itself, which has
 seen
@ via @@1 b=2 p=0 d=144
@@3: line 2.2 t=3625 -> @@1                         <- line 2 from @@1: 3481 + 144
so
@ via @@1 b=3 p=0 d=169
@ via @@2 b=30 p=0 d=1600                           <- two ways to reach "so" ...
@@4: line 2.1 t=1825 -> @@2                         <- ... best loose one: via @@2, 225 + 1600
@@5: line 2.2 t=3650 -> @@1                         <- ... best decent one: via @@1, 3481 + 169
...
@ via @@8 b=34 p=0 d=11936                          <- this line shrinks (tight, 3) but @@8
@ via @@9 b=34 p=0 d=1936                              ended a loose (1) line: +10000 \adjdemerits.
...                                                    From @@9 (decent, 2) it is only 44^2 = 1936
@\par via @@35 b=0 p=-10000 d=100                   <- last line: \parfillskip has fil stretch
@@43: line 7.2- t=2660 -> @@35                         so b=0. 12 active nodes reach \par.
```

The full trace has 124 lines: 80 feasible lines (`@ via`) and 43 active nodes (`@@n`). Following
the `->` pointers back from @@43 gives the chosen path: @@0 → @@2 → @@4 → @@10 → @@15 → @@26 →
@@35 → @@43. The `-` after `7.2` in the last line does not mean a hyphen. The final break is
formally of type `hyphenated` (§873), and the trace prints `-` for that type. This is why
`\finalhyphendemerits` works: it applies when the line before the last one ends with a hyphen.

```mermaid
flowchart TD
    s0["@@0 start of paragraph"]
    s0 -- "b=5, d=225" --> k2["@@2 after 'were'<br/>t=225"]
    k2 -- "b=30 loose, d=1600" --> k4["@@4 after 'so'<br/>t=1825"]
    k4 -- "b=1, d=121" --> k10["@@10 after 'great'<br/>t=1946"]
    k10 -- "b=7, d=289" --> k15["@@15 after 'was'<br/>t=2235"]
    k15 -- "b=0, d=100" --> k26["@@26 after 'cool'<br/>t=2335"]
    k26 -- "b=5, d=225" --> k35["@@35 after 'and'<br/>t=2560"]
    k35 -- "last line, d=100" --> e1["@@43 end: TOTAL 2660, chosen"]
    s0 -. "b=49, d=3481" .-> g1["@@1 after 'daughters'<br/>t=3481"]
    g1 -. "b=2, d=144" .-> g3["@@3 after 'seen'<br/>t=3625"]
    g3 -. "b=3" .-> g9["@@9 after 'a'<br/>t=3794"]
    g9 -. "b=1" .-> g14["@@14 after 'day'<br/>t=3915"]
    g14 -. "b=0" .-> g24["@@24 after 'the'<br/>t=4015"]
    g24 -. "b=3" .-> g33["@@33 after 'high'<br/>t=4184"]
    g33 -. "last line, d=100" .-> e2["end: TOTAL 4284<br/>= greedy first-fit"]
```

Solid edges: TeX's chosen path. Dotted edges: the path greedy first-fit takes. Every node on it is
also in TeX's trace, so TeX looked at this solution and found it 1,624 demerits worse. The whole
difference is line 1. Greedy puts "daughters" on line 1 (b=49). TeX squeezes in "were" (b=5)
and pays for it with one loose line 2 (b=30).

### Experiment: a ~110-line Python Knuth–Plass that matches TeX exactly

I wrote `kp.py` (113 lines): the `badness` function from §108 copied as is, the demerits from
§859, fitness classes from §817, deactivation and new active nodes as in §851–§855 and §836,
discretionaries with `replace_count` (§840), the final `try_break(eject_penalty)`, and the
`artificial_demerits` rule for the case where no feasible break exists (§854). The input is
TeX's own node list. I dumped the paragraph with `\showbox` at `\showboxdepth=10` from a
`\vbox` with `\pretolerance=-1` (so the list contains every hyphenation discretionary). Each
character's width in sp comes from `\setbox2\hbox{\char N}\number\wd2`, and glue and kern values
are converted back to sp with TeX's own `round_decimals` (§102). The paragraph is 636 nodes:
111 glues, 37 font kerns, 18 hyphenation discretionaries and 1 explicit one (`lime-tree`).

The script prints its decisions in TeX's `@`/`@@` trace format. I diffed that against TeX's
`\tracingparagraphs` output:

```
390pt: tex 124 lines, py 124, diff lines: 0
250pt: tex 41 lines,  py 41,  diff lines: 0
200pt: tex 88 lines,  py 88,  diff lines: 0      <- first pass fails, second pass with hyphens
300pt: tex 75 lines,  py 75,  diff lines: 0
160pt: tex 76 lines,  py 76,  diff lines: 0
```

Then I swept **60 widths, 80pt to 499pt: all 60 traces are byte-identical**. That includes
second passes, `@\discretionary via` lines, overfull lines with `b=*`, and artificial demerits.
Two details only showed up because I diffed against TeX:

- My first version printed `b=*` whenever demerits were artificial. TeX prints `*` for *b* only
  when `b>inf_bad` (§856), so the emergency line shows `b=0 … d=*`.
- In "daughters", the patterns allow "daugh-ters", but cmr10 has a kern between `h` and `t`. TeX
  rebuilds the word (post-hyphenation, §900–§918, `reconstitute` §906) as a discretionary `replacing 2` with pre-break text `h-`: if
  the line breaks there, the `h` and the kern are replaced by `h-`. The `\showbox` line is
  `..\discretionary replacing 2` followed by `...\tenrm h`, `...\tenrm -`.

### Experiment: greedy first-fit on the same widths

`greedy.py` breaks on the same node list the way most word processors and browsers do: put
words on the line while their natural width fits, then break. It never shrinks spaces and never
looks ahead. I scored its lines with TeX's badness and demerits.

At `\hsize=390pt` (7 lines both ways): Knuth–Plass **2,660** demerits (sum of badness 48), equal
to TeX's `t=2660`; greedy **4,284** (sum 58). A greedy that is allowed to shrink spaces gets
9,470: it fills each line as much as possible and leaves tight lines (b = 32, 69, 18).

At `\hsize=300pt` the difference is visible. "space" is the width the 3.33pt interword space
gets after glue setting:

| line | greedy b | greedy space | greedy line | KP b | KP space | KP line |
|---|---|---|---|---|---|---|
| 1 | 0 | 3.59pt | In olden times … a king | 0 | 3.59pt | In olden times … a king |
| 2 | **1178** | **7.13pt** | whose daughters … was so | 19 | 2.70pt | whose daughters … so beautiful |
| 3 | **2020** | **7.88pt** | beautiful that the sun … much, was | 2 | 3.05pt | that the sun … astonished whenever |
| 4 | 1 | 3.73pt | astonished whenever … castle | 5 | 2.93pt | it shone … dark forest, |
| 5 | 1 | 3.64pt | lay a great … forest was | 5 | 2.94pt | and under … when the day |
| 6 | 3 | 3.86pt | a well, … went out | 12 | 2.79pt | was very warm, … sat down |
| 7 | 24 | 4.37pt | into the forest … and | 0 | 3.47pt | by the side … she took a |
| 8 | 0 | 3.47pt | when she was bored … on high | 0 | 3.24pt | golden ball, … this ball was |
| 9 | last | | and caught it; … plaything. | last | | her favorite plaything. |
| total demerits | **5,554,111** | | | **2,319** (TeX: `t=2319`) | | |

Greedy lines 2 and 3 get spaces more than twice the normal width. Two such lines on top of
each other is how **rivers** form: white gaps that line up vertically through the paragraph.
Knuth–Plass spreads the problem: all its spaces stay between 2.70pt and 3.59pt.

Over a range of widths (no hyphenation for either, Knuth–Plass with `\tolerance=10000` so it
always finds a solution):

| hsize | greedy: lines, max b, lines with b>99 | Knuth–Plass: lines, max b, lines with b>99 |
|---|---|---|
| 175pt | 16, 1810, 11 | 15, 862, 5 |
| 200pt | 14, 3240, 5 | 13, 1748, 1 |
| 225pt | 12, 2980, 3 | 12, 97, 0 |
| 250pt | 11, 273, 2 | 11, 37, 0 |
| 300pt | 9, 2020, 2 | 9, 19, 0 |
| 350pt | 8, 149, 1 | 8, 149, 1 |
| 400pt | 7, 116, 1 | 7, 8, 0 |
| 450pt | 6, 401, 2 | 6, 2, 0 |

```mermaid
xychart-beta
    title "Worst line badness: bars = greedy, line = Knuth-Plass"
    x-axis "hsize (pt)" [175, 200, 225, 250, 275, 300, 325, 350, 375, 400, 425, 450]
    y-axis "max badness of any line" 0 --> 3300
    bar [1810, 3240, 2980, 273, 267, 2020, 327, 149, 81, 116, 75, 401]
    line [862, 1748, 97, 37, 16, 19, 12, 149, 13, 8, 25, 2]
```

At 350pt both get 149: one line is bad whatever you do, unless you hyphenate. That is what
TeX's second pass is for.

### Contrast with browsers

A browser's inline layout ([21-browser-rendering.md](21-browser-rendering.md), section 3) breaks
lines greedily by default: LayoutNG fills a line and moves on (I know this from Chromium design
docs, I did not read that code for this note). It has to be fast (layout
re-runs on every change), work on text that is edited and reflowed constantly, and handle
floats and changing line widths. `text-align: justify` then stretches the spaces of each greedy
line, which gives the same kind of 7–8pt spaces as the greedy column above. Chromium's `text-wrap: pretty`
(shipped 2023) is "based on the Knuth-Plass algorithm, as used by TeX", but per its Intent to
Ship it "adjusts the last 4 lines of paragraphs" only, mainly to avoid a single short word on
the last line. (This comes from the blink-dev intent, not from code I read.) TeX can afford the
whole paragraph because it lays out each paragraph once.

## 5. Hyphenation: Liang's patterns in a packed trie, and two passes

**Two passes.** Hyphenation is expensive and the result is uglier, so TeX first tries without
it. `line_break` (§863) runs:

1. **First pass**, if `\pretolerance ≥ 0`: threshold = `\pretolerance` (plain: 100). No
   hyphenation, only the discretionaries already in the list (explicit `-`, `\-`).
2. If no feasible solution: **second pass**, threshold = `\tolerance` (plain: 200). Now every
   word gets hyphenated (`hyphenate`, §895) as the loop reaches it.
3. If that fails too and `\emergencystretch > 0`, a third pass adds that much imaginary stretch
   to every line. Otherwise the second pass is final, and an overfull line is accepted through
   `artificial_demerits`. That was the `glue set - 1.0` line in section 2.

In the sweep above, 390pt and 250pt succeed on pass 1. At 200pt the trace shows `@firstpass`,
then `@secondpass`, then breaks like `@\discretionary via @@2 b=18 p=50 d=3284` (`\hyphenpenalty=50`
adds 50² = 2500).

**Liang's patterns.** Instead of a dictionary, TeX stores **patterns** found by Frank Liang's
program PATGEN. A pattern is a letter string with digits between letters, for example `hy3ph`,
`he2n`, `hen5at`, `1tio`, `.ach4` (`.` = word edge). To hyphenate a word, find every pattern
that occurs in `.word.` and take the **maximum** digit at each inter-letter position. **Odd
means a hyphen is allowed, even means it is forbidden.** Higher levels override lower ones, so
the patterns alternate "allow" and "except" rules. Then `\lefthyphenmin=2` and
`\righthyphenmin=3` drop hyphens too close to the ends.

Worked example, `hyphenation` (from my Python, checked against TeX):

| pattern | where it matches | effect |
|---|---|---|
| `hy3ph` | h-y-p-h | 3 between y and p |
| `he2n` | h-e-n | 2 between e and n |
| `1na` | n-a | 1 between e and n (max stays 2) |
| `hen5at` | h-e-n-a-t | 5 between n and a |
| `n2at` | n-a-t | 2 between n and a (max stays 5) |
| `hena4` | h-e-n-a | 4 between a and t |
| `1tio` | t-i-o | 1 between a and t (max stays 4) |
| `2io` | i-o | 2 between t and i |
| `o2n` | o-n | 2 between o and n |
| **result** | h y**3**p h e**2**n**5**a**4**t**2**i o**2**n | odd at 3 and 5: **hy-phen-ation** |

TeX stores the patterns in a **packed trie** (§920–§965): all trie nodes are overlaid in one
array, and each node's children sit at `trie_link + c`, using the "first fit" placement (§953).
INITEX's report when I built `plain.fmt`:

```
Hyphenation trie of length 6075 has 181 ops out of 35111
  181 for language 0
```

So 4,447 patterns fit in 6,075 trie slots plus 181 distinct digit vectors ("ops"). Liang's
thesis: "about 4500 patterns that compile into a packed trie occupying 25K bytes of storage.
These patterns find 89% of the hyphens in a pocket dictionary word list, with essentially no
error." Words where the patterns are wrong go in the `\hyphenation{}` exception list. `hyphen.tex`
has 14, for example `ta-ble`, `present`, `project`, and the comment "Do NOT make any alterations
to this list! --- DEK".

**Experiment: reimplement and compare.** `liang.py` (53 lines) parses `\patterns{}` and
`\hyphenation{}` out of `hyphen.tex`, builds a dict-of-dicts trie, and applies max-of-digits
with lhmin=2 and rhmin=3. I took every distinct lowercase word of 5+ letters in `tex.web` (3,581
words) and ran them through TeX's `\showhyphens` (with `max_print_line=10000` so the log does not
wrap):

```
$ diff tex_hy.txt py_hy.txt ; echo diffs=...
diffs=0
```

**All 3,581 words are hyphenated identically.** 2,667 of them get at least one hyphen, 4,266
hyphens in total. A sample: `ab-bre-vi-a-tion`, `con-ve-nient`, `mea-sur-ably`, `dy-namic`,
`math-open`. Also `method` and `meant` get none, and `de-tected`, not "de-tect-ed": the patterns
are cautious and miss some valid hyphens rather than produce wrong ones.

**Cost of hyphenation.** Same 1,102-page document (section 8), user CPU, best of 5: default
plain TeX 0.44 s. `\pretolerance=-1` skips pass 1 and hyphenates every paragraph: 0.60 s
(+36%). With `\tracingparagraphs`, the 111-page version showed 974 `@firstpass` and **0**
`@secondpass` at plain's 469.75pt `\hsize`: at normal widths the first pass almost always
succeeds, and the patterns never run.

## 6. Page breaking, inserts and output routines: greedy on purpose

**The idea.** Pages are **not** optimized globally. When a line box arrives on the main vertical
list, `build_page` (§994) moves it from the "contribution list" to the "current page" and, at
each legal break (glue after a box, penalty, kern), computes a **page cost** (§1005):

```pascal
if b<awful_bad then
  if pi<=eject_penalty then c:=pi
  else  if b<inf_bad then c:=b+pi+insert_penalties
    else c:=deplorable
else c:=b;
if insert_penalties>=10000 then c:=awful_bad;
...
if c<=least_page_cost then
  begin best_page_break:=p; best_size:=page_goal;
  least_page_cost:=c;
```

`deplorable==100000` (§974). As soon as the page is overfull (`c=awful_bad`) or a forced break
(`pi ≤ −10000`) arrives, `fire_up` (§1012) breaks at the **best break seen so far**, puts the
page into `\box255`, and runs the user's `\output` routine. Material after the break goes back
to the contribution list for the next page. Part 44 says why pages are easier: `vsplit` "is
considerably simpler than line_break because it doesn't have to worry about hyphenation, and
because its mission is to discover a single break instead of an optimum sequence of
breakpoints". Another reason (my inference): in 1982, holding a whole chapter of pages in a
30,000-word `mem` was impossible, while one paragraph fits easily.

**Inserts** (footnotes, figures) are `ins_node`s in the vertical list. The page builder takes
them out and, per insert class, reduces `page_goal` by their height (scaled by `\count n`) plus
`\skip n`. If they don't fit, it splits them (`\vsplit`). It also adds `\floatingpenalty` to
`insert_penalties`.

```mermaid
sequenceDiagram
    participant S as Stomach (main_control)
    participant C as Contribution list
    participant B as build_page
    participant P as Current page
    participant O as \output routine
    S->>C: line boxes, glue, penalties, inserts
    C->>B: one node at a time
    B->>P: box or glue: page_total grows
    B->>B: legal break: cost c from badness and penalty
    B->>B: c <= least_page_cost: remember as best_page_break
    B->>P: insert: page_goal shrinks by its height + \skip
    B->>O: c = awful_bad or penalty <= -10000: fire_up, \box255 = page up to best break
    O->>O: user macros add headline, footline, footnotes
    O-->>S: \shipout writes DVI, leftovers go back to the contributions
```

**Experiment: `\tracingpages=1`.** 200pt pages, 4 paragraphs, a `\footnote`, 2 more paragraphs:

```
%% goal height=200.0, max depth=4.0
% t=10.0 g=200.0 b=10000 p=150 c=100000#
% t=22.0 g=200.0 b=10000 p=0 c=100000#
...
% t=190.0 plus 2.0 g=200.0 b=10000 p=0 c=100000#
% t=202.0 plus 2.0 g=200.0 b=* p=150 c=*             <- overfull: fire_up
%% goal height=200.0, max depth=4.0
...
% t=94.0 plus 1.0 g=200.0 b=10000 p=0 c=100000#
% t=106.0 plus 6.0 minus 4.0 g=176.0 b=10000 p=0 c=100000#   <- footnote seen: goal 200 -> 176
...
% t=154.0 plus 7.0 minus 4.0 g=176.0 b=3098 p=0 c=3098#
% t=166.0 plus 7.0 minus 4.0 g=176.0 b=291 p=150 c=441#
% t=178.0 plus 7.0 minus 4.0 g=176.0 b=12 p=0 c=12#     <- best: page 2 ends here
% t=190.0 plus 8.0 minus 4.0 g=176.0 b=* p=150 c=*
```

`t` is the page total so far, `g` the goal, `#` marks "best so far". Page 1 shows the weak point
of plain TeX. Plain's only vertical stretch is `\parskip=0pt plus 1pt`, so every break is
b=10000, `c=deplorable`. TeX takes the last one (ties go to the later break, `c<=least_page_cost`)
and warns `Underfull \vbox (badness 10000) has occurred while \output is active`. On page 2, the
footnote's `\skip\footins` (plain: `12pt plus 4pt minus 4pt`) brings stretch and shrink, and a
real choice appears: c = 3098, 441, then 12. Each candidate only looks at this page. TeX never
moves a line back to make the *next* page better.

## 7. Math: four styles, atoms, and a spacing table in a string

**Styles.** A formula is set in one of 4 styles, each in a normal and a **cramped** version
(superscripts sit lower): display 0, text 2, script 4, scriptscript 6, `cramped=1` (§688). The
rules for children are integer arithmetic (§702):

```
@d sub_style(#)==2*(# div 4)+script_style+cramped {smaller and cramped}
@d sup_style(#)==2*(# div 4)+script_style+(# mod 2) {smaller}
@d num_style(#)==#+2-2*(# div 6) {smaller unless already script-script}
@d denom_style(#)==2*(# div 2)+cramped+2-2*(# div 6) {smaller, cramped}
```

**Atoms (noads).** The math list is a list of **noads** (§682): Ord, Op, Bin, Rel, Open, Close,
Punct, Inner, plus fractions, radicals and so on. Each has a nucleus, superscript and subscript.
`mlist_to_hlist` (§726) turns the math list into an ordinary hlist in two passes. Pass 1 sets
each nucleus and attaches scripts, using parameters from the math fonts (`\fontdimen`s of
`cmsy` and `cmex`). It also changes a Bin to an Ord when it can't be binary (§728: after Rel,
Open, Punct, Op or at the start). That is why `-c` in `=-c` gets no space around the minus.
Pass 2 inserts the spacing between neighbouring atoms. The spacing table is stored as a
**64-character string** (§764):

```
@d math_spacing=@;@/
"0234000122*4000133**3**344*0400400*000000234000111*1111112341011"
```

"If \PASCAL\ had provided a good way to preload constant arrays, this part of the program would
not have been so strange." Decoded (`0` none, `1` thin only in text/display, `2` thin always,
`3` medium only in text/display, `4` thick only in text/display, `*` impossible):

| left \ right | Ord | Op | Bin | Rel | Open | Close | Punct | Inner |
|---|---|---|---|---|---|---|---|---|
| **Ord** | 0 | thin | (med) | (thick) | 0 | 0 | 0 | (thin) |
| **Op** | thin | thin | * | (thick) | 0 | 0 | 0 | (thin) |
| **Bin** | (med) | (med) | * | * | (med) | * | * | (med) |
| **Rel** | (thick) | (thick) | * | 0 | (thick) | 0 | 0 | (thick) |
| **Open** | 0 | 0 | * | 0 | 0 | 0 | 0 | 0 |
| **Close** | 0 | thin | (med) | (thick) | 0 | 0 | 0 | (thin) |
| **Punct** | (thin) | (thin) | * | (thin) | (thin) | (thin) | (thin) | (thin) |
| **Inner** | (thin) | thin | (med) | (thick) | (thin) | 0 | (thin) | (thin) |

This is Chapter 18's table in *The TeXbook*, verbatim. Parenthesized entries are dropped in
script and scriptscript styles.

**Experiment.**

```tex
\setbox1\hbox{$a+b=-c, \sin x$}\showbox1
\setbox2\hbox{$x^{a+b}$}\showbox2
\setbox3\hbox{$\displaystyle{1\over2}\textstyle{1\over2}$}\showbox3
```

```
.\teni a
.\glue(\medmuskip) 2.22217 plus 1.11108 minus 2.22217     <- Ord Bin: medium
.\tenrm +
.\glue(\medmuskip) 2.22217 plus 1.11108 minus 2.22217
.\teni b
.\glue(\thickmuskip) 2.77771 plus 2.77771                  <- Ord Rel: thick
.\tenrm =
.\glue(\thickmuskip) 2.77771 plus 2.77771
.\tensy ^^@                                                <- minus right after Rel: now an Ord, no space
.\teni c
.\teni ;                                                   <- (comma is Punct in cmmi)
.\glue(\thinmuskip) 1.66663                                <- Punct Op: thin
.\hbox(6.67859+0.0)x12.2778                                <- \sin: an Op in roman
...
> \box2=
.\hbox(4.8611+0.83334)x14.49323, shifted -3.62892
..\seveni a                                                <- script style: 7pt fonts and
..\sevenrm +                                                  no (med) glue around +
..\seveni b
> \box3= ... display 1/2: \vbox(13.20952+6.85951), text 1/2: \vbox(8.44843+3.44841)
```

`\medmuskip` = 4mu, where 1mu = 1/18 of the quad of family 2 (10pt), so 2.22pt. The `+` in the
superscript has no space around it, because entry "3" means "only if `cur_style<script_style`".
Display style makes the fraction 20.07pt tall against 11.90pt in text style.

## 8. Fonts and output: TFM in, DVI out, and a frozen program

**TFM.** TeX never sees glyph shapes. It reads **TeX Font Metric** files (§539–§576): per
character only width, height, depth and italic correction, plus a lig/kern program and
`\fontdimen` parameters. All values are "fix_words" relative to the design size, and
`read_font_info` (§560) converts them to sp for the size you load. `cmr10.tfm` is **1,296 bytes**.
`tftopl` shows it:

```
(DESIGNSIZE R 10.0)
(FONTDIMEN
   (SLANT R 0.0)
   (SPACE R 0.333334)       <- the 3.33333pt interword glue seen above
   (STRETCH R 0.166667)
   (SHRINK R 0.111112)
   (XHEIGHT R 0.430555)
   (QUAD R 1.000003)
   (EXTRASPACE R 0.111112)  <- added after a period (space factor 3000)
   )
(LIGTABLE
   ...
   (LABEL C f)
   (LIG C i O 14)           <- f + i -> char 014 (fi)
   (LIG C f O 13)
   (LIG C l O 15)
...
(CHARACTER C A
   (CHARWD R 0.750002)      <- 0.750002 * 10pt = 491521 sp
   (CHARHT R 0.683332)
   (COMMENT
      ...
      (KRN C V R -0.111112)
```

**DVI.** `ship_out` (§638) walks the box tree (`hlist_out` §619, `vlist_out` §629) and writes
DVI opcodes (§586): `set_char_0..127` (set a character and move right by its width), `set1`,
`right`/`down` moves, `push`/`pop` of the position stack (registers h, v, w, x, y, z),
`fnt_def`, `bop`/`eop`, `post`. **Experiment**: `Office AV` set as a one-line page. The
DVI is 208 bytes. `dvitype` shows:

```
Font 0: cmr10---loaded at size 655360 DVI units
42: beginning of page 1
...
105: fntdef1 0: cmr10
126: fntnum0 current font is cmr10
127: setchar79 h:=0+509726=509726, hh:=32               <- O
[O]
128: setchar14 h:=509726+546135=1055861, hh:=67         <- the ffi ligature, char 14, one byte
129: setchar99 h:=1055861+291271=1347132, hh:=85        <- c
130: setchar101 h:=1347132+291271=1638403, hh:=103      <- e
131: right3 218453 h:=1638403+218453=1856856, hh:=118   <- the interword glue, now a fixed move
135: setchar65 h:=1856856+491521=2348377, hh:=149       <- A: 491521 sp, as in the TFM
136: right3 -72819 h:=2348377-72819=2275558, hh:=144    <- the A-V kern, -0.111112 * 10pt
140: setchar86 h:=2275558+491521=2767079, hh:=175       <- V
[ce AV]
147: eop
```

DVI has no glue, no lines and no words. It is a list of "place character, move" commands in sp
(TeX's 2⁻¹⁶ pt unit; DVI units are scaled by `num/den = 25400000/473628672`). The driver gets
glyph shapes from somewhere else (PK bitmaps, Type 1 `cmr10.pfb`). pdfTeX and LuaTeX later
skipped this step and write PDF themselves. XeTeX writes an extended DVI and pipes it to
`xdvipdfmx`.

**Speed. Experiment.** I generated documents from the Frog King words in random order, with a
section heading and a display formula every 40 paragraphs:

| Document | Pages | Wall | User CPU | Max RSS |
|---|---|---|---|---|
| 950 paragraphs (the "100-page" test) | 111 | 0.04 s | 0.03 s | 13.6 MB |
| 9,500 paragraphs | 1,102 | 0.41 s | 0.38 s (0.44 s in a second series) | 13.6 MB |
| same, `\pretolerance=-1` (always hyphenate) | 1,102 | | 0.60 s (same series as 0.44) | |
| same words, no blank lines between paragraphs, so each paragraph is about 20 times longer | 993 | | 0.74 s | 14 MB |

So plain TeX runs at about **2,700 pages per second** on this VM, in 14 MB, and `\tracingstats`
reports `14511 words of memory out of 5000000` for the 111-page run. Memory stays flat because
every page is freed after `\shipout`. Longer paragraphs cost more. In the 100-page version, the
text as 49 giant paragraphs (about 20 normal ones each) made Knuth–Plass do **511,259** feasible-break
evaluations instead of **67,793** for the 974 normal ones. At 1,000 pages, CPU time
went up about 2× (0.74 s against 0.38–0.44 s). The active list grows with paragraph length.

```mermaid
xychart-beta
    title "User CPU seconds to typeset about 1,000 pages with plain TeX (best of 5)"
    x-axis ["normal paragraphs", "always hyphenate", "20x longer paragraphs"]
    y-axis "seconds" 0 --> 0.8
    bar [0.44, 0.60, 0.74]
```

**The frozen version.** Knuth stopped developing TeX in 1990. *TUGboat* 11:4, p. 489: "I will
make no further changes except to correct extremely serious bugs … Let us regard these systems
as fixed points, which should give the same results 100 years from now that they produce today.
… the next versions of TEX will be 3.14, then 3.141, then 3.1415, …, converging to [π]". At his
death the banner becomes `TeX, Version $\pi$` and "all 'bugs' will be permanent 'features.'" The
`tex.web` header lists every version: 3.14 (1991) to 3.14159265 (2014) and **3.141592653
(January 2021)**. Line 52 offers "A reward of $327.68 will be paid to the first finder of any
remaining bug." The rules (`tex.web:172-187`, §2): "the author is firmly committed to keeping
\TeX82 'frozen' from now on", and "If this program is changed, the resulting system should not
be called 'TeX'". A system earns the name by passing the **TRIP test** (Stanford report CS1027).
My `badness`-for-`badness` Python port only works because of this: TeX's arithmetic is all
integers and fully specified, so a paragraph breaks the same way on every machine since the
1980s.

**LuaTeX: the frozen program, with Lua inside.** Changes go into new programs instead. LuaTeX
(a descendant of pdfTeX, rewritten in C) embeds a Lua interpreter (see
[22-lua.md](22-lua.md) for how Lua is designed to be embedded) and exposes TeX's node lists to
it. On this install:

```
$ luatex --ini l.tex
This is LuaTeX, Version 1.15.0 (TeX Live 2022/Debian)  (INITEX)
Lua says: Lua 5.3
0:hlist 1:vlist 2:rule 3:ins 4:mark 5:adjust 6:boundary 7:disc 8:whatsit 9:local_par 10:dir
11:math 12:glue 13:kern 14:penalty ... 29:glyph ... 39:glue_spec ... 47:delta 48:passive
callbacks: 74 linebreak_filter=true hyphenate=true
```

The node types are tex.web's (hlist 0 … whatsit 8 are the same numbers). Characters became
`glyph` nodes, and even the line breaker's private `delta` and `passive` nodes (§821–822) are
listed. There are 74 callbacks; `linebreak_filter` and `hyphenate` let a Lua function replace
the very algorithms of sections 4 and 5.

## Things that make TeX special

- **The program is a book.** One file is both the source and its 536-page explanation, cited by
  §. Changes go in change files, so the master stays untouched: 5,170 lines of `tex.ch` turn
  1982 Pascal into today's C via web2c.
- **Three primitives.** Boxes, glue and penalties (with kerns and discretionaries) describe
  justification, centering, ragged-right, hyphenation and page layout. A 7-word box node and a
  2-word glue node pointing to a shared, reference-counted spec, all inside one `mem` array.
- **Syntax is a lookup table.** Catcodes are data, so a document can redefine what `\`, `{` or
  `[` mean. Macro expansion (gullet) is separated from execution (stomach), and tokens keep the
  catcode they were read with.
- **Optimal paragraphs.** Knuth–Plass is dynamic programming over (breakpoint, fitness class)
  with an active list. On the Frog King paragraph: 2,660 demerits against greedy's 4,284 at
  390pt, and at 300pt worst-line badness 19 against 2,020. My 113-line Python port reproduces
  TeX's trace byte for byte at 60 widths.
- **Hyphenation as compressed rules.** 4,447 Liang patterns in a 6,075-slot packed trie find
  most hyphens with almost no wrong ones. A 53-line Python port gives identical results on 3,581
  words. Two passes mean the patterns rarely run at all (0 of 974 paragraphs at normal width).
- **Greedy where it's good enough.** Pages are broken one at a time with a cost of
  b + p + insert penalties. That keeps memory flat (14,511 words for 111 pages) at about 2,700
  pages/s.
- **Bit-identical forever.** Integer badness, sp units, the TRIP test, and a version number
  that converges to π.

## Where to start reading

1. `tex.web` §1–§16 (introduction, why it is frozen, how to read WEB). Then weave and print it:
   `weave tex.web && tex tex.tex` (needs `webmac.tex`, which is in `texlive-base`).
2. Data structures: §110–§160 (`mem`, `get_node`, every node type), §173–§198 (`show_box`, the
   code behind `\showbox`).
3. Input: §207 (catcodes), §303 (`state`), §341–§357 (`get_next`), §366–§401 (`expand`,
   `macro_call`).
4. `main_control` §1030 and `hpack` §649. Then the best part, line breaking §813–§890, with
   `badness` §108. Read §829 (`try_break`), §851–§859, then §877 (`post_line_break`).
5. Hyphenation §891–§965 (`hyphenate`, the trie, `new_patterns` §960).
6. Pages §967–§1028 (`vert_break` §970, `build_page` §994, `fire_up` §1012).
7. Math §680–§767 (`mlist_to_hlist` §726, spacing string §764). Fonts §539–§582, DVI §583–§643.
8. Try it (Debian: `apt install --no-install-recommends texlive-base texlive-binaries`, about 96 MB;
   build the format once with `tex -ini '\input plain \dump'`):

   ```bash
   printf '\\tracingparagraphs=1 \\hsize=300pt\nIn olden times when wishing still helped one, there lived a king whose daughters were all beautiful.\n\\par\\bye\n' > p.tex
   tex -fmt=plain p.tex && grep '^@' p.log            # feasible breaks, demerits, chosen path
   tex -fmt=plain '\showhyphens{hyphenation typesetting}\bye'
   tex -fmt=plain '\tracingonline1 \showboxdepth9 \showboxbreadth99 \setbox0\hbox{Office AV}\showbox0 \bye'
   dvitype p.dvi | less                               # the page as DVI commands
   tftopl $(kpsewhich cmr10.tfm) | less               # font metrics, ligatures, kerns
   ```
   The TRIP test needs a TeX built with special small constants (`triptex` from the TeX Live
   source tree). I did not run it.

---

[← 49. Doom and Quake](49-doom-quake.md) · [Index](README.md) · [51. FFmpeg and video compression →](51-ffmpeg-video.md)

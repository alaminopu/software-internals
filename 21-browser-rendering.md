# The browser rendering pipeline: from HTML to pixels in Chromium

Source read: `chromium/chromium` (GitHub mirror) at `9d09d3e6` (2026-11-03). It was a blobless,
sparse, depth-1 clone holding about 1,100 files (17 MB): `third_party/blink/renderer/core/{dom,css/resolver,
css/invalidation,paint,frame,html/parser,animation,page}` (some of these only as single files),
`third_party/blink/renderer/core/layout/layout_view.cc` and a few other layout files,
`third_party/blink/renderer/platform/graphics/compositing/`, `cc/{trees,scheduler,tiles,raster}`,
`content/public/common/content_switches.cc`, and three design docs from `docs/`
(`how_cc_works.md`, `life_of_a_frame.md`, `process_model_and_site_isolation.md`).
Experiments: **Google Chrome 156.0.8078.79** (the `google-chrome` package already in the VM),
run headless and driven over the DevTools Protocol (CDP) from Node.js 26.12.1 with
`ws` 8.22.1. Tools used: `Performance.getMetrics`, `Tracing.start`, `SystemInfo.*`, `Target.*`, and `ps`. The VM has 1 CPU and
no GPU, so Chrome falls back to **software raster and software compositing** (SwiftShader).
Timings are from a shared, noisy machine. Counts (how many layouts, paints and raster tasks) are
exact and repeatable, so I lean on those. Line numbers refer to Chromium `main`, which is
slightly newer than the 156 release I ran.

The JavaScript engine inside the renderer is V8. It has its own notes:
[`05-v8.md`](05-v8.md). This file covers everything around it: how a page becomes pixels.

## What it is

A browser engine turns text (HTML, CSS, JavaScript) into pixels, then keeps those pixels up to
date about 60 times a second while scripts run, the user scrolls and animations play. Chromium's
engine is called **Blink**. Most of the engine is a **pipeline**. Each stage takes the output of
the stage before it and produces a new data structure:

| Stage | Input | Output | Where it runs |
|---|---|---|---|
| Parse | HTML bytes | DOM tree | renderer, main thread |
| Style | DOM + CSS | ComputedStyle per element | renderer, main thread |
| Layout | DOM + styles | LayoutObject tree + immutable **fragment tree** (boxes with sizes and positions) | renderer, main thread |
| Pre-paint | layout tree | **property trees** (transform, clip, effect, scroll) | renderer, main thread |
| Paint | fragments + property trees | **display list** ("draw rect here, text there"), grouped into paint chunks | renderer, main thread |
| Layerize | paint chunks | `cc::Layer` list + cc property trees | renderer, main thread |
| Commit | main-thread layers | copy on the compositor thread | main → compositor thread |
| Raster | display lists | bitmaps / GPU textures, in 256×256 tiles | raster worker threads (or GPU process) |
| Draw / Aggregate | tiles + layers | compositor frame of quads, then the screen | compositor thread, then **Viz** in the GPU process |

An analogy: a newspaper. The writers (the main thread) produce the stories and the layout of the
page. The print shop (compositor + GPU) owns the printed sheets. If the editor only wants to *slide
an already printed photo* to a new spot (a `transform`), the print shop can do it alone, without
waking the writers. If the editor changes a word (a `width`), the writers must re-flow the column
(layout), re-typeset it (paint) and the shop must print it again (raster). Most rendering
performance advice is a version of "let the print shop do it".

The whole pipeline, as one picture:

```mermaid
flowchart LR
    subgraph main["Renderer main thread (CrRendererMain)"]
        direction TB
        net["HTML + CSS bytes<br/>from the network process"] --> parse["Parse HTML → DOM tree"]
        parse --> sty["Style recalc<br/>selector matching → ComputedStyle"]
        sty --> layout["Layout (LayoutNG)<br/>→ immutable fragment tree"]
        layout --> prepaint["Pre-paint<br/>invalidation + property trees"]
        prepaint --> paint["Paint<br/>→ display items in paint chunks"]
        paint --> layerize["Layerize<br/>PaintArtifactCompositor → cc::Layers"]
    end
    subgraph comp["Renderer compositor thread + raster workers"]
        direction TB
        commit["Commit<br/>main thread blocked, copy"] --> raster["Raster 256×256 tiles<br/>worker threads, Skia"]
        raster --> activate["Activate<br/>pending tree → active tree"]
        activate --> draw["Draw: CompositorFrame of quads"]
    end
    viz["Viz in the GPU process<br/>aggregate, draw, swap"]
    main -- "commit" --> comp
    comp -- "CompositorFrame" --> viz
```

## 1. Many processes: browser, renderers, GPU, network, and site isolation

**The idea.** Chromium splits itself into processes with different privileges:

- the **browser** process: the privileged parent. It owns the UI, tabs, navigation, cookies and
  permissions, and starts every other process;
- **renderer** processes: one per *site instance*. Each runs Blink and V8 for the pages of that site
  inside a tight sandbox. Web content is untrusted, so this is where an exploit would land;
- the **GPU** process: talks to the graphics driver. It also hosts **Viz**, the display
  compositor, which combines the frames from all renderers and the browser UI into one picture;
- **utility** processes for services: the **network service** (all HTTP, DNS and sockets), storage,
  audio and so on;
- on Linux, **zygote** processes. These are pre-initialized templates that new renderers are
  `fork()`ed from, so a new tab does not pay the full startup cost.

Each child learns its role from its command line. The flag names are defined in
`content/public/common/content_switches.cc`: `kProcessType[] = "type"` (`:573`),
`kRendererProcess[] = "renderer"` (`:612`), `kGpuProcess[] = "gpu-process"` (`:456`),
`kUtilityProcess[] = "utility"` (`:775`), `kUtilitySubType[] = "utility-sub-type"` (`:783`) and
`kZygoteProcess[] = "zygote"` (`:824`).

**Site isolation** (from `docs/process_model_and_site_isolation.md`, a design doc, not code): on
desktop, Chromium runs "(one-)site-per-process", where "each process is locked to documents from a
single site. Sites are defined as scheme plus eTLD+1" (`:141`–`:150`). The doc lists the reasons:
stability (a crashing tab does not take others down), parallelism, and security against
"compromised renderers and Spectre-like attacks". A *cross-site iframe* therefore runs in a
different process from its parent page. This is an **out-of-process iframe** (OOPIF). The browser
also checks every request a renderer makes against the site it is locked to ("Jail" checks,
`:60`). Android with less than 2 GB of RAM and Android WebView run without full site isolation
(`:179`–`:193`).

**Experiment: the process list.** I started headless Chrome with extensions disabled, loaded
`http://127.0.0.1:PORT/outer` (a page with an `<iframe src="http://localhost:PORT/inner">`), then
the same page in a second tab, and ran `ps` after each step. `127.0.0.1` and `localhost` are
different sites (different hosts), so the iframe is cross-site. Trimmed output after tab 1:

```
    PID    PPID   RSS   type / sub-type                 selected flags
 105310  105302  201MB  browser                         --headless
 105321  105310   72MB  zygote                          --change-stack-guard-on-fork=enable ...
 105322  105310   72MB  zygote
 105330  105322   19MB  zygote   (child of a zygote: the one renderers are forked from)
 105355  105321   80MB  gpu-process                     --use-angle=swiftshader-webgl --gpu-preferences=...
 105356  105310  111MB  utility network.mojom.NetworkService  --service-sandbox-type=none
 105369  105330   47MB  utility storage.mojom.StorageService  --service-sandbox-type=utility
 105394  105330  140MB  renderer                        --renderer-client-id=5 --num-raster-threads=1
 105405  105330  110MB  renderer                        --renderer-client-id=7 ...
 105406  105330   95MB  renderer                        --renderer-client-id=6 ...
 105440  105330  102MB  renderer                        --renderer-client-id=8  (new: outer page)
 105452  105330   72MB  renderer                        --renderer-client-id=9  (new: iframe)
```

Things to notice:

- Every renderer's parent PID is the zygote (105330), not the browser. They were forked.
- The **network service** runs with `--service-sandbox-type=none`. It does networking for
  everyone, so it lives outside the renderer sandbox.
- `--num-raster-threads=1` on the renderers. The VM has 1 CPU, and Chrome sized the raster pool
  to match (inferred from the flag name and the CPU count).
- Three renderers exist before any page loads: one for `about:blank` and, according to
  `Target.getTargets`, two for the browser's own WebUI pages (`chrome://omnibox-popup.top-chrome/`).
  Even headless Chrome's UI is partly web pages.
- `SystemInfo.getProcessInfo` reported the same set: 1 browser, 6 renderers, 1 GPU, the network
  and storage services.

**Experiment: site isolation on and off.** I counted renderer processes after each step, once
with the default settings and once with `--disable-site-isolation-trials`:

| Step | renderers, default | renderers, isolation off | `iframe` targets in CDP |
|---|---|---|---|
| `about:blank` only | 3 | 2 | none |
| + tab 1: `127.0.0.1` page with `localhost` iframe | 5 (+2) | 3 (+1) | default: 1, off: 0 |
| + tab 2: the same page again | 6 (+1) | 4 (+1) | default: 2, off: 0 |

With isolation on, tab 1 cost **two** new processes, one for the page and one for the cross-site
iframe, and CDP showed the iframe as its own `iframe` target. With isolation off, the iframe stayed
in its parent's process and had no separate target. Tab 2 added only one process in the default
mode. My guess is that Chromium reused tab 1's process for one of the two frames, but I did not
check which frame went where. Each renderer costs roughly 70–110 MB of RSS here (RSS counts shared
pages more than once, so the true per-process cost is lower). That memory cost is why low-RAM
Android devices turn isolation off.

```mermaid
flowchart TD
    browser["Browser process<br/>UI, navigation, permissions,<br/>enforces site locks"]
    browser --> net["Network service<br/>(utility, no sandbox)<br/>dotted: renderers fetch through it"]
    browser --> gpu["GPU process: Viz display compositor<br/>solid: receives CompositorFrames"]
    browser --> zy["Zygote<br/>forks renderers"]
    zy --> r1["Renderer A, locked to http://127.0.0.1<br/>tab 1 main frame: Blink + V8"]
    zy --> r2["Renderer B, locked to http://localhost<br/>tab 1 iframe (OOPIF)"]
    r1 --> gpu
    r2 --> gpu
    r1 -.-> net
    r2 -.-> net
    gpu --> screen["Screen"]
```

## 2. Parse and style: DOM, selector matching, invalidation

### Parsing

The HTML parser is a tokenizer plus a tree builder. The tokenizer turns bytes into tokens (start
tag, text, end tag). The tree builder applies the HTML spec's insertion-mode state machine and
builds DOM nodes: `HTMLDocumentParser::ConstructTreeFromToken` calls
`tree_builder_->ConstructTree(&atomic_token);` (`core/html/parser/html_document_parser.cc:987`).

The parser does not parse the whole document in one go. `PumpTokenizer` (`:760`) works in budgets:
`constexpr int kDefaultMaxTokenizationBudget = 250;` (`:101`), with the comment "Lower values
generally mean faster first paints, larger values delay first paint". After it has yielded
`kNumYieldsWithDefaultBudget = 2` times (`:103`), it switches to `kInfiniteTokenizationBudget = 1e7`:
"to allow a quick first contentful paint, followed by a larger rendering lifecycle that processes
the remainder of the page" (`:790`–`:800`). Yielding lets the event loop run a frame, so the user
sees something early. A **preload scanner** looks ahead for `<link>`, `<script>` and `<img>` URLs,
so their downloads start before the parser reaches them. It can run on its own thread
(`kThreadedPreloadScanner`, `:116`).

### Style: which rules match which element

For every element whose style is dirty, `StyleResolver::ResolveStyle`
(`core/css/resolver/style_resolver.cc:1425`) collects the matching rules (`MatchAllRules`, `:1326`),
sorts them by cascade order and computes a `ComputedStyle`. Two ideas keep this fast:

1. **Rule buckets.** When a stylesheet is parsed, each rule goes into a bucket keyed by its
   *rightmost* simple selector: `id_rules_`, `class_rules_`, `tag_rules_`, or
   `universal_rules_` (`core/css/rule_set.h:422`–`:471`). For `<div class="card c3">`, only rules
   ending in `#id`, `.card`, `.c3`, `div` or `*` are even tried
   (`ElementRuleCollector::CollectMatchingRules`, `core/css/element_rule_collector.cc:787`).
2. **Right-to-left matching.** Matching starts at the rightmost compound selector and walks *up*
   the tree. For a descendant combinator (`.c3 b`) the checker loops over ancestors:
   `for (next_context.element = ParentElement(next_context); ...)`
   (`core/css/selector_checker.cc:1105`–`:1111`). Most candidates fail at the first step, so
   the expensive ancestor walk rarely runs.

A **MatchedPropertiesCache** (`style_resolver.cc:1925`) lets elements that matched the same set of
declarations share the computed result instead of recomputing it.

### Invalidation: when something changes, restyle as little as possible

Changing `el.className` must not restyle the whole document. At stylesheet load, Blink builds
**invalidation sets** from the selectors. The examples in
`core/css/invalidation/invalidation_set.h:64`–`:94` show how they work:

```
// .y .z {}
//   For class y we will have a DescendantInvalidationSet containing class z.
// .x ~ .z {}
//   For class x we will have a SiblingInvalidationSet containing class z, with
//   invalidatesSelf (the sibling itself is invalidated).
// .v * {}
//   For class v we will have a DescendantInvalidationSet with
//   wholeSubtreeInvalid.
```

So adding class `y` to an element schedules a walk of its subtree that marks only descendants with
class `z` for recalc (`style_invalidator.cc`). A rule like `.v *` forces the whole subtree. Selector
shape decides how much a class toggle costs.

After recalc, each `LayoutObject` compares old and new style as a `StyleDifference`: does this
change need layout, paint invalidation, or neither? `LayoutObject::AdjustStyleDifference`
(`core/layout/layout_object.cc:3129`) refines that answer. For example: "for decoration/color
property changes, invalidation is only needed if we have style or text affected by these
properties" (`:3139`).

**Experiment: a page load in a trace.** I served a page with 300 `<div class="card c{i%7}">` cards
(each with a `<span>` and a `<b>`), one external stylesheet and one inline script, and recorded a
trace with all categories. The renderer main thread showed:

| Trace event | count | total time |
|---|---|---|
| `ParseHTML` | 3 | 9.59 ms |
| `ParseAuthorStyleSheet` | 1 | 0.25 ms |
| `EvaluateScript` | 1 | 0.62 ms |
| `UpdateLayoutTree` (style recalc) | 1, `elementCount` = 907 | 1.11 ms |
| `Layout` | 1, dirty/total objects = 2105/2105 | 15.23 ms |
| `PrePaint` | 2 | 5.55 ms |
| `Paint` | 1 | 1.47 ms |
| `Layerize` | 2 | 0.17 ms |
| `RasterTask` (renderer worker thread) | 9 | 2.04 ms |

`Performance.getMetrics` agreed: `Nodes` 2125, `LayoutObjects` 2110, `LayoutCount` 1,
`RecalcStyleCount` 1. The parser ran in 3 chunks (the budget yields). Style touched 907 elements
(300 cards × 3 elements plus the page skeleton). Text nodes need no selector matching but do get
LayoutObjects, which is why there are 2105 of those. **On this page, the first layout cost
14× as much as style recalc.**

The whole trace had 32,856 events. The busiest categories were `toplevel.flow` (8,745) and
`toplevel` (5,428), which are task scheduling, then `cc` (2,207), `devtools.timeline` (2,205),
`blink` (812) and `viz` (668). The busiest threads were the browser's `CrBrowserMain` (10,240
events), the browser IO thread (4,705) and the renderer's `CrRendererMain` (3,713).

## 3. Layout (LayoutNG): constraint space in, immutable fragments out

**The idea.** Layout computes where every box goes and how big it is. Chromium's current layout
engine, **LayoutNG**, has a functional shape: a node is laid out with an input **constraint space**
(available size, writing mode, whether it starts a new formatting context) and returns a
**LayoutResult** holding an immutable **PhysicalFragment**. The fragments form a tree, the
*fragment tree*. Paint and hit testing read only that tree.

Evidence:

- The root: `LayoutView::LayoutRoot` (`core/layout/layout_view.cc:846`) builds a constraint space
  the size of the viewport (the "initial containing block") and runs
  `BlockNode(this).Layout(builder.ToConstraintSpace());` (`:909`).
- `core/layout/layout_result.h:41`: "The LayoutResult stores the resulting data from layout. This
  includes geometry information in form of a PhysicalFragment, which is kept around for painting,
  hit testing, etc."
- `class CORE_EXPORT PhysicalBoxFragment final : public PhysicalFragment`
  (`core/layout/physical_box_fragment.h:37`).
- Layout is driven by `LocalFrameView::UpdateLayout` (`core/frame/local_frame_view.cc:917`). It
  emits the `"Layout"` trace event with `beginData` (`:939`), which is where the
  `dirtyObjects/totalObjects` numbers in my traces come from, and calls `PerformLayout()` (`:774`).

Because a fragment is immutable and depends only on its node's style and its constraint space,
layout can **cache** results: if neither has changed, the old fragment is reused. (The cache entry
point is `LayoutBox::CachedLayoutResult` in `layout_box.cc`. I saw it exists but did not read it
closely.) Fragments also make block fragmentation work (columns, printing): one element can produce
several fragments, one per column or page.

The trace above showed `Layout dirtyObjects/totalObjects: 9/9 2105/2105 1/9 9/9`. The first
layout saw all 2105 objects dirty. A later one in a 9-object WebUI page touched 1 of 9. Layout is
incremental: dirty bits travel up from the changed node, and only marked subtrees are revisited.

## 4. Pre-paint, paint and layerize: property trees and display lists

### The document lifecycle

Blink tracks its progress through the pipeline in a state machine,
`DocumentLifecycle::LifecycleState` (`core/dom/document_lifecycle.h:49`). Each phase moves the
document forward. Any DOM or style mutation moves it back to "dirty", and the next reader has to
bring it forward again.

```mermaid
stateDiagram-v2
    direction TB
    [*] --> kVisualUpdatePending
    kVisualUpdatePending --> kInStyleRecalc
    kInStyleRecalc --> kStyleClean
    kStyleClean --> kInPerformLayout
    kInPerformLayout --> kLayoutClean
    kLayoutClean --> kInCompositingInputsUpdate
    kInCompositingInputsUpdate --> kCompositingInputsClean
    kCompositingInputsClean --> kInPrePaint
    kInPrePaint --> kPrePaintClean
    kPrePaintClean --> kInPaint
    kInPaint --> kPaintClean
    kPaintClean --> kVisualUpdatePending: DOM or style mutation
    kLayoutClean --> kVisualUpdatePending: script writes style
```

`LocalFrameView::UpdateLifecyclePhasesInternal` (`local_frame_view.cc:2594`) runs the phases in
order. It loops when a step dirties things again: "Any of these steps can dirty style or layout and
require repeating the lifecycle phases" (`:2612`). ResizeObserver callbacks are one example.

### Pre-paint: property trees

`PrePaintTreeWalk::WalkTree` (`core/paint/pre_paint_tree_walk.cc:83`) walks the layout tree once
in DOM order. It does two jobs (`core/paint/README.md:212`–`:222`): **paint invalidation** (which
display items are now stale) and **building paint property trees**.

There are four property trees: **transform, clip, effect** (opacity, filters, blend) **and scroll**
(`platform/graphics/paint/README.md`, "Paint properties"). Each node points to its parent. A box
with `transform: translateX(…)` gets a transform node
(`FragmentPaintPropertyTreeBuilder::UpdateTransform`, `paint_property_tree_builder.cc:1748`). A box
with `opacity` gets an effect node (`UpdateEffect`, `:2217`). The point of the trees is that
*painted content does not contain these values*. Content is painted in its own local space, and
"this text is under transform node T7 and effect node E3" is recorded next to it. Change T7's
matrix, and nothing has to be repainted.

### Paint: display items grouped into chunks

Paint walks the fragment tree in paint order (stacking contexts, z-index) with static painter
classes like `BoxFragmentPainter`. It appends **display items** (a recorded drawing such as "fill
this rect", "draw this text run") to the one `PaintController` per frame
(`core/paint/README.md:389`–`:401`). Runs of consecutive items with the same property-tree state
become a **PaintChunk**. Paint is cached: "When a painter would create a `DrawingDisplayItem`
exactly the same as the display item created in the previous painting, we'll reuse the previous one"
(`:411`).

### Layerize: chunks → cc::Layers

`LocalFrameView::PushPaintArtifactToCompositor` (`local_frame_view.cc:3450`) emits the `"Layerize"`
trace event (`:3480`) and runs `PaintArtifactCompositor`. That class decides which chunks get their
own `cc::Layer` and which are merged. From `platform/graphics/compositing/README.md`: a chunk gets a
new layer if it needs a foreign layer (video, canvas), or if it "cannot merge with any existing layer,
due incompatible direct compositing reasons", or if it overlaps such a layer. "In the worst case,
this algorithm has an O(n^2) running time". The code is `Layerizer::LayerizeGroup`
(`paint_artifact_compositor.cc:842`) and its overlap test `MightOverlap` (`:964`).

When chunks merge into one layer, their differing transforms are baked ("flattened") into that
layer's drawing (README, "Flattening property tree nodes"). This matters a lot in section 5: a
transform change on a **merged** chunk changes the pixels of the shared layer, so it needs
re-raster. A transform change on a chunk with its **own** layer changes only a number in a cc
transform node.

`PaintArtifactCompositor::TryFastPathUpdate` (`:1379`) skips the full layerization when nothing
structural changed (`case UpdateType::kNone: return true;`).

## 5. Why `transform` and `opacity` animations skip layout and paint

**The idea.** Animating `left` changes geometry: layout must run, the box must repaint, and its
tiles must re-raster, every frame, on the main thread. Animating `transform` or `opacity` changes
only a value in a property-tree node. If the element has its own composited layer, the compositor
thread can apply the new value at draw time, and **the main thread is not involved at all**.

Evidence:

- The properties Blink can hand to the compositor are listed in
  `core/animation/compositor_animations.cc:77`: `kBackdropFilter, kFilter, kOpacity, kRotate, kScale,
  kTransform, kTranslate`, plus `kBackgroundColor` and `kClipPath` through paint worklets. `left`,
  `width` and `top` are not there. Properties that are not supported get the `kUnsupportedCSSProperty` disposition (`:172`) and stay on the main thread.
- cc runs those animations itself. From `docs/how_cc_works.md` ("Animation", a design doc): the
  framework "supports keyframe based animations of transform lists, opacity, and filter lists
  which directly manipulate those values on the relevant TransformNode / EffectNode in the property
  tree". The compositor thread ticks them in `LayerTreeHostImpl::Animate`
  (`cc/trees/layer_tree_host_impl.cc:920`).
- When the main thread *does* update a composited transform, pre-paint takes a shortcut:
  `DirectlyUpdateCcTransform` (`paint_property_tree_builder.cc:1221`) and `DirectlyUpdateCcOpacity`
  (`:1243`) patch the cc property node directly and downgrade the change to
  `kChangedOnlyCompositedValues`. No re-layerize, no repaint. The paint README calls this the
  "property tree update optimization" (`core/paint/README.md:448`), and its current scope is
  "transform updates and opacity updates" (`:468`).

```mermaid
flowchart TD
    change["A CSS property changes"] --> q1{"Does it change geometry?<br/>width, left, top, font-size ..."}
    q1 -- "yes" --> L["Style → Layout → Pre-paint → Paint<br/>→ Layerize → Commit → Raster → Draw"]
    q1 -- "no" --> q2{"Only paint?<br/>background-color, outline-color ..."}
    q2 -- "yes" --> P["Style → Pre-paint → Paint<br/>→ Commit → Raster → Draw<br/>(no layout)"]
    q2 -- "no: transform or opacity" --> q3{"Element has its own<br/>composited layer?"}
    q3 -- "yes: CSS animation or will-change" --> C["Update a cc property node → Draw<br/>no layout, paint or raster;<br/>a CSS animation needs no main thread"]
    q3 -- "no: merged into a parent layer" --> R["Style → Pre-paint → Layerize<br/>→ Commit → Raster (no layout, no paint)"]
```

The `color` property is left out of the "only paint" box on purpose: in section 6 a `color` change
did cause layout.

**Experiment: `left` vs `transform`, counted over 1 second.** A 100×100 box moves 300 px per
second next to a paragraph of text. I ran six variants, each in a fresh tab. For each variant I
took a 1-second trace and the `Performance.getMetrics` deltas over the same second. Five of the
six pages also run a small `requestAnimationFrame` counter. It shows that frames were produced, and
it is also the thing that wakes the main thread. Results (`rAF` = rAF callbacks; Layout, Paint and
RasterTask are trace event counts):

| Variant | rAF | LayoutCount | RecalcStyleCount | `Paint` | `RasterTask` | compositor `DrawFrame` | main-thread TaskDuration |
|---|---|---|---|---|---|---|---|
| CSS `@keyframes` on `left` | 60 | 60 | 60 | 120 | 83 | 60 | 43.4 ms |
| CSS `@keyframes` on `transform` | 60 | **0** | 60 | **0** | **0** | 61 | 17.6 ms |
| CSS `transform`, no rAF on page | 0 | **0** | **0** | 0 | 0 | 61 | **2.1 ms** |
| rAF sets `style.left` | 60 | 61 | 61 | 122 | 76 | 60 | 80.0 ms |
| rAF sets `style.transform` | 60 | 0 | 61 | 0 | 76 | 61 | 30.2 ms |
| same + `will-change: transform` | 61 | 0 | 62 | 0 | **0** | 61 | 33.0 ms |

What this shows:

- **`left` costs one layout, two Paint events and more than one raster task per frame**, at 60 fps.
- **CSS `transform` animation: zero layout, zero paint, zero raster.** On the page with no rAF,
  the main thread did nothing at all: `RecalcStyleCount` 0 and 2.1 ms of tasks in a second, while
  the renderer's compositor thread still produced 61 `DrawFrame`s. The animation lived entirely on
  the compositor. With a rAF loop on the page, the main thread wakes every frame anyway and also
  ticks the animation's style (60 recalcs), but it still skips layout, paint and raster.
- **JS-driven `transform` without a layer skips layout and paint, but not raster.** There were 76
  raster tasks, about as many as for `left`. The trace has `PaintArtifactCompositor::Update` (a
  full layerization) every frame. My reading, inferred from the README's flattening rule (not
  traced into the code): without a compositing reason, the box's chunk is merged into the root
  layer, so moving it changes that layer's pixels.
- **Adding `will-change: transform` makes the raster tasks go to 0.** The box gets its own layer,
  and each frame only changes a transform node. That is the real effect of `will-change`.

**Experiment: block the main thread.** I repeated two variants, and during the measured second
ran a script that spins the main thread for 500 ms:

| Variant | main-thread TaskDuration | compositor `DrawFrame` in 1 s | `Layout` in 1 s |
|---|---|---|---|
| CSS `left` animation | 530.1 ms | **32** | 31 |
| CSS `transform` animation (no rAF) | 501.7 ms | **61** | 0 |

With `left`, half the frames were lost: the animation needs the main thread, and the main thread
was busy. The `transform` animation kept all 61 frames, because it never needed the main thread.
**This is the main reason to animate `transform` and `opacity`. Compositor animations keep running
while JavaScript is blocking the main thread.**

```mermaid
xychart-beta
    title "Main-thread task time during 1 s of animation (ms)"
    x-axis ["CSS left", "CSS tf", "CSS tf no rAF", "rAF left", "rAF tf", "rAF tf + wc"]
    y-axis "ms of main-thread tasks" 0 --> 90
    bar [43.4, 17.6, 2.1, 80.0, 30.2, 33.0]
```

(`tf` = `transform`, `wc` = `will-change: transform`.)

## 6. Forced synchronous layout (layout thrashing)

**The idea.** Blink is lazy. Writing `el.style.width = '120px'` only marks things dirty, and the
real work is done once, at the next frame. But some reads, such as `offsetHeight`,
`getBoundingClientRect()` and `getComputedStyle(...).width`, must return a correct value *now*.
So they force style and layout to run synchronously, inside your script. Write, read, write, read
in a loop, and you pay a full layout per iteration instead of one per frame.

Evidence, the whole call chain:

- `int Element::OffsetHeight()` starts with
  `GetDocument().UpdateStyleAndLayoutForNode(this, DocumentUpdateReason::kJavaScript);`
  (`core/dom/element.cc:2515`). The JS binding `HTMLElement::offsetHeightForBinding` does the same
  (`core/html/html_element.cc:4517`).
- `Document::UpdateStyleAndLayoutForNode` (`core/dom/document.cc:3031`): "For all nodes we must have
  up-to-date style and have performed layout to do any location-based calculation", then
  `UpdateStyleAndLayout(reason)`.
- `Document::UpdateStyleAndLayout` (`:3172`) computes `is_potentially_clean`. If the reason is not
  `kBeginMainFrame`, it calls `frame_view->WillStartForcedLayout(reason, ...)` (`:3188`). That is
  the "forced layout" bookkeeping DevTools uses for its warnings. Then it runs
  `frame_view->UpdateStyleAndLayout()`. If nothing is dirty, this is cheap. That is why reads alone
  cost almost nothing.

```mermaid
sequenceDiagram
    participant JS as Your script (V8)
    participant DOM as Element / Document
    participant LV as LocalFrameView
    JS->>DOM: el.style.width = "123px"
    DOM-->>DOM: mark style dirty (cheap)
    JS->>DOM: el.offsetHeight
    DOM->>DOM: UpdateStyleAndLayoutForNode(kJavaScript)
    DOM->>LV: WillStartForcedLayout
    LV->>LV: style recalc
    LV->>LV: UpdateLayout → PerformLayout
    LV-->>JS: height, now correct
    Note over JS,LV: repeat 1000 times = 1000 layouts.<br/>Batched: all writes, then all reads = 1 layout.
```

**Experiment.** I used 1000 `<div>`s with wrapping text and 5 rounds of each variant, and recorded
the median wall time with `LayoutCount` and `RecalcStyleCount` deltas from `Performance.getMetrics`:

| Loop body (×1000) | wall time | layouts | style recalcs | layout time |
|---|---|---|---|---|
| write `width`, read `offsetHeight` (interleaved) | **774.9 ms** | 1000 | 1000 | 735.8 ms |
| all `width` writes, then all reads (batched) | **19.3 ms** | 1 | 1 | 16.6 ms |
| write `color`, read `offsetHeight` | 665.2 ms | 1000 | 1000 | 617.3 ms |
| write `background-color`, read `offsetHeight` | 8.2 ms | 0 | 1000 | 0 |
| write `outline-color`, read `offsetHeight` | 8.2 ms | 0 | 1000 | 0 |
| reads only | 0.7 ms | 0 | 0 | 0 |

A first run with the first four rows gave the same shape (1192.7 ms interleaved vs 25.0 ms batched,
on a busier CPU). Batching made the loop **40–48× faster**. The exact layout count tells the whole
story: 1000 forced layouts against 1.

Two surprises worth recording:

- A `background-color` write still forces a **style** recalc per read (1000 of them), but no layout,
  because that property cannot change geometry. That costs about 8 µs per iteration, against about
  775 µs for `width`.
- **`color` forced 1000 layouts**, even though text color does not change geometry. I measured this
  but did not find the reason in the source. My unverified guess is that a `color` change marks the
  element's text for a layout-level update. In practice: do not assume a "paint-only" property is
  safe to interleave with reads. Measure it.

```mermaid
xychart-beta
    title "1000 iterations of write + read offsetHeight (median ms)"
    x-axis ["width interleaved", "color interleaved", "batched width", "bg-color interleaved", "reads only"]
    y-axis "ms" 0 --> 800
    bar [774.9, 665.2, 19.3, 8.2, 0.7]
```

## 7. Commit, compositor thread, raster, draw: the frame and the event loop

### One frame, end to end

The renderer has two important threads. The **main thread** runs JavaScript and everything in
sections 2–4. The **compositor thread** (called `Compositor` in traces) owns cc's copy of the
layers. It also handles scrolling, compositor animations and drawing. The design doc
`docs/how_cc_works.md` describes the steps:

1. A **BeginFrame** arrives from Viz on each vsync. On the compositor thread this is
   `BeginImplFrame`.
2. If the main thread has work (dirty DOM, a pending rAF), the scheduler sends **BeginMainFrame**.
   `SchedulerStateMachine::ShouldSendBeginMainFrame` (`cc/scheduler/scheduler_state_machine.cc:511`)
   says "Do not send more than one begin main frame in a begin frame." With no main-thread damage,
   steps 3–5 are skipped (`docs/life_of_a_frame.md`, step [3]).
3. On the main thread, `ProxyMain::BeginMainFrame` (`cc/trees/proxy_main.cc:174`) runs the
   "update the rendering" steps of the HTML spec. `PageAnimator::ServiceScriptedAnimations`
   (`core/page/page_animator.cc:122`) has spec step numbers in its comments: resize events (step 8,
   `:260`), scroll events (9, `:267`), media queries (10, `:278`), animations and their events
   (11, `:293`), fullscreen (12, `:324`) and **rAF callbacks** (14, `:334`). Then come style,
   layout, pre-paint, paint and layerize, and `UpdateLayers` (`proxy_main.cc:453`).
4. **Commit.** "Rather than sending an ipc, commit is done by blocking the main thread and copying
   data over" (how_cc_works.md, "Commit Flow"). The main thread posts `NotifyReadyToCommitOnImpl`
   (`proxy_main.cc:556`) and waits. The compositor copies the layer list into its **pending tree**.
5. **Raster.** The `TileManager` (`cc/tiles/tile_manager.cc:686` `PrepareTiles`, `:1273`
   `ScheduleTasks`) splits each picture layer into tiles (`default_tile_size(gfx::Size(256, 256))`,
   `cc/trees/layer_tree_settings.cc:17`) and rasterizes the visible and near-visible ones on worker
   threads with Skia. With GPU raster, paint ops are serialized to the GPU process. Without it,
   bitmaps are drawn in shared memory (how_cc_works.md, "Raster Buffer Providers").
6. **Activate.** When the needed tiles are ready, the pending tree becomes the **active tree**.
   Pending and active trees exist so that "all of that rasterization must be complete before any
   of those new tiles can be presented". Meanwhile, the active tree keeps scrolling and animating.
7. **Draw.** The compositor turns the active tree into a `CompositorFrame` of quads and sends it to
   Viz. "Draw" in cc does not draw pixels. Viz aggregates the frames from all renderers and the
   browser UI, then draws and swaps (life_of_a_frame.md, steps [9]–[17]).

```mermaid
sequenceDiagram
    participant Viz as Viz (GPU process)
    participant CT as Renderer compositor thread
    participant MT as Renderer main thread
    participant RW as Raster worker
    Viz->>CT: BeginFrame (vsync)
    CT->>CT: BeginImplFrame: tick compositor animations, scroll
    CT->>MT: BeginMainFrame (only if main-thread damage)
    MT->>MT: rAF callbacks, style, layout,<br/>pre-paint, paint, layerize
    MT->>CT: NotifyReadyToCommit (main thread blocks)
    CT->>CT: Commit: copy into pending tree
    CT-->>MT: unblock
    CT->>RW: raster dirty tiles (Skia)
    RW-->>CT: tiles ready
    CT->>CT: Activate: pending → active tree
    CT->>Viz: SubmitCompositorFrame (quads)
    Viz->>Viz: aggregate surfaces, draw, swap
```

**Evidence from the traces.** The trace counts in section 5 line up with this exactly. Every
variant had 60–62 `BeginMainThreadFrame` and `Commit` events on `CrRendererMain`, and
`ActivateLayerTree`, `DrawFrame` and `ProxyImpl::ScheduledActionDraw` on `Renderer/Compositor`.
`RasterTask` ran on `Renderer/ThreadPoolForegroundWorker`, and `Display::DrawAndSwap` ran on
`GPU Process/VizCompositorThread`. In the "CSS transform, no rAF" run, the main-thread events were
**absent**, and only `DrawFrame` and `PrepareToDraw` (compositor) and `DrawAndSwap` (Viz) remained.
In the "idle" run (only a rAF counter, nothing changing), there were 62 `BeginMainThreadFrame`s but
no `DrawFrame`. The main thread ran its callbacks, found no damage, and cc drew nothing.

### What the GPU path looks like without a GPU

`SystemInfo.getInfo` and the `chrome://gpu` page (both readable headless) reported:

```
device:      ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero)), SwiftShader driver-5.0.0)
Compositing:     Software only. Hardware acceleration disabled
Rasterization:   Software only. Hardware acceleration disabled
Multiple Raster Threads: Disabled
Skia Graphite:   Disabled        skiaBackendType = "None"
WebGL / WebGPU:  Software only, hardware acceleration unavailable
```

So in my runs, raster drew bitmaps on the CPU with Skia, and Viz composited them in software. The
pipeline *structure* (threads, commit, tiles, activation, Viz) was identical to the GPU case,
which is why the event counts above still mean something. Only the backend differed.

### The event loop and frames

A renderer's main thread runs an event loop: take one task (a network callback, a timer, an input
event), run it, then drain all **microtasks** (promise reactions). Between tasks, at most once per
vsync, the loop gets a **rendering opportunity**. That runs the "update the rendering" steps above:
rAF callbacks, then style, layout and paint. So `requestAnimationFrame` is "run this just before
the next frame is computed". It is the right place for visual writes, because the style and layout
that follow will see them. V8 runs the JavaScript and the microtask queue (see
[`05-v8.md`](05-v8.md)). Blink owns the task queues and the frame.

```mermaid
flowchart TD
    task["Run one task<br/>timer, network, input, postMessage"] --> micro["Drain microtasks<br/>Promise.then, queueMicrotask"]
    micro --> q{"Rendering opportunity?<br/>(BeginMainFrame from cc,<br/>about once per vsync)"}
    q -- "no" --> task
    q -- "yes" --> steps["resize, scroll, media queries,<br/>animations + events"]
    steps --> raf["rAF callbacks<br/>(then microtasks)"]
    raf --> life["style → layout → pre-paint<br/>→ paint → layerize"]
    life --> commit2["commit to compositor thread"]
    commit2 --> task
```

**Experiment: ordering and frame interval.** In one script I queued a `setTimeout(0)`, a promise
reaction, a `queueMicrotask`, a `requestAnimationFrame` and a `postMessage`, then logged a line
synchronously. Then I chained 121 rAFs and measured the intervals between their timestamps.

```
order: ["sync", "microtask", "queueMicrotask", "rAF", "setTimeout 0"]
rAF intervals (n=120): min 16.50 ms, median 16.70 ms, max 16.80 ms
```

Synchronous code runs first, then *all* microtasks, in queue order. In this run the rAF fired
before the `setTimeout(0)`. That depends on where in the vsync cycle the script ran, so don't rely
on it either way. Headless Chrome uses a 60 Hz begin-frame source, about 16.7 ms per frame. In the
section 5 experiments this showed up as 60–62 BeginMainFrames per second.

## Things that make Chromium's renderer special

- **Process per site, and it's real.** A cross-site iframe got its own OS process, and CDP showed
  it as a separate target. Turning isolation off saved one ~100 MB process per cross-site frame.
- **Everything is a cached, incremental pipeline.** Invalidation sets restyle only what a selector
  can affect. Immutable LayoutNG fragments are reused when the constraint space is unchanged.
  Display items are reused when unchanged. Layerization has a fast path. Tiles re-raster only where
  invalidated.
- **Property trees separate *what is drawn* from *where and how*.** That one design choice is what
  lets transform, opacity and scroll update without repainting, and what lets the compositor
  thread animate and scroll while JavaScript is busy (61 of 61 frames under a 500 ms block, against
  32 for `left`).
- **Two trees on the compositor side (pending and active).** New content is never shown
  half-rastered, and the old content stays interactive while the new content rasters.
- **`cc` is not "the" compositor.** In Chromium, "draw" means "build a frame of quads". The actual
  pixels are composed by Viz in the GPU process, which merges every renderer's frames and the
  browser UI.
- **Reads can be the expensive part.** `offsetHeight` is a function call that may run the whole
  style and layout pipeline. 1000 of them interleaved with writes cost 40× more than batching.

## Where to start reading

| File | What it shows |
|---|---|
| `docs/how_cc_works.md`, `docs/life_of_a_frame.md` | the compositor, commit, trees, raster, scheduling, in prose |
| `docs/process_model_and_site_isolation.md` | site instances, process locks, the modes per platform |
| `third_party/blink/renderer/core/frame/local_frame_view.cc` | `UpdateLifecyclePhasesInternal` (`:2594`): the whole main-thread pipeline |
| `third_party/blink/renderer/core/dom/document_lifecycle.h` | the lifecycle states |
| `third_party/blink/renderer/core/dom/document.cc` | `UpdateStyleAndLayout` (`:3172`): forced layout |
| `third_party/blink/renderer/core/css/invalidation/invalidation_set.h` | how class/id changes find the elements to restyle |
| `third_party/blink/renderer/core/css/selector_checker.cc` | right-to-left selector matching |
| `third_party/blink/renderer/core/layout/layout_view.cc` | `LayoutRoot`: where LayoutNG starts |
| `third_party/blink/renderer/core/paint/README.md` | pre-paint, property trees, paint chunks, caching |
| `third_party/blink/renderer/platform/graphics/compositing/README.md` | the layerization algorithm |
| `third_party/blink/renderer/core/animation/compositor_animations.cc` | which properties can animate on the compositor |
| `cc/trees/proxy_main.cc`, `cc/trees/proxy_impl.cc` | BeginMainFrame and commit across the two threads |
| `cc/scheduler/scheduler_state_machine.cc` | when to send BeginMainFrame, commit, activate, draw |

Further reading (not used for any claim above): "Life of a Pixel" (Chromium slides) and the
RenderingNG series on developer.chrome.com.

Things to try (Chrome 156, headless, any CDP client):

```bash
google-chrome --headless --remote-debugging-port=9222 about:blank &
# then over CDP:
#   Performance.enable / Performance.getMetrics  → LayoutCount, RecalcStyleCount, LayoutDuration
#   Tracing.start {includedCategories: ["devtools.timeline","cc","viz","blink"]}
#     → count Layout / Paint / RasterTask / DrawFrame per thread
#   SystemInfo.getInfo                           → the chrome://gpu feature status
ps -eo pid,ppid,rss,args | grep -- '--type='     # the process zoo
google-chrome --headless --disable-site-isolation-trials ...   # compare renderer counts
```

In a normal (non-headless) Chrome, DevTools → Rendering → "Paint flashing" and "Layer borders"
show the same story visually. A `left` animation flashes green every frame. A `transform`
animation with `will-change` does not.

---

[← 20. ripgrep and tree-sitter](20-ripgrep-tree-sitter.md) · [Index](README.md) · [22. Lua →](22-lua.md)

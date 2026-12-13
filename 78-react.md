# React: elements, fibers, lanes, and a scheduler that yields every 5 ms

Source read: `facebook/react` at `76baa3b` (2026-10-31, "[DevTools] Find non-resource hoistable
instances in the facade"; `packages/react/package.json` says 19.3.0), a shallow sparse clone.
Files read: `packages/react-reconciler/src/{ReactFiberWorkLoop.js, ReactFiberBeginWork.js,
ReactFiberCompleteWork.js, ReactFiberCommitWork.js, ReactChildFiber.js, ReactFiberHooks.js,
ReactFiberLane.js, ReactFiber.js, ReactFiberFlags.js, ReactHookEffectTags.js,
ReactFiberRootScheduler.js, ReactEventPriorities.js, ReactFiberThenable.js, ReactFiberThrow.js}`,
`packages/scheduler/src/{forks/Scheduler.js, SchedulerFeatureFlags.js}`,
`packages/shared/ReactFeatureFlags.js`, `packages/react-dom-bindings/src/client/{ReactFiberConfigDOM.js,
ReactDOMComponentTree.js}`, `packages/react-dom-bindings/src/events/ReactDOMEventListener.js`, and an
outline of `compiler/packages/babel-plugin-react-compiler/src/{Entrypoint/Pipeline.ts,
ReactiveScopes/CodegenReactiveFunction.ts}`.
Docs and essays cited **from memory, not re-fetched for this note**: Andrew Clark,
*React Fiber Architecture* (github.com/acdlite/react-fiber-architecture, 2016); Dan Abramov,
*React as a UI Runtime* (overreacted.io, 2019) and *Why Do React Hooks Rely on Call Order?* (2018);
react.dev pages *Preserving and Resetting State*, *useTransition*, *useDeferredValue*, *useEffect*,
*Server Components*, and *React Compiler*.
Experiments ran on npm builds: **react / react-dom 19.3.1**, **scheduler 0.28.0**, jsdom 30.1.3,
esbuild 0.28.2, @babel/core 8.1.0 + @babel/preset-react 8.0.1, **babel-plugin-react-compiler 1.0.0**,
Node v26.12.1, and **Google Chrome 156.0.8078.79** (`--headless=new`) driven over the DevTools
protocol (CDP) with `chrome-remote-interface` 0.34.0. The source is `main` a little after the npm
release. I checked the parts that matter here (the yield loop, the 5 ms interval) in the shipped
bundle; they are the same. The test machine is a VM: 1 vCPU, 2 GB RAM, shared with other workloads.
The load average was 3.3-3.6 during the Chrome runs (a neighbour was compiling C++), so every
wall-clock number below is inflated and noisy. I report counts (renders, slices, mutations), which
do not depend on load, next to the times, and say where one run was clearly hit by a neighbour.

## What it is

React is a JavaScript library for building user interfaces from **components**. A component is a
function that takes inputs (`props`) and returns a description of what should be on screen. You
never touch the DOM (the browser's tree of page nodes) yourself. You say "the screen should look
like *this* now", and React works out the smallest set of DOM changes that gets from the old
screen to the new one.

That description is a tree of **elements**: small, immutable, throw-away objects such as
`{type: 'li', key: '7', props: {children: 'item 7'}}`. A component returns new elements on every
render. React keeps a second, long-lived tree of **fibers**, one per element position. A fiber
is a mutable record that remembers that component's state, its hooks, its DOM node, and what work
is still pending. Comparing the new elements with the existing fibers is called
**reconciliation**.

An update goes through two phases:

1. **Render phase.** React calls your components and diffs the result against the fibers. It
   builds a *work-in-progress* fiber tree and marks fibers with **flags** ("insert this",
   "update that", "run this effect"). Nothing visible changes yet, so this phase can be paused,
   thrown away, and restarted. This is what makes "concurrent React" possible.
2. **Commit phase.** React walks the flagged fibers and applies the DOM mutations. It then runs
   layout effects, lets the browser paint, and runs passive effects (`useEffect`). This phase is
   synchronous and cannot be interrupted.

Between the two sits a **scheduler**. Every update gets a priority, encoded as a bit called a
**lane**. Urgent work (a click) runs at once. Non-urgent work (a transition) runs in slices of
about 5 ms, and between slices React gives the main thread back to the browser so it can handle
input and paint. JavaScript has no threads to preempt, so React yields on its own, by choice:
cooperative scheduling, the same idea as Tokio's budget in [33-tokio.md](33-tokio.md)
(section 6). The JS itself runs in V8 ([05-v8.md](05-v8.md)). The DOM mutations then feed the
browser's style → layout → paint pipeline and its event loop ([21-browser-rendering.md](21-browser-rendering.md),
sections 2-7). This note covers how React decides *what* to hand to that pipeline, and *when*.

```mermaid
flowchart TD
    ev["event: click, input, fetch done"] --> set["setState(x)<br/>update queued on a fiber, lane picked"]
    set --> sch["root scheduler (microtask)<br/>picks the highest-priority lanes"]
    sch --> sched["Scheduler task via MessageChannel<br/>or a microtask for SyncLane"]
    sched --> render["RENDER PHASE, can be interrupted<br/>workLoop: beginWork down, completeWork up<br/>components called, children diffed, flags set"]
    render -- "shouldYield, about every 5 ms" --> sched
    render --> commit["COMMIT PHASE, synchronous<br/>before-mutation, mutation (DOM writes), layout effects"]
    commit --> browser["browser: style, layout, paint<br/>see 21-browser-rendering.md"]
    commit --> passive["passive effects (useEffect)<br/>same task for discrete events, else a later task"]
```

Size of the main files (`wc -l`):

| File | Lines | Role |
|---|---|---|
| `react-reconciler/src/ReactFiberWorkLoop.js` | 5,700 | the work loop, render/commit drivers, update scheduling |
| `react-reconciler/src/ReactFiberBeginWork.js` | 4,508 | `beginWork`: call a component, diff its children |
| `react-reconciler/src/ReactFiberCompleteWork.js` | 2,100 | `completeWork`: create DOM nodes, bubble flags |
| `react-reconciler/src/ReactFiberCommitWork.js` | 5,539 | the three commit sub-phases and the passive phase |
| `react-reconciler/src/ReactChildFiber.js` | 2,240 | child reconciliation: keys, types, list diff |
| `react-reconciler/src/ReactFiberHooks.js` | 5,265 | every hook, the dispatcher, `setState` |
| `react-reconciler/src/ReactFiberLane.js` | 1,304 | the 31 lanes and their bit tricks |
| `scheduler/src/forks/Scheduler.js` | 613 | priority heap, 5 ms slices, MessageChannel loop |
| `react-dom-bindings/src/client/ReactFiberConfigDOM.js` | 7,020 | the DOM "host config": `createInstance`, `commitUpdate`, ... |

The reconciler knows nothing about the DOM. It calls a **host config**, a set of functions such as
`createInstance`, `appendChild`, `insertBefore`, `removeChild` and `commitUpdate`
(`ReactFiberConfigDOM.js:531`, `:1028`, `:1131`, `:1209`, `:995`). React Native and the test
renderer plug in their own host configs.

## 1. Elements vs fibers, and the two trees (double buffering)

An element is just data, created by `jsx()`/`createElement` and thrown away after the render. A
fiber is the persistent unit of work. `FiberNode` (`ReactFiber.js:134`) has, among others:

| Field | Meaning |
|---|---|
| `tag` | kind of fiber: 0 FunctionComponent, 3 HostRoot, 5 HostComponent (a DOM element), 6 HostText, ... |
| `type`, `key` | component function or tag string, and the key. Together these are the fiber's identity |
| `return`, `child`, `sibling`, `index` | tree links: parent, first child, next sibling, position |
| `pendingProps`, `memoizedProps` | props for this render and props of the last finished render |
| `memoizedState` | for function components: **the first hook** of a linked list (section 7) |
| `updateQueue` | pending updates, or for function components the effect ring and the compiler's memo cache |
| `stateNode` | the DOM node for host fibers, the `FiberRoot` for the root |
| `flags`, `subtreeFlags` | side effects of this fiber, and the OR of all flags below it |
| `lanes`, `childLanes` | pending update priorities on this fiber and somewhere below it |
| `alternate` | the fiber's twin in the other tree |

The tree is stored as a **left-child, right-sibling** linked structure. It does not use arrays
of children, so the walk needs no recursion and no stack: React can stop at any fiber and later
resume from a single pointer (`workInProgress`). Andrew Clark's notes describe a fiber as "a
virtual stack frame" that React manages by hand instead of using the JS call stack.

**Double buffering.** At most two versions of each fiber exist. `current` is what the screen shows.
`workInProgress` is being built. `createWorkInProgress` (`ReactFiber.js:323`) explains it:

```js
let workInProgress = current.alternate;
if (workInProgress === null) {
  // We use a double buffering pooling technique because we know that we'll
  // only ever need at most two versions of a tree. We pool the "other" unused
  // node that we're free to reuse. ...
  workInProgress = createFiber(current.tag, pendingProps, current.key, current.mode);
  ...
  workInProgress.alternate = current;
  current.alternate = workInProgress;
} else {
  workInProgress.pendingProps = pendingProps;
  workInProgress.flags = NoFlags;   // reset and reuse the old twin
```

Commit ends by swapping one pointer, `root.current = finishedWork`. The old current tree becomes
the pool for the next render. A render that is thrown away (interrupted by a higher priority
update) leaves `current` untouched, so the screen never shows a half-finished tree.

```mermaid
flowchart TD
    FR["FiberRoot.current"] --> R1
    subgraph cur["current tree, on screen"]
        direction TB
        R1["HostRoot"] --> L1["List"] --> U1["ul"] --> I1["Item k0"]
        I1 -. sibling .-> I2["Item k1"]
    end
    subgraph wip["work-in-progress tree, being built"]
        direction TB
        R2["HostRoot"] --> L2["List"] --> U2["ul"] --> J1["Item k0"]
        J1 -. sibling .-> J2["Item k1"]
    end
    R1 <-. alternate .-> R2
    I2 <-. alternate .-> J2
```

Every fiber pair is linked by `alternate` (two pairs drawn). After commit, `FiberRoot.current` points at the work-in-progress tree and the two trees switch roles.

### Experiment: count fibers, and catch the stale twin

`lists.js` (jsdom, production build) renders `<ul>` with 10,000 `Item` children
(`React.memo(({text}) => <li>{text}</li>)`), then walks `child`/`sibling` from the root:

```js
const rootFiber = container[Object.keys(container).find(k => k.startsWith('__reactContainer$'))];
countFibers(rootFiber.stateNode.current)   // FiberRoot.current
```

| Measurement | Value |
|---|---|
| fibers in the tree | **20,003** = HostRoot + List + ul + 10,000 Item + 10,000 li |
| HostText fibers for the `li` text | 0 (a single string child is set as `textContent`, with no fiber) |
| fiber stored on the container `===` `root.current` after the first commit? | **false** (its `child` is `null`, its `alternate.child` is the List) |

My first version counted from the fiber stored on the container and got **1**. `createRoot` stores
the *initial* HostRoot fiber there, and after the first commit the live tree is its `alternate`.
That is double buffering showing through. The same holds for DOM nodes. React stores the fiber
under a random key, `'__reactFiber$' + Math.random().toString(36).slice(2)`
(`ReactDOMComponentTree.js:43-44`), when the node is created. After an update, that fiber may be
the stale twin. In the hooks experiment (section 7), the fiber reached from a `<span>` was current
after mount, but **not current after one `setState`**: its hook still said `0` while the screen
said `5`.

## 2. The work loop: beginWork down, completeWork up, flags bubble

The whole render phase is one loop (`ReactFiberWorkLoop.js:2785`, `:3086`):

```js
function workLoopSync() {
  while (workInProgress !== null) performUnitOfWork(workInProgress);
}
function workLoopConcurrentByScheduler() {
  // Perform work until Scheduler asks us to yield
  while (workInProgress !== null && !shouldYield()) performUnitOfWork(workInProgress);
}
```

`performUnitOfWork` (`:3094`) calls `beginWork(current, workInProgress, lanes)`. `beginWork` returns
the first child, or `null`. On `null`, `completeUnitOfWork` (`:3381`) calls `completeWork` on this
fiber. Then it moves to the sibling, or climbs to the parent and completes that. The result is a
depth-first walk where each fiber is "begun" on the way down and "completed" on the way up. The
check `shouldYield()` sits **between** fibers. One component's render is never split, so a
single slow component is a hard floor on the latency.

```mermaid
flowchart TD
    A["performUnitOfWork(fiber)"] --> B["beginWork<br/>bail out, or call the component<br/>and reconcileChildren"]
    B -->|"returns child"| A
    B -->|"returns null (leaf)"| C["completeWork(fiber)<br/>host: createInstance, appendAllChildren<br/>bubbleProperties: subtreeFlags, childLanes"]
    C --> D{"sibling?"}
    D -->|yes| A
    D -->|no| E{"parent?"}
    E -->|yes| C
    E -->|"no: at root"| F["render done, commitRoot"]
```

**beginWork** (`ReactFiberBeginWork.js:4222`) first tries to skip. If `oldProps === newProps` (same
object, not deep-equal), no legacy context changed, and the fiber has no update in the render
lanes, it calls `attemptEarlyBailoutIfNoScheduledUpdate`. That ends in
`bailoutOnAlreadyFinishedWork` (`:3822`):

```js
  // Check if the children have any pending work.
  if (!includesSomeLane(renderLanes, workInProgress.childLanes)) {
    // The children don't have any work either. We can skip them.
    ...
        return null;               // whole subtree skipped
  }
  // This fiber doesn't have work, but its subtree does. Clone the child
  // fibers and continue.
  cloneChildFibers(current, workInProgress);
  return workInProgress.child;
```

`childLanes` makes this cheap. When `setState` runs, `markUpdateLaneFromFiberToRoot` (`ReactFiberConcurrentUpdates.js:189`) ORs the lane
into `childLanes` of every ancestor, so React descends only along the path to the updated fiber.
Otherwise `beginWork` switches on `tag`. For a function component it calls `renderWithHooks`
(the component runs here), then `reconcileChildren` (section 3).

**completeWork** (`ReactFiberCompleteWork.js:1072`). For a new `HostComponent` (`:1360`) it calls
`createInstance` (a real `document.createElement`, `:1412`) and appends all child DOM nodes to it
(`appendAllChildren`, `:1422`) while the element is still detached. A new subtree is therefore
built off-screen and inserted with **one** DOM operation at commit. For an existing host fiber
it diffs the props and marks `Update`. Then `bubbleProperties` (`:783`) ORs each child's
`flags | subtreeFlags` into the parent's `subtreeFlags`.

**From effect list to subtreeFlags.** Fiber as first described (2016-2020) kept an *effect list*:
a linked list of every fiber with side effects, threaded through `nextEffect` pointers, so that
commit walked only those. Current React has no effect list: `FiberNode` has no
`nextEffect`/`firstEffect` fields any more. The name `nextEffect` survives only as the cursor of a
plain tree walk in `commitBeforeMutationEffects` (`ReactFiberCommitWork.js:310`). Each fiber has `flags`, and `subtreeFlags` says "something below me has these
flags". Commit walks the tree and descends only where `subtreeFlags & mask` is nonzero. The flags
are bits (`ReactFiberFlags.js:15-40`):

| Flag | Bit | Meaning |
|---|---|---|
| `Placement` | `0b10` | insert or move this DOM node |
| `Update` | `0b100` | props changed, or a layout effect to run |
| `ChildDeletion` | `0b10000` | `fiber.deletions` has children to remove |
| `Ref` | `0b1000000000` | attach or detach a ref |
| `Passive` | `0b100000000000` | has `useEffect` work |

The masks group them per commit sub-phase (`:113-125`): `MutationMask = Placement | Update |
ChildDeletion | ContentReset | Ref | Hydrating | Visibility | FormReset`,
`LayoutMask = Update | Callback | Ref | Visibility`, `PassiveMask = Passive | Visibility | ChildDeletion`.
The comment above the shared bits says: "we're about to run out of bits". Several flags now reuse
the same bit for fiber types that can never have both (`Hydrate = Callback`,
`ShouldSuspendCommit = Visibility`, and others).

### Experiment: what one edit costs in a 10,000-row list

From the same `lists.js` run, editing item 5,000 with stable keys:

| | Value |
|---|---|
| `Item` component calls | **1** (the other 9,999 are `memo` with unchanged props and bail out) |
| DOM mutation records (MutationObserver) | **1** `characterData`-style text change |
| render + commit time, jsdom, best of 3 | 10.2 ms |

`List` still re-ran and created 10,000 new elements, and React still visited 10,000 `Item` fibers
to compare props. `memo` saves the *calls*, not the *walk*. Without `memo`, all 10,000 `Item`s
would be called, because new elements always carry a new `props` object, so
`oldProps !== newProps` is always true.

## 3. Reconciliation: type + key, and a one-directional list diff

Diffing two arbitrary trees optimally is O(n³). React instead uses two heuristics, stated in the
old React docs and still visible in `ReactChildFiber.js`:

1. **Different `type` → different subtree.** If a `<div>` becomes a `<span>`, or `ComponentA`
   becomes `ComponentB` in the same slot, the old fiber and everything below it are deleted
   (state lost) and the new one is mounted. `updateElement` reuses a fiber only when
   `current.elementType === elementType` (`ReactChildFiber.js:~588`).
2. **`key` marks identity among siblings.** Without keys, the identity is the position (index).

`reconcileChildrenArray` (`ReactChildFiber.js:1162`) begins with a comment explaining why it is
one-directional: "This algorithm can't optimize by searching from both ends since we don't have
backpointers on fibers." It runs three passes:

1. Walk old and new in step while keys match (`updateSlot`, `:827`). Stop at the first mismatch.
2. If the new list ran out, delete the rest. If the old list ran out, insert the rest.
3. Otherwise put the remaining old fibers in a `Map` by key (`mapRemainingChildren`, `:454`) and
   look each new child up in it (`updateFromMap`). Old fibers never claimed are deleted.

Moves are decided by `placeChild` (`:498`) with one integer, `lastPlacedIndex`:

```js
    const current = newFiber.alternate;
    if (current !== null) {
      const oldIndex = current.index;
      if (oldIndex < lastPlacedIndex) {
        // This is a move.
        newFiber.flags |= Placement;
        return lastPlacedIndex;
      } else {
        // This item can stay in place.
        return oldIndex;
      }
    } else {
      // This is an insertion.
      newFiber.flags |= Placement | PlacementDEV;
```

A reused fiber whose old position is *behind* the largest old position seen so far must move.
Otherwise it stays, and the mark advances. The rule is greedy and works left to right. It is
optimal when an item moves *later* in the list, and as bad as it can be when an item moves
*earlier*: moving the last item to the front leaves that one item in place and moves every other
item.

```mermaid
flowchart LR
    subgraph old["old order (index)"]
        a0["A 0"] --- b1["B 1"] --- c2["C 2"] --- d3["D 3"]
    end
    subgraph neworder["new order: D A B C"]
        n1["D: old 3, last=0, stays, last=3"] --> n2["A: old 0 below 3, Placement"] --> n3["B: old 1 below 3, Placement"] --> n4["C: old 2 below 3, Placement"]
    end
    old --> neworder
```

### Experiment: index keys vs stable keys, 10,000 items

`lists.js` again (jsdom 30, production React 19.3.1, one fresh process per scenario, best of 3).
"MO records" are MutationObserver records. The DOM was checked against the expected text after
every update: all correct.

| Scenario | Keys | `Item` calls | MO records | nodes added | nodes removed | text changes | ms |
|---|---|---|---|---|---|---|---|
| edit one item | index | 1 | 1 | 0 | 0 | 1 | 13.7 |
| edit one item | id | 1 | 1 | 0 | 0 | 1 | 10.2 |
| prepend one | index | 10,001 | 10,001 | 1 | 0 | 10,000 | 37.3 |
| prepend one | id | 1 | 1 | 1 | 0 | 0 | 13.8 |
| delete first | index | 9,999 | 10,000 | 0 | 1 | 9,999 | 29.1 |
| delete first | id | 0 | 1 | 0 | 1 | 0 | 9.2 |
| move last to first | index | 10,000 | 10,000 | 0 | 0 | 10,000 | 27.4 |
| move last to first | id | 0 | 19,998 | 9,999 | 9,999 | 0 | **654.7** |
| move first to last | index | 10,000 | 10,000 | 0 | 0 | 10,000 | 33.0 |
| move first to last | id | 0 | 2 | 1 | 1 | 0 | 51.6 |
| swap #2 and #9000 | index | 2 | 2 | 0 | 0 | 2 | 16.6 |
| swap #2 and #9000 | id | 0 | 17,996 | 8,998 | 8,998 | 0 | 386.7 |
| reverse | index | 10,000 | 10,000 | 0 | 0 | 10,000 | 33.0 |
| reverse | id | 0 | 19,998 | 9,999 | 9,999 | 0 | 650.2 |

What this shows:

- **Index keys turn every shift into 10,000 re-renders and 10,000 text writes.** The DOM nodes stay
  where they are, and their contents are rewritten. That is cheap for a bare `<li>`. It is wrong for
  anything with state: an `<input>` or a component's `useState` stays with the *position*, not
  with the item.
- **Stable keys make inserts and deletes O(1) in DOM work**, and moves cost `insertBefore` calls.
  One `insertBefore` of an existing node shows up as one "removed" plus one "added" record.
- **`lastPlacedIndex` in action.** "Move first to last" = 1 move. "Move last to first" = 9,999
  moves. "Swap #2 and #9000" = 8,998 moves (every item after old index 2 that now sits behind the
  moved #9000). A two-ended diff, as in Vue or Inferno, would do these in 1-2 moves. The comment in
  the source accepts this trade.
- The ms column is jsdom's DOM, whose `insertBefore` is much slower than Chrome's. I did not repeat
  this table in Chrome, so read only the ratios, and only as jsdom ratios.

## 4. The commit phase: mutation, layout, paint, passive

`commitRoot` (`ReactFiberWorkLoop.js:3738`) runs these sub-phases in order. Each is a tree walk
filtered by `subtreeFlags & <mask>`:

1. **Before mutation** (`commitBeforeMutationEffects`, `:3887`): read the DOM before changing it
   (`getSnapshotBeforeUpdate`, focus and selection bookkeeping in `prepareForCommit`).
2. **Mutation** (`flushMutationEffects`, `:4022` → `commitMutationEffectsOnFiber`,
   `ReactFiberCommitWork.js:2026`): deletions (unmount, run layout-effect cleanups, detach refs),
   placements (`insertOrAppendPlacementNode`, `ReactFiberCommitHostEffects.js:385`), and updates
   (`commitUpdate`, which writes the changed props to the DOM node).
3. The pointer swap `root.current = finishedWork`. Now `componentDidMount`/layout effects see the
   new tree.
4. **Layout** (`flushLayoutEffects`, `:4068` → `commitLayoutEffects`): `useLayoutEffect` bodies,
   `componentDidMount`/`DidUpdate`, ref attachment. These run **before the browser can paint**.
   If a layout effect reads `getBoundingClientRect()`, that forces a synchronous layout (see
   [21-browser-rendering.md](21-browser-rendering.md) section 6). If it calls `setState`, React
   re-renders synchronously, still before paint.
5. `requestPaint()` (`:4202`) sets the Scheduler's `needsPaint`, so `shouldYieldToHost` returns
   true at the next check and the browser gets a turn.
6. **Passive** (`flushPassiveEffects`, `:4703`): `useEffect` cleanups, then bodies. When this runs
   depends on the lane. For a render that includes `SyncLane` (a discrete event like a click), the
   code at `:4329-4341` says: "If the passive effects are the result of a discrete render, flush
   them synchronously at the end of the current task so that the result is immediately
   observable." Otherwise they are scheduled as a separate `NormalPriority` Scheduler task
   (`:3819`).

```mermaid
sequenceDiagram
    participant B as Browser event loop
    participant R as React
    participant D as DOM
    B->>R: click task, handler calls setState (SyncLane)
    R->>R: microtask: render (workLoopSync)
    R->>D: mutation: insertBefore, textContent, removeChild
    R->>R: root.current = finishedWork
    R->>R: layout effects (useLayoutEffect, refs)
    R->>R: passive effects, flushed in the same task for SyncLane
    R-->>B: return
    B->>B: rAF callbacks, style, layout, paint
    Note over B,R: for DefaultLane or transitions, passive effects run in a later MessageChannel task instead
```

### Experiment: effect timing against rAF and first paint (headless Chrome)

`page.js`, bundled with esbuild and loaded in Chrome 156. **Click case**: CDP
`Input.dispatchMouseEvent` presses and releases a button. The handler calls `setN(n+1)` and a
`setTimeout(0)`, and the layout effect requests an animation frame. Times are ms after the handler
started, 5 clicks:

| Event | click 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| component render | 0.5 | 0.1 | 0.3 | 0.3 | 0.9 |
| `useLayoutEffect` | 1.9 | 0.2 | 0.9 | 0.5 | 1.0 |
| `useEffect` | **2.0** | **0.2** | **0.9** | **0.6** | **1.0** |
| rAF callback (next frame) | 4.7 | 8.4 | 1.9 | 12.7 | 6.8 |
| `setTimeout(0)` from handler | 5.7 | 9.0 | 2.5 | 13.3 | 7.5 |

For a click, `useEffect` ran 0.0-0.1 ms after `useLayoutEffect`, in the same task, before the
frame. That is the `includesSyncLane` path above. The render ran inside the click's own task, in
the microtask that React schedules (`scheduleImmediateRootScheduleTask`,
`ReactFiberRootScheduler.js:650`). It did not wait for a later task.

**Mount case**: `root.render(<App/>)` at page load (DefaultLane). Times are `performance.now()` in
ms. "Slices" come from wrapping `MessageChannel` before React loads (`instrument.js`), so each
Scheduler task is timed. Paint times come from a `PerformanceObserver({type: 'paint'})`:

| run | `root.render` | Scheduler task 1 (start, length) | `useLayoutEffect` | task 2 start | `useEffect` | first-paint |
|---|---|---|---|---|---|---|
| 1 | 216.9 | 223.9, 19.4 | 243.3 | 256.5 | 256.7 | 260 |
| 2 | 182.0 | 186.3, 11.6 | 197.8 | 209.5 | 209.7 | 212 |
| 3 | 164.1 | 168.7, 11.5 | 180.1 | 184.2 | 184.4 | 188 |
| 4 | 167.1 | 173.1, 6.9 | 180.0 | 189.7 | 190.1 | 188 |
| 5 | 175.0 | 180.0, 15.3 | 195.3 | 200.9 | 201.1 | 208 |
| 6 | 166.0 | 167.9, 9.3 | 177.1 | 177.6 | 177.8 | 188 |

- `root.render` does not render. It queues the work, and the render starts 2-7 ms later in a
  MessageChannel task.
- Render, commit and layout effects share **one** task. `useEffect` runs in a **second**,
  separate Scheduler task, 0.5-13 ms later.
- That second task is *usually* not after the paint. In 5 of 6 runs `useEffect` ran before
  `first-paint`. A MessageChannel task can run before the next rendering opportunity, and React
  only guarantees that passive effects do not block the commit's task. react.dev says that React
  usually lets the browser paint before running an Effect. On this machine and headless Chrome,
  "usually" did not happen. Caveat: paint timestamps are coarsened to 4 ms and headless Chrome has
  no real display, so this is evidence about ordering on this setup, not a general rule.
  (Inference.) If code must run after paint, use `requestAnimationFrame` + `setTimeout`, or
  measure in a layout effect.

## 5. Lanes and the Scheduler: priorities and 5 ms slices

### Lanes

A **lane** is one bit of a 31-bit integer (`ReactFiberLane.js:40-109`). A set of pending
priorities is the OR of their bits, so "is there work at this priority?" is one `&`. Lower bits
are more urgent:

| Lanes | Bits | Used for |
|---|---|---|
| `SyncLane` | `0b10` | discrete events: click, keydown, input (`DiscreteEventPriority`) |
| `InputContinuousLane` | `0b1000` | mousemove, scroll, pointermove (`ContinuousEventPriority`) |
| `DefaultLane` | `0b100000` | everything else: `setTimeout`, fetch callbacks, `root.render` |
| `TransitionLane1..14` | 14 bits | `startTransition`; each new transition takes the next bit (`claimNextTransitionUpdateLane`, `:722`) |
| `RetryLane1..4` | 4 bits | re-rendering a Suspense boundary after its data arrives |
| `IdleLane`, `OffscreenLane`, `DeferredLane` | top bits | idle work, hidden trees, `useDeferredValue` |

`requestUpdateLane` (`ReactFiberWorkLoop.js:811`) picks the lane. Inside `startTransition` it is
a transition lane. Otherwise it maps the current DOM event to a priority: `getEventPriority`
(`ReactDOMEventListener.js:312`) has a big `switch` where 54 `case` labels, including `'click'`,
`'keydown'` and `'input'`, return `DiscreteEventPriority`, and `'mousemove'`, `'scroll'` and others return
`ContinuousEventPriority`.

Lanes also prevent **starvation**. `markStarvedLanesAsExpired` (`:537`) gives each pending lane an
expiration time (`computeExpirationTime`, `:473`): 250 ms for sync/input lanes, **5,000 ms for
default and transition lanes** (`ReactFeatureFlags.js:148-150`). Once a lane expires, the next
render of it is not time-sliced. `performWorkOnRoot` (`:1167`) sets
`shouldTimeSlice = !forceSync && !includesBlockingLane(lanes) && !includesExpiredLane(root, lanes)`.
Note also that `DefaultLane` is a "blocking" lane, so a plain `setState` from a `setTimeout` or a
fetch callback renders in one piece, **without** time slicing. Only transitions, retries and idle
work are sliced.

### The Scheduler package

`scheduler` is a separate package: a min-heap of tasks keyed by expiration time
(`unstable_scheduleCallback`, `Scheduler.js:335`). The timeouts per priority are
`SchedulerFeatureFlags.js`: Immediate −1 ms, UserBlocking 250 ms, Normal 5,000 ms, Low 10,000 ms,
Idle never. The reconciler maps lanes to these priorities in `scheduleTaskForRootDuringMicrotask`
(`ReactFiberRootScheduler.js:484-496`). Sync work skips the Scheduler and runs in a microtask.

The host loop (`Scheduler.js:456-560`):

```js
export const frameYieldMs = 5;                   // SchedulerFeatureFlags.js
let frameInterval: number = frameYieldMs;
function shouldYieldToHost(): boolean {
  if (!enableAlwaysYieldScheduler && enableRequestPaint && needsPaint) return true;
  const timeElapsed = getCurrentTime() - startTime;
  if (timeElapsed < frameInterval) return false;  // "smaller than a single frame. Don't yield yet."
  return true;
}
...
} else if (typeof MessageChannel !== 'undefined') {
  // We prefer MessageChannel because of the 4ms setTimeout clamping.
  const channel = new MessageChannel();
  channel.port1.onmessage = performWorkUntilDeadline;
  schedulePerformWorkUntilDeadline = () => { port.postMessage(null); };
```

`performWorkUntilDeadline` records `startTime`, runs tasks until `shouldYieldToHost()`, and if work
remains it posts another message. A MessageChannel message is a normal macrotask: the browser can
run input handlers and a frame between two of them, which a microtask could not allow. Nested
`setTimeout(0)` is clamped to ≥4 ms after 5 levels (HTML spec), and that would waste most of each
5 ms slice. In Node, `setImmediate` is preferred (`:533`). The comment at `:451` says the 5 ms is
deliberately **not** frame-aligned: "It does not attempt to align with frame boundaries, since most
tasks don't need to be frame aligned; for those that do, use requestAnimationFrame."

There is a second, unreleased loop. `workLoopConcurrent` (`ReactFiberWorkLoop.js:3069`) yields after
**25 ms** for non-idle work, "to reduce the framerate of animations to 30 frames per second".
It is behind `enableThrottledScheduling = false` (`ReactFeatureFlags.js:75`). I grepped the npm
bundle: `react-dom-client.production.js` contains `workLoopConcurrentByScheduler`, and
`scheduler.production.js` has `frameInterval = 5`. So the shipped build yields at 5 ms.

```mermaid
sequenceDiagram
    participant H as Browser task queue
    participant S as Scheduler
    participant W as React work loop
    H->>S: MessageChannel message
    S->>S: startTime = now
    S->>W: performWorkOnRoot (transition lane)
    loop each fiber
        W->>W: performUnitOfWork
        W->>S: shouldYield? (now - startTime under 5 ms)
    end
    W-->>S: yield, return continuation
    S->>H: port.postMessage(null)
    H->>H: input events, rAF, paint can run here
    H->>S: next message, next slice
```

### Experiment: time slicing in headless Chrome

`SlicingApp` renders an `<input>` and a list of 5,000 `memo` components. Each one busy-waits
0.1 ms (`spin(0.1)`), so one full render is nominally 500 ms of JS. `drive.js` starts the update
from a `setTimeout` (so the lane is DefaultLane unless wrapped), then types one character with CDP
`Input.insertText` every ~25 ms for 2.5 s, timing each call's round trip. It keeps going until the
commit lands. Modes:

- `default`: plain `setV(v+1)`, so DefaultLane.
- `transition-nostate`: `startTransition(() => setV(v+1))`; the input handler only logs.
- `transition`: same, but each keystroke also calls `setText` (SyncLane) on the parent.
- `deferred`: plain `setV`, the list reads `useDeferredValue(v)`; keystrokes call `setText`.

Two rounds, interleaved, one fresh Chrome per row. "Slices" counts the MessageChannel tasks from
the update to the commit. "Long tasks" come from `PerformanceObserver({type: 'longtask'})` (tasks
over 50 ms):

| Mode | Commit after update (ms) | `Slow` renders | Scheduler slices | median slice (ms) | longest task (ms) | inputs handled before commit | CDP input RTT median / max (ms) |
|---|---|---|---|---|---|---|---|
| default | 1,421 | 5,000 | 6 | 6.8 | 1,406 | 0 | 3.4 / 1,518 |
| default | 1,279 | 5,000 | 5 | 5.0 | 1,279 | 0 | 3.1 / 1,392 |
| default (r2) | 3,093 | 5,000 | 7 | 11.2 | 3,095 | 0 | 3,448 / 3,448 |
| transition-nostate | 1,728 | 5,000 | 188 | 6.2 | 97 | 57 | 3.5 / 67 |
| transition-nostate | 3,020 | 5,000 | 235 | 7.5 | 25 | 75 | 8.0 / 25 |
| transition-nostate (r2) | 1,864 | 5,000 | 185 | 6.4 | 83 | 61 | 4.1 / 62 |
| transition-nostate (r2) | 2,922 | 5,000 | 223 | 7.6 | 25 | 78 | 6.6 / 32 |
| transition | 5,875 | 5,702 | 271 | 10.2 | **885** | 53 | 20.2 / 68 |
| transition | 5,770 | 5,616 | 265 | 10.7 | **767** | 57 | 15.7 / 68 |
| transition (r2) | 4,971 | 6,689 | 329 | 9.4 | 47 | 65 | 12.7 / 39 |
| transition (r2) | 4,765 | 7,000 | 342 | 8.0 | 98 | 61 | 10.9 / 90 |
| deferred | 5,313 | 7,198 | 358 | 9.0 | 274 | 66 | 11.4 / 42 |
| deferred | 5,628 | 5,422 | 266 | 9.9 | 609 | 47 | 25.2 / 86 |
| deferred (r2) | 4,680 | 8,445 | 428 | 6.7 | 56 | 68 | 8.6 / 51 |
| deferred (r2) | 5,898 | 6,523 | 295 | 8.7 | 891 | 60 | 13.0 / 50 |

One more `default` run in round 2 hit a 14.8 s task when a neighbour took the CPU. I dropped it
from the table. The 500 ms nominal render took 1.3-3 s of wall time because of the shared vCPU.

What it shows:

- **A DefaultLane update is one task.** The whole 5,000-component render plus commit ran in a
  single 1.3-3.1 s task. Not one keystroke was handled until it finished. The CDP round trip of
  the first keystroke equals the remaining render time.
- **A transition is ~200 tasks.** The same render became 185-235 slices with a median of
  6.2-7.6 ms. Keystrokes were handled *during* the render (57-78 of them), with input round trips
  under ~100 ms. The total time to commit was about the same, so slicing buys responsiveness, not
  throughput.
- **Urgent updates restart the transition.** With `setText` on every keystroke, `Slow` ran
  5,400-8,400 times instead of 5,000. Each SyncLane update interrupted the transition, committed
  first, and the transition re-rendered the already-done part from scratch. This follows from
  `prepareFreshStack` being called when the lanes change (`ReactFiberWorkLoop.js:2032`).
- **Starvation ends in a long task.** In three of the eight typing runs the commit landed at
  ~5.3-5.9 s, right after one 609-891 ms task. My reading (inference, not traced): the transition
  lane passed its **5,000 ms** `transitionLaneExpirationMs`, `includesExpiredLane` turned off
  time slicing, and React finished the rest in one blocking piece. In the runs that committed
  before 5 s there was no such task.
- Slices are longer than 5 ms (median 7.0 ms over 831 slices). `shouldYield` is checked only
  between fibers, the wrapper adds a little, and on a loaded vCPU a 5 ms deadline measured in
  wall time also includes time when this VM was descheduled (inference).

Slice lengths of the four `transition-nostate` runs (831 slices):

```mermaid
xychart-beta
    title "Scheduler slice length (ms)"
    x-axis ["0-5", "5-6", "6-7", "7-8", "8-10", "10-15", "15-20", "20+"]
    y-axis "slices" 0 --> 350
    bar [4, 318, 91, 138, 123, 124, 26, 7]
```

p10 5.0, p50 7.0, p90 11.9, p99 18.3, max 29.0 ms. 38% of slices land in the 5-6 ms bucket: the
5 ms deadline plus one 0.1 ms component. That is the shape when nothing else interferes.

## 6. Concurrent features: transitions, useDeferredValue, Suspense

All three are built from the same parts: lanes plus a render phase that can be thrown away.

**`startTransition(fn)`** sets a global "current transition" while `fn` runs. Every `setState`
inside it gets a transition lane from `requestUpdateLane` → `requestTransitionLane`. That lane is
not blocking, so it is time sliced (section 5). It has lower priority than SyncLane, so a
keystroke goes first. While the transition is pending, `useTransition`'s `isPending` is true.
Transitions are also not allowed to replace visible content with a Suspense fallback: they wait
and keep the old screen instead.

**`useDeferredValue(v)`** (`updateDeferredValueImpl`, `ReactFiberHooks.js:3056`). In an urgent
render with a changed value, it does not return the new value:

```js
    const shouldDeferValue =
      !includesOnlyNonUrgentLanes(renderLanes) && !isRenderingDeferredWork();
    if (shouldDeferValue) {
      const deferredLane = requestDeferredLane();
      currentlyRenderingFiber.lanes = mergeLanes(currentlyRenderingFiber.lanes, deferredLane);
      markSkippedUpdateLanes(deferredLane);
      return prevValue;          // urgent render keeps the old value
    }
```

It returns the *old* value and schedules a second, deferred-lane render with the new value. That
second render is interruptible like a transition. The `deferred` rows in section 5 behave like the
`transition` rows: sliced, input stays responsive, and work is redone after each keystroke.

**Suspense.** A component that needs data that is not ready yet calls `use(promise)` (or, in
older libraries, throws the promise). `trackUsedThenable` (`ReactFiberThenable.js:122`) throws the
special `SuspenseException` (`:54`). The work loop catches it, and `throwException`
(`ReactFiberThrow.js:364`) finds the nearest `<Suspense>` boundary, marks it `ShouldCapture`, and
attaches a "ping" listener to the promise. The boundary then re-renders with its fallback
(`mountSuspenseFallbackChildren`, `ReactFiberBeginWork.js:2665`). When the promise resolves,
`pingSuspendedRoot` (`ReactFiberWorkLoop.js:5028`) schedules a retry on a `RetryLane`. A thrown
promise works only because the render phase has no side effects: anything rendered so far is just
discarded fibers. I did not run a Suspense experiment. This paragraph is from the source and the
react.dev docs.

```mermaid
flowchart LR
    S["lane scheduled"] --> R["rendering<br/>a slice"]
    R -- "shouldYield" --> Y["yielded<br/>to the browser"]
    Y -- "next MessageChannel task" --> R
    R -- "urgent lane arrives" --> X["restart<br/>prepareFreshStack<br/>work discarded"]
    X --> R
    R -- "SuspenseException" --> P["suspended<br/>fallback shown"]
    P -- "promise pings, RetryLane" --> R
    R -- "lane expired, 5000 ms" --> B["blocking render<br/>no yields"]
    R -- "workInProgress is null" --> C["commit"]
    B --> C
```

## 7. Hooks: a linked list on the fiber, which is why order matters

A function component has no instance to hold `this.state`. Its state lives on its fiber:
`fiber.memoizedState` points to the first **hook**, and each hook points to the next
(`ReactFiberHooks.js:197`):

```js
export type Hook = {
  memoizedState: any,   // useState: the value; useMemo: [value, deps]; useRef: {current}; useEffect: the Effect
  baseState: any,
  baseQueue: Update<any, any> | null,
  queue: any,           // useState/useReducer: the update queue and dispatch
  next: Hook | null,
};
```

`renderWithHooks` (`:505`) installs one of two dispatchers before calling your function:
`HooksDispatcherOnMount` on first render, `HooksDispatcherOnUpdate` after (`:565`). Every
`useState`, `useMemo` etc. is then `ReactSharedInternals.H.useState(...)`. On mount,
`mountWorkInProgressHook` (`:983`) appends a new node. On update, `updateWorkInProgressHook`
(`:1004`) **takes the next node of the current fiber's list**, clones it, and advances. Nothing
identifies a hook except its position. This is why the **rules of hooks** exist: call hooks
unconditionally, at the top level, in the same order every render. Dan Abramov's 2018 essay
argues that this call-order design is the trade-off that allows custom hooks to compose without
name clashes.

Effects are kept twice. The hook's `memoizedState` holds the `Effect` object, and the fiber's
`updateQueue.lastEffect` holds a circular list of all effects, so commit does not need to walk
the hooks. Each `Effect.tag` is a bit set (`ReactHookEffectTags.js`): `HasEffect 0b0001`,
`Insertion 0b0010`, `Layout 0b0100`, `Passive 0b1000`. Only effects with `HasEffect` (the deps
changed) run.

```mermaid
flowchart LR
    F["Counter fiber<br/>memoizedState"] --> H1["hook 1 useState<br/>memoizedState 5<br/>queue: pending updates"]
    H1 -- next --> H2["hook 2 useRef<br/>current r"]
    H2 -- next --> H3["hook 3 useMemo<br/>10, deps 5"]
    H3 -- next --> H4["hook 4 useEffect<br/>Effect tag 9 = Passive + HasEffect"]
    H4 -- next --> H5["hook 5 useLayoutEffect<br/>Effect tag 4 = Layout only"]
    F --> UQ["updateQueue.lastEffect<br/>ring of 2 effects"]
    UQ -.-> H4
    UQ -.-> H5
```

### Experiment: read the list, then break the rules

`hooks.js` (jsdom, **development** build, so `_debugHookTypes` exists) mounts
`Counter` with `useState, useRef, useMemo(count*2), useEffect([count]), useLayoutEffect([])`. It
then follows `span['__reactFiber$…'].return` to the component's fiber and walks
`memoizedState → next`:

| hook | after mount | after `setCount(5)` |
|---|---|---|
| 1 `useState` | `0`, queue present | `5`, queue present |
| 2 `useRef` | `{current: "r"}` | `{current: "r"}` |
| 3 `useMemo` | `[0, deps [0]]` | `[10, deps [5]]` |
| 4 `useEffect` | Effect tag **9** (Passive \| HasEffect), deps `[0]` | tag **9**, deps `[5]` (deps changed) |
| 5 `useLayoutEffect` | Effect tag **5** (Layout \| HasEffect), deps `[]` | tag **4** (Layout only: deps same, will not run) |
| `updateQueue.lastEffect` ring | 2 effects | 2 effects |
| fiber reached from the DOM node is `root.current`'s? | yes | **no**, it is the old twin (still says `0`) |

Then two components break the rules with `if (cond) useState('B')` between a `useState` and a
`useMemo`:

| Case | Development build | Production build |
|---|---|---|
| extra hook on 2nd render | console warning "React has detected a change in the order of Hooks called by …", then throws **"Should have a queue. You are likely calling Hooks conditionally, which is not allowed."** | throws "Minified React error #311" |
| one fewer hook on 2nd render | throws **"Rendered fewer hooks than expected. This may be caused by an accidental early return statement."** | throws "Minified React error #300" |

The "Should have a queue" error explains the mechanism. The new `useState('B')` took the third
node of the list, which was `useMemo`'s node, and found no update queue there
(`updateReducerImpl`, `:1325`). The "more hooks" check at `:1048` fires only when the list runs
out. Under the rules, a hook can never reach another hook's node.

**`setState` itself** (`dispatchSetStateInternal`, `:3656`) creates an update `{lane, action,
next}` and appends it to the hook's circular `queue.pending`. When the fiber has no other pending
work, it first computes the new state eagerly and, if `Object.is(eagerState, currentState)`,
drops the update without scheduling anything. Otherwise it calls `scheduleUpdateOnFiber`. The
reducer runs during the next render, in lane order: updates in lanes not being rendered are
skipped and kept in `baseQueue` for later.

## 8. Batching, the React Compiler, and Server Components

### Batching

`setState` never renders immediately. It queues an update and calls `ensureRootIsScheduled`
(`ReactFiberRootScheduler.js:116`), which schedules **one** microtask
(`processRootScheduleInMicrotask`, `:259`) per tick, however many updates arrive. Every update
queued before that microtask is part of the same render. Since React 18 and `createRoot`, this is
true everywhere ("automatic batching"). Before React 18 only updates inside React event handlers
were batched, so a `setTimeout` with 3 `setState` calls caused 3 renders. `flushSync(fn)` is the
opt-out: it runs `fn`, then renders and commits SyncLane work before returning.

**Experiment** (`batching.js`, jsdom, production): a component with three `useState`s counts renders
(function calls) and commits (`useLayoutEffect` runs):

| Trigger | renders | commits |
|---|---|---|
| `setTimeout`: `setA; setB; setC` | **1** | **1** |
| `Promise.then`: `setA; setB; setC` | 1 | 1 |
| `setTimeout`: each in its own `flushSync` | **3** | **3** |
| `setTimeout`: `flushSync(setA; setB)`, then `setC` | 2 | 2 |
| `setTimeout`: three updaters returning the same value (`x => x`) | 1 | 0 |

In the last row, the eager `Object.is` bail-out did not cover all three calls. React rendered the
component once, found the state unchanged, and committed nothing. The source comments describe
the eager path as best-effort. I did not trace why it missed here. Ordering for a `setTimeout`
update in Node: right after `setState`, renders = 0; in a microtask queued afterwards, still 0;
in the next task, 1. A DefaultLane render is a Scheduler task (`setImmediate` in Node,
MessageChannel in the browser), not a microtask. For a click (SyncLane), section 4 showed the
render inside the click's own task.

### The React Compiler: automatic memoization

`babel-plugin-react-compiler` (1.0, 2025) rewrites components so that they memoize their own
JSX, objects and callbacks, which would otherwise need hand-written `useMemo`/`useCallback`/`memo`.
`runWithEnvironment` (`compiler/.../Entrypoint/Pipeline.ts:148`) is a real compiler pipeline.
It lowers the Babel AST into its own control-flow-graph IR (HIR), converts it to SSA, runs type
and *mutation/aliasing* inference (`inferMutationAliasingEffects`, `inferMutationAliasingRanges`),
finds **reactive scopes** (groups of values that are created and change together), merges and
prunes them, and generates code (`CodegenReactiveFunction.ts`). Each surviving scope becomes an
`if` around a slot in a per-component cache array obtained from `_c(n)`, which is
`react/compiler-runtime`'s `useMemoCache(n)`.

**Experiment** (`compile.js`, Babel 8 + `babel-plugin-react-compiler` 1.0.0). Input:

```jsx
export function Parent({ color }) {
  const [count, setCount] = useState(0);
  track('Parent', setCount);
  const style = { color };
  const onPick = () => console.log(color);
  return <div><span>{count}</span><Child style={style} onPick={onPick} /></div>;
}
```

Output (abridged, `Parent` got `_c(12)`, `Child` got `_c(3)`):

```js
import { c as _c } from "react/compiler-runtime";
export function Parent(t0) {
  const $ = _c(12);
  const { color } = t0;
  const [count, setCount] = useState(0);
  track("Parent", setCount);
  let t1;
  if ($[0] !== color) { t1 = { color }; $[0] = color; $[1] = t1; } else { t1 = $[1]; }
  const style = t1;
  let t2;
  if ($[2] !== color) { t2 = () => console.log(color); $[2] = color; $[3] = t2; } else { t2 = $[3]; }
  const onPick = t2;
  let t3;                           // <span>{count}</span>, keyed on count: slots 4-5
  ...
  let t4;
  if ($[6] !== onPick || $[7] !== style) {
    t4 = _jsxDEV(Child, { style, onPick }); $[6] = onPick; $[7] = style; $[8] = t4;
  } else { t4 = $[8]; }
  ...                               // the <div>, keyed on t3 and t4: slots 9-11
  return t5;
}
```

The comparisons are `!==` on each dependency, the same shallow identity check as `useMemo` deps.
When nothing changed, the component returns the **same element object** as last time. That alone
makes React skip the child: `oldProps === newProps` in `beginWork` (section 2), even though
`Child` is not wrapped in `memo`. Running both versions in jsdom (`runcomp.mjs`, 10 `setCount`
calls, then a `color` change):

| | Parent renders | Child renders after 10 count updates | after color change |
|---|---|---|---|
| plain Babel | 11 | **11** | 12 |
| with React Compiler | 11 | **1** | 2 |

On the fiber, the cache is **not** a hook node. The hook list still has one entry (the
`useState`). The 12 slots live in `fiber.updateQueue.memoCache.data[0]` (`useMemoCache`,
`ReactFiberHooks.js:1181`). New slots are filled with `REACT_MEMO_CACHE_SENTINEL`.

The compiler trusts the rules of React and skips functions that break them. My first input did
`window.__childRenders++` during render. The plugin's logger reported
`CompileError: This value cannot be modified` for both components and left them **uncompiled**
(the default is to skip, not to fail the build). Writing to a global during render is exactly
the kind of side effect that would make memoization change behaviour.

### React Server Components, briefly

From the react.dev docs, not from code I read or ran. A **Server Component** is a component that
runs only on the server (at build time or per request). It can be `async` and read a database
directly, and its code never ships to the browser. Its output is not HTML but a serialized element
tree: the "RSC payload", streamed in React's Flight format. Placeholders in that tree mark where
**Client Components** (files marked `'use client'`) go, with their props. On the client, React
turns the payload into elements and reconciles them into the same fiber tree as everything else,
so a server re-fetch can update the page without losing client state. Server Functions
(`'use server'`) go the other way: the client calls a function reference and the framework turns
the call into a request. RSC changes *where* elements come from. The fiber, lane and commit
machinery in this note is unchanged.

## Things that make React special

- **Rendering is a pure computation over a tree you can throw away.** Because the render phase
  only builds fibers and flags, React can pause it (time slicing), discard it (a higher-priority
  update arrived: 5,400-8,400 `Slow` renders instead of 5,000), or abandon part of it (Suspense).
- **Two trees, one pointer swap.** `current` and `alternate` are pooled twins. The fiber you reach
  from a DOM node may be the stale one: measured on the container (1 fiber vs 20,003) and on a
  `<span>` after one `setState`.
- **Priorities are bits.** 31 lanes in an integer. Pending work, skipped work and entangled work
  are all `|` and `&`. Starvation is bounded by per-lane expiry (5 s for transitions, seen as a
  final 600-900 ms blocking task).
- **Cooperative yielding at 5 ms via MessageChannel**, between fibers, not frame-aligned. A
  500 ms (nominal) transition became ~200 tasks with a median of 7 ms, and kept 57-78 keystrokes
  responsive while a DefaultLane update blocked them all.
- **A deliberately simple list diff.** One forward pass plus a key map and `lastPlacedIndex`:
  1 move for first→last, 9,999 moves for last→first.
- **Hooks are positions in a linked list.** That one choice explains the rules of hooks, the exact
  error messages, and why the compiler can treat hooks as ordered slots.
- **A compiler that memoizes for you**, by inferring which values change together, using a cache
  array that is not even on the hook list. It cut child renders from 11 to 1 in the test.

## Where to start reading

1. Andrew Clark, *React Fiber Architecture* (github.com/acdlite/react-fiber-architecture), for
   the original motivation. Then react.dev *Preserving and Resetting State* for type and key
   identity.
2. `packages/react-reconciler/src/ReactFiber.js`: `FiberNode` (`:134`) and `createWorkInProgress`
   (`:323`).
3. `ReactFiberWorkLoop.js`: `workLoopSync` (`:2785`), `workLoopConcurrentByScheduler` (`:3086`),
   `performUnitOfWork` (`:3094`), `completeUnitOfWork` (`:3381`), then `performWorkOnRoot`
   (`:1136`, the `shouldTimeSlice` line) and `commitRoot` (`:3738`) down to `flushPassiveEffects`
   (`:4703`).
4. `ReactFiberBeginWork.js`: `beginWork` (`:4222`) and `bailoutOnAlreadyFinishedWork` (`:3822`).
   `ReactFiberCompleteWork.js`: the `HostComponent` case (`:1360`) and `bubbleProperties` (`:783`).
5. `ReactChildFiber.js`: `placeChild` (`:498`) and `reconcileChildrenArray` (`:1162`). Read the
   comment at the top of the latter.
6. `ReactFiberFlags.js` and `ReactFiberLane.js` (the bit tables at the top, then
   `computeExpirationTime` `:473` and `markStarvedLanesAsExpired` `:537`).
7. `packages/scheduler/src/forks/Scheduler.js`: `workLoop` (`:193`), `shouldYieldToHost` (`:459`),
   `performWorkUntilDeadline` (`:498`), the MessageChannel block (`:546`). Then
   `ReactFiberRootScheduler.js` (`:116`, `:259`, `:384`).
8. `ReactFiberHooks.js`: the `Hook` type (`:197`), `renderWithHooks` (`:505`),
   `mountWorkInProgressHook`/`updateWorkInProgressHook` (`:983`, `:1004`),
   `dispatchSetStateInternal` (`:3656`), `updateDeferredValueImpl` (`:3056`).
9. `compiler/packages/babel-plugin-react-compiler/src/Entrypoint/Pipeline.ts`
   (`runWithEnvironment`, `:148`), then try the compiler yourself:

   ```bash
   mkdir /tmp/rc && cd /tmp/rc && npm i @babel/core @babel/preset-react babel-plugin-react-compiler
   node -e "console.log(require('@babel/core').transformSync(
     'export function A({x}){ const o = {x}; return <B o={o}/> }',
     {filename:'a.jsx', presets:['@babel/preset-react'], plugins:['babel-plugin-react-compiler']}).code)"
   ```

---

[← 77. GHC](77-ghc-haskell.md) · [Index](README.md) · [79. PyTorch →](79-pytorch.md)

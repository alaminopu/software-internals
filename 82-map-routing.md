# Map routing engines: how OSRM finds the fastest route in a fraction of a millisecond

Sources read: `Project-OSRM/osrm-backend` at `746c97c` (2026-11-02), blobless sparse clone. Files
read: `profiles/car.lua` and `profiles/lib/way_handlers.lua`; `src/contractor/graph_contractor.cpp`,
`contractor_search.cpp`, `contractor.cpp`; `include/contractor/contractor_search.hpp`;
`include/engine/routing_algorithms/routing_base_ch.hpp`, `routing_base_mld.hpp`, `many_to_many.hpp`;
`src/engine/routing_algorithms/routing_base_ch.cpp`, `many_to_many_ch.cpp`, `many_to_many_mld.cpp`;
`include/customizer/cell_customizer.hpp`; `src/partitioner/inertial_flow.cpp`, `renumber.cpp`;
`include/partitioner/multi_level_partition.hpp`. Also `graphhopper/graphhopper` at `85918b2`
(2026-11-02), sparse: `core/.../routing/ch/NodeBasedNodeContractor.java`,
`PrepareContractionHierarchies.java`, and the file list of `routing/lm/`. Docs: Valhalla's "Thor -
Determining the Best Path" page. Papers cited (from memory, not re-read for this note):
Geisberger, Sanders, Schultes, Delling, "Contraction Hierarchies: Faster and Simpler Hierarchical
Routing in Road Networks" (WEA 2008); Delling, Goldberg, Pajor, Werneck, "Customizable Route
Planning" (SEA 2011); Goldberg, Harrelson, "Computing the Shortest Path: A* Search Meets Graph
Theory" (SODA 2005, ALT); Bast et al., "Route Planning in Transportation Networks" (survey, 2016,
arXiv:1504.05140); Knopp et al., "Computing Many-to-Many Shortest Paths Using Highway
Hierarchies" (ALENEX 2007, the bucket method); Newson, Krumm, "Hidden Markov Map Matching Through
Noise and Sparseness" (2009).
Experiments: the Geofabrik extract of **Bremen** (`bremen-latest.osm.pbf`, 21.3 MB, data up to
2026-11-02T21:21Z); Python 3.11.6 with pyosmium 4.3.2 and numpy 2.4.6 for my own graph and
algorithms (~450 lines, pure Python with `heapq`); and **OSRM v26.10.0** binaries from the npm
package `@project-osrm/osrm`. Debian 12 has no `osrm` package and there is no Docker daemon. The npm
binaries need glibc 2.43 and oneTBB, so I ran them through the dynamic loader of an extracted
Ubuntu 26.04 sysroot (`ld-linux-x86-64.so.2 --library-path ...`). Nothing was built from source.
The source I read is from a few days after the v26.10.0 release. Nothing I describe looked
different between them, but I did not diff them.
The test machine is a VM: 1 vCPU, 2 GB RAM shared with other workloads. All timings are single-threaded
(`-t 1`) and noisy. I report CPU time or medians of 1,000 queries, and I interleaved the
configurations I compare. Peak RSS stayed under 220 MB everywhere (OSRM extract 194 MB, my Python
experiment 218 MB).

## What it is

A routing engine answers "what is the fastest way from A to B by car?". It treats the road
network as a **graph**: intersections are **nodes**, road pieces between them are directed
**edges**, and each edge has a **weight**, usually the travel time. The answer is the
**shortest path**: the path with the smallest sum of weights.

The textbook algorithm is **Dijkstra's**. It grows a ball of "settled" nodes around the start in
order of distance until the ball reaches the target. On a city that is fine. On a continent the
ball contains millions of nodes, and a public server must answer thousands of queries per second.
Real engines therefore split the work in two:

1. **Preprocessing** (seconds to hours, once per map or per traffic update) adds extra
   information to the graph: shortcut edges, a node order, precomputed distances inside regions.
2. **Queries** (microseconds to milliseconds) use that information to look at a few hundred
   nodes instead of millions, and still return the exact shortest path.

Analogy: to drive from a village in Bremen to a village in Munich you do not consider every side
street in Germany. You find your way to the motorway, take it, and leave it near the end.
**Contraction Hierarchies** (CH) turn that habit into an exact algorithm. **Customizable Route
Planning** (CRP, called **MLD**, multi-level Dijkstra, in OSRM) does it with a map cut into
regions instead: inside your own region you look at streets, and elsewhere you jump from region
border to region border.

```mermaid
flowchart TD
    pbf["OpenStreetMap .osm.pbf<br/>nodes, ways, relations"] --> ex["osrm-extract + car.lua profile<br/>which ways are drivable, speeds, turn costs"]
    ex --> ebg["edge-based graph<br/>node = road segment, edge = turn"]
    ebg --> con["osrm-contract<br/>CH: node order + shortcuts"]
    ebg --> par["osrm-partition<br/>nested cells, inertial flow"]
    par --> cus["osrm-customize<br/>cell cliques for the current weights"]
    traffic["traffic speeds CSV"] --> cus
    traffic -.-> con
    con --> routed["osrm-routed HTTP server"]
    cus --> routed
    routed --> q1["route: bidirectional search"]
    routed --> q2["table: many-to-many buckets"]
    routed --> q3["match: HMM map matching"]
```

The numbers this note measures, all on the same Bremen graph:

| Method (my Python, 1,000 random queries) | Mean settled nodes | Median ms per query |
|---|---|---|
| Dijkstra | 18,858 | 16.6 |
| Bidirectional Dijkstra | 11,972 | 11.5 |
| A* with straight-line heuristic | 13,131 | 18.1 |
| ALT, 16 landmarks | 1,399 | 5.2 |
| MLD, 2 levels | 1,328 | 3.8 |
| Contraction Hierarchies | **78** | **0.22** |
| OSRM CH over HTTP (C++, incl. snapping and JSON) | n/a | 0.51 |

## 1. From OpenStreetMap to a weighted graph

OpenStreetMap stores three kinds of objects. A **node** is a point with an id and a lat/lon. A
**way** is an ordered list of node ids with **tags** (`highway=residential`, `oneway=yes`,
`maxspeed=50`). A **relation** groups objects. The one that matters for routing is
`type=restriction` ("no left turn from way X onto way Y at node Z"). Most nodes in a way only
describe the road's shape. Only nodes shared by two ways, or way ends, are real intersections.

A **profile** decides what the graph contains and what each edge costs. OSRM's profiles are Lua
scripts that the extractor calls once per node, way and turn. `profiles/car.lua:438-540`
(`process_way`) runs a chain of handlers: `blocked_ways`, `access` (checks `motorcar`,
`motor_vehicle`, `vehicle`, `access` in that order), `oneway`, `speed`, `maxspeed`, `surface`,
`penalties`, `weights`. Base speeds come from a table keyed by `highway`
(`car.lua:175-190`: motorway 90, primary 65, residential 25, service 15 km/h). A `maxspeed` tag
wins, multiplied by `speed_reduction = 0.8` (`car.lua:40`, applied in
`way_handlers.lua:495`) because nobody drives at the limit all the time. `process_turn`
(`car.lua:541-610`) adds turn costs: a sigmoid in the turn angle up to `turn_penalty = 7.5` s, 2 s
more for crossing oncoming traffic, and `u_turn_penalty = 20` s.

The default weight is not travel time. It is `weight_name = 'routability'` (`car.lua:21`):
duration scaled down for roads the profile wants to avoid. OSRM keeps **weight** (what the search
minimizes) and **duration** (what it reports) separate. This shows up in section 5.

**Turn restrictions and the edge-based graph.** A plain node graph cannot say "you may go from A
through X to B, but not from C through X to B". The path to X is forgotten once you stand on X.
OSRM therefore routes on an **edge-based graph**. Each directed road segment becomes a node, and
each allowed turn from one segment into the next becomes an edge, carrying the turn cost. A
forbidden turn is simply a missing edge. The cost is a bigger graph. GraphHopper offers both
(`NodeBasedNodeContractor` and `EdgeBasedNodeContractor` in `routing/ch/`), and turn costs force
the edge-based one.

```mermaid
flowchart LR
    subgraph NB["node-based: intersection X"]
        A1((A)) --> X1((X))
        C1((C)) --> X1
        X1 --> B1((B))
    end
    subgraph EB["edge-based: one node per road segment"]
        AX["segment A to X"] -->|"turn cost 2 s"| XB["segment X to B"]
        CX["segment C to X"] -.->|"no_left_turn: edge missing"| XB
    end
    NB --> EB
```

### Experiment: building the graph

`build_graph.py` (95 lines) reads the extract with pyosmium (`apply_file(locations=True)`). It
keeps ways whose `highway` is in the car.lua speed table and drops `access=no/private/...`. It uses
car.lua's speeds and the 0.8 maxspeed factor, honors `oneway`, `-1`, roundabouts and motorways,
and splits ways only at shared nodes and way ends. Edge weight = `ceil(length / speed)` in
deciseconds. It ignores turn costs and turn restrictions. Last, it keeps the largest strongly
connected component, so every random query has an answer.

```
$ venv/bin/python -I build_graph.py bremen-latest.osm.pbf graph.npz
car ways 34665, OSM nodes on them 126657
after simplification: 48058 nodes, 99602 directed edges
largest SCC: 37800 nodes, 77900 directed edges, vmax 96.0 km/h
cpu 1.8 s, peak rss 146 MB
```

OSRM on the same file (`osrm-extract -p car.lua -t 1`, 12.1 s wall, 194 MB peak), from its log:

| Stage | Count |
|---|---|
| raw input | 1,666,849 nodes, 329,417 ways, 1,199 restriction relations |
| used by the car profile | 142,742 nodes, 153,060 edges |
| restrictions kept (6 invalid removed) | 1,120 |
| **edge-based graph** | 109,857 nodes, 392,904 directed edges (as loaded by partition) |
| my node-based graph (largest SCC) | 37,800 nodes, 77,900 directed edges |

So only 8.6% of OSM nodes lie on drivable roads, and only a third of those (48,058 of 126,657) are
intersections or ends. OSRM's edge-based graph has 2.9x the nodes and 5x the edges of my
simplified graph. That ratio is the price of exact turn costs. OSRM keeps the shape nodes
separately (`.osrm.geometry`) to draw the route and to compute distances. I infer that it also
uses them for snapping coordinates onto segments, from the "phantom node" code I skimmed.

## 2. Dijkstra, bidirectional Dijkstra, A* and ALT

**Dijkstra** keeps a priority queue of tentative distances. It repeatedly removes the closest
node ("settles" it) and **relaxes** its outgoing edges (`dist[v] = min(dist[v], dist[u] + w)`).
With a binary heap the cost is O((n + m) log n). For one query it settles every node closer than
the target, which is a disk of radius d(s,t) around s.

**Bidirectional Dijkstra** searches forward from s and backward from t (over reversed edges), and
always advances the side with the smaller queue minimum. Every time a node gets labels from both
sides, `df[v] + db[v]` is a candidate answer μ. It may stop once `minF + minB >= μ`. Two disks of
radius d/2 cover about half the area of one disk of radius d.

**A\*** adds a **heuristic** h(v), a lower bound on d(v,t), and orders the queue by
`dist[v] + h(v)`. This is the same as Dijkstra on **reduced costs**
`w'(u,v) = w(u,v) - h(u) + h(v)`. It stays exact if h is **consistent** (`h(u) <= w(u,v) + h(v)`).
For travel time the obvious h is straight-line distance divided by the fastest speed in the
graph. The same idea, "use a cheap distance estimate to steer a greedy graph walk", drives HNSW in
[60-vector-search.md](60-vector-search.md), but HNSW gives up exactness and A* does not.

**ALT** (A*, Landmarks, Triangle inequality; Goldberg & Harrelson 2005) gets a much tighter bound.
Pick k **landmarks** L and precompute d(L,v) and d(v,L) for every node: 2k Dijkstra runs. By the
triangle inequality, `d(v,t) >= d(L,t) - d(L,v)` and `d(v,t) >= d(v,L) - d(t,L)`. h(v) is the
maximum over landmarks. It works best when a landmark lies "behind" t as seen from v, so landmarks
go at the edge of the map. I pick them by "farthest" selection. GraphHopper calls this "LM"
(`routing/lm/LandmarkStorage.java:229` `createLandmarks`) and uses only a few active landmarks per
query (`LMRoutingAlgorithmFactory.java:48`, `ACTIVE_COUNT`). I did not read how it chooses them.

```mermaid
xychart-beta
    title "Mean settled nodes, 1,000 queries"
    x-axis ["Dijkstra", "Bidir", "A* geo", "ALT-8", "ALT-16", "MLD", "CH nostall", "CH"]
    y-axis "settled nodes" 0 --> 20000
    bar [18858, 11972, 13131, 2307, 1399, 1328, 93, 78]
```

### Experiment: 1,000 random queries, eight algorithms

`algos.py` has all algorithms. `exp.py` draws 1,000 (s,t) pairs uniformly at random (seed 42),
runs every algorithm on each pair with the order rotated per query, and checks that all return the
same distance:

```
1000 queries, distance mismatches between algorithms: 0
ALT 16 landmarks: prep 1.0 s cpu
route duration: median 987 s, max 3315 s
```

| Algorithm | Mean settled | Median settled | Median ms | Mean ms |
|---|---|---|---|---|
| Dijkstra | 18,858 | 18,390 | 16.60 | 18.02 |
| Bidirectional Dijkstra | 11,972 | 10,019 | 11.51 | 14.45 |
| A* (haversine / 96 km/h) | 13,131 | 11,018 | 18.07 | 22.44 |
| ALT, 8 landmarks | 2,307 | 1,507 | 5.13 | 7.99 |
| ALT, 16 landmarks | 1,399 | 997 | 5.18 | 7.16 |
| MLD, 2 levels (section 5) | 1,328 | 1,387 | 3.81 | 3.84 |
| CH, no stalling (section 4) | 93 | 96 | 0.26 | 0.28 |
| CH, stall-on-demand | 78 | 80 | 0.22 | 0.24 |

What the numbers say:

- The **geographic A\*** saves only 30% of the nodes and is *slower* than Dijkstra in time. Its
  bound assumes 96 km/h everywhere (one `maxspeed=120` motorway sets the maximum), but most of
  Bremen is driven at 20-50 km/h. A loose bound barely steers, and each node now costs a
  `sin`/`cos`/`asin`. This is why serious engines use landmarks or hierarchies, not geometry.
- **ALT** settles 13x fewer nodes than Dijkstra. But the heuristic touches 16 landmarks per node,
  so time drops only 3.2x. Going from 8 to 16 landmarks halves the nodes and costs the same time.
- **Bidirectional** saves 37% of nodes on average. The theory says 50%, but the city is not a
  uniform disk: rivers and the port bend the balls.
- CH settles **240x fewer** nodes than Dijkstra and is 75x faster even in Python.

A later check (section 6) also says something about ALT. After I tripled the travel times in the
city center, ALT with the *old* landmark tables still returned 0 wrong distances out of 100.
Slowing roads down only raises true distances, so old lower bounds stay valid lower bounds. They
just get looser. Speeding roads up would break them. This is the property that time-dependent and
live-traffic engines rely on (from the Bast et al. survey, not tested beyond this).

## 3. Contraction Hierarchies: node order, shortcuts, witness searches

CH preprocessing (Geisberger et al. 2008) puts the nodes in an order, from "least important"
(a dead-end street) to "most important" (a motorway junction). Then it **contracts** them one by
one in that order. Contracting v removes v from the remaining graph. For every pair of remaining
neighbors u → v → w, it checks whether u → v → w is the *only* shortest path from u to w. If so, it
adds a **shortcut** edge u → w with weight `w(u,v) + w(v,w)`, remembering that it skips v. The
check is a **witness search**: a local Dijkstra from u that is not allowed to pass through v. If
that search finds a path to w at most as long, the "witness" makes the shortcut unnecessary.

The witness search can be cut short (hop limit, settled-node limit). This is safe: when the search
gives up, the algorithm adds a shortcut that might not be needed. Correctness holds and the graph
gets a bit bigger. OSRM states this in its own words in the long comment at
`graph_contractor.cpp:17-75`.

```mermaid
flowchart TD
    pick["pop node v with the lowest priority"] --> lazy{"recompute priority<br/>still the lowest?"}
    lazy -->|"no"| push["push v back with new priority"]
    push --> pick
    lazy -->|"yes"| pairs["for each in-neighbor u and out-neighbor w"]
    pairs --> ws["witness search: Dijkstra from u<br/>avoiding v, stop at weight w(u,v)+w(v,w)<br/>or hop / node limit"]
    ws -->|"found a path no longer"| skip["no shortcut"]
    ws -->|"not found"| add["add shortcut u to w, middle = v"]
    skip --> rm["remove v, record rank(v)"]
    add --> rm
    rm --> upd["update priorities of v's neighbors"]
    upd --> pick
```

**The order is what makes CH good.** A random order would add a huge number of shortcuts. The
standard heuristic is a weighted sum of terms such as these:

- **edge difference**: shortcuts added minus edges removed (keep the graph sparse);
- **original edges**: how many original edges the new shortcuts stand for (keep shortcuts short);
- **contracted neighbors** or **depth** (spread contraction evenly across the map).

OSRM's `EvaluateNodePriority` (`graph_contractor.cpp:375-391`) computes
`2·(edges_added / edges_deleted) + 4·(original_edges_added / original_edges_deleted) + depth`. It
uses ratios, not differences. GraphHopper's `NodeBasedNodeContractor.calculatePriority`
(`:91-114`) uses `10·edgeDifference + 1·originalEdgesCount`, and a TODO notes that it no longer
uses the contracted-neighbors term. Both compute priorities by *simulating* a contraction.
OSRM's witness search (`contractor_search.cpp:62-106`, `search`) stops after
`SIMULATION_SEARCH_SPACE_SIZE = 1000` settled nodes while simulating and
`FULL_SEARCH_SPACE_SIZE = 2000` for real (`contractor_search.hpp:17,22`). It also stops once the
weight passes the largest u→v→w. GraphHopper limits by "poll factor × mean degree": 5 for
priorities and 200 for contraction (`NodeBasedNodeContractor.java:309-310`).

**Parallel contraction.** Geisberger's contraction is sequential. OSRM instead contracts, in each
round, all **independent** nodes in parallel. A node is independent if no node within 2 hops has
lower priority (`IsNodeIndependent`, `graph_contractor.cpp:539`, after Vetter 2009). Their
contractions cannot interfere.

**Excludable classes and the core.** car.lua declares `excludable = {toll}, {motorway}, {ferry}`
(`car.lua:158`). When filters exist, `contractExcludableGraph` (`graph_contractor.cpp:821-887`)
contracts only 90% of nodes into a shared hierarchy (`BASE_CORE = 0.9`, `:850`). It then contracts
the remaining **core** once per filter, so `exclude=toll` queries get their own top levels. This
is visible in the run below: "will leave 10985 core nodes (9.99936%)", then four more contraction
passes of 10,997 nodes.

### Experiment: my CH, and the witness hop limit

My `CH` class uses edge difference + deleted-neighbor count with lazy updates (re-simulate on pop
and push back if no longer the minimum). The witness search is limited to H hops and 1,000 settled
nodes. Each row was checked on 300 queries against Dijkstra (`ok=True` for all):

| Witness hop limit | Prep CPU s | Shortcuts | Mean settled per query |
|---|---|---|---|
| 1 | 5.0 | 70,442 | 107 |
| 2 | 6.1 | 62,055 | 98 |
| 3 | 6.3 | 57,654 | 86 |
| **5** (default) | 7.3 | 55,276 | 78 |
| 10 | 10.0 | 54,541 | 78 |

With hop limit 5: 619,399 witness searches, 55,276 shortcuts on 77,900 original edges, and 133,176
edges in the final upward + downward graph. A lazier witness search is faster to build, but it
leaves 29% more shortcuts and makes queries 37% bigger. Beyond 5 hops, almost nothing changes.

### Experiment: OSRM contract

`osrm-contract -t 1 b.osrm`: **24.5 s wall, 23.6 s user, 83 MB peak.** From the log: the
edge-based graph had 394,550 edges ("merged 1646"). Contracting the shared 90% appended 376,330
edges, and the four core contractions appended ~95,000 each. The final graph has **459,028
edges**, and `b.osrm.hsgr` is 9.9 MB. That is 1.17x the input edge count. The ratio is smaller than
my 1.71x ((77,900 + 55,276) / 77,900) because OSRM stores one edge with forward/backward flags
where I store two lists. I infer this from `query_edge.hpp` (`forward`, `backward` bits). I did
not measure it directly.

## 4. The CH query: up, up, meet

After contraction every node has a **rank**. Every edge, original or shortcut, goes either up
(to a higher rank) or down. The key fact: for any s and t there is a shortest path that first goes
only **up** and then only **down**. The "down" part from the top node to t, read backwards, is also
only up. So the query is a bidirectional Dijkstra in which **both** searches use only upward
edges. The forward search uses upward edges out of s. The backward search uses edges into t that
come from higher nodes. They meet at the top. Each search stays small because the "up" graph of a
node is a narrow cone.

```mermaid
sequenceDiagram
    participant S as forward search from s
    participant H as upward graph
    participant T as backward search from t
    S->>H: settle s, relax only edges to higher-ranked nodes
    T->>H: settle t, relax only reversed edges from higher-ranked nodes
    loop alternate, smallest key first
        S->>H: settle u, skip if stalled
        H-->>S: if u was reached by T, mu = min(mu, df(u) + db(u))
        T->>H: settle x, skip if stalled
        H-->>T: if x was reached by S, update mu
    end
    Note over S,T: each side stops when its min key reaches mu
    S->>H: unpack shortcuts recursively via their middle node
```

Three details:

- **Stopping rule.** A CH search cannot stop at `minF + minB >= μ` as plain bidirectional Dijkstra
  does. The meeting node is the *highest* node on the path, not the middle one. Each side keeps
  going until its own minimum reaches μ. In OSRM, `routingStep` (`routing_base_ch.hpp:110-170`)
  clears that heap when `heapNode.weight + min_edge_offset > upper_bound` (`:160`). The driver
  loop (`routing_base_ch.cpp:111-132`) alternates forward and reverse steps until both heaps are
  empty. `min_edge_offset` handles start points in the middle of a segment, whose offset can be
  negative (the comment at `:79-105` explains it with a small diagram).
- **Stall-on-demand.** When u is settled with distance d, look at u's edges coming *from* higher
  nodes. If some higher node x already has `dist[x] + w(x,u) < d`, then u's label is not on any
  shortest path. The search does not expand u. This is `stallAtNode` (`routing_base_ch.hpp:19-42`).
  In my run it cuts settled nodes from 93 to 78 (16%) and time by 15%.
- **Unpacking.** The path found is mostly shortcuts. Each shortcut stores its middle node, so
  `unpackPath` (`routing_base_ch.hpp:196`) expands shortcuts recursively until only original
  edges remain.

### Experiment: OSRM query latency over HTTP

Two `osrm-routed -t 1` servers (CH on one, MLD on the other) ran as background services. I sent the same
1,000 random pairs (my node coordinates) to both, alternating which server went first, over
keep-alive HTTP. `osrm-routed` closes a keep-alive connection after 512 requests (its
`Keep-Alive: timeout=5, max=512` header), so the client reconnects.

| Request | Median ms | p90 ms | Mean ms |
|---|---|---|---|
| `/route` CH | 0.51 | 0.63 | 0.53 |
| `/route` MLD | 0.59 | 0.75 | 0.61 |
| `/route` with s = t, CH (overhead floor) | 0.22 | | |
| `/nearest` CH | 0.15 | | |

The HTTP + JSON + snapping floor is 0.22 ms. So, as an inference, the CH search plus unpacking and
annotation costs about 0.3 ms per Bremen route in C++, and MLD about 0.35 ms. Both servers used
31-33 MB RSS.

## 5. Customizable Route Planning / multi-level Dijkstra

CH has one weakness: the node order depends on the weights. If traffic changes the weights, the
order and the shortcuts are no longer right, and the whole contraction has to run again. CRP
(Delling, Goldberg, Pajor, Werneck 2011) separates the parts that depend on the metric from the
parts that do not:

1. **Partition** (metric-independent, slow, once per map). Cut the graph into **cells** with few
   **boundary nodes** (nodes with an edge to another cell). Group cells into bigger cells,
   several levels deep. Road networks have small natural cuts (rivers, railways, motorways), so
   cells can be large with few boundary nodes.
2. **Customize** (per metric, fast, parallel per cell). For each cell, compute the shortest
   distance from every **entry** boundary node to every **exit** boundary node, using only paths
   inside the cell. The result is a small complete **clique** graph per cell. Level 2 cliques are
   computed on the level 1 cliques, not on the raw graph.
3. **Query**. Run Dijkstra (bidirectional in OSRM) on an **overlay graph**. Near s and t it uses
   the real edges. Everywhere else it uses the clique arcs of the biggest cell that contains
   neither s nor t, plus the cut edges between cells of that level.

```mermaid
flowchart LR
    s(("s")) --> a1
    subgraph A["level 2 cell holding s"]
        a1["level 1 cell of s<br/>real edges"] -->|"level 1 clique arcs<br/>+ cut edges"| a2["other level 1 cell"]
    end
    subgraph C["level 2 cell with neither s nor t"]
        c1["level 2 clique arcs only<br/>boundary to boundary"]
    end
    subgraph B["level 2 cell holding t"]
        b2["other level 1 cell"] -->|"level 1 clique arcs"| b1["level 1 cell of t<br/>real edges"]
    end
    a2 -->|"level 2 cut edge"| c1
    c1 -->|"level 2 cut edge"| b2
    b1 --> t(("t"))
```

OSRM's query (`routing_base_mld.hpp:304-420`, `relaxOutgoingEdges`) first calls
`getNodeQueryLevel` (`:29-45`). That function returns
`min(GetHighestDifferentLevel(s, v), GetHighestDifferentLevel(t, v))`
(`multi_level_partition.hpp:101-104`): the highest level at which v's cell differs from both s's
and t's. At that level it relaxes the cell's precomputed "shortcut" weights (`cell.GetOutWeight`,
`:337`), then the **border edges** of that level (`GetBorderEdgeRange`, `:412`). Level 0 means
plain edges. Unlike CH, the overlay works with any edge weights, and every level is just "Dijkstra
on a smaller graph".

**Partitioning in OSRM** is recursive bisection with **inertial flow**. Sort nodes along a few
directions (slopes), take the first and last 25% of nodes as source and sink, and compute a min
cut with Dinic's max flow. Keep the best cut that respects the balance factor
(`inertial_flow.cpp:93-158`, `bestMinCut`). The log shows the defaults: max cell size 128, balance
1.2, boundary 0.25, 10 cuts, small components of up to 1,000 nodes merged. CRP's paper uses PUNCH
for this. I take that from the CRP paper as I remember it.

**Customization in OSRM** (`cell_customizer.hpp:34-112`, `Customize`) runs one Dijkstra per
source boundary node of a cell. It stops once every destination of that cell is settled, and it
writes weight, duration and distance into the cell's matrices. The driver (`:114-136`) goes level
by level, `tbb::parallel_for` over cells. At level > 1, `RelaxNode` relaxes the sub-cell's matrix
(`:165-200`) instead of the raw edges.

**Cache-friendly layout.** `makePermutation` (`renumber.cpp`) renumbers nodes so that each cell's
nodes are contiguous, recursively, and border nodes of the highest levels come first. Each cell's
data then lies in a few cache lines and pages. Why that matters is in
[34-cpu.md](34-cpu.md) (pointer chasing vs locality). CH engines do the analogous thing by
renumbering nodes by rank or by a DFS of the hierarchy. OSRM logs "graph renumbered" after
contraction. I did not measure the effect of either layout.

### Experiment: my 2-level MLD and OSRM's partition

My MLD uses recursive coordinate bisection (alternating median splits on lon and lat), which is
much cruder than inertial flow. Level 1 has 256 cells and level 2 has 16. Customize CPU: **0.50 s**.

| | Cells | Boundary nodes | Clique arcs / matrix entries |
|---|---|---|---|
| mine, level 1 | 256 | 6,819 | 44,494 |
| mine, level 2 | 16 | 1,181 | 24,649 |
| OSRM level 1 | 588 | 8,700 | 95,107 (761 KB) |
| OSRM level 2 | 40 | 1,025 | 17,076 (137 KB) |
| OSRM level 3 | 4 | 51 | 594 |

OSRM's run, `-t 1`: `osrm-partition` **0.96 s** (35 MB peak), `osrm-customize` **0.44 s** (33 MB).
Compare `osrm-contract` at 24.5 s. MLD-specific files total 11.5 MB (`.partition` 0.9 MB, `.cells`
0.09 MB, `.mldgr` 5.1 MB, `.cell_metrics` 5.4 MB), against 9.9 MB for the CH `.hsgr`.

My MLD query is a *unidirectional* Dijkstra over the overlay: 1,328 settled nodes, 3.8 ms. That is
the same work as ALT-16, and 17x the work of CH, but it needs no metric-dependent order. OSRM's MLD
server is only 16% slower than its CH server over HTTP (0.59 vs 0.51 ms). It has 4 levels, a
bidirectional search and real C++ arrays, and Bremen is small.

One CH/MLD difference in OSRM out of 1,000 queries: query 692 returned durations of 2,594.4 s (CH)
and 2,534.1 s (MLD), but the same **weight** 2,631.1. Two paths tie on the routability weight that
both algorithms minimize. They differ in the duration that is only reported. This is not a bug.

## 6. Traffic: re-customize the cells vs re-contract everything

The reason CRP exists is live traffic. Bing Maps used it, and OSRM made MLD its default
algorithm. That is from memory: OSRM's docs say MLD is the default, and I confirmed only that both
work. When a jam slows the roads in one area, only the cells that contain those roads, and their
ancestors, have stale cliques.

```mermaid
sequenceDiagram
    participant F as traffic feed
    participant M as MLD / CRP
    participant C as CH
    F->>M: new speeds for 1,193 edges in the city center
    Note over M: find cells whose inside edges changed
    Note over M: recompute 10 of 256 level 1 cliques
    Note over M: recompute 3 of 16 level 2 cliques
    M-->>F: ready after 0.073 s CPU (Python)
    F->>C: same new speeds
    Note over C: node order is stale, re-run all contraction
    C-->>F: ready after 7.8 s CPU (Python)
```

### Experiment: tripled travel times around Bremen Marktplatz

In `exp.py` I multiply by 3 the weight of every edge with both ends in a 1.6 × 1.1 km box around
the market square (8.807 E, 53.0758 N). Then `MLD.affected` marks every level 1 cell with a
changed inside edge and every level 2 parent of such a cell. Changed *cut* edges need no clique
update; they are just re-read (`refresh_cut`, 0.077 s, needed by both methods). CPU times, best of
3, interleaved:

| Step | CPU s |
|---|---|
| edges changed | 1,193 of 77,900 |
| cells affected | level 1: 10/256, level 2: 3/16 |
| **MLD partial re-customization** (affected cells only) | **0.073** |
| MLD full customization (all cells) | 0.506 |
| **CH full re-contraction** | **7.8** (55,190 shortcuts, was 55,276) |
| 300 queries after the change, MLD and new CH vs Dijkstra | 0 mismatches |
| routes whose travel time changed | 67 of 300 |

The partial update is 7x faster than a full customization and 107x faster than re-contraction. On
a continent the ratio grows, because the work is proportional to the touched cells, not to the map.

**OSRM does the same thing from a CSV.** `traffic_csv.py` writes `from_osm_id,to_osm_id,kmh` lines
at 1/3 of the profile speed for every segment inside the same box (5,352 lines). Then:

| Command | Wall s | User s | Notes |
|---|---|---|---|
| `osrm-customize --segment-speed-file traffic.csv` | 0.43, 0.44 | 0.37, 0.36 | "update 4616 segments", "Updating segment data took 29.7ms" |
| `osrm-customize` (no update), interleaved | 0.39, 0.41 | 0.35, 0.35 | |
| `osrm-contract --segment-speed-file traffic.csv` | 40.6 | 23.7 | wall time inflated by background load |

OSRM recomputes *all* cells: the level loop in `cell_customizer.hpp:122-135` runs over every cell
of every level, and I found no dirty-cell tracking in the code I read. It is still 55x cheaper in
CPU than `osrm-contract`. Updates as small as mine would only pay off with incremental tracking,
which my Python version has and OSRM, by my reading, does not. On the MLD server with the traffic
file, 62 of the first 300 routes changed duration. My Python graph had 67 of 300.

## 7. Distance tables: many-to-many with buckets

Logistics needs **tables**: travel times from 50 depots to 50 customers, for example. Running
2,500 point-to-point queries repeats a lot of work. The CH bucket method (Knopp et al. 2007) avoids
that:

1. For each target t_j, run the **backward** upward search only (no meeting, no stopping rule).
   Every settled node x gets a bucket entry `(j, db_j(x))`.
2. For each source s_i, run the **forward** upward search. At every settled node x, scan x's bucket
   and update `table[i][j] = min(table[i][j], df_i(x) + db_j(x))`.

That is 50 + 50 upward searches instead of 2,500 bidirectional ones, plus bucket scans.

```mermaid
flowchart TD
    t1["targets t1..t50"] --> bw["backward upward search per target<br/>about 37 nodes each"]
    bw --> bk[("buckets: node x holds list of j, db_j of x<br/>1,841 entries")]
    s1["sources s1..s50"] --> fw["forward upward search per source"]
    fw --> scan["at each settled x, scan bucket of x<br/>table i j = min of df_i x + db_j x"]
    bk --> scan
    scan --> tab["50 x 50 table, 26,194 bucket scans"]
```

OSRM does it this way (`many_to_many_ch.cpp`). `backwardRoutingStep` (`:166-188`) appends
`NodeBucket{node, parent, column_index, weight, duration, distance}` (`many_to_many.hpp:16-28`).
All buckets are `std::sort`ed into one vector (`:231`), and `forwardRoutingStep` (`:99-160`) finds
a node's entries with `std::equal_range` (`:115`). A sorted flat array replaces a hash map of
lists, which is the cache-friendly choice. MLD uses the same bucket scheme on the overlay
(`many_to_many_mld.cpp:449-540`). For a single source or target it switches to one one-to-many
Dijkstra (`:679-704`).

### Experiment: 50×50

My Python version, CPU time, best of 3 interleaved runs. All three tables are identical:

| Method | CPU s | Speedup |
|---|---|---|
| 50 full Dijkstra runs (one-to-all) | 1.345 | 1x |
| 2,500 CH point-to-point queries | 0.336 | 4x |
| **CH buckets** | **0.011** | **122x** |

OSRM over HTTP, same 100 points (`/table/v1/driving/...?sources=0..49&destinations=50..99`), best
of 5: **CH 8.8 ms, MLD 23.9 ms**. The two tables match to 0.1 s. For comparison, 500 `/route`
requests for 10 × 50 of the same pairs took 240 ms, so 2,500 would take about 1.2 s (extrapolated):
136x the table. CH's lead over MLD is larger for tables than for single routes. My guess is that
CH's upward searches are tiny and MLD's overlay searches are not.

## 8. OSRM, Valhalla, GraphHopper, and map matching

| | OSRM | GraphHopper | Valhalla |
|---|---|---|---|
| Language | C++ | Java | C++ |
| Graph | edge-based (turns as edges) | node- or edge-based | tiled graph, directed edges |
| Speedup technique | CH or MLD (CRP) | CH, LM (ALT), or plain "flexible" | hierarchy levels + shortcuts, bidirectional A* |
| Costs | fixed at preprocessing (Lua profile) | fixed for CH/LM, per-request for flexible mode | **dynamic costing at query time** (sif) |
| Traffic | re-customize (MLD) or re-contract (CH) | LM bounds tolerate slower roads (inference) | speeds read at query time |

Sources for this table: OSRM and GraphHopper from the code above, Valhalla from its docs page
(I did not clone Valhalla). Valhalla's docs say "Rather than baking costs into the routing graph
data, Valhalla uses dynamic, run-time costing". The graph is cut into **tiles** in three hierarchy
levels: local, arterial (no residential roads), and highway (motorway, trunk, primary). Arterial
and highway levels get shortcut edges that skip intersections joining only lower-level roads. The
main algorithm is a **bidirectional A\*** that moves up the levels as it leaves the origin.
Pedestrian and bicycle routes stay on the local level. That is close to the older "highway
hierarchies" idea, and it is not exact in the way CH is: the answer is a good route, not
guaranteed to be the shortest. Valhalla trades query speed for per-request flexibility
(avoid tolls, truck height, "use highways 0.3") without preprocessing per profile.

**Map matching** turns a noisy GPS trace into a path on the graph. The standard model (Newson &
Krumm 2009) is a hidden Markov model. The hidden states are the candidate road positions near each
GPS point, with emission probability falling off as a Gaussian in the GPS-to-road distance. The
transitions between consecutive candidates are scored by how close the *route* distance is to the
straight-line distance. Viterbi picks the best sequence. Every transition needs shortest paths, so
matching is a many-to-many problem between consecutive candidate sets. OSRM's
`map_matching.cpp` runs it on top of whichever routing algorithm is loaded. The MLD relax code has
an `IS_MAP_MATCHING` branch (`routing_base_mld.hpp:315`) that also carries distances.

### Experiment: comparing with OSRM, and a noisy trace

**Distances vs OSRM.** For the 1,000 queries, OSRM's duration divided by mine has median **1.07**
(p10 1.03, p90 1.15). Median route: my 987 s, OSRM 1,063 s and 11.3 km. Snap distance to the road
was 0.0 m median (my points are OSM nodes), max 211.7 m. The gap is expected. car.lua adds turn
costs (up to 7.5 s per turn, plus 2 s for crossing traffic), u-turn penalties, traffic signal
and barrier penalties, and surface/width/`lane_markings` factors. It also routes through turn
restrictions, which my graph ignores, and rounds per segment, not per way. OSRM is almost always
slower, never much faster. That fits "same speeds, extra penalties" (inference: I did not
attribute the gap term by term).

**Map matching.** I took one 13.5 km OSRM route, sampled a point about every 150 m (73 points),
added Gaussian noise, and sent it to `/match` on the MLD server with `radiuses` = max(10, 2·sd) m:

| Noise sd (m) | Points | Matched distance / true | Confidence | Matchings | Time |
|---|---|---|---|---|---|
| 0 | 73 | 0.998 | 0.97 | 1 | 7 ms |
| 5 | 73 | 0.998 | 0.98 | 1 | 7 ms |
| 10 | 73 | 0.997 | 0.97 | 1 | 39 ms |
| 20 | 73 | 1.000 | 0.98 | 1 | 622 ms |

The matcher recovers the route length within 0.3% at all noise levels. The cost rises steeply with
the search radius: more candidates per point means quadratically more transitions to route.
Two failures on the way: with points every 60 m (182 points) the server answered `TooBig`
(`osrm-routed` limits trace size with `--max-matching-size`. I believe the default is 100, from memory). A first try with radius 3·sd up to 150 m ran for over
3 minutes at 100% CPU. I stopped the client and restarted the server.

## Things that make map routing special

- **Exactness at 10^-4 of the cost.** CH settles 78 nodes where Dijkstra settles 18,858, and the
  answer is provably identical (0 mismatches in 1,000 queries here). The speedup comes from
  structure in road networks: few important nodes, small cuts. It does not come from approximation.
- **Preprocessing is the product.** The query loop is a 20-line bidirectional Dijkstra. Node
  ordering, witness-search limits, partitions and memory layout are where the engineering effort
  goes.
- **Metric independence buys traffic.** CRP/MLD moves the expensive, metric-free work (partition)
  out of the update path. Here a traffic change cost 0.073 s with partial re-customization
  vs 7.8 s to re-contract.
- **Turns make the graph bigger.** Exact turn costs and restrictions need the edge-based graph:
  2.9x the nodes and 5x the edges in Bremen.
- **Tables are the killer feature.** Bucket many-to-many makes a 50×50 matrix 122x cheaper than
  2,500 queries. That is what fleet and delivery optimizers use.
- **Lower bounds survive slowdowns.** ALT and A* heuristics stay correct when roads get slower,
  which is the common case in traffic.

## Where to start reading

1. Bast et al., "Route Planning in Transportation Networks" (arXiv:1504.05140), sections 2.1-2.3:
   the map of all techniques and their trade-offs.
2. `osrm-backend/src/contractor/graph_contractor.cpp:17-75` (the design comment), then
   `ContractNode` (`:204`), `EvaluateNodePriority` (`:375`), `IsNodeIndependent` (`:539`),
   `contractExcludableGraph` (`:821`), and `contractor_search.cpp`.
3. `include/engine/routing_algorithms/routing_base_ch.hpp`: `stallAtNode`, `routingStep`, the
   `min_edge_offset` comment, `unpackPath`. Then `src/engine/routing_algorithms/routing_base_ch.cpp`
   `search`.
4. `src/partitioner/inertial_flow.cpp` and `renumber.cpp`, then `include/customizer/cell_customizer.hpp`,
   then `routing_base_mld.hpp` `getNodeQueryLevel` and `relaxOutgoingEdges`.
5. `src/engine/routing_algorithms/many_to_many_ch.cpp` (the whole file is 264 lines).
6. `profiles/car.lua` and `profiles/lib/way_handlers.lua`: what the edge weights actually are.
7. GraphHopper `core/.../routing/ch/NodeBasedNodeContractor.java` and
   `PrepareContractionHierarchies.java` for a second, readable CH implementation, and
   `routing/lm/LandmarkStorage.java` for ALT.
8. Valhalla docs, "Thor - Determining the Best Path" and "Dynamic costing", for the
   no-preprocessed-weights design.
9. Try it (Bremen takes about 40 s of CPU end to end):
   ```bash
   curl -LO https://download.geofabrik.de/europe/germany/bremen-latest.osm.pbf
   osrm-extract -p profiles/car.lua bremen-latest.osm.pbf
   osrm-partition bremen-latest.osrm && osrm-customize bremen-latest.osrm
   osrm-routed --algorithm mld bremen-latest.osrm &
   curl 'http://127.0.0.1:5000/route/v1/driving/8.80,53.07;8.85,53.10?overview=false'
   ```

Related notes: [60-vector-search.md](60-vector-search.md) (HNSW: greedy graph search with a
distance heuristic and express layers, approximate where CH is exact),
[42-dns-bgp.md](42-dns-bgp.md) (BGP is routing too, but distributed, policy-driven and without
a global view), [34-cpu.md](34-cpu.md) (why node renumbering and sorted bucket arrays matter).

---

[← 81. Emulators](81-emulators.md) · [Index](README.md)

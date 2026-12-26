# 11 — 55 Must-Do Graph DSA Questions in C#

The list is organized by pattern and difficulty. Complete P0 first. A problem's inclusion is a learning recommendation, not a claim that it appears in a particular company assessment.

## P0 — Fundamentals (1–10)

| # | Problem | Pattern |
|---:|---|---|
| 1 | [Flood Fill #733](https://leetcode.com/problems/flood-fill/) | DFS / BFS grid |
| 2 | [Number of Islands #200](https://leetcode.com/problems/number-of-islands/) | Connected components |
| 3 | [Max Area of Island #695](https://leetcode.com/problems/max-area-of-island/) | DFS / component size |
| 4 | [Rotting Oranges #994](https://leetcode.com/problems/rotting-oranges/) | Multi-source BFS |
| 5 | [Clone Graph #133](https://leetcode.com/problems/clone-graph/) | DFS / HashMap |
| 6 | [Find if Path Exists #1971](https://leetcode.com/problems/find-if-path-exists-in-graph/) | BFS / DFS |
| 7 | [Number of Provinces #547](https://leetcode.com/problems/number-of-provinces/) | Matrix / components |
| 8 | [Keys and Rooms #841](https://leetcode.com/problems/keys-and-rooms/) | Reachability |
| 9 | [Island Perimeter #463](https://leetcode.com/problems/island-perimeter/) | Grid boundaries |
| 10 | [Number of Enclaves #1020](https://leetcode.com/problems/number-of-enclaves/) | Boundary DFS / BFS |

## P1 — Core interview patterns (11–20)

| # | Problem | Pattern |
|---:|---|---|
| 11 | [Course Schedule #207](https://leetcode.com/problems/course-schedule/) | Cycle / topo sort |
| 12 | [Course Schedule II #210](https://leetcode.com/problems/course-schedule-ii/) | Topological order |
| 13 | [Is Graph Bipartite #785](https://leetcode.com/problems/is-graph-bipartite/) | BFS coloring |
| 14 | [Possible Bipartition #886](https://leetcode.com/problems/possible-bipartition/) | Bipartite graph |
| 15 | [All Paths From Source to Target #797](https://leetcode.com/problems/all-paths-from-source-to-target/) | DFS backtracking |
| 16 | [Find Eventual Safe States #802](https://leetcode.com/problems/find-eventual-safe-states/) | Directed cycle detection |
| 17 | [Pacific Atlantic Water Flow #417](https://leetcode.com/problems/pacific-atlantic-water-flow/) | Reverse DFS / BFS |
| 18 | [01 Matrix #542](https://leetcode.com/problems/01-matrix/) | Multi-source BFS |
| 19 | [Shortest Path in Binary Matrix #1091](https://leetcode.com/problems/shortest-path-in-binary-matrix/) | BFS, 8 directions |
| 20 | [Network Delay Time #743](https://leetcode.com/problems/network-delay-time/) | Dijkstra |

## P2 — Advanced graph patterns (21–30)

| # | Problem | Pattern |
|---:|---|---|
| 21 | [Cheapest Flights Within K Stops #787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | Bounded Bellman-Ford |
| 22 | [Min Cost to Connect All Points #1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) | Prim / MST |
| 23 | [Redundant Connection #684](https://leetcode.com/problems/redundant-connection/) | DSU |
| 24 | [Number of Operations to Make Network Connected #1319](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) | DSU / components |
| 25 | [Satisfiability of Equality Equations #990](https://leetcode.com/problems/satisfiability-of-equality-equations/) | DSU |
| 26 | [Accounts Merge #721](https://leetcode.com/problems/accounts-merge/) | DSU / grouping |
| 27 | [Critical Connections #1192](https://leetcode.com/problems/critical-connections-in-a-network/) | Tarjan bridges |
| 28 | [Path With Minimum Effort #1631](https://leetcode.com/problems/path-with-minimum-effort/) | Dijkstra / minimax |
| 29 | [Path with Maximum Probability #1514](https://leetcode.com/problems/path-with-maximum-probability/) | Max-priority queue |
| 30 | [Swim in Rising Water #778](https://leetcode.com/problems/swim-in-rising-water/) | Dijkstra / binary search |

## Additional practice — 31–45

| # | Problem | Pattern |
|---:|---|---|
| 31 | [Word Ladder #127](https://leetcode.com/problems/word-ladder/) | BFS on implicit graph |
| 32 | [Alien Dictionary #269](https://leetcode.com/problems/alien-dictionary/) | Topological sort |
| 33 | [Reconstruct Itinerary #332](https://leetcode.com/problems/reconstruct-itinerary/) | Eulerian path |
| 34 | [Shortest Bridge #934](https://leetcode.com/problems/shortest-bridge/) | DFS + BFS |
| 35 | [Shortest Path in Grid with Obstacles Elimination #1293](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/) | BFS with state |
| 36 | [Shortest Path with Alternating Colors #1129](https://leetcode.com/problems/shortest-path-with-alternating-colors/) | BFS with state |
| 37 | [Reorder Routes to Make All Paths Lead to City Zero #1466](https://leetcode.com/problems/reorder-routes-to-make-all-paths-lead-to-the-city-zero/) | DFS / directed edge cost |
| 38 | [Minimize Malware Spread #924](https://leetcode.com/problems/minimize-malware-spread/) | DSU / components |
| 39 | [Regions Cut By Slashes #959](https://leetcode.com/problems/regions-cut-by-slashes/) | DSU / geometry |
| 40 | [Number of Islands II #305](https://leetcode.com/problems/number-of-islands-ii/) | Dynamic DSU |
| 41 | [Sort Items by Groups Respecting Dependencies #1203](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies/) | Two-level topo sort |
| 42 | [Minimum Cost to Make at Least One Valid Path in a Grid #1368](https://leetcode.com/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/) | 0-1 BFS |
| 43 | [Find Critical and Pseudo-Critical Edges in MST #1489](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/) | Kruskal / DSU |
| 44 | [Remove Max Number of Edges to Keep Graph Fully Traversable #1579](https://leetcode.com/problems/remove-max-number-of-edges-to-keep-graph-fully-traversable/) | Shared DSU |
| 45 | [Largest Color Value in a Directed Graph #1857](https://leetcode.com/problems/largest-color-value-in-a-directed-graph/) | Topological DP |

## P3 expansion — 46–55

| # | Problem | Pattern |
|---:|---|---|
| 46 | [Minimum Height Trees #310](https://leetcode.com/problems/minimum-height-trees/) | Leaf trimming / tree centers |
| 47 | [Evaluate Division #399](https://leetcode.com/problems/evaluate-division/) | Weighted graph + DFS |
| 48 | [Graph Valid Tree #261](https://leetcode.com/problems/graph-valid-tree/) | DSU + edge-count condition |
| 49 | [Redundant Connection II #685](https://leetcode.com/problems/redundant-connection-ii/) | Two-parent detection + DSU |
| 50 | [Shortest Path Visiting All Nodes #847](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) | Multi-source BFS + bitmask |
| 51 | [Detonate the Maximum Bombs #2101](https://leetcode.com/problems/detonate-the-maximum-bombs/) | Directed reachability |
| 52 | [Find the City #1334](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) | Floyd-Warshall |
| 53 | [Parallel Courses #1136](https://leetcode.com/problems/parallel-courses/) | Level-order topological BFS |
| 54 | [Minimum Number of Vertices to Reach All Nodes #1557](https://leetcode.com/problems/minimum-number-of-vertices-to-reach-all-nodes/) | In-degree zero |
| 55 | [Most Stones Removed with Same Row or Column #947](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/) | DSU over row/column IDs |

## Recommended completion order
- Week 1: 1–10, learn BFS, DFS and grid traversal.
- Week 2: 11–20, learn cycle detection, bipartite, topological sort and Dijkstra.
- Week 3: 21–30, learn DSU, MST and advanced shortest paths.
- Stretch: 31–55, practise state-space BFS, Tarjan, 0-1 BFS, weighted graph traversal and DSU variants.

For each question, write the algorithm, invariant, complexity and at least three edge cases before checking the solution.

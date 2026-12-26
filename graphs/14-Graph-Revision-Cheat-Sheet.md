# 14 — Graph Revision Cheat Sheet

## Representation
- Unweighted adjacency list: `List<int>[]`.
- Weighted adjacency list: `List<(int to, int weight)>[]`.
- Adjacency matrix: `int[,]`.
- Queue: BFS.
- Stack / recursion: DFS.
- PriorityQueue: Dijkstra / Prim.
- DSU: undirected connectivity and Kruskal.

## Complexity

| Algorithm / operation | Time |
|---|---:|
| Build adjacency list | O(V + E) |
| BFS / DFS | O(V + E) |
| Topological sort | O(V + E) |
| Dijkstra with binary heap | O((V + E) log V) |
| Bellman-Ford | O(VE) |
| Floyd-Warshall | O(V³) |
| DSU Find/Union amortized | O(α(V)) |
| Kruskal | O(E log E) |
| Prim with binary heap | O(E log V) |
| 0-1 BFS | O(V + E) |

## Pattern recognition

| Clue | Pattern |
|---|---|
| Visit reachable nodes | BFS / DFS |
| Fewest edges, unweighted | BFS |
| Connected components | BFS / DFS / DSU |
| Directed cycle | DFS colors / Kahn |
| Undirected cycle | Parent DFS / DSU |
| Course prerequisites | Topological sort |
| Two groups, no same-side edges | Bipartite coloring |
| Non-negative weighted shortest path | Dijkstra |
| Negative weights | Bellman-Ford |
| 0/1 weights | 0-1 BFS |
| Minimum total connection cost | MST |
| Repeated connectivity merges | DSU |
| Nearest source in a grid | Multi-source BFS |
| Bridge detection | Tarjan low-link |

## Dijkstra template reminders
- Use a min-priority queue.
- Initialize source distance to 0, others to long.MaxValue.
- Ignore stale entries.
- Relax only if candidate distance is smaller.
- Do not use negative edge weights.

## DSU reminders
- Parent initially points to self.
- Find uses path compression.
- Union uses size/rank.
- Decrease component count only after successful union.
- Standard DSU is for undirected connectivity.

## Before submitting
1. Confirm 0-based vs 1-based nodes.
2. Confirm directed vs undirected.
3. Add reverse edges only for undirected graphs.
4. Handle disconnected components.
5. Mark visited when enqueuing/pushing where appropriate.
6. Check empty graph/grid and isolated vertices.
7. Check duplicate edges and self-loops.
8. Use long for potentially large path or MST totals.
9. Confirm whether the answer should be -1, false, empty list or another sentinel when unreachable/impossible.
10. Use the exact signature and runtime supported by the judge.

## Highest-priority topics
BFS, DFS, grid traversal, connected components, cycle detection, topological sort, Dijkstra, DSU and MST.

## Advanced patterns

- SCC: Kosaraju or Tarjan; groups mutually reachable directed vertices.
- Articulation point: non-root condition low[child] >= discovery[node]; DFS root needs more than one DFS child.
- Bridge: low[child] > discovery[parent].
- DAG shortest path: topological order + relaxation; negative weights are allowed.
- Eulerian path: use every edge exactly once; Hierholzer appends vertices after exhausting outgoing edges.
- Path reconstruction: store parent[next] whenever a better distance is found.
- Parallel undirected edges: identify the parent edge by edge ID, not just parent vertex.

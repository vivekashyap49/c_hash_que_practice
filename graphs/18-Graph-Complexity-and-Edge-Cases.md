# 18 — Graph Complexity, Correctness and Edge Cases

## 1. Complexity reference

| Algorithm | Time | Extra space (typical) |
|---|---:|---:|
| Adjacency list build | O(V + E) | O(V + E) |
| BFS / DFS | O(V + E) | O(V) |
| Connected components | O(V + E) | O(V) |
| Cycle detection | O(V + E) | O(V) |
| Bipartite check | O(V + E) | O(V) |
| Kahn topological sort | O(V + E) | O(V) |
| Dijkstra with binary heap | O((V + E) log V) | O(V + E) |
| Bellman-Ford | O(VE) | O(V) |
| Floyd-Warshall | O(V³) | O(V²) |
| DSU operations | O(α(V)) amortized | O(V) |
| Kruskal | O(E log E) | O(V + E) |
| Prim with binary heap | O(E log V) | O(V + E) |
| 0-1 BFS | O(V + E) | O(V) |
| Grid BFS / DFS | O(RC) | O(RC) |

## 2. Correctness invariants to explain

- **BFS:** vertices are processed in non-decreasing distance from the source.
- **DFS:** every reachable unvisited neighbor is explored before the call returns.
- **Kahn:** a vertex enters the queue only after all incoming prerequisites have been processed.
- **Dijkstra:** when a non-stale minimum-distance entry is removed, its shortest distance is finalized because all edge weights are non-negative.
- **DSU:** each root represents exactly one connected component of the processed undirected edges.
- **Kruskal:** selecting the lightest edge that joins two different components is safe by the cut property.
- **Prim:** the cheapest edge crossing from the current tree to an unvisited vertex is safe by the cut property.
- **0-1 BFS:** deque ordering keeps pending vertices in non-decreasing tentative distance for 0/1 edge costs.

## 3. Input and boundary checklist

### Graph structure
- Empty graph or one vertex.
- Disconnected graph.
- Self-loop.
- Duplicate/parallel edges.
- Directed vs undirected.
- 0-based vs 1-based labels.
- Isolated vertex.

### Traversal
- Start equals destination.
- Destination unreachable.
- Mark visited when enqueuing/pushing.
- Start from every unvisited component when counting components.
- Recursive depth may be large.

### Shortest path
- Zero-weight edges.
- Negative weights.
- Unreachable nodes.
- Large path sums: use long.
- Dijkstra stale priority entries.
- Bellman-Ford snapshot for bounded edge counts.
- Negative cycle reachability.

### Topological sort
- Multiple valid orders.
- Self-dependency.
- Duplicate prerequisite pairs.
- Cycle means no complete order.
- Correct edge direction: prerequisite -> dependent.

### DSU / MST
- Union returns false when already connected.
- Component count decreases only on a successful union.
- MST needs V - 1 selected edges if graph is connected.
- Negative edge weights are valid for MST.
- Total MST weight may require long.

### Grid
- One row or one column.
- All land / all water.
- Source blocked.
- Diagonal movement rules.
- Mutating input may or may not be allowed.
- State may include keys, color, fuel or remaining eliminations.

## 4. Overflow and sentinel values
- Use long for accumulated distances and MST totals if constraints can exceed int.
- Do not add to int.MaxValue / long.MaxValue.
- Guard unreachable distances before relaxation.
- For priority comparers, use CompareTo rather than subtraction.
- For coordinate distance, cast before subtracting/multiplying if values can overflow.

## 5. Common wrong approaches
- BFS for arbitrary weighted shortest paths.
- Dijkstra with negative edges.
- Topological sort on a cyclic graph.
- DSU for directed reachability.
- Confusing MST with shortest path from a source.
- Building an adjacency matrix for a huge sparse graph.
- Treating a heap's internal array as sorted.
- Forgetting a graph may be disconnected.

## 6. How to present a solution
1. Identify the graph model and representation.
2. State the algorithm and why it matches the edge weights/structure.
3. State the invariant.
4. Explain how cycles/unreachable states are handled.
5. Give time and space complexity.
6. Test at least one boundary case.

## 9. Extra edge cases for advanced patterns

- **SCC:** isolated vertices, self-loops, one large SCC, multiple disconnected SCC regions.
- **Articulation points:** DFS root with one child vs two children; a chain; a cycle; parallel edges.
- **Bridges:** a tree, a cycle, parallel edges between two vertices, disconnected components.
- **DAG shortest paths:** negative edges, unreachable vertices, isolated vertices, cyclic input.
- **Eulerian path:** open trail, circuit, no edges, disconnected edge components, self-loops and parallel edges.
- **Bidirectional BFS:** source equals target, no path, disconnected graph, directed graph with reverse adjacency correctly built.
- **Sort Items by Groups:** ungrouped items, empty groups, cross-group cycle, internal group cycle, duplicate prerequisites.
- **MST:** one vertex, disconnected graph, negative edge weights, equal edge weights and a valid total of -1.


## 10. P3 patterns — correctness and edge cases

- **Minimum Height Trees:** input must be a tree; one node is a special case; repeatedly remove the entire current leaf layer.
- **Evaluate Division:** reverse edge weight is reciprocal; unknown variables return -1; a known variable divided by itself returns 1.
- **Graph Valid Tree:** check n - 1 edges and successful unions; a failed union indicates a cycle.
- **Redundant Connection II:** distinguish the two-parent case from a cycle-only case; skip the later parent edge before DSU cycle testing.
- **Shortest Path Visiting All Nodes:** BFS state is (node, visitedMask); the same node with a different mask is a different state.
- **Maximum Detonation:** build directed edges; cast coordinate differences to long before squaring.
- **Find the City:** initialize diagonal distances to zero, guard infinity before addition, and use the greatest-index tie-break.
- **Parallel Courses:** process a fixed queue layer per semester; fewer than n processed vertices means a cycle.
- **Minimum Starting Vertices:** relies on a DAG; every source (in-degree zero) must be selected.
- **Most Stones Removed:** count distinct connected components among used row/column nodes; each component leaves one stone behind.

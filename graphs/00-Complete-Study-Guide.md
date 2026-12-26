# 00 — Complete Graphs Study Guide (C#)

A structured path from graph fundamentals to advanced interview patterns. This folder now contains a 55-question roadmap with C# solutions across core and advanced graph patterns; use this guide to understand which algorithm to select and why.

## 1. What is a graph?

A graph is G = (V, E):
- V = vertices (nodes).
- E = edges (connections).

Before coding, identify:
1. Directed or undirected?
2. Weighted or unweighted?
3. Connected or possibly disconnected?
4. Vertices numbered from 0 or 1?
5. Can self-loops or parallel edges occur?
6. Is the task reachability, shortest path, ordering, connectivity, or minimum total cost?

## 2. Graph types and terminology

| Term | Meaning |
|---|---|
| Directed edge | u → v; direction matters |
| Undirected edge | u — v; both directions |
| Degree | Number of incident edges in an undirected graph |
| In-degree / out-degree | Incoming / outgoing edge count |
| Path | Sequence of connected vertices |
| Cycle | Path that returns to its start |
| Component | Maximal connected part of an undirected graph |
| DAG | Directed acyclic graph |
| Bridge | Edge whose removal increases component count |
| Articulation point | Vertex whose removal increases component count |
| SCC | Maximal set where every vertex can reach every other |
| Spanning tree | A tree containing every vertex |
| MST | Minimum-total-weight spanning tree |

A tree is a connected, undirected, acyclic graph. A tree with V vertices has V - 1 edges.

## 3. Graph representation in C#

### Adjacency list — default choice for sparse graphs

~~~csharp
int n = 5;
var graph = new List<int>[n];

for (int i = 0; i < n; i++)
    graph[i] = new List<int>();

foreach (int[] edge in edges)
{
    int u = edge[0], v = edge[1];
    graph[u].Add(v);
    graph[v].Add(u); // undirected only
}
~~~

For a directed graph, add only u → v. For weighted graphs, use List<(int to, int weight)>[].

### Other representations

| Representation | Space | Best use |
|---|---:|---|
| Adjacency list | O(V + E) | Sparse graphs, traversal |
| Adjacency matrix | O(V²) | Dense graphs, O(1) edge lookup |
| Edge list | O(E) | Kruskal, Bellman-Ford |
| Implicit grid | O(RC) state | Grid BFS/DFS without building edges |

## 4. Algorithm selection — memorize this table

| Problem clue | First algorithm to consider |
|---|---|
| Visit all reachable vertices | BFS / DFS |
| Count connected components | BFS / DFS / DSU |
| Minimum number of edges, unweighted | BFS |
| Multiple sources, nearest source | Multi-source BFS |
| Edge costs only 0 or 1 | 0-1 BFS |
| Non-negative weighted shortest path | Dijkstra |
| Negative edge weights | Bellman-Ford |
| Shortest paths in a DAG | Topological relaxation |
| All-pairs shortest paths, small V | Floyd-Warshall |
| Prerequisites / dependency order | Topological sort |
| Directed cycle | DFS colors / Kahn |
| Undirected cycle | DFS with parent edge / DSU |
| Two-coloring | Bipartite BFS / DFS |
| Repeated undirected connectivity | DSU |
| Minimum total cost to connect all vertices | Prim / Kruskal |
| Bridges / articulation points | Tarjan low-link |
| Strongly connected components | Kosaraju / Tarjan |
| Path with resource/history in state | BFS on expanded state |
| Minimum-height tree roots | Repeated leaf trimming |
| Variable ratios / division queries | Weighted graph + DFS/BFS |
| Directed tree with one extra edge | Two-parent detection + DSU |
| Visit every vertex in any order | Multi-source BFS + bitmask |
| Small all-pairs shortest paths | Floyd-Warshall |
| Minimum semesters / parallel courses | Level-order Kahn BFS |
| Remove stones sharing a row or column | DSU over row/column IDs |
| Chain reaction / reachability from each node | Directed graph + DFS/BFS |
| Minimum starting vertices in a DAG | In-degree-zero vertices |

Do not choose an algorithm from the word “shortest” alone. Inspect edge weights and state.

## 5. BFS — unweighted shortest path

BFS uses a FIFO Queue. Mark a vertex visited when enqueuing it, not when dequeuing it.

~~~csharp
int[] BfsDistance(List<int>[] graph, int source)
{
    int n = graph.Length;
    int[] distance = new int[n];
    Array.Fill(distance, -1);

    var queue = new Queue<int>();
    distance[source] = 0;
    queue.Enqueue(source);

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();

        foreach (int next in graph[node])
        {
            if (distance[next] != -1) continue;

            distance[next] = distance[node] + 1;
            queue.Enqueue(next);
        }
    }

    return distance;
}
~~~

Why it works: vertices are removed from the queue in non-decreasing distance order. The first discovery of a vertex gives its minimum edge-count distance.

## 6. DFS — reachability and components

DFS uses recursion or an explicit stack. For a disconnected graph, start a traversal from every unvisited vertex.

~~~csharp
void Dfs(int node, List<int>[] graph, bool[] visited)
{
    visited[node] = true;

    foreach (int next in graph[node])
    {
        if (!visited[next])
            Dfs(next, graph, visited);
    }
}
~~~

A long chain can cause recursion depth O(V). Use iterative DFS if the input may be extremely deep.

## 7. Cycle detection

- Undirected graph: ignore the exact parent edge; a visited non-parent neighbor proves a cycle.
- Directed graph: use states 0 = unvisited, 1 = active recursion path, 2 = completed. An edge to state 1 proves a cycle.
- Directed dependency graph: Kahn's algorithm detects a cycle if fewer than V vertices are processed.
- Undirected graph with DSU: an edge whose endpoints are already in the same component closes a cycle.

For multigraphs, use edge IDs rather than only parent vertex IDs.

## 8. Topological sorting

A topological order exists only for a DAG. In Kahn's algorithm, enqueue all vertices with in-degree zero. Remove one, append it, and reduce the in-degree of its outgoing neighbors. If the output contains fewer than V vertices, a cycle exists.

For prerequisites [course, prerequisite], the edge is prerequisite → course.

## 9. Shortest-path algorithm choice

| Algorithm | Valid input | Time |
|---|---|---:|
| BFS | Equal edge costs / unweighted | O(V + E) |
| 0-1 BFS | Weights 0 or 1 | O(V + E) |
| Dijkstra | Non-negative weights | O((V + E) log V) |
| Bellman-Ford | Negative weights; detects reachable negative cycles | O(VE) |
| DAG relaxation | DAG; negative weights allowed | O(V + E) |
| Floyd-Warshall | All pairs; small V | O(V³) |

Dijkstra is not valid with negative edges. Guard unreachable distances before adding weights. Use long when path totals may exceed int.

## 10. DSU and MST

DSU supports Find and Union for undirected connectivity. Use path compression and union by size/rank.

- Kruskal: sort edges by weight; add an edge only when Union succeeds.
- Prim: grow one tree by repeatedly selecting the cheapest edge crossing to an unvisited vertex.
- MST minimizes total selected edge weight.
- A shortest-path tree minimizes distance from one source. These are different objectives.
- Negative edge weights are allowed in MST algorithms.

## 11. Grid as an implicit graph

Each valid cell is a vertex. Legal moves are edges. You usually do not need to build an adjacency list.

~~~csharp
int[] dr = { -1, 1, 0, 0 };
int[] dc = { 0, 0, -1, 1 };

for (int d = 0; d < 4; d++)
{
    int nr = r + dr[d];
    int nc = c + dc[d];

    if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
        continue;

    // Check blocked / visited / state constraints.
}
~~~

If future choices depend on keys, fuel, remaining eliminations or previous edge color, the BFS state must include that information. Position alone is not enough.

## 12. C# runtime and syntax

Common namespaces:

~~~csharp
using System;
using System.Collections.Generic;
using System.Linq;
~~~

Important APIs:
- Queue: Enqueue, Dequeue, Count.
- Stack: Push, Pop, Count.
- HashSet: Add returns false if already present.
- Dictionary: TryGetValue.
- PriorityQueue: min-priority queue.
- LinkedList<T>: AddFirst / AddLast can implement a deque.
- Array.Fill: initialize distance arrays.

The built-in PriorityQueue generic collection is available in .NET 6+. Confirm the assessment runtime. If the judge uses an older runtime, use a custom heap or another permitted implementation.

## 13. Complexity reference

| Operation | Time | Extra space |
|---|---:|---:|
| Build adjacency list | O(V + E) | O(V + E) |
| BFS / DFS | O(V + E) | O(V) |
| Topological sort | O(V + E) | O(V) |
| Dijkstra with heap | O((V + E) log V) | O(V + E) |
| Bellman-Ford | O(VE) | O(V) |
| Floyd-Warshall | O(V³) | O(V²) |
| DSU operations | O(α(V)) amortized | O(V) |
| Kruskal | O(E log E) | O(V + E) |
| Grid BFS / DFS | O(RC) | O(RC) |

## 14. Common mistakes

1. Adding reverse edges to a directed graph.
2. Forgetting reverse edges in an undirected graph.
3. Starting only from vertex 0 when the graph may be disconnected.
4. Marking visited too late.
5. Using BFS for arbitrary weighted shortest paths.
6. Using Dijkstra with negative weights.
7. Confusing MST with a shortest-path tree.
8. Forgetting cycle detection in topological sorting.
9. Using DSU for directed reachability.
10. Ignoring recursion depth on a long chain.
11. Treating position as the entire state in a resource-constrained grid.
12. Using int for large path or MST totals.

## 15. Recommended study order

1. Files 01–04: graph basics, representation, BFS and DFS.
2. Files 05–06: cycle detection, bipartite checking and topological sort.
3. Files 07–10: shortest paths, DSU, MST and grid patterns.
4. Solve P0 questions 1–10 without viewing solutions.
5. Solve P1 questions 11–20.
6. Solve P2 questions 21–30.
7. Attempt questions 31–55 after the core patterns are comfortable.
8. Read the advanced patterns file for SCC, articulation points and path reconstruction; then study questions 46–55.

## 16. Seven-day focused plan

- Day 1: representation, BFS, DFS, connected components.
- Day 2: grid traversal, multi-source BFS, shortest unweighted paths.
- Day 3: cycle detection, bipartite graphs, topological sort.
- Day 4: Dijkstra, Bellman-Ford, DAG shortest paths.
- Day 5: DSU, Kruskal, Prim.
- Day 6: Tarjan, SCC, state-space BFS and advanced grid patterns.
- Day 7: timed mock test, review mistakes, redo weak questions.

For every problem, write: graph model → state → invariant → algorithm → base/termination condition → complexity.

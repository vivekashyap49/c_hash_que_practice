# 01 — Graph Fundamentals

## 1. What is a graph?
A graph is a non-linear data structure made of:
- **Vertices (V):** nodes/entities.
- **Edges (E):** connections between vertices.

Represent it as G = (V, E). A graph can model cities and roads, courses and prerequisites, users and friendships, or cells in a grid.

## 2. Types of graphs

| Type | Meaning | Example |
|---|---|---|
| Undirected | Edge works both ways | Friendship |
| Directed | Edge has a direction | Follow relationship |
| Unweighted | Every edge has equal cost | Minimum number of moves |
| Weighted | Edge has a cost/weight | Road distance |
| Connected | Every vertex is reachable from every other | One connected network |
| Disconnected | More than one component | Separate networks |
| Cyclic | Contains a cycle | Dependency loop |
| DAG | Directed acyclic graph | Valid prerequisites |
| Tree | Connected undirected acyclic graph | Hierarchy |
| Bipartite | Vertices can be split into two non-adjacent sets | Two-team assignment |

A graph may contain self-loops or parallel edges unless the problem rules exclude them.

## 3. Important terminology
- **Degree:** number of incident edges in an undirected graph.
- **In-degree:** incoming edges to a vertex in a directed graph.
- **Out-degree:** outgoing edges from a vertex.
- **Path:** sequence of connected vertices.
- **Cycle:** path that returns to its starting vertex.
- **Connected component:** maximal connected part of an undirected graph.
- **Bridge:** edge whose removal increases the number of connected components.
- **Articulation point:** vertex whose removal increases the number of components.
- **Tree:** connected undirected graph with V - 1 edges and no cycle.
- **Spanning tree:** tree containing every vertex of a connected graph.
- **MST:** minimum-total-weight spanning tree.

## 4. V and E
V = number of vertices; E = number of edges.

For an undirected graph, each edge is usually stored twice in an adjacency list: u -> v and v -> u. For a directed graph, store only the given direction.

## 5. How to identify the right algorithm

| Problem clue | Likely algorithm |
|---|---|
| Visit every reachable node | BFS / DFS |
| Fewest edges in an unweighted graph | BFS |
| Connected components | DFS / BFS / DSU |
| Prerequisites or ordering | Topological sort |
| Detect a cycle | DFS colors / DSU / topological sort |
| Two-coloring | Bipartite BFS / DFS |
| Non-negative weighted shortest path | Dijkstra |
| Negative edge weights | Bellman-Ford |
| Connect all vertices at minimum total cost | MST: Prim / Kruskal |
| Repeated connectivity queries | DSU |
| Grid islands / infection spread | Multi-source BFS / DFS |
| 0/1 edge costs | 0-1 BFS |

## 6. Graph vs tree
A tree is a special graph. A tree with V vertices has exactly V - 1 edges and exactly one simple path between every pair of vertices. A general graph can have cycles, disconnected components and multiple paths.

## 7. Complexity basics
- Adjacency list storage: O(V + E).
- Adjacency matrix storage: O(V²).
- BFS / DFS with adjacency list: O(V + E).
- Scanning a full adjacency matrix: O(V²).
- DSU operations: almost O(1) amortized with path compression and union by size.

## 8. Interview habit
Before coding, explicitly identify:
1. Are vertices numbered from 0 or 1?
2. Is the graph directed or undirected?
3. Is it weighted?
4. Can it be disconnected?
5. Are duplicate edges or self-loops possible?
6. Is the task about reachability, shortest path, ordering, connectivity or minimum cost?

## 9. Connectivity in directed graphs

For an undirected graph, connected means every vertex can reach every other vertex.

For a directed graph, distinguish:
- **Strongly connected:** every vertex can reach every other vertex following edge directions.
- **Weakly connected:** the graph becomes connected if edge directions are ignored.

Do not use the undirected connected-component definition for a directed graph without clarifying which notion is intended.

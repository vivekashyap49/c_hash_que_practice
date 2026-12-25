# 09 — Minimum Spanning Tree (MST)

## 1. What is an MST?
For a connected, undirected, weighted graph, a spanning tree connects every vertex with exactly V - 1 edges and minimum possible total edge weight.

If the graph is disconnected, a minimum spanning forest is produced instead.

MST is not the same as a shortest-path tree:
- MST minimizes the total weight of all selected edges.
- Shortest-path tree minimizes distance from one source to each vertex.

## 2. Kruskal's algorithm
1. Sort edges by increasing weight.
2. Initialize DSU with V components.
3. For each edge (u, v, w), add it if Union(u, v) succeeds.
4. Stop after V - 1 successful edges.

Time O(E log E), mostly due to sorting. DSU operations are nearly O(1) amortized.

~~~csharp
public long Kruskal(int n, int[][] edges)
{
    Array.Sort(edges, (a, b) => a[2].CompareTo(b[2]));
    var dsu = new DSU(n);
    long total = 0;
    int used = 0;

    foreach (int[] edge in edges)
    {
        if (!dsu.Union(edge[0], edge[1])) continue;

        total += edge[2];
        used++;
        if (used == n - 1) break;
    }

    return used == n - 1 ? total : -1; // -1 means disconnected
}
~~~

## 3. Prim's algorithm
Grow one tree:
1. Start from any vertex.
2. Add outgoing edges to a min-priority queue.
3. Repeatedly select the cheapest edge reaching an unvisited vertex.
4. Add that vertex and its outgoing edges.
5. Continue until every vertex is included.

For adjacency lists, time is typically O(E log V).

## 4. Prim for a dense complete graph
For problems such as Min Cost to Connect All Points, an O(V²) Prim implementation can avoid storing all O(V²) edges explicitly.

## 5. Which one should you use?

| Kruskal | Prim |
|---|---|
| Edge-list based | Grows from a starting vertex |
| Sorts all edges | Uses a min-priority queue or array |
| DSU is essential | Visited array is essential |
| Often good for sparse edge lists | Often convenient for adjacency lists or dense point graphs |

## 6. Important facts
- A connected graph's MST has V - 1 edges.
- Negative edge weights are allowed in MST algorithms.
- If all edge weights are distinct, the MST is unique.
- Equal weights may allow multiple valid MSTs.
- Self-loops are never useful in an MST.

## 7. Common mistakes
- Using Dijkstra to solve an MST problem.
- Forgetting that MST is for undirected graphs.
- Not checking whether all vertices were connected.
- Counting rejected cycle-forming edges.
- Overflowing the total cost by using int when constraints are large.

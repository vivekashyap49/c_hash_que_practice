# 09 — Minimum Spanning Tree (MST)

## 1. What is an MST?

For a connected, undirected, weighted graph, a spanning tree connects every vertex with exactly V - 1 edges and minimum possible total edge weight.

If the graph is disconnected, no spanning tree exists; a minimum spanning forest contains one MST per connected component.

MST is not the same as a shortest-path tree:
- MST minimizes the total weight of all selected edges.
- Shortest-path tree minimizes distance from one source to each vertex.

## 2. Kruskal's algorithm

1. Sort edges by increasing weight.
2. Initialize DSU with V components.
3. For each edge (u, v, w), add it if Union(u, v) succeeds.
4. Stop after V - 1 successful edges.

~~~csharp
public bool TryKruskal(int n, int[][] edges, out long total)
{
    total = 0;

    if (n == 0)
        return true;

    // Clone the outer array so the caller's edge order is not changed.
    int[][] sorted = (int[][])edges.Clone();
    Array.Sort(sorted, (a, b) => a[2].CompareTo(b[2]));

    var dsu = new DSU(n);
    int used = 0;

    foreach (int[] edge in sorted)
    {
        if (!dsu.Union(edge[0], edge[1]))
            continue;

        total += edge[2];
        used++;

        if (used == n - 1)
            break;
    }

    return used == n - 1;
}
~~~

**Complexity:** O(E log E) time, O(V + E) space including sorted edge references and DSU.

The bool return indicates whether a spanning tree was found. Do not use -1 as a disconnected sentinel when negative edge weights are allowed; a valid MST can have total weight -1.

## 3. Prim's algorithm — adjacency-list implementation

Grow one tree:
1. Start from any vertex.
2. Add its outgoing edges to a min-priority queue.
3. Repeatedly select the cheapest edge reaching an unvisited vertex.
4. Add that vertex and its outgoing edges.
5. Continue until all vertices are included.

~~~csharp
public long? PrimMst(
    int n, List<(int to, int weight)>[] graph)
{
    if (n == 0)
        return 0;

    bool[] used = new bool[n];
    var pq = new PriorityQueue<(int node, int weight), int>();

    pq.Enqueue((0, 0), 0);

    long total = 0;
    int included = 0;

    while (pq.TryDequeue(out var item, out int priority))
    {
        int node = item.node;
        int weight = item.weight;

        if (used[node])
            continue;

        used[node] = true;
        included++;
        total += weight;

        foreach (var edge in graph[node])
        {
            if (!used[edge.to])
                pq.Enqueue((edge.to, edge.weight), edge.weight);
        }
    }

    return included == n ? total : null;
}
~~~

**Complexity:** O((V + E) log E) with duplicate candidate edges in the heap; commonly stated O(E log V) for a binary heap. Space O(V + E). The nullable result is null when the graph is disconnected. Negative edge weights are allowed.

## 4. Prim for a dense complete graph

For problems such as Min Cost to Connect All Points, an O(V²) Prim implementation can avoid storing all O(V²) edges explicitly. The solution for LeetCode #1584 is in the P2 solution file.

## 5. Which one should you use?

| Kruskal | Prim |
|---|---|
| Edge-list based | Grows from a starting vertex |
| Sorts all edges | Uses a min-priority queue or array |
| DSU is essential | Visited array is essential |
| Often good for sparse edge lists | Convenient for adjacency lists or dense point graphs |

## 6. Important facts

- A connected graph's MST has V - 1 edges.
- Negative edge weights are allowed in MST algorithms.
- If all edge weights are distinct, the MST is unique.
- Equal weights may allow multiple valid MSTs.
- Self-loops are never useful in an MST.
- A disconnected graph has no single spanning tree.

## 7. Common mistakes

- Using Dijkstra to solve an MST problem.
- Forgetting that MST is for undirected graphs.
- Not checking whether all vertices were connected.
- Counting rejected cycle-forming edges.
- Overflowing the total cost by using int when constraints are large.
- Returning -1 as a disconnected sentinel when negative MST totals are valid.

# 07 — Shortest Path Algorithms

Choose the algorithm from the edge weights and graph structure. “Shortest” means minimum total weight, not necessarily the fewest edges.

## 1. Unweighted graph — BFS
Each edge has equal cost. BFS finds minimum edge count in O(V + E).

## 2. Non-negative weighted graph — Dijkstra
Use a min-priority queue ordered by current distance. Relax an edge (u, v, w) when dist[u] + w < dist[v].

~~~csharp
public long[] Dijkstra(List<(int to, int weight)>[] graph, int source)
{
    int n = graph.Length;
    var dist = new long[n];
    Array.Fill(dist, long.MaxValue);
    dist[source] = 0;

    var pq = new PriorityQueue<int, long>();
    pq.Enqueue(source, 0);

    while (pq.TryDequeue(out int node, out long current))
    {
        if (current != dist[node]) continue; // stale entry

        foreach (var edge in graph[node])
        {
            long candidate = current + edge.weight;
            if (candidate >= dist[edge.to]) continue;

            dist[edge.to] = candidate;
            pq.Enqueue(edge.to, candidate);
        }
    }

    return dist;
}
~~~

Time O((V + E) log V) with a binary heap in the usual sparse-graph analysis. Dijkstra is not valid for negative edge weights.

## 3. Negative edge weights — Bellman-Ford
Relax every edge up to V - 1 times. If an edge can still be relaxed on an additional pass, a reachable negative cycle exists.

Time O(VE), space O(V). Use long distances and guard unreachable vertices.

## 4. All-pairs shortest path — Floyd-Warshall
~~~csharp
for (int k = 0; k < n; k++)
for (int i = 0; i < n; i++)
for (int j = 0; j < n; j++)
{
    if (dist[i, k] == INF || dist[k, j] == INF) continue;
    dist[i, j] = Math.Min(dist[i, j], dist[i, k] + dist[k, j]);
}
~~~

Time O(V³), space O(V²). Negative edges are allowed, but a negative cycle makes shortest paths undefined for affected pairs.

## 5. DAG shortest path
A DAG can have negative edge weights. Topologically sort vertices, then relax outgoing edges in topological order. Time O(V + E).

## 6. 0-1 BFS
When each edge weight is either 0 or 1:
- Weight 0: add neighbor to the front of a deque.
- Weight 1: add neighbor to the back.

This runs in O(V + E). In C#, LinkedList<T> can act as a deque for AddFirst/RemoveFirst/AddLast.

## 7. Quick selection table

| Graph property | Algorithm |
|---|---|
| Unweighted | BFS |
| All weights equal | BFS |
| Weights 0 or 1 | 0-1 BFS |
| Non-negative weights | Dijkstra |
| Negative weights | Bellman-Ford |
| DAG, even with negative weights | Topological relaxation |
| All-pairs, small V | Floyd-Warshall |

## 8. Common mistakes
- Using Dijkstra with negative edges.
- Forgetting to ignore stale priority-queue entries.
- Adding two int distances and overflowing.
- Treating unreachable vertices as zero distance.
- Running Bellman-Ford V times instead of V - 1 plus an optional detection pass.
- Forgetting to guard INF before adding distances.

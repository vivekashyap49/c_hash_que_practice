# 20 — Reusable Graph Templates in C#

These are reusable building blocks. Adjust indexing, edge direction and return type to match the actual problem.

## 1. Build an undirected adjacency list
~~~csharp
List<int>[] BuildGraph(int n, int[][] edges)
{
    var graph = new List<int>[n];
    for (int i = 0; i < n; i++)
        graph[i] = new List<int>();

    foreach (int[] edge in edges)
    {
        int u = edge[0], v = edge[1];
        graph[u].Add(v);
        graph[v].Add(u);
    }

    return graph;
}
~~~

## 2. BFS reachability
~~~csharp
bool Reachable(int source, int target, List<int>[] graph)
{
    bool[] visited = new bool[graph.Length];
    var queue = new Queue<int>();

    visited[source] = true;
    queue.Enqueue(source);

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();
        if (node == target) return true;

        foreach (int next in graph[node])
        {
            if (visited[next]) continue;
            visited[next] = true;
            queue.Enqueue(next);
        }
    }

    return false;
}
~~~

## 3. Iterative DFS
~~~csharp
void Dfs(int start, List<int>[] graph, bool[] visited)
{
    var stack = new Stack<int>();
    stack.Push(start);
    visited[start] = true;

    while (stack.Count > 0)
    {
        int node = stack.Pop();

        foreach (int next in graph[node])
        {
            if (visited[next]) continue;
            visited[next] = true;
            stack.Push(next);
        }
    }
}
~~~

## 4. Kahn topological sort
~~~csharp
int[] TopologicalSort(List<int>[] graph)
{
    int n = graph.Length;
    int[] indegree = new int[n];

    for (int u = 0; u < n; u++)
        foreach (int v in graph[u])
            indegree[v]++;

    var queue = new Queue<int>();
    for (int i = 0; i < n; i++)
        if (indegree[i] == 0)
            queue.Enqueue(i);

    var order = new List<int>();

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();
        order.Add(node);

        foreach (int next in graph[node])
        {
            indegree[next]--;
            if (indegree[next] == 0)
                queue.Enqueue(next);
        }
    }

    return order.Count == n ? order.ToArray() : Array.Empty<int>();
}
~~~

## 5. DSU / Union-Find
~~~csharp
public class DSU
{
    private readonly int[] parent;
    private readonly int[] size;

    public int Components { get; private set; }

    public DSU(int n)
    {
        parent = new int[n];
        size = new int[n];
        Components = n;

        for (int i = 0; i < n; i++)
        {
            parent[i] = i;
            size[i] = 1;
        }
    }

    public int Find(int x)
    {
        if (parent[x] != x)
            parent[x] = Find(parent[x]);

        return parent[x];
    }

    public bool Union(int a, int b)
    {
        int ra = Find(a), rb = Find(b);
        if (ra == rb) return false;

        if (size[ra] < size[rb])
            (ra, rb) = (rb, ra);

        parent[rb] = ra;
        size[ra] += size[rb];
        Components--;
        return true;
    }

    public bool Connected(int a, int b) => Find(a) == Find(b);

    public int SizeOf(int x) => size[Find(x)];
}
~~~

## 6. Dijkstra with long distances
~~~csharp
long[] Dijkstra(List<(int to, int weight)>[] graph, int source)
{
    int n = graph.Length;
    long[] dist = new long[n];
    Array.Fill(dist, long.MaxValue);
    dist[source] = 0;

    var pq = new PriorityQueue<int, long>();
    pq.Enqueue(source, 0);

    while (pq.TryDequeue(out int node, out long current))
    {
        if (current != dist[node]) continue;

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
Requires non-negative weights and .NET 6+.

## 7. Bellman-Ford
~~~csharp
long[] BellmanFord(int n, int[][] edges, int source)
{
    const long INF = long.MaxValue / 4;
    long[] dist = new long[n];
    Array.Fill(dist, INF);
    dist[source] = 0;

    for (int i = 0; i < n - 1; i++)
    {
        bool changed = false;

        foreach (int[] edge in edges)
        {
            int u = edge[0], v = edge[1], w = edge[2];
            if (dist[u] == INF) continue;

            long candidate = dist[u] + w;
            if (candidate < dist[v])
            {
                dist[v] = candidate;
                changed = true;
            }
        }

        if (!changed) break;
    }

    return dist;
}
~~~
For negative-cycle detection, make one additional pass and check whether any reachable edge can still be relaxed.

## 8. Kruskal MST
~~~csharp
long Kruskal(int n, int[][] edges)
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

    return used == n - 1 ? total : -1;
}
~~~

## 9. 0-1 BFS
~~~csharp
int[] ZeroOneBfs(List<(int to, int weight)>[] graph, int source)
{
    int n = graph.Length;
    int[] dist = new int[n];
    Array.Fill(dist, int.MaxValue);
    dist[source] = 0;

    var deque = new LinkedList<(int node, int distance)>();
    deque.AddFirst((source, 0));

    while (deque.Count > 0)
    {
        var current = deque.First.Value;
        deque.RemoveFirst();

        int node = current.node;
        if (current.distance != dist[node]) continue;

        foreach (var edge in graph[node])
        {
            int candidate = dist[node] + edge.weight;
            if (candidate >= dist[edge.to]) continue;

            dist[edge.to] = candidate;

            if (edge.weight == 0)
                deque.AddFirst((edge.to, candidate));
            else
                deque.AddLast((edge.to, candidate));
        }
    }

    return dist;
}
~~~
Every edge weight must be 0 or 1.

## 10. Grid neighbors
~~~csharp
int[] dr = { -1, 1, 0, 0 };
int[] dc = { 0, 0, -1, 1 };

for (int d = 0; d < 4; d++)
{
    int nr = r + dr[d], nc = c + dc[d];
    if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
        continue;
    // Process valid neighbor.
}
~~~

## 11. Important C# APIs
- `Queue<T>`: Enqueue, Dequeue, Count.
- `Stack<T>`: Push, Pop, Count.
- `HashSet<T>`: Add returns false if already present.
- `Dictionary<TKey,TValue>`: TryGetValue.
- `PriorityQueue<TElement,TPriority>`: Enqueue, Dequeue, Peek, TryDequeue.
- `Array.Fill`: initialize distance arrays.
- `LinkedList<T>`: AddFirst, AddLast, RemoveFirst for deque behavior.

## 12. Runtime note
The built-in `PriorityQueue<TElement,TPriority>` requires .NET 6+. Confirm the assessment runtime before using it.

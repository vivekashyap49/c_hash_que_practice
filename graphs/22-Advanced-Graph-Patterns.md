# 22 — Advanced Graph Patterns in C#

This supplement fills in important graph interview topics beyond the 45-question roadmap. It is not necessary to master every advanced algorithm before the core BFS/DFS, topological-sort and shortest-path patterns.

## 1. Strongly Connected Components (SCC) — Kosaraju

A strongly connected component is a maximal group of vertices where every vertex can reach every other vertex.

Kosaraju uses two DFS passes:
1. DFS on the original graph; append each node after exploring its outgoing neighbors.
2. Reverse every edge.
3. Process vertices in reverse finishing order on the reversed graph. Each DFS tree is one SCC.

~~~csharp
public int[] FindStrongComponents(
    List<int>[] graph, out int componentCount)
{
    int n = graph.Length;
    var reverse = new List<int>[n];

    for (int i = 0; i < n; i++)
        reverse[i] = new List<int>();

    for (int u = 0; u < n; u++)
        foreach (int v in graph[u])
            reverse[v].Add(u);

    bool[] visited = new bool[n];
    var order = new List<int>();

    void Dfs1(int node)
    {
        visited[node] = true;

        foreach (int next in graph[node])
            if (!visited[next])
                Dfs1(next);

        order.Add(node);
    }

    for (int i = 0; i < n; i++)
        if (!visited[i])
            Dfs1(i);

    int[] component = new int[n];
    Array.Fill(component, -1);
    componentCount = 0;

    void Dfs2(int node, int id)
    {
        component[node] = id;

        foreach (int next in reverse[node])
            if (component[next] == -1)
                Dfs2(next, id);
    }

    for (int i = order.Count - 1; i >= 0; i--)
    {
        int node = order[i];

        if (component[node] != -1)
            continue;

        Dfs2(node, componentCount);
        componentCount++;
    }

    return component;
}
~~~

**Complexity:** O(V + E) time, O(V + E) space. Recursive depth may reach O(V); use iterative DFS if input depth is extreme.

## 2. Articulation Points — Tarjan low-link

An articulation point is a vertex whose removal increases the number of connected components.

For a DFS tree:
- For a non-root vertex u, u is an articulation point if some DFS child v has low[v] >= discovery[u].
- For a DFS root, it is an articulation point only if it has more than one DFS-tree child.
- Use parent edge IDs so parallel edges are handled correctly.

~~~csharp
public IList<int> FindArticulationPoints(int n, int[][] edges)
{
    var graph = new List<(int to, int edgeId)>[n];

    for (int i = 0; i < n; i++)
        graph[i] = new List<(int to, int edgeId)>();

    for (int id = 0; id < edges.Length; id++)
    {
        int u = edges[id][0], v = edges[id][1];
        graph[u].Add((v, id));
        graph[v].Add((u, id));
    }

    int[] discovery = new int[n];
    int[] low = new int[n];
    Array.Fill(discovery, -1);

    bool[] isArticulation = new bool[n];
    int timer = 0;

    void Dfs(int node, int parentEdge)
    {
        discovery[node] = low[node] = timer++;
        int childCount = 0;

        foreach (var edge in graph[node])
        {
            int next = edge.to;
            if (edge.edgeId == parentEdge)
                continue;

            if (discovery[next] == -1)
            {
                childCount++;
                Dfs(next, edge.edgeId);

                low[node] = Math.Min(low[node], low[next]);

                if (parentEdge != -1 &&
                    low[next] >= discovery[node])
                    isArticulation[node] = true;
            }
            else
            {
                low[node] = Math.Min(low[node], discovery[next]);
            }
        }

        if (parentEdge == -1 && childCount > 1)
            isArticulation[node] = true;
    }

    for (int i = 0; i < n; i++)
        if (discovery[i] == -1)
            Dfs(i, -1);

    var answer = new List<int>();

    for (int i = 0; i < n; i++)
        if (isArticulation[i])
            answer.Add(i);

    return answer;
}
~~~

**Complexity:** O(V + E) time, O(V + E) space.

## 3. Bridges — the key low-link condition

For a DFS tree edge u-v, it is a bridge when low[v] > discovery[u]. If low[v] equals discovery[u], the subtree can reach u through a back edge, so u-v is not a bridge.

The full bridge implementation is in the P2 solution for Critical Connections (#1192). Articulation points use >= for non-root vertices; bridges use >.

## 4. DAG shortest path — negative edges are allowed

For a DAG, topologically sort vertices, then relax edges in that order. Unlike Dijkstra, this works with negative edge weights because a node is processed only after all its predecessors.

~~~csharp
public long[] DagShortestPaths(
    List<(int to, int weight)>[] graph, int source)
{
    int n = graph.Length;
    int[] indegree = new int[n];

    for (int u = 0; u < n; u++)
        foreach (var edge in graph[u])
            indegree[edge.to]++;

    var queue = new Queue<int>();

    for (int i = 0; i < n; i++)
        if (indegree[i] == 0)
            queue.Enqueue(i);

    var order = new List<int>();

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();
        order.Add(node);

        foreach (var edge in graph[node])
        {
            indegree[edge.to]--;
            if (indegree[edge.to] == 0)
                queue.Enqueue(edge.to);
        }
    }

    if (order.Count != n)
        return Array.Empty<long>(); // input was not a DAG

    const long INF = long.MaxValue / 4;
    long[] dist = new long[n];
    Array.Fill(dist, INF);
    dist[source] = 0;

    foreach (int node in order)
    {
        if (dist[node] == INF)
            continue;

        foreach (var edge in graph[node])
        {
            long candidate = dist[node] + edge.weight;

            if (candidate < dist[edge.to])
                dist[edge.to] = candidate;
        }
    }

    return dist;
}
~~~

**Complexity:** O(V + E) time, O(V) extra space beyond the graph.

## 5. Bellman-Ford with reachable negative-cycle detection

Use directed edge triples [from, to, weight]. The method returns true if a negative cycle is reachable from source. If it returns true, the distance array is not a final shortest-path answer.

~~~csharp
public bool HasReachableNegativeCycle(
    int n, int[][] edges, int source, out long[] dist)
{
    const long INF = long.MaxValue / 4;
    dist = new long[n];
    Array.Fill(dist, INF);
    dist[source] = 0;

    for (int step = 0; step < n - 1; step++)
    {
        bool changed = false;

        foreach (int[] edge in edges)
        {
            int from = edge[0], to = edge[1], weight = edge[2];

            if (dist[from] == INF)
                continue;

            long candidate = dist[from] + weight;

            if (candidate >= dist[to])
                continue;

            dist[to] = candidate;
            changed = true;
        }

        if (!changed)
            break;
    }

    foreach (int[] edge in edges)
    {
        int from = edge[0], to = edge[1], weight = edge[2];

        if (dist[from] == INF)
            continue;

        if (dist[from] + weight < dist[to])
            return true;
    }

    return false;
}
~~~

**Complexity:** O(VE) time, O(V) distance space.

## 6. Floyd-Warshall — complete initialization

This version assumes a directed edge list. For an undirected graph, initialize both dist[u,v] and dist[v,u]. After the algorithm, a negative diagonal entry indicates a negative cycle.

~~~csharp
public long[,] FloydWarshall(int n, int[][] edges)
{
    const long INF = long.MaxValue / 4;
    var dist = new long[n, n];

    for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
        dist[i, j] = i == j ? 0 : INF;

    foreach (int[] edge in edges)
    {
        int u = edge[0], v = edge[1], weight = edge[2];
        dist[u, v] = Math.Min(dist[u, v], weight);
    }

    for (int k = 0; k < n; k++)
    for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
    {
        if (dist[i, k] == INF || dist[k, j] == INF)
            continue;

        long candidate = dist[i, k] + dist[k, j];

        if (candidate < dist[i, j])
            dist[i, j] = candidate;
    }

    return dist;
}
~~~

**Complexity:** O(V³) time, O(V²) space.

## 7. Reconstruct a shortest path after Dijkstra

Store parent[next] = node whenever a shorter distance is found. After Dijkstra, walk backward from target to source and reverse the collected list. Return an empty list if target is unreachable.

~~~csharp
public IList<int> DijkstraPath(
    List<(int to, int weight)>[] graph, int source, int target)
{
    int n = graph.Length;
    const long INF = long.MaxValue / 4;

    long[] dist = new long[n];
    int[] parent = new int[n];

    Array.Fill(dist, INF);
    Array.Fill(parent, -1);

    var pq = new PriorityQueue<int, long>();
    dist[source] = 0;
    pq.Enqueue(source, 0);

    while (pq.TryDequeue(out int node, out long current))
    {
        if (current != dist[node])
            continue;

        if (node == target)
            break;

        foreach (var edge in graph[node])
        {
            long candidate = current + edge.weight;

            if (candidate >= dist[edge.to])
                continue;

            dist[edge.to] = candidate;
            parent[edge.to] = node;
            pq.Enqueue(edge.to, candidate);
        }
    }

    if (dist[target] == INF)
        return new List<int>();

    var path = new List<int>();

    for (int node = target; node != -1; node = parent[node])
        path.Add(node);

    path.Reverse();
    return path;
}
~~~

**Complexity:** O((V + E) log V) time, O(V + E) space. This requires non-negative edge weights.


## 8. Bidirectional BFS

For an undirected, unweighted graph with a known source and target, BFS can expand from both ends. Expand the smaller current frontier and stop when the searches meet. For a directed graph, the target-side search must use the reversed graph.

~~~csharp
public int BidirectionalBfs(
    List<int>[] graph, int source, int target)
{
    if (source == target)
        return 0;

    int n = graph.Length;
    int[] fromSource = new int[n];
    int[] fromTarget = new int[n];

    Array.Fill(fromSource, -1);
    Array.Fill(fromTarget, -1);

    var left = new HashSet<int> { source };
    var right = new HashSet<int> { target };

    fromSource[source] = 0;
    fromTarget[target] = 0;

    while (left.Count > 0 && right.Count > 0)
    {
        // Expand the smaller frontier.
        if (left.Count > right.Count)
        {
            var tempFrontier = left;
            left = right;
            right = tempFrontier;

            var tempDistance = fromSource;
            fromSource = fromTarget;
            fromTarget = tempDistance;
        }

        var nextFrontier = new HashSet<int>();

        foreach (int node in left)
        {
            if (fromTarget[node] != -1)
                return fromSource[node] + fromTarget[node];

            foreach (int next in graph[node])
            {
                if (fromSource[next] != -1)
                    continue;

                fromSource[next] = fromSource[node] + 1;

                if (fromTarget[next] != -1)
                    return fromSource[next] + fromTarget[next];

                nextFrontier.Add(next);
            }
        }

        left = nextFrontier;
    }

    return -1;
}
~~~

**Complexity:** O(V + E) worst-case time and O(V) extra space. It often explores fewer vertices in a large, branching graph, but it is not guaranteed to improve the worst case.


## 9. Directed Eulerian path — Hierholzer's algorithm

An Eulerian path uses every directed edge exactly once. Degree conditions:
- Either every vertex has equal in-degree and out-degree (Eulerian circuit).
- Or exactly one vertex has out-degree = in-degree + 1 (start), and one has in-degree = out-degree + 1 (end).
- Every other vertex must balance.
- The final route must contain E + 1 vertices; this catches disconnected edge components.

~~~csharp
public IList<int> DirectedEulerianPath(int n, int[][] edges)
{
    var graph = new List<int>[n];

    for (int i = 0; i < n; i++)
        graph[i] = new List<int>();

    int[] indegree = new int[n];
    int[] outdegree = new int[n];

    foreach (int[] edge in edges)
    {
        int u = edge[0], v = edge[1];
        graph[u].Add(v);
        outdegree[u]++;
        indegree[v]++;
    }

    int start = -1;
    int startCount = 0, endCount = 0;

    for (int i = 0; i < n; i++)
    {
        int difference = outdegree[i] - indegree[i];

        if (difference == 1)
        {
            start = i;
            startCount++;
        }
        else if (difference == -1)
        {
            endCount++;
        }
        else if (difference != 0)
        {
            return new List<int>();
        }
    }

    bool isCircuit = startCount == 0 && endCount == 0;
    bool isPath = startCount == 1 && endCount == 1;

    if (!isCircuit && !isPath)
        return new List<int>();

    if (start == -1)
    {
        for (int i = 0; i < n; i++)
        {
            if (outdegree[i] > 0)
            {
                start = i;
                break;
            }
        }
    }

    if (start == -1)
        return new List<int>(); // No edges.

    // Descending sort + remove-last consumes the smallest neighbor first.
    for (int i = 0; i < n; i++)
        graph[i].Sort((a, b) => b.CompareTo(a));

    var stack = new Stack<int>();
    var route = new List<int>();
    stack.Push(start);

    while (stack.Count > 0)
    {
        int node = stack.Peek();

        if (graph[node].Count > 0)
        {
            int last = graph[node].Count - 1;
            int next = graph[node][last];
            graph[node].RemoveAt(last);
            stack.Push(next);
        }
        else
        {
            route.Add(stack.Pop());
        }
    }

    route.Reverse();

    return route.Count == edges.Length + 1
        ? route
        : new List<int>();
}
~~~

**Complexity:** O(E log E) time due to adjacency sorting, O(V + E) space. This returns any valid Eulerian route; sorting neighbors descending makes the consumed order lexicographically small, but additional problem-specific rules may still be needed for a globally lexicographically smallest itinerary.

LeetCode Reconstruct Itinerary (#332) is a lexicographically constrained version; its solution is in the additional P3 file.


## 10. When to study these topics

Priority for placement preparation:
1. Must master: representation, BFS, DFS, components, grids.
2. Strongly recommended: cycle detection, bipartite, topological sort, Dijkstra.
3. Next: DSU, MST, Bellman-Ford, 0-1 BFS.
4. Advanced: bridges, articulation points, SCC, Eulerian path, state-space BFS.

Do not spend most of your preparation time on Tarjan/SCC before you can implement BFS, DFS and topological sorting confidently.

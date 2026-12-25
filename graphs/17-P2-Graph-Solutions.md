# 17 — P2 Graph Solutions in C# (Questions 21–30)

These solutions combine shortest paths, DSU, MST and low-link graph algorithms. Use the reusable DSU class in [20 — Graph Templates](20-Graph-Templates.md) for questions 23–26.

## 21. Cheapest Flights Within K Stops — #787
**Pattern:** Bellman-Ford with exactly one extra edge relaxation per round. A flight path with at most K stops uses at most K + 1 edges. Use a snapshot so one round cannot accidentally use multiple new edges.
~~~csharp
public int FindCheapestPrice(int n, int[][] flights,
    int src, int dst, int k)
{
    const int INF = int.MaxValue / 4;
    int[] dist = new int[n];
    Array.Fill(dist, INF);
    dist[src] = 0;

    for (int step = 0; step <= k; step++)
    {
        int[] next = (int[])dist.Clone();

        foreach (int[] flight in flights)
        {
            int from = flight[0], to = flight[1], price = flight[2];

            if (dist[from] == INF) continue;

            next[to] = Math.Min(next[to], dist[from] + price);
        }

        dist = next;
    }

    return dist[dst] == INF ? -1 : dist[dst];
}
~~~
Time O((K + 1)E), space O(V).

## 22. Min Cost to Connect All Points — #1584
**Pattern:** Prim's algorithm on the implicit complete graph. Avoid materializing all O(n²) edges.
~~~csharp
public int MinCostConnectPoints(int[][] points)
{
    int n = points.Length;
    if (n <= 1) return 0;

    long[] best = new long[n];
    Array.Fill(best, long.MaxValue);
    bool[] used = new bool[n];
    best[0] = 0;

    long total = 0;

    for (int step = 0; step < n; step++)
    {
        int node = -1;

        for (int i = 0; i < n; i++)
            if (!used[i] && (node == -1 || best[i] < best[node]))
                node = i;

        used[node] = true;
        total += best[node];

        for (int next = 0; next < n; next++)
        {
            if (used[next]) continue;

            long cost =
                Math.Abs((long)points[node][0] - points[next][0]) +
                Math.Abs((long)points[node][1] - points[next][1]);

            best[next] = Math.Min(best[next], cost);
        }
    }

    return (int)total;
}
~~~
Time O(n²), extra space O(n). Manhattan distance is used.

## 23. Redundant Connection — #684
**Pattern:** DSU. The first edge whose endpoints are already connected closes a cycle.
~~~csharp
public int[] FindRedundantConnection(int[][] edges)
{
    var dsu = new DSU(edges.Length + 1);

    foreach (int[] edge in edges)
    {
        if (!dsu.Union(edge[0], edge[1]))
            return edge;
    }

    return Array.Empty<int>();
}
~~~
Time O(E α(V)), space O(V). Use the DSU implementation from the graph templates.

## 24. Number of Operations to Make Network Connected — #1319
**Pattern:** DSU component count. At least n - 1 cables are needed; if enough cables exist, answer is components - 1.
~~~csharp
public int MakeConnected(int n, int[][] connections)
{
    if (connections.Length < n - 1)
        return -1;

    var dsu = new DSU(n);

    foreach (int[] edge in connections)
        dsu.Union(edge[0], edge[1]);

    return dsu.Components - 1;
}
~~~
Time O((V + E) α(V)), space O(V).

## 25. Satisfiability of Equality Equations — #990
**Pattern:** process all equality constraints first, then check inequalities.
~~~csharp
public bool EquationsPossible(string[] equations)
{
    var dsu = new DSU(26);

    foreach (string equation in equations)
    {
        if (equation[1] == '=')
        {
            int a = equation[0] - 'a';
            int b = equation[3] - 'a';
            dsu.Union(a, b);
        }
    }

    foreach (string equation in equations)
    {
        if (equation[1] == '!')
        {
            int a = equation[0] - 'a';
            int b = equation[3] - 'a';

            if (dsu.Connected(a, b))
                return false;
        }
    }

    return true;
}
~~~
Time O(n α(26)), space O(1).

## 26. Accounts Merge — #721
**Pattern:** map each email to an account index, union accounts sharing an email, then group emails by DSU root.
~~~csharp
public IList<IList<string>> AccountsMerge(
    IList<IList<string>> accounts)
{
    int n = accounts.Count;
    var dsu = new DSU(n);
    var owner = new Dictionary<string, int>();

    for (int i = 0; i < n; i++)
    {
        for (int j = 1; j < accounts[i].Count; j++)
        {
            string email = accounts[i][j];

            if (owner.TryGetValue(email, out int previous))
                dsu.Union(i, previous);
            else
                owner[email] = i;
        }
    }

    var groups = new Dictionary<int, List<string>>();

    foreach (var pair in owner)
    {
        int root = dsu.Find(pair.Value);

        if (!groups.ContainsKey(root))
            groups[root] = new List<string>();

        groups[root].Add(pair.Key);
    }

    var answer = new List<IList<string>>();

    foreach (var pair in groups)
    {
        pair.Value.Sort(StringComparer.Ordinal);

        var merged = new List<string>
        {
            accounts[pair.Key][0]
        };
        merged.AddRange(pair.Value);
        answer.Add(merged);
    }

    return answer;
}
~~~
Time O(N α(A) + Σ mᵢ log mᵢ), where A is number of accounts and mᵢ is the size of each merged email group. Space O(total emails).

## 27. Critical Connections in a Network — #1192
**Pattern:** Tarjan bridge algorithm. An edge u-v is a bridge when low[v] > discovery[u]. Track parent edge ID so parallel edges are handled correctly.
~~~csharp
public IList<IList<int>> CriticalConnections(
    int n, IList<IList<int>> connections)
{
    var graph = new List<(int to, int edgeId)>[n];
    for (int i = 0; i < n; i++)
        graph[i] = new List<(int to, int edgeId)>();

    for (int id = 0; id < connections.Count; id++)
    {
        int u = connections[id][0];
        int v = connections[id][1];

        graph[u].Add((v, id));
        graph[v].Add((u, id));
    }

    int[] discovery = new int[n];
    int[] low = new int[n];
    Array.Fill(discovery, -1);

    int timer = 0;
    var answer = new List<IList<int>>();

    void Dfs(int node, int parentEdge)
    {
        discovery[node] = low[node] = timer++;

        foreach (var edge in graph[node])
        {
            int next = edge.to;
            if (edge.edgeId == parentEdge) continue;

            if (discovery[next] == -1)
            {
                Dfs(next, edge.edgeId);
                low[node] = Math.Min(low[node], low[next]);

                if (low[next] > discovery[node])
                    answer.Add(new List<int> { node, next });
            }
            else
            {
                low[node] = Math.Min(low[node], discovery[next]);
            }
        }
    }

    for (int i = 0; i < n; i++)
        if (discovery[i] == -1)
            Dfs(i, -1);

    return answer;
}
~~~
Time O(V + E), space O(V + E). For very deep graphs, recursion depth may be a concern.

## 28. Path With Minimum Effort — #1631
**Pattern:** Dijkstra where path cost is the maximum absolute height difference along the path.
~~~csharp
public int MinimumEffortPath(int[][] heights)
{
    int rows = heights.Length, cols = heights[0].Length;
    int[,] best = new int[rows, cols];

    for (int r = 0; r < rows; r++)
    for (int c = 0; c < cols; c++)
        best[r, c] = int.MaxValue;

    var pq = new PriorityQueue<(int r, int c), int>();
    best[0, 0] = 0;
    pq.Enqueue((0, 0), 0);

    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    while (pq.TryDequeue(out var cell, out int effort))
    {
        int r = cell.r, c = cell.c;
        if (effort != best[r, c]) continue;

        if (r == rows - 1 && c == cols - 1)
            return effort;

        for (int d = 0; d < 4; d++)
        {
            int nr = r + dr[d], nc = c + dc[d];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
                continue;

            int edgeCost = Math.Abs(heights[nr][nc] - heights[r][c]);
            int candidate = Math.Max(effort, edgeCost);

            if (candidate >= best[nr, nc]) continue;

            best[nr, nc] = candidate;
            pq.Enqueue((nr, nc), candidate);
        }
    }

    return -1;
}
~~~
Time O(RC log(RC)), space O(RC).

## 29. Path with Maximum Probability — #1514
**Pattern:** max-priority queue. The priority is the best probability found so far.
~~~csharp
public double MaxProbability(int n, int[][] edges,
    double[] succProb, int start, int end)
{
    var graph = new List<(int to, double probability)>[n];
    for (int i = 0; i < n; i++)
        graph[i] = new List<(int to, double probability)>();

    for (int i = 0; i < edges.Length; i++)
    {
        int u = edges[i][0], v = edges[i][1];
        double p = succProb[i];

        graph[u].Add((v, p));
        graph[v].Add((u, p));
    }

    var best = new double[n];
    best[start] = 1.0;

    var pq = new PriorityQueue<int, double>(
        Comparer<double>.Create((a, b) => b.CompareTo(a)));

    pq.Enqueue(start, 1.0);

    while (pq.TryDequeue(out int node, out double probability))
    {
        if (probability < best[node]) continue;
        if (node == end) return probability;

        foreach (var edge in graph[node])
        {
            double candidate = probability * edge.probability;

            if (candidate <= best[edge.to]) continue;

            best[edge.to] = candidate;
            pq.Enqueue(edge.to, candidate);
        }
    }

    return 0.0;
}
~~~
Time O((V + E) log V), space O(V + E).

## 30. Swim in Rising Water — #778
**Pattern:** Dijkstra with minimax path cost. Cost to enter a cell is the maximum elevation seen along the path so far.
~~~csharp
public int SwimInWater(int[][] grid)
{
    int n = grid.Length;
    int[,] best = new int[n, n];

    for (int r = 0; r < n; r++)
    for (int c = 0; c < n; c++)
        best[r, c] = int.MaxValue;

    var pq = new PriorityQueue<(int r, int c), int>();
    best[0, 0] = grid[0][0];
    pq.Enqueue((0, 0), grid[0][0]);

    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    while (pq.TryDequeue(out var cell, out int level))
    {
        int r = cell.r, c = cell.c;
        if (level != best[r, c]) continue;

        if (r == n - 1 && c == n - 1)
            return level;

        for (int d = 0; d < 4; d++)
        {
            int nr = r + dr[d], nc = c + dc[d];
            if (nr < 0 || nr >= n || nc < 0 || nc >= n)
                continue;

            int candidate = Math.Max(level, grid[nr][nc]);
            if (candidate >= best[nr, nc]) continue;

            best[nr, nc] = candidate;
            pq.Enqueue((nr, nc), candidate);
        }
    }

    return -1;
}
~~~
Time O(n² log n), space O(n²).

## P2 checklist
- Bellman-Ford rounds must use a snapshot for the K-stops variant.
- MST is not a shortest-path tree.
- DSU Union should report whether a merge happened.
- Tarjan bridge test is low[child] > discovery[parent].
- Minimax Dijkstra uses max(current cost, edge cost) as the candidate.

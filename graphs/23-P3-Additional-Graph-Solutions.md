# 23 — P3 Additional Graph Solutions in C# (Questions 46–55)

These solutions extend the 45-question graph roadmap. They use the shared **DSU** class in [20 — Graph Templates](20-Graph-Templates.md) where stated. Methods are written for LeetCode-style **Solution** classes unless a class is explicitly shown.

## 46. Minimum Height Trees — #310

**Pattern:** Repeatedly remove all current leaves. The last one or two vertices are the tree's center(s), which minimize the maximum distance to any vertex.

~~~csharp
public IList<int> FindMinHeightTrees(int n, int[][] edges)
{
    if (n == 1)
        return new List<int> { 0 };

    var graph = new List<int>[n];

    for (int i = 0; i < n; i++)
        graph[i] = new List<int>();

    int[] degree = new int[n];

    foreach (int[] edge in edges)
    {
        int u = edge[0];
        int v = edge[1];

        graph[u].Add(v);
        graph[v].Add(u);

        degree[u]++;
        degree[v]++;
    }

    var leaves = new Queue<int>();

    for (int i = 0; i < n; i++)
    {
        if (degree[i] == 1)
            leaves.Enqueue(i);
    }

    int remaining = n;

    while (remaining > 2)
    {
        int layerSize = leaves.Count;
        remaining -= layerSize;

        for (int i = 0; i < layerSize; i++)
        {
            int leaf = leaves.Dequeue();
            degree[leaf] = 0;

            foreach (int next in graph[leaf])
            {
                if (degree[next] == 0)
                    continue;

                degree[next]--;

                if (degree[next] == 1)
                    leaves.Enqueue(next);
            }
        }
    }

    return new List<int>(leaves);
}
~~~

Time O(V + E), space O(V + E). The input is guaranteed to be a tree.

## 47. Evaluate Division — #399

**Pattern:** Build a weighted directed graph. If a / b = 2, add a → b with weight 2 and b → a with weight 1/2. DFS multiplies edge ratios along a path.

~~~csharp
public double[] CalcEquation(
    IList<IList<string>> equations,
    double[] values,
    IList<IList<string>> queries)
{
    var graph =
        new Dictionary<string, List<(string to, double weight)>>();

    void AddEdge(string from, string to, double weight)
    {
        if (!graph.ContainsKey(from))
            graph[from] = new List<(string to, double weight)>();

        graph[from].Add((to, weight));
    }

    for (int i = 0; i < equations.Count; i++)
    {
        string a = equations[i][0];
        string b = equations[i][1];

        AddEdge(a, b, values[i]);
        AddEdge(b, a, 1.0 / values[i]);
    }

    bool Search(
        string node,
        string target,
        HashSet<string> visited,
        out double ratio)
    {
        if (node == target)
        {
            ratio = 1.0;
            return true;
        }

        visited.Add(node);

        foreach (var edge in graph[node])
        {
            if (visited.Contains(edge.to))
                continue;

            if (Search(edge.to, target, visited, out double suffix))
            {
                ratio = edge.weight * suffix;
                return true;
            }
        }

        ratio = -1.0;
        return false;
    }

    double[] answer = new double[queries.Count];

    for (int i = 0; i < queries.Count; i++)
    {
        string start = queries[i][0];
        string end = queries[i][1];

        if (!graph.ContainsKey(start) || !graph.ContainsKey(end))
        {
            answer[i] = -1.0;
            continue;
        }

        var visited = new HashSet<string>();

        answer[i] = Search(start, end, visited, out double ratio)
            ? ratio
            : -1.0;
    }

    return answer;
}
~~~

Time O(Q(V + E)) in the worst case, space O(V + E), where Q is the number of queries. A known variable divided by itself returns 1; an unknown variable returns -1.

## 48. Graph Valid Tree — #261

**Pattern:** An undirected graph is a tree exactly when it has n - 1 edges and no cycle (equivalently, all vertices become connected after successful unions).

~~~csharp
public bool ValidTree(int n, int[][] edges)
{
    if (edges.Length != n - 1)
        return false;

    var dsu = new DSU(n);

    foreach (int[] edge in edges)
    {
        if (!dsu.Union(edge[0], edge[1]))
            return false;
    }

    return dsu.Components == 1;
}
~~~

Time O(E α(V)), space O(V). Uses the shared DSU template.

## 49. Redundant Connection II — #685

**Pattern:** A rooted directed tree with one extra edge has either a node with two parents, a directed cycle, or both. First identify the two-parent candidate; then run DSU while skipping the later incoming edge.

~~~csharp
public int[] FindRedundantDirectedConnection(int[][] edges)
{
    int n = edges.Length;
    int[] parentEdge = new int[n + 1];
    Array.Fill(parentEdge, -1);

    int firstCandidate = -1;
    int secondCandidate = -1;

    for (int i = 0; i < n; i++)
    {
        int child = edges[i][1];

        if (parentEdge[child] != -1)
        {
            firstCandidate = parentEdge[child];
            secondCandidate = i;
        }
        else
        {
            parentEdge[child] = i;
        }
    }

    var dsu = new DSU(n + 1);

    for (int i = 0; i < n; i++)
    {
        if (i == secondCandidate)
            continue;

        int u = edges[i][0];
        int v = edges[i][1];

        if (!dsu.Union(u, v))
        {
            return firstCandidate == -1
                ? edges[i]
                : edges[firstCandidate];
        }
    }

    return edges[secondCandidate];
}
~~~

Time O(N α(N)), space O(N). Uses the shared DSU template. The problem guarantees one extra directed edge.

## 50. Shortest Path Visiting All Nodes — #847

**Pattern:** Multi-source BFS over an expanded state (currentNode, visitedMask). Start from every vertex because the path may begin anywhere.

~~~csharp
public int ShortestPathLength(int[][] graph)
{
    int n = graph.Length;

    if (n <= 1)
        return 0;

    int stateCount = 1 << n;
    int fullMask = stateCount - 1;

    bool[,] visited = new bool[stateCount, n];
    var queue = new Queue<(int node, int mask, int distance)>();

    for (int node = 0; node < n; node++)
    {
        int mask = 1 << node;
        visited[mask, node] = true;
        queue.Enqueue((node, mask, 0));
    }

    while (queue.Count > 0)
    {
        var current = queue.Dequeue();

        if (current.mask == fullMask)
            return current.distance;

        foreach (int next in graph[current.node])
        {
            int nextMask = current.mask | (1 << next);

            if (visited[nextMask, next])
                continue;

            visited[nextMask, next] = true;

            queue.Enqueue((
                next,
                nextMask,
                current.distance + 1));
        }
    }

    return -1;
}
~~~

Time O(2^V × (V + E)), space O(2^V × V). This bitmask BFS is intended for the problem's small vertex limit.

## 51. Detonate the Maximum Bombs — #2101

**Pattern:** Build a directed reachability graph. Bomb i can trigger bomb j when the squared Euclidean distance is at most the square of bomb i's radius. Run DFS/BFS from every bomb.

~~~csharp
public int MaximumDetonation(int[][] bombs)
{
    int n = bombs.Length;
    var graph = new List<int>[n];

    for (int i = 0; i < n; i++)
        graph[i] = new List<int>();

    for (int i = 0; i < n; i++)
    {
        long x1 = bombs[i][0];
        long y1 = bombs[i][1];
        long radius = bombs[i][2];

        for (int j = 0; j < n; j++)
        {
            if (i == j)
                continue;

            long dx = x1 - bombs[j][0];
            long dy = y1 - bombs[j][1];

            if (dx * dx + dy * dy <= radius * radius)
                graph[i].Add(j);
        }
    }

    int answer = 0;

    for (int start = 0; start < n; start++)
    {
        bool[] visited = new bool[n];
        var stack = new Stack<int>();

        stack.Push(start);
        visited[start] = true;

        int count = 0;

        while (stack.Count > 0)
        {
            int node = stack.Pop();
            count++;

            foreach (int next in graph[node])
            {
                if (visited[next])
                    continue;

                visited[next] = true;
                stack.Push(next);
            }
        }

        answer = Math.Max(answer, count);
    }

    return answer;
}
~~~

Time O(N²) to build the graph plus O(N(N + E)) for traversals, space O(N + E). The graph is directed because bomb i's radius may reach j even when j's radius cannot reach i.

## 52. Find the City With the Smallest Number of Neighbors at a Threshold Distance — #1334

**Pattern:** Floyd-Warshall for all-pairs shortest paths. On a tie, choose the city with the greatest index.

~~~csharp
public int FindTheCity(
    int n, int[][] edges, int distanceThreshold)
{
    const long INF = long.MaxValue / 4;
    long[,] dist = new long[n, n];

    for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
        dist[i, j] = i == j ? 0 : INF;

    foreach (int[] edge in edges)
    {
        int u = edge[0];
        int v = edge[1];
        long weight = edge[2];

        dist[u, v] = Math.Min(dist[u, v], weight);
        dist[v, u] = Math.Min(dist[v, u], weight);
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

    int answer = -1;
    int minimumCount = int.MaxValue;

    for (int i = 0; i < n; i++)
    {
        int count = 0;

        for (int j = 0; j < n; j++)
        {
            if (i != j && dist[i, j] <= distanceThreshold)
                count++;
        }

        if (count <= minimumCount)
        {
            minimumCount = count;
            answer = i;
        }
    }

    return answer;
}
~~~

Time O(V³), space O(V²). The <= tie condition deliberately selects the greatest city index.

## 53. Parallel Courses — #1136

**Pattern:** Kahn's topological BFS processed level by level. Each BFS layer represents one semester.

~~~csharp
public int MinimumSemesters(int n, int[][] relations)
{
    var graph = new List<int>[n + 1];

    for (int i = 0; i <= n; i++)
        graph[i] = new List<int>();

    int[] indegree = new int[n + 1];

    foreach (int[] relation in relations)
    {
        int prerequisite = relation[0];
        int course = relation[1];

        graph[prerequisite].Add(course);
        indegree[course]++;
    }

    var queue = new Queue<int>();

    for (int course = 1; course <= n; course++)
    {
        if (indegree[course] == 0)
            queue.Enqueue(course);
    }

    int semesters = 0;
    int completed = 0;

    while (queue.Count > 0)
    {
        int layerSize = queue.Count;
        semesters++;

        for (int i = 0; i < layerSize; i++)
        {
            int course = queue.Dequeue();
            completed++;

            foreach (int next in graph[course])
            {
                indegree[next]--;

                if (indegree[next] == 0)
                    queue.Enqueue(next);
            }
        }
    }

    return completed == n ? semesters : -1;
}
~~~

Time O(V + E), space O(V + E). If fewer than n courses are processed, a prerequisite cycle exists.

## 54. Minimum Number of Vertices to Reach All Nodes — #1557

**Pattern:** In a DAG, every vertex with in-degree zero must be included in the minimum starting set. Every other vertex is reachable from at least one such source.

~~~csharp
public IList<int> FindSmallestSetOfVertices(
    int n, IList<IList<int>> edges)
{
    bool[] hasIncoming = new bool[n];

    foreach (IList<int> edge in edges)
        hasIncoming[edge[1]] = true;

    var answer = new List<int>();

    for (int node = 0; node < n; node++)
    {
        if (!hasIncoming[node])
            answer.Add(node);
    }

    return answer;
}
~~~

Time O(V + E), space O(V). The input is guaranteed to be a DAG.

## 55. Most Stones Removed with Same Row or Column — #947

**Pattern:** Treat each row and each column as graph vertices. Stones connect their row vertex to their column vertex. In each connected component, all but one stone can be removed.

~~~csharp
public int RemoveStones(int[][] stones)
{
    // Problem constraints: row and column coordinates are in [0, 10000].
    const int OFFSET = 10001;

    var dsu = new DSU(20002);
    var used = new HashSet<int>();

    foreach (int[] stone in stones)
    {
        int rowNode = stone[0];
        int columnNode = stone[1] + OFFSET;

        dsu.Union(rowNode, columnNode);

        used.Add(rowNode);
        used.Add(columnNode);
    }

    var roots = new HashSet<int>();

    foreach (int node in used)
        roots.Add(dsu.Find(node));

    return stones.Length - roots.Count;
}
~~~

Time O(N α(N)), space O(N) for the used-node and root sets. Uses the shared DSU template and the problem's coordinate bounds.

## P3 pattern recap

| Question | Problem | Main pattern |
|---:|---|---|
| 46 | Minimum Height Trees | Leaf trimming / tree centers |
| 47 | Evaluate Division | Weighted graph + DFS |
| 48 | Graph Valid Tree | DSU + edge-count condition |
| 49 | Redundant Connection II | Two-parent detection + DSU |
| 50 | Shortest Path Visiting All Nodes | Multi-source BFS + bitmask |
| 51 | Maximum Detonation | Directed reachability |
| 52 | Find the City | Floyd-Warshall |
| 53 | Parallel Courses | Level-order topological BFS |
| 54 | Minimum Vertices to Reach All Nodes | In-degree zero |
| 55 | Most Stones Removed | DSU over row/column nodes |

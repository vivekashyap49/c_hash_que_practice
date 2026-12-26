# 19 — Additional Graph Practice Solutions in C# (Questions 31–45)

These are advanced/stretch solutions. Use the shared DSU helper from [20 — Graph Templates](20-Graph-Templates.md) for DSU-based questions. All methods are intended for LeetCode-style Solution classes unless noted.

## 31. Word Ladder — #127
**Pattern:** BFS over an implicit graph. Two words are adjacent if they differ by one character.
~~~csharp
public int LadderLength(string beginWord, string endWord,
    IList<string> wordList)
{
    var words = new HashSet<string>(wordList);
    if (!words.Contains(endWord)) return 0;
    if (beginWord == endWord) return 1;

    var queue = new Queue<(string word, int steps)>();
    queue.Enqueue((beginWord, 1));
    words.Remove(beginWord);

    while (queue.Count > 0)
    {
        var (word, steps) = queue.Dequeue();
        char[] chars = word.ToCharArray();

        for (int i = 0; i < chars.Length; i++)
        {
            char original = chars[i];

            for (char ch = 'a'; ch <= 'z'; ch++)
            {
                if (ch == original) continue;
                chars[i] = ch;
                string candidate = new string(chars);

                if (candidate == endWord)
                    return steps + 1;

                if (words.Remove(candidate))
                    queue.Enqueue((candidate, steps + 1));
            }

            chars[i] = original;
        }
    }

    return 0;
}
~~~
Time O(N * L * 26 * L) with string construction, where N is word count and L is word length. Space O(N * L).

## 32. Alien Dictionary — #269
**Pattern:** infer directed character constraints from adjacent words, then topologically sort. Return any valid order; empty string means invalid/cyclic.
~~~csharp
public string AlienOrder(string[] words)
{
    var graph = new HashSet<int>[26];
    for (int i = 0; i < 26; i++)
        graph[i] = new HashSet<int>();

    bool[] present = new bool[26];
    int unique = 0;

    foreach (string word in words)
    foreach (char ch in word)
    {
        int id = ch - 'a';
        if (!present[id])
        {
            present[id] = true;
            unique++;
        }
    }

    int[] indegree = new int[26];

    for (int i = 0; i + 1 < words.Length; i++)
    {
        string a = words[i], b = words[i + 1];
        int limit = Math.Min(a.Length, b.Length);
        int j = 0;

        while (j < limit && a[j] == b[j]) j++;

        if (j == limit)
        {
            if (a.Length > b.Length) return "";
            continue;
        }

        int from = a[j] - 'a';
        int to = b[j] - 'a';

        if (graph[from].Add(to))
            indegree[to]++;
    }

    var queue = new Queue<int>();
    for (int i = 0; i < 26; i++)
        if (present[i] && indegree[i] == 0)
            queue.Enqueue(i);

    var result = new System.Text.StringBuilder();

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();
        result.Append((char)('a' + node));

        foreach (int next in graph[node])
        {
            indegree[next]--;
            if (indegree[next] == 0)
                queue.Enqueue(next);
        }
    }

    return result.Length == unique ? result.ToString() : "";
}
~~~
Time O(total characters + 26 + E), space O(26 + E).

## 33. Reconstruct Itinerary — #332
**Pattern:** Hierholzer's algorithm for an Eulerian path. Always take the lexicographically smallest unused destination.
~~~csharp
public IList<string> FindItinerary(IList<IList<string>> tickets)
{
    var graph = new Dictionary<string, PriorityQueue<string, string>>(
        StringComparer.Ordinal);

    foreach (var ticket in tickets)
    {
        string from = ticket[0], to = ticket[1];

        if (!graph.ContainsKey(from))
            graph[from] = new PriorityQueue<string, string>(
                StringComparer.Ordinal);

        graph[from].Enqueue(to, to);
    }

    var route = new List<string>();

    void Visit(string airport)
    {
        if (graph.TryGetValue(airport, out var destinations))
        {
            while (destinations.Count > 0)
                Visit(destinations.Dequeue());
        }

        route.Add(airport);
    }

    Visit("JFK");
    route.Reverse();
    return route;
}
~~~
Time O(E log E), space O(V + E). The input guarantees a valid itinerary.

## 34. Shortest Bridge — #934
**Pattern:** identify one island with DFS, then expand outward using multi-source BFS until reaching the second island.
~~~csharp
public int ShortestBridge(int[][] grid)
{
    int n = grid.Length;
    var queue = new Queue<(int r, int c)>();
    bool found = false;

    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    void MarkFirstIsland(int r, int c)
    {
        var stack = new Stack<(int r, int c)>();
        stack.Push((r, c));
        grid[r][c] = 2;
        queue.Enqueue((r, c));

        while (stack.Count > 0)
        {
            var (x, y) = stack.Pop();

            for (int d = 0; d < 4; d++)
            {
                int nx = x + dr[d], ny = y + dc[d];
                if (nx < 0 || nx >= n || ny < 0 || ny >= n)
                    continue;
                if (grid[nx][ny] != 1) continue;

                grid[nx][ny] = 2;
                stack.Push((nx, ny));
                queue.Enqueue((nx, ny));
            }
        }
    }

    for (int r = 0; r < n && !found; r++)
    for (int c = 0; c < n && !found; c++)
    {
        if (grid[r][c] == 1)
        {
            MarkFirstIsland(r, c);
            found = true;
        }
    }

    int flips = 0;

    while (queue.Count > 0)
    {
        int size = queue.Count;

        for (int i = 0; i < size; i++)
        {
            var (r, c) = queue.Dequeue();

            for (int d = 0; d < 4; d++)
            {
                int nr = r + dr[d], nc = c + dc[d];
                if (nr < 0 || nr >= n || nc < 0 || nc >= n)
                    continue;

                if (grid[nr][nc] == 1)
                    return flips;

                if (grid[nr][nc] == 0)
                {
                    grid[nr][nc] = 2;
                    queue.Enqueue((nr, nc));
                }
            }
        }

        flips++;
    }

    return -1;
}
~~~
Time O(n²), space O(n²).

## 35. Shortest Path in a Grid with Obstacles Elimination — #1293
**Pattern:** BFS state includes position and remaining eliminations. A state with more remaining eliminations at an equal-or-earlier BFS depth dominates one with fewer.
~~~csharp
public int ShortestPath(int[][] grid, int k)
{
    int rows = grid.Length, cols = grid[0].Length;
    int remainingAtBest = k - grid[0][0];
    if (remainingAtBest < 0) return -1;
    if (rows == 1 && cols == 1) return 0;

    int[,] bestRemaining = new int[rows, cols];
    for (int r = 0; r < rows; r++)
    for (int c = 0; c < cols; c++)
        bestRemaining[r, c] = -1;

    bestRemaining[0, 0] = remainingAtBest;

    var queue = new Queue<(int r, int c, int left, int steps)>();
    queue.Enqueue((0, 0, remainingAtBest, 0));

    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    while (queue.Count > 0)
    {
        var (r, c, left, steps) = queue.Dequeue();

        for (int d = 0; d < 4; d++)
        {
            int nr = r + dr[d], nc = c + dc[d];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
                continue;

            int nextLeft = left - grid[nr][nc];
            if (nextLeft < 0 || nextLeft <= bestRemaining[nr, nc])
                continue;

            if (nr == rows - 1 && nc == cols - 1)
                return steps + 1;

            bestRemaining[nr, nc] = nextLeft;
            queue.Enqueue((nr, nc, nextLeft, steps + 1));
        }
    }

    return -1;
}
~~~
Time O(R * C * K) in the worst case, space O(R * C * K) for the state queue. The dominance array can reduce repeated states.

## 36. Shortest Path with Alternating Colors — #1129
**Pattern:** BFS state = (node, color of previous edge). Start with no previous color.
~~~csharp
public int[] ShortestAlternatingPaths(int n,
    int[][] redEdges, int[][] blueEdges)
{
    var graph = new List<int>[2][];
    graph[0] = new List<int>[n];
    graph[1] = new List<int>[n];

    for (int i = 0; i < n; i++)
    {
        graph[0][i] = new List<int>();
        graph[1][i] = new List<int>();
    }

    foreach (int[] edge in redEdges)
        graph[0][edge[0]].Add(edge[1]);

    foreach (int[] edge in blueEdges)
        graph[1][edge[0]].Add(edge[1]);

    int[] answer = new int[n];
    Array.Fill(answer, -1);
    bool[,] visited = new bool[n, 2];

    var queue = new Queue<(int node, int lastColor, int distance)>();
    queue.Enqueue((0, -1, 0));
    answer[0] = 0;

    while (queue.Count > 0)
    {
        var (node, lastColor, distance) = queue.Dequeue();

        for (int color = 0; color < 2; color++)
        {
            if (color == lastColor) continue;

            foreach (int next in graph[color][node])
            {
                if (visited[next, color]) continue;

                visited[next, color] = true;
                if (answer[next] == -1)
                    answer[next] = distance + 1;

                queue.Enqueue((next, color, distance + 1));
            }
        }
    }

    return answer;
}
~~~
Time O(V + E), space O(V + E).

## 37. Reorder Routes to Make All Paths Lead to City Zero — #1466
**Pattern:** traverse from city 0. Store original-direction edges with cost 1 and reverse traversal edges with cost 0.
~~~csharp
public int MinReorder(int n, int[][] connections)
{
    var graph = new List<(int to, int cost)>[n];
    for (int i = 0; i < n; i++)
        graph[i] = new List<(int to, int cost)>();

    foreach (int[] edge in connections)
    {
        int from = edge[0], to = edge[1];
        graph[from].Add((to, 1));
        graph[to].Add((from, 0));
    }

    bool[] visited = new bool[n];
    var queue = new Queue<int>();
    queue.Enqueue(0);
    visited[0] = true;

    int changes = 0;

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();

        foreach (var edge in graph[node])
        {
            if (visited[edge.to]) continue;

            visited[edge.to] = true;
            changes += edge.cost;
            queue.Enqueue(edge.to);
        }
    }

    return changes;
}
~~~
Time O(V + E), space O(V + E).

## 38. Minimize Malware Spread — #924
**Pattern:** DSU components. Removing an infected node saves its component only if it is the sole initially infected node in that component.
~~~csharp
public int MinMalwareSpread(int[][] graph, int[] initial)
{
    int n = graph.Length;
    var dsu = new DSU(n);

    for (int i = 0; i < n; i++)
    for (int j = i + 1; j < n; j++)
        if (graph[i][j] == 1)
            dsu.Union(i, j);

    var infectedCount = new Dictionary<int, int>();

    foreach (int node in initial)
    {
        int root = dsu.Find(node);
        infectedCount[root] =
            infectedCount.TryGetValue(root, out int old) ? old + 1 : 1;
    }

    Array.Sort(initial);
    int answer = initial[0];
    int bestSaved = -1;

    foreach (int node in initial)
    {
        int root = dsu.Find(node);

        if (infectedCount[root] != 1) continue;

        int saved = dsu.SizeOf(root);
        if (saved > bestSaved)
        {
            bestSaved = saved;
            answer = node;
        }
    }

    return answer;
}
~~~
Time O(V² α(V) + M log M), where M is the number of initially infected nodes.

## 39. Regions Cut By Slashes — #959
**Pattern:** split each cell into four triangles: top=0, right=1, bottom=2, left=3. Merge triangles according to the cell character and merge neighboring cells.
~~~csharp
public int RegionsBySlashes(string[] grid)
{
    int n = grid.Length;
    var dsu = new DSU(4 * n * n);
    int regions = 4 * n * n;

    int Id(int r, int c, int part) =>
        (r * n + c) * 4 + part;

    void Merge(int a, int b)
    {
        if (dsu.Union(a, b))
            regions--;
    }

    for (int r = 0; r < n; r++)
    for (int c = 0; c < n; c++)
    {
        int top = Id(r, c, 0);
        int right = Id(r, c, 1);
        int bottom = Id(r, c, 2);
        int left = Id(r, c, 3);

        char ch = grid[r][c];

        if (ch == ' ')
        {
            Merge(top, right);
            Merge(right, bottom);
            Merge(bottom, left);
        }
        else if (ch == '/')
        {
            Merge(top, left);
            Merge(right, bottom);
        }
        else // backslash
        {
            Merge(top, right);
            Merge(bottom, left);
        }

        if (c + 1 < n)
            Merge(right, Id(r, c + 1, 3));

        if (r + 1 < n)
            Merge(bottom, Id(r + 1, c, 0));
    }

    return regions;
}
~~~
Time O(n² α(n²)), space O(n²).

## 40. Number of Islands II — #305
**Pattern:** dynamic DSU. A cell becomes active when land is added; union it with active neighbors.
~~~csharp
public IList<int> NumIslands2(int m, int n, int[][] positions)
{
    int total = m * n;
    int[] parent = new int[total];
    int[] size = new int[total];
    Array.Fill(parent, -1);

    int Find(int x)
    {
        if (parent[x] != x)
            parent[x] = Find(parent[x]);
        return parent[x];
    }

    bool Union(int a, int b)
    {
        int ra = Find(a), rb = Find(b);
        if (ra == rb) return false;

        if (size[ra] < size[rb])
            (ra, rb) = (rb, ra);

        parent[rb] = ra;
        size[ra] += size[rb];
        return true;
    }

    bool[] land = new bool[total];
    int islands = 0;
    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };
    var answer = new List<int>();

    foreach (int[] position in positions)
    {
        int r = position[0], c = position[1];
        int id = r * n + c;

        if (!land[id])
        {
            land[id] = true;
            parent[id] = id;
            size[id] = 1;
            islands++;

            for (int d = 0; d < 4; d++)
            {
                int nr = r + dr[d], nc = c + dc[d];
                if (nr < 0 || nr >= m || nc < 0 || nc >= n)
                    continue;

                int next = nr * n + nc;
                if (land[next] && Union(id, next))
                    islands--;
            }
        }

        answer.Add(islands);
    }

    return answer;
}
~~~
Time O(Q α(mn)), space O(mn), where Q is the number of additions.

## 41. Sort Items by Groups Respecting Dependencies — #1203

**Pattern:** topologically sort the group graph, then topologically sort items inside each group. Build an items-by-group list so each item and edge is scanned only a constant number of times.

~~~csharp
public int[] SortItems(int n, int m, int[] group,
    IList<IList<int>> beforeItems)
{
    int groupCount = m;

    for (int i = 0; i < n; i++)
        if (group[i] == -1)
            group[i] = groupCount++;

    var itemGraph = new List<HashSet<int>>(n);
    for (int i = 0; i < n; i++)
        itemGraph.Add(new HashSet<int>());

    var groupGraph = new List<HashSet<int>>(groupCount);
    for (int i = 0; i < groupCount; i++)
        groupGraph.Add(new HashSet<int>());

    var itemsByGroup = new List<int>[groupCount];
    for (int i = 0; i < groupCount; i++)
        itemsByGroup[i] = new List<int>();

    for (int item = 0; item < n; item++)
        itemsByGroup[group[item]].Add(item);

    int[] groupIn = new int[groupCount];

    for (int item = 0; item < n; item++)
    {
        foreach (int before in beforeItems[item])
        {
            itemGraph[before].Add(item);

            int fromGroup = group[before];
            int toGroup = group[item];

            if (fromGroup != toGroup &&
                groupGraph[fromGroup].Add(toGroup))
                groupIn[toGroup]++;
        }
    }

    var groupQueue = new Queue<int>();

    for (int i = 0; i < groupCount; i++)
        if (groupIn[i] == 0)
            groupQueue.Enqueue(i);

    var groupOrder = new List<int>();

    while (groupQueue.Count > 0)
    {
        int current = groupQueue.Dequeue();
        groupOrder.Add(current);

        foreach (int next in groupGraph[current])
        {
            groupIn[next]--;
            if (groupIn[next] == 0)
                groupQueue.Enqueue(next);
        }
    }

    if (groupOrder.Count != groupCount)
        return Array.Empty<int>();

    int[] localIn = new int[n];
    var answer = new List<int>(n);

    foreach (int currentGroup in groupOrder)
    {
        // Reset only the nodes belonging to this group.
        foreach (int item in itemsByGroup[currentGroup])
            localIn[item] = 0;

        foreach (int item in itemsByGroup[currentGroup])
        {
            foreach (int next in itemGraph[item])
                if (group[next] == currentGroup)
                    localIn[next]++;
        }

        var queue = new Queue<int>();

        foreach (int item in itemsByGroup[currentGroup])
            if (localIn[item] == 0)
                queue.Enqueue(item);

        int processed = 0;

        while (queue.Count > 0)
        {
            int node = queue.Dequeue();
            answer.Add(node);
            processed++;

            foreach (int next in itemGraph[node])
            {
                if (group[next] != currentGroup)
                    continue;

                localIn[next]--;

                if (localIn[next] == 0)
                    queue.Enqueue(next);
            }
        }

        if (processed != itemsByGroup[currentGroup].Count)
            return Array.Empty<int>();
    }

    return answer.ToArray();
}
~~~

**Complexity:** O(V + G + E) expected with HashSet operations, where G is the number of groups after assigning IDs to ungrouped items. Each item and dependency edge is scanned a constant number of times. Space O(V + G + E).

## 42. Minimum Cost to Make at Least One Valid Path in a Grid — #1368
**Pattern:** 0-1 BFS. Following a cell's arrow costs 0; changing direction costs 1.
~~~csharp
public int MinCost(int[][] grid)
{
    int rows = grid.Length, cols = grid[0].Length;
    int[,] dist = new int[rows, cols];

    for (int r = 0; r < rows; r++)
    for (int c = 0; c < cols; c++)
        dist[r, c] = int.MaxValue;

    // 1=right, 2=left, 3=down, 4=up
    int[] dr = { 0, 0, 1, -1 };
    int[] dc = { 1, -1, 0, 0 };

    var deque = new LinkedList<(int r, int c, int cost)>();
    dist[0, 0] = 0;
    deque.AddFirst((0, 0, 0));

    while (deque.Count > 0)
    {
        var current = deque.First.Value;
        deque.RemoveFirst();

        int r = current.r, c = current.c, cost = current.cost;
        if (cost != dist[r, c]) continue;

        for (int d = 0; d < 4; d++)
        {
            int nr = r + dr[d], nc = c + dc[d];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
                continue;

            int extra = grid[r][c] == d + 1 ? 0 : 1;
            int candidate = cost + extra;

            if (candidate >= dist[nr, nc]) continue;

            dist[nr, nc] = candidate;

            if (extra == 0)
                deque.AddFirst((nr, nc, candidate));
            else
                deque.AddLast((nr, nc, candidate));
        }
    }

    return dist[rows - 1, cols - 1];
}
~~~
Time O(RC), space O(RC).

## 43. Find Critical and Pseudo-Critical Edges in MST — #1489
**Pattern:** Kruskal repeatedly. An edge is critical if excluding it increases MST cost or disconnects the graph. It is pseudo-critical if forcing it can still produce an MST of baseline cost.
~~~csharp
public IList<IList<int>> FindCriticalAndPseudoCriticalEdges(
    int n, int[][] edges)
{
    int[][] sorted = new int[edges.Length][];

    for (int i = 0; i < edges.Length; i++)
        sorted[i] = new[] { edges[i][0], edges[i][1], edges[i][2], i };

    Array.Sort(sorted, (a, b) => a[2].CompareTo(b[2]));

    long Kruskal(int skipId, int forceId)
    {
        var dsu = new DSU(n);
        long cost = 0;
        int used = 0;

        if (forceId != -1)
        {
            int[] forced = null;
            foreach (int[] edge in sorted)
            {
                if (edge[3] == forceId)
                {
                    forced = edge;
                    break;
                }
            }

            if (forced == null || !dsu.Union(forced[0], forced[1]))
                return long.MaxValue;

            cost += forced[2];
            used++;
        }

        foreach (int[] edge in sorted)
        {
            int id = edge[3];
            if (id == skipId || id == forceId) continue;

            if (dsu.Union(edge[0], edge[1]))
            {
                cost += edge[2];
                used++;

                if (used == n - 1) break;
            }
        }

        return used == n - 1 ? cost : long.MaxValue;
    }

    long baseline = Kruskal(-1, -1);
    var critical = new List<int>();
    var pseudo = new List<int>();

    for (int id = 0; id < edges.Length; id++)
    {
        if (Kruskal(id, -1) > baseline)
        {
            critical.Add(id);
        }
        else if (Kruskal(-1, id) == baseline)
        {
            pseudo.Add(id);
        }
    }

    return new List<IList<int>> { critical, pseudo };
}
~~~
Time O(E² α(V) + E log E) in this straightforward implementation. Space O(V + E). It assumes the input graph is connected.

## 44. Remove Max Number of Edges to Keep Graph Fully Traversable — #1579
**Pattern:** process shared type-3 edges first, then Alice-only and Bob-only edges.
~~~csharp
public int MaxNumEdgesToRemove(int n, int[][] edges)
{
    var alice = new DSU(n);
    var bob = new DSU(n);
    int removed = 0;

    foreach (int[] edge in edges)
    {
        if (edge[0] != 3) continue;

        bool usedAlice = alice.Union(edge[1] - 1, edge[2] - 1);
        bool usedBob = bob.Union(edge[1] - 1, edge[2] - 1);

        if (!usedAlice && !usedBob)
            removed++;
    }

    foreach (int[] edge in edges)
    {
        int type = edge[0];
        int u = edge[1] - 1, v = edge[2] - 1;

        if (type == 1)
        {
            if (!alice.Union(u, v)) removed++;
        }
        else if (type == 2)
        {
            if (!bob.Union(u, v)) removed++;
        }
    }

    return alice.Components == 1 && bob.Components == 1
        ? removed : -1;
}
~~~
Time O(E α(V)), space O(V).

## 45. Largest Color Value in a Directed Graph — #1857
**Pattern:** Kahn topological traversal + DP over 26 colors. If not all vertices are processed, a directed cycle exists.
~~~csharp
public int LargestPathValue(string colors, int[][] edges)
{
    int n = colors.Length;
    var graph = new List<int>[n];
    for (int i = 0; i < n; i++)
        graph[i] = new List<int>();

    int[] indegree = new int[n];

    foreach (int[] edge in edges)
    {
        graph[edge[0]].Add(edge[1]);
        indegree[edge[1]]++;
    }

    int[,] dp = new int[n, 26];

    for (int i = 0; i < n; i++)
        dp[i, colors[i] - 'a'] = 1;

    var queue = new Queue<int>();
    for (int i = 0; i < n; i++)
        if (indegree[i] == 0)
            queue.Enqueue(i);

    int processed = 0;
    int answer = 0;

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();
        processed++;

        for (int color = 0; color < 26; color++)
            answer = Math.Max(answer, dp[node, color]);

        foreach (int next in graph[node])
        {
            for (int color = 0; color < 26; color++)
            {
                int candidate = dp[node, color] +
                    (colors[next] - 'a' == color ? 1 : 0);

                dp[next, color] = Math.Max(dp[next, color], candidate);
            }

            indegree[next]--;
            if (indegree[next] == 0)
                queue.Enqueue(next);
        }
    }

    return processed == n ? answer : -1;
}
~~~
Time O(26(V + E)), space O(26V + V + E).

## Additional practice reminder
These questions are intentionally more advanced. Do not skip the P0/P1 fundamentals to rush through them. For each problem, explain:
- What is the graph state?
- What does an edge mean?
- Why is the chosen traversal/relaxation valid?
- What is the time and space complexity?

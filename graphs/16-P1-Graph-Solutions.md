# 16 — P1 Graph Solutions in C# (Questions 11–20)

## 11. Course Schedule — #207
**Pattern:** topological sort / cycle detection. For prerequisite [course, prerequisite], add edge prerequisite -> course.
~~~csharp
public bool CanFinish(int numCourses, int[][] prerequisites)
{
    var graph = new List<int>[numCourses];
    for (int i = 0; i < numCourses; i++)
        graph[i] = new List<int>();

    int[] indegree = new int[numCourses];

    foreach (int[] pair in prerequisites)
    {
        int course = pair[0], prerequisite = pair[1];
        graph[prerequisite].Add(course);
        indegree[course]++;
    }

    var queue = new Queue<int>();
    for (int i = 0; i < numCourses; i++)
        if (indegree[i] == 0)
            queue.Enqueue(i);

    int completed = 0;

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();
        completed++;

        foreach (int next in graph[node])
        {
            indegree[next]--;
            if (indegree[next] == 0)
                queue.Enqueue(next);
        }
    }

    return completed == numCourses;
}
~~~
Time O(V + E), space O(V + E).

## 12. Course Schedule II — #210
**Pattern:** Kahn's algorithm; return the actual topological order.
~~~csharp
public int[] FindOrder(int numCourses, int[][] prerequisites)
{
    var graph = new List<int>[numCourses];
    for (int i = 0; i < numCourses; i++)
        graph[i] = new List<int>();

    int[] indegree = new int[numCourses];

    foreach (int[] pair in prerequisites)
    {
        int course = pair[0], prerequisite = pair[1];
        graph[prerequisite].Add(course);
        indegree[course]++;
    }

    var queue = new Queue<int>();
    for (int i = 0; i < numCourses; i++)
        if (indegree[i] == 0)
            queue.Enqueue(i);

    var order = new int[numCourses];
    int index = 0;

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();
        order[index++] = node;

        foreach (int next in graph[node])
        {
            indegree[next]--;
            if (indegree[next] == 0)
                queue.Enqueue(next);
        }
    }

    return index == numCourses ? order : Array.Empty<int>();
}
~~~
If fewer than numCourses vertices are processed, a cycle exists.

## 13. Is Graph Bipartite? — #785
**Pattern:** BFS two-coloring. Check every component because the graph may be disconnected.
~~~csharp
public bool IsBipartite(int[][] graph)
{
    int n = graph.Length;
    int[] color = new int[n]; // 0 = uncolored, 1 and -1 = two colors

    for (int start = 0; start < n; start++)
    {
        if (color[start] != 0) continue;

        var queue = new Queue<int>();
        queue.Enqueue(start);
        color[start] = 1;

        while (queue.Count > 0)
        {
            int node = queue.Dequeue();

            foreach (int next in graph[node])
            {
                if (color[next] == 0)
                {
                    color[next] = -color[node];
                    queue.Enqueue(next);
                }
                else if (color[next] == color[node])
                {
                    return false;
                }
            }
        }
    }

    return true;
}
~~~
Time O(V + E), space O(V).

## 14. Possible Bipartition — #886
**Pattern:** convert dislikes to an undirected graph, then two-color it.
~~~csharp
public bool PossibleBipartition(int n, int[][] dislikes)
{
    var graph = new List<int>[n + 1];
    for (int i = 0; i <= n; i++)
        graph[i] = new List<int>();

    foreach (int[] edge in dislikes)
    {
        graph[edge[0]].Add(edge[1]);
        graph[edge[1]].Add(edge[0]);
    }

    int[] color = new int[n + 1];

    for (int start = 1; start <= n; start++)
    {
        if (color[start] != 0) continue;

        var queue = new Queue<int>();
        queue.Enqueue(start);
        color[start] = 1;

        while (queue.Count > 0)
        {
            int node = queue.Dequeue();

            foreach (int next in graph[node])
            {
                if (color[next] == 0)
                {
                    color[next] = -color[node];
                    queue.Enqueue(next);
                }
                else if (color[next] == color[node])
                {
                    return false;
                }
            }
        }
    }

    return true;
}
~~~
Time O(V + E), space O(V + E). Nodes are 1-based.

## 15. All Paths From Source to Target — #797
**Pattern:** DFS backtracking in a DAG. The problem guarantees no cycles.
~~~csharp
public IList<IList<int>> AllPathsSourceTarget(int[][] graph)
{
    int target = graph.Length - 1;
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int node)
    {
        path.Add(node);

        if (node == target)
        {
            answer.Add(new List<int>(path));
        }
        else
        {
            foreach (int next in graph[node])
                Dfs(next);
        }

        path.RemoveAt(path.Count - 1);
    }

    Dfs(0);
    return answer;
}
~~~
Time is proportional to the total size of all returned paths; the number of paths can be exponential.

## 16. Find Eventual Safe States — #802
**Pattern:** reverse graph + Kahn's algorithm. A terminal node is safe. Repeatedly remove safe nodes and reduce the outgoing-edge count of their predecessors.
~~~csharp
public IList<int> EventualSafeNodes(int[][] graph)
{
    int n = graph.Length;
    var reverse = new List<int>[n];
    int[] outdegree = new int[n];

    for (int i = 0; i < n; i++)
        reverse[i] = new List<int>();

    for (int node = 0; node < n; node++)
    {
        outdegree[node] = graph[node].Length;

        foreach (int next in graph[node])
            reverse[next].Add(node);
    }

    var queue = new Queue<int>();
    for (int i = 0; i < n; i++)
        if (outdegree[i] == 0)
            queue.Enqueue(i);

    bool[] safe = new bool[n];

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();
        safe[node] = true;

        foreach (int previous in reverse[node])
        {
            outdegree[previous]--;
            if (outdegree[previous] == 0)
                queue.Enqueue(previous);
        }
    }

    var answer = new List<int>();
    for (int i = 0; i < n; i++)
        if (safe[i])
            answer.Add(i);

    return answer;
}
~~~
Time O(V + E), space O(V + E). Nodes that can reach a cycle are never removed from the reverse graph's Kahn process.

## 17. Pacific Atlantic Water Flow — #417
**Pattern:** reverse traversal from both oceans. From an ocean boundary, move to a neighbor with height greater than or equal to the current cell.
~~~csharp
public IList<IList<int>> PacificAtlantic(int[][] heights)
{
    int rows = heights.Length, cols = heights[0].Length;
    bool[,] pacific = new bool[rows, cols];
    bool[,] atlantic = new bool[rows, cols];
    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    void Flood(int startR, int startC, bool[,] seen)
    {
        if (seen[startR, startC]) return;

        var stack = new Stack<(int r, int c)>();
        stack.Push((startR, startC));
        seen[startR, startC] = true;

        while (stack.Count > 0)
        {
            var (r, c) = stack.Pop();

            for (int d = 0; d < 4; d++)
            {
                int nr = r + dr[d], nc = c + dc[d];

                if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
                    continue;
                if (seen[nr, nc] || heights[nr][nc] < heights[r][c])
                    continue;

                seen[nr, nc] = true;
                stack.Push((nr, nc));
            }
        }
    }

    for (int r = 0; r < rows; r++)
    {
        Flood(r, 0, pacific);
        Flood(r, cols - 1, atlantic);
    }

    for (int c = 0; c < cols; c++)
    {
        Flood(0, c, pacific);
        Flood(rows - 1, c, atlantic);
    }

    var answer = new List<IList<int>>();
    for (int r = 0; r < rows; r++)
    for (int c = 0; c < cols; c++)
        if (pacific[r, c] && atlantic[r, c])
            answer.Add(new List<int> { r, c });

    return answer;
}
~~~
Time O(rows * cols), space O(rows * cols). Iterative traversal avoids recursion-depth issues.

## 18. 01 Matrix — #542
**Pattern:** multi-source BFS from every zero.
~~~csharp
public int[][] UpdateMatrix(int[][] mat)
{
    int rows = mat.Length, cols = mat[0].Length;
    int[][] dist = new int[rows][];
    var queue = new Queue<(int r, int c)>();

    for (int r = 0; r < rows; r++)
    {
        dist[r] = new int[cols];
        for (int c = 0; c < cols; c++)
        {
            if (mat[r][c] == 0)
            {
                dist[r][c] = 0;
                queue.Enqueue((r, c));
            }
            else
            {
                dist[r][c] = -1;
            }
        }
    }

    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    while (queue.Count > 0)
    {
        var (r, c) = queue.Dequeue();

        for (int d = 0; d < 4; d++)
        {
            int nr = r + dr[d], nc = c + dc[d];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
                continue;
            if (dist[nr][nc] != -1) continue;

            dist[nr][nc] = dist[r][c] + 1;
            queue.Enqueue((nr, nc));
        }
    }

    return dist;
}
~~~
Time O(rows * cols), space O(rows * cols).

## 19. Shortest Path in Binary Matrix — #1091
**Pattern:** BFS with eight directions. The path length counts cells, so the start distance is 1.
~~~csharp
public int ShortestPathBinaryMatrix(int[][] grid)
{
    int n = grid.Length;
    if (grid[0][0] != 0 || grid[n - 1][n - 1] != 0)
        return -1;

    int[] dr = { -1, -1, -1, 0, 0, 1, 1, 1 };
    int[] dc = { -1, 0, 1, -1, 1, -1, 0, 1 };

    var queue = new Queue<(int r, int c, int distance)>();
    queue.Enqueue((0, 0, 1));
    grid[0][0] = 1; // visited

    while (queue.Count > 0)
    {
        var (r, c, distance) = queue.Dequeue();

        if (r == n - 1 && c == n - 1)
            return distance;

        for (int d = 0; d < 8; d++)
        {
            int nr = r + dr[d], nc = c + dc[d];

            if (nr < 0 || nr >= n || nc < 0 || nc >= n ||
                grid[nr][nc] != 0)
                continue;

            grid[nr][nc] = 1;
            queue.Enqueue((nr, nc, distance + 1));
        }
    }

    return -1;
}
~~~
Time O(n²), space O(n²). The grid is modified to mark visited cells.

## 20. Network Delay Time — #743
**Pattern:** Dijkstra on a directed weighted graph with positive weights.
~~~csharp
public int NetworkDelayTime(int[][] times, int n, int k)
{
    var graph = new List<(int to, int weight)>[n + 1];
    for (int i = 0; i <= n; i++)
        graph[i] = new List<(int to, int weight)>();

    foreach (int[] edge in times)
        graph[edge[0]].Add((edge[1], edge[2]));

    var dist = new long[n + 1];
    Array.Fill(dist, long.MaxValue);
    dist[k] = 0;

    var pq = new PriorityQueue<int, long>();
    pq.Enqueue(k, 0);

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

    long answer = 0;
    for (int i = 1; i <= n; i++)
    {
        if (dist[i] == long.MaxValue) return -1;
        answer = Math.Max(answer, dist[i]);
    }

    return (int)answer;
}
~~~
Time O((V + E) log V), space O(V + E). The answer is the largest shortest distance; if any node is unreachable, return -1.

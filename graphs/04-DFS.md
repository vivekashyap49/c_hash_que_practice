# 04 — Depth-First Search (DFS)

## 1. Core idea
DFS explores one path deeply before backtracking. It can be implemented recursively or with an explicit stack.

## 2. Recursive DFS
~~~csharp
public void Dfs(int node, List<int>[] graph, bool[] visited)
{
    visited[node] = true;
    // Process node here.

    foreach (int next in graph[node])
    {
        if (!visited[next])
            Dfs(next, graph, visited);
    }
}
~~~

Time O(V + E), space O(V) for visited plus recursion stack.

## 3. Iterative DFS
~~~csharp
public void DfsIterative(int start, List<int>[] graph)
{
    bool[] visited = new bool[graph.Length];
    var stack = new Stack<int>();

    stack.Push(start);
    visited[start] = true;

    while (stack.Count > 0)
    {
        int node = stack.Pop();
        // Process node here.

        foreach (int next in graph[node])
        {
            if (visited[next]) continue;
            visited[next] = true;
            stack.Push(next);
        }
    }
}
~~~

Marking on push avoids duplicate stack entries. The visit order may differ from recursive DFS.

## 4. Count connected components
~~~csharp
int components = 0;
bool[] visited = new bool[n];

for (int i = 0; i < n; i++)
{
    if (visited[i]) continue;
    components++;
    Dfs(i, graph, visited);
}
~~~

Run a traversal from every unvisited vertex.

## 5. DFS on a grid
~~~csharp
void Explore(int r, int c, int[][] grid)
{
    if (r < 0 || r >= grid.Length ||
        c < 0 || c >= grid[0].Length ||
        grid[r][c] != 1)
        return;

    grid[r][c] = 0; // mark visited
    Explore(r + 1, c, grid);
    Explore(r - 1, c, grid);
    Explore(r, c + 1, grid);
    Explore(r, c - 1, grid);
}
~~~

Mutating the grid is one way to mark visited. Use a separate bool array if the original grid must remain unchanged.

## 6. DFS applications
- Number of Islands and Max Area of Island.
- Flood Fill.
- Connected components.
- Cycle detection.
- Path existence.
- Bipartite checking (with coloring).
- Topological sorting (DFS postorder).
- Tarjan's bridge/articulation algorithms.

## 7. Recursion depth warning
A long chain can create recursion depth O(V). In languages/runtimes with limited stack, recursive DFS may overflow. Use iterative DFS for very deep graphs when necessary.

## 8. DFS vs BFS

| DFS | BFS |
|---|---|
| Stack / recursion | Queue |
| Goes deep before backtracking | Explores level by level |
| Useful for components, cycles, backtracking | Useful for unweighted shortest paths |
| Does not guarantee shortest path | Guarantees shortest edge-count path in unweighted graph |

## 9. Common mistakes
- Forgetting to mark a vertex visited.
- Starting DFS from only vertex 0 when graph may be disconnected.
- Confusing recursion stack with the visited array.
- Not handling a grid boundary.
- Using recursive DFS on a huge path without considering stack depth.

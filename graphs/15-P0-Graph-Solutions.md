# 15 — P0 Graph Solutions in C# (Questions 1–10)

Each section gives the pattern and a complete method for the corresponding LeetCode problem. Methods are intended for the platform's `Solution` class. Add `using System;` and `using System.Collections.Generic;`. Grid methods may mutate the input.

## 1. Flood Fill — #733
**Pattern:** DFS/BFS on a grid. Save the original color before recoloring.
~~~csharp
public int[][] FloodFill(int[][] image, int sr, int sc, int color)
{
    int original = image[sr][sc];
    if (original == color) return image;

    int rows = image.Length, cols = image[0].Length;
    var stack = new Stack<(int r, int c)>();
    stack.Push((sr, sc));
    image[sr][sc] = color;

    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    while (stack.Count > 0)
    {
        var (r, c) = stack.Pop();

        for (int d = 0; d < 4; d++)
        {
            int nr = r + dr[d], nc = c + dc[d];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
                continue;

            if (image[nr][nc] != original) continue;

            image[nr][nc] = color;
            stack.Push((nr, nc));
        }
    }

    return image;
}
~~~
Time O(rows * cols), extra space O(rows * cols) in the worst case.

## 2. Number of Islands — #200
**Pattern:** count connected components of land using DFS.
~~~csharp
public int NumIslands(char[][] grid)
{
    int rows = grid.Length, cols = grid[0].Length;
    int islands = 0;
    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    for (int r = 0; r < rows; r++)
    for (int c = 0; c < cols; c++)
    {
        if (grid[r][c] != '1') continue;

        islands++;
        var stack = new Stack<(int r, int c)>();
        stack.Push((r, c));
        grid[r][c] = '0';

        while (stack.Count > 0)
        {
            var (x, y) = stack.Pop();

            for (int d = 0; d < 4; d++)
            {
                int nx = x + dr[d], ny = y + dc[d];
                if (nx < 0 || nx >= rows || ny < 0 || ny >= cols)
                    continue;

                if (grid[nx][ny] != '1') continue;

                grid[nx][ny] = '0';
                stack.Push((nx, ny));
            }
        }
    }

    return islands;
}
~~~
Time O(rows * cols). Mutates visited land to water.

## 3. Max Area of Island — #695
**Pattern:** DFS component size; track the largest component.
~~~csharp
public int MaxAreaOfIsland(int[][] grid)
{
    int rows = grid.Length, cols = grid[0].Length;
    int best = 0;
    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    for (int r = 0; r < rows; r++)
    for (int c = 0; c < cols; c++)
    {
        if (grid[r][c] != 1) continue;

        int area = 0;
        var stack = new Stack<(int r, int c)>();
        stack.Push((r, c));
        grid[r][c] = 0;

        while (stack.Count > 0)
        {
            var (x, y) = stack.Pop();
            area++;

            for (int d = 0; d < 4; d++)
            {
                int nx = x + dr[d], ny = y + dc[d];
                if (nx < 0 || nx >= rows || ny < 0 || ny >= cols)
                    continue;

                if (grid[nx][ny] != 1) continue;

                grid[nx][ny] = 0;
                stack.Push((nx, ny));
            }
        }

        best = Math.Max(best, area);
    }

    return best;
}
~~~
Time O(rows * cols), extra space O(rows * cols).

## 4. Rotting Oranges — #994
**Pattern:** multi-source BFS. All initially rotten oranges are sources at time zero.
~~~csharp
public int OrangesRotting(int[][] grid)
{
    int rows = grid.Length, cols = grid[0].Length;
    var queue = new Queue<(int r, int c)>();
    int fresh = 0;

    for (int r = 0; r < rows; r++)
    for (int c = 0; c < cols; c++)
    {
        if (grid[r][c] == 2) queue.Enqueue((r, c));
        else if (grid[r][c] == 1) fresh++;
    }

    int minutes = 0;
    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    while (queue.Count > 0 && fresh > 0)
    {
        int levelSize = queue.Count;
        bool changed = false;

        for (int i = 0; i < levelSize; i++)
        {
            var (r, c) = queue.Dequeue();

            for (int d = 0; d < 4; d++)
            {
                int nr = r + dr[d], nc = c + dc[d];
                if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
                    continue;

                if (grid[nr][nc] != 1) continue;

                grid[nr][nc] = 2;
                fresh--;
                changed = true;
                queue.Enqueue((nr, nc));
            }
        }

        if (changed) minutes++;
    }

    return fresh == 0 ? minutes : -1;
}
~~~
Time O(rows * cols). The level loop represents one minute.

## 5. Clone Graph — #133
**Pattern:** DFS + dictionary from original node to cloned node. Assumes the standard LeetCode `Node` class with `val` and `neighbors` fields.
~~~csharp
public Node CloneGraph(Node node)
{
    if (node == null) return null;

    var copies = new Dictionary<Node, Node>();
    return Clone(node, copies);
}

private Node Clone(Node node, Dictionary<Node, Node> copies)
{
    if (copies.ContainsKey(node))
        return copies[node];

    var copy = new Node(node.val);
    copies[node] = copy;

    foreach (Node neighbor in node.neighbors)
        copy.neighbors.Add(Clone(neighbor, copies));

    return copy;
}
~~~
Time O(V + E), space O(V). Add the clone to the dictionary before cloning neighbors; this prevents infinite recursion on cycles.

## 6. Find if Path Exists in Graph — #1971
**Pattern:** build undirected adjacency list and run BFS.
~~~csharp
public bool ValidPath(int n, int[][] edges, int source, int destination)
{
    if (source == destination) return true;

    var graph = new List<int>[n];
    for (int i = 0; i < n; i++) graph[i] = new List<int>();

    foreach (int[] edge in edges)
    {
        graph[edge[0]].Add(edge[1]);
        graph[edge[1]].Add(edge[0]);
    }

    bool[] visited = new bool[n];
    var queue = new Queue<int>();
    visited[source] = true;
    queue.Enqueue(source);

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();

        foreach (int next in graph[node])
        {
            if (next == destination) return true;
            if (visited[next]) continue;

            visited[next] = true;
            queue.Enqueue(next);
        }
    }

    return false;
}
~~~
Time O(V + E), space O(V + E).

## 7. Number of Provinces — #547
**Pattern:** connected components in an adjacency matrix.
~~~csharp
public int FindCircleNum(int[][] isConnected)
{
    int n = isConnected.Length;
    bool[] visited = new bool[n];
    int provinces = 0;

    for (int start = 0; start < n; start++)
    {
        if (visited[start]) continue;

        provinces++;
        var queue = new Queue<int>();
        queue.Enqueue(start);
        visited[start] = true;

        while (queue.Count > 0)
        {
            int node = queue.Dequeue();

            for (int next = 0; next < n; next++)
            {
                if (isConnected[node][next] == 0 || visited[next])
                    continue;

                visited[next] = true;
                queue.Enqueue(next);
            }
        }
    }

    return provinces;
}
~~~
Time O(n²), space O(n).

## 8. Keys and Rooms — #841
**Pattern:** reachability using DFS/BFS.
~~~csharp
public bool CanVisitAllRooms(IList<IList<int>> rooms)
{
    int n = rooms.Count;
    bool[] visited = new bool[n];
    var stack = new Stack<int>();

    visited[0] = true;
    stack.Push(0);
    int count = 0;

    while (stack.Count > 0)
    {
        int room = stack.Pop();
        count++;

        foreach (int key in rooms[room])
        {
            if (visited[key]) continue;

            visited[key] = true;
            stack.Push(key);
        }
    }

    return count == n;
}
~~~
Time O(V + E), space O(V).

## 9. Island Perimeter — #463
**Pattern:** count exposed sides. Each land cell starts with four sides; every adjacent land neighbor removes one exposed side.
~~~csharp
public int IslandPerimeter(int[][] grid)
{
    int rows = grid.Length, cols = grid[0].Length;
    int perimeter = 0;
    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    for (int r = 0; r < rows; r++)
    for (int c = 0; c < cols; c++)
    {
        if (grid[r][c] != 1) continue;

        for (int d = 0; d < 4; d++)
        {
            int nr = r + dr[d], nc = c + dc[d];

            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols ||
                grid[nr][nc] == 0)
                perimeter++;
        }
    }

    return perimeter;
}
~~~
Time O(rows * cols), O(1) extra space.

## 10. Number of Enclaves — #1020
**Pattern:** remove all land connected to the boundary; count the land that remains.
~~~csharp
public int NumEnclaves(int[][] grid)
{
    int rows = grid.Length, cols = grid[0].Length;
    var stack = new Stack<(int r, int c)>();

    void AddIfLand(int r, int c)
    {
        if (grid[r][c] != 1) return;
        grid[r][c] = 0;
        stack.Push((r, c));
    }

    for (int r = 0; r < rows; r++)
    {
        AddIfLand(r, 0);
        if (cols > 1) AddIfLand(r, cols - 1);
    }

    for (int c = 0; c < cols; c++)
    {
        AddIfLand(0, c);
        if (rows > 1) AddIfLand(rows - 1, c);
    }

    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    while (stack.Count > 0)
    {
        var (r, c) = stack.Pop();

        for (int d = 0; d < 4; d++)
        {
            int nr = r + dr[d], nc = c + dc[d];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
                continue;

            AddIfLand(nr, nc);
        }
    }

    int answer = 0;
    for (int r = 0; r < rows; r++)
    for (int c = 0; c < cols; c++)
        if (grid[r][c] == 1) answer++;

    return answer;
}
~~~
Time O(rows * cols), extra space O(rows * cols). The method mutates the grid.

## P0 review
- Q1–Q3: grid DFS.
- Q4: multi-source BFS.
- Q5: clone map before visiting neighbors.
- Q6–Q8: reachability/components.
- Q9: boundary counting.
- Q10: boundary traversal.

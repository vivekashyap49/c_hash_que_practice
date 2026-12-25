# 03 — Breadth-First Search (BFS)

## 1. Core idea
BFS explores a graph level by level. It uses a FIFO queue. In an unweighted graph, BFS finds the minimum number of edges from a source to every reachable vertex.

## 2. Basic C# template
~~~csharp
public void Bfs(int start, List<int>[] graph)
{
    int n = graph.Length;
    bool[] visited = new bool[n];
    var queue = new Queue<int>();

    visited[start] = true; // mark when enqueuing
    queue.Enqueue(start);

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();
        // Process node here.

        foreach (int next in graph[node])
        {
            if (visited[next]) continue;

            visited[next] = true;
            queue.Enqueue(next);
        }
    }
}
~~~

Time O(V + E), space O(V).

## 3. Why mark visited when enqueuing?
If you mark only after dequeue, the same vertex may be added many times by different neighbors. Marking on enqueue prevents duplicate queue entries.

## 4. Shortest distance in an unweighted graph
~~~csharp
public int[] BfsDistances(int start, List<int>[] graph)
{
    int n = graph.Length;
    int[] distance = new int[n];
    Array.Fill(distance, -1);

    var queue = new Queue<int>();
    distance[start] = 0;
    queue.Enqueue(start);

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();

        foreach (int next in graph[node])
        {
            if (distance[next] != -1) continue;

            distance[next] = distance[node] + 1;
            queue.Enqueue(next);
        }
    }

    return distance;
}
~~~

Unreachable vertices remain -1.

## 5. Multi-source BFS
When several sources start at distance zero, enqueue all of them before processing.

~~~csharp
var queue = new Queue<(int r, int c)>();
for (int r = 0; r < rows; r++)
for (int c = 0; c < cols; c++)
{
    if (grid[r][c] == sourceValue)
    {
        distance[r, c] = 0;
        queue.Enqueue((r, c));
    }
}
~~~

Examples: Rotting Oranges, 01 Matrix, nearest-zero distance and fire spread.

## 6. BFS level by level
~~~csharp
while (queue.Count > 0)
{
    int levelSize = queue.Count;

    for (int i = 0; i < levelSize; i++)
    {
        int node = queue.Dequeue();
        // Process all nodes at this level.
    }

    // One complete level has been processed.
}
~~~

Useful when the answer depends on number of steps/minutes.

## 7. BFS on a grid
~~~csharp
int[] dr = { -1, 1, 0, 0 };
int[] dc = { 0, 0, -1, 1 };

for (int d = 0; d < 4; d++)
{
    int nr = r + dr[d];
    int nc = c + dc[d];

    if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
        continue;

    // Check wall/visited/valid move.
}
~~~

For diagonal movement, use eight directions.

## 8. When BFS is not the right choice
- Weighted edges with different non-negative costs: use Dijkstra.
- Negative edge weights: use Bellman-Ford.
- 0/1 edge weights: 0-1 BFS can be used.
- Need only connectivity in a static undirected graph: DFS or DSU may be simpler.

## 9. Common mistakes
1. Mark visited after dequeue instead of enqueue.
2. Forgetting to initialize distance for unreachable nodes.
3. Not using a level-size snapshot when counting levels.
4. Using ordinary BFS for a weighted shortest-path problem.
5. Forgetting to enqueue every source in multi-source BFS.

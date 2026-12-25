# 17 — P2 Advanced Heap Solutions in C#

These problems combine heaps with Dijkstra, sweep-line processing, greedy selection or lazy deletion. They are advanced practice, not the first topics to study for a short assessment.

## 21. Swim in Rising Water — #778
Minimax Dijkstra: the cost of a path is the maximum elevation encountered.
~~~csharp
public int SwimInWater(int[][] grid)
{
    int n = grid.Length;
    var heap = new PriorityQueue<(int r, int c), int>();
    var visited = new bool[n, n];
    int[][] dirs = { new[] { 1, 0 }, new[] { -1, 0 },
                     new[] { 0, 1 }, new[] { 0, -1 } };

    heap.Enqueue((0, 0), grid[0][0]);

    while (heap.TryDequeue(out var cell, out int level))
    {
        int r = cell.r, c = cell.c;
        if (visited[r, c]) continue;
        visited[r, c] = true;

        if (r == n - 1 && c == n - 1) return level;

        foreach (int[] d in dirs)
        {
            int nr = r + d[0], nc = c + d[1];
            if (nr < 0 || nr >= n || nc < 0 || nc >= n || visited[nr, nc])
                continue;
            heap.Enqueue((nr, nc), Math.Max(level, grid[nr][nc]));
        }
    }
    return -1;
}
~~~

## 22. Network Delay Time — #743
Dijkstra with a min-priority queue. Nodes are numbered 1 through n.
~~~csharp
public int NetworkDelayTime(int[][] times, int n, int k)
{
    var graph = new List<(int to, int weight)>[n + 1];
    for (int i = 0; i <= n; i++)
        graph[i] = new List<(int, int)>();

    foreach (int[] edge in times)
        graph[edge[0]].Add((edge[1], edge[2]));

    int[] distance = new int[n + 1];
    Array.Fill(distance, int.MaxValue);
    distance[k] = 0;

    var heap = new PriorityQueue<int, int>();
    heap.Enqueue(k, 0);

    while (heap.TryDequeue(out int node, out int current))
    {
        if (current != distance[node]) continue;

        foreach (var edge in graph[node])
        {
            long candidate = (long)current + edge.weight;
            if (candidate < distance[edge.to])
            {
                distance[edge.to] = (int)candidate;
                heap.Enqueue(edge.to, (int)candidate);
            }
        }
    }

    int answer = 0;
    for (int node = 1; node <= n; node++)
    {
        if (distance[node] == int.MaxValue) return -1;
        answer = Math.Max(answer, distance[node]);
    }
    return answer;
}
~~~

## 23. Path With Minimum Effort — #1631
The path cost is the maximum absolute height difference along that path.
~~~csharp
public int MinimumEffortPath(int[][] heights)
{
    int rows = heights.Length, cols = heights[0].Length;
    int[,] effort = new int[rows, cols];
    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++)
            effort[r, c] = int.MaxValue;

    var heap = new PriorityQueue<(int r, int c), int>();
    int[][] dirs = { new[] { 1, 0 }, new[] { -1, 0 },
                     new[] { 0, 1 }, new[] { 0, -1 } };
    effort[0, 0] = 0;
    heap.Enqueue((0, 0), 0);

    while (heap.TryDequeue(out var cell, out int current))
    {
        int r = cell.r, c = cell.c;
        if (current != effort[r, c]) continue;
        if (r == rows - 1 && c == cols - 1) return current;

        foreach (int[] d in dirs)
        {
            int nr = r + d[0], nc = c + d[1];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols) continue;

            int edge = Math.Abs(heights[r][c] - heights[nr][nc]);
            int candidate = Math.Max(current, edge);
            if (candidate < effort[nr, nc])
            {
                effort[nr, nc] = candidate;
                heap.Enqueue((nr, nc), candidate);
            }
        }
    }
    return 0;
}
~~~

## 24. The Skyline Problem — #218
Sweep across building boundaries. A max-heap tracks active building heights; expired buildings are removed when they reach the top.
~~~csharp
public IList<IList<int>> GetSkyline(int[][] buildings)
{
    var answer = new List<IList<int>>();
    if (buildings.Length == 0) return answer;

    var xs = new List<int>();
    foreach (int[] b in buildings)
    {
        xs.Add(b[0]);
        xs.Add(b[1]);
    }
    xs.Sort();

    Array.Sort(buildings, (a, b) => a[0].CompareTo(b[0]));
    var heap = new PriorityQueue<(int height, int right), (int negHeight, int right)>();

    int index = 0, previousHeight = 0;
    int previousX = int.MinValue;

    foreach (int x in xs)
    {
        if (x == previousX) continue;
        previousX = x;

        while (index < buildings.Length && buildings[index][0] == x)
        {
            int right = buildings[index][1];
            int height = buildings[index][2];
            heap.Enqueue((height, right), (-height, right));
            index++;
        }

        while (heap.Count > 0 && heap.Peek().right <= x)
            heap.Dequeue();

        int currentHeight = heap.Count == 0 ? 0 : heap.Peek().height;
        if (currentHeight != previousHeight)
        {
            answer.Add(new List<int> { x, currentHeight });
            previousHeight = currentHeight;
        }
    }
    return answer;
}
~~~

## 25. Sliding Window Median — #480
Two heaps with lazy deletion. The delayed dictionary records values that should be removed when they reach a heap root. This complete submission keeps the helper class inside Solution.

~~~csharp
public class Solution
{
    private class DualHeap
    {
        private readonly PriorityQueue<int, int> small =
            new PriorityQueue<int, int>(
                Comparer<int>.Create((a, b) => b.CompareTo(a)));
        private readonly PriorityQueue<int, int> large =
            new PriorityQueue<int, int>();
        private readonly Dictionary<int, int> delayed =
            new Dictionary<int, int>();
        private int smallSize, largeSize;

        private void Prune(PriorityQueue<int, int> heap)
        {
            while (heap.Count > 0 &&
                   delayed.TryGetValue(heap.Peek(), out int count))
            {
                int value = heap.Dequeue();
                if (count == 1) delayed.Remove(value);
                else delayed[value] = count - 1;
            }
        }

        private void Balance()
        {
            if (smallSize > largeSize + 1)
            {
                Prune(small);
                int value = small.Dequeue();
                smallSize--;
                largeSize++;
                large.Enqueue(value, value);
                Prune(small);
            }
            else if (smallSize < largeSize)
            {
                Prune(large);
                int value = large.Dequeue();
                largeSize--;
                smallSize++;
                small.Enqueue(value, value);
                Prune(large);
            }
        }

        public void Insert(int value)
        {
            Prune(small);

            if (smallSize == 0 || value <= small.Peek())
            {
                small.Enqueue(value, value);
                smallSize++;
            }
            else
            {
                large.Enqueue(value, value);
                largeSize++;
            }

            Balance();
        }

        public void Erase(int value)
        {
            Prune(small);
            Prune(large);

            delayed[value] = delayed.TryGetValue(value, out int old)
                ? old + 1 : 1;

            if (smallSize > 0 && value <= small.Peek())
            {
                smallSize--;
                if (value == small.Peek())
                    Prune(small);
            }
            else
            {
                largeSize--;
                if (large.Count > 0 && value == large.Peek())
                    Prune(large);
            }

            Balance();
        }

        public double Median(int windowSize)
        {
            Prune(small);
            Prune(large);

            if (windowSize % 2 == 1)
                return small.Peek();

            return ((double)small.Peek() + large.Peek()) / 2.0;
        }
    }

    public double[] MedianSlidingWindow(int[] nums, int k)
    {
        var result = new double[nums.Length - k + 1];
        var dual = new DualHeap();

        for (int i = 0; i < nums.Length; i++)
        {
            dual.Insert(nums[i]);

            if (i >= k - 1)
            {
                result[i - k + 1] = dual.Median(k);
                dual.Erase(nums[i - k + 1]);
            }
        }

        return result;
    }
}
~~~

The two logical heap sizes exclude delayed items that remain physically stored. Each insert/erase is O(log n) amortized; space is O(n).

## 26. Maximum Performance of a Team — #1383
Sort engineers by descending efficiency and retain the K largest speeds in a min-heap.
~~~csharp
public int MaxPerformance(int n, int[] speed, int[] efficiency, int k)
{
    const long MOD = 1000000007;
    int[] order = new int[n];
    for (int i = 0; i < n; i++) order[i] = i;

    Array.Sort(order, (a, b) => efficiency[b].CompareTo(efficiency[a]));

    var heap = new PriorityQueue<int, int>();
    long speedSum = 0, best = 0;

    foreach (int i in order)
    {
        heap.Enqueue(speed[i], speed[i]);
        speedSum += speed[i];

        if (heap.Count > k)
            speedSum -= heap.Dequeue();

        best = Math.Max(best, speedSum * efficiency[i]);
    }
    return (int)(best % MOD);
}
~~~

## 27. Kth Smallest Prime Fraction — #786
For each numerator index, start with the largest denominator and move the denominator left after each removal.
~~~csharp
public int[] KthSmallestPrimeFraction(int[] arr, int k)
{
    int n = arr.Length;
    var heap = new PriorityQueue<(int i, int j), double>();

    for (int i = 0; i < n - 1; i++)
        heap.Enqueue((i, n - 1), (double)arr[i] / arr[n - 1]);

    for (int count = 0; count < k; count++)
    {
        var fraction = heap.Dequeue();
        int i = fraction.i, j = fraction.j;

        if (count == k - 1)
            return new int[] { arr[i], arr[j] };

        if (j - 1 > i)
            heap.Enqueue((i, j - 1), (double)arr[i] / arr[j - 1]);
    }
    return Array.Empty<int>();
}
~~~

## 28. Trapping Rain Water II — #407
Start from the boundary and expand inward from the lowest boundary cell.
~~~csharp
public int TrapRainWater(int[][] heightMap)
{
    int rows = heightMap.Length, cols = heightMap[0].Length;
    if (rows < 3 || cols < 3) return 0;

    var heap = new PriorityQueue<(int r, int c), int>();
    var visited = new bool[rows, cols];

    for (int r = 0; r < rows; r++)
    {
        heap.Enqueue((r, 0), heightMap[r][0]);
        heap.Enqueue((r, cols - 1), heightMap[r][cols - 1]);
        visited[r, 0] = visited[r, cols - 1] = true;
    }
    for (int c = 1; c < cols - 1; c++)
    {
        heap.Enqueue((0, c), heightMap[0][c]);
        heap.Enqueue((rows - 1, c), heightMap[rows - 1][c]);
        visited[0, c] = visited[rows - 1, c] = true;
    }

    int[][] dirs = { new[] { 1, 0 }, new[] { -1, 0 },
                     new[] { 0, 1 }, new[] { 0, -1 } };
    int water = 0;

    while (heap.TryDequeue(out var cell, out int boundaryHeight))
    {
        foreach (int[] d in dirs)
        {
            int nr = cell.r + d[0], nc = cell.c + d[1];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || visited[nr, nc])
                continue;

            visited[nr, nc] = true;
            water += Math.Max(0, boundaryHeight - heightMap[nr][nc]);
            int nextHeight = Math.Max(boundaryHeight, heightMap[nr][nc]);
            heap.Enqueue((nr, nc), nextHeight);
        }
    }
    return water;
}
~~~

## 29. Min Cost to Connect All Points — #1584
Prim's algorithm using a min-heap. This lazy-edge version may push multiple candidate edges for the same point.
~~~csharp
public int MinCostConnectPoints(int[][] points)
{
    int n = points.Length;
    if (n <= 1) return 0;

    var visited = new bool[n];
    var heap = new PriorityQueue<int, long>();
    heap.Enqueue(0, 0);

    long total = 0;
    while (heap.TryDequeue(out int point, out long cost))
    {
        if (visited[point]) continue;
        visited[point] = true;
        total += cost;

        for (int next = 0; next < n; next++)
        {
            if (visited[next]) continue;
            long distance =
                Math.Abs((long)points[point][0] - points[next][0]) +
                Math.Abs((long)points[point][1] - points[next][1]);
            heap.Enqueue(next, distance);
        }
    }
    return (int)total;
}
~~~

## 30. Find the City With the Smallest Number of Neighbors — #1334
Run Dijkstra from every city. On ties, return the city with the greatest index.
~~~csharp
public int FindTheCity(int n, int[][] edges, int distanceThreshold)
{
    var graph = new List<(int to, int weight)>[n];
    for (int i = 0; i < n; i++) graph[i] = new List<(int, int)>();

    foreach (int[] edge in edges)
    {
        graph[edge[0]].Add((edge[1], edge[2]));
        graph[edge[1]].Add((edge[0], edge[2]));
    }

    int answer = -1, minimumReachable = int.MaxValue;

    for (int source = 0; source < n; source++)
    {
        int[] distance = new int[n];
        Array.Fill(distance, int.MaxValue);
        distance[source] = 0;

        var heap = new PriorityQueue<int, int>();
        heap.Enqueue(source, 0);

        while (heap.TryDequeue(out int node, out int current))
        {
            if (current != distance[node]) continue;

            foreach (var edge in graph[node])
            {
                long candidate = (long)current + edge.weight;
                if (candidate <= distanceThreshold && candidate < distance[edge.to])
                {
                    distance[edge.to] = (int)candidate;
                    heap.Enqueue(edge.to, (int)candidate);
                }
            }
        }

        int reachable = 0;
        for (int city = 0; city < n; city++)
            if (city != source && distance[city] <= distanceThreshold)
                reachable++;

        if (reachable <= minimumReachable)
        {
            minimumReachable = reachable;
            answer = source;
        }
    }
    return answer;
}
~~~

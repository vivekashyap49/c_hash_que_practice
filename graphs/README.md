# Graphs — C# DSA Practice

## Representations
Unweighted adjacency list: List<int>[]. Weighted list: List<(int to,int weight)>[]. Matrix: dense graphs/grids. Identify directed/undirected and weighted/unweighted before choosing an algorithm.

## P0
[Flood Fill #733](https://leetcode.com/problems/flood-fill/), [Number of Islands #200](https://leetcode.com/problems/number-of-islands/), [Max Area Island #695](https://leetcode.com/problems/max-area-of-island/), [Rotting Oranges #994](https://leetcode.com/problems/rotting-oranges/), [Clone Graph #133](https://leetcode.com/problems/clone-graph/), [Course Schedule #207](https://leetcode.com/problems/course-schedule/), [Find Path #1971](https://leetcode.com/problems/find-if-path-exists-in-graph/).

## P1
[Course Schedule II #210](https://leetcode.com/problems/course-schedule-ii/), [Bipartite #785](https://leetcode.com/problems/is-graph-bipartite/), [Pacific Atlantic #417](https://leetcode.com/problems/pacific-atlantic-water-flow/), [Network Delay #743](https://leetcode.com/problems/network-delay-time/), [Redundant Connection #684](https://leetcode.com/problems/redundant-connection/), [Provinces #547](https://leetcode.com/problems/number-of-provinces/).

## P2
[Word Ladder #127](https://leetcode.com/problems/word-ladder/), [Cheapest Flights K Stops #787](https://leetcode.com/problems/cheapest-flights-within-k-stops/), [MST Connect Points #1584](https://leetcode.com/problems/min-cost-to-connect-all-points/), [Critical Connections #1192](https://leetcode.com/problems/critical-connections-in-a-network/).

## Algorithms
BFS: unweighted shortest path. DFS: components/cycles. Topological sort: DAG. Dijkstra: non-negative weights. Bellman-Ford: negative edges. DSU: connectivity/Kruskal. Prim/Kruskal: MST. BFS/DFS on adjacency lists: O(V+E).

## C# BFS template
~~~csharp
public void Bfs(int start, List<int>[] graph)
{
    bool[] visited = new bool[graph.Length];
    var queue = new Queue<int>();
    visited[start] = true;
    queue.Enqueue(start);

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();
        foreach (int next in graph[node])
            if (!visited[next])
            {
                visited[next] = true;
                queue.Enqueue(next);
            }
    }
}
~~~
For Dijkstra, do not use negative edge weights.

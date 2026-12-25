# Graphs — C# DSA Mastery

A structured graph-learning module for C# placement preparation, PRA/HackerRank-style coding assessments and technical interviews.

## Learning path

1. [Graph fundamentals](01-Graph-Fundamentals.md)
2. [Graph representation in C#](02-Graph-Representation-in-CSharp.md)
3. [Breadth-First Search (BFS)](03-BFS.md)
4. [Depth-First Search (DFS)](04-DFS.md)
5. [Cycle detection](05-Cycle-Detection.md)
6. [Topological sorting](06-Topological-Sort.md)
7. [Shortest-path algorithms](07-Shortest-Path-Algorithms.md)
8. [Disjoint Set Union (DSU)](08-Disjoint-Set-Union.md)
9. [Minimum Spanning Tree](09-Minimum-Spanning-Tree.md)
10. [Grid graph patterns](10-Grid-Graph-Patterns.md)
11. [45 must-do graph questions](11-45-Must-Do-Graph-Questions.md)
12. [PRA / IPA-style graph exercises](12-PRA-IPA-Graph-Exercises.md)
13. [Graph mock tests](13-Graph-Mock-Tests.md)
14. [Revision cheat sheet](14-Graph-Revision-Cheat-Sheet.md)
15. [P0 solutions — questions 1–10](15-P0-Graph-Solutions.md)
16. [P1 solutions — questions 11–20](16-P1-Graph-Solutions.md)
17. [P2 solutions — questions 21–30](17-P2-Graph-Solutions.md)
18. [Complexity, correctness and edge cases](18-Graph-Complexity-and-Edge-Cases.md)
19. [Additional solutions — questions 31–45](19-Additional-Graph-Practice-Solutions.md)
20. [Reusable C# graph templates](20-Graph-Templates.md)
21. [MCQs and interview revision](21-Graph-MCQs-and-Interview-Revision.md)

## Recommended order for a beginner

### Phase 1 — Fundamentals
Study representation, BFS, DFS and grid traversal. Solve questions 1–10.

### Phase 2 — Core graph algorithms
Study cycle detection, bipartite checking, topological sorting and Dijkstra. Solve questions 11–20.

### Phase 3 — Advanced patterns
Study Bellman-Ford, DSU, Prim, Kruskal, Tarjan and state-space BFS. Solve questions 21–30.

### Phase 4 — Stretch practice
Attempt questions 31–45 after the core patterns are comfortable.

## Core C# starter templates

### BFS
~~~csharp
var queue = new Queue<int>();
bool[] visited = new bool[n];

visited[source] = true;
queue.Enqueue(source);

while (queue.Count > 0)
{
    int node = queue.Dequeue();

    foreach (int next in graph[node])
    {
        if (visited[next]) continue;
        visited[next] = true;
        queue.Enqueue(next);
    }
}
~~~

### Dijkstra
~~~csharp
var pq = new PriorityQueue<int, long>();
long[] distance = new long[n];
Array.Fill(distance, long.MaxValue);

distance[source] = 0;
pq.Enqueue(source, 0);
~~~

### DSU
~~~csharp
var dsu = new DSU(n);
bool merged = dsu.Union(u, v);
~~~

## Priority levels
- **P0:** Essential graph fundamentals and grid traversal.
- **P1:** Common interview algorithms.
- **P2:** Advanced shortest path, DSU and MST combinations.
- **31–45:** Additional stretch problems.

## How to practise each question
1. Identify vertices, edges and whether the graph is directed/weighted.
2. Choose adjacency list, matrix or implicit grid representation.
3. Explain why BFS, DFS, Dijkstra, DSU or topological sort fits.
4. State the invariant and prove why the next step is safe.
5. Write time and space complexity.
6. Test disconnected graphs, cycles, isolated vertices, duplicates and boundary cases.
7. Implement in C# without copying the solution first.

## Runtime compatibility
The built-in §PriorityQueue<TElement,TPriority>§ is available in .NET 6+. Confirm the assessment runtime and permitted APIs. BFS, DFS, DSU and most graph templates work on older runtimes with standard collections.

## Scope note
This is a curated practice roadmap, not an official TCS question bank or a guarantee of exact assessment questions. It focuses on transferable graph patterns and C# implementation skills.

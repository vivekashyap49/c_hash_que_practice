# 02 — Graph Representation in C#

## 1. Adjacency list — most common
Use when the graph is sparse or when traversing neighbors.

~~~csharp
int n = 5;
var graph = new List<int>[n];

for (int i = 0; i < n; i++)
    graph[i] = new List<int>();

int[][] edges = { new[] { 0, 1 }, new[] { 0, 2 }, new[] { 1, 3 } };

foreach (int[] edge in edges)
{
    int u = edge[0], v = edge[1];
    graph[u].Add(v);
    graph[v].Add(u); // remove this line for a directed graph
}
~~~

Space: O(V + E). Iterating all neighbors of u costs O(degree(u)).

## 2. Weighted adjacency list
~~~csharp
var weighted = new List<(int to, int weight)>[n];
for (int i = 0; i < n; i++)
    weighted[i] = new List<(int to, int weight)>();

weighted[0].Add((1, 7));
weighted[1].Add((0, 7)); // undirected edge
~~~

Use a tuple to keep the neighbor and weight together.

## 3. Adjacency matrix
~~~csharp
int[,] matrix = new int[n, n];
matrix[0, 1] = 1;
matrix[1, 0] = 1; // undirected
~~~

Space: O(V²). Checking whether an edge exists is O(1). Iterating all neighbors is O(V). Useful for dense graphs and matrix-form input.

For weighted graphs, store the weight; use a separate convention for “no edge” so that a zero-weight edge is not confused with absence.

## 4. Edge list
~~~csharp
int[][] edges = {
    new[] { 0, 1, 5 },
    new[] { 1, 2, 3 }
}; // from, to, weight
~~~

Useful for sorting edges in Kruskal and Bellman-Ford.

## 5. Directed vs undirected
~~~csharp
// Undirected
graph[u].Add(v);
graph[v].Add(u);

// Directed
graph[u].Add(v);
~~~

Do not add the reverse edge for a directed graph.

## 6. 1-based labels
If vertices are 1..n, allocate n + 1 slots and use indices 1..n. Do not accidentally mix 0-based and 1-based conventions.

## 7. Input with a matrix
Some questions provide an adjacency matrix directly. If matrix[i][j] == 1, an edge exists. For a directed graph, matrix[i][j] and matrix[j][i] may differ.

## 8. Common mistakes
- Not initializing every adjacency list.
- Adding reverse edges to a directed graph.
- Forgetting to add reverse edges to an undirected graph.
- Confusing number of vertices with number of edges.
- Using O(V²) matrix storage for a very large sparse graph.
- Treating a weight of zero as “no edge” without checking the statement.

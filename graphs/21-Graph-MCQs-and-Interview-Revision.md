# 21 — Graph MCQs and Interview Revision

## Part A — MCQs

**1. Which data structure does BFS use?**
- A. Stack
- B. Queue
- C. Heap
- D. Dictionary

**2. Which traversal gives the shortest edge-count path in an unweighted graph?**
- A. DFS
- B. BFS
- C. Kruskal
- D. DSU

**3. What is the adjacency-list traversal complexity?**
- A. O(V²)
- B. O(V + E)
- C. O(E²)
- D. O(log V)

**4. What does a topological ordering require?**
- A. Undirected graph
- B. Complete graph
- C. DAG
- D. Weighted graph

**5. In Kahn's algorithm, which vertices enter the queue initially?**
- A. Out-degree zero
- B. In-degree zero
- C. Highest degree
- D. All vertices

**6. What does a processed count smaller than V indicate in Kahn's algorithm?**
- A. The graph is complete
- B. The graph has a directed cycle
- C. The graph is bipartite
- D. The graph is weighted

**7. Which algorithm handles non-negative weighted shortest paths?**
- A. Dijkstra
- B. DFS
- C. Kruskal
- D. Union-Find

**8. Which shortest-path algorithm can handle negative edges?**
- A. BFS
- B. Dijkstra
- C. Bellman-Ford
- D. Prim

**9. Which algorithm is suitable when every edge weight is 0 or 1?**
- A. 0-1 BFS
- B. Floyd-Warshall only
- C. Kruskal
- D. Binary search

**10. DSU is mainly used for which type of connectivity?**
- A. Directed reachability
- B. Undirected components
- C. Weighted shortest paths
- D. Topological ordering

**11. What is the purpose of path compression?**
- A. Increase tree height
- B. Flatten paths toward the root
- C. Sort edges
- D. Find shortest path

**12. How many edges does a tree with V vertices have?**
- A. V
- B. V + 1
- C. V - 1
- D. V²

**13. Which algorithms are used for MST?**
- A. BFS and DFS
- B. Prim and Kruskal
- C. Dijkstra and Bellman-Ford
- D. Kahn and Tarjan

**14. Can an MST contain negative edge weights?**
- A. No
- B. Yes
- C. Only in directed graphs
- D. Only if V is even

**15. Is an MST the same as a shortest-path tree from a source?**
- A. Always
- B. Never for any graph
- C. No; they optimize different objectives
- D. Only for complete graphs

**16. What is the key state in directed DFS cycle detection?**
- A. In-degree
- B. Three-color state
- C. Edge weight
- D. Component size

**17. What does low[v] > discovery[u] indicate for a DFS tree edge u-v?**
- A. u is a leaf
- B. u-v is a bridge
- C. There is a negative cycle
- D. The graph is bipartite

**18. Why does multi-source BFS enqueue all sources first?**
- A. To sort them
- B. To compute nearest-source distance in one traversal
- C. To find an MST
- D. To detect negative edges

**19. What is the default priority order of C# PriorityQueue?**
- A. Max priority
- B. Min priority
- C. FIFO
- D. LIFO

**20. Which algorithm can find all-pairs shortest paths in O(V³)?**
- A. Floyd-Warshall
- B. Dijkstra once
- C. Prim
- D. DSU

## Part B — Answer key
1. B
2. B
3. B
4. C
5. B
6. B
7. A
8. C
9. A
10. B
11. B
12. C
13. B
14. B
15. C
16. B
17. B
18. B
19. B
20. A

## Part C — Interview questions
1. Explain adjacency list vs adjacency matrix.
2. Why does BFS find shortest paths in an unweighted graph?
3. Why can DFS be used to count connected components?
4. How do you detect a cycle in a directed graph?
5. Why is the parent check needed for undirected DFS cycle detection?
6. Explain Kahn's algorithm and how it detects a cycle.
7. Why does Dijkstra fail with negative weights?
8. Explain stale entries in a priority queue.
9. Explain path compression and union by size.
10. Compare Prim and Kruskal.
11. Explain the difference between an MST and a shortest-path tree.
12. What is a bridge? Explain the low-link condition.
13. What is multi-source BFS?
14. When is 0-1 BFS preferable to Dijkstra?
15. How do you model a grid as a graph?

## Part D — 10-minute revision
- BFS = queue; DFS = stack/recursion.
- Unweighted shortest path = BFS.
- DAG ordering = topological sort.
- Directed cycle = DFS colors or Kahn.
- Non-negative weighted shortest path = Dijkstra.
- Negative weights = Bellman-Ford.
- 0/1 weights = 0-1 BFS.
- Connectivity = DSU.
- MST = Prim/Kruskal.
- Bridge = low[child] > discovery[parent].
- Grid is an implicit graph.
- Multi-source BFS starts with all sources in the queue.

## Part E — Advanced MCQs

**21. What is a strongly connected component in a directed graph?**
- A. A set where every vertex can reach every other vertex
- B. A set with no outgoing edges
- C. A minimum spanning tree
- D. A set of vertices with equal degree

**22. For a non-root DFS vertex u, when is u an articulation point?**
- A. For every child v, low[v] > discovery[u]
- B. If at least one DFS child v has low[v] >= discovery[u]
- C. If low[u] = 0
- D. If u has degree one

**23. When is a DFS tree edge u-v a bridge?**
- A. low[v] >= discovery[u]
- B. low[v] < discovery[u]
- C. low[v] > discovery[u]
- D. discovery[v] = 0

**24. Which shortest-path method works on a DAG even when some edges are negative?**
- A. Dijkstra
- B. Topological relaxation
- C. Prim
- D. BFS

**25. A directed Eulerian path using E edges contains how many vertices in its route?**
- A. E - 1
- B. E
- C. E + 1
- D. V + E

## Part F — Advanced answer key

21. A
22. B
23. C
24. B
25. C

## Part G — Additional interview questions

16. What is a strongly connected component? Explain Kosaraju's two passes.
17. What does discovery time represent in Tarjan's algorithm?
18. Explain the difference between the bridge and articulation-point low-link conditions.
19. Why should a multigraph low-link implementation track the parent edge ID?
20. Why can topological relaxation handle negative edges in a DAG?
21. What does Hierholzer's algorithm construct?


## Part H — Additional graph MCQs (26–35)

**26. How many centers can a tree have?**
- A. Exactly one
- B. Exactly two
- C. One or two
- D. Any number

**27. In Evaluate Division, if a / b = x, what is b / a?**
- A. x
- B. 1 / x
- C. x²
- D. -x

**28. What two conditions characterize an undirected tree?**
- A. Connected and n - 1 edges
- B. Disconnected and n edges
- C. Directed and acyclic
- D. Weighted and connected

**29. In Redundant Connection II, why is a two-parent case checked before DSU?**
- A. To identify the two candidate incoming edges
- B. To sort by weight
- C. To run Dijkstra
- D. To count shortest paths

**30. How many states can a bitmask over n vertices represent?**
- A. n
- B. n²
- C. 2ⁿ
- D. n!

**31. In a chain-reaction bomb graph, edge i→j means:**
- A. j can trigger i
- B. bomb i can trigger bomb j
- C. i and j have equal radius
- D. i and j are in the same undirected component

**32. Floyd-Warshall's time complexity is:**
- A. O(V + E)
- B. O(V log V)
- C. O(V²)
- D. O(V³)

**33. What does one level of Kahn BFS represent in Parallel Courses?**
- A. One semester
- B. One connected component
- C. One MST edge
- D. One shortest path

**34. In a DAG, which vertices must be included in a minimum starting set that reaches all nodes?**
- A. Sinks
- B. In-degree-zero vertices
- C. Highest-degree vertices
- D. All vertices

**35. A component with S stones allows at most how many removals?**
- A. S
- B. S + 1
- C. S - 1
- D. 1

### Part I — Additional answer key
26. C
27. B
28. A
29. A
30. C
31. B
32. D
33. A
34. B
35. C

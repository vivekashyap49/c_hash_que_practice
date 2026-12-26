# 13 — Graph Mock Tests

Try each test without looking at the answer key. Write code in C#.

## Mock Test 1 — Fundamentals

**Q1.** An undirected graph has 6 vertices and edges [[0,1],[1,2],[3,4]]. How many connected components?

**Q2.** Which traversal guarantees the minimum number of edges from a source in an unweighted graph?

**Q3.** A directed graph has a cycle. Can it have a topological ordering?

**Q4.** Which structure is used by BFS?

**Q5.** If a graph has V vertices and is a tree, how many edges does it have?

**Q6.** What is the time complexity of BFS using an adjacency list?

## Mock Test 2 — Algorithm selection

**Q1.** Edge weights are non-negative and vary. Which shortest-path algorithm?

**Q2.** Edge weights can be negative. Which single-source algorithm can handle them and detect a reachable negative cycle?

**Q3.** Every edge weight is 0 or 1. Which shortest-path pattern?

**Q4.** Need minimum total cost to connect all vertices. Which family of algorithms?

**Q5.** Need to merge connected components after processing undirected edges. Which data structure?

**Q6.** Need an order satisfying prerequisite edges. Which algorithm?

## Mock Test 3 — Coding prompts

1. Count islands in a 2D grid.
2. Determine whether all courses can be completed.
3. Return the shortest path length in a binary matrix with eight directions.
4. Find the minimum network delay from a source.
5. Detect a redundant undirected edge.
6. Find minimum cost to connect all points.

## Answer key

### Test 1
1. 3 components: {0,1,2}, {3,4}, {5}.
2. BFS.
3. No.
4. Queue.
5. V - 1.
6. O(V + E).

### Test 2
1. Dijkstra.
2. Bellman-Ford.
3. 0-1 BFS.
4. Minimum spanning tree (Prim or Kruskal).
5. DSU / Union-Find.
6. Topological sorting.

### Test 3 — Expected patterns
1. DFS/BFS; mark every land cell once.
2. Kahn's algorithm or DFS cycle detection.
3. BFS with eight directions.
4. Dijkstra.
5. DSU; first failed union identifies the redundant edge.
6. Prim or Kruskal.

## Self-evaluation
- 90–100%: move to advanced graph problems.
- 70–89%: revise the patterns behind mistakes.
- Below 70%: repeat BFS, DFS, cycle detection and adjacency-list construction before advanced algorithms.


## Mock Test 4 — Advanced graph selection

**Q1.** A tree's minimum-height roots can be found by:
- A. Dijkstra
- B. Repeatedly removing leaves
- C. Floyd-Warshall
- D. Bellman-Ford

**Q2.** For a / b = 3, what edge weights should a weighted graph store?
- A. a→b = 3 and b→a = 1/3
- B. a→b = 3 and b→a = 3
- C. Both edges = 1
- D. Only a→b = 3

**Q3.** An undirected graph is a tree if it is connected and has:
- A. V edges
- B. V + 1 edges
- C. V - 1 edges
- D. E - 1 edges

**Q4.** Redundant Connection II first checks for:
- A. Negative edge weights
- B. A node with two parents
- C. A shortest path
- D. A bridge

**Q5.** Shortest Path Visiting All Nodes uses which state?
- A. Only current vertex
- B. Current vertex and visited bitmask
- C. Only in-degree
- D. Only distance array

**Q6.** Bomb reachability is directed because:
- A. All bombs have equal radius
- B. One bomb's radius may reach another, but not vice versa
- C. Every bomb is connected to every other
- D. The graph is a tree

**Q7.** Floyd-Warshall computes:
- A. Minimum spanning tree
- B. All-pairs shortest paths
- C. Connected components only
- D. Topological order

**Q8.** In Parallel Courses, one BFS level represents:
- A. One edge
- B. One semester
- C. One connected component
- D. One shortest path

**Q9.** In a DAG, a minimum starting set that reaches all vertices consists of:
- A. All sinks
- B. All vertices with in-degree zero
- C. All vertices with out-degree zero
- D. One arbitrary vertex

**Q10.** If a connected component contains S stones, the maximum removable stones from that component is:
- A. S
- B. S + 1
- C. S - 1
- D. 1

### Mock Test 4 — Answer key
1. B
2. A
3. C
4. B
5. B
6. B
7. B
8. B
9. B
10. C

### P3 coding mini-mock

1. Evaluate Division: equations = [[a,b],[b,c]], values = [2.0,3.0], query = [a,c]. Expected: 6.0.
2. Minimum Height Trees: n = 4, edges = [[1,0],[1,2],[1,3]]. Expected roots: [1].
3. Parallel Courses: n = 3, relations = [[1,3],[2,3]]. Expected semesters: 2.
4. Graph Valid Tree: n = 5, edges = [[0,1],[0,2],[0,3],[1,4]]. Expected: true.

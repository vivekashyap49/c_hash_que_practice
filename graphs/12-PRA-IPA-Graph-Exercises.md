# 12 — PRA / IPA-Style Graph Coding Exercises in C#

These are beginner-to-intermediate exercises for learning graph concepts in assessment conditions. They are practice prompts, not verified questions from a specific TCS assessment.

## Exercise 1 — Build an Undirected Graph
Given n vertices and an edge list, build and return an adjacency list.
- Input: n and edges.
- Output: List<int>[].
- Check: every undirected edge must appear in both endpoint lists.

## Exercise 2 — Count Connected Components
Given n vertices and an undirected edge list, return the number of connected components.
- Expected pattern: DFS/BFS or DSU.
- Edge cases: no edges, one vertex, disconnected graph.

## Exercise 3 — Check Path Exists
Given n, edges, source and destination, return true if a path exists.
- Expected pattern: BFS/DFS.
- Edge cases: source equals destination, disconnected nodes.

## Exercise 4 — Count Islands
Given a grid of '1' and '0', count connected islands using four-direction movement.
- Expected pattern: DFS/BFS.
- Edge cases: empty grid, all water, all land, diagonal-only contact.

## Exercise 5 — Shortest Distance in an Unweighted Graph
Return the minimum number of edges from source to destination, or -1 if unreachable.
- Expected pattern: BFS distance array.

## Exercise 6 — Detect a Cycle in an Undirected Graph
Return true if the graph contains a cycle.
- Expected pattern: DFS with parent or DSU.
- Edge case: disconnected graph.

## Exercise 7 — Course Completion
Given course prerequisites, determine whether all courses can be completed.
- Expected pattern: Kahn's algorithm or DFS colors.
- Edge case: self-dependency.

## Exercise 8 — Return a Course Order
Return any valid topological ordering, or an empty array if a cycle exists.
- Expected pattern: Kahn's algorithm.

## Exercise 9 — Check Bipartite
Return true if vertices can be colored with two colors so no adjacent vertices share a color.
- Expected pattern: BFS/DFS coloring.
- Edge case: disconnected graph and self-loop.

## Exercise 10 — Shortest Path in a Weighted Graph
Given non-negative weighted edges, return shortest distances from source.
- Expected pattern: Dijkstra with PriorityQueue.
- Edge case: unreachable vertices and zero-weight edges.

## Exercise 11 — Count Network Components with DSU
Process union operations and report the number of components after each operation.
- Expected pattern: DSU with path compression and union by size.

## Exercise 12 — Minimum Cost to Connect All Nodes
Return the MST weight or -1 if the graph is disconnected.
- Expected pattern: Kruskal + DSU or Prim.

## Exercise 13 — Multi-Source Grid Distance
Given several source cells, return distance to the nearest source for every reachable cell.
- Expected pattern: multi-source BFS.

## Exercise 14 — Minimum Direction Changes
In a grid, moving in the indicated direction costs 0 and changing direction costs 1.
- Expected pattern: 0-1 BFS.

## Exercise 15 — Graph Viva Questions
Explain:
1. BFS vs DFS.
2. Directed vs undirected graph.
3. Adjacency list vs matrix.
4. Why BFS gives shortest paths in an unweighted graph.
5. Why Dijkstra fails with negative edges.
6. What DSU Find and Union do.
7. What a topological ordering means.
8. Difference between MST and shortest-path tree.

## Suggested assessment method
Attempt each coding exercise in 20–30 minutes. Use the exact function signature provided by the platform. Compile and test boundary cases; do not rely only on a dry run.

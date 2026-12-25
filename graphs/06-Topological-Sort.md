# 06 — Topological Sorting

## 1. What is topological order?
A topological ordering is a linear ordering of vertices in a directed acyclic graph (DAG) such that for every edge u -> v, u appears before v.

It exists only for a DAG.

Examples: course prerequisites, build dependencies and task ordering.

## 2. Kahn's algorithm — BFS with in-degree
1. Calculate in-degree of every vertex.
2. Enqueue all vertices with in-degree zero.
3. Remove a vertex, append it to the order.
4. Decrease in-degree of each outgoing neighbor.
5. Enqueue a neighbor when its in-degree becomes zero.
6. If output count is less than V, a cycle exists.

~~~csharp
public int[] TopologicalSort(int n, List<int>[] graph)
{
    int[] indegree = new int[n];

    for (int u = 0; u < n; u++)
        foreach (int v in graph[u])
            indegree[v]++;

    var queue = new Queue<int>();
    for (int i = 0; i < n; i++)
        if (indegree[i] == 0)
            queue.Enqueue(i);

    var order = new List<int>();

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();
        order.Add(node);

        foreach (int next in graph[node])
        {
            indegree[next]--;
            if (indegree[next] == 0)
                queue.Enqueue(next);
        }
    }

    return order.Count == n ? order.ToArray() : Array.Empty<int>();
}
~~~

Time O(V + E), space O(V).

## 3. Build edges from prerequisites
If prerequisites[i] = [course, prerequisite], the directed edge is prerequisite -> course.

~~~csharp
graph[prerequisite].Add(course);
indegree[course]++;
~~~

Reverse direction is a common bug.

## 4. DFS topological sort
Run DFS and append a vertex after all its outgoing neighbors are processed (postorder). Reverse the final list. Use three-state cycle detection; if a back edge is found, there is no valid ordering.

## 5. When there can be multiple valid answers
Any valid topological order is accepted unless the question specifies a tie-break rule. If the smallest available vertex must come first, use a min-priority queue instead of a normal queue.

## 6. Grouped topological sorting
Some problems require both:
- Items within each group to respect item dependencies.
- Every group's items to appear contiguously.

Build a group-level graph and an item-level graph, topologically sort groups, then topologically sort the items inside each group.

## 7. Common mistakes
- Adding prerequisite edges in the wrong direction.
- Forgetting duplicate edges can inflate in-degree.
- Returning a partial order when a cycle exists.
- Assuming every directed graph has a topological order.
- Using topological sort on an undirected graph.

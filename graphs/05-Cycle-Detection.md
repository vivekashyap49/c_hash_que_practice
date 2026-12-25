# 05 — Cycle Detection

Cycle detection depends on whether the graph is directed or undirected.

## 1. Undirected graph — DFS with parent
When visiting a neighbor that is already visited and is not the parent, a cycle exists.

~~~csharp
bool HasCycleUndirected(int node, int parent,
    List<int>[] graph, bool[] visited)
{
    visited[node] = true;

    foreach (int next in graph[node])
    {
        if (!visited[next])
        {
            if (HasCycleUndirected(next, node, graph, visited))
                return true;
        }
        else if (next != parent)
        {
            return true;
        }
    }

    return false;
}
~~~

For multigraphs with parallel edges, a parent-vertex check can be insufficient. Track the parent edge ID instead.

## 2. Directed graph — recursion colors
Use three states:
- 0 = unvisited.
- 1 = currently in recursion path (visiting).
- 2 = fully processed.

An edge to a state-1 vertex is a back edge and proves a cycle.

~~~csharp
bool HasCycleDirected(int node, List<int>[] graph, int[] state)
{
    state[node] = 1;

    foreach (int next in graph[node])
    {
        if (state[next] == 1) return true;

        if (state[next] == 0 &&
            HasCycleDirected(next, graph, state))
            return true;
    }

    state[node] = 2;
    return false;
}
~~~

Call it from every unvisited vertex.

## 3. Directed cycle detection with Kahn's algorithm
A directed graph is acyclic if topological sorting processes all V vertices. If processed count is smaller than V, a cycle exists.

## 4. Undirected cycle detection with DSU
For every edge (u, v), try to union the components:
- If u and v are already in the same component, this edge closes a cycle.
- Otherwise merge their components.

This applies to undirected graphs.

## 5. Which method should you use?

| Graph / task | Technique |
|---|---|
| Undirected graph | DFS with parent or DSU |
| Directed graph | DFS colors |
| Directed dependency graph | Kahn topological sort |
| Redundant edge in an undirected tree | DSU |

## 6. Common mistakes
- Using the undirected parent rule on a directed graph.
- Treating every visited neighbor in directed DFS as a cycle; only a recursion-stack (state 1) neighbor proves a back edge.
- Not checking all components.
- Forgetting parallel edges in undirected multigraphs.

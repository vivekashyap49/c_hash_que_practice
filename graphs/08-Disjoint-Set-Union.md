# 08 — Disjoint Set Union (DSU / Union-Find)

## 1. Purpose
DSU maintains a collection of disjoint sets and supports:
- Find(x): identify the representative/root of x's set.
- Union(a, b): merge the sets containing a and b.
- Connected(a, b): check whether both are in the same set.

Use it for undirected connectivity, cycle detection, Kruskal's MST and grouping problems.

## 2. Optimizations
- **Path compression:** during Find, make visited nodes point directly to the root.
- **Union by size/rank:** attach the smaller tree under the larger tree.

Together, operations take almost O(1) amortized time, formally O(α(n)).

## 3. Complete C# DSU
~~~csharp
public class DSU
{
    private readonly int[] parent;
    private readonly int[] size;
    public int Components { get; private set; }

    public DSU(int n)
    {
        parent = new int[n];
        size = new int[n];
        Components = n;

        for (int i = 0; i < n; i++)
        {
            parent[i] = i;
            size[i] = 1;
        }
    }

    public int Find(int x)
    {
        if (parent[x] != x)
            parent[x] = Find(parent[x]);

        return parent[x];
    }

    public bool Union(int a, int b)
    {
        int rootA = Find(a);
        int rootB = Find(b);

        if (rootA == rootB) return false;

        if (size[rootA] < size[rootB])
            (rootA, rootB) = (rootB, rootA);

        parent[rootB] = rootA;
        size[rootA] += size[rootB];
        Components--;
        return true;
    }

    public bool Connected(int a, int b)
    {
        return Find(a) == Find(b);
    }
}
~~~

## 4. Cycle detection in an undirected graph
For each edge (u, v):
- If Union(u, v) returns false, u and v were already connected; the edge forms a cycle.
- Otherwise continue.

## 5. Number of components
Initialize DSU with n components. Each successful Union decreases Components by one.

## 6. Dynamic islands
For an initially-water grid, activate a cell when land is added. Mark active cells and union with active neighbors. Count increases on activation and decreases for every successful union.

## 7. DSU limitations
- Standard DSU handles undirected connectivity, not directed reachability.
- It does not directly provide shortest paths.
- It does not support arbitrary deletions easily.
- It does not tell the actual path; it only identifies components.

## 8. Common mistakes
- Calling Union and forgetting that it may return false.
- Forgetting to decrement component count only on successful merges.
- Mixing 0-based and 1-based node IDs.
- Using DSU for directed cycle detection.

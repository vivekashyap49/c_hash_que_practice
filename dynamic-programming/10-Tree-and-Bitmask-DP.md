# 10 — Tree DP and Bitmask DP

These are advanced patterns. Learn the state design before attempting the implementation.

## 1. Tree DP
A tree state is often computed from child states using DFS.

**House Robber III**
For each node, return two values:
- rob: maximum amount if this node is robbed.
- skip: maximum amount if this node is skipped.

Transitions:
- rob = node.val + left.skip + right.skip
- skip = max(left.rob,left.skip) + max(right.rob,right.skip)

~~~csharp
public int Rob(TreeNode root)
{
    int[] Dfs(TreeNode node)
    {
        if (node == null) return new int[] { 0, 0 };

        int[] left = Dfs(node.left);
        int[] right = Dfs(node.right);

        int rob = node.val + left[1] + right[1];
        int skip = Math.Max(left[0], left[1]) +
                   Math.Max(right[0], right[1]);

        return new int[] { rob, skip };
    }

    int[] result = Dfs(root);
    return Math.Max(result[0], result[1]);
}
~~~
The array indices are [rob, skip]. Time O(n), recursion stack O(height).

## 2. Bitmask DP
A bitmask represents a subset of up to roughly 20–22 items using an integer. Bit i is 1 if item i is selected.

Useful operations:
~~~csharp
bool selected = (mask & (1 << i)) != 0;
int nextMask = mask | (1 << i);
int withoutI = mask & ~(1 << i);
~~~

## 3. Can I Win — #464
State is the used-number bitmask. The current player wins if they can choose a number that reaches the target immediately or leaves the opponent in a losing state.

Memoize each mask. This is feasible for the problem's small maximum choice count.

## 4. Traveling Salesperson style DP
A common state is `dp[mask][last]`: minimum cost to visit the set of vertices represented by mask and finish at last. Transition by adding one unvisited vertex.

Time is typically O(n² 2^n), so this is suitable only for small n.

## 5. Tree DP vs graph DP
Tree DP relies on acyclic parent-child structure. General graphs may contain cycles and need different state handling, topological ordering, shortest-path algorithms or subset DP.

## 6. When to use bitmask DP
- The number of entities is small.
- The state depends on which subset has already been selected.
- A plain index does not contain enough information.
- A subset mask makes transitions compact.

## 7. Risks
- 1 << n overflows or becomes invalid for large n.
- Memory O(n × 2^n) grows quickly.
- Recursion may revisit states unless memoized.
- The current player's turn is often derivable from the number of set bits; avoid storing redundant state.


## 8. Binary Tree Maximum Path Sum — #124

This is another postorder tree DP, but its return value and global answer have different meanings.

For each node:
- Return to the parent: node value plus the larger non-negative gain from one child.
- Update the global answer: node value plus non-negative gains from both children.

The path returned to a parent cannot branch into two children. The global path can pass through the current node and include both sides.

~~~csharp
public int MaxPathSum(TreeNode root)
{
    if (root == null)
        return 0;

    int best = int.MinValue;

    int Dfs(TreeNode node)
    {
        if (node == null)
            return 0;

        int left = Math.Max(0, Dfs(node.left));
        int right = Math.Max(0, Dfs(node.right));

        best = Math.Max(best, node.val + left + right);

        return node.val + Math.Max(left, right);
    }

    Dfs(root);
    return best;
}
~~~

Time O(n), recursion stack O(height). Initializing best to int.MinValue is important when every node is negative.

More worked examples:
- [House Robber III and Binary Tree Maximum Path Sum](21-P4-Additional-DP-Solutions.md), questions 61–62.
- [Unique Paths III](21-P4-Additional-DP-Solutions.md), question 66: a grid state is (current cell, visited mask).
- [Maximize Score After N Operations](21-P4-Additional-DP-Solutions.md), question 70: a mask records which numbers have already been paired.

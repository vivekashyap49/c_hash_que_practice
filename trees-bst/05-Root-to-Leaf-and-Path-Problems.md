# 05 — Root-to-Leaf and Path Problems

## 1. Root-to-leaf path
A root-to-leaf path starts at root and ends at a node with no children.

## 2. Path Sum — LC 112
Subtract the current node value from the remaining target. Only accept the target when a leaf is reached.
~~~csharp
public bool HasPathSum(TreeNode root, int targetSum)
{
    if (root == null) return false;

    if (root.left == null && root.right == null)
        return root.val == targetSum;

    int remaining = targetSum - root.val;
    return HasPathSum(root.left, remaining) ||
           HasPathSum(root.right, remaining);
}
~~~

## 3. Path Sum II — LC 113
Maintain a current path. Copy it when a matching leaf is reached; remove the current node before returning.
~~~csharp
public IList<IList<int>> PathSum(TreeNode root, int targetSum)
{
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(TreeNode node, long sum)
    {
        if (node == null) return;

        path.Add(node.val);
        sum += node.val;

        if (node.left == null && node.right == null && sum == targetSum)
            answer.Add(new List<int>(path));
        else
        {
            Dfs(node.left, sum);
            Dfs(node.right, sum);
        }

        path.RemoveAt(path.Count - 1);
    }

    Dfs(root, 0);
    return answer;
}
~~~

## 4. Binary Tree Paths — LC 257
Build a string path from root to every leaf. Use StringBuilder or a path list; ensure branch state is restored.

## 5. Maximum Path Sum — LC 124
A path may start and end at any nodes, but cannot branch. At each node:
- Best one-sided gain = node value + max(0, left gain, right gain).
- Candidate path through node = node value + max(0,left) + max(0,right).
Track the global maximum.

## 6. Good nodes — LC 1448
A node is good if no ancestor has a greater value. Pass the maximum value seen along the path.

## 7. Negative values
Do not initialize maximum path sum to zero; an all-negative tree would incorrectly return zero. Initialize to int.MinValue or an equivalent safe value.

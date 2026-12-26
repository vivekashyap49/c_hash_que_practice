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


## 8. Do not confuse three path definitions

| Problem type | Start | End |
|---|---|---|
| Root-to-leaf | Must be root | Must be leaf |
| Any downward path | May start at any node | Must move only to descendants |
| Any tree path | Any node | Any node; may turn once at an LCA |

LC 112 and LC 113 require root-to-leaf paths. LC 437 counts downward paths that may start below the root. LC 124 allows a path to start and end anywhere.

## 9. Sum Root to Leaf Numbers — LC 129

Each root-to-leaf path represents a number. If the current prefix is x and current node value is d, the next prefix is 10*x + d. Add the number only when a leaf is reached. See the complete C# implementation in the P3 solution file.

## 10. Path Sum III — LC 437

A prefix-sum dictionary counts how many earlier prefixes produce the target difference:
- currentPrefix = previousPrefix + node.val
- wantedPrefix = currentPrefix - target
- number of valid paths ending here = frequency[wantedPrefix]

Add the current prefix before visiting children and remove it after both children return. This ensures the dictionary describes only the current root-to-node path.

## 11. Maximum Path Sum — LC 124

A path cannot branch. A node may use both left and right gains to update the global answer, but when returning to its parent it can return only one side. Negative child gains are ignored with max(0, gain). Initialize the global best to int.MinValue so an all-negative tree is handled.

## 12. Path list and StringBuilder state

For a List<int> path:
- Add current value.
- Explore children.
- Remove the last value.

For StringBuilder:
- Save old Length.
- Append current segment.
- Explore.
- Restore Length to old value.

When saving a completed answer, copy the list or convert the builder to a string. Do not store a mutable object that will be changed by later recursion.

## 13. Overflow

Use long for accumulated path sums if node values and tree depth can make an int overflow. Check the exact problem constraints before choosing a return type.

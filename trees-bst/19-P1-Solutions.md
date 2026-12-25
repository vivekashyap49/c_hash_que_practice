# 19 — P1 Solutions: Questions 11–20

These solutions cover alternate BFS patterns, path tracking, LCA, tree DP and reconstruction.

## 11. Binary Tree Zigzag Level Order Traversal — LC 103
**Idea:** BFS as usual; write each level left-to-right or right-to-left.
~~~csharp
public IList<IList<int>> ZigzagLevelOrder(TreeNode root)
{
    var result = new List<IList<int>>();
    if (root == null) return result;

    var queue = new Queue<TreeNode>();
    queue.Enqueue(root);
    bool leftToRight = true;

    while (queue.Count > 0)
    {
        int size = queue.Count;
        int[] level = new int[size];

        for (int i = 0; i < size; i++)
        {
            TreeNode node = queue.Dequeue();
            int index = leftToRight ? i : size - 1 - i;
            level[index] = node.val;

            if (node.left != null) queue.Enqueue(node.left);
            if (node.right != null) queue.Enqueue(node.right);
        }

        result.Add(level.ToList());
        leftToRight = !leftToRight;
    }

    return result;
}
~~~

## 12. Populating Next Right Pointers — LC 116
**Idea:** the tree is perfect. Connect left to right sibling, and right to next node's left child.
~~~csharp
public Node Connect(Node root)
{
    if (root == null) return null;

    Node levelStart = root;

    while (levelStart.left != null)
    {
        Node current = levelStart;

        while (current != null)
        {
            current.left.next = current.right;

            if (current.next != null)
                current.right.next = current.next.left;

            current = current.next;
        }

        levelStart = levelStart.left;
    }

    return root;
}
~~~
LeetCode supplies the separate Node class for this problem.

## 13. Path Sum — LC 112
**Idea:** target must be reached at a leaf, not at any intermediate node.
~~~csharp
public bool HasPathSum(TreeNode root, int targetSum)
{
    bool Dfs(TreeNode node, long remaining)
    {
        if (node == null) return false;

        if (node.left == null && node.right == null)
            return node.val == remaining;

        return Dfs(node.left, remaining - node.val) ||
               Dfs(node.right, remaining - node.val);
    }

    return Dfs(root, targetSum);
}
~~~

## 14. Path Sum II — LC 113
**Idea:** collect a copy of the current path when a matching leaf is found.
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

        if (node.left == null && node.right == null)
        {
            if (sum == targetSum)
                answer.Add(new List<int>(path));
        }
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

## 15. Binary Tree Paths — LC 257
**Idea:** maintain a StringBuilder and restore its previous length after each branch.
~~~csharp
public IList<string> BinaryTreePaths(TreeNode root)
{
    var result = new List<string>();
    if (root == null) return result;

    var path = new System.Text.StringBuilder();

    void Dfs(TreeNode node)
    {
        if (node == null) return;

        int oldLength = path.Length;
        if (oldLength > 0) path.Append("->");
        path.Append(node.val);

        if (node.left == null && node.right == null)
            result.Add(path.ToString());
        else
        {
            Dfs(node.left);
            Dfs(node.right);
        }

        path.Length = oldLength;
    }

    Dfs(root);
    return result;
}
~~~

## 16. Count Good Nodes in Binary Tree — LC 1448
**Idea:** carry the maximum value seen from root to current node.
~~~csharp
public int GoodNodes(TreeNode root)
{
    int Dfs(TreeNode node, int maxSoFar)
    {
        if (node == null) return 0;

        int count = node.val >= maxSoFar ? 1 : 0;
        int nextMax = Math.Max(maxSoFar, node.val);

        return count +
               Dfs(node.left, nextMax) +
               Dfs(node.right, nextMax);
    }

    return root == null ? 0 : Dfs(root, int.MinValue);
}
~~~

## 17. Lowest Common Ancestor of a Binary Tree — LC 236
**Idea:** if both subtrees return a target, current node is the split point.
~~~csharp
public TreeNode LowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q)
{
    if (root == null || root == p || root == q)
        return root;

    TreeNode left = LowestCommonAncestor(root.left, p, q);
    TreeNode right = LowestCommonAncestor(root.right, p, q);

    if (left != null && right != null)
        return root;

    return left ?? right;
}
~~~
The original problem guarantees both nodes are present.

## 18. Binary Tree Maximum Path Sum — LC 124
**Idea:** return the best one-sided gain to parent, but update global answer with a path that may use both children.
~~~csharp
public int MaxPathSum(TreeNode root)
{
    int best = int.MinValue;

    int Gain(TreeNode node)
    {
        if (node == null) return 0;

        int left = Math.Max(0, Gain(node.left));
        int right = Math.Max(0, Gain(node.right));

        best = Math.Max(best, node.val + left + right);

        return node.val + Math.Max(left, right);
    }

    Gain(root);
    return best;
}
~~~

## 19. Construct Binary Tree from Preorder and Inorder — LC 105
**Idea:** preorder gives root first; inorder splits left and right subtrees. Assumes unique values.
~~~csharp
public TreeNode BuildTree(int[] preorder, int[] inorder)
{
    var positions = new Dictionary<int, int>();
    for (int i = 0; i < inorder.Length; i++)
        positions[inorder[i]] = i;

    int preIndex = 0;

    TreeNode Build(int left, int right)
    {
        if (left > right) return null;

        int value = preorder[preIndex++];
        var node = new TreeNode(value);
        int mid = positions[value];

        node.left = Build(left, mid - 1);
        node.right = Build(mid + 1, right);
        return node;
    }

    return Build(0, inorder.Length - 1);
}
~~~

## 20. Construct Binary Tree from Inorder and Postorder — LC 106
**Idea:** postorder gives root last. When reading backwards, build right subtree before left. Assumes unique values.
~~~csharp
public TreeNode BuildTree(int[] inorder, int[] postorder)
{
    var positions = new Dictionary<int, int>();
    for (int i = 0; i < inorder.Length; i++)
        positions[inorder[i]] = i;

    int postIndex = postorder.Length - 1;

    TreeNode Build(int left, int right)
    {
        if (left > right) return null;

        int value = postorder[postIndex--];
        var node = new TreeNode(value);
        int mid = positions[value];

        node.right = Build(mid + 1, right);
        node.left = Build(left, mid - 1);
        return node;
    }

    return Build(0, inorder.Length - 1);
}
~~~

## P1 mastery checklist
- Know BFS level boundaries.
- Track path state and restore it.
- Distinguish LCA in a general tree from LCA in a BST.
- Explain why maximum path sum returns only one branch upward.
- Build trees using traversal index maps.

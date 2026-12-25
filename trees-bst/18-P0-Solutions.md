# 18 — P0 Solutions: Questions 1–10

These are the essential traversal and tree-property patterns. LeetCode provides TreeNode.

## 1. Maximum Depth of Binary Tree — LC 104
**Idea:** height = 1 + maximum child height. Time O(n), stack O(h).
~~~csharp
public int MaxDepth(TreeNode root)
{
    if (root == null) return 0;
    return 1 + Math.Max(MaxDepth(root.left), MaxDepth(root.right));
}
~~~

## 2. Same Tree — LC 100
**Idea:** both nodes must be null together, or have equal values and matching left/right subtrees. Time O(n).
~~~csharp
public bool IsSameTree(TreeNode p, TreeNode q)
{
    if (p == null || q == null)
        return p == q;

    return p.val == q.val &&
           IsSameTree(p.left, q.left) &&
           IsSameTree(p.right, q.right);
}
~~~

## 3. Invert Binary Tree — LC 226
**Idea:** swap left and right children at every node. Time O(n).
~~~csharp
public TreeNode InvertTree(TreeNode root)
{
    if (root == null) return null;

    TreeNode temp = root.left;
    root.left = root.right;
    root.right = temp;

    InvertTree(root.left);
    InvertTree(root.right);

    return root;
}
~~~

## 4. Symmetric Tree — LC 101
**Idea:** compare mirror pairs: left of one side with right of the other. Time O(n).
~~~csharp
public bool IsSymmetric(TreeNode root)
{
    bool Mirror(TreeNode a, TreeNode b)
    {
        if (a == null || b == null)
            return a == b;

        return a.val == b.val &&
               Mirror(a.left, b.right) &&
               Mirror(a.right, b.left);
    }

    return Mirror(root, root);
}
~~~

## 5. Diameter of Binary Tree — LC 543
**Idea:** postorder height; at every node update leftHeight + rightHeight. Diameter is measured in edges. Time O(n).
~~~csharp
public int DiameterOfBinaryTree(TreeNode root)
{
    int diameter = 0;

    int Height(TreeNode node)
    {
        if (node == null) return 0;

        int left = Height(node.left);
        int right = Height(node.right);

        diameter = Math.Max(diameter, left + right);
        return 1 + Math.Max(left, right);
    }

    Height(root);
    return diameter;
}
~~~

## 6. Balanced Binary Tree — LC 110
**Idea:** return -1 when a subtree is unbalanced; otherwise return its height. Time O(n).
~~~csharp
public bool IsBalanced(TreeNode root)
{
    int Height(TreeNode node)
    {
        if (node == null) return 0;

        int left = Height(node.left);
        if (left == -1) return -1;

        int right = Height(node.right);
        if (right == -1) return -1;

        if (Math.Abs(left - right) > 1)
            return -1;

        return 1 + Math.Max(left, right);
    }

    return Height(root) != -1;
}
~~~

## 7. Binary Tree Level Order Traversal — LC 102
**Idea:** queue + fixed levelSize. Time O(n), queue O(w).
~~~csharp
public IList<IList<int>> LevelOrder(TreeNode root)
{
    var result = new List<IList<int>>();
    if (root == null) return result;

    var queue = new Queue<TreeNode>();
    queue.Enqueue(root);

    while (queue.Count > 0)
    {
        int size = queue.Count;
        var level = new List<int>();

        for (int i = 0; i < size; i++)
        {
            TreeNode node = queue.Dequeue();
            level.Add(node.val);

            if (node.left != null) queue.Enqueue(node.left);
            if (node.right != null) queue.Enqueue(node.right);
        }

        result.Add(level);
    }

    return result;
}
~~~

## 8. Binary Tree Level Order Traversal II — LC 107
**Idea:** collect normal BFS levels, then reverse the level list. Time O(n).
~~~csharp
public IList<IList<int>> LevelOrderBottom(TreeNode root)
{
    var result = new List<IList<int>>();
    if (root == null) return result;

    var queue = new Queue<TreeNode>();
    queue.Enqueue(root);

    while (queue.Count > 0)
    {
        int size = queue.Count;
        var level = new List<int>();

        for (int i = 0; i < size; i++)
        {
            TreeNode node = queue.Dequeue();
            level.Add(node.val);

            if (node.left != null) queue.Enqueue(node.left);
            if (node.right != null) queue.Enqueue(node.right);
        }

        result.Add(level);
    }

    result.Reverse();
    return result;
}
~~~

## 9. Binary Tree Right Side View — LC 199
**Idea:** last node processed at each BFS level is the rightmost visible node. Time O(n).
~~~csharp
public IList<int> RightSideView(TreeNode root)
{
    var result = new List<int>();
    if (root == null) return result;

    var queue = new Queue<TreeNode>();
    queue.Enqueue(root);

    while (queue.Count > 0)
    {
        int size = queue.Count;

        for (int i = 0; i < size; i++)
        {
            TreeNode node = queue.Dequeue();

            if (i == size - 1)
                result.Add(node.val);

            if (node.left != null) queue.Enqueue(node.left);
            if (node.right != null) queue.Enqueue(node.right);
        }
    }

    return result;
}
~~~

## 10. Average of Levels in Binary Tree — LC 637
**Idea:** sum each level using long, then divide by the number of nodes. Time O(n).
~~~csharp
public IList<double> AverageOfLevels(TreeNode root)
{
    var result = new List<double>();
    if (root == null) return result;

    var queue = new Queue<TreeNode>();
    queue.Enqueue(root);

    while (queue.Count > 0)
    {
        int size = queue.Count;
        long sum = 0;

        for (int i = 0; i < size; i++)
        {
            TreeNode node = queue.Dequeue();
            sum += node.val;

            if (node.left != null) queue.Enqueue(node.left);
            if (node.right != null) queue.Enqueue(node.right);
        }

        result.Add((double)sum / size);
    }

    return result;
}
~~~

## P0 mastery checklist
- Know all three DFS traversal orders.
- Implement BFS without mixing levels.
- Explain why diameter uses leftHeight + rightHeight.
- Compute balance in one traversal.
- State time O(n) and auxiliary space O(h) or O(w).

# 06 — Lowest Common Ancestor (LCA)

## 1. Definition
The lowest common ancestor of two nodes p and q is the deepest node that has both p and q as descendants. A node can be a descendant of itself.

## 2. General binary tree — LC 236
Recursive idea:
- If current node is null, p, or q, return it.
- Search left and right.
- If both sides return a non-null node, current node is the LCA.
- Otherwise return whichever side is non-null.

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
The standard LC 236 statement guarantees both nodes exist in the tree.

## 3. BST LCA — LC 235
Use the BST ordering:
- If both target values are smaller, move left.
- If both are larger, move right.
- Otherwise current node is the split point.

~~~csharp
public TreeNode LowestCommonAncestorBst(
    TreeNode root, TreeNode p, TreeNode q)
{
    while (root != null)
    {
        if (p.val < root.val && q.val < root.val)
            root = root.left;
        else if (p.val > root.val && q.val > root.val)
            root = root.right;
        else
            return root;
    }

    return null;
}
~~~

## 4. Node identity vs value
Some problems identify nodes by reference, not merely by value. Follow the statement. For a BST with unique values, value comparisons are normally sufficient.

## 5. Complexity
General binary-tree LCA: O(n) time, O(h) recursion stack.
BST LCA: O(h) time; O(1) auxiliary space in the iterative version.

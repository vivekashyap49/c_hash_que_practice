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


## 6. Why the recursive LCA algorithm works

The recursive function returns one of three useful outcomes:
- null: neither target has been found in this subtree.
- p or q: this subtree contains one target.
- current node: both targets are found in separate branches, or current node is one target and the other is below it.

If left and right are both non-null, current node is the lowest split point. If only one side is non-null, propagate that result upward.

## 7. Important assumption: do both nodes exist?

The short LC 236 solution assumes p and q are guaranteed to exist. If a custom problem does not guarantee this, the returned non-null node may be only one target, not a true LCA. In that version, track whether both targets were found or perform a presence check.

## 8. LCA when parent pointers are given

If each node has a parent reference:
1. Walk from p to root and add every ancestor to a HashSet.
2. Walk from q to root.
3. The first node from q's path found in the set is the LCA.

Time O(h), auxiliary space O(h).

## 9. LCA in a BST vs general binary tree

| General binary tree | BST |
|---|---|
| No ordering guarantee | Ordering invariant |
| May need to search both subtrees | Can discard one side |
| O(n) time | O(h) time |
| Reference identity may matter | Unique values often permit value comparison |

## 10. Common mistakes

- Returning the first matching value when the task asks for a node reference.
- Comparing values when duplicates exist and node identity matters.
- Assuming targets are present when the prompt does not guarantee it.
- Using BST ordering on a general binary tree.
- Confusing LCA with the parent of one of the targets in every case.

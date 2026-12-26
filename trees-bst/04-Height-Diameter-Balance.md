# 04 — Height, Diameter and Balance

## 1. Maximum depth
A common node-count convention:
- Null tree has depth 0.
- A leaf has depth 1.
- Return 1 + max(left depth, right depth).

~~~csharp
public int MaxDepth(TreeNode root)
{
    if (root == null) return 0;
    return 1 + Math.Max(MaxDepth(root.left), MaxDepth(root.right));
}
~~~

## 2. Diameter
Diameter is the maximum number of edges on any path between two nodes. At each node, a path passing through it has length leftHeight + rightHeight when heights count edges from the child.

If height is counted in nodes, the same candidate is leftHeight + rightHeight. The returned height can be node-counted while the diameter still counts edges.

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

## 3. Balanced binary tree
A tree is height-balanced when every node's left and right subtree heights differ by at most one.

Avoid computing height from scratch at every node (that can be O(n²) on a skewed tree). Return -1 as an unbalanced marker.
~~~csharp
public bool IsBalanced(TreeNode root)
{
    int HeightOrFail(TreeNode node)
    {
        if (node == null) return 0;

        int left = HeightOrFail(node.left);
        if (left == -1) return -1;

        int right = HeightOrFail(node.right);
        if (right == -1) return -1;

        if (Math.Abs(left - right) > 1) return -1;
        return 1 + Math.Max(left, right);
    }

    return HeightOrFail(root) != -1;
}
~~~

## 4. Complexity
Each optimized postorder solution visits every node once: O(n) time and O(h) recursive stack space.

## 5. Key insight
Postorder is useful when a parent needs information calculated from its children.


## 6. Why diameter is not just the height

The longest path may:
- Pass through the root.
- Pass through an internal node in the left subtree.
- Pass through an internal node in the right subtree.

At every node, calculate the path that uses its left and right branches. Keep the maximum over all nodes. The function returns only height because a parent can extend a path through one child, not both.

## 7. Minimum depth warning

Minimum depth means the shortest path from root to a leaf. If a node has one missing child, do not count that null child as a leaf. Use BFS or explicitly handle one-child cases.

## 8. Balance is checked at every node

It is not enough for the root's left and right subtree heights to differ by at most one. Every subtree must satisfy the condition. A child subtree may already be unbalanced even when the root-level difference looks small.

## 9. Why the naive balance solution can be O(n²)

A naive algorithm calls Height(left) and Height(right) at every node. In a skewed tree, height is recomputed repeatedly. The postorder sentinel method computes each height once and stops early after detecting an unbalanced subtree.

## 10. Diameter dry run

For a root with left subtree height 2 and right subtree height 1 (heights measured in nodes), the path through the root has 3 edges. The diameter may be larger elsewhere, so update a global maximum at every node.

## 11. Complexity summary

- Maximum depth: O(n) time, O(h) stack.
- Diameter: O(n) time, O(h) stack.
- Balanced check with sentinel: O(n) time, O(h) stack.
- A skewed tree has h = O(n); a balanced tree has h = O(log n).

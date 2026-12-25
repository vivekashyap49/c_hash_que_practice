# 16 — Trees & BST Cheat Sheet

## DFS orders
- Preorder: Root → Left → Right.
- Inorder: Left → Root → Right.
- Postorder: Left → Right → Root.

## BFS template
~~~csharp
var queue = new Queue<TreeNode>();
queue.Enqueue(root);

while (queue.Count > 0)
{
    int levelSize = queue.Count;
    for (int i = 0; i < levelSize; i++)
    {
        TreeNode node = queue.Dequeue();
        if (node.left != null) queue.Enqueue(node.left);
        if (node.right != null) queue.Enqueue(node.right);
    }
}
~~~

## Height
`height(node) = 1 + max(height(left), height(right))` with null height 0.

## Diameter
At every node, candidate = leftHeight + rightHeight (when heights count nodes).

## Balanced tree
Return -1 if either child is unbalanced or height difference > 1.

## BST
- Left subtree < node < right subtree (unique-key version).
- Inorder is sorted.
- Search / insert / delete: O(h).
- Validate using global min/max bounds.
- Kth smallest: inorder counter.

## LCA
- Binary tree: search left and right; if both return non-null, current node is LCA.
- BST: compare both values with current node.

## BST delete
- No child: return null.
- One child: return child.
- Two children: copy inorder successor, then delete successor.

## Complexity
- DFS: O(n) time, O(h) stack.
- BFS: O(n) time, O(w) queue.
- Balanced BST operations: O(log n).
- Skewed BST operations: O(n).

## Common warnings
- Binary tree is not automatically a BST.
- Diameter may not pass through root.
- Maximum path sum can be negative.
- Freeze BFS level size.
- Use long bounds to validate int-valued BST nodes.

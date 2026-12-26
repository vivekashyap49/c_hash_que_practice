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

## Advanced path patterns

- Root-to-leaf number: next = current * 10 + node.val.
- Path Sum III: prefix frequency map; add before children, remove after.
- Maximum Path Sum: global candidate uses left + node + right; return one side only.
- Ancestor difference: carry path minimum and maximum.
- Distance K: parent map + BFS + visited.
- Minimum depth: first leaf in BFS; do not treat a missing child as a leaf.

## Tree DP patterns

- House Robber III: return (take, skip).
- Binary Tree Cameras: return states (needs camera, has camera, covered).
- Longest ZigZag: return (start-left, start-right).
- Diameter: return height and update global best.

## BST extensions

- Minimum: leftmost node.
- Maximum: rightmost node.
- Successor: minimum in right subtree when it exists.
- Predecessor: maximum in left subtree when it exists.
- Greater Tree: reverse inorder.
- Trim: discard the impossible side using BST ordering.
- Balance: inorder sorted values + choose middle recursively.

## Construction and structure

- Preorder + inorder: root first; build left then right.
- Inorder + postorder: root last; when reading backwards, build right then left.
- Serialization: include null markers.
- Duplicate subtrees: key = (value, leftId, rightId).

## Complexity reminder

- DFS O(n) time, O(h) stack.
- BFS O(n) time, O(w) queue.
- BST operation O(h), not automatically O(log n).
- Skewed tree can have h = n.

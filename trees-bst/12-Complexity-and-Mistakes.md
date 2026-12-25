# 12 — Complexity and Common Mistakes

## Complexity reference

Let n = number of nodes, h = tree height, w = maximum width.

| Operation | Time | Auxiliary space |
|---|---:|---:|
| DFS traversal | O(n) | O(h) recursive stack |
| BFS traversal | O(n) | O(w) queue |
| Height / diameter / balance | O(n) | O(h) |
| General binary-tree search | O(n) | O(h) recursive |
| BST search / insert / delete | O(h) | O(h) recursive or O(1) iterative |
| BST inorder | O(n) | O(h) |
| Build from traversals with map | O(n) | O(n) |
| Validate BST | O(n) | O(h) |

A balanced BST has h = O(log n); a skewed tree can have h = O(n).

## Common mistakes
1. Treating every binary tree as a BST.
2. Checking only immediate child values when validating BST.
3. Forgetting the null base case.
4. Mixing node-counted height and edge-counted height.
5. Assuming diameter must pass through root.
6. Recomputing subtree height repeatedly and getting O(n²).
7. Using changing queue.Count as the level loop boundary.
8. Forgetting to enqueue both children.
9. Returning a leaf path before checking that the node is actually a leaf.
10. Initializing maximum path sum to zero with negative values.
11. Forgetting to restore a mutable path.
12. Using node values instead of node references when identity matters.
13. Building the left subtree before right when consuming reverse postorder.
14. Ignoring duplicate-value assumptions in tree construction.
15. Using int bounds that fail at int.MinValue/int.MaxValue.
16. Forgetting the successor deletion step in a two-child BST delete.
17. Assuming preorder + postorder uniquely determine every binary tree.
18. Ignoring recursion depth on a skewed tree.

## C# reminders
- LeetCode supplies TreeNode.
- Use Queue<TreeNode> for BFS.
- Use Stack<TreeNode> for iterative DFS.
- Use long for path sums if constraints require it.
- Use long.MinValue / long.MaxValue bounds for safe BST validation.
- For null children in serialization, use an unambiguous marker.
- Match the exact method signature expected by the judge.

## Complexity explanation template
"Each node is visited once, so time is O(n). The recursion stack is proportional to tree height, so auxiliary space is O(h), worst-case O(n) for a skewed tree."

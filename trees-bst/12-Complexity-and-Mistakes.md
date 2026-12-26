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


## 5. Output space vs auxiliary space

A traversal returning a list uses O(n) output space. A recursive DFS also uses O(h) call-stack space. BFS may use O(w) queue space, where w is the maximum width. State these separately when the question asks for space complexity.

## 6. Complexity examples

- Maximum depth: every node visited once → O(n); stack O(h).
- Level order: every node enqueued and dequeued once → O(n); queue O(w).
- Validate BST: every node checked once → O(n); stack O(h).
- BST search: visits one root-to-leaf path → O(h).
- Tree construction with an index dictionary: O(n) expected time and O(n) storage.
- Parent map + distance-K BFS: O(n) expected time and O(n) storage.

## 7. Height-sensitive recursion risk

A balanced tree has logarithmic height, but a skewed tree can have height n. A recursive algorithm with O(h) stack space may therefore use O(n) stack in the worst case. For deep input, consider an iterative stack/queue implementation when practical.

## 8. Numeric safety

- Path sums can exceed int; use long if constraints require it.
- BST validation should use long bounds so int.MinValue and int.MaxValue are valid values.
- Width indices can grow due to missing positions; use long and normalize per level.
- A count of paths or combinations can overflow int in generalized problems; inspect constraints.
- Cast before multiplication when the intermediate product may overflow.

## 9. Node identity vs value

Two different nodes may contain the same value in a general binary tree. If the prompt gives node references p and q, compare references where identity is required. A dictionary or HashSet keyed by TreeNode references is useful for parent maps and visited tracking.

## 10. Final debugging checklist

1. Is root null handled?
2. Is the base case correct for a leaf, not merely a missing child?
3. Is the problem asking for node count or edge count?
4. Is this truly a BST?
5. Does the BST allow duplicates?
6. Is the answer root-to-leaf, downward-only or any path?
7. Does the path need both children or only one branch upward?
8. Is BFS levelSize frozen?
9. Are path sums and indices safe from overflow?
10. Are child pointers restored or rewired intentionally?
11. Are node references or values the intended identity?
12. Does the complexity account for a skewed tree?

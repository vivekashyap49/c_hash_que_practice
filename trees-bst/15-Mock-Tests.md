# 15 — Trees & BST Mock Tests

Attempt before checking the answer key.

## Test 1 — Concepts
1. What is the difference between a binary tree and a BST?
2. What is inorder traversal?
3. Why does inorder traversal of a BST produce sorted values?
4. What is the difference between depth and height?
5. What is the diameter of a tree?
6. Why is postorder useful for height and balance?
7. Why must levelSize be stored before a BFS level loop?
8. What is the time complexity of a traversal?
9. What are the three BST deletion cases?
10. Why are immediate-child comparisons insufficient to validate a BST?

## Test 2 — Trace
Use tree:
~~~text
        4
       / \
      2   6
     / \ / \
    1  3 5  7
~~~

1. Preorder.
2. Inorder.
3. Postorder.
4. Level order.
5. Maximum depth in nodes.
6. Diameter in edges.
7. Kth smallest for k = 3.
8. Search for 5.

## Test 3 — Coding
1. Maximum Depth.
2. Diameter.
3. Level Order.
4. Symmetric Tree.
5. Path Sum.
6. Lowest Common Ancestor.
7. Validate BST.
8. Kth Smallest in BST.

## Answer key — Test 1
1. Binary tree has at most two children; BST also has an ordering invariant.
2. Left, root, right.
3. BST's left values are smaller and right values are larger recursively.
4. Depth is measured from root to node; height is measured downward to a deepest leaf.
5. Longest path between any two nodes, usually measured in edges.
6. Parent needs child subtree results before it can compute its own.
7. Queue size changes as children are added; levelSize freezes the current level boundary.
8. O(n), because each node is visited once.
9. Leaf, one child, two children (successor/predecessor replacement).
10. A deeper descendant may violate an ancestor's bound.

## Answer key — Test 2
1. [4,2,1,3,6,5,7]
2. [1,2,3,4,5,6,7]
3. [1,3,2,5,7,6,4]
4. [[4],[2,6],[1,3,5,7]]
5. 3 nodes.
6. 4 edges.
7. 3.
8. Found at node 5.

## Evaluation checklist
- Correct signature and TreeNode use.
- Null handled correctly.
- Correct traversal order.
- No confusion between nodes and edges.
- BST invariant used only when guaranteed.
- Complexity explained.

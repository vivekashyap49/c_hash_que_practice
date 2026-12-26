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

## Test 4 — MCQs

**1. Which traversal of a valid BST produces sorted values?**
- A. Preorder
- B. Inorder
- C. Postorder
- D. Level order

**2. Which data structure is normally used for level-order traversal?**
- A. Stack
- B. Queue
- C. HashSet
- D. SortedDictionary

**3. What is the null height in the node-counted convention used in these notes?**
- A. -1
- B. 0
- C. 1
- D. Depends on node value

**4. The diameter of a tree is:**
- A. Always the height
- B. Always through the root
- C. The longest path between any two nodes
- D. The number of leaves

**5. Why does BFS store levelSize before the for-loop?**
- A. To sort the level
- B. To avoid processing newly enqueued children in the same level
- C. To reduce the number of nodes
- D. To avoid null checks

**6. What is the correct BST validation strategy?**
- A. Compare only immediate children
- B. Check global lower and upper bounds
- C. Check preorder is sorted
- D. Count leaves

**7. What is the worst-case search time in a skewed ordinary BST?**
- A. O(1)
- B. O(log n)
- C. O(n)
- D. O(n log n)

**8. In BST deletion with two children, which node is a common replacement?**
- A. Root
- B. Inorder successor
- C. Leftmost leaf of entire tree
- D. Any random node

**9. Which traversal is most natural for calculating height from child heights?**
- A. Preorder
- B. Inorder
- C. Postorder
- D. Level order only

**10. Which state is used for House Robber III?**
- A. One boolean
- B. Take / skip values
- C. Queue size
- D. Inorder index

**11. What must a serializer include to preserve an arbitrary tree shape?**
- A. Only leaf values
- B. Null-child markers or equivalent structure information
- C. Only inorder values
- D. Only root value

**12. For LC 863, why build a parent map?**
- A. To sort the tree
- B. To allow BFS to move upward as well as downward
- C. To count duplicates
- D. To balance the tree

**13. What does reverse inorder mean?**
- A. Left, root, right
- B. Right, root, left
- C. Root, right, left
- D. Right, left, root

**14. Why is the maximum path sum global answer initialized to int.MinValue?**
- A. Tree values are always positive
- B. The answer may be negative when all node values are negative
- C. To avoid recursion
- D. To count null nodes

**15. What is the time complexity of a full traversal?**
- A. O(log n)
- B. O(n)
- C. O(n²) always
- D. O(2^n)

## Answer key — Test 4

1. B
2. B
3. B
4. C
5. B
6. B
7. C
8. B
9. C
10. B
11. B
12. B
13. B
14. B
15. B

## Test 5 — Trace and reasoning

Use the BST:

~~~text
        8
       / \
      3   10
     / \    \
    1   6    14
       / \   /
      4   7 13
~~~

1. Write the inorder traversal.
2. What is the 4th smallest value?
3. What is the successor of 8?
4. What is the minimum value?
5. Is this a valid BST?
6. If 3 is deleted, which successor can replace it?
7. What is the height in nodes?
8. What is the diameter in edges?

**Answer key — Test 5**
1. [1,3,4,6,7,8,10,13,14]
2. 6
3. 10
4. 1
5. Yes
6. 4 (minimum of 3's right subtree)
7. 4 nodes
8. 6 edges (path 4 → 6 → 3 → 8 → 10 → 14 → 13)

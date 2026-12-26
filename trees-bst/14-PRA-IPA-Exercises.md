# 14 — PRA / IPA Practice Exercises

Attempt these in C# without looking at the solution files first.

## Beginner drills
1. Count nodes in a binary tree.
2. Find maximum depth.
3. Print inorder traversal.
4. Print preorder traversal.
5. Print postorder traversal.
6. Perform level-order traversal.
7. Invert a binary tree.
8. Check whether two trees are identical.
9. Check whether a tree is symmetric.
10. Search a value in a BST.

## PRA-style coding prompts

### Exercise A — Height of a Tree
Given the root, return the maximum number of nodes from root to a leaf.

### Exercise B — Count Leaf Nodes
Return the number of nodes whose left and right children are both null.

### Exercise C — Level Order
Return each level as a separate list of integers.

### Exercise D — Validate BST
Return true only if every node satisfies the global BST ordering constraints.

### Exercise E — Kth Smallest
Given a BST and valid k, return the kth smallest key.

## Additional practice
- Find the minimum depth.
- Return all root-to-leaf paths.
- Check whether a root-to-leaf path has a target sum.
- Find the diameter.
- Find the lowest common ancestor.
- Delete a node from a BST.

## Assessment checklist
- [ ] I can explain TreeNode and null base cases.
- [ ] I know preorder, inorder and postorder.
- [ ] I can implement BFS using Queue<T>.
- [ ] I know why levelSize must be stored.
- [ ] I can compute height, diameter and balance in O(n).
- [ ] I can distinguish binary tree from BST.
- [ ] I can validate BST with global bounds.
- [ ] I can explain BST deletion's three cases.
- [ ] I can use inorder to find kth smallest.
- [ ] I can state O(n), O(h) and O(w) complexity.

## 45-minute revision drill
- 10 minutes: DFS traversals and recursive base cases.
- 10 minutes: BFS and level order.
- 10 minutes: height, diameter and balance.
- 10 minutes: BST search, insert and validation.
- 5 minutes: dry-run one LCA or path-sum question.

## Intermediate and advanced PRA-style exercises

### Exercise F — Minimum Depth
Given a binary tree, return the minimum number of nodes from root to a leaf. A node with only one child is not a leaf.

### Exercise G — Count Target-Sum Downward Paths
Given a binary tree and target, count all downward paths whose sum equals target. A path may start at any node but must move from parent to child.

### Exercise H — Nodes at Distance K
Given root, target node and integer k, return all node values at distance k from target. You may move to left child, right child or parent.

### Exercise I — Validate BST
Return true only if every node satisfies the global exclusive lower and upper bounds.

### Exercise J — Delete from BST
Delete a key and return the new root. Handle leaf, one-child and two-child cases.

### Exercise K — Binary Tree Cameras
Find the minimum number of cameras so every node is monitored. A camera covers its parent, itself and its immediate children.

### Exercise L — House Robber III
Return the maximum sum of selected node values such that no parent and child are both selected.

### Exercise M — Serialize / Deserialize
Design methods that convert a tree into a string and rebuild the exact same shape, including null children.

## Seven-day focused preparation plan

- Day 1: Tree terminology, TreeNode, preorder/inorder/postorder.
- Day 2: Iterative DFS, BFS, level order, zigzag and views.
- Day 3: Height, diameter, balance, minimum depth.
- Day 4: Root-to-leaf paths, maximum path sum, LCA.
- Day 5: BST search, insert, delete, validate and kth smallest.
- Day 6: Tree construction, serialization, parent map and tree DP.
- Day 7: Timed mock test, review edge cases and solve weak patterns again.

## What to write before coding

For every exercise, identify:
1. What does one DFS call represent?
2. What is the null / leaf base case?
3. What information is passed from parent to child?
4. What information is returned from each child?
5. Is there a global answer?
6. Does the solution use BFS, DFS or BST ordering?
7. What is the worst-case height and space complexity?

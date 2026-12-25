# 10 — Advanced Tree Patterns

## 1. Postorder return-value pattern
A node receives answers from its left and right subtrees, then computes its own answer. Used for height, diameter, balance and maximum path sum.

## 2. Top-down state pattern
Pass information from parent to children:
- Current depth.
- Maximum ancestor value.
- Remaining target sum.
- Current path.

## 3. Global answer pattern
Sometimes the best answer may pass through the current node but cannot be returned upward as a single path. Track a global maximum while returning the best one-sided gain. Maximum Path Sum is the classic example.

## 4. BFS level pattern
Queue + fixed levelSize. Useful for level order, zigzag, right-side view and level averages.

## 5. BST invariant pattern
Use lower and upper bounds rather than only comparing immediate children. Inorder order can also validate a BST.

## 6. Tree construction pattern
Use traversal order plus a value-to-index map. Confirm uniqueness assumptions and consume indices in the correct direction.

## 7. Parent pointers and iterative LCA
If parent pointers exist, store ancestors of one node in a HashSet, then move up from the other node until an ancestor is found.

## 8. Morris traversal
Morris traversal uses temporary threaded links to traverse a binary tree in O(1) auxiliary space. It modifies pointers temporarily and must restore them. Learn it after recursive and stack-based traversals.

## 9. Trie is not a binary tree
A Trie is a prefix tree whose nodes can have many children. Do not assume it has only left and right pointers.

## 10. Tree DP mindset
For every node, ask:
1. What information should this node receive from its children?
2. What information should it return to its parent?
3. Is the global answer different from the returned answer?

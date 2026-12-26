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


## 11. Tree DP: two values returned by each node

Some problems require more than one answer from a subtree. House Robber III returns:
- best if current node is selected.
- best if current node is skipped.

The parent combines these states. This is a tree DP pattern: define exactly what each returned value means before coding.

## 12. Parent map + BFS

When distance can be measured through parent edges, a normal child-only tree traversal is not enough. Build a dictionary from each node reference to its parent, then run BFS with three possible neighbors: left, right and parent. Use a visited set to avoid moving back and forth.

Applications: All Nodes Distance K, burn-tree problems and infection spread.

## 13. Prefix-sum DFS

For a downward path-sum count, maintain prefix-sum frequencies along the active root-to-current path. Add the current prefix before recursing and remove it after returning. This is a scoped state: sibling branches must not see one another's prefixes.

## 14. Greedy postorder states

Binary Tree Cameras is a classic greedy postorder problem. A node decides whether to place a camera based on the states returned by its children. Write down the meaning of every state before writing conditions.

## 15. Subtree identity / duplicate subtree detection

A subtree can be represented by a tuple:
(value, left-subtree-id, right-subtree-id).

Assign the same integer ID to equal tuples. Count each ID. When its count reaches two, add one representative node to the answer. This avoids repeatedly comparing whole subtrees.

## 16. Morris traversal

Morris traversal temporarily connects a node's inorder predecessor to the current node, allowing traversal in O(1) auxiliary space. It modifies tree pointers temporarily and must remove every temporary thread. Use it only when O(1) auxiliary space is specifically valuable; recursive and stack-based traversals are easier to verify.

## 17. Tree pruning

Postorder is natural for pruning because children should be processed before deciding whether the current node has become removable. Reassign child references with the recursive results, then decide whether to return null for the current node.

## 18. Flattening and in-place rewiring

Flattening a binary tree to a linked list is not simply printing preorder. You must modify pointers so the right chain follows preorder and every left pointer is null. Preserve the next subtree before overwriting a pointer.

## 19. Advanced-pattern checklist

- Does the parent need one state or multiple states from each child?
- Does the answer use both children but the parent can extend only one side?
- Does the problem need upward movement?
- Is a path sum being counted across many start nodes?
- Can equal subtrees be assigned compact IDs?
- Does a mutation need to happen after children return?
- Is O(1) extra space genuinely required for Morris traversal?

# 11 — Tree Pattern Recognition

| Clue in the question | Likely technique |
|---|---|
| Visit root, left, right in order | Preorder DFS |
| Sorted values from a BST | Inorder DFS |
| Need child answers before parent | Postorder DFS |
| Level-by-level output | BFS queue |
| Rightmost node at each level | BFS, last node |
| Height / diameter / balance | Postorder return value |
| Root-to-leaf target | DFS with running sum |
| All root-to-leaf paths | DFS + path list |
| Best path can turn at a node | Global answer + one-sided return |
| Lowest common ancestor | Recursive split across left/right |
| Search ordered values | BST property |
| Kth smallest in BST | Inorder |
| Validate every subtree range | Min/max bounds |
| Reconstruct from preorder + inorder | Index map + recursive ranges |
| Reconstruct from inorder + postorder | Reverse postorder + ranges |
| Need minimum number of edges/levels | BFS |
| Need serialize exact shape | Include null markers |

## Choose your recursion return value
Examples:
- Height: int.
- Is balanced: height or failure marker.
- LCA: TreeNode reference.
- Maximum path: one-sided gain, plus global best.
- Path existence: bool.
- All paths: append a copied path to a result list.

## Three questions before coding
1. Is the input guaranteed to be a BST or only a binary tree?
2. Does the answer count nodes or edges?
3. Does the path need to start at root, end at a leaf, or may it start/end anywhere?

## Avoid common misclassification
- Level-order is BFS, not DFS.
- Inorder is sorted only for a valid BST.
- A binary tree is not automatically a BST.
- The diameter path need not pass through the root.
- Maximum path sum may be entirely inside one subtree.


## 4. More problem clues

| Problem wording | Likely state / technique |
|---|---|
| Shortest root-to-leaf path | BFS or careful minimum-depth DFS |
| First node at deepest level | Left-to-right BFS |
| Number represented by root-to-leaf digits | Running prefix: prefix * 10 + digit |
| Count downward paths with target sum | Prefix-sum frequency map |
| Distance K from a target node | Parent map + BFS |
| Rob nodes without taking parent and child | Two-state tree DP |
| Place minimum cameras | Greedy postorder states |
| Width including missing positions | BFS with positional indices |
| Longest alternating left/right path | Directional postorder DP |
| Remove nodes that fail a subtree condition | Postorder pruning |
| Duplicate subtree structures | Postorder serialization / subtree IDs |
| Convert BST using greater values | Reverse inorder |
| Keep only BST values in a range | BST-guided pruning |
| Balance an existing BST | Inorder + middle-first rebuild |

## 5. Decide what the recursive method returns

A tree method may return:
- int: height, count, gain or sum.
- bool: existence or validity.
- TreeNode: LCA, inserted root or constructed subtree.
- Tuple: multiple DP states.
- void + global answer: diameter, maximum path sum or camera count.
- List: collected paths or traversal values.

Do not return a global answer when the parent needs a different local summary.

## 6. Five-minute design exercise

Before coding, fill this table:

| Question | Your answer |
|---|---|
| Is this a general binary tree or BST? | |
| DFS or BFS? Why? | |
| What does one recursive call mean? | |
| What does it return? | |
| What is the null base case? | |
| What information comes from children? | |
| Is there a global answer? | |
| What is the complexity? | |

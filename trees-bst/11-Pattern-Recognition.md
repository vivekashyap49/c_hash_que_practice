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

# 21 — Tree & BST Edge Cases and Final Test Checklist

## General binary-tree edge cases
- Empty tree (root = null).
- One-node tree.
- Only a left child.
- Only a right child.
- Completely skewed tree.
- Complete and perfect trees.
- Duplicate node values where allowed.
- Very deep tree that may stress recursive call stack.

## Traversals and BFS
- Empty tree returns an empty list.
- Single node produces one level.
- Uneven last level.
- Missing left child but existing right child.
- Freeze levelSize before processing a level.
- Zigzag direction changes only after each completed level.
- Right-side view selects the last node in each level.

## Height, diameter and balance
- Single node: depth 1 node, diameter 0 edges.
- Empty tree: depth 0, diameter 0.
- Longest diameter may be entirely inside a subtree.
- One-sided chain is unbalanced for sufficiently large height.
- Do not recompute height for each node.

## Root-to-leaf path problems
- A matching sum at an internal node is not enough.
- Negative node values.
- Multiple matching root-to-leaf paths.
- All-negative tree for maximum path sum.
- Best maximum path may not include the root.
- Restore path list after each recursive branch.

## LCA
- p and q are the same node.
- One target is an ancestor of the other.
- Targets lie in separate subtrees.
- General-tree LCA relies on node identity in the standard problem.
- Confirm whether both targets are guaranteed to exist.

## BST
- Empty BST.
- One-node BST.
- Search key smaller/larger than every key.
- Insert at root, left leaf and right leaf.
- Delete a leaf.
- Delete a node with only left or only right child.
- Delete a node with two children.
- Delete root.
- Validate int.MinValue and int.MaxValue.
- A deep descendant violates an ancestor's bound.
- Duplicate-key policy must be explicit.

## Tree construction
- Empty traversals.
- Single node.
- Root is first/last depending on traversal.
- Skewed tree.
- Unique values assumption.
- In postorder consumed backwards, build right before left.
- Both traversal arrays must describe the same tree.

## Serialization
- Empty tree.
- Single node.
- Missing left child but present right child.
- Negative values.
- Null markers must preserve structure.
- Deserialize only valid data produced by serializer unless validation is required.

## Small dry-run examples

Use this tree:
~~~text
        4
       / \
      2   6
     / \ / \
    1  3 5  7
~~~

| Problem | Input | Expected |
|---|---|---|
| Preorder | root above | [4,2,1,3,6,5,7] |
| Inorder | root above | [1,2,3,4,5,6,7] |
| Postorder | root above | [1,3,2,5,7,6,4] |
| Level order | root above | [[4],[2,6],[1,3,5,7]] |
| Max depth | root above | 3 |
| Diameter | root above | 4 edges |
| Kth smallest | k = 3 | 3 |
| Search BST | target = 5 | node with value 5 |
| Validate BST | root above | true |

## Final submission checklist
- [ ] Exact method name and signature.
- [ ] LeetCode TreeNode / Node type used correctly.
- [ ] Null root handled.
- [ ] Correct DFS order or BFS level handling.
- [ ] Node count vs edge count clarified.
- [ ] BST ordering used only when guaranteed.
- [ ] Global BST bounds used for validation.
- [ ] Path state restored.
- [ ] Negative values handled correctly.
- [ ] int overflow considered for sums.
- [ ] Complexity states O(n), O(h) or O(w) appropriately.
- [ ] Target C# version supports the APIs and syntax.

# 07 — Binary Search Tree Fundamentals

## 1. BST property
For a BST with unique keys:
- Every key in the left subtree is smaller than the node.
- Every key in the right subtree is larger than the node.
- Both subtrees are also BSTs.

Some variants allow duplicates, but the placement rule must be explicitly defined.

## 2. Inorder traversal
Inorder traversal of a BST produces values in ascending order when the BST property holds.

## 3. Search
At each node, compare target with current value:
- Equal: found.
- Smaller: go left.
- Larger: go right.

## 4. Insert
Search for the null child where the new key belongs, then attach a new node there. Do not break the ordering invariant.

## 5. Delete — three cases
1. Leaf: remove it.
2. One child: replace node with its child.
3. Two children: replace its value with inorder successor (minimum in right subtree) or predecessor (maximum in left subtree), then delete that replacement node.

## 6. Validate BST
Checking only `node.left.val < node.val < node.right.val` is insufficient. A deeper descendant can violate an ancestor's bound.

Use a valid range:
- Left subtree must be below current value.
- Right subtree must be above current value.
Use long bounds to avoid int.MinValue/int.MaxValue edge cases.

## 7. Balanced vs unbalanced BST
A plain BST can become skewed. Search/insert/delete are O(h):
- Balanced: O(log n) height.
- Skewed: O(n) height.

## 8. Complexity table

| Operation | Balanced BST | Worst skewed BST |
|---|---:|---:|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Inorder traversal | O(n) | O(n) |

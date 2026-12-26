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


## 9. Validate BST using global bounds

Checking only the immediate left and right child is not enough. A node must satisfy every ancestor's constraint.

~~~csharp
public bool IsValidBST(TreeNode root)
{
    bool Validate(TreeNode node, long low, long high)
    {
        if (node == null) return true;
        if (node.val <= low || node.val >= high) return false;

        return Validate(node.left, low, node.val) &&
               Validate(node.right, node.val, high);
    }

    return Validate(root, long.MinValue, long.MaxValue);
}
~~~

Use long bounds because int.MinValue and int.MaxValue are valid possible node values.

## 10. Duplicate-key policy

The common LeetCode BST definition uses unique keys. If duplicates are allowed, define the policy:
- Count duplicates in a frequency field.
- Place duplicates consistently on one side.
- Use a composite key.

The validation bounds and insert/delete logic must follow the same policy.

## 11. Find minimum and maximum

In a BST:
- Minimum = keep moving left until left is null.
- Maximum = keep moving right until right is null.

~~~csharp
public TreeNode FindMin(TreeNode root)
{
    if (root == null) return null;
    while (root.left != null)
        root = root.left;
    return root;
}
~~~

Both take O(h) time and O(1) auxiliary space iteratively.

## 12. Floor and ceiling

- Floor(x): greatest key less than or equal to x.
- Ceiling(x): smallest key greater than or equal to x.

At each node, update the best candidate and move left or right according to the comparison. These are common BST interview extensions.

## 13. BST invariant practice

For every node, ask:
- What is the maximum allowed value here?
- What is the minimum allowed value here?
- Are bounds inclusive or exclusive?
- What is the duplicate policy?

Do not validate a BST by checking only node.left.val and node.right.val.

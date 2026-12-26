# 08 — BST Search, Insert, Delete and Kth Smallest

## 1. Search in BST — LC 700
~~~csharp
public TreeNode SearchBST(TreeNode root, int val)
{
    while (root != null && root.val != val)
        root = val < root.val ? root.left : root.right;

    return root;
}
~~~

## 2. Insert into BST — LC 701
~~~csharp
public TreeNode InsertIntoBST(TreeNode root, int val)
{
    if (root == null) return new TreeNode(val);

    if (val < root.val)
        root.left = InsertIntoBST(root.left, val);
    else if (val > root.val)
        root.right = InsertIntoBST(root.right, val);

    return root;
}
~~~
This version assumes unique keys; equal values are ignored.

## 3. Delete from BST — LC 450
~~~csharp
public TreeNode DeleteNode(TreeNode root, int key)
{
    if (root == null) return null;

    if (key < root.val)
        root.left = DeleteNode(root.left, key);
    else if (key > root.val)
        root.right = DeleteNode(root.right, key);
    else
    {
        if (root.left == null) return root.right;
        if (root.right == null) return root.left;

        TreeNode successor = root.right;
        while (successor.left != null)
            successor = successor.left;

        root.val = successor.val;
        root.right = DeleteNode(root.right, successor.val);
    }

    return root;
}
~~~

## 4. Kth smallest — LC 230
Inorder traversal visits BST values in ascending order. Stop after visiting k nodes.
~~~csharp
public int KthSmallest(TreeNode root, int k)
{
    var stack = new Stack<TreeNode>();
    TreeNode current = root;
    int visited = 0;

    while (current != null || stack.Count > 0)
    {
        while (current != null)
        {
            stack.Push(current);
            current = current.left;
        }

        current = stack.Pop();
        visited++;

        if (visited == k)
            return current.val;

        current = current.right;
    }

    throw new ArgumentOutOfRangeException(nameof(k));
}
~~~

## 5. Sorted array to BST — LC 108
Choose the middle element as root, then recursively build left and right halves. This creates a height-balanced BST.

## 6. Common BST warning
Do not apply BST shortcuts to an arbitrary binary tree. Searching only one side is valid only when the BST invariant is guaranteed.


## 7. BST insertion: iterative version

~~~csharp
public TreeNode InsertIterative(TreeNode root, int value)
{
    if (root == null)
        return new TreeNode(value);

    TreeNode current = root;

    while (true)
    {
        if (value < current.val)
        {
            if (current.left == null)
            {
                current.left = new TreeNode(value);
                break;
            }
            current = current.left;
        }
        else if (value > current.val)
        {
            if (current.right == null)
            {
                current.right = new TreeNode(value);
                break;
            }
            current = current.right;
        }
        else
        {
            break; // Unique-key policy: ignore duplicate.
        }
    }

    return root;
}
~~~

## 8. Find inorder successor and predecessor

For a node with a right subtree, its inorder successor is the minimum node in that right subtree. For a node with a left subtree, its inorder predecessor is the maximum node in that left subtree.

If the required subtree does not exist, the successor/predecessor may need to be found by tracking the last ancestor where the search direction changed.

## 9. Delete: understand the two-child case

Suppose the node to delete has two children:
1. Find the minimum node in its right subtree (inorder successor).
2. Copy the successor's value into the current node.
3. Delete the successor from the right subtree.

Why is this safe? The successor is the smallest value greater than the current node, so it preserves the BST ordering. The successor has no left child, making its deletion simpler.

You may use the inorder predecessor (maximum in the left subtree) instead.

## 10. Kth smallest: iterative inorder

An inorder traversal visits keys in sorted order. A stack lets you stop immediately after visiting k nodes, without traversing the rest of the tree.

Time is O(h + k) for the usual early-stopping traversal; worst-case O(n). Auxiliary stack is O(h).

## 11. Complexity depends on height

A plain BST is not guaranteed to remain balanced. Inserting already sorted values can create a chain. Search, insert and delete are O(h), not automatically O(log n). AVL and Red-Black trees maintain balancing guarantees; a standard unbalanced BST does not.

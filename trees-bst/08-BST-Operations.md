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

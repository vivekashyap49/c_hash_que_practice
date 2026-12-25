# 02 — TreeNode and DFS Traversals

## 1. Three depth-first traversals

For a node with left and right children:

| Traversal | Order |
|---|---|
| Preorder | Root → Left → Right |
| Inorder | Left → Root → Right |
| Postorder | Left → Right → Root |

## 2. Recursive preorder
~~~csharp
public IList<int> PreorderTraversal(TreeNode root)
{
    var result = new List<int>();

    void Dfs(TreeNode node)
    {
        if (node == null) return;

        result.Add(node.val);
        Dfs(node.left);
        Dfs(node.right);
    }

    Dfs(root);
    return result;
}
~~~

## 3. Recursive inorder
~~~csharp
public IList<int> InorderTraversal(TreeNode root)
{
    var result = new List<int>();

    void Dfs(TreeNode node)
    {
        if (node == null) return;

        Dfs(node.left);
        result.Add(node.val);
        Dfs(node.right);
    }

    Dfs(root);
    return result;
}
~~~

## 4. Recursive postorder
~~~csharp
public IList<int> PostorderTraversal(TreeNode root)
{
    var result = new List<int>();

    void Dfs(TreeNode node)
    {
        if (node == null) return;

        Dfs(node.left);
        Dfs(node.right);
        result.Add(node.val);
    }

    Dfs(root);
    return result;
}
~~~

## 5. Iterative preorder
Use a stack. Push right before left so left is processed first.
~~~csharp
public IList<int> PreorderIterative(TreeNode root)
{
    var result = new List<int>();
    if (root == null) return result;

    var stack = new Stack<TreeNode>();
    stack.Push(root);

    while (stack.Count > 0)
    {
        TreeNode node = stack.Pop();
        result.Add(node.val);

        if (node.right != null) stack.Push(node.right);
        if (node.left != null) stack.Push(node.left);
    }

    return result;
}
~~~

## 6. Iterative inorder
Keep moving left while pushing nodes. When no left child remains, pop, visit, then move right.
~~~csharp
public IList<int> InorderIterative(TreeNode root)
{
    var result = new List<int>();
    var stack = new Stack<TreeNode>();
    TreeNode current = root;

    while (current != null || stack.Count > 0)
    {
        while (current != null)
        {
            stack.Push(current);
            current = current.left;
        }

        current = stack.Pop();
        result.Add(current.val);
        current = current.right;
    }

    return result;
}
~~~

## 7. Iterative postorder
One simple approach uses two stacks, or one stack plus a previous-node pointer. Learn recursive postorder first; iterative postorder is a common extension.

## 8. Complexity
Every traversal visits each node once: O(n) time.
Recursive auxiliary space is O(h), where h is tree height. A skewed tree can make h = n. Iterative stack space is also O(h) for DFS.

## 9. When to use which traversal
- Preorder: copy/serialize tree, process parent before children.
- Inorder: sorted order for a BST.
- Postorder: compute information from children before parent.

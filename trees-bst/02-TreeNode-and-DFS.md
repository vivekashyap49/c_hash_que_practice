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


## 10. Iterative postorder using two stacks

This version is easy to reason about:
1. First stack visits root, then right and left.
2. Push each popped node into a second stack.
3. Popping the second stack gives left, right, root.

~~~csharp
public IList<int> PostorderIterative(TreeNode root)
{
    var result = new List<int>();
    if (root == null) return result;

    var first = new Stack<TreeNode>();
    var second = new Stack<TreeNode>();
    first.Push(root);

    while (first.Count > 0)
    {
        TreeNode node = first.Pop();
        second.Push(node);

        if (node.left != null) first.Push(node.left);
        if (node.right != null) first.Push(node.right);
    }

    while (second.Count > 0)
        result.Add(second.Pop().val);

    return result;
}
~~~

Time O(n), auxiliary space O(n).

## 11. One-stack postorder intuition

A one-stack solution tracks the previously visited node. After returning from a left child, it may need to visit the right child; after returning from the right child, it can process the parent. This is more error-prone than the two-stack approach. Master recursive postorder and the two-stack method first.

## 12. Traversal example

For:

~~~text
        1
       / \
      2   3
     / \
    4   5
~~~

| Traversal | Output |
|---|---|
| Preorder | 1, 2, 4, 5, 3 |
| Inorder | 4, 2, 5, 1, 3 |
| Postorder | 4, 5, 2, 3, 1 |
| Level order | 1, 2, 3, 4, 5 |

## 13. Recursion stack vs explicit stack

Recursive DFS uses the language call stack. Iterative DFS uses a Stack<TreeNode> that you control. Both can require O(h) space. An iterative approach can be preferable when a highly skewed tree may create unsafe recursion depth.

## 14. Important interview distinction

Inorder is sorted only when the input is a valid BST. For a general binary tree, inorder is simply a traversal order; it does not sort the values.

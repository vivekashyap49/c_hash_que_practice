# 17 — Reusable C# Tree Templates

LeetCode supplies TreeNode for binary-tree questions.

## 1. Recursive DFS
~~~csharp
void Dfs(TreeNode node)
{
    if (node == null) return;

    // Preorder work here.
    Dfs(node.left);
    // Inorder work here.
    Dfs(node.right);
    // Postorder work here.
}
~~~

## 2. BFS level order
~~~csharp
var queue = new Queue<TreeNode>();
if (root != null) queue.Enqueue(root);

while (queue.Count > 0)
{
    int size = queue.Count;
    for (int i = 0; i < size; i++)
    {
        TreeNode node = queue.Dequeue();
        if (node.left != null) queue.Enqueue(node.left);
        if (node.right != null) queue.Enqueue(node.right);
    }
}
~~~

## 3. Postorder returning height
~~~csharp
int Height(TreeNode node)
{
    if (node == null) return 0;
    int left = Height(node.left);
    int right = Height(node.right);
    return 1 + Math.Max(left, right);
}
~~~

## 4. BST range validation
~~~csharp
bool IsValid(TreeNode node, long low, long high)
{
    if (node == null) return true;
    if (node.val <= low || node.val >= high) return false;

    return IsValid(node.left, low, node.val) &&
           IsValid(node.right, node.val, high);
}
~~~

## 5. Inorder kth smallest
~~~csharp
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
    // Visit current.
    current = current.right;
}
~~~

## 6. Root-to-leaf path
~~~csharp
path.Add(node.val);
Dfs(node.left, sum + node.val);
Dfs(node.right, sum + node.val);
path.RemoveAt(path.Count - 1);
~~~

## 7. Tree construction
Use a dictionary from node value to its inorder index, plus recursive left/right index ranges.

## 8. Safety
- Handle null root.
- Use long for sums/bounds when necessary.
- Do not assume unique values unless the statement says so.
- Do not use BST pruning on a general binary tree.

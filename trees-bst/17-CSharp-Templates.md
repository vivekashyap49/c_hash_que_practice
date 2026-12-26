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

## 9. Parent map + BFS from target

~~~csharp
var parent = new Dictionary<TreeNode, TreeNode>();

void BuildParent(TreeNode node, TreeNode par)
{
    if (node == null) return;
    if (par != null) parent[node] = par;

    BuildParent(node.left, node);
    BuildParent(node.right, node);
}

var queue = new Queue<TreeNode>();
var visited = new HashSet<TreeNode>();
queue.Enqueue(target);
visited.Add(target);

// For each node, consider left, right and parent.
// Add a neighbor only if visited.Add(neighbor) returns true.
~~~

## 10. Prefix-sum path counting

~~~csharp
var frequency = new Dictionary<long, int> { [0] = 1 };

int Dfs(TreeNode node, long prefix)
{
    if (node == null) return 0;

    prefix += node.val;
    int count = frequency.TryGetValue(prefix - target, out int found)
        ? found : 0;

    frequency.TryGetValue(prefix, out int oldCount);
    frequency[prefix] = oldCount + 1;

    count += Dfs(node.left, prefix);
    count += Dfs(node.right, prefix);

    frequency[prefix]--;
    if (frequency[prefix] == 0) frequency.Remove(prefix);

    return count;
}
~~~

## 11. Two-state tree DP

~~~csharp
(int take, int skip) Dfs(TreeNode node)
{
    if (node == null) return (0, 0);

    var left = Dfs(node.left);
    var right = Dfs(node.right);

    int take = node.val + left.skip + right.skip;
    int skip = Math.Max(left.take, left.skip) +
               Math.Max(right.take, right.skip);

    return (take, skip);
}
~~~

## 12. Reverse inorder

~~~csharp
void ReverseInorder(TreeNode node)
{
    if (node == null) return;

    ReverseInorder(node.right);
    // Process current node.
    ReverseInorder(node.left);
}
~~~

## 13. Build balanced tree from sorted values

~~~csharp
TreeNode Build(int[] values, int left, int right)
{
    if (left > right) return null;

    int mid = left + (right - left) / 2;
    var node = new TreeNode(values[mid]);

    node.left = Build(values, left, mid - 1);
    node.right = Build(values, mid + 1, right);

    return node;
}
~~~

## 14. Tree coding checklist

- Confirm TreeNode vs special Node type.
- Handle null root.
- Clarify height in nodes or edges.
- Freeze BFS level size.
- Distinguish returned subtree value from global answer.
- Restore path or prefix state after recursion.
- Use global BST bounds.
- Check overflow and worst-case height.

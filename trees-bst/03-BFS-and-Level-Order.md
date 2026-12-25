# 03 — BFS and Level-Order Traversal

## 1. BFS idea
Breadth-first search visits nodes level by level. Use a FIFO queue.

## 2. Standard level-order traversal
Capture the queue size at the start of each level. Process exactly that many nodes; children added during the loop belong to the next level.
~~~csharp
public IList<IList<int>> LevelOrder(TreeNode root)
{
    var result = new List<IList<int>>();
    if (root == null) return result;

    var queue = new Queue<TreeNode>();
    queue.Enqueue(root);

    while (queue.Count > 0)
    {
        int levelSize = queue.Count;
        var level = new List<int>();

        for (int i = 0; i < levelSize; i++)
        {
            TreeNode node = queue.Dequeue();
            level.Add(node.val);

            if (node.left != null) queue.Enqueue(node.left);
            if (node.right != null) queue.Enqueue(node.right);
        }

        result.Add(level);
    }

    return result;
}
~~~

## 3. Reverse level order
Collect each level, then reverse the list of levels, or use a stack while processing BFS.

## 4. Zigzag traversal
Use normal BFS but reverse the values on alternate levels, or write them into the level list from the appropriate end.

## 5. Right-side view
At each level, the last node processed is visible from the right. For left-side view, use the first node.

## 6. Average of levels
For each level, sum node values using long to avoid intermediate int overflow, then divide by levelSize.

## 7. Minimum depth
The first leaf encountered by BFS gives the minimum number of nodes from root to a leaf. Do not stop at the first node that has only one child.

## 8. Complexity
BFS time is O(n). Queue space is O(w), where w is maximum width of the tree; worst case O(n).

## 9. Common bug
Do not use `for (i = 0; i < queue.Count; i++)` when queue.Count changes as children are enqueued. Store `levelSize` first.

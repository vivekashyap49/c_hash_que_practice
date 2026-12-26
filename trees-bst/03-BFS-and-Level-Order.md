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


## 10. Zigzag traversal

BFS still visits nodes in the same queue order. Only the output position changes.

~~~csharp
int[] level = new int[size];

for (int i = 0; i < size; i++)
{
    TreeNode node = queue.Dequeue();
    int index = leftToRight ? i : size - 1 - i;
    level[index] = node.val;

    if (node.left != null) queue.Enqueue(node.left);
    if (node.right != null) queue.Enqueue(node.right);
}
leftToRight = !leftToRight;
~~~

This avoids reversing the list after every alternate level.

## 11. Left and right side views

For left-side view, take the first node processed at each level. For right-side view, take the last node. This assumes the queue enqueues left before right. If the enqueue order changes, the selected boundary changes too.

## 12. Minimum depth: BFS vs DFS

BFS can stop as soon as it sees a leaf because levels are processed in increasing depth. A DFS solution must correctly handle a node with only one child:

~~~csharp
int MinDepth(TreeNode node)
{
    if (node == null) return 0;

    if (node.left == null)
        return 1 + MinDepth(node.right);

    if (node.right == null)
        return 1 + MinDepth(node.left);

    return 1 + Math.Min(
        MinDepth(node.left),
        MinDepth(node.right));
}
~~~

Do not use 1 + Min(leftDepth, rightDepth) without handling a missing child; null depth zero would incorrectly make a one-child path appear shortest.

## 13. BFS applications

- Shortest number of edges in an unweighted tree.
- Nodes at distance K after parent links are added.
- Minimum depth.
- Level order, zigzag, left/right view.
- Maximum width using positional indices.
- Bottom-left or last node at a level.

## 14. Common C# queue methods

~~~csharp
var queue = new Queue<TreeNode>();
queue.Enqueue(root);
TreeNode current = queue.Dequeue();
TreeNode first = queue.Peek();
int count = queue.Count;
~~~

Check that the queue is non-empty before calling Dequeue or Peek.

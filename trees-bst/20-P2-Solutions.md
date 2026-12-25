# 20 — P2 Solutions: Questions 21–30

These problems cover BST invariants, construction, pointer rewiring and serialization.

## 21. Validate Binary Search Tree — LC 98
**Idea:** every node must lie inside global exclusive bounds. Use long to safely include int.MinValue and int.MaxValue.
~~~csharp
public bool IsValidBST(TreeNode root)
{
    bool Validate(TreeNode node, long low, long high)
    {
        if (node == null) return true;

        if (node.val <= low || node.val >= high)
            return false;

        return Validate(node.left, low, node.val) &&
               Validate(node.right, node.val, high);
    }

    return Validate(root, long.MinValue, long.MaxValue);
}
~~~

## 22. Search in a Binary Search Tree — LC 700
**Idea:** use ordering to discard half of the remaining search path at each step.
~~~csharp
public TreeNode SearchBST(TreeNode root, int val)
{
    while (root != null && root.val != val)
        root = val < root.val ? root.left : root.right;

    return root;
}
~~~

## 23. Insert into a Binary Search Tree — LC 701
**Idea:** recursively attach the new node at the correct null child. Assumes unique keys.
~~~csharp
public TreeNode InsertIntoBST(TreeNode root, int val)
{
    if (root == null)
        return new TreeNode(val);

    if (val < root.val)
        root.left = InsertIntoBST(root.left, val);
    else if (val > root.val)
        root.right = InsertIntoBST(root.right, val);

    return root;
}
~~~

## 24. Delete Node in a BST — LC 450
**Idea:** for two children, copy the inorder successor (minimum of right subtree), then delete the successor.
~~~csharp
public TreeNode DeleteNode(TreeNode root, int key)
{
    if (root == null) return null;

    if (key < root.val)
    {
        root.left = DeleteNode(root.left, key);
    }
    else if (key > root.val)
    {
        root.right = DeleteNode(root.right, key);
    }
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

## 25. Kth Smallest Element in a BST — LC 230
**Idea:** iterative inorder visits keys in ascending order. Stop at the kth visit.
~~~csharp
public int KthSmallest(TreeNode root, int k)
{
    var stack = new Stack<TreeNode>();
    TreeNode current = root;
    int count = 0;

    while (current != null || stack.Count > 0)
    {
        while (current != null)
        {
            stack.Push(current);
            current = current.left;
        }

        current = stack.Pop();
        count++;

        if (count == k)
            return current.val;

        current = current.right;
    }

    throw new ArgumentOutOfRangeException(nameof(k));
}
~~~

## 26. Lowest Common Ancestor of a BST — LC 235
**Idea:** the first node where p and q split to different sides (or one equals current) is the LCA.
~~~csharp
public TreeNode LowestCommonAncestor(
    TreeNode root, TreeNode p, TreeNode q)
{
    while (root != null)
    {
        if (p.val < root.val && q.val < root.val)
            root = root.left;
        else if (p.val > root.val && q.val > root.val)
            root = root.right;
        else
            return root;
    }

    return null;
}
~~~

## 27. Convert Sorted Array to Binary Search Tree — LC 108
**Idea:** choose the middle element recursively to keep the tree height-balanced.
~~~csharp
public TreeNode SortedArrayToBST(int[] nums)
{
    TreeNode Build(int left, int right)
    {
        if (left > right) return null;

        int mid = left + (right - left) / 2;
        var node = new TreeNode(nums[mid]);

        node.left = Build(left, mid - 1);
        node.right = Build(mid + 1, right);

        return node;
    }

    return Build(0, nums.Length - 1);
}
~~~

## 28. Recover Binary Search Tree — LC 99
**Idea:** inorder traversal of a valid BST is sorted. One or two swapped nodes create one or two inversions.
~~~csharp
public void RecoverTree(TreeNode root)
{
    TreeNode first = null;
    TreeNode second = null;
    TreeNode previous = null;

    void Inorder(TreeNode node)
    {
        if (node == null) return;

        Inorder(node.left);

        if (previous != null && previous.val > node.val)
        {
            if (first == null)
                first = previous;

            second = node;
        }

        previous = node;
        Inorder(node.right);
    }

    Inorder(root);

    if (first != null && second != null)
    {
        int temp = first.val;
        first.val = second.val;
        second.val = temp;
    }
}
~~~

## 29. Flatten Binary Tree to Linked List — LC 114
**Idea:** preorder order is root, left, right. Use a stack and rewire each visited node's right pointer to the next preorder node.
~~~csharp
public void Flatten(TreeNode root)
{
    if (root == null) return;

    var stack = new Stack<TreeNode>();
    stack.Push(root);
    TreeNode previous = null;

    while (stack.Count > 0)
    {
        TreeNode current = stack.Pop();

        if (current.right != null)
            stack.Push(current.right);

        if (current.left != null)
            stack.Push(current.left);

        if (previous != null)
        {
            previous.left = null;
            previous.right = current;
        }

        previous = current;
    }

    previous.left = null;
    previous.right = null;
}
~~~

## 30. Serialize and Deserialize Binary Tree — LC 297
**Idea:** BFS with explicit null markers preserves the exact tree shape.
~~~csharp
public class Codec
{
    public string serialize(TreeNode root)
    {
        if (root == null) return "";

        var values = new List<string>();
        var queue = new Queue<TreeNode>();
        queue.Enqueue(root);

        while (queue.Count > 0)
        {
            TreeNode node = queue.Dequeue();

            if (node == null)
            {
                values.Add("#");
                continue;
            }

            values.Add(node.val.ToString());
            queue.Enqueue(node.left);
            queue.Enqueue(node.right);
        }

        return string.Join(",", values);
    }

    public TreeNode deserialize(string data)
    {
        if (string.IsNullOrEmpty(data)) return null;

        string[] values = data.Split(',');
        var root = new TreeNode(int.Parse(values[0]));
        var queue = new Queue<TreeNode>();
        queue.Enqueue(root);

        int index = 1;

        while (queue.Count > 0 && index < values.Length)
        {
            TreeNode node = queue.Dequeue();

            if (values[index] != "#")
            {
                node.left = new TreeNode(int.Parse(values[index]));
                queue.Enqueue(node.left);
            }
            index++;

            if (index < values.Length && values[index] != "#")
            {
                node.right = new TreeNode(int.Parse(values[index]));
                queue.Enqueue(node.right);
            }
            index++;
        }

        return root;
    }
}
~~~

## P2 mastery checklist
- Validate BST with global bounds, not only parent-child checks.
- Explain all three BST deletion cases.
- Use inorder for kth smallest and recovery.
- Understand how a stack can rewire preorder into a linked list.
- Include null markers when serializing a tree.

# 22 — P3 Solutions: Questions 31–45

These advanced solutions complete the 45-question roadmap. LeetCode provides TreeNode for the binary-tree problems. Read each problem statement for constraints and exact method signatures. Common namespaces are System and System.Collections.Generic; add System.Linq only where an extension such as ToList is used.

## 31. Minimum Depth of Binary Tree — LC 111

**Pattern:** BFS; the first leaf found is at minimum depth. A node with only one child is not a leaf.

~~~csharp
public int MinDepth(TreeNode root)
{
    if (root == null) return 0;

    var queue = new Queue<TreeNode>();
    queue.Enqueue(root);
    int depth = 1;

    while (queue.Count > 0)
    {
        int size = queue.Count;

        for (int i = 0; i < size; i++)
        {
            TreeNode node = queue.Dequeue();

            if (node.left == null && node.right == null)
                return depth;

            if (node.left != null) queue.Enqueue(node.left);
            if (node.right != null) queue.Enqueue(node.right);
        }

        depth++;
    }

    return depth;
}
~~~

**Complexity:** O(n) time, O(w) queue space.

## 32. Find Bottom Left Tree Value — LC 513

**Pattern:** BFS from left to right; the first node of the final level is the answer.

~~~csharp
public int FindBottomLeftValue(TreeNode root)
{
    if (root == null) return 0;

    var queue = new Queue<TreeNode>();
    queue.Enqueue(root);
    int answer = root.val;

    while (queue.Count > 0)
    {
        int size = queue.Count;

        for (int i = 0; i < size; i++)
        {
            TreeNode node = queue.Dequeue();

            if (i == 0)
                answer = node.val;

            if (node.left != null) queue.Enqueue(node.left);
            if (node.right != null) queue.Enqueue(node.right);
        }
    }

    return answer;
}
~~~

The problem guarantees a non-empty tree. **Complexity:** O(n) time, O(w) queue space.

## 33. Sum Root to Leaf Numbers — LC 129

**Pattern:** top-down DFS; append the current digit to the number formed so far. Add only at a leaf.

~~~csharp
public int SumNumbers(TreeNode root)
{
    int total = 0;

    void Dfs(TreeNode node, int value)
    {
        if (node == null) return;

        int current = value * 10 + node.val;

        if (node.left == null && node.right == null)
        {
            total += current;
            return;
        }

        Dfs(node.left, current);
        Dfs(node.right, current);
    }

    Dfs(root, 0);
    return total;
}
~~~

The standard problem constrains values and depth so the result fits int. Use long if adapting to larger constraints. **Complexity:** O(n) time, O(h) stack space.

## 34. Binary Tree Cameras — LC 968

**Pattern:** greedy postorder with three states:
- 0 = this node is not covered and needs a camera from its parent.
- 1 = this node has a camera.
- 2 = this node is covered by a child camera.

A null child is treated as covered (state 2).

~~~csharp
public int MinCameraCover(TreeNode root)
{
    int cameras = 0;

    // 0 = needs camera, 1 = has camera, 2 = covered.
    int Dfs(TreeNode node)
    {
        if (node == null) return 2;

        int left = Dfs(node.left);
        int right = Dfs(node.right);

        if (left == 0 || right == 0)
        {
            cameras++;
            return 1;
        }

        if (left == 1 || right == 1)
            return 2;

        return 0;
    }

    if (Dfs(root) == 0)
        cameras++;

    return cameras;
}
~~~

A node must know whether either child needs coverage before deciding whether to place a camera. **Complexity:** O(n) time, O(h) stack space.

## 35. House Robber III — LC 337

**Pattern:** tree DP with two states returned from each node:
- take: maximum sum if this node is robbed; children must be skipped.
- skip: maximum sum if this node is not robbed; each child may be taken or skipped.

~~~csharp
public int Rob(TreeNode root)
{
    (int take, int skip) Dfs(TreeNode node)
    {
        if (node == null)
            return (0, 0);

        var left = Dfs(node.left);
        var right = Dfs(node.right);

        int take = node.val + left.skip + right.skip;
        int skip = Math.Max(left.take, left.skip) +
                   Math.Max(right.take, right.skip);

        return (take, skip);
    }

    var result = Dfs(root);
    return Math.Max(result.take, result.skip);
}
~~~

**Complexity:** O(n) time, O(h) recursion stack.

## 36. All Nodes Distance K in Binary Tree — LC 863

**Pattern:** build parent pointers, then BFS from the target using left, right and parent as neighbors.

~~~csharp
public IList<int> DistanceK(TreeNode root, TreeNode target, int k)
{
    var parent = new Dictionary<TreeNode, TreeNode>();

    void BuildParent(TreeNode node, TreeNode par)
    {
        if (node == null) return;

        if (par != null)
            parent[node] = par;

        BuildParent(node.left, node);
        BuildParent(node.right, node);
    }

    BuildParent(root, null);

    var answer = new List<int>();
    var queue = new Queue<TreeNode>();
    var visited = new HashSet<TreeNode>();

    queue.Enqueue(target);
    visited.Add(target);

    int distance = 0;

    while (queue.Count > 0)
    {
        int size = queue.Count;

        if (distance == k)
        {
            for (int i = 0; i < size; i++)
                answer.Add(queue.Dequeue().val);

            return answer;
        }

        for (int i = 0; i < size; i++)
        {
            TreeNode node = queue.Dequeue();

            void Add(TreeNode next)
            {
                if (next != null && visited.Add(next))
                    queue.Enqueue(next);
            }

            Add(node.left);
            Add(node.right);

            if (parent.TryGetValue(node, out TreeNode par))
                Add(par);
        }

        distance++;
    }

    return answer;
}
~~~

The problem guarantees target belongs to the tree. The visited set prevents moving back and forth between parent and child. **Complexity:** O(n) time, O(n) space.

## 37. Path Sum III — LC 437

**Pattern:** prefix sums on a root-to-current path. If currentPrefix - target has appeared before, that many earlier prefixes form a downward path with the target sum.

~~~csharp
public int PathSum(TreeNode root, int targetSum)
{
    var frequency = new Dictionary<long, int>();
    frequency[0] = 1;

    int Dfs(TreeNode node, long prefix)
    {
        if (node == null) return 0;

        prefix += node.val;
        long wanted = prefix - targetSum;

        int count = frequency.TryGetValue(wanted, out int found)
            ? found
            : 0;

        frequency.TryGetValue(prefix, out int oldCount);
        frequency[prefix] = oldCount + 1;

        count += Dfs(node.left, prefix);
        count += Dfs(node.right, prefix);

        frequency[prefix]--;
        if (frequency[prefix] == 0)
            frequency.Remove(prefix);

        return count;
    }

    return Dfs(root, 0);
}
~~~

The prefix frequency is restored after both children so it represents only the current root-to-node path. **Complexity:** O(n) expected time, O(h) path-frequency state.

## 38. Maximum Width of Binary Tree — LC 662

**Pattern:** BFS with conceptual complete-tree indices. Normalize indices at each level to keep them small.

~~~csharp
public int WidthOfBinaryTree(TreeNode root)
{
    if (root == null) return 0;

    var queue = new Queue<(TreeNode node, long index)>();
    queue.Enqueue((root, 0));

    long best = 0;

    while (queue.Count > 0)
    {
        int size = queue.Count;
        long first = queue.Peek().index;
        long last = 0;

        for (int i = 0; i < size; i++)
        {
            var item = queue.Dequeue();
            TreeNode node = item.node;
            long index = item.index - first;

            last = index;

            if (node.left != null)
                queue.Enqueue((node.left, 2 * index));

            if (node.right != null)
                queue.Enqueue((node.right, 2 * index + 1));
        }

        best = Math.Max(best, last + 1);
    }

    return (int)best;
}
~~~

The index gap counts missing positions between nodes. The problem guarantees the answer fits int; normalized long indices avoid unnecessary growth. **Complexity:** O(n) time, O(w) queue space.

## 39. Longest ZigZag Path in a Binary Tree — LC 1372

**Pattern:** postorder directional DP. Return the longest ZigZag starting at this node if the first edge goes left and if it goes right.

~~~csharp
public int LongestZigZag(TreeNode root)
{
    int best = 0;

    (int left, int right) Dfs(TreeNode node)
    {
        if (node == null)
            return (-1, -1);

        var leftChild = Dfs(node.left);
        var rightChild = Dfs(node.right);

        int goLeft = node.left == null ? 0 : 1 + leftChild.right;
        int goRight = node.right == null ? 0 : 1 + rightChild.left;

        best = Math.Max(best, Math.Max(goLeft, goRight));
        return (goLeft, goRight);
    }

    Dfs(root);
    return best;
}
~~~

The null state of -1 makes a leaf's directional length 0. The answer counts edges. **Complexity:** O(n) time, O(h) stack space.

## 40. Maximum Difference Between Node and Ancestor — LC 1026

**Pattern:** carry the minimum and maximum values seen on the root-to-current path.

~~~csharp
public int MaxAncestorDiff(TreeNode root)
{
    int best = 0;

    void Dfs(TreeNode node, int minValue, int maxValue)
    {
        if (node == null) return;

        best = Math.Max(best, Math.Abs(node.val - minValue));
        best = Math.Max(best, Math.Abs(node.val - maxValue));

        int nextMin = Math.Min(minValue, node.val);
        int nextMax = Math.Max(maxValue, node.val);

        Dfs(node.left, nextMin, nextMax);
        Dfs(node.right, nextMin, nextMax);
    }

    if (root != null)
        Dfs(root, root.val, root.val);

    return best;
}
~~~

**Complexity:** O(n) time, O(h) stack space.

## 41. Binary Tree Pruning — LC 814

**Pattern:** postorder mutation. Prune children first; then remove a node if it is zero and both children are null.

~~~csharp
public TreeNode PruneTree(TreeNode root)
{
    if (root == null) return null;

    root.left = PruneTree(root.left);
    root.right = PruneTree(root.right);

    if (root.val == 0 && root.left == null && root.right == null)
        return null;

    return root;
}
~~~

**Complexity:** O(n) time, O(h) stack space.

## 42. Find Duplicate Subtrees — LC 652

**Pattern:** assign an ID to each distinct subtree structure. The key is (node value, left subtree ID, right subtree ID).

~~~csharp
public IList<TreeNode> FindDuplicateSubtrees(TreeNode root)
{
    var answer = new List<TreeNode>();
    var ids = new Dictionary<(int value, int leftId, int rightId), int>();
    var counts = new Dictionary<int, int>();
    int nextId = 1;

    int GetId(TreeNode node)
    {
        if (node == null) return 0;

        int leftId = GetId(node.left);
        int rightId = GetId(node.right);

        var key = (node.val, leftId, rightId);

        if (!ids.TryGetValue(key, out int id))
        {
            id = nextId++;
            ids[key] = id;
        }

        counts.TryGetValue(id, out int oldCount);
        counts[id] = oldCount + 1;

        if (counts[id] == 2)
            answer.Add(node);

        return id;
    }

    GetId(root);
    return answer;
}
~~~

Add a duplicate only when its count becomes exactly two so each duplicate subtree is returned once. **Complexity:** O(n) expected time, O(n) space.

## 43. Convert BST to Greater Tree — LC 538

**Pattern:** reverse inorder (Right → Node → Left). Maintain the sum of all greater or equal values already visited.

~~~csharp
public TreeNode ConvertBST(TreeNode root)
{
    int sum = 0;

    void Dfs(TreeNode node)
    {
        if (node == null) return;

        Dfs(node.right);
        sum += node.val;
        node.val = sum;
        Dfs(node.left);
    }

    Dfs(root);
    return root;
}
~~~

The standard problem's constraints fit int. Use long for a generalized version if cumulative sums may exceed int. **Complexity:** O(n) time, O(h) stack space.

## 44. Trim a Binary Search Tree — LC 669

**Pattern:** use BST ordering to discard an entire side when the current node is outside the allowed range.

~~~csharp
public TreeNode TrimBST(TreeNode root, int low, int high)
{
    if (root == null) return null;

    if (root.val < low)
        return TrimBST(root.right, low, high);

    if (root.val > high)
        return TrimBST(root.left, low, high);

    root.left = TrimBST(root.left, low, high);
    root.right = TrimBST(root.right, low, high);

    return root;
}
~~~

**Complexity:** O(n) worst-case time, O(h) stack space.

## 45. Balance a Binary Search Tree — LC 1382

**Pattern:** inorder traversal creates a sorted list. Recursively choose the middle value as root.

~~~csharp
public TreeNode BalanceBST(TreeNode root)
{
    var values = new List<int>();

    void Inorder(TreeNode node)
    {
        if (node == null) return;

        Inorder(node.left);
        values.Add(node.val);
        Inorder(node.right);
    }

    TreeNode Build(int left, int right)
    {
        if (left > right) return null;

        int mid = left + (right - left) / 2;
        var node = new TreeNode(values[mid]);

        node.left = Build(left, mid - 1);
        node.right = Build(mid + 1, right);

        return node;
    }

    Inorder(root);
    return Build(0, values.Count - 1);
}
~~~

**Complexity:** O(n) time, O(n) storage for values and O(log n) build recursion for the balanced result.

## P3 mastery checklist

- [ ] Explain why minimum depth must stop only at a leaf.
- [ ] Use BFS to find the bottom-left node.
- [ ] Build root-to-leaf numbers with a running prefix.
- [ ] Explain all three camera states.
- [ ] Derive the two House Robber III DP states.
- [ ] Build parent pointers and BFS for distance K.
- [ ] Use prefix-sum frequencies and restore them after each subtree.
- [ ] Calculate positional width using normalized indices.
- [ ] Derive directional ZigZag states.
- [ ] Carry ancestor min/max values.
- [ ] Prune a tree in postorder.
- [ ] Identify duplicate subtrees structurally.
- [ ] Use reverse inorder for a greater tree.
- [ ] Trim using BST ordering.
- [ ] Rebuild a balanced BST from sorted inorder values.

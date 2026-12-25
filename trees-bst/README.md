# Trees and BST — C# DSA Practice

## Node model
~~~csharp
public class TreeNode
{
    public int val;
    public TreeNode left, right;
    public TreeNode(int val = 0, TreeNode left = null, TreeNode right = null)
    {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}
~~~

## P0
[Maximum Depth #104](https://leetcode.com/problems/maximum-depth-of-binary-tree/), [Same Tree #100](https://leetcode.com/problems/same-tree/), [Invert Tree #226](https://leetcode.com/problems/invert-binary-tree/), [Inorder #94](https://leetcode.com/problems/binary-tree-inorder-traversal/), [Level Order #102](https://leetcode.com/problems/binary-tree-level-order-traversal/), [Diameter #543](https://leetcode.com/problems/diameter-of-binary-tree/), [Balanced Tree #110](https://leetcode.com/problems/balanced-binary-tree/), [Path Sum #112](https://leetcode.com/problems/path-sum/).

## P1
[Right Side View #199](https://leetcode.com/problems/binary-tree-right-side-view/), [LCA #236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/), [Validate BST #98](https://leetcode.com/problems/validate-binary-search-tree/), [Kth Smallest BST #230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/), [Build Tree #105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/).

## P2
[Maximum Path Sum #124](https://leetcode.com/problems/binary-tree-maximum-path-sum/), [Serialize/Deserialize #297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/), [BST Iterator #173](https://leetcode.com/problems/binary-search-tree-iterator/), [Recover BST #99](https://leetcode.com/problems/recover-binary-search-tree/), [Distance K #863](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/).

## C# maximum depth — O(n)
~~~csharp
public int MaxDepth(TreeNode root)
{
    if (root == null) return 0;
    return 1 + Math.Max(MaxDepth(root.left), MaxDepth(root.right));
}
~~~

## C# validate BST — O(n)
~~~csharp
public bool IsValidBST(TreeNode root)
{
    bool Check(TreeNode node, long low, long high)
    {
        if (node == null) return true;
        if (node.val <= low || node.val >= high) return false;
        return Check(node.left, low, node.val) &&
               Check(node.right, node.val, high);
    }
    return Check(root, long.MinValue, long.MaxValue);
}
~~~
This assumes strict BST ordering with no duplicate keys.

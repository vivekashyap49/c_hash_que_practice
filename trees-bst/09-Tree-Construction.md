# 09 — Construct Trees from Traversals

## 1. Preorder + inorder — LC 105
- Preorder begins with the root.
- Find that root in inorder.
- Values left of root in inorder form the left subtree.
- Values right of root in inorder form the right subtree.
- Use a map from value to inorder index for O(1) average lookup.

~~~csharp
public TreeNode BuildTree(int[] preorder, int[] inorder)
{
    var indexMap = new Dictionary<int, int>();
    for (int i = 0; i < inorder.Length; i++)
        indexMap[inorder[i]] = i;

    int preIndex = 0;

    TreeNode Build(int left, int right)
    {
        if (left > right) return null;

        int value = preorder[preIndex++];
        var root = new TreeNode(value);
        int mid = indexMap[value];

        root.left = Build(left, mid - 1);
        root.right = Build(mid + 1, right);
        return root;
    }

    return Build(0, inorder.Length - 1);
}
~~~
Assumes values are unique and both traversals describe the same tree.

## 2. Inorder + postorder — LC 106
Postorder ends with the root. When consuming postorder from right to left:
- Build right subtree first.
- Then build left subtree.

## 3. Preorder + postorder
These traversals alone do not uniquely determine an arbitrary binary tree. They can determine a full binary tree when additional constraints apply.

## 4. Serialize and deserialize
Serialization converts a tree into a string or sequence; deserialization reconstructs the same structure. Null markers are essential to preserve shape.

## 5. Complexity
With an index map, construction is O(n) time and O(n) space. Without a map, repeated linear searches can make it O(n²).

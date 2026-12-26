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


## 6. Inorder + postorder: complete C# template

Postorder ends with the root. If consuming the array backwards, construct the right subtree first.

~~~csharp
public TreeNode BuildTree(int[] inorder, int[] postorder)
{
    var positions = new Dictionary<int, int>();

    for (int i = 0; i < inorder.Length; i++)
        positions[inorder[i]] = i;

    int index = postorder.Length - 1;

    TreeNode Build(int left, int right)
    {
        if (left > right) return null;

        int value = postorder[index--];
        var node = new TreeNode(value);
        int mid = positions[value];

        node.right = Build(mid + 1, right);
        node.left = Build(left, mid - 1);

        return node;
    }

    return Build(0, inorder.Length - 1);
}
~~~

The code assumes all node values are unique and both traversals are valid for the same tree.

## 7. Why preorder + postorder is not always unique

Preorder tells the root first and postorder tells it last, but without inorder information a single-child subtree can be attached as either left or right. Additional constraints (for example, the tree is full) may make reconstruction unique.

## 8. Serialization needs null markers

A traversal that stores only node values loses shape information. For example, a node with only a left child and a node with only a right child can have the same preorder values. Include an explicit null marker or use a format that preserves child positions.

## 9. Serialization design checklist

- Define how an empty tree is represented.
- Choose preorder DFS or level-order BFS.
- Include null markers.
- Use a delimiter that cannot be confused with a value.
- Deserialize in exactly the same order as serialization.
- Test left-only and right-only trees, not only complete trees.

## 10. Construction complexity

With a dictionary mapping each inorder value to its index, each node is located in O(1) average time and total construction is O(n). Repeated linear searches in inorder can make the solution O(n²).

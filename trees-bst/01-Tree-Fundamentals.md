# 01 — Tree Fundamentals

## 1. What is a tree?
A tree is a hierarchical, connected structure with no cycles. In a rooted tree, one node is selected as the root.

Important terms:
- Root: top node.
- Parent / child: directly connected nodes.
- Leaf: node with no children.
- Sibling: nodes with the same parent.
- Ancestor / descendant: nodes above / below another node.
- Subtree: a node and all its descendants.
- Depth: number of edges from root to a node.
- Height: number of edges on the longest downward path from a node to a leaf.

Some coding platforms define height in number of nodes instead of edges. Always check the convention.

## 2. Binary tree
A binary tree has at most two children per node: left and right.

Common types:
- Full: every node has either 0 or 2 children.
- Complete: every level except possibly the last is full; last level fills left to right.
- Perfect: all internal nodes have two children and all leaves are at the same depth.
- Skewed: every node has only one child.
- Balanced: height is kept logarithmic or near-logarithmic according to the structure's definition.

## 3. Binary tree node
LeetCode supplies this class:
~~~csharp
public class TreeNode
{
    public int val;
    public TreeNode left;
    public TreeNode right;

    public TreeNode(int val = 0, TreeNode left = null, TreeNode right = null)
    {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}
~~~

## 4. Number of nodes and edges
A tree with n nodes has exactly n - 1 edges (when n > 0).

A binary tree with height h measured in edges can have at most:
`2^(h + 1) - 1` nodes.

A perfect binary tree of height h has:
`2^(h + 1) - 1` nodes and `2^h` leaves.

## 5. Why recursion works naturally
A binary tree consists of:
- A root node.
- A left subtree.
- A right subtree.

Many tree algorithms solve the same problem on the left and right subtrees, then combine their answers.

## 6. Empty tree
In many recursive algorithms, null is the base case:
~~~csharp
if (root == null)
    return 0; // or true, false, null depending on the problem
~~~

## 7. Tree vs graph
A tree is a special graph:
- Connected.
- Acyclic.
- Exactly n - 1 edges.
- Exactly one simple path between any two nodes.

A general graph may contain cycles and disconnected components; graph DFS often needs a visited set.

## 8. Key learning point
Do not confuse binary tree and BST. A binary tree has no automatic ordering rule. A BST maintains an ordering invariant between each node's value and values in its left/right subtrees.

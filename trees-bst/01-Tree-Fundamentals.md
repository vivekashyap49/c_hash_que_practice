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


## 9. Tree height, depth and level — dry-run

Consider:

~~~text
        8
       / \
      4   12
     /
    2
~~~

- Root 8 has depth 0 edges.
- Node 4 has depth 1 edge.
- Node 2 has depth 2 edges.
- Height of node 8 is 2 edges, or 3 nodes under node-count convention.
- Level is commonly depth + 1 when the root is called level 1.

Never use the words height and depth interchangeably in an explanation.

## 10. Binary-tree properties

For a perfect binary tree:
- Level 0 has 1 node.
- Level 1 has 2 nodes.
- Level 2 has 4 nodes.
- Level d has 2^d nodes.
- Total nodes through height h (edges) = 2^(h+1) - 1.
- Number of leaves = 2^h.

For any non-empty tree, edges = nodes - 1. This property is useful in theory questions but is not normally needed in a tree traversal implementation.

## 11. Binary tree representation

### Pointer / node representation
Each node stores its value and child references. This supports arbitrary sparse tree shapes.

### Array representation
Most useful for complete trees and heaps. With zero-based indexing:
- left child = 2*i + 1
- right child = 2*i + 2
- parent = (i - 1) / 2

A sparse general tree may require null placeholders, so array storage can waste space.

## 12. Tree and graph distinction

A tree with n nodes has n - 1 edges and exactly one simple path between any two nodes. In a general graph, cycles and multiple paths may exist. A tree traversal starting from the root does not need a visited set when the structure is a true tree; a graph traversal usually does.

## 13. Duplicate values

A binary tree may contain any values, including duplicates. A BST problem must specify how duplicates are handled:
- Reject duplicates.
- Store a frequency count at a node.
- Put duplicates consistently on one side.
- Use a composite key.

Do not silently assume a duplicate policy.

## 14. Quick self-test

1. Can a binary tree have two children at every node and still not be a BST? Yes.
2. Can a complete binary tree be unbalanced? A complete tree has logarithmic height and is balanced in the usual height sense.
3. Can the diameter avoid the root? Yes.
4. Does a tree with one node have zero edges? Yes.
5. Does a leaf have height zero under edge-count convention? Yes.

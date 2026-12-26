# 00 — Complete Trees & BST Study Guide

A C#-first learning guide for PRA, HackerRank, LeetCode and placement interviews. Start here, then study files 01–12 in order.

## 1. What this topic includes

A **binary tree** is a hierarchical structure where each node has at most two children. A **Binary Search Tree (BST)** is a binary tree with an ordering invariant. Tree problems test recursion, traversal, queue/stack usage, state passing, subtree aggregation and careful handling of null nodes.

By completing this folder, you should be able to:
- Explain tree terminology, node structure and tree types.
- Implement preorder, inorder and postorder DFS.
- Implement BFS and level-order traversal with a queue.
- Calculate depth, height, diameter, balance and width.
- Solve root-to-leaf and arbitrary path problems.
- Find LCA in a general binary tree and in a BST.
- Search, insert, delete, validate and balance a BST.
- Reconstruct a tree from traversal arrays.
- Serialize and deserialize a tree.
- Recognize tree DP, greedy postorder and parent-map + BFS patterns.
- Explain time and auxiliary-space complexity.

## 2. Prerequisites

Know C# methods, classes and object references; arrays, lists, stacks, queues and dictionaries; recursion and base cases; and Big-O analysis. Revise Stack<T>, Queue<T>, Dictionary<TKey,TValue>, HashSet<T> and List<T> before coding.

## 3. The TreeNode model

LeetCode provides this class for most binary-tree problems. Do not redeclare it in a LeetCode submission.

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

In a local project, define the class once. A node stores a value and references to its left and right child. A missing child is null.

## 4. The most important tree vocabulary

| Term | Meaning |
|---|---|
| Root | Topmost node |
| Parent / child | Direct relationship |
| Leaf | Node with no children |
| Sibling | Nodes sharing a parent |
| Ancestor / descendant | Node above / below another node |
| Subtree | A node and all its descendants |
| Depth | Number of edges from root to the node |
| Height | Longest downward path from node to a leaf |
| Diameter | Longest path between any two nodes |
| Width | Number of nodes or positional span at a level; read the problem definition |

**Height convention warning:** Some platforms count edges; many interview solutions count nodes. This repository's MaxDepth examples use node-counted height: null = 0, leaf = 1. The diameter examples return edges.

## 5. Binary tree types

- Full: every node has either zero or two children.
- Complete: every level except possibly the last is full; the last fills from left to right.
- Perfect: every internal node has two children and all leaves are at the same depth.
- Skewed: every node has only one child.
- Height-balanced: subtree heights satisfy a balance condition at every node.

A complete tree can be stored compactly in an array. With zero-based indexing, left child = 2*i + 1, right child = 2*i + 2, parent = (i - 1) / 2 for i > 0. This indexing is not valid for arbitrary sparse trees unless null positions are represented.

## 6. The three DFS traversals

For a node:
- **Preorder:** Root → Left → Right.
- **Inorder:** Left → Root → Right.
- **Postorder:** Left → Right → Root.

~~~csharp
void Dfs(TreeNode node)
{
    if (node == null)
        return;

    // Preorder: process node here.
    Dfs(node.left);

    // Inorder: process node here.
    Dfs(node.right);

    // Postorder: process node here.
}
~~~

Use preorder when parent work happens before children, inorder to obtain sorted values from a BST, and postorder when the parent needs child results.

## 7. BFS / level-order traversal

Use a FIFO queue. Capture the queue size before processing a level because children are enqueued while the current level is being processed.

~~~csharp
var queue = new Queue<TreeNode>();
if (root != null) queue.Enqueue(root);

while (queue.Count > 0)
{
    int levelSize = queue.Count;

    for (int i = 0; i < levelSize; i++)
    {
        TreeNode node = queue.Dequeue();

        if (node.left != null) queue.Enqueue(node.left);
        if (node.right != null) queue.Enqueue(node.right);
    }
}
~~~

This pattern supports level order, zigzag, right-side view, averages, minimum depth and bottom-left value.

## 8. General binary tree vs BST

A binary tree has no ordering guarantee. A BST has a recursive ordering invariant: in the unique-key version, every value in the left subtree is smaller than the node, and every value in the right subtree is larger.

Consequences:
- Inorder traversal of a valid BST is sorted.
- Search / insert / delete take O(h), where h is tree height.
- Balanced BST: h = O(log n).
- Skewed BST: h = O(n).
- Do not use BST search shortcuts on an arbitrary binary tree.

## 9. The six core problem-solving patterns

### A. Top-down DFS
Pass information from parent to child: depth, running sum, ancestor maximum or current path.

### B. Bottom-up / postorder DFS
Receive left and right subtree results, then compute the current node's result. Used for height, diameter, balance, maximum path sum and tree DP.

### C. BFS with level boundary
Use queue + fixed levelSize. Used for level output and minimum-depth problems.

### D. Global answer + returned value
A node may update a global answer using both children but return only one branch to its parent. Maximum Path Sum is the classic example.

### E. BST invariant
Use ordering to search one side, validate global bounds, find rank by inorder, or trim a BST.

### F. Parent map + BFS
When a problem allows movement from a node to its parent, build a parent dictionary, then run BFS over left, right and parent neighbors.

## 10. Tree DP: the question to ask at every node

For each node, ask:
1. What result do I need from the left child?
2. What result do I need from the right child?
3. What should I return to my parent?
4. Is the best complete answer different from the value I return?

Examples:
- Height returns 1 + max(left, right).
- Diameter updates leftHeight + rightHeight, returns one height.
- Maximum Path Sum updates a path using both sides, returns one-sided gain.
- House Robber III returns two states: best if this node is robbed and best if it is skipped.

## 11. Complexity reference

Let n = number of nodes, h = height, w = maximum width.

| Operation | Time | Auxiliary space |
|---|---:|---:|
| DFS traversal | O(n) | O(h) |
| BFS traversal | O(n) | O(w) |
| Height / diameter / balance | O(n) | O(h) |
| General tree search | O(n) | O(h) recursive |
| BST search / insert / delete | O(h) | O(h) recursive; O(1) iterative |
| Build tree with index map | O(n) | O(n) |
| Serialize / deserialize | O(n) | O(n) |

For a skewed tree h = n. Recursive tree code can therefore overflow the call stack on sufficiently deep input.

## 12. C# rules for assessments

~~~csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
~~~

- LeetCode supplies TreeNode; use the exact platform type.
- Use Queue<TreeNode> for BFS and Stack<TreeNode> for iterative DFS.
- root == null is the standard empty-subtree base case.
- Use long for path sums or intermediate sums if constraints demand it.
- Use long lower/upper bounds when validating an int-valued BST.
- Compare node references when the problem identifies specific nodes by identity.
- Follow the exact method name, return type and parameter list.
- Do not add Main if the judge expects only a Solution method.

## 13. Full folder syllabus

| File | Topic | Must-master outcome |
|---|---|---|
| 01 | Tree fundamentals | Terms, types, node model |
| 02 | TreeNode and DFS | Preorder, inorder, postorder |
| 03 | BFS and level order | Queue and level boundaries |
| 04 | Height, diameter, balance | Postorder aggregation |
| 05 | Root-to-leaf and path problems | Path state and global answer |
| 06 | Lowest Common Ancestor | General-tree and BST LCA |
| 07 | BST fundamentals | Ordering invariant and validation |
| 08 | BST operations | Search, insert, delete, kth smallest |
| 09 | Tree construction | Traversal arrays and serialization |
| 10 | Advanced patterns | Tree DP, parent map, Morris |
| 11 | Pattern recognition | Select the right template |
| 12 | Complexity and mistakes | Edge cases and analysis |
| 13–17 | Roadmap, exercises, tests, cheat sheet, templates | Practice and revision |
| 18–22 | 45 C# solutions and edge cases | Implementation |

## 14. Recommended study order

1. Read files 00–03. Implement all three DFS traversals and BFS.
2. Read files 04–06. Master postorder, path state and LCA.
3. Read files 07–09. Master BST invariants, operations and construction.
4. Read files 10–12. Learn advanced patterns, complexity and pitfalls.
5. Attempt PRA/IPA exercises and mock tests without opening solutions.
6. Solve the roadmap: P0 (1–10), P1 (11–20), P2 (21–30), P3 (31–45).

For every question, write down: **state → base case → choices → invariant → return value → complexity**.

## 15. Completion checklist

You are ready to move on when you can:
- Write recursive DFS and iterative BFS from memory.
- Explain why postorder is used for diameter and balance.
- Explain why diameter is measured in edges in LC 543.
- Distinguish a path that must start at root from one that may start anywhere.
- Validate a BST using global bounds.
- Explain the three BST deletion cases.
- Reconstruct a tree from preorder + inorder.
- Explain why reverse postorder construction builds right before left.
- State O(n), O(h) and O(w) accurately.
- Solve a new easy tree problem without copying a template blindly.

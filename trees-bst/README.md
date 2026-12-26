# Trees & Binary Search Trees — C# DSA Mastery

Placement-focused study material for C#, PRA, HackerRank, LeetCode and coding interviews.

**Start here:** [Complete Study Guide](00-Complete-Study-Guide.md). It explains prerequisites, the full syllabus, core patterns and recommended study order.

## Learning path — concepts

1. [Tree fundamentals](01-Tree-Fundamentals.md)
2. [TreeNode and recursive DFS](02-TreeNode-and-DFS.md)
3. [BFS and level-order traversal](03-BFS-and-Level-Order.md)
4. [Height, diameter and balance](04-Height-Diameter-Balance.md)
5. [Root-to-leaf and path problems](05-Root-to-Leaf-and-Path-Problems.md)
6. [Lowest Common Ancestor](06-Lowest-Common-Ancestor.md)
7. [BST fundamentals](07-BST-Fundamentals.md)
8. [BST operations and deletion](08-BST-Operations.md)
9. [Tree construction and serialization](09-Tree-Construction.md)
10. [Advanced tree patterns](10-Advanced-Tree-Patterns.md)
11. [Pattern recognition](11-Pattern-Recognition.md)
12. [Complexity and common mistakes](12-Complexity-and-Mistakes.md)

## Learning path — practice and reference

13. [45-question roadmap](13-Question-Roadmap.md)
14. [PRA/IPA exercises](14-PRA-IPA-Exercises.md)
15. [Mock tests](15-Mock-Tests.md)
16. [Cheat sheet](16-Cheat-Sheet.md)
17. [Reusable C# templates](17-CSharp-Templates.md)
18. [P0 solutions — 1 to 10](18-P0-Solutions.md)
19. [P1 solutions — 11 to 20](19-P1-Solutions.md)
20. [P2 solutions — 21 to 30](20-P2-Solutions.md)
21. [Edge cases and final checklist](21-Edge-Cases.md)
22. [P3 solutions — 31 to 45](22-P3-Solutions.md)

## Core patterns

- Preorder / inorder / postorder DFS.
- BFS with a fixed level boundary.
- Postorder return values for height, diameter and balance.
- Top-down path state for sums and ancestor constraints.
- Global answer + one-sided return for maximum path sum.
- BST invariant for search, validation, deletion and range pruning.
- Parent map + BFS for upward/downward distance.
- Tree DP with multiple states per node.
- Subtree IDs for duplicate-subtree detection.
- Inorder + middle-first reconstruction for balanced BST.

## How to study

1. Finish files 00–03 and implement DFS/BFS.
2. Finish files 04–06 and master tree properties, paths and LCA.
3. Finish files 07–09 and master BST operations and construction.
4. Finish files 10–12 and learn advanced patterns, complexity and pitfalls.
5. Attempt PRA/IPA exercises and mock tests without opening solutions.
6. Solve the roadmap: P0 → P1 → P2 → P3.

For each problem, write down: state, base case, choices, invariant, return value and complexity.

## LeetCode C# note

LeetCode provides TreeNode for most binary-tree questions. Do not redeclare it in a LeetCode submission. In a local console project, define the class once. Some questions (such as Populating Next Right Pointers) provide a separate Node class; use the exact supplied type.

This is a curated learning roadmap, not an official TCS question bank or a guarantee of exact assessment questions.

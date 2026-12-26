# Recursion & Backtracking — C# DSA Mastery

Placement-focused C# study material for PRA, HackerRank and coding interviews.

**Start here:** [Complete Study Guide](00-Complete-Study-Guide.md). It explains the full syllabus, the three core templates, C# conventions and the recommended order of study.

## Learning path — concepts

1. [Recursion fundamentals](01-Recursion-Fundamentals.md)
2. [Recursion trees and complexity](02-Recursion-Trees-and-Complexity.md)
3. [Array and string recursion](03-Array-and-String-Recursion.md)
4. [Subsets and subsequences](04-Subsets-and-Subsequences.md)
5. [Permutations and combinations](05-Permutations-and-Combinations.md)
6. [Combination Sum patterns](06-Combination-Sum-Patterns.md)
7. [Palindrome partitioning and string segmentation](07-Partitioning-Patterns.md)
8. [Grid and word-search backtracking](08-Grid-and-Word-Search.md)
9. [Constraint-based backtracking](09-Constraint-Backtracking.md)
10. [Pruning and optimization](10-Pruning-and-Optimization.md)
11. [Pattern recognition](11-Pattern-Recognition.md)
12. [Complexity and common mistakes](12-Complexity-and-Mistakes.md)

## Learning path — practice and reference

13. [45-question roadmap](13-Question-Roadmap.md)
14. [PRA/IPA exercises](14-PRA-IPA-Exercises.md)
15. [Mock tests](15-Mock-Tests.md)
16. [Cheat sheet](16-Cheat-Sheet.md)
17. [Reusable C# templates](17-CSharp-Templates.md)
18. [P0 solutions — 1 to 15](18-P0-Solutions.md)
19. [P1 solutions — 16 to 20](19-P1-Solutions.md)
20. [P2 solutions — 21 to 30](20-P2-Solutions.md)
21. [Edge cases and final checklist](21-Edge-Cases.md)
22. [P3 solutions — 31 to 45](22-P3-Solutions.md)

## The one idea behind backtracking

**Choose → Explore → Undo.**

At each recursive call:
1. Check whether the current state is a complete answer.
2. Try each valid next choice.
3. Apply the choice.
4. Recurse.
5. Undo the choice before trying another branch.

## Core patterns

- Pick / not-pick: subsets.
- Used array: permutations.
- Start index: combinations without reusing earlier choices.
- Same index: unbounded Combination Sum.
- Sort + skip duplicates: unique subsets/combinations.
- Grid mark / unmark: word search and path search.
- Constraint arrays / bitmasks: N-Queens, Sudoku and assignment problems.
- Prefix lookup / Trie: Word Squares and Word Search II.
- Memoization / bitmask DP: reuse results for repeated states.
- Pruning: stop branches that cannot produce a valid answer.

## How to study

1. Finish files 00–03 and dry-run the examples.
2. Implement subsets, permutations, combinations and Combination Sum from memory.
3. Study partitioning, grid DFS and constraint backtracking.
4. Learn pruning, memoization and complexity.
5. Attempt the PRA/IPA exercises and mock tests.
6. Solve the roadmap in order: P0 → P1 → P2 → P3.

For each problem, write the state, choices, base case, transition and undo operation before coding.

## C# reminders

The snippets generally use:

~~~csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
~~~

- Use List<T> for the current path and copy it when saving an answer.
- Use StringBuilder for mutable string construction.
- Restore modified arrays and boards before returning from a branch.
- Use long for intermediate sums if constraints can exceed int.
- Confirm the platform's exact method signature and target .NET runtime.
- Do not add Main when the platform expects only a class or method.

## Roadmap alignment

The solution files align to the 45-question roadmap:
- P0: questions 1–15.
- P1: questions 16–20.
- P2: questions 21–30.
- P3: questions 31–45.

This is a curated learning roadmap, not an official TCS question bank or a guarantee of exact assessment questions.

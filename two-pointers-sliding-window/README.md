# Two Pointers & Sliding Window — C# DSA Mastery

A practical guide to recognizing and solving two-pointer and sliding-window problems in C#.

## Learning path
1. [Foundations](01-Foundations.md)
2. [Two-pointer patterns](02-Two-Pointer-Patterns.md)
3. [Fixed-size sliding window](03-Fixed-Size-Window.md)
4. [Variable-size sliding window](04-Variable-Size-Window.md)
5. [Frequency maps and character windows](05-Frequency-Maps.md)
6. [Monotonic deque](06-Monotonic-Deque.md)
7. [Sorted arrays and pair patterns](07-Sorted-Array-Patterns.md)
8. [Pattern recognition and reasoning](08-Recognition-and-Reasoning.md)
9. [Complexity and common mistakes](09-Complexity-and-Mistakes.md)
10. [45 must-do questions](10-Question-Roadmap.md)
11. [PRA/IPA beginner exercises](11-PRA-IPA-Exercises.md)
12. [Mock tests](12-Mock-Tests.md)
13. [Revision cheat sheet](13-Cheat-Sheet.md)
14. [Reusable C# templates](14-CSharp-Templates.md)
15. [P0 solutions — 1 to 10](15-P0-Solutions.md)
16. [P1 solutions — 11 to 20](16-P1-Solutions.md)
17. [P2 solutions — 21 to 30](17-P2-Solutions.md)
18. [Edge cases and test checklist](18-Edge-Cases.md)

## Four patterns to master first
- **Opposite-direction pointers:** start at both ends; move one pointer based on a comparison.
- **Fixed window:** keep exactly K elements in the current window.
- **Variable window:** expand right, then shrink left while a condition is satisfied.
- **Monotonic deque:** maintain candidates in increasing or decreasing order for window minimum/maximum.

## 80/20 priority
Start with P0 questions 1–10. Then complete P1 questions 11–20. P2 introduces advanced frequency counting, prefix sums and monotonic deques.

## Important warning
A normal variable-size sliding window generally requires non-negative/positive values so that extending or shrinking the window changes the sum predictably. For arrays containing negative numbers, a sliding window may fail; consider prefix sums and a monotonic deque instead.

## C# basics
~~~csharp
using System;
using System.Collections.Generic;
~~~
All solutions are written for common LeetCode-style method signatures. Confirm the exact signature and constraints before submitting to HackerRank, PRA or IPA.

This is a curated DSA roadmap, not an official TCS question bank or a guarantee of exact assessment questions.

# Sorting & Searching — C# DSA Mastery

A C#-first module for sorting algorithms, binary search, rotated arrays, matrix search, quickselect and binary search on the answer. Built for placement preparation, PRA/HackerRank-style coding rounds and interviews.

## Learning path

1. [Sorting and searching foundations](01-Fundamentals-and-Complexity.md)
2. [Elementary sorting algorithms](02-Bubble-Selection-Insertion-Sort.md)
3. [Merge sort and inversion counting](03-Merge-Sort-and-Inversions.md)
4. [Quick sort and quickselect](04-Quick-Sort-and-Quickselect.md)
5. [Counting, radix and bucket sort](05-Non-Comparison-Sorting.md)
6. [Binary search fundamentals](06-Binary-Search-Fundamentals.md)
7. [Lower bound, upper bound and boundaries](07-Lower-Bound-Upper-Bound.md)
8. [Rotated arrays and peak search](08-Rotated-Arrays-and-Peaks.md)
9. [Searching in matrices](09-Searching-in-Matrices.md)
10. [Binary search on the answer](10-Binary-Search-on-Answer.md)
11. [Kth element and median of two sorted arrays](11-Two-Sorted-Arrays-and-Median.md)
12. [40 must-do questions](12-40-Must-Do-Questions.md)
13. [P0 C# solutions](13-P0-Solutions.md)
14. [P1 C# solutions](14-P1-Solutions.md)
15. [P2 and advanced C# solutions](15-P2-Advanced-Solutions.md)
16. [PRA / IPA exercises and mock tests](16-PRA-IPA-and-Mock-Tests.md)
17. [Revision sheet and reusable templates](17-Revision-and-Templates.md)
18. [Complexity, pitfalls and edge cases](18-Complexity-and-Edge-Cases.md)

## Pattern recognition

| Problem clue | First technique |
|---|---|
| Find a value in sorted data | Binary search |
| First or last occurrence | Lower / upper bound |
| Minimum in rotated sorted array | Modified binary search |
| Search in rotated array | Identify sorted half |
| kth smallest / largest | Quickselect or heap |
| Merge sorted arrays | Two pointers |
| Count inversions | Merge sort |
| Search a monotonic answer | Binary search on answer |
| Sorted matrix | Staircase search or flattened binary search |
| Sort values from a tiny range | Counting sort |
| Sort non-negative integers by digits | Radix sort |

## Priority levels

- **P0:** Basic sorting, binary search, boundaries, two pointers and common array sorting tasks.
- **P1:** Rotated arrays, peak finding, matrix search and answer-space binary search.
- **P2:** Median of two sorted arrays, split-array optimization, aggressive cows and inversion variants.

## Suggested preparation order

1. Understand sorting stability, in-place behaviour and time complexity.
2. Implement binary search from memory.
3. Master lower bound and upper bound; most advanced binary-search problems depend on them.
4. Learn rotated-array search and binary search on the answer.
5. Practise merge sort, inversion counting and quickselect.
6. Attempt P2 only after you can explain the invariant behind each P0/P1 solution.

## C# runtime notes

- Array.Sort is the normal production choice for primitive arrays and uses an optimized framework implementation.
- PriorityQueue requires .NET 6+; this module does not require it for its core algorithms.
- Use left + (right - left) / 2 for midpoint calculation.
- Use long for sums, products and answer bounds when constraints require it.
- Use CompareTo rather than subtracting values in sort comparators.
- Follow the exact method signature supplied by the coding platform.

## Common C# namespaces

Depending on the chapter, snippets may require:

~~~csharp
using System;
using System.Collections.Generic;
using System.Linq;
~~~

The advanced fraction-heap solution uses PriorityQueue, available in .NET 6+. Use only the namespaces and APIs required by the selected method.

## Scope

This is a curated DSA learning module, not an official TCS question bank or a guarantee of exact assessment questions. The goal is to master transferable patterns in C# rather than memorize isolated solutions.

# Heaps & Priority Queue — C# DSA Mastery

A structured guide to heaps, priority queues, Top K, streaming, merging sorted data, scheduling, custom heap implementation and heap-based shortest paths.

## Learning order
1. [Heap fundamentals](01-Heap-Fundamentals.md)
2. [PriorityQueue in C#](02-PriorityQueue-in-CSharp.md)
3. [Min-heap, max-heap and custom heaps](03-Min-and-Max-Heap.md)
4. [Top K patterns](04-Top-K-Patterns.md)
5. [Kth element and streaming](05-Kth-Element-and-Streaming.md)
6. [Merge K sorted collections](06-Merge-K-Sorted.md)
7. [Two heaps and median](07-Two-Heaps-and-Median.md)
8. [Scheduling and greedy + heap](08-Scheduling-and-Greedy.md)
9. [Custom priorities and comparers](09-Custom-Priorities.md)
10. [45 must-do heap questions](10-Heap-DSA-Questions.md)
11. [PRA/IPA beginner exercises](11-PRA-IPA-Exercises.md)
12. [Mock tests](12-Mock-Tests.md)
13. [Revision cheat sheet](13-Revision-Cheat-Sheet.md)
14. [Reusable pattern templates](14-Pattern-Templates.md)
15. [P0 solutions — 1 to 10](15-P0-Solutions.md)
16. [P1 solutions — 11 to 20](16-P1-Solutions.md)
17. [P2 solutions — 21 to 30](17-P2-Solutions.md)
18. [Complexity and edge cases](18-Complexity-and-Edge-Cases.md)
19. [Additional practice solutions — 31 to 45](19-Additional-Practice-Solutions.md)
20. [Implement a binary heap from scratch](20-Heap-Implementation.md)
21. [Heap MCQs and interview revision](21-Heap-MCQ-and-Interview-Revision.md)

## Recommended sequence
- First learn what a heap guarantees and what it does not guarantee.
- Practise C# PriorityQueue syntax, including how to build a max-heap.
- Complete Top K and Kth-element problems.
- Then study two heaps, merge K lists and scheduling.
- Implement a binary heap from scratch to understand sift-up, sift-down and heapify.
- Attempt advanced Dijkstra-style problems only after the core patterns are comfortable.

## Runtime warning
§PriorityQueue<TElement,TPriority>§ is available in .NET 6 and later. Confirm the assessment runtime and allowed APIs before using it. If unavailable, use the custom binary heap in [Heap Implementation](20-Heap-Implementation.md).

## C# starter
~~~csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int KthLargest(int[] nums, int k)
    {
        var minHeap = new PriorityQueue<int, int>();
        foreach (int x in nums)
        {
            minHeap.Enqueue(x, x);
            if (minHeap.Count > k)
                minHeap.Dequeue();
        }
        return minHeap.Peek();
    }
}
~~~

## Priority levels
- **P0:** Core placement patterns. Complete these first.
- **P1:** Intermediate patterns and common interview problems.
- **P2:** Advanced combinations such as Dijkstra and greedy optimization.
- **31–45:** Additional implementation and interview-style practice.

## How to study
1. Read one concept file.
2. Dry-run its template with a small input.
3. Attempt the matching question without viewing the solution.
4. Explain the heap element, priority and invariant.
5. State time and space complexity.
6. Test empty input, duplicates, ties, K boundaries and overflow.

This is a curated practice roadmap, not an official TCS question bank or a guarantee of exact assessment questions.

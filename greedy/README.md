# Greedy Algorithms — C# DSA Mastery

A structured Greedy module for C# placement preparation, PRA/HackerRank-style coding assessments and technical interviews.

## Learning path

1. [Greedy fundamentals](01-Greedy-Fundamentals.md)
2. [Greedy proof techniques](02-Greedy-Proof-Techniques.md)
3. [Sorting and two-pointer greedy](03-Sorting-and-Two-Pointer-Greedy.md)
4. [Interval scheduling](04-Interval-Scheduling-and-Greedy.md)
5. [Array reachability and resource greedy](05-Array-Reachability-and-Resource-Greedy.md)
6. [Heap-based greedy](06-Heap-Based-Greedy.md)
7. [45 must-do greedy questions](07-45-Must-Do-Greedy-Questions.md)
8. [P0 solutions — questions 1–10](08-P0-Greedy-Solutions.md)
9. [P1 solutions — questions 11–25](09-P1-Greedy-Solutions.md)
10. [P2 heap solutions — questions 26–35](10-P2-Heap-Greedy-Solutions.md)
11. [Advanced greedy + DP contrast solutions (questions 36–45)](11-Advanced-Greedy-Solutions.md)
12. [When greedy fails: DP contrast](12-When-Greedy-Fails-DP-Contrast.md)
13. [PRA / IPA-style practice exercises](13-PRA-IPA-Greedy-Exercises.md)
14. [Mock tests](14-Greedy-Mock-Tests.md)
15. [Revision cheat sheet](15-Greedy-Revision-Cheat-Sheet.md)
16. [Reusable C# templates](16-Reusable-Greedy-Templates.md)
17. [Complexity and edge cases](17-Greedy-Complexity-and-Edge-Cases.md)
18. [MCQs and interview revision](18-MCQs-and-Interview-Revision.md)

## Recommended study order

### Phase 1 — Basics
Read fundamentals and proof techniques. Practise sorting, two pointers, resource allocation and reachability. Complete P0 questions 1–10.

### Phase 2 — Intervals and frequency
Study interval scheduling, partitioning, two passes and frequency allocation. Complete P1 questions 11–25.

### Phase 3 — Heaps
Learn min-heap/max-heap, deadlines, cooldowns and changing candidate sets. Complete P2 questions 26–35.

### Phase 4 — Advanced patterns
Study questions 36–45: refueling, interval coverage, patching, monotonic stacks and greedy-vs-DP distinctions. Question 40 is intentionally solved with DP + binary search.

## Core C# patterns

### Sort by finish time
~~~csharp
Array.Sort(intervals, (a, b) => a[1].CompareTo(b[1]));
~~~

### Max-heap using negative priority
~~~csharp
var maxHeap = new PriorityQueue<int, int>();
maxHeap.Enqueue(value, -value);
int largest = maxHeap.Dequeue();
~~~

### Farthest reach
~~~csharp
int farthest = 0;
for (int i = 0; i < nums.Length; i++)
{
    if (i > farthest) return false;
    farthest = Math.Max(farthest, i + nums[i]);
}
~~~

## Priority levels
- **P0:** Essential greedy fundamentals.
- **P1:** Common interval, two-pointer and frequency patterns.
- **P2:** Heap-based and advanced greedy problems.
- **Stretch:** Monotonic stacks, coverage and proof-heavy problems.

## Runtime compatibility
The built-in `PriorityQueue<TElement,TPriority>` requires .NET 6+. Confirm the assessment runtime before using it. Some advanced examples use tuples and local functions; adapt syntax if the target compiler is older.

## Scope note
This is a curated practice roadmap, not an official TCS question bank or a guarantee of exact assessment questions. The question list includes a DP contrast problem deliberately to train algorithm selection.

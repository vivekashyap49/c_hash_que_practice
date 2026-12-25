# 13 — Heap Revision Cheat Sheet

## C# PriorityQueue
~~~csharp
var minHeap = new PriorityQueue<int, int>();
minHeap.Enqueue(5, 5);
int smallest = minHeap.Peek();
int removed = minHeap.Dequeue();

var maxHeap = new PriorityQueue<int, int>(
    Comparer<int>.Create((a, b) => b.CompareTo(a)));
~~~

## Core complexities

| Operation | Time |
|---|---:|
| Peek | O(1) |
| Enqueue | O(log n) |
| Dequeue | O(log n) |
| Build heap | O(n) |
| Search arbitrary value | O(n) |

## Pattern recognition

| Problem clue | Pattern |
|---|---|
| Kth largest | Size-K min-heap |
| Kth smallest | Size-K max-heap |
| K largest values | Size-K min-heap |
| K smallest values | Size-K max-heap |
| Top K frequent | Frequency map + heap/buckets |
| K closest points | Size-K max-heap by distance |
| Merge K sorted lists | Min-heap of current heads |
| Running median | Max-heap + min-heap |
| Meeting rooms | Min-heap of end times |
| Task scheduler | Max-heap of remaining counts |
| Reorganize string | Max-heap of character counts |
| IPO | Max-heap of affordable profits |
| Dijkstra | Min-heap of current distances |

## Remember
- C# PriorityQueue is a min-priority queue by default.
- Peek() does not remove.
- Dequeue() removes.
- Equal priorities are not guaranteed FIFO.
- Use a secondary sequence/index when tie order matters.
- Use long before multiplication if distance can overflow.
- Heap contents are not globally sorted.
- Check the target runtime: PriorityQueue needs .NET 6+.

## Before submitting
1. Is the problem asking for min or max?
2. Should the heap size be capped at K?
3. Is the priority the value, frequency, distance, time or another field?
4. Are duplicates allowed?
5. What tie rule is required?
6. Can arithmetic overflow?
7. Can the heap be empty?

# 01 — Heap Fundamentals

## 1. What is a heap?
A binary heap is a complete binary tree that follows a heap-order property.

- Min-heap: parent priority is less than or equal to its children. The minimum is at the root.
- Max-heap: parent priority is greater than or equal to its children. The maximum is at the root.

A heap is not a fully sorted array. It only guarantees that the root is the highest-priority item.

## 2. Array representation
For a zero-based array index i:
- Parent: (i - 1) / 2
- Left child: 2*i + 1
- Right child: 2*i + 2

No pointers are required because the complete-tree shape is represented compactly in an array.

## 3. Core operations

| Operation | Time |
|---|---:|
| Peek minimum/maximum | O(1) |
| Insert / Enqueue | O(log n) |
| Remove root / Dequeue | O(log n) |
| Build heap from n values | O(n) |
| Search arbitrary value | O(n) |

## 4. Why use a heap?
Use a heap when you repeatedly need the current minimum or maximum:
- Kth largest/smallest.
- Top K frequent or closest items.
- Merge K sorted lists.
- Running median using two heaps.
- Scheduling jobs by priority or next available time.
- Dijkstra's shortest-path algorithm.

## 5. Heap vs sorting

| Need | Better fit |
|---|---|
| Fully sorted output | Sorting |
| Repeatedly remove smallest/largest | Heap |
| Only K largest, K much smaller than n | Size-K heap |
| One-time kth largest, simple solution | Sorting or heap |
| Streaming values with changing input | Heap |
| Membership lookup | HashSet/Dictionary, not heap |

## 6. Min-heap and max-heap intuition
A min-heap repeatedly returns the smallest value. A max-heap repeatedly returns the largest. In C#, PriorityQueue is a min-priority queue by default; max-heap behaviour needs a comparer or reversed priority.

##  7. Important distinction
A heap does not support fast lookup of an arbitrary element. Do not choose a heap merely because a problem says "priority"; first identify which element must be accessed repeatedly.

## 8. Questions to ask before coding
1. Do I need the smallest or largest item?
2. Do I need all items sorted, or only the next best one?
3. Is the input streaming or already available?
4. Is K small relative to N?
5. What happens when priorities tie?
6. Is the target .NET runtime new enough for PriorityQueue?

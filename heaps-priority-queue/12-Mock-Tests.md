# 12 — Heap and Priority Queue Mock Tests

Suggested time: 20 minutes per test. Attempt before checking the answer key.

## Test 1 — C# fundamentals
1. What is the root of a min-heap?
2. Is a heap fully sorted?
3. What is the time complexity of Peek?
4. What is the time complexity of Enqueue?
5. Is C# PriorityQueue a min-priority queue or max-priority queue by default?
6. Which namespace contains PriorityQueue?
7. Which .NET version introduced PriorityQueue?
8. What does Dequeue do?
9. Does PriorityQueue guarantee FIFO for equal priorities?
10. How can a max-heap be created?

## Test 2 — Pattern recognition
1. Kth largest in an array: which heap and what maximum size?
2. K closest points: which heap should be bounded?
3. Merge K sorted lists: what should each heap element represent?
4. Running median: why use two heaps?
5. Meeting Rooms II: what should the min-heap store?
6. Top K frequent: what is the priority?
7. Furthest Building: which climbs should ladders cover?
8. IPO: what should the max-heap store?
9. Why use squared distance?
10. Why does a heap not provide O(1) search for an arbitrary value?

## Test 3 — Coding
1. Find the kth largest element.
2. Find the last stone weight.
3. Find the k closest points to origin.
4. Merge k sorted arrays.
5. Find the median from a data stream.

## Answer key — Test 1
1. Minimum-priority element.
2. No; only the heap-order property is guaranteed.
3. O(1).
4. O(log n).
5. Min-priority queue.
6. System.Collections.Generic.
7. .NET 6.
8. Removes and returns the highest-priority element.
9. No.
10. Supply a reversed comparer for the priority type.

## Answer key — Test 2
1. Min-heap of size K.
2. Max-heap of size K.
3. The current head node/value and its source-list position.
4. One max-heap for lower half and one min-heap for upper half.
5. Current meeting end times.
6. Frequency count.
7. The largest climbs.
8. Profits of all currently affordable projects.
9. It preserves distance order and avoids square roots.
10. The heap only orders parent/child relationships, not all elements.

## Coding evaluation checklist
- Correct min/max ordering.
- Correct heap size limit.
- No Peek/Dequeue on an empty heap.
- Correct tie handling.
- Correct return type and method signature.
- Edge cases and complexity explained.

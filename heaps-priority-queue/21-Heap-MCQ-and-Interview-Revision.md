# 21 — Heap MCQs, Quick Revision and Interview Questions

## Part A — MCQs
Choose one answer for each question. The answer key is at the end.

1. In a min-heap, which value is at the root?
   - A. Maximum
   - B. Minimum
   - C. Median
   - D. Last inserted

2. What is the time complexity of Peek?
   - A. O(1)
   - B. O(log n)
   - C. O(n)
   - D. O(n log n)

3. What is the time complexity of inserting one item?
   - A. O(1)
   - B. O(log n)
   - C. O(n)
   - D. O(n log n)

4. What is the default behaviour of C# PriorityQueue<TElement,TPriority>?
   - A. Max-priority queue
   - B. FIFO queue
   - C. Min-priority queue
   - D. Stack

5. Which namespace contains PriorityQueue?
   - A. System.Linq
   - B. System.Collections.Generic
   - C. System.Threading
   - D. System.Text

6. Which .NET version introduced the built-in PriorityQueue?
   - A. .NET Framework 4.0
   - B. .NET Core 2.0
   - C. .NET 5
   - D. .NET 6

7. To find K largest values efficiently, which bounded heap is standard?
   - A. Max-heap of size K
   - B. Min-heap of size K
   - C. Min-heap of size N
   - D. Stack of size K

8. To find K smallest values efficiently, which bounded heap is standard?
   - A. Min-heap of size K
   - B. Max-heap of size K
   - C. Queue of size K
   - D. Stack of size N

9. For Top K frequent elements, what should priority represent?
   - A. Original index
   - B. Frequency
   - C. Array length
   - D. Input position only

10. Which pair of heaps maintains a running median?
    - A. Two min-heaps
    - B. Two max-heaps
    - C. Max-heap for lower half and min-heap for upper half
    - D. Two FIFO queues

11. Does a heap array store all values in sorted order?
    - A. Always
    - B. Only for min-heaps
    - C. Only for max-heaps
    - D. No

12. What is the time complexity of bottom-up heapify?
    - A. O(1)
    - B. O(log n)
    - C. O(n)
    - D. O(n log n)

13. What should a merge-K-sorted-lists heap store?
    - A. Only the last node
    - B. Current head from each non-empty list
    - C. Every node from all lists
    - D. Only list lengths

14. How should a comparer reverse integer priority safely?
    - A. b - a
    - B. -a
    - C. b.CompareTo(a)
    - D. a + b

15. Which algorithm commonly uses a min-priority queue of tentative distances?
    - A. Binary search
    - B. Dijkstra
    - C. Merge sort
    - D. Two pointers

## Part B — Short interview questions
1. Explain the difference between a heap and a sorted array.
2. Why is a binary heap usually stored in an array?
3. Explain sift-up and sift-down.
4. Why does building a heap take O(n), not O(n log n)?
5. Explain the size-K min-heap approach for kth largest.
6. Why does K closest points use a max-heap of size K?
7. How do two heaps maintain the median?
8. Why is a heap useful for merging K sorted lists?
9. What does PriorityQueue<TElement,TPriority> store separately?
10. Why are equal priorities not necessarily FIFO?
11. What is lazy deletion, and where is it useful?
12. Why must Dijkstra ignore stale queue entries?
13. What changes when a max-heap is required?
14. Why can subtraction-based comparers overflow?
15. When is sorting simpler than a heap?

## Part C — Answer key
1. B
2. A
3. B
4. C
5. B
6. D
7. B
8. B
9. B
10. C
11. D
12. C
13. B
14. C
15. B

## Part D — 10-minute revision
- Min-heap root = minimum priority.
- Max-heap root = maximum priority.
- Peek O(1), Push/Pop O(log n), heapify O(n).
- K largest = size-K min-heap.
- K smallest = size-K max-heap.
- Top K frequent = frequency map + heap.
- K-way merge = min-heap of current heads.
- Running median = lower max-heap + upper min-heap.
- C# built-in PriorityQueue requires .NET 6+.
- Equal-priority FIFO is not guaranteed.

## Final readiness checklist
- [ ] Can write min-heap and max-heap using PriorityQueue.
- [ ] Can implement a binary heap from scratch.
- [ ] Can solve kth largest and kth smallest.
- [ ] Can solve Top K frequent and K closest.
- [ ] Can merge K sorted arrays/lists.
- [ ] Can maintain a running median.
- [ ] Can explain scheduling and greedy heap choices.
- [ ] Can explain Dijkstra's priority queue.
- [ ] Can state complexity and handle duplicates/ties.

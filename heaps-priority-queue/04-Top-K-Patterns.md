# 04 — Top K Patterns

## 1. K largest elements
Maintain a min-heap of size K. The root is the smallest among the K largest values retained.

Time: O(n log k), space: O(k).

## 2. K smallest elements
Maintain a max-heap of size K. The root is the largest among the K smallest values retained.

## 3. Top K frequent elements
First count frequencies with a Dictionary. Then:
- Use a min-heap of size K keyed by frequency: O(n + u log k), where u is the number of distinct values.
- Or use frequency buckets when frequencies are bounded by n: O(n) expected time.

## 4. K closest points to origin
Use squared distance x*x + y*y; square roots are unnecessary. Keep a max-heap of size K so the farthest retained point is removed when the heap grows too large.

Use long for squared distance if coordinate constraints may overflow int.

## 5. Kth largest vs Top K
- Kth largest: only the boundary value is needed; size-K min-heap.
- Top K elements: return all retained elements; their heap order is not sorted.
- Top K frequent: priority is frequency, not the number itself.

## 6. Streaming Top K
When values arrive one at a time, a size-K heap can be updated without storing the entire stream. Each insertion costs O(log k).

## 7. Tie handling
If the statement requires a deterministic tie-breaker, include a secondary priority such as index or value. If any valid order is accepted, arbitrary order among equal priorities may be fine.

## 8. Recognition clues
- "Kth largest/smallest" -> bounded heap.
- "K most frequent" -> frequency map + heap/buckets.
- "K nearest" -> distance max-heap of size K.
- "K sorted lists" -> min-heap of current heads.

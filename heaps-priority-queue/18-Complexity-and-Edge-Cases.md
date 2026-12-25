# 18 — Heap Complexity, Edge Cases and Common Mistakes

## Complexity guide

| Pattern | Time | Extra space |
|---|---:|---:|
| Peek | O(1) | O(1) |
| Enqueue / Dequeue | O(log n) | O(n) heap storage |
| Build heap | O(n) | O(n) |
| K largest with size-K heap | O(n log k) | O(k) |
| Top K frequent | O(n + u log k) | O(u + k) |
| K closest points | O(n log k) | O(k) |
| Merge K sorted lists | O(N log K) | O(K) |
| Running median insertion | O(log n) | O(n) |
| Meeting Rooms II | O(n log n) | O(n) |
| Dijkstra with binary heap | O((V+E) log V) | O(V+E) |
| Prim lazy-edge heap | O(E log E) | O(E) |

n = number of input items, k = requested K, u = number of unique keys, N = total list nodes, V = vertices, E = edges.

## Edge cases to test
- Empty input.
- One element.
- K = 1.
- K = input length.
- Duplicate values and equal priorities.
- Negative values.
- All priorities equal.
- Very large coordinates or distances.
- Empty rows/lists in a merge problem.
- Meetings that touch exactly at an endpoint.
- A task scheduler with cooldown zero.
- Impossible string reorganization.
- Disconnected graph.
- Stale heap entries in Dijkstra/lazy-deletion problems.
- Integer overflow in sums, distances and products.
- Calling Peek or Dequeue on an empty queue.

## Common mistakes
1. Assuming C# PriorityQueue is a max-heap.
2. Confusing element and priority.
3. Assuming equal priorities are FIFO.
4. Assuming heap storage is sorted.
5. Keeping all n values when a size-K heap is enough.
6. Using a min-heap for K largest instead of K smallest, or vice versa.
7. Forgetting to update the priority when an item's ranking changes.
8. Using subtraction in a comparer, which may overflow.
9. Negating int.MinValue to reverse order.
10. Forgetting to discard stale entries in Dijkstra or sliding-window median.
11. Forgetting to track the source list/index in K-way merge.
12. Using int arithmetic for squared distances or large totals.
13. Using PriorityQueue without checking .NET runtime compatibility.

## Explain your heap solution
A complete explanation should answer:
1. What does one heap element represent?
2. What does its priority represent?
3. Why is the root the next correct choice?
4. Why is heap size bounded or unbounded?
5. What invariant is maintained?
6. What is the time and space complexity?
7. What edge case could break a careless implementation?

## Assessment checklist
- [ ] Know min-heap vs max-heap.
- [ ] Know Enqueue, Peek, Dequeue and Count.
- [ ] Can implement max-heap with a comparer.
- [ ] Can solve Kth largest using a size-K min-heap.
- [ ] Can solve K closest using a size-K max-heap.
- [ ] Can merge K sorted lists.
- [ ] Understand two heaps for running median.
- [ ] Know .NET 6+ runtime requirement.
- [ ] Can state complexity and test edge cases.

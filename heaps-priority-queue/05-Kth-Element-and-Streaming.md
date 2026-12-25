# 05 — Kth Element and Streaming Patterns

## 1. Kth largest in an array
Use a min-heap of size K. After processing every number, the root is the kth largest.

~~~csharp
public int FindKthLargest(int[] nums, int k)
{
    var heap = new PriorityQueue<int, int>();
    foreach (int x in nums)
    {
        heap.Enqueue(x, x);
        if (heap.Count > k) heap.Dequeue();
    }
    return heap.Peek();
}
~~~

## 2. Kth smallest in an array
Use a max-heap of size K. Remove the largest among the K smallest whenever size exceeds K.

## 3. Kth largest in a stream — #703
Maintain a min-heap with at most K values. The root is the kth largest among values seen so far. Before K values arrive, the problem defines how to interpret the result; follow the platform's specification.

## 4. Kth smallest in a sorted matrix — #378
A sorted matrix can be processed by inserting the first item from each row into a min-heap. Each time an item is removed, insert the next item from that same row. The kth removed value is the answer.

## 5. Streaming design questions
Ask:
- Do values arrive incrementally?
- Must every prefix produce an answer?
- Can old values be discarded?
- Is K fixed?
- Does the stream permit duplicates?
- What should be returned before K elements exist?

## 6. Complexity comparison

| Approach | Time | Space |
|---|---:|---:|
| Full sort | O(n log n) | Depends on sort |
| Size-K heap | O(n log k) | O(k) |
| Quickselect average | O(n) | O(1) extra in-place |
| Streaming size-K heap | O(log k) per value | O(k) |

## 7. Common mistakes
- Using a max-heap for kth largest with no size bound.
- Returning the heap's last inserted element instead of its root.
- Forgetting duplicates count as separate elements unless the problem says otherwise.
- Assuming the heap contains all values.

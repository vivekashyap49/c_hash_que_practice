# 07 — Two Heaps and Running Median

## 1. The two-heap idea
Maintain:
- lower: max-heap containing the smaller half.
- upper: min-heap containing the larger half.

Invariants:
1. lower.Count is equal to upper.Count or one greater.
2. Every value in lower is <= every value in upper.

## 2. Insert a number
1. Insert into lower.
2. Move lower's maximum to upper.
3. If upper becomes larger than lower, move upper's minimum back to lower.

~~~csharp
private PriorityQueue<int, int> lower =
    new PriorityQueue<int, int>(Comparer<int>.Create((a, b) => b.CompareTo(a)));
private PriorityQueue<int, int> upper = new PriorityQueue<int, int>();

public void AddNum(int num)
{
    lower.Enqueue(num, num);

    int moved = lower.Dequeue();
    upper.Enqueue(moved, moved);

    if (upper.Count > lower.Count)
    {
        moved = upper.Dequeue();
        lower.Enqueue(moved, moved);
    }
}
~~~

## 3. Find median
- If lower has one extra element, median is lower.Peek().
- If both sizes are equal, median is the average of lower.Peek() and upper.Peek().

Use ((double)lower.Peek() + upper.Peek()) / 2.0 to avoid integer division and integer addition overflow.

## 4. Find Median from Data Stream — #295
Each AddNum costs O(log n). FindMedian costs O(1).

## 5. Why this works
The max of the lower half and min of the upper half are the two middle values in sorted order. Balancing sizes ensures they occupy the middle position(s).

## 6. Common mistakes
- Using two min-heaps.
- Forgetting to rebalance after insertion.
- Allowing lower to have fewer elements than upper if the chosen invariant says otherwise.
- Returning integer division for an even number of values.
- Adding two int values before converting to double.

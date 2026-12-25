# 06 — Monotonic Deque

## 1. What is a monotonic deque?
A double-ended queue that stores candidate indices in increasing or decreasing value order.

- Decreasing deque: front is the maximum candidate.
- Increasing deque: front is the minimum candidate.

Indices are stored rather than values so that expired elements can be removed by position.

## 2. Sliding Window Maximum — #239
For every index i:
1. Remove indices outside the current window from the front.
2. Remove smaller-or-equal values from the back.
3. Add i to the back.
4. Once the first full window exists, the front index gives the maximum.

~~~csharp
public int[] MaxSlidingWindow(int[] nums, int k)
{
    if (nums.Length == 0 || k <= 0) return Array.Empty<int>();

    var deque = new LinkedList<int>();
    var answer = new int[nums.Length - k + 1];

    for (int i = 0; i < nums.Length; i++)
    {
        while (deque.Count > 0 && deque.First.Value <= i - k)
            deque.RemoveFirst();

        while (deque.Count > 0 &&
               nums[deque.Last.Value] <= nums[i])
            deque.RemoveLast();

        deque.AddLast(i);

        if (i >= k - 1)
            answer[i - k + 1] = nums[deque.First.Value];
    }
    return answer;
}
~~~

## 3. Why is it O(n)?
Each index is added once and removed at most once. Although a while loop appears inside the for loop, total deque operations are O(n).

## 4. Shortest Subarray with Sum at Least K — #862
This problem allows negative numbers, so a normal variable-size sum window fails. Use prefix sums and an increasing deque of prefix-sum indices.

For prefix array P:
- If P[right] - P[front] >= K, record the length and remove front.
- While P[back] >= P[right], remove back because the newer prefix is smaller or equal and is a better future candidate.
- Add right.

Full C# code is in [P2 solutions](17-P2-Solutions.md).

## 5. Deque vs heap
- Sliding window maximum: monotonic deque is O(n).
- A heap can also find maximum but requires handling expired entries and typically costs O(n log n).
- Use a heap when candidates have priorities that are not naturally maintained by a simple monotonic order.

## 6. Common mistakes
- Storing values only and losing the position needed for expiry.
- Removing the wrong side.
- Forgetting to expire indices before reading the front.
- Using a queue instead of a deque when both ends need updates.
- Claiming O(n) without explaining each index enters/leaves at most once.

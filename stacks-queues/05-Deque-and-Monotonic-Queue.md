# 05 — Deque and Monotonic Queue

## 1. Deque
A double-ended queue allows insertion and removal at both ends. C# LinkedList<T> can be used as a deque:
- AddFirst / AddLast
- RemoveFirst / RemoveLast
- First / Last

~~~csharp
var deque = new LinkedList<int>();
deque.AddLast(10);
deque.AddFirst(5);
int front = deque.First.Value;
deque.RemoveLast();
~~~

## 2. Sliding Window Maximum — LC 239
Maintain indices in decreasing order of their values:
1. Remove front indices outside the current window.
2. Remove back indices whose values are <= current value.
3. Add current index.
4. Once a complete window exists, front gives the maximum.

~~~csharp
public int[] MaxSlidingWindow(int[] nums, int k)
{
    int n = nums.Length;
    if (n == 0 || k <= 0 || k > n) return Array.Empty<int>();

    int[] answer = new int[n - k + 1];
    var deque = new LinkedList<int>();

    for (int i = 0; i < n; i++)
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
Time O(n), extra space O(k).

## 3. Sliding Window Minimum
Use the opposite ordering: maintain increasing values in the deque. The front is the minimum.

## 4. Shortest Subarray with Sum at Least K
Build prefix sums. Maintain increasing prefix-sum indices in a deque:
- While current prefix minus front prefix >= K, update answer and remove front.
- While current prefix <= back prefix, remove back (it is dominated).
This works with negative numbers, unlike a simple positive-number sliding window.

## 5. Longest subarray with bounded max-min
Maintain one decreasing deque for maximum and one increasing deque for minimum. Shrink the left boundary while max - min exceeds the limit.

## 6. LinkedList<T> vs Queue<T>
Queue<T> only exposes FIFO ends. LinkedList<T> supports both ends, which makes it useful for monotonic deques.

## 7. Common mistakes
- Store indices when you need to expire old window elements.
- Remove expired indices before reading the front.
- Do not insert an index more than once.
- Handle k = 1 and k = n.
- Do not use a positive-only sliding window when values may be negative.

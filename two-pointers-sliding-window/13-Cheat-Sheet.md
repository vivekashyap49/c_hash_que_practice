# 13 — Two Pointers and Sliding Window Cheat Sheet

## Opposite-direction pointers
~~~csharp
int left = 0, right = nums.Length - 1;
while (left < right)
{
    long sum = (long)nums[left] + nums[right];
    if (sum == target) break;
    if (sum < target) left++;
    else right--;
}
~~~

## Read/write pointers
~~~csharp
int write = 0;
for (int read = 0; read < nums.Length; read++)
    if (/* keep */) nums[write++] = nums[read];
~~~

## Fixed-size window
~~~csharp
int sum = 0;
for (int i = 0; i < k; i++) sum += nums[i];
int best = sum;

for (int right = k; right < nums.Length; right++)
{
    sum += nums[right] - nums[right - k];
    best = Math.Max(best, sum);
}
~~~

## Variable-size window
~~~csharp
int left = 0;
for (int right = 0; right < nums.Length; right++)
{
    // Add nums[right].
    while (/* invalid or can shrink */)
    {
        // Remove nums[left].
        left++;
    }
    // Update answer for the valid window.
}
~~~

## At most K distinct
~~~csharp
int AtMostK(int[] nums, int k)
{
    if (k < 0) return 0;
    var freq = new Dictionary<int, int>();
    int left = 0, answer = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        freq[nums[right]] = freq.GetValueOrDefault(nums[right]) + 1;

        while (freq.Count > k)
        {
            int x = nums[left++];
            if (--freq[x] == 0) freq.Remove(x);
        }
        answer += right - left + 1;
    }
    return answer;
}
~~~
`GetValueOrDefault` is available in modern .NET. For older runtimes, use `TryGetValue`.

## Exactly K
`exactlyK = atMost(K) - atMost(K - 1)`

## Monotonic decreasing deque
~~~csharp
var deque = new LinkedList<int>(); // stores indices
while (deque.Count > 0 && deque.First.Value <= i - k)
    deque.RemoveFirst();
while (deque.Count > 0 && nums[deque.Last.Value] <= nums[i])
    deque.RemoveLast();
deque.AddLast(i);
~~~

## Pattern recognition

| Clue | Pattern |
|---|---|
| Sorted pair sum | Opposite pointers |
| In-place filtering | Read/write pointers |
| Exactly K consecutive | Fixed window |
| Longest valid substring | Variable window |
| Anagram/permutation | Frequency window |
| At most K distinct | Map + variable window |
| Window maximum | Decreasing deque |
| Negative values + shortest sum >= K | Prefix + increasing deque |

## Remember
- Window means contiguous.
- Fixed window: add incoming, remove outgoing.
- Longest valid: restore validity, then update maximum.
- Shortest valid: update answer while valid, then shrink.
- For arbitrary negative values, a basic sum window may fail.
- Use long when sums/products may overflow int.

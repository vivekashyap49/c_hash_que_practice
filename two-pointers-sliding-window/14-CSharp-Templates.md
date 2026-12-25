# 14 — Reusable C# Templates

## 1. Opposite-direction pointers
~~~csharp
int left = 0, right = nums.Length - 1;
while (left < right)
{
    // Compare candidates.
    // Move left or right based on a proven rule.
}
~~~

## 2. Read/write pointers
~~~csharp
int write = 0;
for (int read = 0; read < nums.Length; read++)
{
    if (ShouldKeep(nums[read]))
        nums[write++] = nums[read];
}
~~~

## 3. Fixed-size window
~~~csharp
long window = 0;
for (int i = 0; i < k; i++) window += nums[i];
long best = window;

for (int right = k; right < nums.Length; right++)
{
    window += nums[right];
    window -= nums[right - k];
    best = Math.Max(best, window);
}
~~~

## 4. Variable-size window
~~~csharp
int left = 0;
long state = 0;
int best = 0;

for (int right = 0; right < nums.Length; right++)
{
    state += nums[right];

    while (/* window violates condition */)
    {
        state -= nums[left];
        left++;
    }

    best = Math.Max(best, right - left + 1);
}
~~~
Change the state update and answer update for the exact problem. This template is not automatically valid for negative values.

## 5. Last-seen map for unique substring
~~~csharp
var last = new Dictionary<char, int>();
int left = 0, best = 0;

for (int right = 0; right < s.Length; right++)
{
    char c = s[right];
    if (last.TryGetValue(c, out int previous) && previous >= left)
        left = previous + 1;

    last[c] = right;
    best = Math.Max(best, right - left + 1);
}
~~~

## 6. At most K distinct values
~~~csharp
int AtMostK(int[] nums, int k)
{
    if (k < 0) return 0;
    var freq = new Dictionary<int, int>();
    int left = 0, answer = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        int x = nums[right];
        freq[x] = freq.TryGetValue(x, out int count) ? count + 1 : 1;

        while (freq.Count > k)
        {
            int y = nums[left++];
            if (--freq[y] == 0) freq.Remove(y);
        }

        answer += right - left + 1;
    }
    return answer;
}
~~~

## 7. Sliding window maximum
~~~csharp
int[] MaxSlidingWindow(int[] nums, int k)
{
    var deque = new LinkedList<int>();
    var answer = new int[nums.Length - k + 1];

    for (int i = 0; i < nums.Length; i++)
    {
        while (deque.Count > 0 && deque.First.Value <= i - k)
            deque.RemoveFirst();

        while (deque.Count > 0 && nums[deque.Last.Value] <= nums[i])
            deque.RemoveLast();

        deque.AddLast(i);
        if (i >= k - 1)
            answer[i - k + 1] = nums[deque.First.Value];
    }
    return answer;
}
~~~

## 8. Shortest subarray with sum at least K (negative values allowed)
~~~csharp
int ShortestSubarray(int[] nums, int k)
{
    int n = nums.Length;
    long[] prefix = new long[n + 1];

    for (int i = 0; i < n; i++)
        prefix[i + 1] = prefix[i] + nums[i];

    var deque = new LinkedList<int>();
    int best = n + 1;

    for (int i = 0; i <= n; i++)
    {
        while (deque.Count > 0 &&
               prefix[i] - prefix[deque.First.Value] >= k)
        {
            best = Math.Min(best, i - deque.First.Value);
            deque.RemoveFirst();
        }

        while (deque.Count > 0 &&
               prefix[deque.Last.Value] >= prefix[i])
            deque.RemoveLast();

        deque.AddLast(i);
    }

    return best == n + 1 ? -1 : best;
}
~~~

## 9. C# details
- `LinkedList<T>` supports O(1) insertion/removal at both ends.
- `Dictionary<TKey,TValue>` tracks counts and last-seen positions.
- Use `long` for prefix sums and large arithmetic.
- If using `SequenceEqual`, import `System.Linq`.
- Always verify input constraints before indexing a fixed frequency array.

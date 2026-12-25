# 04 — Variable-Size Sliding Window

## 1. Recognition
Common phrases:
- Longest contiguous subarray/substring satisfying a condition.
- Shortest subarray with sum at least target.
- At most K distinct values.
- At most K zeros.
- Minimum length after expanding and shrinking a range.

## 2. Standard pattern
~~~csharp
int left = 0;
for (int right = 0; right < nums.Length; right++)
{
    // Add nums[right] to the window state.

    while (/* window is invalid or can be improved */)
    {
        // Remove nums[left] from the state.
        left++;
    }

    // Update answer using [left, right].
}
~~~

Do not copy the while condition without deciding whether the problem asks for longest valid or shortest valid.

## 3. Longest valid window
For "longest window with at most K zeros":
- Expand right.
- Count zeros.
- While zero count exceeds K, shrink from left.
- Every remaining window is valid; update maximum length.

## 4. Shortest valid window
For "minimum length with sum >= target" and positive values:
- Expand right and add to sum.
- While sum >= target, record the current length and shrink from left.
- Shrinking may reveal a shorter valid window.

## 5. Minimum Size Subarray Sum — #209
~~~csharp
public int MinSubArrayLen(int target, int[] nums)
{
    int left = 0;
    int best = nums.Length + 1;
    long sum = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        sum += nums[right];

        while (sum >= target)
        {
            best = Math.Min(best, right - left + 1);
            sum -= nums[left];
            left++;
        }
    }

    return best == nums.Length + 1 ? 0 : best;
}
~~~
This standard shrinking-window solution relies on positive values (as guaranteed by LeetCode #209). It is not valid for arbitrary negative values.

## 6. Longest Substring Without Repeating Characters — #3
Maintain the last index of each character. If a repeated character is inside the current window, move left just past its previous occurrence.

~~~csharp
public int LengthOfLongestSubstring(string s)
{
    var lastSeen = new Dictionary<char, int>();
    int left = 0, best = 0;

    for (int right = 0; right < s.Length; right++)
    {
        char c = s[right];

        if (lastSeen.TryGetValue(c, out int previous) &&
            previous >= left)
            left = previous + 1;

        lastSeen[c] = right;
        best = Math.Max(best, right - left + 1);
    }
    return best;
}
~~~

## 7. Critical limitation: negative numbers
With negative values, extending the right boundary can decrease a sum, and removing from the left can increase it. The normal sum-window monotonicity disappears.

For arbitrary integers, investigate:
- Prefix sums + hash map for counting/longest subarray with a target sum.
- Prefix sums + monotonic deque for shortest subarray with sum at least K.
- Other problem-specific data structures.

## 8. Common mistakes
- Using if instead of while when multiple left moves may be needed.
- Updating the answer before the window becomes valid.
- Forgetting to remove the outgoing value from frequency/sum state.
- Moving left backward when using last-seen indices.
- Applying the positive-number sum template to arrays with negatives.

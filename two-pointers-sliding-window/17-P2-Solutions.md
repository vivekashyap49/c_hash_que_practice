# 17 — P2 Solutions: Questions 21–30

These problems combine sliding windows with frequency counting, prefix sums or monotonic deques.

## 21. Minimum Window Substring — #76
**Pattern:** frequency map + shortest valid variable window.

Time O(|s| + |t|) expected, extra space O(character set).
~~~csharp
public string MinWindow(string s, string t)
{
    if (t.Length == 0 || s.Length < t.Length) return "";

    var need = new Dictionary<char, int>();
    foreach (char c in t)
        need[c] = need.TryGetValue(c, out int old) ? old + 1 : 1;

    var window = new Dictionary<char, int>();
    int formed = 0;
    int required = need.Count;
    int left = 0;
    int bestStart = 0, bestLength = int.MaxValue;

    for (int right = 0; right < s.Length; right++)
    {
        char c = s[right];

        if (need.ContainsKey(c))
        {
            window[c] = window.TryGetValue(c, out int old) ? old + 1 : 1;
            if (window[c] == need[c])
                formed++;
        }

        while (formed == required)
        {
            int length = right - left + 1;
            if (length < bestLength)
            {
                bestLength = length;
                bestStart = left;
            }

            char outgoing = s[left++];
            if (need.ContainsKey(outgoing))
            {
                if (window[outgoing] == need[outgoing])
                    formed--;
                window[outgoing]--;
            }
        }
    }

    return bestLength == int.MaxValue
        ? ""
        : s.Substring(bestStart, bestLength);
}
~~~

## 22. Subarrays with K Different Integers — #992
**Pattern:** exactly K = atMost(K) - atMost(K-1).

Time O(n) expected, extra space O(k).
~~~csharp
public int SubarraysWithKDistinct(int[] nums, int k)
{
    return AtMostKDistinct(nums, k) - AtMostKDistinct(nums, k - 1);
}

private int AtMostKDistinct(int[] nums, int k)
{
    if (k < 0) return 0;

    var count = new Dictionary<int, int>();
    int left = 0, answer = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        int x = nums[right];
        count[x] = count.TryGetValue(x, out int old) ? old + 1 : 1;

        while (count.Count > k)
        {
            int outgoing = nums[left++];
            if (--count[outgoing] == 0)
                count.Remove(outgoing);
        }

        answer += right - left + 1;
    }
    return answer;
}
~~~

## 23. Binary Subarrays With Sum — #930
**Pattern:** exact sum = atMost(goal) - atMost(goal-1). This sliding-window method relies on binary/non-negative values.
~~~csharp
public int NumSubarraysWithSum(int[] nums, int goal)
{
    return AtMostSum(nums, goal) - AtMostSum(nums, goal - 1);
}

private int AtMostSum(int[] nums, int goal)
{
    if (goal < 0) return 0;

    int left = 0, sum = 0, answer = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        sum += nums[right];

        while (sum > goal)
            sum -= nums[left++];

        answer += right - left + 1;
    }
    return answer;
}
~~~

## 24. Count Number of Nice Subarrays — #1248
A nice subarray contains exactly K odd numbers. Count at most K odds minus at most K-1 odds.
~~~csharp
public int NumberOfSubarrays(int[] nums, int k)
{
    return AtMostOdd(nums, k) - AtMostOdd(nums, k - 1);
}

private int AtMostOdd(int[] nums, int k)
{
    if (k < 0) return 0;

    int left = 0, odd = 0, answer = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        if (nums[right] % 2 != 0) odd++;

        while (odd > k)
        {
            if (nums[left] % 2 != 0) odd--;
            left++;
        }

        answer += right - left + 1;
    }
    return answer;
}
~~~

## 25. Minimum Operations to Reduce X to Zero — #1658
Removing from the two ends is equivalent to keeping the longest middle subarray whose sum is totalSum - x. LeetCode's numbers are positive.
~~~csharp
public int MinOperations(int[] nums, int x)
{
    long total = 0;
    foreach (int value in nums) total += value;

    long target = total - x;
    if (target < 0) return -1;

    int left = 0, bestLength = -1;
    long sum = 0;

    for (int right = 0; right < nums.Length; right++)
    {
        sum += nums[right];

        while (sum > target && left <= right)
            sum -= nums[left++];

        if (sum == target)
            bestLength = Math.Max(bestLength, right - left + 1);
    }

    // An empty kept subarray is valid when target is zero.
    if (target == 0) bestLength = Math.Max(bestLength, 0);

    return bestLength == -1 ? -1 : nums.Length - bestLength;
}
~~~

## 26. Shortest Subarray with Sum at Least K — #862
**Pattern:** prefix sums + increasing monotonic deque. Handles negative values.

Time O(n), extra space O(n).
~~~csharp
public int ShortestSubarray(int[] nums, int k)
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

## 27. Maximum Number of Vowels in a Substring of Given Length — #1456
**Pattern:** fixed window.
~~~csharp
private bool IsVowel(char c)
{
    return c == 'a' || c == 'e' || c == 'i' ||
           c == 'o' || c == 'u';
}

public int MaxVowels(string s, int k)
{
    int count = 0;
    for (int i = 0; i < k; i++)
        if (IsVowel(s[i])) count++;

    int best = count;
    for (int right = k; right < s.Length; right++)
    {
        if (IsVowel(s[right])) count++;
        if (IsVowel(s[right - k])) count--;
        best = Math.Max(best, count);
    }
    return best;
}
~~~

## 28. Grumpy Bookstore Owner — #1052
Use the baseline satisfied customers plus the maximum extra customers recovered by applying the technique to one window of length minutes.
~~~csharp
public int MaxSatisfied(int[] customers, int[] grumpy, int minutes)
{
    int baseline = 0;
    for (int i = 0; i < customers.Length; i++)
        if (grumpy[i] == 0)
            baseline += customers[i];

    int extra = 0, bestExtra = 0;

    for (int right = 0; right < customers.Length; right++)
    {
        if (grumpy[right] == 1)
            extra += customers[right];

        if (right >= minutes)
        {
            int outgoing = right - minutes;
            if (grumpy[outgoing] == 1)
                extra -= customers[outgoing];
        }

        // Only evaluate complete windows of length 'minutes'.
        if (right >= minutes - 1)
            bestExtra = Math.Max(bestExtra, extra);
    }

    return baseline + bestExtra;
}
~~~

## 29. Longest Substring with At Most K Distinct Characters — #340
**Pattern:** variable window + frequency map.
~~~csharp
public int LengthOfLongestSubstringKDistinct(string s, int k)
{
    if (k <= 0) return 0;

    var count = new Dictionary<char, int>();
    int left = 0, best = 0;

    for (int right = 0; right < s.Length; right++)
    {
        char c = s[right];
        count[c] = count.TryGetValue(c, out int old) ? old + 1 : 1;

        while (count.Count > k)
        {
            char outgoing = s[left++];
            if (--count[outgoing] == 0)
                count.Remove(outgoing);
        }

        best = Math.Max(best, right - left + 1);
    }
    return best;
}
~~~

## 30. Max Value of Equation — #1499
For sorted points and xj - xi <= k:
`yi + yj + |xi - xj| = (yi - xi) + (yj + xj)`

Maintain a decreasing deque of candidate values yi - xi.
~~~csharp
public int FindMaxValueOfEquation(int[][] points, int k)
{
    var deque = new LinkedList<int>();
    long best = long.MinValue;

    for (int j = 0; j < points.Length; j++)
    {
        int x = points[j][0], y = points[j][1];

        while (deque.Count > 0 &&
               x - points[deque.First.Value][0] > k)
            deque.RemoveFirst();

        if (deque.Count > 0)
        {
            int i = deque.First.Value;
            long candidate = (long)points[i][1] - points[i][0] +
                             y + x;
            best = Math.Max(best, candidate);
        }

        long currentValue = (long)y - x;
        while (deque.Count > 0)
        {
            int last = deque.Last.Value;
            long lastValue = (long)points[last][1] - points[last][0];
            if (lastValue > currentValue) break;
            deque.RemoveLast();
        }

        deque.AddLast(j);
    }

    return best == long.MinValue ? -1 : (int)best;
}
~~~
The points are already sorted by x as guaranteed by the problem. If adapting this method to arbitrary input, sort first while preserving the required point data.

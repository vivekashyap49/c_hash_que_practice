# 15 — P1 Hashing DSA Solutions (C#)

## 16. Top K Frequent Elements — #347 | O(n) expected
~~~csharp
public int[] TopKFrequent(int[] nums, int k)
{
    var frequency = new Dictionary<int, int>();
    foreach (int x in nums)
        frequency[x] = frequency.TryGetValue(x, out int old) ? old + 1 : 1;

    var buckets = new List<int>[nums.Length + 1];
    foreach (var pair in frequency)
    {
        if (buckets[pair.Value] == null) buckets[pair.Value] = new List<int>();
        buckets[pair.Value].Add(pair.Key);
    }

    var answer = new List<int>();
    for (int f = buckets.Length - 1; f >= 1 && answer.Count < k; f--)
    {
        if (buckets[f] == null) continue;
        foreach (int value in buckets[f])
        {
            answer.Add(value);
            if (answer.Count == k) break;
        }
    }
    return answer.ToArray();
}
~~~

## 17. 4Sum II — #454 | O(n^2) expected
~~~csharp
public int FourSumCount(int[] nums1, int[] nums2, int[] nums3, int[] nums4)
{
    var frequency = new Dictionary<int, int>();
    foreach (int a in nums1)
        foreach (int b in nums2)
        {
            int sum = a + b;
            frequency[sum] = frequency.TryGetValue(sum, out int old) ? old + 1 : 1;
        }

    int answer = 0;
    foreach (int c in nums3)
        foreach (int d in nums4)
            if (frequency.TryGetValue(-(c + d), out int count))
                answer += count;

    return answer;
}
~~~
The problem constraints keep pair sums within Int32. Use long keys for larger custom constraints.

## 18. Contiguous Array — #525 | O(n) expected
~~~csharp
public int FindMaxLength(int[] nums)
{
    var firstIndex = new Dictionary<int, int> { [0] = -1 };
    int balance = 0, best = 0;

    for (int i = 0; i < nums.Length; i++)
    {
        balance += nums[i] == 1 ? 1 : -1;
        if (firstIndex.TryGetValue(balance, out int previous))
            best = Math.Max(best, i - previous);
        else
            firstIndex[balance] = i;
    }
    return best;
}
~~~
Assumes the input contains only 0 and 1.

## 19. Subarray Sums Divisible by K — #974 | O(n) expected
~~~csharp
public int SubarraysDivByK(int[] nums, int k)
{
    var frequency = new Dictionary<long, int> { [0] = 1 };
    long prefix = 0;
    int answer = 0;

    foreach (int x in nums)
    {
        prefix += x;
        long remainder = ((prefix % k) + k) % k;
        if (frequency.TryGetValue(remainder, out int count))
            answer += count;
        frequency[remainder] = frequency.TryGetValue(remainder, out int old) ? old + 1 : 1;
    }
    return answer;
}
~~~
Assumes k > 0.

## 20. Longest Subarray With Sum K — GFG pattern | O(n) expected
~~~csharp
public int LongestSubarraySumK(int[] arr, long k)
{
    var firstIndex = new Dictionary<long, int> { [0] = -1 };
    long prefix = 0;
    int best = 0;

    for (int i = 0; i < arr.Length; i++)
    {
        prefix += arr[i];
        if (firstIndex.TryGetValue(prefix - k, out int start))
            best = Math.Max(best, i - start);
        if (!firstIndex.ContainsKey(prefix))
            firstIndex[prefix] = i;
    }
    return best;
}
~~~

## 21. Count Number of Nice Subarrays — #1248 | O(n) expected
~~~csharp
public int NumberOfSubarrays(int[] nums, int k)
{
    var frequency = new Dictionary<int, int> { [0] = 1 };
    int oddCount = 0, answer = 0;

    foreach (int x in nums)
    {
        if (x % 2 != 0) oddCount++;
        if (frequency.TryGetValue(oddCount - k, out int count))
            answer += count;
        frequency[oddCount] = frequency.TryGetValue(oddCount, out int old) ? old + 1 : 1;
    }
    return answer;
}
~~~

## 22. Binary Subarrays With Sum — #930 | O(n) expected
~~~csharp
public int NumSubarraysWithSum(int[] nums, int goal)
{
    var frequency = new Dictionary<int, int> { [0] = 1 };
    int prefix = 0, answer = 0;

    foreach (int x in nums)
    {
        prefix += x;
        if (frequency.TryGetValue(prefix - goal, out int count))
            answer += count;
        frequency[prefix] = frequency.TryGetValue(prefix, out int old) ? old + 1 : 1;
    }
    return answer;
}
~~~

## 23. Equal Row and Column Pairs — #2352 | O(n^2) expected
~~~csharp
public int EqualPairs(int[][] grid)
{
    int n = grid.Length;
    var rowCount = new Dictionary<string, int>();

    for (int r = 0; r < n; r++)
    {
        string key = string.Join(",", grid[r]);
        rowCount[key] = rowCount.TryGetValue(key, out int old) ? old + 1 : 1;
    }

    int answer = 0;
    for (int c = 0; c < n; c++)
    {
        int[] column = new int[n];
        for (int r = 0; r < n; r++) column[r] = grid[r][c];

        string key = string.Join(",", column);
        if (rowCount.TryGetValue(key, out int count)) answer += count;
    }
    return answer;
}
~~~

## 24. Sort Characters By Frequency — #451 | O(n)
~~~csharp
public string FrequencySort(string s)
{
    var frequency = new Dictionary<char, int>();
    foreach (char c in s)
        frequency[c] = frequency.TryGetValue(c, out int old) ? old + 1 : 1;

    var buckets = new List<char>[s.Length + 1];
    foreach (var pair in frequency)
    {
        if (buckets[pair.Value] == null) buckets[pair.Value] = new List<char>();
        buckets[pair.Value].Add(pair.Key);
    }

    var answer = new StringBuilder();
    for (int f = buckets.Length - 1; f >= 1; f--)
        if (buckets[f] != null)
            foreach (char c in buckets[f])
                answer.Append(c, f);

    return answer.ToString();
}
~~~

## 25. Intersection of Two Arrays II — #350 | O(n+m) expected
~~~csharp
public int[] Intersect(int[] nums1, int[] nums2)
{
    var frequency = new Dictionary<int, int>();
    foreach (int x in nums1)
        frequency[x] = frequency.TryGetValue(x, out int old) ? old + 1 : 1;

    var answer = new List<int>();
    foreach (int x in nums2)
    {
        if (frequency.TryGetValue(x, out int count) && count > 0)
        {
            answer.Add(x);
            frequency[x] = count - 1;
        }
    }
    return answer.ToArray();
}
~~~

## 26. Check If N and Its Double Exist — #1346 | O(n) expected
~~~csharp
public bool CheckIfExist(int[] arr)
{
    var seen = new HashSet<int>();
    foreach (int x in arr)
    {
        long twice = 2L * x;
        if (twice >= int.MinValue && twice <= int.MaxValue &&
            seen.Contains((int)twice))
            return true;

        if (x % 2 == 0 && seen.Contains(x / 2))
            return true;

        seen.Add(x);
    }
    return false;
}
~~~

## 27. Find Common Characters — #1002 | O(total characters)
Assumption: lowercase English letters.
~~~csharp
public IList<string> CommonChars(string[] words)
{
    var answer = new List<string>();
    if (words.Length == 0) return answer;

    int[] minimum = new int[26];
    Array.Fill(minimum, int.MaxValue);

    foreach (string word in words)
    {
        int[] current = new int[26];
        foreach (char c in word) current[c - 'a']++;

        for (int i = 0; i < 26; i++)
            minimum[i] = Math.Min(minimum[i], current[i]);
    }

    for (int i = 0; i < 26; i++)
        for (int count = 0; count < minimum[i]; count++)
            answer.Add(((char)('a' + i)).ToString());

    return answer;
}
~~~

## 28. Number of Good Pairs — #1512 | O(n) expected
~~~csharp
public int NumIdenticalPairs(int[] nums)
{
    var frequency = new Dictionary<int, int>();
    int answer = 0;

    foreach (int x in nums)
    {
        if (frequency.TryGetValue(x, out int count))
        {
            answer += count;
            frequency[x] = count + 1;
        }
        else frequency[x] = 1;
    }
    return answer;
}
~~~

## 29. Pairs of Songs Divisible by 60 — #1010 | O(n)
~~~csharp
public int NumPairsDivisibleBy60(int[] time)
{
    int[] frequency = new int[60];
    int answer = 0;

    foreach (int duration in time)
    {
        int remainder = duration % 60;
        int needed = (60 - remainder) % 60;
        answer += frequency[needed];
        frequency[remainder]++;
    }
    return answer;
}
~~~

## 30. Count Number of Bad Pairs — #2364 | O(n) expected
~~~csharp
public long CountBadPairs(int[] nums)
{
    var frequency = new Dictionary<long, long>();
    long goodPairs = 0;
    int n = nums.Length;

    for (int i = 0; i < n; i++)
    {
        long key = (long)i - nums[i];
        if (frequency.TryGetValue(key, out long count))
        {
            goodPairs += count;
            frequency[key] = count + 1;
        }
        else frequency[key] = 1;
    }

    long totalPairs = (long)n * (n - 1) / 2;
    return totalPairs - goodPairs;
}
~~~

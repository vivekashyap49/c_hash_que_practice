# 13 — P1 Dynamic Programming Solutions (Questions 13–30)

LeetCode-style methods; add `using System;` and `using System.Collections.Generic;` as needed. Each method is a separate solution, not one class to paste together.

## 13. House Robber II — #213
The first and last houses are adjacent. Solve two linear ranges: exclude the last house or exclude the first.
~~~csharp
public int Rob(int[] nums)
{
    if (nums.Length == 1) return nums[0];

    int RobRange(int left, int right)
    {
        int twoBack = 0, oneBack = 0;

        for (int i = left; i <= right; i++)
        {
            int current = Math.Max(oneBack, twoBack + nums[i]);
            twoBack = oneBack;
            oneBack = current;
        }

        return oneBack;
    }

    return Math.Max(
        RobRange(0, nums.Length - 2),
        RobRange(1, nums.Length - 1));
}
~~~
Time O(n), space O(1).

## 14. Coin Change II — #518
Coin loop outside means combinations are counted without treating different orders as different answers.
~~~csharp
public int Change(int amount, int[] coins)
{
    int[] dp = new int[amount + 1];
    dp[0] = 1;

    foreach (int coin in coins)
        for (int value = coin; value <= amount; value++)
            dp[value] += dp[value - coin];

    return dp[amount];
}
~~~
Time O(amount × coins.Length), space O(amount).

## 15. Partition Equal Subset Sum — #416
~~~csharp
public bool CanPartition(int[] nums)
{
    int total = 0;
    foreach (int value in nums) total += value;

    if (total % 2 != 0) return false;

    int target = total / 2;
    bool[] dp = new bool[target + 1];
    dp[0] = true;

    foreach (int value in nums)
    {
        for (int sum = target; sum >= value; sum--)
            dp[sum] = dp[sum] || dp[sum - value];
    }

    return dp[target];
}
~~~
Time O(n × target), space O(target). Descending sum prevents reusing an item.

## 16. Target Sum — #494
Transform to count subsets with sum (total + target)/2.
~~~csharp
public int FindTargetSumWays(int[] nums, int target)
{
    int total = 0;
    foreach (int value in nums) total += value;

    if (Math.Abs(target) > total) return 0;
    if ((total + target) % 2 != 0) return 0;

    int subsetTarget = (total + target) / 2;
    int[] dp = new int[subsetTarget + 1];
    dp[0] = 1;

    foreach (int value in nums)
    {
        for (int sum = subsetTarget; sum >= value; sum--)
            dp[sum] += dp[sum - value];
    }

    return dp[subsetTarget];
}
~~~
Time O(n × subsetTarget), space O(subsetTarget). The problem constraints keep counts within int.

## 17. Word Break — #139
~~~csharp
public bool WordBreak(string s, IList<string> wordDict)
{
    var words = new HashSet<string>(wordDict);
    bool[] dp = new bool[s.Length + 1];
    dp[0] = true;

    for (int end = 1; end <= s.Length; end++)
    {
        for (int start = 0; start < end; start++)
        {
            if (dp[start] &&
                words.Contains(s.Substring(start, end - start)))
            {
                dp[end] = true;
                break;
            }
        }
    }

    return dp[s.Length];
}
~~~
Time O(n²) substring checks plus string allocation costs; space O(n + dictionary). A trie can optimize dictionary lookup.

## 18. Longest Common Subsequence — #1143
~~~csharp
public int LongestCommonSubsequence(string text1, string text2)
{
    int m = text1.Length, n = text2.Length;
    int[,] dp = new int[m + 1, n + 1];

    for (int i = 1; i <= m; i++)
    {
        for (int j = 1; j <= n; j++)
        {
            if (text1[i - 1] == text2[j - 1])
                dp[i, j] = dp[i - 1, j - 1] + 1;
            else
                dp[i, j] = Math.Max(dp[i - 1, j],
                                    dp[i, j - 1]);
        }
    }

    return dp[m, n];
}
~~~
Time O(mn), space O(mn).

## 19. Number of Longest Increasing Subsequences — #673
~~~csharp
public int FindNumberOfLIS(int[] nums)
{
    int n = nums.Length;
    if (n == 0) return 0;

    int[] length = new int[n];
    int[] count = new int[n];
    Array.Fill(length, 1);
    Array.Fill(count, 1);

    int longest = 1;

    for (int i = 0; i < n; i++)
    {
        for (int j = 0; j < i; j++)
        {
            if (nums[j] >= nums[i]) continue;

            if (length[j] + 1 > length[i])
            {
                length[i] = length[j] + 1;
                count[i] = count[j];
            }
            else if (length[j] + 1 == length[i])
            {
                count[i] += count[j];
            }
        }

        longest = Math.Max(longest, length[i]);
    }

    int answer = 0;
    for (int i = 0; i < n; i++)
        if (length[i] == longest)
            answer += count[i];

    return answer;
}
~~~
Time O(n²), space O(n).

## 20. Delete and Earn — #740
~~~csharp
public int DeleteAndEarn(int[] nums)
{
    if (nums.Length == 0) return 0;

    int maxValue = 0;
    foreach (int value in nums)
        maxValue = Math.Max(maxValue, value);

    int[] points = new int[maxValue + 1];
    foreach (int value in nums)
        points[value] += value;

    int twoBack = 0, oneBack = 0;

    for (int value = 0; value <= maxValue; value++)
    {
        int current = Math.Max(oneBack, twoBack + points[value]);
        twoBack = oneBack;
        oneBack = current;
    }

    return oneBack;
}
~~~
Time O(n + maxValue), space O(maxValue).

## 21. Combination Sum IV — #377
Order matters, so iterate target sums first.
~~~csharp
public int CombinationSum4(int[] nums, int target)
{
    int[] dp = new int[target + 1];
    dp[0] = 1;

    for (int sum = 1; sum <= target; sum++)
    {
        foreach (int num in nums)
        {
            if (num <= sum)
                dp[sum] += dp[sum - num];
        }
    }

    return dp[target];
}
~~~
Time O(target × nums.Length), space O(target).

## 22. Last Stone Weight II — #1049
Split stones into two groups with sums as close as possible.
~~~csharp
public int LastStoneWeightII(int[] stones)
{
    int total = 0;
    foreach (int stone in stones) total += stone;

    int target = total / 2;
    bool[] dp = new bool[target + 1];
    dp[0] = true;

    foreach (int stone in stones)
        for (int sum = target; sum >= stone; sum--)
            dp[sum] = dp[sum] || dp[sum - stone];

    for (int sum = target; sum >= 0; sum--)
        if (dp[sum])
            return total - 2 * sum;

    return 0;
}
~~~
Time O(n × total), space O(total).

## 23. Ones and Zeroes — #474
Two capacities form a 0/1 knapsack. Iterate both dimensions downward.
~~~csharp
public int FindMaxForm(string[] strs, int m, int n)
{
    int[,] dp = new int[m + 1, n + 1];

    foreach (string s in strs)
    {
        int zeros = 0, ones = 0;

        foreach (char ch in s)
        {
            if (ch == '0') zeros++;
            else ones++;
        }

        for (int i = m; i >= zeros; i--)
        {
            for (int j = n; j >= ones; j--)
            {
                dp[i, j] = Math.Max(
                    dp[i, j],
                    dp[i - zeros, j - ones] + 1);
            }
        }
    }

    return dp[m, n];
}
~~~
Time O(numberOfStrings × m × n + totalCharacters), space O(mn).

## 24. Longest Common Substring — #718
Only contiguous matching characters extend the diagonal.
~~~csharp
public int FindLength(int[] nums1, int[] nums2)
{
    int[,] dp = new int[nums1.Length + 1, nums2.Length + 1];
    int best = 0;

    for (int i = 1; i <= nums1.Length; i++)
    {
        for (int j = 1; j <= nums2.Length; j++)
        {
            if (nums1[i - 1] == nums2[j - 1])
            {
                dp[i, j] = dp[i - 1, j - 1] + 1;
                best = Math.Max(best, dp[i, j]);
            }
        }
    }

    return best;
}
~~~
Time O(mn), space O(mn).

## 25. Longest Palindromic Subsequence — #516
~~~csharp
public int LongestPalindromeSubseq(string s)
{
    int n = s.Length;
    int[,] dp = new int[n, n];

    for (int i = n - 1; i >= 0; i--)
    {
        dp[i, i] = 1;

        for (int j = i + 1; j < n; j++)
        {
            if (s[i] == s[j])
                dp[i, j] = 2 + (j == i + 1 ? 0 : dp[i + 1, j - 1]);
            else
                dp[i, j] = Math.Max(dp[i + 1, j], dp[i, j - 1]);
        }
    }

    return n == 0 ? 0 : dp[0, n - 1];
}
~~~
Time O(n²), space O(n²).

## 26. Palindromic Substrings — #647
Center expansion is simpler than a 2D table.
~~~csharp
public int CountSubstrings(string s)
{
    int count = 0;

    void Expand(int left, int right)
    {
        while (left >= 0 && right < s.Length &&
               s[left] == s[right])
        {
            count++;
            left--;
            right++;
        }
    }

    for (int i = 0; i < s.Length; i++)
    {
        Expand(i, i);
        Expand(i, i + 1);
    }

    return count;
}
~~~
Time O(n²), space O(1).

## 27. Edit Distance — #72
~~~csharp
public int MinDistance(string word1, string word2)
{
    int m = word1.Length, n = word2.Length;
    int[,] dp = new int[m + 1, n + 1];

    for (int i = 0; i <= m; i++) dp[i, 0] = i;
    for (int j = 0; j <= n; j++) dp[0, j] = j;

    for (int i = 1; i <= m; i++)
    {
        for (int j = 1; j <= n; j++)
        {
            if (word1[i - 1] == word2[j - 1])
                dp[i, j] = dp[i - 1, j - 1];
            else
                dp[i, j] = 1 + Math.Min(
                    dp[i - 1, j - 1],
                    Math.Min(dp[i - 1, j], dp[i, j - 1]));
        }
    }

    return dp[m, n];
}
~~~
Time O(mn), space O(mn).

## 28. Distinct Subsequences — #115
~~~csharp
public int NumDistinct(string s, string t)
{
    int[] dp = new int[t.Length + 1];
    dp[0] = 1;

    foreach (char ch in s)
    {
        for (int j = t.Length; j >= 1; j--)
        {
            if (ch == t[j - 1])
                dp[j] += dp[j - 1];
        }
    }

    return dp[t.Length];
}
~~~
Time O(mn), space O(n). Descending j prevents reusing one source character more than once.

## 29. Interleaving String — #97
~~~csharp
public bool IsInterleave(string s1, string s2, string s3)
{
    int m = s1.Length, n = s2.Length;
    if (m + n != s3.Length) return false;

    bool[,] dp = new bool[m + 1, n + 1];
    dp[0, 0] = true;

    for (int i = 0; i <= m; i++)
    {
        for (int j = 0; j <= n; j++)
        {
            int k = i + j;
            if (i > 0 && s1[i - 1] == s3[k - 1])
                dp[i, j] |= dp[i - 1, j];

            if (j > 0 && s2[j - 1] == s3[k - 1])
                dp[i, j] |= dp[i, j - 1];
        }
    }

    return dp[m, n];
}
~~~
Time O(mn), space O(mn).

## 30. Maximum Length of Pair Chain — #646 (Greedy contrast)
This problem is included to compare DP with a simpler greedy solution.
~~~csharp
public int FindLongestChain(int[][] pairs)
{
    Array.Sort(pairs, (a, b) => a[1].CompareTo(b[1]));

    int count = 0;
    int lastEnd = int.MinValue;

    foreach (int[] pair in pairs)
    {
        if (pair[0] > lastEnd)
        {
            count++;
            lastEnd = pair[1];
        }
    }

    return count;
}
~~~
Time O(n log n), extra space depends on sorting. Pair compatibility is strict: next start must be greater than previous end.

# 06 — Subsequence and Sequence DP

Subsequence DP processes sequences while deciding whether to take or skip elements.

## 1. Longest Increasing Subsequence (LIS)
The O(n²) recurrence is:
`dp[i] = 1 + max(dp[j])` for all j < i where nums[j] < nums[i].

The optimized O(n log n) method maintains the smallest possible tail for each subsequence length:
~~~csharp
public int LengthOfLIS(int[] nums)
{
    var tails = new List<int>();

    foreach (int value in nums)
    {
        int left = 0, right = tails.Count;

        while (left < right)
        {
            int mid = left + (right - left) / 2;

            if (tails[mid] < value)
                left = mid + 1;
            else
                right = mid;
        }

        if (left == tails.Count)
            tails.Add(value);
        else
            tails[left] = value;
    }

    return tails.Count;
}
~~~
Time O(n log n), space O(n). `tails` is not necessarily an actual subsequence; its length gives the LIS length.

## 2. Longest Common Subsequence (LCS)
State `dp[i][j]` = LCS length of prefixes of lengths i and j.
- If characters match: `1 + dp[i-1][j-1]`.
- Otherwise: `max(dp[i-1][j], dp[i][j-1])`.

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
                dp[i, j] = Math.Max(dp[i - 1, j], dp[i, j - 1]);
        }
    }

    return dp[m, n];
}
~~~
Time O(mn), space O(mn).

## 3. Number of Longest Increasing Subsequences
Maintain two arrays:
- `length[i]`: LIS length ending at i.
- `count[i]`: number of LISs of that length ending at i.

For each j < i with nums[j] < nums[i], either replace the best length/count or add counts when tied.

## 4. Longest Common Substring
Unlike LCS, matching characters extend only the diagonal; a mismatch resets the current cell to zero. The substring must be contiguous.

## 5. Is Subsequence
A two-pointer greedy scan is enough for a single query. For many queries against the same text, preprocess next-occurrence positions or use indexed positions.

## 6. Sequence problem distinctions

| Problem | Contiguous? | Order preserved? |
|---|---|---|
| Subarray | Yes | Yes |
| Substring | Yes | Yes |
| Subsequence | No | Yes |
| Subset | No | No |

## 7. Common mistakes
- Using <= instead of < for strictly increasing LIS.
- Confusing subsequence with substring.
- Returning the final cell when the answer is the maximum over all ending positions.
- Assuming the optimized LIS `tails` array is itself a valid answer sequence.
- Forgetting the empty-prefix row/column in 2D DP.

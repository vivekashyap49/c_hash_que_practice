# 12 — P0 Dynamic Programming Solutions (Questions 1–12)

LeetCode-style methods. Add `using System;` and `using System.Collections.Generic;` when needed. Follow the exact signature required by the judge.

## 1. Fibonacci Number — #509
**State:** F(i) is the ith Fibonacci number.
~~~csharp
public int Fib(int n)
{
    if (n <= 1) return n;

    int a = 0, b = 1;

    for (int i = 2; i <= n; i++)
    {
        int current = a + b;
        a = b;
        b = current;
    }

    return b;
}
~~~
Time O(n), space O(1).

## 2. Climbing Stairs — #70
**Transition:** ways[i] = ways[i-1] + ways[i-2].
~~~csharp
public int ClimbStairs(int n)
{
    if (n <= 2) return n;

    int oneBack = 2, twoBack = 1;

    for (int i = 3; i <= n; i++)
    {
        int current = oneBack + twoBack;
        twoBack = oneBack;
        oneBack = current;
    }

    return oneBack;
}
~~~
Time O(n), space O(1).

## 3. Min Cost Climbing Stairs — #746
~~~csharp
public int MinCostClimbingStairs(int[] cost)
{
    int twoBack = 0, oneBack = 0;

    for (int i = 2; i <= cost.Length; i++)
    {
        int current = Math.Min(
            oneBack + cost[i - 1],
            twoBack + cost[i - 2]);

        twoBack = oneBack;
        oneBack = current;
    }

    return oneBack;
}
~~~
Time O(n), space O(1).

## 4. House Robber — #198
~~~csharp
public int Rob(int[] nums)
{
    int twoBack = 0, oneBack = 0;

    foreach (int value in nums)
    {
        int current = Math.Max(oneBack, twoBack + value);
        twoBack = oneBack;
        oneBack = current;
    }

    return oneBack;
}
~~~
Time O(n), space O(1).

## 5. Maximum Subarray — #53
~~~csharp
public int MaxSubArray(int[] nums)
{
    int current = nums[0], best = nums[0];

    for (int i = 1; i < nums.Length; i++)
    {
        current = Math.Max(nums[i], current + nums[i]);
        best = Math.Max(best, current);
    }

    return best;
}
~~~
Time O(n), space O(1). Input is non-empty.

## 6. Coin Change — #322
~~~csharp
public int CoinChange(int[] coins, int amount)
{
    int[] dp = new int[amount + 1];
    Array.Fill(dp, amount + 1);
    dp[0] = 0;

    for (int value = 1; value <= amount; value++)
    {
        foreach (int coin in coins)
        {
            if (coin <= value)
                dp[value] = Math.Min(dp[value],
                                     dp[value - coin] + 1);
        }
    }

    return dp[amount] > amount ? -1 : dp[amount];
}
~~~
Time O(amount × coins.Length), space O(amount).

## 7. Unique Paths — #62
~~~csharp
public int UniquePaths(int m, int n)
{
    int[] dp = new int[n];
    Array.Fill(dp, 1);

    for (int r = 1; r < m; r++)
        for (int c = 1; c < n; c++)
            dp[c] += dp[c - 1];

    return dp[n - 1];
}
~~~
Time O(mn), space O(n). The problem's constraints ensure the result fits the required return type.

## 8. Unique Paths II — #63
~~~csharp
public int UniquePathsWithObstacles(int[][] obstacleGrid)
{
    int rows = obstacleGrid.Length;
    int cols = obstacleGrid[0].Length;
    int[] dp = new int[cols];

    dp[0] = obstacleGrid[0][0] == 1 ? 0 : 1;

    for (int r = 0; r < rows; r++)
    {
        for (int c = 0; c < cols; c++)
        {
            if (obstacleGrid[r][c] == 1)
                dp[c] = 0;
            else if (c > 0)
                dp[c] += dp[c - 1];
        }
    }

    return dp[cols - 1];
}
~~~
Time O(mn), space O(n).

## 9. Minimum Path Sum — #64
~~~csharp
public int MinPathSum(int[][] grid)
{
    int rows = grid.Length;
    int cols = grid[0].Length;
    int[] dp = new int[cols];

    for (int r = 0; r < rows; r++)
    {
        for (int c = 0; c < cols; c++)
        {
            if (r == 0 && c == 0)
                dp[c] = grid[r][c];
            else if (r == 0)
                dp[c] = dp[c - 1] + grid[r][c];
            else if (c == 0)
                dp[c] += grid[r][c];
            else
                dp[c] = Math.Min(dp[c], dp[c - 1]) + grid[r][c];
        }
    }

    return dp[cols - 1];
}
~~~
Time O(mn), space O(n).

## 10. Triangle — #120
~~~csharp
public int MinimumTotal(IList<IList<int>> triangle)
{
    int n = triangle.Count;
    int[] dp = new int[n];

    for (int c = 0; c < n; c++)
        dp[c] = triangle[n - 1][c];

    for (int r = n - 2; r >= 0; r--)
        for (int c = 0; c <= r; c++)
            dp[c] = triangle[r][c] +
                    Math.Min(dp[c], dp[c + 1]);

    return dp[0];
}
~~~
Time O(n²), space O(n).

## 11. Decode Ways — #91
~~~csharp
public int NumDecodings(string s)
{
    int n = s.Length;
    if (n == 0 || s[0] == '0') return 0;

    int[] dp = new int[n + 1];
    dp[0] = 1;
    dp[1] = 1;

    for (int i = 2; i <= n; i++)
    {
        if (s[i - 1] != '0')
            dp[i] += dp[i - 1];

        int twoDigit = (s[i - 2] - '0') * 10 +
                       (s[i - 1] - '0');

        if (twoDigit >= 10 && twoDigit <= 26)
            dp[i] += dp[i - 2];
    }

    return dp[n];
}
~~~
Time O(n), space O(n). This follows the problem's guarantee that the answer fits in int.

## 12. Longest Increasing Subsequence — #300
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
Time O(n log n), space O(n). This returns the length, not the actual subsequence.

## P0 revision
- Fibonacci / Climbing Stairs: previous two states.
- House Robber: take or skip.
- Coin Change: minimum over previous amounts.
- Grid paths: top + left.
- Decode Ways: one-character and two-character transitions.
- LIS: binary search over smallest tails.

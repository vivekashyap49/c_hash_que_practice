# Dynamic Programming — C# DSA Practice

## Workflow
Define the state in plain English, write recurrence, set base cases, choose iteration order, then optimize memory. Do not memorize code without understanding what dp[i] means.

## P0
[Climbing Stairs #70](https://leetcode.com/problems/climbing-stairs/), [Fibonacci #509](https://leetcode.com/problems/fibonacci-number/), [Min Cost Climbing #746](https://leetcode.com/problems/min-cost-climbing-stairs/), [House Robber #198](https://leetcode.com/problems/house-robber/), [Maximum Subarray #53](https://leetcode.com/problems/maximum-subarray/), [Coin Change #322](https://leetcode.com/problems/coin-change/), [Unique Paths #62](https://leetcode.com/problems/unique-paths/), [LIS #300](https://leetcode.com/problems/longest-increasing-subsequence/).

## P1
[House Robber II #213](https://leetcode.com/problems/house-robber-ii/), [Coin Change II #518](https://leetcode.com/problems/coin-change-ii/), [Partition Equal Subset #416](https://leetcode.com/problems/partition-equal-subset-sum/), [LCS #1143](https://leetcode.com/problems/longest-common-subsequence/), [Word Break #139](https://leetcode.com/problems/word-break/), [Decode Ways #91](https://leetcode.com/problems/decode-ways/), [Minimum Path Sum #64](https://leetcode.com/problems/minimum-path-sum/), [Target Sum #494](https://leetcode.com/problems/target-sum/).

## P2
[Edit Distance #72](https://leetcode.com/problems/edit-distance/), [Distinct Subsequences #115](https://leetcode.com/problems/distinct-subsequences/), [Stock Cooldown #309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/), [Regex Matching #10](https://leetcode.com/problems/regular-expression-matching/), [Burst Balloons #312](https://leetcode.com/problems/burst-balloons/).

## C# House Robber — O(n), O(1)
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

## C# Coin Change — O(amount*coins), O(amount)
~~~csharp
public int CoinChange(int[] coins, int amount)
{
    int[] dp = new int[amount + 1];
    Array.Fill(dp, amount + 1);
    dp[0] = 0;
    for (int value = 1; value <= amount; value++)
        foreach (int coin in coins)
            if (coin <= value)
                dp[value] = Math.Min(dp[value], dp[value - coin] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}
~~~

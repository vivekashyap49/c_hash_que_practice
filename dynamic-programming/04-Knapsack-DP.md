# 04 — Knapsack Dynamic Programming

Knapsack problems decide which items to use under a capacity or target constraint.

## 1. 0/1 Knapsack
Each item can be selected at most once.

State: `dp[w]` = maximum value achievable with capacity at most w after processing items so far.

~~~csharp
public int Knapsack(int[] weights, int[] values, int capacity)
{
    int[] dp = new int[capacity + 1];

    for (int i = 0; i < weights.Length; i++)
    {
        for (int w = capacity; w >= weights[i]; w--)
        {
            dp[w] = Math.Max(
                dp[w],
                dp[w - weights[i]] + values[i]);
        }
    }

    return dp[capacity];
}
~~~
Time O(nW), space O(W). Descending capacity is essential.

## 2. Unbounded Knapsack
Each item may be selected multiple times. Iterate capacity upward:
~~~csharp
for (int i = 0; i < weights.Length; i++)
{
    for (int w = weights[i]; w <= capacity; w++)
    {
        dp[w] = Math.Max(
            dp[w],
            dp[w - weights[i]] + values[i]);
    }
}
~~~

## 3. Subset Sum
Can a subset sum to target? Use a boolean 0/1 knapsack:
~~~csharp
public bool CanMakeSum(int[] nums, int target)
{
    bool[] dp = new bool[target + 1];
    dp[0] = true;

    foreach (int num in nums)
    {
        for (int sum = target; sum >= num; sum--)
            dp[sum] = dp[sum] || dp[sum - num];
    }

    return dp[target];
}
~~~

## 4. Partition Equal Subset Sum
If the total sum is odd, equal partition is impossible. Otherwise, ask whether a subset sums to total/2.

## 5. Coin Change — minimum number of coins
`dp[x]` = minimum coins needed to make amount x:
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
                dp[value] = Math.Min(
                    dp[value],
                    dp[value - coin] + 1);
        }
    }

    return dp[amount] > amount ? -1 : dp[amount];
}
~~~
Time O(amount × numberOfCoins), space O(amount).

## 6. Coin Change II — number of combinations
Loop over coins first and amounts upward. This counts combinations, not permutations:
~~~csharp
public int Change(int amount, int[] coins)
{
    int[] dp = new int[amount + 1];
    dp[0] = 1;

    foreach (int coin in coins)
    {
        for (int value = coin; value <= amount; value++)
            dp[value] += dp[value - coin];
    }

    return dp[amount];
}
~~~
Use long or modulo if the problem's constraints require it.

## 7. Combination Sum IV — number of ordered sequences
Loop over target values first, then candidate numbers. The order of choices matters, so different sequences are counted separately.

## 8. Target Sum
Transform plus/minus assignment into a subset-sum count:
- Let P be the sum of numbers assigned plus.
- `P - (total - P) = target`
- Therefore `P = (total + target) / 2`.
Check range and parity before running count DP.

## 9. 2D vs 1D knapsack
Use 2D DP first when it makes the recurrence clear. Compress to 1D only after identifying which previous row is needed and choosing the correct loop direction.

## 10. Frequent mistakes
- Iterating downward for an unbounded item.
- Iterating upward for a 0/1 item.
- Confusing combinations with permutations.
- Forgetting dp[0] = 1 for counting ways.
- Using int for a count that may overflow.
- Returning false for target zero even though the empty subset is valid.

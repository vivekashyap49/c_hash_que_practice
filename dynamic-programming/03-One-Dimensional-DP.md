# 03 — One-Dimensional Dynamic Programming

1D DP often models a sequence, index, stair, house, or prefix.

## 1. Fibonacci / Climbing Stairs
`dp[i]` stores the number of ways to reach i when the final move is one or two steps:
~~~csharp
public int ClimbStairs(int n)
{
    if (n <= 2) return n;

    int oneBack = 2;
    int twoBack = 1;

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

## 2. Min Cost Climbing Stairs
Define dp[i] as the minimum cost to stand on step i. The top is beyond the last array index:
~~~csharp
public int MinCostClimbingStairs(int[] cost)
{
    int twoBack = 0;
    int oneBack = 0;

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

## 3. House Robber
Choose between skipping the current house and robbing it:
~~~csharp
public int Rob(int[] nums)
{
    int twoBack = 0;
    int oneBack = 0;

    foreach (int money in nums)
    {
        int current = Math.Max(oneBack, twoBack + money);
        twoBack = oneBack;
        oneBack = current;
    }

    return oneBack;
}
~~~
Time O(n), space O(1).

## 4. Maximum Subarray — Kadane's algorithm
At each index, either start a new subarray or extend the previous one:
~~~csharp
public int MaxSubArray(int[] nums)
{
    int current = nums[0];
    int best = nums[0];

    for (int i = 1; i < nums.Length; i++)
    {
        current = Math.Max(nums[i], current + nums[i]);
        best = Math.Max(best, current);
    }

    return best;
}
~~~
Time O(n), space O(1). Assumes nums is non-empty.

## 5. Delete and Earn
Taking value x earns x times its frequency and removes x-1 and x+1. Compress the problem into House Robber over values:
- `points[x] = x * frequency[x]`
- Apply the House Robber recurrence over the value range.

## 6. Decode Ways
At position i, use one valid single digit or one valid two-digit number. A leading zero cannot be decoded. See the full implementation in the P0 solution file.

## 7. Common 1D patterns
- Take / skip.
- One-step / two-step predecessor.
- Prefix best.
- State machine with a few variables.
- Value-frequency compression.
- Number of ways vs minimum cost (same state, different aggregation).

## 8. Watch the aggregation
- Minimum-cost DP: initialize with a large INF and use Math.Min.
- Maximum-value DP: initialize with a suitably small value if negative answers are possible.
- Counting DP: add ways; use long or modulo if constraints require it.
- Boolean DP: combine reachable states with OR.

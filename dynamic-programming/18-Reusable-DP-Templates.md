# 18 — Reusable Dynamic Programming Templates in C#

## 1. Memoization template
~~~csharp
int[] memo = new int[n + 1];
Array.Fill(memo, -1);

int Solve(int state)
{
    if (state == 0) return 0;
    if (memo[state] != -1) return memo[state];

    int answer = int.MaxValue;
    // Evaluate valid previous states.
    memo[state] = answer;
    return answer;
}
~~~
Use a separate visited array if -1 can be a valid result.

## 2. Tabulation template
~~~csharp
int[] dp = new int[n + 1];
dp[0] = 0;

for (int i = 1; i <= n; i++)
{
    // Compute dp[i] from already computed states.
}
~~~

## 3. 0/1 knapsack
~~~csharp
int[] dp = new int[capacity + 1];

foreach (var item in items)
{
    for (int w = capacity; w >= item.Weight; w--)
    {
        dp[w] = Math.Max(
            dp[w],
            dp[w - item.Weight] + item.Value);
    }
}
~~~

## 4. Unbounded knapsack
~~~csharp
foreach (var item in items)
{
    for (int w = item.Weight; w <= capacity; w++)
    {
        dp[w] = Math.Max(
            dp[w],
            dp[w - item.Weight] + item.Value);
    }
}
~~~

## 5. Grid DP with one row
~~~csharp
int[] dp = new int[cols];

for (int r = 0; r < rows; r++)
{
    for (int c = 0; c < cols; c++)
    {
        // dp[c] is the previous-row state;
        // dp[c - 1] is the current-row left state.
    }
}
~~~

## 6. LCS / two-string DP
~~~csharp
int[,] dp = new int[a.Length + 1, b.Length + 1];

for (int i = 1; i <= a.Length; i++)
{
    for (int j = 1; j <= b.Length; j++)
    {
        if (a[i - 1] == b[j - 1])
            dp[i, j] = dp[i - 1, j - 1] + 1;
        else
            dp[i, j] = Math.Max(dp[i - 1, j], dp[i, j - 1]);
    }
}
~~~

## 7. Interval DP
~~~csharp
for (int left = n - 1; left >= 0; left--)
{
    for (int right = left; right < n; right++)
    {
        for (int split = left; split <= right; split++)
        {
            // Combine smaller intervals.
        }
    }
}
~~~

## 8. State-machine DP
~~~csharp
int oldHold = hold;
int oldCash = cash;

cash = Math.Max(oldCash, oldHold + price);
hold = Math.Max(oldHold, oldCash - price);
~~~
Save old states whenever a transition must use the previous day.

## 9. Bitmask DP
~~~csharp
int states = 1 << n;
int[] memo = new int[states];

for (int mask = 0; mask < states; mask++)
{
    bool chosen = (mask & (1 << bit)) != 0;
    int nextMask = mask | (1 << bit);
}
~~~

## 10. C# implementation checklist
- Use the exact method signature expected by the judge.
- Check if the platform runtime supports local functions and the syntax used.
- Initialize min states to INF and max states to negative INF where necessary.
- Use long when sums/products can overflow int.
- Do not use a sentinel that can also be a valid DP answer.
- Validate empty input and zero target behavior.

# 14 — P2 Advanced Dynamic Programming Solutions (Questions 31–45)

LeetCode-style methods; add `using System;` and `using System.Collections.Generic;` as needed. Each method is a separate solution, not one class to paste together.

These problems use state machines, interval DP, multidimensional states, game DP and bitmasks.

## 31. Stock with Cooldown — #309
Three states: hold, sold today, and rest.
~~~csharp
public int MaxProfit(int[] prices)
{
    if (prices.Length == 0) return 0;

    int hold = -prices[0];
    int sold = int.MinValue / 2;
    int rest = 0;

    for (int i = 1; i < prices.Length; i++)
    {
        int oldHold = hold;
        int oldSold = sold;
        int oldRest = rest;

        hold = Math.Max(oldHold, oldRest - prices[i]);
        sold = oldHold + prices[i];
        rest = Math.Max(oldRest, oldSold);
    }

    return Math.Max(sold, rest);
}
~~~
Time O(n), space O(1).

## 32. Stock III — #123
At most two transactions. Track the best state after each buy/sell action.
~~~csharp
public int MaxProfit(int[] prices)
{
    int buy1 = int.MinValue / 2;
    int sell1 = 0;
    int buy2 = int.MinValue / 2;
    int sell2 = 0;

    foreach (int price in prices)
    {
        buy1 = Math.Max(buy1, -price);
        sell1 = Math.Max(sell1, buy1 + price);
        buy2 = Math.Max(buy2, sell1 - price);
        sell2 = Math.Max(sell2, buy2 + price);
    }

    return sell2;
}
~~~
Time O(n), space O(1).

## 33. Stock IV — #188
At most k transactions. Descending transaction updates ensure buy[t] reads the previous day's sell[t-1].
~~~csharp
public int MaxProfit(int k, int[] prices)
{
    int n = prices.Length;
    if (n == 0 || k == 0) return 0;

    if (k >= n / 2)
    {
        int unlimited = 0;
        for (int i = 1; i < n; i++)
            if (prices[i] > prices[i - 1])
                unlimited += prices[i] - prices[i - 1];

        return unlimited;
    }

    int[] buy = new int[k + 1];
    int[] sell = new int[k + 1];

    for (int t = 1; t <= k; t++)
        buy[t] = int.MinValue / 2;

    foreach (int price in prices)
    {
        for (int t = k; t >= 1; t--)
        {
            buy[t] = Math.Max(buy[t], sell[t - 1] - price);
            sell[t] = Math.Max(sell[t], buy[t] + price);
        }
    }

    return sell[k];
}
~~~
Time O(nk), space O(k). The unlimited-transactions shortcut handles large k.

## 34. Stock with Transaction Fee — #714
~~~csharp
public int MaxProfit(int[] prices, int fee)
{
    if (prices.Length == 0) return 0;

    int cash = 0;
    int hold = -prices[0];

    for (int i = 1; i < prices.Length; i++)
    {
        int oldCash = cash;
        cash = Math.Max(cash, hold + prices[i] - fee);
        hold = Math.Max(hold, oldCash - prices[i]);
    }

    return cash;
}
~~~
Time O(n), space O(1).

## 35. Regular Expression Matching — #10
For this problem, '.' matches one character and '*' repeats the preceding pattern element zero or more times.
~~~csharp
public bool IsMatch(string s, string p)
{
    int m = s.Length, n = p.Length;
    bool[,] dp = new bool[m + 1, n + 1];
    dp[0, 0] = true;

    for (int j = 2; j <= n; j++)
        if (p[j - 1] == '*')
            dp[0, j] = dp[0, j - 2];

    bool Matches(char text, char pattern)
    {
        return pattern == '.' || text == pattern;
    }

    for (int i = 1; i <= m; i++)
    {
        for (int j = 1; j <= n; j++)
        {
            if (p[j - 1] == '*')
            {
                dp[i, j] = dp[i, j - 2];

                if (Matches(s[i - 1], p[j - 2]))
                    dp[i, j] |= dp[i - 1, j];
            }
            else if (Matches(s[i - 1], p[j - 1]))
            {
                dp[i, j] = dp[i - 1, j - 1];
            }
        }
    }

    return dp[m, n];
}
~~~
Time O(mn), space O(mn). The input pattern follows the problem's valid-pattern constraint.

## 36. Burst Balloons — #312
Choose the last balloon to burst in each interval. Pad the array with boundary 1s.
~~~csharp
public int MaxCoins(int[] nums)
{
    int n = nums.Length;
    int[] values = new int[n + 2];
    values[0] = 1;
    values[n + 1] = 1;

    for (int i = 0; i < n; i++)
        values[i + 1] = nums[i];

    int[,] dp = new int[n + 2, n + 2];

    for (int left = n; left >= 1; left--)
    {
        for (int right = left; right <= n; right++)
        {
            for (int last = left; last <= right; last++)
            {
                int coins =
                    values[left - 1] * values[last] * values[right + 1] +
                    dp[left, last - 1] +
                    dp[last + 1, right];

                dp[left, right] = Math.Max(dp[left, right], coins);
            }
        }
    }

    return dp[1, n];
}
~~~
Time O(n³), space O(n²). For an empty input, this returns dp[1,0] = 0.

## 37. Maximal Square — #221
~~~csharp
public int MaximalSquare(char[][] matrix)
{
    int rows = matrix.Length;
    if (rows == 0) return 0;

    int cols = matrix[0].Length;
    int[,] dp = new int[rows + 1, cols + 1];
    int bestSide = 0;

    for (int r = 1; r <= rows; r++)
    {
        for (int c = 1; c <= cols; c++)
        {
            if (matrix[r - 1][c - 1] == '1')
            {
                dp[r, c] = 1 + Math.Min(
                    dp[r - 1, c],
                    Math.Min(dp[r, c - 1], dp[r - 1, c - 1]));

                bestSide = Math.Max(bestSide, dp[r, c]);
            }
        }
    }

    return bestSide * bestSide;
}
~~~
Time O(rows × cols), space O(rows × cols).

## 38. Longest Increasing Path in a Matrix — #329
Strictly increasing moves form a DAG. DFS + memoization computes the longest path from each cell.
~~~csharp
public int LongestIncreasingPath(int[][] matrix)
{
    int rows = matrix.Length;
    if (rows == 0) return 0;

    int cols = matrix[0].Length;
    int[,] memo = new int[rows, cols];
    int[] dr = { -1, 1, 0, 0 };
    int[] dc = { 0, 0, -1, 1 };

    int Dfs(int r, int c)
    {
        if (memo[r, c] != 0) return memo[r, c];

        int best = 1;

        for (int d = 0; d < 4; d++)
        {
            int nr = r + dr[d];
            int nc = c + dc[d];

            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
                continue;

            if (matrix[nr][nc] > matrix[r][c])
                best = Math.Max(best, 1 + Dfs(nr, nc));
        }

        memo[r, c] = best;
        return best;
    }

    int answer = 0;

    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++)
            answer = Math.Max(answer, Dfs(r, c));

    return answer;
}
~~~
Time O(rows × cols), space O(rows × cols) plus recursion stack.

## 39. Palindrome Partitioning II — #132
Precompute palindrome substrings, then minimize cuts for each suffix.
~~~csharp
public int MinCut(string s)
{
    int n = s.Length;
    if (n <= 1) return 0;

    bool[,] palindrome = new bool[n, n];

    for (int left = n - 1; left >= 0; left--)
    {
        for (int right = left; right < n; right++)
        {
            palindrome[left, right] =
                s[left] == s[right] &&
                (right - left < 2 ||
                 palindrome[left + 1, right - 1]);
        }
    }

    int[] cuts = new int[n];

    for (int left = n - 1; left >= 0; left--)
    {
        cuts[left] = n - left - 1;

        for (int right = left; right < n; right++)
        {
            if (palindrome[left, right])
            {
                int candidate = right == n - 1
                    ? 0
                    : 1 + cuts[right + 1];

                cuts[left] = Math.Min(cuts[left], candidate);
            }
        }
    }

    return cuts[0];
}
~~~
Time O(n²), space O(n²).

## 40. Minimum Insertions to Make a String Palindrome — #1312
Minimum insertions = string length - longest palindromic subsequence length.
~~~csharp
public int MinInsertions(string s)
{
    int n = s.Length;
    if (n <= 1) return 0;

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

    return n - dp[0, n - 1];
}
~~~
Time O(n²), space O(n²).

## 41. Cherry Pickup II — #1463
State is the two robot columns on the current row. Keep only the next row's states.
~~~csharp
public int CherryPickup(int[][] grid)
{
    int rows = grid.Length;
    int cols = grid[0].Length;
    int[,] next = new int[cols, cols];

    for (int c1 = 0; c1 < cols; c1++)
    {
        for (int c2 = 0; c2 < cols; c2++)
        {
            next[c1, c2] = grid[rows - 1][c1] +
                (c1 == c2 ? 0 : grid[rows - 1][c2]);
        }
    }

    for (int r = rows - 2; r >= 0; r--)
    {
        int[,] current = new int[cols, cols];

        for (int c1 = 0; c1 < cols; c1++)
        {
            for (int c2 = 0; c2 < cols; c2++)
            {
                int bestNext = 0;

                for (int d1 = -1; d1 <= 1; d1++)
                {
                    for (int d2 = -1; d2 <= 1; d2++)
                    {
                        int nc1 = c1 + d1;
                        int nc2 = c2 + d2;

                        if (nc1 >= 0 && nc1 < cols &&
                            nc2 >= 0 && nc2 < cols)
                        {
                            bestNext = Math.Max(
                                bestNext, next[nc1, nc2]);
                        }
                    }
                }

                int cherries = grid[r][c1] +
                    (c1 == c2 ? 0 : grid[r][c2]);

                current[c1, c2] = cherries + bestNext;
            }
        }

        next = current;
    }

    return next[0, cols - 1];
}
~~~
Time O(rows × cols² × 9), space O(cols²).

## 42. Profitable Schemes — #879
Profit is capped at minProfit. Descending people count ensures each crime is used at most once.
~~~csharp
public int ProfitableSchemes(int n, int minProfit,
    int[] group, int[] profit)
{
    const int MOD = 1_000_000_007;
    int[,] dp = new int[n + 1, minProfit + 1];
    dp[0, 0] = 1;

    for (int i = 0; i < group.Length; i++)
    {
        int members = group[i];
        int gain = profit[i];

        for (int people = n; people >= members; people--)
        {
            for (int p = minProfit; p >= 0; p--)
            {
                int newProfit = Math.Min(minProfit, p + gain);
                dp[people, newProfit] =
                    (dp[people, newProfit] +
                     dp[people - members, p]) % MOD;
            }
        }
    }

    int answer = 0;

    for (int people = 0; people <= n; people++)
        answer = (answer + dp[people, minProfit]) % MOD;

    return answer;
}
~~~
Time O(crimes × n × minProfit), space O(n × minProfit).

## 43. Partition Array for Maximum Sum — #1043
Try each possible final block length up to k.
~~~csharp
public int MaxSumAfterPartitioning(int[] arr, int k)
{
    int n = arr.Length;
    int[] dp = new int[n + 1];

    for (int end = 1; end <= n; end++)
    {
        int maxValue = 0;

        for (int length = 1; length <= k && length <= end; length++)
        {
            maxValue = Math.Max(maxValue, arr[end - length]);

            dp[end] = Math.Max(
                dp[end],
                dp[end - length] + maxValue * length);
        }
    }

    return dp[n];
}
~~~
Time O(nk), space O(n).

## 44. Stone Game II — #1140
State (index, M) gives the maximum stones the current player can obtain from the remaining suffix.
~~~csharp
public int StoneGameII(int[] piles)
{
    int n = piles.Length;
    int[] suffix = new int[n + 1];

    for (int i = n - 1; i >= 0; i--)
        suffix[i] = suffix[i + 1] + piles[i];

    int[,] memo = new int[n, n + 1];

    for (int i = 0; i < n; i++)
        for (int m = 0; m <= n; m++)
            memo[i, m] = -1;

    int Dfs(int index, int m)
    {
        if (index >= n) return 0;
        if (index + 2 * m >= n)
            return suffix[index];

        if (memo[index, m] != -1)
            return memo[index, m];

        int best = 0;

        for (int take = 1; take <= 2 * m; take++)
        {
            best = Math.Max(
                best,
                suffix[index] - Dfs(index + take, Math.Max(m, take)));
        }

        memo[index, m] = best;
        return best;
    }

    return Dfs(0, 1);
}
~~~
Time O(n³) in the standard state/transition bound, space O(n²).

## 45. Can I Win — #464
The used-number bitmask uniquely identifies the remaining choices. The current player wins if one choice reaches the target or leaves a losing state for the opponent.
~~~csharp
public bool CanIWin(int maxChoosableInteger, int desiredTotal)
{
    if (desiredTotal <= 0) return true;

    int total = maxChoosableInteger *
                (maxChoosableInteger + 1) / 2;

    if (total < desiredTotal) return false;

    byte[] memo = new byte[1 << maxChoosableInteger];

    bool Dfs(int mask, int remaining)
    {
        if (memo[mask] != 0)
            return memo[mask] == 1;

        for (int value = 1; value <= maxChoosableInteger; value++)
        {
            int bit = 1 << (value - 1);

            if ((mask & bit) != 0)
                continue;

            if (value >= remaining ||
                !Dfs(mask | bit, remaining - value))
            {
                memo[mask] = 1;
                return true;
            }
        }

        memo[mask] = 2;
        return false;
    }

    return Dfs(0, desiredTotal);
}
~~~
Time O(2^n × n), space O(2^n). The problem constrains maxChoosableInteger to a small value (at most 20).

## Advanced review
- Cooldown / fee / transaction count: define stock states before coding.
- Burst Balloons: choose the last item in an interval.
- Palindrome partition: precompute palindrome intervals, then optimize cuts.
- Cherry Pickup II: both robot positions belong in the state.
- Profitable Schemes: cap profit and iterate item capacity downward.
- Can I Win: memoize the subset mask, not just the remaining target.
- Longest Increasing Path: DFS memoization has recursion depth up to the number of cells; if the runtime stack is restrictive, use a topological-layer approach on the increasing-value DAG.

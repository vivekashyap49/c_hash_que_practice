# 02 — DP State Design, Recurrence and Correctness

State design is the most important DP skill. A correct recurrence with unclear state is difficult to implement and debug.

## 1. Define the state in plain English
Examples:
- `dp[i]`: minimum cost to reach stair i.
- `dp[i]`: maximum money obtainable from the first i houses.
- `dp[i][w]`: maximum value using the first i items with capacity at most w.
- `dp[i][j]`: LCS length of the first i characters of one string and first j characters of another.
- `dp[r][c]`: minimum path sum to reach grid cell (r,c).

## 2. Derive transitions from the final decision
Ask: what could the last action have been?

**Climbing Stairs**
To reach stair i, the last jump came from i-1 or i-2:
`dp[i] = dp[i - 1] + dp[i - 2]`.

**House Robber**
At house i:
- Skip it: `dp[i - 1]`.
- Rob it: `dp[i - 2] + nums[i]`.
Therefore:
`dp[i] = max(dp[i - 1], dp[i - 2] + nums[i])`.

**Coin Change**
For each amount x, try every coin c that fits:
`dp[x] = min(dp[x], dp[x - c] + 1)`.

## 3. Base cases are part of the recurrence
Examples:
- Fibonacci: F(0)=0, F(1)=1.
- Coin Change: dp[0]=0 because zero coins make amount zero.
- LCS: dp[0][j]=dp[i][0]=0 because an empty string has no common subsequence.
- Grid paths: the start cell has one way to be reached if it is not blocked.

Do not copy base cases from a different variant of the problem.

## 4. Loop direction changes the meaning
For 0/1 knapsack, an item can be used once. Iterate capacity downward so the current item is not reused:
~~~csharp
for (int w = capacity; w >= weight; w--)
    dp[w] = Math.Max(dp[w], dp[w - weight] + value);
~~~

For unbounded knapsack, an item may be reused. Iterate capacity upward:
~~~csharp
for (int w = weight; w <= capacity; w++)
    dp[w] = Math.Max(dp[w], dp[w - weight] + value);
~~~

This distinction is one of the most important DP implementation details.

## 5. Proving a DP recurrence
A standard proof uses induction:
1. Show base states are correct.
2. Assume smaller states are correct.
3. Show the transition considers every possible final choice.
4. Show each candidate is valid and the best candidate is selected.
5. Conclude the current state is correct.

## 6. Top-down template
~~~csharp
int[] memo = new int[n + 1];
Array.Fill(memo, -1);

int Solve(int state)
{
    if (IsBaseCase(state))
        return BaseAnswer(state);

    if (memo[state] != -1)
        return memo[state];

    int answer = InitialValue;
    // Evaluate all valid transitions.
    memo[state] = answer;
    return answer;
}
~~~
Use a separate visited array or nullable values if -1 can itself be a valid answer.

## 7. Bottom-up template
~~~csharp
int[] dp = new int[n + 1];

// Initialize base states.
dp[0] = 0;

for (int state = 1; state <= n; state++)
{
    // All dependency states must already be computed.
    dp[state] = /* transition */;
}

return dp[n];
~~~

## 8. Common state-design mistakes
- State does not contain enough information to make future decisions.
- State contains unnecessary dimensions, making the solution too large.
- Transition misses one possible final action.
- Base cases do not match the exact meaning of the state.
- Loop direction accidentally permits item reuse.
- Memoization uses a sentinel that can also be a valid answer.
- Integer overflow occurs in counts, costs or products.

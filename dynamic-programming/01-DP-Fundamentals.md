# 01 — Dynamic Programming Fundamentals

## 1. What is Dynamic Programming?
Dynamic Programming (DP) solves a problem by breaking it into smaller, overlapping subproblems and storing their answers so the same work is not repeated.

A DP solution normally needs:
1. **State:** what a subproblem represents.
2. **Transition:** how a state is computed from smaller states.
3. **Base cases:** answers for the smallest states.
4. **Evaluation order:** an order in which dependencies are already known.
5. **Final answer:** the state or combination of states requested by the problem.

## 2. When should you think about DP?
Look for:
- Maximum/minimum value over many possible choices.
- Number of ways to form a target.
- Whether a target or state is reachable.
- Longest/shortest subsequence or path.
- Decisions that affect future choices.
- Repeated subproblems in a recursive solution.

Words such as *minimum*, *maximum*, *number of ways*, *possible*, *longest* and *shortest* are clues, not proof that DP is required.

## 3. Overlapping subproblems
Fibonacci has:
- F(n) = F(n - 1) + F(n - 2)
- F(n - 1) and F(n - 2) both depend on earlier Fibonacci values.

A plain recursive implementation recalculates the same values many times. Memoization stores each computed answer.

## 4. Optimal substructure
A problem has optimal substructure when an optimal solution can be assembled from optimal solutions to smaller subproblems.

Example: in House Robber, after deciding whether to rob the current house, the remaining houses form a smaller instance of the same problem.

## 5. Memoization vs tabulation

| Memoization (top-down) | Tabulation (bottom-up) |
|---|---|
| Recursion + cache | Iterative table |
| Computes states when needed | Often computes all states |
| Natural from a recurrence | Makes iteration order explicit |
| Recursion stack is used | Usually avoids recursion stack |
| Can be easier to write first | Often easier to optimize memory |

Both are DP. Choose the one that makes the state and dependencies clearest.

## 6. Fibonacci example

### Memoization
~~~csharp
public int Fib(int n)
{
    int[] memo = new int[n + 1];
    Array.Fill(memo, -1);

    int Solve(int x)
    {
        if (x <= 1) return x;
        if (memo[x] != -1) return memo[x];

        memo[x] = Solve(x - 1) + Solve(x - 2);
        return memo[x];
    }

    return Solve(n);
}
~~~

### Tabulation
~~~csharp
public int Fib(int n)
{
    if (n <= 1) return n;

    int[] dp = new int[n + 1];
    dp[0] = 0;
    dp[1] = 1;

    for (int i = 2; i <= n; i++)
        dp[i] = dp[i - 1] + dp[i - 2];

    return dp[n];
}
~~~

### Space optimized
~~~csharp
public int Fib(int n)
{
    if (n <= 1) return n;

    int twoBack = 0;
    int oneBack = 1;

    for (int i = 2; i <= n; i++)
    {
        int current = twoBack + oneBack;
        twoBack = oneBack;
        oneBack = current;
    }

    return oneBack;
}
~~~

## 7. DP vs Greedy vs Backtracking

| Technique | Main idea | Typical use |
|---|---|---|
| Greedy | Make a proven safe local choice | Activity selection |
| DP | Compare/reuse answers to overlapping states | Coin Change |
| Backtracking | Explore choices and undo them | Subsets, permutations |
| Graph search | Explore reachable vertices/states | BFS shortest path |

A problem may combine techniques. For example, a DP transition can use binary search or a monotonic queue.

## 8. DP checklist
Before coding, write these on paper:
- `dp[i]` means: ...
- State range: ...
- Transition: ...
- Base cases: ...
- Loop direction: ...
- Answer: ...
- Time: ...
- Space: ...

If you cannot explain what one DP cell means in a sentence, refine the state before writing code.

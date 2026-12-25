# Dynamic Programming — C# DSA Mastery

A structured Dynamic Programming module for C# placement preparation, PRA/HackerRank-style coding assessments and technical interviews.

## Learning path

1. [DP fundamentals](01-DP-Fundamentals.md)
2. [State design, recurrence and correctness](02-State-Design-and-Recurrence.md)
3. [One-dimensional DP](03-One-Dimensional-DP.md)
4. [Knapsack DP](04-Knapsack-DP.md)
5. [Grid DP](05-Grid-DP.md)
6. [Subsequence and sequence DP](06-Subsequence-and-Sequence-DP.md)
7. [String DP](07-String-DP.md)
8. [Stock state-machine DP](08-Stock-State-Machine-DP.md)
9. [Interval and partition DP](09-Interval-and-Partition-DP.md)
10. [Tree and bitmask DP](10-Tree-and-Bitmask-DP.md)
11. [45 must-do DP questions](11-45-Must-Do-DP-Questions.md)
12. [P0 solutions — questions 1–12](12-P0-DP-Solutions.md)
13. [P1 solutions — questions 13–30](13-P1-DP-Solutions.md)
14. [P2 solutions — questions 31–45](14-P2-Advanced-DP-Solutions.md)
15. [PRA / IPA-style exercises](15-PRA-IPA-DP-Exercises.md)
16. [Mock tests and MCQs](16-DP-Mock-Tests-and-MCQs.md)
17. [Revision cheat sheet](17-DP-Revision-Cheat-Sheet.md)
18. [Reusable C# templates](18-Reusable-DP-Templates.md)
19. [Complexity and edge cases](19-DP-Complexity-and-Edge-Cases.md)

## Recommended study order

### Phase 1 — Build the foundation
Read fundamentals and state design. Practise Fibonacci, Climbing Stairs, Min Cost Climbing Stairs, House Robber and Maximum Subarray.

### Phase 2 — Learn knapsack and grids
Understand 0/1 vs unbounded loop direction. Practise Coin Change, Coin Change II, Partition Equal Subset Sum, Unique Paths and Minimum Path Sum.

### Phase 3 — Learn sequences and strings
Practise LIS, LCS, Word Break, Decode Ways, Edit Distance and palindrome problems.

### Phase 4 — Advanced state design
Study stock state machines, interval DP, multidimensional grid states, tree DP and bitmask DP.

## Core C# patterns

### 1D DP
~~~csharp
int twoBack = 0, oneBack = 0;
foreach (int value in nums)
{
    int current = Math.Max(oneBack, twoBack + value);
    twoBack = oneBack;
    oneBack = current;
}
~~~

### 0/1 knapsack — descending capacity
~~~csharp
for (int w = capacity; w >= weight; w--)
    dp[w] = Math.Max(dp[w], dp[w - weight] + value);
~~~

### Unbounded knapsack — ascending capacity
~~~csharp
for (int w = weight; w <= capacity; w++)
    dp[w] = Math.Max(dp[w], dp[w - weight] + value);
~~~

### Two-string DP
~~~csharp
int[,] dp = new int[a.Length + 1, b.Length + 1];
~~~

## Priority levels
- **P0:** Essential foundations and common placement-level DP.
- **P1:** Knapsack, subsequence, string and counting patterns.
- **P2:** Stock, interval, multidimensional, game and bitmask DP.

## Runtime and implementation notes
- Examples use standard C# arrays, collections and local functions.
- Check the compiler/runtime version supplied by the assessment platform.
- Use long or modulo where the problem constraints require it.
- Some methods are written in LeetCode-style signatures; adapt only the wrapper/signature if HackerRank provides a different input format.

## Scope note
This is a curated practice roadmap, not an official TCS question bank or a guarantee of exact assessment questions. It prioritizes transferable DP patterns and includes a greedy contrast problem to practise algorithm selection.

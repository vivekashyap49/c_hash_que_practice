# 00 — Complete Dynamic Programming Study Guide (C#)

A practical guide for learning DP from zero to advanced placement/interview level. Read this before attempting the 70-question roadmap.

## 1. What is Dynamic Programming?

Dynamic Programming (DP) solves a problem by breaking it into smaller states, solving each state once, and reusing the result.

DP is especially useful when:
- **Overlapping subproblems:** the same smaller problem appears repeatedly.
- **Optimal substructure:** an optimal answer can be assembled from optimal answers to smaller states.

Not every recursive problem needs DP. If subproblems do not repeat, memoization may add overhead without helping.

## 2. The six-step DP method

For every problem, write these before coding:

1. **State:** What does dp[...] mean in one precise sentence?
2. **Choice:** What decisions can be made at this state?
3. **Transition:** How does each choice lead to a smaller state?
4. **Base case:** What are the smallest states whose answers are already known?
5. **Order:** In what order can dependencies be computed?
6. **Answer:** Which state or aggregation is the required result?

Example — House Robber:
- State: dp[i] = maximum money obtainable from the first i houses.
- Choice: skip house i, or rob it and skip the previous house.
- Transition: dp[i] = max(dp[i-1], dp[i-2] + nums[i-1]).
- Base: dp[0] = 0, dp[1] = nums[0].
- Answer: dp[n].

## 3. Memoization vs tabulation

| Memoization | Tabulation |
|---|---|
| Top-down recursion | Bottom-up loops |
| Computes only reached states | Often computes every table state |
| Needs recursion stack | Usually avoids recursion stack |
| Natural when recurrence is easy to express recursively | Natural when dependency order is clear |

### Memoization template

~~~csharp
int[] memo = new int[n + 1];
Array.Fill(memo, -1);

int Solve(int state)
{
    if (state <= baseBoundary)
        return BaseAnswer(state);

    if (memo[state] != -1)
        return memo[state];

    int answer = /* combine smaller states */;
    memo[state] = answer;
    return answer;
}
~~~

Use a sentinel only when it cannot be a valid answer. For boolean states, use a separate visited array or nullable value if needed.

### Tabulation template

~~~csharp
int[] dp = new int[n + 1];

// Initialize base cases.
dp[0] = 0;

for (int state = 1; state <= n; state++)
{
    // Read only states already computed.
    dp[state] = /* transition */;
}

return dp[n];
~~~

## 4. Recognize the DP pattern

| Problem clue | Common pattern |
|---|---|
| Answer at index i depends on a few earlier indices | 1D / prefix DP |
| Take or skip an item | 0/1 knapsack |
| An item may be reused | Unbounded knapsack |
| Count combinations to make a target | Coin Change II style |
| Count ordered sequences | Target-first DP |
| Grid path count / min cost | Grid DP |
| Compare two strings or sequences | 2D prefix DP |
| Longest increasing subsequence | LIS / tails |
| Buy, sell, hold, cooldown, fee | State-machine DP |
| Choose a split or last operation in an interval | Interval DP |
| Tree answer depends on children | Tree DP |
| State depends on a small selected subset | Bitmask DP |
| Small choices, alternating players | Game DP / minimax |
| Increasing moves on a matrix | DAG + DFS memoization or topological DP |
| Binary-tree choices depend on child outcomes | Postorder tree DP |
| A path may pass through a node and both children | Tree DP with a global path maximum |
| Cut a stick / choose a first cut | Interval partition DP |
| Split jobs into exactly d groups | Day × prefix partition DP |
| Limited moves with stay/left/right choices | Bounded 1D rolling DP |
| Visit every open grid cell exactly once | Grid DFS + visited bitmask |
| Words form predecessor chains | Sort by length + sequence DP |
| Delete characters to make two strings equal | 2D suffix DP |
| Pair elements and maximize score by operation | Bitmask DP over used elements |

## 5. Loop direction — one of the most important DP skills

### 0/1 knapsack: each item once

~~~csharp
for (int w = capacity; w >= weight; w--)
    dp[w] = Math.Max(dp[w], dp[w - weight] + value);
~~~

Descending capacity prevents the current item from being reused in the same iteration.

### Unbounded knapsack: item can be reused

~~~csharp
for (int w = weight; w <= capacity; w++)
    dp[w] = Math.Max(dp[w], dp[w - weight] + value);
~~~

Ascending capacity allows a state updated by the current item to be used again.

### Combinations vs permutations

- **Coin Change II:** coin loop outside, amount moves upward → combinations.
- **Combination Sum IV:** target sum loop outside → ordered sequences.

Do not memorize loop direction without understanding what the loop order counts.

## 6. What does a DP cell store?

The same state structure can use different aggregation:

| Goal | Typical operation |
|---|---|
| Is a state reachable? | Boolean OR |
| Minimum cost / minimum items | Min |
| Maximum profit / maximum length | Max |
| Number of ways | Addition |
| Probability | Weighted sum |
| Best game outcome | Maximize current score or minimize opponent score |

Initialization must match the operation:
- Boolean reachability: dp[0] = true.
- Counting ways: dp[0] = 1 for one empty construction.
- Minimum: initialize unreachable states to a safe large value.
- Maximum with potentially negative answers: do not blindly initialize every state to zero.

## 7. State dimensions

A state must contain all information that can affect future choices.

Examples:
- dp[i]: position or prefix only.
- dp[i][sum]: position plus remaining/formed sum.
- dp[i][j]: prefixes of two strings.
- dp[row][col1][col2]: two agents moving through a grid.
- dp[mask]: selected subset.
- dp[index][lastJump]: position and previous jump size.

If two histories at the same index allow different future decisions, index alone is not a sufficient state.

## 8. Space optimization

Compress a table only after deriving the full recurrence.

Ask:
1. Which previous rows or states are read?
2. Are updates safe in place?
3. Does loop direction preserve the old values needed?
4. Do I still need the full table to reconstruct a path?

A rolling array can reduce memory but may make reconstruction impossible unless parent decisions are stored separately.

## 9. Common DP mistakes

1. Writing code before defining the state.
2. Missing an empty-prefix or zero-target base case.
3. Using the wrong loop direction.
4. Counting permutations when combinations are required, or vice versa.
5. Forgetting that a subsequence is not necessarily contiguous.
6. Using a sentinel that can also be a valid answer.
7. Compressing dimensions before understanding dependencies.
8. Returning dp[n-1] when the answer is the maximum over every ending state.
9. Using int when path sums, products or counts can overflow.
10. Forgetting modulo in counting problems.
11. Treating a greedy choice as optimal without a proof.
12. Memoizing an incomplete state.

## 10. C# implementation checklist

~~~csharp
using System;
using System.Collections.Generic;
~~~

- Use int[] for one-dimensional states and int[,] for rectangular two-dimensional states.
- Jagged input grids often use int[][] or char[][].
- Array.Fill(array, value) initializes one-dimensional arrays.
- Use long for large sums/products when constraints require it.
- Apply modulo during each addition/multiplication, not only at the end.
- Local functions can keep recursive memoization readable.
- Each LeetCode-style method below is a separate solution; do not paste methods with identical names into the same class without renaming them.
- Adapt the method signature and input/output wrapper to the HackerRank or PRA platform.

## 11. Recommended learning order

### Phase 1 — Fundamentals
Fibonacci, Climbing Stairs, Min Cost Climbing Stairs, House Robber, Maximum Subarray.

### Phase 2 — Knapsack and grid
Coin Change, Coin Change II, Subset Sum, Partition Equal Subset Sum, Unique Paths, Minimum Path Sum.

### Phase 3 — Sequences and strings
LIS, LCS, Word Break, Decode Ways, Edit Distance, palindrome DP.

### Phase 4 — State machines and advanced DP
Stock DP, interval DP, multidimensional grid DP, tree DP, game DP and bitmask DP.

### Phase 5 — P3 stretch problems
Frog Jump, Egg Drop, Russian Doll Envelopes, Dungeon Game and other P3 questions.

### Phase 6 — P4 advanced coverage
House Robber III, Binary Tree Maximum Path Sum, Minimum Cost to Cut a Stick, Job Schedule Difficulty, Unique Paths III, Longest String Chain, Largest Divisible Subset, Minimum ASCII Delete Sum and pairing bitmask DP.

Study the P4 solutions only after the state and recurrence patterns in P0–P2 are comfortable.

## 12. How to practise for PRA / HackerRank

For each coding question:
1. Read constraints and exact method signature.
2. Explain the brute-force recursion first.
3. Identify repeated states and add memoization.
4. Convert to tabulation if it improves clarity or avoids recursion depth.
5. Optimize space only if the recurrence permits it.
6. Test the smallest input, impossible target, zeros, duplicates, negative values (if allowed), and maximum constraints.
7. State time and space complexity.
8. Re-code once without looking at notes.

**Assessment priority:** become fluent with 1D DP, take/skip, knapsack loop direction, grid DP and basic string DP before spending significant time on interval or bitmask DP.

# 09 — Interval and Partition Dynamic Programming

Interval DP solves problems where the state is a subarray or substring [left, right].

## 1. State
A common state is `dp[left][right]`: the best answer for the interval from left to right.

## 2. Burst Balloons
Choose the last balloon k to burst in interval [left, right]. Its neighbors at that moment are the boundaries outside the interval:
`dp[left][right] = max(dp[left][k-1] + dp[k+1][right] + nums[left-1]*nums[k]*nums[right+1])`.

The padded boundary values are 1. Iterate by increasing interval length so smaller intervals are already solved.

## 3. Matrix-chain style partitioning
Try every split k:
`dp[left][right] = min/max over k of (dp[left][k] + dp[k+1][right] + combineCost)`.

The exact combine cost depends on the problem.

## 4. Palindrome Partitioning II
Precompute whether every substring is a palindrome, then let `cuts[i]` be the minimum cuts needed for prefix ending at i. Try every palindrome suffix.

## 5. Partition Array for Maximum Sum
For each ending index, try the final block length up to k. The block contributes its maximum value multiplied by its length.

## 6. Why interval order matters
A state [l,r] depends on shorter intervals inside it. Fill by increasing length or by a carefully chosen reverse loop.

## 7. Complexity
A typical interval DP has O(n²) states and O(n) possible split points, giving O(n³) time and O(n²) space. Optimize only when constraints demand it.


## 8. Minimum Cost to Cut a Stick — #1547

Sort the cut positions and add the two boundaries 0 and n. Define **dp[i][j]** as the minimum cost to perform all required cuts strictly between boundary positions i and j.

If k is the first cut made in that interval:

**dp[i][j] = points[j] - points[i] + dp[i][k] + dp[k][j]**

Try every k between i and j. The smaller intervals must already be solved, so process increasing boundary gaps.

The complete C# implementation, including the no-cut case, is in [P4 solution 63](21-P4-Additional-DP-Solutions.md).

## 9. Minimum Difficulty of a Job Schedule — #1335

This is prefix partition DP rather than classic two-dimensional interval DP.

Define **dp[day][i]** as the minimum total difficulty for scheduling the first i jobs across exactly day days. Choose where the final day's block begins, maintain the maximum difficulty in that block, and combine it with dp[day - 1][start].

- If n < d, return -1 because every day needs at least one job.
- The final-day block must be non-empty.
- Time: O(d × n²); space: O(d × n).

See [P4 solution 64](21-P4-Additional-DP-Solutions.md) for the complete C# implementation.

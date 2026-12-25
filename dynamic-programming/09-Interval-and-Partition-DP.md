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

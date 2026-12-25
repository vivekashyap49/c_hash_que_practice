# 15 — PRA / IPA-Style Dynamic Programming Exercises

These are original assessment-style practice prompts, not verified questions from a specific TCS assessment.

## P0 — Start here

1. **Fibonacci:** return the nth Fibonacci number using O(1) extra space.
2. **Climbing Stairs:** count ways to reach step n using jumps of one or two.
3. **Minimum Climbing Cost:** find the minimum cost to reach the top.
4. **House Robber:** maximize money without taking adjacent houses.
5. **Maximum Subarray:** find the maximum sum of a non-empty contiguous subarray.
6. **Coin Change:** find the minimum number of coins for a target amount.
7. **Unique Paths:** count paths from top-left to bottom-right using only right/down moves.
8. **Minimum Path Sum:** find the minimum sum path in a non-negative grid.
9. **Decode Ways:** count valid alphabet decodings of a digit string.
10. **LIS Length:** return the length of the longest strictly increasing subsequence.

## P1 — Core assessment practice

11. **House Robber II:** houses are arranged in a circle.
12. **Coin Change II:** count combinations, not ordered sequences.
13. **Partition Equal Subset Sum:** determine whether the array can be split into equal-sum subsets.
14. **Target Sum:** assign plus/minus signs to reach a target.
15. **Word Break:** determine whether a string can be segmented using a dictionary.
16. **Longest Common Subsequence:** find the LCS length of two strings.
17. **Delete and Earn:** choose values while deleting adjacent values.
18. **Combination Sum IV:** count ordered sequences that sum to a target.

## P2 — Stretch exercises

19. **Edit Distance:** minimum insert/delete/replace operations.
20. **Distinct Subsequences:** count ways to form t from s.
21. **Stock with Cooldown:** maximize profit with one-day cooldown.
22. **Maximal Square:** find the largest all-1 square in a binary matrix.
23. **Longest Increasing Path:** find the longest strictly increasing path in a matrix.
24. **Can I Win:** solve the small-choice game using bitmask memoization.

## Viva / explanation questions
1. What does a DP state represent?
2. What is the difference between memoization and tabulation?
3. Why does 0/1 knapsack iterate capacity downward?
4. Why does unbounded knapsack iterate capacity upward?
5. What is the difference between Coin Change and Coin Change II?
6. Why does LCS use a 2D table?
7. Why is the LIS tails array not necessarily the actual LIS?
8. How do you handle leading zeroes in Decode Ways?
9. Why is the previous day's state needed in stock DP?
10. How can a bitmask represent a subset?

## Practice rules
- First write the state in plain English.
- Write the recurrence and base cases before coding.
- Explain the loop direction.
- Test empty/minimum input, repeated values, zeros and boundary targets.
- State time and auxiliary-space complexity.
- Implement in C# using the method signature supplied by the platform.

## Suggested timing
- P0: 20–25 minutes per problem.
- P1: 25–35 minutes per problem.
- P2: 35–50 minutes per problem.
- If stuck for 10 minutes, derive a small recursive solution first and then memoize it.

# 11 — 70 Must-Do Dynamic Programming Questions

Curated for C# placement preparation and technical interviews. Questions 46–60 are P3 stretch practice; questions 61–70 add P4 tree, partition, bounded-state and bitmask patterns. These are not prerequisites for mastering the core patterns. Priority levels are study order, not a claim that a specific company will ask these exact questions.

## P0 — DP foundations (1–12)

| # | Problem | Pattern |
|---:|---|---|
| 1 | [Fibonacci Number #509](https://leetcode.com/problems/fibonacci-number/) | 1D DP |
| 2 | [Climbing Stairs #70](https://leetcode.com/problems/climbing-stairs/) | 1D DP |
| 3 | [Min Cost Climbing Stairs #746](https://leetcode.com/problems/min-cost-climbing-stairs/) | 1D min-cost |
| 4 | [House Robber #198](https://leetcode.com/problems/house-robber/) | Take / skip |
| 5 | [Maximum Subarray #53](https://leetcode.com/problems/maximum-subarray/) | Kadane / DP |
| 6 | [Coin Change #322](https://leetcode.com/problems/coin-change/) | Unbounded min DP |
| 7 | [Unique Paths #62](https://leetcode.com/problems/unique-paths/) | Grid counting |
| 8 | [Unique Paths II #63](https://leetcode.com/problems/unique-paths-ii/) | Grid + obstacles |
| 9 | [Minimum Path Sum #64](https://leetcode.com/problems/minimum-path-sum/) | Grid min-cost |
| 10 | [Triangle #120](https://leetcode.com/problems/triangle/) | Grid / triangle DP |
| 11 | [Decode Ways #91](https://leetcode.com/problems/decode-ways/) | String prefix DP |
| 12 | [Longest Increasing Subsequence #300](https://leetcode.com/problems/longest-increasing-subsequence/) | Sequence DP |

## P1 — Core interview DP (13–30)

| # | Problem | Pattern |
|---:|---|---|
| 13 | [House Robber II #213](https://leetcode.com/problems/house-robber-ii/) | Circular take / skip |
| 14 | [Coin Change II #518](https://leetcode.com/problems/coin-change-ii/) | Unbounded counting |
| 15 | [Partition Equal Subset Sum #416](https://leetcode.com/problems/partition-equal-subset-sum/) | 0/1 subset sum |
| 16 | [Target Sum #494](https://leetcode.com/problems/target-sum/) | Subset count |
| 17 | [Word Break #139](https://leetcode.com/problems/word-break/) | Prefix DP |
| 18 | [Longest Common Subsequence #1143](https://leetcode.com/problems/longest-common-subsequence/) | 2D sequence DP |
| 19 | [Number of LIS #673](https://leetcode.com/problems/number-of-longest-increasing-subsequence/) | Length + count |
| 20 | [Delete and Earn #740](https://leetcode.com/problems/delete-and-earn/) | Frequency + House Robber |
| 21 | [Combination Sum IV #377](https://leetcode.com/problems/combination-sum-iv/) | Ordered counting |
| 22 | [Last Stone Weight II #1049](https://leetcode.com/problems/last-stone-weight-ii/) | Subset partition |
| 23 | [Ones and Zeroes #474](https://leetcode.com/problems/ones-and-zeroes/) | 2D 0/1 knapsack |
| 24 | [Longest Common Substring #718](https://leetcode.com/problems/maximum-length-of-repeated-subarray/) | Contiguous sequence DP |
| 25 | [Longest Palindromic Subsequence #516](https://leetcode.com/problems/longest-palindromic-subsequence/) | Interval string DP |
| 26 | [Palindromic Substrings #647](https://leetcode.com/problems/palindromic-substrings/) | Center expansion / DP |
| 27 | [Edit Distance #72](https://leetcode.com/problems/edit-distance/) | String transformation |
| 28 | [Distinct Subsequences #115](https://leetcode.com/problems/distinct-subsequences/) | 2D / 1D counting |
| 29 | [Interleaving String #97](https://leetcode.com/problems/interleaving-string/) | 2D boolean DP |
| 30 | [Maximum Length of Pair Chain #646](https://leetcode.com/problems/maximum-length-of-pair-chain/) | Greedy vs DP contrast |

## P2 — Advanced DP (31–45)

| # | Problem | Pattern |
|---:|---|---|
| 31 | [Best Time to Buy and Sell Stock with Cooldown #309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) | State machine |
| 32 | [Best Time to Buy and Sell Stock III #123](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) | At most 2 transactions |
| 33 | [Best Time to Buy and Sell Stock IV #188](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/) | At most k transactions |
| 34 | [Best Time to Buy and Sell Stock with Transaction Fee #714](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/) | State machine |
| 35 | [Regular Expression Matching #10](https://leetcode.com/problems/regular-expression-matching/) | Pattern DP |
| 36 | [Burst Balloons #312](https://leetcode.com/problems/burst-balloons/) | Interval DP |
| 37 | [Maximal Square #221](https://leetcode.com/problems/maximal-square/) | 2D grid DP |
| 38 | [Longest Increasing Path in a Matrix #329](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) | DFS + memo |
| 39 | [Palindrome Partitioning II #132](https://leetcode.com/problems/palindrome-partitioning-ii/) | Palindrome + prefix DP |
| 40 | [Minimum Insertion Steps to Make a String Palindrome #1312](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/) | LPS |
| 41 | [Cherry Pickup II #1463](https://leetcode.com/problems/cherry-pickup-ii/) | 3D state |
| 42 | [Profitable Schemes #879](https://leetcode.com/problems/profitable-schemes/) | 3D knapsack counting |
| 43 | [Partition Array for Maximum Sum #1043](https://leetcode.com/problems/partition-array-for-maximum-sum/) | Prefix partition DP |
| 44 | [Stone Game II #1140](https://leetcode.com/problems/stone-game-ii/) | Game DP |
| 45 | [Can I Win #464](https://leetcode.com/problems/can-i-win/) | Bitmask game DP |

## Recommended order
- Week 1: 1–12. Master 1D and grid DP.
- Week 2: 13–24. Master knapsack, prefix and sequence DP.
- Week 3: 25–34. Master string DP and stock state machines.
- Week 4 / stretch: 35–45. Interval, multidimensional, game and bitmask DP.

## Important contrast
Maximum Length of Pair Chain can be solved greedily by sorting on pair end. It is included to reinforce algorithm selection: not every sequence optimization requires DP.


## P3 — Additional important DP practice (46–60)

| # | Problem | Pattern |
|---:|---|---|
| 46 | [Perfect Squares #279](https://leetcode.com/problems/perfect-squares/) | Unbounded minimum-count DP |
| 47 | [Integer Break #343](https://leetcode.com/problems/integer-break/) | Integer partition / product DP |
| 48 | [Maximum Product Subarray #152](https://leetcode.com/problems/maximum-product-subarray/) | Track maximum and minimum ending products |
| 49 | [Minimum Falling Path Sum #931](https://leetcode.com/problems/minimum-falling-path-sum/) | Rolling-row grid DP |
| 50 | [Dungeon Game #174](https://leetcode.com/problems/dungeon-game/) | Reverse grid / resource DP |
| 51 | [Frog Jump #403](https://leetcode.com/problems/frog-jump/) | Position + previous jump state |
| 52 | [Arithmetic Slices #413](https://leetcode.com/problems/arithmetic-slices/) | Counting subarrays ending at i |
| 53 | [Longest Arithmetic Subsequence #1027](https://leetcode.com/problems/longest-arithmetic-subsequence/) | Difference-indexed sequence DP |
| 54 | [Russian Doll Envelopes #354](https://leetcode.com/problems/russian-doll-envelopes/) | Sorting + LIS |
| 55 | [Paint House #256](https://leetcode.com/problems/paint-house/) | Small finite-state DP |
| 56 | [Number of Dice Rolls With Target Sum #1155](https://leetcode.com/problems/number-of-dice-rolls-with-target-sum/) | Counting DP + modulo |
| 57 | [Count Square Submatrices with All Ones #1277](https://leetcode.com/problems/count-square-submatrices-with-all-ones/) | Grid counting DP |
| 58 | [Super Egg Drop #887](https://leetcode.com/problems/super-egg-drop/) | Moves-based resource DP |
| 59 | [Minimum Cost Tree From Leaf Values #1130](https://leetcode.com/problems/minimum-cost-tree-from-leaf-values/) | Interval partition DP |
| 60 | [Maximum Score from Performing Multiplication Operations #1770](https://leetcode.com/problems/maximum-score-from-performing-multiplication-operations/) | Two-ended choice DP |

**P3 solutions:** see [20-P3-Additional-DP-Solutions.md](20-P3-Additional-DP-Solutions.md).

## P4 — Tree, partition and state-space DP (61–70)

| # | Problem | Pattern |
|---:|---|---|
| 61 | [House Robber III #337](https://leetcode.com/problems/house-robber-iii/) | Tree DP: rob / skip |
| 62 | [Binary Tree Maximum Path Sum #124](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | Postorder tree DP |
| 63 | [Minimum Cost to Cut a Stick #1547](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/) | Interval partition DP |
| 64 | [Minimum Difficulty of a Job Schedule #1335](https://leetcode.com/problems/minimum-difficulty-of-a-job-schedule/) | Day / prefix partition DP |
| 65 | [Number of Ways to Stay in the Same Place #1269](https://leetcode.com/problems/number-of-ways-to-stay-in-the-same-place-after-some-steps/) | Bounded 1D counting DP |
| 66 | [Unique Paths III #980](https://leetcode.com/problems/unique-paths-iii/) | Grid + visited bitmask |
| 67 | [Longest String Chain #1048](https://leetcode.com/problems/longest-string-chain/) | Sorting + sequence DP |
| 68 | [Largest Divisible Subset #368](https://leetcode.com/problems/largest-divisible-subset/) | LIS-style DP + reconstruction |
| 69 | [Minimum ASCII Delete Sum #712](https://leetcode.com/problems/minimum-ascii-delete-sum-for-two-strings/) | 2D string DP |
| 70 | [Maximize Score After N Operations #1799](https://leetcode.com/problems/maximize-score-after-n-operations/) | Pairing bitmask DP |

**P4 solutions:** see [21-P4-Additional-DP-Solutions.md](21-P4-Additional-DP-Solutions.md).

## Updated recommended order

- Week 1: 1–12. Master 1D, take/skip and grid foundations.
- Week 2: 13–24. Master knapsack, counting, sequence and prefix DP.
- Week 3: 25–34. Master string DP and stock state machines.
- Week 4: 35–45. Learn interval, multidimensional, game and bitmask DP.
- Stretch: 46–60. Practise additional grid, resource, sequence, interval and state-space patterns. P4: 61–70. Add tree DP, cut/schedule partitioning, grid bitmasks, string deletion cost and pairing DP.

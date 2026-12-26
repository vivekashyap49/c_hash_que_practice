# 17 — Dynamic Programming Revision Cheat Sheet

## The five questions to answer
1. What does the state mean?
2. What is the transition?
3. What are the base cases?
4. In what order should states be computed?
5. Which state gives the answer?

## Pattern recognition

| Clue | Pattern |
|---|---|
| One/two previous positions | 1D DP |
| Take or skip current item | House Robber / 0-1 knapsack |
| Capacity and items | Knapsack |
| Count ways to make a target | Counting DP |
| Minimum coins/cost | Min DP |
| Grid moves right/down | Grid DP |
| Two strings and prefixes | LCS / edit distance |
| Strictly increasing subsequence | LIS |
| Buy/sell restrictions | Stock state machine |
| Choose last split in a range | Interval DP |
| Small subset of entities | Bitmask DP |
| Tree parent/child choices | Tree DP |

## Core recurrences

**Climbing Stairs**
`dp[i] = dp[i-1] + dp[i-2]`

**House Robber**
`dp[i] = max(dp[i-1], dp[i-2] + nums[i])`

**Coin Change**
`dp[x] = min(dp[x], dp[x-coin] + 1)`

**0/1 Knapsack**
`dp[w] = max(dp[w], dp[w-weight] + value)`, iterate w downward.

**Unique Paths**
`dp[r][c] = dp[r-1][c] + dp[r][c-1]`

**LCS**
If characters match: diagonal + 1; otherwise max(top,left).

**LIS O(n²)**
`dp[i] = 1 + max(dp[j])` over j < i with nums[j] < nums[i].

**Edit Distance**
If equal: diagonal; otherwise 1 + min(insert, delete, replace).

**Target Sum**
Count subsets with sum `(total + target) / 2` after range and parity checks.

## Loop direction

| Problem type | Direction |
|---|---|
| 0/1 knapsack | Capacity descending |
| Unbounded knapsack | Capacity ascending |
| Coin Change II combinations | Coins outer, amount ascending |
| Combination Sum IV permutations | Target outer, numbers inner |
| Distinct Subsequences 1D | Target index descending |
| Interval DP | Increasing interval length or reverse left endpoint |
| Stock states | Preserve previous-day values where needed |

## C# essentials
- `int[] dp = new int[n + 1];`
- `int[,] dp = new int[rows, cols];`
- `Array.Fill(dp, -1);`
- `Math.Min`, `Math.Max`
- `long` for large sums/products/counts.
- `HashSet<string>` for dictionary membership.
- Local functions can implement memoized DFS.
- `byte[]` or `int[]` can cache small bitmask states.

## Complexity

| DP shape | Typical time | Space |
|---|---:|---:|
| 1D prefix | O(n) | O(n) or O(1) |
| 0/1 knapsack | O(nW) | O(W) |
| Grid | O(RC) | O(C) or O(RC) |
| LCS / Edit Distance | O(mn) | O(n) or O(mn) |
| LIS optimized | O(n log n) | O(n) |
| Interval DP | O(n³) | O(n²) |
| Tree DP | O(n) | O(height) |
| Bitmask DP | O(n 2^n) or O(n² 2^n) | O(2^n) or O(n 2^n) |

## Final warning
Never memorize only the recurrence. Memorize what the state means and why the loop direction preserves the intended choices.


## Additional P3 pattern reminders

| Problem | Key idea |
|---|---|
| Perfect Squares | Unbounded minimum-count transition |
| Maximum Product Subarray | Track max and min ending products |
| Frog Jump | Position plus previous jump |
| Russian Doll Envelopes | Width ascending, equal-width height descending, then LIS |
| Dungeon Game | Reverse DP; health must remain at least 1 |
| Super Egg Drop | dp[e] = floors testable after current moves |
| Arithmetic Slices | Add the number of valid slices ending here |
| Dice Rolls | New row per die; apply modulo |
| Count Square Submatrices | Cell value is largest square ending there |
| Minimum Cost Tree | Try every split of an interval |


## P4 pattern reminders

| Problem | State / key idea |
|---|---|
| House Robber III | Return [rob, skip] from each tree node |
| Binary Tree Maximum Path Sum | Return one-side gain; update global with both sides |
| Minimum Cost to Cut a Stick | Interval boundaries; choose the first cut |
| Job Schedule Difficulty | dp[day][prefix]; choose the final day's block |
| Number of Ways to Stay | Rolling position DP for each step |
| Unique Paths III | Current cell + visited-cell bitmask |
| Longest String Chain | Sort by length; delete one character |
| Largest Divisible Subset | LIS-style length + parent reconstruction |
| Minimum ASCII Delete Sum | Suffix DP; delete from either string |
| Maximize Score After N Operations | Pairing DP over used-number masks |

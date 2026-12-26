# 19 — DP Complexity, Edge Cases and Debugging

## 1. Complexity reference

| Pattern | Typical time | Typical auxiliary space |
|---|---:|---:|
| Fibonacci / 1D prefix | O(n) | O(1) optimized |
| 0/1 knapsack | O(nW) | O(W) |
| Unbounded knapsack | O(nW) | O(W) |
| Grid DP | O(RC) | O(C) optimized |
| LCS / Edit Distance | O(mn) | O(mn), sometimes O(min(m,n)) |
| LIS binary-search method | O(n log n) | O(n) |
| Number of LIS | O(n²) | O(n) |
| Palindrome interval DP | O(n²) | O(n²) |
| Burst Balloons | O(n³) | O(n²) |
| Tree DP | O(n) | O(height) |
| Bitmask game DP | O(n2^n) | O(2^n) |

## 2. Edge-case checklist

### 1D
- Empty input if allowed.
- One element.
- All negative values.
- Zero values.
- Repeated values.
- Large input values.
- Target zero.

### Knapsack
- Capacity zero.
- Item weight greater than capacity.
- Duplicate item weights.
- Zero-weight items if allowed.
- Combination vs permutation counting.
- 0/1 vs unbounded reuse.

### Grid
- One row or one column.
- Blocked start or destination.
- All obstacles.
- Negative cell values if allowed.
- More than one state variable (two robots, direction, keys).

### Strings
- Empty source/target.
- One string is a prefix of another.
- Leading zero in Decode Ways.
- Repeated characters.
- All characters different.
- Pattern starts or ends near '*'.
- Subsequence vs substring.

### Advanced
- Transaction count zero.
- Cooldown on the final day.
- One balloon / empty interval.
- Deep recursion.
- Bitmask state count and shift overflow.

## 3. Integer safety
- Use long for path counts, total costs, products and large sums when constraints demand it.
- Cast before multiplication if int overflow is possible.
- Use a safe negative infinity such as `int.MinValue / 4` when adding to a negative sentinel.
- Use modulo at every addition when the problem requires it.
- Check `1 << n` only when n is within the supported bit width.

## 4. Debugging DP
1. Print or write the state meaning.
2. Check base states manually.
3. Solve the smallest input by hand.
4. Trace one transition cell.
5. Check whether dependencies are already computed.
6. Check loop direction.
7. Compare memoized and tabulated answers on small random inputs.
8. Check overflow and sentinel values.

## 5. Interview explanation
- State: what does dp[i] or dp[i][j] mean?
- Transition: what are the possible previous/last choices?
- Base case: why is this state known?
- Order: why are dependencies ready?
- Complexity: number of states × transitions per state.
- Optimization: which previous states are actually required?


## 6. P3 complexity reference

| Problem / pattern | Time | Auxiliary space |
|---|---:|---:|
| Perfect Squares | O(n√n) | O(n) |
| Integer Break | O(n²) | O(n) |
| Maximum Product Subarray | O(n) | O(1) |
| Minimum Falling Path Sum | O(n²) | O(n) |
| Dungeon Game | O(RC) | O(RC) |
| Frog Jump | O(n²) expected | O(n²) |
| Arithmetic Slices | O(n) | O(1) |
| Longest Arithmetic Subsequence | O(n²) expected | O(n²) |
| Russian Doll Envelopes | O(n log n) | O(n) |
| Paint House (3 colors) | O(n) | O(1) |
| Dice Roll Target | O(n × target × k) | O(target) |
| Count Square Submatrices | O(RC) | O(RC) |
| Super Egg Drop | O(k × moves) | O(k) |
| Minimum Cost Tree (interval DP) | O(n³) | O(n²) |
| Maximum Score from Multiplication | O(m²) | O(m²) |

## 7. P3-specific edge cases

- Frog Jump: one stone, second stone not at position 1, and multiple possible jump lengths at one stone.
- Russian Doll Envelopes: equal widths and equal heights.
- Dungeon Game: all-positive, all-negative and one-cell grids.
- Super Egg Drop: one egg, one floor, zero floors and many eggs.
- Dice Roll Target: target below n or above n × k.
- Maximum Product Subarray: zeroes, one negative and two negatives.
- Arithmetic Slices: repeated equal differences and a break in the run.
- Interval DP: one item, two items and every possible split.


## 8. P4 complexity reference

| Problem / pattern | Time | Auxiliary space |
|---|---:|---:|
| House Robber III | O(n) | O(height) recursion |
| Binary Tree Maximum Path Sum | O(n) | O(height) recursion |
| Minimum Cost to Cut a Stick | O(m³) | O(m²) |
| Minimum Difficulty of a Job Schedule | O(d × n²) | O(d × n) |
| Number of Ways to Stay | O(steps × min(arrLen, steps)) | O(min(arrLen, steps)) |
| Unique Paths III | O(K × 2^K) | O(K × 2^K) worst case |
| Longest String Chain | O(N × L²) | O(N × L) |
| Largest Divisible Subset | O(n²) | O(n) |
| Minimum ASCII Delete Sum | O(mn) | O(mn) |
| Maximize Score After N Operations | O(n² × 2^n) | O(2^n) |

Here m is the number of cut positions, K is the number of non-obstacle grid cells, N is the number of words, L is maximum word length, and n is the input size.

## 9. P4-specific edge cases

- House Robber III: null root, one node, all-negative values, and a tree where grandchildren are better than children.
- Binary Tree Maximum Path Sum: all-negative tree, one node, and a best path that does not include the root.
- Minimum Cost to Cut a Stick: no cuts, one cut, unsorted cuts, and cuts near either boundary.
- Job Schedule Difficulty: n < d, n = d, one day, and a final-day block of one job.
- Number of Ways to Stay: arrLen = 1, steps = 0, and a very short array.
- Unique Paths III: start next to end but other cells remain unvisited; isolated cells; one valid route.
- Longest String Chain: words of equal length, repeated words if input permits, and no predecessor.
- Largest Divisible Subset: one element, duplicates, and a chain where each value divides the next.
- Minimum ASCII Delete Sum: one or both strings empty, identical strings, and no common characters.
- Maximize Score After N Operations: small even input, repeated values, and checking that each number is paired exactly once.

# 21 — Edge Cases and Final Test Checklist

## Recursion fundamentals
- n = 0.
- n = 1.
- Negative input when the problem allows it.
- Base case reached immediately.
- Deep input that may exceed the call-stack limit.
- Integer overflow in factorial, Fibonacci or sums.

## Subsets and permutations
- Empty array.
- One element.
- All elements equal.
- Duplicate values mixed with distinct values.
- Confirm whether empty subset is required.
- Confirm whether duplicate permutations must be removed.
- Verify path is copied before storing.
- Verify used[i] is reset after every branch.

## Combinations and Combination Sum
- k = 0.
- k = n.
- Target = 0.
- No combination reaches the target.
- Multiple duplicate candidates.
- Candidate can be reused vs candidate can be used once.
- Sorted early-break is valid only for non-negative/positive candidates as assumed.
- Ensure recursion index moves correctly.

## Parentheses and strings
- Empty string.
- One-character string.
- Leading zeros in numeric segments.
- More than one possible split.
- Nested brackets.
- All opening or all closing parentheses.
- Digits mixed with letters.
- Repeated letters create duplicate branches.

## Grid backtracking
- One-cell board.
- Word length one.
- Word longer than number of cells.
- Word absent from the board.
- Same character appears in many cells.
- Path would need to reuse a cell.
- Start or end at a boundary.
- Restore visited marker after recursion.
- Confirm whether diagonal movement is allowed.

## N-Queens and Sudoku
- n = 1.
- n = 2 or n = 3 has no N-Queens solution.
- Diagonal index bounds.
- Sudoku with no empty cells.
- Sudoku cell has no valid candidate.
- Restore a tried digit after a failed branch.
- Leave the solved board in place after success.

## Partition / bucket problems
- Total sum not divisible by number of buckets.
- Largest value exceeds target.
- All values equal.
- Several empty buckets are symmetric.
- Zero values if permitted by a generalized version.
- Use long if total or bucket sums may exceed int.

## Advanced expressions / parsing
- Leading zero in a multi-digit operand is forbidden.
- Multiplication precedence over addition/subtraction.
- Subtraction and multiplication update the previous operand correctly.
- Integer parsing must not overflow.
- Fibonacci sequence must contain at least three values.
- Word Break dictionary contains no empty word.
- Memoization key must represent the complete future state.

## Small dry-run examples

| Problem | Input | Expected |
|---|---|---|
| Subsets | [1,2] | [], [1], [2], [1,2] |
| Permutations | [1,2] | [1,2], [2,1] |
| Generate Parentheses | n = 2 | (()), ()() |
| Combination Sum | [2,3,6,7], target 7 | [2,2,3], [7] |
| Combination Sum II | [10,1,2,7,6,1,5], target 8 | [1,1,6], [1,2,5], [1,7], [2,6] |
| Palindrome Partitioning | "aab" | [a,a,b], [aa,b] |
| Restore IP | "25525511135" | 255.255.11.135, 255.255.111.35 |
| Word Search | board [["A","B"],["C","D"]], word "ABD" | true |
| N-Queens | n = 4 | 2 solutions |
| Matchsticks to Square | [1,1,2,2,2] | true |

## Final submission checklist
- [ ] Exact method name and signature.
- [ ] Base case is correct and reachable.
- [ ] Every recursive call makes progress.
- [ ] Every mutable state change is undone.
- [ ] Output stores a copy of the path.
- [ ] Duplicate handling matches the question.
- [ ] Reuse vs single-use behavior is correct.
- [ ] Pruning is logically safe.
- [ ] Intermediate arithmetic cannot overflow.
- [ ] Empty and smallest inputs are tested.
- [ ] Time and auxiliary-space complexity are stated.
- [ ] Target C# version supports the syntax and APIs used.

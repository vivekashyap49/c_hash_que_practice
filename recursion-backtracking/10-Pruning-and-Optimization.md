# 10 — Pruning and Optimization

## 1. What is pruning?
Pruning stops exploring a branch once it is known that the branch cannot produce a valid answer.

## 2. Sort to prune
If candidates are sorted and current candidate exceeds remaining target, later candidates are also too large. Break the loop.

## 3. Bound the remaining choices
If a combination needs r more values but fewer than r candidates remain, return immediately.

## 4. Duplicate pruning
Sort input and skip a value when it equals the previous value at the same recursion depth:
`if (i > start && nums[i] == nums[i - 1]) continue;`

For permutations, a common rule is:
`if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;`

## 5. Symmetry pruning
For four equal target buckets, putting a value into two currently empty buckets creates equivalent states. After trying one empty bucket and failing, do not try another empty bucket at that same level.

## 6. Constraint lookup
Use:
- bool[] for used columns or digits.
- HashSet<T> for values already tried at a depth.
- Bitmasks for compact fixed-alphabet state.
- Trie for shared word prefixes.

## 7. Memoization
If the same state can be reached through different paths and the future depends only on that state, cache it. Ensure the memo key includes every variable that affects future choices.

## 8. Order choices strategically
For constraint satisfaction, trying the most constrained variable first can reduce search. In Sudoku, choosing the empty cell with the fewest candidate digits is a common optimization.

## 9. Do not over-prune
A condition is safe only if it proves the branch cannot lead to a valid result. A heuristic that merely seems unlikely is not a correctness-preserving prune.

## 10. Optimization sequence
1. Write a correct brute-force backtracking solution.
2. Identify repeated states.
3. Add sorting and safe early exits.
4. Skip symmetric branches.
5. Use compact state / bitmasks.
6. Add memoization only when state equivalence is clear.

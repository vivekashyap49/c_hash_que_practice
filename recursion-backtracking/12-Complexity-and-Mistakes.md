# 12 — Complexity and Common Mistakes

## Typical complexity

| Pattern | Typical time | Auxiliary space |
|---|---:|---:|
| One recursive call per element | O(n) | O(n) stack |
| Binary search recursion | O(log n) | O(log n) stack |
| Subsets | O(2^n) states; O(n·2^n) including copies | O(n) path/stack |
| Permutations | O(n·n!) including copies | O(n) path/stack |
| Choose k from n | O(C(n,k)·k) including copies | O(k) path/stack |
| Combination Sum | Exponential; depends on target and candidates | O(depth) |
| Word Search | O(R·C·4^L) upper bound | O(L) |
| N-Queens | Exponential search, commonly bounded by O(n!) candidates | O(n) state/stack |
| Sudoku | Exponential worst case | O(1) board dimensions plus recursion depth |
| Word Squares | Output-sensitive; prefix pruning reduces branches | O(n × word length) path/prefix state |
| Assignment permutations | O(n!) | O(n) used state / recursion |
| Request selection | O(2^m) | O(n + m) balance and recursion |
| Bitmask assignment DP | O(resources × 2^n × n) | O(2^n) |

Output memory is often excluded from auxiliary-space complexity.

## Common mistakes
1. Missing or incorrect base case.
2. Recursive call does not make progress.
3. Saving the same mutable path reference instead of a copy.
4. Forgetting to remove the last chosen item.
5. Forgetting to reset used[i].
6. Using i + 1 when reuse is allowed.
7. Using i when reuse is forbidden.
8. Not sorting before duplicate-skip logic.
9. Skipping duplicates globally instead of at the same recursion depth.
10. Failing to restore a grid cell after recursion.
11. Using an incomplete memoization key.
12. Returning after the first answer when all answers are required.
13. Continuing all branches when an existence question can stop early.
14. Using int for a sum that can overflow.
15. Pruning based on an assumption not guaranteed by constraints.
16. Not checking empty input or a one-element input.
17. Modifying the caller's input unexpectedly when sorting.
18. Ignoring recursion-depth limits.

## C# coding reminders
- Copy a path with `new List<int>(path)`.
- Use `Array.Sort(nums)` only if mutating the input is acceptable; otherwise clone first.
- Use `HashSet<T>` for same-depth duplicate detection.
- Use `StringBuilder` for repeated character appends.
- Use `long` when intermediate arithmetic can exceed int.
- Confirm whether local functions are accepted by the judge's C# version.
- Do not add Main when the platform expects a class/method.

## Final reasoning checklist
- State the invariant for the current path.
- Explain why each candidate is legal.
- Explain why the base case is complete.
- Explain why pruning cannot discard a valid answer.
- State time and auxiliary-space complexity.

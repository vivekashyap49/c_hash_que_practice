# 12 — Complexity and Common Mistakes

## 1. Complexity reference table

| Pattern | Typical time | Auxiliary space |
|---|---:|---:|
| One recursive call per element | O(n) | O(n) stack |
| Recursive binary search | O(log n) | O(log n) stack |
| Subsets | O(2^n) states; O(n × 2^n) including copies | O(n) path / stack |
| Permutations | O(n × n!) including copies | O(n) path / used |
| Choose k from n | O(k × C(n,k)) including copies | O(k) |
| Combination Sum | Exponential; depends on target and candidates | O(depth) |
| Word Search | O(R × C × 3^(L−1)) common bound | O(L) |
| N-Queens | Exponential search, often bounded by O(n!) candidates | O(n) state / stack |
| Sudoku | Exponential worst case | O(1) fixed board state plus recursion |
| Word Squares | Output-sensitive; prefix pruning reduces branches | O(n × word length) path / prefix state |
| Assignment permutations | O(n!) | O(n) used state / recursion |
| Request selection | O(2^m) | O(n + m) balance and recursion |
| Bitmask assignment DP | O(resources × 2^n × n) | O(2^n) |

These are typical bounds, not universal exact formulas. State the assumptions and whether output construction is included.

## 2. Common mistakes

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
16. Not checking empty input or one-element input.
17. Modifying caller input unexpectedly when sorting.
18. Ignoring recursion-depth limits.
19. Confusing total number of calls with maximum stack depth.
20. Ignoring the cost of copying output paths.
21. Treating combinations and permutations as the same.
22. Forgetting that C# strings are immutable.
23. Returning early without restoring state when restoration is required.
24. Assuming diagonal grid movement without checking the prompt.

## 3. C# coding reminders

- Copy a path with new List<int>(path).
- Use Array.Sort(nums) only if mutating input is acceptable; otherwise clone first.
- Use HashSet<T> for same-depth duplicate detection.
- Use StringBuilder for repeated character appends.
- Use long when intermediate arithmetic can exceed int.
- Use bool[] for fixed-size used state.
- Use Dictionary<TKey,TValue> for frequencies and mappings.
- Use TryGetValue when checking a dictionary and retrieving a value.
- Confirm local functions are supported by the judge's C# version.
- Do not add Main when the platform expects a class or method.
- Check whether the platform expects IList<IList<int>>, List<List<int>>, bool or void.
- Restore every shared mutation after recursion.

## 4. Output space vs auxiliary space

Suppose you generate all subsets of n values:
- There are 2^n answers.
- Each answer can contain up to n values.
- The returned collection can use O(n × 2^n) memory.
- The active recursion path and call stack use O(n) auxiliary memory.

When asked for space complexity, say whether you are excluding returned output.

## 5. Overflow checks

Check:
- Sum of array elements.
- Product of values.
- Number of ways / count of sequences.
- Concatenating digits into a number.
- Bit shifts for masks.

Use long for intermediate arithmetic when constraints require it. Do not assume that changing the variable to long fixes every overflow: casts must happen before multiplication or addition.

## 6. Recursion-depth checks

A recursive method can be logically correct and still overflow the call stack for a very deep input.

Ask:
- What is the maximum depth?
- Can the same method be written iteratively?
- Can the recursion be reduced by divide-and-conquer?
- Does the platform impose a stack limit?

## 7. Final reasoning checklist

Before submitting:
- State the invariant for the current path.
- Explain why each candidate is legal.
- Explain why the base case is complete.
- Explain why every recursive call progresses.
- Explain why pruning cannot discard a valid answer.
- Restore all mutable state.
- Save copies of mutable results.
- State time and auxiliary-space complexity.
- Check edge cases and exact return type.

## 8. How to dry-run a backtracking solution

Use a small input and create a trace table:

| Step | Choice | Path before | Path after | Next call | Undo |
|---|---|---|---|---|---|
| 1 | Pick 1 | [] | [1] | Dfs(next) | Remove 1 |
| 2 | Pick 2 | [1] | [1,2] | Dfs(next) | Remove 2 |
| 3 | Return | [1,2] | [1] | Try sibling | — |

The exact trace depends on the problem, but always show the state before and after a choice.

## 9. How to explain complexity in an interview

A strong answer has four parts:
1. Maximum recursion depth.
2. Number of branches / leaves.
3. Work per state, including copying if relevant.
4. Auxiliary state and output memory separately.

Example for subsets: there are two choices at each of n positions, giving O(2^n) search states. Copying each completed subset costs up to O(n), so total output construction can be O(n × 2^n). The active path and recursion stack use O(n) auxiliary space.

## 10. Self-test

Without looking at the notes, explain:
- Why Fibonacci without memoization is exponential.
- Why subsets have 2^n answers.
- Why permutations have n! answers.
- Why Word Search is not simply O(4^L) for every branch.
- Why a mutable path must be copied.
- Why a duplicate skip must be at the same depth.
- Why memoization needs a complete state key.
- Why a safe prune needs a proof.

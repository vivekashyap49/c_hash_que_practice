# 11 — Pattern Recognition

| Problem wording / clue | Likely pattern |
|---|---|
| Every element can be selected or skipped | Pick / not-pick |
| Return all subsets | Subset DFS |
| Return all orderings | Permutation + used[] |
| Choose k values from n | Combination + start index |
| Reuse candidates to reach a target | Combination Sum; recurse with i |
| Each candidate can be used once | Recurse with i + 1 |
| Input contains duplicates, output must be unique | Sort + skip same-depth duplicates |
| Split string into valid pieces | Partition DFS |
| Check palindrome pieces | Palindrome partitioning |
| Build word by adjacent cells | Grid DFS + visited mark |
| Place queens / satisfy constraints | Constraint backtracking |
| Find one valid arrangement | Return early when found |
| Find every valid arrangement | Collect all answers |
| Same state appears repeatedly | Consider memoization |
| Search paths with non-negative sum cap | Prune when sum exceeds target |
| Four equal buckets | Sort descending + symmetry pruning |
| Prefix dictionary words | Trie + DFS |

## Choose the right state

Before coding, write down:
- `index`: next input position to consider.
- `start`: earliest candidate allowed in a combination.
- `used[i]`: whether input position i is already used in this permutation.
- `path`: current partial answer.
- `remaining`: target still to reach.
- `visited[r,c]`: whether a grid cell is used in the current path.
- Constraint arrays / masks: what choices are currently blocked.

## Three questions that prevent most bugs
1. What is the base case?
2. What state changes before recursion?
3. What exact operation restores that state afterward?

## Return one answer vs all answers
- Existence question: return bool and stop on first success.
- Count question: sum counts from branches, or use memoization if states repeat.
- All-solutions question: append a copy of path at every valid leaf.
- Best/min/max question: update a best value while exploring.

## Quick diagnostic
If permutations contain repeated outputs, inspect duplicate handling.
If combinations appear in different orders, inspect the start index.
If a candidate is reused unexpectedly, inspect whether recursion uses i or i+1.
If sibling branches contaminate one another, inspect undo logic.

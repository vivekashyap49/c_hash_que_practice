# 15 — Recursion & Backtracking Mock Tests

Attempt before checking the answer key.

## Test 1 — Concepts
1. What is a base case?
2. Why must every recursive call make progress?
3. What is the difference between a subset and a permutation?
4. Why is a copy of path stored in the result?
5. What does choose → explore → undo mean?
6. Why does a permutation need used[]?
7. Why does a combination use start index?
8. When can a candidate be reused in Combination Sum?
9. What is same-depth duplicate pruning?
10. What is memoization?

## Test 2 — Trace the output
1. Subsets of [1,2].
2. Permutations of [1,2,3].
3. Combinations choosing 2 from [1,2,3].
4. Generate Parentheses for n = 2.
5. Letter Case Permutation of "a1b".
6. Combination Sum for candidates [2,3,6,7], target 7.
7. Palindrome partitions of "aab".
8. Restore IP Addresses for "25525511135".

## Test 3 — Coding
1. Generate Parentheses.
2. Subsets II.
3. Permutations II.
4. Combination Sum II.
5. Letter Combinations of a Phone Number.
6. Word Search.
7. N-Queens.
8. Restore IP Addresses.

## Answer key — Test 1
1. A condition that stops recursion.
2. To guarantee eventual termination.
3. A subset chooses elements; a permutation orders all selected elements.
4. The path is mutable and changes after returning from recursion.
5. Make a choice, recurse, then restore the state.
6. To prevent choosing the same input position twice in one permutation.
7. To avoid generating the same combination in different orders.
8. When the problem explicitly allows unlimited reuse; recurse with the same candidate index.
9. Skip equal candidates only when they are alternatives at the same recursion depth.
10. Cache results for states already computed.

## Answer key — Test 2
1. [], [1], [2], [1,2] (order may vary).
2. Six permutations.
3. [1,2], [1,3], [2,3].
4. "(())" and "()()".
5. "a1b", "a1B", "A1b", "A1B" (order may vary).
6. [2,2,3] and [7].
7. ["a","a","b"] and ["aa","b"].
8. ["255.255.11.135", "255.255.111.35"].

## Evaluation checklist
- Correct signature and return type.
- Correct base case.
- Correct state restoration.
- No duplicate answers unless allowed.
- Correct reuse / single-use behavior.
- Safe pruning.
- Complexity explanation.

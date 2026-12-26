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


## Test 4 — MCQs

**1. What is the purpose of a base case?**
- A. Increase recursion depth
- B. Stop recursion
- C. Sort the input
- D. Store all answers

**2. Why must a saved path be copied?**
- A. List<T> cannot store integers
- B. The path is mutable and will change
- C. Copying makes DFS faster
- D. It avoids the base case

**3. Which structure is most suitable for generating permutations?**
- A. used[] array
- B. start index only
- C. Queue<T>
- D. Prefix sum

**4. In Combination Sum (LC 39), why recurse with i?**
- A. To skip the current candidate
- B. To allow reusing the current candidate
- C. To sort the array
- D. To prevent recursion

**5. In Combination Sum II (LC 40), why recurse with i + 1?**
- A. Each input position can be used once
- B. Every value must be repeated
- C. To reverse the path
- D. To memoize the answer

**6. When should duplicate candidates be skipped in a loop-based subset solution?**
- A. At every recursion level unconditionally
- B. Only when equal to the previous candidate at the same depth
- C. Only after the loop
- D. Never

**7. What does backtracking mean?**
- A. Sort, then search
- B. Choose, explore, undo
- C. Use binary search
- D. Convert recursion to iteration

**8. What is the usual time complexity of generating all subsets of n distinct elements, excluding output-copy cost?**
- A. O(log n)
- B. O(n)
- C. O(2^n)
- D. O(n!)

**9. In Word Search, why mark a cell as visited?**
- A. To sort adjacent cells
- B. To prevent reusing the same cell in one path
- C. To skip the first character
- D. To count rows

**10. Which diagonal index is used for one N-Queens diagonal family?**
- A. row + col
- B. row - col + n - 1
- C. row * col
- D. row / col

**11. What is a safe pruning rule?**
- A. A branch looks unlikely
- B. A branch is known unable to produce a valid answer
- C. A branch is long
- D. A branch contains a duplicate index

**12. When is memoization useful?**
- A. When the same complete state is solved repeatedly
- B. Whenever recursion is used
- C. Only for permutations
- D. Only for sorting

**13. What is required to solve N-Queens II?**
- A. Count valid placements instead of storing boards
- B. Sort each board
- C. Use a queue
- D. Use prefix sums

**14. Which technique is effective for Word Search II?**
- A. Trie + DFS
- B. Binary search only
- C. Merge sort
- D. Sliding window

**15. What does a bitmask represent in assignment DP?**
- A. A set of selected/assigned items
- B. A sorted array
- C. A recursion stack
- D. A linked list

## Answer key — Test 4

1. B
2. B
3. A
4. B
5. A
6. B
7. B
8. C
9. B
10. B
11. B
12. A
13. A
14. A
15. A

# 12 — Two Pointers and Sliding Window Mock Tests

Suggested time: 20 minutes per test. Attempt first, then check the answer key.

## Test 1 — Concepts
1. What does a sliding window represent?
2. Difference between a subarray and a subsequence?
3. Which pointer moves when the sum in a sorted two-sum problem is too small?
4. What is the usual time complexity of a fixed-size window?
5. Why does each pointer moving at most n times often imply O(n)?
6. When does a normal sum-based variable window work reliably?
7. What data structure is useful for character frequencies?
8. What does a decreasing deque keep at its front?
9. What is the atMost(K) identity for exactly K?
10. Why store indices rather than values in a monotonic deque?

## Test 2 — Pattern recognition
1. K consecutive elements -> ?
2. Longest substring without repeated characters -> ?
3. Kth? No: pair sum in sorted array -> ?
4. Maximum for every window -> ?
5. Negative numbers and shortest sum >= K -> ?
6. Remove duplicates in-place -> ?
7. Anagram in a string -> ?
8. 3Sum -> ?
9. At most K distinct -> ?
10. Minimum subarray length with positive values and sum >= target -> ?

## Test 3 — Coding
1. Two Sum II.
2. Move Zeroes.
3. Maximum Average Subarray I.
4. Minimum Size Subarray Sum.
5. Longest Substring Without Repeating Characters.
6. Max Consecutive Ones III.
7. Find All Anagrams in a String.
8. Sliding Window Maximum.

## Answer key — Test 1
1. A contiguous range [left,right].
2. A subarray is contiguous; a subsequence need not be.
3. Move left forward.
4. O(n).
5. Total pointer movements are bounded by a constant multiple of n.
6. When non-negative/positive values provide the required monotonicity.
7. Dictionary or fixed-size frequency array.
8. The index of the maximum candidate.
9. exactlyK = atMost(K) - atMost(K-1).
10. Indices allow expired elements to be removed by position.

## Answer key — Test 2
1. Fixed-size sliding window.
2. Variable window + last-seen map.
3. Opposite-direction pointers.
4. Monotonic decreasing deque.
5. Prefix sums + monotonic increasing deque.
6. Read/write pointers.
7. Fixed-size frequency window.
8. Sort + two pointers.
9. Variable window + frequency map.
10. Expand right and shrink while valid.

## Coding evaluation checklist
- Correct boundary conditions.
- Correct update order.
- Correct handling of duplicates.
- No stale values in frequency/deque state.
- Correct treatment of negative numbers.
- Correct return type and index convention.
- Complexity explained accurately.

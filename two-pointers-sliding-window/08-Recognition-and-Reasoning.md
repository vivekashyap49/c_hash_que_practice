# 08 — Pattern Recognition and Correctness Reasoning

## 1. Choose the pattern from the wording

| Problem wording | First pattern to consider |
|---|---|
| Pair in a sorted array | Opposite-direction pointers |
| Remove duplicates in-place | Read/write pointers |
| Longest contiguous range | Variable window |
| Exactly K consecutive values | Fixed window |
| Anagram/permutation in a substring | Frequency window |
| At most K distinct | Variable window + map |
| Maximum/minimum of every window | Monotonic deque |
| Negative numbers + shortest sum >= K | Prefix sum + monotonic deque |
| Sorted triplets/quadruplets | Sort + nested loops + two pointers |

## 2. Longest vs shortest changes the update
- Longest valid window: make the window valid, then update the maximum.
- Shortest valid window: while the window is valid, update the minimum and shrink.
- Count of valid windows: often add (right - left + 1) after making the window valid, but only when every suffix ending at right is valid.

## 3. At most K and exactly K
A powerful identity:
`exactlyK = atMost(K) - atMost(K - 1)`

It works when the count of subarrays with at most K distinct/odd/etc. can be computed by a sliding window.

If K is negative, atMost(K) should return 0.

## 4. Why atMost counting adds right - left + 1
After shrinking until [left,right] is valid, every subarray ending at right and starting at any index from left through right is also valid (for the relevant at-most constraint). There are right-left+1 such subarrays.

## 5. Prove pointer movement
For every pointer move, ask:
- Which candidate is being discarded?
- Why can it never be part of a better answer?
- Which sorted/window invariant makes that safe?

If you cannot answer, the pointer movement may be a guess.

## 6. Sliding-window sum and negatives
For non-negative values, a larger window sum cannot decrease when extending right. For arbitrary negatives this property fails. A standard sum window may miss valid ranges.

## 7. Input mutation
Sorting and in-place compaction modify the input. Confirm whether the platform allows mutation. If not, clone the array before sorting or use a non-mutating approach.

## 8. Dry-run discipline
Before coding, trace:
- Initial left and right.
- Window state after adding right.
- Every left movement.
- The exact point where answer updates.
- The state after the final iteration.

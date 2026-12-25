# 06 — Subarray Hashing Patterns

## Pattern A: Count subarrays with exact sum K
State: prefix sum.
Lookup: prefix - k.
Store: frequency of each prefix.
Used by: LeetCode #560 and #930.

## Pattern B: Longest subarray with exact sum K
State: prefix sum.
Lookup: prefix - k.
Store: earliest index of each prefix.
Initialize: prefix 0 at index -1.
Works with negative numbers.

## Pattern C: Equal number of two categories
Map one category to +1 and the other to -1. Equal counts create a zero-sum subarray.
Example: Contiguous Array #525 (1 -> +1, 0 -> -1).

## Pattern D: Divisible subarray
State: prefix remainder modulo k.
Lookup: same remainder.
Store: remainder frequency or earliest index depending on whether the question asks for a count or longest length.
Normalize negative remainders.

## Pattern E: Number of odd values
Track the count of odd values seen so far. To count subarrays with exactly k odd numbers, look up previous odd-count states equal to currentCount-k.
Used by: Count Number of Nice Subarrays #1248.

## Pattern F: Transform an equality into a frequency key
For Good Pairs #2364, a pair (i,j) is good when j-i = nums[j]-nums[i]. Rearranging gives i-nums[i] = j-nums[j]. Group indices by that key.

## Worked example: Subarray Sum Equals K
nums = [1, 2, 1], k = 3

| Current value | Prefix | Needed prefix | New subarrays |
|---:|---:|---:|---:|
| 1 | 1 | -2 | 0 |
| 2 | 3 | 0 | 1 |
| 1 | 4 | 1 | 1 |

Total = 2. The matching subarrays are [1,2] and [2,1].

## Common mistakes
- Forgetting frequency[0] = 1.
- Inserting the current prefix before looking up prefix-k.
- Storing the latest index when the longest range needs the earliest.
- Using int for a prefix sum when constraints may overflow.
- Forgetting negative modulo normalization.
- Applying a positive-only sliding window when negatives are allowed.

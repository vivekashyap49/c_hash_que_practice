# 01 — Foundations: Two Pointers and Sliding Window

## 1. What are two pointers?
Two pointers are two indices that move through an array, string or linked structure to reduce repeated work.

Instead of checking every pair in O(n²), a suitable pointer movement can often solve the problem in O(n).

## 2. What is a sliding window?
A window is a contiguous range [left, right]. Sliding-window algorithms update information about this range as its boundaries move.

- Fixed window: window length is always K.
- Variable window: expand or shrink to maintain a condition.

## 3. Why these techniques are efficient
Each pointer usually moves only forward or backward a limited number of times. If left and right each move at most n times, total pointer work is O(n), not O(n²).

## 4. Main patterns

| Pattern | Typical clue | Example |
|---|---|---|
| Opposite-direction | Sorted array, pair sum, palindrome | Two Sum II |
| Same-direction | Remove/move/compact elements | Move Zeroes |
| Fast and slow | Cycle or in-place linked list | Linked List Cycle |
| Fixed window | Exactly K consecutive items | Maximum Average Subarray |
| Variable window | Longest/shortest valid contiguous range | Minimum Size Subarray Sum |
| Frequency window | Character counts, anagram, distinct count | Find All Anagrams |
| Monotonic deque | Maximum/minimum for every window | Sliding Window Maximum |

## 5. Two pointers vs sliding window
A sliding window is a special use of two boundaries, but not every two-pointer problem is a sliding-window problem.

- Two Sum II compares values at both ends of a sorted array.
- Longest Substring Without Repeating Characters maintains a contiguous valid window.
- Move Zeroes uses read/write pointers to compact an array.

## 6. Subarray vs subsequence
- Subarray: contiguous elements.
- Substring: contiguous characters.
- Subsequence: order is preserved, but elements need not be contiguous.

Sliding window is normally for contiguous ranges. Do not apply it blindly to a subsequence problem.

## 7. First questions to ask
1. Must the chosen elements be contiguous?
2. Is the array sorted?
3. Is the window length fixed or flexible?
4. Is the condition based on sum, count, frequency, distinct values or maximum/minimum?
5. Are all values positive/non-negative, or can they be negative?
6. Can each pointer move monotonically?
7. Are duplicates allowed, and do they affect the answer?

## 8. Complexity
Most standard two-pointer and sliding-window solutions use O(n) time. Extra space ranges from O(1) to O(k) or O(character-set size), depending on the maintained state.

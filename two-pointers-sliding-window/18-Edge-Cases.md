# 18 — Edge Cases and Final Test Checklist

## Edge cases by pattern

### Opposite-direction pointers
- Empty or one-element input.
- No valid pair.
- Duplicate values.
- Negative and very large values.
- Pair sum overflow.
- Problem asks for 1-based indices.

### Read/write pointers
- Empty array.
- All values should be removed.
- No values should be removed.
- All elements are equal.
- Verify the returned logical length; values beyond it may be unspecified.

### Fixed-size window
- K = 1.
- K = n.
- K > n (only if the platform permits it).
- Negative values in a maximum-sum window.
- Character case and alphabet restrictions.

### Variable-size window
- No valid window.
- Entire array is the shortest/longest answer.
- A valid window becomes invalid after one insertion.
- Several left-pointer moves are required.
- K = 0 or negative K in helper functions.
- Negative numbers: confirm that the chosen window property still holds.

### Frequency windows
- Repeated characters.
- Required character occurs multiple times.
- Irrelevant characters between required characters.
- Empty target string if allowed.
- Uppercase/lowercase distinctions.
- Character set larger than 26 letters.

### Monotonic deque
- K = 1 and K = n.
- Strictly increasing values.
- Strictly decreasing values.
- All values equal.
- Expired maximum at the front.
- Negative prefix sums.
- No subarray reaches the required sum.

## Small dry-run examples

| Pattern | Input | Expected result |
|---|---|---|
| Two Sum II | [2,7,11,15], target 9 | [1,2] |
| Valid Palindrome | "A man, a plan, a canal: Panama" | true |
| Move Zeroes | [0,1,0,3,12] | [1,3,12,0,0] |
| Remove Duplicates | [1,1,2] | length 2; prefix [1,2] |
| Maximum Average | [1,12,-5,-6,50,3], K=4 | 12.75 |
| Minimum Size | [2,3,1,2,4,3], target 7 | 2 |
| Longest Unique | "abcabcbb" | 3 |
| Max Consecutive Ones III | [1,1,1,0,0,0,1,1,1,1,0], K=2 | 6 |
| Sliding Maximum | [1,3,-1,-3,5,3,6,7], K=3 | [3,3,5,5,6,7] |
| Shortest Sum >= K | [2,-1,2], K=3 | 3 |

## Test checklist before submission
- [ ] I understand whether the problem needs contiguous elements.
- [ ] I identified the exact window invariant.
- [ ] I know when to move left and right.
- [ ] I update the state when an element enters and leaves.
- [ ] I update the answer at the correct point in the loop.
- [ ] I handle duplicate values and characters.
- [ ] I checked whether negative numbers are allowed.
- [ ] I used long for potentially large arithmetic.
- [ ] I checked empty and single-element inputs.
- [ ] I checked K = 1 and K = n.
- [ ] I confirmed the required index base and return type.
- [ ] I can explain why the algorithm is correct.
- [ ] I can justify the time and space complexity.

## Final interview explanation template
1. **Observation:** identify sorted order, contiguity, fixed length or frequency condition.
2. **Data structure:** pointers, frequency map, prefix sum or deque.
3. **Invariant:** explain what the current window/deque represents.
4. **Movement:** explain why a pointer can safely move.
5. **Correctness:** show that no better candidate is skipped.
6. **Complexity:** count how many times each pointer/index is inserted or removed.

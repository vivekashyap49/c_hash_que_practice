# 11 — Beginner Exercises for PRA / IPA

Use these to practise the basic patterns before attempting harder LeetCode questions. Confirm the platform's exact method signature.

## 1. Find whether a sorted array contains a pair with target sum
Use left = 0 and right = n - 1. Move left if the sum is too small; move right if too large.

## 2. Reverse an array in-place
Swap nums[left] and nums[right], then move both pointers inward.

## 3. Move all zeroes to the end
Use a write pointer for the next non-zero position. Preserve the relative order of non-zero elements.

## 4. Find maximum sum of K consecutive elements
Build the first K-sized window, then add the entering element and remove the leaving element.

## 5. Find the shortest positive-number subarray with sum at least target
Expand right; while sum is at least target, record the length and shrink left.

## 6. Find the longest substring without repeated characters
Use Dictionary<char,int> to remember each character's last index.

## 7. Count subarrays with at most K distinct values
Maintain a frequency dictionary. Shrink while the number of keys exceeds K. Add right - left + 1 to the count.

## 8. Find maximum of every K-sized window
Use a decreasing deque of indices. Remove expired indices from the front and smaller values from the back.

## PRA practice checklist
- [ ] Can identify whether a problem is contiguous.
- [ ] Can write the opposite-pointer template.
- [ ] Can write the fixed-window template.
- [ ] Can write the variable-window template.
- [ ] Can update a frequency dictionary correctly.
- [ ] Can explain why negative numbers break a simple sum window.
- [ ] Can use a deque for sliding maximum.
- [ ] Can dry-run left and right boundaries.
- [ ] Can state time and space complexity.

# 07 — Sorted Arrays and Pair Patterns

## 1. Why sorting helps
Sorting creates an order that allows pointer movements to eliminate impossible candidates. Sorting itself costs O(n log n), but the subsequent scan can often be O(n) or O(n²).

## 2. Two Sum II — #167
Sorted ascending array:
- Sum too small -> move left forward.
- Sum too large -> move right backward.
- Return the required 1-based indices.

## 3. 3Sum — #15
1. Sort.
2. Fix index i.
3. Use left = i + 1 and right = n - 1.
4. Move pointers based on the three-number sum.
5. Skip duplicate i, left and right values.

Time: O(n²), excluding output storage.

## 4. 4Sum — #18
Sort, fix two indices, then solve the remaining pair with two pointers. Use long for the four-value sum and skip duplicates at each level.

Time: O(n³).

## 5. Container With Most Water — #11
Start at both ends. Area is width multiplied by the shorter height. Move the pointer at the shorter height because keeping it cannot produce a larger area with a narrower width.

## 6. Trapping Rain Water — #42
A two-pointer solution maintains leftMax and rightMax. Process the side with the smaller current boundary because that side's trapped water is determined by its own maximum boundary.

## 7. Merge Sorted Array — #88
Fill the destination from right to left. Compare the last unprocessed values from both arrays so existing values in nums1 are not overwritten before they are read.

## 8. Duplicate handling
For sorted input, equal values are adjacent. In 3Sum/4Sum, skip duplicates after using a value so that the same combination is not emitted repeatedly.

## 9. Overflow
Pair sums, three-sums, four-sums and area calculations may exceed int even when individual values fit. Cast before addition/multiplication:
~~~csharp
long sum = (long)a + b + c;
long area = (long)width * height;
~~~

## 10. Sorting changes indices
If the original indices are required, store value-index pairs or use a different strategy. Do not sort the input and then return positions as if the original order were preserved.

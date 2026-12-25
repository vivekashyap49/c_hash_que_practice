# 06 — Merge K Sorted Collections

## 1. Core idea
When K lists are individually sorted, the next global smallest item must be among the current head of each list. Put one head from every non-empty list into a min-heap.

## 2. Merge K Sorted Lists — #23
1. Insert each non-null list head into a min-heap.
2. Remove the smallest node.
3. Append it to the answer.
4. Insert that node's next node if it exists.
5. Continue until the heap is empty.

For N total nodes and K lists: O(N log K) time and O(K) heap space.

## 3. Merge K sorted arrays
Store (value, arrayIndex, elementIndex) in a min-heap. After removing a value, insert the next value from the same array.

## 4. Kth smallest across sorted lists
Instead of merging all N values, stop after removing K items. Time is O(K log k), where k is the number of lists, plus initial heap construction.

## 5. Smallest range covering K lists — #632
Keep one current item from each list in a min-heap and track the maximum among those current items. The range from heap minimum to current maximum covers one value from every list. Advance the list that supplied the minimum.

## 6. Why not concatenate and sort?
Concatenating and sorting costs O(N log N). A heap uses the fact that each input list is already sorted and costs O(N log K), which is better when K is much smaller than N.

## 7. Edge cases
- Some input lists are empty.
- K = 0 or all lists are empty.
- Duplicate values across lists.
- Negative values.
- Large values where max - min may overflow int.
- A node's next pointer must be saved/enqueued before linking nodes if your implementation changes pointers.

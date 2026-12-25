# 07 — Advanced Linked List Patterns

## 1. Reorder list — LC 143
For 1 -> 2 -> 3 -> 4 -> 5, reorder to 1 -> 5 -> 2 -> 4 -> 3.
Steps:
1. Find the middle.
2. Reverse the second half.
3. Merge the two halves alternately.

## 2. Rotate list — LC 61
Find length and tail, reduce K modulo length, temporarily connect tail to head, then break at the new tail.

## 3. Partition list — LC 86
Use two dummy lists:
- Values smaller than x.
- Values greater than or equal to x.
Join them at the end while preserving relative order.

## 4. Copy list with random pointer — LC 138
Each node has next and random. Two approaches:
- Dictionary from original node reference to copied node.
- Interleave copied nodes with originals, set random links, then separate lists.

## 5. Add two numbers — LC 2
Traverse both lists with carry. Each result digit is sum % 10 and next carry is sum / 10. Continue while either list remains or carry is non-zero.

## 6. Remove zero-sum consecutive nodes — LC 1171
Use prefix sums and a dictionary mapping prefix sum to the last node where it occurs. A repeated prefix sum means the nodes between those positions sum to zero.

## 7. Next greater node — LC 1019
Convert values to an array and use a monotonic decreasing stack of indices. A larger value resolves the next-greater answer for previous smaller values.

## 8. LRU Cache — LC 146
Combine a dictionary (key -> linked-list node) and a doubly linked list (most recently used at front, least recently used at back). Both get and put can be O(1).

## 9. Doubly linked list
When inserting/removing, update both prev and next. Updating only one direction can leave the structure inconsistent.

## 10. General approach
Advanced list problems often combine linked-list pointer operations with a second technique: hashing, stack, heap, prefix sums or sorting.

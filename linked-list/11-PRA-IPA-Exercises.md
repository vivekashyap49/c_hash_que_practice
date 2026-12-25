# 11 — Linked List PRA / IPA Practice

These are original practice exercises based on core linked-list operations. They are not claimed to be exact questions from a particular TCS assessment.

The platform may provide its own node class. Check the exact field names and method signature before coding.

## Part A — 10 beginner coding exercises

Use the common LeetCode node shape from README.md unless the platform gives a different one.

### 1. Print all node values

Implement:

~~~csharp
public void PrintList(ListNode head)
{
    // Write your traversal.
}
~~~

Test:
- Input: 10 -> 20 -> 30
- Expected printed values: 10 20 30
- Empty list: print nothing.

### 2. Count the nodes

Implement CountNodes(ListNode head). Return 0 for an empty list.

Test:
- 5 -> 8 -> 2: output 3
- null: output 0

### 3. Search for a value

Implement Contains(ListNode head, int target).

Test:
- 4 -> 7 -> 9, target 7: true
- 4 -> 7 -> 9, target 5: false

### 4. Insert at the beginning

Implement InsertAtHead(ListNode head, int value). Return the new head.

Test:
- 10 -> 20, insert 5: 5 -> 10 -> 20
- null, insert 5: 5

### 5. Insert at the end

Implement InsertAtTail(ListNode head, int value). Return the head.

Test:
- 10 -> 20, insert 30: 10 -> 20 -> 30
- null, insert 30: 30

### 6. Delete all occurrences of a value

Implement RemoveElements(ListNode head, int val).

Test:
- 1 -> 2 -> 6 -> 3 -> 6, val 6: 1 -> 2 -> 3
- 7 -> 7, val 7: null
- 1 -> 2, val 5: unchanged

### 7. Reverse a linked list

Implement ReverseList(ListNode head).

Test:
- 1 -> 2 -> 3: 3 -> 2 -> 1
- null: null
- 9: 9

### 8. Find the middle node

Implement MiddleNode(ListNode head). For an even number of nodes, return the second middle.

Test:
- 1 -> 2 -> 3 -> 4 -> 5: node 3
- 1 -> 2 -> 3 -> 4: node 3

### 9. Detect a cycle

Implement HasCycle(ListNode head). Compare node references, not node values.

Test:
- 1 -> 2 -> 3 -> 2...: true
- 1 -> 2 -> 3 -> null: false

### 10. Merge two sorted lists

Implement MergeTwoLists(ListNode list1, ListNode list2).

Test:
- 1 -> 3 -> 5 and 2 -> 4 -> 6: 1 -> 2 -> 3 -> 4 -> 5 -> 6
- null and 1 -> 2: 1 -> 2

## Part B — 10 intermediate exercises

11. Remove the nth node from the end.
12. Find the intersection node of two linked lists.
13. Check whether a linked list is a palindrome.
14. Swap nodes in pairs.
15. Reverse nodes between positions left and right.
16. Rotate a list right by k positions.
17. Reorder a list as first, last, second, second-last.
18. Partition a list around value x while preserving relative order.
19. Find the entry node of a cycle.
20. Sort a linked list using merge sort.

For each, write the invariant before writing code. Draw the links before and after the operation.

## Part C — 30-minute PRA drill

| Task | Time | Expected skill |
|---|---:|---|
| Count nodes + search | 5 min | Traversal |
| Reverse linked list | 7 min | Pointer updates |
| Find middle | 4 min | Fast / slow |
| Detect cycle | 5 min | Reference equality |
| Merge two sorted lists | 7 min | Dummy + tail |
| Explain complexity | 2 min | Big-O |

## Part D — Submission checklist

- [ ] I used the platform's exact node type and property names.
- [ ] I preserved the next node before changing a link.
- [ ] I returned the new head when the head could change.
- [ ] I handled null and one-node inputs.
- [ ] I compared node references for cycle and intersection questions.
- [ ] I did not create an accidental cycle.
- [ ] I stated time and auxiliary-space complexity.
- [ ] I tested the code with the platform's exact method signature.

## Suggested 7-day practice order

- Day 1: traversal, count, search, insert and delete.
- Day 2: reverse list and middle node.
- Day 3: cycle detection and intersection.
- Day 4: dummy node and remove nth from end.
- Day 5: merge, palindrome and pair swapping.
- Day 6: sublist reversal, rotate and reorder.
- Day 7: one timed mock without notes.

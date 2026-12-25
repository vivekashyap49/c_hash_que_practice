# 12 — Linked List Mock Tests

Suggested time: 20 minutes per test. Attempt first, then check the answer key.

## Test 1 — Concepts
1. What does head represent?
2. What does null mean at the end of a normal singly linked list?
3. Why is linked-list index access O(n)?
4. What is a dummy node?
5. What are the three references in iterative reversal?
6. Why do we compare references in cycle detection?
7. What does fast/slow pointer technique find?
8. What is the time complexity of merging two sorted lists?
9. What is the purpose of a K-node gap?
10. Difference between C# LinkedList<T> and LeetCode ListNode?

## Test 2 — Pattern recognition
1. Reverse a list -> ?
2. Find middle -> ?
3. Detect cycle -> ?
4. Remove head safely -> ?
5. Merge sorted lists -> ?
6. Palindrome list -> ?
7. Kth from end -> ?
8. Sort linked list -> ?
9. Copy random pointer list -> ?
10. LRU cache -> ?

## Test 3 — Coding
1. Reverse Linked List.
2. Middle of Linked List.
3. Linked List Cycle.
4. Merge Two Sorted Lists.
5. Remove Nth Node From End.
6. Palindrome Linked List.
7. Add Two Numbers.
8. Reorder List.

## Answer key — Test 1
1. Reference to the first node.
2. There is no next node.
3. Nodes must be traversed sequentially.
4. A temporary node before head to simplify boundary operations.
5. previous, current, next.
6. Equal values can belong to different node objects.
7. Middle node and cycle-related problems.
8. O(m+n).
9. It positions one pointer K nodes ahead of another.
10. Built-in C# LinkedList<T> is doubly linked; LeetCode ListNode is commonly a custom singly linked class.

## Answer key — Test 2
1. Three-pointer reversal.
2. Slow/fast pointers.
3. Floyd cycle detection.
4. Dummy node.
5. Dummy + tail.
6. Middle + reverse half + compare.
7. Two pointers with a fixed gap.
8. Merge sort.
9. Hash map or interleaving.
10. Dictionary + doubly linked list.

## Coding evaluation checklist
- Correct head returned.
- No lost nodes.
- No accidental cycle.
- Null and one-node cases handled.
- Correct node reference comparisons.
- Exact platform method signature.
- Complexity explained accurately.

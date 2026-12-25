# 12 — Linked List Mock Tests and MCQs

Attempt the questions before checking the answer key. Suggested time: 30–40 minutes.

## Test 1 — Concepts

1. What does head represent?
2. Why is linked-list index access O(N)?
3. What is a dummy node?
4. What are the three references in iterative reversal?
5. Why do we compare references in cycle detection?
6. What does the fast/slow technique find?
7. What is the purpose of a K-node gap?
8. What is the complexity of merging two sorted lists?
9. What is the difference between C# LinkedList<T> and a LeetCode ListNode?
10. What invariant must hold in a circular singly linked list?

## Test 2 — Pattern recognition

1. Reverse a list.
2. Find the middle.
3. Detect a cycle.
4. Remove the head safely.
5. Merge sorted lists.
6. Check palindrome.
7. Find kth node from end.
8. Sort a linked list.
9. Copy random pointers.
10. Implement LRU cache.

## Test 3 — MCQs

**1. A node in a singly linked list stores:**
- A. Only an array index
- B. A value and a next reference
- C. A previous and next reference always
- D. A fixed memory address of the next node

**2. Accessing the node at index i in a singly linked list takes:**
- A. O(1)
- B. O(log N)
- C. O(N) in the worst case
- D. O(N log N)

**3. In a normal singly linked list, the last node's next is:**
- A. The head
- B. The previous node
- C. null
- D. The middle node

**4. Which references are used in iterative reversal?**
- A. left, right, mid
- B. previous, current, next
- C. head, tail, index
- D. slow, fast, pivot

**5. Floyd's cycle detection compares:**
- A. Node values
- B. Node references
- C. Array indices
- D. Hash codes only

**6. The usual fast pointer moves:**
- A. One node per iteration
- B. Two nodes per iteration
- C. Three nodes per iteration
- D. To the tail directly

**7. A dummy node is especially useful when:**
- A. The list is sorted
- B. The head may be removed or changed
- C. Every node has a random pointer
- D. The list has a cycle

**8. Merging two sorted lists of lengths m and n takes:**
- A. O(1)
- B. O(log(m+n))
- C. O(m+n)
- D. O(m*n)

**9. To find the kth node from the end, a common method uses:**
- A. A fixed gap of k nodes between two pointers
- B. Binary search on node values
- C. Sorting the list
- D. A nested loop for every node

**10. Merge sort on a linked list takes:**
- A. O(N)
- B. O(N log N)
- C. O(N²)
- D. O(log N)

**11. In a circular singly linked list with a tail reference:**
- A. tail.Next is null
- B. tail.Next points to the head
- C. head.Next is always null
- D. Every node points to itself

**12. C# LinkedList<T> is:**
- A. A built-in singly linked list
- B. A built-in doubly linked list
- C. A dynamic array
- D. A stack

**13. An LRU cache commonly combines:**
- A. Queue + sorting
- B. Hash map + doubly linked list
- C. Binary search tree + stack
- D. Array + recursion only

**14. Reservoir sampling is useful when:**
- A. Sorting a linked list
- B. Selecting a uniformly random node in one pass
- C. Finding a cycle entry
- D. Reversing every pair

**15. In a doubly linked list, removing a known node in O(1) requires:**
- A. Updating only Next
- B. Updating only Prev
- C. Updating both neighbouring links
- D. Sorting the nodes first

## Test 4 — Timed coding mock

| Question | Time |
|---|---:|
| Reverse Linked List | 7 min |
| Middle of the Linked List | 4 min |
| Linked List Cycle | 5 min |
| Merge Two Sorted Lists | 8 min |
| Remove Nth Node From End | 8 min |
| Explain complexity and edge cases | 3 min |

## Answer key — Test 1

1. Reference to the first node.
2. Nodes must be traversed sequentially.
3. A temporary node before head to simplify boundary operations.
4. previous, current, next.
5. Equal values can belong to different node objects.
6. Middle-node and cycle-related problems.
7. It positions one pointer k nodes ahead of another.
8. O(m+n).
9. Built-in LinkedList<T> is doubly linked; LeetCode ListNode is commonly a custom singly linked class.
10. The tail's next reference points back to the head.

## Answer key — Test 2

1. Three-pointer reversal.
2. Slow / fast pointers.
3. Floyd cycle detection.
4. Dummy node.
5. Dummy + tail.
6. Middle + reverse half + compare.
7. Two pointers with a fixed gap.
8. Merge sort.
9. Hash map or interleaving.
10. Dictionary + doubly linked list.

## Answer key — Test 3

1. B
2. C
3. C
4. B
5. B
6. B
7. B
8. C
9. A
10. B
11. B
12. B
13. B
14. B
15. C

## Coding evaluation checklist

- Correct head returned.
- No lost nodes or accidental cycles.
- Null, one-node and two-node cases handled.
- Correct reference comparisons.
- Exact platform method signature.
- Time and auxiliary-space complexity explained accurately.
- Code independently reproduced rather than copied from notes.

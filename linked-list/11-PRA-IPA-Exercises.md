# 11 — Beginner Exercises for PRA / IPA

Practise these without looking at solutions. Platforms may provide their own node class and property names.

## 1. Print all node values
Traverse from head until null.

## 2. Count the nodes
Use a counter and move one reference forward each iteration.

## 3. Search for a value
Return true as soon as a node contains the target.

## 4. Insert at the beginning
Create a node whose next points to the old head. Return the new node.

## 5. Insert at the end
Handle empty list first; otherwise traverse to the last node and attach the new node.

## 6. Delete all occurrences of a value
Use a dummy node and inspect current.next.

## 7. Reverse a linked list
Use previous, current and next references.

## 8. Find the middle node
Use slow and fast pointers.

## 9. Detect a cycle
Use Floyd's algorithm and compare references.

## 10. Merge two sorted lists
Use a dummy node and a tail pointer.

## PRA / HackerRank checklist
- [ ] I can identify the supplied node class and fields.
- [ ] I can traverse without losing the head.
- [ ] I can return a changed head.
- [ ] I can safely handle an empty list.
- [ ] I can safely handle a one-node list.
- [ ] I understand dummy nodes.
- [ ] I can reverse iteratively.
- [ ] I can explain slow/fast pointers.
- [ ] I compare node references for cycle/intersection identity.
- [ ] I can state time and extra-space complexity.

## Suggested 30-minute drill
- 5 minutes: node structure and traversal.
- 10 minutes: reverse list + middle node.
- 10 minutes: cycle detection + merge two sorted lists.
- 5 minutes: dry-run edge cases and explain complexity.

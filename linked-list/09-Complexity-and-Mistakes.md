# 09 — Complexity and Common Mistakes

## Complexity reference

| Operation / pattern | Time | Extra space |
|---|---:|---:|
| Traverse/search/count | O(n) | O(1) |
| Insert at head | O(1) | O(1) |
| Insert at tail without tail pointer | O(n) | O(1) |
| Reverse iteratively | O(n) | O(1) |
| Reverse recursively | O(n) | O(n) stack |
| Find middle | O(n) | O(1) |
| Cycle detection | O(n) | O(1) |
| Remove kth from end | O(n) | O(1) |
| Merge two sorted lists | O(m+n) | O(1) when reusing nodes |
| Palindrome check | O(n) | O(1) if reversing in place |
| Merge sort list | O(n log n) | O(log n) recursion |
| Merge K lists with heap | O(N log K) | O(K) heap |
| Copy random list with map | O(n) | O(n) |
| LRU get/put | O(1) expected | O(capacity) |

## Common mistakes
1. Losing the remainder of the list while reversing.
2. Returning the old head after reversal.
3. Forgetting to move the tail pointer after attaching a node.
4. Dereferencing null (node.next.next).
5. Comparing node values instead of references for identity/cycles.
6. Forgetting a dummy node when the head can change.
7. Creating an accidental cycle while reconnecting nodes.
8. Failing on an empty list or a one-node list.
9. Off-by-one errors in positions and K-group boundaries.
10. Forgetting to reconnect the reversed group to the remaining suffix.
11. Not handling carry after both input lists end in Add Two Numbers.
12. Forgetting to restore the second half if input preservation is required.
13. Assuming C# LinkedList<T> is the same as a supplied ListNode.
14. Re-declaring a node class that the coding platform already supplies.
15. Claiming O(1) time for insertion without accounting for the search to find the position.

## C# reminders
- A class variable stores a reference to the node object.
- a == b compares references for class instances unless equality is overridden.
- Use null to mark the end of a normal singly linked list.
- Use LinkedListNode<T> only with the built-in LinkedList<T>.
- For .NET 6+ priority queue, check runtime availability before submission.

## Submission checklist
- Exact method name, signature and return type.
- Correct node property names (val, data, etc.).
- No extra Main method unless requested.
- Correct head returned after modifications.
- No lost nodes or accidental cycles.
- Edge cases and complexity checked.


## Additional design-pattern complexity

| Problem / structure | Time | Extra space |
|---|---:|---:|
| Doubly linked list insert/remove at a known node | O(1) | O(1) per operation |
| Circular singly list AddFirst / AddLast with tail | O(1) | O(1) per operation |
| Circular queue operations | O(1) | O(K) total |
| Circular deque operations | O(1) | O(K) total |
| Browser History Visit | O(1) | O(number of pages retained) |
| Browser History Back / Forward | O(min(steps, reachable history)) | O(1) |
| Reservoir sampling GetRandom | O(N) per call | O(1) |
| Linked List Components | Expected O(N+M) | O(M) |
| Text Editor movement | O(min(K, available characters)) | O(total text) |

N is the number of nodes, M is the size of the membership array, and K is the capacity or requested number of pointer moves as applicable.

## Extra pitfalls

- A circular list does not terminate at null; use a stopping condition based on returning to the start node.
- A doubly linked list must maintain both forward and backward links.
- A reservoir-sampling call traverses the full list; O(1) describes auxiliary memory, not time.
- A browser-history visit must discard the old forward chain from the current node.
- A linked-list sort should split the list so recursive calls operate on strictly smaller lists.

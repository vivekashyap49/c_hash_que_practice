# 08 — Complexity and Common Mistakes

## Complexity reference

| Operation / pattern | Time | Extra space |
|---|---:|---:|
| Stack Push/Pop/Peek | O(1) | O(1) per stored item |
| Queue Enqueue/Dequeue/Peek | O(1) amortized | O(n) total |
| Balanced parentheses | O(n) | O(n) |
| Queue using two stacks | O(1) amortized per operation | O(n) |
| Stack using one queue | O(n) push, O(1) pop | O(n) |
| Next greater element | O(n) | O(n) |
| Daily temperatures | O(n) | O(n) |
| Largest rectangle histogram | O(n) | O(n) |
| Sliding-window maximum | O(n) | O(k) |
| Evaluate RPN | O(n) | O(n) |
| Recent counter | O(n) total over calls | O(window events) |

## Common mistakes
1. Calling Pop, Peek or Dequeue on an empty collection.
2. Using a List and removing index zero repeatedly for queue behavior.
3. Popping left and right operands in the wrong order for subtraction/division.
4. Forgetting to check that the bracket stack is empty at the end.
5. Using values rather than indices when a distance or expiration is required.
6. Using the wrong comparison for duplicates in a monotonic stack.
7. Assuming nested while loops imply O(n²); amortized analysis may prove O(n).
8. Forgetting to remove expired indices from the deque front.
9. Reading the maximum before inserting/removing the current index correctly.
10. Pushing circular-array indices without modulo.
11. Confusing queue rear with the last occupied index.
12. Failing to process remaining stack entries after the scan when the algorithm needs a flush.
13. Using a sliding window for sum constraints with negative values when the standard two-pointer invariant fails.
14. Assuming PriorityQueue is available on every .NET runtime.
15. Not testing k = 1 and k = n for window problems.

## C# reminders
- Stack<T>: Push, Pop, Peek, Count.
- Queue<T>: Enqueue, Dequeue, Peek, Count.
- LinkedList<T>: AddFirst, AddLast, RemoveFirst, RemoveLast, First, Last.
- Array.Empty<T>() returns an empty array on supported .NET runtimes.
- Prefer TryPop/TryDequeue only if supported by the target runtime.
- Read the exact platform method signature before submitting.

## Submission checklist
- Empty input handled.
- Stack/queue operations are safe.
- Correct comparison strictness.
- Correct operand order.
- Correct index expiration.
- Complexity is justified.

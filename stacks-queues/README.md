# Stacks & Queues — C# DSA Mastery

Placement-oriented notes for C#, PRA, HackerRank and interviews.

## Learning path
1. [Fundamentals](01-Fundamentals.md)
2. [Stack operations and applications](02-Stack-Operations.md)
3. [Queue and circular queue](03-Queue-and-Circular-Queue.md)
4. [Monotonic stack](04-Monotonic-Stack.md)
5. [Deque and monotonic queue](05-Deque-and-Monotonic-Queue.md)
6. [Expression evaluation](06-Expression-Evaluation.md)
7. [Pattern recognition](07-Pattern-Recognition.md)
8. [Complexity and mistakes](08-Complexity-and-Mistakes.md)
9. [45-question roadmap](09-Question-Roadmap.md)
10. [PRA/IPA exercises](10-PRA-IPA-Exercises.md)
11. [Mock tests](11-Mock-Tests.md)
12. [Cheat sheet](12-Cheat-Sheet.md)
13. [C# templates](13-CSharp-Templates.md)
14. [P0 solutions — 1 to 10](14-P0-Solutions.md)
15. [P1 solutions — 11 to 20](15-P1-Solutions.md)
16. [P2 solutions — 21 to 30](16-P2-Solutions.md)
17. [Advanced design patterns](17-Advanced-Design-Patterns.md)
18. [Edge cases and test checklist](18-Edge-Cases.md)
19. [P3 solutions — questions 31 to 45](19-P3-Solutions.md)

## Core patterns
- Stack: last-in, first-out (LIFO).
- Queue: first-in, first-out (FIFO).
- Monotonic stack: next greater/smaller element, histogram.
- Deque: sliding-window maximum/minimum.
- Stack simulation: parentheses, strings, expression evaluation.
- Queue simulation: recent calls, BFS and scheduling.
- Design: Min Stack, queue using stacks, stack using queues, circular queue, browser history and text editor.
- Advanced contributions: sum of subarray minimums/ranges, 132 pattern and maximal rectangle.

## C# essentials
Use System.Collections.Generic for Stack<T>, Queue<T>, LinkedList<T> and other generic collections.

~~~csharp
Stack<int> stack = new Stack<int>();
stack.Push(10);
int top = stack.Peek();
int removed = stack.Pop();

Queue<int> queue = new Queue<int>();
queue.Enqueue(10);
int front = queue.Peek();
int served = queue.Dequeue();
~~~

Check Count before calling Pop, Peek or Dequeue if the input does not guarantee a non-empty collection.

## Important runtime note
PriorityQueue<TElement,TPriority> is available in .NET 6+, but most stack and queue exercises can be solved with Stack<T>, Queue<T> and LinkedList<T>. Use the exact method signature and runtime supported by the assessment platform.

All 45 roadmap problems have matching C# solution sections in P0, P1, P2 and P3 files.

This is a curated placement roadmap, not an official TCS question bank or a guarantee of exact assessment questions.

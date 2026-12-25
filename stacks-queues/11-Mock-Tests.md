# 11 — Stack & Queue Mock Tests

Attempt each test before opening the solution notes.

## Test 1 — Concepts
1. Define LIFO and FIFO.
2. Which C# collection implements LIFO?
3. Which C# collection implements FIFO?
4. What is the difference between Pop and Peek?
5. Why does a circular queue use modulo?
6. What does a monotonic stack maintain?
7. Why store indices for Daily Temperatures?
8. What is an amortized O(1) operation?
9. Why must RPN pop the right operand first?
10. What is a deque?

## Test 2 — Pattern recognition
1. Balanced brackets.
2. Next greater element.
3. Days until warmer temperature.
4. Maximum of every window of size k.
5. Largest rectangle in histogram.
6. Recent calls within 3000 time units.
7. Queue using stacks.
8. Decode nested repetition.
9. Remove adjacent duplicates.
10. Shortest subarray with sum at least K when negatives exist.

## Test 3 — Coding
1. Valid Parentheses.
2. Min Stack.
3. Implement Queue using Stacks.
4. Next Greater Element I.
5. Daily Temperatures.
6. Evaluate Reverse Polish Notation.
7. Asteroid Collision.
8. Sliding Window Maximum.

## Answer key — Test 1
1. Last In, First Out; First In, First Out.
2. Stack<T>.
3. Queue<T>.
4. Pop removes and returns; Peek reads without removing.
5. To wrap an index back to the beginning of the fixed-size array.
6. Values or indices in a maintained increasing/decreasing order.
7. To calculate distances and know when an index leaves a window.
8. A sequence of operations has bounded average cost per operation, even if an individual operation is more expensive.
9. The operator applies to left operand then right operand; subtraction/division are not commutative.
10. A double-ended queue supporting operations at both ends.

## Answer key — Test 2
1. Stack of opening brackets.
2. Monotonic stack.
3. Monotonic stack of indices.
4. Monotonic deque.
5. Increasing stack of bar indices.
6. Queue with old timestamps removed.
7. Two stacks with lazy transfer.
8. Stack of previous strings and repeat counts.
9. Character stack.
10. Prefix sums + monotonic deque.

## Evaluation checklist
- Correct method signature.
- Empty input and invalid k considered.
- Correct strict/non-strict comparison.
- Correct operand order.
- No expired indices in the deque.
- Complexity justified.

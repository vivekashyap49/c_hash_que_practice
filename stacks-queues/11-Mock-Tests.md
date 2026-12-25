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


## Test 4 — MCQs

**1. Which C# collection follows LIFO?**
- A. Queue<T>
- B. Stack<T>
- C. LinkedList<T>
- D. Dictionary<TKey,TValue>

**2. Which operation reads the stack top without removing it?**
- A. Pop
- B. Push
- C. Peek
- D. Enqueue

**3. In a queue implemented using two stacks, when should input move to output?**
- A. After every enqueue
- B. After every dequeue
- C. Only when output is empty
- D. Only when input is empty

**4. Daily Temperatures should store:**
- A. Temperatures only
- B. Indices of unresolved days
- C. Sorted temperatures
- D. Differences only

**5. A monotonic stack is useful for:**
- A. Next greater element
- B. Binary search
- C. Sorting every array
- D. Hashing strings

**6. Sliding Window Maximum is commonly solved with:**
- A. A normal FIFO queue only
- B. A monotonic deque of indices
- C. A recursion tree
- D. A min-heap only

**7. Why does a circular queue use modulo?**
- A. To sort values
- B. To wrap indices around the array
- C. To detect duplicates
- D. To resize the array

**8. In Reverse Polish Notation, which operand is popped first?**
- A. Left operand
- B. Right operand
- C. Larger operand
- D. Smaller operand

**9. Which comparison finds the first later price less than or equal to the current price?**
- A. Strictly greater
- B. Greater than or equal
- C. Less than or equal
- D. Strictly less only

**10. Sum of Subarray Minimums needs special handling for:**
- A. Negative indices
- B. Duplicate values and ownership
- C. Sorted arrays only
- D. Empty strings

**11. The 132 pattern requires:**
- A. i < j < k and nums[i] < nums[j] < nums[k]
- B. i < j < k and nums[i] < nums[k] < nums[j]
- C. i < j < k and nums[j] < nums[i] < nums[k]
- D. Any three equal values

**12. Maximal Rectangle can be reduced to repeated:**
- A. Binary search
- B. Largest Rectangle in Histogram
- C. Merge sort
- D. BFS

**13. Dota2 Senate is efficiently simulated using:**
- A. Two queues of indices
- B. One min stack
- C. A sorted dictionary
- D. A linked list with random pointers

**14. Exclusive Time of Functions uses:**
- A. A call stack and timestamps
- B. A monotonic deque
- C. A priority queue
- D. Binary search

**15. A two-stack text editor represents:**
- A. Sorted and unsorted text
- B. Text before and after the cursor
- C. Uppercase and lowercase text
- D. Input and output tokens

## Answer key — Test 4

1. B
2. C
3. C
4. B
5. A
6. B
7. B
8. B
9. C
10. B
11. B
12. B
13. A
14. A
15. B

## Timed mock evaluation

- 1 mark: correct pattern identification.
- 1 mark: correct edge-case handling.
- 1 mark: correct C# implementation.
- 1 mark: correct time complexity.
- 1 mark: correct auxiliary-space complexity.

Do not count a copied solution as a completed practice problem. Reproduce it independently after understanding the invariant.

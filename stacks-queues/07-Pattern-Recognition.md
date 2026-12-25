# 07 — Pattern Recognition and Correctness

| Problem clue | Likely technique |
|---|---|
| Most recently inserted item | Stack |
| First item waiting | Queue |
| Match nested brackets | Stack |
| Undo most recent operation | Stack |
| Queue with efficient front/rear | Queue<T> |
| Queue implemented using stacks | Two stacks |
| Stack implemented using queues | Queue rotation |
| Next greater/smaller | Monotonic stack |
| Days until warmer | Stack of indices |
| Largest histogram rectangle | Increasing index stack |
| Maximum in each window | Monotonic deque |
| Expire old timestamps | Queue |
| Nested encoded string | Stack of contexts |
| Evaluate postfix expression | Operand stack |
| Remove adjacent duplicates | Character stack |
| Recent request count | Queue + time pruning |
| LRU cache | Dictionary + doubly linked list |

## Decide values vs indices
Store values when you only need the next greater value. Store indices when you need:
- Distance between positions.
- Window expiration.
- Width of a histogram rectangle.
- Mapping an answer back to the original position.

## Monotonic invariant checklist
Before coding, decide:
1. Increasing or decreasing?
2. Strict or non-strict comparison?
3. Values or indices?
4. Scan left-to-right or right-to-left?
5. What does popping an item mean?
6. What does the remaining top represent?

## Correctness example: Daily Temperatures
The stack contains indices whose warmer future day has not yet been found. When today's temperature is warmer than the temperature at the top index, today is the first warmer day for that index because all days between were already checked and did not resolve it. Pop and record the distance.

## Correctness example: Sliding Window Maximum
The deque stores candidate indices in decreasing value order. Any index removed from the back has a newer index with an equal or greater value, so it can never become the maximum while that newer index remains in the window. The front is therefore the maximum candidate.

## Ask these questions before implementation
- Is input guaranteed valid?
- Can values be negative?
- Are duplicate values allowed?
- Is comparison strictly greater or greater-or-equal?
- Can the window size be one or the entire array?
- What should an empty structure return?

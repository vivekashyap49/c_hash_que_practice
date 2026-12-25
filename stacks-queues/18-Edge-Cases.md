# 18 — Edge Cases and Final Test Checklist

## Stack edge cases
- Empty stack before Pop or Peek.
- One element.
- Repeated equal values in Min Stack.
- Pop the current minimum.
- Nested brackets.
- A closing bracket appears before any opening bracket.
- All opening brackets remain unmatched.
- Adjacent duplicate run disappears completely.
- RPN subtraction and division operand order.

## Queue edge cases
- Empty queue before Dequeue or Peek.
- One element.
- Queue using stacks when output stack is empty but input is not.
- Circular queue capacity one.
- Circular queue full, then delete and enqueue again.
- Wraparound from last array index to index zero.
- Reverse first K where K = 0, K = 1, or K = queue size.
- RecentCounter timestamps exactly t - 3000 and just below it.

## Monotonic stack edge cases
- Strictly increasing values.
- Strictly decreasing values.
- All values equal.
- Duplicate values and strict vs non-strict comparison.
- No next greater element.
- Current element resolves several previous indices.
- Histogram with one bar.
- Histogram with equal-height bars.
- Circular next-greater element wraps to the beginning.

## Deque / sliding-window edge cases
- k = 1.
- k = n.
- k = 0 or k > n if not guaranteed by constraints.
- Negative numbers in prefix-sum problems.
- Multiple equal maximum values.
- Expired maximum at the deque front.
- A new value dominates several old candidates.
- Difference between maximum and minimum exceeds limit by one.

## Design problems
- Capacity zero if the API allows it.
- Capacity one.
- Repeated Push/Pop.
- Update an existing key/value.
- Remove from front and rear alternately.
- Empty result conventions (-1, false, exception) follow the exact problem statement.

## Dry-run examples

| Problem | Input | Expected |
|---|---|---|
| Valid Parentheses | "([]{})" | true |
| Valid Parentheses | "([)]" | false |
| Remove Adjacent Duplicates | "abbaca" | "ca" |
| Daily Temperatures | [73,74,75,71,69,72,76,73] | [1,1,4,2,1,1,0,0] |
| Next Greater Element | [2,1,2,4,3] | [4,2,4,-1,-1] |
| Asteroid Collision | [5,10,-5] | [5,10] |
| Sliding Window Maximum | [1,3,-1,-3,5,3,6,7], k=3 | [3,3,5,5,6,7] |
| Largest Histogram Rectangle | [2,1,5,6,2,3] | 10 |
| Remove K Digits | num="1432219", k=3 | "1219" |
| Decode String | "3[a2[c]]" | "accaccacc" |

## Final submission checklist
- [ ] Exact method/class name and signature.
- [ ] Empty stack/queue behavior is correct.
- [ ] Operand order is correct for non-commutative operators.
- [ ] Strict/non-strict comparison matches the wording.
- [ ] Indices are used for distance/window expiration.
- [ ] Circular indices use modulo.
- [ ] Deque contains only valid window indices.
- [ ] All remaining values are handled after the main scan.
- [ ] Complexity is justified with push/pop accounting.
- [ ] Test minimum and maximum allowed constraints.
- [ ] Confirm .NET runtime support for APIs used.


## Advanced P3 edge cases

- Final Prices: equal later price must count as a discount.
- Sum of Subarray Minimums: repeated equal minimums must be assigned to exactly one index.
- Sum of Subarray Ranges: test all-equal and negative arrays.
- 132 Pattern: strictly increasing, strictly decreasing and duplicate values.
- Maximal Rectangle: empty matrix, all zeros, all ones, one row and one column.
- Trapping Rain Water: monotonic heights, descending heights, equal-height walls and no trapped basin.
- Visible People: strictly increasing/decreasing heights; the problem guarantees distinct heights.
- Browser History: visit after going back must clear forward history.
- Dota2 Senate: all Radiant, all Dire, alternating parties and a single senator.
- Students and Lunch: no remaining student wants the top sandwich.
- Time Needed to Buy Tickets: k = 0, k = n - 1 and tickets[k] = 1.
- Reveal Cards: one card and even/odd deck sizes.
- Build Array: target begins at 1, skips values, and contains n.
- Exclusive Time: nested calls and inclusive end timestamps.
- Text Editor: move cursor beyond either end, delete at start and return fewer than ten characters.

## Additional dry-run examples

| Problem | Input | Expected |
|---|---|---|
| Final Prices | [8,4,6,2,3] | [4,2,4,2,3] |
| Sum Subarray Minimums | [3,1,2,4] | 17 |
| Sum Subarray Ranges | [1,2,3] | 4 |
| 132 Pattern | [3,1,4,2] | true |
| Trapping Rain Water | [4,2,0,3,2,5] | 9 |
| Visible People | [10,6,8,5,11,9] | [3,1,2,1,1,0] |
| Time Needed to Buy Tickets | [2,3,2], k=2 | 6 |
| Build Array | target=[1,3], n=3 | ["Push","Push","Pop","Push"] |

## FrontMiddleBackQueue regression test

Run this exact sequence after implementing LC 1670:

- PushFront(1) → [1]
- PushBack(2) → [1,2]
- PushMiddle(3) → [1,3,2]
- PushMiddle(4) → [1,4,3,2]
- PopFront() → 1
- PopMiddle() → 3
- PopMiddle() → 4
- PopBack() → 2
- PopFront() → -1

For the two-list implementation, keep left as the first ceil(count / 2) items and right as the remainder. The front-most middle is left.Last.

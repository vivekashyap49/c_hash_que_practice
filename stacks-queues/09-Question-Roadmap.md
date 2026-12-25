# 09 — 45 Must-Do Stack & Queue Questions

Priority is a study order, not a prediction of exact TCS assessment questions.

## P0 — Core placement questions (1–10)

| # | Problem | LeetCode | Pattern | Difficulty |
|---:|---|---:|---|---|
| 1 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | 20 | Matching stack | Easy |
| 2 | [Min Stack](https://leetcode.com/problems/min-stack/) | 155 | Auxiliary minimum stack | Medium |
| 3 | [Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/) | 232 | Two stacks | Easy |
| 4 | [Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/) | 225 | Queue rotation | Easy |
| 5 | [Remove All Adjacent Duplicates In String](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/) | 1047 | Character stack | Easy |
| 6 | [Baseball Game](https://leetcode.com/problems/baseball-game/) | 682 | Stack simulation | Easy |
| 7 | [Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) | 496 | Monotonic stack + map | Easy |
| 8 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | 739 | Monotonic index stack | Medium |
| 9 | [Backspace String Compare](https://leetcode.com/problems/backspace-string-compare/) | 844 | Stack simulation | Easy |
| 10 | [Remove Outermost Parentheses](https://leetcode.com/problems/remove-outermost-parentheses/) | 1021 | Depth counter / stack | Easy |

## P1 — Intermediate questions (11–20)

| # | Problem | LeetCode | Pattern | Difficulty |
|---:|---|---:|---|---|
| 11 | [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | 150 | Operand stack | Medium |
| 12 | [Simplify Path](https://leetcode.com/problems/simplify-path/) | 71 | Stack of path parts | Medium |
| 13 | [Decode String](https://leetcode.com/problems/decode-string/) | 394 | Nested stack contexts | Medium |
| 14 | [Asteroid Collision](https://leetcode.com/problems/asteroid-collision/) | 735 | Collision stack | Medium |
| 15 | [Online Stock Span](https://leetcode.com/problems/online-stock-span/) | 901 | Monotonic stack | Medium |
| 16 | [Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/) | 503 | Circular monotonic stack | Medium |
| 17 | [Remove K Digits](https://leetcode.com/problems/remove-k-digits/) | 402 | Greedy monotonic stack | Medium |
| 18 | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | 84 | Increasing index stack | Hard |
| 19 | [Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/) | 933 | Time-window queue | Easy |
| 20 | [Design Circular Queue](https://leetcode.com/problems/design-circular-queue/) | 622 | Circular array | Medium |

## P2 — Advanced combinations (21–30)

| # | Problem | LeetCode | Pattern | Difficulty |
|---:|---|---:|---|---|
| 21 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | 239 | Monotonic deque | Hard |
| 22 | [Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/) | 862 | Prefix sum + deque | Hard |
| 23 | [Remove Duplicate Letters](https://leetcode.com/problems/remove-duplicate-letters/) | 316 | Greedy monotonic stack | Medium |
| 24 | [Remove All Adjacent Duplicates in String II](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string-ii/) | 1209 | Stack + run counts | Medium |
| 25 | [Minimum Remove to Make Valid Parentheses](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/) | 1249 | Stack of indices | Medium |
| 26 | [Score of Parentheses](https://leetcode.com/problems/score-of-parentheses/) | 856 | Depth / stack | Medium |
| 27 | [Longest Continuous Subarray With Absolute Diff Limit](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-limit/) | 1438 | Two monotonic deques | Medium |
| 28 | [Maximum Frequency Stack](https://leetcode.com/problems/maximum-frequency-stack/) | 895 | Frequency + grouped stacks | Hard |
| 29 | [Design Circular Deque](https://leetcode.com/problems/design-circular-deque/) | 641 | Circular array | Medium |
| 30 | [Design Front Middle Back Queue](https://leetcode.com/problems/design-front-middle-back-queue/) | 1670 | Two deques | Medium |

## Extra practice — 31 to 45
31. [Final Prices With a Special Discount in a Shop](https://leetcode.com/problems/final-prices-with-a-special-discount-in-a-shop/) — next smaller/equal.
32. [Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/) — contribution counting + monotonic stack.
33. [Sum of Subarray Ranges](https://leetcode.com/problems/sum-of-subarray-ranges/) — minimum/maximum contributions.
34. [132 Pattern](https://leetcode.com/problems/132-pattern/) — reverse monotonic stack.
35. [Maximal Rectangle](https://leetcode.com/problems/maximal-rectangle/) — histogram per row.
36. [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) — two pointers or stack.
37. [Number of Visible People in a Queue](https://leetcode.com/problems/number-of-visible-people-in-a-queue/) — monotonic stack of heights.
38. [Design Browser History](https://leetcode.com/problems/design-browser-history/) — stack or doubly linked list.
39. [Dota2 Senate](https://leetcode.com/problems/dota2-senate/) — two queues.
40. [Number of Students Unable to Eat Lunch](https://leetcode.com/problems/number-of-students-unable-to-eat-lunch/) — queue simulation.
41. [Time Needed to Buy Tickets](https://leetcode.com/problems/time-needed-to-buy-tickets/) — queue / direct counting.
42. [Reveal Cards In Increasing Order](https://leetcode.com/problems/reveal-cards-in-increasing-order/) — deque simulation.
43. [Build an Array With Stack Operations](https://leetcode.com/problems/build-an-array-with-stack-operations/) — stack simulation.
44. [Exclusive Time of Functions](https://leetcode.com/problems/exclusive-time-of-functions/) — call stack + timestamps.
45. [Design a Text Editor](https://leetcode.com/problems/design-a-text-editor/) — two stacks / cursor simulation.

## Solution files
- [P0 solutions](14-P0-Solutions.md)
- [P1 solutions](15-P1-Solutions.md)
- [P2 solutions](16-P2-Solutions.md)
- [P3 solutions — questions 31–45](19-P3-Solutions.md)

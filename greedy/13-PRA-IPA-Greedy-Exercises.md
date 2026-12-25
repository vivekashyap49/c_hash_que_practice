# 13 — PRA / IPA-Style Greedy Coding Exercises in C#

These are original practice prompts designed for coding-assessment preparation. They are not verified questions from a particular TCS PRA/IPA exam.

## Exercise 1 — Assign Cookies
Given greed factors and cookie sizes, return the maximum number of children that can be satisfied.
- Pattern: sorting + two pointers.
- Edge cases: no children, no cookies, all cookies too small.

## Exercise 2 — Lemonade Change
Customers pay with 5, 10 or 20. Every lemonade costs 5. Determine whether correct change can be given to every customer.
- Pattern: resource allocation.
- Edge cases: first customer pays 10 or 20; several consecutive 20s.

## Exercise 3 — Can Jump
Given maximum jump lengths, determine whether the last index is reachable.
- Pattern: farthest reachable index.
- Edge cases: one element, zero at the start, zero after a reachable region.

## Exercise 4 — Minimum Jumps
Return the minimum number of jumps needed to reach the last index.
- Pattern: greedy range expansion.
- Edge cases: one element, destination unreachable (if not guaranteed by input).

## Exercise 5 — Gas Station
Return a valid starting gas station for a complete circuit, or -1.
- Pattern: total balance + elimination.
- Edge cases: total gas below total cost, one station, multiple valid starts.

## Exercise 6 — Maximum Compatible Activities
Given start and finish times, return the maximum number of non-overlapping activities.
- Pattern: earliest finish.
- Edge cases: same finish time, touching endpoints, negative start time.

## Exercise 7 — Minimum Intervals to Remove
Return the minimum number of intervals to remove so the rest do not overlap.
- Pattern: sort by end.
- Edge cases: nested intervals, identical intervals, touching endpoints.

## Exercise 8 — Minimum Arrows
Given closed balloon intervals, return the minimum arrows needed to burst all balloons.
- Pattern: interval stabbing.
- Edge cases: same endpoints, negative coordinates, one balloon.

## Exercise 9 — Boats to Save People
Each boat can carry at most two people and has a weight limit. Return the minimum number of boats.
- Pattern: sorted two pointers.
- Edge cases: one person, all people at limit, lightest + heaviest exceed limit.

## Exercise 10 — Partition Labels
Split a string into as many parts as possible so each letter appears in at most one part. Return part lengths.
- Pattern: last occurrence.
- Edge cases: all identical characters, all unique characters.

## Exercise 11 — Candy Distribution
Give each child at least one candy; a child with a higher rating than an adjacent child must receive more. Minimize total candies.
- Pattern: two passes.
- Edge cases: increasing ratings, decreasing ratings, equal ratings, one child.

## Exercise 12 — Maximum Units
Given box counts and units per box, maximize units under a truck capacity.
- Pattern: sort by units per box.
- Edge cases: zero capacity, more boxes than capacity, equal unit values.

## Exercise 13 — Task Scheduler
Given tasks and cooldown n, return the minimum intervals needed.
- Pattern: frequency formula or max-heap simulation.
- Edge cases: cooldown zero, one task type, all task frequencies equal.

## Exercise 14 — Connect Sticks
Repeatedly join two sticks; the cost is their sum. Return minimum total cost.
- Pattern: min-heap.
- Edge cases: zero sticks, one stick, duplicate lengths.

## Exercise 15 — Course Schedule III
Each course has a duration and deadline. Return the maximum number of courses that can be completed.
- Pattern: deadline sort + max-heap replacement.
- Edge cases: one course, long course followed by short course, equal deadlines.

## Viva questions
1. Why does earliest-finish sorting work for activity selection?
2. Why is the Jump Game farthest-reach invariant sufficient?
3. Why is a max-heap used in Course Schedule III?
4. Why should a Lemonade Change algorithm preserve $5 bills?
5. When does a greedy algorithm need a proof?
6. Give a counterexample to largest-first coin change.
7. Why is a min-heap used for Connect Sticks?
8. What is the difference between a closed and half-open interval?

## Assessment practice
- Attempt each coding question in 20–30 minutes.
- Write the greedy rule before coding.
- Give one correctness argument.
- State time and space complexity.
- Test at least three edge cases.
- Use the exact method signature and runtime supplied by the platform.

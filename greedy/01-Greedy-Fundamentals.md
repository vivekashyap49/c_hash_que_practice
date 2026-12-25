# 01 — Greedy Algorithm Fundamentals

## 1. What is a greedy algorithm?
A greedy algorithm builds a solution step by step. At each step, it chooses the option that looks best according to a local rule, without revisiting earlier choices.

Examples:
- Pick the activity that finishes earliest.
- Match the smallest cookie that can satisfy the smallest child.
- Use the largest available denomination when the coin system is known to support that rule.
- Keep the largest possible number of tasks by removing the longest task when a schedule becomes infeasible.

A locally attractive choice is not automatically globally optimal. Every greedy solution needs a correctness argument.

## 2. Greedy-choice property
A problem has the greedy-choice property when there is an optimal solution that begins with the greedy choice. After making that choice, the remaining problem has the same structure.

The proof may show that an optimal solution can be transformed to include the greedy choice without making it worse.

## 3. Optimal substructure
After fixing a safe greedy choice, the remaining part of an optimal solution must itself be optimal for the reduced problem. This is often called optimal substructure.

Optimal substructure alone does not prove greedy correctness. Many dynamic-programming problems have optimal substructure but require comparing several choices.

## 4. Greedy vs Dynamic Programming

| Greedy | Dynamic Programming |
|---|---|
| Commits to a safe local choice | Compares and combines multiple states |
| Usually fewer states and less memory | Often stores many subproblem results |
| Needs a greedy-choice proof | Needs a recurrence and state definition |
| May fail if local choices block a better future | Can account for competing future choices |

Example: for arbitrary coin denominations, taking the largest coin first may not minimize the number of coins. DP can solve the general minimum-coin problem.

## 5. Common greedy patterns

| Pattern | Typical clue | Example |
|---|---|---|
| Sorting + selection | Choose earliest/smallest/largest first | Activity selection |
| Two pointers | Pair smallest with largest | Boats to Save People |
| Interval scheduling | Maximize compatible intervals | Non-overlapping Intervals |
| Reachability | Maintain farthest reachable index | Jump Game |
| Resource allocation | Match demand to smallest sufficient resource | Assign Cookies |
| Heap-based greedy | Repeatedly choose current minimum/maximum | Connect Sticks |
| Frequency greedy | Use most/least frequent counts carefully | Task Scheduler |
| Exchange / replacement | Replace a costly choice with a cheaper one | Course Schedule III |
| Two-pass constraints | Local constraints point in both directions | Candy |

## 6. A reliable problem-solving workflow
1. Identify the objective: maximize count, minimize cost, maximize score, or reach a destination.
2. Identify the decision made at each step.
3. Ask what ordering makes the decision visible: sort by start, end, cost, ratio, size or deadline.
4. Check whether a counterexample breaks the intuitive rule.
5. State the invariant maintained by the algorithm.
6. Prove the choice with an exchange argument, stays-ahead argument or structural property.
7. Analyze sorting, heap and scan costs separately.
8. Test ties, duplicates, empty input and extreme values.

## 7. Warning: greedy is not a guess
Do not write “choose the maximum because it is best” as a proof. Explain why choosing it cannot reduce the best possible answer. If no proof is available, look for DP, binary search, graph search or another method.

## 8. C# tools commonly used
- Array.Sort for sorting arrays.
- List<T> for ordered results and insertion.
- Dictionary<TKey,TValue> for frequency counts.
- SortedDictionary<TKey,TValue> for ordered keys.
- PriorityQueue<TElement,TPriority> for repeatedly taking a minimum priority.
- Comparer<T>.Create for custom priority order.
- long for accumulated costs that may exceed int.

# 17 — Greedy Complexity, Edge Cases and Interview Checklist

## 1. Complexity reference

| Pattern | Typical time | Extra space |
|---|---:|---:|
| Single greedy scan | O(n) | O(1) |
| Sort + scan | O(n log n) | Sorting-dependent |
| Sort + two pointers | O(n log n) | O(1) excluding sort |
| Interval sort + result | O(n log n) | O(n) |
| Min/max heap operations | O(log n) each | O(n) |
| Repeated heap selection | O(n log n) | O(n) |
| Fixed-alphabet frequency | O(n + A) | O(A) |
| Monotonic stack | O(n) amortized | O(n) |
| Last occurrence partition | O(n + A) | O(A) |
| Coverage / patching | O(n + patches) | O(1) |
| Weighted event selection (#1751): sort + binary search + DP | O(n log n + kn) | O(kn + n) |

## 2. Correctness invariants

- **Assign Cookies:** processed children are the least demanding remaining children; each gets the smallest cookie that can satisfy them.
- **Activity selection:** the last selected interval has the earliest finish among feasible choices.
- **Jump Game:** farthest is the maximum reachable index from the scanned prefix.
- **Jump Game II:** currentEnd is the end of the current jump layer; farthest is the next layer's end.
- **Gas Station:** after a negative tank, no station in the failed segment can be a valid start.
- **Course Schedule III:** among selected courses, the heap contains durations; removing the longest restores feasibility with minimum loss in count.
- **Patching Array:** every value in [1, miss - 1] is representable.
- **Connect Sticks:** combining the two smallest values is the safe choice in the optimal merge/Huffman structure.

## 3. Edge-case checklist

### Arrays and reachability
- Empty array if allowed.
- One element.
- All zeroes.
- First element zero.
- Very large jump values.
- Destination unreachable.

### Intervals
- Empty interval list.
- One interval.
- Identical intervals.
- Nested intervals.
- Touching endpoints.
- Negative endpoints.
- Equal end times.
- Closed vs half-open intervals.

### Resources and counts
- No resources.
- Exact resource match.
- Insufficient total resource.
- Duplicate values.
- Zero budget.
- Odd/even number of sign flips.
- Frequency ties.

### Heap scheduling
- Heap initially empty.
- No eligible item.
- Many equal priorities.
- Tie-break by original index.
- Accumulated sum/product overflow.
- Cooldown zero.

## 4. Integer safety
- Use long for total gas/cost, accumulated stick costs, worker quality sums and performance products when constraints require it.
- Cast before subtraction/multiplication if the intermediate int expression could overflow.
- Do not negate int.MinValue to simulate a max-heap; use a reversed comparer if values can include int.MinValue.
- Prefer CompareTo over subtraction in sort comparers.
- Avoid adding to an INF sentinel.

## 5. Greedy algorithm selection checklist
1. What is the objective?
2. What is the decision made at each step?
3. What sorting order reveals the safest choice?
4. Is the choice reversible or does a heap need to replace earlier decisions?
5. Can you prove an exchange argument or invariant?
6. What are the exact tie rules?
7. Does a counterexample show that DP is needed?
8. What is the complexity including sorting and heap operations?

## 6. Interview explanation structure
- State the greedy choice in one sentence.
- Explain why it is feasible.
- Give an exchange/stays-ahead/invariant proof.
- Walk through one small example.
- State time and space complexity.
- Mention the edge cases that affect the implementation.


## 7. DP contrast edge cases — Maximum Events II

- Event intervals are inclusive: the next event must start strictly after the current event ends.
- No events or k = 0 returns 0.
- k greater than the number of events can be capped at n.
- Multiple events may share a start or end date.
- The next-index binary search must begin after the current sorted index.
- The DP must compare taking and skipping each event; selecting earliest finish alone is not sufficient.

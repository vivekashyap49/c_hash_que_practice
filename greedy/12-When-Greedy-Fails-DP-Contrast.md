# 12 — When Greedy Fails: DP and Counterexamples

A major DSA skill is recognizing when a greedy rule is not valid. Do not force a greedy algorithm onto every optimization problem.

## 1. Greedy vs DP: minimum coin change
Coins = [1, 3, 4], amount = 6.

A largest-first rule chooses 4 + 1 + 1 (3 coins), but the optimal answer is 3 + 3 (2 coins). A DP recurrence compares choices and finds the true minimum.

## 2. 0/1 Knapsack
A tempting rule is to choose the highest value/weight ratio first. It can fail because items are indivisible and the remaining capacity can be wasted. DP considers combinations of items.

## 3. Weighted interval scheduling
Choosing the earliest finishing interval maximizes the number of compatible intervals, not necessarily the total profit. If intervals have different values, use weighted interval scheduling DP.

## 4. Course Schedule III is not a simple earliest-finish selection
Sort by deadline and use a max-heap of durations. The heap is essential because an earlier selected long course may need to be replaced by a shorter later course.

## 5. Maximum Number of Events II — #1751
This asks for at most k non-overlapping events with maximum total value. A pure earliest-end greedy rule ignores event values and the limited event count. Use sorting + binary search + DP. The complete C# implementation, recurrence, inclusive-endpoint handling and complexity are in [Question 40 in the advanced solutions](11-Advanced-Greedy-Solutions.md).

## 6. Fractional vs 0/1 Knapsack
- Fractional knapsack: items can be divided, so value/weight ratio sorting is optimal.
- 0/1 knapsack: items cannot be divided; ratio sorting is not generally optimal.

The small change in the problem statement changes the algorithm.

## 7. How to test a greedy idea
1. Write the proposed local rule.
2. Construct a tiny input with two or three competing choices.
3. Compare the greedy answer with all possible choices.
4. Try to find an exchange argument.
5. If no proof exists and counterexamples appear, look for DP, backtracking, graph search or binary search.

## 8. Counterexample table

| Tempting rule | Why it can fail | Better approach |
|---|---|---|
| Largest coin first | Coin denominations may not be canonical | DP |
| Highest value/weight first | Items are indivisible | 0/1 knapsack DP |
| Earliest finish for weighted intervals | Ignores interval profit | Weighted interval DP |
| Farthest immediate jump in Jump Game II | Future reach matters | Greedy range expansion |
| Shortest duration first for maximum activities | Duration alone does not preserve future space | Earliest finish |
| Highest profit project first without checking capital | Project may not yet be affordable | Sort + max-heap |

## 9. Interview response when greedy is invalid
Say which local rule is tempting, provide a counterexample, and explain what additional state or comparison is needed. Choosing DP is not a failure; it is the correct algorithm when multiple future possibilities must be compared.

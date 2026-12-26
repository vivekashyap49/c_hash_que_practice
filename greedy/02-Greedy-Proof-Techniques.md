# 02 — How to Prove a Greedy Algorithm

A greedy solution should include both an algorithm and a reason it is optimal. These proof styles cover many placement and interview problems.

## 1. Exchange argument
Show that any optimal solution can be changed to use the greedy choice without worsening its objective.

**Activity selection example**
- Greedy choice: choose the compatible activity with the earliest finishing time.
- Let G be the earliest-finishing activity and let O be the first activity in an optimal schedule.
- Since G finishes no later than O, replacing O with G leaves at least as much room for every later activity.
- Therefore, an optimal schedule exists that starts with G.
- Apply the same argument to the remaining compatible activities.

## 2. Stays-ahead argument
Show that after every step, the greedy solution is at least as good as any competing solution according to a useful measure.

**Jump Game example**
After scanning index i, maintain the farthest index reachable from any position visited so far. No path using only those positions can reach beyond that maximum. If i is beyond the maximum, the destination is unreachable.

## 3. Cut / safe-choice property
Show that the greedy choice is the cheapest or best option crossing a boundary between already handled and unhandled choices. This is central to Prim's and Kruskal's MST algorithms.

## 4. Invariant proof
State something that remains true after every iteration.

Examples:
- Jump Game: farthest is the maximum reachable index from the scanned prefix.
- Interval scheduling: selected intervals are compatible and the last selected interval has the earliest possible finish among choices considered.
- Gas Station: if a complete circuit fails from a candidate start, no start inside the failed segment can work.
- Task scheduling: a max-heap stores the best remaining task frequencies under the chosen scheduling strategy.

## 5. Contradiction proof
Assume the greedy answer is not optimal, then use the structure of the problem to derive a contradiction.

For a minimum-arrow interval problem, sort by end coordinate. If an optimal solution's first arrow is later than the earliest end, move it to the earliest end. Every balloon hit by the later arrow is still hit by the earlier one.

## 6. Counterexample-driven rule checking
Before trusting a rule, try to break it.

**Wrong rule:** for interval scheduling, choose the interval with the shortest duration.

Counterexample (touching endpoints are compatible): [0, 4], [3, 5], [4, 8]. Shortest-duration-first selects [3, 5], which overlaps both other intervals, so it keeps only one. The optimal schedule selects [0, 4] and [4, 8], keeping two. Sorting by earliest finish selects the optimal pair.

**Wrong rule:** for Jump Game II, always jump to the farthest immediate index. A locally farthest jump can land in a region with poor future reach. The correct linear algorithm evaluates the best reach among the current jump range.

## 7. Proof template to use in interviews
1. **Greedy rule:** state exactly what is selected.
2. **Feasibility:** show the choice never violates a constraint.
3. **Exchange:** show an optimal solution can be modified to include the choice.
4. **Reduction:** show the remaining problem has the same form.
5. **Conclusion:** repeat the argument until the algorithm finishes.

## 8. When the proof does not work
- Different local choices may lead to different future opportunities.
- A decision may need to be revised after seeing later input.
- A ratio-based choice may ignore a global capacity constraint.
- An early choice may consume a resource needed by a more valuable later item.

Consider DP or a heap-based replacement strategy when the algorithm must remember and revise earlier choices.

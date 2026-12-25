# 18 — Greedy MCQs and Interview Revision

## Part A — MCQs

**1. What is the main idea of a greedy algorithm?**
- A. Try every possible solution
- B. Make a locally optimal choice at each step
- C. Store every subproblem
- D. Randomly select an option

**2. Does optimal substructure alone prove that greedy is correct?**
- A. Yes
- B. No

**3. Which proof shows an optimal solution can be modified to include the greedy choice?**
- A. Exchange argument
- B. Binary search
- C. Hashing
- D. Prefix sum

**4. For maximum activity selection, which order is standard?**
- A. Finish time ascending
- B. Start time descending
- C. Duration descending
- D. Random order

**5. In Jump Game, what does farthest store?**
- A. Number of jumps
- B. Maximum reachable index from the scanned prefix
- C. Minimum reachable index
- D. Last zero index

**6. In Jump Game II, when is the jump count incremented?**
- A. At every index
- B. When scan reaches currentEnd
- C. Only at the destination
- D. When nums[i] is zero

**7. In Gas Station, if total gas minus total cost is negative, what is the answer?**
- A. 0
- B. 1
- C. -1
- D. n - 1

**8. For closed balloon intervals, when does an arrow at position p hit a balloon [s,e]?**
- A. Only if s < p < e
- B. If s <= p <= e
- C. Only if p == s
- D. If p > e

**9. Which problem uses a max-heap to remove the longest selected duration?**
- A. Course Schedule III
- B. Assign Cookies
- C. Partition Labels
- D. Lemonade Change

**10. Which data structure is useful for repeatedly combining the two smallest values?**
- A. Stack
- B. Queue
- C. Min-heap
- D. HashSet

**11. In C# PriorityQueue, which priority is dequeued first by default?**
- A. Largest
- B. Smallest
- C. Most recently inserted
- D. Random

**12. How can an integer max-heap be simulated with C# PriorityQueue for non-negative values?**
- A. Use positive value as priority
- B. Use negative value as priority
- C. Use string priority
- D. Use no priority

**13. What does Partition Labels use to decide when a partition can close?**
- A. First occurrence
- B. Last occurrence of characters seen so far
- C. Character frequency only
- D. Alphabetical order

**14. Why does Candy use two passes?**
- A. To sort ratings
- B. To satisfy left and right neighbor constraints
- C. To count children twice
- D. To use a heap

**15. Which rule is used for Boats to Save People after sorting?**
- A. Pair two lightest
- B. Pair two heaviest
- C. Try lightest with heaviest
- D. Always send lightest alone

**16. For arbitrary coin denominations, is largest-first always optimal?**
- A. Yes
- B. No

**17. In Patching Array, what does miss represent?**
- A. Largest input number
- B. Smallest positive value not currently representable
- C. Number of patches already added
- D. Current array index

**18. What is the main reason to use a heap in IPO?**
- A. Sort all profits once
- B. Select the best profit among currently affordable projects
- C. Find the smallest capital
- D. Detect cycles

**19. Which algorithm is used for Remove Duplicate Letters?**
- A. Monotonic stack
- B. BFS
- C. Dijkstra
- D. DSU

**20. What should you do if no correctness proof exists for a proposed greedy rule?**
- A. Assume it is correct
- B. Search for counterexamples and consider DP or another method
- C. Ignore constraints
- D. Add more if statements

## Part B — Answer key
1. B
2. B
3. A
4. A
5. B
6. B
7. C
8. B
9. A
10. C
11. B
12. B
13. B
14. B
15. C
16. B
17. B
18. B
19. A
20. B

## Part C — Interview questions
1. What is the greedy-choice property?
2. Explain optimal substructure. Why is it insufficient on its own?
3. Prove the earliest-finish activity-selection rule.
4. Explain the farthest-reach invariant in Jump Game.
5. Why can a failed Gas Station segment be eliminated?
6. Explain why a max-heap is used in Course Schedule III.
7. Compare fractional and 0/1 knapsack.
8. Why does the largest-coin rule fail for some coin systems?
9. Explain the task-scheduler formula.
10. How does Patching Array maintain representable coverage?
11. Why does the two-pointer boat solution pair lightest with heaviest?
12. Explain the two-pass Candy solution.
13. When should a heap replace sorting?
14. Explain the monotonic-stack condition in Remove Duplicate Letters.
15. How do interval endpoint conventions affect comparisons?

## Part D — 10-minute revision
- Greedy requires a proof, not just a plausible local rule.
- Exchange argument: transform an optimal solution to include the greedy choice.
- Activity selection: earliest finish.
- Jump Game: farthest reach.
- Jump Game II: expand current range.
- Gas Station: total balance + eliminate failed starts.
- Intervals: verify closed vs half-open endpoints.
- Heap: repeatedly choose a changing minimum/maximum.
- Course Schedule III: deadline sort + remove longest duration.
- Patching: maintain the smallest missing representable value.
- If greedy fails, consider DP.

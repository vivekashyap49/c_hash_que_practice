# 15 — Greedy Revision Cheat Sheet

## Pattern recognition

| Clue | Likely rule / data structure |
|---|---|
| Maximum compatible activities | Sort by finish time |
| Minimum intervals to remove | Maximize intervals kept by earliest finish |
| Minimum points to hit closed intervals | Sort by end; choose earliest end |
| Match demand to resources | Sort both; smallest adequate resource |
| Pair under a limit | Sort + two pointers |
| Reach destination in an array | Farthest reachable index |
| Minimum jumps | Expand current range |
| Gas station circuit | Total balance + eliminate failed starts |
| Unlimited stock transactions | Sum positive adjacent gains |
| Cooldown scheduling | Frequency formula / max-heap |
| Repeatedly combine two smallest | Min-heap |
| Keep best k values | Heap |
| Deadlines + selected durations | Sort deadline + max-heap |
| Maximize affordable profit | Sort capital + max-heap |
| Cover continuous range | Coverage invariant / patching |
| Lexicographically smallest valid subsequence | Monotonic stack |

## Core formulas

**Jump Game**
- Maintain farthest = max(farthest, i + nums[i]).
- If i > farthest, unreachable.

**Jump Game II**
- currentEnd = end of current jump range.
- farthest = best reach in the current range.
- Increment jumps when i == currentEnd.

**Gas Station**
- If sum(gas[i] - cost[i]) < 0, answer is -1.
- When tank < 0 at i, next candidate is i + 1.

**Task Scheduler**
- Let f be maximum task frequency and c the number of task types with frequency f.
- Answer = max(tasks.Length, (f - 1) * (n + 1) + c).

**Maximum Weeks**
- total = sum of milestones; largest = max.
- If largest <= total - largest + 1, answer = total.
- Otherwise answer = 2 * (total - largest) + 1.

**Patching Array**
- miss = smallest positive value not yet representable.
- If next number <= miss, add it to coverage.
- Otherwise patch with miss and double coverage.

## C# heap patterns

**Min-heap**
~~~csharp
var minHeap = new PriorityQueue<int, int>();
minHeap.Enqueue(value, value);
int smallest = minHeap.Dequeue();
~~~

**Max-heap**
~~~csharp
var maxHeap = new PriorityQueue<int, int>();
maxHeap.Enqueue(value, -value);
int largest = maxHeap.Dequeue();
~~~

**Tie-break by cost then original index**
~~~csharp
var pq = new PriorityQueue<int, (int cost, int index)>();
pq.Enqueue(index, (cost, index));
~~~

## Complexity

| Technique | Typical time |
|---|---:|
| One greedy scan | O(n) |
| Sort + scan | O(n log n) |
| Two pointers after sort | O(n log n) |
| Heap insert/remove | O(log n) |
| n heap operations | O(n log n) |
| Frequency array over fixed alphabet | O(n + A) |
| Monotonic stack | O(n) amortized |
| Greedy interval cover | O(n log n) |

## Correctness checklist
1. What is the exact greedy choice?
2. Why is it feasible?
3. Can an optimal solution be changed to include it?
4. What invariant remains true?
5. What happens when the input has ties?
6. Is the interval open, closed or half-open?
7. Does the problem permit revising an earlier choice?
8. Is greedy actually valid, or is DP required?

## Common pitfalls
- Treating every optimization problem as greedy.
- Using start-time sorting instead of finish-time sorting.
- Ignoring interval endpoint conventions.
- Using a min-heap when the algorithm needs the maximum.
- Forgetting tie-breaking by index.
- Using int for large sums/products.
- Assuming a greedy rule is correct because examples pass.
- Ignoring special constraints such as cooldown, transaction limit or indivisible items.

# 02 — Recursion Trees and Complexity

## 1. What is a recursion tree?

A recursion tree represents every call as a node. A node's children are the recursive calls created by that call.

To estimate complexity, count:
- **Depth:** maximum number of recursive levels.
- **Branching factor:** maximum number of child calls per node.
- **Work per node:** operations performed outside recursive calls.
- **Repeated states:** whether the same subproblem is solved more than once.

A tree with branching factor b and depth d can have O(b^d) leaves in the full uniform case. This is a useful upper-bound intuition, not a universal exact formula.

## 2. Linear recursion

~~~csharp
int SumToN(int n)
{
    if (n == 0)
        return 0;

    return n + SumToN(n - 1);
}
~~~

There is one call at each level and n levels. Time O(n), stack O(n).

## 3. Binary recursion

~~~csharp
int Fib(int n)
{
    if (n <= 1)
        return n;

    return Fib(n - 1) + Fib(n - 2);
}
~~~

There are two child calls in most nodes. The same values are recalculated in different branches. The number of calls is exponential, conventionally bounded by O(2^n).

## 4. Common recurrence patterns

| Recurrence | Typical time | Why |
|---|---:|---|
| T(n) = T(n − 1) + O(1) | O(n) | One smaller call per level |
| T(n) = T(n / 2) + O(1) | O(log n) | Input halves each level |
| T(n) = 2T(n / 2) + O(n) | O(n log n) | n work per level, log levels |
| T(n) = 2T(n − 1) + O(1) | O(2^n) | Two branches per level |
| T(n) = T(n − 1) + T(n − 2) + O(1) | Exponential | Repeated overlapping calls |

These are standard patterns. Always derive from the actual code and input constraints.

## 5. Subsets complexity

At each of n positions, choose or skip. There are 2^n leaves and 2^(n+1) − 1 total nodes in a full binary decision tree.

- Search states: O(2^n).
- Path and recursion stack: O(n).
- Copying each subset of average length O(n): total output construction O(n × 2^n).
- Returned output storage: O(n × 2^n).

State whether you are counting output construction and output memory.

## 6. Permutations complexity

For n distinct values, the number of complete permutations is n!. A typical implementation copies n elements for every answer, so total output construction is O(n × n!). The recursion path and used array require O(n) auxiliary space, excluding returned answers.

## 7. Combinations complexity

Choosing k elements from n creates C(n,k) complete answers. Including the cost of copying each answer, time is O(k × C(n,k)). Auxiliary path and stack space is O(k).

## 8. Backtracking branching factor

A generic estimate is:
- Maximum depth d.
- At most b choices per level.
- O(c) work at each node.

A rough upper bound is O(c × b^d), although actual branching usually shrinks as constraints become tighter.

Examples:
- Subsets: b = 2, d = n.
- Permutations: branching shrinks from n to n − 1 to ... to 1, producing n! leaves.
- Grid word search: after the first move, the previous cell is blocked, so the branching factor is usually at most 3 rather than 4.

## 9. Time, auxiliary space and output space

These are different:

- **Time complexity:** total work across all calls.
- **Auxiliary space:** temporary memory needed while solving, excluding returned output when conventional analysis does so.
- **Output space:** memory used to store all answers.
- **Call-stack space:** memory used by active recursive calls.

For subsets, auxiliary space is O(n), but output space can be O(n × 2^n).

## 10. Memoization

Memoization stores the result for a state after solving it once. When the same state appears again, reuse the stored result.

~~~csharp
public int FibMemo(int n, int[] memo)
{
    if (n <= 1)
        return n;

    if (memo[n] != -1)
        return memo[n];

    memo[n] = FibMemo(n - 1, memo) + FibMemo(n - 2, memo);
    return memo[n];
}
~~~

For Fibonacci, memoization changes the time from exponential to O(n), with O(n) cache and stack space.

## 11. What makes a valid memoization state?

The cache key must include every variable that can change the future result.

For example:
- Remaining target alone may be enough when candidates are reusable and order matters in a count problem.
- Index + remaining target may be needed when each candidate position can be used once.
- Position + visited mask may be needed for a small graph/grid state.
- A key that omits a relevant variable can silently return incorrect answers.

Do not add memoization just because recursion is slow. First define state equivalence precisely.

## 12. Backtracking vs memoized recursion vs dynamic programming

| Technique | Main idea | Typical use |
|---|---|---|
| Backtracking | Explore choices and undo state | Enumerate valid arrangements |
| Memoization | Cache repeated recursive states | Count/optimize overlapping subproblems |
| Tabulation | Build answers iteratively | DP with a known dependency order |
| Bitmask DP | Encode a small set of used items as bits | Assignment and subset-state problems |

A problem can combine these techniques. For example, a backtracking solution can be improved with memoization when identical future states recur.

## 13. How to estimate complexity in an exam

Write down:
1. Maximum recursion depth.
2. Number of choices at each level.
3. Whether the number of choices decreases.
4. Work done in each node.
5. Cost of copying an answer.
6. Auxiliary state and call-stack depth.
7. Whether memoization changes the number of unique states.

## 14. Important warning

Do not say every recursive algorithm is O(2^n). A single call per level can be O(n), binary search can be O(log n), divide-and-conquer can be O(n log n), and memoization can eliminate repeated states.

## 15. Practice

For each of these, write number of leaves, approximate total calls, time and auxiliary space:
- Print 1 to N.
- Binary search.
- Fibonacci without memoization.
- Fibonacci with memoization.
- Generate all subsets.
- Generate all permutations.
- Choose k elements from n.
- Word Search for a word of length L in an R × C board.

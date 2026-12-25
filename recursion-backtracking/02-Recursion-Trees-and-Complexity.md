# 02 — Recursion Trees and Complexity

## 1. Recursion tree
A recursion tree shows the calls created by each call.

For Fibonacci:
- fib(n) calls fib(n-1) and fib(n-2).
- Those calls branch again.
- Many subproblems repeat.

That repeated work explains the exponential time of naive Fibonacci recursion.

## 2. Common recurrence patterns

| Recurrence | Typical time |
|---|---:|
| T(n) = T(n-1) + O(1) | O(n) |
| T(n) = T(n/2) + O(1) | O(log n) |
| T(n) = 2T(n/2) + O(n) | O(n log n) |
| T(n) = 2T(n-1) + O(1) | O(2^n) |
| T(n) = T(n-1) + T(n-2) + O(1) | Exponential |

## 3. Backtracking branching factor
If each of n positions has two choices (take or skip), there can be 2^n leaves. A common complexity is O(2^n × n) when copying each completed subset costs O(n).

If each level can choose among up to n candidates, a permutation search can have up to n! leaves.

## 4. Time vs auxiliary space
- Time counts all explored states and work performed.
- Auxiliary space counts extra memory excluding the returned output, unless the problem defines it differently.
- Recursive call stack depth is part of auxiliary space.
- A path list of depth n uses O(n) space.
- Storing all 2^n subsets is output space and can be O(n × 2^n).

## 5. Memoization
Store results for states already solved. Fibonacci becomes O(n) time and O(n) space with memoization.

~~~csharp
public int FibMemo(int n, int[] memo)
{
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n];

    memo[n] = FibMemo(n - 1, memo) + FibMemo(n - 2, memo);
    return memo[n];
}
~~~

## 6. Backtracking vs memoized recursion
- Backtracking explores choices and usually restores state.
- Memoization caches answers for repeated states.
- A problem can use both, but only cache when the state fully captures everything that affects the result.

## 7. How to estimate complexity
Ask:
1. How many levels can the recursion have?
2. How many branches at each level?
3. Is there repeated work?
4. How much work is done at each node?
5. How much state is held on the path?
6. Is output storage excluded from auxiliary space?

## 8. Important warning
Do not say every recursive solution is O(2^n). A single recursive call per level can be O(n); divide-and-conquer can be O(n log n); memoization can remove repeated states.

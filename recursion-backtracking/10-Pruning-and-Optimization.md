# 10 — Pruning and Optimization

## 1. What is pruning?

Pruning stops exploring a branch when it is proven that the branch cannot produce a valid or better answer.

A correct prune must be logically safe. "This branch looks unlikely" is not enough. You need a reason it cannot succeed or cannot improve the answer.

## 2. Sort to enable early stopping

If candidates are sorted in ascending order and the current candidate exceeds the remaining target, every later candidate is also too large.

~~~csharp
Array.Sort(candidates);

for (int i = start; i < candidates.Length; i++)
{
    if (candidates[i] > remaining)
        break;

    // Explore this candidate.
}
~~~

This is safe only when the later candidates cannot be smaller and the problem's constraints make the remaining-target argument valid.

## 3. Bound the number of remaining choices

If you need r more values but fewer than r candidate positions remain, stop.

For combinations of k values from 1 through n, if path already contains p values, then r = k − p. The largest possible next value is n − r + 1.

## 4. Duplicate pruning at the same depth

For sorted input in loop-based subset or combination DFS:

~~~csharp
if (i > start && nums[i] == nums[i - 1])
    continue;
~~~

This avoids exploring two sibling branches that start with the same value. It does not ban equal values at different depths.

For unique permutations:

~~~csharp
if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1])
    continue;
~~~

This ensures equal values are used in a consistent order within a permutation.

## 5. Symmetry pruning

Some choices produce equivalent future states.

For k equal-sum buckets, if a value fails in one empty bucket, trying another empty bucket creates the same situation with bucket labels swapped. Skip the equivalent choice.

For resource allocation, if two buckets have identical remaining capacity, assigning the next customer to either bucket creates equivalent states. Try one representative.

Symmetry pruning is safe only when the buckets are truly interchangeable.

## 6. Bound an optimization search

Suppose you are maximizing the number of selected requests. If:

currentSelected + remainingRequests <= bestAnswer

then even selecting every remaining request cannot beat the current best. The branch can be stopped.

This is an upper-bound prune. For a minimization problem, use a valid lower bound instead.

## 7. Choose the most constrained variable first

In Sudoku or scheduling, do not always choose the first unassigned variable. Choose the one with the fewest legal candidates (MRV).

This often exposes contradictions early. It changes the order of exploration, not the correctness of the search.

## 8. Fast constraint lookup

| Structure | Use |
|---|---|
| bool[] | Used positions, columns or digits |
| HashSet<T> | Values already tried at one recursion depth |
| Dictionary<T,int> | Frequencies and counts |
| Bitmask | Small fixed set of selected items |
| Trie | Shared prefixes among words |
| 2D boolean table | Precomputed substring or board validity |

Use a structure that makes the validity test cheap and the state easy to restore.

## 9. Memoization

If different paths reach the same future-relevant state, cache the result.

Before memoizing, prove that the cache key contains every variable that affects future choices. If the result depends on both index and remaining target, caching only index is incorrect.

For a grid with a small number of cells, a state might include current position and a visited bitmask. For a small assignment problem, a bitmask can represent which people have already received an item.

## 10. Bitmasking

A bitmask stores a set of boolean flags in an integer. If there are n people, bit i can mean person i has already been assigned.

~~~csharp
int mask = 0;

// Mark person i as used.
mask |= (1 << i);

// Check whether person i is used.
bool isUsed = (mask & (1 << i)) != 0;

// Undo / clear person i.
mask &= ~(1 << i);

// All n people are assigned.
int fullMask = (1 << n) - 1;
bool complete = mask == fullMask;
~~~

Bitmasks are useful for small n. Check shift and integer-width constraints before using them.

## 11. Order choices strategically

- For equal-bucket problems, try larger values first.
- For lexicographically largest construction, try larger choices first.
- For the k-th lexicographic answer, explore choices in ascending order and stop at k.
- For constraint satisfaction, try the most constrained variable first.
- For a target-sum problem with positive sorted values, try smaller values first if the required output order is ascending.

Ordering can improve performance or define output order, but it must not remove valid answers.

## 12. Mark and restore correctly

A backtracking branch must undo every state mutation before a sibling branch runs.

~~~csharp
used[i] = true;
path.Add(nums[i]);

Dfs(nextState);

path.RemoveAt(path.Count - 1);
used[i] = false;
~~~

For grids, restore the cell. For frequency maps, restore the count. For Sudoku, clear the row, column and box markers.

If a successful branch returns early, decide whether the mutated state is supposed to remain as the final answer. If not, restore it before returning.

## 13. Optimization sequence

1. Write the simplest correct search.
2. Define the state invariant.
3. Measure the search tree or identify the expensive operation.
4. Add safe pruning.
5. Sort when it enables valid bounds.
6. Skip duplicate or symmetric branches.
7. Improve constraint lookup.
8. Add memoization if states repeat.
9. Use bitmask DP when the state space is small and well-defined.
10. Re-check correctness after every optimization.

## 14. Common mistakes

- Pruning because a branch seems unlikely.
- Using a sorted-array break when the array is not sorted.
- Skipping duplicates across different recursion depths.
- Applying symmetry pruning to non-identical buckets.
- Caching an incomplete state.
- Forgetting to restore state.
- Optimizing before a correct baseline exists.

## 15. Practice

Take Subsets II, Combination Sum II, N-Queens, Sudoku and Partition to K Equal Sum Subsets. For each, identify one safe prune and explain why it cannot remove a valid answer.

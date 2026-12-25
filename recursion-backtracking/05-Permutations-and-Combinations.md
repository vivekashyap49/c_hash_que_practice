# 05 — Permutations and Combinations

## 1. Difference
- Permutation: order matters.
- Combination: order does not matter.
- Subset: choose or skip each input position.
- Combination loop: move start forward so the same combination is not generated in another order.

## 2. Permutations
Use a used[] array. At each level, choose one unused index.

~~~csharp
void Dfs()
{
    if (path.Count == nums.Length)
    {
        answer.Add(new List<int>(path));
        return;
    }

    for (int i = 0; i < nums.Length; i++)
    {
        if (used[i]) continue;

        used[i] = true;
        path.Add(nums[i]);
        Dfs();
        path.RemoveAt(path.Count - 1);
        used[i] = false;
    }
}
~~~

## 3. Unique permutations
Sort input. Skip an equal value if its previous equal value has not been used in the current path:
`if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;`

## 4. Combinations
For choosing k items from n:
~~~csharp
void Dfs(int start)
{
    if (path.Count == k)
    {
        answer.Add(new List<int>(path));
        return;
    }

    for (int value = start; value <= n; value++)
    {
        path.Add(value);
        Dfs(value + 1);
        path.RemoveAt(path.Count - 1);
    }
}
~~~

## 5. Pruning combinations
If r more items are needed, there must be at least r candidates remaining. The loop can stop at `n - r + 1`.

## 6. Complexity
- Permutations: O(n × n!) including copying each result.
- Combinations: O(k × C(n,k)) including copying results.
- Unique variants may explore fewer branches, but worst-case complexity remains exponential/factorial.

## 7. Common mistakes
- Forgetting to reset used[i] after recursion.
- Using start index in permutations, which incorrectly prevents earlier unused positions.
- Not using start index in combinations, causing duplicate orderings.
- Applying duplicate-skip logic without sorting.

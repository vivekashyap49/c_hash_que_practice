# 06 — Combination Sum Patterns

## 1. What is a target-sum search?

You are given candidate values and a target. You must choose some candidates so their sum reaches the target.

Before coding, clarify:
- Can a candidate be reused?
- Does order matter?
- Can input contain duplicates?
- Must every answer be unique?
- Are all candidates positive?
- Do we need one answer, all answers, or the number of ways?

These details determine the recursion state.

## 2. Combination Sum — LC 39 (reuse allowed)

Each candidate may be selected multiple times. After choosing position i, recurse with i again.

~~~csharp
public IList<IList<int>> CombinationSum(int[] candidates, int target)
{
    Array.Sort(candidates);

    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start, int remaining)
    {
        if (remaining == 0)
        {
            answer.Add(new List<int>(path));
            return;
        }

        for (int i = start; i < candidates.Length; i++)
        {
            if (candidates[i] > remaining)
                break;

            path.Add(candidates[i]);
            Dfs(i, remaining - candidates[i]); // Reuse is allowed.
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(0, target);
    return answer;
}
~~~

Because the candidates are positive, each selection reduces the remaining target. Sorting allows the loop to stop when the current candidate is too large.

## 3. Combination Sum II — LC 40 (each position once)

Each input position can be used at most once. Sort the input, skip equal values at the same depth and recurse with i + 1.

~~~csharp
public IList<IList<int>> CombinationSum2(int[] candidates, int target)
{
    Array.Sort(candidates);

    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start, int remaining)
    {
        if (remaining == 0)
        {
            answer.Add(new List<int>(path));
            return;
        }

        for (int i = start; i < candidates.Length; i++)
        {
            if (i > start && candidates[i] == candidates[i - 1])
                continue;

            if (candidates[i] > remaining)
                break;

            path.Add(candidates[i]);
            Dfs(i + 1, remaining - candidates[i]);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(0, target);
    return answer;
}
~~~

The duplicate check uses i > start because only sibling choices at the current depth are duplicates. A duplicate value may still be selected at a deeper level if another input position exists.

## 4. Combination Sum III — LC 216

Choose exactly k distinct numbers from 1 through 9 whose sum equals n. Use a start index and track both remaining count and remaining sum.

~~~csharp
public IList<IList<int>> CombinationSum3(int k, int n)
{
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start, int count, int remaining)
    {
        if (count == 0)
        {
            if (remaining == 0)
                answer.Add(new List<int>(path));
            return;
        }

        for (int value = start; value <= 9; value++)
        {
            if (value > remaining)
                break;

            path.Add(value);
            Dfs(value + 1, count - 1, remaining - value);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(1, k, n);
    return answer;
}
~~~

## 5. Combination Sum IV — LC 377 (order matters)

This is not the same output problem as LC 39. It counts ordered sequences. For example, [1, 2] and [2, 1] count as different ways.

~~~csharp
public int CombinationSum4(int[] nums, int target)
{
    var memo = new int[target + 1];
    Array.Fill(memo, -1);
    memo[0] = 1;

    int Dfs(int remaining)
    {
        if (memo[remaining] != -1)
            return memo[remaining];

        int ways = 0;

        foreach (int num in nums)
        {
            if (num <= remaining)
                ways += Dfs(remaining - num);
        }

        memo[remaining] = ways;
        return ways;
    }

    return Dfs(target);
}
~~~

The state is only remaining target because order matters and every candidate may be chosen at every step. The official constraints keep the answer within int. Use long for a generalized version with larger counts.

## 6. The critical index distinction

| Problem | Reuse current candidate? | Recursive call |
|---|---|---|
| Combination Sum — LC 39 | Yes | Dfs(i, ...) |
| Combination Sum II — LC 40 | No | Dfs(i + 1, ...) |
| Combinations — LC 77 | No | Dfs(i + 1, ...) |
| Permutations — LC 46 | No, but any unused index | used[] and Dfs() |
| Combination Sum IV — LC 377 | Yes; order matters | Dfs(remaining - value) |

Memorize the meaning, not just the code.

## 7. Pruning rules

- Sort positive candidates before using an early break.
- If candidate > remaining and all later candidates are at least as large, break.
- If remaining < 0, the branch cannot succeed when all values are positive.
- If exactly r more values are required, check that at least r candidates remain.
- For duplicate inputs, skip repeated sibling choices.
- Do not use positive-number pruning when negative values are allowed.

## 8. Why positivity matters

For positive candidates, selecting a value always reduces the remaining target. If zero is reusable, recursion may never reduce the target. If negative values are reusable, the state may move away from the base case or cycle.

Always inspect the constraints before assuming a recursion terminates.

## 9. Common mistakes

- Using i + 1 for LC 39 and accidentally preventing reuse.
- Using i for LC 40 and accidentally allowing reuse.
- Forgetting to sort before using break.
- Skipping duplicates globally rather than at the same recursion depth.
- Forgetting to return after remaining reaches zero.
- Confusing unordered combinations with ordered sequence counts.
- Using int when the number of ways can overflow.

## 10. Practice ladder

1. Combination Sum — LC 39.
2. Combination Sum II — LC 40.
3. Combination Sum III — LC 216.
4. Combination Sum IV — LC 377.
5. Combination Sum with a fixed number of values.
6. Explain how one word in the problem statement changes the recursive index.

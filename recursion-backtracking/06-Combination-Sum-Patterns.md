# 06 — Combination Sum Patterns

## 1. Unbounded reuse — LC 39
When choosing candidate i, recurse with i again so it can be reused. This is valid because candidates are positive and the target decreases.

~~~csharp
void Dfs(int start, int remaining)
{
    if (remaining == 0)
    {
        answer.Add(new List<int>(path));
        return;
    }

    for (int i = start; i < candidates.Length; i++)
    {
        if (candidates[i] > remaining) break;

        path.Add(candidates[i]);
        Dfs(i, remaining - candidates[i]);
        path.RemoveAt(path.Count - 1);
    }
}
~~~
Sort candidates to enable the early break.

## 2. Single use — LC 40
For each chosen candidate, recurse with i + 1. Sort and skip duplicates at the same depth.

## 3. Fixed number of values — LC 216
Choose values 1 through 9, move start forward, and track how many picks remain as well as remaining sum.

## 4. Pruning
- If candidate > remaining and candidates are sorted, stop the loop.
- If remaining < 0, stop.
- If too few candidates remain to reach required path length, stop.
- For partition problems, stop when partial sum exceeds target if all values are non-negative.

## 5. Important distinction

| Problem | Reuse current value? | Next recursion index |
|---|---|---|
| Combination Sum | Yes | i |
| Combination Sum II | No | i + 1 |
| Combinations | No | value + 1 |
| Permutations | Each index once per path | used[] |

## 6. Positive-number assumption
The common Combination Sum pruning rule relies on positive candidates. With zero or negative candidates, a decreasing remaining target argument may fail or recursion may not terminate.

## 7. Common mistakes
- Recurse with i+1 in LC 39, preventing reuse.
- Recurse with i in LC 40, allowing reuse accidentally.
- Forget to sort before using break.
- Skip duplicates at all levels rather than only within the same depth.

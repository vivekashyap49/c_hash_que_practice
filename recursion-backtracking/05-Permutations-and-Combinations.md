# 05 — Permutations and Combinations

## 1. First understand the difference

| Concept | Does order matter? | Typical state |
|---|---|---|
| Subset | No | index / start |
| Subsequence | Relative input order is preserved | index |
| Combination | No | start index |
| Permutation | Yes | used[] |
| Combination with reuse | No | start index, often recurse with i |

Example using [1, 2, 3]:
- [1, 2] and [2, 1] are the same combination.
- [1, 2] and [2, 1] are different permutations.

## 2. Permutations — LC 46

A permutation uses every input position exactly once. At each level, choose any unused index.

~~~csharp
public IList<IList<int>> Permute(int[] nums)
{
    var answer = new List<IList<int>>();
    var path = new List<int>();
    bool[] used = new bool[nums.Length];

    void Dfs()
    {
        if (path.Count == nums.Length)
        {
            answer.Add(new List<int>(path));
            return;
        }

        for (int i = 0; i < nums.Length; i++)
        {
            if (used[i])
                continue;

            used[i] = true;
            path.Add(nums[i]);

            Dfs();

            path.RemoveAt(path.Count - 1);
            used[i] = false;
        }
    }

    Dfs();
    return answer;
}
~~~

The path length is the recursion depth. The used array tells which input positions are already in the current permutation.

For n distinct values, there are n! permutations. Including copying each result, time is O(n × n!).

## 3. Unique permutations — LC 47

Input may contain duplicate values, but output must not contain duplicate arrangements.

Steps:
1. Sort the input.
2. Use a bool[] to track chosen positions.
3. If nums[i] equals nums[i - 1], skip it when the previous equal position is not used in the current path.

~~~csharp
public IList<IList<int>> PermuteUnique(int[] nums)
{
    Array.Sort(nums);

    var answer = new List<IList<int>>();
    var path = new List<int>();
    bool[] used = new bool[nums.Length];

    void Dfs()
    {
        if (path.Count == nums.Length)
        {
            answer.Add(new List<int>(path));
            return;
        }

        for (int i = 0; i < nums.Length; i++)
        {
            if (used[i])
                continue;

            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1])
                continue;

            used[i] = true;
            path.Add(nums[i]);

            Dfs();

            path.RemoveAt(path.Count - 1);
            used[i] = false;
        }
    }

    Dfs();
    return answer;
}
~~~

Why does the duplicate condition work? It forces equal values to be used in a consistent order within one permutation. It does not prevent using both copies.

## 4. Combinations — LC 77

To choose k numbers from 1 through n, use a start index. The next choice must be greater than the previous choice, so the same combination is not generated in multiple orders.

~~~csharp
public IList<IList<int>> Combine(int n, int k)
{
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start)
    {
        if (path.Count == k)
        {
            answer.Add(new List<int>(path));
            return;
        }

        int stillNeeded = k - path.Count;

        for (int value = start; value <= n - stillNeeded + 1; value++)
        {
            path.Add(value);
            Dfs(value + 1);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(1);
    return answer;
}
~~~

The loop upper bound is a pruning rule. If k = 3 and path already contains two values, only one more value is needed; there is no reason to choose a value that leaves no number after it.

## 5. Why start index is not used for permutations

A combination must not revisit earlier positions because order does not matter. A permutation may choose any unused position at every level because order matters.

- Combination: recurse with i + 1.
- Permutation: loop from 0 and skip used[i].
- Reusable combination: recurse with i.

These are different state rules. Do not interchange them.

## 6. Combinations with a fixed sum

For a problem such as Combination Sum III, the state may include:
- start: smallest next allowed value.
- remainingCount: number of values still required.
- remainingSum: sum still required.
- path: values already selected.

~~~csharp
void Dfs(int start, int remainingCount, int remainingSum)
{
    if (remainingCount == 0)
    {
        if (remainingSum == 0)
            answer.Add(new List<int>(path));
        return;
    }

    for (int value = start; value <= 9; value++)
    {
        if (value > remainingSum)
            break;

        path.Add(value);
        Dfs(value + 1, remainingCount - 1, remainingSum - value);
        path.RemoveAt(path.Count - 1);
    }
}
~~~

The loop is valid because values are increasing and positive.

## 7. Complexity

| Pattern | Number of answers | Time including output copies | Auxiliary space |
|---|---:|---:|---:|
| Permutations | n! | O(n × n!) | O(n) |
| Choose k from n | C(n,k) | O(k × C(n,k)) | O(k) |
| Unique permutations | Depends on frequencies | Output-sensitive | O(n) |

The returned answer collection is output space and is not included in auxiliary space in the table.

## 8. Common mistakes

- Using a start index for permutations.
- Forgetting to reset used[i].
- Forgetting to copy path.
- Not sorting before duplicate-skip logic.
- Using the wrong duplicate condition for permutations.
- Failing to prune when too few candidates remain.
- Confusing input positions with values when duplicates exist.

## 9. Pattern recognition

Use permutations when the problem asks for all orderings, arrangements, schedules or sequences that use each item once.

Use combinations when the problem asks to choose a group and different orders represent the same answer.

## 10. Practice ladder

1. Permutations — LC 46.
2. Unique permutations — LC 47.
3. Combinations — LC 77.
4. Letter combinations of a phone number — LC 17.
5. Combination Sum III — LC 216.
6. Non-decreasing subsequences — LC 491.
7. Explain why the duplicate rule differs between subsets and permutations.

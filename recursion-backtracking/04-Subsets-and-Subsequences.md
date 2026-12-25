# 04 — Subsets and Subsequences

## 1. Subset definition
A subset chooses each input element either zero times or one time. For n distinct elements, there are 2^n subsets.

## 2. Pick / not-pick template
~~~csharp
void Dfs(int index)
{
    if (index == nums.Length)
    {
        answer.Add(new List<int>(path));
        return;
    }

    Dfs(index + 1);

    path.Add(nums[index]);
    Dfs(index + 1);
    path.RemoveAt(path.Count - 1);
}
~~~

## 3. Subsets — LC 78
~~~csharp
public IList<IList<int>> Subsets(int[] nums)
{
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int index)
    {
        if (index == nums.Length)
        {
            answer.Add(new List<int>(path));
            return;
        }

        Dfs(index + 1);

        path.Add(nums[index]);
        Dfs(index + 1);
        path.RemoveAt(path.Count - 1);
    }

    Dfs(0);
    return answer;
}
~~~

## 4. Subsets with duplicates — LC 90
Sort first. In the loop-based approach, skip equal values at the same recursion depth.
~~~csharp
public IList<IList<int>> SubsetsWithDup(int[] nums)
{
    Array.Sort(nums);
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start)
    {
        answer.Add(new List<int>(path));

        for (int i = start; i < nums.Length; i++)
        {
            if (i > start && nums[i] == nums[i - 1])
                continue;

            path.Add(nums[i]);
            Dfs(i + 1);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(0);
    return answer;
}
~~~

## 5. Subsequences
A subsequence preserves relative order but may skip elements. A subset does not require order. For an array, the chosen indices are increasing.

## 6. Non-decreasing subsequences — LC 491
At each depth, use a local HashSet<int> to avoid exploring the same value twice from that position. Only append a value >= the last chosen value.

## 7. Common mistakes
- Save a copy of path, not the mutable path object itself.
- Undo every Add / character assignment after recursion.
- For duplicate inputs, sort and skip duplicates at the correct depth.
- Do not skip equal values globally; duplicates may be used at different positions when allowed.
- Know whether the empty subset is part of the expected output.

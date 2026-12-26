# 04 — Subsets and Subsequences

## 1. Subset vs subsequence

- **Subset:** choose or skip each input element. The original order is not the defining property.
- **Subsequence:** preserve the relative order of selected positions, but elements may be skipped.
- **Subarray:** contiguous segment of the original array.

For n distinct elements, there are 2^n subsets and 2^n subsequences when positions are treated as distinct choices.

## 2. Pick / not-pick pattern

At each index, there are exactly two decisions:
1. Do not select the current element.
2. Select the current element.

~~~csharp
void Dfs(int index)
{
    if (index == nums.Length)
    {
        answer.Add(new List<int>(path));
        return;
    }

    Dfs(index + 1); // Not pick.

    path.Add(nums[index]);
    Dfs(index + 1); // Pick.
    path.RemoveAt(path.Count - 1);
}
~~~

The path represents the elements selected so far. The index represents the next undecided position.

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

Example for nums = [1, 2]:

- Skip 1, skip 2 → []
- Skip 1, pick 2 → [2]
- Pick 1, skip 2 → [1]
- Pick 1, pick 2 → [1, 2]

The order of generated output depends on whether the not-pick or pick branch is explored first.

## 4. Loop-based subset template

Instead of explicitly writing pick and not-pick, save the current path at every node and try every next candidate.

~~~csharp
void Dfs(int start)
{
    answer.Add(new List<int>(path));

    for (int i = start; i < nums.Length; i++)
    {
        path.Add(nums[i]);
        Dfs(i + 1);
        path.RemoveAt(path.Count - 1);
    }
}
~~~

This is useful when a subset is naturally built by extending a chosen prefix.

## 5. Subsets with duplicates — LC 90

Input: [1, 2, 2]. The output must not contain duplicate subsets.

Steps:
1. Sort the input.
2. At one recursion depth, skip an equal value if the previous equal value was already considered at that same depth.
3. Do not skip equal values at every depth; choosing both copies can be valid.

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

The condition i > start is essential: it skips duplicates among siblings, not across different levels.

## 6. Subsequences

A subsequence preserves the relative order of the selected elements. The chosen indices must be increasing.

For [3, 1, 2], [3, 2] is not a subsequence because the selected order would be changed. [3, 1] and [1, 2] are subsequences.

## 7. Non-decreasing subsequences — LC 491

Every answer must have at least two elements and each next element must be greater than or equal to the previous one.

A local HashSet prevents selecting the same value twice from the same recursion depth. It must be recreated at each DFS call because duplicate choices at a deeper depth can be valid.

~~~csharp
public IList<IList<int>> FindSubsequences(int[] nums)
{
    var answer = new List<IList<int>>();
    var path = new List<int>();

    void Dfs(int start)
    {
        if (path.Count >= 2)
            answer.Add(new List<int>(path));

        var usedAtThisDepth = new HashSet<int>();

        for (int i = start; i < nums.Length; i++)
        {
            if (path.Count > 0 && nums[i] < path[path.Count - 1])
                continue;

            if (!usedAtThisDepth.Add(nums[i]))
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

## 8. How to recognize subset problems

Look for phrases:
- Every element can be selected or skipped.
- Return all subsets.
- Return all subsequences.
- Count ways to choose elements.
- Find a subset satisfying a condition.

The state is often the next index plus the current path or current accumulated value.

## 9. Complexity

- There are 2^n possible pick/skip decisions.
- Search states are O(2^n).
- Maximum path and recursion depth are O(n).
- Copying every result can require O(n × 2^n) time and output space.

For duplicate inputs, fewer unique outputs may be produced, but the worst-case search remains exponential.

## 10. Common mistakes

- Storing path itself instead of a copy.
- Forgetting RemoveAt after recursion.
- Sorting when original order must be preserved for a subsequence problem.
- Skipping duplicates globally rather than at the same depth.
- Forgetting that the empty subset may be required.
- Adding only at the leaf when the loop-based subset pattern should save every prefix.

## 11. Practice ladder

1. Generate all subsets of distinct values.
2. Generate all subsequences of a string.
3. Generate subsets with duplicates.
4. Count subsets with a target sum.
5. Find non-decreasing subsequences.
6. Find subsets with a fixed size.
7. Explain why the number of subsets is 2^n.

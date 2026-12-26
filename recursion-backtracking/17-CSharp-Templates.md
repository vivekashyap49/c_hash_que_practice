# 17 — Reusable C# Recursion & Backtracking Templates

## 1. Pick / not-pick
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

## 2. Loop + start index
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

## 3. Permutation + used array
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

## 4. Unique permutations
~~~csharp
Array.Sort(nums);

if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1])
    continue;
~~~

## 5. Combination Sum
~~~csharp
void Dfs(int start, int remaining)
{
    if (remaining == 0)
    {
        answer.Add(new List<int>(path));
        return;
    }

    for (int i = start; i < nums.Length; i++)
    {
        if (nums[i] > remaining) break;

        path.Add(nums[i]);
        Dfs(i, remaining - nums[i]); // reuse allowed
        path.RemoveAt(path.Count - 1);
    }
}
~~~

## 6. Grid mark / restore
~~~csharp
char saved = board[row][col];
board[row][col] = '#';

bool found = ExploreNeighbors();

board[row][col] = saved;
return found;
~~~

## 7. StringBuilder backtracking
~~~csharp
path.Append(ch);
Dfs(nextIndex);
path.Length--;
~~~

## 8. General safety
- Do not use a mutable path directly as an output element.
- Restore board cells and used flags on every return path.
- If early return is possible, restore state before returning.
- Check integer overflow.
- Match the exact judge method signature.


## 9. Frequency-based choose / skip

~~~csharp
int Dfs(int index)
{
    if (index == items.Length)
        return 0;

    int best = Dfs(index + 1); // Skip current item.

    if (CanTake(items[index], available))
    {
        Apply(items[index], available);
        best = Math.Max(best, Score(items[index]) + Dfs(index + 1));
        Undo(items[index], available);
    }

    return best;
}
~~~

## 10. Bijective pattern mapping

~~~csharp
var mapping = new Dictionary<char, string>();
var used = new HashSet<string>();

// When assigning a new mapping:
// mapping[ch] = candidate;
// used.Add(candidate);
// Recurse;
// mapping.Remove(ch);
// used.Remove(candidate);
~~~

## 11. Bitmask assignment DP

~~~csharp
int[] dp = new int[1 << people];
dp[0] = 1;

// A bit set in mask means that person/item is already assigned.
// For each resource, build next from dp so one resource is not reused.
int[] next = (int[])dp.Clone();
~~~

## 12. Prefix dictionary

~~~csharp
var prefixes = new Dictionary<string, List<string>>();
// Add each word under every prefix, including the empty prefix.
// During DFS, build the required prefix and inspect only its candidates.
~~~

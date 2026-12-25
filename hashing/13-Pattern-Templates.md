# 13 — Reusable Hashing Pattern Templates (C#)

## 1. HashSet membership
~~~csharp
var seen = new HashSet<int>();
foreach (int x in nums)
{
    if (seen.Contains(x))
    {
        // Already seen.
    }
    seen.Add(x);
}
~~~

## 2. Duplicate detection using Add
~~~csharp
var seen = new HashSet<int>();
foreach (int x in nums)
    if (!seen.Add(x)) return true;
~~~

## 3. Frequency dictionary
~~~csharp
var frequency = new Dictionary<int, int>();
foreach (int x in nums)
    frequency[x] = frequency.TryGetValue(x, out int count) ? count + 1 : 1;
~~~

## 4. Value -> index map
~~~csharp
var indexByValue = new Dictionary<int, int>();
for (int i = 0; i < nums.Length; i++)
{
    int needed = target - nums[i];
    if (indexByValue.TryGetValue(needed, out int j))
        return new int[] { j, i };
    indexByValue[nums[i]] = i;
}
~~~

## 5. Count subarrays with sum K
~~~csharp
var frequency = new Dictionary<long, int> { [0] = 1 };
long prefix = 0;
int answer = 0;
foreach (int x in nums)
{
    prefix += x;
    if (frequency.TryGetValue(prefix - k, out int count))
        answer += count;
    frequency[prefix] = frequency.TryGetValue(prefix, out int old) ? old + 1 : 1;
}
~~~

## 6. Longest subarray with sum K
~~~csharp
var firstIndex = new Dictionary<long, int> { [0] = -1 };
long prefix = 0;
int best = 0;
for (int i = 0; i < nums.Length; i++)
{
    prefix += nums[i];
    if (firstIndex.TryGetValue(prefix - k, out int start))
        best = Math.Max(best, i - start);
    if (!firstIndex.ContainsKey(prefix))
        firstIndex[prefix] = i;
}
~~~

## 7. Prefix remainder frequency
~~~csharp
var frequency = new Dictionary<long, int> { [0] = 1 };
long prefix = 0;
int answer = 0;
foreach (int x in nums)
{
    prefix += x;
    long remainder = ((prefix % k) + k) % k;
    if (frequency.TryGetValue(remainder, out int count)) answer += count;
    frequency[remainder] = frequency.TryGetValue(remainder, out int old) ? old + 1 : 1;
}
~~~
Assumes k > 0.

## 8. Two-way mapping
~~~csharp
var forward = new Dictionary<char, char>();
var reverse = new Dictionary<char, char>();
for (int i = 0; i < s.Length; i++)
{
    if (forward.TryGetValue(s[i], out char a) && a != t[i]) return false;
    if (reverse.TryGetValue(t[i], out char b) && b != s[i]) return false;
    forward[s[i]] = t[i];
    reverse[t[i]] = s[i];
}
~~~

## 9. Longest consecutive sequence
~~~csharp
var set = new HashSet<int>(nums);
int best = 0;
foreach (int x in set)
{
    if (x != int.MinValue && set.Contains(x - 1)) continue;
    long current = x;
    while (current < int.MaxValue && set.Contains((int)(current + 1)))
        current++;
    best = Math.Max(best, (int)(current - x + 1));
}
~~~

## 10. Remember
Templates are not substitutes for understanding. State what the dictionary stores, what each lookup means, and why the update order is correct.

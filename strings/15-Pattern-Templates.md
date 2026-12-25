# 15 — Reusable C# String Pattern Templates

## 1. Frequency array — lowercase a-z
~~~csharp
int[] count = new int[26];
foreach (char c in s) count[c - 'a']++;
~~~

## 2. Dictionary frequency
~~~csharp
var count = new Dictionary<char, int>();
foreach (char c in s)
{
    if (!count.ContainsKey(c)) count[c] = 0;
    count[c]++;
}
~~~

## 3. Two pointers
~~~csharp
int left = 0, right = s.Length - 1;
while (left < right)
{
    // Compare/process s[left] and s[right].
    left++;
    right--;
}
~~~

## 4. Last-seen sliding window
~~~csharp
var last = new Dictionary<char, int>();
int left = 0, best = 0;
for (int right = 0; right < s.Length; right++)
{
    char c = s[right];
    if (last.TryGetValue(c, out int previous) && previous >= left)
        left = previous + 1;
    last[c] = right;
    best = Math.Max(best, right - left + 1);
}
~~~

## 5. Fixed window
~~~csharp
int left = 0;
for (int right = 0; right < s.Length; right++)
{
    // Add s[right].
    if (right - left + 1 > windowSize)
    {
        // Remove s[left].
        left++;
    }
    if (right - left + 1 == windowSize)
    {
        // Evaluate the window.
    }
}
~~~

## 6. Expand around center
~~~csharp
int Expand(string s, int left, int right)
{
    while (left >= 0 && right < s.Length && s[left] == s[right])
    {
        left--;
        right++;
    }
    return right - left - 1;
}
~~~

## 7. Build LPS for KMP
~~~csharp
int[] BuildLps(string p)
{
    int[] lps = new int[p.Length];
    int length = 0, i = 1;
    while (i < p.Length)
    {
        if (p[i] == p[length]) lps[i++] = ++length;
        else if (length > 0) length = lps[length - 1];
        else lps[i++] = 0;
    }
    return lps;
}
~~~

## 8. Stack using StringBuilder
~~~csharp
var stack = new StringBuilder();
foreach (char c in s)
{
    if (stack.Length > 0 && stack[stack.Length - 1] == c)
        stack.Length--;
    else
        stack.Append(c);
}
string answer = stack.ToString();
~~~

## 9. Backtracking template
~~~csharp
var answer = new List<IList<string>>();
var path = new List<string>();

void Backtrack(int start)
{
    if (start == s.Length)
    {
        answer.Add(new List<string>(path));
        return;
    }

    for (int end = start; end < s.Length; end++)
    {
        if (!IsValid(start, end)) continue;
        path.Add(s.Substring(start, end - start + 1));
        Backtrack(end + 1);
        path.RemoveAt(path.Count - 1);
    }
}
~~~

A template is a starting point. Define the invariant and problem-specific validity condition before using it.

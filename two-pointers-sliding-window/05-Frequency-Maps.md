# 05 — Frequency Maps and Character Windows

## 1. When is a frequency window useful?
Use it when the condition depends on how many times characters or values appear:
- Anagram or permutation matching.
- At most K distinct values.
- Longest substring with a character replacement budget.
- Minimum window containing all required characters.

## 2. Dictionary pattern
~~~csharp
var frequency = new Dictionary<char, int>();

void Add(char c)
{
    frequency[c] = frequency.TryGetValue(c, out int count)
        ? count + 1
        : 1;
}

void Remove(char c)
{
    frequency[c]--;
    if (frequency[c] == 0)
        frequency.Remove(c);
}
~~~
For a small fixed alphabet such as lowercase English letters, an int[26] array is usually simpler and faster.

## 3. Permutation in String — #567
A permutation has the same character frequencies. Keep a window of p.Length and compare its frequency array with the target frequency array.

~~~csharp
public bool CheckInclusion(string p, string s)
{
    if (p.Length > s.Length) return false;

    int[] need = new int[26];
    int[] window = new int[26];

    foreach (char c in p) need[c - 'a']++;

    for (int i = 0; i < s.Length; i++)
    {
        window[s[i] - 'a']++;

        if (i >= p.Length)
            window[s[i - p.Length] - 'a']--;

        if (i >= p.Length - 1 && need.SequenceEqual(window))
            return true;
    }
    return false;
}
~~~
Add `using System.Linq;` for SequenceEqual. This comparison costs O(26) per window, which is constant for lowercase English letters.

## 4. At most K distinct
Maintain counts in a Dictionary. Expand right; while distinct count exceeds K, remove from left. The current window is valid.

## 5. Longest Repeating Character Replacement — #424
Maintain the count of each uppercase letter and the highest frequency observed in the current window.

A window is valid when:
`windowLength - maxFrequency <= k`

~~~csharp
public int CharacterReplacement(string s, int k)
{
    int[] count = new int[26];
    int left = 0, maxFrequency = 0, best = 0;

    for (int right = 0; right < s.Length; right++)
    {
        int index = s[right] - 'A';
        count[index]++;
        maxFrequency = Math.Max(maxFrequency, count[index]);

        while (right - left + 1 - maxFrequency > k)
        {
            count[s[left] - 'A']--;
            left++;
        }

        best = Math.Max(best, right - left + 1);
    }
    return best;
}
~~~
The maximum frequency is intentionally allowed to be stale (not recomputed after shrinking). This is a standard optimization for this problem; it still gives the correct maximum length.

## 6. Minimum Window Substring — #76
Track the number of required characters still missing. Expand right to satisfy the requirement; then shrink left while the window remains valid. See the full implementation in [P2 solutions](17-P2-Solutions.md).

## 7. Distinct count vs total count
A Dictionary's Count is the number of keys (distinct values), not the total number of elements in the window. Track both only when the problem requires both.

## 8. Case and character set
Before using c - 'a' or c - 'A', verify the input alphabet. For Unicode or unrestricted characters, use Dictionary<char,int> or another suitable representation.

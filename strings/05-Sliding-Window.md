# 05 — Sliding Window for Strings

A sliding window maintains a contiguous range [left, right]. It is useful for substring problems.

## 1. Fixed-size window
For a fixed window length k:
1. Add the new right character.
2. Remove the character that leaves the window.
3. Evaluate when the window length is k.

Use this for permutation checks and anagram windows.

## 2. Variable-size template
~~~csharp
int left = 0;
for (int right = 0; right < s.Length; right++)
{
    // Add s[right] to the window.

    while (/* window is invalid */)
    {
        // Remove s[left] from the window.
        left++;
    }

    // Update the best answer.
}
~~~

## 3. Longest Substring Without Repeating Characters — #3
Store each character's last-seen index. If the previous occurrence is inside the current window, move left past it. O(n) expected time.

## 4. Permutation in String — #567
Maintain a fixed-size window of pattern.Length and compare character frequencies. Standard int[26] solutions assume lowercase a-z.

## 5. Find All Anagrams — #438
Use the same frequency-window technique, but collect every starting index of a matching window.

## 6. Longest Repeating Character Replacement — #424
For uppercase English letters, maintain frequency and maximum frequency in the window. A window is valid when:
windowLength - maxFrequency <= k

## 7. Minimum Window Substring — #76
Maintain required frequencies and the number of distinct required characters currently satisfied. Expand right until valid, then shrink left while it remains valid and record the shortest window.

## 8. Count Substrings Containing All Three Characters — #1358
For a string containing only a, b and c, store each character's last-seen index. For every right index, valid starting positions are 0 through the minimum of those three last-seen indices.

## 9. Window checklist
- Is the substring contiguous?
- Fixed or variable length?
- What makes the window valid?
- What structure tracks the window?
- When can left move safely?
- Return longest, shortest, count or all indices?

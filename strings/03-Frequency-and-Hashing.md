# 03 — Frequency Counting and Hashing

Frequency counting is one of the highest-return string patterns.

## 1. Lowercase English frequency array
~~~csharp
int[] count = new int[26];
foreach (char c in s)
    count[c - 'a']++;
~~~
Time O(n), extra space O(1). Valid only when every character is between a and z.

## 2. Dictionary frequency
~~~csharp
var count = new Dictionary<char, int>();
foreach (char c in s)
{
    if (!count.ContainsKey(c)) count[c] = 0;
    count[c]++;
}
~~~
Use Dictionary<char,int> when the alphabet is not fixed to a-z.

## 3. Valid Anagram — #242
Two strings are anagrams if they have identical character frequencies. Check length, count the first string, decrement for the second, and reject a negative count.

## 4. First Unique Character — #387
Count all characters, then scan the original string again and return the first index with count one.

## 5. Ransom Note — #383
Count the magazine characters, then consume one count for every character needed by the ransom note.

## 6. Isomorphic Strings — #205
Use two maps:
- source character -> target character
- target character -> source character

One direction alone does not guarantee a one-to-one mapping.

## 7. Group Anagrams — #49
Sort each word's characters and use the sorted string as the dictionary key. For n words of length k, this takes O(n*k log k).

Alternative: use a 26-frequency signature for lowercase English letters.

## 8. Word Pattern — #290
Map pattern characters to words and words back to pattern characters. Use both directions to enforce a bijection.

## 9. Before choosing a frequency structure
- Is input restricted to lowercase English letters?
- Are uppercase and lowercase equivalent?
- Are spaces and punctuation included?
- Can characters be Unicode?
- Do you need counts, indices, or only membership?
- Does output order matter?

## 10. Complexity
- Fixed alphabet array: O(n) time, O(1) space.
- Dictionary/HashSet: O(n) expected time, O(k) space.
- Sorting a word of length k: O(k log k).

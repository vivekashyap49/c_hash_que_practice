# 03 — Frequency Counting and Anagrams

## 1. Fixed alphabet frequency array
When input is guaranteed to contain only lowercase English letters:
~~~csharp
int[] count = new int[26];
foreach (char c in s)
    count[c - 'a']++;
~~~
This takes O(n) time and O(1) extra space. It is not valid for arbitrary Unicode characters or unrestricted input.

## 2. Dictionary frequency
~~~csharp
var count = new Dictionary<char, int>();
foreach (char c in s)
{
    if (!count.ContainsKey(c)) count[c] = 0;
    count[c]++;
}
~~~
Use a dictionary when the character set is not fixed or when the key is not a character.

## 3. Valid Anagram — #242
Two strings are anagrams when they contain the same characters with the same frequencies. Check lengths, count one string, then consume counts using the other.

## 4. Group Anagrams — #49
A sorted-character string can be used as a canonical key:
~~~csharp
char[] letters = word.ToCharArray();
Array.Sort(letters);
string key = new string(letters);
~~~
All anagrams produce the same key. For a word of length k, sorting costs O(k log k).

Alternative: use a 26-count signature when lowercase a-z is guaranteed.

## 5. Majority Element — #169
A frequency dictionary can count every value and return the one whose count exceeds n/2. The Boyer-Moore voting algorithm uses O(1) extra space and is a useful alternative.

## 6. Unique Number of Occurrences — #1207
First count each number. Then insert all frequencies into a HashSet. If a frequency is already present, two distinct values have the same occurrence count.

## 7. Top K Frequent Elements — #347
Count frequencies, then use a max-heap or frequency buckets. Bucket sorting can achieve O(n) time because a frequency cannot exceed n.

## 8. Character or number frequency questions
Ask:
- Is the input alphabet restricted?
- Are uppercase and lowercase different?
- Are duplicates relevant?
- Do I need the count, first index, last index or only membership?
- Does the output need to preserve order?

## 9. Frequency checklist
1. Build the frequency structure.
2. Update counts correctly.
3. Check whether a missing key means zero or an error.
4. Decide whether to remove keys when their count becomes zero.
5. Verify duplicates and empty input.

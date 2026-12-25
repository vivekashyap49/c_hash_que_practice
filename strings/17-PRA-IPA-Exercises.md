# 17 — Beginner String Exercises for PRA / IPA / HackerRank

Write each method in C# before reading the solution.

## 1. Count characters
Input: "hello" -> 5
~~~csharp
public int CountCharacters(string s) => s.Length;
~~~

## 2. Count vowels
Input: "education" -> 5
~~~csharp
public int CountVowels(string s)
{
    int count = 0;
    foreach (char c in s)
    {
        char x = char.ToLowerInvariant(c);
        if (x == 'a' || x == 'e' || x == 'i' || x == 'o' || x == 'u')
            count++;
    }
    return count;
}
~~~

## 3. Reverse a string
Input: "hello" -> "olleh"
~~~csharp
public string ReverseText(string s)
{
    char[] chars = s.ToCharArray();
    Array.Reverse(chars);
    return new string(chars);
}
~~~

## 4. Count a given character
Input: s="banana", target='a' -> 3
~~~csharp
public int CountCharacter(string s, char target)
{
    int count = 0;
    foreach (char c in s)
        if (c == target) count++;
    return count;
}
~~~

## 5. Check palindrome
Input: "level" -> true
~~~csharp
public bool IsPalindrome(string s)
{
    int left = 0, right = s.Length - 1;
    while (left < right)
        if (s[left++] != s[right--]) return false;
    return true;
}
~~~

## 6. Remove whitespace
Input: "hello world" -> "helloworld"
~~~csharp
public string RemoveSpaces(string s)
{
    var sb = new StringBuilder();
    foreach (char c in s)
        if (!char.IsWhiteSpace(c)) sb.Append(c);
    return sb.ToString();
}
~~~

## 7. Toggle case
Input: "HeLLo" -> "hEllO"
~~~csharp
public string ToggleCase(string s)
{
    var sb = new StringBuilder();
    foreach (char c in s)
    {
        if (char.IsUpper(c)) sb.Append(char.ToLowerInvariant(c));
        else if (char.IsLower(c)) sb.Append(char.ToUpperInvariant(c));
        else sb.Append(c);
    }
    return sb.ToString();
}
~~~

## 8. First non-repeating character
Input: "swiss" -> 'w'
~~~csharp
public char? FirstNonRepeating(string s)
{
    var count = new Dictionary<char, int>();
    foreach (char c in s)
    {
        if (!count.ContainsKey(c)) count[c] = 0;
        count[c]++;
    }
    foreach (char c in s)
        if (count[c] == 1) return c;
    return null;
}
~~~

## 9. Check anagram
Input: "listen", "silent" -> true
~~~csharp
public bool AreAnagrams(string a, string b)
{
    if (a.Length != b.Length) return false;
    var count = new Dictionary<char, int>();
    foreach (char c in a)
    {
        if (!count.ContainsKey(c)) count[c] = 0;
        count[c]++;
    }
    foreach (char c in b)
    {
        if (!count.ContainsKey(c)) return false;
        count[c]--;
        if (count[c] < 0) return false;
    }
    return true;
}
~~~

## 10. Remove duplicate characters, preserving first occurrence
Input: "programming" -> "progamin"
~~~csharp
public string RemoveDuplicateCharacters(string s)
{
    var seen = new HashSet<char>();
    var sb = new StringBuilder();
    foreach (char c in s)
        if (seen.Add(c)) sb.Append(c);
    return sb.ToString();
}
~~~

## 11. Reverse word order
Input: "I love CSharp" -> "CSharp love I"
~~~csharp
public string ReverseWordOrder(string s)
{
    string[] words = s.Split(' ', StringSplitOptions.RemoveEmptyEntries);
    Array.Reverse(words);
    return string.Join(" ", words);
}
~~~

## 12. Character frequency
Input: "aabbc" -> a:2, b:2, c:1
~~~csharp
public Dictionary<char, int> CharacterFrequency(string s)
{
    var count = new Dictionary<char, int>();
    foreach (char c in s)
    {
        if (!count.ContainsKey(c)) count[c] = 0;
        count[c]++;
    }
    return count;
}
~~~

## Practice without looking
1. Find the largest word in a sentence.
2. Count words in a sentence.
3. Replace spaces with hyphens.
4. Check whether one string is a rotation of another.
5. Find the most frequent character.
6. Print every prefix and suffix.
7. Find the longest common prefix in an array.
8. Remove adjacent duplicate characters.
9. Find the first occurrence of a pattern without IndexOf.
10. Find the longest word in a sentence.

## Self-check
Can you explain immutability? Can you choose between char array, StringBuilder, Dictionary and Stack? Can you write loops without index errors? Can you explain complexity? Can you solve all 12 exercises without copying?

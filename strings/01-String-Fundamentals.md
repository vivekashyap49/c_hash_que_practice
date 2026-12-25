# 01 — String Fundamentals in C#

## 1. What is a string?
In C#, string is an alias for System.String. It is a reference type and is immutable: after creation, its contents cannot be changed.

~~~csharp
string s = "hello";
s.ToUpper();          // returns "HELLO"; s remains "hello"
s = s.ToUpper();      // s now refers to "HELLO"
~~~

Operations such as Replace, ToUpper and Substring return a new string.

## 2. Length and indexing
- Length is a property: s.Length.
- Indexing starts at zero.
- Last index is s.Length - 1.
- Never access s[0] before checking that the string is non-empty.

~~~csharp
string s = "hello";
Console.WriteLine(s.Length); // 5
Console.WriteLine(s[0]);     // h
Console.WriteLine(s[s.Length - 1]); // o
~~~

## 3. Traversal
~~~csharp
for (int i = 0; i < s.Length; i++)
    Console.WriteLine(s[i]);

foreach (char c in s)
    Console.WriteLine(c);
~~~
Use for when the index is needed and foreach when only the character is needed.

## 4. String comparison
For exact algorithmic comparisons, prefer ordinal comparison.

~~~csharp
bool same = string.Equals(a, b, StringComparison.Ordinal);
bool ignoreCase = string.Equals(a, b, StringComparison.OrdinalIgnoreCase);
~~~

The == operator is case-sensitive. It does not ignore case automatically.

## 5. Character helpers
~~~csharp
char.IsLetter('A');
char.IsDigit('7');
char.IsLetterOrDigit('x');
char.IsWhiteSpace(' ');
char.ToLowerInvariant('A');
char.ToUpperInvariant('a');
~~~

## 6. StringBuilder
Repeated concatenation in a loop may create many intermediate strings.

~~~csharp
var sb = new StringBuilder();
foreach (char c in s)
    sb.Append(c);

string answer = sb.ToString();
~~~

Useful methods: Append, AppendLine, Insert, Remove, Replace, Clear and ToString. StringBuilder is mutable and is useful when building long output.

## 7. Split and Join
~~~csharp
string[] words = "one two three".Split(
    ' ',
    StringSplitOptions.RemoveEmptyEntries
);
string result = string.Join(" ", words);
~~~
RemoveEmptyEntries is useful when multiple spaces are possible.

## 8. Null and empty
~~~csharp
string s = null;
bool a = s == null;
bool b = string.IsNullOrEmpty(s);
bool c = string.IsNullOrWhiteSpace(s);
~~~
Null, empty and whitespace-only strings are different cases.

## 9. Unicode caution
A C# char is a UTF-16 code unit, not always a complete human-perceived character. Some Unicode symbols use surrogate pairs or multiple code points. For full Unicode processing, consider System.Text.Rune or System.Globalization.StringInfo. A 26-element array is appropriate only when input is guaranteed to be lowercase English letters.

## 10. Must remember
1. String is immutable; StringBuilder is mutable.
2. Length is a property, not a method.
3. Substring(start, length) uses a length as its second argument.
4. Indexing is zero-based.
5. Use ordinal comparison for exact algorithmic matching.
6. Check empty input before indexing.

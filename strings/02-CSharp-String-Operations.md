# 02 — C# String Operations

## Common methods
~~~csharp
string s = "  hello world  ";

s.Length;
s.Trim();
s.TrimStart();
s.TrimEnd();
s.ToUpperInvariant();
s.ToLowerInvariant();
s.Contains("hello");
s.StartsWith("he", StringComparison.Ordinal);
s.EndsWith("ld", StringComparison.Ordinal);
s.IndexOf("world", StringComparison.Ordinal);
s.LastIndexOf('l');
s.Replace("world", "CSharp");
s.Substring(2, 5);
s.ToCharArray();
~~~
Most string operations return a new string; they do not mutate the original.

## Convert string to number
~~~csharp
int x = int.Parse("123");
bool success = int.TryParse("123", out int value);
string text = 456.ToString();
~~~
Use TryParse when invalid input is possible. Parse throws an exception for invalid input.

## Reverse a string
~~~csharp
public string ReverseText(string s)
{
    char[] chars = s.ToCharArray();
    Array.Reverse(chars);
    return new string(chars);
}
~~~

## Sort characters
~~~csharp
char[] chars = s.ToCharArray();
Array.Sort(chars);
string key = new string(chars);
~~~
This is a simple canonical key for anagrams.

## StringBuilder operations
~~~csharp
var sb = new StringBuilder();
sb.Append("Hello");
sb.Append(' ');
sb.AppendLine("World");
sb.Insert(0, "C# ");
sb.Replace("World", "DSA");
sb.Remove(0, 3);
string answer = sb.ToString();
~~~

## Dictionary and HashSet
~~~csharp
var frequency = new Dictionary<char, int>();
var seen = new HashSet<string>(StringComparer.Ordinal);

seen.Add("hello");
bool exists = seen.Contains("hello");
~~~
For case-insensitive string keys, use StringComparer.OrdinalIgnoreCase.

## Common mistakes
- Calling Length() instead of Length.
- Assuming Substring(start, end); the second argument is length.
- Trying to assign to s[i]; strings are immutable.
- Using Split without considering repeated spaces.
- Repeated string concatenation in a large loop.
- Using Parse when TryParse is needed.

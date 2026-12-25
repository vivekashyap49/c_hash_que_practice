# 11 — P1 String DSA Solutions (C#)

## 26. Roman to Integer — #13 | O(n)
~~~csharp
public int RomanToInt(string s)
{
    var value = new Dictionary<char, int>
    {
        ['I'] = 1, ['V'] = 5, ['X'] = 10, ['L'] = 50,
        ['C'] = 100, ['D'] = 500, ['M'] = 1000
    };

    int answer = 0;
    for (int i = 0; i < s.Length; i++)
    {
        int current = value[s[i]];
        if (i + 1 < s.Length && current < value[s[i + 1]])
            answer -= current;
        else
            answer += current;
    }
    return answer;
}
~~~

## 27. Integer to Roman — #12
~~~csharp
public string IntToRoman(int num)
{
    int[] values = { 1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1 };
    string[] symbols =
    {
        "M", "CM", "D", "CD", "C", "XC", "L",
        "XL", "X", "IX", "V", "IV", "I"
    };

    var sb = new StringBuilder();
    for (int i = 0; i < values.Length; i++)
        while (num >= values[i])
        {
            sb.Append(symbols[i]);
            num -= values[i];
        }
    return sb.ToString();
}
~~~

## 28. Compare Version Numbers — #165
~~~csharp
public int CompareVersion(string version1, string version2)
{
    int i = 0, j = 0;
    while (i < version1.Length || j < version2.Length)
    {
        long a = 0, b = 0;
        while (i < version1.Length && version1[i] != '.')
            a = a * 10 + version1[i++] - '0';
        while (j < version2.Length && version2[j] != '.')
            b = b * 10 + version2[j++] - '0';

        if (a < b) return -1;
        if (a > b) return 1;
        if (i < version1.Length) i++;
        if (j < version2.Length) j++;
    }
    return 0;
}
~~~
Use a digit-string comparison instead if version sections may exceed long.

## 29. Multiply Strings — #43 | O(m*n)
~~~csharp
public string Multiply(string num1, string num2)
{
    if (num1 == "0" || num2 == "0") return "0";
    int m = num1.Length, n = num2.Length;
    int[] result = new int[m + n];

    for (int i = m - 1; i >= 0; i--)
        for (int j = n - 1; j >= 0; j--)
        {
            int product = (num1[i] - '0') * (num2[j] - '0');
            int sum = product + result[i + j + 1];
            result[i + j + 1] = sum % 10;
            result[i + j] += sum / 10;
        }

    var sb = new StringBuilder();
    int k = 0;
    while (k < result.Length && result[k] == 0) k++;
    for (; k < result.Length; k++) sb.Append(result[k]);
    return sb.Length == 0 ? "0" : sb.ToString();
}
~~~

## 30. Zigzag Conversion — #6 | O(n)
~~~csharp
public string Convert(string s, int numRows)
{
    if (numRows == 1 || numRows >= s.Length) return s;
    var rows = new StringBuilder[numRows];
    for (int i = 0; i < numRows; i++) rows[i] = new StringBuilder();

    int row = 0, direction = 1;
    foreach (char c in s)
    {
        rows[row].Append(c);
        if (row == 0) direction = 1;
        else if (row == numRows - 1) direction = -1;
        row += direction;
    }

    var answer = new StringBuilder();
    foreach (StringBuilder part in rows) answer.Append(part);
    return answer.ToString();
}
~~~

## 31. Repeated Substring Pattern — #459 | O(n)
~~~csharp
public bool RepeatedSubstringPattern(string s)
{
    string doubled = s + s;
    return doubled.IndexOf(s, 1, StringComparison.Ordinal) < doubled.Length - 1;
}
~~~

## 32. Longest Happy Prefix — #1392 | O(n)
~~~csharp
public string LongestPrefix(string s)
{
    int[] lps = new int[s.Length];
    for (int i = 1, len = 0; i < s.Length;)
    {
        if (s[i] == s[len]) lps[i++] = ++len;
        else if (len > 0) len = lps[len - 1];
        else lps[i++] = 0;
    }
    int length = s.Length == 0 ? 0 : lps[s.Length - 1];
    return s.Substring(0, length);
}
~~~

## 33. Remove Adjacent Duplicates II — #1209 | O(n)
~~~csharp
public string RemoveDuplicates(string s, int k)
{
    var stack = new List<(char ch, int count)>();
    foreach (char c in s)
    {
        if (stack.Count > 0 && stack[stack.Count - 1].ch == c)
        {
            var top = stack[stack.Count - 1];
            top.count++;
            stack[stack.Count - 1] = top;
            if (top.count == k) stack.RemoveAt(stack.Count - 1);
        }
        else stack.Add((c, 1));
    }

    var sb = new StringBuilder();
    foreach (var item in stack) sb.Append(item.ch, item.count);
    return sb.ToString();
}
~~~

## 34. Minimum Remove to Make Valid Parentheses — #1249 | O(n)
~~~csharp
public string MinRemoveToMakeValid(string s)
{
    char[] chars = s.ToCharArray();
    var stack = new Stack<int>();

    for (int i = 0; i < chars.Length; i++)
    {
        if (chars[i] == '(') stack.Push(i);
        else if (chars[i] == ')')
        {
            if (stack.Count > 0) stack.Pop();
            else chars[i] = '\0';
        }
    }
    while (stack.Count > 0) chars[stack.Pop()] = '\0';

    var sb = new StringBuilder();
    foreach (char c in chars)
        if (c != '\0') sb.Append(c);
    return sb.ToString();
}
~~~

## 35. Custom Sort String — #791 | O(n+m)
Assumption: lowercase a-z.
~~~csharp
public string CustomSortString(string order, string s)
{
    int[] count = new int[26];
    foreach (char c in s) count[c - 'a']++;

    var sb = new StringBuilder();
    foreach (char c in order)
        while (count[c - 'a'] > 0)
        {
            sb.Append(c);
            count[c - 'a']--;
        }

    for (int i = 0; i < 26; i++)
        while (count[i] > 0)
        {
            sb.Append((char)('a' + i));
            count[i]--;
        }
    return sb.ToString();
}
~~~

## 36. Determine if Two Strings Are Close — #1657 | O(n)
~~~csharp
public bool CloseStrings(string word1, string word2)
{
    if (word1.Length != word2.Length) return false;
    int[] a = new int[26], b = new int[26];
    foreach (char c in word1) a[c - 'a']++;
    foreach (char c in word2) b[c - 'a']++;

    for (int i = 0; i < 26; i++)
        if ((a[i] == 0) != (b[i] == 0)) return false;

    Array.Sort(a);
    Array.Sort(b);
    for (int i = 0; i < 26; i++)
        if (a[i] != b[i]) return false;
    return true;
}
~~~

## 37. Expressive Words — #809
~~~csharp
public int ExpressiveWords(string s, string[] words)
{
    bool Stretchy(string word)
    {
        int i = 0, j = 0;
        while (i < s.Length && j < word.Length)
        {
            if (s[i] != word[j]) return false;
            int a = i, b = j;
            while (i < s.Length && s[i] == s[a]) i++;
            while (j < word.Length && word[j] == word[b]) j++;

            int lenS = i - a, lenW = j - b;
            if (lenS < lenW || (lenS != lenW && lenS < 3)) return false;
        }
        return i == s.Length && j == word.Length;
    }

    int answer = 0;
    foreach (string word in words)
        if (Stretchy(word)) answer++;
    return answer;
}
~~~

## 38. Count and Say — #38
~~~csharp
public string CountAndSay(int n)
{
    string current = "1";
    for (int step = 2; step <= n; step++)
    {
        var next = new StringBuilder();
        int i = 0;
        while (i < current.Length)
        {
            int j = i;
            while (j < current.Length && current[j] == current[i]) j++;
            next.Append(j - i);
            next.Append(current[i]);
            i = j;
        }
        current = next.ToString();
    }
    return current;
}
~~~

## 39. Number of Matching Subsequences — #792
~~~csharp
public int NumMatchingSubseq(string s, string[] words)
{
    var waiting = new Dictionary<char, Queue<(string word, int index)>>();
    int answer = 0;

    foreach (string word in words)
    {
        if (word.Length == 0) { answer++; continue; }
        char c = word[0];
        if (!waiting.ContainsKey(c)) waiting[c] = new Queue<(string, int)>();
        waiting[c].Enqueue((word, 0));
    }

    foreach (char c in s)
    {
        if (!waiting.TryGetValue(c, out var queue)) continue;
        int size = queue.Count;

        for (int k = 0; k < size; k++)
        {
            var item = queue.Dequeue();
            int next = item.index + 1;
            if (next == item.word.Length) answer++;
            else
            {
                char required = item.word[next];
                if (!waiting.ContainsKey(required))
                    waiting[required] = new Queue<(string, int)>();
                waiting[required].Enqueue((item.word, next));
            }
        }
    }
    return answer;
}
~~~

## 40. String Matching in an Array — #1408
~~~csharp
public IList<string> StringMatching(string[] words)
{
    var answer = new List<string>();
    for (int i = 0; i < words.Length; i++)
    {
        for (int j = 0; j < words.Length; j++)
        {
            if (i == j || words[j].Length < words[i].Length) continue;
            if (words[j].IndexOf(words[i], StringComparison.Ordinal) >= 0)
            {
                answer.Add(words[i]);
                break;
            }
        }
    }
    return answer;
}
~~~

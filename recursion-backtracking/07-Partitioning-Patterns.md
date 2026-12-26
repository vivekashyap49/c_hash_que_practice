# 07 — Palindrome Partitioning and String Segmentation

## 1. What is partitioning?

Partitioning divides a string into contiguous, non-empty pieces. The pieces must appear in the original order and cover every character exactly once.

The decision at each state is: where should the next piece end?

State:
- start: first character not yet assigned to a piece.
- path: pieces already selected.
- choices: each possible end index from start onward.
- validity: whether the chosen substring satisfies the rule.

## 2. Palindrome Partitioning — LC 131

At each start index, try every possible end. Choose the substring only if it is a palindrome.

~~~csharp
public IList<IList<string>> Partition(string s)
{
    var answer = new List<IList<string>>();
    var path = new List<string>();

    bool IsPalindrome(int left, int right)
    {
        while (left < right)
        {
            if (s[left++] != s[right--])
                return false;
        }

        return true;
    }

    void Dfs(int start)
    {
        if (start == s.Length)
        {
            answer.Add(new List<string>(path));
            return;
        }

        for (int end = start; end < s.Length; end++)
        {
            if (!IsPalindrome(start, end))
                continue;

            path.Add(s.Substring(start, end - start + 1));
            Dfs(end + 1);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(0);
    return answer;
}
~~~

The base case is start == s.Length because every character has been used. Empty pieces are never allowed because end starts at start.

## 3. Optimize palindrome checking

The two-pointer check costs O(length) for each candidate substring. If many checks are repeated, precompute a boolean table:

~~~csharp
bool[,] isPal = new bool[n, n];

for (int length = 1; length <= n; length++)
{
    for (int left = 0; left + length <= n; left++)
    {
        int right = left + length - 1;

        isPal[left, right] =
            s[left] == s[right] &&
            (length <= 2 || isPal[left + 1, right - 1]);
    }
}
~~~

After preprocessing, each palindrome check is O(1), with O(n²) preprocessing time and space.

## 4. Restore IP Addresses — LC 93

A valid IPv4 address has exactly four segments. Each segment:
- Has one, two or three digits.
- Represents a value from 0 to 255.
- Has no leading zero unless the segment is exactly 0.

~~~csharp
public IList<string> RestoreIpAddresses(string s)
{
    var answer = new List<string>();
    var parts = new List<string>();

    void Dfs(int index)
    {
        if (parts.Count == 4)
        {
            if (index == s.Length)
                answer.Add(string.Join(".", parts));
            return;
        }

        int remainingChars = s.Length - index;
        int remainingParts = 4 - parts.Count;

        if (remainingChars < remainingParts ||
            remainingChars > remainingParts * 3)
            return;

        for (int length = 1; length <= 3 && index + length <= s.Length; length++)
        {
            string part = s.Substring(index, length);

            if (length > 1 && part[0] == '0')
                break;

            int value = int.Parse(part);
            if (value > 255)
                break;

            parts.Add(part);
            Dfs(index + length);
            parts.RemoveAt(parts.Count - 1);
        }
    }

    Dfs(0);
    return answer;
}
~~~

The length bounds prune impossible states before generating segments.

## 5. Word Break II — LC 140

Given a string and a dictionary, return every sentence that splits the entire string into dictionary words.

A useful state is the start index. The valid sentences for a suffix depend only on that suffix, so memoization by start index is valid.

~~~csharp
public IList<string> WordBreak(string s, IList<string> wordDict)
{
    var dictionary = new HashSet<string>(wordDict);
    var memo = new Dictionary<int, List<string>>();

    List<string> Dfs(int start)
    {
        if (memo.TryGetValue(start, out List<string> cached))
            return cached;

        var result = new List<string>();

        if (start == s.Length)
        {
            result.Add("");
            return result;
        }

        for (int end = start + 1; end <= s.Length; end++)
        {
            string word = s.Substring(start, end - start);

            if (!dictionary.Contains(word))
                continue;

            foreach (string suffix in Dfs(end))
            {
                result.Add(
                    suffix.Length == 0 ? word : word + " " + suffix);
            }
        }

        memo[start] = result;
        return result;
    }

    return Dfs(0);
}
~~~

The empty string in the base result is a construction helper. It allows the final word to be added without a trailing space. The method returns every possible sentence, so output size can be large.

## 6. General string partition template

~~~csharp
void Dfs(int start)
{
    if (start == text.Length)
    {
        answer.Add(new List<string>(parts));
        return;
    }

    for (int end = start; end < text.Length; end++)
    {
        if (!IsValidPart(start, end))
            continue;

        parts.Add(text.Substring(start, end - start + 1));
        Dfs(end + 1);
        parts.RemoveAt(parts.Count - 1);
    }
}
~~~

## 7. How to recognize partitioning

Look for:
- Split a string into valid words.
- Divide a string into palindromic pieces.
- Restore a formatted address.
- Split digits into a sequence satisfying a rule.
- Return all possible segmentations.

The key state is usually the first unprocessed index.

## 8. Common mistakes

- Allowing empty segments.
- Forgetting to ensure every character is consumed.
- Not enforcing exactly four IP segments.
- Allowing leading zeros in IP segments.
- Memoizing an incomplete state.
- Forgetting that Word Break II can have exponentially many output sentences.
- Saving a mutable list instead of a copy.

## 9. Practice ladder

1. Palindrome check.
2. Palindrome Partitioning — LC 131.
3. Restore IP Addresses — LC 93.
4. Word Break — LC 139 (existence / DP).
5. Word Break II — LC 140 (all sentences).
6. Split Array into Fibonacci Sequence — LC 842.

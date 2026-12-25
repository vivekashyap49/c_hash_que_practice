# 07 — Palindrome Partitioning and String Segmentation

## 1. Palindrome Partitioning — LC 131
At each start index, try every possible end index. If the substring is a palindrome, choose it and recurse from the next character.

~~~csharp
public IList<IList<string>> Partition(string s)
{
    var answer = new List<IList<string>>();
    var path = new List<string>();

    bool IsPal(string value, int left, int right)
    {
        while (left < right)
        {
            if (value[left++] != value[right--])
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
            if (!IsPal(s, start, end)) continue;

            path.Add(s.Substring(start, end - start + 1));
            Dfs(end + 1);
            path.RemoveAt(path.Count - 1);
        }
    }

    Dfs(0);
    return answer;
}
~~~

## 2. Restore IP Addresses — LC 93
Split into exactly four parts. Each part:
- Has length 1 to 3.
- Has no leading zero unless it is exactly "0".
- Represents a number from 0 to 255.

## 3. Word Break II — LC 140
Try dictionary words matching the current prefix and recursively segment the remaining suffix. Memoize by start index because the remaining suffix is the state.

## 4. String partitioning template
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
        if (!IsValidPart(start, end)) continue;

        parts.Add(text.Substring(start, end - start + 1));
        Dfs(end + 1);
        parts.RemoveAt(parts.Count - 1);
    }
}
~~~

## 5. Avoid expensive substring checks
For many palindrome checks, precompute isPalindrome[left,right] using dynamic programming, or expand around centers. The simple two-pointer check is easier to understand and may be sufficient for short constraints.

## 6. Common mistakes
- Forgetting the terminal condition when all characters are consumed.
- Allowing empty segments.
- Not enforcing exactly four IP parts.
- Forgetting leading-zero rules.
- Memoizing only by index when the state also depends on other choices.

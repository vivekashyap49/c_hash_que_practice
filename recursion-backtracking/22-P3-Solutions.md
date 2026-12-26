# 22 — P3 Solutions: Questions 31–45

**Namespace note:** Include the namespaces needed by your submission: System, System.Collections.Generic, System.Linq and System.Text. The snippets omit repeated using directives for readability. Follow the exact judge signature and do not add Main when the platform expects only a class or method.
These are advanced/stretch problems. Prioritize correctness and state design before optimization. Snippets use common LeetCode C# method signatures.

## 31. Expression Add Operators — LC 282

**Pattern:** DFS over number partitions and operators. Track the evaluated value and last operand so multiplication takes precedence. Time is exponential in the number of digits.

~~~csharp
public IList<string> AddOperators(string num, int target)
{
    var answer = new List<string>();
    var path = new System.Text.StringBuilder();

    void Dfs(int index, long value, long lastOperand)
    {
        if (index == num.Length)
        {
            if (value == target)
                answer.Add(path.ToString());
            return;
        }

        long current = 0;

        for (int end = index; end < num.Length; end++)
        {
            if (end > index && num[index] == '0')
                break;

            current = current * 10 + (num[end] - '0');
            int oldLength = path.Length;

            if (index == 0)
            {
                path.Append(current);
                Dfs(end + 1, current, current);
                path.Length = oldLength;
            }
            else
            {
                path.Append('+').Append(current);
                Dfs(end + 1, value + current, current);
                path.Length = oldLength;

                path.Append('-').Append(current);
                Dfs(end + 1, value - current, -current);
                path.Length = oldLength;

                path.Append('*').Append(current);
                Dfs(end + 1,
                    value - lastOperand + lastOperand * current,
                    lastOperand * current);
                path.Length = oldLength;
            }
        }
    }

    Dfs(0, 0, 0);
    return answer;
}
~~~

## 32. Maximum Score Words Formed by Letters — LC 1255

**Pattern:** choose/skip each word while tracking remaining letter frequencies. A word can be selected only when every required character is available. Time O(2^W × L), where W is the number of words and L is the total characters checked.

~~~csharp
public int MaxScoreWords(string[] words, char[] letters, int[] score)
{
    int[] available = new int[26];

    foreach (char ch in letters)
        available[ch - 'a']++;

    int Dfs(int index)
    {
        if (index == words.Length)
            return 0;

        int best = Dfs(index + 1);

        int[] needed = new int[26];
        int wordScore = 0;
        bool possible = true;

        foreach (char ch in words[index])
        {
            int id = ch - 'a';
            needed[id]++;
            wordScore += score[id];

            if (needed[id] > available[id])
                possible = false;
        }

        if (possible)
        {
            for (int i = 0; i < 26; i++)
                available[i] -= needed[i];

            best = Math.Max(best, wordScore + Dfs(index + 1));

            for (int i = 0; i < 26; i++)
                available[i] += needed[i];
        }

        return best;
    }

    return Dfs(0);
}
~~~

## 33. The Number of Beautiful Subsets — LC 2597

**Pattern:** sorted choose/skip DFS with a frequency map. Sorting ensures any conflicting earlier value is exactly value - k. Time O(2^n), auxiliary space O(n).

~~~csharp
public int BeautifulSubsets(int[] nums, int k)
{
    Array.Sort(nums);
    var chosen = new Dictionary<int, int>();

    int Dfs(int index)
    {
        if (index == nums.Length)
            return 1;

        int ways = Dfs(index + 1);
        int value = nums[index];

        if (!chosen.ContainsKey(value - k))
        {
            chosen[value] = chosen.ContainsKey(value)
                ? chosen[value] + 1
                : 1;

            ways += Dfs(index + 1);

            chosen[value]--;
            if (chosen[value] == 0)
                chosen.Remove(value);
        }

        return ways;
    }

    return Dfs(0) - 1;
}
~~~

For k = 0, the same check prevents selecting a second copy of an already-selected value.

## 34. Construct the Lexicographically Largest Valid Sequence — LC 1718

**Pattern:** place larger values first and backtrack. Number 1 appears once; each number x > 1 appears twice with exactly x positions between its copies. Time is exponential in n; auxiliary space O(n).

~~~csharp
public int[] ConstructDistancedSequence(int n)
{
    int[] answer = new int[2 * n - 1];
    bool[] used = new bool[n + 1];

    bool Dfs(int index)
    {
        while (index < answer.Length && answer[index] != 0)
            index++;

        if (index == answer.Length)
            return true;

        for (int value = n; value >= 1; value--)
        {
            if (used[value])
                continue;

            if (value == 1)
            {
                answer[index] = 1;
                used[1] = true;

                if (Dfs(index + 1))
                    return true;

                used[1] = false;
                answer[index] = 0;
            }
            else
            {
                int second = index + value;

                if (second >= answer.Length || answer[second] != 0)
                    continue;

                answer[index] = value;
                answer[second] = value;
                used[value] = true;

                if (Dfs(index + 1))
                    return true;

                used[value] = false;
                answer[index] = 0;
                answer[second] = 0;
            }
        }

        return false;
    }

    Dfs(0);
    return answer;
}
~~~

## 35. Distribute Repeating Integers — LC 1655

**Pattern:** frequency compression + assign each customer's demand to one value-frequency bucket. Sort demands descending and skip buckets with equal remaining capacity. Time is exponential in the number of customers; original constraints are small.

~~~csharp
public bool CanDistribute(int[] nums, int[] quantity)
{
    var frequency = new Dictionary<int, int>();

    foreach (int value in nums)
    {
        frequency[value] = frequency.ContainsKey(value)
            ? frequency[value] + 1
            : 1;
    }

    int[] counts = frequency.Values.ToArray();
    Array.Sort(counts);
    Array.Reverse(counts);

    int[] demand = (int[])quantity.Clone();
    Array.Sort(demand);
    Array.Reverse(demand);

    bool Dfs(int customer)
    {
        if (customer == demand.Length)
            return true;

        var triedCapacities = new HashSet<int>();

        for (int i = 0; i < counts.Length; i++)
        {
            if (counts[i] < demand[customer])
                continue;

            if (!triedCapacities.Add(counts[i]))
                continue;

            counts[i] -= demand[customer];

            if (Dfs(customer + 1))
                return true;

            counts[i] += demand[customer];
        }

        return false;
    }

    return Dfs(0);
}
~~~

## 36. Word Pattern II — LC 291

**Pattern:** bijective backtracking between pattern characters and non-empty substrings. A pattern character always maps to the same substring, and two different pattern characters cannot share a substring. Time is exponential in string length.

~~~csharp
public bool WordPatternMatch(string pattern, string s)
{
    var mapping = new Dictionary<char, string>();
    var usedWords = new HashSet<string>();

    bool Dfs(int p, int index)
    {
        if (p == pattern.Length && index == s.Length)
            return true;

        if (p == pattern.Length || index == s.Length)
            return false;

        char ch = pattern[p];

        if (mapping.TryGetValue(ch, out string mapped))
        {
            if (index + mapped.Length > s.Length)
                return false;

            if (string.CompareOrdinal(
                    s, index, mapped, 0, mapped.Length) != 0)
                return false;

            return Dfs(p + 1, index + mapped.Length);
        }

        int remainingPattern = pattern.Length - p - 1;
        int maxLength = s.Length - index - remainingPattern;

        for (int length = 1; length <= maxLength; length++)
        {
            string candidate = s.Substring(index, length);

            if (usedWords.Contains(candidate))
                continue;

            mapping[ch] = candidate;
            usedWords.Add(candidate);

            if (Dfs(p + 1, index + length))
                return true;

            mapping.Remove(ch);
            usedWords.Remove(candidate);
        }

        return false;
    }

    return Dfs(0, 0);
}
~~~

## 37. Word Squares — LC 425

**Pattern:** prefix lookup + backtracking. At row r, the next word must begin with the characters already placed at column r of the previous rows.

~~~csharp
public IList<IList<string>> WordSquares(string[] words)
{
    var answer = new List<IList<string>>();
    if (words == null || words.Length == 0)
        return answer;

    int length = words[0].Length;
    var prefixes = new Dictionary<string, List<string>>();

    foreach (string word in words)
    {
        for (int i = 0; i <= length; i++)
        {
            string prefix = word.Substring(0, i);

            if (!prefixes.ContainsKey(prefix))
                prefixes[prefix] = new List<string>();

            prefixes[prefix].Add(word);
        }
    }

    var path = new List<string>();

    void Dfs()
    {
        if (path.Count == length)
        {
            answer.Add(new List<string>(path));
            return;
        }

        int row = path.Count;
        var prefixBuilder = new System.Text.StringBuilder();

        for (int i = 0; i < row; i++)
            prefixBuilder.Append(path[i][row]);

        string requiredPrefix = prefixBuilder.ToString();

        if (!prefixes.TryGetValue(requiredPrefix, out List<string> candidates))
            return;

        foreach (string word in candidates)
        {
            path.Add(word);
            Dfs();
            path.RemoveAt(path.Count - 1);
        }
    }

    foreach (string word in words)
    {
        path.Add(word);
        Dfs();
        path.RemoveAt(path.Count - 1);
    }

    return answer;
}
~~~

## 38. Maximum Compatibility Score Sum — LC 1947

**Pattern:** assign each student to one unused mentor. Compatibility is the number of matching answers. Time O(n!), auxiliary space O(n).

~~~csharp
public int MaxCompatibilitySum(int[][] students, int[][] mentors)
{
    int n = students.Length;
    int questions = students[0].Length;
    int[,] score = new int[n, n];

    for (int i = 0; i < n; i++)
    {
        for (int j = 0; j < n; j++)
        {
            for (int q = 0; q < questions; q++)
            {
                if (students[i][q] == mentors[j][q])
                    score[i, j]++;
            }
        }
    }

    bool[] used = new bool[n];

    int Dfs(int student)
    {
        if (student == n)
            return 0;

        int best = 0;

        for (int mentor = 0; mentor < n; mentor++)
        {
            if (used[mentor])
                continue;

            used[mentor] = true;
            best = Math.Max(
                best,
                score[student, mentor] + Dfs(student + 1));
            used[mentor] = false;
        }

        return best;
    }

    return Dfs(0);
}
~~~

## 39. Maximum Number of Achievable Transfer Requests — LC 1601

**Pattern:** choose/skip requests while maintaining net building changes. Time O(2^m), where m is the number of requests.

~~~csharp
public int MaximumRequests(int n, int[][] requests)
{
    int[] balance = new int[n];
    int best = 0;

    bool AllBalanced()
    {
        foreach (int value in balance)
            if (value != 0)
                return false;

        return true;
    }

    void Dfs(int index, int selected)
    {
        if (selected + requests.Length - index <= best)
            return;

        if (index == requests.Length)
        {
            if (AllBalanced())
                best = Math.Max(best, selected);

            return;
        }

        int from = requests[index][0];
        int to = requests[index][1];

        balance[from]--;
        balance[to]++;

        Dfs(index + 1, selected + 1);

        balance[from]++;
        balance[to]--;

        Dfs(index + 1, selected);
    }

    Dfs(0, 0);
    return best;
}
~~~

## 40. Number of Ways to Wear Different Hats to Each Other — LC 1434

**Pattern:** bitmask dynamic programming over hats. This is the optimized assignment solution to a backtracking-style problem. Time O(40 × 2^n × n), space O(2^n).

~~~csharp
public int NumberWays(IList<IList<int>> hats)
{
    const int MOD = 1000000007;
    int people = hats.Count;
    int fullMask = (1 << people) - 1;

    var peopleByHat = new List<int>[41];

    for (int hat = 1; hat <= 40; hat++)
        peopleByHat[hat] = new List<int>();

    for (int person = 0; person < people; person++)
    {
        foreach (int hat in hats[person])
            peopleByHat[hat].Add(person);
    }

    int[] dp = new int[1 << people];
    dp[0] = 1;

    for (int hat = 1; hat <= 40; hat++)
    {
        int[] next = (int[])dp.Clone();

        foreach (int person in peopleByHat[hat])
        {
            int bit = 1 << person;

            for (int mask = 0; mask <= fullMask; mask++)
            {
                if (dp[mask] == 0 || (mask & bit) != 0)
                    continue;

                int newMask = mask | bit;
                next[newMask] = (int)(
                    (next[newMask] + (long)dp[mask]) % MOD);
            }
        }

        dp = next;
    }

    return dp[fullMask];
}
~~~

Using a separate next array ensures each hat is assigned to at most one person in that iteration.

## 41. Binary Watch — LC 401

**Pattern:** choose a fixed number of LEDs. Four LEDs represent hours and six represent minutes. Time is O(C(10, turnedOn)).

~~~csharp
public IList<string> ReadBinaryWatch(int turnedOn)
{
    var answer = new List<string>();
    if (turnedOn < 0 || turnedOn > 10)
        return answer;

    void Dfs(int start, int remaining, int hours, int minutes)
    {
        if (hours >= 12 || minutes >= 60)
            return;

        if (remaining == 0)
        {
            answer.Add(
                hours.ToString() + ":" + minutes.ToString("D2"));
            return;
        }

        for (int bit = start; bit < 10; bit++)
        {
            if (bit < 4)
                Dfs(bit + 1, remaining - 1, hours + (1 << bit), minutes);
            else
                Dfs(bit + 1, remaining - 1,
                    hours, minutes + (1 << (bit - 4)));
        }
    }

    Dfs(0, turnedOn, 0, 0);
    return answer;
}
~~~

## 42. Lexicographical Numbers — LC 386

**Pattern:** recursive traversal of a decimal prefix tree. Visit 1 through 9 as roots, then append digits 0 through 9. Time O(n), recursion depth O(log n).

~~~csharp
public IList<int> LexicalOrder(int n)
{
    var answer = new List<int>(n);

    void Dfs(int current)
    {
        if (current > n)
            return;

        answer.Add(current);

        for (int digit = 0; digit <= 9; digit++)
        {
            long next = (long)current * 10 + digit;

            if (next > n)
                break;

            Dfs((int)next);
        }
    }

    for (int first = 1; first <= 9; first++)
        Dfs(first);

    return answer;
}
~~~

## 43. Sequential Digits — LC 1291

**Pattern:** recursively append the next digit. Generate only numbers in the requested range, then sort.

~~~csharp
public IList<int> SequentialDigits(int low, int high)
{
    var answer = new List<int>();

    void Dfs(long value, int nextDigit)
    {
        if (value > high)
            return;

        if (value >= low)
            answer.Add((int)value);

        if (nextDigit > 9)
            return;

        long next = value * 10 + nextDigit;
        Dfs(next, nextDigit + 1);
    }

    for (int first = 1; first <= 9; first++)
        Dfs(first, first + 1);

    answer.Sort();
    return answer;
}
~~~

## 44. The k-th Lexicographical String of All Happy Strings of Length n — LC 1415

**Pattern:** lexicographic DFS with a constraint that adjacent characters differ. Stop as soon as the k-th complete string is found. Time O(3 × 2^(n-1)) worst case; auxiliary space O(n).

~~~csharp
public string GetHappyString(int n, int k)
{
    char[] path = new char[n];
    string answer = "";
    int remaining = k;

    bool Dfs(int index)
    {
        if (index == n)
        {
            remaining--;

            if (remaining == 0)
            {
                answer = new string(path);
                return true;
            }

            return false;
        }

        for (char ch = 'a'; ch <= 'c'; ch++)
        {
            if (index > 0 && path[index - 1] == ch)
                continue;

            path[index] = ch;

            if (Dfs(index + 1))
                return true;
        }

        return false;
    }

    Dfs(0);
    return answer;
}
~~~

## 45. Find Unique Binary String — LC 1980

**Pattern:** diagonal construction (Cantor's argument). Construct a string that differs from input string i at position i, guaranteeing it is not equal to any input string. Time O(n), extra space O(n).

~~~csharp
public string FindDifferentBinaryString(string[] nums)
{
    int n = nums.Length;
    char[] answer = new char[n];

    for (int i = 0; i < n; i++)
        answer[i] = nums[i][i] == '0' ? '1' : '0';

    return new string(answer);
}
~~~

## P3 mastery checklist

- [ ] Track the previous operand when handling multiplication precedence.
- [ ] Restore letter frequencies after a failed word choice.
- [ ] Use a frequency map for duplicate values in Beautiful Subsets.
- [ ] Try larger values first for lexicographically largest construction.
- [ ] Skip symmetric capacity buckets in distribution problems.
- [ ] Maintain a one-to-one mapping in Word Pattern II.
- [ ] Use prefix lookup to prune Word Squares.
- [ ] Assign each mentor exactly once.
- [ ] Maintain zero net balance in transfer requests.
- [ ] Know when bitmask DP is better than plain backtracking.
- [ ] Generate constrained sequences in lexicographic order.
- [ ] Explain why diagonal construction guarantees a missing binary string.

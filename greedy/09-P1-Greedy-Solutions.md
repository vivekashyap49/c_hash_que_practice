# 09 — P1 Greedy Solutions in C# (Questions 11–25)

These solutions focus on intervals, two pointers, frequency allocation and ordered choices.

## 11. Non-overlapping Intervals — #435
**Pattern:** sort by end time and keep the maximum number of compatible intervals. Remove everything else.
~~~csharp
public int EraseOverlapIntervals(int[][] intervals)
{
    Array.Sort(intervals, (a, b) => a[1].CompareTo(b[1]));

    int kept = 0;
    int lastEnd = int.MinValue;

    foreach (int[] interval in intervals)
    {
        if (interval[0] >= lastEnd)
        {
            kept++;
            lastEnd = interval[1];
        }
    }

    return intervals.Length - kept;
}
~~~
Time O(n log n), extra space depends on sorting. Touching endpoints are compatible in this problem.

## 12. Minimum Number of Arrows to Burst Balloons — #452
**Pattern:** sort closed intervals by end. Shoot at the earliest end; a balloon is uncovered only when its start is greater than the arrow position.
~~~csharp
public int FindMinArrowShots(int[][] points)
{
    if (points.Length == 0) return 0;

    Array.Sort(points, (a, b) => a[1].CompareTo(b[1]));

    int arrows = 0;
    long arrowPosition = long.MinValue;

    foreach (int[] balloon in points)
    {
        if (balloon[0] > arrowPosition)
        {
            arrows++;
            arrowPosition = balloon[1];
        }
    }

    return arrows;
}
~~~
Time O(n log n), extra space depends on sorting. The intervals are closed, so start equal to arrowPosition is still hit.

## 13. Partition Labels — #763
**Pattern:** record each character's last index. Extend the current partition until every character seen so far has its last occurrence inside it.
~~~csharp
public IList<int> PartitionLabels(string s)
{
    int[] last = new int[26];

    for (int i = 0; i < s.Length; i++)
        last[s[i] - 'a'] = i;

    var answer = new List<int>();
    int start = 0, end = 0;

    for (int i = 0; i < s.Length; i++)
    {
        end = Math.Max(end, last[s[i] - 'a']);

        if (i == end)
        {
            answer.Add(end - start + 1);
            start = i + 1;
        }
    }

    return answer;
}
~~~
Time O(n), extra space O(1) for lowercase English letters.

## 14. Boats to Save People — #881
**Pattern:** pair the heaviest person with the lightest if they fit; otherwise the heaviest goes alone.
~~~csharp
public int NumRescueBoats(int[] people, int limit)
{
    Array.Sort(people);

    int left = 0, right = people.Length - 1;
    int boats = 0;

    while (left <= right)
    {
        if (people[left] + people[right] <= limit)
            left++;

        right--;
        boats++;
    }

    return boats;
}
~~~
Time O(n log n), extra space O(1) excluding sorting.

## 15. Candy — #135
**Pattern:** two passes. First satisfy left-neighbor constraints; then satisfy right-neighbor constraints without reducing the first requirement.
~~~csharp
public int Candy(int[] ratings)
{
    int n = ratings.Length;
    int[] candies = new int[n];
    Array.Fill(candies, 1);

    for (int i = 1; i < n; i++)
        if (ratings[i] > ratings[i - 1])
            candies[i] = candies[i - 1] + 1;

    for (int i = n - 2; i >= 0; i--)
        if (ratings[i] > ratings[i + 1])
            candies[i] = Math.Max(candies[i], candies[i + 1] + 1);

    int total = 0;
    foreach (int value in candies)
        total += value;

    return total;
}
~~~
Time O(n), extra space O(n). For an empty array, this returns zero.

## 16. Queue Reconstruction by Height — #406
**Pattern:** sort tallest first; for equal heights, smaller k first. Insert each person at index k.
~~~csharp
public int[][] ReconstructQueue(int[][] people)
{
    Array.Sort(people, (a, b) =>
    {
        int byHeight = b[0].CompareTo(a[0]);
        if (byHeight != 0) return byHeight;
        return a[1].CompareTo(b[1]);
    });

    var result = new List<int[]>();

    foreach (int[] person in people)
        result.Insert(person[1], person);

    return result.ToArray();
}
~~~
Time O(n²) due to List.Insert, extra space O(n). This is appropriate for the standard constraints.

## 17. Two City Scheduling — #1029
**Pattern:** send the people with the greatest relative saving to city A; send the rest to city B.
~~~csharp
public int TwoCitySchedCost(int[][] costs)
{
    Array.Sort(costs, (a, b) =>
    {
        long diffA = (long)a[0] - a[1];
        long diffB = (long)b[0] - b[1];
        return diffA.CompareTo(diffB);
    });

    int n = costs.Length / 2;
    int total = 0;

    for (int i = 0; i < n; i++)
        total += costs[i][0];

    for (int i = n; i < costs.Length; i++)
        total += costs[i][1];

    return total;
}
~~~
Time O(n log n), extra space depends on sorting.

## 18. Monotone Increasing Digits — #738
**Pattern:** scan from right to left. When a digit is too large, decrement the previous digit and fill the suffix with 9.
~~~csharp
public int MonotoneIncreasingDigits(int n)
{
    char[] digits = n.ToString().ToCharArray();
    int mark = digits.Length;

    for (int i = digits.Length - 1; i > 0; i--)
    {
        if (digits[i - 1] > digits[i])
        {
            digits[i - 1]--;
            mark = i;
        }
    }

    for (int i = mark; i < digits.Length; i++)
        digits[i] = '9';

    return int.Parse(new string(digits));
}
~~~
Time O(d), extra space O(d), where d is the number of digits.

## 19. Longest Palindrome — #409
**Pattern:** use every character pair; at most one odd leftover can occupy the center.
~~~csharp
public int LongestPalindrome(string s)
{
    int[] frequency = new int[128];

    foreach (char ch in s)
        frequency[ch]++;

    int length = 0;
    bool hasOdd = false;

    foreach (int count in frequency)
    {
        length += (count / 2) * 2;
        if (count % 2 == 1)
            hasOdd = true;
    }

    return length + (hasOdd ? 1 : 0);
}
~~~
Time O(n), extra space O(1) for the ASCII character set used by the problem.

## 20. Bag of Tokens — #948
**Pattern:** spend power on the cheapest token to gain score; when blocked, sell the most expensive token for power if doing so can preserve a better score.
~~~csharp
public int BagOfTokensScore(int[] tokens, int power)
{
    Array.Sort(tokens);

    int left = 0, right = tokens.Length - 1;
    int score = 0, best = 0;

    while (left <= right)
    {
        if (power >= tokens[left])
        {
            power -= tokens[left++];
            score++;
            best = Math.Max(best, score);
        }
        else if (score > 0 && left < right)
        {
            power += tokens[right--];
            score--;
        }
        else
        {
            break;
        }
    }

    return best;
}
~~~
Time O(n log n), extra space O(1) excluding sorting.

## 21. Hand of Straights — #846
**Pattern:** always start the next group with the smallest remaining card.
~~~csharp
public bool IsNStraightHand(int[] hand, int groupSize)
{
    if (hand.Length % groupSize != 0) return false;

    var counts = new SortedDictionary<int, int>();

    foreach (int card in hand)
    {
        counts[card] = counts.TryGetValue(card, out int old)
            ? old + 1 : 1;
    }

    while (counts.Count > 0)
    {
        int start = 0;
        foreach (var pair in counts)
        {
            start = pair.Key;
            break;
        }

        for (int offset = 0; offset < groupSize; offset++)
        {
            int card = start + offset;

            if (!counts.TryGetValue(card, out int count))
                return false;

            if (count == 1)
                counts.Remove(card);
            else
                counts[card] = count - 1;
        }
    }

    return true;
}
~~~
Time O(n log n) overall because each card is consumed once, with ordered-map operations costing O(log n); extra space O(n). The first key is retrieved with foreach, so no LINQ dependency is needed.

## 22. Minimum Deletions to Make Character Frequencies Unique — #1647
**Pattern:** process frequencies and decrease a frequency until it is unused or zero.
~~~csharp
public int MinDeletions(string s)
{
    int[] frequency = new int[26];

    foreach (char ch in s)
        frequency[ch - 'a']++;

    var used = new HashSet<int>();
    int deletions = 0;

    foreach (int original in frequency)
    {
        int count = original;

        while (count > 0 && !used.Add(count))
        {
            count--;
            deletions++;
        }
    }

    return deletions;
}
~~~
Time O(n + 26²) worst case for the simple decrement loop, extra space O(26).

## 23. Optimal Partition of String — #2405
**Pattern:** keep a set of characters in the current substring. Start a new substring before adding a repeated character.
~~~csharp
public int PartitionString(string s)
{
    if (s.Length == 0) return 0;

    var seen = new HashSet<char>();
    int partitions = 1;

    foreach (char ch in s)
    {
        if (seen.Contains(ch))
        {
            partitions++;
            seen.Clear();
        }

        seen.Add(ch);
    }

    return partitions;
}
~~~
Time O(n), extra space O(alphabet size).

## 24. Maximum Score From Removing Substrings — #1717
**Pattern:** remove the higher-scoring pair first. Removing the lower-scoring pair first can destroy a higher-value opportunity.
~~~csharp
public int MaximumGain(string s, int x, int y)
{
    int total = 0;

    (string remaining, int score) RemovePair(
        string input, char first, char second, int points)
    {
        var stack = new List<char>();
        int gained = 0;

        foreach (char ch in input)
        {
            if (ch == second && stack.Count > 0 &&
                stack[stack.Count - 1] == first)
            {
                stack.RemoveAt(stack.Count - 1);
                gained += points;
            }
            else
            {
                stack.Add(ch);
            }
        }

        return (new string(stack.ToArray()), gained);
    }

    if (x >= y)
    {
        var first = RemovePair(s, 'a', 'b', x);
        var second = RemovePair(first.remaining, 'b', 'a', y);
        return first.score + second.score;
    }
    else
    {
        var first = RemovePair(s, 'b', 'a', y);
        var second = RemovePair(first.remaining, 'a', 'b', x);
        return first.score + second.score;
    }
}
~~~
Time O(n), extra space O(n).

## 25. Merge Intervals — #56
**Pattern:** sort by start and sweep, extending the current interval whenever ranges overlap.
~~~csharp
public int[][] Merge(int[][] intervals)
{
    if (intervals.Length == 0)
        return Array.Empty<int[]>();

    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));

    var result = new List<int[]>();
    int start = intervals[0][0];
    int end = intervals[0][1];

    for (int i = 1; i < intervals.Length; i++)
    {
        if (intervals[i][0] <= end)
        {
            end = Math.Max(end, intervals[i][1]);
        }
        else
        {
            result.Add(new[] { start, end });
            start = intervals[i][0];
            end = intervals[i][1];
        }
    }

    result.Add(new[] { start, end });
    return result.ToArray();
}
~~~
Time O(n log n), extra space O(n) for the result.

## P1 review
Before memorizing code, be able to explain:
- Why sorting by end time maximizes compatible intervals.
- Why closed intervals use <= for arrow overlap.
- Why Candy needs two directional passes.
- Why tallest-first insertion reconstructs the queue.
- Why the higher-scoring substring is removed first.

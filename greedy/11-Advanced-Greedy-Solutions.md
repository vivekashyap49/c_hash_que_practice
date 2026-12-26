# 11 — Advanced Greedy Solutions in C#

These problems combine heap selection, interval reach, coverage invariants and monotonic stacks. Methods are intended for LeetCode-style Solution classes; add using System; and using System.Collections.Generic; as needed.

## 36. Maximum Length of Pair Chain — #646
**Pattern:** sort pairs by their second value and greedily choose the pair that finishes earliest. The next pair must start strictly after the previous pair ends.
~~~csharp
public int FindLongestChain(int[][] pairs)
{
    Array.Sort(pairs, (a, b) => a[1].CompareTo(b[1]));

    int count = 0;
    int lastEnd = int.MinValue;

    foreach (int[] pair in pairs)
    {
        if (pair[0] > lastEnd)
        {
            count++;
            lastEnd = pair[1];
        }
    }

    return count;
}
~~~
Time O(n log n), extra space depends on sorting.

## 37. Minimum Number of Refueling Stops — #871
**Pattern:** as the journey progresses, add every reachable station's fuel to a max-heap. When fuel is insufficient, refuel at the largest station already passed.
~~~csharp
public int MinRefuelStops(int target, int startFuel, int[][] stations)
{
    var availableFuel = new PriorityQueue<int, int>();
    long reach = startFuel;
    int index = 0, stops = 0;

    while (reach < target)
    {
        while (index < stations.Length &&
               stations[index][0] <= reach)
        {
            int fuel = stations[index][1];
            availableFuel.Enqueue(fuel, -fuel);
            index++;
        }

        if (availableFuel.Count == 0)
            return -1;

        reach += availableFuel.Dequeue();
        stops++;
    }

    return stops;
}
~~~
Time O(n log n), extra space O(n).

## 38. Maximum Performance of a Team — #1383
**Pattern:** sort engineers by efficiency descending. For each minimum efficiency, keep the k highest speeds in a min-heap.
~~~csharp
public int MaxPerformance(int n, int[] speed,
    int[] efficiency, int k)
{
    const long MOD = 1_000_000_007;
    var engineers = new (int efficiency, int speed)[n];

    for (int i = 0; i < n; i++)
        engineers[i] = (efficiency[i], speed[i]);

    Array.Sort(engineers, (a, b) =>
        b.efficiency.CompareTo(a.efficiency));

    var speeds = new PriorityQueue<int, int>();
    long speedSum = 0, best = 0;

    foreach (var engineer in engineers)
    {
        speeds.Enqueue(engineer.speed, engineer.speed);
        speedSum += engineer.speed;

        if (speeds.Count > k)
            speedSum -= speeds.Dequeue();

        long performance = speedSum * engineer.efficiency;
        best = Math.Max(best, performance);
    }

    return (int)(best % MOD);
}
~~~
Time O(n log k + n log n), extra space O(n).

## 39. Maximum Subsequence Score — #2542
**Pattern:** sort nums2 descending. Treat the current nums2 value as the minimum factor and keep the k largest nums1 values.
~~~csharp
public long MaxScore(int[] nums1, int[] nums2, int k)
{
    int n = nums1.Length;
    var pairs = new (int first, int second)[n];

    for (int i = 0; i < n; i++)
        pairs[i] = (nums1[i], nums2[i]);

    Array.Sort(pairs, (a, b) =>
        b.second.CompareTo(a.second));

    var smallestFirst = new PriorityQueue<int, int>();
    long sum = 0, best = 0;

    foreach (var pair in pairs)
    {
        smallestFirst.Enqueue(pair.first, pair.first);
        sum += pair.first;

        if (smallestFirst.Count > k)
            sum -= smallestFirst.Dequeue();

        if (smallestFirst.Count == k)
            best = Math.Max(best, sum * pair.second);
    }

    return best;
}
~~~
Time O(n log n), extra space O(n).

## 40. Maximum Number of Events That Can Be Attended II — #1751 (DP + Binary Search)

**Important:** this is deliberately included in the greedy roadmap as a contrast problem. A greedy earliest-finish choice is not enough because every event has a value and at most k events may be selected.

**Pattern:** sort events by start day. Precompute the first event whose start is strictly greater than the current event's end. Then use DP.

~~~csharp
public int MaxValue(int[][] events, int k)
{
    Array.Sort(events, (a, b) => a[0].CompareTo(b[0]));

    int n = events.Length;
    if (n == 0 || k == 0)
        return 0;

    k = Math.Min(k, n);

    // Find the first non-overlapping event after each event.
    // Event intervals are inclusive, so nextStart must be > currentEnd.
    int[] nextIndex = new int[n];

    for (int i = 0; i < n; i++)
    {
        int low = i + 1;
        int high = n;

        while (low < high)
        {
            int mid = low + (high - low) / 2;

            if (events[mid][0] > events[i][1])
                high = mid;
            else
                low = mid + 1;
        }

        nextIndex[i] = low;
    }

    // dp[count, i] = best value using at most count events
    // from sorted index i onward.
    int[,] dp = new int[k + 1, n + 1];

    for (int count = 1; count <= k; count++)
    {
        for (int i = n - 1; i >= 0; i--)
        {
            int skip = dp[count, i + 1];
            int take = events[i][2] +
                       dp[count - 1, nextIndex[i]];

            dp[count, i] = Math.Max(skip, take);
        }
    }

    return dp[k, 0];
}
~~~

**DP recurrence:**

\[
dp[c][i] = \max\left(dp[c][i+1],\ value_i + dp[c-1][next(i)]\right)
\]

- skip: do not attend event i.
- take: attend event i, then continue from the first non-overlapping event.
- Base case: dp[0, i] = 0 and dp[count, n] = 0.

**Complexity:** O(n log n + kn) time and O(kn + n) space. Sorting is O(n log n), next-event positions are found by binary search, and each DP state takes O(1).

**Example:** events = [[1,2,4],[3,4,3],[2,3,10]], k = 2 returns 10. Events with inclusive intervals that meet at day 2 or 3 overlap, so the value-10 event is the best single choice.


## 41. Minimum Number of Taps to Open to Water a Garden — #1326
**Pattern:** convert each tap into an interval. Greedily extend the farthest reachable point, just like Jump Game II.
~~~csharp
public int MinTaps(int n, int[] ranges)
{
    int[] farthestFrom = new int[n + 1];

    for (int i = 0; i <= n; i++)
    {
        int left = Math.Max(0, i - ranges[i]);
        int right = Math.Min(n, i + ranges[i]);
        farthestFrom[left] = Math.Max(farthestFrom[left], right);
    }

    int taps = 0, currentEnd = 0, farthest = 0;

    for (int position = 0; position < n; position++)
    {
        if (position > farthest)
            return -1;

        farthest = Math.Max(farthest, farthestFrom[position]);

        if (position == currentEnd)
        {
            if (farthest == currentEnd)
                return -1;

            taps++;
            currentEnd = farthest;

            if (currentEnd >= n)
                return taps;
        }
    }

    return n == 0 ? 0 : -1;
}
~~~
Time O(n), extra space O(n).

## 42. Patching Array — #330
**Pattern:** maintain the smallest positive value miss that cannot currently be formed. If the next number is <= miss, extend coverage; otherwise add a patch of value miss, doubling the covered range.
~~~csharp
public int MinPatches(int[] nums, int n)
{
    long miss = 1;
    int index = 0, patches = 0;

    while (miss <= n)
    {
        if (index < nums.Length && nums[index] <= miss)
        {
            miss += nums[index];
            index++;
        }
        else
        {
            miss += miss;
            patches++;
        }
    }

    return patches;
}
~~~
Time O(n + patches), extra space O(1). Input nums must be sorted and positive.

## 43. Create Maximum Number — #321
**Pattern:** choose the best subsequence from each array for every valid split, then merge by lexicographically comparing remaining suffixes.
~~~csharp
public int[] MaxNumber(int[] nums1, int[] nums2, int k)
{
    int[] best = new int[k];
    int start = Math.Max(0, k - nums2.Length);
    int end = Math.Min(k, nums1.Length);

    for (int take1 = start; take1 <= end; take1++)
    {
        int[] a = PickMax(nums1, take1);
        int[] b = PickMax(nums2, k - take1);
        int[] candidate = MergeMax(a, b);

        if (Greater(candidate, 0, best, 0))
            best = candidate;
    }

    return best;
}

private int[] PickMax(int[] nums, int k)
{
    int drop = nums.Length - k;
    var stack = new List<int>();

    foreach (int value in nums)
    {
        while (drop > 0 && stack.Count > 0 &&
               stack[stack.Count - 1] < value)
        {
            stack.RemoveAt(stack.Count - 1);
            drop--;
        }

        stack.Add(value);
    }

    int[] result = new int[k];
    for (int i = 0; i < k; i++)
        result[i] = stack[i];

    return result;
}

private int[] MergeMax(int[] a, int[] b)
{
    int[] result = new int[a.Length + b.Length];
    int i = 0, j = 0;

    for (int p = 0; p < result.Length; p++)
    {
        if (Greater(a, i, b, j))
            result[p] = a[i++];
        else
            result[p] = b[j++];
    }

    return result;
}

private bool Greater(int[] a, int i, int[] b, int j)
{
    while (i < a.Length && j < b.Length && a[i] == b[j])
    {
        i++;
        j++;
    }

    if (j == b.Length) return true;
    if (i == a.Length) return false;

    return a[i] > b[j];
}
~~~
Time is higher than the basic greedy patterns because every split builds and compares subsequences; this direct implementation is intended for the problem's moderate constraints. No LINQ dependency is required.

## 44. Remove Duplicate Letters — #316
**Pattern:** monotonic stack. Remove a larger previous character only if it appears again later, allowing a lexicographically smaller answer.
~~~csharp
public string RemoveDuplicateLetters(string s)
{
    int[] remaining = new int[26];
    bool[] used = new bool[26];

    foreach (char ch in s)
        remaining[ch - 'a']++;

    var stack = new List<char>();

    foreach (char ch in s)
    {
        int id = ch - 'a';
        remaining[id]--;

        if (used[id]) continue;

        while (stack.Count > 0 &&
               stack[stack.Count - 1] > ch &&
               remaining[stack[stack.Count - 1] - 'a'] > 0)
        {
            char removed = stack[stack.Count - 1];
            stack.RemoveAt(stack.Count - 1);
            used[removed - 'a'] = false;
        }

        stack.Add(ch);
        used[id] = true;
    }

    return new string(stack.ToArray());
}
~~~
Time O(n), extra space O(1) for the lowercase English alphabet.

## 45. Maximum Number of Weeks for Which You Can Work — #1953
**Pattern:** compare the largest project count with all remaining projects.
~~~csharp
public long NumberOfWeeks(int[] milestones)
{
    long total = 0;
    long largest = 0;

    foreach (int count in milestones)
    {
        total += count;
        largest = Math.Max(largest, count);
    }

    long rest = total - largest;

    if (largest <= rest + 1)
        return total;

    return 2 * rest + 1;
}
~~~
Time O(n), extra space O(1).

## Advanced review
- Refueling: defer the choice until fuel is needed, then take the largest passed station.
- Team performance: fix the minimum efficiency, maximize the speed sum.
- Patching: maintain a contiguous representable coverage range.
- Taps: reduce interval coverage to a reach-expansion problem.
- Monotonic stack: remove a previous choice only when it can be safely replaced by a better current choice.

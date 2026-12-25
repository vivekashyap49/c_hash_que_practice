# 10 — P2 Heap and Advanced Greedy Solutions in C# (Questions 26–35)

These methods use .NET 6+ PriorityQueue where noted. Use long for accumulated values where constraints may exceed int.

## 26. Task Scheduler — #621
**Pattern:** the most frequent task determines the idle-frame lower bound.
~~~csharp
public int LeastInterval(char[] tasks, int n)
{
    int[] frequency = new int[26];

    foreach (char task in tasks)
        frequency[task - 'A']++;

    int maxFrequency = 0;
    foreach (int count in frequency)
        maxFrequency = Math.Max(maxFrequency, count);

    int tasksWithMaxFrequency = 0;
    foreach (int count in frequency)
        if (count == maxFrequency)
            tasksWithMaxFrequency++;

    int frameLength =
        (maxFrequency - 1) * (n + 1) + tasksWithMaxFrequency;

    return Math.Max(tasks.Length, frameLength);
}
~~~
Time O(tasks + 26), extra space O(1). This is for the standard single-processor cooldown problem.

## 27. Course Schedule III — #630
**Pattern:** sort by deadline, keep selected durations in a max-heap, and remove the longest duration if the schedule becomes infeasible.
~~~csharp
public int ScheduleCourse(int[][] courses)
{
    Array.Sort(courses, (a, b) => a[1].CompareTo(b[1]));

    var longest = new PriorityQueue<int, int>();
    int totalTime = 0;

    foreach (int[] course in courses)
    {
        int duration = course[0];
        int deadline = course[1];

        totalTime += duration;
        longest.Enqueue(duration, -duration);

        if (totalTime > deadline)
            totalTime -= longest.Dequeue();
    }

    return longest.Count;
}
~~~
Time O(n log n), extra space O(n). PriorityQueue is a min-heap, so negative duration makes the longest course the next item removed.

## 28. Minimum Cost to Connect Sticks — #1167
**Pattern:** repeatedly combine the two shortest sticks.
~~~csharp
public int ConnectSticks(int[] sticks)
{
    var pq = new PriorityQueue<long, long>();

    foreach (int stick in sticks)
        pq.Enqueue(stick, stick);

    long total = 0;

    while (pq.Count > 1)
    {
        long a = pq.Dequeue();
        long b = pq.Dequeue();
        long combined = a + b;

        total += combined;
        pq.Enqueue(combined, combined);
    }

    return (int)total;
}
~~~
Time O(n log n), extra space O(n). The LeetCode constraints fit the int return type; long is used internally to avoid intermediate overflow.

## 29. Reorganize String — #767
**Pattern:** repeatedly take the two most frequent remaining characters so they cannot become adjacent.
~~~csharp
public string ReorganizeString(string s)
{
    int[] frequency = new int[26];

    foreach (char ch in s)
        frequency[ch - 'a']++;

    var pq = new PriorityQueue<char, int>();

    for (int i = 0; i < 26; i++)
        if (frequency[i] > 0)
            pq.Enqueue((char)('a' + i), -frequency[i]);

    var result = new System.Text.StringBuilder();

    while (pq.Count >= 2)
    {
        char first = pq.Dequeue();
        char second = pq.Dequeue();

        result.Append(first);
        result.Append(second);

        if (--frequency[first - 'a'] > 0)
            pq.Enqueue(first, -frequency[first - 'a']);

        if (--frequency[second - 'a'] > 0)
            pq.Enqueue(second, -frequency[second - 'a']);
    }

    if (pq.Count == 1)
    {
        char last = pq.Dequeue();
        if (frequency[last - 'a'] > 1)
            return "";

        result.Append(last);
    }

    return result.ToString();
}
~~~
Time O(n log 26), effectively O(n), extra space O(26).

## 30. Maximum Number of Events That Can Be Attended — #1353
**Pattern:** on each day, attend the available event with the earliest end date.
~~~csharp
public int MaxEvents(int[][] events)
{
    Array.Sort(events, (a, b) => a[0].CompareTo(b[0]));

    var ends = new PriorityQueue<int, int>();
    int index = 0, attended = 0;
    int day = 0;

    while (index < events.Length || ends.Count > 0)
    {
        if (ends.Count == 0 && index < events.Length)
            day = Math.Max(day, events[index][0]);

        while (index < events.Length && events[index][0] <= day)
        {
            ends.Enqueue(events[index][1], events[index][1]);
            index++;
        }

        while (ends.Count > 0 && ends.Peek() < day)
            ends.Dequeue();

        if (ends.Count > 0)
        {
            ends.Dequeue();
            attended++;
            day++;
        }
    }

    return attended;
}
~~~
Time O(n log n), extra space O(n).

## 31. IPO — #502
**Pattern:** make every currently affordable project available, then choose the highest profit.
~~~csharp
public int FindMaximizedCapital(int k, int w,
    int[] profits, int[] capital)
{
    int n = profits.Length;
    var projects = new (int capital, int profit)[n];

    for (int i = 0; i < n; i++)
        projects[i] = (capital[i], profits[i]);

    Array.Sort(projects, (a, b) =>
        a.capital.CompareTo(b.capital));

    var affordable = new PriorityQueue<int, int>();
    int index = 0;

    for (int round = 0; round < k; round++)
    {
        while (index < n && projects[index].capital <= w)
        {
            int profit = projects[index].profit;
            affordable.Enqueue(profit, -profit);
            index++;
        }

        if (affordable.Count == 0)
            break;

        w += affordable.Dequeue();
    }

    return w;
}
~~~
Time O(n log n + k log n), extra space O(n).

## 32. Minimum Cost to Hire K Workers — #857
**Pattern:** sort by wage/quality ratio. For each ratio, keep the k smallest qualities seen so far using a max-heap.
~~~csharp
public double MincostToHireWorkers(int[] quality, int[] wage, int k)
{
    int n = quality.Length;
    var workers = new (double ratio, int quality)[n];

    for (int i = 0; i < n; i++)
        workers[i] = ((double)wage[i] / quality[i], quality[i]);

    Array.Sort(workers, (a, b) =>
        a.ratio.CompareTo(b.ratio));

    var largestQuality = new PriorityQueue<int, int>();
    long qualitySum = 0;
    double answer = double.MaxValue;

    foreach (var worker in workers)
    {
        qualitySum += worker.quality;
        largestQuality.Enqueue(worker.quality, -worker.quality);

        if (largestQuality.Count > k)
            qualitySum -= largestQuality.Dequeue();

        if (largestQuality.Count == k)
            answer = Math.Min(answer, qualitySum * worker.ratio);
    }

    return answer;
}
~~~
Time O(n log n), extra space O(n). The current worker's ratio is the maximum ratio in the selected prefix, so it determines the common pay rate.

## 33. Furthest Building You Can Reach — #1642
**Pattern:** assign ladders to the largest climbs. When there are more climbs than ladders, pay bricks for the smallest climb.
~~~csharp
public int FurthestBuilding(int[] heights, int bricks, int ladders)
{
    var climbs = new PriorityQueue<int, int>();

    for (int i = 0; i < heights.Length - 1; i++)
    {
        int climb = heights[i + 1] - heights[i];
        if (climb <= 0) continue;

        climbs.Enqueue(climb, climb);

        if (climbs.Count > ladders)
            bricks -= climbs.Dequeue();

        if (bricks < 0)
            return i;
    }

    return heights.Length - 1;
}
~~~
Time O(n log L), where L is the number of positive climbs retained (bounded by ladders + 1); extra space O(ladders + 1).

## 34. Total Cost to Hire K Workers — #2462
**Pattern:** maintain a min-heap for the left candidate window and another for the right. Priority is (cost, original index) to implement the tie-break.
~~~csharp
public long TotalCost(int[] costs, int k, int candidates)
{
    var leftHeap = new PriorityQueue<int, (int cost, int index)>();
    var rightHeap = new PriorityQueue<int, (int cost, int index)>();

    int left = 0, right = costs.Length - 1;

    for (int i = 0; i < candidates && left <= right; i++)
    {
        leftHeap.Enqueue(left, (costs[left], left));
        left++;
    }

    for (int i = 0; i < candidates && left <= right; i++)
    {
        rightHeap.Enqueue(right, (costs[right], right));
        right--;
    }

    long total = 0;

    for (int hired = 0; hired < k; hired++)
    {
        bool takeLeft;

        if (rightHeap.Count == 0)
            takeLeft = true;
        else if (leftHeap.Count == 0)
            takeLeft = false;
        else
            takeLeft = leftHeap.Peek().cost <= rightHeap.Peek().cost;

        if (takeLeft)
        {
            int index = leftHeap.Dequeue();
            total += costs[index];

            if (left <= right)
            {
                leftHeap.Enqueue(left, (costs[left], left));
                left++;
            }
        }
        else
        {
            int index = rightHeap.Dequeue();
            total += costs[index];

            if (left <= right)
            {
                rightHeap.Enqueue(right, (costs[right], right));
                right--;
            }
        }
    }

    return total;
}
~~~
Time O((candidates + k) log candidates), extra space O(candidates).

## 35. Maximum Bags With Full Capacity of Rocks — #2279
**Pattern:** sort the number of additional rocks needed and fill the bags with the smallest deficits first.
~~~csharp
public int MaximumBags(int[] capacity, int[] rocks, int additionalRocks)
{
    int n = capacity.Length;
    int[] needed = new int[n];

    for (int i = 0; i < n; i++)
        needed[i] = capacity[i] - rocks[i];

    Array.Sort(needed);

    int full = 0;

    foreach (int deficit in needed)
    {
        if (deficit > additionalRocks) break;

        additionalRocks -= deficit;
        full++;
    }

    return full;
}
~~~
Time O(n log n), extra space O(n).

## P2 review
- Use the min-heap or max-heap that matches the proof.
- State what becomes eligible after each selection.
- For tie-sensitive problems, encode the tie-break in the priority.
- Use long for sums and products when constraints require it.
- Check .NET runtime support for PriorityQueue.

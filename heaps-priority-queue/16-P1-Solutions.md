# 16 — P1 Heap DSA Solutions in C#

## 11. Merge K Sorted Lists — #23
LeetCode provides the ListNode class. Time O(N log K), heap space O(K).
~~~csharp
public ListNode MergeKLists(ListNode[] lists)
{
    var heap = new PriorityQueue<ListNode, int>();
    foreach (ListNode node in lists)
        if (node != null) heap.Enqueue(node, node.val);

    ListNode dummy = new ListNode(0);
    ListNode tail = dummy;

    while (heap.Count > 0)
    {
        ListNode node = heap.Dequeue();
        if (node.next != null)
            heap.Enqueue(node.next, node.next.val);

        tail.next = node;
        tail = tail.next;
    }

    tail.next = null;
    return dummy.next;
}
~~~

## 12. Find Median from Data Stream — #295
~~~csharp
public class MedianFinder
{
    private readonly PriorityQueue<int, int> lower =
        new PriorityQueue<int, int>(
            Comparer<int>.Create((a, b) => b.CompareTo(a)));

    private readonly PriorityQueue<int, int> upper =
        new PriorityQueue<int, int>();

    public void AddNum(int num)
    {
        lower.Enqueue(num, num);
        int moved = lower.Dequeue();
        upper.Enqueue(moved, moved);

        if (upper.Count > lower.Count)
        {
            moved = upper.Dequeue();
            lower.Enqueue(moved, moved);
        }
    }

    public double FindMedian()
    {
        if (lower.Count > upper.Count)
            return lower.Peek();

        return ((double)lower.Peek() + upper.Peek()) / 2.0;
    }
}
~~~
The lower half has the same number of elements as upper, or exactly one extra.

## 13. Task Scheduler — #621
~~~csharp
public int LeastInterval(char[] tasks, int n)
{
    var frequency = new int[26];
    foreach (char task in tasks) frequency[task - 'A']++;

    var heap = new PriorityQueue<int, int>(
        Comparer<int>.Create((a, b) => b.CompareTo(a)));

    foreach (int count in frequency)
        if (count > 0) heap.Enqueue(count, count);

    int time = 0;
    while (heap.Count > 0)
    {
        var remaining = new List<int>();
        int executed = 0;

        for (int slot = 0; slot <= n && heap.Count > 0; slot++)
        {
            int count = heap.Dequeue() - 1;
            executed++;
            if (count > 0) remaining.Add(count);
        }

        foreach (int count in remaining)
            heap.Enqueue(count, count);

        time += heap.Count > 0 ? n + 1 : executed;
    }
    return time;
}
~~~

## 14. Reorganize String — #767
~~~csharp
public string ReorganizeString(string s)
{
    var frequency = new Dictionary<char, int>();
    foreach (char c in s)
        frequency[c] = frequency.TryGetValue(c, out int old) ? old + 1 : 1;

    var heap = new PriorityQueue<char, int>(
        Comparer<int>.Create((a, b) => b.CompareTo(a)));

    foreach (var pair in frequency)
        heap.Enqueue(pair.Key, pair.Value);

    var result = new System.Text.StringBuilder();
    char previous = '\\0';
    int previousCount = 0;

    while (heap.Count > 0)
    {
        char current = heap.Dequeue();
        result.Append(current);
        int currentCount = frequency[current] - 1;
        frequency[current] = currentCount;

        if (previousCount > 0)
            heap.Enqueue(previous, previousCount);

        previous = current;
        previousCount = currentCount;
    }

    return result.Length == s.Length ? result.ToString() : "";
}
~~~

## 15. Smallest Range Covering Elements from K Lists — #632
~~~csharp
public int[] SmallestRange(IList<IList<int>> nums)
{
    var heap = new PriorityQueue<(int value, int list, int index), int>();
    int currentMax = int.MinValue;

    for (int i = 0; i < nums.Count; i++)
    {
        if (nums[i].Count == 0) return Array.Empty<int>();
        int value = nums[i][0];
        heap.Enqueue((value, i, 0), value);
        currentMax = Math.Max(currentMax, value);
    }

    long bestWidth = long.MaxValue;
    int bestLeft = 0, bestRight = 0;

    while (heap.Count == nums.Count)
    {
        var item = heap.Dequeue();
        long width = (long)currentMax - item.value;

        if (width < bestWidth)
        {
            bestWidth = width;
            bestLeft = item.value;
            bestRight = currentMax;
        }

        int nextIndex = item.index + 1;
        if (nextIndex == nums[item.list].Count) break;

        int nextValue = nums[item.list][nextIndex];
        currentMax = Math.Max(currentMax, nextValue);
        heap.Enqueue((nextValue, item.list, nextIndex), nextValue);
    }

    return new int[] { bestLeft, bestRight };
}
~~~

## 16. Find K Pairs with Smallest Sums — #373
Assumes both arrays are sorted ascending. The visited set prevents duplicate index pairs.
~~~csharp
public IList<IList<int>> KSmallestPairs(int[] nums1, int[] nums2, int k)
{
    var answer = new List<IList<int>>();
    if (nums1.Length == 0 || nums2.Length == 0 || k <= 0) return answer;

    var heap = new PriorityQueue<(int i, int j), long>();
    var seen = new HashSet<(int, int)>();

    heap.Enqueue((0, 0), (long)nums1[0] + nums2[0]);
    seen.Add((0, 0));

    while (heap.Count > 0 && answer.Count < k)
    {
        var pair = heap.Dequeue();
        answer.Add(new List<int> { nums1[pair.i], nums2[pair.j] });

        int nextI = pair.i + 1;
        int nextJ = pair.j + 1;

        if (nextI < nums1.Length && seen.Add((nextI, pair.j)))
            heap.Enqueue((nextI, pair.j),
                (long)nums1[nextI] + nums2[pair.j]);

        if (nextJ < nums2.Length && seen.Add((pair.i, nextJ)))
            heap.Enqueue((pair.i, nextJ),
                (long)nums1[pair.i] + nums2[nextJ]);
    }
    return answer;
}
~~~

## 17. IPO — #502
~~~csharp
public int FindMaximizedCapital(int k, int w, int[] profits, int[] capital)
{
    int n = profits.Length;
    int[] order = new int[n];
    for (int i = 0; i < n; i++) order[i] = i;

    Array.Sort(order, (a, b) => capital[a].CompareTo(capital[b]));

    var available = new PriorityQueue<int, int>(
        Comparer<int>.Create((a, b) => b.CompareTo(a)));

    int index = 0;
    for (int step = 0; step < k; step++)
    {
        while (index < n && capital[order[index]] <= w)
        {
            int project = order[index++];
            available.Enqueue(profits[project], profits[project]);
        }

        if (available.Count == 0) break;
        w += available.Dequeue();
    }
    return w;
}
~~~

## 18. Maximum Number of Events That Can Be Attended — #1353
~~~csharp
public int MaxEvents(int[][] events)
{
    Array.Sort(events, (a, b) => a[0].CompareTo(b[0]));
    var ends = new PriorityQueue<int, int>();

    int day = 0, index = 0, attended = 0;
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

## 19. Minimum Number of Refueling Stops — #871
~~~csharp
public int MinRefuelStops(int target, int startFuel, int[][] stations)
{
    var fuels = new PriorityQueue<int, int>(
        Comparer<int>.Create((a, b) => b.CompareTo(a)));

    long reach = startFuel;
    int index = 0, stops = 0;

    while (reach < target)
    {
        while (index < stations.Length && stations[index][0] <= reach)
        {
            int fuel = stations[index][1];
            fuels.Enqueue(fuel, fuel);
            index++;
        }

        if (fuels.Count == 0) return -1;
        reach += fuels.Dequeue();
        stops++;
    }
    return stops;
}
~~~

## 20. Minimum Cost to Hire K Workers — #857
Sort by wage/quality ratio. Keep the K smallest quality values with a max-heap.
~~~csharp
public double MincostToHireWorkers(int[] quality, int[] wage, int k)
{
    int n = quality.Length;
    int[] order = new int[n];
    for (int i = 0; i < n; i++) order[i] = i;

    Array.Sort(order, (a, b) =>
        ((double)wage[a] / quality[a]).CompareTo((double)wage[b] / quality[b]));

    var qualities = new PriorityQueue<int, int>(
        Comparer<int>.Create((a, b) => b.CompareTo(a)));

    long qualitySum = 0;
    double answer = double.MaxValue;

    foreach (int i in order)
    {
        qualities.Enqueue(quality[i], quality[i]);
        qualitySum += quality[i];

        if (qualities.Count > k)
            qualitySum -= qualities.Dequeue();

        if (qualities.Count == k)
        {
            double ratio = (double)wage[i] / quality[i];
            answer = Math.Min(answer, ratio * qualitySum);
        }
    }
    return answer;
}
~~~

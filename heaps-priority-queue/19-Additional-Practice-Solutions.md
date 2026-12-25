# 19 — Additional Heap Practice Solutions: Questions 31–45

Questions 31–45 extend the 30 core LeetCode solutions. All examples use C#.

## 31–32. Implement Min-Heap and Max-Heap from Scratch
A reusable implementation is provided in [20 — Heap Implementation](20-Heap-Implementation.md). Use `BinaryHeap<int>` with `Comparer<int>.Default` for a min-heap and a reversed comparer for a max-heap.

~~~csharp
var minHeap = new BinaryHeap<int>(Comparer<int>.Default);
var maxHeap = new BinaryHeap<int>(
    Comparer<int>.Create((a, b) => b.CompareTo(a)));

foreach (int x in nums)
{
    minHeap.Push(x);
    maxHeap.Push(x);
}

int smallest = minHeap.Pop();
int largest = maxHeap.Pop();
~~~

## 33. Kth Smallest in an Unsorted Array
**Pattern:** size-K max-heap. The root is the largest among the K smallest values retained.
~~~csharp
public int KthSmallest(int[] nums, int k)
{
    var heap = new PriorityQueue<int, int>(
        Comparer<int>.Create((a, b) => b.CompareTo(a)));

    foreach (int value in nums)
    {
        heap.Enqueue(value, value);
        if (heap.Count > k)
            heap.Dequeue();
    }

    return heap.Peek();
}
~~~
Time O(n log k), space O(k). Assumes 1 <= k <= nums.Length. Duplicates count as separate elements.

## 34. Top K Frequent Words
**Pattern:** frequency map + bounded heap. The worst retained candidate is at the root: lower frequency first, and reverse lexicographic order for ties.
~~~csharp
public IList<string> TopKFrequent(string[] words, int k)
{
    var frequency = new Dictionary<string, int>();
    foreach (string word in words)
        frequency[word] = frequency.TryGetValue(word, out int old)
            ? old + 1 : 1;

    var comparer = Comparer<(int count, string word)>.Create((a, b) =>
    {
        int byCount = a.count.CompareTo(b.count);
        if (byCount != 0) return byCount;
        return string.CompareOrdinal(b.word, a.word);
    });

    var heap = new PriorityQueue<string, (int count, string word)>(comparer);

    foreach (var pair in frequency)
    {
        heap.Enqueue(pair.Key, (pair.Value, pair.Key));
        if (heap.Count > k)
            heap.Dequeue();
    }

    var answer = new List<string>();
    while (heap.Count > 0)
        answer.Add(heap.Dequeue());

    answer.Reverse();
    return answer;
}
~~~
Time O(n + u log k + k log k), where u is the number of distinct words. The final reverse produces frequency-descending, lexicographically-ascending order.

## 35. K Closest Numbers to a Target in a Sorted Array
**Pattern:** size-K max-heap by absolute distance. This straightforward version is O(n log k).
~~~csharp
public int[] FindKClosest(int[] nums, int k, int target)
{
    var comparer = Comparer<(long distance, int index)>.Create((a, b) =>
    {
        int byDistance = b.distance.CompareTo(a.distance);
        return byDistance != 0 ? byDistance : b.index.CompareTo(a.index);
    });

    var heap = new PriorityQueue<int, (long distance, int index)>(comparer);

    for (int i = 0; i < nums.Length; i++)
    {
        long distance = Math.Abs((long)nums[i] - target);
        heap.Enqueue(nums[i], (distance, i));
        if (heap.Count > k)
            heap.Dequeue();
    }

    var answer = new int[k];
    for (int i = 0; i < k; i++)
        answer[i] = heap.Dequeue();

    Array.Sort(answer);
    return answer;
}
~~~
Assumes 1 <= k <= nums.Length. For variants with a specific tie rule, use the exact rule in the problem statement.

## 36. Connect Ropes with Minimum Total Cost
This is the same greedy pattern as [Minimum Cost to Connect Sticks — P0 question 7](15-P0-Solutions.md).
~~~csharp
public long MinimumRopeCost(int[] lengths)
{
    var heap = new PriorityQueue<long, long>();
    foreach (int length in lengths)
        heap.Enqueue(length, length);

    long total = 0;
    while (heap.Count > 1)
    {
        long first = heap.Dequeue();
        long second = heap.Dequeue();
        long combined = first + second;
        total += combined;
        heap.Enqueue(combined, combined);
    }

    return total;
}
~~~
Time O(n log n), space O(n).

## 37. Smallest Value in a Running Stream
**Pattern:** min-heap. If only the running minimum is needed, a single variable is more space-efficient.
~~~csharp
public class RunningMinimum
{
    private readonly PriorityQueue<int, int> heap = new();

    public void Add(int value) => heap.Enqueue(value, value);

    public int GetMinimum()
    {
        if (heap.Count == 0)
            throw new InvalidOperationException("No values have been added.");

        return heap.Peek();
    }
}
~~~
Add: O(log n), query: O(1), storage: O(n).

## 38. Running Median
See [Find Median from Data Stream — P1 question 12](16-P1-Solutions.md). Maintain a max-heap for the lower half and a min-heap for the upper half. The lower half has either the same size or one extra item.

## 39. Job Sequencing with Deadlines and Profits
Assumption: every job takes one time unit, can be scheduled in any slot from 1 through its deadline, and earns profit only if completed by its deadline.
**Pattern:** sort by deadline, retain the best profits in a min-heap.
~~~csharp
public long MaxJobProfit(int[][] jobs)
{
    Array.Sort(jobs, (a, b) => a[0].CompareTo(b[0]));
    var selectedProfits = new PriorityQueue<int, int>();

    foreach (int[] job in jobs)
    {
        int deadline = job[0];
        int profit = job[1];

        if (deadline <= 0 || profit <= 0)
            continue;

        selectedProfits.Enqueue(profit, profit);
        if (selectedProfits.Count > deadline)
            selectedProfits.Dequeue();
    }

    long total = 0;
    while (selectedProfits.Count > 0)
        total += selectedProfits.Dequeue();

    return total;
}
~~~
Time O(n log n), space O(n). This is for unit-duration jobs; other scheduling models need different logic.

## 40. Top K Scores from a Stream
**Pattern:** size-K min-heap. Each score is inserted; when size exceeds K, discard the smallest retained score.
~~~csharp
public class TopKScores
{
    private readonly int k;
    private readonly PriorityQueue<int, int> heap = new();

    public TopKScores(int k)
    {
        if (k <= 0) throw new ArgumentOutOfRangeException(nameof(k));
        this.k = k;
    }

    public void AddScore(int score)
    {
        heap.Enqueue(score, score);
        if (heap.Count > k)
            heap.Dequeue();
    }

    public int[] GetTopScoresDescending()
    {
        var copy = new PriorityQueue<int, int>(
            Comparer<int>.Create((a, b) => b.CompareTo(a)));

        foreach (int score in heap.UnorderedItems.Select(x => x.Element))
            copy.Enqueue(score, score);

        var result = new int[copy.Count];
        for (int i = 0; i < result.Length; i++)
            result[i] = copy.Dequeue();

        return result;
    }
}
~~~
Add: O(log k). Returning a sorted snapshot: O(k log k). Heap enumeration is not assumed to be sorted.

## 41. Merge K Sorted Arrays
**Pattern:** min-heap of current heads. Each item records its value, source array and index.
~~~csharp
public int[] MergeKSortedArrays(int[][] arrays)
{
    var heap = new PriorityQueue<(int value, int array, int index), int>();
    int total = 0;

    for (int a = 0; a < arrays.Length; a++)
    {
        total += arrays[a].Length;
        if (arrays[a].Length > 0)
            heap.Enqueue((arrays[a][0], a, 0), arrays[a][0]);
    }

    var result = new int[total];
    int write = 0;

    while (heap.TryDequeue(out var item, out _))
    {
        result[write++] = item.value;
        int next = item.index + 1;

        if (next < arrays[item.array].Length)
        {
            int value = arrays[item.array][next];
            heap.Enqueue((value, item.array, next), value);
        }
    }

    return result;
}
~~~
Time O(N log K), space O(K), where N is total values and K is the number of arrays.

## 42. Kth Smallest Across K Sorted Lists
**Pattern:** multiway merge; stop after K removals.
~~~csharp
public int KthSmallestAcrossLists(IList<IList<int>> lists, int k)
{
    var heap = new PriorityQueue<(int value, int list, int index), int>();

    for (int i = 0; i < lists.Count; i++)
        if (lists[i].Count > 0)
            heap.Enqueue((lists[i][0], i, 0), lists[i][0]);

    for (int count = 1; count <= k; count++)
    {
        if (!heap.TryDequeue(out var item, out _))
            throw new ArgumentOutOfRangeException(nameof(k));

        if (count == k)
            return item.value;

        int next = item.index + 1;
        if (next < lists[item.list].Count)
        {
            int value = lists[item.list][next];
            heap.Enqueue((value, item.list, next), value);
        }
    }

    throw new ArgumentOutOfRangeException(nameof(k));
}
~~~
Time O(K log m) for K removals from m lists, plus O(m) initial insertion. Lists must be sorted.

## 43. Reorganize String
See [Reorganize String — P1 question 14](16-P1-Solutions.md). Do not reinsert the previously selected character until another character has been selected.

## 44. Minimum Number of Meeting Rooms
**Pattern:** sort by start time and maintain active meeting end times in a min-heap.
~~~csharp
public int MinMeetingRooms(int[][] intervals)
{
    if (intervals.Length == 0) return 0;

    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));
    var ends = new PriorityQueue<int, int>();
    int answer = 0;

    foreach (int[] meeting in intervals)
    {
        while (ends.Count > 0 && ends.Peek() <= meeting[0])
            ends.Dequeue();

        ends.Enqueue(meeting[1], meeting[1]);
        answer = Math.Max(answer, ends.Count);
    }

    return answer;
}
~~~
Time O(n log n), space O(n). A room can be reused when an earlier meeting ends exactly at the next start time.

## 45. Dijkstra Shortest Paths
**Pattern:** min-priority queue by tentative distance. Assumes non-negative edge weights.
~~~csharp
public long[] Dijkstra(List<(int to, int weight)>[] graph, int source)
{
    int n = graph.Length;
    var distance = new long[n];
    Array.Fill(distance, long.MaxValue);
    distance[source] = 0;

    var heap = new PriorityQueue<int, long>();
    heap.Enqueue(source, 0);

    while (heap.TryDequeue(out int node, out long currentDistance))
    {
        if (currentDistance != distance[node])
            continue;

        foreach (var edge in graph[node])
        {
            long candidate = currentDistance + edge.weight;
            if (candidate < distance[edge.to])
            {
                distance[edge.to] = candidate;
                heap.Enqueue(edge.to, candidate);
            }
        }
    }

    return distance;
}
~~~
Time O((V + E) log V) with a binary heap, excluding graph construction. Do not use Dijkstra with negative edge weights.

## Final practice advice
- Solve 31–45 after P0 and P1 are comfortable.
- Explain what each heap element and priority represent.
- State the invariant that makes the root the next correct choice.
- Test empty input, duplicates, ties, K boundaries and integer overflow.

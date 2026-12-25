# 16 — Reusable Greedy Templates in C#

## 1. Sort + scan by finish time
~~~csharp
Array.Sort(intervals, (a, b) => a[1].CompareTo(b[1]));

int count = 0;
int lastEnd = int.MinValue;

foreach (int[] interval in intervals)
{
    if (interval[0] >= lastEnd)
    {
        count++;
        lastEnd = interval[1];
    }
}
~~~
Use the correct endpoint comparison for the problem.

## 2. Two pointers after sorting
~~~csharp
Array.Sort(nums);
int left = 0, right = nums.Length - 1;

while (left <= right)
{
    if (CanPair(nums[left], nums[right]))
        left++;

    right--;
}
~~~

## 3. Farthest reachable index
~~~csharp
int farthest = 0;

for (int i = 0; i < nums.Length; i++)
{
    if (i > farthest)
        return false;

    farthest = Math.Max(farthest, i + nums[i]);
}
~~~

## 4. Jump Game II range expansion
~~~csharp
int jumps = 0, currentEnd = 0, farthest = 0;

for (int i = 0; i < nums.Length - 1; i++)
{
    farthest = Math.Max(farthest, i + nums[i]);

    if (i == currentEnd)
    {
        jumps++;
        currentEnd = farthest;
    }
}
~~~
The standard version assumes the final index is reachable.

## 5. Greedy frequency allocation
~~~csharp
var used = new HashSet<int>();
int deletions = 0;

foreach (int originalCount in frequency)
{
    int count = originalCount;

    while (count > 0 && !used.Add(count))
    {
        count--;
        deletions++;
    }
}
~~~

## 6. Min-heap / max-heap
~~~csharp
var minHeap = new PriorityQueue<int, int>();
minHeap.Enqueue(value, value);

var maxHeap = new PriorityQueue<int, int>();
maxHeap.Enqueue(value, -value);
~~~

## 7. Sort + max-heap replacement
~~~csharp
Array.Sort(items, (a, b) => a.deadline.CompareTo(b.deadline));

var selected = new PriorityQueue<int, int>();
int total = 0;

foreach (var item in items)
{
    total += item.duration;
    selected.Enqueue(item.duration, -item.duration);

    if (total > item.deadline)
        total -= selected.Dequeue();
}
~~~

## 8. Last occurrence / partition boundary
~~~csharp
int[] last = new int[26];

for (int i = 0; i < s.Length; i++)
    last[s[i] - 'a'] = i;

int end = 0, start = 0;

for (int i = 0; i < s.Length; i++)
{
    end = Math.Max(end, last[s[i] - 'a']);

    if (i == end)
    {
        // Current partition is [start, end].
        start = i + 1;
    }
}
~~~

## 9. Monotonic stack
~~~csharp
var stack = new List<char>();

foreach (char ch in s)
{
    while (stack.Count > 0 &&
           stack[stack.Count - 1] > ch &&
           CanRemovePrevious(stack[stack.Count - 1]))
    {
        stack.RemoveAt(stack.Count - 1);
    }

    stack.Add(ch);
}
~~~

## 10. C# APIs to remember
- Array.Sort(array)
- Array.Sort(array, comparison)
- List<T>.Insert(index, item)
- Dictionary<TKey,TValue>.TryGetValue
- SortedDictionary<TKey,TValue>
- HashSet<T>.Add
- PriorityQueue<TElement,TPriority>
- LinkedList<T>.AddFirst / AddLast
- Math.Min / Math.Max
- Array.Fill

## Runtime note
PriorityQueue<TElement,TPriority> is built into .NET 6+. If the assessment runtime is older, use a custom binary heap or an available approved alternative. Keep method signatures exactly as provided by the judge.

# 16 — P2 Hashing and Design Solutions (C#)

These questions combine hashing with linked lists, arrays, binary search, stacks or version history. Implement each class separately as required by LeetCode.

## 31. LRU Cache — #146 | O(1) average per operation
Use a dictionary for key lookup and a doubly linked list for recency order. The most recently used item stays at the front.

~~~csharp
public class LRUCache
{
    private readonly int capacity;
    private readonly Dictionary<int, LinkedListNode<(int Key, int Value)>> map;
    private readonly LinkedList<(int Key, int Value)> order;

    public LRUCache(int capacity)
    {
        this.capacity = capacity;
        map = new Dictionary<int, LinkedListNode<(int, int)>>();
        order = new LinkedList<(int, int)>();
    }

    public int Get(int key)
    {
        if (!map.TryGetValue(key, out var node)) return -1;

        order.Remove(node);
        order.AddFirst(node);
        return node.Value.Value;
    }

    public void Put(int key, int value)
    {
        if (capacity <= 0) return;

        if (map.TryGetValue(key, out var existing))
        {
            existing.Value = (key, value);
            order.Remove(existing);
            order.AddFirst(existing);
            return;
        }

        if (map.Count == capacity)
        {
            var leastRecent = order.Last;
            map.Remove(leastRecent.Value.Key);
            order.RemoveLast();
        }

        var node = new LinkedListNode<(int Key, int Value)>((key, value));
        order.AddFirst(node);
        map[key] = node;
    }
}
~~~

## 32. Insert Delete GetRandom O(1) — #380
Store values in a List and value -> index in a Dictionary. For removal, swap the target with the last element, update the moved element's index, then remove the last slot.

~~~csharp
public class RandomizedSet
{
    private readonly List<int> values = new List<int>();
    private readonly Dictionary<int, int> index = new Dictionary<int, int>();
    private readonly Random random = new Random();

    public bool Insert(int val)
    {
        if (index.ContainsKey(val)) return false;
        index[val] = values.Count;
        values.Add(val);
        return true;
    }

    public bool Remove(int val)
    {
        if (!index.TryGetValue(val, out int position)) return false;

        int lastValue = values[values.Count - 1];
        values[position] = lastValue;
        index[lastValue] = position;

        values.RemoveAt(values.Count - 1);
        index.Remove(val);
        return true;
    }

    public int GetRandom()
    {
        return values[random.Next(values.Count)];
    }
}
~~~
GetRandom assumes the collection is non-empty, as guaranteed by the problem's call conditions.

## 33. Design HashMap — #706
This simple implementation uses separate chaining. It is intended to demonstrate bucket collisions and is not a production-grade hash map.

~~~csharp
public class MyHashMap
{
    private const int BucketCount = 1009;
    private readonly List<(int Key, int Value)>[] buckets;

    public MyHashMap()
    {
        buckets = new List<(int, int)>[BucketCount];
    }

    private int GetBucket(int key) => key % BucketCount;

    public void Put(int key, int value)
    {
        int bucket = GetBucket(key);
        if (buckets[bucket] == null) buckets[bucket] = new List<(int, int)>();

        for (int i = 0; i < buckets[bucket].Count; i++)
        {
            if (buckets[bucket][i].Key == key)
            {
                buckets[bucket][i] = (key, value);
                return;
            }
        }
        buckets[bucket].Add((key, value));
    }

    public int Get(int key)
    {
        var list = buckets[GetBucket(key)];
        if (list == null) return -1;
        foreach (var pair in list)
            if (pair.Key == key) return pair.Value;
        return -1;
    }

    public void Remove(int key)
    {
        var list = buckets[GetBucket(key)];
        if (list == null) return;
        for (int i = 0; i < list.Count; i++)
            if (list[i].Key == key)
            {
                list.RemoveAt(i);
                return;
            }
    }
}
~~~
LeetCode #706 keys are non-negative, so this modulo is valid for its constraints.

## 34. Design HashSet — #705
Direct addressing is suitable because the problem bounds keys from 0 through 1,000,000.

~~~csharp
public class MyHashSet
{
    private readonly bool[] present = new bool[1000001];

    public void Add(int key) => present[key] = true;
    public void Remove(int key) => present[key] = false;
    public bool Contains(int key) => present[key];
}
~~~

## 35. Random Pick Index — #398 | Reservoir sampling
This returns a uniformly random index among all positions containing target without storing every index.

~~~csharp
public class Solution
{
    private readonly int[] nums;
    private readonly Random random = new Random();

    public Solution(int[] nums)
    {
        this.nums = nums;
    }

    public int Pick(int target)
    {
        int answer = -1, seen = 0;
        for (int i = 0; i < nums.Length; i++)
        {
            if (nums[i] != target) continue;
            seen++;
            if (random.Next(seen) == 0) answer = i;
        }
        return answer;
    }
}
~~~

## 36. Time Based Key-Value Store — #981
For each key, timestamps are increasing. Store a list of (timestamp, value) pairs and binary-search the latest timestamp not greater than the requested time.

~~~csharp
public class TimeMap
{
    private readonly Dictionary<string, List<(int Time, string Value)>> map =
        new Dictionary<string, List<(int, string)>>();

    public void Set(string key, string value, int timestamp)
    {
        if (!map.ContainsKey(key))
            map[key] = new List<(int, string)>();
        map[key].Add((timestamp, value));
    }

    public string Get(string key, int timestamp)
    {
        if (!map.TryGetValue(key, out var list)) return "";

        int left = 0, right = list.Count - 1;
        string answer = "";

        while (left <= right)
        {
            int mid = left + (right - left) / 2;
            if (list[mid].Time <= timestamp)
            {
                answer = list[mid].Value;
                left = mid + 1;
            }
            else right = mid - 1;
        }
        return answer;
    }
}
~~~

## 37. Snapshot Array — #1146
Store only changes for each index. For each index, its history contains sorted (snapId, value) pairs. Binary-search the last pair with snapId <= requested snap_id.

~~~csharp
public class SnapshotArray
{
    private readonly List<(int SnapId, int Value)>[] history;
    private int snapId;

    public SnapshotArray(int length)
    {
        history = new List<(int, int)>[length];
        for (int i = 0; i < length; i++)
            history[i] = new List<(int, int)> { (0, 0) };
    }

    public void Set(int index, int val)
    {
        var list = history[index];
        if (list[list.Count - 1].SnapId == snapId)
            list[list.Count - 1] = (snapId, val);
        else
            list.Add((snapId, val));
    }

    public int Snap()
    {
        return snapId++;
    }

    public int Get(int index, int snap_id)
    {
        var list = history[index];
        int left = 0, right = list.Count - 1;
        int answer = 0;

        while (left <= right)
        {
            int mid = left + (right - left) / 2;
            if (list[mid].SnapId <= snap_id)
            {
                answer = list[mid].Value;
                left = mid + 1;
            }
            else right = mid - 1;
        }
        return answer;
    }
}
~~~

## 38. Maximum Frequency Stack — #895
Track the frequency of each value and a stack for each frequency. Pop from the highest frequency; stack order resolves ties by recency.

~~~csharp
public class FreqStack
{
    private readonly Dictionary<int, int> frequency = new Dictionary<int, int>();
    private readonly Dictionary<int, Stack<int>> groups = new Dictionary<int, Stack<int>>();
    private int maxFrequency;

    public void Push(int val)
    {
        int f = frequency.TryGetValue(val, out int old) ? old + 1 : 1;
        frequency[val] = f;

        if (!groups.ContainsKey(f)) groups[f] = new Stack<int>();
        groups[f].Push(val);
        maxFrequency = Math.Max(maxFrequency, f);
    }

    public int Pop()
    {
        int value = groups[maxFrequency].Pop();
        frequency[value]--;

        if (groups[maxFrequency].Count == 0)
            maxFrequency--;

        return value;
    }
}
~~~

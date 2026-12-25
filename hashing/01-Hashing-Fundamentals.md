# 01 — Hashing Fundamentals

## 1. What is hashing?
Hashing maps a key to an internal location so a data structure can usually find, insert or remove that key quickly. In C#, the most common hash-based collections are HashSet<T> and Dictionary<TKey,TValue>.

Typical average-case operation time is O(1). Collisions are possible, so worst-case performance can be worse. Do not describe every hash operation as guaranteed O(1).

## 2. HashSet vs Dictionary

| Structure | Stores | Main question |
|---|---|---|
| HashSet<T> | Unique values | Have I seen this value? |
| Dictionary<TKey,TValue> | Unique keys with values | What information is stored for this key? |

Examples:
- Contains Duplicate: HashSet.
- Character frequency: Dictionary or frequency array.
- Two Sum: Dictionary from value to index.
- Subarray Sum Equals K: Dictionary from prefix sum to its frequency.

## 3. Basic examples
~~~csharp
var seen = new HashSet<int>();
seen.Add(10);
seen.Add(10); // duplicate is ignored
bool exists = seen.Contains(10);
seen.Remove(10);

var map = new Dictionary<string, int>();
map["apple"] = 3;
map["apple"]++;
bool found = map.TryGetValue("apple", out int count);
~~~

## 4. Why TryGetValue?
~~~csharp
if (map.TryGetValue(key, out int value))
{
    // Key exists; value is available.
}
else
{
    // Key does not exist.
}
~~~
TryGetValue performs lookup and returns the value without requiring a separate ContainsKey lookup.

## 5. Frequency map
~~~csharp
var frequency = new Dictionary<int, int>();
foreach (int x in nums)
{
    if (frequency.TryGetValue(x, out int count))
        frequency[x] = count + 1;
    else
        frequency[x] = 1;
}
~~~

## 6. Hashing and equality
Hash-based collections use equality and hash codes. For built-in primitive types and strings, normal equality is usually suitable. For custom classes, implement Equals and GetHashCode consistently, or provide an IEqualityComparer<T>.

Two equal objects must have equal hash codes. Equal hash codes do not prove that two objects are equal.

## 7. Common use cases
- Membership and duplicate detection.
- Frequency and occurrence counts.
- Value-to-index lookup.
- Grouping items by a canonical key.
- Prefix-sum counts and earliest prefix indices.
- Cache and data-structure design.

## 8. When hashing is not the answer
- If data is sorted and binary search is simpler, use binary search.
- If a fixed small alphabet is guaranteed, an array may be simpler and faster than a dictionary.
- If order is required, HashSet and Dictionary do not provide a problem-specific sorted order. Sort the result or use an ordered structure.
- If memory is severely limited, compare the space cost with a sorting-based approach.

## 9. Must remember
1. HashSet stores unique values.
2. Dictionary stores key-value pairs; keys are unique.
3. Use TryGetValue for lookup.
4. A frequency map counts how often a key occurs.
5. Hash operations are average O(1), not an unconditional guarantee.
6. Negative values are valid dictionary keys.

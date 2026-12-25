# 02 — HashSet and Dictionary in C#

## 1. HashSet<T>
~~~csharp
var numbers = new HashSet<int> { 2, 4, 6 };
numbers.Add(4);              // returns false: already present
numbers.Add(8);              // returns true
bool hasSix = numbers.Contains(6);
numbers.Remove(2);
int uniqueCount = numbers.Count;
~~~

Useful methods: Add, Contains, Remove, Clear and Count.

## 2. Dictionary<TKey,TValue>
~~~csharp
var marks = new Dictionary<string, int>();
marks.Add("Asha", 90);
marks["Ravi"] = 85;          // insert or update
marks["Asha"] = 95;          // update existing key

if (marks.TryGetValue("Ravi", out int score))
    Console.WriteLine(score);

bool hasKey = marks.ContainsKey("Asha");
marks.Remove("Ravi");
~~~
Dictionary keys must be unique. Adding an already-existing key with Add throws an exception; indexer assignment updates it.

## 3. Build a frequency dictionary
~~~csharp
public Dictionary<int, int> BuildFrequency(int[] nums)
{
    var frequency = new Dictionary<int, int>();
    foreach (int x in nums)
    {
        if (frequency.TryGetValue(x, out int count))
            frequency[x] = count + 1;
        else
            frequency[x] = 1;
    }
    return frequency;
}
~~~

## 4. Case-insensitive string keys
~~~csharp
var users = new HashSet<string>(StringComparer.OrdinalIgnoreCase);
users.Add("Vivek");
bool exists = users.Contains("VIVEK");
~~~
For algorithmic exact string matching, StringComparer.Ordinal is generally the clearest choice. Use OrdinalIgnoreCase only when the problem explicitly says case should be ignored.

## 5. Remove duplicates while preserving input order
A HashSet alone does not promise the order needed by the problem. Use a set for membership and a List for output order.
~~~csharp
var seen = new HashSet<int>();
var answer = new List<int>();
foreach (int x in nums)
    if (seen.Add(x))
        answer.Add(x);
~~~

## 6. Dictionary with tuple keys
~~~csharp
var counts = new Dictionary<(int, int), int>();
var key = (row, column);
counts[key] = counts.TryGetValue(key, out int old) ? old + 1 : 1;
~~~
Tuple keys are useful when a state is made from multiple values.

## 7. Common mistakes
- Using Add when the key may already exist.
- Accessing map[key] before confirming the key exists.
- Assuming HashSet iteration order is sorted.
- Forgetting to update a count after a match.
- Using a mutable object as a key and then changing fields used by its hash code.
- Forgetting a comparer when case-insensitive matching is required.

## 8. Complexity
Average expected time for Add, Remove, Contains and TryGetValue is O(1). Storage is O(n) for n distinct keys.

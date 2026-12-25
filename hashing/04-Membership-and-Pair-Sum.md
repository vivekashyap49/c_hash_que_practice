# 04 — Membership, Duplicate Detection and Pair Sums

## 1. Contains Duplicate — #217
Insert each number into a HashSet. If Add returns false, the number was already seen.

~~~csharp
public bool ContainsDuplicate(int[] nums)
{
    var seen = new HashSet<int>();
    foreach (int x in nums)
        if (!seen.Add(x)) return true;
    return false;
}
~~~

## 2. Two Sum — #1
For each value x, search for target - x among previously visited values. Store value -> index in a dictionary.

~~~csharp
public int[] TwoSum(int[] nums, int target)
{
    var indexByValue = new Dictionary<int, int>();
    for (int i = 0; i < nums.Length; i++)
    {
        int needed = target - nums[i];
        if (indexByValue.TryGetValue(needed, out int previous))
            return new int[] { previous, i };
        indexByValue[nums[i]] = i;
    }
    return Array.Empty<int>();
}
~~~
This naturally uses two different indices because the current element is added only after the lookup.

## 3. Contains Duplicate II — #219
Store the most recent index for each number. A duplicate is close enough when currentIndex - previousIndex <= k.

## 4. Intersection of Two Arrays — #349
Use a HashSet for the first array. While scanning the second array, remove a matching value from the set and append it to the answer. Removing prevents duplicate output.

## 5. Intersection of Two Arrays II — #350
Use a frequency dictionary for the first array. When a value from the second array has positive remaining count, add it to the answer and decrement the count.

## 6. 4Sum II — #454
Store frequencies of all pair sums from arrays A and B. For every pair from C and D, look up the opposite sum. This changes an O(n^4) brute-force approach to O(n^2) expected time.

## 7. Check If N and Its Double Exist — #1346
Maintain values already seen. For current x, check whether 2*x or x/2 (when x is even) is already present. Use long for 2*x to avoid integer overflow.

## 8. Pair-sum checklist
- Must the pair use different indices?
- Can values repeat?
- Do you need one pair, all pairs or a count?
- Is output order relevant?
- Can target - x or 2*x overflow the integer type?

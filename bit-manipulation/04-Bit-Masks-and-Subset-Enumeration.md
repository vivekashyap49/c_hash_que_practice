# 04 — Bit Masks and Subset Enumeration

A bitmask stores a set of choices in an integer. Bit i indicates whether item i is selected.

## 1. Basic mask operations
For an item at index i:
~~~csharp
int bit = 1 << i;

// Is selected?
bool selected = (mask & bit) != 0;

// Add to set
mask |= bit;

// Remove from set
mask &= ~bit;

// Toggle membership
mask ^= bit;
~~~

## 2. Enumerate all subsets
For n elements, masks from 0 to (1 << n) - 1 represent all subsets.
~~~csharp
public IList<IList<int>> Subsets(int[] nums)
{
    int n = nums.Length;
    var result = new List<IList<int>>();

    for (int mask = 0; mask < (1 << n); mask++)
    {
        var subset = new List<int>();

        for (int i = 0; i < n; i++)
        {
            if ((mask & (1 << i)) != 0)
                subset.Add(nums[i]);
        }

        result.Add(subset);
    }

    return result;
}
~~~
Time O(n × 2^n), output space O(n × 2^n).

## 3. Enumerate submasks of a mask
~~~csharp
for (int sub = mask; ; sub = (sub - 1) & mask)
{
    // Process sub.
    if (sub == 0) break;
}
~~~
This includes mask and zero. The break is important; otherwise the loop cycles.

## 4. Count selected elements in a mask
~~~csharp
int count = 0;
int x = mask;

while (x != 0)
{
    x &= x - 1;
    count++;
}
~~~

## 5. Test whether a mask has exactly one bit
~~~csharp
bool exactlyOne = mask != 0 && (mask & (mask - 1)) == 0;
~~~

## 6. Mask DP
A DP state such as `dp[mask]` stores the best result after selecting exactly the elements represented by mask. It is useful when:
- n is small.
- The state depends on the selected subset, not just the current index.
- A transition adds one unselected item.

Example transition:
~~~csharp
int nextMask = mask | (1 << i);
~~~

## 7. Complexity warning
There are 2^n masks:
- n = 10 → 1,024
- n = 15 → 32,768
- n = 20 → 1,048,576
- n = 25 → 33,554,432

An O(n × 2^n) algorithm becomes expensive quickly. Check memory and time constraints before using mask enumeration.

## 8. C# mask safety
- `1 << i` uses a 32-bit signed integer.
- For 32-bit unsigned masks use `1u << i`.
- For up to 64 bits use `1UL << i`.
- Do not use `1 << n` when n may be 31 or more.
- A `ulong` mask supports up to 64 bit positions, but enumerating all 2^64 masks is not feasible.

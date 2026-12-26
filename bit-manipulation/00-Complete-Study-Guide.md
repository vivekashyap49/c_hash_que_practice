# 00 — Complete Bit Manipulation Study Guide (C#)

A practical guide to understanding binary representation, bitwise operators and common DSA patterns in C#. Read this before solving the 50-question roadmap.

## 1. What is bit manipulation?

Computers represent integers using bits (0 or 1). Bit manipulation means directly inspecting or changing those bits using AND, OR, XOR, NOT and shift operations.

For an 8-bit illustration:
- 5 = 00000101
- 6 = 00000110
- 5 AND 6 = 00000100 = 4
- 5 OR 6 = 00000111 = 7
- 5 XOR 6 = 00000011 = 3

Bit positions start at zero from the right. The rightmost bit is the least significant bit (LSB).

## 2. Operators you must know

| Operator | Meaning | Main use |
|---|---|---|
| & | AND | Check or clear bits |
| \| | OR | Set bits / combine flags |
| ^ | XOR | Toggle bits / cancel equal pairs |
| ~ | NOT | Flip every bit in the fixed-width type |
| << | Left shift | Move bits left |
| >> | Arithmetic right shift for signed values | Preserve sign |
| >>> | Unsigned right shift (C# 11+) | Shift in zeroes |

Truth table:

| A | B | A & B | A \| B | A ^ B |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

Remember: & and | are bitwise operators; && and || are short-circuit logical operators for booleans.

## 3. Check, set, clear and toggle a bit

For bit position i, build a mask with only that bit set.

~~~csharp
uint mask = 1u << i;

// Check
bool isSet = (n & mask) != 0;

// Set
n |= mask;

// Clear
n &= ~mask;

// Toggle
n ^= mask;
~~~

Use a type wide enough for the bit position. For a 64-bit mask, use 1UL << i. Check that i is in range before shifting.

## 4. Essential identities

| Expression | Meaning |
|---|---|
| x ^ x | 0 |
| x ^ 0 | x |
| x & 0 | 0 |
| x \| 0 | x |
| x & (x - 1) | Removes the lowest set bit |
| x & -x | Isolates the lowest set bit (two's-complement arithmetic) |
| x > 0 && (x & (x - 1)) == 0 | Positive power-of-two test |

XOR is commutative and associative, so equal pairs cancel regardless of order. This is why XOR can find one unique value when every other value occurs exactly twice.

## 5. Count set bits

### Brian Kernighan's algorithm

~~~csharp
public int CountSetBits(uint n)
{
    int count = 0;

    while (n != 0)
    {
        n &= n - 1;
        count++;
    }

    return count;
}
~~~

Each loop removes one set bit. Time is O(number of set bits), space O(1).

### Count bits for every number from 0 to n

~~~csharp
public int[] CountBits(int n)
{
    int[] dp = new int[n + 1];

    for (int i = 1; i <= n; i++)
        dp[i] = dp[i >> 1] + (i & 1);

    return dp;
}
~~~

This is a small DP recurrence: remove the last bit, then add one if the last bit was set.

## 6. XOR and prefix XOR

For a range [l,r], define prefix[0] = 0 and prefix[i+1] = prefix[i] XOR nums[i].

Then:

XOR(l..r) = prefix[r+1] ^ prefix[l]

For counting subarrays with XOR k:
- Let current prefix XOR be p.
- A previous prefix q forms a matching subarray when p XOR q = k.
- Therefore q = p XOR k.
- Use a frequency dictionary of previous prefix XOR values.

Use a frequency map for counting, and the first index of each prefix for longest-subarray problems.

## 7. Bitmasks and subsets

A bitmask represents a subset. Bit i is 1 when item i is selected.

For n items, there are 2^n masks:
~~~csharp
for (int mask = 0; mask < (1 << n); mask++)
{
    for (int bit = 0; bit < n; bit++)
    {
        if ((mask & (1 << bit)) != 0)
        {
            // Item bit is included.
        }
    }
}
~~~

This is useful when n is small. O(n × 2^n) becomes expensive quickly; always check constraints.

To enumerate all submasks of mask:
~~~csharp
for (int sub = mask; ; sub = (sub - 1) & mask)
{
    // Process sub, including zero.
    if (sub == 0) break;
}
~~~

The break after zero is essential.

## 8. Binary trie for maximum XOR

A binary trie stores values from the most significant relevant bit to the least significant bit.

To maximize XOR with a query value:
1. At each bit, prefer the opposite bit in the trie.
2. If it exists, that bit in the XOR result becomes 1.
3. Otherwise follow the matching bit.
4. Continue to the least significant bit.

For fixed 31-bit non-negative values, one insertion/query takes O(31), which is O(1) for fixed width.

## 9. Recognize the pattern

| Problem clue | Technique |
|---|---|
| Every value occurs twice except one | XOR all values |
| Every value occurs three times except one | Count bits modulo 3 / state masks |
| Exactly two values are unique | Total XOR + one differing bit |
| Many XOR range queries | Prefix XOR |
| Count subarrays with XOR k | Prefix XOR + frequency map |
| Minimum/maximum XOR pair | Binary trie |
| Small set of choices | Bitmask / subset enumeration |
| Count differing bits | Popcount of XOR |
| Check power of two/four | Lowest-set-bit identity + position mask |
| Maximize OR after one operation | Prefix/suffix OR |
| Distinct ORs of all subarrays | Maintain OR states ending at each index |
| Place bits while preserving a mask | Greedy bit placement |

## 10. C# signed and unsigned types

| Type | Width | Use |
|---|---:|---|
| int | 32-bit signed | Most LeetCode integer problems |
| uint | 32-bit unsigned | All 32 bits as a bit pattern |
| long | 64-bit signed | Large sums and results |
| ulong | 64-bit unsigned | 64-bit masks and shifts |

Important:
- ~5 is -6 for a 32-bit signed int.
- int >> k preserves the sign bit.
- uint >> k shifts in zeroes.
- In C#, shift counts are masked: lower 5 bits for 32-bit types and lower 6 bits for 64-bit types. Thus shifting an int by 32 behaves like shifting by 0.
- 1 << 31 is negative; use 1u << 31 when an unsigned top-bit mask is intended.
- Cast before shifting when a 64-bit result is required: (long)value << k.

## 11. Common mistakes

1. Confusing bitwise operators with boolean operators.
2. Forgetting that bit positions start at zero.
3. Assuming ~n is a positive complement.
4. Using 1 << 32 to build a 32-bit all-ones mask.
5. Ignoring the sign bit or using signed right shift for unsigned data.
6. Using XOR cancellation without checking multiplicities.
7. Enumerating 2^n subsets when n is too large.
8. Forgetting to process the zero submask and then break.
9. Using an int where a result can exceed 32 bits.
10. Assuming a bit-pattern check validates the full Unicode standard.

## 12. Recommended practice order

- **P0:** Operators, XOR cancellation, popcount, power-of-two, missing number and reverse bits.
- **P1:** Bit-state counting, carry, prefix XOR, greedy bit placement and per-bit counting.
- **P2:** Binary tries, 2D prefix XOR, subarray XOR and pairwise bit counting.
- **P3:** OR-state compression, UTF-8 byte patterns, excellent pairs and 64-bit bit placement.

For each question, explain the identity, state the constraints, dry-run a binary example, test edge cases and state time/space complexity. Adapt the LeetCode method signature to the exact HackerRank/PRA wrapper.

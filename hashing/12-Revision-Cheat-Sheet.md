# 12 — Hashing Revision Cheat Sheet

## C# collections
~~~csharp
var set = new HashSet<int>();
bool added = set.Add(5);
bool exists = set.Contains(5);

var map = new Dictionary<int, int>();
map[5] = map.TryGetValue(5, out int old) ? old + 1 : 1;
bool found = map.TryGetValue(5, out int value);
~~~

## Pattern recognition

| Problem clue | Pattern |
|---|---|
| Have I seen this value? | HashSet |
| How many times did it occur? | Frequency dictionary |
| Find complement for target | Value -> index map |
| Group anagrams | Canonical key |
| One-to-one mapping | Two maps |
| Count subarrays with sum K | Prefix frequency |
| Longest subarray with sum K | Earliest prefix index |
| Equal zeroes and ones | Transform 0 to -1 |
| Divisible subarray | Prefix remainder |
| Top K frequency | Buckets or heap |
| Longest consecutive values | HashSet sequence starts |
| O(1) cache operations | Dictionary + linked list |

## Prefix sum formulas
- Current prefix = P
- Subarray sum K needs previous prefix P-K
- Divisible by K: equal prefix remainders
- Window length from previous index j to current i = i-j
- Initialize count map with 0 -> 1 for count problems.
- Initialize earliest-index map with 0 -> -1 for longest problems.

## Critical distinction
| Requirement | Store |
|---|---|
| Count all matching subarrays | Frequency |
| Longest matching subarray | Earliest index |
| Most recent nearby duplicate | Latest index |
| Membership only | HashSet |

## Complexity
- HashSet / Dictionary lookup: O(1) average expected.
- Build frequency: O(n) expected.
- Two Sum: O(n) expected.
- Longest Consecutive: O(n) expected.
- Prefix-sum count: O(n) expected.
- Group anagrams by sorting: O(n*k log k) for n words of length k.
- Top K via buckets: O(n) time and O(n) space.

## Before submitting
1. Check whether values can be negative.
2. Use long for potentially large prefix sums.
3. Decide whether the question asks count, longest or shortest.
4. Keep earliest index for longest subarray.
5. Normalize negative modulo.
6. Do not use array reference equality as sequence equality.
7. Check integer overflow in complements and doubled values.
8. Confirm whether output order matters.

# 12 — Bit Manipulation Revision Cheat Sheet

## Operators

| Operator | Meaning |
|---|---|
| `&` | AND: 1 only if both bits are 1 |
| `|` | OR: 1 if either bit is 1 |
| `^` | XOR: 1 if bits differ |
| `~` | NOT: flip every bit |
| `<<` | Left shift |
| `>>` | Signed arithmetic right shift |
| `>>>` | Unsigned right shift (C# 11+) |

## Must-remember identities

- `x ^ x = 0`
- `x ^ 0 = x`
- `x & 0 = 0`
- `x | 0 = x`
- `x & (x - 1)` removes the lowest set bit.
- `x & -x` isolates the lowest set bit.
- `n > 0 && (n & (n - 1)) == 0` checks power of two.
- Popcount of `a ^ b` gives Hamming distance.

## Set / clear / toggle / check

~~~csharp
int mask = 1 << i;

bool check = (n & mask) != 0;
n |= mask;       // set
n &= ~mask;      // clear
n ^= mask;       // toggle
~~~

## XOR patterns

| Problem clue | Technique |
|---|---|
| Every element twice except one | XOR all values |
| One missing from 0..n | XOR indices and values |
| Two unique values | XOR total, split by a differing bit |
| Range XOR queries | Prefix XOR |
| Count subarrays with XOR k | Prefix XOR + frequency map |
| Longest subarray with XOR k | Prefix XOR + first index |
| Decode XOR array | Previous decoded value XOR encoded value |

## Counting patterns

- Brian Kernighan: `while (n != 0) { n &= n - 1; count++; }`
- Counting Bits: `dp[i] = dp[i >> 1] + (i & 1)`
- Hamming Distance: count set bits in `a ^ b`
- Power of four: power of two + even-position mask `0x55555555`

## Bitmask patterns

- Check item i: `mask & (1 << i)`
- Add item i: `mask | (1 << i)`
- Remove item i: `mask & ~(1 << i)`
- Toggle item i: `mask ^ (1 << i)`
- Enumerate subsets: masks from 0 to `(1 << n) - 1`
- Enumerate submasks: `sub = (sub - 1) & mask`

## Complexity

| Pattern | Time | Extra space |
|---|---:|---:|
| Fixed-width bit scan | O(32) = O(1) | O(1) |
| Brian Kernighan | O(number of set bits) | O(1) |
| Prefix XOR build | O(n) | O(n) |
| XOR query after prefix | O(1) each | O(n) total |
| Subarray XOR count | O(n) expected | O(n) |
| Enumerate all subsets | O(n × 2^n) | O(n × 2^n) output |
| Binary trie build/query | O(31n) | O(31n) |

## C# quick notes

- `int`: signed 32-bit.
- `uint`: unsigned 32-bit.
- `long`: signed 64-bit.
- `ulong`: unsigned 64-bit.
- Use `1u << bit` for unsigned 32-bit masks.
- Use `1UL << bit` for 64-bit masks.
- Use `uint` for Reverse Bits / Number of 1 Bits.
- Check runtime before using `BitOperations.PopCount`.


## P3 pattern reminders

| Problem | Key idea |
|---|---|
| Power of Four | One set bit at an even position |
| Total Hamming Distance | For each bit, add ones × zeroes |
| Sum of Subset XOR Totals | OR of all values × 2^(n-1) |
| Bitwise ORs of Subarrays | Maintain distinct ORs ending at each index |
| Gray Code | i XOR (i >> 1) |
| UTF-8 Validation | Leading-byte length + continuation masks |
| Excellent Pairs | Popcount frequency; ordered pair counting |
| Longest Subarray With Maximum AND | Longest consecutive run of global maximum |
| Minimum Array End | Fill zero positions with bits of n-1 |
| Maximum OR | Prefix OR + shifted value + suffix OR |

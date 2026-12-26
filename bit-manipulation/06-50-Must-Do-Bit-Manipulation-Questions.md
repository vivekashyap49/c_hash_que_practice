# 06 — 50 Must-Do Bit Manipulation Questions

Curated for C# placements, PRA/HackerRank-style coding assessments and interviews. Questions 1–40 are the core P0/P1/P2 roadmap; questions 41–50 are additional P3/stretch practice. Priority is a study sequence, not a prediction of exact assessment questions.

## P0 — Must master first (1–12)

| # | Problem | Core pattern |
|---:|---|---|
| 1 | [Single Number #136](https://leetcode.com/problems/single-number/) | XOR cancellation |
| 2 | [Number of 1 Bits #191](https://leetcode.com/problems/number-of-1-bits/) | Brian Kernighan |
| 3 | [Counting Bits #338](https://leetcode.com/problems/counting-bits/) | DP + bit shift |
| 4 | [Power of Two #231](https://leetcode.com/problems/power-of-two/) | n & (n-1) |
| 5 | [Missing Number #268](https://leetcode.com/problems/missing-number/) | XOR indices and values |
| 6 | [Reverse Bits #190](https://leetcode.com/problems/reverse-bits/) | Shift and append |
| 7 | [Find the Difference #389](https://leetcode.com/problems/find-the-difference/) | Character XOR |
| 8 | [Hamming Distance #461](https://leetcode.com/problems/hamming-distance/) | Popcount of XOR |
| 9 | [Number Complement #476](https://leetcode.com/problems/number-complement/) | Build a bit mask |
| 10 | [Complement of Base 10 Integer #1009](https://leetcode.com/problems/complement-of-base-10-integer/) | Variable-width complement |
| 11 | [XOR Operation in an Array #1486](https://leetcode.com/problems/xor-operation-in-an-array/) | Repeated XOR |
| 12 | [Minimum Bit Flips to Convert Number #2220](https://leetcode.com/problems/minimum-bit-flips-to-convert-number/) | Popcount of XOR |

## P1 — Strong placement and interview coverage (13–26)

| # | Problem | Core pattern |
|---:|---|---|
| 13 | [Single Number II #137](https://leetcode.com/problems/single-number-ii/) | Bit-state counting |
| 14 | [Single Number III #260](https://leetcode.com/problems/single-number-iii/) | XOR partition |
| 15 | [Sum of Two Integers #371](https://leetcode.com/problems/sum-of-two-integers/) | XOR sum + carry |
| 16 | [Bitwise AND of Numbers Range #201](https://leetcode.com/problems/bitwise-and-of-numbers-range/) | Common prefix |
| 17 | [XOR Queries of a Subarray #1310](https://leetcode.com/problems/xor-queries-of-a-subarray/) | Prefix XOR |
| 18 | [Count Triplets That Can Form Two Arrays of Equal XOR #1442](https://leetcode.com/problems/count-triplets-that-can-form-two-arrays-of-equal-xor/) | Prefix XOR pairs |
| 19 | [Minimize XOR #2429](https://leetcode.com/problems/minimize-xor/) | Greedy bit placement |
| 20 | [Sort Integers by The Number of 1 Bits #1356](https://leetcode.com/problems/sort-integers-by-the-number-of-1-bits/) | Popcount comparator |
| 21 | [Binary Gap #868](https://leetcode.com/problems/binary-gap/) | Set-bit positions |
| 22 | [Binary Number with Alternating Bits #693](https://leetcode.com/problems/binary-number-with-alternating-bits/) | Adjacent-bit XOR |
| 23 | [Prime Number of Set Bits in Binary Representation #762](https://leetcode.com/problems/prime-number-of-set-bits-in-binary-representation/) | Popcount + primes |
| 24 | [Neighboring Bitwise XOR #2683](https://leetcode.com/problems/neighboring-bitwise-xor/) | XOR total condition |
| 25 | [Bitwise XOR of All Pairings #2425](https://leetcode.com/problems/bitwise-xor-of-all-pairings/) | Multiplicity parity |
| 26 | [Minimum Flips to Make a OR b Equal to c #1318](https://leetcode.com/problems/minimum-flips-to-make-a-or-b-equal-to-c/) | Per-bit cases |

## P2 — Advanced / stretch (27–40)

| # | Problem | Core pattern |
|---:|---|---|
| 27 | [Maximum XOR of Two Numbers in an Array #421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) | Binary trie |
| 28 | [Maximum XOR With an Element From Array #1707](https://leetcode.com/problems/maximum-xor-with-an-element-from-array/) | Offline queries + trie |
| 29 | [Decode XORed Array #1720](https://leetcode.com/problems/decode-xored-array/) | XOR reconstruction |
| 30 | [Decode XORed Permutation #1734](https://leetcode.com/problems/decode-xored-permutation/) | Permutation XOR |
| 31 | [Find Kth Largest XOR Coordinate Value #1738](https://leetcode.com/problems/find-kth-largest-xor-coordinate-value/) | 2D prefix XOR |
| 32 | Custom — Count Subarrays With XOR K | Prefix XOR + frequency map |
| 33 | Custom — Longest Subarray With XOR K | Prefix XOR + first index |
| 34 | [Subsets #78](https://leetcode.com/problems/subsets/) | Bitmask enumeration |
| 35 | [Maximum XOR After Operations #2317](https://leetcode.com/problems/maximum-xor-after-operations/) | OR of all values |
| 36 | [Smallest Subarrays With Maximum Bitwise OR #2411](https://leetcode.com/problems/smallest-subarrays-with-maximum-bitwise-or/) | Last occurrence per bit |
| 37 | [Triples with Bitwise AND Equal To Zero #982](https://leetcode.com/problems/triples-with-bitwise-and-equal-to-zero/) | Pair-AND frequency |
| 38 | [Find XOR Sum of All Pairs Bitwise AND #1835](https://leetcode.com/problems/find-xor-sum-of-all-pairs-bitwise-and/) | Per-bit parity |
| 39 | [Maximum XOR for Each Query #1829](https://leetcode.com/problems/maximum-xor-for-each-query/) | Prefix/suffix XOR + mask |
| 40 | [Check if Bitwise OR Has Trailing Zeros #2980](https://leetcode.com/problems/check-if-bitwise-or-has-trailing-zeros/) | Even-number counting |

## P3 — Additional important practice (41–50)

| # | Problem | Core pattern |
|---:|---|---|
| 41 | [Power of Four #342](https://leetcode.com/problems/power-of-four/) | One set bit at an even position |
| 42 | [Total Hamming Distance #477](https://leetcode.com/problems/total-hamming-distance/) | Per-bit pair counting |
| 43 | [Sum of All Subset XOR Totals #1863](https://leetcode.com/problems/sum-of-all-subset-xor-totals/) | OR × half of all subsets |
| 44 | [Bitwise ORs of Subarrays #898](https://leetcode.com/problems/bitwise-ors-of-subarrays/) | Distinct ending-OR states |
| 45 | [Gray Code #89](https://leetcode.com/problems/gray-code/) | Binary-to-Gray conversion |
| 46 | [UTF-8 Validation #393](https://leetcode.com/problems/utf-8-validation/) | Byte masks and continuation state |
| 47 | [Number of Excellent Pairs #2354](https://leetcode.com/problems/number-of-excellent-pairs/) | Popcount frequency aggregation |
| 48 | [Longest Subarray With Maximum Bitwise AND #2419](https://leetcode.com/problems/longest-subarray-with-maximum-bitwise-and/) | Longest run of global maximum |
| 49 | [Minimum Array End #3133](https://leetcode.com/problems/minimum-array-end/) | Greedy placement into zero bits |
| 50 | [Maximum OR #2680](https://leetcode.com/problems/maximum-or/) | Prefix/suffix OR and shifting |

P3 C# implementations are in [14-P3-Additional-Solutions.md](14-P3-Additional-Solutions.md).

## How to use this list

1. Solve P0 without looking at the solution.
2. For every question, write the key identity used.
3. Dry-run with a small binary example.
4. Test zero, repeated values, negative values where allowed, and the highest relevant bit.
5. State time and auxiliary-space complexity.
6. Move to P1 after P0 is comfortable. P2 is for stronger DSA preparation.

## Pattern checklist

- XOR cancellation: 1, 5, 7, 13, 14, 17, 18, 24, 25, 29, 30, 31–33, 38, 39.
- Count bits: 2, 3, 8, 12, 20, 23.
- Bit masks: 4, 9, 10, 19, 26, 34, 35.
- Trie: 27, 28.
- Greedy bit placement: 19, 36.
- Prefix XOR: 17, 18, 31–33, 39.


## P3 pattern checklist

- Per-bit pair counting: 42.
- Subset contribution identity: 43.
- Distinct OR states: 44.
- Byte masks: 46.
- Popcount frequency: 47.
- Greedy zero-bit placement: 49.
- Prefix/suffix OR: 50.

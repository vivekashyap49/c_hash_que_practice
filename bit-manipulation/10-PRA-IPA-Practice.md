# 10 — PRA / IPA-Style Bit Manipulation Practice

These are original assessment-style exercises, not verified questions from a particular TCS PRA/IPA exam.

## P0 — Coding exercises

1. **Check a bit:** Given n and position i, return whether bit i is set.
2. **Set a bit:** Return n after setting bit i to 1.
3. **Clear a bit:** Return n after clearing bit i.
4. **Toggle a bit:** Flip bit i and return the result.
5. **Count set bits:** Count the number of 1s in the binary representation of a non-negative integer.
6. **Power of two:** Check whether n is a positive power of two.
7. **Single Number:** Every array element appears twice except one. Find it in O(n) time and O(1) space.
8. **Missing Number:** Array contains distinct values from 0 to n with one missing. Find it using XOR.
9. **Hamming Distance:** Count positions where two integers have different bits.
10. **Reverse Bits:** Reverse all 32 bits of an unsigned integer.

## P1 — Coding exercises

11. **Single Number II:** Every value occurs three times except one.
12. **Single Number III:** Exactly two values occur once; all others occur twice.
13. **Range AND:** Find the bitwise AND of every number in [left, right].
14. **XOR Range Queries:** Answer multiple subarray XOR queries efficiently.
15. **XOR Subarrays:** Count subarrays whose XOR equals k.
16. **Minimum OR Flips:** Find minimum bit flips needed to make (a OR b) equal c.
17. **Minimize XOR:** Construct a value with the same number of set bits as num2 that minimizes XOR with num1.
18. **Decode XORed Array:** Reconstruct the original array from encoded values and the first element.

## P2 — Stretch exercises

19. **Maximum Pair XOR:** Find the maximum XOR of any two values using a binary trie.
20. **Subsets:** Generate all subsets using bitmasks.
21. **Maximum XOR Queries:** Answer maximum-XOR queries under a value threshold.
22. **Smallest Subarrays With Maximum OR:** Find the shortest suffix starting at every index that reaches the maximum possible OR.
23. **2D Prefix XOR:** Find the kth largest prefix-XOR coordinate value in a matrix.
24. **Pairwise AND/XOR:** Find XOR of all pairwise AND values.

## Viva / explanation questions

1. What is the difference between logical AND (&&) and bitwise AND (&)?
2. What is the difference between OR (|) and XOR (^)?
3. Why does XOR of a value with itself become zero?
4. Why does n & (n - 1) remove the lowest set bit?
5. How do you check whether a number is a power of two?
6. Why is n > 0 required in that check?
7. What is Hamming distance?
8. Why is XOR useful for finding a unique element?
9. What is prefix XOR, and how does it answer a range query?
10. What is a bitmask?
11. How many subsets does an n-element set have?
12. Why do trie-based maximum-XOR solutions process bits from high to low?
13. What is the difference between int and uint in C#?
14. What is the difference between >> and >>>?
15. What happens when a shift count is outside the bit width in C#?

## Practice rules

- Explain the binary representation with a small example.
- State the invariant or identity used.
- Write a brute-force approach first where appropriate.
- Optimize only after understanding the constraints.
- Test 0, 1, repeated values, negative numbers where allowed, and the highest relevant bit.
- State time and auxiliary-space complexity.
- Use the exact method signature supplied by the assessment platform.

## Suggested time

- P0: 10–20 minutes per problem.
- P1: 20–30 minutes per problem.
- P2: 30–45 minutes per problem.

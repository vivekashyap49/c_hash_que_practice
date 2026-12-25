# 11 — Bit Manipulation Mock Tests and MCQs

Attempt all questions before checking the answer key.

## Mock Test 1 — Operators and identities

**1. What is 5 & 3?**
- A. 1
- B. 2
- C. 6
- D. 7

**2. What is 5 | 3?**
- A. 1
- B. 6
- C. 7
- D. 8

**3. What is 5 ^ 3?**
- A. 1
- B. 6
- C. 7
- D. 8

**4. What is x ^ x?**
- A. x
- B. 1
- C. 0
- D. -x

**5. Which expression clears the lowest set bit of a positive integer n?**
- A. n | (n - 1)
- B. n & (n - 1)
- C. n ^ (n - 1)
- D. n >> 1

## Mock Test 2 — Common patterns

**1. A positive power of two has:**
- A. No set bits
- B. Exactly one set bit
- C. Exactly two set bits
- D. All bits set

**2. To find a differing-bit count between a and b, first calculate:**
- A. a & b
- B. a | b
- C. a ^ b
- D. a + b

**3. If every array value appears twice except one, which operation is most useful?**
- A. OR
- B. XOR
- C. Left shift
- D. NOT

**4. For prefix XOR P, XOR of range [l,r] is:**
- A. P[r] + P[l]
- B. P[r] XOR P[l-1]
- C. P[r] AND P[l]
- D. P[r] OR P[l]

**5. A set of n elements has how many subsets?**
- A. n²
- B. 2n
- C. 2^n
- D. n!

## Mock Test 3 — C# and advanced patterns

**1. Which C# type represents an unsigned 32-bit integer?**
- A. int
- B. uint
- C. long
- D. short

**2. Which operator performs an unsigned right shift in modern C#?**
- A. <<
- B. >>
- C. >>>
- D. ^

**3. Why do maximum-XOR binary trie solutions start at the highest relevant bit?**
- A. Low bits always matter more
- B. A higher differing bit contributes more to the numeric result
- C. It sorts the input
- D. It removes duplicates

**4. Which technique is suitable for many XOR range queries?**
- A. Prefix XOR
- B. Nested loops for every query
- C. Bubble sort
- D. Recursion only

**5. What is the time complexity of inserting one value into a fixed 32-bit binary trie?**
- A. O(1) independent of bit width
- B. O(log n)
- C. O(32), which is O(1) for fixed width
- D. O(n²)

## Answer key

### Mock Test 1
1. A — 0101 AND 0011 = 0001.
2. C — 0101 OR 0011 = 0111.
3. B — 0101 XOR 0011 = 0110.
4. C — equal bits cancel.
5. B — AND with n-1 clears the lowest set bit.

### Mock Test 2
1. B
2. C
3. B
4. B — use a zero prefix before index 0.
5. C

### Mock Test 3
1. B
2. C
3. B
4. A
5. C

## Short coding test

1. Write a method to check whether bit i is set.
2. Write a method to count set bits without using built-in APIs.
3. Find the unique element when all other elements occur twice.
4. Find the missing number from 0..n.
5. Answer XOR range queries using prefix XOR.

## Final revision
- AND checks/clears bits.
- OR sets bits.
- XOR toggles and cancels equal pairs.
- NOT flips all bits in the fixed-width type.
- Left shift moves bits left; signed and unsigned right shifts differ.
- Popcount of XOR gives Hamming distance.
- Prefix XOR answers range queries.
- Bitmask represents a subset.
- Trie from MSB to LSB maximizes XOR greedily.

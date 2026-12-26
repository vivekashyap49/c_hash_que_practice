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

## Mock Test 4 — Advanced pattern recognition

**1. Why does Total Hamming Distance count ones × zeroes at each bit?**
- A. Every pair with different bits has one 1 and one 0 at that position
- B. XOR is not associative
- C. The array is sorted
- D. Only the first bit matters

**2. What does the formula for the sum of all subset XOR totals use?**
- A. Sum of array values
- B. OR of all values multiplied by 2^(n-1)
- C. AND of all values
- D. Maximum element only

**3. In Bitwise ORs of Subarrays, why are there only a bounded number of distinct OR values ending at an index?**
- A. OR can only add set bits, never remove them
- B. OR always decreases the number
- C. Every subarray has the same OR
- D. The array is sorted

**4. What is the i-th Gray code value?**
- A. i AND (i-1)
- B. i XOR (i >> 1)
- C. i OR (i >> 1)
- D. i + 1

**5. What must every UTF-8 continuation byte look like in the byte-pattern problem?**
- A. 00xxxxxx
- B. 10xxxxxx
- C. 110xxxxx
- D. 1110xxxx

**6. Why remove duplicate values before counting Excellent Pairs?**
- A. The problem counts pairs from distinct values, not repeated occurrences in the input array
- B. Duplicates cannot be XORed
- C. Popcount requires sorted data
- D. It reduces the number of bits

**7. What is the maximum possible AND of any subarray?**
- A. The minimum array value
- B. The maximum array value
- C. The sum of the array
- D. The XOR of the array

**8. In Minimum Array End, where should the bits of n-1 be placed?**
- A. Overwrite set bits of x
- B. Into zero-bit positions of x, from low to high
- C. Only in the highest bit
- D. Into every position

**9. Why does Maximum OR use a long before left shifting?**
- A. To avoid 32-bit intermediate overflow
- B. To sort the array
- C. To count set bits
- D. To reverse the bits

**10. In Power of Four, what does 0x55555555 represent?**
- A. Ones at odd positions
- B. Ones at even positions
- C. All bits set
- D. The sign bit only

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

### Mock Test 4
1. A
2. B
3. A
4. B
5. B
6. A
7. B
8. B
9. A
10. B

## Short coding test

1. Write a method to check whether bit i is set.
2. Write a method to count set bits without using built-in APIs.
3. Find the unique element when all other elements occur twice.
4. Find the missing number from 0..n.
5. Answer XOR range queries using prefix XOR.

## Coding mini-mock — attempt before reading P3 solutions

### Task A — Total Hamming Distance
Input: nums = [4,14,2]  
Expected output: 6  
Reference: Question 42 in [P3 solutions](14-P3-Additional-Solutions.md).

### Task B — Bitwise ORs of Subarrays
Input: arr = [1,2,4]  
Expected output: 6  
Reference: Question 44 in [P3 solutions](14-P3-Additional-Solutions.md).

### Task C — Longest Subarray With Maximum AND
Input: nums = [1,2,3,3,2,2]  
Expected output: 2  
Reference: Question 48 in [P3 solutions](14-P3-Additional-Solutions.md).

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

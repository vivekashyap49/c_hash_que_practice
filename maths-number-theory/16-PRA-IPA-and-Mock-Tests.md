# 16 — PRA / IPA Practice and Mock Tests

These are original practice questions based on common mathematics and number-theory patterns. They are not claimed to be questions from a specific TCS assessment.

## Part A — Coding practice

### P0: must solve independently

1. Check whether an integer is prime.
2. Print all primes up to N.
3. Find GCD and LCM of two numbers.
4. Count the number of divisors of N.
5. Print the prime factorization of N.
6. Reverse an integer with overflow handling.
7. Check whether an integer is a palindrome without converting to string.
8. Find the integer square root of N.
9. Compute x raised to n using binary exponentiation.
10. Count trailing zeroes in N factorial.
11. Count primes strictly less than N.
12. Check whether a number is a happy number.

### P1: strengthen problem-solving

13. Convert an integer to Roman numerals.
14. Convert Roman numerals to an integer.
15. Convert an Excel column title to a number.
16. Find the GCD of two strings.
17. Multiply two non-negative numbers represented as strings.
18. Find the Kth factor of N.
19. Find the Nth digit in the infinite integer sequence.
20. Determine whether two water jugs can measure a target amount.
21. Find the digital root of a number.
22. Find the minimum number of perfect squares that sum to N.

### P2: advanced practice

23. Convert a fraction to a recurring decimal string.
24. Divide two integers without multiplication, division or modulo.
25. Count the number of digit 1s from 1 through N.
26. Find the Nth number divisible by A or B.
27. Count ways to express N as consecutive positive integers.
28. Find the largest connected component formed by common prime factors.
29. Find the maximum number of points on a line.
30. Find the smallest base in which N is represented by all 1s.

## Part B — Viva questions

1. What is a prime number?
2. Why is 1 not prime?
3. Why does trial division stop at sqrt(N)?
4. Explain Euclid's algorithm.
5. What is the difference between GCD and LCM?
6. How do you count the divisors of a number from its prime factorization?
7. What is the Sieve of Eratosthenes?
8. Why does the sieve start marking from p × p?
9. What is modular arithmetic?
10. Why is 1,000,000,007 frequently used as a modulus?
11. What is a modular multiplicative inverse?
12. When does a modular inverse exist?
13. Explain Fermat's little theorem.
14. Explain binary exponentiation.
15. Why should int.MinValue be promoted before negation?
16. How can you count trailing zeroes in n! without computing n!?
17. What is a digital root?
18. Why does a recurring decimal eventually repeat?
19. Why should slopes be normalized with GCD?
20. What is the difference between long and BigInteger?

## Part C — MCQ mock test

**1. Which is the smallest prime number?**
- A. 0
- B. 1
- C. 2
- D. 3

**2. What is GCD(24, 36)?**
- A. 6
- B. 12
- C. 18
- D. 24

**3. What is the time complexity of Euclid's algorithm?**
- A. O(N)
- B. O(log min(a,b))
- C. O(N log N)
- D. O(N²)

**4. Which data structure is used by a standard Sieve of Eratosthenes?**
- A. Boolean array
- B. Stack
- C. Queue
- D. Binary tree

**5. Why does the sieve start marking multiples at p × p?**
- A. Smaller multiples are already marked by smaller prime factors
- B. p × p is always prime
- C. It reduces array length
- D. It skips all even numbers

**6. Which identity is correct?**
- A. GCD(a,b) = GCD(a, a%b)
- B. GCD(a,b) = GCD(b, a%b)
- C. GCD(a,b) = a+b
- D. GCD(a,b) = a×b

**7. What is 2^10?**
- A. 256
- B. 512
- C. 1024
- D. 2048

**8. What is the time complexity of binary exponentiation?**
- A. O(N)
- B. O(log N)
- C. O(N²)
- D. O(1)

**9. How many trailing zeroes are there in 25!?**
- A. 5
- B. 6
- C. 10
- D. 12

**10. What is the digital root of 38?**
- A. 1
- B. 2
- C. 3
- D. 8

**11. When does a modular inverse of a modulo m exist?**
- A. Always
- B. When a is even
- C. When GCD(a,m)=1
- D. Only when m is even

**12. Which C# type supports arbitrary-precision integers?**
- A. int
- B. long
- C. short
- D. BigInteger

**13. What should be used to avoid overflow in an integer square-root check?**
- A. mid * mid
- B. mid <= n / mid
- C. mid + mid
- D. n * n

**14. For a fraction-to-decimal conversion, what should be stored to detect a repeating cycle?**
- A. Quotient
- B. Previous digit only
- C. Remainder and its first output position
- D. Denominator only

**15. What is the number of divisors of p^4, where p is prime?**
- A. 3
- B. 4
- C. 5
- D. 8

## Answer key

1. C
2. B
3. B
4. A
5. A
6. B
7. C
8. B
9. B
10. B
11. C
12. D
13. B
14. C
15. C

## Part D — 60-minute timed mock

| Section | Task | Time |
|---|---|---:|
| 1 | Prime check + GCD/LCM | 10 min |
| 2 | Reverse integer + palindrome | 10 min |
| 3 | Integer square root | 10 min |
| 4 | Fast power | 10 min |
| 5 | Count primes using sieve | 15 min |
| 6 | Explain complexity and edge cases | 5 min |

## Submission checklist

Before submitting:
- Test zero, one and negative input where relevant.
- Check int.MinValue and int.MaxValue boundaries.
- Use long for intermediate multiplication.
- Confirm whether the result must be exact or modulo M.
- Do not use floating-point equality for exact integer problems.
- Follow the exact method signature and return type.

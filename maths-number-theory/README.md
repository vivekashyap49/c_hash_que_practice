# Maths & Number Theory — C# DSA Mastery

A placement-oriented C# module covering mathematical reasoning, number theory, digit manipulation, modular arithmetic, combinatorics and geometry. Designed for coding rounds, PRA/HackerRank-style assessments and interviews.

## Learning path

1. [Math foundations and numeric safety](01-Math-Foundations.md)
2. [GCD, LCM and Euclid's algorithm](02-GCD-LCM-and-Euclid.md)
3. [Primes and prime factorization](03-Primes-and-Factorization.md)
4. [Sieve of Eratosthenes](04-Sieve-and-Prime-Queries.md)
5. [Modular arithmetic](05-Modular-Arithmetic.md)
6. [Fast exponentiation](06-Fast-Exponentiation.md)
7. [Digit manipulation](07-Digit-Manipulation.md)
8. [Square root and numeric binary search](08-Square-Root-and-Numeric-Search.md)
9. [Combinatorics and factorials](09-Combinatorics-and-Factorials.md)
10. [Fractions and numeric conversions](10-Fractions-and-Numeric-Conversions.md)
11. [Geometry and slope normalization](11-Geometry-and-Slopes.md)
12. [30 must-do problems](12-30-Must-Do-Maths-Questions.md)
13. [P0 C# solutions](13-P0-Maths-Solutions.md)
14. [P1 C# solutions](14-P1-Maths-Solutions.md)
15. [P2 and advanced C# solutions](15-P2-Advanced-Maths-Solutions.md)
16. [PRA / IPA practice and mock tests](16-PRA-IPA-and-Mock-Tests.md)
17. [Revision sheet and C# templates](17-Maths-Revision-and-Templates.md)

## Core patterns

| Problem clue | Technique |
|---|---|
| Common divisor / simplify a fraction | GCD |
| Least common multiple / repeating cycles | LCM |
| Prime check for one number | Trial division up to square root |
| Many prime queries | Sieve / segmented sieve |
| Huge exponent | Binary exponentiation |
| Remainder under a large modulus | Modular arithmetic |
| Count trailing zeroes in factorial | Repeated division by prime factors |
| Reverse / inspect digits | Quotient and remainder |
| Integer square root | Binary search with division-based comparison |
| Number of ways / arrangements | Combinatorics / DP |
| Fraction repeats in decimal | Remainder-to-position map |
| Collinearity | Normalize slope using GCD |

## Priority levels

- **P0:** Basic arithmetic, digits, GCD, primes, powers and square root.
- **P1:** Roman numerals, conversions, factor queries, modular arithmetic and combinatorics.
- **P2:** Recurring fractions, digit-count mathematics, advanced number theory and geometry.

## C# runtime and safety

- Prefer long for intermediate products and differences.
- Use BigInteger when values can exceed Int64.
- Avoid Math.Abs(int.MinValue); promote to long first.
- Avoid mid * mid when checking square roots; use mid <= n / mid.
- Use CompareTo instead of subtracting values in sort comparators.
- Check whether a problem asks for a remainder, exact result or result modulo M.
- Check the target .NET version before using newer APIs.

## Recommended study sequence

1. Read chapters 01–03 and implement GCD, LCM and prime checking yourself.
2. Practise digit manipulation and integer square root.
3. Learn modular arithmetic before fast modular exponentiation.
4. Complete P0 questions before P1.
5. Attempt P2 only after the core patterns are comfortable.

## C# namespaces

Depending on the chapter, the snippets may require:

~~~csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Numerics;
using System.Text;
~~~

Use only the namespaces required by the selected method. Online judges often provide some imports automatically.

## Scope

This is a curated learning module, not an official TCS question bank or a guarantee of exact assessment questions. All examples and practice solutions are intended to be implemented in C#.

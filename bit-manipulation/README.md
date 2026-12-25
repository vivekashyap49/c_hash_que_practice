# Bit Manipulation — C# DSA Mastery

A structured C# module for placement coding rounds, PRA/HackerRank-style assessments and interviews. Learn binary representation, master common bit tricks, then solve the curated questions.

## Learning path

1. [Binary representation and operators](01-Binary-Representation-and-Operators.md)
2. [Essential bit tricks and patterns](02-Essential-Bit-Tricks.md)
3. [XOR patterns](03-XOR-Patterns.md)
4. [Bit masks and subset enumeration](04-Bit-Masks-and-Subset-Enumeration.md)
5. [Bit counting and power-of-two patterns](05-Bit-Counting-and-Powers.md)
6. [40 must-do questions](06-40-Must-Do-Bit-Manipulation-Questions.md)
7. [P0 solutions](07-P0-Solutions.md)
8. [P1 solutions](08-P1-Solutions.md)
9. [P2 and advanced solutions](09-P2-Advanced-Solutions.md)
10. [PRA / IPA-style exercises](10-PRA-IPA-Practice.md)
11. [Mock tests and MCQs](11-Mock-Tests-and-MCQs.md)
12. [Revision cheat sheet](12-Revision-Cheat-Sheet.md)
13. [C# pitfalls and edge cases](13-CSharp-Pitfalls-and-Edge-Cases.md)

## Recommended order

- **Phase 1:** Learn binary, AND/OR/XOR/NOT, shifts and signed vs unsigned values.
- **Phase 2:** Master checking, setting, clearing and toggling a bit.
- **Phase 3:** Practise XOR, missing/repeated number and prefix-XOR patterns.
- **Phase 4:** Learn masks and subset enumeration.
- **Phase 5:** Solve P0 first, then P1. Attempt P2 after the basics are fluent.

## Core C# syntax

~~~csharp
// Check bit i
bool isSet = (n & (1 << i)) != 0;

// Set bit i
n |= (1 << i);

// Clear bit i
n &= ~(1 << i);

// Toggle bit i
n ^= (1 << i);

// Remove the lowest set bit
n &= n - 1;

// Isolate the lowest set bit
int lowest = n & -n;

// Check power of two (positive n only)
bool powerOfTwo = n > 0 && (n & (n - 1)) == 0;
~~~

## Assessment advice

- Be able to explain every operator, not just reproduce code.
- Check constraints before choosing `int`, `uint` or `long`.
- Use `uint` for unsigned 32-bit bit patterns and logical right shifts.
- Test zero, negative values and the highest bit.
- Follow the exact method signature and input/output format supplied by HackerRank.

## Scope note

This is a curated placement-oriented practice module, not an official TCS question bank or a guarantee of exact assessment questions.

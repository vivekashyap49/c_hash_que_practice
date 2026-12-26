# Bit Manipulation — C# DSA Mastery

A structured C# module for placement coding rounds, PRA/HackerRank-style assessments and interviews. It contains 50 curated questions, theory, C# solutions, mock tests and edge-case notes.

## Learning path

1. [Complete study guide](00-Complete-Study-Guide.md)
2. [Binary representation and operators](01-Binary-Representation-and-Operators.md)
3. [Essential bit tricks and patterns](02-Essential-Bit-Tricks.md)
4. [XOR patterns](03-XOR-Patterns.md)
5. [Bit masks and subset enumeration](04-Bit-Masks-and-Subset-Enumeration.md)
6. [Bit counting and power-of-two patterns](05-Bit-Counting-and-Powers.md)
7. [50 must-do questions](06-50-Must-Do-Bit-Manipulation-Questions.md)
8. [P0 solutions](07-P0-Solutions.md)
9. [P1 solutions](08-P1-Solutions.md)
10. [P2 and advanced solutions](09-P2-Advanced-Solutions.md)
11. [P3 additional solutions](14-P3-Additional-Solutions.md)
12. [PRA / IPA-style exercises](10-PRA-IPA-Practice.md)
13. [Mock tests and MCQs](11-Mock-Tests-and-MCQs.md)
14. [Revision cheat sheet](12-Revision-Cheat-Sheet.md)
15. [C# pitfalls and edge cases](13-CSharp-Pitfalls-and-Edge-Cases.md)

## Recommended order

- **Phase 1:** Learn binary, AND/OR/XOR/NOT, shifts and signed vs unsigned values.
- **Phase 2:** Master checking, setting, clearing and toggling a bit.
- **Phase 3:** Practise XOR, missing/repeated number and prefix-XOR patterns.
- **Phase 4:** Learn masks and subset enumeration.
- **Phase 5:** Solve P0 first, then P1. Attempt P2 after the basics are fluent.
- **Phase 6:** Use P3 for per-bit counting, OR-state compression, UTF-8 byte patterns and 64-bit bit placement.

## Core C# syntax

The solution files contain independent LeetCode-style submissions. Methods with repeated names (such as SingleNumber) belong to different questions and should not be pasted into one class unchanged.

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
- Check constraints before choosing int, uint, long or ulong.
- Use uint for unsigned 32-bit bit patterns and logical right shifts.
- Cast to long before a shift when the result can exceed Int32.
- Test zero, negative values where allowed, and the highest bit.
- Follow the exact method signature and input/output format supplied by HackerRank.
- Methods in different solution sections may have identical names; submit only the method for the requested problem.

## Scope note

This is a curated placement-oriented practice module, not an official TCS question bank or a guarantee of exact assessment questions.

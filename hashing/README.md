# C# Hashing Mastery — PRA, HackerRank and DSA

A complete topic-wise guide to HashSet, Dictionary, frequency counting, prefix-sum hashing and hash-based design problems.

## Learning order
1. [Hashing fundamentals](01-Hashing-Fundamentals.md)
2. [HashSet and Dictionary in C#](02-HashSet-and-Dictionary.md)
3. [Frequency counting and anagrams](03-Frequency-Counting.md)
4. [Membership and pair-sum patterns](04-Membership-and-Pair-Sum.md)
5. [Prefix sum + hashing](05-Prefix-Sum-Hashing.md)
6. [Subarray hashing patterns](06-Subarray-Patterns.md)
7. [Mapping and bijections](07-Mapping-and-Bijection.md)
8. [Buckets and frequency ranking](08-Buckets-and-Frequency-Ranking.md)
9. [45 must-do questions](09-Hashing-DSA-Questions.md)
10. [PRA/IPA beginner exercises](10-PRA-IPA-Exercises.md)
11. [Mock tests](11-Mock-Tests.md)
12. [Revision cheat sheet](12-Revision-Cheat-Sheet.md)
13. [Reusable templates](13-Pattern-Templates.md)
14. [P0 solutions — 1 to 15](14-P0-Solutions.md)
15. [P1 solutions — 16 to 30](15-P1-Solutions.md)
16. [P2 and design solutions — 31 to 38](16-P2-and-Design-Solutions.md)
17. [Complexity and edge cases](17-Complexity-and-Edge-Cases.md)

## Recommended plan
- First understand HashSet vs Dictionary and practise basic frequency counting.
- Learn Two Sum and the prefix-sum frequency map carefully.
- Complete P0 before P1. Attempt design problems only after the fundamentals are comfortable.
- Type every solution yourself and test duplicates, negative numbers, empty input and boundary values.

## C# submission template
~~~csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int Example(int[] nums)
    {
        var seen = new HashSet<int>();
        foreach (int x in nums)
            seen.Add(x);
        return seen.Count;
    }
}
~~~

## Important
These are curated learning notes, not an official TCS question bank or a guarantee of exact assessment questions. Follow the exact method signature, constraints and input format on the platform.

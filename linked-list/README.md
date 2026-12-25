# Linked Lists — C# DSA Mastery

A placement-focused linked-list guide for C#, PRA, HackerRank and interviews.

## Learning path
1. [Fundamentals and node structure](01-Fundamentals.md)
2. [Traversal and basic operations](02-Traversal-and-Operations.md)
3. [Fast and slow pointers](03-Fast-and-Slow-Pointers.md)
4. [Reversal patterns](04-Reversal-Patterns.md)
5. [Dummy node and pointer safety](05-Dummy-Node-and-Pointer-Safety.md)
6. [Merging and sorted lists](06-Merging-Sorted-Lists.md)
7. [Advanced linked-list patterns](07-Advanced-Patterns.md)
8. [Pattern recognition](08-Recognition-and-Reasoning.md)
9. [Complexity and common mistakes](09-Complexity-and-Mistakes.md)
10. [45 must-do questions](10-Question-Roadmap.md)
11. [PRA/IPA exercises](11-PRA-IPA-Exercises.md)
12. [Mock tests](12-Mock-Tests.md)
13. [Revision cheat sheet](13-Cheat-Sheet.md)
14. [Reusable C# templates](14-CSharp-Templates.md)
15. [P0 solutions — 1 to 10](15-P0-Solutions.md)
16. [P1 solutions — 11 to 20](16-P1-Solutions.md)
17. [P2 solutions — 21 to 30](17-P2-Solutions.md)
18. [Edge cases and test checklist](18-Edge-Cases.md)

## The most important patterns
- Dummy node for building/removing nodes at the head.
- Fast and slow pointers for middle/cycle problems.
- Three-pointer reversal: previous, current, next.
- Merge two sorted lists using a tail pointer.
- Find the kth node from the end with a fixed gap.
- Reverse a sublist or groups of K nodes.
- Detect cycles and find the cycle entry.

## C# node definition
~~~csharp
public class ListNode
{
    public int val;
    public ListNode next;

    public ListNode(int val = 0, ListNode next = null)
    {
        this.val = val;
        this.next = next;
    }
}
~~~

Common namespaces used across snippets are **System**, **System.Collections.Generic** and, for the text-editor example, **System.Text**. Add only those required by your platform.

HackerRank may use a different supplied node class (for example, **data** and **next**). Never redefine a platform-provided node class; use its exact property names and method signature.

C# **LinkedList<T>** is a built-in doubly linked collection. LeetCode's **ListNode** is usually a custom singly linked structure. They are not interchangeable.

This is a curated study roadmap, not an official TCS question bank or a guarantee of exact assessment questions.

# Linked List — C# DSA Practice

## Node model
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

## P0
[Reverse List #206](https://leetcode.com/problems/reverse-linked-list/), [Middle Node #876](https://leetcode.com/problems/middle-of-the-linked-list/), [Cycle #141](https://leetcode.com/problems/linked-list-cycle/), [Merge Two Sorted Lists #21](https://leetcode.com/problems/merge-two-sorted-lists/), [Remove Nth From End #19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/), [Palindrome List #234](https://leetcode.com/problems/palindrome-linked-list/), [Intersection #160](https://leetcode.com/problems/intersection-of-two-linked-lists/).

## P1
[Cycle II #142](https://leetcode.com/problems/linked-list-cycle-ii/), [Add Two Numbers #2](https://leetcode.com/problems/add-two-numbers/), [Reorder List #143](https://leetcode.com/problems/reorder-list/), [Swap Pairs #24](https://leetcode.com/problems/swap-nodes-in-pairs/), [Reverse Between #92](https://leetcode.com/problems/reverse-linked-list-ii/), [Rotate List #61](https://leetcode.com/problems/rotate-list/), [Sort List #148](https://leetcode.com/problems/sort-list/).

## P2
[Reverse k-Group #25](https://leetcode.com/problems/reverse-nodes-in-k-group/), [Copy Random List #138](https://leetcode.com/problems/copy-list-with-random-pointer/), [LRU Cache #146](https://leetcode.com/problems/lru-cache/), [Merge k Lists #23](https://leetcode.com/problems/merge-k-sorted-lists/).

## C# reverse linked list — O(n), O(1)
~~~csharp
public ListNode ReverseList(ListNode head)
{
    ListNode previous = null, current = head;
    while (current != null)
    {
        ListNode next = current.next;
        current.next = previous;
        previous = current;
        current = next;
    }
    return previous;
}
~~~

## C# cycle detection — O(n), O(1)
~~~csharp
public bool HasCycle(ListNode head)
{
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null)
    {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
~~~
Draw pointer changes. Compare node references, not node values, for cycle/intersection.

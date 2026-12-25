# 05 — Dummy Node and Pointer Safety

## 1. What is a dummy node?
A temporary node placed before the actual head. It makes head deletion/insertion behave like any other pointer update.

~~~csharp
var dummy = new ListNode(0, head);
// Perform operations from dummy.
// Final head:
return dummy.next;
~~~

## 2. When to use it
- Remove nodes at the head.
- Merge two sorted lists.
- Partition a list.
- Remove the nth node from the end.
- Reverse a subrange.
- Build a result list with a changing head.

## 3. Remove nth node from end — LC 19
~~~csharp
public ListNode RemoveNthFromEnd(ListNode head, int n)
{
    var dummy = new ListNode(0, head);
    ListNode fast = dummy, slow = dummy;

    for (int i = 0; i < n; i++)
        fast = fast.next;

    while (fast.next != null)
    {
        fast = fast.next;
        slow = slow.next;
    }

    slow.next = slow.next.next;
    return dummy.next;
}
~~~
LeetCode guarantees n is valid. For a general API, validate n before dereferencing.

## 4. Safe pointer update sequence
1. Save the node you still need (next).
2. Change the current link.
3. Move references to their next roles.
4. Do not use a reference after overwriting the only path to a needed node.

## 5. Null checks
- Before node.next, ensure node is not null.
- Before node.next.next, ensure both node and node.next are not null.
- A dummy node does not mean every other pointer is safe.

## 6. Reference equality
Two nodes are the same node when their references are equal (a == b for class references). Equal values do not imply the same node object.

## 7. Mutating the input
Some tasks permit modifying links; others may expect the original structure to remain. For palindrome checks, restore the reversed half when preservation matters.

## 8. Debugging tip
Draw each node as a box and each next as an arrow. After every assignment, redraw the affected arrows. This catches lost-node and accidental-cycle bugs quickly.

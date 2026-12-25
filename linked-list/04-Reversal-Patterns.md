# 04 — Linked List Reversal Patterns

## 1. Full iterative reversal — LC 206
The three key references are:
- **previous:** already reversed portion.
- **current:** node being processed.
- **next:** remaining unprocessed portion.

~~~csharp
public ListNode ReverseList(ListNode head)
{
    ListNode previous = null;
    ListNode current = head;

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
Time O(n), extra space O(1).

## 2. Recursive reversal
~~~csharp
public ListNode ReverseList(ListNode head)
{
    if (head == null || head.next == null)
        return head;

    ListNode newHead = ReverseList(head.next);
    head.next.next = head;
    head.next = null;
    return newHead;
}
~~~
Time O(n), recursion stack O(n). Prefer iterative reversal when stack depth may be large.

## 3. Reverse between positions left and right — LC 92
Use a dummy node. Move before to the node immediately before the segment. Repeatedly take the node after the segment head and insert it immediately after before.

~~~csharp
public ListNode ReverseBetween(ListNode head, int left, int right)
{
    if (head == null || left == right) return head;

    var dummy = new ListNode(0, head);
    ListNode before = dummy;

    for (int i = 1; i < left; i++)
        before = before.next;

    ListNode segmentTail = before.next;

    for (int i = 0; i < right - left; i++)
    {
        ListNode move = segmentTail.next;
        segmentTail.next = move.next;
        move.next = before.next;
        before.next = move;
    }
    return dummy.next;
}
~~~

## 4. Reverse nodes in K-group — LC 25
Only reverse when a complete group of K nodes exists. Find the kth node first; if it does not exist, leave the remainder unchanged. See P2 solutions.

## 5. Reversal invariant
Before each iteration:
- previous is the head of the reversed prefix.
- current is the head of the remaining suffix.
- No node is lost because next is saved before changing the link.

## 6. Common mistakes
- Updating current = current.next after reversing the link, which walks backward.
- Forgetting current.next = null in recursive reversal.
- Returning the old head instead of the new head.
- Losing the connection between the reversed part and remaining suffix.

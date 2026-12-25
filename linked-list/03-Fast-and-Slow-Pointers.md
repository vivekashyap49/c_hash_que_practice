# 03 — Fast and Slow Pointers

## 1. The idea
Two references traverse the list at different speeds:
- Slow moves one node at a time.
- Fast moves two nodes at a time.

The technique can find the middle node and detect cycles.

## 2. Find the middle node — LC 876
~~~csharp
public ListNode MiddleNode(ListNode head)
{
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null)
    {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
~~~
For an even-length list this returns the second middle node, as required by LC 876.

## 3. Detect a cycle — LC 141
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
Compare node references, not their values.

## 4. Find cycle entry — LC 142
After slow and fast meet, move one pointer to head. Move both one step at a time. Their next meeting point is the cycle entry.

~~~csharp
public ListNode DetectCycle(ListNode head)
{
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null)
    {
        slow = slow.next;
        fast = fast.next.next;

        if (slow == fast)
        {
            ListNode start = head;
            while (start != slow)
            {
                start = start.next;
                slow = slow.next;
            }
            return start;
        }
    }
    return null;
}
~~~

## 5. Why cycle detection works
Inside a cycle, fast gains one node per iteration on slow. Their relative distance decreases modulo the cycle length until they meet.

## 6. Find kth node from end
Move fast K nodes ahead, then move slow and fast together until fast reaches null. Slow is at the kth node from the end. Check that K is valid if the problem does not guarantee it.

## 7. Palindrome linked list
Find the middle, reverse the second half, then compare both halves. Restore the second half if the problem requires preserving the input list.

## 8. Common mistakes
- Using fast.next.next without checking fast and fast.next.
- Comparing values instead of references for cycle detection.
- Returning the first middle when the task expects the second.
- Off-by-one errors in K: kth from beginning vs kth from end.

# 14 — Reusable C# Linked List Templates

## 1. Basic ListNode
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

## 2. Traversal
~~~csharp
ListNode current = head;
while (current != null)
{
    // Process current.val
    current = current.next;
}
~~~

## 3. Dummy node builder
~~~csharp
var dummy = new ListNode();
ListNode tail = dummy;
// For each result node:
// tail.next = node;
// tail = tail.next;
return dummy.next;
~~~

## 4. Iterative reversal
~~~csharp
ListNode previous = null, current = head;
while (current != null)
{
    ListNode next = current.next;
    current.next = previous;
    previous = current;
    current = next;
}
return previous;
~~~

## 5. Fast/slow pointers
~~~csharp
ListNode slow = head, fast = head;
while (fast != null && fast.next != null)
{
    slow = slow.next;
    fast = fast.next.next;
}
~~~

## 6. Cycle detection
~~~csharp
while (fast != null && fast.next != null)
{
    slow = slow.next;
    fast = fast.next.next;
    if (slow == fast) return true;
}
return false;
~~~

## 7. Remove kth from end
~~~csharp
var dummy = new ListNode(0, head);
ListNode fast = dummy, slow = dummy;
for (int i = 0; i < k; i++) fast = fast.next;
while (fast.next != null)
{
    fast = fast.next;
    slow = slow.next;
}
slow.next = slow.next.next;
return dummy.next;
~~~

## 8. Merge two sorted lists
~~~csharp
var dummy = new ListNode();
ListNode tail = dummy;
while (a != null && b != null)
{
    if (a.val <= b.val) { tail.next = a; a = a.next; }
    else { tail.next = b; b = b.next; }
    tail = tail.next;
}
tail.next = a ?? b;
return dummy.next;
~~~

## 9. C# platform reminders
- LeetCode commonly uses val; HackerRank may use data.
- Do not redeclare a node class supplied by the platform.
- A method may need to return the new head; a void method may mutate an existing head reference.
- PriorityQueue<TElement,TPriority> is available in .NET 6+.


## 10. Kth node from the end

~~~csharp
ListNode fast = head;
ListNode slow = head;

for (int i = 0; i < k; i++)
{
    if (fast == null) return null;
    fast = fast.next;
}

while (fast != null)
{
    fast = fast.next;
    slow = slow.next;
}

return slow;
~~~

## 11. Reverse a complete K-group

~~~csharp
ListNode groupNext = kth.next;
ListNode previous = groupNext;
ListNode current = groupPrevious.next;

while (current != groupNext)
{
    ListNode next = current.next;
    current.next = previous;
    previous = current;
    current = next;
}

ListNode oldGroupHead = groupPrevious.next;
groupPrevious.next = kth;
groupPrevious = oldGroupHead;
~~~

Find and validate kth before entering the reversal. If fewer than k nodes remain, leave that final group unchanged.

## 12. Important C# reminders

- For LeetCode, the supplied ListNode may use val and next.
- HackerRank may use data and next; adapt field names exactly.
- Use == between node references to test whether two references point to the same node.
- Add using System.Collections.Generic for List<T>, Stack<T>, Dictionary<TKey,TValue> and HashSet<T>.
- PriorityQueue<TElement,TPriority> requires .NET 6+.
- If nullable reference types are enabled, use ListNode? for references that may be null and follow the platform's nullable annotations.

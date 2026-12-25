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

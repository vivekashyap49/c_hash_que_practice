# 13 — Linked List Cheat Sheet

## Node definition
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

## Traversal
~~~csharp
for (ListNode cur = head; cur != null; cur = cur.next)
{
    // Process cur.val
}
~~~

## Dummy node
~~~csharp
var dummy = new ListNode(0, head);
// Modify from dummy
return dummy.next;
~~~

## Reverse list
~~~csharp
ListNode prev = null, cur = head;
while (cur != null)
{
    ListNode next = cur.next;
    cur.next = prev;
    prev = cur;
    cur = next;
}
return prev;
~~~

## Slow and fast
~~~csharp
ListNode slow = head, fast = head;
while (fast != null && fast.next != null)
{
    slow = slow.next;
    fast = fast.next.next;
}
~~~

## Merge two sorted lists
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

## Kth from end
Create a gap of K nodes between fast and slow. Move both until fast reaches the end.

## Pattern recognition

| Clue | Pattern |
|---|---|
| Reverse | previous/current/next |
| Middle | slow/fast |
| Cycle | Floyd |
| Remove/change head | dummy |
| Merge sorted | dummy + tail |
| Kth from end | fixed gap |
| Palindrome | middle + reverse |
| Reorder | middle + reverse + merge |
| Sort | merge sort |
| Random pointer | map/interleaving |

## Always remember
- Save next before changing a link.
- Return the new head.
- Compare references for node identity.
- Check null before dereferencing.
- Draw the pointer diagram for complex rewiring.
- Distinguish O(1) pointer rewiring from O(n) traversal.


## Doubly linked list

~~~csharp
node.Prev.Next = node.Next;
node.Next.Prev = node.Prev;
~~~

Always update both neighbouring links.

## Circular singly linked list

~~~csharp
// For a non-empty circular list:
tail.Next = head;

// Remove head when more than one node exists:
head = head.Next;
tail.Next = head;
~~~

For a one-node list, removing the head makes both head and tail null.

## Kth from end

~~~csharp
ListNode fast = head, slow = head;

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

## Reservoir sampling

~~~csharp
int chosen = 0, count = 0;

for (ListNode node = head; node != null; node = node.next)
{
    count++;
    if (random.Next(count) == 0)
        chosen = node.val;
}
~~~

Time O(N), auxiliary space O(1).

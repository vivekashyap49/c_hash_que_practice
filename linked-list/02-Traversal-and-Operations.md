# 02 — Traversal and Basic Operations

## 1. Count nodes
~~~csharp
public int CountNodes(ListNode head)
{
    int count = 0;
    ListNode current = head;
    while (current != null)
    {
        count++;
        current = current.next;
    }
    return count;
}
~~~
Time O(n), extra space O(1).

## 2. Search for a value
~~~csharp
public bool Contains(ListNode head, int target)
{
    for (ListNode current = head; current != null; current = current.next)
        if (current.val == target)
            return true;
    return false;
}
~~~

## 3. Insert at head
~~~csharp
public ListNode InsertAtHead(ListNode head, int value)
{
    return new ListNode(value, head);
}
~~~
The returned node becomes the new head.

## 4. Insert at tail
~~~csharp
public ListNode InsertAtTail(ListNode head, int value)
{
    var node = new ListNode(value);
    if (head == null) return node;

    ListNode current = head;
    while (current.next != null)
        current = current.next;

    current.next = node;
    return head;
}
~~~
Time O(n) without a maintained tail reference.

## 5. Delete all nodes with target value
~~~csharp
public ListNode RemoveElements(ListNode head, int val)
{
    var dummy = new ListNode(0, head);
    ListNode current = dummy;

    while (current.next != null)
    {
        if (current.next.val == val)
            current.next = current.next.next;
        else
            current = current.next;
    }
    return dummy.next;
}
~~~

## 6. Find node at a zero-based index
~~~csharp
public ListNode GetNode(ListNode head, int index)
{
    if (index < 0) return null;
    ListNode current = head;

    while (current != null && index > 0)
    {
        current = current.next;
        index--;
    }
    return current;
}
~~~

## 7. Convert list to array for debugging
~~~csharp
var values = new List<int>();
for (ListNode node = head; node != null; node = node.next)
    values.Add(node.val);
~~~

## 8. Important rule
When changing current.next, be sure you have not lost the remaining list. Save next first if you still need to visit it.

## 9. Common edge cases
- Empty list.
- One node.
- Target is at the head.
- Target is at the tail.
- Several consecutive nodes match.
- Target does not exist.

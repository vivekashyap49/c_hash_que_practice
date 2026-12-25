# 01 — Linked List Fundamentals

## 1. What is a linked list?
A linked list stores values in nodes. Each node stores data and a reference to the next node. Unlike an array, nodes need not occupy contiguous memory.

## 2. Singly linked list
Each node has data/value and a reference to the next node. The final node points to null.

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

## 3. Doubly linked list
Each node stores both **prev** and **next**, allowing movement in both directions. It uses extra memory for the previous reference.

## 4. Circular linked list
The final node points back to the head (or another node), rather than null. Traversal must use a stopping condition that prevents an infinite loop.

## 5. Head and tail
- **head:** first node.
- **tail:** last node, if maintained.
- Empty list: head is null.
- Single node: head and tail refer to the same node.

## 6. Array vs linked list

| Operation | Array | Singly linked list |
|---|---|---|
| Access by index | O(1) | O(n) |
| Search by value | O(n) | O(n) |
| Insert at head | O(n) due to shifting | O(1) |
| Delete head | O(n) due to shifting | O(1) |
| Insert after known node | O(n) to find position, then shift | O(1) |
| Delete after known previous node | O(n) to find position, then shift | O(1) |
| Extra pointer memory | No per-element next pointer | O(n) references |

The cost of finding a node is separate from the O(1) pointer update after that node is known.

## 7. Traversal
~~~csharp
ListNode current = head;
while (current != null)
{
    Console.WriteLine(current.val);
    current = current.next;
}
~~~

## 8. Creating a list
~~~csharp
ListNode head = new ListNode(10);
head.next = new ListNode(20);
head.next.next = new ListNode(30);
~~~

## 9. C# reference semantics
**ListNode** is a class, so variables hold references to node objects. Assigning current = head does not copy the list; it makes both variables refer to the same node.

## 10. Built-in LinkedList<T>
C# provides **LinkedList<T>** and **LinkedListNode<T>** in System.Collections.Generic. It is a doubly linked collection with operations such as AddFirst, AddLast, Remove, First and Last. LeetCode singly linked-list questions usually expect pointer manipulation on their supplied ListNode class instead.

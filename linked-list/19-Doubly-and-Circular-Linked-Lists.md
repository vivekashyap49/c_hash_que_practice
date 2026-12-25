# 19 — Doubly and Circular Linked Lists in C#

This chapter fills in the implementation side of doubly linked lists, circular singly linked lists and the built-in .NET collection.

## 1. Singly vs doubly vs circular

| Structure | Node links | Traversal | Typical use |
|---|---|---|---|
| Singly linked | next | Forward | Basic list problems |
| Doubly linked | prev, next | Both directions | LRU, browser history, deque |
| Circular singly | next; tail.Next points to head | Forward, wraps around | Circular queue |
| Circular doubly | prev and next; ends connected | Both directions, wraps around | Deque / cyclic navigation |

## 2. C# built-in LinkedList<T>

LinkedList<T> in System.Collections.Generic is a doubly linked list. It is not the same as a LeetCode ListNode.

~~~csharp
using System.Collections.Generic;

var list = new LinkedList<int>();

list.AddFirst(10);
list.AddLast(30);

LinkedListNode<int> ten = list.First;
list.AddAfter(ten, 20);

list.Remove(ten);
list.RemoveFirst();
list.RemoveLast();

int first = list.First == null ? -1 : list.First.Value;
int last = list.Last == null ? -1 : list.Last.Value;
~~~

- AddFirst / AddLast: O(1).
- AddBefore / AddAfter with a known node: O(1).
- Remove a known node: O(1).
- Find a value: O(N).
- There is no O(1) indexing operation.

## 3. Custom doubly linked node

~~~csharp
public class DNode
{
    public int Value;
    public DNode Prev;
    public DNode Next;

    public DNode(int value)
    {
        Value = value;
    }
}
~~~

For a doubly linked list, every insertion or deletion must update both directions.

## 4. Doubly linked list with sentinel nodes

Sentinels remove special cases for inserting before the first node or after the last node.

~~~csharp
public class MyDoublyLinkedList
{
    private class Node
    {
        public int Value;
        public Node Prev;
        public Node Next;

        public Node(int value = 0)
        {
            Value = value;
        }
    }

    private readonly Node head = new Node();
    private readonly Node tail = new Node();
    public int Count { get; private set; }

    public MyDoublyLinkedList()
    {
        head.Next = tail;
        tail.Prev = head;
    }

    private void InsertBetween(Node node, Node before, Node after)
    {
        node.Prev = before;
        node.Next = after;
        before.Next = node;
        after.Prev = node;
        Count++;
    }

    private void Remove(Node node)
    {
        node.Prev.Next = node.Next;
        node.Next.Prev = node.Prev;
        node.Prev = null;
        node.Next = null;
        Count--;
    }

    public void AddFirst(int value)
    {
        InsertBetween(new Node(value), head, head.Next);
    }

    public void AddLast(int value)
    {
        InsertBetween(new Node(value), tail.Prev, tail);
    }

    public bool RemoveFirst()
    {
        if (Count == 0)
            return false;

        Remove(head.Next);
        return true;
    }

    public bool RemoveLast()
    {
        if (Count == 0)
            return false;

        Remove(tail.Prev);
        return true;
    }

    public bool TryGetFirst(out int value)
    {
        value = Count == 0 ? default : head.Next.Value;
        return Count > 0;
    }

    public bool TryGetLast(out int value)
    {
        value = Count == 0 ? default : tail.Prev.Value;
        return Count > 0;
    }
}
~~~

The list owns its nodes. The private Remove method should only receive a real node belonging to this list, never a sentinel or a node from another list.

## 5. Circular singly linked list

A common implementation stores only the tail. The head is tail.Next.

~~~csharp
using System.Collections.Generic;

public class CircularSinglyLinkedList
{
    private class Node
    {
        public int Value;
        public Node Next;

        public Node(int value)
        {
            Value = value;
        }
    }

    private Node tail;
    public int Count { get; private set; }

    public void AddFirst(int value)
    {
        var node = new Node(value);

        if (tail == null)
        {
            tail = node;
            node.Next = node;
        }
        else
        {
            node.Next = tail.Next;
            tail.Next = node;
        }

        Count++;
    }

    public void AddLast(int value)
    {
        AddFirst(value);
        tail = tail.Next;
    }

    public bool RemoveFirst()
    {
        if (tail == null)
            return false;

        Node head = tail.Next;

        if (head == tail)
            tail = null;
        else
            tail.Next = head.Next;

        Count--;
        return true;
    }

    public List<int> ToList()
    {
        var values = new List<int>();

        if (tail == null)
            return values;

        Node head = tail.Next;
        Node current = head;

        do
        {
            values.Add(current.Value);
            current = current.Next;
        }
        while (current != head);

        return values;
    }
}
~~~

- AddFirst: O(1).
- AddLast: O(1).
- RemoveFirst: O(1).
- Search / remove an arbitrary value: O(N).
- Always use a bounded or identity-based stopping condition during traversal.

## 6. Circular queue using a circular linked list

For a queue of fixed capacity, maintain head, tail and count. The last node points back to the head.

See the complete MyCircularQueue implementation in [additional solutions, question 37](20-Additional-Solutions-31-45.md).

## 7. Common pointer invariants

For a non-circular doubly linked list with sentinels:
- head.Next.Prev == head.
- tail.Prev.Next == tail.
- Every real node's Prev.Next points back to that node.
- Every real node's Next.Prev points back to that node.

For a non-empty circular singly linked list:
- tail.Next is the head.
- Following Next exactly Count times returns to the head.
- A one-node list points to itself.

## 8. When should you choose each structure?

| Requirement | Suitable structure |
|---|---|
| Only forward traversal | Singly linked list |
| Remove a known node in O(1) | Doubly linked list |
| Move cursor left and right | Doubly linked list |
| O(1) insert/remove at both ends | Doubly linked list / deque |
| Fixed-capacity cyclic queue | Circular queue |
| Need both directions and wraparound | Circular doubly linked list |

## 9. Common mistakes

- Updating Next but forgetting Prev.
- Forgetting to reconnect tail.Next after removing the head of a circular list.
- Treating LinkedList<T> as an indexable array.
- Traversing a circular list with while (current != null).
- Removing a node before saving the reference to the next node.
- Reusing a node in two lists without detaching it from the original list.

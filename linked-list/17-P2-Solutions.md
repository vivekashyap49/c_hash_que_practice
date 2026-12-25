# 17 — P2 Solutions: Questions 21–30

These solutions combine linked-list pointer manipulation with heaps, stacks, prefix sums and data-structure design.

## 21. Reverse Nodes in K-Group — LC 25
**Pattern:** reverse only complete groups. Time O(n), extra space O(1).
~~~csharp
public ListNode ReverseKGroup(ListNode head, int k)
{
    if (head == null || k <= 1) return head;

    var dummy = new ListNode(0, head);
    ListNode groupPrevious = dummy;

    while (true)
    {
        ListNode kth = groupPrevious;
        for (int i = 0; i < k && kth != null; i++)
            kth = kth.next;

        if (kth == null) break;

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
    }

    return dummy.next;
}
~~~

## 22. Merge K Sorted Lists — LC 23
**Pattern:** min-priority queue. Time O(N log K), extra space O(K). Requires .NET 6+.
~~~csharp
public ListNode MergeKLists(ListNode[] lists)
{
    var queue = new PriorityQueue<ListNode, (int Value, int Order)>();
    int order = 0;

    foreach (ListNode node in lists)
        if (node != null)
            queue.Enqueue(node, (node.val, order++));

    var dummy = new ListNode();
    ListNode tail = dummy;

    while (queue.Count > 0)
    {
        ListNode node = queue.Dequeue();
        ListNode next = node.next;

        if (next != null)
            queue.Enqueue(next, (next.val, order++));

        tail.next = node;
        tail = node;
        tail.next = null;
    }

    return dummy.next;
}
~~~
The tuple priority breaks ties by insertion order. If the target runtime is older than .NET 6, use divide-and-conquer merging or a custom heap.

## 23. LRU Cache — LC 146
**Pattern:** dictionary + doubly linked list. Get and Put are O(1) expected.
~~~csharp
public class LRUCache
{
    private readonly int capacity;
    private readonly Dictionary<int, LinkedListNode<(int Key, int Value)>> map;
    private readonly LinkedList<(int Key, int Value)> order;

    public LRUCache(int capacity)
    {
        this.capacity = capacity;
        map = new Dictionary<int, LinkedListNode<(int Key, int Value)>>();
        order = new LinkedList<(int Key, int Value)>();
    }

    public int Get(int key)
    {
        if (!map.TryGetValue(key, out var node))
            return -1;

        order.Remove(node);
        order.AddFirst(node);
        return node.Value.Value;
    }

    public void Put(int key, int value)
    {
        if (capacity == 0) return;

        if (map.TryGetValue(key, out var existing))
        {
            existing.Value = (key, value);
            order.Remove(existing);
            order.AddFirst(existing);
            return;
        }

        var node = new LinkedListNode<(int Key, int Value)>((key, value));
        order.AddFirst(node);
        map[key] = node;

        if (map.Count > capacity)
        {
            var leastRecent = order.Last;
            map.Remove(leastRecent.Value.Key);
            order.RemoveLast();
        }
    }
}
~~~

## 24. Remove Zero Sum Consecutive Nodes — LC 1171
**Pattern:** prefix sum + last occurrence map. Time O(n), extra space O(n).
~~~csharp
public ListNode RemoveZeroSumSublists(ListNode head)
{
    var dummy = new ListNode(0, head);
    var last = new Dictionary<long, ListNode>();
    long sum = 0;

    for (ListNode node = dummy; node != null; node = node.next)
    {
        sum += node.val;
        last[sum] = node;
    }

    sum = 0;
    for (ListNode node = dummy; node != null; node = node.next)
    {
        sum += node.val;
        node.next = last[sum].next;
    }

    return dummy.next;
}
~~~

## 25. Next Greater Node In Linked List — LC 1019
**Pattern:** monotonic decreasing stack of indices. Time O(n), extra space O(n).
~~~csharp
public int[] NextLargerNodes(ListNode head)
{
    var values = new List<int>();
    for (ListNode node = head; node != null; node = node.next)
        values.Add(node.val);

    int[] answer = new int[values.Count];
    var stack = new Stack<int>();

    for (int i = 0; i < values.Count; i++)
    {
        while (stack.Count > 0 && values[stack.Peek()] < values[i])
            answer[stack.Pop()] = values[i];

        stack.Push(i);
    }

    return answer;
}
~~~

## 26. Split Linked List in Parts — LC 725
**Pattern:** calculate part sizes, then cut links. Time O(n+k), extra space O(k) for result.
~~~csharp
public ListNode[] SplitListToParts(ListNode head, int k)
{
    int length = 0;
    for (ListNode node = head; node != null; node = node.next)
        length++;

    int baseSize = length / k;
    int extra = length % k;
    var result = new ListNode[k];
    ListNode current = head;

    for (int i = 0; i < k; i++)
    {
        result[i] = current;
        int partSize = baseSize + (i < extra ? 1 : 0);

        for (int j = 1; j < partSize; j++)
            current = current.next;

        if (current != null)
        {
            ListNode nextPart = current.next;
            current.next = null;
            current = nextPart;
        }
    }

    return result;
}
~~~

## 27. Convert Binary Number in a Linked List to Integer — LC 1290
**Pattern:** left-to-right binary accumulation. Time O(n), extra space O(1).
~~~csharp
public int GetDecimalValue(ListNode head)
{
    int value = 0;
    while (head != null)
    {
        value = value * 2 + head.val;
        head = head.next;
    }
    return value;
}
~~~

## 28. Swapping Nodes in a Linked List — LC 1721
The task asks for the values at the kth node from the start and kth node from the end to be swapped. Time O(n), extra space O(1).
~~~csharp
public ListNode SwapNodes(ListNode head, int k)
{
    ListNode first = head;
    for (int i = 1; i < k; i++)
        first = first.next;

    ListNode fast = first;
    ListNode second = head;

    while (fast.next != null)
    {
        fast = fast.next;
        second = second.next;
    }

    (first.val, second.val) = (second.val, first.val);
    return head;
}
~~~

## 29. Flatten a Multilevel Doubly Linked List — LC 430
The platform supplies Node with prev, next and child fields. This iterative stack approach is O(n) time and O(n) extra space.
~~~csharp
public Node Flatten(Node head)
{
    if (head == null) return null;

    var stack = new Stack<Node>();
    Node current = head;

    while (current != null)
    {
        if (current.child != null)
        {
            if (current.next != null)
                stack.Push(current.next);

            current.next = current.child;
            current.child.prev = current;
            current.child = null;
        }

        if (current.next == null && stack.Count > 0)
        {
            Node next = stack.Pop();
            current.next = next;
            next.prev = current;
        }

        current = current.next;
    }

    return head;
}
~~~
Do not redeclare Node if the platform provides it.

## 30. Design Linked List — LC 707
This implementation uses a private singly linked node, a head sentinel and a size counter.
~~~csharp
public class MyLinkedList
{
    private class Node
    {
        public int val;
        public Node next;
        public Node(int val) { this.val = val; }
    }

    private readonly Node dummy = new Node(0);
    private int size = 0;

    public int Get(int index)
    {
        if (index < 0 || index >= size) return -1;

        Node current = dummy.next;
        for (int i = 0; i < index; i++)
            current = current.next;

        return current.val;
    }

    public void AddAtHead(int val)
    {
        AddAtIndex(0, val);
    }

    public void AddAtTail(int val)
    {
        AddAtIndex(size, val);
    }

    public void AddAtIndex(int index, int val)
    {
        if (index > size) return;
        if (index < 0) index = 0;

        Node previous = dummy;
        for (int i = 0; i < index; i++)
            previous = previous.next;

        var node = new Node(val);
        node.next = previous.next;
        previous.next = node;
        size++;
    }

    public void DeleteAtIndex(int index)
    {
        if (index < 0 || index >= size) return;

        Node previous = dummy;
        for (int i = 0; i < index; i++)
            previous = previous.next;

        previous.next = previous.next.next;
        size--;
    }
}
~~~

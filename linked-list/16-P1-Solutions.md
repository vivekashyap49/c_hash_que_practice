# 16 — P1 Solutions: Questions 11–20

## 11. Swap Nodes in Pairs — LC 24
**Pattern:** dummy node + local rewiring. Time O(n), extra space O(1).
~~~csharp
public ListNode SwapPairs(ListNode head)
{
    var dummy = new ListNode(0, head);
    ListNode previous = dummy;

    while (previous.next != null && previous.next.next != null)
    {
        ListNode first = previous.next;
        ListNode second = first.next;

        first.next = second.next;
        second.next = first;
        previous.next = second;

        previous = first;
    }
    return dummy.next;
}
~~~

## 12. Odd Even Linked List — LC 328
Group nodes by their original positions (odd-indexed nodes first, then even-indexed nodes). Time O(n), extra space O(1).
~~~csharp
public ListNode OddEvenList(ListNode head)
{
    if (head == null || head.next == null) return head;

    ListNode odd = head;
    ListNode even = head.next;
    ListNode evenHead = even;

    while (even != null && even.next != null)
    {
        odd.next = even.next;
        odd = odd.next;

        even.next = odd.next;
        even = even.next;
    }

    odd.next = evenHead;
    return head;
}
~~~

## 13. Reverse Linked List II — LC 92
**Pattern:** head-insertion inside a sublist. Time O(n), extra space O(1).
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

## 14. Rotate List — LC 61
**Pattern:** length + circular connection + break at new tail. Time O(n), extra space O(1).
~~~csharp
public ListNode RotateRight(ListNode head, int k)
{
    if (head == null || head.next == null || k == 0)
        return head;

    int length = 1;
    ListNode tail = head;
    while (tail.next != null)
    {
        tail = tail.next;
        length++;
    }

    k %= length;
    if (k == 0) return head;

    tail.next = head;
    int stepsToNewTail = length - k;
    ListNode newTail = tail;

    while (stepsToNewTail-- > 0)
        newTail = newTail.next;

    ListNode newHead = newTail.next;
    newTail.next = null;
    return newHead;
}
~~~

## 15. Reorder List — LC 143
**Pattern:** middle + reverse second half + alternate merge. Time O(n), extra space O(1).
~~~csharp
private ListNode ReverseForReorder(ListNode head)
{
    ListNode prev = null, cur = head;
    while (cur != null)
    {
        ListNode next = cur.next;
        cur.next = prev;
        prev = cur;
        cur = next;
    }
    return prev;
}

public void ReorderList(ListNode head)
{
    if (head == null || head.next == null) return;

    ListNode slow = head, fast = head;
    while (fast.next != null && fast.next.next != null)
    {
        slow = slow.next;
        fast = fast.next.next;
    }

    ListNode second = ReverseForReorder(slow.next);
    slow.next = null;

    ListNode first = head;
    while (second != null)
    {
        ListNode firstNext = first.next;
        ListNode secondNext = second.next;

        first.next = second;
        second.next = firstNext;

        first = firstNext;
        second = secondNext;
    }
}
~~~

## 16. Partition List — LC 86
**Pattern:** two stable chains with dummy heads. Time O(n), extra space O(1).
~~~csharp
public ListNode Partition(ListNode head, int x)
{
    var lessDummy = new ListNode();
    var greaterDummy = new ListNode();
    ListNode less = lessDummy, greater = greaterDummy;

    while (head != null)
    {
        ListNode next = head.next;
        head.next = null;

        if (head.val < x)
        {
            less.next = head;
            less = less.next;
        }
        else
        {
            greater.next = head;
            greater = greater.next;
        }

        head = next;
    }

    less.next = greaterDummy.next;
    return lessDummy.next;
}
~~~

## 17. Linked List Cycle II — LC 142
**Pattern:** Floyd meeting point, then reset one pointer to head. Time O(n), extra space O(1).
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

## 18. Sort List — LC 148
**Pattern:** merge sort. Time O(n log n), recursion space O(log n).
~~~csharp
public ListNode SortList(ListNode head)
{
    if (head == null || head.next == null) return head;

    ListNode slow = head, fast = head.next;
    while (fast != null && fast.next != null)
    {
        slow = slow.next;
        fast = fast.next.next;
    }

    ListNode second = slow.next;
    slow.next = null;

    ListNode left = SortList(head);
    ListNode right = SortList(second);
    return MergeForSort(left, right);
}

private ListNode MergeForSort(ListNode a, ListNode b)
{
    var dummy = new ListNode();
    ListNode tail = dummy;

    while (a != null && b != null)
    {
        if (a.val <= b.val)
        {
            tail.next = a;
            a = a.next;
        }
        else
        {
            tail.next = b;
            b = b.next;
        }
        tail = tail.next;
    }

    tail.next = a ?? b;
    return dummy.next;
}
~~~

## 19. Insertion Sort List — LC 147
**Pattern:** maintain a sorted prefix. Time O(n²), extra space O(1).
~~~csharp
public ListNode InsertionSortList(ListNode head)
{
    var dummy = new ListNode(int.MinValue);
    ListNode current = head;

    while (current != null)
    {
        ListNode next = current.next;
        ListNode position = dummy;

        while (position.next != null &&
               position.next.val <= current.val)
            position = position.next;

        current.next = position.next;
        position.next = current;
        current = next;
    }
    return dummy.next;
}
~~~

## 20. Copy List with Random Pointer — LC 138
The platform supplies Node with val, next and random fields. This dictionary solution uses O(n) extra space and O(n) time.
~~~csharp
public Node CopyRandomList(Node head)
{
    if (head == null) return null;

    var map = new Dictionary<Node, Node>();

    for (Node current = head; current != null; current = current.next)
        map[current] = new Node(current.val);

    for (Node current = head; current != null; current = current.next)
    {
        map[current].next =
            current.next == null ? null : map[current.next];

        map[current].random =
            current.random == null ? null : map[current.random];
    }

    return map[head];
}
~~~
Do not redeclare Node if the platform already supplies it.

# 20 — Additional Solutions: Questions 31–45

These complete the 45-question roadmap. The first 30 solutions are in chapters 15–17. These snippets use the common LeetCode ListNode definition unless another node type is explicitly shown. Add using System, using System.Collections.Generic and using System.Text where required by the selected snippet.

## 31. Remove Duplicates from Sorted List II — LC 82

Remove every value that occurs more than once. Only distinct values remain.

~~~csharp
public ListNode DeleteDuplicates(ListNode head)
{
    var dummy = new ListNode(0, head);
    ListNode previous = dummy;
    ListNode current = head;

    while (current != null)
    {
        if (current.next != null &&
            current.val == current.next.val)
        {
            int duplicateValue = current.val;

            while (current != null &&
                   current.val == duplicateValue)
                current = current.next;

            previous.next = current;
        }
        else
        {
            previous = current;
            current = current.next;
        }
    }

    return dummy.next;
}
~~~

Time O(N), extra space O(1).

## 32. Delete Node in a Linked List — LC 237

The node is guaranteed not to be the tail. Copy the next node's value into the given node, then bypass the next node.

~~~csharp
public void DeleteNode(ListNode node)
{
    node.val = node.next.val;
    node.next = node.next.next;
}
~~~

Time O(1), extra space O(1). This technique cannot delete the tail because no successor exists to copy.

## 33. Reverse Nodes in Even Length Groups — LC 2074

Group sizes are 1, 2, 3, 4, and so on. Reverse a group only when its actual size is even. The final group may be shorter than its intended size.

~~~csharp
public ListNode ReverseEvenLengthGroups(ListNode head)
{
    var dummy = new ListNode(0, head);
    ListNode groupPrevious = dummy;
    int groupSize = 1;

    while (groupPrevious.next != null)
    {
        ListNode groupStart = groupPrevious.next;
        ListNode scan = groupStart;
        int count = 0;

        while (count < groupSize && scan != null)
        {
            scan = scan.next;
            count++;
        }

        if (count % 2 == 0)
        {
            ListNode groupNext = scan;
            ListNode previous = groupNext;
            ListNode current = groupStart;

            for (int i = 0; i < count; i++)
            {
                ListNode next = current.next;
                current.next = previous;
                previous = current;
                current = next;
            }

            groupPrevious.next = previous;
            groupPrevious = groupStart;
        }
        else
        {
            for (int i = 0; i < count; i++)
                groupPrevious = groupPrevious.next;
        }

        groupSize++;
    }

    return dummy.next;
}
~~~

Time O(N), extra space O(1).

## 34. Linked List Components — LC 817

A component is a maximal consecutive run of nodes whose values are present in the supplied array.

~~~csharp
public int NumComponents(ListNode head, int[] nums)
{
    var selected = new HashSet<int>(nums);
    int components = 0;
    bool previousWasSelected = false;

    while (head != null)
    {
        bool currentSelected = selected.Contains(head.val);

        if (currentSelected && !previousWasSelected)
            components++;

        previousWasSelected = currentSelected;
        head = head.next;
    }

    return components;
}
~~~

Expected time O(N + M), extra space O(M), where M is nums.Length.

## 35. Linked List Random Node — LC 382

Reservoir sampling selects each node with equal probability without storing all values.

~~~csharp
public class Solution
{
    private readonly ListNode head;
    private readonly Random random = new Random();

    public Solution(ListNode head)
    {
        this.head = head;
    }

    public int GetRandom()
    {
        int chosen = 0;
        int count = 0;

        for (ListNode current = head;
             current != null;
             current = current.next)
        {
            count++;

            if (random.Next(count) == 0)
                chosen = current.val;
        }

        return chosen;
    }
}
~~~

Each node has probability 1/N of being selected. Time O(N) per call, extra space O(1).

## 36. Design Browser History — LC 1472

A doubly linked list makes Back and Forward operations direct pointer movements.

~~~csharp
public class BrowserHistory
{
    private class Node
    {
        public string Url;
        public Node Prev;
        public Node Next;

        public Node(string url)
        {
            Url = url;
        }
    }

    private Node current;

    public BrowserHistory(string homepage)
    {
        current = new Node(homepage);
    }

    public void Visit(string url)
    {
        var node = new Node(url);
        node.Prev = current;
        current.Next = node;
        current = node;
    }

    public string Back(int steps)
    {
        while (steps > 0 && current.Prev != null)
        {
            current = current.Prev;
            steps--;
        }

        return current.Url;
    }

    public string Forward(int steps)
    {
        while (steps > 0 && current.Next != null)
        {
            current = current.Next;
            steps--;
        }

        return current.Url;
    }
}
~~~

Visit O(1), each Back/Forward O(min(steps, reachable history)), extra space O(number of visited pages).

## 37. Design Circular Queue — LC 622

This implementation uses a circular singly linked list. tail.Next always points to the front node when the queue is non-empty.

~~~csharp
public class MyCircularQueue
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

    private readonly int capacity;
    private int count;
    private Node head;
    private Node tail;

    public MyCircularQueue(int k)
    {
        capacity = k;
    }

    public bool EnQueue(int value)
    {
        if (IsFull())
            return false;

        var node = new Node(value);

        if (count == 0)
        {
            head = tail = node;
            node.Next = node;
        }
        else
        {
            node.Next = head;
            tail.Next = node;
            tail = node;
        }

        count++;
        return true;
    }

    public bool DeQueue()
    {
        if (IsEmpty())
            return false;

        if (count == 1)
        {
            head = tail = null;
        }
        else
        {
            head = head.Next;
            tail.Next = head;
        }

        count--;
        return true;
    }

    public int Front()
    {
        return IsEmpty() ? -1 : head.Value;
    }

    public int Rear()
    {
        return IsEmpty() ? -1 : tail.Value;
    }

    public bool IsEmpty()
    {
        return count == 0;
    }

    public bool IsFull()
    {
        return count == capacity;
    }
}
~~~

All operations O(1), extra space O(K).

## 38. Design Circular Deque — LC 641

Use a doubly linked list with head and tail sentinels. Both ends can be updated in O(1).

~~~csharp
public class MyCircularDeque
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

    private readonly int capacity;
    private int count;
    private readonly Node head = new Node();
    private readonly Node tail = new Node();

    public MyCircularDeque(int k)
    {
        capacity = k;
        head.Next = tail;
        tail.Prev = head;
    }

    private void InsertBetween(Node node, Node before, Node after)
    {
        node.Prev = before;
        node.Next = after;
        before.Next = node;
        after.Prev = node;
        count++;
    }

    private void Remove(Node node)
    {
        node.Prev.Next = node.Next;
        node.Next.Prev = node.Prev;
        count--;
    }

    public bool InsertFront(int value)
    {
        if (IsFull()) return false;
        InsertBetween(new Node(value), head, head.Next);
        return true;
    }

    public bool InsertLast(int value)
    {
        if (IsFull()) return false;
        InsertBetween(new Node(value), tail.Prev, tail);
        return true;
    }

    public bool DeleteFront()
    {
        if (IsEmpty()) return false;
        Remove(head.Next);
        return true;
    }

    public bool DeleteLast()
    {
        if (IsEmpty()) return false;
        Remove(tail.Prev);
        return true;
    }

    public int GetFront()
    {
        return IsEmpty() ? -1 : head.Next.Value;
    }

    public int GetRear()
    {
        return IsEmpty() ? -1 : tail.Prev.Value;
    }

    public bool IsEmpty()
    {
        return count == 0;
    }

    public bool IsFull()
    {
        return count == capacity;
    }
}
~~~

All operations O(1), extra space O(K).

## 39. Delete the Middle Node — LC 2095

For an even-length list, the second of the two middle nodes is deleted.

~~~csharp
public ListNode DeleteMiddle(ListNode head)
{
    if (head == null || head.next == null)
        return null;

    ListNode previous = null;
    ListNode slow = head;
    ListNode fast = head;

    while (fast != null && fast.next != null)
    {
        previous = slow;
        slow = slow.next;
        fast = fast.next.next;
    }

    previous.next = slow.next;
    return head;
}
~~~

Time O(N), extra space O(1).

## 40. Maximum Twin Sum of a Linked List — LC 2130

The list has an even number of nodes. Pair the first node with the last, second with the second-last, and so on.

~~~csharp
private ListNode ReverseForTwinSum(ListNode head)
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

public int PairSum(ListNode head)
{
    ListNode slow = head;
    ListNode fast = head;

    while (fast.next != null && fast.next.next != null)
    {
        slow = slow.next;
        fast = fast.next.next;
    }

    ListNode second = ReverseForTwinSum(slow.next);
    ListNode secondHead = second;
    ListNode first = head;
    int maximum = int.MinValue;

    while (second != null)
    {
        maximum = Math.Max(maximum, first.val + second.val);
        first = first.next;
        second = second.next;
    }

    slow.next = ReverseForTwinSum(secondHead);
    return maximum;
}
~~~

Time O(N), extra space O(1). The second half is restored before returning.

## 41. Double a Number Represented as a Linked List — LC 2816

Digits are stored most-significant first. Reverse the list, multiply each digit, propagate carry, then reverse back.

~~~csharp
private ListNode ReverseForDouble(ListNode head)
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

public ListNode DoubleIt(ListNode head)
{
    ListNode reversed = ReverseForDouble(head);
    ListNode current = reversed;
    ListNode previous = null;
    int carry = 0;

    while (current != null)
    {
        int value = current.val * 2 + carry;
        current.val = value % 10;
        carry = value / 10;

        previous = current;
        current = current.next;
    }

    if (carry > 0)
        previous.next = new ListNode(carry);

    return ReverseForDouble(reversed);
}
~~~

Time O(N), extra space O(1). The input nodes are reused.

## 42. Merge In Between Linked Lists — LC 1669

Replace the inclusive segment from index a through b in list1 with list2.

~~~csharp
public ListNode MergeInBetween(
    ListNode list1, int a, int b, ListNode list2)
{
    ListNode beforeA = list1;

    for (int i = 0; i < a - 1; i++)
        beforeA = beforeA.next;

    ListNode afterB = beforeA.next;

    for (int i = a; i <= b; i++)
        afterB = afterB.next;

    ListNode tail2 = list2;

    while (tail2.next != null)
        tail2 = tail2.next;

    beforeA.next = list2;
    tail2.next = afterB;

    return list1;
}
~~~

Time O(N + M), extra space O(1). The problem guarantees valid indices and a non-empty list2.

## 43. Remove Nodes From Linked List — LC 2487

Remove every node that has a strictly greater value somewhere to its right. Reverse the list so the required maximum-to-the-right becomes a running maximum.

~~~csharp
private ListNode ReverseForRemoveNodes(ListNode head)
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

public ListNode RemoveNodes(ListNode head)
{
    ListNode current = ReverseForRemoveNodes(head);
    var dummy = new ListNode(0, current);
    ListNode previous = dummy;
    int maximum = int.MinValue;

    while (current != null)
    {
        if (current.val < maximum)
        {
            previous.next = current.next;
        }
        else
        {
            maximum = current.val;
            previous = current;
        }

        current = current.next;
    }

    return ReverseForRemoveNodes(dummy.next);
}
~~~

Time O(N), extra space O(1).

## 44. Design a Text Editor — LC 2296

A doubly linked list stores characters. cursor points to the character immediately before the insertion position.

~~~csharp
using System.Text;

public class TextEditor
{
    private class Node
    {
        public char Value;
        public Node Prev;
        public Node Next;

        public Node(char value = '\0')
        {
            Value = value;
        }
    }

    private readonly Node head = new Node();
    private readonly Node tail = new Node();
    private Node cursor;

    public TextEditor()
    {
        head.Next = tail;
        tail.Prev = head;
        cursor = head;
    }

    public void AddText(string text)
    {
        foreach (char ch in text)
        {
            var node = new Node(ch);
            Node right = cursor.Next;

            cursor.Next = node;
            node.Prev = cursor;
            node.Next = right;
            right.Prev = node;

            cursor = node;
        }
    }

    public int DeleteText(int k)
    {
        int deleted = 0;

        while (deleted < k && cursor != head)
        {
            Node remove = cursor;
            cursor = cursor.Prev;
            cursor.Next = remove.Next;
            remove.Next.Prev = cursor;
            deleted++;
        }

        return deleted;
    }

    public string CursorLeft(int k)
    {
        while (k > 0 && cursor != head)
        {
            cursor = cursor.Prev;
            k--;
        }

        return LastTenCharacters();
    }

    public string CursorRight(int k)
    {
        while (k > 0 && cursor.Next != tail)
        {
            cursor = cursor.Next;
            k--;
        }

        return LastTenCharacters();
    }

    private string LastTenCharacters()
    {
        var builder = new StringBuilder();
        Node current = cursor;

        while (current != head && builder.Length < 10)
        {
            builder.Append(current.Value);
            current = current.Prev;
        }

        char[] characters = builder.ToString().ToCharArray();
        Array.Reverse(characters);
        return new string(characters);
    }
}
~~~

AddText O(L), DeleteText O(min(K, characters left)), cursor movement O(min(K, available characters)), and output construction O(10). Space O(total text length).

## 45. Add Two Numbers II — LC 445

Digits are stored most-significant first. Stacks allow addition from the least-significant end without reversing the input lists.

~~~csharp
public ListNode AddTwoNumbers(ListNode l1, ListNode l2)
{
    var first = new Stack<int>();
    var second = new Stack<int>();

    while (l1 != null)
    {
        first.Push(l1.val);
        l1 = l1.next;
    }

    while (l2 != null)
    {
        second.Push(l2.val);
        l2 = l2.next;
    }

    int carry = 0;
    ListNode result = null;

    while (first.Count > 0 || second.Count > 0 || carry > 0)
    {
        int sum = carry;

        if (first.Count > 0)
            sum += first.Pop();

        if (second.Count > 0)
            sum += second.Pop();

        var node = new ListNode(sum % 10);
        node.next = result;
        result = node;

        carry = sum / 10;
    }

    return result;
}
~~~

Time O(M + N), extra space O(M + N) for the stacks and result list.

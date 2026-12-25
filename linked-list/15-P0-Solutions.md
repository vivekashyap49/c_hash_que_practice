# 15 — P0 Solutions: Questions 1–10

These are the first ten problems to master. The snippets use common LeetCode C# signatures and the ListNode shape from README.md.

## 1. Reverse Linked List — LC 206
**Pattern:** three-pointer reversal. Time O(n), extra space O(1).
~~~csharp
public ListNode ReverseList(ListNode head)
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
~~~

## 2. Middle of the Linked List — LC 876
**Pattern:** fast/slow pointers. Time O(n), extra space O(1). Returns the second middle for even length.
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

## 3. Linked List Cycle — LC 141
**Pattern:** Floyd cycle detection. Time O(n), extra space O(1).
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

## 4. Merge Two Sorted Lists — LC 21
**Pattern:** dummy node + tail. Time O(m+n), extra space O(1) when reusing nodes.
~~~csharp
public ListNode MergeTwoLists(ListNode list1, ListNode list2)
{
    var dummy = new ListNode();
    ListNode tail = dummy;

    while (list1 != null && list2 != null)
    {
        if (list1.val <= list2.val)
        {
            tail.next = list1;
            list1 = list1.next;
        }
        else
        {
            tail.next = list2;
            list2 = list2.next;
        }
        tail = tail.next;
    }

    tail.next = list1 ?? list2;
    return dummy.next;
}
~~~

## 5. Remove Duplicates from Sorted List — LC 83
**Pattern:** compare adjacent values in a sorted list. Time O(n), extra space O(1).
~~~csharp
public ListNode DeleteDuplicates(ListNode head)
{
    ListNode current = head;

    while (current != null && current.next != null)
    {
        if (current.val == current.next.val)
            current.next = current.next.next;
        else
            current = current.next;
    }
    return head;
}
~~~

## 6. Remove Linked List Elements — LC 203
**Pattern:** dummy node handles deletion at the head. Time O(n), extra space O(1).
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

## 7. Palindrome Linked List — LC 234
**Pattern:** find first-half end, reverse second half, compare, then restore the list. Time O(n), extra space O(1).
~~~csharp
private ListNode Reverse(ListNode head)
{
    ListNode previous = null, current = head;
    while (current != null)
    {
        ListNode next = current.next;
        current.next = previous;
        previous = current;
        current = next;
    }
    return previous;
}

public bool IsPalindrome(ListNode head)
{
    if (head == null || head.next == null) return true;

    ListNode slow = head, fast = head;
    while (fast.next != null && fast.next.next != null)
    {
        slow = slow.next;
        fast = fast.next.next;
    }

    ListNode second = Reverse(slow.next);
    ListNode secondHead = second;
    ListNode first = head;
    bool isPalindrome = true;

    while (second != null)
    {
        if (first.val != second.val)
        {
            isPalindrome = false;
            break;
        }
        first = first.next;
        second = second.next;
    }

    slow.next = Reverse(secondHead);
    return isPalindrome;
}
~~~

## 8. Intersection of Two Linked Lists — LC 160
**Pattern:** pointer switching. Time O(m+n), extra space O(1). Intersection means the same node reference, not equal values.
~~~csharp
public ListNode GetIntersectionNode(ListNode headA, ListNode headB)
{
    ListNode a = headA, b = headB;

    while (a != b)
    {
        a = (a == null) ? headB : a.next;
        b = (b == null) ? headA : b.next;
    }
    return a;
}
~~~

## 9. Remove Nth Node From End — LC 19
**Pattern:** fixed gap + dummy. Time O(n), extra space O(1). The platform guarantees n is valid.
~~~csharp
public ListNode RemoveNthFromEnd(ListNode head, int n)
{
    var dummy = new ListNode(0, head);
    ListNode fast = dummy, slow = dummy;

    for (int i = 0; i < n; i++)
        fast = fast.next;

    while (fast.next != null)
    {
        fast = fast.next;
        slow = slow.next;
    }

    slow.next = slow.next.next;
    return dummy.next;
}
~~~

## 10. Add Two Numbers — LC 2
**Pattern:** digit-by-digit addition with carry. Time O(max(m,n)), extra space O(max(m,n)) for the result.
~~~csharp
public ListNode AddTwoNumbers(ListNode l1, ListNode l2)
{
    var dummy = new ListNode();
    ListNode tail = dummy;
    int carry = 0;

    while (l1 != null || l2 != null || carry > 0)
    {
        int sum = carry;

        if (l1 != null)
        {
            sum += l1.val;
            l1 = l1.next;
        }

        if (l2 != null)
        {
            sum += l2.val;
            l2 = l2.next;
        }

        carry = sum / 10;
        tail.next = new ListNode(sum % 10);
        tail = tail.next;
    }

    return dummy.next;
}
~~~

## P0 mastery checklist
- Can reverse without losing nodes.
- Can explain Floyd's algorithm.
- Can use a dummy node confidently.
- Can compare node references for intersection.
- Can maintain a carry after both lists end.

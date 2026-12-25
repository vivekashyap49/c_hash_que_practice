# 06 — Merging and Sorted Lists

## 1. Merge two sorted lists — LC 21
Use a dummy node and a tail pointer. Attach the smaller current node, then append the remainder.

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
Time O(m+n), extra space O(1) when reusing existing nodes.

## 2. Merge K sorted lists — LC 23
Options:
- Divide and conquer: repeatedly merge pairs.
- Min-priority queue: always extract the smallest current node.

A min-priority queue solution is in P2. PriorityQueue<TElement,TPriority> requires .NET 6+.

## 3. Sort a linked list — LC 148
Merge sort is suitable because finding the middle and merging lists are both pointer-friendly:
1. Split at the middle.
2. Recursively sort both halves.
3. Merge sorted halves.

Time O(n log n), recursion space O(log n).

## 4. Insertion sort list — LC 147
Maintain a sorted prefix. For each next node, find its insertion point in the sorted prefix and insert it. Worst-case time O(n²), extra space O(1).

## 5. Merge invariant
At every step, the result list is sorted and contains exactly the nodes already selected from the two input prefixes.

## 6. Reusing nodes vs allocating nodes
Reusing nodes saves memory but changes the input lists. Allocating new nodes preserves inputs but uses O(n) extra nodes. Follow the problem's expectations.

## 7. Common mistakes
- Forgetting to advance the tail after attaching a node.
- Losing the unprocessed remainder.
- Failing when one input list is empty.
- Accidentally connecting a node to itself.
- Using a priority queue without a stable tie-breaker when deterministic order matters.

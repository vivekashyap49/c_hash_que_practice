# 08 — Pattern Recognition and Correctness Reasoning

| Clue in question | Pattern |
|---|---|
| Reverse links | Three-pointer reversal |
| Middle node | Slow/fast pointers |
| Cycle exists? | Floyd slow/fast |
| Find cycle entry | Floyd + reset one pointer |
| kth from end | Two pointers with K-node gap |
| Remove head safely | Dummy node |
| Merge sorted lists | Dummy + tail |
| Palindrome | Middle + reverse half + compare |
| Reorder first/last alternately | Middle + reverse + merge |
| Reverse each K nodes | Group boundary + reversal |
| Sort linked list | Merge sort |
| Random pointer | Hash map or interleaving |
| O(1) LRU operations | Hash map + doubly linked list |
| Zero-sum consecutive nodes | Prefix sum + dictionary |

## Pointer reasoning questions
Before coding, answer:
1. What does each reference point to?
2. Which portion of the list is already processed?
3. Which reference preserves the unprocessed remainder?
4. Can the head change? If yes, would a dummy node help?
5. Is the list allowed to be modified?
6. What happens for null and one-node input?

## Prove a reversal
At each iteration, previous is the head of the reversed prefix and current is the head of the unprocessed suffix. Saving next before reversing the current link preserves the suffix. Each iteration moves one node from suffix to prefix, so the algorithm terminates after n iterations.

## Prove Floyd cycle detection
If a cycle exists, fast gains one node per iteration relative to slow. Their relative distance cycles through residues modulo the cycle length and eventually becomes zero. If no cycle exists, fast reaches null.

## Prove merge correctness
Always attach the smaller of the two current heads. No remaining node in either sorted list can be smaller than that selected node. Thus the output remains sorted.

## Avoid false assumptions
- A linked list is not automatically sorted.
- Two equal values may belong to different node objects.
- A node's next reference may form a cycle.
- A platform may supply its own node class and field names.
- O(1) pointer changes do not make finding the position O(1).

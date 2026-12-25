# 18 — Edge Cases and Final Test Checklist

## Edge cases by operation

### Traversal and search
- Empty list.
- One node.
- Target at head or tail.
- Target absent.
- Duplicate values.

### Reversal
- Empty list.
- One node.
- Two nodes.
- Entire list.
- Reversed segment starts at head.
- Reversed segment ends at tail.
- K larger than remaining node count.

### Fast/slow pointers
- Empty list.
- One node without a cycle.
- One node pointing to itself.
- Cycle begins at head.
- Cycle begins after a non-cyclic prefix.
- Even and odd list lengths.

### Merge and sort
- One or both input lists empty.
- Equal values in both lists.
- Very different list lengths.
- Negative values.
- Verify no nodes are lost or duplicated.

### Remove nth from end
- n = 1 (remove tail).
- n = list length (remove head).
- One-node list.
- Validate n if not guaranteed by constraints.

### Add Two Numbers
- Different lengths.
- Final carry remains.
- Zero represented by a single node.
- Example: 9 -> 9 plus 1 -> result 0 -> 0 -> 1.

### LRU cache
- Capacity zero if permitted.
- Capacity one.
- Get missing key.
- Update existing key.
- Evict least recently used key.
- Get moves item to most-recent position.

## Small dry-run examples

| Problem | Input | Expected |
|---|---|---|
| Reverse list | 1 -> 2 -> 3 | 3 -> 2 -> 1 |
| Middle node | 1 -> 2 -> 3 -> 4 | node 3 |
| Cycle | 1 -> 2 -> 3 -> 2... | true |
| Merge | 1 -> 3 and 2 -> 4 | 1 -> 2 -> 3 -> 4 |
| Remove nth | 1 -> 2 -> 3 -> 4 -> 5, n=2 | 1 -> 2 -> 3 -> 5 |
| Palindrome | 1 -> 2 -> 2 -> 1 | true |
| Add numbers | 2 -> 4 -> 3 plus 5 -> 6 -> 4 | 7 -> 0 -> 8 |
| Swap pairs | 1 -> 2 -> 3 -> 4 | 2 -> 1 -> 4 -> 3 |
| Rotate | 1 -> 2 -> 3 -> 4 -> 5, k=2 | 4 -> 5 -> 1 -> 2 -> 3 |
| K-group | 1 -> 2 -> 3 -> 4 -> 5, k=2 | 2 -> 1 -> 4 -> 3 -> 5 |

## Final checklist
- [ ] I know the exact supplied node class.
- [ ] I never lose the unprocessed remainder.
- [ ] I return the new head after head-changing operations.
- [ ] I use a dummy node when the head may change.
- [ ] I compare node references for identity.
- [ ] I guard null before dereferencing.
- [ ] I avoid accidental cycles.
- [ ] I handle incomplete final K-groups correctly.
- [ ] I state time and auxiliary-space complexity.
- [ ] I test empty, one-node and two-node lists.
- [ ] I know whether the solution mutates the original list.

# 17 — Hashing Complexity, Edge Cases and Common Mistakes

## Complexity guide

| Operation / pattern | Average expected time | Extra space |
|---|---:|---:|
| HashSet Add / Contains / Remove | O(1) | O(n) |
| Dictionary lookup / update | O(1) | O(n) |
| Frequency counting | O(n) | O(k) |
| Two Sum | O(n) | O(n) |
| Group Anagrams by sorting | O(n*k log k) | O(n*k) |
| Longest Consecutive Sequence | O(n) | O(n) |
| Prefix sum + frequency | O(n) | O(n) |
| Top K via frequency buckets | O(n) | O(n) |
| LRU Get / Put | O(1) | O(capacity) |

Hash-table operations are average expected bounds. A pathological collision pattern can degrade performance.

## Edge cases to test
- Empty array or empty string.
- One element.
- All values identical.
- All values distinct.
- Negative values.
- Zero values.
- Duplicate values at distance exactly k.
- k = 0 for nearby-duplicate questions.
- Negative prefix sums.
- Prefix sum larger than Int32 range.
- Negative remainder in modulo problems.
- Pair complement or doubled value overflow.
- Multiple keys with the same frequency.
- Missing key in a dictionary.
- Empty list before GetRandom.
- Capacity zero in a cache if custom constraints permit it.

## Common mistakes
1. Using Dictionary.Add when a key may already exist.
2. Forgetting to increment an existing frequency.
3. Looking up prefix-k after inserting the current prefix.
4. Forgetting the initial prefix state 0.
5. Storing the latest index when the longest range requires the earliest.
6. Using a sliding window with negative numbers without proving validity.
7. Forgetting to normalize negative modulo.
8. Using int for a large prefix sum or pair count.
9. Assuming HashSet iteration is sorted.
10. Using an array reference as a sequence-equality key.
11. Checking only one direction in a bijection problem.
12. Forgetting to update the moved element's index in RandomizedSet removal.
13. Removing the LRU node from the list but not the dictionary, or vice versa.

## Count vs longest: a critical decision
For a prefix state P:
- Count problem: store frequency[P].
- Longest problem: store earliestIndex[P].
- Latest occurrence problems: store latestIndex[P].

Do not copy a prefix-sum template before deciding what the map must remember.

## Explain your solution
A strong explanation should cover:
1. What is the hash key?
2. What does its value represent?
3. Why is lookup sufficient?
4. When is the map updated?
5. What is the average time and extra space?
6. What edge case could break a careless implementation?

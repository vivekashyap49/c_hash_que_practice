# 12 — PRA / IPA-Style Trie Practice

These are original assessment-style exercises, not verified questions from a particular TCS PRA/IPA exam.

## P0 — Implement from scratch

1. Implement a Trie with Insert, Search and StartsWith.
2. Insert five words and explain which prefixes are terminal.
3. Count how many inserted words start with a given prefix.
4. Delete a word without deleting nodes shared by other words.
5. Search a word pattern where dot matches any one character.
6. Replace every sentence word with the shortest matching dictionary root.
7. Implement MapSum with key updates.
8. Return the top three lexicographically smallest suggestions for each typed prefix.

## P1 — Combine Trie with another pattern

9. Find all words from a dictionary that appear in a character board.
10. Find the longest word whose every prefix is present.
11. Count subarrays or pairs using a binary trie and XOR.
12. Find the shortest encoding of words using a reversed trie.
13. Check whether a word can be formed by concatenating dictionary words.
14. Find the minimum number of dictionary prefixes needed to form a target.
15. Count earlier words that are both a prefix and suffix of the current word.

## P2 — Stretch exercises

16. Implement maximum XOR under a query threshold.
17. Implement a stream checker with reversed words.
18. Build a suffix trie that returns the best matching container word.
19. Solve Word Search II using trie pruning.
20. Design a file system with path components stored in a trie.

## Viva / theory questions

1. What is a Trie and why is it called a prefix tree?
2. What does a terminal flag represent?
3. What is the difference between Search and StartsWith?
4. What is the time complexity of Insert and Search?
5. Why can a trie use more memory than a HashSet?
6. When should you use a Dictionary child map instead of an array?
7. How do you delete a word when it shares a prefix with another word?
8. How do PassCount and EndCount differ?
9. How does wildcard search work?
10. Why does autocomplete use DFS?
11. Why do reversed tries help with suffix matching?
12. How does a binary trie maximize XOR?
13. Why do maximum-XOR solutions start at the highest bit?
14. How can a trie be combined with DP for Word Break?
15. What is trie pruning in Word Search II?

## Coding answer checklist

For every problem, explain:
- **Node state:** children, terminal flag, count, sum, best index or bit children.
- **Invariant:** what each node represents.
- **Transition:** which child is followed or created.
- **Termination:** when a word/prefix/query is complete.
- **Complexity:** time and auxiliary space.
- **Edge cases:** empty string, duplicates, missing prefix, shared path, wildcard, maximum bit.

## Suggested practice timing

- Basic Trie operations: 20 minutes.
- Wildcard search: 20 minutes.
- Prefix count / MapSum: 25 minutes.
- Trie + DP: 30–40 minutes.
- Binary trie: 30 minutes.
- Word Search II: 45 minutes.


## P3 — Additional coding exercises

21. **Palindrome Pairs:** use a reversed Trie and palindrome checks to find index pairs.
22. **Search Autocomplete System:** maintain the top three sentences by frequency and lexicographical order at every prefix.
23. **Maximum Genetic Difference Query:** maintain a counted binary Trie along a tree DFS path.
24. **Delete Duplicate Folders:** serialize child structures and intern signatures.
25. **Implement Trie II:** support duplicate insertions, exact counts, prefix counts and erase.
26. **Design In-Memory File System:** represent directory components as Trie edges and store file content at terminal nodes.
27. **Longest Valid Substring:** use a reversed Trie with a sliding-window left boundary.
28. **Count Words With a Given Prefix:** use PassCount or compare with a direct StartsWith scan.
29. **Minimum Cost to Convert String II:** outline a Trie + shortest-path + DP approach; attempt only after advanced graph practice.

Selected solutions are in [15-P3-Additional-Solutions.md](15-P3-Additional-Solutions.md).

## Extra viva questions

16. Why does a Trie node need both PassCount and EndCount?
17. Why should duplicate-folder signatures use child signature IDs rather than repeatedly copying full subtrees?
18. Why does a reversed Trie turn suffix matching into prefix matching?
19. Why does a binary Trie need a count field when values are removed during DFS?
20. Why is the top-three autocomplete cache still correct when one sentence frequency changes?

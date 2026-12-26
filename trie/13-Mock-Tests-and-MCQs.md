# 13 — Trie Mock Tests and MCQs

Attempt the questions before checking the answer key.

## Mock Test 1 — Fundamentals

**1. What does a Trie primarily store efficiently?**
- A. Sorted numbers
- B. Strings and their prefixes
- C. Graph edges
- D. Heap priorities

**2. Which field distinguishes a complete word from a prefix-only path?**
- A. Parent
- B. IsWord / terminal
- C. Depth
- D. HashCode

**3. If only "apple" is inserted, what does Search("app") return?**
- A. true
- B. false
- C. null
- D. compile error

**4. What is the typical time complexity of searching a word of length L?**
- A. O(1)
- B. O(log N)
- C. O(L)
- D. O(N²)

**5. Which child structure supports arbitrary characters most flexibly?**
- A. Node[2]
- B. Node[26]
- C. Dictionary<char, Node>
- D. int[10]

## Mock Test 2 — Patterns

**1. In wildcard search, what does dot usually mean?**
- A. End of word
- B. Any one character
- C. Any suffix
- D. Delete a character

**2. How do you prevent a trie from deleting a shared prefix path?**
- A. Delete the root
- B. Remove only nodes that are non-terminal and have no children
- C. Clear all children
- D. Rebuild the trie after every search

**3. What extra field supports prefix-frequency queries?**
- A. PassCount
- B. HashCode
- C. Height only
- D. ParentName

**4. Why use a reversed trie for suffix queries?**
- A. It sorts words
- B. It turns suffix matching into prefix matching
- C. It removes duplicates
- D. It reduces alphabet size

**5. In a binary trie for maximum XOR, which bit should be processed first?**
- A. Least significant
- B. Most significant
- C. Random
- D. Only the sign bit

## Mock Test 3 — C# implementation

**1. Which expression maps lowercase a–z to 0–25?**
- A. ch + 'a'
- B. ch - 'a'
- C. ch * 26
- D. (int)ch / 26

**2. What should Search return if the path exists but the final node is not terminal?**
- A. true
- B. false
- C. -1
- D. throw

**3. Which method retrieves a dictionary value and reports whether the key exists?**
- A. Contains
- B. TryGetValue
- C. ToArray
- D. GetHashCode

**4. For a trie using Node[26], what is the child index for character 'c'?**
- A. 1
- B. 2
- C. 3
- D. 26

**5. What is the typical time complexity of a fixed 31-bit binary trie query?**
- A. O(N)
- B. O(log N)
- C. O(31), treated as O(1) for fixed width
- D. O(N²)

## Mock Test 4 — Advanced Trie patterns

**1. Which field counts all inserted words that pass through a prefix node?**
- A. EndCount
- B. PassCount
- C. WordIndex
- D. SignatureId

**2. In a counted binary Trie, why is a count needed at each node?**
- A. To sort values
- B. To know whether a branch still contains an active value
- C. To mark a word terminal
- D. To store the original array index

**3. What does reversing every dictionary word help with?**
- A. Prefix matching
- B. Suffix matching
- C. Sorting integers
- D. Removing duplicate characters

**4. In Palindrome Pairs, why is a remaining suffix checked for palindrome status?**
- A. So the unmatched part can mirror the reversed Trie word
- B. To count vowels
- C. To sort the words
- D. To remove empty strings

**5. What should happen when deleting a word that shares a path with a longer word?**
- A. Delete the entire path
- B. Clear the terminal marker and preserve shared nodes
- C. Delete the root
- D. Rebuild every word

**6. What is the purpose of interning duplicate-folder signatures?**
- A. Avoid repeatedly copying full descendant serializations
- B. Sort the original paths
- C. Count characters in file content
- D. Compress the input strings

**7. For autocomplete, how are equal-frequency sentences ordered?**
- A. Shortest first
- B. Latest inserted first
- C. Lexicographically ascending
- D. Reverse alphabetical

**8. In a file-system Trie, what represents a path step?**
- A. One character only
- B. A complete path component between slashes
- C. One integer bit
- D. A word frequency

**9. Why does a reversed Trie help in the longest valid substring problem?**
- A. It checks forbidden words ending at the current right endpoint
- B. It sorts forbidden words
- C. It removes the need for a window
- D. It makes every search O(1)

**10. Why is a direct Trie walk for every target start potentially too slow in the larger #3292 variant?**
- A. It can revisit many target characters from many start positions
- B. Trie edges are not searchable
- C. The target must be sorted
- D. C# does not support recursion

## Answer key

### Mock Test 1
1. B
2. B
3. B
4. C
5. C

### Mock Test 2
1. B
2. B
3. A
4. B
5. B

### Mock Test 3
1. B
2. B
3. B
4. B
5. C

## Short coding test

1. Implement Insert, Search and StartsWith.
2. Add a Delete method that preserves shared prefixes.
3. Implement wildcard Search with dot.
4. Count words starting with a prefix.
5. Implement maximum XOR with a binary trie.

## Final revision

- Trie = prefix tree.
- Terminal flag = complete word.
- Search = path exists + terminal.
- StartsWith = path exists.
- Prefix count = PassCount.
- Duplicate count = EndCount.
- Wildcard = DFS over children.
- Suffix search = reverse the words.
- Maximum XOR = greedy opposite bit from MSB.
- Word Search II = trie + backtracking + pruning.


### Mock Test 4
1. B
2. B
3. B
4. A
5. B
6. A
7. C
8. B
9. A
10. A

## P3 coding mini-mock

### Task A — Count Words With a Given Prefix
Input: words = ["pay","attention","practice","attend"], pref = "at"  
Expected output: 2

### Task B — Length of the Longest Valid Substring
Input: word = "cbaaaabc", forbidden = ["aaa","cb"]  
Expected output: 4

### Task C — Lexicographical Numbers
Input: n = 13  
Expected output: [1,10,11,12,13,2,3,4,5,6,7,8,9]

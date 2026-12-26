# 16 — Dynamic Programming Mock Tests and MCQs

Attempt each question before checking the answer key.

## Mock Test 1 — Fundamentals

**1. Which two properties commonly indicate DP is useful?**
- A. Overlapping subproblems and optimal substructure
- B. Sorted input and unique values
- C. Negative numbers and cycles
- D. Hashing and recursion only

**2. What is memoization?**
- A. Sorting the states
- B. Caching answers to recursive subproblems
- C. Removing base cases
- D. Using two pointers

**3. In Fibonacci, what are the base values?**
- A. F(0)=1, F(1)=1
- B. F(0)=0, F(1)=1
- C. F(0)=1, F(1)=0
- D. F(0)=0, F(1)=0

**4. What should you define before writing a DP transition?**
- A. Variable names
- B. State meaning
- C. Output formatting
- D. Sorting order

**5. What does dp[i] mean in House Robber's standard prefix formulation?**
- A. Money robbed at house i only
- B. Maximum money from the first i houses
- C. Number of houses
- D. Minimum number of houses

## Mock Test 2 — Knapsack and loop direction

**1. For 0/1 knapsack with a 1D array, capacity is iterated:**
- A. Upward
- B. Downward
- C. Randomly
- D. Only once at capacity 0

**2. For unbounded knapsack, capacity is iterated:**
- A. Upward
- B. Downward
- C. Randomly
- D. Only once at capacity 0

**3. Coin Change II loops over coins first to count:**
- A. Ordered permutations
- B. Unordered combinations
- C. Minimum coins
- D. Maximum coin value

**4. In subset-sum DP, why is dp[0] true?**
- A. Every positive number is zero
- B. The empty subset makes sum zero
- C. The first array element is ignored
- D. The target must be positive

**5. In counting DP, what does dp[0] = 1 often represent?**
- A. One way to make an empty target using no choices
- B. No possible answer
- C. Infinite ways
- D. One selected item

## Mock Test 3 — Strings and advanced DP

**1. LCS is about:**
- A. Contiguous substring only
- B. Subsequence preserving relative order
- C. Sorted characters
- D. Palindrome only

**2. Longest Common Substring requires:**
- A. Contiguous matching characters
- B. Any characters in any order
- C. Sorted strings
- D. Equal string lengths

**3. In Decode Ways, can '0' be decoded alone?**
- A. Yes
- B. No

**4. What does the stock cooldown state machine need to remember?**
- A. Only today's price
- B. Whether it holds, sold today, or is resting
- C. Only the minimum price
- D. The number of array duplicates

**5. What does a bitmask represent in Can I Win?**
- A. The remaining target only
- B. Which numbers have already been used
- C. The recursion depth only
- D. The maximum possible score only

## Answer key

### Mock Test 1
1. A
2. B
3. B
4. B
5. B

### Mock Test 2
1. B
2. A
3. B
4. B
5. A

### Mock Test 3
1. B
2. A
3. B
4. B
5. B

## Interview questions
1. Explain a DP recurrence using the last decision.
2. How do you prove a DP recurrence by induction?
3. Why can a 2D DP table sometimes be compressed to 1D?
4. What information is lost when you compress a DP state?
5. Explain why loop order changes combination counting into permutation counting.
6. How does interval DP differ from prefix DP?
7. What is a state machine in stock problems?
8. Why is a memoization sentinel sometimes unsafe?
9. When is a greedy solution better than DP?
10. What is the time complexity of bitmask DP with n subset elements?

## 10-minute revision
- State → transition → base case → order → answer.
- Memoization is top-down; tabulation is bottom-up.
- 0/1 knapsack: descending capacity.
- Unbounded knapsack: ascending capacity.
- Coin Change: min coins; Coin Change II: count combinations.
- LCS is subsequence; common substring is contiguous.
- Stock problems require clearly defined holding states.
- Interval DP often fills by increasing interval length.
- Bitmask DP is for small n.


## Mock Test 4 — Advanced pattern recognition

**1. Why does Maximum Product Subarray track both maximum and minimum products ending at an index?**
- A. The array is sorted
- B. A negative value can turn the minimum product into the maximum
- C. To count duplicates
- D. To avoid using a loop

**2. In Frog Jump, what information belongs in the state?**
- A. Stone position only
- B. Previous jump length only
- C. Stone position and previous jump length
- D. Total number of stones only

**3. Why are equal-width envelopes sorted by descending height in Russian Doll Envelopes?**
- A. To make sorting stable
- B. To prevent equal-width envelopes from both entering a strictly increasing height subsequence
- C. To sort by area
- D. To remove duplicates

**4. Dungeon Game is usually computed from:**
- A. Top-left to bottom-right
- B. Bottom-right toward top-left
- C. Left to right only
- D. A BFS queue

**5. What does dp[e] represent in the moves-based Super Egg Drop solution after a fixed number of moves?**
- A. Minimum eggs required
- B. Maximum floors testable with e eggs
- C. The floor where the egg breaks
- D. Total eggs already broken

**6. In Longest Arithmetic Subsequence, what is a natural key for each ending-index DP map?**
- A. Sum
- B. Difference between adjacent selected values
- C. Product
- D. Array index parity

**7. In dice-roll counting DP, why is modulo applied during each addition?**
- A. To sort outcomes
- B. To keep intermediate values bounded
- C. To change combinations into permutations
- D. To remove zero sums

**8. In Minimum Cost Tree From Leaf Values interval DP, what does a split represent?**
- A. The last balloon to burst
- B. The boundary between the left and right subtrees
- C. A graph edge
- D. A stock transaction

**9. In Paint House with three colors, why compute all next color costs before overwriting old costs?**
- A. To preserve the previous-house states
- B. To sort the colors
- C. To avoid recursion
- D. To count all colorings twice

**10. In Maximum Score from Performing Multiplication Operations, why can the right index be derived from operation count and left choices?**
- A. Every step removes exactly one number from either end
- B. The array is sorted
- C. Multipliers are positive
- D. The right side is always fixed

### Mock Test 4 answer key
1. B
2. C
3. B
4. B
5. B
6. B
7. B
8. B
9. A
10. A

## Coding mini-mock — attempt before opening solutions

### Task A — Perfect Squares
Input: n = 12  
Expected output: 3  
Reason: 12 = 4 + 4 + 4.  
Reference: Question 46 in [P3 solutions](20-P3-Additional-DP-Solutions.md).

### Task B — Minimum Falling Path Sum
Input: matrix = [[2,1,3],[6,5,4],[7,8,9]]  
Expected output: 13  
Reference: Question 49 in [P3 solutions](20-P3-Additional-DP-Solutions.md).

### Task C — Frog Jump
Input: stones = [0,1,3,5,6,8,12,17]  
Expected output: true  
Reference: Question 51 in [P3 solutions](20-P3-Additional-DP-Solutions.md).


## Mock Test 5 — Tree, partition and bitmask DP

**1. In House Robber III, what should a subtree return?**
- A. Only the maximum value of one node
- B. Two values: best if the node is robbed and best if it is skipped
- C. The tree height only
- D. A sorted list of node values

**2. In Binary Tree Maximum Path Sum, what is returned from a node to its parent?**
- A. A path using both children
- B. The best one-sided gain through the node
- C. The global maximum path
- D. The sum of the whole subtree

**3. In Minimum Cost to Cut a Stick, why is the cost of the current cut the full interval length?**
- A. The cut is made while that entire segment still exists
- B. Every cut costs one
- C. The smaller intervals are ignored
- D. The stick length is fixed to one

**4. If the number of jobs is smaller than the number of required days, the answer is:**
- A. 0
- B. -1
- C. The largest job difficulty
- D. The sum of all jobs

**5. In Number of Ways to Stay in the Same Place, which previous positions can reach position p in one move?**
- A. Only p
- B. p-1, p and p+1
- C. Only p+1
- D. Every position

**6. What information must Unique Paths III memoize?**
- A. Current cell only
- B. Visited mask only
- C. Current cell and visited mask
- D. Number of rows only

**7. How is a predecessor of a word found in Longest String Chain?**
- A. Sort its letters
- B. Delete one character and check the shorter word
- C. Reverse the word
- D. Remove the first and last characters together

**8. In Largest Divisible Subset, after sorting, when can nums[i] extend a subset ending at nums[j]?**
- A. nums[j] % nums[i] == 0
- B. nums[i] % nums[j] == 0
- C. nums[i] == nums[j] only
- D. nums[i] + nums[j] is even

**9. If two current characters are equal in Minimum ASCII Delete Sum, what is the transition?**
- A. Delete both
- B. Delete the larger character
- C. Move diagonally without deletion cost
- D. Add both ASCII values

**10. In Maximize Score After N Operations, how is the current operation number derived?**
- A. Number of set bits divided by two, plus one
- B. Number of zero bits
- C. Current recursion depth plus two
- D. Number of unpaired values

### Mock Test 5 — Answer key
1. B
2. B
3. A
4. B
5. B
6. C
7. B
8. B
9. C
10. A

## P4 coding mini-mock

### Task D — House Robber III
Tree level order: [3,2,3,null,3,null,1]  
Expected output: 7.

### Task E — Minimum Cost to Cut a Stick
n = 7, cuts = [1,3,4,5]  
Expected output: 16.

### Task F — Minimum Difficulty of a Job Schedule
jobDifficulty = [6,5,4,3,2,1], d = 2  
Expected output: 7.

### Task G — Unique Paths III
grid = [[1,0,0,0],[0,0,0,0],[0,0,2,-1]]  
Expected output: 2.

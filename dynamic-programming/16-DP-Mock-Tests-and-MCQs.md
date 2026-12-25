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

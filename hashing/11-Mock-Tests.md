# 11 — Hashing Mock Tests (C#)

Attempt the questions without opening the answer key. Suggested time: 20 minutes per test.

## Test 1 — C# collections
1. Which collection stores unique values?
2. Which collection stores key-value pairs?
3. What does HashSet.Add return when the value already exists?
4. What does Dictionary.TryGetValue return?
5. What is the average expected lookup time in a hash set?
6. Does Dictionary allow duplicate keys?
7. Which structure is suitable for counting frequencies?
8. Does HashSet automatically sort values?
9. What is the use of StringComparer.OrdinalIgnoreCase?
10. What happens when Dictionary.Add is called with an existing key?

## Test 2 — Pattern recognition
1. Best basic pattern for Two Sum?
2. Best structure for Contains Duplicate?
3. What should be stored for counting subarrays with sum K?
4. What should be stored for the longest subarray with sum K?
5. Why initialize prefix frequency with 0 -> 1?
6. Which prefix state is useful for Subarray Sums Divisible by K?
7. Why use two dictionaries for Isomorphic Strings?
8. Which technique solves Longest Consecutive Sequence in expected O(n)?
9. What does a canonical key do in Group Anagrams?
10. Why can a normal sliding window fail when negative numbers are allowed?

## Test 3 — Coding
1. Implement Contains Duplicate.
2. Implement Two Sum.
3. Count the frequency of every integer.
4. Count subarrays with sum K.
5. Find the longest consecutive sequence.

## Answer key — Test 1
1. HashSet<T>
2. Dictionary<TKey,TValue>
3. false
4. It indicates whether the key exists and outputs the value.
5. O(1) average expected
6. No
7. Dictionary<TKey,TValue>
8. No
9. Case-insensitive ordinal string comparison
10. It throws an exception

## Answer key — Test 2
1. Dictionary from value to index
2. HashSet
3. Frequency of each prefix sum
4. Earliest index of each prefix sum
5. It represents the empty prefix before index zero.
6. Prefix sum remainder modulo K
7. To enforce a one-to-one mapping
8. HashSet with sequence-start detection
9. It maps equivalent items to the same key.
10. Negative values can make the sum move in either direction.

## Evaluation checklist
- Exact method signature and return type.
- Correct handling of duplicate values.
- Correct order of prefix lookup and insertion.
- Earliest index retained for longest-range problems.
- Negative values and zero tested.
- No unnecessary nested loops.
- Time and space complexity stated.

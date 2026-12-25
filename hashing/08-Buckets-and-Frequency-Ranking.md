# 08 — Buckets, Frequency Ranking and Hash-Based Grouping

## 1. Bucket idea
When a value belongs to a limited range, place it in a bucket indexed by that value or frequency. For a frequency problem on n elements, no frequency exceeds n, so an array of n+1 buckets is enough.

## 2. Top K Frequent Elements — #347
1. Count each number with a dictionary.
2. Create n+1 buckets.
3. Put each number in the bucket matching its frequency.
4. Traverse buckets from high frequency to low until k values are collected.

Expected time O(n), extra space O(n).

## 3. Sort Characters by Frequency — #451
Count each character, group characters by frequency, then append from highest frequency to lowest. The order among equal-frequency characters is not important unless the statement says otherwise.

## 4. Group Anagrams — #49
Sorted-string key is straightforward. For lowercase a-z, a 26-count signature can avoid sorting each word. If building a string signature, include delimiters or fixed-width encoding so different count arrays cannot accidentally create the same key.

## 5. Hash map vs heap vs sorting
- Hash map: count values.
- Bucket array: efficient when the key range is bounded.
- Heap: useful for streaming or when only a few top values are needed.
- Sorting: simpler when O(n log n) is acceptable.

## 6. Avoid unnecessary complexity
For a small input, sorting a frequency dictionary may be easier to explain and less error-prone. Choose buckets when their bounded range gives a meaningful benefit.

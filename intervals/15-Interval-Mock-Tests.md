# 15 — Interval Mock Tests and MCQs

Attempt each question before checking the answer key.

## Mock Test 1 — Fundamentals

**1. Which sorting order is the standard first step for merging intervals?**
- A. End descending
- B. Start ascending
- C. Length descending
- D. Random order

**2. For closed intervals [1, 3] and [3, 5], do they overlap?**
- A. Yes
- B. No
- C. Only if lengths match
- D. Cannot determine

**3. For half-open intervals [1, 3) and [3, 5), do they overlap?**
- A. Yes
- B. No
- C. Always
- D. Only if both are integers

**4. What is the usual time complexity of sorting N intervals?**
- A. O(1)
- B. O(log N)
- C. O(N log N)
- D. O(N²)

**5. Which sorting order is used for maximum non-overlapping activities?**
- A. Start ascending
- B. End ascending
- C. End descending
- D. Length descending

## Mock Test 2 — Heaps and sweep line

**1. What does the min-heap store in Meeting Rooms II?**
- A. Meeting start times
- B. Meeting end times for allocated rooms
- C. Room names only
- D. Meeting durations only

**2. For half-open meetings, when can a room be reused?**
- A. Old end < new start only
- B. Old end <= new start
- C. Old end > new start
- D. Never

**3. For inclusive intervals in Minimum Number of Groups, when can a group be reused?**
- A. End <= start
- B. End < start
- C. End >= start
- D. Always

**4. A sweep-line algorithm mainly processes:**
- A. Tree nodes
- B. Start and end events in sorted order
- C. Hash collisions
- D. Recursion states

**5. What does a difference array store?**
- A. Only the original intervals
- B. Changes at event coordinates
- C. Sorted interval lengths
- D. The median endpoint

## Mock Test 3 — C# and problem patterns

**1. Which C# collection is a built-in min-priority queue in .NET 6+?**
- A. Stack<T>
- B. Queue<T>
- C. PriorityQueue<TElement, TPriority>
- D. HashSet<T>

**2. Which comparison detects overlap for two half-open intervals A and B?**
- A. A.start <= B.end && B.start <= A.end
- B. A.start < B.end && B.start < A.end
- C. A.end < B.start
- D. A.start == B.start

**3. Which method is suitable for finding intersections of two sorted disjoint interval lists?**
- A. Nested loops only
- B. Two pointers
- C. DFS
- D. Binary heap only

**4. Weighted interval scheduling usually needs:**
- A. Greedy by earliest finish only
- B. DP plus binary search for the next compatible job
- C. A stack only
- D. BFS

**5. For an inclusive interval [start, end], what is its integer length?**
- A. end - start
- B. end - start + 1
- C. start + end
- D. end / start

## Mock Test 4 — Advanced intervals

**1. For half-open intervals [2, 5) and [5, 8), do they overlap?**
- A. Yes
- B. No
- C. Only if lengths match
- D. Cannot determine

**2. In Reschedule Meetings I, rescheduling at most k meetings combines how many consecutive gaps?**
- A. k
- B. k + 1
- C. 2k
- D. n - k

**3. In Reschedule Meetings II, why must the extra gap be non-adjacent to the meeting being moved?**
- A. The meeting must be deleted
- B. Moving into an adjacent gap still occupies part of the combined local space
- C. Adjacent gaps are always zero
- D. The problem requires sorting by duration

**4. What does CountIntervals return?**
- A. Number of Add calls
- B. Number of distinct covered integers
- C. Number of disjoint intervals only
- D. Maximum overlap

**5. Which data structure is suitable for Range Module over a huge coordinate domain?**
- A. Fixed array of length 1 billion
- B. Dynamic segment tree
- C. Stack
- D. Queue

**6. For half-open Range Module AddRange(left, right), which discrete unit indices are updated?**
- A. [left, right]
- B. [left, right - 1]
- C. [left + 1, right]
- D. [left - 1, right]

**7. Which search finds the smallest start value greater than or equal to a target?**
- A. Upper bound
- B. Lower bound
- C. Linear DFS
- D. Heapify

**8. In weighted interval scheduling, what are the two choices at each job?**
- A. Sort or reverse
- B. Take the job plus best compatible suffix, or skip it
- C. Merge or split
- D. Add or remove a room

**9. For inclusive integer range [4, 9], how many integers are covered?**
- A. 5
- B. 6
- C. 7
- D. 9

**10. In a difference array for inclusive integer interval [left, right], where is the decrement placed?**
- A. left
- B. right
- C. right + 1
- D. left - 1

## Answer key

### Mock Test 1
1. B
2. A
3. B
4. C
5. B

### Mock Test 2
1. B
2. B
3. B
4. B
5. B

### Mock Test 3
1. C
2. B
3. B
4. B
5. B

## Short coding test

1. Merge a list of intervals.
2. Insert a new interval into sorted disjoint intervals.
3. Find minimum meeting rooms.
4. Find intersections of two sorted interval lists.
5. Count active intervals at each query point.

## Final revision

- Merge: sort by start.
- Activity selection: sort by end.
- Meeting rooms: min-heap of end times.
- Intersection: two pointers.
- Many time-point queries: sort events / queries.
- Inclusive range length: end - start + 1.
- Half-open room reuse: end <= next start.
- Inclusive group reuse: end < next start.


### Mock Test 4
1. B
2. B
3. B
4. B
5. B
6. B
7. B
8. B
9. B
10. C

## P3 coding mini-mock

### Task A — Meeting Scheduler
Input: slots1 = [[10,50],[60,120],[140,210]], slots2 = [[0,15],[60,70]], duration = 8  
Expected output: [60,68]

### Task B — Remove Interval
Input: intervals = [[0,2],[3,4],[5,7]], toBeRemoved = [1,6)  
Expected output: [[0,1],[6,7]]

### Task C — Find Right Interval
Input: intervals = [[1,2]]  
Expected output: [-1]

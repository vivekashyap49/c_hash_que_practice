# 14 — Greedy Algorithm Mock Tests

Attempt each section without opening the answer key first.

## Mock Test 1 — Fundamentals

**Q1.** Which proof technique shows that an optimal solution can be modified to include the greedy choice without worsening the answer?

A. Binary search  
B. Exchange argument  
C. Hashing  
D. Backtracking

**Q2.** For maximum activity selection with compatible intervals, which sort key is standard?

A. Start ascending  
B. Duration descending  
C. Finish ascending  
D. Duration ascending

**Q3.** Which data structure is commonly used to repeatedly retrieve the minimum item?

A. Stack  
B. Queue  
C. Min-heap  
D. HashSet

**Q4.** In Jump Game, what does farthest represent?

A. The minimum reachable index  
B. The maximum index reachable from the scanned prefix  
C. The number of jumps  
D. The number of zeroes

**Q5.** Why does Lemonade Change prefer one $10 and one $5 for a $20 bill when possible?

A. It uses fewer bills  
B. It preserves more $5 bills for future change  
C. It increases profit  
D. It sorts bills

## Mock Test 2 — Algorithm selection

**Q1.** Maximum number of compatible intervals: which rule?

A. Earliest finish  
B. Largest duration  
C. Earliest start always  
D. Highest interval value

**Q2.** Course Schedule III: what is removed when total duration exceeds the current deadline?

A. Shortest selected course  
B. Longest selected course  
C. Earliest deadline  
D. Current course always

**Q3.** Connect Sticks: which two sticks are combined each time?

A. Two longest  
B. Two shortest  
C. First two in input  
D. Equal-length only

**Q4.** Boats to Save People: after sorting, which pair is considered?

A. Two lightest  
B. Two heaviest  
C. Lightest and heaviest  
D. Middle two

**Q5.** Task Scheduler: what determines the idle-frame lower bound?

A. Least frequent task  
B. Most frequent task and number of ties  
C. Alphabetical order  
D. Total distinct tasks only

## Mock Test 3 — Complexity and correctness

**Q1.** Sorting-based greedy is usually dominated by which complexity?

A. O(1)  
B. O(log n)  
C. O(n log n)  
D. O(n³)

**Q2.** A greedy algorithm has been tested on many examples but has no correctness proof. Is it established as optimal?

A. Yes  
B. No

**Q3.** For Jump Game II, what does currentEnd represent?

A. The farthest reach from any index  
B. End of the current jump range  
C. Number of visited indices  
D. The last zero

**Q4.** For Minimum Arrows, are balloon intervals closed?

A. Yes  
B. No

**Q5.** For arbitrary coin denominations, is choosing the largest coin first always optimal?

A. Yes  
B. No

## Answer key

### Mock Test 1
1. B
2. C
3. C
4. B
5. B

### Mock Test 2
1. A
2. B
3. B
4. C
5. B

### Mock Test 3
1. C
2. B
3. B
4. A
5. B

## Coding mini-test
1. Implement Assign Cookies.
2. Implement Jump Game.
3. Implement Non-overlapping Intervals.
4. Implement Boats to Save People.
5. Implement Task Scheduler.

For each solution, include a short proof and complexity. Do not count a correct sample output as proof.

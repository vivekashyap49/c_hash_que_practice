# 08 — Scheduling and Greedy + Heap

## 1. Why combine greedy with a heap?
A greedy choice often says "take the currently best available option." A heap makes that best option efficient to retrieve.

## 2. Meeting Rooms II
Sort meetings by start time. Maintain a min-heap of end times:
- Remove every room whose meeting ends at or before the next meeting's start.
- Add the new meeting's end time.
- The maximum heap size is the number of rooms needed.

## 3. Task Scheduler — #621
Use a max-heap of remaining task counts. In each cycle of length n + 1, execute up to n + 1 different most-frequent tasks. Reinsert tasks with remaining occurrences after the cycle. If no tasks remain, do not count trailing idle slots.

## 4. Reorganize String — #767
Use a max-heap by character frequency. Repeatedly choose the most frequent character that is not the character used immediately before. Hold the previous character out for one step before reinserting it.

## 5. IPO — #502
Sort projects by required capital. As current capital grows, add every newly affordable project's profit to a max-heap. Choose the highest profit up to K times.

## 6. Furthest Building You Can Reach — #1642
Use ladders for the largest climbs. Put every positive climb into a min-heap. When the number of climbs assigned to ladders exceeds the available ladders, pay bricks for the smallest climb.

## 7. Minimum Number of Refueling Stops — #871
As the reachable distance grows, add all reachable stations' fuel to a max-heap. When more distance is needed, take the largest available fuel. If no fuel is available, the destination is unreachable.

## 8. Greedy correctness
A heap only implements the priority order. You still need to prove that selecting the current best candidate is safe. Do not assume "use a heap" is itself a correctness argument.

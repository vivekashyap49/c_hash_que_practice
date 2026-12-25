# 10 — Grid Graph Patterns

A grid can be treated as an implicit graph. Each valid cell is a vertex and each allowed move is an edge. You usually do not need to build an adjacency list.

## 1. Four-direction movement
~~~csharp
int[] dr = { -1, 1, 0, 0 };
int[] dc = { 0, 0, -1, 1 };

for (int d = 0; d < 4; d++)
{
    int nr = r + dr[d];
    int nc = c + dc[d];

    if (nr < 0 || nr >= rows || nc < 0 || nc >= cols)
        continue;

    // Check whether the next cell can be visited.
}
~~~

## 2. Eight-direction movement
~~~csharp
int[] dr = { -1, -1, -1, 0, 0, 1, 1, 1 };
int[] dc = { -1, 0, 1, -1, 1, -1, 0, 1 };
~~~

Use eight directions only when diagonal movement is allowed.

## 3. Number of Islands
Scan every cell. When you find unvisited land:
- Increase island count.
- BFS/DFS from that cell.
- Mark every connected land cell visited.

Time O(rows * cols).

## 4. Flood Fill
Start from the source cell. Visit adjacent cells that have the original color and recolor them. Save the original color before changing anything. If original color equals new color, return immediately.

## 5. Multi-source BFS
For Rotting Oranges and 01 Matrix:
- Enqueue all initial sources.
- Set their distance/time to zero.
- Expand layer by layer.
- Update each cell only once when it is first reached.

The number of BFS layers corresponds to elapsed time or distance.

## 6. Shortest path with state
Sometimes position alone is not enough to identify a BFS state. Examples:
- Remaining obstacle eliminations.
- Last edge color used.
- Keys collected.
- Fuel remaining.

Use a visited structure such as bool[row, col, state] or store the best remaining resource for each cell. Do not collapse two states if their future options differ.

## 7. 0-1 BFS on a grid
If moving in the cell's preferred direction costs 0 and changing direction costs 1:
- Use a deque.
- Push cost-0 transitions to the front.
- Push cost-1 transitions to the back.

This is the pattern for Minimum Cost to Make at Least One Valid Path in a Grid.

## 8. Boundary-start traversal
For Pacific Atlantic Water Flow and Number of Enclaves:
- Start from boundary cells that satisfy the condition.
- Traverse inward in reverse direction where appropriate.
- Combine or count the reached cells.

Reverse traversal often avoids trying every possible starting cell.

## 9. Common mistakes
1. Swapping row and column limits.
2. Forgetting diagonal moves when the statement allows them.
3. Marking a cell visited too late.
4. Reusing a grid after mutating it when the original values are needed.
5. Counting BFS levels incorrectly.
6. Treating position as the entire state when resource/history also matters.

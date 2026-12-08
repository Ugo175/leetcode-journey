Problem: Unique Paths

Difficulty: Medium

### U —> Understand
We need to find the number of unique paths from top-left to bottom-right of a grid:
- Input: m rows and n columns
- Output: number of unique paths
- Can only move right or down
- Start at (0,0), end at (m-1, n-1)
- Edge cases: single row, single column, m=1 or n=1

### M —> Match
This is a 2D dynamic programming problem:
- The number of paths to reach any cell = paths from cell above + paths from cell to the left
- We can build the solution bottom-up from the end
- Base cases: bottom row and rightmost column have only 1 path each
- Pattern: 2D DP with recurrence relation

### P - Plan
1. Create m×n grid initialized with zeros
2. Set base cases:
   - Bottom row: all cells = 1 (only one way: move right)
   - Rightmost column: all cells = 1 (only one way: move down)
3. Fill the grid backwards from (m-2, n-2) to (0,0):
   - Each cell = cell to the right + cell below
4. Return grid[0][0] (number of paths from start)

### I - Implement
```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        grid = [[0 for _ in range(n)] for _ in range(m)]

        for i in range(n):
            grid[m - 1][i] = 1

        for j in range(m):
            grid[j][n - 1] = 1

        for r in range(m - 2, -1, -1):
            for c in range(n - 2, -1, -1):
                grid[r][c] = grid[r][c + 1] + grid[r + 1][c]

        return grid[0][0]
```

### R - Run
Example walkthrough with m = 3, n = 7:
- Create 3×7 grid with zeros
- Set bottom row: grid[2][*] = [1,1,1,1,1,1,1]
- Set rightmost column: grid[*][6] = [1,1,1]
- Fill backwards:
  - grid[1][5] = grid[1][6] + grid[2][5] = 1 + 1 = 2
  - grid[1][4] = grid[1][5] + grid[2][4] = 2 + 1 = 3
  - ...continue pattern...
  - grid[0][0] = final result
- Return grid[0][0]

### E - Evaluate
Time Complexity: O(m × n)
- Filling the grid: m × n operations
- Each operation is constant time
- Total: O(m × n)

Space Complexity: O(m × n)
- Grid stores m × n values
- Total: O(m × n)

Key Insight
The key insight is that any cell can only be reached from the cell above or the cell to the left (since we can only move right or down). Therefore, the number of paths to reach a cell is the sum of paths to reach those two cells. By working backwards from the end, we can efficiently compute the solution using this recurrence relation.

What I Learned
2D DP problems often involve grid-based recurrence relations. The pattern of "current cell = sum of two neighbors" is common for path counting problems. Working backwards from the target to the start can simplify base case setup. This problem demonstrates how combinatorial results can be computed using DP without needing complex mathematical formulas.
Problem: Pascal's Triangle

Difficulty: Easy

### U —> Understand
We need to generate Pascal's Triangle up to a given number of rows:
- Input: integer numRows
- Output: 2D array representing Pascal's Triangle
- Each row starts and ends with 1
- Each interior element is the sum of the two elements above it
- Edge cases: numRows = 0, numRows = 1, numRows = 2

### M —> Match
This is a mathematical pattern generation problem:
- Each row depends on the previous row
- We can build the triangle row by row
- The pattern is: row[i][j] = row[i-1][j-1] + row[i-1][j]
- Pattern: Iterative construction with dependency on previous state

### P - Plan
1. Handle edge case: if numRows = 1, return [[1]]
2. Define helper function to generate next row from current row:
   - Start with [1]
   - Use two pointers to sum adjacent elements from previous row
   - End with [1]
3. Initialize result array with first two rows: [[1], [1,1]]
4. Generate remaining rows using the helper function
5. Return the complete triangle

### I - Implement
```python
class Solution:
    def generate(self, numRows: int) -> List[List[int]]:
        if numRows == 1:
            return [[1]]

        def nextSum(subarray):
            subs = [1]
            n = len(subarray)

            left, right = 0, 1
            while right < n:
                subs.append(subarray[left] + subarray[right])
                left += 1
                right += 1
            subs.append(1)

            return subs

        array = [0] * numRows
        array[0] = [1]
        array[1] = [1, 1]

        for i in range(2, numRows):
            array[i] = nextSum(array[i - 1])

        return array
```

### R - Run
Example walkthrough with numRows = 5:
- array[0] = [1]
- array[1] = [1, 1]
- i=2: nextSum([1,1]) = [1, 1+1, 1] = [1, 2, 1]
- i=3: nextSum([1,2,1]) = [1, 1+2, 2+1, 1] = [1, 3, 3, 1]
- i=4: nextSum([1,3,3,1]) = [1, 1+3, 3+3, 3+1, 1] = [1, 4, 6, 4, 1]
- Return [[1], [1,1], [1,2,1], [1,3,3,1], [1,4,6,4,1]]

### E - Evaluate
Time Complexity: O(n²) where n = numRows
- We generate n rows
- Each row i has i+1 elements
- Total elements: 1 + 2 + 3 + ... + n = n(n+1)/2 = O(n²)
- Total: O(n²)

Space Complexity: O(n²)
- We store the entire triangle in the result array
- Total elements stored: O(n²)
- Total: O(n²)

Key Insight
The key insight is that each row can be generated from the previous row using a simple pattern. The two-pointer technique efficiently sums adjacent elements to generate the interior values. Starting and ending each row with 1 is the fundamental property of Pascal's Triangle.

What I Learned
Mathematical patterns can be generated iteratively using recurrence relations. The pattern of "current element = sum of two elements above" is the defining property of Pascal's Triangle. This approach is more memory-efficient than computing each element using combinations formula, and it demonstrates how mathematical patterns can be built programmatically.
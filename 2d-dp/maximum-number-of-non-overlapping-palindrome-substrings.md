Problem: Maximum Number of Non-overlapping Palindrome Substrings

Difficulty: Hard

### U —> Understand
We need to find the maximum number of non-overlapping palindromic substrings:
- Input: string s and integer k
- Output: maximum count of non-overlapping palindromic substrings of length k or k+1
- Substrings cannot overlap
- We can skip characters if needed
- Edge cases: string shorter than k, no valid palindromes, entire string is palindrome

### M —> Match
This is a 2D DP + DFS with memoization problem:
- First, precompute which substrings are palindromes using 2D DP
- Then use DFS with memoization to find maximum count of non-overlapping palindromes
- At each position, we can skip, take palindrome of length k, or take palindrome of length k+1
- Pattern: Precomputation + DFS with memoization for optimization

### P - Plan
1. Build palindrome table using 2D DP:
   - pal[i][j] = True if s[i:j+1] is palindrome
   - Use recurrence: pal[i][j] = (s[i] == s[j]) and (j-i ≤ 2 or pal[i+1][j-1])
2. Use DFS with memoization:
   - At position i, we can skip to i+1
   - If palindrome of length k exists starting at i, take it and recurse to i+k
   - If palindrome of length k+1 exists starting at i, take it and recurse to i+k+1
   - Return maximum of all options
3. Start DFS from position 0
4. Return result

### I - Implement
```python
from functools import cache

class Solution:
    def maxPalindromes(self, s: str, k: int) -> int:
        n = len(s)

        pal = [[False] * n for _ in range(n)]

        for i in range(n - 1, -1, -1):
            for j in range(i, n):
                if s[i] == s[j]:
                    if j - i <= 2:
                        pal[i][j] = True
                    else:
                        pal[i][j] = pal[i + 1][j - 1]

        @cache
        def dfs(i):
            if i >= n:
                return 0

            ans = dfs(i + 1)

            if i + k - 1 < n and pal[i][i + k - 1]:
                ans = max(ans, 1 + dfs(i + k))

            if i + k < n and pal[i][i + k]:
                ans = max(ans, 1 + dfs(i + k + 1))

            return ans

        return dfs(0)
```

### R - Run
Example walkthrough with s = "abaccdbbd", k = 3:
- Build palindrome table
- DFS from position 0:
  - Option 1: skip to position 1
  - Option 2: check palindrome of length 3 at position 0
  - Option 3: check palindrome of length 4 at position 0
- Recursively explore all options with memoization
- Return maximum count found

### E - Evaluate
Time Complexity: O(n² + n)
- Building palindrome table: O(n²)
- DFS with memoization: O(n) since each position computed once
- Total: O(n²)

Space Complexity: O(n²)
- Palindrome table: O(n²)
- Memoization cache: O(n)
- Total: O(n²)

Key Insight
The key insight is the two-phase approach: first precompute palindrome information using 2D DP, then use DFS with memoization to find the optimal selection. The palindrome table allows O(1) palindrome checks during DFS. Memoization prevents redundant computations of the same positions.

What I Learned
Precomputation combined with DFS with memoization is powerful for complex optimization problems. The 2D DP for palindrome checking is a standard technique - palindromes can be checked in O(1) if we know whether the inner substring is a palindrome. The DFS explores all possible selections while memoization ensures efficiency. This problem demonstrates how combining multiple algorithms can solve complex optimization problems.
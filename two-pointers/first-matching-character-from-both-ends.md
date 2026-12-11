Problem: First Matching Character from Both Ends

Difficulty: Easy

### U —> Understand
We need to find the first character that matches its mirror position:
- Input: string s
- Output: index of first character that equals its mirror character, or -1 if none
- Mirror position: character at index i should equal character at index (n-1-i)
- Edge cases: empty string, single character, no matches, multiple matches

### M —> Match
This is a simple string comparison problem:
- We need to compare each character with its mirror counterpart
- Check if s[i] == s[n-1-i] for each position
- Return the first index where this condition is true
- Pattern: Linear scan with position-based comparison

### P - Plan
1. Get the length of the string
2. Iterate through each index from 0 to n-1:
   - Compare s[i] with s[n-1-i]
   - If they match, return current index
3. If loop completes without finding a match, return -1

### I - Implement
```python
class Solution:
    def firstMatchingIndex(self, s: str) -> int:
        n = len(s)
        for i in range(n):
            if s[i] == s[n - i - 1]:
                return i

        return -1
```

### R - Run
Example walkthrough with s = "ab":
- n = 2
- i=0: s[0]='a', s[1]='b', 'a' != 'b', continue
- i=1: s[1]='b', s[0]='a', 'b' != 'a', continue
- Return -1

Example with s = "aa":
- n = 2
- i=0: s[0]='a', s[1]='a', 'a' == 'a', return 0

Example with s = "aba":
- n = 3
- i=0: s[0]='a', s[2]='a', 'a' == 'a', return 0

### E - Evaluate
Time Complexity: O(n) where n is the length of the string
- In worst case, we check all n characters
- Each comparison is O(1)
- Total: O(n)

Space Complexity: O(1)
- Only using a few variables
- No extra data structures needed
- Total: O(1)

Key Insight
The key insight is that we're looking for the first character that matches its mirror position. Since we check from left to right, the first match we find is automatically the one with the smallest index. The mirror position calculation (n-1-i) gives us the character from the opposite end.

What I Learned
Simple linear scan problems often involve comparing elements at symmetric positions. The pattern of comparing index i with index (n-1-i) is common for palindrome-related or mirror-related problems. The first match is guaranteed to be the minimum index due to left-to-right iteration.
Problem: Minimum Number of Food Buckets to Feed the Hamsters

Difficulty: Medium

### U —> Understand
We need to find the minimum number of food buckets to feed all hamsters:
- Input: string representing street with 'H' (hamster) and '.' (empty space)
- Output: minimum buckets needed, or -1 if impossible
- A hamster needs a bucket either immediately to its left or right
- Each bucket can serve at most one hamster
- Edge cases: consecutive hamsters, hamster at edges, impossible scenarios

### M —> Match
This is a greedy problem with placement strategy:
- We need to place buckets strategically to minimize count
- Greedy approach: prioritize placing buckets to the right of hamsters
- If a hamster already has a bucket on the left, skip it
- Pattern: Greedy placement with priority strategy

### P - Plan
1. Convert string to list for modification
2. Initialize bucket count
3. Iterate through each position:
   - Skip if not a hamster
   - If hamster has bucket on left, skip (already fed)
   - Try to place bucket on the right if space available
   - Otherwise, try to place bucket on the left if space available
   - If neither option available, return -1 (impossible)
4. Return total bucket count

### I - Implement
```python
class Solution:
    def minimumBuckets(self, hamsters: str) -> int:
        street = list(hamsters)
        buckets = 0

        for i in range(len(street)):
            if street[i] != 'H':
                continue

            if i > 0 and street[i - 1] == 'B':
                continue

            if i + 1 < len(street) and street[i + 1] == '.':
                street[i + 1] = 'B'
                buckets += 1

            elif i > 0 and street[i - 1] == '.':
                street[i - 1] = 'B'
                buckets += 1

            else:
                return -1

        return buckets
```

### R - Run
Example walkthrough with hamsters = "H.HH.H":
- street = ['H', '.', 'H', 'H', '.', 'H']
- i=0: 'H', no left bucket, right is '.', place bucket at 1: ['H','B','H','H','.','H'], buckets=1
- i=1: '.', skip
- i=2: 'H', left bucket at 1, skip
- i=3: 'H', no left bucket, right is '.', place bucket at 4: ['H','B','H','H','B','H'], buckets=2
- i=4: '.', skip
- i=5: 'H', left bucket at 4, skip
- Return 2

Example with hamsters = ".HH.HH":
- i=0: '.', skip
- i=1: 'H', no left bucket, right is 'H', no space, left is '.', place bucket at 0: ['B','H','H','.','H','H'], buckets=1
- i=2: 'H', left bucket at 1, skip
- i=3: '.', skip
- i=4: 'H', no left bucket, no right, return -1

### E - Evaluate
Time Complexity: O(n) where n is the length of the string
- Single pass through the string
- Each operation is O(1)
- Total: O(n)

Space Complexity: O(n)
- Converting string to list: O(n)
- Modified street list: O(n)
- Total: O(n)

Key Insight
The key insight is the greedy strategy of prioritizing right-side placement. By always trying to place the bucket on the right first, we maximize the chance that the next hamster (to the right) can also be served by this bucket. This greedy approach ensures we use the minimum number of buckets possible.

What I Learned
Greedy algorithms can solve placement problems efficiently when there's a clear priority strategy. The pattern of "check if already satisfied, try primary option, try secondary option, return failure if both fail" is common for constraint satisfaction problems. Modifying the input in-place allows us to track placed resources efficiently. The key is identifying the right greedy strategy that leads to optimal solutions.
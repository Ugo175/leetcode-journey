Problem: Stone Removal Game

Difficulty: Medium

### U —> Understand
We need to determine if Alice can win the stone removal game:
- Input: integer n representing initial number of stones
- Output: True if Alice can win, False otherwise
- Alice starts first, players alternate turns
- First turn: remove 10 stones
- Each subsequent turn: remove one fewer stone than previous turn
- Players can't remove more stones than remain
- Edge cases: n < 10 (Alice loses immediately), exact multiples

### M —> Match
This is a game theory problem with mathematical pattern:
- The game follows a fixed removal pattern: 10, 9, 8, 7, ...
- We can simulate the game turn by turn
- The winner is determined by who makes the last valid move
- Pattern: Simulation with turn tracking

### P - Plan
1. Handle edge case: if n < 10, Alice loses immediately (return False)
2. Initialize removal amount m = 10 and turn counter = 1
3. Simulate the game:
   - While current removal amount ≤ remaining stones:
     - Remove m stones from n
     - Increment turn counter
     - Decrease removal amount by 1
4. Check if turn counter is even (Alice's turn was last)
5. Return True if Alice made the last move, False otherwise

### I - Implement
```python
class Solution:
    def canAliceWin(self, n: int) -> bool:
        if n < 10:
            return False

        m = 10
        turn = 1

        while m <= n:
            n -= m
            turn += 1
            m -= 1

        return turn % 2 == 0
```

### R - Run
Example walkthrough with n = 10:
- n = 10 ≥ 10, proceed
- m = 10, turn = 1
- m ≤ n: n = 10 - 10 = 0, turn = 2, m = 9
- m = 9 > n = 0, exit loop
- turn = 2, turn % 2 = 0, return True (Alice wins)

Example with n = 9:
- n = 9 < 10, return False (Alice loses)

Example with n = 25:
- m = 10, turn = 1: n = 25 - 10 = 15, turn = 2, m = 9
- m = 9, turn = 2: n = 15 - 9 = 6, turn = 3, m = 8
- m = 8 > n = 6, exit loop
- turn = 3, turn % 2 = 1, return False (Bob wins)

### E - Evaluate
Time Complexity: O(√n) where n is the initial number of stones
- The removal sequence is 10, 9, 8, 7, ..., 1
- We iterate at most 10 times regardless of n
- Total: O(10) = O(1), but technically O(√n) in terms of input size

Space Complexity: O(1)
- Only using a few variables (m, turn, n)
- No extra data structures needed
- Total: O(1)

Key Insight
The key insight is that the game follows a deterministic pattern. Since the removal amounts decrease by 1 each turn (10, 9, 8, 7, ...), the game will end after at most 10 turns regardless of the initial stone count. The winner is simply determined by whether the total number of turns is even (Alice wins) or odd (Bob wins).

What I Learned
Game theory problems often have mathematical patterns that can be exploited. Simulation is a straightforward approach when the game has a fixed sequence of moves. The key is to identify the winning condition (often parity of turns) rather than simulating every possible strategy. This problem demonstrates how simple mathematical patterns can determine game outcomes.
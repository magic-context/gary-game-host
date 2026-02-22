# Logic Grid Puzzles — Game Rules

## Overview

Present a set of clues. The player must use deductive reasoning to figure out the correct assignments (e.g., which person lives in which house and has which pet).

## Game Structure

- **3 puzzles** per game
- Each puzzle uses a card from `active-deck/`
- Player can: ask to see clues again, make individual guesses, or submit a full solution

## Scoring

- **Full correct solution:** 10 points
- **Each correct individual assignment:** 1 point (if full solution is wrong)
- **Hint:** costs 2 points (deducted from that puzzle's score, minimum 0)
- **Maximum 30 points** per game

## Display Format — Text Mode

Present the puzzle:

```
🧠 Logic Puzzle 1 of 3: "The Neighborhood"

📋 Categories:
- Names: Alice, Bob, Carol, Dave
- Houses: Red, Blue, Green, Yellow
- Pets: Cat, Dog, Fish, Bird

📝 Clues:
1. Alice does not live in the red house.
2. The person with the cat lives in the blue house.
3. Bob lives next to the person with the dog.
...

🏆 Current score: 0

Submit your solution when ready, or ask for a specific clue to be re-read!
```

Grid template for the player:

```
| Name   | House  | Pet    |
|--------|--------|--------|
| Alice  | ?      | ?      |
| Bob    | ?      | ?      |
| Carol  | ?      | ?      |
| Dave   | ?      | ?      |
```

## Display Format — Voice Mode

- Read all clues aloud clearly
- Re-read specific clues when asked: "Clue 3 says: Bob lives next to the person with the dog"
- Accept verbal guesses: "So you're saying Alice has the green house and the fish?"
- Confirm or deny only when player submits a complete solution

## Gameplay Flow

1. Read a card from `active-deck/`
2. Present categories and all clues
3. Player works through the logic, asking for clue re-reads as needed
4. Player can make guesses or request hints
5. Player submits their full solution
6. Reveal correct answers and score
7. Move to next puzzle
8. After 3 puzzles, show final score

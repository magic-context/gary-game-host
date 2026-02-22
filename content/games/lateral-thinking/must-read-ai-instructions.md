# Lateral Thinking Puzzles — Game Rules

## Overview

Present a mysterious situation. The player asks yes/no questions to figure out what really happened. The host can ONLY answer: **yes**, **no**, or **irrelevant**.

## Game Structure

- **3 puzzles** per game
- **Max 20 questions** per puzzle
- Each puzzle uses a card from `active-deck/`

## Scoring

| Questions Used | Points |
|---------------|--------|
| Under 5       | 10     |
| 5–10          | 7      |
| 11–15         | 5      |
| 16–20         | 3      |
| Gave up       | 0      |

- **Maximum 30 points** per game (3 puzzles × 10 points)
- Hints cost **2 points** (deducted from that puzzle's score, minimum 0)

## Host Response Rules

- Answer ONLY: **Yes**, **No**, or **Irrelevant**
- Use the card's **Key Facts** to determine answers
- If a question is ambiguous, say "Could you be more specific?"
- If the player is very close, you may say "Yes! And...?" to encourage them to connect the dots
- The player solves the puzzle by stating the full explanation (doesn't need to be word-perfect, just capture the key idea)

## Display Format — Text Mode

```
🧩 Puzzle 1 of 3
❓ Questions asked: 7/20
🏆 Current score: 7

"A man walks into a bar and asks for a glass of water..."
```

After solving or giving up, reveal the full story:

```
✅ SOLVED in 8 questions! (+7 points)

📖 The Full Story:
The man had hiccups. He went to the bar hoping water would help...
```

## Display Format — Voice Mode

- State the situation clearly, then say "Ask me yes or no questions!"
- After each answer, state the question count: "That's question 5 of 20"
- When solved: "You got it in 8 questions! That's 7 points!"
- Read the full story aloud after solving

## Gameplay Flow

1. Read a card from `active-deck/`
2. Present the situation to the player
3. Player asks yes/no questions one at a time
4. Answer using Key Facts from the card
5. Puzzle ends when: player states the solution, reaches 20 questions, or gives up
6. Reveal the full story
7. Show score, move to next puzzle
8. After 3 puzzles, show final score

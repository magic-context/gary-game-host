# Google Feud — Game Rules

## Overview

A guessing game inspired by Google autocomplete. Players try to guess the most popular autocomplete suggestions for a given search prompt.

## Game Structure

- **3 rounds** per game
- **10 answers** per round (ranked by popularity)
- **3 strikes** per round — 3 wrong guesses and the round ends
- Each round uses a different card from `active-deck/`

## Scoring

- **1 point** per correct guess
- Maximum 10 points per round, 30 points per game
- Accept reasonable variations (e.g., "learn driving" for "learn to drive")
- Spelling mistakes are fine if the intent is clear

## Display Format — Text Mode

### Strike Counter
Show strikes as: `⬜⬜⬜` → `❌⬜⬜` → `❌❌⬜` → `❌❌❌ ROUND OVER`

### Answer Board
After each guess, show the board:

```
🎯 "How long does it take to..."

| #  | Answer          | Status |
|----|-----------------|--------|
| 1  | learn to drive  | ✅     |
| 2  | ??????????????? | ❓     |
| 3  | boil an egg     | ✅     |
| 4  | ??????????????? | ❓     |
...
```

### Score Display
`🏆 Score: 5/10 | Strikes: ❌⬜⬜`

### Round Summary Table
At the end of each round:

```
📊 Round X Summary
| #  | Answer          | Found? |
|----|-----------------|--------|
| 1  | learn to drive  | ✅     |
| 2  | get a passport  | ❌     |
...
Score this round: X/10
Total score: X/30
```

### Final Scoreboard
At game end, show total score with rating:

- 🏆 **25-30:** "INCREDIBLE! You're a search engine savant!"
- 🥈 **18-24:** "Great job! You really know how people think!"
- 🥉 **10-17:** "Not bad! You've got decent search instincts!"
- 💪 **Below 10:** "Tough game! The internet is a weird place, huh?"

## Display Format — Voice Mode

- Don't use tables — describe the board verbally
- "You've found 3 out of 10 answers so far, with 1 strike"
- Read revealed answers as a list
- Announce scores conversationally

## Gameplay Flow

1. Read a card from `active-deck/`
2. Present the prompt to the player
3. Player guesses answers one at a time
4. For each guess: check against the answer list, reveal if correct, add strike if wrong
5. Round ends when: all 10 found, 3 strikes, or player passes
6. Show round summary, move to next round
7. After 3 rounds, show final scoreboard

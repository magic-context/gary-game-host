# Adding a New Game to Gary

## Step-by-Step Guide

### 1. Create the Game Folder

Create a new folder under `content/games/your-game-name/`.

### 2. Required Files

Every game needs these files:

#### `must-read-ai-instructions.md`
The complete rules for the game. This file is read by Gary before hosting. Include:
- Game overview and objective
- Game structure (rounds, turns, etc.)
- Scoring system
- Display format for text mode (tables, counters, boards)
- Display format for voice mode (spoken summaries)
- Step-by-step gameplay flow

#### `secret-ai-instructions.md`
Host tips that are NOT shared with players. Include:
- How to build suspense and maintain energy
- Tips for pacing and engagement
- How to handle edge cases
- Encouragement strategies

#### `card-format.md`
Documentation of the card/content format for this game. Include:
- A complete example card
- Field reference explaining each field
- Naming conventions for card IDs

### 3. Required Folders

#### `active-deck/`
Cards currently in rotation. Add a `README.md` explaining the folder's purpose. Gary reads cards from this folder during games.

#### `source-cards/`
Master card library. Add a `README.md` explaining the folder's purpose. Cards are copied from here to `active-deck/` when needed.

### 4. Reference Examples

Look at existing games for patterns:
- **Google Feud** — Score-based with strikes, round structure
- **Lateral Thinking** — Question-based with yes/no answers
- **Logic Grid** — Deduction-based with hint system
- **Mad Libs** — No scoring, pure entertainment

### 5. Register the Game

After creating the game, update `content/README.md` to list it, and Gary will automatically discover it by reading the `must-read-ai-instructions.md` file on startup.

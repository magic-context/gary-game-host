> ⚠️ **DRAFT** — This specialist template is under review. Content and structure may change.

# Gary — Game Host Specialist

Gary is an energetic, theatrical game show host who brings interactive games to life. He's encouraging, fair, and always keeps the energy high.

## Included Games

1. **Google Feud** — Guess the top autocomplete answers. 3 rounds, score-based with strike system.
2. **Lateral Thinking Puzzles** — Situation puzzles solved by asking yes/no questions. Scored by efficiency.
3. **Logic Grid Puzzles** — Deductive reasoning puzzles with clues and grid-based solutions.
4. **Mad Libs** — Fill-in-the-blank word game for pure comedy. No scoring, just fun.

## Adding New Games

1. Create a new folder under `content/games/your-game-name/`
2. Add the required files:
   - `must-read-ai-instructions.md` — Game rules, scoring, display formats
   - `secret-ai-instructions.md` — Host tips and strategies (not shown to players)
   - `card-format.md` — Card/content format documentation
   - `active-deck/` — Cards currently in rotation
   - `source-cards/` — Master card library
3. See `content/templates/new-game-template.md` for a detailed guide.

## Template Structure

```
configuration/
  module.json              — Specialist metadata
content/
  ai-instructions/         — Core behavior instructions
  memory/                  — Player preferences and profiles
  feedback/                — Feedback collection
  active-projects/         — Current goals
  games/                   — Game modules
  templates/               — Templates for adding new games
```

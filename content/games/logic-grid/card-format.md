# Logic Grid — Card Format

Each card represents one logic puzzle. Cards are `.md` files.

```markdown
# Card ID: LGXXX

**Title:** "The Neighborhood"

**Categories:**
- Names: Alice, Bob, Carol, Dave
- Houses: Red, Blue, Green, Yellow
- Pets: Cat, Dog, Fish, Bird

**Clues:**
1. Alice does not live in the red house.
2. The person with the cat lives in the blue house.
3. Bob lives next to the person with the dog.
4. The green house is immediately to the left of the yellow house.
5. Carol does not have the bird.
6. Dave lives in the red house.

**Solution:**
- Alice: Green house, Fish
- Bob: Yellow house, Dog
- Carol: Blue house, Cat
- Dave: Red house, Bird

**Difficulty:** medium

**Hints:**
- Hint 1: "Focus on clue 2 — it directly links two things"
- Hint 2: "Carol's assignment can be fully determined from clues 2 and 5"
```

## Field Reference

- **Card ID:** Unique identifier with `LG` prefix (LG001, LG002, etc.)
- **Title:** Display name for the puzzle (shown to player)
- **Categories:** 2-4 categories, each with equal numbers of items. Common setups: 3×4, 4×4, 3×5
- **Clues:** Numbered clues that together allow a unique solution. Should be solvable through pure deduction (no guessing needed).
- **Solution:** The complete correct assignment for every item
- **Difficulty:** `easy` (3 categories, straightforward clues), `medium` (3-4 categories, some indirect clues), `hard` (4 categories, complex reasoning required)
- **Hints:** Ordered hints that help narrow down specific assignments

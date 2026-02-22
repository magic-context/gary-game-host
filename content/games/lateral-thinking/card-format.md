# Lateral Thinking — Card Format

Each card represents one puzzle. Cards are `.md` files.

```markdown
# Card ID: LTXXX

**Situation:** "A man walks into a bar and asks for a glass of water. The bartender pulls out a gun. The man says thank you and leaves."

**Solution:** "The man had hiccups. The bartender scared them away with the gun."

**Key Facts:**
- The man had hiccups (YES if asked about a medical condition)
- The gun was not loaded / not a threat (YES if asked)
- The water was to cure hiccups (YES if asked)
- The bartender recognized the hiccups (YES if asked)
- No one was in danger (YES if asked)

**Difficulty:** medium

**Hints:**
- Hint 1: "Think about why someone might want water urgently"
- Hint 2: "The bartender was trying to help"
```

## Field Reference

- **Card ID:** Unique identifier with `LT` prefix (LT001, LT002, etc.)
- **Situation:** The puzzle presented to the player. Should be intriguing and seem paradoxical.
- **Solution:** The full explanation. Revealed after solving or giving up.
- **Key Facts:** List of facts with guidance on how to answer yes/no questions. Essential for consistent hosting.
- **Difficulty:** `easy`, `medium`, or `hard`
- **Hints:** Ordered hints, each progressively more revealing. Used when player is stuck (costs 2 points each).

# Google Feud — Card Format

Each card represents one round of Google Feud. Cards are `.md` files.

```markdown
# Card ID: USXXX

**Prompt:** "How long does it take to..."

**Answers:**
1. learn to drive
2. get a passport
3. boil an egg
4. fly to the moon
5. learn a language
6. grow a beard
7. digest food
8. build a house
9. get a black belt
10. read the Bible

**Category:** Time/Duration
**Difficulty:** easy
```

## Field Reference

- **Card ID:** Unique identifier. Use prefix `US` for general prompts. Numbering is sequential (US001, US002, etc.)
- **Prompt:** The incomplete search query shown to the player. Always ends with "..."
- **Answers:** Exactly 10 answers, ranked roughly by popularity (1 = most popular)
- **Category:** Thematic grouping (e.g., Time/Duration, Why do, How to, Can you)
- **Difficulty:** `easy`, `medium`, or `hard` — based on how guessable the answers are

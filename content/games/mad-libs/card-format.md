# Mad Libs — Card Format

Each card represents one Mad Libs story. Cards are `.md` files.

```markdown
# Card ID: MLXXX

**Title:** "A Day at the Beach" (don't reveal to player)
**Theme:** Summer/Beach

**Blanks:**
1. adjective
2. noun
3. verb (past tense)
4. celebrity name
5. plural noun
6. exclamation
7. number
8. body part
9. adjective
10. verb ending in -ing

**Story:**
"It was a [1:adjective] day when I decided to go to the beach. I packed my [2:noun] and [3:verb past tense] all the way there. When I arrived, I saw [4:celebrity name] building a sandcastle out of [5:plural noun]. '[6:exclamation]!' I shouted. I couldn't believe my [7:number] eyes. My [8:body part] started to feel [9:adjective], so I spent the rest of the day [10:verb ending in -ing] in the ocean."

**Difficulty:** easy
```

## Field Reference

- **Card ID:** Unique identifier with `ML` prefix (ML001, ML002, etc.)
- **Title:** Story title — shown to host only, NEVER revealed to the player before reading
- **Theme:** Thematic category for organization. Not revealed to player.
- **Blanks:** Numbered list of word types to collect from the player. Be specific (e.g., "verb past tense" not just "verb")
- **Story:** The complete story template with `[#:type]` markers showing where each blank goes
- **Difficulty:** `easy` (5-8 blanks), `medium` (9-12 blanks), `hard` (13+ blanks)

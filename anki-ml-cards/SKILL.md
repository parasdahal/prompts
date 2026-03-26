---
name: anki-ml-cards
description: Create Anki flashcards for ML/CS concepts from user's notes. Use when user wants to add flashcards to their ML & CS Fundamentals deck, create study cards from ML notes, or asks to make Anki cards for technical concepts. User provides a "Note Name" and Claude locates the file, reads content, and extracts the Note ID.
---

# ML Anki Flashcard Creation

## Workflow

1. User provides **Note Name** (e.g., "Deep Supervision with Recursion")
2. **Locate the note** using Filesystem MCP:
   - Search in: `/Users/parasdahal/Library/CloudStorage/Dropbox/notes/_notes_ml/`
   - Also check: `_notes_ml/Papers/` subdirectory
   - Filename format: `{Note Name}.md`
3. **Read the note** and extract:
   - Content for card creation
   - `id` field from YAML frontmatter (format: `YYYYMMDDHHMMSS`). If `id` is empty, ask user to fill it in before proceeding.
4. **Draft all candidate cards** — for each potential card, include a sentence or two explaining what aspect of the note it covers and why it's worth memorizing. Present all drafted cards at once so user can pick which ones to keep and suggest changes.
5. **Finalize selected cards** based on user feedback.
6. Create cards only after explicit user approval
7. **Tag the markdown note as ankified**: Add `mnemonic` to the `tags` array in the note's YAML frontmatter, matching the existing tag format (e.g. if tags use `"#notesonai"` format, add `"#mnemonic"` — if they use bare `mnemonic`, use that)

Important:
- Dont look for appropriate Anki tags! We only use ONE tag: "machinelearning".
- Dont use em dashes unless you absolutely have to.

## Note Format (User's Obsidian Notes)

```yaml
---
tags:
  - notesonai
id: 20260119095359  # ← Extract this for Note ID field
created: 2026-01-19
modified: 2026-01-19
---
# Note Title

Content...
```

## Tagging Markdown Notes as Ankified

After successfully creating cards, add `mnemonic` to the note's tags:

**Before:**
```yaml
tags:
  - notesonai
```

**After:**
```yaml
tags:
  - notesonai
  - mnemonic
```

Use `Filesystem:edit_file` to add the tag to the YAML frontmatter.

## Card Format

**Note Type:** `Note Cards (MD+Latex)`

**Fields:**
| Field | Required | Notes |
|-------|----------|-------|
| Front | Yes | Question — clear, conceptual |
| Back | Yes | Answer — use markdown formatting, bullet points OK |
| Note ID | Yes | Extract from note's YAML frontmatter `id` field |
| Additional Information | Yes | Cannot be empty — use note title as reference |

**Target Deck:** `ML&CS::ML Fundamentals`

## Rules

- **Use only one tag: machinelearning** unless user explicitly requests them!!!
- Keep cards **conceptual** — focus on understanding, not trivia
- **2-3 cards** per note is typical unless user specifies otherwise
- Use markdown in Back field: `**bold**`, `\n` for newlines, `•` for bullets
- Code snippets: wrap in backticks
- **Additional Information**: Use note title (e.g., "See: Deep Supervision with Recursion")

## Example Card Presentation

```
**Card 1**
| Field | Content |
|-------|---------|
| Front | What is X and why does it matter? |
| Back | X is... **Benefits:** • Point 1 • Point 2 |
| Note ID | 20260119095359 |
| Additional Information | See: Deep Supervision with Recursion |
```

Then ask: "Looks good?" before calling `addNote`.

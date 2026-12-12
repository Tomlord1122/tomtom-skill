---
name: heptabase-table-card-on-whiteboard
description: Place a note card that contains markdown tables on a named Heptabase whiteboard without covering existing cards, then widen it so the table is readable. Use when the user asks to add a table, comparison, or allocation note to an existing whiteboard such as a life board. Do not use for PDF imports, translating a card, dead-link cleanup, or relayout of a whole chapter board.
metadata:
  cometline:
    origin: self-improvement
---

# Place a table note on an existing Heptabase whiteboard

## Steps

1. Load the Heptabase CLI skill. Check `heptabase --version` is `>= 0.10.0`. Before any other `heptabase` command, run `heptabase space-instructions read` and then `heptabase system-manual read concepts`. If that list names a Heptabase Skill for this placement, read its instruction card with `object read card` and follow it. A host skill the user named still wins. Before writing the note, read `hepta-markdown`. Before placing, read `knowledge-base-organization` and `whiteboard-layout`.
2. If the desktop app is not connected, run `heptabase start` and retry. Do not read the app database.
3. The user named the board. Find it with `heptabase whiteboard list --name-filter <distinctive word> --limit 50`. The filter is a case-insensitive substring, so an emoji prefix still matches the word. Confirm with `heptabase whiteboard read <id> --mode structure` before writing.
4. Read geometry before the first placement. `heptabase whiteboard read-layout <id>` without `--input` uses a default viewport and can hide objects. Pass `--input -` with `focus` on the neighbor section, or a viewport large enough to see occupied bounds. Copy ids and `objectType` from that output.
5. Session request beats Space Instructions. If the user asked to save an existing table in their language, keep that language in the card. Do not rewrite it because Space Instructions ask for English in chat.
6. Write the note to a workspace file, not `/tmp`. The file tool rejects paths outside the workspace. First line is one H1; that becomes the title. Use a normal markdown pipe table. Put assumptions and the rule for which table to use above the tables, so the card is readable without this chat.
7. Create the card with `heptabase note create --content-file <absolute workspace path>`. Use a file, not `--content`, when the body has pipes. Keep the Created by AI mark when you drafted the table. Delete the workspace file after create succeeds.
8. Place with `heptabase whiteboard place-objects --input <json file>`. Use the canonical card id and `objectType: "card"`, never an `inst:` id. Destination:

```json
{"type":"nextTo","objectId":"<neighbor section id>","objectType":"section","side":"right","gap":400,"alignment":"start"}
```

   Put the card beside the nearest occupied section, not on top of it. One batch packs left to right with no gap, so do not batch this card with others if you need a single clear spot.
9. Verify with a focused `read-layout`. A `placed` status is not proof of clearance. A new card often reports `520x? unmeasured`. Default width 520 clips a multi-column table. The schematic screenshot shows titles and boxes, not cell text.
10. Widen before you finish. `heptabase whiteboard resize-objects --input <json>` with `mode: "setSize"`, `objectType: "card"`, width about 980 for a 5- to 7-column table, and height enough for every table plus the rules (about 1400 for two short tables). Then screenshot with `focus` on the new card and the neighbor. Confirm the card sits beside the section and does not overlap it. Confirm the saved table with `heptabase object read card <id>`.
11. Do not wrap one card in a new section, and do not move unrelated cards. Tell the user the card title and the visible relationship only. Do not show ids or coordinates. Delete the resize JSON and screenshot from the workspace.

## Pitfalls

- `whiteboard list --name-filter` finds emoji titles. `search keyword` for a phrase like "life whiteboard" misses a board whose title is only "Life".
- The file tool cannot write `/tmp`. A workspace file plus `--content-file` is what survives pipes and CJK.
- Default card width clips markdown tables. A schematic screenshot will not show that. Widen, then read the card back.
- `nextTo` below an unmeasured card uses a default height and still packs a batch sideways. Place this card alone, to the side of a measured section.
- Default `read-layout` hides cards outside the viewport. Choosing a point from that read covers content you did not see.
- Space Instructions about chat language do not authorize rewriting a table the user asked to save as-is.
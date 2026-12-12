---
name: heptabase-new-column-board
description: Build a new Heptabase reading board as left-to-right columns of open cards, then wrap each column. Also append those columns to the right of an existing sectioned board without restacking the old columns, or insert a new first column to the left when the user asks for a stage before the current start. Use when creating many note cards onto an empty or new whiteboard, place-objects packs them in a row, an orientation card overlaps the first column because height was still unmeasured, new cards must sit beside an existing section and then be wrapped, or a left insert overlaps the start card. Also use when the destination whiteboard already holds unrelated cards and one small section, and the new column must not be anchored beside that section. Do not use for relayout of an existing lesson board, folding a catalog, or splitting notes into concept cards.
tags:
  - heptabase
  - whiteboard
  - layout
metadata:
  cometline:
    origin: self-improvement
---

# New Heptabase columns from created cards

Load `heptabase-cli` and check `heptabase --version` against its range. Before any other `heptabase` command, run `heptabase space-instructions read` and then `heptabase system-manual read concepts`. If that list names a Heptabase Skill for this board, read its instruction card with `object read card` and follow it. Before writing notes, read `hepta-markdown`. Before any layout write, read `whiteboard-layout` and `whiteboard-visualization`. This skill is the geometry that worked for a board built from new cards. It does not replace those manuals.

This is not `hb-order-layout`. That skill relayouts cards already on a board, usually folded. A newly created explanatory card is open and about 520 by 720. Folded-catalog pitch and gap numbers do not apply. Do not call the order-layout skill just because the destination board already has sections. Append beside those sections, or insert one column to the left of the first section, only when those sections are the reading path you are extending. Do not restack the old columns.

## Write the notes where the shell can see them

1. Draft each card with the file tool at `@runtime/tmp/<job>/<nn>-<slug>.md`. The first line is one H1. That line becomes the title. Do not write `/tmp/...`: the file tool rejects it as outside the workspace.
2. Create with the shell, not with a path that still contains `@runtime`. `run_command` rejects that alias before the shell runs. The file tool already wrote the bytes to `~/.cometmind/agent-tmp/<job>/`. From the shell:

```bash
cd "$HOME/.cometmind/agent-tmp/<job>" && heptabase note create --content-file 02-bytes-to-tokens.md
```

3. Save the returned card id next to the filename. A later arrange uses that id. Do not create the same file twice. A retry creates a second note.

## Decide the anchor before you place

`whiteboard read --mode structure` lists every section title and id even when a layout dump is cut off. A `read-layout` that stops after the header is not an empty board. Read structure first.

- Empty board, or a board whose sections are the path you are extending: append or insert beside those sections, as below.
- The board already holds a different course, and its only section is a small group inside that other material: do not anchor `nextTo` that section. The section is not the right edge of the occupied cards. Unsectioned cards can sit far to the right of it. Stage at a far point, arrange the column at that same point, then wrap it. Leave the old cards and the old section where they are.

A fixed `x: 12000` is only safe after a focused `read-layout` shows nothing there. If the dump is truncated, write `read-layout` to a file and parse `at (x, y) size wxh` before choosing the point. Do not guess the right edge from a printed prefix.

## Place is a row. Arrange is the column.

`place-objects` with several card ids and one point packs those cards left to right at the default size. The array order is not a vertical reading order. `status: placed` only means the instance exists.

1. Read `heptabase whiteboard place-objects --help` and `arrange-objects --help` once. Pass `--input` as a JSON file. Do not invent fields.
2. Stage each column far from occupied cards, then arrange it immediately. Staging on the map card is what produces the first overlap warning. On a board that already extends past a few thousand pixels, stage at a point well to the right of the rightmost occupied object (for example `x: 12000`), not at a guessed `4000` that may already be occupied. A left insert uses the same far-right stage. Do not stage at a negative x beside the first section. The unsectioned start card often sits there, and `place-objects` will not warn you.

```json
{
  "whiteboardId": "<id>",
  "objects": [
    {"id": "<card-id>", "objectType": "card"}
  ],
  "destination": {"type": "point", "x": 12000, "y": 720}
}
```

3. Arrange that same id list before placing the next column. Input order is top to bottom. `alignment: left` is the cross axis. A row is top-aligned by default, which is wrong only for a side-to-side handoff of unequal heights. These cards are a scan column, so left alignment is the one you want.

For a column that extends the existing reading path, anchor `nextTo` the previous column's top card:

```json
{
  "whiteboardId": "<id>",
  "objects": [
    {"id": "<card-id>", "objectType": "card"}
  ],
  "layout": {"type": "column", "gap": 48, "alignment": "left"},
  "anchor": {
    "type": "nextTo",
    "objectId": "<previous column top card id>",
    "objectType": "card",
    "side": "right",
    "gap": 160,
    "alignment": "start"
  }
}
```

For a new column on a board of unrelated material, use the same point you staged at. `arrange-objects` accepts `anchor.type: point`. Do not switch to `nextTo` a section that belongs to another course.

```json
{
  "whiteboardId": "<id>",
  "objects": [
    {"id": "<card-id>", "objectType": "card"}
  ],
  "layout": {"type": "column", "gap": 48, "alignment": "left"},
  "anchor": {"type": "point", "x": 12000, "y": 720}
}
```

4. The first new column on the right of a related sectioned board anchors `nextTo` the rightmost existing section, `objectType: section`, `side: right`, `gap: 160`, `alignment: start`. Later columns anchor `nextTo` the previous column's top card. Do not restack old columns to make room. Skip this step when the existing section is unrelated material.
5. A new first column on a related board anchors `nextTo` the leftmost existing section, `objectType: section`, `side: left`, `gap: 160`, `alignment: start`. Find that section id from `whiteboard read --mode structure`. The start card is unsectioned. It is not the anchor, and it is not inside the first section. After the column is stacked, move the start card `nextTo` the new column's top card, `side: above`, `gap: 80`, `alignment: start`. Arranging the column on top of the start card reports `overlap` in `newlyIntroducedLintIssues`. Move the start card. Do not leave the overlap for a later lint.
6. `read-layout` before the first arrange reports `520x? unmeasured`. After a successful arrange, a focused read shows `520x720` and a vertical stack. If the stack is still a row, the arrange input was not applied. Do not wrap a row. A default `read-layout` can truncate to the old viewport and hide the new column. Pass `--input` with `focus` on the first and last new card ids, plus padding, and confirm the stack before you wrap.

## Wrap after the stack is measured

`create-section` sizes the frame from the cards it contains. An unmeasured or still-horizontal group becomes a short or wide frame.

1. Read `whiteboard create-section --help`. One section per column. Pass the column's card ids in top-to-bottom order. Do not include the orientation card or cards from another column.
2. After the call, `read --mode structure` must show those cards indented under the new section. `containedObjectCount` without that indent is not proof. `read-layout` alone can truncate before the new section, so a missing indent there is not proof either.
3. Run `whiteboard lint` on the whiteboard id. Overlap and isolated-card warnings mean the column pitch or the anchor gap was wrong. Fix with another arrange, or with the start-card move above, before adding connections. `lintIssues: []` after that move is the check. A clean `create-section` does not clear an overlap you left on the start card. On a board of unrelated material, isolated-card warnings on the old cards are pre-existing. Do not restack them to clear those warnings.
4. Screenshot only after lint is clean, and only of the new columns. A default `whiteboard screenshot` frames the existing viewport. On a wide board that frame stops at the old right edge, so the new columns are not in the image. Read `whiteboard screenshot --help`, then pass a region or object ids that include the new section. A screenshot of a row, or of the old columns only, is not a finished board.

## Update the orientation card in place

When the board already has a start card that lists the columns of this reading path, do not create a second start card. Read the card, then `note edit`. Read `note edit --help` and `hepta-markdown` first. Match `oldString` against the content as read, without line-number prefixes.

Do not edit a start card that belongs to a different course. A new column on a mixed materials board gets its own map card at the top of the new section. Updating the other course's map would mix two reading paths.

1. Insert the new column as item 1, and renumber every later item in that same edit payload. A payload of several `replace` edits is fine. Each `oldString` must be unique in the card. Do not stop after inserting "1. New column" if the old "1." is still in the list. The reader then sees two step 1s.
2. After the edit, `object read card` the start card and scan the numbered list. The count of steps must match the count of sections on that reading path, and the numbers must be 1..N with no duplicate. An excerpt in the edit response can show a correct slice while a later number was left unchanged. The full read is the check.
3. A new column that is not on the start card is invisible to a reader who only opens that card.

## Pitfalls

- Staging at a fixed `4000`, or at a negative x beside the first section, drops the new cards on top of existing columns or on the unsectioned start card. Stage far right, then `nextTo` the related section, or arrange at the same far point when the existing section is unrelated. `place-objects` can succeed with an empty lint list and still land on the start card once you arrange left.
- Anchoring a new column on a card inside the target section, instead of the section id, aligns to that card and leaves a gap or an overlap with the section frame. The section is the occupied rectangle only for the cards it contains. The start card is not that rectangle. On a mixed board, unsectioned cards outside the section are also not that rectangle.
- Anchoring `nextTo` the only existing section when that section belongs to another course places the new column beside a small group and on top of the unsectioned cards. The section title is not the right edge. Use a far point, then wrap the new column in its own section.
- `alignment: center` on a `nextTo` section anchor centers the new column on the section's height. Existing columns on this class of board are top-aligned. Use `start`.
- Wrapping before arrange leaves the section around a horizontal pack. Arrange, read the measured stack with `focus`, then create the section.
- Creating the same markdown file twice creates two notes. The second id is a duplicate card, not a retry of the first.
- A layout dump that prints only the whiteboard header is truncated output, not a board with no sections. Use `read --mode structure`, or write the layout to a file, before choosing an anchor.
- Inserting a new first step without renumbering the rest, then trusting the edit excerpts, leaves a duplicated number. Read the whole start card before you tell the user the map is updated.
- A default screenshot of a wide board shows the old viewport. The new columns can be lint-clean and still absent from that image. Frame the new section, or do not treat the image as verification.
---
name: hb-order-layout
description: Relayout a Heptabase whiteboard so one chapter or concept stacks top to bottom and the next chapter starts a new column to the right. Also create those sections when the user asks to group loose cards (分門別類, 用 section 區隔) and sort them left to right for learning. Insert a new guide or mindset card at the top of each existing section without rewriting the cards below. When the user says the path is the distilled cards (精煉卡), put those on top of each column and move gray tutor case cards and Lesson notes into cleanup. Pull each AI Tutor Lesson note and the cards it links onto the board, one column per lesson. Read that note's Q&A — questions the user asked in the course — into the guide or mindset card at the top of the column. Isolate restatements into a review section instead of trashing them. Unfold cards only when the user asks or section frames stayed collapsed around open cards. If the URL board has no sections and the user did not ask to create them, arrange only the cards on that board and do not relayout child whiteboards. Do not use for splitting notes into concept cards or consolidating tutor lesson notes. Invoke as /hb-order-layout.
tags:
  - heptabase
  - whiteboard
  - layout
metadata:
  cometline:
    origin: self-improvement
---

# Heptabase reading-order layout

Load `heptabase-cli` and check `heptabase --version` against its range. Before any other `heptabase` command, run `heptabase space-instructions read` and then `heptabase system-manual read concepts`. `space-instructions read` ends with the Heptabase Skills in this space. If one matches this layout job, read its instruction card with `object read card` and follow it. A host skill the user named still wins. Before any layout write, run `heptabase system-manual read whiteboard-layout`. Before reading or creating note text, also run `heptabase system-manual read hepta-markdown`. Do not look for `references/whiteboard.md` or a content-schema file under `references/`. Those files were removed. Read note content with `object read card`. Create notes with `note create`. Change existing prose with `note edit`. Use `note read` / `note save` only when you must change marks or tokens Hepta Markdown cannot express. This skill decides which objects to move and how to verify geometry. The CLI decides the mutation shape.

This is not `heptabase-whiteboard-organize` (atomize cards and regroup by concept). It is not `heptabase-course-notes` (one Short Note and QA card, or lining up `lessonParts` under a note). The job here is the Lesson note plus the cards that note links, arranged as reading columns. It does not include splitting notes.

## Pull Lesson notes and their linked cards

Use this when the user wants an AI Tutor course laid out from its generated Lesson notes. The unit is the note, not the lesson-part list. A tidy board that only has the notes is not done. The cards each note links must be on this board, under that note.

1. `heptabase course list`, then `heptabase lesson list <courseId>`. Sort by `lessonNumber`, not by title. "Lesson 10" sorts before "Lesson 2" as text. A missing lesson stays a gap. Do not renumber.
2. For each lesson, `heptabase lesson read <lessonId>`. The note is `aiArtifacts.lessonNotes[0].cardId` when that list is non-empty. If `lessonNotes` is empty but a part title is `Lesson N note`, that part is the note.
3. `heptabase object read card <id>` that note. Collect every card id the note links from `heptabase://card/<uuid>` links and from `/card/<uuid>` hrefs in the markdown. If a link is only visible as a ProseMirror mark, `note read` and `json.loads` the `content` string. Also collect `card` mention nodes if any. Keep link order. These are the cards to pull. Do not walk `type: card` alone and conclude the note links nothing.
4. Do not substitute `aiArtifacts.lessonParts` for those links. Parts are a different set. Do not substitute `course read` syllabus `topics[].sources[]` either. Those are cited literature. Pull a source only when the Lesson note actually links that card.
5. `heptabase whiteboard cards <whiteboardId>`. Place every missing note and every missing linked card in one `place-objects` call. `objectType` is `card`. `destination` is `{ "type": "auto" }`. Pass card ids, never `inst:` ids. `placed` is success. A top-level `completed` can still hide item failures. Save `whiteboardObjectId` for the arrange step.
6. One column per lesson, left to right by `lessonNumber`. Top to bottom: the guide from **Read Lesson note Q&A into the guide**, then the Lesson note, then the linked cards in link order. A lesson with no note and no links stays a gap. Say so. Do not invent a note.
7. Cards already on the board that this note does not link stay out of the column. Do not pull every course card just because the course cites it.
8. Wrap each column in a section titled from the lesson. Rebuild the frame if the guide makes the column taller. Verify with per-section `read-layout` and lint. Smaller `y` is higher. The guide, or the note when there is no guide, must be the top card.


## Identify the board before moving anything

A screenshot is not the board you were just editing. A parent the user just restored is not the board either. Match the URL and the titles, not recency.

1. `heptabase whiteboard list`. If the user named a parent, filter children of that parent.
2. An `app.heptabase.com` URL is `/{workspaceId}/whiteboard/{whiteboardId}`. The first UUID is the workspace. The whiteboard id is the path segment after `whiteboard/`. Confirm it with `whiteboard read` before any move. Do not reuse an id from the previous turn.
3. `heptabase whiteboard read <id> --mode structure` on each candidate. Compare section titles and card titles to the screenshot.
4. Stop if two boards share the same titles and the screenshot does not disambiguate. Do not guess.
5. If the user says they reverted the last edit, do not touch that board again. Layout only the board they just named.
6. A whiteboard shortcut on the canvas is not the layout target. If the URL read succeeds, do not `whiteboard read` its children to find a board that has sections. Child boards are a different job unless the user named that child.

## Choose the job from the request, not from whether sections exist

"No sections" is a stop only when the user asked to rearrange chapters that are not there. It is not a stop when they asked you to create the sections.

1. Existing top-level sections, and the user wants those columns restacked: use **Group columns by chapter**. Do not invent a new grouping.
2. Existing sections, and the user wants a short guide or mindset at the top of each section without rewriting the cards below: use **Insert a guide at the top of each section**. Do not restack the spine, and do not rewrite existing notes. If an AI Tutor Lesson note belongs to that section, follow **Read Lesson note Q&A into the guide** before writing the guide. The Q&A is the user's own course questions, not optional tutor prose.
3. No sections, and the user only asked for reading order of the loose cards: use **Named board with no sections**. Do not invent sections.
4. No sections, and the user asked to group the cards into sections (`分門別類`, `分門別列`, `用 section 區隔`, section the cards, sort left to right for learning): use **Create learning-order sections**. Do not stop. Do not relayout a child whiteboard. Do not split, retitle, or delete notes.
5. The user asked to isolate redundant cards without deleting them, or said the previous path put the wrong class on top: still use **Create learning-order sections**, and follow **Whose cards are the reading spine**. Do not start a concept-split pass.
6. The user wants the AI Tutor course on this board, or names Lesson notes and the cards those notes link: use **Pull Lesson notes and their linked cards**. Do not stop after the notes are in a row. Do not use `lessonParts` as a stand-in for the note's own links.

## Insert a guide at the top of each section

Use this when the sections already exist and the user wants one new card at the top of each column: a mindset, a how-to-read note, or a section intro. The cards already in the column stay in their current order under that guide. Do not rewrite them. Highlights, images, and other rich content live in those notes; a layout pass must not `note save` them.

A new guide is taller than a folded catalog card. Putting it into the old frame and calling `fitToContent` pushes later cards out as `(unsectioned)` and lint reports `partiallyInsideSection`. Fitting the old frame does not pull them back in. Rebuild the frame around the taller column.

### 1. Inventory, then write

1. Save `whiteboard read --mode structure` to a file and parse it. A truncated tool print drops later sections, so a count from the print is wrong.
2. `heptabase whiteboard cards <whiteboardId>` and save the JSON. Map `cardId` to `whiteboardObjectId`. Later arrange calls need `inst:<whiteboardObjectId>`, not the card id.
3. Write each guide as Hepta Markdown under the workspace, not `/tmp`. The file tool rejects paths outside the workspace. First line is `# Mindset: …` so `note create` takes the title from that heading.
4. Create one note per section with `heptabase note create --content-file <path>`. Save `{ sectionKey: cardId }`. New notes are marked Created by AI. Say that in the report. Do not clear the marker unless the user asks.
5. `whiteboard place-objects` the new card ids onto the board, off to the side (`destination.type: point`, far left). Placing is what creates the instance id. If a card is already on the board, place leaves it unchanged.

### 2. Rebuild frames, do not fit the old ones

1. `remove-objects` with `objectType: section` for the old frames only. That removes the frame, not the notes. Never `remove-card` a user note.
2. For each section, `arrange-objects` with the new guide instance first, then the existing instances in the order you parsed from the saved structure. Anchor column `i` at `x = origin_x + i * pitch`, same `y`. Pitch 760–800 kept 520-wide folded cards from swallowing the next column. A taller guide needs the measured width, not the folded-catalog guess.

```json
{
  "whiteboardId": "<whiteboardId>",
  "objects": [
    { "id": "inst:<guideInstanceId>", "objectType": "card" },
    { "id": "inst:<existingInstanceId>", "objectType": "card" }
  ],
  "layout": { "type": "column", "gap": 40, "alignment": "left" },
  "anchor": { "type": "point", "x": 200, "y": 200 }
}
```

3. `create-section` immediately, before the next column, with the same `inst:` ids, the old title, and the old color. Check `status: created`, `containedObjectCount` equals the group size, and `additionalContainedObjectCount` is 0. A non-zero additional count means the wrap ate a neighbor. Move the group farther away and recreate.
4. Do not arrange the new section together with its cards. Do not add arrows between the guide and the next card. Top-to-bottom already shows the order.
5. Delete the local markdown drafts after the notes exist on the board. The board is the artifact.

### 3. Verify geometry, not the structure list

1. Structure lists cards in membership order, not top-to-bottom. A guide that is visually first can be absent from the first structure line. Do not arrange again because of that print.
2. `read-layout` of many tall sections at once truncates each section to one card plus `"... and N more items"`. That one card is often not the top card, so the print looks like the guide is missing. Focus one section id at a time. Smaller `y` is higher. The guide must have the smallest `y` in that section.
3. `heptabase whiteboard lint <whiteboardId>`. `partiallyInsideSection` and `(unsectioned)` must be gone. A screenshot of the top of the first columns is a check that the guide is visible, not a substitute for `y`.
4. Do not rewrite, retitle, or split the cards that were already in the sections.

## Create learning-order sections

One axis. Left to right is the order the reader should follow. Inside a section, top to bottom is the order inside that step. Do not even the column heights. A column of two and a column of thirteen is correct if that is the step.

### Inventory from the card list, not a truncated structure print

`whiteboard read --mode structure` can come back as one JSON line. A tool view of that line drops later cards, and a count taken from the view is wrong.

1. `heptabase whiteboard cards <whiteboardId>` and save the JSON. That list is the inventory: `cardId`, `title`, `whiteboardObjectId`. Keep the array index. Later moves use that index, not a title string.
2. Confirm the count against structure only after you have parsed the saved file, not the truncated view.
3. Every card must be in exactly one group before the first move. Print the missing and duplicate indexes. Stop if either set is non-empty.

### Read the syllabus before freezing groups

Titles lie when they are `Lesson N note`. A course map, 課程全局, or syllabus card is the axis when one exists.

1. `heptabase object read card` returns line-numbered Hepta Markdown, not a ProseMirror object. Score and copy visible text from that string. `note read` returns `{ content }` where `content` is a **string** of ProseMirror JSON. `json.loads` that string only when you are on the JSON save path. If every card looks empty, you skipped this parse. Do not classify from titles alone after a failed parse.
2. Read the map card and the first paragraph of each lesson note. Bind `Lesson N` to the phase the note actually teaches. That binding places a distilled card in the right column. It does not make the lesson note the spine.
3. Pick one axis from, in order: the order the user just named, the course's own phase or topic order, then source order. Do not mix two axes on the same row.
4. Follow **Whose cards are the reading spine** before freezing who sits on top. Do not default to older notes, then distilled cards, then the lesson note.
5. Do not mass-split. Same topic with two jobs is not a reason to delete either card. Put each job in the class the user named (spine, optional depth, or cleanup).
6. Section titles are what the reader sees months later. Number them (`00 怎麼讀`, `01 …`) when the job is a procedure. Color is a phase marker, not a second sort key. Do not split one step across columns to even the heights.

### Whose cards are the reading spine

The path is the class the reader will actually walk in order. Do not assume a `Lesson N note` is that class. A lesson note is often a short tutor summary. The distilled concept cards (精煉卡) are the spine when the user says they learn by reading those cards in section order.

1. If the user names the spine, use that class. "I should be able to learn the system by reading the cards you built, in order" means the distilled cards, not the lesson notes and not the gray tutor cases.
2. A trailing color word `black` on a structure card line is the gray marker the user sees. Those cards are often leftover AI Tutor case or problem material (`Design TikTok`, `WhatsApp: Design 1-1 Chat`, `Stripe: Design Payment`). When the user says the gray cards are old course material they no longer need on the path, move every `black` card to cleanup. Do not leave them in the learning columns. Color is the marker, not title length and not the word "Design" alone. A reader's own note that is not `black` stays.
3. The reader's own older notes stay on the path as optional depth, at the bottom of the matching column, under the distilled cards. A title-only stub, a one-line personal note, a Design Review, or an extension the distilled card does not fully replace is depth, not cleanup.
4. Inside a learning column, top to bottom: distilled spine, then the reader's older notes. A walkthrough the user still wants to read stays in the section it practices. Say that placement once.
5. Isolate a `Source:` restatement only when the user asked to set duplicates aside and the lesson note is still the spine. Confirm by the first paragraph, not the title. A `Source:` line that names notes already on the board is the signal. If the user said the distilled cards are the spine, do not quarantine those cards under a title like `99 待清理：課程精煉卡，與 Lesson note 重複`. That title puts the path in the trash-review column.
6. Name the cleanup section for what is actually in it, such as `99 待清理：灰色題目材料與 Lesson note`. Do not trash, `remove-card`, or `card trash`. Say which classes you left on the path, and why, so the user can ask for a subset back.
7. Moving a Lesson note to cleanup does not skip its Q&A. Follow **Read Lesson note Q&A into the guide** first. The lesson-note body can leave the path. The questions the user asked in that lesson stay, as the guide or mindset card at the top of the matching column.

## Read Lesson note Q&A into the guide

An AI Tutor `Lesson N note` is generated course prose plus the questions the user actually asked. The prose can go to cleanup. The Q&A cannot. Those questions are what the user stopped to ask while taking the course, so they are the reading guide for that column.

Do this whenever a Lesson note is on the board you are laying out, including when the spine is the distilled cards and the note itself will be parked. Do not wait for the user to say "also read the Q&A". Skip it only when the note has no Q&A after you have read both the note and the lesson messages.

1. Bind each `Lesson N note` to a column from the syllabus or from the note's first paragraph, the same binding as **Read the syllabus before freezing groups**. A note you cannot bind does not get a new column. Say so, and do not drop its Q&A. Park that extract in the report so the user can place it.
2. `heptabase object read card` the Lesson note. Find the Q&A block (a `Q&A` heading, or `Q:` / `A:` pairs) in that markdown. That block is the source, not the short-note bullets above it.
3. If the note has no Q&A block, `heptabase lesson list-messages <lessonId>` for that lesson. Page with `offset` until `hasMore` is false. Keep the user's questions and the tutor's direct answer. Skip greetings, "continue", and tool chatter. This is the same message read as `heptabase-course-notes`. Do not paste the transcript.
4. Write one guide or mindset card for that column, not one card per question. Title it `Mindset: …` or `導讀: …` so `note create` takes the title from the first heading. The body is the useful answer in the reader's words: the question they asked, the distinction the answer turned on, and what to look for in the cards below. Do not copy the whole answer. Do not copy the rest of the Lesson note.
5. A column that already has a guide gets the Q&A merged into that guide. Do not stack a second intro card. A lesson with no questions after both reads gets no filler line.
6. Create the guide with `heptabase note create --content-file`, place it, and put that instance first in the column, above the spine. Rebuild the section frame. Do not `note save` or `note edit` the Lesson note or the cards below. Mark the new guide Created by AI and say so.
7. Then the Lesson note may move to cleanup with the other tutor notes. Do not `remove-card` it. The guide is the copy that stays on the path.

### Rebuild when the spine class changes

Rearranging inside the old frames keeps the old membership. When the user says the previous grouping put the wrong class on the path, park the cards, delete the empty frames, then create the columns again.

1. Bind groups from the saved `whiteboard cards` array index, not from a title string. A title can have a leading space, so an exact or startswith match returns nothing. Resolve every index before the first move. Print missing and duplicate indexes. Stop if either set is non-empty.
2. `move-objects` every card placement to empty space with `destination.type: point` (far left of the learning row, or a park point such as `x: -20000`). Moving a card out of a frame deletes the section relation. A section-level move keeps children inside the frame, which is the opposite of what you want here. Check that every affected object succeeded.
3. `remove-objects` with `objectType: section` only after the frame's members are already out. That removes the frame, not the notes. Never `remove-card` a user note.
4. Arrange each kept group on the empty canvas and `create-section` immediately, before the next group. Input order is top-to-bottom: spine first, older notes after. Use `inst:<whiteboardObjectId>` from the saved card list. Check `status: created`, `containedObjectCount` equals the group size, and `additionalContainedObjectCount` is 0. A non-zero additional count means the wrap ate a neighbor; move the group farther away and recreate.
5. Place the cleanup column one pitch to the right of the last learning column only after those columns exist. Same arrange-then-wrap checks.
6. For folded 520-wide cards on a clear row, pitch about 760–800 kept section padding from swallowing the next column. Pitch 720 swallowed the next column once cards were taller than the folded catalog. Use the measured card width.

### Arrange, then wrap

`create-section` wraps current geometry. It does not sort. Scattered cards become a scattered section.

1. Leave cards folded unless the user asked to open them. Folded cards are about 520 wide and 62–113 tall. That is a readable catalog. Unfolding a whole board turns the path into a wall of 720px notes and makes the pitch wrong.
2. Place column `i` at `x = origin_x + i * pitch`, same `y`. For folded 520-wide cards, pitch 800 (about 280px between column edges) kept section padding from swallowing the next column. Use the measured card width, not a guess from an open card. Pitch 720 swallowed the next column once cards were taller than the folded catalog.
3. Arrange one group with `arrange-objects`. Input order is top-to-bottom. Use `inst:<whiteboardObjectId>` from `whiteboard cards`, never the card id, when the layout commands want a placement id.

```json
{
  "whiteboardId": "<whiteboardId>",
  "objects": [
    { "id": "inst:<whiteboardObjectId>", "objectType": "card" }
  ],
  "layout": { "type": "column", "gap": 36, "alignment": "left" },
  "anchor": { "type": "point", "x": 200, "y": 200 }
}
```

4. Overlap reported while later groups still sit on the old layout is expected. Do not revert a successful arrange because of that. Revert only if lint still reports overlap after every group has moved.
5. After that column sits together, `create-section` with the same `inst:` ids, a title, and a color. Check `status: created`, `containedObjectCount` equals the group size, and `additionalContainedObjectCount` is 0. A non-zero additional count means a neighbor was inside the wrap; move the group farther away and recreate. Do not arrange the new section together with its cards.
6. Do not add an arrow between adjacent cards. Left-to-right sections and top-to-bottom cards already show the order.

### Pull cards out before shrinking or deleting frames

`fitToContent` and `arrange-objects` do not detach a card from a section that still covers it. After a column move, structure can show the card under the old section, under the wrong section, or as `(unsectioned)` while lint says `partiallyInsideSection`. Do not fit those frames and hope they release the cards. Fitting a covered frame is what shifts later columns onto the wrong cards.

1. Save structure to a file and parse it. A truncated tool print hides later sections, so a membership count taken from the print is wrong.
2. Move the cards that must leave with `move-objects` and `destination.type: point` to empty space (far left of the learning row, or far right for a quarantine column). Moving a card out of a frame deletes the section relation. A section-level move keeps children inside the frame, which is the opposite of what you want here.
3. `remove-objects` with `objectType: section` only after the frame's members are already out. That removes the frame, not the notes. Never `remove-card` a user note. Never remove the quarantine section while it still holds cards the user has not reviewed.
4. Then arrange each kept group on the empty canvas and `create-section` immediately, before the next group. Check `additionalContainedObjectCount` is 0 on every wrap. Wrapping on a clear row is what keeps neighbors out.
5. Move the quarantine section to the right of the last learning column only after those columns exist. `destination.type: point` on the section id moves the frame and its members together.

### Verify the groups, not the zoomed PNG

1. `heptabase whiteboard read <id> --mode structure`. Section headers must be the learning order. Card lines must equal the inventory count. There must be no `(unsectioned)` line. A cleanup section is a real section; its cards count toward the inventory. Confirm every `black` card is in cleanup when the user asked the gray cards off the path, and every `Lesson N note` is in cleanup when they said those notes are not the spine.
2. Structure lists cards in membership order, not top-to-bottom. A column can look reversed in that print while `y` is already correct. Focus the section ids with `read-layout`. A card line `at (x, y)` is the order. Smaller `y` is higher on the canvas. Spine cards must have smaller `y` than the older notes in the same column.
3. A multi-section `read-layout` truncates a tall section to one visible card and `"... and N more items"`. That card is not necessarily the top card. Focus one section when you need the top `y`. Do not treat the truncated line as the column order.
4. `arrange-objects` returning `unchanged` means the placements already match the input order. Do not arrange again because the structure print lists older notes first.
5. `heptabase whiteboard lint <whiteboardId>`. Overlap, `sectionsPartiallyOverlap`, and `partiallyInsideSection` must be gone before you call it done. `connectionCrossesObject` on routes you did not create can stay; mention it.
6. A whole-board schematic at about 0.1 scale cannot confirm order. Use it for spacing only. Half-board screenshots are enough to see column gaps. Order comes from `y`, not from the structure list.
7. Do not delete cards, rewrite titles, or split notes as part of this pass.

## Named board with no sections

Use this only when the user did **not** ask you to create sections. Chapter columns of existing frames need top-level sections. A board of loose cards and whiteboard shortcuts has nothing to group by color.

1. If `read --mode structure` has no unindented `section ` line, stop the chapter-column procedure. Do not invent sections to satisfy this procedure, and do not relayout a child whiteboard. If the user did ask for sections, leave this procedure and follow **Create learning-order sections**.
2. Judge fold from measured size, not from a whole-board schematic. Open cards are about 520x720. A zoomed-out PNG shrinks them until they look like title strips. `setFolded` returning `unchanged` on a card that is already that size means it is open. Retrying with the other id form (`inst:` vs card id) does not unfold it.
3. If the user still wants reading order on this board, arrange only the cards that are on it, in title or lesson number order. Leave whiteboard shortcuts and text elements where they are.
4. Use `arrange-objects`, not a hand-built delta. Anchor at the first card's current point so the column does not jump onto the shortcuts.

```json
{
  "whiteboardId": "<whiteboardId>",
  "objects": [
    { "id": "inst:<firstPlacementId>", "objectType": "card" },
    { "id": "inst:<nextPlacementId>", "objectType": "card" }
  ],
  "layout": { "type": "column", "gap": 200, "alignment": "left" },
  "anchor": { "type": "point", "x": 1148, "y": -1595 }
}
```

5. Verify with one focused `read-layout`, not a board-wide layout that truncates. Lint must be clean for the cards you moved.

## Group columns by chapter

Use this when top-level sections already exist and the user wants those columns restacked, not a new grouping and not a new guide card.

1. Parse saved structure for section ids, titles, and member card ids. Do not invent a second axis.
2. Resolve every member to `whiteboardObjectId` from `whiteboard cards`. A title match misses a leading space.
3. `arrange-objects` each section's instances in the saved membership order, unless the user named a different order inside the column. Same pitch rule as **Arrange, then wrap**.
4. If the existing frame is too short for the new stack, do not `fitToContent` and leave cards half outside. Follow **Pull cards out before shrinking or deleting frames**, then wrap again. `fitToContent` on a frame that no longer covers its members is what produces `partiallyInsideSection`.
5. Verify with per-section `read-layout` and lint, as in **Verify the groups, not the zoomed PNG**.
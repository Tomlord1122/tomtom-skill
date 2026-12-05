---
name: weekly-skill-harvest
description: Harvest only reused Cometline skills into tomtom-skill with sibling zips, one signed commit, and an inbox note.
---

# Weekly skill harvest

## What this skill is for
Select reusable Cometline skills, copy them into tomtom-skill with matching zips, and publish one signed harvest commit. An empty harvest is valid when nothing qualifies.

## Trigger signals
- Saturday or weekly skill harvest for tomtom-skill
- Sync live Cometline skills into tomtom-skill/skills/
- "Add only skills worth keeping" from ~/.agents/skills or ~/.cometmind/skills

## Preconditions
- Work in the tomtom-skill repo. Follow AGENTS.md layout and commit-conventions.
- Read ~/.agents/skills and ~/.cometmind/skills. If one symlinks to the other, treat them as one tree.
- Do not read ~/.cometmind/builtin-skills or ~/.cometmind/skill-drafts.
- The current branch must already have a remote. Do not create one.

## Workflow
1. List candidate skill directories. Skip names already under tomtom-skill/skills/.
2. Skip the handoff/ family unless a skill is a reusable procedure for skills/, not a mindset pack.
3. Keep a skill only when it is a validated multi-step workflow with a specific trigger and the user actually uses it. Reject one-offs, near-duplicates, unused skills, UI one-offs, grill stubs, and private or machine-specific notes. Do not add every skill.
4. If a keeper contains secrets, local absolute paths, or user-private content, skip it and record why. Do not rewrite the body to sanitize it.
5. Copy each keeper to tomtom-skill/skills/{name}/, keeping SKILL.md and auxiliary files. Do not add a scripts/ stub when the skill has no scripts.
6. Build the sibling zip from inside the skill directory so paths stay flat:
   - `cd tomtom-skill/skills/{name}`
   - zip the files to `{name}.zip`
   - move that zip up beside the directory
   - The sibling must be named exactly `{name}.zip`.
7. If nothing qualifies, do not commit. Leave an inbox note saying none were worth adding and why. Stop.
8. Otherwise commit only the new skill directories and their zips. Leave unrelated dirty files unstaged. One commit for one batch; split only if the additions are unrelated.
   - `git commit -s -m "type(component): lowercase imperative title"`
9. Push the current branch to its existing remote. Do not force-push.
10. If push fails, leave the commit local and report the error. Do not create a remote or force-push.
11. After a successful push, leave an inbox note with each added skill (name + one-line why) and the commit SHA.

## Constraints and dead ends
- Sanitizing secrets or private paths is a skip, not an edit.
- An empty scripts/ directory does not satisfy the layout.
- Zipping from the parent nests an extra folder and breaks the sibling-zip layout.
- Do not commit unrelated dirty files to make the tree clean.
- Force-push and a new remote are out of scope even if push fails.
- handoff/ packs, builtin-skills, and skill-drafts are not harvest sources.

## Verification
Done only when either:
- (a) each added skill is a non-duplicate reusable workflow at tomtom-skill/skills/{name}/ with a matching sibling zip, committed with a signed-off `type(component):` message, pushed to the existing remote, and the inbox note lists names, reasons, and the SHA; or
- (b) nothing was worth adding, nothing was committed, and the inbox note explains why.

Confirm no secrets, private paths, unrelated files, or force-push.

## Example
Skip a UI one-off, an unused grill stub, and a note that contains a home-directory path, and say why. Copy three reused workflows, zip each from inside its directory, commit only those directories and zips, and push without force. The inbox note names the three skills, the reuse reason for each, and the new SHA.
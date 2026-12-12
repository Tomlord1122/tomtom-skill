---
name: playbook-skill-gap-audit
description: Cross-check every skill a workflow playbook names against the pack directories, and separate slash-only skills from playbook steps. Use when the user asks which playbook skills are missing from a pack, whether a named skill is called by a playbook, or says a memory of the pack is not a check. Do not use for moving a named skill out of an app bundle, hiding a skill from Auto, or wiring a session mode.
metadata:
  cometline:
    origin: self-improvement
---

# Playbook skill gap audit

A memory of which skills exist is not a check. The user will reject a list that was not compared to the pack directories. Compare names, then say which names a playbook loads and which names exist only for a slash command.

## 1. Inventory the pack, not the story

1. List skill directories under the pack `skills/` tree. A `SKILL.md` in that directory is present. A name that appears only in a playbook sentence is missing.
2. List principle files and playbook files the same way. A playbook that names another playbook is not a missing skill.
3. Do this on the pack checkout the installer publishes. An app source copy can be ahead of the remote pack.

## 2. Extract names, then classify each one

1. From each playbook, collect backtick names. Also note bold skill names in the router file. A router trigger is not a playbook step.
2. Classify each name as skill, principle, playbook, or missing. Print the missing list. An empty missing list is the result. Do not fill it from memory.
3. A skill directory with no playbook reference is slash-only or router-only. Say that. Do not call it a gap, and do not call it a playbook dependency.

## 3. Answer a "which playbook calls this" question the same way

1. Search the playbook files for that exact name. Then search the router file. A hit in the router means the mode can call it without a playbook step.
2. If the upstream pack is not on disk, fetch the raw playbook files and the router. A search page that asks you to sign in is not evidence. Do not stop after one likely playbook when the user asked which playbooks call the skill.
3. State the call site. "No playbook step names it" is different from "the mode never loads it."

## 4. Fix only a real gap

1. Add a missing skill to the pack, or add a missing `Load` line, only after the classification shows the gap. Bump the pack manifest when the file list changes.
2. Do not add a slash-only skill to a playbook just because the directory exists. The user asked for the gap, not a new route.
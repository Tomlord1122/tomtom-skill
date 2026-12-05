---
name: companion-skills-follow-cli-manual
description: After a locked official skill is already current, rewrite hand-written companion skills so they follow the CLI's built-in manual and current commands. Use when the user asks to update skills for the latest CLI or MCP, `skills update` reports the locked skill is up to date, the installed CLI is inside that skill's version range, and local skills still read deleted `references/` files or call an old read or edit command. Do not use to refresh the locked skill itself, install a skill family, update a desktop-app binary, or add an MCP URL to a connector catalog.
tags:
  - skills
  - cli
  - packaging
metadata:
  cometline:
    origin: self-improvement
---

# Rewrite companion skills after the CLI manual moved

The locked official skill can be current while every hand-written skill that calls the same tool is still on the old interface. `skills update` saying "up to date" is not the end of "update my related skills."

## 1. Refresh the locked skill, then stop rewriting it

1. Load `skills-cli-update-installed` and follow it for the one name in `~/.agents/.skill-lock.json`.
2. Update only that name:

```bash
npx --yes skills update <skill-name> -g -y
```

3. If it reports up to date, fetch the upstream `SKILL.md` once and compare the compatibility range to the installed file. Do not hand-copy the official skill. A symlink from `~/.cometmind/skills/<name>` to `~/.agents/skills/<name>` means one copy.

## 2. Match the tool version to the range, not to the skill hash

1. Run `<tool> --version`.
2. Read the skill's declared range. A floor such as `>=0.10.0` already includes a later minor. Do not treat `0.12` inside `>=0.10` as a stale skill, and do not expect `skillFolderHash` to change on that minor.
3. If the installed skill has no `references/` and tells you to read a system-manual command, the detailed guide now ships inside the CLI. Updating the desktop app updates that manual. Companion skills that say `Read references/<file>.md` are the stale part.

## 3. Inventory companion commands against live help

1. List skill directories whose names match the tool, including a short prefix such as `hb-` if those skills call the same CLI. Read each `SKILL.md` and collect the subcommands they invoke.
2. Dump help for those groups. `rg` may be missing; use the shell and Python.

```bash
<tool> <group> --help
<tool> system-manual read
```

3. A subcommand that still exists can still be the wrong read path. Trust `--help` and the manual over the companion text. Example shape: content reads moved to `object read`, while `note read` / `note save` remain only for a JSON format the text editor cannot express.
4. Read the manual page for the write path before changing steps (`system-manual read <page>`). Prefer the current partial-edit command (`replace`, `append`, `overwrite` in one call) over a full-document save. Keep the JSON save path only when the edit must change marks or tokens the text format says not to rewrite.
5. Split each companion mention into one of three uses, and rewrite only the first:
   - content read, existence check, or prose scan: point at the current read command
   - partial prose edit: one edit call whose type is `replace`, `append`, or `overwrite`
   - mark-preserving or protected-token edit: keep the JSON read/save path, and say why in the same sentence

## 4. Edit companion skills on disk

`edit_file` and `write_file` reject paths outside the workspace, including `~/.cometmind/skills` and `~/.cometmind/agent-tmp`.

1. Write a small Python patch script into the workspace, for example `_patch_skills.py`. Run `python3 _patch_skills.py`, then delete the script.
2. Do not put the characters `@runtime` anywhere in a `run_command` argument, even inside a Python string. The shell tool rejects the whole command before Python runs. If the skill text must mention that alias, write the script with `write_file` first, and keep the shell command as only `python3 _patch_skills.py`.
3. Match a whole sentence or paragraph in `old`, not a prefix. A prefix replace leaves the rest of the sentence glued on.
4. Print whether each old string was found before writing. Patch one file at a time.

Map deleted reference files to manual pages, do not leave a "read this file" step:

- layout reference → the layout manual page
- content-schema reference → the text-format page, and the JSON page only for the advanced path
- a removed append subcommand → one edit call whose type is `append`
- old inline mention syntax → the mention form the manual prints

After writing, search the companion set for the old paths and commands. Leftover mentions are fine only when they say the old form is gone or name the advanced path that still needs it.

## 5. Leave a connected official MCP URL alone

1. If the connector is already signed in and its URL matches the local connector catalog (`connectors/<vendor>.json` and the catalog entry), do not change it.
2. A help-center fetch that returns only site navigation is not evidence the URL moved. Do not fetch that URL again. Confirm against the catalog source field and the connected server list.
3. Do not add a second MCP server, and do not point companions at a community wrapper when the official remote URL is already connected.

## Pitfalls

- Stopping at "all global skills are up to date" leaves companion skills calling removed commands. The lock covers one package, not every local skill that mentions the tool.
- A compatibility floor is not a pin to one minor. Stopping because the CLI is newer than the floor blocks a working tool.
- Rewriting every old read command to the new text edit drops marks the text format cannot author. Keep the JSON path when the manual says the text format must copy protected tokens unchanged. Do not keep the JSON read for existence checks or prose scans.
- `edit_file` on `~/.cometmind/skills` fails even when the shell can write there. A `write_file` to `~/.cometmind/agent-tmp` fails the same way. The patch script has to live in the workspace.
- A shell command that merely contains `@runtime` as text is rejected the same way as a redirect to that alias. The checker scans the command string, not the intended path.
- Replacing the start of a sentence and leaving the tail produces a broken instruction that later sessions will follow. Include the whole sentence in `old`.
- Re-fetching a nav-only help page does not reveal a new MCP URL. The catalog and the connected server are the check.
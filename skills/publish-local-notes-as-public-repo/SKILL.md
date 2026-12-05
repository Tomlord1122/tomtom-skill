---
name: publish-local-notes-as-public-repo
description: >-
  Initialize git in an existing notes or wiki directory and publish it as a new public GitHub repo, then separate credentials from private content. Use when the user asks to git init a notes directory, create a public repo with gh, or asks whether the published notes contain secrets. Do not use for pushing an existing repo's default branch, opening a PR, or triggering a release.
metadata:
  cometline:
    origin: self-improvement
---

# Publish a local notes directory as a new public repo

The directory already holds the notes. It is not a git checkout yet. The user wants a new public GitHub repo, not a PR and not a release. Answer "no secrets" and "nothing private" as two different claims.

## Steps

1. Confirm the notes directory is not already a repo, and use its real path in the shell. A `@runtime/...` alias is for file tools only. For the LLM wiki that path is `~/.cometmind/wiki`.

   ```bash
   git -C "$HOME/.cometmind/wiki" rev-parse --is-inside-work-tree
   git -C "$HOME/.cometmind/wiki" rev-parse --show-toplevel
   ```

   `fatal: not a git repository` means it is safe to init here. If a toplevel exists and it is a parent directory, stop. Do not `git init` inside another repo.

2. Name the GitHub account that will own the repo. `gh auth status` can list more than one login. The owner is the active account:

   ```bash
   gh auth status
   gh api user --jq '.login'
   ```

   Do not infer the owner from a home-directory path.

3. Confirm the repo name is free before creating it:

   ```bash
   gh repo view OWNER/NAME --json name,url,visibility
   ```

   `Could not resolve to a Repository` means the name is free. If the repo exists, stop and report its visibility. Do not create a second remote or force-push over it.

4. Scan before the first public push. Run two searches, not one keyword dump.

   Credentials — look for shapes, not the words "token" or "secret":

   ```bash
   # key prefixes, private-key blocks, long bearer tokens, emails, phone numbers
   ```

   Use a pattern such as `api[_-]?key`, `BEGIN PRIVATE`, `sk-`, `ghp_`, `gho_`, `github_pat_`, `AKIA`, `xox[baprs]-`, `Bearer` plus a long token, plus email and phone shapes.

   Private content — separate search:

   ```bash
   # absolute home paths and file:// URLs
   ```

   Match `/Users/<name>/`, `file:///`, and other absolute home paths.

   Teaching prose that mentions passwords, and minified vendor HTML that contains the substring `token`, are not credentials. Local paths, finance notes, and internal architecture notes are not credentials either, but they become public with the push.

5. Report both results before pushing when the user has not accepted the private content. If they only said there are no secrets, do not treat that as "nothing private". Do not rewrite note bodies to hide paths unless they ask. A short README and a `.gitignore` that ignores `.DS_Store` are fine to add at the directory root. Do not edit captured sources under an immutable `raw/` tree to "clean" them.

6. Init, commit, create, and push from that directory. Use the repo's signed-off commit form. Pass `--public`. Do not pass `--private`.

   ```bash
   cd "$HOME/.cometmind/wiki"
   git init -b main
   git add -A
   git commit -s -m "docs(wiki): publish the personal knowledge wiki"
   gh repo create NAME --public --source=. --remote=origin --push --description "Personal knowledge wiki"
   ```

   Replace `NAME` with the name they asked for. Do not invent a second repo name.

7. A long `git add` listing can truncate the tool result after the commit, so the create line may be missing. Verify; do not init again.

   ```bash
   git status -sb
   git remote -v
   gh repo view OWNER/NAME --json name,url,visibility,isPrivate
   ```

   Success is `## main...origin/main`, `origin` pointing at `https://github.com/OWNER/NAME.git`, `visibility` `PUBLIC`, and `isPrivate` false. A missing remote or a private flag means create or push did not finish.

## Pitfalls

- One grep for `secret|token|password` floods on study notes and vendor HTML. Judge credential shape. A hit that is only the word is not a leaked key.
- "No API keys" is not "nothing private". Home paths bind a username to project layout. Personal notes stay personal after they are public. Say which claim holds.
- The scan is not one-time. Later captures that store `file://` home paths will publish the username again, because the directory is now the public repo.
- The inactive `gh` account is not the owner. Create under the login from `gh api user`, not under another logged-in account shown by `gh auth status`.
- `gh repo create --source=.` expects this directory's new `.git`. If `origin` already points somewhere else, fix that remote instead of initializing again.
- Truncated command output after `git commit` is not proof the GitHub repo exists. `gh repo view` plus `git status -sb` is the proof.
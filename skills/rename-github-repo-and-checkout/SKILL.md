---
name: rename-github-repo-and-checkout
description: >-
  Rename an existing GitHub repository and the local checkout that tracks it, then point origin at the new URL and update in-repo identity strings that are not client storage. Use when the user asks to rename a project both locally and on the remote, or when a first commit after the rename reports a clean tree because the edits landed after git add. Do not use for creating a new public notes repo, opening a PR, or renaming a hosting project whose CLI and API token are missing.
metadata:
  cometline:
    origin: self-improvement
---

# Rename a GitHub repo and its local checkout

The repo already exists. The user wants the GitHub name and the local folder to match a new name. A hosting dashboard (Vercel, Netlify, and similar) is a separate product name. Do not treat a successful GitHub rename as a rename of that dashboard.

## Steps

1. Read the live remote and the GitHub name before editing anything.

   ```bash
   git remote -v
   git status --short
   gh repo view --json name,url,nameWithOwner
   ```

   Search the checkout for the old name. Classify each hit before changing it:

   - Package, module, and user-agent strings are identity. Rename them.
   - Browser `localStorage` keys, cookies, and saved client state are not identity. Leave them, or a refresh drops the user's saved data.
   - Hosting project names and deployment URLs are not the GitHub repo. Leave them until that host is actually renamed.

2. Rename GitHub, then the local folder, then the remote URL. Do this in one shell sequence so later commands do not keep using the old path.

   ```bash
   gh repo rename NEW_NAME --repo OWNER/OLD_NAME --yes
   cd PARENT && mv OLD_NAME NEW_NAME
   cd NEW_NAME
   git remote set-url origin https://github.com/OWNER/NEW_NAME.git
   git remote -v
   basename "$(pwd)"
   ```

   `gh repo rename` moves the GitHub repo and GitHub keeps the old URL as a redirect. The local `origin` URL does not update by itself. `git remote set-url` is required. After `mv`, every later command must use the new directory.

3. Edit identity strings only after the folder move, in the new path. Then stage, commit, and push from that path. Use the repo's signed-off commit form.

   ```bash
   git add PATHS
   git commit -s -m "chore(repo): rename the project to NEW_NAME"
   git push
   gh repo view --json name,url
   ```

4. If the commit says `nothing to commit, working tree clean` but the edits were just made, the stage happened before the writes. Do not rename again. Stage the same paths and commit again.

   A tool batch can run `git add` in parallel with the file edits. Git then stages the old bytes, the edits land on disk after that, and the commit sees a clean index. The working tree is not clean in the sense the user cares about: the new bytes are unstaged. `git status` after the failed commit shows them. `git add` those paths and commit once.

5. Confirm the remote name, the local folder, and `origin` all use the new name. Say which client-storage keys were left on purpose, and which hosting project was not renamed.

## Pitfalls

- Renaming the GitHub repo does not rename the local folder or rewrite `origin`. GitHub's redirect hides a stale remote until the old name is reused.
- Do not change browser storage keys as part of a project rename. Those keys are the user's saved state, not the package name.
- Do not call a hosting rename done because the GitHub rename succeeded. A missing CLI, a missing auth file, and a disconnected API are three different failures. Stop and tell the user the settings URL. Do not invent a token path or scrape a dashboard session.
- A clean-tree commit immediately after a parallel edit is a race, not proof the rename strings were already committed. Stage again from the new directory.
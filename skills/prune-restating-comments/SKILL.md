---
name: prune-restating-comments
description: >-
  Delete code comments that only restate the next line, including a bulk narration purge the user asked for. Agents copy nearby comments and turn workarounds into local law. Use when the user asks to prune, ban, mass-delete, or tighten comments, or cites a no-comments rule. Also use when that purge leaves a dangling CSS declaration and an extra closing brace, or Prettier reports CssSyntaxError Unexpected } in a stylesheet, because a leading star selector was treated as a comment start. Do not use for shrinking AGENTS.md or skills (agent-instruction-ablation), generated-client banners, or one comment the user already named.
tags:
  - comments
  - refactor
metadata:
  cometline:
    origin: self-improvement
---

# Prune restating comments

Agents copy the comment next to the code. A temporary-workaround note becomes the pattern for the next edit. Delete comments that add nothing the next line already says. Keep comments the signature cannot show.

The default automated cut is short doc comments that sit on a declaration and only rename it. A keyword filter over every `//` and `/*` line is not that cut. It deletes constraints phrased without the keep-words, and it treats comment-shaped text inside strings as comments.

## 1. Fix the keep and delete rule before editing

Delete:

- A short doc comment whose only job is the verb in the next name: "Opens the jobs page", "Escapes text", "Returns the hostname".
- A line comment that says "fall through to the code below" when the next statement is that fallback.
- Narration the user explicitly asked to purge, after you have read a sample and classified that block as narration.

Keep, even if the comment is one line:

- A cross-module contract: "Matches <OtherPackage> <Symbol>", "Mirrors <estimator>", "keep in sync".
- A unit or magic-number meaning: gap in px, overscan count, milliseconds, aspect ratio.
- A platform, browser, or Electron quirk, a trust boundary, or an ordering constraint ("must run before readiness", "stay below IME popups"). These often lack the words `not`, `only`, `must`, and `fallback`.
- Tool directives and tags: `eslint-disable`, `@vitest-environment`, `@deprecated`, `@type`, `@param`.
- Generated-file banners.
- A comment that is the only statement inside `catch`, `else`, or a similar block. Deleting it is a lint failure (`no-empty`), not a comment cleanup. Leave it, or replace it with `/* ignore */`. Do not put a narration sentence back to satisfy the linter. `// highlighter unavailable` is the weed the next agent will copy.
- A CSS selector that is only `*` or starts with `*`. `* {`, `*,`, `*::before`, and `*::after` are rules, not comments. A walker that treats a leading star as the start of `/*` deletes the selector and leaves the declaration plus a stray `}`.

Workaround comments (`temporary`, `for now`, `hack`) are the comments that spread. Do not delete the comment and leave the hack. On a comment-only pass, list them and stop. Delete the hack in a separate change, then delete the comment.

## 2. Measure, then sample before any write

Walk source in Python. Skip `node_modules`, `dist`, `build`, `generated`, `.svelte-kit`, and `*.gen.ts`. Count comment lines and print a random sample of blocks, not only the files with the most lines.

Read that sample. Mark keep vs delete by hand. A keep-regex is not a substitute:

- `not|only|must|fallback|because|otherwise` keeps narration ("otherwise falls back to plaintext") and still drops traps that do not use those words.
- Matching identifier words to the comment deletes nothing. Restatements use different words than the camelCase name (`Opens` vs `openJobs`).
- A verb prefix list (`Opens|Returns|Renders`) misses most restatements.

Skip `*.test.*` and `*.spec.*` on every automated pass. A test comment often names the scenario the title does not. A line walker also cannot see that `//` is inside a template literal. In CSS and Svelte style blocks, a line walker also cannot tell a `/*` comment from a `*` selector.

## 3. If the user asked only to cut restatements

Match a single-line `/** ... */` (or `///`) that:

- is at most about 80 characters of prose
- is immediately above `function`, `const`, `class`, `interface`, `type`, or `enum` (with optional `export` / `async`)
- does not contain a tool directive or a JSDoc tag

Print path, line, and body before writing. Restore every "Matches", "Mirrors", unit, and IPC-direction line from that sample. Then write.

Leave multi-line blocks and `//` notes on branches for a human pass unless the user explicitly asked to purge narration. Those blocks mix a restatement with a constraint.

## 4. If the user asked for a bulk narration purge

Do not switch to "delete every comment whose text misses a keep-regex".

1. From the sample in step 2, delete only blocks you classified as narration. Prefer editing those files over a tree-wide regex.
2. If you still script a pass, exclude tests and the skip directories in step 2. Never delete a CSS or Svelte style line that is only `*` or starts with `*` followed by `{`, `,`, `::`, or a combinator. After the write, print the deleted blocks and restore any that name a platform, a trust boundary, an ordering constraint, or a unit. Do this before lint.
3. A comment-shaped line inside a string, template, or regex is data. A line-oriented walker will delete it and leave the template unclosed. The formatter then reports a parse error at the backtick, not at the deleted line.

## 5. After the write, fix only what the script broke

- Search the diff for a duplicated doc comment. Delete both if they only restate; keep one if it is a contract.
- Do not replace a restatement with a shorter paraphrase. Delete it, or keep the original constraint sentence.
- If a `catch` or other block is now empty, insert `/* ignore */` on its own, including one-line `catch {}`. Match both forms. Walk only source roots. A `rglob` that also rewrites `dist`, `build`, and `.svelte-kit` must be reverted with `git checkout --` those paths.
- If a file fails to parse, restore that file from HEAD (`git checkout HEAD -- <path>`) and prune it by hand. Do not reconstruct a string fixture from memory. You will drop markers the parser requires (`*** Begin Diff`, `*** End Diff`), and the tests will fail on `undefined` even after the file parses.
- Grep the diff for removed lines that name another package, a unit, or a bare number's meaning. Put those comments back by hand.
- If Prettier reports `CssSyntaxError: Unexpected }` in a stylesheet, the brace is the leftover, not the bug. A leading `*` selector was deleted with the comments, so a declaration such as `box-sizing` or `animation-duration` now sits outside any rule. Do not invent the missing selector. Show the parent of the purge commit:

  `git show <purge>^:path/to/file.css`

  Copy the selector lines back (`* {`, or `*,` / `*::before,` / `*::after {`). Then search that same parent for every other `*` selector (`box-sizing`, `prefers-reduced-motion`, `::before`, `::after`) and restore each one the diff dropped. One Unexpected } does not mean the file has only one hole. Re-run Prettier after the first restore; the next hole is reported only after the first parses.
- After CSS parses, format the trees the CI format check covers (`pnpm exec prettier --write` on those roots, then `--check`). A bulk comment edit also shifts wrapping in files that never had a syntax error. A keyword grep for removed `/*` lines misses a deleted `*` selector, and a clean typecheck does not catch it.

## 6. Verify and commit as comments only

1. Lint the source roots the project linter config includes. A clean exit on an ignored directory is not a typecheck. `no-empty`, `Parsing error`, and `CssSyntaxError` are the failures this pass creates. For stylesheets, `prettier --check` on the same roots CI formats is the syntax check.
2. Run the project typecheck. Treat warnings that do not mention the edited lines as pre-existing.
3. Run tests whose fixtures contain comment-like lines or diff markers, not only the files you meant to touch.
4. `git diff --stat` should be almost entirely deletions. Legitimate insertions are named restores, restored CSS selectors, and `/* ignore */` only. If a test file has insertions, you rewrote a fixture; restore it.
5. Commit as a refactor with no behavior change. Say what was deleted (narration the next line already shows) and what was kept (quirk, contract, unit, directive). Do not mix a hack removal into this commit. If the restore of a `*` selector lands after the purge was already pushed, commit that restore separately and say which selectors the purge treated as comments.
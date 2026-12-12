---
name: agent-instruction-ablation
description: Shrink agent-facing instructions by turning enforceable prose into failing checks, then keep only text that beats a smaller pack in a preregistered ablation. Use when the user asks to audit AGENTS.md, CLAUDE.md, cursor rules, or skills for context-window cost, or to delete instructions a linter or test could enforce. Do not use for authoring one skill's frontmatter, refreshing an installed skill, or a single CI failure such as generated-client drift.
tags:
  - architecture
  - agents
  - testing
metadata:
  cometline:
    origin: self-improvement
---

# Agent instruction ablation

Agent-facing text earns its place only if a check cannot express it, or a smaller pack loses a preregistered task by the margin you wrote down first. A tour, a second command table, and a hardcoded version ceiling do not.

## 1. Inventory before editing

1. Glob `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, `SOUL.md`, and rules under `.cursor`, `.claude`, and `.agents`. Skip `node_modules`, `dist`, and packaged app copies of the same file.
2. Measure bytes. Note which files agents auto-load (root `AGENTS.md` / `CLAUDE.md`, skill index) versus docs a human opens.
3. Read the CI workflow and `make check` so you do not restate a rule that already fails the build.

## 2. Classify each rule

- Already a lint, test, or codegen freshness check: delete the sentence. Point at the check only if a future editor would not find it.
- Can fail a test or lint: add that check, wire it into `make check` and the existing CI job, then delete the prose.
- Judgment the check cannot make (which surface should consume an event, whether existing users need a migration, where a secret file lives): keep one sentence, and name the check that only proves the mechanical half.
- A hardcoded ceiling (`through NNNN`, a version range): delete it everywhere. Add a repo check that fails if the ceiling string returns. Do not quote the forbidden pattern in a committed note, or the check fails on the note.

## 3. Write checks that match the real shape

- Run Go from the module directory. A repo with no root `go.work` rejects `go test` at the root.
- Parse generated headers only on `*.gen.go` and `*.sql.go`. A hand-written `doc.go` in the same package is not generated.
- A Go `const` block often types only the first spec. If `ValueSpec.Type` is nil, walk the `GenDecl` type instead of requiring a type on every line.
- A default tool registry built with empty options omits tools that need jobs, memory, MCP, or settings. Allowlist those names and keep the existing wiring tests for the configured path. Asserting every `Spec` name is on the empty registry is a false failure.
- depguard globs for "family must not import parent" must match `tools/<family>/**`, not `tools/*.go`, and must exclude `_test.go` if black-box tests already import the parent.
- A TypeScript union such as `StreamEvent` contains semicolons inside the type. Slice from the `export type` line to the next `export type`, not to the first semicolon. Match both `type?: 'a'` and `type: 'a' | 'b'`.
- A frontend "must handle this event" check has to scan every surface that already handles a subset (reducer, layout, session runtime). Requiring the chat reducer alone fails on kinds that are toasts or session lifecycle.
- Put a Node invariant script on a CI job that already checks out the repo. Do not assume a Go-only job has the script's runtime if you did not install it.

## 4. Run the ablation outside the product tree

Keep packs, rubrics, preregister, and scorecard in a temp directory, not under `scripts/` or any path `make check` and CI read.

1. Conditions: A = current candidate text, B = domain-only (module map, no check names), C = three-line minimum. The pack is the only instruction text.
2. Tasks and a point rubric in JSON. "insufficient" scores 0.
3. Replicate count (3) and the prune rule: drop the larger set unless its median beats the smaller set by at least 2 points on a 0–10 scale. Text that no replicate opens does not count as helping.
4. Spawn one isolated subagent per replicate. Tell it not to use tools when the question is whether the pack contains the answer. If it can read the repo, the ablation measures the repo, not the instructions.
5. Cap concurrent subagents. A "max concurrent" error is a queue, not a failed condition. Finish the missing replicates after a batch returns.
6. Grade with a different subagent. Strip replicate ids and condition labels before grading. Do not grade your own answers.

Do not commit the experiment. Packs and a scorecard only let a later reader reconstruct what was tested. The product and CI never read them, and a later "should these stay?" is a no. If they were already committed and not pushed, delete the directory and commit that deletion, then fold it into the product commit (section 7). Grep the repo for the experiment directory name so a doc does not still point at it.

## 5. Apply the rule you wrote down

- If median(A) is not at least 2 above median(B), delete the extra A text.
- If median(B) is not at least 2 above median(C), shrink to C.
- If a skill or doc was named as available and every transcript says it was not opened, do not link it from the root instruction file.
- Facts you notice only after grading (a file name the rubric wanted but the pack omitted) may be added afterward. Record that in the temp scorecard only. Do not treat that edit as part of the scored replicates, and do not copy the scorecard into the repo.
- Leave product persona prompts (`SOUL.md`) and human learning docs alone unless they restate a stale ceiling the new check forbids.

## 6. What belongs in the short file

Keep module ownership, the check name a solver cannot invent, and the judgment the check does not make. Delete command tables that `make help` already prints, feature tours, and "read these docs first" lists.

## 7. Land the product change as one unpushed commit

The checks and the prose deletion are one reviewable change. Split only while drafting if that makes the diff easier to read, then squash before anyone else sees the branch.

1. Confirm the commits are unpushed: `git status -sb` shows `ahead N` and the range `git log --oneline <upstream>..HEAD` is only this work. Do not reset a commit that is already on the remote.
2. `git reset --soft <upstream-tip>` keeps the final tree staged, including a later deletion of experiment files.
3. Commit once with sign-off. Title the product outcome (`test(agents): ...`), not the experiment. Body names the checks and what prose they replace.
4. `git diff --stat <upstream-tip>..HEAD` must not list the experiment directory.
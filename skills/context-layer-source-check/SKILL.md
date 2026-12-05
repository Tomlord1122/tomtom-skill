---
name: context-layer-source-check
description: Verify an agent context design against the product source before saying the layers are actually separated. Use when the user asks whether RAG, semantic memory, a wiki, and bash or file tools should coexist, whether the current app already keeps those stores apart, or asks to make memory-vs-live precedence robust. Do not use for reconstructing one forgotten fact from conflicting memories, for open-source tool-loading search, or for ingesting wiki pages.
tags:
  - research
  - codebase
  - agent
metadata:
  cometline:
    origin: self-improvement
---

# Check context layers in source

A design answer and a wiki page can both describe the intended split. Neither one proves the request builder does it. Say the design is sound only after the injector, the on-demand reader, and the tool loop are each found in the product checkout.

## 1. Separate the question

- "Which store should win?" is a design answer. Three stores can coexist when they differ in write path, trust, and when they enter the prompt.
- "Is the current design okay?" is an implementation check. Do not reuse the previous design paragraph as evidence.
- "Make precedence robust" is a prompt-policy change, not a retrieval rewrite. Do not merge buckets, auto-inject the wiki, or drop task outcomes because they can be stale.

Typical layers, once confirmed:

| Layer | What it is | When it may enter | What it is allowed to decide |
| --- | --- | --- | --- |
| Semantic memory | Small auto RAG of preferences, facts, outcomes | Before the model speaks, if a retrieval policy says so | Who the user is and how they want to be answered. Not live code |
| Compiled wiki | Page-sized conclusions plus an index | Only after the model chooses a read skill | What was already written up. Not the current tree |
| File and shell tools | The live workspace | Tool loop, result fed back | Files, tests, and current code. Highest authority for "what is there now" |

Trust order, once the prompt states it: user preferences bind unless this turn contradicts them; task outcomes and semantic memories are past records and may be stale; a file, a command result, or a later user correction wins over a memory; a wiki page is not the current code.

## 2. Read the wiki, then leave it

1. Load `query-wiki`. Read `@runtime/wiki/index.md`, then at most the concept pages for agent internals, semantic memory, and the current platform snapshot.
2. Treat those pages as the claimed shape. They go stale: step budgets, role fallback, and "what is injected" often disagree across pages.
3. Do not answer "the code already does this" from the wiki.

## 3. Find the product checkout, not a name collision

1. Do not glob the whole workspace for `*context*`. That hits unrelated clones (protocol context, trace context, retained context) and buries the app.
2. Start at the known product tree, usually `personal-project/<product>/`. If that path is missing, `list_dir` the parent and search for the module that owns the agent loop.
3. Prefer a shell `rg` scoped to that checkout if the built-in search tool fails with `fork/exec .../rg`. A failed wiki search is not evidence the feature is absent.

## 4. Confirm each boundary in code

Run these checks in order. A miss in the request-assembly file is not a miss in the product.

1. **Auto memory.** Search the agent package for `RetrieveForTurn`, `injectTurnMemories`, `DecideRetrieval`, and `memoryTokenAllowance`. Read the injector. Note whether it runs only on the first step, skips low-value turns, caps tokens, and times out. Then read `FormatPromptMemories` or the retriever pools. Preferences, task outcomes, and semantic facts are different buckets. If outcomes and facts are still injected, the layer exists but is wider than "preferences only".
2. **Wiki is not a second system prompt.** Search request assembly for `wiki/index` and `query-wiki`. Hits inside skill markdown, review prompts, or tests are not injection. Injection is a string appended in the runner before the model call. The on-demand path is a skill that reads the index and a bounded number of pages, and does not write.
3. **Shell and read tools stay in the loop.** Confirm they are tool definitions executed after the model asks, with truncated output. Do not treat a bash tool as a reader for the memory database or the wiki if those stores already have their own read path.
4. **Precedence text.** Search `DefaultSystemPrompt`, `systemPrompt`, and `FormatPromptMemories` for a context-source block and a "may be stale" line. A comment that memories can be stale is not the rule the model sees.

Useful files when the names match this layout: `internal/agent/memory_turn.go`, `internal/agent/step_loop.go`, `internal/agent/request.go`, `internal/agent/system_prompt.go`, `internal/memory/retriever.go`, `internal/memory/prompt_memories.go`, `internal/skills/builtin/query-wiki/SKILL.md`. `request.go` often only builds messages and mode text. Searching it alone for `memory` returns comments and plan-mode strings.

## 5. Answer from the checks

- Lead with whether the shape is implemented, not whether the three features exist.
- State gaps as missing policy, not missing features, when the code already has the three paths. Typical gaps: auto memory still includes outcomes and semantic facts; conflict order (live file over wiki, newer correction over older memory) is not in the request builder; the wiki skill runs only if the model loads it.
- Do not propose a rewrite when the split is already in the injector. Name the one or two rules that are still unenforced.
- If asked whether the default system prompt is too long, measure the three static blocks separately from the skill index, job index, output budget, mode block, and injected memories. The skill index grows with every installed skill. Do not delete the precedence block to shrink that index.

## 6. Put precedence in the always-on prompt

Do this only when the user asks to make the mechanism more robust, and only after step 4 shows the buckets already exist.

1. Add a short `ContextSourcePrompt` next to the other prompt builders. Keep it to the trust order: preferences bind unless this turn contradicts them; outcomes and semantic memories may be stale; a file, command result, or later correction wins; learned questions go through `query-wiki`, not the shell; current code is read from files or grep, not from a wiki page.
2. Append that block from `DefaultSystemPrompt` after persona and coding policy.
3. In `systemPrompt`, if a custom persona is set and does not already contain the block marker, append the same block once. A custom persona replaces the default, so putting the text only in `DefaultSystemPrompt` drops it on those turns. Check the marker before appending so a persona that already includes the default text is not doubled.
4. Under the task-outcome and semantic-memory headings in `FormatPromptMemories`, add one line that those records may be stale and that a file, command result, or later correction wins. Do not put that line on the preference heading. Preferences stay binding.
5. Do not change retrieval, bucket counts, or wiki injection. A section heading the tests already search for must stay, so the stale line is an extra sentence under the heading, not a renamed heading.

## 7. Lock the wording in tests

Update the existing prompt assertions, then add the two cases the assembly path can miss:

- `DefaultSystemPrompt` contains the context-source marker, "may be stale", `query-wiki`, and "later correction".
- A runner whose `SystemPrompt` is a custom persona still gets the block, and calling `systemPrompt` again on that already-augmented string does not duplicate the marker.
- The formatter test counts "may be stale" twice, once for outcomes and once for semantic memories, so a preference warning fails the test.
- The runner test that already asserts injected outcomes also asserts the precedence marker is in the system prompt the provider captured.

Run both packages from the module directory in one invocation. A shell starts at the workspace root; `go test` there reports `cannot find main module` even when a parent `.git` exists. `cd` does not carry to the next call.

```bash
cd <module-dir> && go test ./internal/agent/ ./internal/memory/ -count=1 -timeout 180s
```

## Pitfalls

- A workspace-wide context search is the wrong subsystem. The feature lives next to turn setup and the memory service, not in every file named context.
- Wiki confidence is not source. If two wiki pages disagree, the checkout wins.
- Skill text that mentions the wiki index is documentation for a tool the model may call. It is not proof the index is pasted every turn.
- "Has RAG, bash, and a wiki" is not a design. The design is which of those may occupy context before the model chooses.
- "Staled" is not the word. The adjective is stale; the prompt line is "may be stale".
- A marker check that only runs when `SystemPrompt` is empty misses every custom persona. Append-if-absent is the path that stays on for skipped retrieval too.
- Counting the stale sentence across the whole formatted prompt must exclude preferences. A warning on the preference bucket would make the model treat a binding preference as optional.
- Repeating `@runtime` or grep advice in the new block is overlap, not a reason to fold coding policy into the precedence block. Keep path rules in the coding policy so mount docs stay next to the path enforcer.
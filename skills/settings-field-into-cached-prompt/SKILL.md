---
name: settings-field-into-cached-prompt
description: >-
  Thread a new optional settings field through every config layer into a cached agent prompt. Use when the user wants the agent to see a server, connector, or catalog description without an extra lookup, and the value must survive settings JSON, the UI form, and a fingerprint that skips unchanged reminders. Do not use for OpenAPI generated-client drift, or for a prompt string that is rebuilt every turn with no cache.
metadata:
  cometline:
    origin: self-improvement
---

# Settings field into a cached prompt

A field the UI can edit is useless to the agent until it is copied at every boundary and included in the cache key. Missing one copy silently drops it. Missing the hash leaves a stale reminder after the user edits it.

## 1. Map the chain before editing

Grep the existing sibling field (name, id, allow-list) across Go and the frontend. Expect four Go hops plus the UI:

1. Settings JSON struct (`json` tags). Use `omitempty` on an optional string so old files stay valid.
2. Adapter that copies JSON into the config struct. `strings.TrimSpace` the new field in the same place the sibling is trimmed.
3. Config struct (`mapstructure` and `json` tags) and the function that converts config into the runtime struct. Copy the trimmed value there too.
4. Runtime struct the manager already holds. Do not invent a second lookup if that struct is already on the connected entry.

Then the catalog or prompt builder, and the frontend: TypeScript interface, normalize function, zod schema, and the editor input.

A spread of the whole server object preserves a new field on save. An explicit field list does not. Read the save path; do not assume either.

## 2. Put the value on the object the prompt already walks

If the reminder groups catalog rows by server id, add the description on each catalog entry when the catalog is built (`entry.cfg.Description`), not by re-reading settings inside the formatter.

Format one line: `id (N tools): description`. If the description is empty, keep the old line with no colon. Collapse whitespace to one line and cap length (about 160 runes) so a pasted paragraph cannot blow the prompt.

## 3. Include the new text in the unchanged-skip hash

A fingerprint of tool names and counts will not notice a description edit. Hash description plus sorted tool names together. Only then does an edit resend the reminder while an unchanged catalog still skips.

## 4. Clear the fingerprint only when compaction actually changes history

A compact check runs every step and can return nil error when nothing folded. Do not clear the catalog fingerprint on that success path. Clear it and rebuild the prompt only inside `if compactionChanged(before, sess)`. Otherwise the reminder treats an empty previous fingerprint as never sent and an unchanged catalog goes out again every step.

The overflow path that already gates on a real compaction is the pattern to copy. A no-op check must leave the previous fingerprint in place.

## 5. Verify with the packages that own the chain

From the module directory (not a workspace root that has no `go.mod`):

```bash
go test ./internal/tools/mcp/ ./internal/config/ ./internal/mcp/ ./internal/agent/ -count=1
```

Add a reminder test that sets the description on the catalog entries the formatter actually reads, and asserts the `id (N tools): description` substring. An empty description must still match the old line. Also assert that a no-op compact keeps the fingerprint.

## Pitfalls

- Wiring the JSON tag and the UI, then forgetting the runtime copy, stores the field and never shows it. Grep every sibling assignment and add the new field beside each one.
- Hashing only tool names leaves the cached reminder stale after the user edits the description. The new text has to be inside the fingerprint.
- Clearing the fingerprint on every successful `MaybeCompact` resends an unchanged catalog. Gate the clear on `compactionChanged`.
- Do not treat this as an OpenAPI client regen. A settings JSON field that never appears in `openapi.yaml` is not generated-client drift.
- Do not require the description. Empty must keep the previous prompt line so existing servers do not change behavior.
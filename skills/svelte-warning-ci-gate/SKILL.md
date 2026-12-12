---
name: svelte-warning-ci-gate
description: >-
  Make Svelte compiler and unused-CSS warnings fail CI, then clear the warnings that were already passing. Use when the user says CSS warnings, svelte-check warnings, or frontend test warnings do not fail CI, or when a green frontend job still prints "0 errors and N warnings". Also use when the user rejects svelte-ignore as a workaround and wants the markup fixed, when a svelte-ignore that silences svelte-check is reported unused by eslint, or the reverse. Do not use for Prettier drift, OpenAPI generated-client drift, a CSS specificity bug, or opening the integration-branch PR.
metadata:
  cometline:
    origin: self-improvement
---

# Svelte warning CI gate

`svelte-check` exits 0 when it finds warnings and no errors. The default is not `--fail-on-warnings`. A green "Type check" or "Test" step is not proof the frontend is warning-clean. `vite-plugin-svelte` reprints the same compiler warnings during Vitest and the production build; those lines do not fail the test or build step either.

Fail the check the CI job already runs, then clear every warning that check reports. Do not add a second CI step that only greps the log. Do not leave `svelte-ignore` in place when the user asked for a real fix: an ignore suppresses the code, it does not make the element accessible.

## Steps

1. Read the frontend job log, not the workflow YAML alone. The check script can already be `svelte-check` and still exit 0.

   ```bash
   gh run view --job <frontend-job-id> --log
   ```

   The summary line is `svelte-check found 0 errors and N warnings`. If `N` is not 0, that is the gate that is missing.

2. Reproduce locally with machine output so each warning is one file, line, and code:

   ```bash
   pnpm --dir <frontend-package> exec svelte-check --tsconfig ./tsconfig.json --output machine
   pnpm --dir <frontend-package> exec svelte-check --help
   ```

   `--fail-on-warnings` exists and defaults to false. Confirm the flag name from `--help` before editing the script. Do not invent a config key.

3. Add that flag to the package script CI already runs (`check`, or whatever the workflow step calls). Do not add a parallel script CI will not call.

   ```json
   "check": "svelte-kit sync && svelte-check --tsconfig ./tsconfig.json --fail-on-warnings && tsc --noEmit -p tsconfig.electron.json"
   ```

   Local `make check` and the CI "Type check" step then fail on the same warnings.

4. Clear warnings by kind. Re-run the failing check after each kind, not after every guess.

   - Unused CSS (`css_unused_selector`): delete the selector. A class that appears only in the style block is dead. Do not add a dummy element to keep the rule.
   - Vendor-prefix CSS (`line-clamp` and similar): add the standard property next to the prefixed one, including the `unset` override.
   - `state_referenced_locally`: do not initialize `$state` from a `$derived` or a prop the compiler says is captured once. Read the prop directly in the initializer, or assign it in `$effect.pre` when later updates must flow in.
   - A11y on a static element with a pointer or keyboard handler: probe the installed compiler for which roles it treats as interactive, then match the handler. Do not guess from ARIA docs, and do not grep `node_modules/svelte` for the warning code. The compiler bundle does not contain that string.

5. Probe roles with the installed compiler before editing markup. A one-line sample is enough:

   ```bash
   cd <frontend-package> && node --input-type=module -e '
   import { compile } from "svelte/compiler";
   const roles = ["button","toolbar","textbox","slider","separator","application","group","region","document","presentation"];
   for (const role of roles) {
     const src = `<div role="${role}" tabindex="0" onmousedown={() => {}}></div>`;
     const { warnings } = compile(src, { filename: "X.svelte", generate: "client" });
     console.log(role, warnings.map(w => w.code).join(",") || "none");
   }
   '
   ```

   Read the handler before choosing a role. A selection `mouseup` is not a new button. A pane-focus `mousedown` is not a landmark becoming a button. A resize handle is not a static separator if the compiler still calls that role non-interactive.

   Roles that compiled with no `a11y_no_static_element_interactions` and no `a11y_no_noninteractive_element_interactions` on a `div` with a mouse handler, in the compiler this probe was written against: `button`, `toolbar`, `textbox`, `slider`. `presentation` was silent because it dropped the handler, not because it is interactive. `group`, `region`, `application`, `separator`, and `document` still warned. Re-run the probe when the Svelte version changes; do not treat this list as permanent.

   Apply the role that matches the behavior, on an element the compiler allows to be interactive:

   - Read-only selectable text (preview, source, diff): `role="textbox"` with `aria-readonly="true"`, `aria-multiline="true"`, `aria-label`, and `tabindex="0"`.
   - A control strip or a click that only claims pane focus: `role="toolbar"` with `tabindex="0"` and `aria-label`, on a `div`. Do not put that role on `<main>`.
   - A real widget that already has keyboard value changes (resize handle, chart that steps an index): `role="slider"` plus `aria-valuemin`, `aria-valuemax`, and `aria-valuenow`. Bind the now value to the live index when one exists. A hardcoded now is only acceptable when the control has no discrete index and the other two bounds are real.
   - Do not use `role="button"` on a landmark or a large content pane. `<main>` cannot take an interactive role (`a11y_no_noninteractive_element_to_interactive_role`). A content pane that becomes a button steals focus from the controls inside it. Move the handler to a wrapping `div` and leave `<main>` as the landmark.
   - `role="application"` does not make a `div` interactive. Adding `aria-roledescription` does not either. If the probe still reports `a11y_no_noninteractive_tabindex` and `a11y_no_noninteractive_element_interactions`, change the role; do not add another ignore.

6. Delete the ignore and the eslint exception that existed only to hide it. After the markup matches a role the probe accepts, remove every `svelte-ignore` for that element and remove the file-scoped `svelte/no-unused-svelte-ignore: off` block. An empty line left where that block was is still a diff; delete it before commit.

7. Prove both tools are quiet before committing. A svelte-check pass is not an eslint pass.

   ```bash
   pnpm --dir <frontend-package> exec svelte-check --tsconfig ./tsconfig.json --fail-on-warnings --output machine
   pnpm --dir <frontend-package> exec eslint <touched-svelte-files>
   pnpm --dir <frontend-package> exec prettier --check <touched-paths>
   pnpm --dir <frontend-package> exec vitest run
   ```

   Judge the suite from `Test Files` / `Tests` passed and the absence of `vite-plugin-svelte` warning lines, not from a truncated preview. Paths for Prettier are relative to the package that owns the config. `svelte-check` machine output is the proof, not a role that "should" be interactive.

8. After the PR run, confirm the frontend job log says `svelte-check found 0 errors and 0 warnings`. A green job whose log still has warnings means the flag never reached the command CI runs.

## Pitfalls

- Do not treat a green frontend job as warning-clean. Open the job log and read the svelte-check summary. Vitest and Vite build reprint compiler warnings and still exit 0.
- Do not add `--fail-on-warnings` until you can clear the current warnings in the same change. Shipping the flag alone turns the next PR red with no fix.
- A `svelte-ignore` comment suppresses one code, the first code on that comment. `<!-- svelte-ignore a11y_foo a11y_bar -->` does not silence both. Use one comment per code, immediately above the element, only when the user has accepted an ignore. If they asked why the ignore is there instead of a fix, delete it.
- svelte-check and eslint-plugin-svelte do not emit the same code for one mouse handler. The compiler often says `a11y_no_static_element_interactions` ("must have an ARIA role"). ESLint says `a11y_no_noninteractive_element_interactions` and then `svelte/no-unused-svelte-ignore` for the compiler's code. Ignoring the compiler code fails eslint. Ignoring the eslint code leaves the compiler warning, so `--fail-on-warnings` still fails. Do not flip the comment until both commands have been run. The durable fix is a role the probe accepts, not a comment that satisfies one tool.
- Do not turn `svelte/no-unused-svelte-ignore` off to keep a mismatched ignore. That disable exists only because the two tools disagree. Once the markup no longer needs an ignore, the disable is dead and hides later unused ignores. Scope it to the files that still have a justified ignore, never to every `.svelte` file.
- Do not invent `region`, `group`, `separator`, `application`, or `document` to silence a handler. The probe reports those as non-interactive. `toolbar` on a `div` can pass, but `toolbar` on `<main>` does not, and it is the wrong landmark. A `button` role on a chat pane or content surface passes the compiler and still steals focus; move the handler instead.
- A slider role needs the required aria value props or the next warning is `a11y_role_has_required_aria_props`. An interactive role without `tabindex` warns `a11y_interactive_supports_focus`. Fix those props in the same edit as the role.
- Grep for the warning code under `node_modules/svelte` returns nothing. The codes are emitted by the compiler API. Probe with `compile()`, do not search the bundle.
- A truncated `gh run watch` preview is not the job result. Query `gh run view <run-id> --json conclusion,status` and, for this class, the frontend job log's svelte-check summary.
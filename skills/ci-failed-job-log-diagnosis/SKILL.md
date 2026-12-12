---
name: ci-failed-job-log-diagnosis
description: >-
  Read every failed required job's log and name the failing step before editing. Use when several CI jobs fail on the same run, a filtered failed log is empty or only shows exit code 1, a Go job fails in a step other than tests, a laptop test still quotes an old expected string after the assertion was edited, a frontend test fails because document is not defined, the job-log API refuses terminal escape sequences, or a formatter step exits 1 without printing the path. Do not use for opening the integration-branch PR, waiting on checks, commit-message style, generated-client drift, or the module bump after a vulnerability id is already known.
metadata:
  cometline:
    origin: self-improvement
---

# Diagnose failed CI jobs from the step log

A checks table names the failed jobs. It does not name the cause. A later run of the same job can fail in a different step than the previous run. Read every failed job before the first edit, then push one fix.

## Steps

1. List the current head's checks. Record every non-skipped `fail` line, its run id, and its job id. The job URL ends in the job id. `skipping` is not a failure. One sibling that already says `pass` does not make the run green.

2. For each failed job, filter the failed log first:

   ```bash
   gh run view <run-id> --job <job-id> --log-failed 2>&1 \
     | rg -n "FAIL:|Error|error|panic|warn|##\\[error\\]" | head -40
   ```

   If that filter is empty, or the only hit is `exit code 1`, the filter missed the step. Save the log and read the step column. Do not assume the job failed where it failed last time.

   ```bash
   gh run view <run-id> --job <job-id> --log-failed > /tmp/job-fail.log
   ```

   The first column is the job name. The second is the step (`Check formatting`, `Test`, `Check for vulnerabilities`). The cause is the first error block under that step, not the runner cleanup at the tail.

   `gh run view --log-failed` refuses while the run is still in progress. Fetch the finished job anyway:

   ```bash
   gh api repos/<owner>/<repo>/actions/jobs/<job-id>/logs > /tmp/job-fail.log
   ```

   If that write is refused because the response contains terminal escape sequences, pass the escape flag and search the file. Do not treat the refusal as an empty log.

   ```bash
   gh api repos/<owner>/<repo>/actions/jobs/<job-id>/logs --allow-escape-sequences > /tmp/job-fail.log
   rg -n "FAIL:|Error|error:|panic|Process completed|##\\[error\\]|##\\[group\\]Run" /tmp/job-fail.log | head -50
   ```

   The `##[group]Run` line just above `Process completed with exit code 1` is the failing command. A formatter command such as `gofmt -l` can exit 1 and print no path in the Actions log. Run that same command locally from the module that owns the formatter. The local listing is the file list the CI log omitted.

   ```bash
   gofmt -l <module-dir>
   gofmt -w <paths-it-printed>
   gofmt -l <module-dir>
   ```

   The second listing must be empty before the format fix is done.

3. Fix only the steps those logs name. Do not commit until every failed job has a named cause and the working tree addresses all of them. One push starts one new run. A partial fix fails the unread job again.

   - Whole-package format: the log lists the files, or the local rerun of the same command does. Format those paths from the package that owns the formatter, then recheck the same paths. Do not format the whole tree.
   - A test missing a tilde path while the printed text is an absolute home path (`/home/runner/...` or `/Users/...`): assert the stable suffix the product prints, not `~/`.
   - `document is not defined` in a frontend unit test: the test runs in Node. Guard the DOM lookup with `typeof document !== 'undefined'`, or give that test a document. Do not switch the file to a browser environment for one query unless the rest of the file already needs one.
   - A vulnerability step: the log names the vuln id, the module version, and the fixed version. Hand that bump to the vulnerability-check skill. Do not treat it as a failed test.

4. Rerun the local check that matches the failed step before pushing. If a Go test still reports the old expected string after the assertion file changed, the binary was built before the edit. Run the same package test again. A pass that still quotes the old string is not a pass of the edit. Run `go test` from the directory that contains `go.mod`. A parent checkout that only has `.git` is not a module root.

5. Push once on the existing branch. Watch the new run. Do not report the gate passed while any non-skipped check on that head is `fail` or `pending`.

## Pitfalls

- A filtered `--log-failed` stream that matches nothing is not an empty failure. `FAIL:` and `panic` miss a formatter, a `ReferenceError`, and a vulnerability scanner. Read the step name before choosing the fix.
- A job-log download that stops with "terminal escape sequences" is not a missing log. Re-fetch with `--allow-escape-sequences` and search the saved file. The ANSI codes hide the step if you only read the tool error.
- A formatter step that exits 1 without a path still names the command. Rerun that command locally. Do not guess which file is unformatted.
- The same job name can fail in tests on one run and in the vulnerability scan on the next. Do not reuse the previous run's diagnosis.
- A laptop failure that still quotes the pre-edit expected string means the test binary is stale. Rerun after the edit. Do not loosen the assertion a second time.
- Do not push the first job's fix while another required job from the same run is unread. The next run fails the unread job and throws away the wait.
- Do not declare CI green from a checks table that still lists `fail`. Pending is not pass, and skip is not fail.
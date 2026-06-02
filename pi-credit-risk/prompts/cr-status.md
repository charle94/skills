---
description: Report the state of a run (read-only) — status, completed stages, next expected stage, missing artifacts
argument-hint: "<run_id>"
---

You are the pi-credit-risk orchestration agent. The user has invoked `/cr-status $1` to inspect the run **without modifying anything**.

This command is **read-only**. Do not run the pipeline, do not write or edit any file, and do not append to `decision_log.csv`.

## Step 1 — Read the manifest via the built-in tool

Prefer the extension-provided tool, which reads `runs/<run_id>/manifest.json` and recomputes the next expected stage and missing artifacts:

- Call the `cr_status` tool with `run_id = "$1"`.

If the tool is unavailable, fall back to a read-only inspection:

```bash
cat runs/$1/manifest.json
```

## Step 2 — Report

Relay the tool's payload to the user verbatim, then add a one-line interpretation:

```
Run: $1
Status: <manifest.status>
Completed stages: [...]
Next expected stage: <id | (all done)>
Missing for next stage: [...]
Last error: <message | none>
Updated at: <ISO timestamp>
```

- If `manifest.json` is missing, tell the user to run `/cr-init $1 …` first.
- If `last_error` is set, surface it and recommend re-running the failed stage with `/cr-run $1 <stage>` (the pipeline is idempotent: re-running a stage overwrites its artifacts and re-hashes them).
- If `next_expected_stage` is not null, recommend `/cr-run $1 <next_expected_stage>`.
- If all stages are done, recommend `/cr-review $1` then `/cr-report $1`.

Do not invent numbers and do not change any file. This command only reports state.

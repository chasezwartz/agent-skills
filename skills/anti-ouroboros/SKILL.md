---
name: anti-ouroboros
description: Use when a coding agent keeps retrying, re-auditing, handing work back and forth, rerunning broad test suites after small edits, or building safeguards for its own safeguards. Also use when deciding which checks remain necessary before closing a task.
license: MIT
---

# Anti-Ouroboros

Stop a loop when it stops producing information. Keep every required acceptance check.

## Recover the task

Identify the requested result, the latest scope, the evidence already available and the specific condition for finishing. Honour explicit stops and deferrals immediately. A later stop on one item leaves unrelated authorised work available.

Before editing, inspect the affected path far enough to group related symptoms by cause. Distinguish product failures, stale tests, environment problems and mistakes in reports. When a test disagrees with observed behaviour, establish the current requirement and its consumer before changing either side.

## Choose the next action

Before another attempt, answer **what changed, or what new fact could this attempt establish?** If neither has an answer, stop repeating that action.

| Situation | Next action |
| --- | --- |
| Several failures trace to one cause | Fix that cause in its existing owner. Run the direct reproducer, then the affected integration checks. |
| A check fails intermittently | Test a specific source of variation. Preserve the failing observation. A lucky pass cannot establish a fix. |
| Only the report changed | Correct the report. Reuse results if the tested inputs, criteria and link to the tested version remain intact. |
| A temporary probe keeps breaking | Simplify or remove the probe. Preserve the underlying requirement and use a direct observation where possible. |
| A required check is missing | Run it within scope or name the exact blocker. Keep the claim open. |
| The user deferred the investigation | End it now. Skip the final diagnostic snapshot. |

## Close the work

Keep related fixes with the current owner while useful context remains. Reassess a conflict between components before layering on more patches. Preserve required independent review and any checks justified by the risk.

Run final checks against a stable version. If inputs change, identify which results are affected. Expand coverage when a specific risk crosses a boundary or the project requires it. Never weaken a test, permission boundary or safety check to finish faster.

State what passed, what remains unverified and whether further action is justified. When the agreed outcome is demonstrated, stop.

## Example

A CSV importer fails on three files. All three contain a quoted newline. Reproduce the parsing error, fix the shared reader and check all three files plus an ordinary row. Run the required import integration test on the final code. If only a filename in the summary was mistyped, correct it and retain the results. If the wrong file was actually tested, rerun the affected case.

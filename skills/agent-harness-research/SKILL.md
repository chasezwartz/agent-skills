---
name: agent-harness-research
description: Use when a coding agent loses context, selects the wrong tool, retrieves stale results, fails in one client, or needs a fair comparison of workflow, prompt, model or tool changes. Also use when a fallback works but the required integration remains uncertain.
license: MIT
---

# Agent Harness Research

The harness is the environment around the model, including its instructions, context, tools, permissions and evaluation. Investigate it when a real failure or measurable cost interferes with the task. Leave a healthy workflow alone.

## Locate the first failure

Recover one concrete action, its expected result and the result observed. Compare with a known success if available. Keep the working session and retrieve only the relevant instruction, trace or configuration. Keep sensitive data private.

For a tool problem, check the first uncertain step.

| Claim | Evidence to look for |
| --- | --- |
| Installed | The relevant executable or package exists in the intended environment. |
| Configured | The active client points to the intended version, profile and working directory. |
| Discoverable | That client lists the capability in the current session. |
| Invoked | A real request reached the intended tool. |
| Useful | The result satisfies the original task against a known answer or external observation. |

A fallback can unblock the work. Record separately whether the requested route works. Check stale instructions, missing context, routing, environment and the evaluator before attributing a failure to the model.

## Test one explanation

Choose a cheap comparison that would distinguish plausible causes. Capture the baseline and change only what the task authorises. Prefer a correction at the source. Never expand permissions, replace the user's instructions or weaken an evaluator to obtain a pass.

Replay the same action with the same inputs, success criteria and permission mode. Inspect the result. For a persistent change, check discovery and use in a fresh process while preserving the original session. Include an unaffected case when a shared setting could alter other work.

Keep a demonstrated improvement. Otherwise undo only your own changes after checking for intervening edits. If access or evidence is missing, name the gap and continue unaffected work.

## Limit the conclusion

One repaired case supports that case. For a broader performance claim, compare representative tasks with fixed scoring and held-out examples. Count failures, retries, elapsed time, human interventions and delegated work. Disclose changed conditions. If the evaluator was wrong, correct it transparently and rescore both sides.

Record a recurring fix once where maintainers will find it. Remove temporary probes and return to the original task.

## Example

After a checkout moves, exact text search finds a new function but the index still returns the previous path. Check which root the active client uses. If the mapping is stale and edits are authorised, correct that one mapping. Query the index in a fresh process for the new function and an unchanged neighbour. Verify both paths and contents against the current files.

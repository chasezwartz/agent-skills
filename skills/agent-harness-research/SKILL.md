---
name: agent-harness-research
description: Use when an agent loses context, selects the wrong tool, retrieves stale results, fails in one client, or succeeds only through a fallback. Also use when evaluating changes to instructions, models, permissions, retrieval, delegation or coding workflows.
license: MIT
---

# Agent Harness Research

The harness is the environment around a model, including its instructions, context, tools, permissions and evaluation. Investigate when a real failure, measured cost or explicit research question warrants it. Leave a healthy workflow alone. This skill grants no permission to install software, change shared settings, launch background work or alter safeguards.

## 1. Define the outcome and baseline

Recover the current task, project instructions, source of truth, permission mode and stopping condition. Define what an outside observer would see if the task succeeded. Distinguish fixing one broken workflow from making a general claim about speed, cost or reliability.

Keep the useful working session. Retrieve the smallest relevant evidence from existing logs, configurations and project history. Redact secrets and personal data. Record the action, expected and actual results, relevant arguments, working directory, return code and observable side effect where available. Keep raw diagnostic detail available privately. Link to it instead of copying long traces into every prompt.

Use exact search or deterministic processing for counts, coverage and exhaustive checks. Semantic retrieval can locate a candidate. Confirm it against the current source. Distinguish the agent's report, a tool response and an independently observed result.

## 2. Find the first divergence

Compare a failure with a known success. Test the first uncertain step in the client and environment that matter.

| State | Useful evidence |
| --- | --- |
| Installed | The executable, package or skill exists in the intended environment. |
| Configured | The effective client profile uses the right location, version and working directory. |
| Discoverable | The running client lists the expected capability. |
| Invoked | A real request reaches the intended implementation with the expected inputs. |
| Useful | The result agrees with a known answer or the intended external change actually occurred. |

A working fallback may unblock the task. State which route succeeded and which required route remains open. Reading a fixture cannot establish editing, restart recovery or denial of a prohibited action. A prompt asking an agent to behave safely cannot certify a sandbox. Test permission claims only with authorised, harmless fixtures under the native boundary being claimed.

Check competing causes before blaming the model. Compare task ambiguity, conflicting instructions, stale retrieval, lost context after compaction, tool selection and arguments, active configuration, runtime differences, provider interruptions and scoring errors. Select the cheapest observation that separates them. After an interrupted write, inspect the destination before retrying.

## 3. Change the responsible part

- Preserve the prior value and rollback route. Prefer deleting a conflicting instruction, correcting an existing mapping or using a supported native facility. Inspect previous failed attempts before repeating them.
- Make the smallest authorised change that can test the explanation. If local tuning cannot meet the objective, test a substantially different approach early. Preserve other sessions' edits. Leave optional problems outside the task alone.
- Use deterministic tools for mechanical work. Consider a model or session change only when the likely benefit justifies reconstructing context. Keep one writer for shared state. Delegate only separable work or genuinely distinct evidence, and count the cost.
- Keep the candidate away from scoring rules and withheld answers. Never loosen permissions, change the target or introduce new hooks to make a failing result appear successful.

## 4. Replay the native workflow

Run the same action on the same starting state, with the original inputs, scope, permission mode and acceptance criteria. Inspect the result through its consumer. For a persistent change, check discovery and useful execution in a fresh process without interrupting the original session. Include an unaffected case where behaviour is shared. Test continuation after a restart if continuity is part of the claim.

Keep a demonstrated fix. Otherwise undo only your own change after checking for intervening edits. If another writer changed the same setting, preserve their work and report the conflict. One repaired case supports that repair.

## 5. Evaluate broader claims only when needed

For a comparative claim, define success, failure, timeouts, budget and treatment of infrastructure errors before running trials.

1. Select representative tasks, including known failures, unaffected cases and realistic recovery. Separate examples used for diagnosis, candidate selection and final held-out evaluation. A case used for tuning is no longer unseen. If answers were accessible, disclose the limitation.
2. Compare the same task snapshots. Hold model, provider, effort, context, tools, permissions and resource budget constant except for the factor being studied. Separate cold and warm runs. Disclose unavoidable differences and avoid claiming a cause they could explain.
3. Score verified completion and boundary violations first. Keep the denominator intact, including failed attempts. Count elapsed time, retries, human intervention, tool costs and delegated work. Distinguish assisted completion from autonomous success. Repeat noisy comparisons enough to expose variation. Report regressions and uncertainty.
4. If the evaluator is wrong, establish the real requirement independently, document the correction and rescore both sides consistently. Keep the original result visible. Never drop inconvenient cases to rescue a candidate.

## 6. Return to the task

Report the symptom, first verified cause, change, observed result and remaining limit. Keep a recurring lesson once in its existing owner with the conditions where it applies. Retire your temporary probes. Another attempt needs new evidence or a changed condition. Stop at the agreed outcome.

## Example

A checkout moved. Plain text search finds a new function but an enabled index returns the old path. Compare the active root and a direct index query. If the mapping is stale and a local edit is authorised, correct it once. In a fresh process, query both the new function and an unchanged neighbour. Compare paths and contents against the current files. If the mapping was already correct, inspect which index the client selected and when it refreshed. Leave the model and unrelated launchers alone.

---
name: anti-ouroboros
description: Use when a coding agent keeps retrying, re-auditing, handing work back and forth, building safeguards for its own safeguards, or rerunning broad suites after small edits. Also use when planning a multi-defect repair or deciding what still needs proof before sign-off.
license: MIT
---

# Anti-Ouroboros

Finish the work without letting verification become a second project. Keep the tests, safeguards and independent review the outcome requires. Stop repeating actions that cannot change the decision.

## 1. Recover the actual job

Identify the requested result, authorised scope, accepted baseline, current owner, known failures and evidence needed to finish. Separate observations from reports and assumptions. Reuse earlier results when their inputs, scope and link to the tested version remain valid.

Honour an explicit stop or deferral immediately. Do not take a final diagnostic snapshot, relabel the work or ask another agent to continue it. Preserve the known result. Only perform separately authorised cleanup and unaffected work. Reopen deferred work when the relevant condition changes and authority exists.

## 2. Diagnose the affected path before patching

For a single defect, a direct reproducer may suffice. For interacting faults, hold the relevant baseline stable and complete the reasonably discoverable investigation inside the affected boundary. Follow the real consumer, including failure, restart or concurrent paths where relevant. Avoid a whole-repository audit.

Group findings in existing notes. For each material issue, capture the symptom, decisive evidence, violated rule or invariant, affected callers, interactions, severity and smallest safe fix boundary. Mark uncertain causes as hypotheses.

| Finding | What to establish |
| --- | --- |
| Product or runtime defect | Which observable outcome is wrong, on what inputs? |
| Lifecycle or concurrency defect | Which interleaving, cancellation, retry or restart breaks the invariant? |
| Test or environment problem | Which current requirement and consumer does the assertion represent? Can the intended test actually run? |
| Evidence or bookkeeping error | Can the result still be tied to the exact version, inputs and criteria? |
| Deferred work or expected behaviour | What is outside scope, or already correct? |

A shared error message is a clue. Confirm a shared cause before grouping fixes. A broken fixture can coexist with a real regression. Resolve each on its own evidence. Never add production compatibility solely to satisfy an obsolete test.

## 3. Correct the cause once

Keep one responsible owner and the useful working session. Fix the shared invariant in dependency order, preserving unrelated work. Specify which behaviour must remain true, which previous results the change invalidates and which regression cases should remain.

**Stop patching when the design is the obstacle.** Competing sources of truth, accumulating compensating state or the same failure under different interleavings warrant reassessment. Identify the conflicting responsibilities and the smallest boundary that could resolve them. If a fix requires unauthorised migration or changed product semantics, pause that part and state the decision needed. No retry quota applies.

## 4. Select proof by what changed

| Change or unresolved risk | Next useful evidence |
| --- | --- |
| One local correction | Replay the smallest failing case. Verify a nearby unaffected case when useful. |
| Several corrections in one component | Exercise affected paths together, then run the focused regression set on the final revision. |
| A component boundary could fail | Name the interaction and test it through the real consumer. |
| Installation, permissions, durability, signing, recovery or a mandatory suite | Preserve the required check in the relevant environment. Source tests alone cannot settle it. |
| A typo in the report only | Correct the record and reuse unchanged evidence. If version identity is uncertain, recover it or repeat only what cannot be tied to the right inputs. |

Keep authoritative test inputs stable during the run. If they change, identify exactly what needs repeating. Never cite a passing run for untested bytes. Prepare required reports and checksums once correctness is established.

## 5. Break the loop without dropping obligations

Before another attempt, name what changed or what new information the action could produce. If neither exists, end that repetition. A mandatory check that cannot run stays open.

- **Intermittent failure.** Preserve the failing observation. Vary one suspected cause or use a controlled schedule. A lucky pass cannot establish a fix.
- **Faulty probe.** Simplify or retire the probe and recover the original observable. Keep real safety and recovery boundaries intact. Avoid a supervisor for the supervisor.
- **Review finding.** Preserve required independence. Have the authorised owner reproduce a bounded issue, correct it and repeat affected checks. Continue the remaining review. Restart a wider review only when its assumptions changed or the project requires it.
- **Diminishing returns.** Weigh the decision still at stake against time, compute and risk. Defer optional work that no longer earns its cost. Escalate a required gap instead of silently waiving it.

Report what passed, what remains unverified and the smallest justified next action. Remove only disposable resources you own. A denied cleanup stays recorded once unless it causes a real problem. When the agreed outcome is proven, stop.

## Example

Three CSV uploads fail on quoted newlines. Confirm the shared reader is responsible, correct it once, replay all three inputs and check an ordinary row. One upload still fails after a process restart. Inspect the resume offset and replay that case before another parser change. Run the required final import suite on stable code. If only a filename in the summary was mistyped, correct it. If the wrong file was actually tested, rerun the affected case.

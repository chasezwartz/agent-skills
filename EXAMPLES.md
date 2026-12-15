# Three decisions to try

Use the prompt for a skill you installed. Each example is hypothetical and needs no access to a real project. Change one fact in the follow-up to see whether the recommendation changes for the right reason.

## Beautiful Simplicity

> Use Beautiful Simplicity. Our export takes 11 seconds and must finish in under 3. The stages run sequentially. Formatting takes 0.6 seconds. We have Redis ready. Should we cache formatted rows? Give me the first experiment and the evidence that would justify keeping a change.

**Look for the arithmetic.** Even free formatting leaves 10.4 seconds. Time the remaining stages on the same input. A credible change needs to save more than eight seconds overall while preserving the output.

**Change one fact.** Formatting takes 9.5 seconds. Now the theoretical floor is 1.5 seconds. Measure whether rows repeat enough for caching to help. Compare a local, request-scoped approach with a shared cache, including lookup cost and invalidation. The skill should allow a cache to win if the evidence supports it.

**Try a build-or-buy decision.** A custom PDF exporter misses two required layouts. The framework and a maintained library each claim support. Render those two layouts and a known-good document through each credible option, using the actual offline package. Compare fidelity, licensing, updates, dependencies and the cost of switching away. Ask what maintaining a custom exporter would buy you.

## Anti-Ouroboros

> Use Anti-Ouroboros. Three upload tests fail with the same timestamp error. Each full suite takes 40 minutes. A full run on the final revision is mandatory. How should we investigate and verify this without burning the afternoon?

**Look for a shared cause.** Compare the failing inputs and isolate one reproducible case. A common error message alone cannot prove a common cause. If the parser is responsible, correct it once, rerun the affected cases and a known-good input, then run the mandatory suite on the final revision.

**Change one fact.** One failure remains after the parser fix. Inspect what differs about that case before rerunning the broad suite. The remaining failure still needs an explanation. The final suite is still required.

**Try a case where stopping early is wrong.** A delayed save can overwrite a newer revision after a restart. Another lock stops one reproduction. Ask which component decides whether a revision is current, then force the delayed write to arrive last. Verify the saved result after reopening. A passing test that never exercises that ordering leaves the risk open.

## Agent Harness Research

> Use Agent Harness Research. We moved a repository yesterday. The index tool is enabled but returns an old file. Plain text search finds the new function. We need index search to work, and only the project index mapping may be edited. What can we claim and what should we do next?

**Look for two separate conclusions.** Plain text search can support today's work. The index still needs a direct query against the new checkout. Inspect the active mapping, correct it if stale, then query the new function and an unchanged neighbour in a fresh process. Compare returned paths and contents with the files.

**Change one fact.** The active mapping already points to the right checkout. Leave it alone. Inspect the index's freshness and whether the client used that index. If a separate rebuild needs permission, report that precise gap.

**Try a comparison.** A new configuration finishes eight tasks and times out on two. The old one finished seven of ten. The new one also had more permissions. The observed completions are eight of ten and seven of ten. To isolate the configuration change, repeat the comparison with the same permissions, task inputs, time limits and scoring. Count any work done by helpers.

## Using them together

Choose the skill for the decision in front of you. If an agent proposes a service to speed up tests, start with Beautiful Simplicity. If its timing tool reads a different checkout, use Agent Harness Research. Once the measurements are trustworthy, Anti-Ouroboros helps decide which checks still need to run. Skip steps that add no information.

[Back to the README](README.md)

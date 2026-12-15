---
name: beautiful-simplicity
description: Use when diagnosing a bottleneck, planning a substantial change, choosing a dependency, comparing a patch with a redesign, or deciding whether a new abstraction, service, workflow or persistent state is justified.
license: MIT
---

# Beautiful Simplicity

Choose the simplest system that can sustain the full outcome. Think broadly about possible solutions and be selective about what the team will own. Scale the work to the decision. For a trivial reversible edit, a sentence and a direct check can suffice.

## 1. Challenge the proposed solution

State the observable outcome, stopping condition, constraints and consequence of doing nothing. Locate the established owner, contract and flow. Verify relevant changes and isolate the precise unknown. Support the causal bottleneck with measured or reproducible evidence and name credible alternative explanations. A failing test, code smell, large file, visible symptom, confident report or architectural label alone cannot establish cause.

Before expensive work, run the cheapest test that can disprove the leading theory or distinguish competing causes. Ask which fundamentally different route could change the decision. When evidence is unavailable, state what remains unknown and the smallest observation needed. Do not present a proposed experiment as a result.

Keep observations, prior measurements, someone else's report, inference and proposals distinct. Check the actual consumer before treating a stale fixture as a product requirement. Work within the user's authority and project rules.

## 2. Establish what could change the result

- Use valid prior findings. Inspect only the code, callers, configuration or traces that could change the decision.
- For performance, estimate the best possible end-to-end saving at realistic scale if the targeted cost vanished. Account for overlap, cache state and the critical path. A microbenchmark can identify a suspect. Verify the effect on the complete task.
- If the bound misses the target, test a stronger alternative early. A partial win may still contribute. If cost per item falls while the same growth or failure persists, reconsider the algorithm, data model or ownership boundary immediately.
- Inspect the capabilities actually available in this environment. Check relevant project helpers, platform features, installed tools, integrations and test selection. Verify the useful operation before relying on it. If a fallback worked, report which original capability remains unverified.

## 3. Compare interventions fairly

Consider accepting behaviour that already meets the need, deferring a low-impact issue with a condition for revisiting it, isolating a responsibility, bypassing unnecessary work, or making a bounded repair. Compare keeping, changing and replacing the existing design on the same inputs, constraints and time horizon. Credit demonstrated reliability and avoided migration cost. Give an alternative equal credit for complexity it removes.

### Check existing solutions before retaining custom code

Use this order of preference for permanent ownership. Skip irrelevant options and explain a material rejection with evidence.

1. Delete unnecessary work or an obsolete mechanism. Preserve the required outcome.
2. Let the existing owner absorb the responsibility.
3. Check the standard library, OS and platform, then existing dependencies and framework-native features.
4. Evaluate a mature maintained tool or library, including a commercial option where credible.
5. Keep bespoke code or undertake a broad refactor only with a recorded justification. Both are exceptional.

This preference governs what survives. Run the cheapest decisive experiment first, even when it tests a different architecture. Do not spend a week exhausting local patches before testing the stronger design.

For a serious external candidate, verify actual coverage on the target workload. Check maintenance and release history, licence and redistribution, security and update path, API stability, platform and offline fit, transitive dependencies, packaging and runtime impact, failure modes, lock-in and exit cost. Compare that burden with owning the equivalent code. Never trade custom bureaucracy for dependency bureaucracy.

### Make permanent complexity earn retention

Give each fact one authoritative owner. Keep derived copies rebuildable. Count durable state, representations, public interfaces, wrappers, bridges, registries, caches, branches, queues, workers, timers, lifecycle transitions, tests, fixtures and ongoing operational effort. A shorter implementation can cost more to own.

For every significant permanent addition, record compactly with the decision who uses it, its unique responsibility, the outcome or failure at stake, what breaks if omitted, why existing owners fall short, what it displaces or deletes, the cheapest supporting proof, recurring costs, net benefit and any retirement condition. If it displaces nothing, identify the new requirement that earns the extra cost.

## 4. Choose, prove and stop

Compare implementation, migration, rollback, latency, storage, compute, operational risk, maintenance and future changes. A sophisticated design can win when it is the simplest way to meet all constraints over that lifetime. A trial grants no permission to adopt, deploy or migrate.

For a substantial change, leave the decision in the existing working notes. Capture the outcome, owner, evidence, plausible causes, decisive test and result, credible options, choice, remaining risks and independent check. Avoid a new approval process. If a material assumption is unsupported, obtain evidence before relying on it.

Size assurance by consequence, blast radius, uncertainty and irreversibility. Use an observable outside the mechanism under test. A component reporting its own success cannot certify the outcome. Reuse accepted evidence while its inputs and scope hold. Preserve actual safety, security, accessibility, data integrity, recovery and authorisation boundaries.

Reproduce the problem where practical. Run the same check after the change, then cover affected neighbours. Use integration, installed-product or recovery checks when the risk or contract requires them. Before creating temporary scripts, fixtures, logs or processes, decide how to retire them. Remove only what you own. Retain the smallest useful result for future work.

Stop once the agreed outcome holds. If the remaining benefit cannot justify the cost, recommend stopping or deferring and identify any unmet requirement. Honour explicit deferrals immediately.

## Example

A dashboard must load in two seconds. A sequential trace shows 7.8 seconds fetching rows, 0.1 seconds formatting and 0.1 seconds rendering. A perfect formatter cache still leaves 7.9 seconds. Distinguish fetching too many rows from an expensive query plan by measuring rows returned and inspecting the plan. If a 50-row page fetches every row, try the framework's existing pagination facility. Compare end-to-end time, ordering, totals and page boundaries on the same data. If it meets the target, skip the cache. If fetching 50 rows still takes 7.8 seconds, follow the evidence back to the query.

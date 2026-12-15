---
name: beautiful-simplicity
description: Use when a proposed fix adds a cache, dependency, abstraction, service or persistent state, when choosing between a patch and a redesign, or when repeated optimisation still misses a user-visible target.
license: MIT
---

# Beautiful Simplicity

Choose the simplest system that can sustain the full outcome. A short patch can leave the team with two sources of truth. A larger change can remove one.

## Before committing to a solution

1. **Define success from outside the code.** What needs to work, at what scale, and what must stay true? Identify what happens if nothing changes. Respect the user's scope, existing contracts and permissions.
2. **Find what limits the result.** Locate the code or service that owns the behaviour. Reuse earlier measurements where their inputs still apply. Separate what you observed from what someone reported and what you suspect.
3. **Try to disprove the proposed fix.** Pick the cheapest observation that would distinguish the leading explanations. For performance work, estimate the best possible saving if the targeted cost vanished entirely. Account for overlap between stages. If the bound misses the target, test a stronger alternative early.
4. **Compare credible options on the same workload.** Consider removing work, accepting or deferring a low-impact issue, using a platform feature, changing the existing owner, or replacing the design. Skip irrelevant options. A working system earns credit for verified behaviour and migration costs. Give a new design equal credit for work it eliminates.
5. **Count what remains.** Include migration, rollback, ongoing compute, failure modes, state to reconcile and future maintenance. For a permanent addition, identify its recurring consumer, the failure it prevents and why the current owner cannot handle it. Keep one authoritative representation for each fact.

## Make the change earn its place

Run an authorised, reversible experiment when it will settle the decision. A prototype alone grants no permission to deploy or migrate. Check the user-visible result and the constraints that could regress. Scale verification to the cost of being wrong, especially for data loss, security and hard rollback.

If the same growth pattern survives a local improvement, reconsider the underlying algorithm or data model. Once the outcome holds, retire your disposable probes and stop. Report the decision, decisive observation and any remaining uncertainty. Keep routine edits routine.

## Example

A dashboard must load in two seconds. A sequential trace shows 7.8 seconds fetching rows, 0.1 seconds formatting them and 0.1 seconds rendering. A perfect formatter cache still leaves 7.9 seconds. Check whether the query fetches all rows for a 50-row page. If it does, trial an existing pagination facility. Compare load time, ordering, totals and page boundaries on the same dataset before deciding whether to keep it.

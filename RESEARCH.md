# Research and limits

Beautiful Simplicity and Anti-Ouroboros are engineering heuristics. Agent Harness Research draws on work about how agents use context, respond to feedback and evaluate changes to their operating environment.

The following papers informed the design. **None evaluates these three skill files.** The practical recommendations in the right column are adaptations for everyday development.

| Selected reading | Practical takeaway |
| --- | --- |
| Lee et al., [Meta-Harness](https://arxiv.org/abs/2603.28052v1) | When comparing two setups, keep enough of the original trace to explain why one succeeded. A score alone can hide a broken tool call. |
| Agrawal et al., [GEPA](https://arxiv.org/abs/2507.19457v2) | Use specific execution feedback to propose a change. Check the change on examples beyond the one that prompted it. |
| Yang et al., [InterCode](https://arxiv.org/abs/2306.14898) | Observe what happened in the execution environment. A plausible command can leave the task unfinished. |
| Packer et al., [MemGPT](https://arxiv.org/abs/2310.08560v2) | Keep detailed evidence available for retrieval. Bring the relevant part into the current session when it will change a decision. |

## How to compare a skill with your usual setup

1. Choose a recurring task and define success before running it. Include a case where stopping early would leave required work undone.
2. Run comparable trials with and without the skill. Keep the starting files, model, tools, permissions and acceptance criteria fixed. Use separate clean sessions to avoid carrying the answer across trials.
3. Check the actual result. Record failed attempts, wall time, human corrections and any delegated work. A shorter transcript by itself tells you very little.
4. Repeat on different tasks before making a general claim. Report regressions and missing evidence alongside improvements.

The [examples](EXAMPLES.md) are quick illustrations. They cannot establish productivity gains, reliability across clients or enforcement of a safety boundary.

[Back to the README](README.md)

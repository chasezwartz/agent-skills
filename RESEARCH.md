# Research and limits

These 20 papers informed [Agent Harness Research](skills/agent-harness-research/SKILL.md). The main influence was **Meta-Harness**. Its approach shaped how the skill diagnoses a failed run, tests a change and decides whether to keep it.

Each paper links to the arXiv version reviewed. Years refer to the first submission. The notes explain how we applied the research to everyday coding tasks. **None of these papers evaluated the skills in this repository.** Beautiful Simplicity and Anti-Ouroboros are engineering heuristics.

## Instructions and tool use

| Paper | What we took from it |
| --- | --- |
| [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165v4) · Brown et al. (2020) | If an agent keeps choosing the wrong file, show one realistic request, the file it should select and the expected result. Test it on a different case. |
| [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903v6) · Wei et al. (2022) | Break a difficult diagnosis into smaller questions. Report the failure, evidence, decision and test result so another person can check the conclusion. |
| [WebGPT: Browser-assisted question-answering with human feedback](https://arxiv.org/abs/2112.09332v3) · Nakano et al. (2021) | Keep the source of each claim close to the claim. For example, link a configuration diagnosis to the effective setting or command output that established it. |
| [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761v1) · Schick et al. (2023) | Choose a tool for the information it can supply. If calls repeatedly return unusable results, check the tool description, arguments and expected output before adding more calls. |
| [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629v3) · Yao et al. (2022) | Let observations change the next action. When a command fails, use the actual error to choose a different check before retrying. |

## Feedback and reusable skills

| Paper | What we took from it |
| --- | --- |
| [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651v2) · Madaan et al. (2023) | Give a review one concrete target, such as a missing error case. Revise the work, replay the relevant check and keep the best verified version. |
| [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366v4) · Shinn et al. (2023) | Save a lesson with the conditions that triggered the failure, the fix and a way to verify it. Later sessions can check whether the lesson still applies. |
| [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291v2) · Wang et al. (2023) | Turn a recurring procedure into a reusable skill only after checking that it produces the intended result. Document which inputs and environments it supports. |
| [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457v2) · Agrawal et al. (2025) | Use a specific failure trace to revise the responsible instruction. Compare the revision with the baseline on the original failure and on different tasks where the old version worked. |
| [Continual Harness: Online Adaptation for Self-Improving Foundation Agents](https://arxiv.org/abs/2605.09998v1) · Karten et al. (2026) | Carry a verified correction forward within a long task. Check it on other tasks and models before turning a local workaround into a shared default. |

## Context, components and delegation

| Paper | What we took from it |
| --- | --- |
| [Multi-Agent Collaboration: Harnessing the Power of Intelligent LLM Agents](https://arxiv.org/abs/2306.03314v1) · Talebirad and Nadiri (2023) | Delegate a separable question with explicit limits on permissions and resources. Specify what evidence the helper should return and keep one writer responsible for shared state. |
| [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560v2) · Packer et al. (2023) | Keep the current task and next decision in working context. Leave older traces available for retrieval when a specific question makes them useful again. |
| [DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines](https://arxiv.org/abs/2310.03714v1) · Khattab et al. (2023) | Give each component a checkable output. A search should return source locations, a launcher should return process results, and a test runner should identify which tests executed. |
| [Recursive Language Models](https://arxiv.org/abs/2512.24601v3) · Zhang et al. (2025) | Use code to filter, join and count large logs before asking a model to interpret the relevant records. Check coverage whenever the question concerns every record. |
| [OpenJarvis: Personal AI, On Personal Devices](https://arxiv.org/abs/2605.17172v1) · Saad-Falcon et al. (2026) | Check how the model, runtime, tools and memory fit together on the target device. A missing executable calls for a path check before a prompt rewrite. |

## Execution, evaluation and recovery

| Paper | What we took from it |
| --- | --- |
| [InterCode: Standardizing and Benchmarking Interactive Coding with Execution Feedback](https://arxiv.org/abs/2306.14898v3) · Yang et al. (2023) | Inspect the resulting files and confirm that the intended tests actually ran. For a Windows quoting failure, replay the command through the Windows launcher that failed. |
| [Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954v3) · Zhang et al. (2025) | Keep useful alternatives in version history. Protect the scoring rules and evidence from the agent proposing changes, so a change cannot win by weakening its own test. |
| [Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/abs/2603.28052v1) · Lee et al. (2026) | Use the original execution traces and scores to locate where successful and failed runs diverged. Try a bounded change, then judge it by replaying the task against the baseline. |
| [Prime Agent: A Self-Improving RLM Harness](https://arxiv.org/abs/2608.23552v1) · Karten et al. (2026) | Verify that saved state survives a restart and still produces the intended result. Count work done by helper agents when comparing the cost of two approaches. |
| [Measuring AI Ability to Complete Long Software Tasks](https://arxiv.org/abs/2503.14499v4) · Kwa et al. (2025) | Measure whether the agent completes the whole task, including recovery and an accurate final report. Track human interventions separately from elapsed time. |

## How to compare a skill with your usual setup

1. Choose a recurring task and define success before running it. Include a case where stopping early would leave required work undone.
2. Run comparable trials with and without the skill. Keep the starting files, model, tools, permissions and acceptance criteria fixed. Use separate clean sessions to avoid carrying the answer across trials.
3. Check the actual result. Record failed attempts, wall time, human corrections and any delegated work. A shorter transcript by itself tells you very little.
4. Repeat on different tasks before making a general claim. Report regressions and missing evidence alongside improvements.

The [examples](EXAMPLES.md) are quick illustrations. They cannot establish productivity gains, reliability across clients or enforcement of a safety boundary.

[Back to the README](README.md)

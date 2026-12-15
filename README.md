# Agent Skills

Your agent fixed the bug. Now it's building a tool to check the tool that checked the fix.

These three skills help coding agents choose a simpler fix, recognise when the work is done, and diagnose problems with their own tools. Each is a single Markdown file. Install one or combine them.

| When this happens | Use this skill | The useful question |
| --- | --- | --- |
| A slow page has turned into a proposal for a new service. | [Beautiful Simplicity](skills/beautiful-simplicity/SKILL.md) | If the expensive step became free, would we hit the target? |
| The same checks keep running after every tiny edit. | [Anti-Ouroboros](skills/anti-ouroboros/SKILL.md) | What could the next run tell us that we don't already know? |
| A tool appears connected but returns stale results. | [Agent Harness Research](skills/agent-harness-research/SKILL.md) | Can the actual tool answer a question with a known answer? |

## Install

From your project directory, use the [skills CLI](https://skills.sh/docs/cli) to choose skills and clients interactively.

```sh
npx skills add chasezwartz/agent-skills --project
```

To install just Anti-Ouroboros for Codex, run this instead.

```sh
npx skills add chasezwartz/agent-skills --project --skill anti-ouroboros --agent codex
```

For Claude Code, change `codex` to `claude-code`. Prefer to copy the files yourself? [Download the ZIP](https://github.com/chasezwartz/agent-skills/archive/refs/heads/main.zip) and follow the [manual install instructions](INSTALL.md#manual-install).

**[Installation, updates and removal](INSTALL.md)** · **[Try all three on sample tasks](EXAMPLES.md)** · **[Research and limits](RESEARCH.md)**

## Try it in a minute

Start a new session in the project. Give the agent this scenario.

> Use Anti-Ouroboros. CI passed on the final build. We corrected a typo in the build report. The binary and tests are unchanged. A required clean install has never run. Should we rerun CI, sign off, or do something else?

A useful answer keeps the existing CI result, runs the missing clean install against the same binary and holds sign-off until it passes. If the typo concealed a different build ID, the first job is to establish which build was tested.

## What gets installed

Each folder under [skills/](skills) contains one self-contained `SKILL.md` in the [Agent Skills format](https://agentskills.io/specification). There are no bundled scripts, hooks, background processes or dependencies between skills. The installer is optional.

These instructions can guide an agent's decisions. They cannot enforce a stop, grant permissions or guarantee that a client will select a skill automatically. Existing project rules and required reviews still apply.

## Feedback

[Open an issue](https://github.com/chasezwartz/agent-skills/issues/new) with the skill name, client, a small reproducible prompt, what the agent did and what you expected. Remove private code, paths, credentials and identifying details. Counterexamples are especially useful.

[MIT licence](LICENSE)

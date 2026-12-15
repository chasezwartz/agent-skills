# Installation

Choose one method per project. Check for an existing skill with the same name first. If you have a customised copy, compare it before replacing anything.

## With the skills CLI

Use a current Node.js installation with `npx` and Git. Run these commands from the root of the project where the skills should be available. The first command only lists the available skills.

```sh
npx skills add chasezwartz/agent-skills --list
```

Pick one of these examples or run the [interactive installer](README.md#install).

**One skill for Codex**

```sh
npx skills add chasezwartz/agent-skills --project --agent codex --skill beautiful-simplicity
```

**One skill for Claude Code**

```sh
npx skills add chasezwartz/agent-skills --project --agent claude-code --skill agent-harness-research
```

**All three for both clients**

```sh
npx skills add chasezwartz/agent-skills --project --agent codex claude-code --skill beautiful-simplicity anti-ouroboros agent-harness-research
```

Review the destination before confirming. For a personal installation across projects, replace `--project` with `--global`. On Windows, use `npx.cmd` if PowerShell blocks the `npx.ps1` launcher. On filesystems that lack symlink support, add `--copy`.

## Manual install

1. [Download the repository ZIP](https://github.com/chasezwartz/agent-skills/archive/refs/heads/main.zip) and extract it, or clone this repository.
2. Open the extracted `skills` directory. Choose `beautiful-simplicity`, `anti-ouroboros`, `agent-harness-research`, or any combination.
3. Copy each chosen folder, including its name and `SKILL.md`, directly into one destination below. Create the parent directories if absent.

| Client | Current project, relative to its root | Personal, relative to your home directory |
| --- | --- | --- |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |

For example, the Codex project file should end up at `.agents/skills/anti-ouroboros/SKILL.md`. On Windows, `~` means your user profile folder. You can enter `%USERPROFILE%` in File Explorer. Avoid an extra `skills/skills/` level.

## Verify the install

Start a fresh session in the project. In the Codex CLI, open `/skills` and select the skill by name. In Claude Code, invoke it with `/` followed by its name, for example `/anti-ouroboros`. Try the [sample task](README.md#try-it-in-a-minute).

If you used the CLI, `npx skills list` shows project installs and `npx skills list --global` shows personal installs. If the CLI lists a skill but your client does not, check the project root, selected client, folder nesting, duplicate names and local trust settings. A listing proves discovery. Use the [examples](EXAMPLES.md) to check the response.

## Update or remove

For CLI installs, run the relevant command from the project directory. Substitute the skill you installed. Use `--global` for personal installs. Review the selected locations before confirming removal, especially if several clients share a copy.

| Intent | Example command |
| --- | --- |
| Update Anti-Ouroboros in this project | `npx skills update anti-ouroboros --project` |
| Remove Anti-Ouroboros from Codex in this project | `npx skills remove anti-ouroboros --agent codex` |

For manual installs, compare the new folder with your installed copy and preserve any local edits before replacing it. To uninstall, remove only the chosen skill's own folder. Start a fresh session to check the result.

See the [CLI reference](https://skills.sh/docs/cli), [Codex skills guide](https://developers.openai.com/codex/skills/) and [Claude Code skills guide](https://code.claude.com/docs/en/skills) for client-specific options.

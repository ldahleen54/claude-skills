# Engineering skills

Eleven skills and three roles for AI-assisted software work. Every file is Markdown. The package has no scripts, no installer and no network calls.

- A **skill** is a short procedure for one task.
- A **role** is a longer instruction for a type of work, with its rules.

## Before use

- Get approval for the AI tool and for these files.
- Read each file before you use it. The text was drafted with an AI assistant. No security team has approved it.
- Company policy comes before anything in this package.
- Use approved tools, accounts and data only. Keep credentials, personal data and confidential material out of prompts, except where policy clearly allows them.
- A human reviews and owns every change.
- Some skills ask the AI tool to run tests or programs. Keep the tool's permission prompts switched on.

## Skills

| Skill | Use |
| --- | --- |
| `understand-code` | How a part works, and why it was built that way |
| `test-first` | A failing test before the fix |
| `root-cause` | Debugging back to the first fault |
| `blast-radius` | Effects of a change outside its diff |
| `code-review` | Review checklist with severity levels |
| `simplify` | Smaller code with the same behavior |
| `verify-done` | Check of the real result before "done" |
| `benchmark-check` | Check of a performance claim |
| `code-comments` | Which comments to keep, rewrite or remove |
| `plain-writing` | Short and concrete text |
| `technical-writing` | Guides, runbooks, proposals, change descriptions |

## Roles

| Role | Use |
| --- | --- |
| `developer` | Small, tested changes, including pipelines |
| `security-reviewer` | Checklists for Python, containers, Linux and build pipelines. Reports only |
| `researcher` | Technical questions with checked sources |

A role's text can't enforce a limit. For `security-reviewer` and `researcher`, also limit the tools to reading in the settings of the AI tool. `researcher` needs web search as well, if policy allows it.

## Setup

Start with one or two skills. Copy each skill as a whole folder, so that its license notice stays with it.

### Claude Code

| Files | One repository | All repositories of one user |
| --- | --- | --- |
| Skills | `.claude/skills/NAME/SKILL.md` | `~/.claude/skills/NAME/SKILL.md` |
| Roles | `.claude/agents/NAME.md` | `~/.claude/agents/NAME.md` |

A role file without a `tools` entry gets every tool that the main session has. Add `tools: Read, Grep, Glob` to the front matter for a role that only reads.

Documentation: [skills](https://code.claude.com/docs/en/skills), [subagents](https://code.claude.com/docs/en/sub-agents)

### GitHub Copilot

| Files | One repository | All repositories of one user |
| --- | --- | --- |
| Skills | `.github/skills/NAME/SKILL.md` | `~/.copilot/skills/NAME/SKILL.md` |
| Roles | `.github/agents/NAME.agent.md` | See the documentation of the editor |

A role without a `tools` entry gets every available tool. Add `tools: ["read", "search"]` for a role that only reads.

Support differs per editor and version. An organization can also switch features off. Where skills aren't available, paste the text into the chat, or put the most important rules into `.github/copilot-instructions.md`.

Documentation: [skills](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills), [custom agents](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents), [custom instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions), [feature support per editor](https://docs.github.com/en/copilot/reference/copilot-feature-matrix)

### Chat tools

1. Paste the text below the front matter of one skill or role.
2. Add the task, and only material that policy allows in that tool.
3. Check the answer. A chat tool without access to the code can't confirm files, tests or results.

### Format

The skills follow the [Agent Skills specification](https://agentskills.io/specification). The locations above come from the official documentation, read in December 2026. The files haven't been tried in either tool yet.

## Origin and licenses

| Files | Origin | License |
| --- | --- | --- |
| `code-review`, the three roles, this file | Original | None set |
| The other ten skills | Adapted: rewritten from ideas and parts of [pstack](https://github.com/cursor/plugins/tree/main/pstack) 0.15.51 | MIT for the pstack parts. The notice is in `LICENSE.md` in each skill folder |

No skill or role is a direct copy. The license notices are word for word.

Ideas from other work, with no text taken:

- The four document types in `technical-writing` come from [Diátaxis](https://diataxis.fr/) by Daniele Procida.
- `benchmark-check` covers ground similar to Brendan Gregg's [benchmarking checklist](https://www.brendangregg.com/blog/2018-06-30/benchmarking-checklist.html).

The original parts started as personal material. This package takes no position on who owns them. Personal material at work can raise questions of ownership, licensing and approval, so ask before using it.

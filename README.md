# huginn

A small set of working rules and thinking skills for coding agents. Huginn is Odin's raven of thought.

| File | Purpose |
|---|---|
| `templates/AGENTS.md` | Working rules to copy: how to answer, build, act, commit |
| `templates/REVIEW.md` | Review rules to copy: what to report, what to skip |
| `skills/grilling` | Interview before building, until the unit of work is written |
| `skills/decision` | Record a decision and its reason |
| `skills/incident` | Note a real incident and prevent the next one |

## Skills

| Tool | Install |
|---|---|
| Claude app | Settings > Plugins: add the marketplace `Erbrowl/huginn`, then install the plugin `huginn` |
| Claude Code | `claude plugin marketplace add Erbrowl/huginn`, then `claude plugin install huginn@huginn` |
| opencode | `gh skill install Erbrowl/huginn --all --agent opencode --scope user` |
| GitHub Copilot | `gh skill install Erbrowl/huginn --all --agent github-copilot --scope user` |

`gh skill` is a preview command of the GitHub CLI. Without it, copy the folders of `skills/` into `~/.agents/skills/`.

## Rules

No installer carries the rules. Copy the text of `templates/AGENTS.md` into one of these files, and adapt it:

| Scope | File |
|---|---|
| One repository | `AGENTS.md`, plus a `CLAUDE.md` that contains `@AGENTS.md` |
| Claude Code, everywhere | `~/.claude/CLAUDE.md` |
| opencode, everywhere | `~/.config/opencode/AGENTS.md` |
| Copilot CLI, everywhere | `~/.copilot/copilot-instructions.md` |

Copy `templates/REVIEW.md` to the root of a repository. Claude's code review reads it on its own; ask other tools to follow it.

## License

MIT. `skills/grilling` is adapted from [mattpocock/skills](https://github.com/mattpocock/skills), also MIT.

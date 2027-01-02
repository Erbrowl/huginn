![huginn: a raven on a branch, holding a lantern in front of the moon](assets/banner.svg)

**Light the way for your coding agents.**

A method for quality work, from idea to merge: frame the work, build it simply, have it reviewed, keep the reasons. Each piece is a [skill to install](#install-the-skills) or a [rule to copy](#copy-the-rules).

## What it looks like

The `grilling` skill starts when you say "grill me", or before choices that are costly to undo. An invented exchange:

> **You:** grill me, I want our notes app to work offline
>
> **Agent:** 1. Two devices edit the same note offline. Which version wins?
>
> - a. Keep both (recommended): nothing is lost, one more screen to build
> - b. The last edit: nothing to build, but one text silently disappears
>
> **You:** 1 a

Once every costly choice is settled, the agent writes the problem, the result, the scope and what "done" means. It changes nothing until you confirm.

The `decision` skill records that choice with its reason, in `docs/decisions.md` or the register your repository already has:

> - keep-both-versions sync: two offline edits of a note are both kept and the user picks, because last-edit-wins would silently drop text (#12)

The `incident` skill follows a problem that did real harm: a short note in `docs/incidents/`, shipped with the check, test or rule that prevents the next one.

## Install the skills

**Claude Code**

```sh
claude plugin marketplace add Erbrowl/huginn
claude plugin install huginn@huginn
```

**Claude app**

Settings > Plugins: add the marketplace `Erbrowl/huginn`, then install the plugin `huginn`.

**opencode**

```sh
gh skill install Erbrowl/huginn --all --agent opencode --scope user
```

**GitHub Copilot**

```sh
gh skill install Erbrowl/huginn --all --agent github-copilot --scope user
```

`gh skill` is a preview command of the GitHub CLI. Without it, copy the folders of [`skills/`](skills) into `~/.agents/skills/`.

## Copy the rules

No installer carries the rules. They are two short files to copy and adapt:

- [`templates/AGENTS.md`](templates/AGENTS.md): how to answer, build, act and commit
- [`templates/REVIEW.md`](templates/REVIEW.md): what a review reports and what it skips

Copy the text of `templates/AGENTS.md` into one of these files:

| Scope | File |
|---|---|
| One repository | `AGENTS.md`, plus a `CLAUDE.md` that contains `@AGENTS.md` |
| Claude Code, everywhere | `~/.claude/CLAUDE.md` |
| opencode, everywhere | `~/.config/opencode/AGENTS.md` |
| Copilot CLI, everywhere | `~/.copilot/copilot-instructions.md` |

Copy `templates/REVIEW.md` to the root of a repository. Claude's code review reads it on its own; ask other tools to follow it.

## License

MIT. `skills/grilling` is adapted from [mattpocock/skills](https://github.com/mattpocock/skills), also MIT. The raven in the banner is adapted from a [PhyloPic silhouette](https://www.phylopic.org/images/d5ff5181-ce9a-4b3e-93a9-12d90cc91d73), CC0.

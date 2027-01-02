---
name: decision
license: MIT
description: Record a design or architecture decision and its reason in the repository, as one line in docs/decisions.md, plus an ADR when it deserves one. Use when the user asks for it, when a choice was just made that someone would undo without knowing its reason, or when the code departs from a recorded decision. The repository's own skill or format for decisions wins.
---

# Decision

The code shows the choice, not its reason. Write it in the language of the repository's documents.

Look for an existing register first (`docs/decisions.md`, `docs/adr/`, `doc/adr/`, `CONTRIBUTING.md`): its form wins over the one below, the steps still apply. If there is none, ask before creating `docs/decisions.md`; if refused, put the reason in the pull request.

## Steps

1. Would someone undo this choice without the line? If not, record nothing.
2. Add one line, 300 characters at most, under the `## <zone>` heading of what it constrains, sorted by name:

   `- <name> <zone>: <decision, present tense>, because <reason> (#<PR>)`

   - Name: two to five hyphenated words, lowercase without accents, that state the choice. Unique and permanent, code cites it.
   - Reason: what doing otherwise would lose. Never invent it, ask.
   - Write for someone who joined today: real objects, no project jargon.
   - No pull request yet: leave the reference out, add it once opened.
3. Hard to undo, surprising and a real trade-off, all three: add an ADR (a one-page record of a decision), `docs/adr/<name>.md`, 2,000 characters at most, with the headings Context, Decision, Rejected, Reopen if (in French: Contexte, Décision, Écarté, À rouvrir si). Cite it in the line: `(#<PR>, adr/<name>.md)`.
4. The code departs from a line: ask which one is right. Same choice, new terms: rewrite the line. Replaced: delete the line and its ADR, and fix what cites them. Git keeps the history.
5. Commit it with the code it explains.

A new file starts with:

```
# Decisions

In force only, one line each, by zone then name: `- <name> <zone>: <decision>, because <reason> (#<PR>)`.
```

## Example

> - data-in-sqlite storage: data lives in `data/app.db` (SQLite), because a 40 MB JSON file was rewritten on every insert; we lose readable diffs in git (#41)

Not `storage storage: we lean towards a database, the best choice`: it names the subject, settles nothing and gives no reason.

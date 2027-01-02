---
name: incident
license: MIT
description: Write a short note on a real incident in docs/incidents/, and ship what prevents the next one with the fix. Use once a problem that did real harm is understood and fixed - a user was affected, data was lost or wrong, a service went down, something was pushed or published by mistake - or when the user asks for an incident note. Not for a defect caught in development, in review or by a test. The repository's own format for incidents wins.
---

# Incident

Write it while the diagnosis is fresh, in the language of the repository's documents. No real harm: say so in one line and stop, unless the user asked for a note.

## Steps

1. Look for an existing form first (`docs/incidents/`, the contributing or conventions page): it wins over the one below, the steps still apply. If there is none, ask before creating `docs/incidents/`; if refused, put the note in the pull request.
2. Prevent the next one, in the same pull request as the fix. The first that works:
   - a check that refuses the cause (hook, lint, CI, alert);
   - a test that fails without the fix;
   - a line in the repository's agent rules (`AGENTS.md`, `CLAUDE.md`).
3. Write `docs/incidents/inc-<YYYY-MM-DD>-<short-title>.md`, dated the day it happened, 2,000 characters at most:

```
# INC-<YYYY-MM-DD> - <what broke>

Impact: <who or what>, <how long>, <how it was noticed>.

## What happened
<The symptom, error messages quoted as they are: people search for them.>

## Diagnosis
<The cause, then each false lead in one line.>

## Fix
<What changed, and where.>

## Prevention
<The check, test or rule, with its path. None possible: why.>
```

4. Link the note from the pull request or issue.

Measure the impact or write "unknown", and mark a guess as one. No secret, no personal data.

## Example

> Impact: every visitor, 2 days, noticed by chance in the logs.
>
> `GET /ships` answered 500, `column "hold_y" does not exist`.

Not "there was a permission error somewhere, it was probably systemd": nothing to search for, and a guess passed off as the cause.

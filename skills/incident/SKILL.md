---
name: incident
license: MIT
description: Write a short incident note and ship what prevents the next one. Use when fixing a problem that did real harm (users affected, data lost or wrong, service down, mistaken push), not a defect caught before use.
---

# Incident

The repository's own form wins over the one below. No `docs/incidents/` yet: ask before creating it; if refused, put the note in the pull request.

1. Ship the prevention with the fix. The first that works: a check that refuses the cause, a test that fails without the fix, a line in the repository's agent rules.
2. Write `docs/incidents/inc-<YYYY-MM-DD>-<short-title>.md`, dated the day it happened, in the language of the repository's documents, 2,000 characters at most:

```
# INC-<YYYY-MM-DD> - <what broke>

Impact: <who or what>, <how long>, <how it was noticed>.

## What happened
<Symptom, error messages quoted as they are.>

## Diagnosis
<Cause, then each false lead in one line.>

## Fix
<What changed, and where.>

## Prevention
<The check, test or rule, with its path. None possible: why.>
```

3. Link it from the pull request or issue.

Unknown impact: write "unknown". Mark a guess as one. No secret, no personal data.

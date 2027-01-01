# Review

Read the whole diff against its stated goal, then the callers of any contract it changes.

## Report

In this order: wrong behaviour, lost data, trust boundaries, broken repository rules, needless complexity. Each finding gives the file and line, the state that triggers it, what goes wrong, and the fix at its root.

- **Important**: data or work lost, a security hole, or behaviour that is wrong in real use.
- **Nit**: nothing misbehaves, but it could be simpler or breaks a rule without effect. Five at most.

## Skip

- Style, naming, formatting, and anything a linter or CI already checks.
- Generated files and lockfiles.
- Purely theoretical cases. Hostile input at a trust boundary is not theoretical.

A secret in the diff: name the file and line, never the value. Nothing found: say so and list what you read. Never invent a finding.

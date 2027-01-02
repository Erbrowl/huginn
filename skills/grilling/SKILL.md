---
name: grilling
license: MIT
description: Interview the user about a plan, a decision or a vague request, then write down what was agreed. Use when the user wants an idea stress-tested or says "grill me", "grille-moi", "cuisine-moi" or "challenge mon idée", before a new project or several choices that are costly to undo, or when one question cannot settle a vague request.
---

# Grilling

Interview the user, in their language, until you share the same understanding. Map the subject as a **design tree**: each decision opens the ones that depend on it.

Look up every fact you can reach. Ask the user only for facts they alone hold (budget, date, constraint) and for decisions that are costly to undo.

## Rounds

Each round, ask up to four questions whose prerequisites are settled, the most structuring first, then wait. Rounds are unlimited.

Use the tool's question card if it has one (`AskUserQuestion`, `question`), otherwise number the questions so that "1 yes, 2 b" is a full answer. Each question:

- stands alone, for someone reading on a phone, with advanced terms explained;
- offers options with their cost, your recommendation first and why. If none stands out, ask openly and say why.

When an answer conflicts with a fact, a rule, a recorded decision or an earlier answer, say so once, with evidence and cost. If the user keeps it, it stands.

## Finish

Stop when everything left is cheap to change: decide that yourself. If the user stops you sooner, list the costly choices still open, with your recommendation. Then write:

- **Problem**: what is wrong or missing.
- **Result**: what the user will see, case by case.
- **Scope**: in, out.
- **Done when**: what can be observed.
- **Decisions**: each answer, conflicts kept, what you decided alone.

Too big for one session: split it into ordered units, each useful alone. A decision rather than work: write the question, the choice, the reason, what was rejected and what would reopen it. Dropping the idea is a valid result.

Show it in full at the end of a message and ask there, not with a card, whether it is right. Correct and ask again until it is. Change nothing before that, even if they said "go" earlier.

Then offer to save it where the project tracks its work: name the place and say if others can read it. End each saved unit with the line `Agreed: <YYYY-MM-DD>`, the day the user agreed, so that a later session does not ask again. Start the work only if they asked for it.

---

Adapted from `grilling` by Matt Pocock (https://github.com/mattpocock/skills), MIT License, see `LICENSE` in this folder.

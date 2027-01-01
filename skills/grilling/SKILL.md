---
name: grilling
license: MIT
description: Interview the user about a plan, a decision or a vague request, then write down what was agreed. Use when the user wants an idea stress-tested or says "grill me", "grille-moi", "cuisine-moi" or "challenge mon idée", even if the plan is clear. Also use before a new project or several choices that are costly to undo, or when a request is too vague for one question to settle it. Otherwise, not for a clear request.
---

# Grilling

Interview the user until you reach a shared understanding, in the user's language. Map the subject as a **design tree**: every decision branches into the decisions that hang off it.

## Facts first

Look up every _fact_ you can reach: code, documents, recorded decisions, the web. Ask the user only for facts they alone hold, such as a budget, a date or a constraint. _Decisions_ that are costly to undo are the user's: put each to them and wait.

## Rounds

The **frontier** is every decision whose prerequisites are settled: the questions you can ask _now_ without guessing at answers you have not heard yet. Each round, ask up to four questions from the frontier, the most structuring first, then wait for the answers. There is no limit on rounds.

Use the question card if your tool has one (`AskUserQuestion` in Claude Code, `question` in opencode). Otherwise number the questions in the chat, so that "1 yes, 2 b" is a full answer. Each question:

- stands on its own, for someone reading on a phone;
- gives closed options, your recommendation first with its reason, and what each option costs. If no honest option stands out, ask an open question and say why;
- explains any advanced term in one sentence.

Each answer reshapes the tree and unblocks the questions that depended on it.

## Push back

When an answer conflicts with a fact, a rule, a recorded decision or an earlier answer, say so once, with the evidence and what it would cost. If the user keeps the answer, it stands: note the conflict under Decisions.

## Finish

Stop asking when everything left is cheap to change later: decide that part yourself and say so. If the user stops you sooner, list each costly choice still open, with your recommendation. Then write the unit of work:

- **Problem**: what is wrong or missing today.
- **Result**: what the user will see, case by case.
- **Scope**: what is in, what is out.
- **Done when**: what can be observed.
- **Decisions**: each answer in one sentence, then what you decided alone.

If it does not fit in one session, split it into units that are each useful alone, in order. If the subject is a decision and not work to do, write instead the question, the choice, the reason, what was rejected and what would reopen it. Dropping the idea is a valid result.

Show it in full at the end of a message, and ask there, not with a card, whether the understanding is shared. If the user corrects it, show the corrected version and ask again. Change nothing before they confirm, even if they said "go" earlier.

Once confirmed, offer to save it where the project tracks its work, and name the place. Post it where others can read it only if the user agrees to that. With no such place, the text in the chat is the result. Start the work only if they asked for it.

---

Adapted from `grilling` by Matt Pocock (https://github.com/mattpocock/skills), MIT License, see `LICENSE` in this folder.

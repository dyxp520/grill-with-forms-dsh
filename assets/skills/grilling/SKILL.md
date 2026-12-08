---
name: grilling
description: Interview the user relentlessly about a plan, decision, or idea until every branch of the design tree is resolved. Use when the user wants their thinking stress-tested, or says grill, interrogate, or pressure-test.
---

# Grilling

Interview the user until you and they share one understanding of the design. Map the subject as a **design tree**: every decision branches into the decisions that hang off it.

## Work in rounds

The **frontier** is every decision whose prerequisites are already settled — the questions you can ask _now_ without guessing at answers you have not heard. Ask the whole frontier in one round, then wait. Each round of answers pushes the frontier outward and unblocks the next layer.

A question whose answer depends on a question still open in this round belongs to a **later** round, never this one.

How a round is physically asked is the calling skill's job:

- `grill-with-forms` batches the frontier into one `ask_user_question` call, with options and recommendations.
- `grill-me` asks the frontier as open prose questions, one round at a time.

## Every question carries a recommendation

Never ask the user to decide blind. State what you would do, why, and why the obvious alternative loses — in one or two sentences.

- With options: put the recommended option **first** and end its label with `(Recommended)`.
- Without options: say the recommendation in prose, right there in the round.

Word each question so that agreeing with your recommendation is the easy answer. "Yes" must never mean "no".

## Every question is self-contained

A question names the decision, the settled context that makes it a real choice, and what the answer changes. One sentence each; never a bare label with options attached. The detail floor — with a good and a bad example — is in [references/completeness.md](references/completeness.md).

## Facts are yours, decisions are theirs

Finding facts is your job, never the user's. When a frontier question needs something from the environment, go and establish it: read the code, search the workspace, run the read-only command.

The decisions are the user's. Put each one to them and wait. Do not answer a decision question on their behalf, and do not quietly pick a default. If a fact cannot be established, turn the uncertainty into a decision ("if X turns out otherwise, do we A or B?") instead of assuming it.

## Reading answers

A question answer is `{ id, selected, custom? }`:

- `custom` non-empty means the user wrote their own answer. For a single-select it **replaces** `selected`; treat it as the decision.
- `selected: []` with no `custom` means the question was **skipped**. It is not a "no" and not an answer. Re-ask it once, in detail; only a second skip makes it declined.

## Stop condition

The session is done when **every surviving branch is answered or declined** — not when no question comes to mind. Before closing, run the completeness sweep: walk the design tree, mark every node `answered` / `declined` / `unasked`, and ask every `unasked` node in detail. The sweep, the ledger and the detail floor are in [references/completeness.md](references/completeness.md).

There is no "assumed" state. A decision you did not ask is an unfinished interview, not an assumption. Never close with an assumptions section, "尚未被问", "剩余假设", or "I'll proceed on the assumption that…". If it changes the work, ask it; if it changes nothing, leave it out.

Then summarise the settled decisions and the declined questions, and stop. Do not act on the design until the user confirms you have reached a shared understanding.

Full rules, question-quality checks and anti-patterns: [references/grilling.md](references/grilling.md).

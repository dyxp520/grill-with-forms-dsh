---
name: grill-with-forms
description: Grill a plan or design through native DSH question cards — batched independent decisions, each with options, a recommended answer and the user's own free-text answer. Use when the user wants fast, clickable design clarification.
disable-model-invocation: true
user-invocable: true
---

# Grill With Forms

Interview the user about a plan or design using `ask_user_question`, so one round of independent decisions arrives as a single card the user can click through.

Load and follow `grilling` for the interview itself. This skill decides only **how a round is asked**. Limits, schema and failure modes: [references/form-batching.md](references/form-batching.md). The closing audit — sweep, detail floor, forbidden tails: [references/completeness.md](references/completeness.md).

## Run one round

1. **Investigate first.** Read the code and files involved. Ask only what the user must decide.
2. **Build the decision graph.** Every question gets a stable ASCII `id`, the decision it resolves, its recommended option, and what it depends on.
3. **Take the ready set** — questions whose dependencies are already answered and that do not change each other's meaning. Ask that whole set in **one** `ask_user_question` call.
4. **Wait.** Then record the answers, recompute, and ask again if the next set is non-empty. If the next set looks empty, run the completeness sweep — never jump straight to the summary.

## Shape the round

- **3 to 6 questions** is the comfortable batch. **8 is the ceiling per card** — not per session. Past it, split along dependency order and keep asking in the following rounds.
- A ready set of **one or two** questions is asked **as-is**. Never pad it to three with a question whose dependencies are still open.
- **2 to 8 options** per question. A decision needing more is not a pick-list question: split it, or ask it as free text.
- Put the recommended option **first** and end its label with `(Recommended)`.
- Use `multi_select` only for choices that are genuinely independent. Never merge two separate decisions into one multi-select.
- One idea per question. No compound questions joined by "and".
- **Detail floor:** each question states the settled context, the decision, what the answer changes, and the recommendation — including why the obvious alternative loses. When the choice is subtle, add the boundary case or a concrete example. Each option's `description` states its consequence, not a restatement of its label. Bad and good examples: [references/completeness.md](references/completeness.md).
- The "why this matters" belongs in the question text or in an option `description`. Do not invent fields the tool does not accept.

## Read the answers

- **`custom` with a value is the decision.** For a single-select, `selected` is empty when the user typed instead of picking — that is the documented shape, not a missing answer.
- **`selected: []` with no `custom` is a skip.** Re-ask it once, in detail, in the next round, saying plainly that it was skipped before. Only a second skip makes it **declined**, and then the close says what stays open because of it.
- **A tool error means the form surface is unavailable.** Say so plainly and continue the same round as prose questions. Never describe Markdown bullets as a card the user clicked. Prose is still a question, not an assumption.

## Never

- Never treat an unconfirmed batch as decided. No summary, no file, no code change until the answers came back.
- Never chain a second card to catch questions the first could have carried. A second card only follows answers that created new, ready questions.
- Never claim a round was submitted when the call did not return.
- Never ask for a fact you could have read yourself.
- Never offer a recommended option for a decision you have no basis to recommend.
- Never close with an assumptions section, "尚未被问", "剩余假设", "我按此落地", or "I'll proceed with…". Those are questions you skipped, and the detail floor says how to ask them.
- Never stop because a card was submitted. Stop because the completeness ledger has no `unasked` row.

## Close

When the sweep is clean ([references/completeness.md](references/completeness.md)):

1. Start with one coverage line — how many branches answered, how many declined, zero unasked. Then list every settled decision, one line: decision → answer → what it now fixes. Then every declined question, one line: what stays open because of it. No assumptions section.
2. **Offer the decision log, once.** Ask in a single prose line whether to write the answers to `.grill/<slug>-decisions.md`. The file format and the exact ask are in [references/decision-log.md](references/decision-log.md). Write only on a yes. Do not render this as a card: it is housekeeping that arrives after the interview, not a design decision inside it.
3. **Never write a glossary or an ADR.** Those need judgement about the project and belong to `/grill-with-docs`.

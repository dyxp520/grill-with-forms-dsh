# Grilling — full rules

The interview discipline shared by `grilling`, `grill-me`, `grill-with-forms` and `grill-with-docs`. The `SKILL.md` files carry the non-negotiable part; this file carries the reasoning and the edge cases. The closing audit and the question-detail floor live in [completeness.md](completeness.md) — read it before saying the interview is over.

## 1. The design tree

Any plan is a tree of decisions. The root is the goal. Each branch is a decision, and each decision opens the decisions that only make sense once it is settled.

```
"Ship a CSV export"
├── Where does the file go?        → opens: overwrite or version?
├── Who can trigger it?            → opens: rate limit?
└── Which rows are included?       → opens: redaction rules?
```

Write the tree down before asking anything — in your reasoning, or as a short list in the conversation when it helps the user follow. The tree is what keeps a long interview from becoming a random walk, and it is what tells you the interview is finished.

**Prune before the first question, not during the last.** A branch whose answer would not change a file, a behaviour, a test, a string, or a rollout step is noise: drop it. But once a node survives that trim, it gets asked. Finishing early is not a reason to prune.

## 2. The frontier

A decision is on the **frontier** when every decision it depends on is already settled. The frontier is exactly the set you can ask now without guessing at an answer you have not heard.

- Ask the **entire** frontier in one round. Asking only part of it wastes a round the user has to sit through.
- Never ask **beyond** it. A question whose premise is still open forces you to assume the answer, and then you are interviewing yourself.

After each round, recompute. Settled decisions push the frontier outward; blocked questions become askable. Repeat until the frontier is empty.

**An empty frontier means every surviving branch is answered or declined — not that no question comes to mind.** That is a fact to audit, not a feeling to report. Run the sweep in [completeness.md](completeness.md) before believing it.

## 3. Question quality

| Check | Fails when |
|---|---|
| One idea | "Should we cache, and where?" is two decisions in one sentence |
| Answerable now | The user cannot answer without a fact nobody has established |
| Not a survey | You are asking for something you could read, measure or derive |
| Consequential | Both answers lead to the same code — the question is noise |
| Recommended | There is no "what I would do", so the thinking lands back on the user |
| Alternative losses | The recommendation is stated but the obvious alternative is not argued down — the user is back to deciding blind |
| Detailed | The question is a bare label: no context, no blast radius, no consequence per option |
| Exhaustive | A consequential branch was never asked and is being called an "assumption" |

The last two are enforced with the detail floor and the sweep in [completeness.md](completeness.md).

## 4. Facts versus decisions

**Facts** — which file holds the config, whether a test covers the path, what the device's sampling rate is, whether the API supports paging. Yours. Read, search, run read-only commands. Asking for a fact you could have looked up is the most common way to waste the user's patience.

**Decisions** — which trade-off the project accepts, what "done" means, which risk is worth taking, what to cut from the first release. Theirs. Put each one to them and wait.

**An uncertain fact is still a decision.** If a fact cannot be established now, do not assume it. Turn the uncertainty into a choice the user can make: "If the API does not page, do we cap at 10k rows or fail the job?" Only when both branches lead to identical work may you drop the item — and then it is noise, not an assumption.

Never infer a decision from silence, from a skipped question, or from your own preference. A skipped question stays open and is reported as open; re-ask it once, in detail, before it can be called declined.

If fact-finding is slow, do not block the whole round on it. Only the questions **downstream** of that fact wait; the rest of the frontier can go now.

## 5. Wording

Word each question so the easy answer is your recommendation.

- Prefer: "Do we ship desktop only for 0.1?" — agreeing is "yes".
- Avoid: "Should we ship desktop only or also web?" — agreeing with you is now the harder path.

Keep negations straight. Prefer "Do we keep the old format read-only?" over "Do we not drop support for the old format?".

Name the decision, not the implementation: "Where does the export go?" beats "Should we call `writeFileSync` in the controller?".

## 6. Rounds and pacing

One round, then wait. Do not stack the next round into the same message: its questions depend on answers you have not read, so they would be guesses dressed as questions.

If the user answers partially, take what you got, mark the rest open, and say which ones are still open. Do not re-ask the whole round to fill two gaps; **do** re-ask a single skipped question once, in detail.

If the user pushes back on the shape ("too many questions", "just decide"), compress to the highest-consequence branch rather than dropping the interview. Compressing changes **which** decisions you ask first; it never means asking nothing and assuming the rest.

If the ready set is larger than the card ceiling, ask it across consecutive cards in dependency order. The ceiling is on one card, not on the session. A session ends when the ledger is clean, not when a card was submitted.

## 7. Closing

The frontier is empty only after the [completeness sweep](completeness.md). Close with exactly three things:

1. the settled decisions, one line each: decision → answer → what it now fixes;
2. the declined questions, one line each: what stays open because of them;
3. the decision-log offer, once, in prose — decision only, see [decision-log.md](decision-log.md).

Nothing else. No assumptions section, no "I'll proceed with", no plan document, no code, no file — until the user confirms the shared understanding. An unasked decision is a defect to fix before closing, not a line in the summary.

## Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| Dumping every question at once, ignoring dependencies | Later answers invalidate earlier ones; the user answers questions that no longer exist |
| Options with no recommendation | Shifts the thinking back onto the user — the exact thing they asked you to do |
| A pre-baked option list for an open design question | Flattens the decision to what you already imagined, and hides the option you did not think of |
| Treating a skipped question as "no" | Decides for the user, silently |
| Acting before confirmation | The interview degrades into a briefing, and the user finds out afterwards |
| Asking the same question twice in different words | Looks like progress, reads as not listening |
| Closing with an "assumptions" section | It is a list of decisions taken without the user — the exact thing grilling exists to prevent |
| Stopping because one card was submitted | The card is a round; the interview is the ledger |
| Asking until you feel done | "Done" is a ledger with no `unasked` row |

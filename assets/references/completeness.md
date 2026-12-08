# Completeness — leave no question behind

The failure this file exists to prevent:

> 已定：…… 尚未被问、我按此落地的假设：……

A session that ends with a list like that did not finish the interview. It asked the
convenient questions, then dressed the rest as background and decided them alone. The user
finds out afterwards, when the work has already been shaped by answers they never gave.

## There is no "assumed" state

Every node of the design tree is in exactly one of three states:

| State | Meaning | What the close does |
|---|---|---|
| answered | the user selected, typed, or otherwise confirmed an answer | list it |
| declined | the user skipped it twice, knowing it stays open | name it and its consequence |
| unasked | nobody has put it to the user | **a defect — ask it now** |

"I did not ask, so I will assume" is not a fourth state. If the answer would change a file,
a behaviour, a test, a string, a default, an API shape, or a rollout step, it is a decision
and it belongs to the user. If it would change none of those, it does not belong in the
close at all.

So trim the tree for consequence **before** the first round, never to finish sooner. Once a
node survives that trim, it gets asked.

## An uncertain fact is still a decision

Facts are yours to establish: read the code, search the workspace, run the read-only
command. When a fact cannot be established now, do not assume it — turn the uncertainty
into a choice the user can make:

- "If the partner API does not page, do we cap the export at 10k rows or fail the job?"
- "If the device cannot sample at 100 Hz, do we lower the target or drop the feature?"

Only when both branches would produce identical work may you drop the item. Then it is not
an assumption; it is noise, and noise gets no section in the close.

## The sweep — run before every close

Before writing the closing summary, walk the tree from the root and build this ledger for
yourself:

| # | branch | decision | state | evidence |
|---|---|---|---|---|
| 1 | export scope | file per run vs one growing file | answered | custom: "每次一个文件" |
| 2 | permissions | who can trigger it | answered | selected: "Admin only (Recommended)" |
| 3 | retention | how long exports live | unasked | — |

Rules:

- Enumerate branches from the design, not from the questions you happened to ask.
- `unasked` → ask it in the next round, with the detail floor below.
- skipped once → ask it once more, saying plainly that it was skipped before. Only the
  second skip makes it `declined`.
- A card that never returned (no answers at all) is not a skip and not a `declined`. The
  round is still open: wait, or say it is open. Do not summarise around it.
- The ledger is a working note, not a deliverable. Do not paste it at the user; show the
  decisions that came out of it.
- If the sweep produces more than the card ceiling, ask in dependency order across
  consecutive cards. The ceiling is on one card; the session ends when the ledger has no
  `unasked` row, not when one card has been submitted.

## The detail floor

A question is not a label with options bolted on. Every question carries, in the `question`
text itself:

1. **Context** — the settled facts or decisions that make this a real choice (one sentence).
2. **The decision** — one decision, stated as a question (one sentence).
3. **The blast radius** — what the answer changes: file, behaviour, test, data, rollout
   (one sentence).
4. **The recommendation** — what you would do, why, and why the obvious alternative loses
   (one or two sentences).
5. **The boundary** — when the choice is subtle, the case that flips the answer or a
   concrete example that makes it real (one sentence).

Every option's `description` states the consequence of picking it — the cost, the risk, or
what it forces later. A description that paraphrases its label is not a description.

Bad — a label, not a question:

> **header:** Cache
> **question:** Do we cache exports?
> **options:** Yes / No

Good — the same decision, with its context, stakes and recommendation:

> **header:** Export cache
> **question:** 0.1 的导出要不要缓存结果？目前每次都读全表；加缓存能让重复导出变快，但要新增 TTL、失效入口和一处跨进程状态。我推荐先不加：0.1 的导出频率还撑不起失效逻辑的复杂度，慢是已知且可接受的成本。
> **options:**
> - 不加缓存 (Recommended) — 每次重读全表；代码少一处状态，代价是重复导出慢。
> - 加只读缓存 — 重复导出更快；需要定义 TTL 和手动失效，测试面变大。

If the user has to ask "why are you asking me this?", the detail floor was missed.

## Forbidden closes

Never end a session — or a round — with any of these:

- a section called "assumptions", "remaining assumptions", "尚未被问", "剩余假设",
  "我按此落地的假设", "按此落地", "未问的问题", "我假设", "默认按…处理";
- a sentence that proceeds on an unasked decision: "I will go with X unless you object",
  "先按 X 做", "默认 X", "不再追问";
- "we can revisit this later" used instead of asking now.

If you catch yourself writing one of these, the sentence is a question. Ask it, in detail,
in the next round. The only accepted residuals are questions the user skipped twice, and
those are reported as declined — with what stays open because of them.

## Before you send the close

- The ledger has no `unasked` row.
- Every question you asked carried the detail floor.
- The summary contains zero assumptions and zero "I'll proceed with".
- The only open items are questions the user skipped twice.

## The close

Derive the coverage line from the ledger, never from intuition. If you cannot enumerate the
branches, you never built the tree — go back to it before you write anything.

Open with one line of coverage — "覆盖：7 个分支，7 已答，0 跳过，0 未问" — then:

1. every settled decision, one line: decision → answer → what it now fixes;
2. every declined question, one line: question → declined → what stays open;
3. the decision-log offer, once, in prose ([decision-log.md](decision-log.md));
4. nothing else. No assumptions section, no tail, no plan document.

A close that needs a paragraph of background to be understood is a sign the interview
stopped early. Go back to the ledger.

# Form batching — DSH specifics

How `grill-with-forms` and `grill-with-docs` turn a frontier into one `ask_user_question` call. The interview logic lives in [grilling.md](grilling.md), the closing audit and detail floor in [completeness.md](completeness.md); this file is only about the transport.

## The tool

```json
{
  "questions": [
    {
      "id": "export_cache",
      "header": "Export cache",
      "question": "0.1 的导出要不要缓存结果？目前每次导出都读全表；加缓存能让重复导出变快，但要新增 TTL、失效入口和一处跨进程状态。我推荐先不加：0.1 的导出频率还撑不起失效逻辑的复杂度。",
      "options": [
        {
          "label": "不加缓存 (Recommended)",
          "description": "每次重读全表；代码少一处状态，代价是重复导出慢。"
        },
        {
          "label": "加只读缓存",
          "description": "重复导出更快；需要定义 TTL 和手动失效入口，测试面变大。"
        }
      ],
      "multi_select": false
    }
  ]
}
```

| Field | Required | Notes |
|---|---|---|
| `id` | yes | Stable ASCII. Echoed back in every answer, so it is the key of your decision graph. |
| `question` | yes | One idea, stated at the detail floor: context, decision, blast radius, recommendation. |
| `header` | no | Short label naming the decision, used by the card's navigation. |
| `options` | **no** | Omit it entirely for an open question; the user gets a text box. |
| `multi_select` | no | Only for genuinely independent choices. |
| `options[].label` | yes | What the user sees. This is where `(Recommended)` goes. |
| `options[].description` | no | The consequence of picking this option. Treat it as required. |

The answer comes back as:

```json
{ "answers": [{ "id": "release_scope", "selected": [], "custom": "只有桌面端" }] }
```

## Writing the detail inside the schema

The card has no separate "why this matters" field, so the four detail-floor sentences go into the fields that exist:

| Detail-floor sentence | Where it goes |
|---|---|
| Context — what is already settled | first sentence of `question` |
| The decision — one question | second sentence of `question` |
| Blast radius — what the answer changes | third sentence of `question` |
| Recommendation, why it wins, why the alternative loses | last sentences of `question`, and the `(Recommended)` label |
| Boundary case, when the choice is subtle | one short clause in `question` |
| What each option costs or forces | that option's `description` |

A bare `question` with two bare options is not a question at the detail floor. The full bad/good example is in [completeness.md](completeness.md).

## Reading the answer shape

| Returned | Meaning | What you do |
|---|---|---|
| `selected: ["Desktop only (Recommended)"]` | The user clicked your recommendation | Record it |
| `selected: []`, `custom: "..."` | The user typed their own answer. On a single-select this **replaces** the selection | Treat `custom` as the decision |
| `selected: [...]`, `custom: "..."` | Multi-select with an extra note | Record both: the labels, plus the note |
| `selected: []`, no `custom` | Skipped via the card's skip action | Mark **open** and re-ask it once, in detail, next round. Only a second skip makes it declined |
| Tool returned an error | No question provider, or the request was rejected | Degrade to prose questions and say so — still questions, never assumptions |

The typed-answer case is not an edge case. Expect it: a free-text box in front of the user will get used, and on a single-select the UI deliberately clears `selected` so the two can never disagree.

## Batch sizing

| Boundary | Value | What to do at the boundary |
|---|---|---|
| Ready set of 1–2 | — | Ask them **as-is**. Never pad to reach 3 |
| Comfortable batch | 3–6 questions | Aim here for a normal round |
| Hard ceiling | 8 questions **per card** | Split along dependency order and keep asking in the next round |
| Options per question | 2–8 | Split the decision, or make it a free-text question |
| Options: fewer than 2 | — | Not a pick-list question. Drop `options`; ask it open |

Splitting is by the decision graph, never by whatever order the questions were generated in. Two questions that are independent can be split arbitrarily; two that are not must land in different rounds.

**One round is exactly one call.** Never chain a second card in the same round to catch questions the first card could have carried — that spends an extra submit and buys nothing. A second card is justified when the answers to the first **created** new questions, or when the completeness sweep found more ready decisions than one card can hold. The latter is a following round, not a chained card: the first answers have already come back.

Likewise, a small ready set is not a reason to wait. If one decision is ready and everything else depends on it, ask the one question. Pulling an unready question forward to fill the batch means guessing at an answer, which is the one thing batching exists to prevent.

## The sweep and the ceiling

The 8-question ceiling is a card limit, not a session limit. When the completeness sweep finds more than eight unasked decisions, ask them in dependency order across consecutive cards until the ledger has no `unasked` row.

This is the difference the ceiling must not blur:

- **Sweep cards** — the ready set was always larger than one card; each card is a round and waits for answers.
- **Chained cards** — the first card's answers have not been read; the second card is a guess dressed as a follow-up.

Never use the ceiling as a reason to close with questions still unasked. "It did not fit on one card" is not an assumption; it is the next card.

## Option wording

- The recommended option goes **first**, and its label ends with `(Recommended)`. This is the only recommendation channel the card has.
- Labels stay short — a decision, not a sentence. Put the trade-off in `description`.
- Never pad. Two honest options beat five where three are filler; a padded list is what makes people distrust the whole card.
- Enumeration only. If you cannot list the real alternatives, leave `options` off and ask open.

## When the form surface is unavailable

The tool is mounted per agent preset, and it can be absent. If `ask_user_question` is not available, or returns an error:

1. Say so in one line — "the question card is unavailable, asking in prose".
2. Ask the same frontier as numbered prose questions, each carrying the detail floor.
3. Keep the same dependency discipline. Nothing else changes. Prose questions still get answered, skipped, and re-asked; they are never converted into assumptions.

Never simulate a card. A bullet list of `○`/`☐` marks is not a form, and calling it one breaks the user's trust in every later claim about what was answered.

## What this transport must not change

The point of `grilling` is that the user thinks. A card makes answering cheap; it must not make thinking optional.

- Do not turn an open design question into a multiple choice because a card can render it.
- Do not batch a question whose options depend on an answer you have not read yet.
- Do not let the card's convenience push you past the frontier — the ceiling on a card is 8 questions, the ceiling on a round is "everything that is actually ready".
- Do not treat a submitted card as a finished interview. The close waits for the completeness ledger, not for the submit button.

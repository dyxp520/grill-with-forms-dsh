# Changelog

## 0.1.1

Close the "remaining assumptions" tail.

- New reference `assets/references/completeness.md`: the completeness sweep, the three node states (`answered` / `declined` / `unasked`), the question-detail floor, and the list of forbidden close phrasings ("尚未被问", "剩余假设", "我按此落地", "remaining assumptions", "I'll proceed with…").
- An unasked decision is now a **defect**, not a closing style. Before any close, the skill walks the whole design tree from the root and asks every `unasked` node in detail; a question skipped once is re-asked once before it counts as declined.
- Every question carries four detail sentences — settled context, the single decision, what the answer changes, and the recommendation with its reason — and every option `description` states its consequence. The 8-question ceiling is now explicitly per card, not per session: a larger sweep continues across consecutive cards.
- The decision log no longer has an "Assumptions that remain" section; it records declined questions instead.
- All four skills and the docs now share the same close: sweep → settled decisions + declined questions → one decision-log offer. No assumptions section anywhere.
- Contract tests assert that every skill links the completeness protocol and that no skill body reintroduces the old assumptions close.

## 0.1.0

First release, built for DeepSeek Harness.

- Four skills: `grilling` (shared primitive), `grill-me` (open questions, no options), `grill-with-forms` (batched question cards), `grill-with-docs` (cards plus a glossary and ADRs on disk).
- One bundled skill provider (`lib/skills.js`) serving all four from `assets/skills/`, with `resourceBase` pointing at `assets/` so every skill resolves the shared `references/*.md` by absolute path.
- Invocation policy mirrors the filesystem provider: `disable-model-invocation` and `user-invocable` in frontmatter resolve to the registry's `{ modelInvocable, userInvocable }`, so a plain-file install behaves like the bundle.
- `ask_user_question` is the only transport. No MCP server, no elicitation, no schema dependency: `dsh-mcp-client` does not implement elicitation, and DSH's question card already carries options, a recommendation badge and a free-text answer.
- Decision log (`.grill/<slug>-decisions.md`) records every confirmed answer verbatim, with `selected` / `custom` / `skipped` provenance. Offered once at the end of every session by all three entry points, written only on a yes — it needs transcription, not judgement, so it does not sit behind the heavy entry point.
- Entry skills share the card rules and the log protocol through reference files, never by loading a sibling skill — DSH refuses to load a user-invocable-only skill, and a contract test now enforces that.
- Contract tests (`test/skills.spec.mjs`) cover the skill tree, frontmatter format, catalog budget, reference resolution, stale-name rejection, invocation policy and sibling-loading.

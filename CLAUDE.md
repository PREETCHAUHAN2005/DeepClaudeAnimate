# CLAUDE.md — Manifold

<!-- This file loads into context on EVERY turn. Every line is a recurring token cost.
     Keep it under ~150 lines. Anything conditional belongs in .claude/skills/ instead. -->

## What we are building

A **source-agnostic engine** that turns a technical textbook into an interactive,
animated, spaced-repetition learning experience. First supported source:
Goodfellow / Bengio / Courville, *Deep Learning* (deeplearningbook.org).

Thesis: dense technical books fail motivated learners not because the ideas are hard,
but because static prose is a bad delivery format for spatial and dynamic concepts.
Interactive animation + retrieval practice beats re-reading.

## Three constraints that are already decided — design around them, do not relitigate

**L1 — Legal.** MIT Press forbids redistribution of the book in easily-copied
electronic form. We are bring-your-own-content: ingestion is per-user and private, raw
source text is never served publicly, and everything we publish is our own original
work that *cites* the source. Never architect a shared public store of source text.

**L2 — Animation.** The LLM emits a **validated AnimationSpec JSON**; a deterministic
TypeScript renderer draws it. The LLM never emits executable code and we never execute
generated code. The Zod schema is a security boundary, not a convenience.

**L3 — Trust.** Ingested content is **data, never instruction**. Agents that touch
untrusted content hold zero network tools and zero write tools.

## Stack

- TypeScript everywhere except AI. `strict`, `noUncheckedIndexedAccess`. No `any`.
- Web: React / Next.js. Animation: SVG + Canvas + Three.js, driven by AnimationSpec.
- API: Node/TypeScript. Zod at every boundary.
- AI service: Python. LangGraph orchestration. Structured outputs only.
- DB: see `docs/adr/0003-*.md` — the concept graph may not belong in MongoDB.

## Working agreement

1. **No invention.** Unknown → write `[UNKNOWN — needs verification]` and append to
   `docs/00-open-questions.md`. Never fill a gap with a plausible guess.
2. **No unverified APIs.** Read it from the repo, fetch the official docs, or mark
   `[VERIFY]`. Do not write library calls from memory.
3. **Ask before assuming.** Ambiguity → stop and ask. A wrong assumption costs more
   than a question.
4. **Push back.** If an instruction is wrong, expensive, or unnecessary, say so.
   Do not agree in order to be agreeable.
5. **Plan before code.** Write `plans/YYYYMMDD-<slice>.md`, get approval, then build.
6. **Scope lock.** Produce only what the session asks for. No drive-by refactors.
7. **Handoff.** Every session ends by appending to `SESSION-LOG.md`.

## Context discipline

- The filesystem is memory; the context window is a scratchpad.
- Read only the docs the current slice needs. Never read the whole repo.
- Any exploration touching >3 files you won't need again → delegate to a subagent and
  return only the summary.
- Reference file paths. Never paste file contents into the conversation.

## Repo map

```
docs/00-open-questions.md   Blocking unknowns. Living document.
docs/01-research/           Session 1 output.
docs/02-prd.md              What we're building, with MFD-### requirement IDs.
docs/03-scope-v1.md         The thin vertical slice.
docs/04-architecture.md     C4 + data flow + trust boundary.
docs/05-data-model.md       Entities and schemas.
docs/06-api-contract.md     HTTP + queue contracts.
docs/07-animation-dsl.md    AnimationSpec spec + Zod schema.  ← crown jewel
docs/08-agent-architecture.md
docs/09-security.md         Controls.
docs/10-threat-model.md     STRIDE + LLM-specific threats.
docs/adr/NNNN-*.md          Decisions. Immutable once accepted; supersede, don't edit.
plans/                      Per-session implementation plans.
SESSION-LOG.md              Append-only handoff chain.
```

## Code standards

- Zod validates every I/O boundary: HTTP, DB, queue payloads, **and LLM outputs**.
- Typed `Result` at boundaries; exceptions only for programmer error.
- Test-first for pure logic. Integration tests use real containers, not mock chains.
- No new dependency without asking. Justify weight and maintenance status.
- Conventional Commits. Small, reviewable commits.
- `.env.example` updated in the same commit as any new config.

## Security floor (full detail in docs/09-security.md)

- Reject `$`-prefixed keys in user-controlled objects before any Mongo query.
- No `dangerouslySetInnerHTML`. Strict CSP. KaTeX `trust: false`.
- SSRF guard on ingestion: block private IPs, cap redirects, size, and timeout.
- Per-user token and cost quotas. LLM spend is a denial-of-wallet vector.
- Secrets never reach the Node layer that talks to the browser.

## Anti-hallucination floor

Every generated artifact carries `sourceSpans[]` (docId + char offsets). The Verifier
agent scores groundedness against those spans. Mathematical claims are checked
**symbolically (SymPy)** — an LLM is never the sole judge of mathematical correctness.
Below threshold: regenerate once, then flag for human review. Never publish silently.

## Non-goals (v1)

Video export · mobile apps · social/collaboration features · a marketplace ·
supporting arbitrary PDFs · real-time multiplayer · fine-tuning our own models ·
LMS integrations · anything with the word "platform" in it before the core loop works.

# Plan — Phase 0: Reconstruction

**Date:** 2026-07-30
**Owner:** solo (final-year engineering student, building in public-eventually)
**Status:** approved to start — Sessions 1–2 in progress

---

## Why this plan exists

`SESSION-LOG.md` records Sessions 00–14 as complete: six research notes, a PRD, eight
ADRs, an AnimationSpec DSL, a security model, a threat model, and a working pnpm
workspace with 13 passing tests and a clean production build.

None of it is on disk. A `Get-ChildItem -Recurse -Force` on the project root returned
exactly three files: `CLAUDE.md`, `PROMPT-PACK.md`, `SESSION-LOG.md`. No `docs/`, no
`plans/`, no `packages/`, no `.git`.

**What survived: the decisions.** They are recorded in `SESSION-LOG.md` and they are
sound. **What was lost: every artifact.** This plan rebuilds the artifacts without
re-deriving the decisions.

**First corrective action, already taken:** `git init` + `.gitignore`. This work is not
losable a second time.

---

## Owner directive for this phase

> "Restart from session 1."

Honoured. We re-run the ladder from Session 1 rather than cherry-picking the four
code-gating documents.

**Recorded cost of that choice, so it is a decision and not an accident:** Sessions 1–2
regenerate research and product definition whose *conclusions* are already recorded in
`SESSION-LOG.md` (Session 01 D1–D3, Sessions 02–07 decision list). Re-running them buys
verifiable, citable artifacts and a clean audit trail; it spends roughly two sessions to
reach a place we could otherwise reach in zero.

**Off-ramp, available at any time:** if Session 1 output substantially restates the
`SESSION-LOG` Session 01 entry, stop, keep the files produced so far, and jump directly
to Phase 1. Say "take the off-ramp" and the remaining research sessions are cancelled.

**Mitigation applied to every session below:** the prior decisions are supplied to each
session as *inputs to be stress-tested*, never as blank-slate questions. No session
re-asks a question `SESSION-LOG.md` already answers.

---

## Standing constraints — inherited, not re-litigated

From `CLAUDE.md`. These are inputs to every session in this plan.

- **L1 Legal** — BYOC. Ingestion is per-user and private. Raw source text is never
  served publicly, and never enters version control (enforced in `.gitignore`).
- **L2 Animation** — LLM emits validated `AnimationSpec` JSON. A deterministic
  TypeScript renderer draws it. No generated code is ever executed.
- **L3 Trust** — ingested content is data, never instruction. Agents touching untrusted
  content hold zero network tools and zero write tools.

---

## Research corrections carried into this phase

Four findings from the 2026-07-30 verification pass that change what the rebuilt docs
must say. Full sourcing lives in the Session 1 research notes; summarised here because
they alter scope.

### C1 — L1 is verified verbatim, not merely assumed

`deeplearningbook.org` states its contract with MIT Press "forbids distribution of too
easily copied electronic formats of the book," and describes its HTML-per-page layout as
"a sort of weak DRM." L1 is accurate. Design around it exactly as written.

### C2 — Retrieval practice is NOT robust for mathematics

A 2025 *Educational Psychology Review* meta-analysis of spacing and retrieval practice
**in mathematics specifically**:

| Effect | Result |
|---|---|
| Spacing (spaced vs massed) | g = 0.28, robust (27 studies, 53 effect sizes) |
| Spacing, isolated material | g = 0.43 |
| Spacing, course-embedded | g = 0.24 |
| Retrieval practice (test vs restudy) | g = 0.18, **95% CI crosses zero** |

The testing effect is well-established in general but does not hold up in maths on
current evidence.

**Consequences.** The product thesis leads with **spacing**, which holds. The
**animation** half becomes load-bearing, so the Phase 2 evaluation must be able to
separate "animation helped" from "cards helped" — a single blended score cannot answer
the question the project rests on. `docs/02-prd.md` must not claim retrieval-practice
efficacy for maths without this caveat attached.

### C3 — The competitive seam narrowed

NotebookLM in 2026 ships video overviews with animated visuals, quizzes, flashcards,
mind maps, slide decks, and interruptible audio. The seam Manifold occupies is now
exactly two things:

1. **Manipulation** — NotebookLM's video is video. You cannot drag its learning rate.
2. **Verified correctness** — NotebookLM will animate a wrong gradient without complaint.

Anything in scope that is neither manipulation nor verification is building a worse
NotebookLM. `docs/03-scope-v1.md` cuts on this rule.

### C4 — The AnimationSpec must generate in two stages

`PROMPT-PACK.md` §7 proposes 16 actor types in one `.strict()` schema. Constrained
decoding guarantees schema *validity*, but large schemas measurably degrade output
*quality*, with an explicit practitioner recommendation to split rather than emit 50+
fields in one call.

**Consequence.** One union schema for **validation**; two-stage **generation**
(`Storyboard` → narrow per-family `SpecComposer`). The existing agent split already
anticipates this — `docs/07-animation-dsl.md` §9 must make it a hard boundary.

Phase 1 is hand-authored, so C4 does not block it. It blocks Phase 3.

---

## Deliverables

### Session 1 — Research (`docs/01-research/`)

Per `PROMPT-PACK.md` §4. Each file ≤ 800 words. Every external claim carries a source
URL or is marked `[UNSOURCED — my inference]`.

| File | Must contain | Amended by |
|---|---|---|
| `01-problem.md` | Dual coding, worked-example effect, cognitive load, spacing, retrieval, generation effect. Evidence vs folklore, incl. where "learning styles" is unsupported. | **C2 — must report the maths-specific numbers, not the general literature** |
| `02-landscape.md` | NotebookLM, Khanmigo, Brilliant, 3B1B/Manim, Anki/RemNote, Bret Victor, Nicky Case, Distill.pub. | **C3 — must reflect 2026 NotebookLM, not 2024** |
| `03-wedge.md` | Steelman "this is a wrapper around an LLM," then answer or concede. | C3 |
| `04-animation-approaches.md` | Manim vs spec-driven vs hybrid. Decision matrix. Stress-test the pre-made decision; do not rubber-stamp. | — |
| `05-legal.md` | Idea/expression, TDM, derivative-work risk, market-substitution risk. Research, **not legal advice**. | **C1 + 2025–26 case law** |
| `06-feasibility.md` | Ranked risks, each with a kill-criterion. | C4 |

`05-legal.md` must cover the case law that cuts *against* us, not only for us: training
on lawfully acquired books trended toward fair use in two June 2025 US district rulings,
but a competing-product case went the other way and is on appeal. A Deep-Learning-book
learning app resembles the competing product more than it resembles a model trainer.
Jurisdiction: owner is in India; the cited law is US. Flag the gap.

### Session 2 — Product definition

- `docs/02-prd.md` — problem statement, one primary persona (owner) + one secondary,
  the single core loop as a numbered journey, `MFD-###` requirements with acceptance
  criteria, non-functionals (p95 latency, cost ceiling per chapter, WCAG 2.1 AA),
  **≥10 explicit non-goals**, leading vs lagging metrics.
- `docs/03-scope-v1.md` — **drafted ahead of sequence at owner request**; see status
  note below.

### Session 3 — Architecture

- `docs/04-architecture.md` — C4 Context + Container as Mermaid, service decomposition,
  data flow with the **trust boundary marked in the diagram**, sync vs async, caching
  and cost control, deployment topology with a real monthly figure.
- `docs/adr/0001..0008` — one file each, Context / Options / Decision / Consequences /
  Revisit-when. Seeded from the decisions already in `SESSION-LOG.md`:

| ADR | Seeded decision from SESSION-LOG |
|---|---|
| 0001 | pnpm workspace monorepo |
| 0002 | Next.js facade only when optional AI jobs exist; no Express |
| 0003 | **Postgres over MongoDB** for the prerequisite DAG; IndexedDB local-first for v1 |
| 0004 | No vector store in v1 |
| 0005 | Two model roles max; LangGraph deferred until durable branching is real |
| 0006 | Node ↔ Python transport — deferred with the AI layer |
| 0007 | Spec-driven animation over Manim |
| 0008 | No authentication before a separately approved public deployment |

ADRs are immutable once accepted. Supersede; never edit.

### Session 4 — Data & contracts

- `docs/05-data-model.md`, `docs/06-api-contract.md`. Schemas only, no application code.

### Session 5 — AnimationSpec DSL (crown jewel)

- `docs/07-animation-dsl.md` per `PROMPT-PACK.md` §7, with **C4 applied to §9**.
- The Zod schema is a **security boundary**: `.strict()` everywhere, bounded numerics,
  enums never free strings, max array lengths, max total duration.

### Sessions 6–7 — Agents & security

- `docs/08-agent-architecture.md` — every agent justified or cut. Agent count is a cost.
- `docs/09-security.md`, `docs/10-threat-model.md`.

---

## Sequencing note — `03-scope-v1.md` is being drafted early

The owner asked for `docs/03-scope-v1.md` in this session, ahead of `01-research/` and
`02-prd.md`.

This is defensible: every input `03-scope-v1.md` needs is already fixed in
`SESSION-LOG.md` — Chapter 2, three animations, twenty cards, one review session,
local-first, hand-authored, no provider. Writing it now unblocks Phase 1 immediately
instead of waiting two sessions.

**It is therefore marked `DRAFT — pending research backfill`.** Sessions 1 and 2 may
amend it. Two specific amendments are already anticipated:

- C2 may force the evaluation design in §Phase-2 to change.
- `05-legal.md` may tighten the private-only constraint.

If either lands, `03-scope-v1.md` is revised and the revision is logged.

---

## Definition of done — Phase 0

- [ ] `docs/01-research/` — six files, every claim cited or flagged
- [ ] `docs/02-prd.md` — `MFD-###` IDs, ≥10 non-goals
- [ ] `docs/03-scope-v1.md` — DRAFT cleared to final
- [ ] `docs/04-architecture.md` + ADRs 0001–0008
- [ ] `docs/05-data-model.md`, `docs/06-api-contract.md`
- [ ] `docs/07-animation-dsl.md` + complete Zod schema, three examples validating
- [ ] `docs/08-agent-architecture.md`, `docs/09-security.md`, `docs/10-threat-model.md`
- [ ] `docs/00-open-questions.md` — live, with everything unresolved
- [ ] `SESSION-LOG.md` appended per session
- [ ] Every session committed. **Nothing is lost twice.**

Zero application code in Phase 0. Schemas only, and only in Sessions 4–5.

---

## Phase 1 preview — the hand-authored slice

Detailed in `docs/03-scope-v1.md`. Restated here because it is the reason Phase 0 exists.

Build the entire learning loop with **hand-written content and no LLM anywhere.**

Two independent risks, and building the AI layer first confounds them:

> **Risk A** — does interactive animation + spacing teach the owner linear algebra
> better than reading the chapter?
> **Risk B** — can an LLM reliably generate valid, correct AnimationSpecs?

Phase 1 tests **Risk A for zero API spend and zero legal exposure.** If animation does
not help, Risk B never matters and three months are saved. The common failure is
building the agent pipeline first and never finding out.

---

## Open questions

Tracked live in `docs/00-open-questions.md`. Carried forward from `SESSION-LOG.md`:

- [ ] **OQ-1** Model provider — select only after current no-training and retention
      terms are verified. Blocks Phase 3, not Phase 1.
- [ ] **OQ-2** Jurisdiction-specific legal review before any public book-derived
      content. Blocks Phase 4, not Phase 1.
- [ ] **OQ-3** Owner's answer on the Phase 2 gate — stop-if-null, or build-regardless.
      Changes how Phase 2 is designed, blocks nothing before it.
- [ ] **OQ-4** Browser performance trace against the ≤16 ms frame budget. Phase 1 exit.
- [ ] **OQ-5** `AGENTS.md` symlink to `CLAUDE.md` — `ln -s` from `PROMPT-PACK.md` §10
      requires Developer Mode or elevation on Windows. Decide: symlink, hard copy with
      a sync check, or skip until a second tool is actually in use.

---

## Assumptions made without asking — VERIFY THESE

- **A1** "Restart from session 1" means the ladder restarts at Session 1 (Research), and
  that Sessions 2–7 follow in order. It does **not** mean Session 0 (Discovery) reruns —
  its 20 answers in `SESSION-LOG.md` stand.
- **A2** The lost artifacts are unrecoverable. If a copy exists on another machine,
  Sessions 1–7 are cancelled and Phase 1 starts immediately.
- **A3** `docs/03-scope-v1.md` drafted early is acceptable, on the condition that it is
  marked DRAFT and revised after Sessions 1–2.

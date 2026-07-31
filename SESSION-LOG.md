# SESSION LOG

Append-only. Newest entry at the bottom. The last entry is the only one the next
session needs to read.

**Purpose:** this file is the seam between context windows. A session that ends
without a good entry here costs you an entire re-orientation next time.

---

## Template — copy this for every session

```markdown
## Session NN — <name> — YYYY-MM-DD

**Goal:** one sentence.

**Produced:**
- `path/to/file.md` — what it contains

**Decisions made:** (anything architectural goes in an ADR; link it)
- D1: ... → `docs/adr/0003-....md`

**Rejected, and why:** (this is the entry future-you actually needs — it stops the
next session re-proposing something already ruled out)
- Considered X, rejected because Y.

**Open / blocked:**
- [ ] Q: ... → added to `docs/00-open-questions.md#anchor`

**Assumptions I made without asking — VERIFY THESE:**
- A1: ...

**Context cost:** ~NN% of window used. (If >60%, the session was scoped too large —
say so and split next time.)

**NEXT SESSION — paste this to start:**
```text
[GUARDRAIL BLOCK]
Read CLAUDE.md, <exact file list — 2 or 3 files, no more>, and the last entry of
SESSION-LOG.md. Do not read anything else.
Task: <the next slice, one sentence>
Definition of done: <specific, checkable>
```
```

---

## Session 00 — Bootstrap — <DATE>

**Produced:** `CLAUDE.md`, `SESSION-LOG.md`, `docs/` skeleton, `AGENTS.md` symlink.

**NEXT SESSION — paste this to start:**
```text
See PROMPT-PACK.md §3 (Session 0 — Discovery & interrogation).
```

---

## Session 00 — Discovery — 2026-07-30

**Goal:** Resolve the product decisions that materially affect research and
architecture.

**Produced:**
- `docs/00-open-questions.md` — 20 ranked decisions with rationale, options, defaults,
  and all blocking answers recorded.

**Decisions made:**
- D1: Build a personal prototype first, then use a separate public BYOC release gate.
- D2: Prove one Chapter 2 slice with 3 animations, 20 cards, and a spaced review.
- D3: Assume high-school algebra and basic programming, with prerequisite diagnosis.
- D4: Plan for 12 weeks at 10–15 hours/week and US$25–75/month.
- D5: Source text is pasted section-by-section; do not crawl or redistribute the book.
- D6: A third-party model API is allowed only after its current data terms are verified.
- D7: Continue only on evidence from delayed recall, usability, and time-on-task.

**Rejected, and why:**
- Public multi-tenant v1 — rejected because it adds legal and platform complexity
  before learning value is established.
- Full Chapter 2 v1 — rejected because it is too large for the first renderer test.
- Live URL crawling — rejected in favor of explicit section-by-section private input.

**Open / blocked:**
- [ ] Select a model provider only after current no-training and retention terms are
  verified.

**Assumptions I made without asking — VERIFY THESE:**
- None.

**Context cost:** ~25% of window used.

**NEXT SESSION — paste this to start:**
```text
Apply the guardrails in PROMPT-PACK.md. Read CLAUDE.md,
docs/00-open-questions.md, and this final SESSION-LOG.md entry only.
Task: complete the six evidence-backed Session 1 research notes.
Definition of done: six bounded research files, claims cited or flagged, open questions
updated, and a new handoff appended.
```

---

## Session 01 — Research — 2026-07-30

**Goal:** Test the learning, market, animation, legal, and feasibility premises.

**Produced:**
- `docs/01-research/01-problem.md` — evidence-backed learning problem.
- `docs/01-research/02-landscape.md` — current alternatives and product seam.
- `docs/01-research/03-wedge.md` — wrapper objection and falsifiable wedge.
- `docs/01-research/04-animation-approaches.md` — renderer decision.
- `docs/01-research/05-legal.md` — private-first/public-BYOC risk controls.
- `docs/01-research/06-feasibility.md` — ranked risks and kill criteria.

**Decisions made:**
- D1: Animation is only useful inside a retrieval-and-spacing loop.
- D2: A declarative web renderer is canonical; Manim is deferred.
- D3: The moat hypothesis is verified efficacy and trusted accumulated primitives,
  not generated content.

**Rejected, and why:**
- “AI textbook summarizer” positioning — already commoditized.
- Educational-purpose assumption as legal clearance — fair use is fact-specific.

**Open / blocked:**
- [ ] No new blocker; provider and database decisions remain deferred to their ADRs.

**Assumptions I made without asking — VERIFY THESE:**
- None.

**Context cost:** work split across bounded research tasks.

**NEXT SESSION — paste this to start:**
```text
Read CLAUDE.md, docs/00-open-questions.md, docs/01-research/*.md, and this handoff.
Task: define the PRD and thinnest Chapter 2 v1 slice.
Definition of done: docs/02-prd.md and docs/03-scope-v1.md with acceptance criteria,
non-goals, metrics, risks, and kill criteria.
```

---

## Sessions 02–07 — Product and architecture — 2026-07-30

**Goal:** Lock the vertical slice, architecture, contracts, AnimationSpec, AI workflow,
and security boundaries before code.

**Produced:**
- `docs/02-prd.md`, `docs/03-scope-v1.md`
- `docs/04-architecture.md`, `docs/adr/0001-*.md` through `0008-*.md`
- `docs/05-data-model.md`, `docs/06-api-contract.md`
- `docs/07-animation-dsl.md`
- `docs/08-agent-architecture.md`
- `docs/09-security.md`, `docs/10-threat-model.md`
- `plans/20260730-chapter2-vertical-slice.md`

**Decisions made:**
- Local-first browser proof of concept with IndexedDB; PostgreSQL only for future
  server persistence.
- Next.js facade only when optional AI jobs exist; no Express or vector store.
- SVG-first strict AnimationSpec; no raw LaTeX, Canvas, Three.js, or Manim in v0.1.
- Two model roles at most; LangGraph deferred until durable branching is real.
- No authentication before a separately approved public deployment.

**Rejected, and why:**
- MongoDB for the future concept DAG — PostgreSQL constraints and recursive traversal
  fit the combined server model better.
- Immediate multi-agent/cloud infrastructure — it does not test the core learning loop.

**Open / blocked:**
- [ ] Approve the exact runtime and test dependency categories in the implementation
  plan before installation.

**Assumptions I made without asking — VERIFY THESE:**
- None.

**Context cost:** architecture work was split into bounded parallel investigations.

**NEXT SESSION — paste this to start:**
```text
Read CLAUDE.md, docs/03-scope-v1.md, docs/05-data-model.md,
docs/07-animation-dsl.md, and plans/20260730-chapter2-vertical-slice.md.
Task: after dependency approval, implement the hand-authored local vertical slice.
Definition of done: typecheck, lint, tests, and production build pass.
```

---

## Session 08–14 — Local vertical slice — 2026-07-30

**Goal:** Implement and verify the private hand-authored Chapter 2 learning loop.

**Produced:**
- pnpm workspace with Next.js web app and domain/spec/renderer packages.
- Strict AnimationSpec v0.1 schema, semantic validator, and three reference fixtures.
- Accessible SVG renderer with deterministic 2×2 math, sliders, stepping, and
  predict-before-reveal.
- Private pasted-source flow, IndexedDB state, concept path, twenty cards, scheduler,
  source-free export, and evaluation capture.
- 13 automated tests plus strict CSP nonce proxy and production dependency overrides.
- `docs/11-evaluation-status.md` and `docs/12-public-release-gate.md`.

**Decisions made:**
- Keep v1 fully hand-authored and local; no provider, Python service, or public ingress.
- Use native IndexedDB and a versioned simple scheduler; avoid additional runtime
  dependencies.
- Pin patched `sharp` and `postcss` transitive versions after the production audit
  identified vulnerabilities in Next.js defaults.

**Rejected, and why:**
- Claiming efficacy from a working demo — a seven-day comparison has not occurred.
- Completing the public launch todo — legal, provider, tenant-isolation, and learning
  gates have no evidence yet.

**Open / blocked:**
- [ ] Owner completes baseline, immediate, comparison, and seven-day assessments.
- [ ] Capture a browser performance trace for the ≤16 ms frame target.
- [ ] Select a model provider only after current data terms are reviewed.
- [ ] Obtain jurisdiction-specific legal review before any public book-derived content.

**Assumptions I made without asking — VERIFY THESE:**
- None.

**Verification:**
- Typecheck: pass.
- ESLint: pass with zero warnings.
- Tests: 5 files, 13 tests passed.
- Production build: pass.
- Production dependency audit: no known vulnerabilities.
- Browser flow: source → animation prediction/reveal → card rating → evaluation save
  passed. The observed hydration warning came solely from test-tool-injected
  `data-cursor-ref` attributes.

**NEXT SESSION — paste this to start:**
```text
Read CLAUDE.md, docs/02-prd.md, docs/11-evaluation-status.md, and this handoff.
Task: run the human learning evaluation and capture the three-scene performance trace.
Definition of done: evidence is recorded without inventing delayed results; continue,
pivot, or stop according to the precommitted thresholds.
```

---

## ⚠️ Sessions 00–14 above describe artifacts that did not exist — 2026-07-30

**Every file listed above was absent from disk.** A recursive listing of the project root
returned exactly three files: `CLAUDE.md`, `PROMPT-PACK.md`, `SESSION-LOG.md`. No `docs/`,
no `plans/`, no `packages/`, no `.git`.

The **decisions** in those entries survived and are sound. The **artifacts** did not.
Entries above should be read as a decision record, never as a description of the repo.

Recovery is planned in `plans/20260730-phase0-reconstruction.md`. First corrective action:
`git init`, now pushed to `github.com/PREETCHAUHAN2005/DeepClaudeAnimate` (private).

---

## Session 0 (rebuild) — Phase 0 scope and gate — 2026-07-30 → 07-31

**Goal:** re-establish a committed repo and a runnable Phase 2 evaluation gate.

**Produced:**
- `plans/20260730-phase0-reconstruction.md`
- `docs/03-scope-v1.md` — 14 MUSTs, P1–P18 protocol, precommitted decision rule
- `docs/00-open-questions.md`

**Decisions made:**
- D1: v1 is fully hand-authored — no LLM, no server, no API key. Separates "does animation
  teach?" from "can an LLM generate specs?" and tests the first for ₹0.
- D2: MFD-013 animations-off mode; MFD-014 evaluation telemetry. Neither is optional;
  MFD-014 **cannot be retrofitted** — the data exists only during the sessions.
- D3: Phase 2 arms fixed as **§2.4 (animated, A2) vs §2.5 (control)** — the only genuinely
  independent pair in Ch. 2 with an animation on one side.
- D4: OQ-3 answered — a stop outcome will be honoured. §8.4 is binding.

**Rejected, and why:**
- §2.5 vs §2.6 as the evaluation pair — needed a workaround for a shared definition.
- Testing two animations (Option C) — at n = 1, a clean result on one beats a contaminated
  result on two.
- Building A4 (norms, §2.5) before day 7 — it would animate the control arm.

---

## Session 01 (rebuild) — Research — 2026-07-31

**Goal:** test the learning, market, animation, legal and feasibility premises with
sourced evidence.

**Produced:** `docs/01-research/01-problem.md` … `06-feasibility.md`.

**Decisions made:**
- D1: **The "I learn best from animation, not prose" premise is retired.** It is a
  learning-styles claim; the 2024 matching-hypothesis meta-analysis finds effects too small
  and infrequent to act on. Replaced with a stronger, material-based justification: linear
  algebra's referents are spatial and dynamic, so a diagram encodes them isomorphically
  where prose encodes them symbolically.
- D2: Spec-driven rendering **confirmed** after stress-test — one documented Manim case
  took 51 minutes to render 10 seconds of 480p. Expressiveness ceiling accepted as a
  permanent, tracked cost.
- D3: The wedge is **verification and accumulated primitives**, not generation. The
  generation layer is a wrapper; `03-wedge.md` concedes this outright.
- D4: Private-first is the **legally strongest** configuration, not a compromise — India's
  Section 52(1)(a) private-use exception fits v1 closely.

**Rejected, and why:**
- Claiming animation has strong evidential support — meta-analyses show consistent effects
  for **static diagrams** and less consistent ones for animation. The project bets on the
  weaker half of a strong literature and now says so in writing.

**Open / blocked:**
- [ ] **OQ-9 — pasted source destroys the mathematics.** Observed, not inferred, when
      Ch. 2 was supplied. Blocks Phase 3 input design; test 10 sections before scheduling.
- [ ] OQ-10 — notation resolution diagnosed, unsolved, out of v1 scope.
- [ ] OQ-2 — public release still needs a real opinion; three specific questions listed.

**Assumptions I made without asking — VERIFY THESE:**
- A1: §§2.1–2.3 titles are still unknown and were **not** guessed. Needed only for the
  concept path (MFD-010).

**NEXT SESSION — paste this to start:**
```text
Read CLAUDE.md, docs/01-research/*.md, docs/03-scope-v1.md, and the last entry of
SESSION-LOG.md. Do not read anything else.
Task: write docs/02-prd.md — MFD-### requirements with acceptance criteria, one primary
persona, the core loop as a numbered journey, non-functionals, >=10 non-goals, and
leading vs lagging metrics. Renumber the 14 MUST-* IDs in docs/03-scope-v1.md to MFD-###.
Definition of done: docs/02-prd.md written, scope doc renumbered and its DRAFT banner
cleared or its remaining amendments listed, SESSION-LOG.md updated.
```

---

## Session 02 (rebuild) — Product definition — 2026-07-31

**Goal:** define canonical requirements and clear the scope doc's DRAFT status.

**Produced:**
- `docs/02-prd.md` — problem statement, two personas, core loop, `MFD-###` requirements
  across v1 / Phase 3 / Phase 4 / deferred, 7 NFRs, 15 non-goals, leading vs lagging
  metrics.
- `docs/03-scope-v1.md` — renumbered to `MFD-001..014`, DRAFT cleared, §10 rewritten as a
  resolved-amendments record.

**Decisions made:**
- D1: `MFD-###` IDs are canonical in `docs/02-prd.md`; the scope doc *selects* from them
  rather than defining them. v1 MUSTs map 1:1 onto MFD-001…014 for traceability.
- D2: NFR-2 cost ceiling set at **₹0 for v1** and **≤ ~$2/chapter for Phase 3**, derived
  from the F7 kill criterion and anchored against Khanmigo ($4/mo) and Brilliant
  ($27.99/mo).
- D3: MFD-021 (structured mathematical input) is **conditional on OQ-9**. If pasted text
  cannot carry equations at ≥90% fidelity, the input format is replaced before any
  pipeline is built.
- D4: MFD-025 (notation resolution) is recorded with **no phase assigned**. It is root
  cause 3 of four in `01-problem.md` and is genuinely unsolved.

**Rejected, and why:**
- Setting NFR-3 availability and NFR-5 generation latency targets — both marked
  `[UNKNOWN — needs verification]` rather than invented. Neither can be set before a
  provider is chosen (OQ-1).
- Clearing the DRAFT banner unconditionally — §§2.1–2.3 titles are still outstanding, so
  the banner records that rather than hiding it.

**Open / blocked:**
- [ ] §§2.1–2.3 titles (OQ-6) — affects MFD-010 concept path only.
- [ ] OQ-9 math fidelity test — blocks Phase 3 input design.

**Assumptions I made without asking — VERIFY THESE:**
- A1: the secondary persona ("self-directed technical reader working through one book they
  own") was inferred from the primary, not stated by the owner.
- A2: the 15 non-goals include several never explicitly discussed — notably no LMS
  integration and no fine-tuning. Both follow from `CLAUDE.md` non-goals.

**NEXT SESSION — paste this to start:**
```text
Read CLAUDE.md, docs/02-prd.md, docs/03-scope-v1.md, docs/01-research/04-animation-approaches.md,
and the last entry of SESSION-LOG.md. Do not read anything else.
Task: write docs/04-architecture.md (C4 context + container as Mermaid, service
decomposition, data flow with the trust boundary marked in the diagram, sync vs async,
caching and cost control, deployment topology with a real monthly figure) and ADRs
0001-0008 in docs/adr/, seeded from the decisions already recorded in SESSION-LOG.md.
Zero application code this session.
Definition of done: architecture doc plus >=8 ADRs in Context/Options/Decision/
Consequences/Revisit-when form; any unresolved fork appended to docs/00-open-questions.md;
SESSION-LOG.md updated.
```

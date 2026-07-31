# 02 — Product Requirements

Canonical home of `MFD-###` requirement IDs. `docs/03-scope-v1.md` selects which of these
v1 delivers; this document defines them.

---

## 1. Problem statement

Readers with adequate mathematical preparation stop partway through dense technical
textbooks. Four mechanisms are identified in `docs/01-research/01-problem.md`: dynamic
spatial objects are encoded as static linear prose; there is no retrieval schedule, so
material decays between sessions; notation defined earlier becomes unresolvable locally;
and the reader receives no signal about whether they understood. Manifold addresses the
first, second, and fourth. It does not address the third.

---

## 2. Personas

**Primary — the owner.** Final-year engineering student, India. Self-directed, works alone,
10–15 hours/week. Has legal access to the source. High prior knowledge in programming,
moderate in linear algebra. Wants retention, not completion.

Consequence for design: **not a novice.** The expertise reversal effect
(`01-problem.md`) means scaffolding redundant with existing knowledge becomes extraneous
load. Predict-then-reveal is defensible; step-by-step hand-holding is not.

**Secondary — the self-directed technical reader.** Working through one specific book they
own, alone, for retention. Same properties, different book.

**Explicitly not a persona:** classroom teachers, students following an assigned syllabus,
absolute beginners, or anyone who does not already own the source.

---

## 3. The core loop

One journey. If a step is missing, the product does not exist.

1. Reader supplies one section through a **private, local-only** input.
2. The system presents a **concept path** — an ordered prerequisite chain for that section.
3. The reader opens a concept and receives an **original explanation** (ours, citing
   chapter and concept — never the source's prose) and its **animation**.
4. The animation is **manipulable**: drag a parameter, scrub the timeline, step beats.
5. Before the reveal, a **predict-then-reveal** gate requires a committed answer.
6. The reader reviews **cards** scheduled by a spaced-repetition scheduler.
7. Ratings persist. The next session's due set reflects them.
8. The reader exports a **source-free** record of the session.

Steps 4 and 5 are the product. Steps 1–3 and 6–8 are table stakes that NotebookLM already
covers (`docs/01-research/02-landscape.md`).

---

## 4. Functional requirements

### v1 — delivered by `docs/03-scope-v1.md`

Acceptance criteria live in the scope document; IDs are canonical here.

| ID | Requirement |
|---|---|
| **MFD-001** | `AnimationSpec` v0.1 Zod schema, `.strict()` throughout — the security boundary |
| **MFD-002** | Deterministic SVG renderer; no `eval`, no `new Function`, no `dangerouslySetInnerHTML` |
| **MFD-003** | Three hand-authored fixtures A1–A3 |
| **MFD-004** | `parameterSlider` + `stepScrubber` |
| **MFD-005** | `predictThenReveal` gate |
| **MFD-006** | Private paste-in flow; source never leaves the browser |
| **MFD-007** | Deterministic geometric sanity check |
| **MFD-008** | 20 cards + scheduler + review UI |
| **MFD-009** | Source-free evaluation export |
| **MFD-010** | Concept path, 5–8 nodes |
| **MFD-011** | WCAG 2.1 AA on the review loop |
| **MFD-012** | Typecheck, lint, tests, production build clean |
| **MFD-013** | Animations-off mode (Phase 2 Arm B) |
| **MFD-014** | Evaluation telemetry — timing and interaction counts |

### Phase 3 — gated on the Phase 2 result

| ID | Requirement |
|---|---|
| **MFD-015** | FSRS-6 scheduler replaces the v1 simple scheduler |
| **MFD-016** | Two-stage generation: `Storyboard` → per-family `SpecComposer` (correction C4) |
| **MFD-017** | Symbolic verification via SymPy. **An LLM is never the sole judge of mathematical correctness.** |
| **MFD-018** | Every generated artifact carries `sourceSpans[]`; groundedness scored against them, with a publish threshold |
| **MFD-019** | Untrusted-content envelope; capability separation — content-touching agents hold zero network and zero write tools |
| **MFD-020** | Per-user token and cost quotas (denial-of-wallet control) |
| **MFD-021** | Structured mathematical input, **conditional on OQ-9**. If pasted text cannot carry equations at ≥90% fidelity, text paste is replaced before any pipeline is built. |

### Phase 4 — gated on OQ-2 legal review

| ID | Requirement |
|---|---|
| **MFD-022** | BYOC ingestion with SSRF guard: private IP blocking, redirect cap, size cap, timeout |
| **MFD-023** | AuthN/AuthZ and tenant isolation |
| **MFD-024** | Documented deletion path and data export on request |

### Deferred — no phase assigned

| ID | Requirement |
|---|---|
| **MFD-025** | Notation and symbol resolution across sections (OQ-10). Diagnosed in `01-problem.md` as root cause 3. **Unsolved. Never claim otherwise.** |

---

## 5. Non-functional requirements

| ID | Requirement | Target | Phase |
|---|---|---|---|
| **NFR-1** | Interaction latency | p95 ≤ 16 ms frame while a slider is dragged | v1 |
| **NFR-2** | Cost per chapter | **₹0 in v1** (no provider). Phase 3 ceiling **≤ ~$2/chapter** after caching and model tiering | v1 / 3 |
| **NFR-3** | Availability | v1 is local-first with no server — not applicable. Phase 4 target `[UNKNOWN — needs verification]` | 4 |
| **NFR-4** | Accessibility | WCAG 2.1 AA on the review loop; `prefers-reduced-motion` respected | v1 |
| **NFR-5** | Generation latency | `[UNKNOWN — needs verification]` — cannot be set before a provider is chosen (OQ-1) | 3 |
| **NFR-6** | Privacy | Source text never in version control, never in an export, TTL-expired after derivation | v1 |
| **NFR-7** | Security floor | `CLAUDE.md` §Security floor + `docs/09-security.md` in full | all |

NFR-2's Phase 3 ceiling is derived from the F7 kill criterion in
`docs/01-research/06-feasibility.md`, anchored against Khanmigo at $4/month and Brilliant
at $27.99/month. Exceeding it means the public product is not viable at any credible price.

---

## 6. Non-goals

Aggressive by design. Each is a thing a reasonable person would suggest, and each is out.

1. **Any LLM call in v1.** No provider, no API key, no server.
2. **Serving the source text.** Ever, in any form, to anyone. This is settled law and
   contract, not a product tradeoff (`05-legal.md`).
3. **Public deployment before OQ-2.** Private-first is the legally strongest position
   available, not a compromise.
4. **Rebuilding spaced repetition.** FSRS-6 exists and is better than anything we would
   write. Card *generation* is the unsolved problem; scheduling is not.
5. **Manim, in any form, in v1.** 51 minutes for 10 seconds of 480p settles it.
6. **Executing generated code.** No sandbox is a substitute for not doing it.
7. **Being a better NotebookLM.** Summaries, audio overviews, mind maps and study guides
   are commoditised and free. Anything that is not manipulation or verification is cut.
8. **Chapters other than 2, in v1.**
9. **Arbitrary PDFs.** One source format, done properly.
10. **Video export.** The output is interactive by definition; rendering it to video
    deletes the only differentiator.
11. **Mobile apps, collaboration, sharing, social features, a marketplace.**
12. **Multi-user anything** before the single-user loop is proven to teach.
13. **Fine-tuning a model.**
14. **LMS integration.**
15. **The word "platform"** before the core loop works.

---

## 7. Success metrics

### Leading — observable during v1 and Phase 2

| Metric | Source | Why it matters |
|---|---|---|
| Slider drags per animated concept | MFD-014 | Decides row 2 of the §8.4 decision rule |
| Predict-then-reveal completion rate | MFD-005 | Whether the retrieval moment actually happens |
| Time on task, per arm | MFD-014 | A win costing 3× the time is not a win |
| Card review adherence, days 1–6 | MFD-008 | Spacing is the mechanism with the best evidence |
| Protocol violations logged | §8.1 P14 | A recorded violation is recoverable; a hidden one is not |

### Lagging — observable at day 7 and later

| Metric | Why it matters |
|---|---|
| **Delayed recall delta, Arm A − Arm B** | **The gate.** Everything else is instrumentation. |
| Transfer-item score specifically | The only items testing understanding rather than familiarity |
| Cost per chapter (Phase 3) | NFR-2 |
| Groundedness pass rate (Phase 3) | MFD-018 |

### The trap

**Leading metrics cannot substitute for the lagging one.** High slider usage, perfect
review adherence, and enthusiastic engagement, combined with zero recall delta, is
**failure** — specifically §8.4 row 3, "engaging but not effective." It is the outcome most
likely to be misread as partial success, because every dashboard will look green.

The leading metrics exist to explain *why* the lagging metric moved. They are not evidence
that it did.

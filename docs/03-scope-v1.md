# Scope — v1

> **STATUS: ACTIVE — research backfill complete 2026-07-31.**
> Drafted ahead of sequence to unblock Phase 1; Sessions 1 and 2 have since run and the
> anticipated amendments are resolved in §10. Requirement IDs are now `MFD-###`, defined
> canonically in `docs/02-prd.md`.
>
> One input remains outstanding: **§§2.1–2.3 titles** (OQ-6). They affect only the concept
> path (MFD-010), not the animations or the evaluation arms.

---

## 1. The thesis this slice must prove

> Interactive, manipulable animation plus spaced retrieval teaches dense technical
> material better than reading the same material.

v1 is the **thinnest end-to-end artifact that can falsify that sentence.** It is not a
demo, not a portfolio piece, and not a product. It is an experiment with a UI.

**v1 contains no LLM, no API key, no network call, and no server.** This is the central
scoping decision and §2 defends it.

---

## 2. Why v1 is hand-authored

There are two independent risks, and building the AI layer first confounds them:

| | Risk | Cost to test | Cost if untested and false |
|---|---|---|---|
| **A** | Does animation + spacing teach *the owner* linear algebra better than reading? | ~3 weeks, ₹0 | 3 months building a pipeline for content nobody learns from |
| **B** | Can an LLM reliably emit valid, mathematically correct AnimationSpecs? | ~4 weeks + API spend | Rework of the generation layer only |

Risk A is upstream of Risk B. If animation does not help, **Risk B never matters.**

So v1 hand-writes three AnimationSpecs and twenty cards. That is perhaps two days of
content authoring, and it buys a clean answer to Risk A with:

- **zero API spend** — no provider selection needed, which is still open (`OQ-1`)
- **zero legal exposure** — no ingestion, no crawling, nothing leaves the machine
- **zero hallucination confound** — if a concept is explained badly, that is the
  pedagogy's fault, not the model's, and the experiment stays interpretable

The common failure mode in this project category is building the agent pipeline first
and never discovering the loop does not work. v1 exists specifically to avoid it.

**A hand-authored spec is also the renderer's acceptance test.** If a human cannot
express "a matrix is a function" in the DSL, an LLM certainly cannot. Authoring the
three fixtures by hand is how the DSL earns the right to exist.

---

## 3. Chapter selection

**Chapter 2, Linear Algebra.** `contents/linear_algebra.html` on deeplearningbook.org.

Defended against the obvious alternative:

| | Ch. 2 Linear Algebra | Ch. 6 Deep Feedforward Networks |
|---|---|---|
| Prerequisites | None | Ch. 2–5 |
| Visual density | Very high — every object is geometry | Moderate — mostly graph topology |
| Renderer showcase | A matrix acting on a basis is the single best 2D animation available | Backprop is a DAG walk; less spatial |
| Self-containment | Complete | Depends on probability, numerical methods |
| Failure attribution | If learning fails, it is the method | Confounded by missing prerequisites |

Ch. 6 is more impressive. Ch. 2 is more *falsifiable*, and v1 is an experiment. A slice
whose failure cannot be attributed is a wasted slice.

Ch. 2 also has the highest ceiling for the manipulation differentiator (§4, C3): linear
transformations are continuous in their parameters, so a slider is not decoration — it
is the pedagogy.

### 3.1 Confirmed section structure

`[CONFIRMED 2026-07-31 — owner]` Supplied by the owner from their own copy via the
private paste path. The book was **not crawled** (`SESSION-LOG.md` D5). Only section
numbers and titles are recorded here — structural facts. **No source text from the
chapter is stored in this repository, in any file, at any point.**

| § | Title | Depends on | Notes |
|---|---|---|---|
| 2.1 | `[VERIFY — owner]` | — | not supplied |
| 2.2 | `[VERIFY — owner]` | — | not supplied |
| 2.3 | `[VERIFY — owner]` | — | not supplied |
| 2.4 | Linear Dependence and Span | 2.3 | column space, linear independence, singular matrices |
| 2.5 | Norms | — | L¹ / L² / L^∞ / Frobenius |
| 2.6 | Special Kinds of Matrices and Vectors | 2.5 (unit vector uses ‖x‖₂) | diagonal, symmetric, orthogonal |
| 2.7 | Eigendecomposition | 2.6 | includes **Figure 2.3**, unit circle distorted by A |
| 2.8 | Singular Value Decomposition | 2.7 | |
| 2.9 | The Moore-Penrose Pseudoinverse | 2.8 | |
| 2.10 | The Trace Operator | — | short; largely self-contained |
| 2.11 | The Determinant | 2.7 (product of eigenvalues) | volume expansion/contraction |
| 2.12 | Example: Principal Components Analysis | 2.5, 2.7, 2.10, 2.11 | capstone; depends on most of the chapter |

Sections 2.1–2.3 were not in the supplied material and are **not guessed**
(`CLAUDE.md` rule 1). They are tracked in `docs/00-open-questions.md` under OQ-6.

### 3.2 What the confirmed structure revealed

**Chapter 2 is a dependency chain, not a set of independent sections.**
2.5 → 2.6 → 2.7 → 2.8 → 2.9, with 2.12 depending on most of the chapter. Only 2.10 is
substantially free-standing, and it is much shorter than the others.

This directly affects Phase 2 protocol step **P1**, which requires two sections
"neither a prerequisite of the other." That pair is harder to form here than assumed
when §8 was written. Tracked as **OQ-8**; see §8.1, note under P1–P6.

It does **not** affect the choice of Chapter 2 — the chain is a property of the
material, and any chapter worth teaching will have one.

---

## 4. The cut rule

Research correction **C3**: NotebookLM 2026 ships video overviews with animated visuals,
quizzes, flashcards, mind maps, and slide decks. The seam Manifold occupies is exactly
two things:

1. **Manipulation** — you can grab the matrix and change it. Video cannot do this.
2. **Verified correctness** — a symbolic checker proved the transformation shown is real.

**Every v1 feature must be manipulation, verification, or the spaced-repetition loop
those two feed. Everything else is cut.** If a proposed feature would make Manifold a
slightly-worse NotebookLM, it does not ship in v1.

Verification is partially deferred in v1 (§6, `MFD-007`): with hand-authored specs the
renderer is checked against closed-form maths, not SymPy. The full Verifier is Phase 3.

---

## 5. The slice, end to end

One numbered journey. If any step is missing, v1 is not done.

1. Owner pastes one Ch. 2 section into a **private, local-only** input. It never leaves
   the browser and never enters git (`.gitignore` enforces this).
2. The app shows a **concept path** for that section — an ordered prerequisite chain,
   hand-authored, 5–8 nodes.
3. Owner opens a concept and gets an **original explanation** (hand-written, ours, citing
   chapter + concept — never the book's prose) and its **animation**.
4. The animation is **manipulable**: drag a parameter, scrub the timeline, step beats.
5. Before the reveal, a **predict-then-reveal** gate asks the owner to commit to an
   answer. This is the retrieval moment, and it is logged.
6. Owner reviews **20 cards** scheduled by a versioned scheduler.
7. Ratings persist to **IndexedDB**. The next session's due set reflects them.
8. Owner exports a **source-free** evaluation record — timings, interactions, ratings,
   predictions. No book text in the export, by construction.

### The three animations

Chosen for concept coverage first, renderer reuse second.

| # | Animation | Anchored to | The one concept it exists to teach | Primary interaction |
|---|---|---|---|---|
| **A1** | 2×2 matrix acting on the basis vectors | **§2.11** (and 2.7) | *A matrix is a function, not a table of numbers* | 4 sliders on the matrix entries; the grid deforms live, determinant shown as signed area |
| **A2** | Linear dependence and span | **§2.4** | *Why `Ax = b` has zero, one, or infinitely many solutions* | Drag two vectors; the spanned region collapses to a line at dependence |
| **A3** | Eigenvectors of a 2×2 | **§2.7** | *Some directions are only scaled, never rotated* | Sweep a vector around the circle; it snaps/highlights when it stops rotating |

A1 and A3 share the `matrixTransform` machinery; A2 exercises a distinct span actor.
Three animations, two actor families — enough to prove the DSL generalises, small enough
to hand-author in days.

**A1 is the make-or-break.** If the "matrix as function" animation does not produce a
visible click of understanding, the thesis is in trouble regardless of the other two.

**A1's anchoring changed after §3.1.** Chapter 2 has no section dedicated to "a matrix
as a linear transformation"; the idea surfaces in §2.11, where the determinant is
described as measuring how much the matrix expands or contracts space, and again in
§2.7. A1 is therefore anchored to §2.11 with the determinant made visible as the signed
area of the deformed unit square — which is *better* than the original framing, because
the concept now has a number attached to it that the learner can watch hit zero.

> `[LEGAL — Phase 4 only]` §2.7 contains **Figure 2.3**: the unit circle transformed by
> A, showing scaling along each eigenvector direction. A3 is the same idea. The
> mathematical fact is not copyrightable; a close visual transcription of that specific
> figure is a weaker position. **Irrelevant while v1 is private.** Before any public
> release, A3 must be visually re-derived rather than reproduced, and this flag checked
> against `OQ-2`. Recorded now because it will be invisible later.

### The twenty cards

Not twenty definitions. Distribution is deliberate:

| Type | Count | Purpose |
|---|---|---|
| Recall | 6 | Definitions, notation |
| Application | 6 | Compute or predict a result |
| **Misconception** | 4 | Target a known wrong belief (e.g. matrix multiplication commutes) |
| **Transfer** | 4 | Same idea, unseen surface form — the only cards that test understanding |

Recall-only cards would measure memorisation and tell us nothing about the thesis.

---

## 6. MoSCoW

### MUST — v1 is not done without these

| ID | Requirement | Acceptance criterion |
|---|---|---|
| MFD-001 | `AnimationSpec` v0.1 Zod schema, `.strict()` throughout | Bounded numerics, enums not free strings, capped array lengths and total duration. A fuzz suite of malformed specs is rejected, never rendered. |
| MFD-002 | Deterministic SVG renderer | Same spec ⇒ same frames. No `eval`, no `new Function`, no `dangerouslySetInnerHTML`. |
| MFD-003 | Three hand-authored fixtures A1–A3 | All validate against MFD-001 and render without warnings. |
| MFD-004 | `parameterSlider` + `stepScrubber` | Dragging a slider updates the render within one frame. |
| MFD-005 | `predictThenReveal` gate | Prediction is captured before reveal is reachable. |
| MFD-006 | Private paste-in flow | Source text never leaves the browser, never enters git, never appears in an export. |
| MFD-007 | Deterministic geometric sanity check | For A1/A3, drawn vectors are asserted against closed-form results in tests. **An animation is never the sole authority on the maths it shows.** |
| MFD-008 | 20 cards + scheduler + review UI | Ratings persist across reload; due set recomputes correctly. |
| MFD-009 | Source-free evaluation export | Contains timings, interactions, ratings, predictions. Contains no book text. |
| MFD-010 | Concept path, 5–8 nodes | Rendered, ordered, navigable. |
| MFD-011 | WCAG 2.1 AA on the review loop | Keyboard-operable, visible focus, non-colour-only state. Animation respects `prefers-reduced-motion`. |
| MFD-012 | Typecheck, lint, tests, production build all clean | CI-green equivalent locally. |
| MFD-013 | **Animations-off mode** (Arm B) | The full read → cards → review loop runs with the animation layer disabled. Content, card count, card types, and scheduling are identical to Arm A; the **only** difference is the absence of animations. Toggle is per-concept-path and persists in the evaluation export. |

| MFD-014 | **Evaluation telemetry** | Per-arm wall-clock timing (session start/end) and per-concept interaction counts (slider drags, scrub events), captured automatically, persisted to IndexedDB, and included in the MFD-009 export. Never self-reported. |

MFD-013 exists solely to make the Phase 2 gate runnable (§8.6 E1). Arm B is *the same
app minus one variable*, not "read the section offline" — otherwise the comparison
measures the app, not the animation, and the gate answers a question nobody asked.

MFD-014 (§8.6 E2–E3) is what separates rows 1 and 2 of the decision rule. Without it the
gate can report *whether* recall improved but not *why*, collapsing "interactivity works"
and "the animations worked as static pictures" into one unusable result. Unlike MFD-013
it **cannot be retrofitted** — the data exists only while the learning sessions are
running, so missing it costs a full re-run of the seven days.

### SHOULD

- Browser performance trace against the ≤16 ms frame budget (`OQ-4`, Phase 1 exit)
- ~~A fourth animation, **A4**: norms as unit balls in §2.5.~~ **Blocked until after the
  Phase 2 gate** (OQ-8, Option A). §2.5 is Arm B; animating it would destroy the control.
  Revisit on day 8.

*(Usage telemetry was here. Promoted to MFD-014 on 2026-07-31 — see OQ-7.)*

### COULD

- Keyboard shortcuts for review ratings
- Dark mode
- Concept-path progress indicator

### WON'T — v1

Explicitly out. Restating `CLAUDE.md` non-goals plus slice-specific cuts:

1. Any LLM call, any provider, any API key
2. Any server, any database, any auth
3. Ingestion by URL — paste only, no crawling (`SESSION-LOG.md` D5)
4. FSRS — a versioned simple scheduler suffices for one review session. FSRS-6 is the
   correct long-term choice but scheduler sophistication cannot rescue a false thesis.
5. Canvas, Three.js, WebGL — SVG only in v0.1
6. Raw LaTeX passthrough — KaTeX with `trust: false`, from a constrained field
7. Chapters other than 2
8. Video export, mobile apps, sharing, collaboration, marketplace
9. Multi-user anything
10. Public deployment of any kind
11. The Verifier agent and SymPy (Phase 3)
12. Manim, in any form

---

## 7. Build sequence

Phase 1, after Phase 0 completes. Roughly three weeks at 10–15 h/week.

| Step | Deliverable | Gate |
|---|---|---|
| 1.1 | `packages/spec` — Zod schema + semantic validator + fuzz suite | MFD-001 |
| 1.2 | A1 fixture, hand-authored | MFD-003 |
| 1.3 | `packages/renderer` — SVG, deterministic 2×2 maths | MFD-002, MFD-007 |
| 1.4 | Slider + scrubber + predict-then-reveal | MFD-004, MFD-005 |
| 1.5 | A2, A3 fixtures — **the DSL generalisation test** | MFD-003 |
| 1.6 | Next.js app shell, private paste flow, IndexedDB | MFD-006 |
| 1.7 | Concept path + 20 cards + scheduler + review UI + **animations-off mode** | MFD-008, MFD-010, MFD-013 |
| 1.8 | Telemetry + source-free export | MFD-009, MFD-014 |
| 1.9 | A11y pass, perf trace, full verification | MFD-011, MFD-012 |

**Step 1.5 is the real checkpoint.** If A2 and A3 require schema changes, the DSL was
overfitted to A1 and will not survive an LLM. Budget for one schema revision there; if
it needs three, stop and redesign before continuing.

Dependencies are approved per-step, not up front (`CLAUDE.md`: no new dependency without
asking). Working assumption is a hand-written renderer with no maths-visualisation
library — three animations do not justify the dependency, and owning the renderer is the
entire point of the AnimationSpec decision.

---

## 8. The Phase 2 evaluation

Not part of v1's build, but v1 must be **instrumented for it**, which is why it is
specified here.

### Design

Research correction **C2**: in mathematics specifically, spacing holds up (g = 0.28)
but retrieval practice does **not** (g = 0.18, 95% CI crosses zero). So the naive
"Manifold vs reading" comparison would test the part that already has evidence and leave
the load-bearing part unmeasured.

**Hold cards constant. Isolate animation.**

| Arm | Content | What it isolates |
|---|---|---|
| **A** | Read section + 10 cards + **animations** | full loop |
| **B** | Read section + 10 cards, **no animations** | cards and spacing alone |

Two comparable Ch. 2 sections, one per arm. Both arms get spacing, because spacing is
the part the evidence supports. The delta between arms **is** the animation effect —
the thing this project is a bet on.

### 8.1 Protocol

**The protocol is the gate.** The decision rule in §8.4 is arithmetic; it is worthless
applied to data gathered carelessly. Evaluations of this kind do not fail at the
arithmetic — they fail at step P3.

Every step below is mandatory. A skipped step invalidates the run, and an invalidated
run must be discarded rather than interpreted.

#### Day 0 — setup, before any learning

| | Step | Why it is not optional |
|---|---|---|
| **P1** | Select two comparable Ch. 2 sections: similar length, similar difficulty, **neither a prerequisite of the other**. | If B depends on A, the arms are not independent and the comparison is meaningless. |
| **P2** | **Coin-flip** which section receives animations. Record the result before proceeding. | Free choice means picking the more visual section for the animation arm without noticing. Self-serving assignment is the most common way a personal experiment is quietly rigged. |
| **P3** | **Write the day-7 instrument now, before learning either section. Then seal it** — commit it and do not reopen it. Composition **per section**: 6 free-recall prompts + 6 transfer items (same idea, unseen surface form). Order the sealed document **free recall first, transfer items second** — see P15. | A test written after learning is a test of questions you already know you can answer. **This is the single step that most determines whether the gate means anything.** Transfer items are the only ones that distinguish understanding from familiarity; fixing the count now stops the instrument from being quietly reweighted later. |
| **P4** | **Randomise** which section is studied first (second coin flip), then record it. Study them on the same day, with a break between. | Whichever is studied second benefits from warmed-up context. A single trial cannot counterbalance, but randomising costs nothing and is strictly better than choosing — recording alone still lets the choice be self-serving. |
| **P5** | Set the null threshold (§8.3) **now**, before any data exists. In the same file, record **your predicted outcome and how confident you are**. | A threshold chosen after seeing results is not a threshold. The prediction costs thirty seconds and closes the retrospective-rationalisation route: on day 7 you cannot claim you "always suspected" an outcome the file contradicts. |
| **P6** | **Pre-register**: commit P1–P5 and the sealed instrument to git before the first learning session. | The commit hash and timestamp are the proof that the rule predates the data. This repo is the pre-registration; use it. |

> `[RESOLVED 2026-07-31 — owner, Option A]` **The P1 pair is fixed: §2.4 vs §2.5.**
>
> | | Section | Animation |
> |---|---|---|
> | **Arm A** | §2.4 Linear Dependence and Span | **A2**, plus predict-then-reveal |
> | **Arm B** | §2.5 Norms | none |
>
> §2.4 and §2.5 are **siblings, not a chain**: span does not require norms, norms does
> not require span. Both are substantial, comparable in length, and concrete. This is the
> only genuinely independent pair in Chapter 2 that also has an animation on one side —
> see §3.2 for why the chain rules the others out.
>
> P2's coin flip still applies to **which arm is which** only if both sections have
> animations. They do not, so P2 is **satisfied by construction here** and is instead
> spent on P3's ordering. P4 (randomised study order) applies unchanged and still matters.
>
> **A4 must not be built before the gate runs.** The §6 SHOULD item animates §2.5 — which
> is Arm B. Building it would mean deliberately withholding something that exists, and one
> accidental click contaminates the control arm irrecoverably. Defer A4 until after day 7.

#### Day 0 — learning sessions

| | Step |
|---|---|
| **P7** | **Arm A**: read the section, work through the animations, complete 10 cards. |
| **P8** | **Arm B**: read the section, complete 10 cards. **No animations.** |
| **P9** | Timer runs on both, wall-clock, including reading. Reading time is part of the cost. |
| **P10** | Card count, card types, and scheduling are **identical** across arms. The only difference permitted between A and B is the presence of animations. |
| **P10a** | **Note-taking: either both arms or neither.** Decide at P1 and hold it. Same for re-reading a paragraph within the session, and for any external aid. | 
| **P11** | Slider drags and scrubs are logged automatically by the app. **Never self-reported.** |

P11 matters more than it looks: self-assessment of one's own engagement is unreliable,
and this measure decides whether an entire subsystem survives (§8.4, row 2).

#### Days 1–6 — the retention window

| | Step |
|---|---|
| **P12** | Cards from both arms come due per the scheduler and are reviewed **mixed in the same sessions**. |
| **P13** | **No re-reading either section. No re-opening the animations.** No exceptions. |
| **P14** | If P13 is broken, record it. A broken run that is recorded is recoverable; a broken run that is concealed poisons the decision. |

P13 is what makes day 7 a measure of *durable* learning rather than of what was looked
at most recently. It is also the rule most likely to be broken accidentally.

#### Day 7 — assessment

| | Step |
|---|---|
| **P15** | Take the sealed instrument **cold** — no review, no warm-up, no glancing at cards first. Complete **all free-recall prompts before opening the transfer items**, and do not go back. |
| **P16** | Score with arm labels hidden. Shuffle items so arm membership is not inferable during scoring. Score on **day 8** if you can stand the wait. |
| **P17** | Record all three measures (§8.2) before consulting the decision rule. |
| **P18** | Apply §8.4 as written. Do not reinterpret it now that the numbers exist. |

The ordering rule in P15 is not fussiness. Transfer items name the concepts they test, so
reading one supplies the retrieval cue that free recall was supposed to measure. Taken in
the wrong order the instrument silently stops measuring recall in both arms at once — and
because it degrades both arms, the damage is invisible in the final comparison.

### 8.2 Measures

1. **Delayed recall at day 7** — free recall + transfer items, scored blind to arm
2. **Time on task** — a win that costs 3× the time is not a win
3. **Interaction telemetry** — slider drags and scrubs per concept

Measure 3 is the one most likely to be skipped and the one that most changes the plan.

### 8.3 The null threshold

This gate is a single trial at n = 1. Variance is large and unmeasurable.

`[UNSOURCED — my inference]` On an instrument of roughly 20 items, a one- or two-item
difference between arms is within the noise a single trial produces. Reasoning about
the instrument, not a cited statistic: with one observation there is no variance
estimate, so only a difference too large to attribute to a lucky question can be acted
on.

**Rule: if the arms have to be squinted at to be told apart, the result is null and
§8.4 row "Arm A ≈ Arm B" applies.** Fix the exact threshold at P5 and write it down.

This gate is deliberately underpowered, and that is acceptable because it is
**asymmetric**: it cannot demonstrate that animation works, but it can readily detect
that animation is not working. It is a smoke detector, not a thermometer. Nothing here
is looking for a p-value; it is looking for whether something obviously happened.

### 8.4 Precommitted decision rule

| Observation | Decision |
|---|---|
| Arm A recall > Arm B, **and** sliders were used | **Proceed to Phase 3.** Thesis supported. |
| Arm A ≈ Arm B, sliders barely used | Interactivity is not the mechanism. Cut it. Ship static + spaced. Enormous complexity saved. |
| Arm A ≈ Arm B, sliders used heavily | Animation is engaging but not effective. The honest read is that the thesis is wrong. |
| Arm A < Arm B | Animation is a distraction. Stop. |
| Arm A > Arm B but costs 3× the time | Not a win at the stated goal. Re-scope. |

Row 2 is not a consolation outcome. It deletes the parameter-binding layer, the
scrubber, most of the interactivity surface of the DSL, and the hardest parts of
Phase 3 — while keeping the measured benefit. **It is potentially the most valuable
result available**, and it is only reachable because measure 3 exists.

n = 1. This is not science and must never be reported as science. It is a **personal
decision procedure** designed to be capable of returning "no" — which is the only
property that makes it worth running.

### 8.5 What this gate cannot do

Stated so it is never overclaimed later:

- **n = 1.** It says nothing about whether animation works for *people* — only for the
  owner. Any public claim beyond that is unsupported.
- **No blinding on the learning side.** The owner knows which arm is which and *wants*
  animation to win. Expectancy alone can move the result.
- **Two sections are never perfectly matched.** One may simply be easier.
- **Order effects are recorded (P4) but not eliminated.** A single trial cannot
  counterbalance.
- **One trial has no variance estimate.** Hence §8.3.
- **One animation, generalised to animation-in-general.** This is the cost of Option A
  (§8.1, P1). The gate tests **A2 on §2.4** and nothing else; A1 and A3 never enter the
  experiment. A positive result licenses "manipulable animation of a span concept helped
  me," and the leap to "animation helps" is an inference, not a measurement.
  Accepted deliberately: at n = 1 a clean result on one animation beats a contaminated
  result on two, and the gate's job is to detect whether an effect **exists**, not to
  size it. Stated here so the leap is never made silently.

### 8.6 What v1 must provide for this to be runnable

Derived requirements. Without these the protocol cannot execute at all.

| | Requirement | Serves |
|---|---|---|
| **E1** | An **animations-off mode** — the full card and review loop with the animation layer disabled. Arm B is not "read the book offline"; it is the same app minus one variable. → **MFD-013** | P8, P10 |
| **E2** | Per-arm wall-clock timing, persisted → **MFD-014** | P9 |
| **E3** | Slider-drag and scrub counts, per concept, persisted and exported → **MFD-014** | P11, measure 3 |
| **E4** | Source-free export containing all three measures | P17, MFD-009 |

> `[RESOLVED 2026-07-31 — owner]` **E1 is now MFD-013** in §6. The Phase 2 gate is
> unrunnable without it, and retrofitting it after v1 ships would mean building the
> control arm under time pressure, at exactly the moment when cutting corners is most
> tempting and least visible.
>
> `[OPEN — see §8.7]` E2 and E3 are still carried by a SHOULD. The gate depends on both.

### 8.7 Unresolved: E2 and E3 sit in SHOULD, but the gate needs them

Promoting E1 to MFD-013 exposes an inconsistency rather than removing one.

E2 (per-arm timing) and E3 (slider and scrub counts) are currently carried by a single
SHOULD bullet in §6. But §8.2 measure 3 is what decides **row 2 of the decision rule** —
the branch that deletes the entire interactivity layer and is plausibly the most
valuable outcome the gate can produce. A measure that decides a branch that large is not
a SHOULD.

The same argument that made E1 a MUST applies to E2 and E3 unchanged: the gate cannot
run without them, and they cannot be retrofitted after the learning sessions have
happened, because the data they capture only exists while the sessions are running.

`[RESOLVED 2026-07-31 — owner]` **Applied. E2 and E3 are now MFD-014** — per-arm
wall-clock timing plus per-concept interaction counts, persisted and included in the
MFD-009 export. §6 SHOULD no longer carries telemetry.

> `[OPEN — OQ-3]` The owner has not yet stated whether they would honour a "stop"
> outcome. If the honest answer is "I would keep building regardless," this section is
> replaced with craft-and-portfolio success criteria instead. That is a legitimate
> choice; it simply changes which plan is real. **A gate that will be rationalised past
> is worse than no gate.**

---

## 9. Top 5 risks

| # | Risk | Mitigation | Kill criterion |
|---|---|---|---|
| **R1** | Animation is engaging but not *effective* — the most likely failure, and the hardest to admit | Phase 2 isolates animation from cards (§8) | Arm A ≈ Arm B with heavy slider use ⇒ thesis wrong |
| **R2** | DSL overfits to A1 and cannot express A2/A3 | Step 1.5 is an explicit checkpoint | Three schema redesigns to fit three animations ⇒ the DSL is not a DSL, it is a config file for one animation |
| **R3** | Hand-authoring quality ceiling is unreachable by an LLM — v1 succeeds, Phase 3 cannot reproduce it | Log authoring time per fixture; C4 two-stage generation | >2 h/fixture by hand ⇒ generation is implausible at Phase 3, re-scope before spending on a provider |
| **R4** | Legal position changes for the public path | Private-first; BYOC already in the architecture, so public needs no rewrite | `OQ-2` review returns negative ⇒ permanently private. **v1 is unaffected either way.** |
| **R5** | Scope creep into a "platform" before the loop works | §6 WON'T list; `CLAUDE.md` non-goals | Any v1 work that is neither manipulation, verification, nor the review loop ⇒ cut on sight |

R1 is the real risk. R2–R5 are recoverable engineering problems; R1 ends the project, and
it is the one that will be easiest to explain away.

---

## 10. Amendments from Sessions 1–2 — resolved 2026-07-31

Each anticipated amendment, and what actually happened.

| Anticipated | Outcome |
|---|---|
| `01-problem.md` may force a second recall checkpoint | **No change.** The maths-specific evidence matched C2. One checkpoint stands. |
| `05-legal.md` may tighten §5 step 1 beyond "local only" | **No change — and the position improved.** India's Section 52(1)(a) private-use exception makes local-only the strongest available configuration, not a minimum. |
| `04-animation-approaches.md` may re-derive the three animations | **No change.** Spec-driven confirmed under stress-test; the expressiveness ceiling is now a tracked cost. |
| `02-prd.md` renumbers the IDs | **Applied.** `MUST-1..14` → `MFD-001..014`, canonical in `docs/02-prd.md` §4. |

### One amendment that was not anticipated

`01-research/01-problem.md` found that multimedia meta-analyses report **consistent**
effects for static diagrams and **less consistent** effects for animation and simulation,
concentrated in transfer rather than factual outcomes.

Two consequences, both already reflected in §8:

- The Phase 2 instrument's **6 transfer items per section (P3)** are the measure that
  matters. Free recall is secondary. This was already the composition; it is now the
  *justified* composition.
- **Coherence/seductive-details effects are negative (g = −0.37 to −0.41).** Decoration
  measurably harms learning. This becomes a hard authoring constraint on A1–A3: every
  element carries pedagogical load or is cut. "It resembles 3Blue1Brown" is not a reason.

### Retired premise

The founding claim "I learn best from animation, not prose" is a learning-styles claim and
has been **withdrawn as a justification** (`01-problem.md`). It is replaced by a
material-based argument: linear algebra's referents are spatial and dynamic, so a diagram
encodes them isomorphically where prose encodes them symbolically. Nothing in this document
depends on the retired version.

---

## 11. Definition of done — v1

- [ ] All fourteen `MFD-###` v1 acceptance criteria met (MFD-001 … MFD-014)
- [ ] Typecheck, lint, tests, production build clean
- [ ] Production dependency audit clean
- [ ] The full journey in §5, steps 1–8, completes in a real browser
- [ ] Telemetry captures slider drags, scrubs, and time per concept
- [ ] An export contains zero book text — verified by inspection, not assumption
- [ ] `SESSION-LOG.md` appended; everything committed

**Not in the definition of done:** any claim that the thesis is proven. v1 produces the
instrument. Phase 2 produces the evidence. Conflating them is the failure this whole
document is arranged to prevent.

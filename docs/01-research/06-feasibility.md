# 06 — Feasibility

What is genuinely hard, ranked by risk. Each carries a **kill criterion** — the observation
that would justify abandoning it rather than pushing harder.

---

## F1 — Does manipulable animation actually teach? `RISK: HIGHEST`

Everything else is engineering. This is the bet.

The evidence base is weaker than the project assumes: multimedia meta-analyses show
*consistent* effects for **static diagrams** and *less consistent* effects for animation and
simulation, concentrated in transfer rather than factual outcomes
(`01-problem.md`). No meta-analysis covers "the learner drags the parameter" at all —
interactivity is genuinely unmeasured, not merely under-measured.

**Kill criterion.** `docs/03-scope-v1.md` §8.4, already precommitted. Arm A ≈ Arm B ⇒ the
thesis is wrong. Day 7, binding.

---

## F2 — Math-aware chunking `RISK: HIGH — and already observed`

Segmenting source text without destroying equations.

**This is no longer hypothetical.** When the owner supplied Chapter 2 through the private
paste path (2026-07-31), the mathematics arrived **materially degraded**: superscripts and
subscripts flattened onto their own lines, norm bars and summation symbols lost, `L^p`
rendered as three separate tokens, whole expressions reduced to fragments. The prose
survived; the mathematics did not.

`[OBSERVED — this session]` Not a citation; a direct observation of our own input path.

The implication is worse than a downstream cleanup problem. **The degradation happens at
ingestion, before any agent sees it.** An extractor cannot recover `‖x‖_p = (Σ|x_i|^p)^(1/p)`
from flattened fragments — the information is gone. This affects the Phase 3 pipeline, not
v1 (whose content is hand-authored), but it invalidates any plan that assumes pasted text is
a faithful source.

**Kill criterion.** If, on a sample of ten sections, an extractor cannot recover equations
at ≥90% fidelity from realistic pasted input, then **text paste is the wrong input format**
and Phase 3 must change to structured input (LaTeX source, or per-equation manual entry)
before any generation work proceeds. Do not build a pipeline on lossy input.

---

## F3 — Generation reliability at schema scale `RISK: HIGH`

Constrained decoding guarantees schema-*validity*, not quality — and large schemas
measurably degrade output, with explicit guidance to split rather than emit 50+ fields in
one call ([AppScale](https://appscale.blog/en/blog/structured-output-engineering-reliable-json-from-llms-2026),
[JSONSchemaBench](https://arxiv.org/pdf/2501.10868)).
`PROMPT-PACK.md` §7's 16-actor single schema is likely past that limit.

Mitigated by two-stage generation (correction C4), but unproven until Phase 3.

**Kill criterion.** If a two-stage generator cannot produce a valid **and geometrically
correct** spec within three repair attempts on ≥80% of concepts, generation is not viable —
fall back to human-authored specs with AI assistance, and re-scope the product accordingly.

---

## F4 — Symbol and notation resolution across chapters `RISK: MEDIUM-HIGH`

A symbol defined in §2.1 is used unexplained in §2.12. This is diagnosed in `01-problem.md`
as failure mode 3 — **and it is explicitly not addressed in v1.**

Listed here so it is never claimed as solved. It is also the failure most likely to make
generated explanations subtly wrong: an agent that does not know what `D` refers to will
confidently invent a meaning.

**Kill criterion.** None — this is deferred, not attempted. It becomes blocking only when
the product claims whole-chapter coverage rather than per-concept.

---

## F5 — Groundedness verification `RISK: MEDIUM`

Two halves with very different difficulty.

**Symbolic maths checking is tractable.** SymPy either verifies an identity or does not.
This is the strongest anti-hallucination control in the design and it is deterministic —
not an LLM checking an LLM.

**Claim-level entailment against `sourceSpans[]` is not tractable in the same way.** It
degrades to an LLM judging an LLM, which is precisely what the design says to avoid. The
threshold will be arbitrary.

**Kill criterion.** If the groundedness score cannot separate a deliberately corrupted
artifact from a correct one on a golden set — i.e. the score is uninformative — ship
symbolic verification alone and drop the numeric groundedness gate rather than pretending it
gates anything.

---

## F6 — Prerequisite DAG extraction `RISK: MEDIUM`

Getting an LLM to emit a correct prerequisite ordering. §3.1 of the scope doc shows the real
chapter structure is a chain with cross-links (2.11 depends on 2.7; 2.12 on most of it) —
recoverable, but the failure mode is silent: a plausible-looking DAG with one wrong edge
teaches concepts in the wrong order.

**Kill criterion.** If extracted DAGs for three chapters each require more than two manual
edge corrections, hand-authoring the graph is cheaper than generating it. Do not automate a
task that is faster to do by hand.

---

## F7 — Unit economics `RISK: LOW for v1, UNKNOWN for Phase 3`

**v1 is ₹0** — no provider, no server, no API key. This is the strongest feature of the
Phase 1 design and the reason the gate is affordable.

Phase 3 costs are unknown until a provider is selected (OQ-1). Anchoring: Khanmigo is
$4/month and Brilliant $27.99/month (`02-landscape.md`). Per-chapter generation cost must
land far below a plausible subscription or the economics never work.

**Kill criterion.** If cost per chapter exceeds ~$2 after caching and model tiering, the
public product is not viable at any credible price, and the project stays personal.

---

## Ranked summary

| | Risk | Level | Blocks |
|---|---|---|---|
| F1 | Does animation teach? | **Highest** | Everything. Day 7. |
| F2 | Math-aware chunking — **degradation observed** | High | Phase 3 input design |
| F3 | Generation at schema scale | High | Phase 3 |
| F4 | Notation resolution | Med-high | Deferred, unsolved |
| F5 | Groundedness verification | Medium | Publish threshold |
| F6 | Prerequisite DAG | Medium | Automation only |
| F7 | Unit economics | Low (v1) / unknown | Public release |

**F1 and F2 are the two that should change behaviour now.** F1 is why v1 is hand-authored
and cheap. F2 is new evidence from this session and should be tested with a ten-section
sample *before* any Phase 3 work is scheduled — it may invalidate the input format the whole
pipeline assumes.

# 03 — The wedge

The objection to beat: **"This is a wrapper around an LLM."**

---

## Steelman it first

The strongest version is not the lazy one. It goes:

1. **The generation layer is, literally, a wrapper.** A prompt goes to a frontier model, a
   JSON blob comes back. Nothing about that is proprietary.
2. **The DSL is a schema, and schemas are copyable.** `docs/07-animation-dsl.md` will be a
   public file in a public repo. A competitor reads it in an afternoon.
3. **The moat is rented.** Every capability rests on a model you do not own, cannot tune,
   and whose price and terms change without notice.
4. **Model improvement erodes you.** The DSL exists partly because models emit invalid
   structured output. That is a *deficiency* being designed around. When a model reliably
   emits correct interactive SVG directly, the DSL becomes dead weight — a translation
   layer between two things that no longer need translating.
5. **Incumbents can cross over.** NotebookLM already ingests your sources and generates
   flashcards and animated video. Adding parameter binding is a feature, not a rewrite.
6. **n = 1 evidence is not evidence.** Whatever Phase 2 returns, it is one person on two
   sections.

Point 4 is the sharpest and the one most likely to be true.

---

## What survives

**Concede point 1 outright.** The generation layer is a wrapper. Defending it would be
dishonest, and the architecture does not depend on it being defensible.

**Concede point 6.** Phase 2 is a personal decision procedure, not evidence for anyone
else. `docs/03-scope-v1.md` §8.5 says so.

**Partially answer point 2.** The schema is copyable; the *validated exemplar corpus* is
less so. Every hand-authored spec that renders correctly, every repair-loop fix, every
geometric sanity check that caught a wrong transformation — that accumulates and is not in
the schema file. This is a real asset but a **slow** one, and it is worth roughly nothing
in year one.

**Answer point 4 properly, because it is the strong one.** Even a model that emits perfect
SVG does not remove the boundary. Rendering model-generated markup in a browser is
executing untrusted output — the schema is a **security control** (L2), not a compensation
for model weakness. A better model makes the generator cheaper; it does not make
`dangerouslySetInnerHTML` safe.

But this is a narrower claim than it sounds. It defends *having a schema*. It does not
defend *this* schema, or make it a business.

**Answer point 5 with the shape of the incumbents, not with optimism.** Brilliant's moat is
hand-authored curriculum — generating over arbitrary sources is against its economics.
Google's competence is generation, not verification; a symbolic-correctness layer is a
different engineering problem from a better video model. That is a real gap, but it is a
gap in *their current priorities*, not a barrier.

**Do not concede the verifier.** SymPy checking a symbolic claim is not an LLM checking an
LLM. It is deterministic and it either passes or fails. Nobody in the landscape
(`02-landscape.md`) does this. It is the one component whose value *increases* as models
get cheaper and more content gets generated — because the bottleneck moves from generation
to trust.

---

## The honest position

The wedge is **thin, and it is not technological.**

Ranked by durability:

| Asset | Durable? | Why |
|---|---|---|
| Verification (symbolic, deterministic) | **Yes** | Gets more valuable as generation commoditises |
| Interaction primitives that demonstrably teach | **Yes, slowly** | Accumulates per validated spec; near-zero in year one |
| The schema as a security boundary | Partly | Defends having *a* schema, not owning the market |
| Exemplar corpus + repair history | Partly | Real, slow, invisible |
| The generation layer | **No** | It is a wrapper. Say so. |
| Being early | **No** | Not an asset |

**So the claim is not "we have a moat." It is: the interesting problem is not generating
an animation, it is knowing whether the animation is correct and whether it taught
anything.** Everyone else is optimising generation. That is where the defensibility is, and
it is also — conveniently — the only part that matters ethically, since a confidently wrong
animation of a gradient is worse than no animation.

---

## What would falsify the wedge

Precommitted, so it is not rationalised later:

- **A frontier model reliably emits correct, interactive, manipulable maths visualisations
  from a plain prompt, with verifiable correctness.** Then the DSL is overhead. Stop.
- **NotebookLM ships parameter binding on its Video Overviews.** The seam closes; the only
  remaining ground is verification, and the product should narrow to that.
- **Phase 2 returns null** (`docs/03-scope-v1.md` §8.4). Then there is no wedge because
  there is no effect.

`[UNSOURCED — my inference]` This entire note is argument, not cited research. The factual
claims about competitors are sourced in `02-landscape.md`; the reasoning about
defensibility is mine and should be treated as a hypothesis, not a finding.

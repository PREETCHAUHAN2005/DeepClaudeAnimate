# 04 — Animation approaches

The decision was pre-made in `CLAUDE.md` L2. The task here is to **stress-test it**, not
ratify it. Where spec-driven rendering loses, this note says so.

---

## The three options

1. **Manim render** — LLM emits Python; a server executes it; output is video.
2. **Spec-driven web** — LLM emits validated JSON; a deterministic TS renderer draws
   interactive SVG/Canvas/WebGL.
3. **Hybrid** — spec-driven for interaction, Manim offline for set-piece video.

---

## Decision matrix

| | Manim | Spec-driven | Hybrid |
|---|---|---|---|
| Interactivity | **None** — video is fixed | Native | Split |
| Render latency | Minutes to **tens of minutes** | Milliseconds | Both |
| Cost per artifact | GPU/CPU render time | ~2 KB of tokens | Both |
| Security | **Executes generated code** | No code crosses the boundary | Inherits Manim's risk |
| Quality ceiling | **Very high** | Bounded by our renderer | High |
| Expressiveness | Anything Python can draw | **Only what the taxonomy anticipated** | High |
| Maintenance | Community-maintained | **We own it forever** | Both burdens |
| LLM reliability | Poor (below) | Schema-constrained | Mixed |

---

## The two facts that decide it

**Render time is disqualifying.** One documented case: **51 minutes to render 10 seconds
of 480p30 output**
([jdhwilkins](https://www.jdhwilkins.com/vibemanim-ing-spatial-reasoning-and-geminis-secret-superpower/)).
Even if unrepresentative, the order of magnitude rules out an interactive loop. A learner
dragging a slider needs a new frame in 16 ms, not 51 minutes.

**LLM-generated Manim means executing LLM-generated code.** This is a direct L3/L2
violation. Manim generation is also genuinely hard for models: it "requires spatial
reasoning, temporal sequencing, and familiarity with domain-specific APIs that are
underrepresented in general pre-training data," and remains an active research problem
being attacked with DPO and GRPO on render-success signals
([ResearchGate](https://www.researchgate.net/publication/404022183_Training_and_Agentic_Inference_Strategies_for_LLM-based_Manim_Animation_Generation)).

Either fact alone rules out option 1 for v1.

---

## Where spec-driven genuinely loses — stated honestly

The decision is right, but it is not free.

**1. Expressiveness ceiling.** Manim can draw anything Python can express. A fixed actor
taxonomy can only draw what was anticipated. Every genuinely novel visualisation becomes a
schema change plus a renderer change — a code deploy, not a prompt. **This is the real
cost, and it is permanent.**

**2. Quality ceiling is ours, not the community's.** A hand-written SVG renderer will look
worse than Manim for a long time. Manim's polish is years of contributions; ours is one
person. `docs/03-scope-v1.md` accepts this by scoping to three animations.

**3. Manim has one advantage we lose: it is a deterministic verifier.** Generated Manim
either renders or crashes, which is a free correctness signal on *syntax*. Our schema gives
the same guarantee — but neither catches a spec that is valid and **mathematically wrong**.
Hence MFD-007's geometric sanity check and the Phase 3 SymPy verifier. Schema validity is
not correctness, and it would be easy to confuse the two.

**4. Large schemas degrade generation quality.** Constrained decoding guarantees
schema-*validity*, but practitioner guidance is explicit that very large schemas degrade
output quality and should be split rather than emitted in one call
([AppScale](https://appscale.blog/en/blog/structured-output-engineering-reliable-json-from-llms-2026);
benchmark context: [JSONSchemaBench](https://arxiv.org/pdf/2501.10868)).
`PROMPT-PACK.md` §7 proposes 16 actor types in one `.strict()` schema. That is likely past
the useful limit.

---

## Recommendation

**Confirm option 2 for v1.** The interactivity requirement alone decides it: manipulation
is the product's differentiator (`02-landscape.md`), and video cannot manipulate at any
render speed.

**With two amendments:**

- **Two-stage generation.** One union schema for *validation*; generation split into a
  small `Storyboard` call (actor family, beat count) followed by a narrow per-family
  `SpecComposer` call. Recorded as correction C4 in
  `plans/20260730-phase0-reconstruction.md`.
- **Treat the expressiveness ceiling as a tracked cost.** Log every time a desired
  animation cannot be expressed. If that happens on more than one of the three v1
  fixtures, the taxonomy is wrong — see `06-feasibility.md`.

**Option 3 (hybrid) stays deferred to Phase 3+**, and only under the `PROMPT-PACK.md` §0.2
conditions: sandboxed container, offline batch, human review before publish. Not v1, and
not while a single unreviewed render path exists.

---

## What would reverse this

- A rendering path producing **interactive** output from generated code inside a sandbox,
  at interactive latency. Then the expressiveness ceiling disappears and option 1 returns.
- Three of three v1 fixtures needing schema redesign (`docs/03-scope-v1.md` §7, step 1.5) —
  that would show the taxonomy cannot generalise, and a code-generation approach with a
  hard sandbox becomes worth re-costing.

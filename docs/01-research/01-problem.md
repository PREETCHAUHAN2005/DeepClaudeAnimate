# 01 — The problem

Why do motivated, mathematically-prepared readers stall on dense technical textbooks?
Not "why is *Deep Learning* hard" — the ideas are hard, and that is fine.

---

## What the evidence supports

### Multimedia helps — but the strongest evidence is for *static* diagrams, not animation

A meta-analysis of Mayer's multimedia principles reports: spatial contiguity **g = 0.74**,
multimedia (text + diagrams) **g = 0.39**, signalling/cueing **g = 0.38**, segmentation
**g = 0.32–0.36**
([ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1747938X25000673),
[NSF PAR copy](https://par.nsf.gov/servlets/purl/10637927)).

The same analysis is blunter about our case: *large, consistent* effects for text +
diagrams, but **"less-consistent effects … for animation, games, and simulations, with
smaller effects on factual learning and on average larger effects on inferential and
transfer outcomes."**

**This is uncomfortable and must be stated plainly.** The best-evidenced multimedia
intervention available is a well-placed static diagram, not an animation. Animation's
support is weaker and concentrated in *transfer* outcomes.

That is not fatal — transfer is exactly what Manifold claims to improve, and the Phase 2
instrument weights transfer items accordingly. But the project is betting on the weaker
half of a strong literature, and should say so.

### Decorative additions actively harm learning

Coherence / seductive-details effects run **negative: g = −0.37 to −0.41** (same source).
Engaging-but-irrelevant material *reduces* learning.

This is a hard design constraint, not a style note. Every element in an AnimationSpec must
carry pedagogical load or be cut. "It looks like 3Blue1Brown" is not a justification.

### Spacing works in mathematics; retrieval practice is not yet demonstrated

In maths specifically: spacing **g = 0.28** and robust (27 studies, 53 effect sizes);
retrieval practice **g = 0.18 with a 95% CI that crosses zero**
([*Educational Psychology Review*, 2025](https://link.springer.com/article/10.1007/s10648-025-10035-1)).

The testing effect is well established in general. **It is not established in maths.**
Lead with spacing.

### Worked examples help novices — and the same support hurts experts

The worked-example effect reduces extraneous load for low-prior-knowledge learners. The
**expertise reversal effect** is its mirror: scaffolding that is redundant with existing
knowledge becomes extraneous load, and the effect size is large
([ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0959475225000660),
[Cambridge Handbook ch. 40](https://www.cambridge.org/core/books/cambridge-handbook-of-expertise-and-expert-performance/cognitive-load-and-expertise-reversal/03F656FD334F23214426ACB4118FEBF9)).

Relevant here: the primary persona is a final-year engineering student, not a novice.
Heavy scaffolding on §2.4 may *reduce* learning. The predict-then-reveal gate is
defensible on these grounds; a step-by-step hand-hold is not.

---

## What is folklore

### Learning styles — and why this matters to *this* project

A 2024 meta-analysis of the matching hypothesis (21 studies, 101 effect sizes, 1,712
participants) found an overall **g = 0.31** for matched instruction — but only **26%** of
outcome measures showed the crossover interaction the hypothesis actually predicts, study
quality was low, and the authors conclude the benefits are **"too small and too infrequent
to warrant widespread adoption"**
([Frontiers in Psychology, 2024](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2024.1428732/full)).

So it is not quite the clean myth it is usually called. It is worse for our purposes:
technically nonzero, practically unusable.

**The founding premise in `PROMPT-PACK.md` §3 — "I learn best from 3Blue1Brown-style
animation, not prose" — is a learning-styles claim, and it will not support this product.**
It should be retired as a justification.

The replacement is stronger, not weaker: **linear algebra's referents are literally spatial
and dynamic.** A linear transformation *is* a deformation of space. Prose encodes that
symbolically; a diagram encodes it isomorphically. That is a claim about the **material**,
not about the learner — it survives the learning-styles literature intact, and it predicts
exactly where animation should and should not be used.

`[UNSOURCED — my inference]` The isomorphism argument above is my reasoning, not a cited
finding.

---

## The diagnosis

Four failures, only two of which Manifold addresses:

| # | Failure | Manifold's answer |
|---|---|---|
| 1 | Dynamic spatial objects encoded as static linear prose | Animation (A1–A3) |
| 2 | No retrieval schedule; forgetting is unmanaged | Spacing + cards |
| 3 | Notation unresolvable locally — a symbol defined 40 pages back | **Not addressed in v1** |
| 4 | No feedback signal; the reader cannot tell if they understood | Predict-then-reveal |

Failure 3 is real and untouched. Worth noting before it is claimed as solved.

---

## Implications for the build

1. **Spacing is the safest bet.** It carries the evidence. Ship it regardless of Phase 2.
2. **Animation must earn *transfer*, not engagement.** The Phase 2 instrument's 6 transfer
   items per section are the measure that matters; free recall is secondary.
3. **Cut decoration ruthlessly** — coherence effects are negative.
4. **Interactivity is the genuinely untested part.** No meta-analysis covers "learner drags
   the matrix." That is the wedge (see `03-wedge.md`) and the risk.

# 05 — Legal

> **This is research, not legal advice.** I am not a lawyer. Nothing here substitutes for a
> jurisdiction-specific opinion. It exists to identify which architectural controls matter
> and where the real uncertainty sits. See `docs/00-open-questions.md` OQ-2.

---

## The source's own terms

Verified verbatim from [deeplearningbook.org](https://www.deeplearningbook.org/):

> "our contract with MIT Press forbids distribution of too easily copied electronic formats
> of the book"

> "This format is a sort of weak DRM required by our contract with MIT Press. It's intended
> to discourage unauthorized copying/editing of the book."

**Settled, permanently:** we never serve the book's text. This is not a fair-use question;
it is the authors' stated contractual position. L1 is correct as written.

---

## Jurisdiction: India (the owner's)

This is the material finding of this note, and it is more favourable than expected.

**Section 52(1)(a)** of the Copyright Act carves out fair dealing for **private or personal
use, including research**, criticism and review
([NLS Forum](https://forum.nls.ac.in/ijlt-blog-post/the-copyright-play-ai-section-52-and-the-acts-of-fair-dealing/)).

In **ANI Media v OpenAI**, an interim order of **24 July 2026** (Justice Amit Bansal) held
that OpenAI's storage of ANI's content for training fell **within** the Section 52(1)(a)
exception
([IAM](https://www.iam-media.com/guide/india-managing-the-ip-lifecycle/2026/article/the-future-of-indian-copyright-legislation-in-the-wake-of-ani-media-v-openai)).

But the same commentary is consistent that **Section 52 covers private research and does
not extend to commercial, large-scale automated text and data mining**
([Asia IP](https://asiaiplaw.com/article/business-software-alliance-lobbies-for-text-and-data-mining-exception-in-indias-copyright-law),
[LiveLaw](https://www.livelaw.in/articles/ai-companies-rely-section52-copyright-act-train-large-language-models-538992)).
The Commerce Ministry has convened an eight-expert panel on whether the Act is adequate for
AI — meaning **this is live, unsettled law that may change**.

**Read for this project:**

| | Position |
|---|---|
| **v1 — private, single-user, personal study** | Squarely the use Section 52(1)(a) contemplates. This is close to the paradigm case. |
| **Public multi-tenant SaaS** | Outside it. Commercial and at scale — the exception stops applying. |

Note the interim order is **interim**, and the panel could move the statute either way.

---

## US case law — relevant if the product ever goes public

Two June 2025 district decisions favoured developers: **Bartz v. Anthropic** held training
on **lawfully acquired** books "quintessentially transformative" fair use while holding that
retaining **pirated** copies was not; **Kadrey v. Meta** landed similarly two days later
([White & Case](https://www.whitecase.com/insight-alert/two-california-district-judges-rule-using-books-train-ai-fair-use),
[Jackson Walker](https://www.jw.com/news/insights-kadrey-meta-bartz-anthropic-ai-copyright/)).
Bartz then settled for **US$1.5bn**, roughly $3,000/book, with a fairness hearing set for
April 2026
([Kluwer](https://legalblogs.wolterskluwer.com/copyright-blog/the-bartz-v-anthropic-settlement-understanding-americas-largest-copyright-settlement/)).

**The case that actually resembles us went the other way.** In *Thomson Reuters v. Ross
Intelligence*, the court found **no** fair use — because Ross built a product that
**competed with the source**. It is on appeal to the Third Circuit.

A learning product built on *Deep Learning* resembles Ross more than it resembles a model
trainer. **Market substitution is the risk factor to design against**, not "training."

Mitigating: the book is free to read online, which weakens a lost-sales argument. Not
eliminating: it does not touch the derivative-work question.

---

## Idea / expression, and one concrete instance

Facts and ideas are not copyrightable; expression is. The mathematics of eigendecomposition
belongs to nobody. **A specific diagram is expression.**

Concrete, found in this project: §2.7 contains **Figure 2.3** — the unit circle transformed
by *A*, scaled along each eigenvector direction. Animation **A3** teaches that idea.

- Re-deriving the visualisation independently → the underlying fact, not copyrightable.
- Reproducing that figure's specific composition → materially weaker.

Recorded in `docs/03-scope-v1.md` §5 and OQ-2. Irrelevant while v1 is private; **A3 must be
visually re-derived before any public release.**

The same logic applies to generated artifacts generally: an animation of a fact is our
work; an animation that is a transcription of the book's figure is a derivative of it.

---

## Architectural controls that keep us clean

Already in the design; listed so their legal purpose is explicit:

| Control | Purpose |
|---|---|
| BYOC — user supplies their own legally-accessed source | No redistribution; keeps us in the Section 52 private-use frame |
| No crawling; explicit paste (`SESSION-LOG` D5) | No systematic reproduction of the work |
| Source text never in version control (`.gitignore`) | Verified: 7 tracked files, no chapter text |
| Raw text user-scoped, encrypted, TTL-expired after derivation | Minimises what exists to be redistributed |
| Derived artifacts carry `sourceSpans[]` and **cite** chapter/section | Citation, not substitution |
| Source-free export (MFD-009) | Artifacts leave the system; source does not |
| Public release behind a separate gate (Phase 4) | The private/commercial line is the legal line |

---

## Conclusion

**Private-first is not a compromise — it is the legally strongest configuration
available**, and under Indian law it is closer to the statutory exception than the US
analysis suggested. Build v1 privately without further legal work.

**Public release requires an actual opinion** (OQ-2), and the three things to put in front
of a lawyer are: market substitution (the *Ross* factor), derivative-work risk on
figure-adjacent animations, and whether the Section 52 private-use frame survives
multi-tenancy. It will not survive commercial scale on the current statute.

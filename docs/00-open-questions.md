# Open Questions

Living document. Blocking unknowns only — resolved items move to an ADR or a decision
line in `SESSION-LOG.md` and are struck through here, not deleted.

**Rule:** anything marked `[UNKNOWN — needs verification]` or `[VERIFY]` anywhere in
`docs/` gets an entry here. A gap is never filled with a plausible guess.

---

## Open

### OQ-1 — Model provider

**Question:** Which model provider, under which data terms?
**Blocks:** Phase 3 only. Phase 1 has no LLM at all, by design.
**Constraint:** select only after reading the provider's *current* no-training and
retention terms. Carried forward from `SESSION-LOG.md` Session 00 D6.
**Status:** deliberately open. Do not resolve early — terms change, and Phase 1 does not
need it.

### OQ-2 — Jurisdiction-specific legal review

**Question:** Can any book-derived artifact be published, and under what conditions?
**Blocks:** Phase 4 (public release). Nothing earlier.
**Known:** `deeplearningbook.org` states its MIT Press contract "forbids distribution of
too easily copied electronic formats of the book." Serving the text is settled — never.
The open part is whether *our own* animations and cards that cite chapter and concept
are publishable.
**Gap:** owner is in India; the 2025–26 case law surveyed is US. Applicability unknown.
**Concrete instance found 2026-07-31:** §2.7 contains **Figure 2.3** — the unit circle
transformed by A, scaled along each eigenvector direction. Animation A3 teaches the same
idea. The mathematical fact is not copyrightable; a close visual transcription of that
specific figure is a materially weaker position. Before any public release, A3 must be
visually re-derived rather than reproduced. Flagged in `docs/03-scope-v1.md` §5.
**Status:** open. Requires a real opinion, not research. Private-first makes this
non-blocking for v1.

### OQ-4 — Frame budget verification

**Question:** Does the renderer hold ≤16 ms/frame across all three animations while a
slider is being dragged?
**Blocks:** Phase 1 exit.
**Method:** browser performance trace, not a stopwatch.
**Status:** open. Carried forward from `SESSION-LOG.md` Session 08–14.

### OQ-5 — `AGENTS.md` on Windows

**Question:** `PROMPT-PACK.md` §10 specifies `ln -s CLAUDE.md AGENTS.md`. Symlink
creation on Windows needs Developer Mode or elevation.
**Blocks:** nothing. Cosmetic until a second agent tool is actually in use.
**Options:** (a) enable Developer Mode and symlink, (b) hard copy plus a CI drift check,
(c) skip until Cursor is genuinely in the loop.
**Recommendation:** (c). One source of truth beats two files that can silently diverge.
**Status:** open.

### OQ-6 — Chapter 2 section numbering — **MOSTLY RESOLVED**

**Resolved 2026-07-31 for §§2.4–2.12.** Owner supplied the material via the private paste
path; structure recorded in `docs/03-scope-v1.md` §3.1. No source text stored.

**Still open: titles of §§2.1, 2.2 and 2.3.** They were not in the supplied material and
are **not guessed** (`CLAUDE.md` rule 1 — no invention). They are needed only to complete
the 5–8 node concept path (MUST-10); the three animations are already anchored.

**Consequence discovered while resolving this:** Chapter 2 is a dependency chain, which
complicates Phase 2 protocol step P1. Split out as **OQ-8**.

*Original question, retained for context:*
**Question:** Exact section numbers and titles within Chapter 2.
**Blocks:** finalising the concept path in `docs/03-scope-v1.md` §5.
**Constraint:** the book is **not crawled** (`SESSION-LOG.md` Session 00 D5). This must
come from the owner reading their own copy.
**Status:** `[VERIFY — owner]`.

---

## Resolved

### ~~OQ-8 — Which two sections form the Phase 2 pair?~~

**Resolved 2026-07-31 — owner chose Option A. Arm A = §2.4 (animated, A2);
Arm B = §2.5 (no animation).** Recorded in `docs/03-scope-v1.md` §8.1 under P1.

**Why this pair.** §2.4 and §2.5 are siblings, not a chain — span does not require norms,
norms does not require span. Both are substantial and comparable in length. It is the only
genuinely independent pair in Ch. 2 that also has an animation on one side: §2.7 (A3) has
2.5 and 2.6 upstream of it, and §2.11 (A1) sits downstream of 2.7 with only the much
shorter §2.10 to match it.

**Superseded:** the earlier leaning toward §2.5 vs §2.6 was withdrawn. That pair needed a
workaround for a shared definition (2.6's unit vector uses the L² norm); §2.4 vs §2.5
needs none.

**Accepted cost:** the gate tests **one** animation. A1 and A3 are never evaluated. At
n = 1 a clean result on one animation beats a contaminated result on two, and the gate's
job is to detect whether an effect exists rather than to size it. Recorded as an explicit
limit in `docs/03-scope-v1.md` §8.5 so the generalisation is never made silently.

**Consequence for the build:** **A4 (norms unit balls, §2.5) must not be built before the
gate runs** — it would animate Arm B. Deferred until after day 7.

### ~~OQ-7 — Should evaluation telemetry be a MUST?~~

**Resolved 2026-07-31 — owner: yes.** E2 (per-arm wall-clock timing) and E3 (per-concept
slider and scrub counts) are now **MUST-14** in `docs/03-scope-v1.md` §6, built at step
1.8, and included in the MUST-9 export. §6 SHOULD no longer carries telemetry.

Decisive argument: unlike MUST-13, this **cannot be retrofitted**. The data exists only
while the learning sessions are running, so omitting it costs a full re-run of the seven
days — and without it, rows 1 and 2 of the §8.4 decision rule collapse into one
uninterpretable result.

### ~~OQ-3 — Would a "stop" outcome be honoured?~~

**Resolved 2026-07-31 — owner: yes, qualified.** "I would honour a stop outcome if the
limit for animation hits very fast."

The gate as designed satisfies that condition: it returns a verdict **seven days after
v1 is instrumented**, on two sections, at zero API cost. That is the fastest honest
answer obtainable — a shorter window would measure short-term memory rather than
retention, which is the thing the whole thesis is about.

`docs/03-scope-v1.md` §8 therefore **stands as a decision rule**, not as
craft-and-portfolio criteria. §8.4 is binding.

**Recorded caveat, to be read on day 7 and not before:** the qualifier "if it hits very
fast" is the seed of a future escape route — a slow or ambiguous result is exactly the
case where the rule will feel negotiable. §8.3's null band exists to pre-empt that: a
difference too small to see is a **null**, and null routes to §8.4 row 2 or 3. It does
not route to "run it again until it works."

### ~~OQ-0 — Is the L1 legal premise real, or assumed?~~

**Resolved 2026-07-30.** Verified verbatim from `deeplearningbook.org`: the contract with
MIT Press "forbids distribution of too easily copied electronic formats of the book,"
and the HTML-per-page layout is "a sort of weak DRM." L1 in `CLAUDE.md` is accurate.
Design around it exactly as written.

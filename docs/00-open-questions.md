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
**Status:** open. Requires a real opinion, not research. Private-first makes this
non-blocking for v1.

### OQ-3 — Would a "stop" outcome be honoured?

**Question:** If the Phase 2 evaluation shows animation did not help, would the owner
actually stop or pivot?
**Blocks:** nothing before Phase 2. **Changes** how Phase 2 is designed.
**Why it matters:** if the honest answer is "I would keep building regardless," that is
legitimate — but then `docs/03-scope-v1.md` §8 should be replaced with craft-and-
portfolio success criteria rather than a decision rule. A gate that will be rationalised
past is worse than no gate.
**Status:** asked 2026-07-30, not yet answered.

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

### OQ-6 — Chapter 2 section numbering

**Question:** Exact section numbers and titles within Chapter 2.
**Blocks:** finalising the concept path in `docs/03-scope-v1.md` §5.
**Constraint:** the book is **not crawled** (`SESSION-LOG.md` Session 00 D5). This must
come from the owner reading their own copy.
**Status:** `[VERIFY — owner]`.

### OQ-7 — Should evaluation telemetry be a MUST?

**Question:** Promote E2 (per-arm wall-clock timing) and E3 (per-concept slider and
scrub counts) from the §6 SHOULD bullet to **MUST-14** in `docs/03-scope-v1.md`?
**Blocks:** nothing now. Blocks the Phase 2 gate if unresolved before v1 ships.
**Argument for:** identical to the one that made E1 into MUST-13. §8.2 measure 3 decides
row 2 of the decision rule — the branch that deletes the whole interactivity layer. A
measure that decides a branch that large is not a SHOULD. Neither can be retrofitted:
the data exists only while the learning sessions are running.
**Argument against:** a second scope increase on the same day, on a doc still marked
DRAFT. Telemetry is cheap but not free, and v1 is already 13 MUSTs.
**Status:** raised 2026-07-31, proposed in `docs/03-scope-v1.md` §8.7, not applied.

---

## Resolved

### ~~OQ-0 — Is the L1 legal premise real, or assumed?~~

**Resolved 2026-07-30.** Verified verbatim from `deeplearningbook.org`: the contract with
MIT Press "forbids distribution of too easily copied electronic formats of the book,"
and the HTML-per-page layout is "a sort of weak DRM." L1 in `CLAUDE.md` is accurate.
Design around it exactly as written.

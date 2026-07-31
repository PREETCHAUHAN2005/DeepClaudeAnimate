# 02 — Landscape

Honest comparison. For each: what it does well, what it structurally cannot do, and
whether it closes our seam.

---

## NotebookLM (Google)

**Does well.** Grounded Q&A over your own sources. As of 2026 it ships Audio Overviews in
80+ languages with interruptible "interactive mode," **Video Overviews** including animated
Cinematic variants, Mind Maps, Slide Decks, Infographics, Data Tables, **Quizzes and
Flashcards**
([Google](https://blog.google/innovation-and-ai/models-and-research/google-labs/notebooklm-student-features/),
[DigitalOcean](https://www.digitalocean.com/resources/articles/what-is-notebooklm)).
Free tier: 100 notebooks, 50 sources each, 50 chat queries/day, 3 Audio Overviews/day.

**Cannot do.** Its video is **video**. You cannot drag its learning rate, scrub a
parameter, or ask it to hold one variable fixed. It also has no verification layer — it
will narrate a wrong gradient in a pleasant voice.

**Verdict.** This is the competitor. It ate "AI explains your textbook" entirely. Anything
Manifold builds that is not manipulation or verification is a worse NotebookLM.

## Brilliant

**Does well.** Interactive STEM without video lectures — drag-and-drop problems,
interactive visualisations, animated explanations. **Koji**, its tutor, can see the
interactive components on screen and coach against them
([Brilliant](https://brilliant.org/help/why-brilliant/brilliant-vs-khan-academy/),
[e-student review](https://e-student.org/brilliant-org-review/)).
$27.99/month or $161.88/year; free tier is chapter 1 of each course.

**Cannot do.** It teaches **its own curriculum**. You cannot point it at *Deep Learning*
ch. 2 and get Brilliant-quality interactives for that specific treatment, notation, and
ordering.

**Verdict.** The nearest neighbour by far, and the one that proves the *format* works
commercially. Our differentiator is not interactivity — Brilliant already has it. It is
**interactivity over a source you chose**.

## Khanmigo

**Does well.** Conversational tutoring at $4/month, free for teachers
([AISO comparison](https://aisotools.com/compare/brilliant-vs-khan-academy-ai)).

**Cannot do.** Bound to Khan's curriculum; graduate-level ML is out of scope. Chat, not
manipulable objects.

**Verdict.** Different market. Sets a brutal price anchor: **$4/month for AI tutoring.**

## 3Blue1Brown + Manim

**Does well.** The quality ceiling for mathematical exposition. Manim is a mature,
community-maintained framework ([GitHub](https://github.com/ManimCommunity/manim)).

**Cannot do.** Renders **video** — non-interactive by construction. Rendering is slow
enough to be disqualifying (see `04-animation-approaches.md`). And the reason 3B1B is good
is Grant Sanderson's pedagogy, not the library.

**Verdict.** The aesthetic target, not the technical one. Copying the tool copies the
wrong half.

## Anki / RemNote

**Does well.** Spaced repetition, solved. FSRS-6 shipped late 2025 — stability, difficulty
and retrievability with 17 trainable weights, 20–30% fewer reviews than SM-2 at 90%
retention; Anki has shipped FSRS since 23.12 and defaults to it on new profiles
([fsrs4anki wiki](https://github.com/open-spaced-repetition/fsrs4anki/wiki/The-Algorithm),
[Anki FAQ](https://faqs.ankiweb.net/what-spaced-repetition-algorithm)).

**Cannot do.** Card authoring is entirely manual, and cards are inert — text and images,
no manipulable objects.

**Verdict.** **Do not rebuild this.** Use FSRS in Phase 3. The unsolved half is card
*generation* and card *content*, not scheduling.

## Explorable Explanations (Bret Victor, Nicky Case, Distill.pub, Mathigon)

**Does well.** The intellectual origin of the whole idea — reactive documents where the
reader manipulates the model
([Wikipedia](https://en.wikipedia.org/wiki/Explorable_explanation),
[explorabl.es](https://explorabl.es/math/)).

**Cannot do.** Every one is **hand-built, one at a time.** Distill.pub is inactive.
Mathigon covers its own syllabus. There is no *engine*.

**Verdict.** This is the seam. Explorables prove the format teaches; nobody has made them
generable at scale over arbitrary sources.

---

## Tooling adjacent

Libraries exist for the rendering layer — Mafs (React components for interactive maths),
MathBox (WebGL, declarative), CindyJS
([awesome-interactive-math](https://github.com/ubavic/awesome-interactive-math)).
Mafs' npm listing shows **0.21.0 published roughly two years ago**
([npm](https://www.npmjs.com/package/mafs/v/0.20.1)) — a maintenance risk for something
that would sit on the critical path. `docs/03-scope-v1.md` §7 assumes a hand-written
renderer instead.

---

## The seam, stated precisely

| | Own curriculum | Your source |
|---|---|---|
| **Static / narrative** | Khanmigo, 3B1B | **NotebookLM** |
| **Manipulable** | **Brilliant**, explorables | ← *empty* |

Manifold's entire claim is the empty cell: **manipulable, verified interactives generated
over a source the learner chose.**

Two occupants of adjacent cells make this hard rather than easy. Brilliant proves people
pay for the format. NotebookLM proves Google will give away the source-agnostic half for
free. The bet is that the *intersection* is defensible and that neither incumbent crosses
into it — Brilliant because its moat is hand-authored curriculum, Google because
manipulable interactives are not a video-generation problem.

`[UNSOURCED — my inference]` The 2×2 and the reasoning about why neither incumbent crosses
over are mine, not sourced.

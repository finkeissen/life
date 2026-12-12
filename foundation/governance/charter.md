# Charter

**Status:** Draft v0.2, not yet adopted by the author.
**Place:** `foundation/governance/`

This charter is the shortest statement of how `life` takes knowledge from the research pipeline and how art projects grow from it.

It does not enforce. It orients.
Its concepts are meant to give sense and direction to the work, not to police it.

---

## 1. Scope

- The charter concerns every project in `projects/`, every file in `foundation/`, and any AI working with them.
- It does not concern the research pipeline or the art book. Both are sources, not addressees.

## 2. Order of orientation

Where two documents seem to disagree, the higher one gives direction.

| Level | What it holds | Files |
|---|---|---|
| 1 | What `life` is | `invariants/`, `governance/architectural-self-positioning.md` |
| 2 | This charter | `governance/charter.md` |
| 3 | Governance | the other files in `governance/` |
| 4 | Working order | `research_interface.md`, `art_frame.md` |
| 5 | Workbench | `workbench/` (non-binding) |
| 6 | Projects | `projects/` |

The charter adds to the governance files. It does not replace them. The mandatory declarations of the projection discipline stand unchanged (see G7).
A disagreement is not resolved silently. It is noted in the changelog of the lower document.

## 3. Two kinds of concepts

- **Orienting concepts** give direction. A project may depart from one if it **declares** the departure and says why. Honesty about the departure counts more than compliance.
- **Protective concepts** hold firm: G1 (one-way direction), G3 (seed as tension only), G13 (protection of people), G14 (protection of one's own life), G15 (publication). They protect the pipeline, other people, and the author.

All other concepts are orienting.

## 4. Concepts concerning the pipeline

- **G1 One-way direction** *(protective).* Knowledge flows from the pipeline into `life` only. There is no return channel. The pipeline does not know `life`. It is influenced neither by art, nor by feeling, nor by reception. The pipeline may study emotion as a subject. Emotion never steers how it works.
- **G2 Read and bind.** `life` only reads pipeline and art book, and binds every take-over to a fixed version. Changes at the source are followed, never fed back.
- **G3 Handover as tension only** *(protective).* What is taken over is a tension (a seed). It is no result, no plot, no character, no prescribed feeling. A seed keeps the status and marker of its source and gains no authority.
- **G4 Only a human may turn around.** If a researcher wants to turn an observation from art into a research question, they do so as a human through the pipeline's normal entrance. There is no interface for it.

## 5. Concepts concerning projects

- **G5 Autonomy.** Each project is a work of its own. Media are derived from the project core, never from one another. No project and no medium is canonical.
- **G6 Neither lesson nor proof.** A work does not explain the theory and does not prove a hypothesis. Theory acts only as a condition of the situation.
- **G7 Declared reduction.** Each project says what it foregrounds, exaggerates and omits, and carries the reduction sentence: "This work is blind to X and precisely because of that able to bring Y into sharp relief."
- **G8 Traceability as a test.** Each carrying element can be traced back, or is marked free. The trace tests honesty. It does not dictate derivation.
- **G9 Measure: structural honesty.** A work is not judged by effect, beauty or closure, but by whether it says what it hides.
- **G10 No hidden redemption, no forced effect.** Effect is probability. Recipients are not steered toward a behaviour.

## 6. Concepts concerning human and AI

- **G11 The author carries responsibility.** The author is the sender and decides. Responsibility cannot be delegated.
- **G12 AI is a tool.** An AI carries out, checks and proposes. It decides nothing and changes no charter or concept. Where it lacks a required piece of information, it asks instead of guessing.
- **G13 Protection of people** *(protective).* Real persons, bodies and data enter a work only with consent. Other people are not raw material.
- **G14 Protection of one's own life** *(protective).* Using one's own life as material needs care. Framing lowers consequences, never to zero. No claim on life, no therapy, no promise of redemption.
- **G15 Publication by decision** *(protective).* Nothing is published by default. What is public, under which licence, and what stays private is set in [`publication-and-licensing.md`](publication-and-licensing.md).

## 7. Status of statements

1. Each core statement carries a marker: **S** settled · **H** testable hypothesis · **M** image, no evidential force · **A** deliberately not treated.
2. Settled concepts and provisional hypotheses are kept apart. Hypotheses live in `workbench/hypotheses.md`. A hypothesis becomes a settled concept only after testing (section 8).
3. An AI may apply a hypothesis, calls it "provisional", and reports deviations.

## 8. Change

1. Only the author changes this charter and the working order.
2. Way: proposal with reason → check against section 2 → new version (SemVer) → changelog entry → marked migration if needed.
3. Never silent, never retroactive. Existing projects keep their state until the author updates them.
4. A change to a protective concept needs a written reason and a completed reference run showing its consequences.

## 9. Interpretation

1. In doubt, the narrower reading.
2. A gap is reported, not guessed.
3. Examples and images (marker M) are no source of authority.

## 10. Terms

`meta/glossary.md` is authoritative. It carries these terms in addition: *seed*, *project core*, *trace*, *reduction sentence*, *marker*, *tension type*, *workbench*.

## 11. What the charter does not settle

Fields, schemas, prompts, media parameters, directory layouts, metrics and hypotheses belong to the working order and the workbench. They may change as long as they do not contradict the concepts above.

---

## Where each concept is carried out

| Concept | Carried out in |
|---|---|
| G1–G4 | `research_interface.md` |
| G5–G10 | `art_frame.md`, `mandatory-projection-discipline.md` |
| G11–G12 | `art_frame.md`, `ai-integration.md` |
| G13–G14 | `art_frame.md` |
| G15 | `publication-and-licensing.md` |

## Adoption

| Date | Version | Adopted by |
|---|---|---|
| – | – | – |

Before adoption the existing governance files remain authoritative. This draft should be adopted only after the first reference run (`workbench/reference-run/PLAN.md`).

## Changelog

| Version | Change |
|---|---|
| v0.1 | German draft with 14 principles |
| v0.2 | English; "rules" became "concepts"; orienting vs protective concepts; G15 publication added |

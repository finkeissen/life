# Art Frame

**Status:** Draft v0.9
**Place:** `foundation/`
**Rank:** Working order, below the [charter](governance/charter.md).

This is the frame for art projects in `life`: everything that does **not** come from the pipeline. It takes a seed (see [`research_interface.md`](research_interface.md)) and an occasion, and turns them into a project whose elements can be traced back.

The interface says **what is taken over**. This frame says **what `life` does with it**. The frame never writes into the pipeline.

Markers: **S** settled · **H** testable hypothesis · **M** image · **A** deliberately not treated.
Whatever is still provisional is kept in `workbench/hypotheses.md` and called "provisional (H-n)" here.

---

# Part A: In plain words

## A1. Why a frame?

The pipeline hands over **tensions**. An art project needs more: a recipient, a frame, a form, a body, time, figures, responsibility. None of this comes from the pipeline. It comes from `life` itself and from the art book (see B9).

The frame says how an occasion and a seed become a project that can be translated into any medium and later traced back. It is independent of any single project or medium.

## A2. What an art project must settle itself

- **For whom?** Recipient and prior knowledge.
- **In what frame?** Stage, book cover, room, duration.
- **In what form?** Novel, libretto, music, opera, film …
- **How does the course feel?** Tension, break, rest: the "expectation profile".
- **Which figures or voices?** Each with one held assumption.
- **What is the personal occasion?** Why me, why now?
- **What is left out and why?** The register of omissions.
- **Who must not be hurt?** Consent for real persons.

## A3. How a work becomes "almost inevitable"

By **narrowing step by step**. Each step removes possibilities. What remains free is written down openly.

```
occasion + seed
  → project sheet     (blind to what? sharp on what? for whom?)
  → placement         (where in the design space, 9 axes)
  → 4 verbs           (repeat · break · swing · mark)
  → course            (5–7 anchor points)
  → figures / voices
  → scene / voice matrix   ← the common middle
  → novel | libretto | music | opera | film
```

**Novel, libretto, music and opera all come from the matrix, not from one another.** They are siblings, not adaptations.

"Inevitable" here means that **almost every element can be justified**. It does not mean there is only one possible solution.

## A4. Feeling

The frame treats feeling as the place where structure becomes felt: as a **break in expectation**, not as an emotion handed to the recipient. A seed never prescribes a feeling (interface I3). A project may place a break, dose it, and mark it. What the recipient feels remains open.

How inner configuration is understood in `life` is described in `core/feeling/`. This frame does not redefine it. The art book supplies the craft (repeat, break, swing, mark; expectation profile; dead zones).

## A5. How projects relate

Each project carries the same coordinates. They show kinship:
- **same seed** → same root
- **same invariant** → same ground structure, different story
- **same form** (axes, course)
- **blindness complements:** what project A cannot see, project B shows sharply. That suggests **which project is missing next**.

Relations are **described, never forced.** No project is "the right one".

## A6. How to work on your own project

You write **one short file**: the occasion (10 lines, template in `workbench/templates/occasion.md`). You then walk through seven small steps (P0–P6, B6). Each step yields one page and **one check question**. You decide; the AI works for you.

## A7. What the frame also holds

- **Sources:** the art book is a source of its own, treated like the pipeline: fixed version, read only, no feedback.
- **Measure:** a work is not judged by effect or beauty, but by **structural honesty**: does it say what it leaves out?
- **Author:** you are the sender. You carry responsibility without guaranteed effect.
- **People:** others are not raw material. Without consent, no real persons or data.
- **Life:** using your own life as material needs care (B10). The frame is no therapy and no claim on you.
- **Publication:** what is public and under which licence is set in `governance/publication-and-licensing.md`.

---

# Part B: For AI (operational)

## B1. Concepts of the frame

| ID | Concept | Kind |
|---|---|---|
| F1 | **The trace tests honesty; it does not command derivation.** A missing trace is a finding (omission or drift), not an error. | orienting |
| F2 | **Starting from life is allowed.** A project may have `origin: personal` and `seeds: []`. Its trace then runs to T2 and T5; T3/T4 count as "not yet bound" and are added later or declared an omission. | orienting |
| F3 | **No work counts as evidence** of a hypothesis. No hypothesis is shown as fact in the work. | orienting |
| F4 | **No lesson.** Theory terms stand in accompanying files (trace, project sheet), not as explanation in the work text. | orienting |
| F5 | **No silent redefinition** of pipeline or art-book terms. Reinterpretation only with declaration. | orienting |
| F6 | **Each project states** 3–5 foregrounded aspects, what is exaggerated (and why), what is omitted (and why), and the **reduction sentence**: "This work is blind to X and precisely because of that able to bring Y into sharp relief." | orienting |
| F7 | **If a required field is missing, ask; do not guess.** Required: 7, 6, 4, 3 (B2). | orienting |
| F8 | **No unmarked redemption** as the default ending. A departure is declared in the project. | orienting |
| F9 | **No effect claimed as fact.** Effect is probability. No steering of recipients. | orienting |
| F10 | **Forms are derived from the project core / matrix**, never from another form (no adaptation). One form per run. Joined forms are joined in the matrix (`forms/composition.md`). | orienting |
| F11 | **Real persons and data only with consent** (`consent_risk`). | protective |
| F12 | **A revision changes exactly one level** and is noted in the log. | orienting |
| F13 | **Correspondences between projects are never forced.** No project is canonical. | orienting |
| F14 | **The frame is profile-neutral.** It works with `invariants[]`; profile `life` (B3) is one profile. Own profiles have 3–8 invariants, permissions and prohibitions. | orienting |
| F15 | **Field names and keywords are English; content is in the project language.** | orienting |
| F16 | **Each project has a reduction sentence and a register of omissions.** | orienting |
| F17 | **The canvas is interchangeable; the material is not.** What a work says is its material (the movements of knowing, carried by seeds). Where and when it is set is the canvas. A canvas may be changed without changing the statement. Set by the author, 2026-11-29. | orienting |
| F18 | **Partial coverage is allowed.** A work need not cover the whole research programme. It may take a section: some seeds, some levels. What it leaves out is declared (`coverage`, `omitted`). | orienting |

The interface concepts I1–I8 apply unchanged.

## B2. Project sheet / project core (medium-neutral)

Seven fields, from the top (function) to the bottom (carrier):

| No | Field | Required |
|---|---|---|
| 7 | Reduction and function (insight, comfort, protest, identity …) | yes |
| 6 | Recipient model (group, prior knowledge, culture) | yes |
| 5 | Frame and carrier (stage, cover, museum, duration) | no, given by medium |
| 4 | Self-positioning and blindness (reduction sentence in work or paratext) | yes |
| 3 | Expectation profile (repetition and break, course of tension, dead zones) | yes |
| 2 | Medium and register | no, given by medium |
| 1 | Material, channel, duration | no, given by medium |

```yaml
project_id: PRJ-<name>
origin: {type: personal | pipeline, date: <YYYY-MM-DD>, note: "<occasion>"}
seeds: [SEED-...]
profile: life            # or an own profile (3–8 invariants, permissions, prohibitions)
gap_type: world_mind | mind_mind
reduction_sentence: "This work is blind to X and precisely because of that able to bring Y into sharp relief."
core_aspects: [3..5 entries]
exaggerated: [{what: .., purpose: ..}]
omitted: [{what: .., why: .., invariant_underlit: ..}]
invariants_carried: [..]      # the rest goes to omitted
coverage: {levels: [..], seeds: [..], left_out: [..]}   # F18: the section of the research taken
canvas: {kind: person | epoch | pipeline | invented, ref: ".."}   # F17: carrier only
axes:                          # 9 axes of the art book; values are decisions
  signal_space: ..
  duration: ..
  course: arc | descent | duration_with_breaks
  symmetry_break: ..
  layering: ..
  sender: ..
  coupling: ..
  marking: ..
  reality_degree: ..
verbs:
  repeat: "<what returns, at which scale>"
  break: "<where, in which dose>"
  swing: "<which coupling level; counts as H>"
  mark: "<how the cut is framed>"
anchor_points: [A1..A7]        # 5–7
receiver: {group: .., prior: .., culture: ..}
frame: {...}
forms: [novel, libretto, music, opera, film, ...]   # modules, see forms/
composition: [...]            # see forms/composition.md
channels: [text, sound, body]  # optional, if forms are joined
consent_risk: ..
ai_contribution: ..            # where AI took part; see publication-and-licensing.md
release_stage: 0 | 1 | 2       # see publication-and-licensing.md
versions: {life: .., art_book: .., pipeline_refs: ..}
```

## B3. Profile `life`: the 8 parameters

1. Limited perception → marked, not filled, gaps.
2. Local coherence under global blindness → several voices each coherent in itself, no higher instance.
3. World over consciousness → the world tests every model.
4. Irreversibility → no rewind; return only at a cost.
5. Resonance without redemption → resolution dosed or denied.
6. Held assumption → a figure clings against the finding.
7. Responsibility without guaranteed effect → the sender is an open variable.
8. Failure as a fit gap between capability and situation.

## B4. Element trace (the carrying structure)

Each element of a work gets a line in `trace.yaml`:

```yaml
- id: ELM-<project>-<nnnn>
  medium: novel | libretto | music | opera | film | ...
  type: scene | motif | character | number | chapter | ...
  anchor: A1..A7            # T1
  verb: repeat | break | swing | mark
  parameter: 1..8           # T2
  seed: SEED-...            # T3
  tension_type: <type>
  free: false               # true = deliberately free, marked
```

Trace levels: T0 element → T1 anchor point / verb → T2 parameter → T3 seed → T4 pipeline artefact → T5 life occasion.

**Checks after each media run:**
1. Does each carrying element have a trace to T2, or `free: true`?
2. Is each seed used in at least one element, or justified in `omitted`?
3. Does no element claim more than the marker of its seed allows?
4. Is no pipeline term redefined without marking?
5. **Five structural questions:** (a) Is the reduction declared? (b) Is the self-positioning legible? (c) Does the work keep its own limits? (d) Is the reduction recognisable? (e) Are blindness and omission named?

Measure: `trace_coverage = elements with trace ≥ T2 / all elements` (provisional, H-2). Always give it together with the list of elements without a trace.

Aesthetic success, emotional effect and closure are **not** the measure. The measure is **structural honesty** (G9).

## B5. Human input

The occasion file has ten lines (template: `workbench/templates/occasion.md`): occasion, question, seeds, recipient, function, not to say, pain point, media, figures/voices, frame. If lines 4, 5, 6 or 7 are missing, the AI asks (F7).

## B6. Working path P0–P6 (provisional, H-9)

Fixed context in every run: a short core pack (role, extract of the art book, profile `life`, the concepts above). Rough size without the work: about 6 000 words (H-4). Frame documents are passed on **unchanged**.

| Step | Input | Output (max. 1 page) | Check question |
|---|---|---|---|
| **P0 Find the seed** | occasion + list of pipeline artefacts | 1–3 seed cards | Is the problem binding explicit? |
| **P1 Project sheet** | core pack + seed + lines 1–7, 10 | fields 7, 6, 4, 3 + reduction sentence + `omitted` | Required fields filled? Otherwise ask |
| **P2 Placement and verbs** | P1 | 9 axes, 4 verbs, anchor points A1–A7, expectation profile | Dead zones (void / noise) marked? |
| **P3 Figures / voices** | P2 + line 9 | per voice: held assumption, fit gap, register | No figure is a mouthpiece for a thesis? |
| **P4 Matrix** | P2 + P3 | table: rows = anchor points, columns = voices, cell = situation + `tension_type` + verb | `trace_coverage` above the threshold? |
| **P5 Media derivation** | matrix + media parameters | outline / number plan / motif map / scene sequence of **one** medium | No adaptation from another medium? |
| **P6 Self-check** | work + concepts + B4 checks | list of departures, `omissions.md`, **one** revision step | Only one level changed? |

Prompt wording for each step: `workbench/templates/prompts.md`.

Each form follows **its own logic** and does not give it up to imitate another. Specifications for each form: `forms/`. How forms are joined: `forms/composition.md`.

## B7. Relating projects

Each project gives these coordinates (from B2): `seeds`, `invariants_carried`, `gap_type`, `level_7`, `axes`, `course`, position on the virtual timeline, `reduction_sentence`. Relations are kept in `projects/relations.yaml` as description, not as norm.

*AI task "propose next project":* collect all `reduction_sentence` values, list every X (blindness), and propose a project whose Y sharpens a frequent X. Give it as a suggestion (M), not as an instruction (H-6).

## B8. Findings from art (inside `life` only)

Findings are kept in `projects/<project>/`. They do **not** go to the pipeline (I2).

| Finding | Form | Marker |
|---|---|---|
| Register of omissions | list per project; a repeated omission marks a pressure point of the projection | H |
| Open question | note in the project | M |
| Failed projection | report: which invariant did not carry | H |
| Reception data | test readers, self-report, spread of reconstructions (private until released) | H |
| Untranslatable | a place that went into no medium | M |

Use: revision in the project, adjustment of `life` concepts, occasion for later projects.

## B9. Sources (read only, forward only)

| Source | Kind | Binding |
|---|---|---|
| Pipeline (repositories 1–5) | knowledge, tensions | only through seeds (`research_interface.md`) |
| Art book (volume 54, `54_kunst_en.tex`) | theory of effect: 4 verbs, 9 axes, project bridge, prompt appendix | fixed version (date, hash) in `versions.art_book` |
| `foundation/` of `life` | invariants, models, governance | version in `versions.life` |

- The art book is **only read**. `life` does not act back on it. If it changes, the same update guidance applies as for seeds.
- Terms of the art book are not silently reinterpreted (F5).
- The art book itself says its assignment to repositories is a proposal. This frame does **not** depend on that assignment being correct.
- Volumes not yet integrated (for example the psychology volume on effect) are listed as **not integrated**, not completed from memory.

## B10. Measure, author, ethics, border to life

**Measure:** structural honesty. Aesthetic success, emotional effect, narrative closure and philosophical consistency are not the measure.

**Author / sender:** intention, control and responsibility are **explicit variables** in the project sheet (`sender` on axis 6, field `origin`). Steering recipients toward a behaviour is excluded (F9).

**Ethics:**
- Real persons, bodies or data only with consent (F11). `consent_risk` is required if any are involved.
- Others are not raw material.
- Works that are made to look like a find although they are designed are not allowed (no output as a find).

**Border to life** (from the art book, chapter "Life as total work of art"):
- Life need not resolve or fulfil itself; development is not progress.
- Life has no rehearsal. Designed things also have consequences. Framing lowers them, never to zero.
- Redemption, comfort and "everything returns" are not statements of this frame.
- The frame does not deal with crisis, self-harm or therapy. Whoever reads it as help in distress needs support rather than theory.

## B11. Relation to existing `foundation/` files

This frame does not repeat them, it refers to them:

| Topic | File |
|---|---|
| Invariants | `invariants/core-invariants.md` |
| Mandatory declarations | `governance/mandatory-projection-discipline.md` |
| Short form of the chain | `governance/projection-protocol.md` |
| Inner configuration | `core/feeling/` |
| Question architecture | `models/question-architecture.md` |
| Seven levels | `models/seven-levels.md` |
| Virtual protagonists | `models/virtual_protagonists.md` |
| Medium assignment | `projects/projection_map.md` |
| Art forms and their composition | `forms/` |
| Publication and licences | `governance/publication-and-licensing.md` |

Where they disagree, the governance files give direction until this frame is adjusted by a new version. Disagreements are noted in the changelog.

---

# Changelog

| Version | Change |
|---|---|
| v0.1–v0.6 | Developed as one German file together with the interface |
| v0.7 | Split from the interface; added sources, measure, relation to `foundation/` |
| v0.8 | English; rules became concepts (F1–F16, orienting or protective); feeling linked to `core/feeling/`; hypotheses, proposal register, reference run, media parameters, prompt wording and templates moved to `workbench/`; publication fields added |
| v0.9 | F17 canvas and material; F18 partial coverage; fields `canvas`, `coverage` |

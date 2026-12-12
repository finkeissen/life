# Matrix specification

**Status:** workbench, provisional (H-5, H-13, H-18, H-19). Draft v0.1. Built from the BEING dry run (`reference-run/matrix-being.md`).
**Place in the chain:** occasion + seeds → project sheet → placement → **matrix** → forms (`foundation/forms/`).

The matrix is the common middle. It decides **what happens where and to whom**, without deciding how a form says it. This file fixes what goes in, what is in it, and what comes out for each piece.

---

## 1. What goes in

| Source | What is taken | Where it lands in the matrix |
|---|---|---|
| **Pipeline** (via seed card) | `tension_type` | cell type; picks the lead verb and dose (`derivation/tension-to-form.md`) |
| | `level_7` | where the tension shows (`derivation/placement-tables.md`) |
| | `gap_type` | stance: one perspective against the world, or several that do not join |
| | `held_assumption` | the held assumption of a voice |
| | `forbidden_readings`, `blind_spot_declared` | list of forbidden cell contents; seed of the reduction sentence |
| | `pipeline_state`, marker | cell marker (a cell never claims more than its seed) |
| | `problem_binding` (the question) | the situation of the row where it first appears |
| | falsification clause of the artefact (what would break it) | candidate for the break at A5 |
| | actor roles (`ACTOR_MODEL.md`) | placeholder voices (`derivation/figure-types.md`) |
| | path (problem → claim → matrix → hypothesis → prediction → outcome → audit) | anchor points A1–A7 (`derivation/course-skeleton.md`) |
| **Art book** | four verbs, nine axes, dead zones | cell verb, project axes, check for void and noise |
| **Occasion / author** | function, recipient, not-to-say, pain point, voices, frame | project sheet fields 7, 6, 4, 3; voice names; excluded cells |
| **Foundation** | profile `life` (8 parameters), invariants | parameter per cell (trace T2) |
| **Project** | `connecting_line` and its direction | link field of each cell |
| **Forms** | form specs, composition | which channels exist; how rows and columns are read |

**Coverage:** a matrix may take only a section of the research programme (some seeds, some levels). It records this in `coverage` and lists what is left out (frame F18). Interchangeable canvas, fixed material (frame F17).

**Never goes in:** plot, finished characters with biography, text or music, anything from a finished work, a prescribed feeling (interface I3), real persons without consent (G13).

**Minimum to build a matrix:** at least one seed (or `origin: personal` with an open `seeds: []`), reduction sentence, receiver, expectation profile, ≥2 voices, ≥5 anchors. If missing, ask (F7).

## 2. What is in it

```yaml
matrix:
  project: PRJ-<name>
  version: 1
  anchors: [A1..A7]            # 5 or 7, with the pipeline station each stands for
  voices:                       # columns
    - {id: V1, role_from: author, assumption: "..", fit_gap: "..", real_person: false}
  channels: [text, sound, body, image, space]   # only those the forms need
  line:                         # the connecting line
    nature: open | reincarnation | flashback | ancestors
    default_direction: F | B | R
  cells:
    - id: C-A3-V2
      anchor: A3
      voice: V2
      situation: "<one sentence, no scene>"
      seed: SEED-..             # or null
      movement: 1..6            # see derivation/canvas.md (H-20)
      canvas: {kind: person | epoch | pipeline | invented, ref: ".."}   # carrier only, never content
      tension_type: authority_creep
      verb: repeat | break | swing | mark
      dose: low | mid | high
      marker: H
      parameter: 2              # of the 8
      links:
        - {to: C-A2-V1, direction: B | F | R, kind: rereads | echoes | causes}
      channel_notes: {text: "..", sound: "..", body: ".."}   # optional
      free: false
      because: "<what requires this cell: movement, precondition, canvas feature, form need>"   # H-21
      contingent: false         # true = free choice, declared
      omitted_alternative: "<what this cell does not do>"
  empty_cells: [{cell: .., reason: "the voice does not speak"}]
  checks: {void: [..], noise: [..], mouthpiece: [..], redemption: none}
```

Rules for the cell (orienting): one situation, one type, one lead verb; no named scene; no prose.

## 3. What comes out

Each form reads **its own part** of the matrix and must add what the matrix does not give.

| Form | Reads from the matrix | Output (project piece) | Must add itself |
|---|---|---|---|
| **Novel** | rows → chapter groups; columns → focal figures; cells → scenes; links → re-readings and echoes; marker | chapter plan with a scene list per chapter; narrator rule per voice | narrating instance, language, scene detail, length, reflection |
| **Libretto** | rows → scenes; columns → sung voices or chorus; cells → numbers (aria, duet, ensemble); links → returning text figures; `channel_notes.text` | scene and number plan with voice assignments and text figures | rhythm, singability, wording, number lengths |
| **Music** | rows → sections; cells → motifs and textures; verbs → repeat and deviation; links → returning figures changed; `channel_notes.sound` | motif map (what returns, where changed), section plan, resolution dosage | key, form, instrumentation, harmony, melody |
| **Performance** | cells → actions and positions; `channel_notes.body`; links → repeated gestures | action score per scene | bodies, space, light, consent and safety |
| **Opera** | all three above, plus the **channel contradictions** per cell | joint plan of text, sound, body per number; lead channel per anchor | casting, ensemble size, duration, staging |
| **Film** | rows → sequences; columns → points of view; cells → scenes with image and sound decision | sequence plan; recurring frames | shots, rhythm of cuts, locations |
| **Essay** | rows → sections; cells → claims left open | section sketch | argument, voice |
| **Installation** | rows → stations; channels → object, light, sound, text | path plan | room, material, safety |
| **Visual art** | cells → elements in a picture or series | element and zone plan | image, material, frame |

**What never comes out of the matrix:** finished text, notes, images. Those come from the form.

## 4. The return path (trace)

Each output element gets a line in `trace.yaml` with: its cell ID, anchor, verb, parameter, seed, `read_order`, `cause_order`, and `free`. The cell is the join between different pieces (siblings point to the same cell). A piece that does not follow its cell must say so (omission).

See `derivation/necessity.md`: details derive from the construction; what does not is declared contingent.

## 5. Checks on the matrix itself

1. Every seed appears in at least one cell, or is declared omitted.
2. Every filled cell has a verb, a type, a marker, and an `omitted_alternative`.
3. No anchor has two breaks in the same voice.
4. A cell never carries more than the marker of its seed (S, H, M, A).
5. Empty cells are listed with a reason.
6. Share of `free` cells is stated; above a third, find another seed or accept openness (H-19).
7. Backward links are marked; their cause order is entered (H-18).
8. No voice states the thesis (mouthpiece check).
9. Void and noise are checked per row and per voice.

## 6. Gaps found

| Gap | Effect | Where it goes |
|---|---|---|
| Input fields for receiver, expectation profile and not-to-say do not exist in the BEING case | matrix runs on defaults; risk of drift | author input; H-3 |
| No rule for cells with several seeds | unclear which type applies | proposal V28 |
| No `dose` scale defined | `low/mid/high` is only a word | proposal V29 |
| Channels beyond text, sound, body undefined | film and installation need image and space | extend after first film or installation |
| No rule for the matrix of a cycle (one matrix or several) | five novels may need a super-matrix | H-13, V30 |
| No mapping from the artefact's falsification clause to a break | A5 was chosen by hand | V31 |
| `swing` in a cell is an H | cannot stand as an instruction | stays H |

## 7. Next steps
- Rewrite `reference-run/matrix-being.md` against this schema (YAML plus table view).
- Write a form-reading sheet for the novel and the libretto from §3.
- Decide V28–V31 after the first real run.

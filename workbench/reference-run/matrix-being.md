# Matrix: BEING (dry run, v2, P4)

**Status:** workbench, provisional (H-5, H-13, H-18, H-19, H-20). Rewritten against `../matrix-spec.md`. Machine view: `matrix-being.yaml`.
**Placeholder figures only. No real persons.** All canvases are placeholders; their accuracy is not checked (omission).
**Course:** `duration_with_breaks`. **Seeds:** S1 = SEED-H002-01 `authority_creep`, S2 = SEED-H005-01 `held_assumption`.

## Coverage (frame F18)
Taken: levels 4 and 5, two seeds. Left out: H003 and H004, levels 1–3, 6, 7 as carriers, candidate seeds S-03, S-08, S-09.

## Material and canvas (frame F17)
The material is the sequence of **movements of knowing** (1 take the given · 3 order · 4 test · 5 doubt · 6 know one's limits). The canvas changes per voice:
- **V1** runs on the canvas `person` (a life span).
- **V2** runs on the canvas `epoch` (an institution over time).
- **V3** and A7 run on `pipeline` (the structure of the research).
In every row the voices **carry the same movement on different canvases**. This is the test of H-20: if the movement is not recognisable across V1 and V2, the work is about the canvas.

## Voices
| Voice | From | Held assumption | Canvas |
|---|---|---|---|
| V1 | author | "If I write it carefully, it holds." | person |
| V2 | gateway | "I only apply the rule." | epoch |
| V3 | archivist | "Keeping is not accepting." | pipeline |

## Cells
Cell: movement · type · verb/dose · marker · link. `–` = the voice does not speak.

| Anchor | V1 (person) | V2 (epoch) | V3 (pipeline) |
|---|---|---|---|
| A1 problem | 1 · open_gap · mark/low · M · *free* | – | 1 · open_gap · mark/low · M · *free* |
| A2 claim | 1 · S2 held_assumption · repeat/low · H | 1 · S1 authority_creep · repeat/low · H | – |
| A3 gate | 3 · S1 · repeat/low · H | 3 · S1 · repeat/mid · H · **F→C-A4-V2** | – |
| A4 hypothesis | 3 · S2 · repeat/mid · H | 3 · S1 · repeat/mid · H · **R echoes C-A2-V1** | 3 · open_gap · repeat/low · M · *free* |
| A5 answer | 4 · S2 · **break/high** · H · **B rereads C-A2-V1** | 4 · S1 · break/mid · H | – |
| A6 price | 5 · S2 · break/mid · H | 5 · S1 · mark/low · H | – |
| A7 audit | 6 · blind_spot · mark/low · M · *free* (pipeline canvas) | – | 6 · blind_spot · mark/low · M · *free* |

15 cells, 5 free, 10 seeded, 6 empty cells with reasons.

## Checks (spec §5)
1. Both seeds appear. ✔
2. Every filled cell has verb, type, marker, `omitted_alternative`. ✔ (in the YAML)
3. No anchor has two breaks in one voice. ✔
4. No cell claims more than its seed's marker: seeded cells H, free cells M. ✔
5. Empty cells have reasons. ✔
6. Free cells: 5 of 15 (one third). On the limit (H-19).
7. Backward links: one (`rereads`, A5 → A2). One resonance (`echoes`). Cause order equals reading order (H-18 not yet forced).
8. Mouthpiece: no voice states the thesis. ✔
9. Dose: 9 low, 5 mid, 1 high. One real peak (A5, V1). No risk of noise; risk of **void** at A1, A7.

## What this version changes against v1
- Every cell now carries movement and canvas. The canvas is tied to a **voice**, not to a row.
- Risk: when each voice always has the same canvas, canvas starts to look like **character** and not like a carrier. To test H-20 properly, a later version should **swap** canvases between voices in at least one row.
- The line is now visible without a decision: movements echo across canvases (F between V2 cells, R at A4, B at A5).

## Open for the author
1. Which canvas do you want for V1 (which life span) and V2 (which epoch)? None is entered.
2. Do you want to swap canvases in a row, to test the interchange?
3. Which seeds should fill the free cells (S-03, S-08, S-09 as candidates)?

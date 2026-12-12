# Necessity: deriving details from the construction

**Status:** workbench, provisional (H-21). Aim set by the author, 2026-11-29: details (canvas, history, text, music …) should follow from what the narrative needs. As little as possible is chance.

## The idea
A work is built from a **systematic construction of epistemology**: movements of knowing, each with preconditions and consequences. What a movement needs fixes what the canvas must offer. What the canvas offers fixes what a form can show. Each detail is then either **derived** (it is there because something needs it) or **contingent** (a free choice, declared).

```
construction (movements, dependencies)
   → requirements on the canvas (what a movement needs to be possible)
      → requirements on the form (what shows it)
         → detail (a scene, a word, a motif)
Each step carries a `because`. If none exists, the detail is contingent and says so.
```
This does not contradict the trace (F1): the trace tests honesty, and necessity is the stronger aim. A detail that is contingent is allowed. Hiding that it is contingent is not.

## 1. Construction: movements and their dependencies (sketch)
Draft from the pipeline's own rules (problem binding, admissibility, falsification condition, STOP). **My sketch**, to be replaced or confirmed from the research programme's epistemology volumes.

| Movement | Needs before | Gives afterwards | Cannot do |
|---|---|---|---|
| 1 take the given | a gap that is felt (problem binding) | a claim held | claim it to be true |
| 2 interpret | something given | meaning, a reading | become evidence |
| 3 order and justify | claims, categories | a system, a rule | carry a claim across a border without ground |
| 4 test | a claim with a condition under which it fails; a world that can answer | support, failure, or no answer | be repeated to force a different answer |
| 5 doubt | a failure, a conflict or a STOP | a lost certainty | return to the earlier state free of cost |
| 6 know one's limits | doubt, or a declared blindness | the reduction sentence | become redemption |

Dependencies (partial order, not a development): 4 needs 1 and 3; 5 needs 4 or a conflict; 6 needs 5. 1, 2 and 3 can come in any order. Any movement may return later, at higher or lower scale.

## 2. Requirements on the canvas
What the canvas must offer so that a movement is possible. **Any** canvas that offers it will do (F17).

| Movement | The canvas must offer |
|---|---|
| 1 | something held as given, with a source of authority (tradition, teacher, upbringing, a text) |
| 2 | room for inner reading; a language of meaning |
| 3 | a system that orders (institution, school, law, grammar), with a border |
| 4 | **a world that can answer**: an event, an experiment, a consequence the figure cannot arrange |
| 5 | irreversibility: a loss that stays |
| 6 | a witness or a record: something that keeps what the figure cannot hold |

**Selection rule:** choose the canvas that offers the requirements of **all movements used**, with the **fewest extra features**. A feature that the construction does not require is contingent and declared.

*Illustrative only, not a decision:* a cloistered scholarly order offers 1, 2, 3 and 6 richly; for 4 it needs an event the figure cannot arrange (an illness, a dispute, a flood). If no event is available, either the canvas changes or movement 4 is shown by its absence (`stop`).

## 3. Requirements on the form
What a form must do so that a movement can be felt (derived from the verb, see `tension-to-form.md`).

| Movement | Needs in a form (examples) |
|---|---|
| 1 | a repeated situation that sets the expectation |
| 3 | an ordering device (chapter order, number order, a recurring figure) |
| 4 | **the break**: expectation withheld or contradicted at a marked place |
| 5 | an irreversible change: a motif that does not return unchanged |
| 6 | a frame that says "designed" (mark) |

## 4. The register: derived or contingent
Every cell and element carries:
```yaml
because: "<what requires it: movement n, precondition, canvas feature, form need>"
contingent: false        # true = free choice, declared, with a note on why free
```
Measure (provisional): `necessity_share = elements with a because / all elements`. It is the sibling of `trace_coverage`: the trace looks **back** to the seed, necessity looks **across** to why this and not something else. Report with the list of contingent elements. Contingent is not bad; it is honest.

## 5. Applied to BEING (v2): what the construction requires
From `reference-run/matrix-being.md`. Nothing is invented here.

| Cell | Needed | Therefore the canvas for this cell must offer | Status |
|---|---|---|---|
| A5 V1 (test, person) | a world that answers | an event in the life that the figure did not arrange | **open: author** |
| A5 V2 (test, epoch) | a world that answers | an event in the institution's time | **open** |
| A6 (doubt) | irreversibility | a loss that stays | open |
| A7 (limits) | witness or record | an archive or a witness | V3 fills it: derived |
| A3 (order) | a border and a system | an institution with a border | V2 fills it: derived |
| A1/A2 (given) | a source of authority | tradition, teacher, upbringing | open |

The choice of epoch and life span follows these requirements. Whatever remains free afterwards (names, places, years) is declared contingent.

## 6. Limits
- **Full necessity is not reachable.** A work needs names, a language, a setting. These are contingent, and declared.
- **Necessity is not truth.** A derived detail is only derived from this construction, which is provisional.
- **Over-determination kills life.** Where derivation leaves nothing open, check for noise or void of another kind: the work may turn into a diagram (frame F4).
- The construction in §1 is not the pipeline's own. Until it is replaced, mark every `because` that rests on §1 as H.

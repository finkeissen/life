# First check of H-1: tension types against real pipeline states

**Status:** workbench. Checked once against repositories 1, 3, 4, 5. **Not checked:** repository 2 (MMS) and real gap artefacts of the matrix.

Sources: `1_research-program_analytics/HYPOTHESIS_LIFECYCLE.md`, `3_matrix_artifacts` (admissibility, `1_system/conflict`), `5_predictions_verifiable/README.md`, legacy repository `0_legacy_inadmissibility`.

| Real pipeline event | Type | Note |
|---|---|---|
| Hypothesis `falsified` (never deleted, never reactivated, new identifier needed) | `falsified` + `irreversible: true` | Strong for art: irreversibility is already built into the pipeline. |
| Hypothesis `inactive` (paused, not refuted) | `suspended` | **Added.** Missing in the first catalogue. |
| Prediction outcome "STOP: evaluation not meaningfully possible" | `stop` | Clearly separate from empirical failure. |
| Prediction outcome "empirical failure" | `falsified` | |
| Prediction outcome "empirical support" | no type (only `confirmed_cost` if there is a cost) | Deliberate; supports H-10. |
| Prediction outcome "instantiation refinement" | no type | Not a break but a sharpening. Poor as a seed. |
| Matrix: conflict (equal claims stay side by side; "conflict is not error") | `unresolved_conflict` | Fits closely. |
| Matrix: admissibility gate, "illegitimate transfer" | `inadmissible_transfer` | Fits closely. |
| Legacy: runs that cannot be interpreted | `uninterpretable` | **Added.** |
| H001: creeping transfer of authority under scale | `authority_creep`, `scale_break` | Come from hypothesis content, not from status values. |
| Reduction sentence / blindness of the pipeline | `blind_spot` | |
| Known gap (gap artefact) | `open_gap` | Names of gap artefacts not yet checked against real files. |
| `held_assumption` | content of hypotheses, not a status | Visible only by reading single hypotheses. |

**Result:** all documented status values map to a type. Two types were added (`suspended`, `uninterpretable`). Two events are deliberately not seeds (support, refinement). H-1 counts as **changed and partly confirmed**. Final only after repository 2 and a look at real gap artefacts.

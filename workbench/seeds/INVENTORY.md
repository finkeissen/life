# Seed inventory (first pass)

**Status:** workbench, provisional (H-1, H-15). Read-only survey of the pipeline on 2026-11-29. Nothing was written to the pipeline.
**Commits read:** repo 1 `6ff55b7` · repo 3 `b4f21a3` · repo 4 `8200dbe` · repo 5 `8e32051`. Hashes of single files are not yet computed (V24).

## What the pipeline really holds

- Repo 4: five active hypotheses (H0001 is a template). `falsified/` and `inactive/` are **empty**.
- Repo 5: one prediction (P001) and one run (RUN-2026-02-001), whose results are still `TBD`.
- Repo 3: `gaps_candidates.md` lists *possible* gap sources only. It states that no real Gap exists yet.
- Repo 1: models (STOP model, actor model, layers, hypothesis lifecycle).

**Consequence:** no real `falsified`, `suspended`, `stop` or `open_gap` instance exists yet. The seeds below are therefore either from hypothesis content, from the models, or from the candidate list. Types without an instance are marked.

## Candidate seeds

| No | Source | Type | Tension in one sentence | Marker |
|---|---|---|---|---|
| S-01 | repo 4 `H0002` (role collision, authority migration; falsified if declared roles fail to stop it) | `authority_creep` | Nobody decides, yet authority moves, because roles blur. | H |
| S-02 | repo 4 `H0002`, falsification clause 3 (enforcement cannot see implicit role switching) | `blind_spot` | The guard cannot see the change it guards against. | H |
| S-03 | repo 4 `H0003` (shared categories as equilibria without presupposed space) | `open_gap` | Whether a common world arises from separate ways of dividing it is still open. | H |
| S-04 | repo 4 `H0004` (saturation of model knowledge; refutation by second areas, one pilot per field is the known weakness) | `scale_break` | What seems exhausted in one field may only be a limit of the one look at it. | H |
| S-05 | repo 4 `H0005` (novelty must come from outside the model) | `held_assumption` | A holder of knowledge assumes the outside will bring something new, and has not yet measured it. | H |
| S-06 | repo 5 `P001` / RUN-2026-02-001 (scaling test; result `TBD`) | `suspended` | A test is set up and its answer has not come. | H |
| S-07 | repo 1 `STOP_MODEL.md` | `stop` | A refusal that is neither error nor verdict. Model only; no real STOP yet. | S (model) |
| S-08 | repo 3 `gaps_candidates.md`, "Meta / Reflexive": observer position undefined; evaluation criteria invalidate themselves | `unresolved_conflict` or `blind_spot` | The one who judges stands inside what is judged. Candidate only, not an actual gap. | M |
| S-09 | repo 3 candidates, "Systemic": responsibility diffuses below the admissible threshold | `authority_creep` | Many act, no one is answerable. Candidate only. | M |

## Types without a real instance

`falsified`, `confirmed_cost`, `uninterpretable`, `inadmissible_transfer` (only as rule, not as event). Any seed for them would be invented. Do not create one until the pipeline produces an event. For a first reference run this is no loss: S-01…S-06 cover six types.

## What this shows

1. **H-1 holds in form, but the pipeline is young.** Statuses map, but most real states are `active` hypotheses without outcome. The best material is **content** (what a hypothesis is about), not status.
2. **H-10 cannot be tested yet.** There is no confirmed or falsified result to compare.
3. **Candidate type: `pending`.** Several real items are *prepared but unanswered* (P001, H005 "not yet measured"). `suspended` fits only roughly. Consider a type `awaiting` (proposal, not decided; H-15).
4. **Content-based seeds work.** S-01, S-03 and S-05 already carry a situation (blurred roles, divided worlds, waiting for the outside) without needing a status event.
5. **Marker discipline matters.** Seeds from hypotheses must stay `H`; none may show the hypothesis as fact (concept I5).

## Suggested seeds for the reference run

For BEING (a personal project about identity and held assumptions, if confirmed): **S-01** (`authority_creep`, role blur between father, teacher, institution) and **S-05** (`held_assumption`). Both fit profile parameter 6 and `projects/being/characters/`. This is a suggestion; the occasion decides.

## Not done

- Repo 2 (MMS) not read for seeds.
- No seed card has been written in full (`research_interface.md` B2). Do that for the two chosen seeds only.
- Domain content (`1_research-program_analytics/books/*.yaml`) not surveyed (V21).

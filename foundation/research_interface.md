# Research Interface

**Status:** Draft v0.8
**Place:** `foundation/`
**Rank:** Working order, below the [charter](governance/charter.md).

This document describes **only the border** between the knowledge pipeline (github.com/finkeissen, repositories 1–5) and `life`: what is taken over, in which form, and how it stays current.

What `life` does with a seed (project sheet, matrix, trace, media) is described in [`art_frame.md`](art_frame.md).

**Basic principle:** a one-way street. Pipeline → `life`. The pipeline knows nothing of `life`. Updates run forward only. There is no feedback.

Markers: **S** settled · **H** testable hypothesis · **M** image · **A** deliberately not treated.
Hypotheses about this interface are kept in `workbench/hypotheses.md`.

---

# Part A: In plain words

## A1. The idea in five sentences

1. The research pipeline thinks. It tests claims and also says where something does **not** work (stop, falsified, gap).
2. Art can make these places **felt** instead of explaining them.
3. The interface therefore hands art no results, but **tensions**: "here something does not hold".
4. Every work can then be **traced backwards**: scene → decision → tension → place in the research.
5. The arrow goes **one way**. What art notices stays in `life`.

*An image:* the pipeline is the map, art is the hike, the interface is the guidebook. It says where to start and where the ground is dangerous. It does not walk for you.

## A2. Three orientations

1. **No lesson.** A work does not explain the theory. Theory works in the background, as a condition of the situation.
2. **No proof.** A work does not prove a hypothesis.
3. **Say what is missing.** Each project writes down what it is blind to (the reduction sentence).

## A3. What the research hands over: the seed

A **seed** is a small card carrying one tension. It states:
- **where from** (which hypothesis, which stop, which gap),
- **what kind of tension** (table below),
- **what must not be made of it** (for example redemption, proof),
- **what the seed itself is blind to.**

Twelve tension types, in plain words (provisional catalogue, checked once against the pipeline, see `workbench/h1-check.md`):

| Type | In words | How it may feel |
|---|---|---|
| `stop` | The process has to halt because evaluation is not possible (not the same as "wrong"). | Something expected fails to appear. |
| `inadmissible_transfer` | Something is passed off as true without ground. | A construction acting as if it were found. |
| `falsified` | It could be tested and the prediction fails. There is no way back; to continue one needs a new identifier. | One holds on and the world disagrees. |
| `held_assumption` | One clings to an assumption although it does not hold. | A figure who cannot let go. |
| `open_gap` | A gap that remains. | A deliberately empty place. |
| `unresolved_conflict` | Two views are each right in themselves but do not fit together. | Two voices, no higher instance. |
| `scale_break` | What held at small scale does not hold at large scale. | No way back without a price. |
| `authority_creep` | Power enters unnoticed. | Roles and rules that become independent. |
| `blind_spot` | The research names its own blindness. | The reduction sentence of the work. |
| `confirmed_cost` | Confirmed, but at a high price. | An answer without redemption. |
| `suspended` | Not refuted, no longer pursued; may be resumed. | A question left lying. |
| `uninterpretable` | There are traces (runs, data) that cannot be read. | An archive without a key. |

*Note:* a smooth confirmed result makes poor material for art. A costly or unfinishable one makes good material (hypothesis H-10).

## A4. What happens with what art notices

It stays **in `life`**: omissions, open questions, failed projections, reactions of test readers. This is knowledge about the art and about yourself, not a contribution to research.

The pipeline may study emotion as a **subject**. Its way of working must never be steered by emotion. That is why there is **no way back**.

If you later want to turn an observation into a research question, you do it **as a human**, through the pipeline's **normal entrance** with its own problem binding. No interface exists for it.

## A5. Two starting paths

- **From research:** take a pipeline place (for example a stop) and ask what it would look like as a situation.
- **From life:** you have an occasion (an event, an image, a question). Afterwards you look for the research place that frames it. For personal projects this is the usual path. Life comes first; research only orders it.

---

# Part B: For AI (operational)

## B1. Concepts of the interface

| ID | Concept | Kind |
|---|---|---|
| I1 | Pipeline artefacts are only **read**, never changed. | protective |
| I2 | **One-way direction.** There is no return channel. Findings from art stay in `life`. The pipeline does not know `life` and is never influenced by art or emotion. | protective |
| I3 | A seed holds **no plot, no characters, no fable**, and no prescribed feeling. It says what should not add up, never what the recipient should feel. | protective |
| I4 | Each seed is bound to a **fixed version** (commit/hash). Without binding it is invalid, except for `origin: personal` (see `art_frame.md`, F2). | orienting |
| I5 | A seed is **no evidence.** It takes the marker and status of its artefact, never more. | orienting |
| I6 | A seed has **exactly one `tension_type`**. It may bundle several artefacts (cluster) if they carry the same tension. | orienting |
| I7 | `life` assigns all its own IDs (SEED, PRJ, ELM). Pipeline repositories are referenced by version or hash only. | orienting |
| I8 | Updates run **forward only**, with no feedback (B3). | protective |

## B2. Seed card (handover pipeline → art)

```yaml
seed_id: SEED-<ref>-<nn>
seed_version: 1
supersedes: null            # previous version
source_outdated: false
source_missing: false
pipeline_ref: [{repo: <name>, id: <id>, version: <v>, commit: <sha>, hash: <hash>}]   # required unless origin=personal
pipeline_state: active | falsified | stop | inadmissible | open | unresolved_conflict | suspended
epistemic_marker: S | H | M | A
tension_type: <one of the 12 types in A3>
irreversible: true | false  # e.g. falsified: true (continuation only under a new identifier)
successor_ref: "<optional: identifier of a successor hypothesis>"
problem_binding: "<2–3 sentences: which gap / which inadmissible transfer>"
level_7: [1..7]             # 1 physics, 2 logic/language, 3 systems, 4 validation, 5 coordination, 6 interpretation, 7 application
gap_type: world_mind | mind_mind
invariants_touched: [1..8]  # parameters of the profile (see art_frame.md B2)
held_assumption: "<optional>"
forbidden_readings: ["<e.g. hypothesis_as_evidence>", "<unmarked_redemption>"]
blind_spot_declared: "<what the seed is blind to>"
consent_risk: none | <description>
```

## B3. Updates (forward only)

The interface is versioned and may change. Updating always starts **at the pipeline**; `life` follows.

| Case | Guidance |
|---|---|
| A pipeline artefact changes or gets a new status | The old seed stays unchanged and points to its fixed version. The new state is a **new seed version** (`supersedes`). |
| A seed is outdated | Projects using it carry `source_outdated: true`. The human decides: keep (consciously on the old state), follow (a revision, one level only), or declare the seed an omission. |
| Artefact becomes `falsified` | A new seed with `irreversible: true`. The old seed stays as historical reference. Existing projects are not rewritten automatically. |
| Artefact deleted or inaccessible | The seed stays with its hash, marked `source_missing: true`. |
| The format of this interface changes | New document version (SemVer; breaking = MAJOR). Old seeds are not silently rewritten; migration is a marked step in the changelog. |
| An observation from `life` wants to change the pipeline | Not possible (I2). Only the human path through the normal entrance (A4). |

**AI task "check currency":** compare version and hash of each seed with the current state of the artefacts (read-only) and report differences as a list. Change nothing automatically and write nothing into the pipeline.

## B4. Using this interface

An AI that works with seeds should:
1. take only what a seed card allows (B2),
2. keep marker and status of the source,
3. ask when problem binding or version is missing,
4. mark every hypothesis it relies on as "provisional (H-n)" and name the file in `workbench/hypotheses.md`.

---

# Changelog

| Version | Change |
|---|---|
| v0.1–v0.6 | Developed as one German file |
| v0.7 | Split: this file holds only the border to the pipeline; the frame moved to `art_frame.md` |
| v0.8 | English; rules became concepts (I1–I8, orienting or protective); hypotheses and the first check moved to `workbench/` |

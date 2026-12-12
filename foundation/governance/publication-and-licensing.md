# Publication and Licensing

**Status:** Draft v0.1, to be confirmed by the author. Not legal advice.
**Place:** `foundation/governance/`

Two wishes pull in different directions here, and both are kept:

- Artists should be invited to take part: to use the architecture, to build their own projections, to relate to it.
- The author does not release everything: private life, unfinished works, and material about real people stay under the author's control.

The way between them is simple: **public means licensed, and what is not meant to be licensed is not in this repository.** Nothing sits in public "for viewing only".

---

## 1. Layers and decisions

| Layer | Public? | Licence | Why |
|---|---|---|---|
| `foundation/` (core, invariants, models, governance, meta, `research_interface.md`, `art_frame.md`) | yes | CC BY-SA 4.0 | This is the commons for artists. Open use, shared alike. |
| `projects/<name>/` project sheet: core, matrix, trace, omissions, reduction sentence | yes, once the author releases it | CC BY-SA 4.0 | Shows how a projection is built. Lets others learn from it and relate to it. |
| `projects/<name>/` finished works (text, libretto, score, film, installation documentation) | only after a deliberate release | chosen **per work** and recorded in the work's own `LICENSE` | Default proposal: CC BY-NC-SA 4.0. Full CC BY-SA or all rights reserved are valid alternatives. |
| Unfinished work, drafts, manuscripts | **no** | – | Stays local or in a private repository until released. |
| `workbench/` (hypotheses, plans, templates, reception design) | yes, except `private/` | CC BY-SA 4.0; code in `workbench/scripts/` AGPL-3.0 | Method is meant to be seen and criticised. Software follows the ecosystem's software tier. |
| `workbench/private/` | **never** | – | Personal occasions, reception data, anything about real persons. Listed in `.gitignore`. |
| `foundation/origin-books/` | manifests only | follows the canonical source in `research-program/books/` | The books themselves are all rights reserved and are not copied here. |
| Seeds | yes | CC BY-SA 4.0 | A seed contains only references (id, version, hash) and the author's own wording. No copying of pipeline text beyond short quotation. |
| Third-party material | – | original terms | No further rights granted. |

This matches the ecosystem tiers named in `NOTICE` (software AGPL-3.0; epistemic text CC BY-SA 4.0; books all rights reserved; legacy all rights reserved).

## 2. Invitation to artists

Others may work with `life` in two ways:

1. **Alongside:** In their own repository they build a project and declare relation to the core (reduction sentence, omissions, trace). They keep their own licence. They need not ask.
2. **Within:** They propose a project for `projects/`. Entry is the author's decision. An accepted project carries its own `LICENSE` and a named author.

Contributions to `foundation/` come in under CC BY-SA 4.0, the licence of the receiving area. No separate contributor agreement is required. The author decides what is merged (charter, section 8).

A short `CONTRIBUTING.md` should state this in plain words. It is not yet written.

## 3. Release stages for a project

| Stage | Where it lives | Content |
|---|---|---|
| 0 Private | `workbench/private/` or a private repository | Occasion, notes, drafts |
| 1 Sheet | `projects/<name>/` | Core, matrix, trace, omissions, reduction sentence; no real persons |
| 2 Work | `projects/<name>/media/` | A finished work under its own licence |

A project may stay at stage 1 forever. Moving up a stage is a decision, recorded in the project's `ops/` log with date and licence.

## 4. Protective limits

- **Real persons.** Anything that identifies a real person (family members, colleagues, patients) is not published without consent (G13). Where consent is missing, the person is changed so that they are no longer identifiable, or the material stays private.
- **The author's own life.** The author decides what of their own life becomes public (G14). Once public, it cannot be called back.
- **AI contribution.** AI-assisted parts are marked as such in the project sheet (`ai_contribution`). The licence applies to what the author is entitled to license; the legal status of AI output is unsettled.
- **Pipeline.** Pipeline artefacts are referenced, not copied. Nothing flows back (G1).

## 5. Points found in the current repository

These need the author's decision. Nothing has been changed.

1. **Two folders were merged** into `projects/being` (backup in `/tmp/opencode/BEING_backup`). `NOTICE` and the README now point to `projects/being/LICENSE`. Check git history for the old `BEING` path.
2. **Real persons in `projects/being/characters/`.** Files such as `father.md`, `ekkehard.md`, `child_or_next_generation.md` suggest real family members. Check against section 4 before anything is released. They are currently untracked in git.
3. **Root `LICENSE` (CC BY-SA 4.0) covers everything in the repository.** Anything the author does not want to license must not be committed here (see section 1).
4. **`NOTICE` names only BEING.** It should be extended to name the layers in section 1. A draft sentence is added to `NOTICE`.
5. **`projects/mysticism`, `religions`, `spirituality`** contain only a README. Decide whether they belong in the public layout at all.
6. **Git history.** Anything once committed stays in history. Before the first release of stage 1 or 2, check history for private material.

## 6. Changelog

| Version | Change |
|---|---|
| v0.1 | First framework: layers, licences, stages, invitation, open points |

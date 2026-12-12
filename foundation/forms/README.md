# Forms

**Status:** Draft v0.1. Place: `foundation/forms/`. Rank: working order, below the [charter](../governance/charter.md).

This folder holds one short specification for each art form. A form is a **module**. A project takes one or several modules and combines them, like building blocks.

Each spec says what the form can do on its own terms, how the project matrix turns into it, and what it needs to declare. Specs describe tendencies. They are not recipes.

## Modules

| Form | Kind |
|---|---|
| [`novel/`](novel/README.md) | single |
| [`libretto/`](libretto/README.md) | single, part of opera |
| [`music/`](music/README.md) | single, part of opera |
| [`performance/`](performance/README.md) | single, part of opera |
| [`opera/`](opera/README.md) | composite: libretto + music + performance |
| [`film/`](film/README.md) | single |
| [`essay/`](essay/README.md) | single, may stand beside any form |
| [`installation/`](installation/README.md) | single, can hold other forms |
| [`visual-art/`](visual-art/README.md) | single, can be held by an installation |

New forms are added as `forms/<slug>/README.md`, following [`_template/form-spec.md`](_template/form-spec.md).

## Concepts

- **Each form follows its own logic** and does not give it up to imitate another (see `projects/projection_map.md`).
- **Forms are modules.** A project names the forms it uses and how they join (see [`composition.md`](composition.md)).
- **Modules do not derive from each other.** They derive from the same project matrix. A libretto is not taken from a novel, and music is not set to a novel.
- **Shared things are coordinates, not content:** anchor points, voices, motifs, tension types, timeline position.
- **A new form may be added at any time** without changing the others.
- The specs are provisional (H-8, H-13). Practitioners of each form should test them.

## Relation to other files

- `art_frame.md` B6 (working path, step P5 "derive one form").
- `workbench/media-parameters.md` (short table, now superseded by the specs here).
- `projects/<project>/media/<form>/` (where a project's realisation of a form lives).

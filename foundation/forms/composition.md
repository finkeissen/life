# Composition of forms

**Status:** Draft v0.1, provisional (H-13).

Many projects use several forms: a novel with an opera, a film with an installation, an essay beside a cycle. This file says how forms join without becoming adaptations of one another.

## The idea

Every project has **one matrix** (see `art_frame.md` B6, step P4). Each form is derived from that matrix **on its own**. Where forms are joined, the join is made **in the matrix**, not between the finished works.

```
              project matrix
        (anchors × voices × channels)
        /      |        |       \
    novel  libretto   music   performance      each derived on its own
              \         |        /
                  opera (composite)
```

## Three kinds of join

| Kind | Meaning | Example |
|---|---|---|
| **Siblings** | Forms share the matrix but stay separate works. | novel + film |
| **Composite** | A form that is made of modules and cannot exist without them as parts. | opera = libretto + music + performance |
| **Container** | A form that holds other forms as parts of its space. | installation holding film, music, essay |

## Channels in the matrix

When forms are joined, each cell of the matrix may carry one note per **channel** (text, sound, image, body, space). Joined forms read their own channel. This is how an opera gets a contradiction between channels without one channel being derived from another.

```
| Anchor \ Voice | Voice 1                                  |
|---|---|
| A3 | situation · tension_type · verb
|    | text: ...  sound: ...  body: ...  space: ... |
```

## Shared coordinates

Forms in one project share only:

- anchor points A1–A7 and their order
- voices (the matrix columns)
- motifs (with the same name in each form)
- tension types per cell
- position on the project timeline

Everything else belongs to the form.

## What a project declares

In the project sheet:

```yaml
forms: [novel, libretto, music, performance]
composition:
  - {kind: composite, name: opera, parts: [libretto, music, performance]}
  - {kind: sibling, with: [novel]}
channels: [text, sound, body]
lead_channel_by_anchor: {A1: text, A3: sound, A5: body}
```

## Trace across forms

Each element in `trace.yaml` carries `medium` (form) and its own ID. Elements in different forms may point to the **same matrix cell**. That shows kinship between works without implying derivation.

## Declarations that matter when forms are joined

- Which form leads at which anchor point, and why.
- What the join leaves out (for example: no staging in the novel, no inner monologue in the film). Goes into `omissions.md`.
- If one form was made earlier than another, the later one still derives from the matrix, and the order is stated.

## Open

- How timelines of several operas in a cycle share one scale (H-13).
- Whether a fixed channel set is enough, or channels should be defined per project.

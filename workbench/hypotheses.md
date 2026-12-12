# Hypotheses

**Status:** workbench, non-binding. Each hypothesis has a statement, a test and a failure condition.
An AI that applies one writes "provisional (H-n)" and reports deviations.
Hypotheses are tested in the reference run (`reference-run/PLAN.md`). Each becomes **confirmed**, **changed** or **dropped**. Confirmed ones may be taken into `foundation/` as concepts.

| ID | Statement (provisional) | Test | Fails if |
|---|---|---|---|
| H-1 | The 12 tension types (interface A3) cover the "breaks" of the pipeline. | Map real stop, gap, status and hypothesis states of repositories 1–5 to the types. | More than about 20 % of real states fit no type, or several types cannot be told apart. **Status: changed, partly confirmed** (`h1-check.md`). |
| H-2 | `trace_coverage` describes how "inevitable" a work is. | Compare a project with high and one with low coverage; ask readers which work feels "of one piece". | Coverage and reading impression are unrelated. |
| H-3 | The 10-line occasion is enough for a usable project sheet. | Compare ten runs with short and longer input: how often are required fields filled or asked for? | Shorter input does not lead to more questions but to emptier fields. |
| H-4 | About 6 000 words of context are enough. | Run the same project with 3 000, 6 000 and 10 000 words. | Shorter context yields the required statements equally well (then shorten), or longer yields clearly fewer departures (then extend). |
| H-5 | The scene / voice matrix (P4) is enough as the common middle for all media. | Derive two media from one matrix; check whether decisions had to be made outside it. | More than about a third of the elements rest on decisions not in the matrix. |
| H-6 | `completes_blindness` (Y of A = X of B) yields useful proposals for the next project. | After three projects, generate proposals; check whether you really want to follow one. | Proposals are arbitrary or repeat the known. |
| H-7 | One declared stress point per project (where the architecture does not carry) improves honesty. | Compare projects with and without; do omissions become more concrete? | The stress point is filled in only formulaically. |
| H-8 | The media parameters (`media-parameters.md`) are usable presets. | In each target medium, ask a practitioner whether the break fits their craft. | Practitioners disagree in more than half of the rows. |
| H-9 | The seven steps P0–P6 are the right grain. | At each step note: too big, too small, superfluous? | Two steps are regularly done together, or one regularly skipped. |
| H-10 | Negative pipeline events (stop, falsified, gap) make better art material than confirmed results. | Two seeds, one "negative", one "confirmed"; compare project approaches. | Confirmed seeds yield as many carrying elements. |
| H-11 | Findings (frame B8) can be kept as Markdown in the project without a schema. | After three projects: are they findable and comparable? | Findings get lost or cannot be compared across projects. |
| H-13 | Forms can be treated as modules that all derive from one matrix with a channel layer, and joined there. | Build one project with two joined forms (for example libretto + music); check what had to be decided outside the matrix. | Joins regularly need decisions taken between finished works, or the channel layer is ignored. |
| H-14 | Derivation tables (`derivation/`) narrow the choices from seed to project sheet without making the work mechanical. | Run P1–P3 for the same seed with and without the tables; compare number of decisions left open and the reader's sense of an "own" work. | Both runs give the same result (tables add nothing), or tables make works look alike. |
| H-15 | A type `awaiting` (prepared, not yet answered) is needed besides `suspended`. | Check the next ten real pipeline items: how many fit only `suspended` badly. | Fewer than two of ten. |
| H-16 | A seed may rest on a candidate (marker M) when no artefact exists, if marked. | Compare a project with candidate seeds and one with bound seeds. | The candidate seed lets claims pass that no artefact supports. |
| H-17 | A tension type for "return" (unresolved comes back altered) is needed. | Look at the next two personal projects. | Existing types describe the return without strain. |
| H-18 | Where a connecting line may run backward, `trace.yaml` needs two orders (order of reading, order of causing) to stay honest. | Build a small matrix with one backward link; try to trace it with one order. | The single order loses no information. |
| H-19 | Two seeds are too few for a full work; three to four carry a cycle. | After a real matrix: how many cells stay free? | Two seeds suffice without free cells above one third. |
| H-20 | The same movement of knowing can be carried by different canvases (person, epoch, pipeline) and stay recognisable; resonance between canvases carries the connecting line. | Paint one movement on two canvases; ask readers whether they see the same movement. | Readers see only the canvas, or the movement is lost on a second canvas. |
| H-21 | If every cell carries a `because`, the work feels more "of one piece" than a work with free choices, without feeling like a diagram. | Compare a matrix with and without `because`; ask readers about unity and about stiffness. | No difference in unity, or readers call the necessity version stiff. |
| H-12 | A blind test (two AI runs from the same core, spread of results) adds to `trace_coverage`. | Two runs, compare elements. | The spread says nothing that coverage does not already say. |

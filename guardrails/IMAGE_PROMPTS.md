# AI image recipe: Taming the Stochastic Parrot

Generate the cover and editorial panels with an image model (`GenerateImage`). Use a 16:9 canvas (`1280x720`), a soft cool-gray background (`#F3F4F8`), deep ink navy (`#0D2446`) primary shapes, and a single deep teal (`#0D7A85`) accent (with restrained coral-red reserved only for explicit contradiction or hazard icons). Align labels and illustrations to a strict grid, leave generous whitespace around focal points, and keep text minimal with zero typos. No logos, watermarks, or photorealistic detail.

## Cover

Save as `article/00-cover-guardrails-evals.jpg`. Use `article/05-false-comfort-aligned.jpg` as a palette and typography reference.

```text
Flat Stripe Docs and Linear blog editorial illustration on a solid soft cool-gray
background (#F3F4F8), generous whitespace, no borders, no logos, no watermarks.
On the left half, set this exact deep ink navy (#0D2446) headline in bold sturdy
geometric sans-serif across two left-aligned lines:
Taming the
Stochastic Parrot
Under the headline, set this exact smaller subtitle across two left-aligned lines:
Why You Need Threat Models,
Evals, and Guardrails
On the right half, vertically centered with the headline, place two clean
minimalist flat vector icons side by side with generous breathing room: on the
left a sturdy deep ink navy closed padlock with a crisp silver-gray shackle, in
the center a clean deep ink navy not-equal symbol (≠), and on the right a clean
flat deep teal (#0D7A85) round smoke detector with three neat minimalist curved
alert waves radiating above it. Keep every element sharp, grid-aligned,
uncluttered, and well clear of the canvas edges. No other text anywhere.
```

The cover shows that exact title and subtitle. The article header repeats them.

## Panels in publication order

Give each frame one job. Captions are in [`ARTICLE.md`](ARTICLE.md). Comparisons illustrate design trade-offs rather than reconstructing internal company systems.

| File in `article/` | Scene |
|---|---|
| `01-hero-aligned.jpg` | Two cards: `GUARDRAILS ONLY` (locked door with curling smoke, no alarm) vs `EVALS ONLY` (open doorway with paper airplane flying out beside a neat report card). |
| `02-two-paths-aligned.jpg` | Two aligned rows: `LIVE PATH` (`Input rail → Model → Output rail → Response`) above `ASYNC EVAL` (`from logs → Sampled traces → Eval rubric → Scorecard → Human decision`). |
| `03-tahoe-aligned.jpg` | `Output Policy Checks`: non-overlapping comparison of unchecked `$1 deal` / `legally binding` vs struck-through `$1 deal` / `Blocked: price claim` / `No invented prices`. |
| `05-false-comfort-aligned.jpg` | `False Comfort`: two illustrative dashboard tiles (`99.9% Rails passed` beside `61% Quality score`, `Not the same thing`). |
| `04-policy-aligned.jpg` | Air Canada's invented `Apply within 90 days` policy beside the `Real policy` frozen checklist (`No retroactive refund`, `Eval failed`). |
| `07-lethal-trifecta-aligned.jpg` | `THE LETHAL TRIFECTA`: symmetrical 3-circle Venn diagram (`Private data`, `Untrusted content`, `External send`) intersecting at a warning triangle, with `Remove one capability to collapse the attack path`. |
| `08-threat-loop-aligned.jpg` | `AI THREAT-MODEL LOOP`: five cards (`Threat model → Guardrails → Adversarial evals → Red team → Production traces`) in a continuous feedback loop. |
| `06-both-aligned.jpg` | Three connected cards (`Threat model` + `Guardrails` + `Continuous evals`) summarizing how permissions, live enforcement, and continuous measurement fit together. |

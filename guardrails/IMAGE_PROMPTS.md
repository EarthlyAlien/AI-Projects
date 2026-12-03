# AI image recipe: Who Let the Chatbot Price the Car?

Generate the cover and editorial panels with an image model. Use a 16:9 canvas, a cool gray background, ink navy shapes and a teal accent. Align labels and illustrations to a common grid, group each label with its object, and leave clear space around the focal point. No logos, watermarks or photorealistic detail.

## Cover

Save as `article/00-cover-guardrails-evals.jpg`. Use `article/03-tahoe-aligned.jpg` as a palette and silhouette reference, not as a layout template.

```text
Flat editorial illustration. On the left half, set this exact navy headline on
three left-aligned lines in large, sturdy sans serif:
Who Let the
Chatbot Price
the Car?
On the right, a single navy SUV in profile under a teal speech bubble reading
$1 in white. Balance the headline and car with comfortable breathing space.
Keep the subject and type clear of the edges. No other words or graphics.
```

The bubble is the bot’s offer, not a price sticker or a completed sale. The subtitle lives in the article, not on the cover.

## Panels in publication order

Give each frame one job. Captions are in [`ARTICLE.md`](ARTICLE.md). The comparisons illustrate possible designs; they don’t reconstruct companies’ internal systems.

| File in `article/` | Scene |
|---|---|
| `01-hero-aligned.jpg` | Closed door without an alarm; open door beside a dashboard. |
| `03-tahoe-aligned.jpg` | Same dollar offer side by side, with a price check on the right. |
| `05-false-comfort-aligned.jpg` | Two illustrative metrics, “99.9% rails passed” and “61% quality score.” Not measured results. |
| `04-policy-aligned.jpg` | The 90-day advice beside a checklist flagging the contradiction with the bereavement policy. |
| `02-two-paths-aligned.jpg` | One example of an input/output guardrail on a request and a separate async eval on sampled conversations. |
| `07-lethal-trifecta-aligned.jpg` | Three capabilities: private data, untrusted content, external send. |
| `08-threat-loop-aligned.jpg` | Threat model, controls, adversarial evals, red team, and production traces in a feedback loop. |
| `06-both-aligned.jpg` | One door with a lock, an alarm, and a checklist. |

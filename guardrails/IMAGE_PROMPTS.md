# AI image recipe (no Pillow)

Beautiful editorial AI frames + layout discipline.

## Principles (must show in every prompt)

1. **One job** — one claim per frame (Patrick Wings / Semrush)  
2. **Grid** — imaginary 12-column; left margin clear; elements on shared vertical edges (OpenNews alignment)  
3. **Proximity** — icon + label stacked as one unit; no floating orphans  
4. **Macro whitespace** — calm empty band for the title (top or left third)  
5. **Micro spacing** — even gaps between stacked items  
6. **Limited palette** — soft cool gray, deep navy, one teal accent  
7. **No fake dashboards / no logos / no photoreal clutter**  
8. **Captions live in ARTICLE.md** — keep on-image words to ≤6 short labels if any  

## Master prefix (paste first)

```
Polished flat editorial illustration for a B2B tech blog, Stripe Docs / Linear blog quality,
hard-edged vector shapes, soft cool-gray background, deep navy and teal accent only,
strict 12-column grid alignment, all shapes flush-left on the same vertical edge,
even vertical spacing, generous empty top band for a headline, no scattered objects,
no photoreal people, no glow, no gradients, no watermarks, no logos, 16:9
```

Then one concrete scene sentence.

Rebuild artifacts with new filenames (`*-aligned.jpg`) so caches do not show stale frames.

## This series

Scenes for `guardrails/article/`:

1. Cover — three panels: Guardrail only / Eval only / And
2. Hero — locked door with no alarm vs open door with a dashboard
3. Two paths — input/model/output rails vs async eval sampler
4. Tahoe — `$1 deal` vs blocked price claim
5. Policy — invented 90-day refund vs frozen checklist / eval failed
6. False comfort — 99.9% rails passed vs 61% quality
7. Both — locked door + smoke detector + checklist
8. Lethal trifecta — three circles: private data / untrusted content / external send, remove one leg
9. Threat loop — threat model → guardrails → adversarial evals → red team → production traces

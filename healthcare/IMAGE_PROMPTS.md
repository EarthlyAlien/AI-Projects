# Image prompts: The Irony of Clinical Automation

Tool: `GenerateImage`, aspect ratio 16:9. Shipped files are in `healthcare/article/`.

## Style system

Reusable prefix. Paste it before every scene description.

```text
Editorial illustration for a thoughtful science and technology publication (think Asimov Press, Works in Progress, Stratechery, New Yorker diagrams). Flat vector with a light ink-and-wash feel: crisp hand-drawn-quality linework, slightly soft watercolor-like fills, subtle paper grain. Warm off-white paper background (#F4EFE6), generous whitespace, nothing touching the canvas edges, strict grid alignment, 16:9 landscape. Palette is exactly three inks on paper: deep ink navy (#0D2446) for structure and text, deep teal (#0D7A85) for the AI or machine-made elements, and a restrained coral red (#D9534F) used only for the one thing that is hazardous or wrong. Neutral warm gray is allowed only for faint secondary shapes. Each image tells one idea with one focal point. Text rules: at most the exact words I specify, set in bold sturdy geometric sans-serif, spelled exactly, left-aligned, large, no other text, no numbers beyond those specified. Negative: no glowing blue brains, no robots, no circuit boards, no stock photos of stethoscopes, no photorealism, no gradients with glow, no 3D renders, no logos, no watermarks, no borders or frames, no people's faces.
```

Warm paper, not the cool gray of the guardrails panels, so this essay reads as its own piece. Same grid and whitespace. Navy is the human and structural layer. Teal is anything machine-made. Coral marks the one thing to worry about.

Image models miscount grids. Ask for a ratio and a shape, and say in the caption that the cards are illustrative.

## 00 Cover: `00-cover-clinical-irony.jpg`

A thin folder of hard cases in front of a tall stack of machine-written pages.

```text
SCENE: A quiet end-of-shift clinician's desk seen from slightly above in simple flat shapes. In front, one thin navy folder with a single coral paper clip, representing a few hard cases. Behind it, a tall leaning stack of identical teal-tinted paper summaries that keeps going up toward the top edge, representing AI-written pages. A small desk lamp and a coffee cup in navy line art for warmth. Large empty paper space on the left half. On the left, set this exact headline in deep navy bold geometric sans-serif across three left-aligned lines: The Irony / of Clinical / Automation . No other text.
```

## 01 Companion plates: `01-puts-back-aligned.jpg`

Joseph's missing slide: work taken off versus work put back.

```text
SCENE: Two simple round plates side by side on warm paper, separated by a slim teal arrow pointing left to right. LEFT plate: nearly empty, drawn in teal outline, with three faint ghost icons fading off the plate (a normal film card, a typing keyboard mark, a routine checklist), labeled above in navy bold sans-serif with this exact text: taken off . RIGHT plate: overloaded, drawn in navy outline, holding a thin coral-clipped hard-case folder, a tall teal draft document with a review checkmark, and a cluster of small alert badges, labeled above in navy bold sans-serif with this exact text: put back . Generous whitespace, balanced composition, no other text.
```

## 02 Base-rate shift: `02-the-pile-aligned.jpg`

The 1,000-to-400 example. Same real findings, a larger share, leftover normals drawn as borderline.

```text
SCENE: Two panels side by side separated by a slim teal arrow pointing from left to right. LEFT panel: a grid of small identical card icons in thin navy outline on paper, with a small number of them filled coral red, the rest empty paper white. Above this grid, set this exact label in navy bold sans-serif: 1,000 studies . RIGHT panel: a smaller grid of the same card icons, with the same number of coral cards as the left (clearly the same count, now a much larger share of the grid), and the remaining cards drawn with a dashed teal outline and a faint teal wash to show they are borderline cases. Above this grid, set this exact label in navy bold sans-serif: 400 studies . No other text. Balanced composition, generous whitespace.
```

The caption in the article says the cards are illustrative and not to scale. Do not add a generated caption that claims a card equals a fixed number of studies.

## 03 Synthetic chart loop: `03-chart-layers-aligned.jpg`

Each layer is a machine summary of the one above. The hedge "possible" rides through every layer. The last layer feeds the next model's training data.

```text
SCENE: A vertical stack of four paper note cards, each slightly smaller and offset to the right of the one above, like layers, drawn in navy line on paper, flowing top to bottom with thin navy arrows between them. The top card is a navy-outlined plain note. Each of the three lower cards is tinted teal to show it is a machine-made summary of the card above it. A small coral red tag shaped like a speech bubble reading exactly the word possible is attached to the second card, and the same small coral tag reappears on the third and fourth cards, getting no more certain, simply carried down every layer. On the far right, a thin teal curved arrow loops from the bottom card back up to a small icon of a stack of documents labeled with this exact text: next model's training data . Only these exact words appear in the image: possible, and next model's training data. No other text.
```

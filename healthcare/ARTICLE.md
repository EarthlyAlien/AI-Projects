# The Easy Cases Were the Break

*AI is taking the simple work off clinicians' plates and writing more of the chart they decide from. Both changes land in the same shift.*

![Cover](article/00-cover-easy-cases.jpg)

A hospitalist opens a patient she has not met, at two in the afternoon. She is not a specific person. The day is a common one. An ambient scribe drafted the morning notes while she was in the room. Overnight, a summary tool turned a four-day admission into one paragraph. Fewer notes are waiting to be written. The patients still on the list do not match a common pattern, and the chart she uses to catch up is writing she did not do.

The other essays were about checking a model's answers. On a ward, a tool can also take the routine work, and the chart for what remains is increasingly written by software.

---

## What the tool hands back

[Craig Joseph, MD](https://craigjosephmd.com/writing/what-your-ai-handed-back), wrote this in September:

> Every clinical AI deployment I have reviewed came with a slide about what the tool takes off the clinician's plate. I have never seen the companion slide: what it puts back on.

In the cases he describes, the clinician still decides. A scribe turns the note into a review of someone else's draft. In one of his examples, a predictive alert fires about forty times, and the task becomes choosing which alert deserves a response. Imaging AI puts a completed read on the screen, with a confidence score, and the radiologist rules on that read.

The case that reaches her has already been sorted. The model took the common ones, so what remains is rarer, and it was kept because it looked ambiguous. She also misses the run of ordinary cases she would have worked before she reached the hard one.

In 2023, Thomas Dratsch and colleagues asked 27 radiologists to assign BI-RADS categories on 50 mammograms, with a suggestion from a system presented as AI. On 12 of the mammograms that suggestion was wrong on purpose. Readers with an average of about 11 years of mammography experience were correct 82.3% of the time when the suggestion was right, and 45.5% of the time when it was wrong. There was no arm in which the same people read without a suggestion, so the study cannot say the display helped or hurt overall. It can say that those years of reading did not stop a wrong suggestion from pulling the category with it. The paper is [Dratsch et al., Radiology](https://pubs.rsna.org/doi/10.1148/radiol.222176).

Rule-out tools clear low-risk studies so a radiologist never reads them. [Grayson Baird, Michael Bernstein, Maggie Chung, and Elizabeth Krupinski](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6926646) list what that does to the person left with the rest. Disease is more common in the retained pile, which can push false positives up. Knowing the model held a case back can anchor the reader on that fact. If the "retained" label can show up in a lawsuit, the cautious habit is to over-read. Taking the easier studies off the list can also make the remaining work more tiring.

---

## A little arithmetic

The counts in this section are made up. They show the shape. They are not a hospital's numbers.

Say a day has 1,000 chest X-rays and 100 of them show something real. A rule-out tool clears 600 normals it is sure about. The radiologist reads 400. A workload report can say studies fell by 60%.

All 100 abnormal studies are still in those 400, so disease went from 1 in 10 images to 1 in 4. The 300 normals left are the ones the tool would not clear, the normals that look most like disease. If her specificity on those 300 slips from 90% to 75%, false positives in that group go from about 30 to about 75. The 30 is 10% of those 300 films, not the false-positive count for the whole old day.

![The retained pile](article/01-the-pile-aligned.jpg)

*Made-up numbers. The squares are a sketch, not one square per study. The pile on the right is smaller. The abnormal studies stay. The dashed cards are the borderline normals the tool did not clear.*

Those ordinary cases were also the pause in a clinic day: a normal knee film, a routine refill, a well-child visit between the hard ones. Without that pause, the shift stays difficult from the first patient to the last. In a queue, the number of items can fall while the work inside each item rises, which leaves less spare time when the afternoon goes badly.

Saved minutes do not reliably come back as that spare time. In a [JAMA study of 8,581 clinicians](https://jamanetwork.com/journals/jama/fullarticle/2847319), adopting an AI scribe was associated with 16 fewer minutes of documentation time and 13.4 fewer minutes of total EHR time per 8 scheduled patient hours, plus about half an extra visit per week. After-hours EHR time did not change significantly.

At Columbia, researchers looked at [nearly a million patient portal replies from 1,542 clinicians](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2856029) after an AI draft tool arrived. When a clinician used the draft, turnaround fell by about 29.5%. Overall turnaround after adoption rose 8.6%. [A. Jay Holmgren](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2856034), commenting on that study, notes the drafts were used on only about 5% of messages. He compares it to factories that swapped steam engines for electric dynamos and saw little gain for decades, until the work itself was redesigned around the new machine.

---

## The chart they decide from

Go back to the patient she met through the overnight summary.

Scribes draft notes. Tools summarize admissions. Other tools read those summaries when they draft discharge paperwork, and a later visit may summarize that paperwork again. In 2024, Liam McCoy, Arjun Manrai, and Adam Rodman warned in the [New England Journal of Medicine](https://www.nejm.org/doi/10.1056/NEJMp2405999) that inserting LLM-generated text directly into the record "risks diminishing the quality, efficiency, and humanity of health care."

A paper at the ML4H workshop tested what happens when [one model reads a chart that another model helped write](https://arxiv.org/html/2611.10601). The authors took 300 admissions from MIMIC-III, a public ICU dataset from before LLM documentation, and planted two kinds of text. One was bloat, meaning AI summaries piling up in the record. The other was a diagnostic overcall, an unconfirmed differential written into a note. Seven reader models from four families then wrote the hospital course.

AI-written summaries made that hospital course modestly but consistently worse than copy-forward or templated text of the same length. The planted overcalls showed up again in the downstream summaries, at rates that varied by model. Standard quality metrics did not catch them. In a small check of genuine overcalls, 7 of 14 carried forward, and reviewers rated 5 of those 7 likely to prompt an unnecessary workup or a change in management.

At most 0.6% of pairs became a confirmed diagnosis. The hedge traveled as "possible." A later summary can keep saying "possible X" until it reads like something a clinician once took seriously.

The authors state the limits in the paper. The added text was synthetic, the records predate AI documentation, and the overcall targets were built from ICD codes. This is a controlled demonstration. It does not measure charts in hospitals now.

![A possible diagnosis riding through summaries](article/02-chart-layers-aligned.jpg)

*The top note is the source. Each teal card is a machine summary of the card above it, and the word "possible" is carried down rather than resolved. The last layer can become training data for the next model.*

Those records also become training data. A viewpoint in [JMIR Medical Informatics](https://medinform.jmir.org/2026/1/e94813) borrows the computer-science term model collapse and calls the clinical version "Clinical Model Autophagy": diagnostic integrity gets worse when clinical models learn from AI-generated data. ["Tracing the Pen," in npj Digital Medicine](https://www.nature.com/articles/s41746-026-02508-6), argues that the record needs a trace for AI-generated content, because human text and machine text are already mixing in the EHR.

The signature on the note is still the clinician's. In an August report, [WTW's risk team](https://www.wtwco.com/en-us/insights/2026/08/behind-the-notes-decoding-liability-in-ai-generated-documentation) wrote that under current legal expectations she remains fully responsible for the content, no matter how it was generated. Their finding is that AI scribes move documentation risk into new forms, and the person who signs still owns the note.

---

## What to count

Put the leftover cases next to the cleared ones. Count studies auto-cleared, or drafts generated, and beside that the mix of what remained: how common disease is in the retained pile, how often the human disagrees with the model, and how the hard cases sit across a shift. Score the reader on the studies she actually sees. A score on all 1,000 says little about the 400.

If a model wrote a sentence, the record should say so, and that mark has to survive copy-forward and the next summary. A "possible" diagnosis needs its own field, with a status, an author, and a date, so a later summary has to show it as still open. Before the next model trains on the chart, label or hold out the AI-authored text, the same way you hold contaminated rows out of a test set.

I do not know how large either change is in a real hospital. The scribe and inbox studies measure time, not how hard the remaining work is. The chart paper is a lab experiment. Both changes are already in use. I have not seen the leftover cases and the machine-written lines counted on the same shift.

---

## Image files

| File | Story beat |
|------|------------|
| `article/00-cover-easy-cases.jpg` | A thin folder in front of a tall stack of machine-written pages |
| `article/01-the-pile-aligned.jpg` | A smaller pile: the abnormal studies stay, and the leftover normals are the borderline ones |
| `article/02-chart-layers-aligned.jpg` | "Possible" carried through summaries into the next model's training data |

Image recipe: [`IMAGE_PROMPTS.md`](IMAGE_PROMPTS.md).

For Substack copy-paste, use [`SUBSTACK.md`](SUBSTACK.md).

Sources: Craig Joseph; Dratsch et al., Radiology, 2023; Baird, Bernstein, Chung, and Krupinski; the JAMA scribe study; the Columbia portal-reply study and Holmgren's commentary; McCoy, Manrai, and Rodman in NEJM; the ML4H chart-layer paper; the JMIR viewpoint on clinical model autophagy; "Tracing the Pen" in npj Digital Medicine; and the WTW documentation-liability note. The chest X-ray counts are made up. The squares in the pile figure are not one study each.

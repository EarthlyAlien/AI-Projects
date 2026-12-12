# The Easy Cases Were the Rest

*AI is taking the simple work off clinicians' plates and writing more of the chart they decide from. Both changes land in the same shift.*

![Cover](article/00-cover-easy-cases.jpg)

A hospitalist picks up a new patient at two in the afternoon. She is a composite, not a named person, but the day is a familiar one. An ambient scribe already drafted the morning notes. Overnight, a summary tool condensed a four-day admission into one paragraph. The inbox looks lighter. The patients still waiting are the ones who do not fit a pattern, and she meets each of them through writing she did not do.

The earlier posts in this series were about catching a model when it says something wrong. This one is about two changes that are already in hospitals at the same time. One tool takes the routine work and hands the hard work back. Another writes more of the record those hard decisions sit on. Either change can be judged on its own. In the same shift, the hardest call of the day happens with less time between cases, on a chart that is longer and less clear about who said what.

---

## What the tool hands back

[Craig Joseph, MD](https://craigjosephmd.com/writing/what-your-ai-handed-back), published a short essay in September that opens with the slide he keeps not seeing:

> Every clinical AI deployment I have reviewed came with a slide about what the tool takes off the clinician's plate. I have never seen the companion slide: what it puts back on.

In the cases he describes, the decision moved. It did not go away. The scribe turns writing a note into reviewing someone else's draft of it. A predictive alert turns "should I treat this patient?" into "which of these forty alerts deserves a response?" Imaging AI moves the radiologist from producing a read to ruling on a read that is already on the screen, with a confidence score attached.

The case that reaches the human is harder for reasons that add up. The model took the common ones, so what remains is rarer. The case was kept because it was ambiguous. And it arrives without the reasoning the clinician would have built by working the problem from the start.

Joseph cites a 2023 radiology experiment. I am using his summary of it, not the original paper. Radiologists assigned mammogram categories with help from a system presented as AI, and some of its suggestions were planted errors. When the suggestion was wrong, the most experienced readers fell from 82.3% correct to 45.5%. Two decades of practice still left them wrong more often than right on those planted cases.

Radiology rule-out tools make the same shift easy to count. They clear low-risk studies so a radiologist never reads them. A review on SSRN by [Grayson Baird, Michael Bernstein, Maggie Chung, and Elizabeth Krupinski](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6926646) lists what that does to the person reading what is left. Disease is more common in the retained pile, which can push false positives up. Knowing the AI kept a case invites the reader to anchor on that fact. If the "retained" status can show up in a lawsuit, the safe habit is to read defensively. Taking the easier cases off the list can also raise the load and the fatigue.

---

## A little arithmetic

The prevalence point is where the clinical hunch and the count meet. The numbers below are made up. They show the shape. They are not a measured hospital.

Take 1,000 chest X-rays in a day, and say 100 of them show something real. A rule-out tool confidently clears 600 normal studies. The radiologist now reads 400 instead of 1,000. The department can report a 60% drop in studies read.

Look inside the 400. All 100 abnormal studies are still there, so disease went from 1 in 10 images to 1 in 4. The 300 normals that remain are the ones the tool was not confident about. They are the normals that look most like disease. If her specificity on those harder normals slips from 90% to 75%, she ends up with about 75 false positives on them. The old mix would have predicted 30.

Counted in studies, the day shrank by 60%. Counted in real findings that need a full read, it shrank by zero. Every normal still on the list is a borderline one.

![The retained pile](article/01-the-pile-aligned.jpg)

*Made-up numbers, and the cards are not to scale. The tool removes a large share of easy normals. The real findings stay, and the normals left behind are the ambiguous ones.*

Anyone who has run a full clinic knows those easy cases were also the pause: a normal knee film, a routine refill, a well-child visit. They sat between the hard ones. Take them away and the shift is hard from the first patient to the last.

People who study queues will recognize the shape. The count of items drops while the work inside each item goes up, and there is less spare time when the afternoon goes badly.

The minutes a tool saves do not reliably come back as that spare time. In a [JAMA study of 8,581 clinicians](https://jamanetwork.com/journals/jama/fullarticle/2847319), adopting an AI scribe was associated with 16 fewer minutes of documentation time and 13.4 fewer minutes of total EHR time per 8 scheduled patient hours, plus about half an extra visit per week. After-hours EHR time did not change significantly.

At Columbia, researchers looked at [nearly a million patient portal replies from 1,542 clinicians](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2856029) after an AI draft tool arrived. When a clinician used the draft, turnaround fell by about 29.5%. Overall turnaround after adoption rose 8.6%. In his [commentary](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2856034) on that study, A. Jay Holmgren of UCSF notes the drafts were used on only about 5% of messages. He compares the result to factories that swapped steam engines for electric dynamos and saw little gain for decades, until they redesigned the work around the new machine.

---

## The chart they decide from

Go back to the new patient, the one the hospitalist met through an overnight summary.

AI now writes into the medical record as well as reading from it. Scribes draft notes. Tools summarize admissions. Other tools read those summaries to draft discharge paperwork, and at the next visit some of that gets summarized again. In 2024, Liam McCoy, Arjun Manrai, and Adam Rodman warned in the [New England Journal of Medicine](https://www.nejm.org/doi/10.1056/NEJMp2405999) that inserting LLM-generated text directly into the record "risks diminishing the quality, efficiency, and humanity of health care."

A paper at this year's ML4H workshop tested what happens when [one model reads a chart that another model helped write](https://arxiv.org/html/2611.10601). The authors took 300 admissions from MIMIC-III, a public ICU dataset from before LLM documentation, and planted two kinds of AI artifacts. One was bloat: AI summaries piling up in the record. The other was a diagnostic overcall, an unconfirmed differential written into a note. Then seven reader models from four families wrote the hospital course.

AI-written summaries made the downstream hospital course modestly but consistently worse than copy-forward or templated text of the same length. The planted overcalls showed up again in the downstream summaries at rates that varied by model. Standard quality metrics did not catch them. In a small check of genuine overcalls, 7 of 14 carried forward, and reviewers rated 5 of those 7 likely to prompt an unnecessary workup or a change in management.

They almost never became confirmed diagnoses. At most 0.6% of pairs did. They traveled as "possible." Nobody writes "the patient has X." The record keeps saying "possible X," inside a summary of a summary, until it reads like something a clinician once took seriously.

The authors mark the limits, and the limits matter. The AI content was synthetic. The records come from before AI documentation existed. The overcall targets were built from ICD codes. This is a controlled demonstration. It does not measure what hospitals are doing today.

![A possible diagnosis riding through summaries](article/02-chart-layers-aligned.jpg)

*Each machine-written layer summarizes the one above it. A hedged "possible" can ride through every layer, and the last layer can become training data for the next model. Standard text-quality scores did not flag the planted overcalls in the study above.*

There is a second loop. Those records become training data for the next clinical models. A viewpoint in [JMIR Medical Informatics](https://medinform.jmir.org/2026/1/e94813) borrows from the computer science work on model collapse and calls the result "Clinical Model Autophagy": diagnostic integrity gets worse when clinical models learn from AI-generated data. A perspective in [npj Digital Medicine](https://www.nature.com/articles/s41746-026-02508-6), "Tracing the Pen," argues that the record needs a way to trace AI-generated content, because human text and machine text are already mixing in the EHR.

---

## Where the two meet

The clinician sees fewer cases. Each one is harder, more ambiguous, and missing the path she would have walked herself. Joseph's point was that the leftover decision arrives with that path stripped out. The context she does get is more often machine-written: longer, smoother, and harder to trace back to the person who observed it. When she opens the chart to rebuild the reasoning, she may be reading a "possible" that nobody confirmed.

If a wrong hedge in that summary steers her, the mammography numbers are the caution. When the planted suggestion was wrong, the most experienced readers were correct 45.5% of the time.

The signature is still hers. In an August report, [WTW's risk team](https://www.wtwco.com/en-us/insights/2026/08/behind-the-notes-decoding-liability-in-ai-generated-documentation) wrote that under current legal expectations, the clinician who signs the note remains fully responsible for its content, no matter how it was generated. Their finding is that AI scribes move documentation risk into new forms. The person who signs still owns the note.

---

## What I would count

A lot of this is a data engineering problem. Those can be measured.

I would put what the tool hands back next to what it takes away. A count of studies auto-cleared, or drafts generated, should sit beside the mix of what remained: how common disease is in the retained pile, how often the human disagrees with the AI, and how the hard cases are spread across a shift. I would also score the reader on the studies she actually sees. Accuracy across all 1,000 says little about accuracy on the 400 borderline ones.

I would tag who wrote each sentence. If a model wrote a line, the record should say so, and the tag should survive copy-forward and the next summary. That is the Tracing the Pen argument. Most of the work is plumbing.

I would give uncertainty its own field. A "possible" diagnosis buried in a paragraph is easy to copy and hard to close. A structured differential with a status, an author, and a date can be confirmed or retired. A summary tool can be required to show it as still open, instead of folding it into prose.

And I would label or filter AI-authored text before the next model trains on the chart, the same way you hold contaminated rows out of a test set. Otherwise next year's model learns from this year's summaries.

None of that is a new model. It is the bookkeeping that gets skipped when the savings slide is about minutes.

I do not know how large either effect is in a real hospital yet. The scribe and inbox studies use real-world data, and they measure time, not how hard the remaining work feels. The chart paper is a lab experiment, not a field study. Both changes are already in use. I have not seen them counted in the same shift: what the tool removed, what it handed back, and whether a machine-written line still says who observed it.

---

## Image files

| File | Story beat |
|------|------------|
| `article/00-cover-easy-cases.jpg` | Substack cover: a thin folder of hard cases in front of a tall stack of machine-written pages |
| `article/01-the-pile-aligned.jpg` | Same real findings, larger share, after the easy normals are cleared |
| `article/02-chart-layers-aligned.jpg` | A hedged "possible" carried through summaries into the next model's training data |

Image recipe: [`IMAGE_PROMPTS.md`](IMAGE_PROMPTS.md).

For Substack copy-paste, use [`SUBSTACK.md`](SUBSTACK.md).

Sources: Craig Joseph; Baird, Bernstein, Chung, and Krupinski; the JAMA scribe study; the Columbia portal-reply study and Holmgren's commentary; McCoy, Manrai, and Rodman in NEJM; the ML4H chart-layer paper; the JMIR viewpoint on clinical model autophagy; "Tracing the Pen" in npj Digital Medicine; and the WTW documentation-liability note. The chest X-ray counts in the arithmetic section are made up.

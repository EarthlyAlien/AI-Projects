# The Irony of Clinical Automation

*Tools take the easy cases off a clinician's day and write more of the medical record. Both changes arrive in the same shift.*

![Cover](article/00-cover-clinical-irony.jpg)

A hospitalist comes back to her list at two o'clock. I am not writing about one named doctor. I am writing about a kind of day that people on a ward already recognize. She has to pick up a patient she has never met. While she was in other rooms this morning, a scribe tool listened to those visits and drafted the notes. Overnight, a different tool read a four-day admission and reduced it to a single paragraph. That paragraph is her introduction to the new patient.

The list in front of her is shorter than it used to be. The visits that disappeared were the ordinary ones: a stable patient, a routine check, a result that was clearly normal. The patients who remain are the ones who do not fit a simple pattern. When she tries to understand them, she is reading pages she did not write.

That pairing is the subject of this essay. In earlier pieces I wrote about how to tell when a model answer is wrong. Here I am looking at two changes that arrive together in a hospital. A tool takes the easy work away and hands the hard work back. At the same time, more of the record used for those hard decisions is written by a model. The pattern is older than clinical AI. In 1983, Lisanne Bainbridge described it in factories and control rooms and called it the ironies of automation: once you automate the routine work, what remains for the human is the rare, unclear, and poorly structured residue, plus the new job of supervising the machine that removed the practice that used to prepare people for those hard cases. Hospitals are meeting the same irony again, with one clinical twist. The chart she needs for the hard case is increasingly machine-written. I will walk through each change with the papers I can point to, and I will say where the evidence stops.

---

## What the tool hands back

Craig Joseph, a physician, put the missing half of this story in one place. In an essay he published in September, he wrote:

> Every clinical AI deployment I have reviewed came with a slide about what the tool takes off the clinician's plate. I have never seen the companion slide: what it puts back on.

You can read it at [craigjosephmd.com](https://craigjosephmd.com/writing/what-your-ai-handed-back). His point is that the decision does not leave the building. It changes shape, and a person still has to make it.

![Taken off versus put back](article/01-puts-back-aligned.jpg)

*The left plate is the slide every vendor shows. The right plate is Bainbridge's irony in clinic form: review, triage, and the hard cases that stayed.*

He walks through three familiar tools. A scribe used to be sold as a way to stop the doctor from typing. What the doctor receives instead is a draft, and her new job is to check whether that draft matches the visit. A predictive alert used to be sold as a way to notice the sick patient earlier. In one of his examples the alert fires about forty times, so the new job is to decide which of those forty is worth acting on. An imaging tool used to be sold as a second reader. What appears on the screen is a finished report with a confidence score, and the radiologist's new job is to accept or reject that report.

The case that reaches the human has already been filtered. The tool kept the unusual and uncertain ones, and it cleared many of the ordinary ones. The clinician therefore spends less time on the cases that used to give her a short rest, and more time on cases that are rare or unclear. She also loses the practice of working an easy case from the beginning, which is how she used to build the reasoning she now needs for the hard one. Bainbridge warned about that skill fade forty years ago. The clinic is rediscovering it with a shorter list and a denser afternoon.

A 2023 experiment shows how strong that pull can be, even for experienced readers. Thomas Dratsch and colleagues asked 27 radiologists to look at 50 mammograms and assign a BI-RADS category. BI-RADS is the standard scale radiologists use to say how worrying a mammogram looks. Each mammogram came with a suggestion from a system that was presented as AI. For 12 of the 50 mammograms, the researchers made that suggestion wrong on purpose.

The readers who had the most experience, about 11 years of mammography reading on average, got the category right 82.3% of the time when the suggestion was right. When the suggestion was wrong, they got the category right 45.5% of the time. The study did not ask the same people to read the same films with no suggestion at all. Because of that, it cannot tell us whether the display helped on some films and hurt on others. What it can tell us is narrower, and still important. Years of practice did not stop a wrong suggestion from changing the category the reader chose. The paper is [Dratsch et al. in Radiology](https://pubs.rsna.org/doi/10.1148/radiol.222176).

Some radiology tools go further than a suggestion. A rule-out tool is allowed to clear a low-risk study, which means a radiologist may never see that study. Grayson Baird, Michael Bernstein, Maggie Chung, and Elizabeth Krupinski reviewed what this does to the person who reads only the studies that remain. Their paper is on [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6926646). Disease is more common in the pile that is left, so a reader may call more studies abnormal than she would have called in a normal mix. If she knows the model chose to keep a case, she may stick too closely to that choice. If a court can later see that the model marked the case as "kept," she may read it more defensively to protect herself. And a day made only of kept cases can be more tiring, because the easy studies that used to break up the list are gone.

---

## A small example with made-up numbers

I want to show the shape of that last problem with numbers you can check by hand. These numbers are invented. They are not from a hospital.

Imagine 1,000 chest X-rays in one day. One hundred of them truly show something that matters. A rule-out tool is confident about 600 of the normal films and clears them. The radiologist now reads 400 films instead of 1,000. A report that only counts films can say the workload fell by 60%.

Now look inside the 400. All 100 abnormal films are still there. The tool did not remove disease. It removed normals. So disease has gone from 1 in 10 films to 1 in 4 films. The 300 normal films that remain are the ones the tool was not sure about. They are the normal films that look most like disease.

Specificity is the share of truly normal films that the reader correctly calls normal. If her specificity on those 300 harder normals falls from 90% to 75%, the false alarms in that group rise from about 30 to about 75. I want to be careful with the 30. It is 10% of those 300 films. It is not the number of false alarms in the old day of 1,000 films.

![The retained pile](article/02-the-pile-aligned.jpg)

*These squares are a sketch of the made-up example, not one square per film. The group on the right is smaller. The abnormal films are still there. The dashed squares are the borderline normal films the tool did not clear.*

The ordinary films were also a rest in the middle of the day. A normal knee X-ray, a routine refill, and a well-child visit used to sit between the difficult patients. When those visits leave, the shift can be difficult from the first patient to the last. People who study queues describe the same pattern. The number of tasks can go down while the effort inside each task goes up, and then there is less time to recover when the afternoon goes badly.

We do have real measurements of time, and they do not show that the saved minutes simply become a quiet hour. A [JAMA study of 8,581 clinicians](https://jamanetwork.com/journals/jama/fullarticle/2847319) found that adopting an AI scribe was linked with 16 fewer minutes of documentation, and 13.4 fewer minutes in the electronic health record, for every 8 hours of scheduled patients. Those clinicians also fitted in about half an extra visit each week. Time spent in the record after hours did not change in a meaningful way. The minutes left the note. They did not obviously turn into a break.

A second study, at Columbia, looked at [nearly a million replies in the patient portal, written by 1,542 clinicians](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2856029), after a tool began drafting those replies. When a clinician actually used the draft, the reply went out about 29.5% faster. After the tool was introduced, the average reply for everyone got 8.6% slower. A. Jay Holmgren of UCSF wrote a [commentary](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2856034) on that result. He notes that clinicians used the draft for only about 5% of messages. His comparison is with old factories that replaced steam engines with electric motors and still saw little improvement for decades. The gain came later, when people changed how the work was arranged around the new machine. A draft button, by itself, did not rearrange the clinic.

---

## The chart she uses for the hard patient

Let me come back to the patient our hospitalist has not met. She is about to make a decision from a paragraph that a tool wrote overnight.

This is no longer one tool writing one note. A scribe drafts the visit. Another tool summarizes the admission. A third tool reads that summary when it drafts the discharge papers. At the next visit, yet another summary may be made from those papers. In 2024, Liam McCoy, Arjun Manrai, and Adam Rodman warned in the [New England Journal of Medicine](https://www.nejm.org/doi/10.1056/NEJMp2405999) that putting text from a large language model straight into the record "risks diminishing the quality, efficiency, and humanity of health care."

Researchers then asked a practical question. What happens when a model reads a chart that another model has already helped to write? In a paper for the ML4H workshop, they took 300 admissions from MIMIC-III, a public set of intensive-care records from the years before this kind of documentation existed. You can read the paper [here](https://arxiv.org/html/2611.10601). They inserted two kinds of artificial text. The first was extra summaries, so the chart grew longer without adding a new observation. The second was a diagnostic overcall, which means a possible diagnosis written into a note before anyone had confirmed it. Seven models, from four model families, were then asked to write the hospital course, the short account of what happened during the stay.

The hospital course was a bit worse, and worse in a consistent way, when the earlier text was an AI summary rather than a copied or template note of the same length. The planted diagnoses appeared again in the new summaries. How often they appeared depended on the model. Ordinary scores of text quality did not catch them. In a smaller check of real overcalls, rather than planted ones, 7 of 14 were carried forward. Reviewers thought that 5 of those 7 were likely to cause an unnecessary test or a change in treatment.

Almost none of these became a firm diagnosis. At most 0.6% of the pairs did. They survived as the word "possible." That is easy to miss. Nobody has written "the patient has this disease." The chart says "possible," then a summary repeats "possible," and after enough summaries it can look as if a clinician once believed it.

The authors are clear about what this experiment is not. The added text was created for the study. The original records come from before models were writing notes. The diagnoses they tracked were taken from billing codes. So this is a controlled test of a mechanism. It is not a count of what is happening on wards today.

![A possible diagnosis carried through summaries](article/03-chart-layers-aligned.jpg)

*The top page is the original note. Each teal page is a model writing a summary of the page above it. The word "possible" is copied downward. It is not settled. The last summary can later be used to train the next model.*

There is a further step. Today's notes become tomorrow's training data. A viewpoint in [JMIR Medical Informatics](https://medinform.jmir.org/2026/1/e94813) borrows from computer-science work on model collapse, which is the damage that can happen when a new model learns from text an older model wrote. The authors call the clinical version "Clinical Model Autophagy," and they argue that diagnostic judgment gets worse when clinical models train on charts that AI has written. A separate essay, ["Tracing the Pen," in npj Digital Medicine](https://www.nature.com/articles/s41746-026-02508-6), makes a more basic request. The record should show which sentences a model wrote, because human sentences and model sentences are already mixed together in the electronic chart.

The legal responsibility has not moved with the typing. In an August report, the risk team at [WTW](https://www.wtwco.com/en-us/insights/2026/08/behind-the-notes-decoding-liability-in-ai-generated-documentation) wrote that, under current expectations, the clinician who signs the note is fully responsible for what it says. It does not matter that a tool produced the first draft. Their finding is that the risk changes shape. The tool can introduce a sentence she did not choose, and she is still the person who answers for it.

That is the clinical twist on Bainbridge. The operator is left with the hard cases, and the materials she uses to judge those cases are partly authored by the same class of system that filtered the easy ones away.

---

## What I would want on one page

If I were responsible for this in a hospital, I would not start by buying another model. I would want the easy work and the hard work on the same page.

Next to every count of "films cleared" or "drafts written," I would show what was left behind. How often is disease present in the studies a human still has to read? How often does that human disagree with the model? Are the hard cases piled into one part of the shift? A score measured on all 1,000 films does not tell me how the reader performs on the 400 films she actually sees.

I would also mark authorship inside the chart. If a model wrote a sentence, the record should say so, and that mark should remain when someone copies the sentence forward or summarizes it. A diagnosis that is only "possible" should sit in its own field, with a status, a person, and a date. Then a later summary has to show that the question is still open, instead of smoothing it into a paragraph that sounds finished. Before the next model is trained on these charts, I would label the model-written text or leave it out, in the same way you refuse to test a model on rows that have already leaked into the training set.

I do not know how large these two changes are in a real hospital. The scribe study and the portal study measure minutes. They do not measure how hard the remaining cases feel. The chart study is a laboratory experiment. Both changes are already in use. What I have not seen is a hospital counting, in the same week, which cases the tool removed and which lines in the chart a model wrote. Until that companion accounting exists, the irony stays easy to miss: the tool can shrink the list and still leave a harder day.

---

## Image files

| File | Story beat |
|------|------------|
| `article/00-cover-clinical-irony.jpg` | Thin folder of hard cases beside a tall stack of machine-written pages |
| `article/01-puts-back-aligned.jpg` | Vendor slide of work taken off versus the work put back |
| `article/02-the-pile-aligned.jpg` | A smaller pile: the abnormal studies stay, leftover normals are borderline |
| `article/03-chart-layers-aligned.jpg` | "Possible" carried through summaries into the next model's training data |

Image recipe: [`IMAGE_PROMPTS.md`](IMAGE_PROMPTS.md).

For Substack copy-paste, use [`SUBSTACK.md`](SUBSTACK.md).

Sources: Lisanne Bainbridge, "Ironies of Automation," Automatica, 1983; Craig Joseph; Dratsch et al., Radiology, 2023; Baird, Bernstein, Chung, and Krupinski; the JAMA scribe study; the Columbia portal-reply study and Holmgren's commentary; McCoy, Manrai, and Rodman in NEJM; the ML4H chart-layer paper; the JMIR viewpoint on clinical model autophagy; "Tracing the Pen" in npj Digital Medicine; and the WTW documentation-liability note. The chest X-ray counts are made up. The squares in the pile figure are not one study each.

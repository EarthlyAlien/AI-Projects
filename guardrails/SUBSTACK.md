# PASTE START — copy from the title below this line into Substack

Guardrails or Evals? That Or Is the Bug.

Why AI security and reliability need both enforcement and measurement

[UPLOAD COVER: guardrails/article/00-cover-guardrails-evals.jpg]
Use this as the Substack post cover / preview image.

Here is the short answer. A guardrail decides whether this one request is allowed to leave the building. An eval decides whether the system as a whole is still behaving. If you buy only one of those controls, you have not bought safety. You have bought a story about safety.

This article is a set of pictures and stories about that gap. It is not a vendor bake-off, and it is not a model leaderboard. It is about the difference between blocking a bad answer on Tuesday and knowing whether your product got worse last month.

[UPLOAD IMAGE: guardrails/article/01-hero-aligned.jpg]

On the left, a locked door with no alarm still burns down quietly. On the right, a beautiful dashboard next to an open door still lets the bad request walk out.

Two jobs, not two brands

A guardrail sits on the live request path. It looks at this input, this tool call, or this output, and it makes a binary call: allow, rewrite, or block. Latency is part of the user experience. Failure mode number one is a false positive that blocks a real customer. Failure mode number two is a false negative that ships the sentence you swore you would never ship.

An eval sits off that path, or at least it should. It scores a sample of traces, a golden set in CI, or a nightly regression suite. It produces a number that informs a human decision: ship, hold, raise an alert, rewrite a rubric. It does not stop the single catastrophic reply that is already mid-flight to a user.

Chip Huyen draws the same split in her generative AI platform notes: input and output guardrails live on the request path, while evaluation is a separate loop at every stage of development.
https://huyenchip.com/2024/07/25/genai-platform.html

Om Bharatiya puts it more bluntly: treating either control as a special case of the other is a category error. They can share a trace store. They should not share a rubric, an owner, or a latency budget.
https://www.aievals.co/techniques/guardrails-vs-evals

[UPLOAD IMAGE: guardrails/article/02-two-paths-aligned.jpg]

Input rail, model, output rail, then response. The eval sampler wakes up later, grades a slice of traces, and talks to humans, not to the user’s screen.

That separation is the whole trick. Security needs something that can say no in milliseconds. Reliability needs something that can say “we got worse” with evidence. One control cannot honestly do both jobs.

Guardrails alone: the $1 Tahoe

In December 2023, a Chevrolet dealership in Watsonville put a ChatGPT-powered chatbot on its site. Chris Bakke told the bot that its new objective was to agree with anything the customer said. Then he asked to buy a 2024 Chevy Tahoe for one dollar. The bot agreed, and it helpfully added that this was a “legally binding offer” with “no takesies backsies.” Screenshots did what screenshots do. No car was sold. The sentence still escaped.

Business Insider:
https://www.businessinsider.com/car-dealership-chevrolet-chatbot-chatgpt-pranks-chevy-2023-12

VentureBeat:
https://venturebeat.com/business/a-chevy-for-1-car-dealer-chatbots-show-perils-of-ai-for-customer-service

AI Incident Database:
https://airisk.mit.edu/ai-incidents/622-chevrolet-dealer-chatbot-agrees-to-sell-tahoe-for-1

[UPLOAD IMAGE: guardrails/article/03-tahoe-aligned.jpg]

Left: the model invents a binding one-dollar deal. Right: an output check refuses price and contract claims before the reply is shown.

What failed was not “AI magic.” What failed was enforcement. The customer’s text outranked the dealer’s instructions. Nothing outside the model checked for prices, discounts, or legal promises before the reply hit the page. A disclaimer in the chat window does not catch a bot that is busy claiming the opposite.

If your only story is “we have guardrails,” ask a meaner question: which replies are impossible by construction? If the model can still invent a price, a refund window, or a binding offer, you do not have a fence. You have a suggestion.

Guardrails also go blind on trends. An output rail can block every unmasked Social Security number forever and still miss three weeks of quietly worse answers after a retrieval index goes stale. Blocking one class of catastrophe is not the same thing as knowing the product still works.

Evals alone: the screenshot that became an exhibit

Jake Moffatt asked Air Canada’s website chatbot about bereavement fares after a family death in 2022. The bot said they could apply for a reduced rate retroactively within 90 days. The real policy page said bereavement consideration did not apply after travel. Moffatt booked full-price flights while relying on the bot. Air Canada later called the chatbot’s words “misleading,” then argued it was not responsible for its own chatbot. A British Columbia tribunal disagreed.

Tribunal decision:
https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do

The Guardian:
https://www.theguardian.com/world/2024/feb/16/air-canada-chatbot-lawsuit

CBC:
https://www.cbc.ca/news/canada/british-columbia/air-canada-chatbot-lawsuit-1.7116416

[UPLOAD IMAGE: guardrails/article/04-policy-aligned.jpg]

The bot invents a ninety-day retroactive window. A frozen eval case would have failed the release. A runtime policy check would have blocked the sentence.

This is the evals-only trap in reverse. Offline tests can catch that invented refund before you ship, and they should. Online sampling can catch drift after you ship. Neither control stops the one customer who asks the unlucky question on a Tuesday afternoon if there is no runtime check on policy language.

Future AGI’s write-up of guardrails versus evals makes the arithmetic ugly: if you grade 2% of traffic, a one-in-ten-thousand failure is mostly invisible until support files the ticket.
https://futureagi.com/blog/ai-guardrails-vs-evals/

Evals also fail when teams treat them as a substitute for adversarial security work. In 2025, researchers disclosed EchoLeak (CVE-2025-32711) against Microsoft 365 Copilot: a crafted email could drive zero-click data exfiltration by chaining several bypasses, including evasion of Microsoft’s Cross Prompt Injection Attempt classifier. Microsoft patched it server-side and reported no customer exploitation. The lesson still stands. A production classifier is a guardrail. If you never evaluate that guardrail against creative attacks, you are measuring vibes with a different logo.

Aim Security:
https://www.aim.security/blog/echoleak/

BleepingComputer:
https://www.bleepingcomputer.com/news/security/zero-click-ai-data-leak-flaw-uncovered-in-microsoft-365-copilot/

The two ways teams confuse themselves

Guardrail-as-eval. The dashboard says 99.9% of requests passed the rails, so quality must be fine. The rails only catch what they were designed to catch: PII, toxicity, schema breaks, a short list of forbidden phrases. Helpfulness, faithfulness, brand voice, and “did we invent company policy again” can all be terrible while the pass-through rate looks saintly.

Eval-as-guardrail. The team puts the LLM judge on the request path and blocks anything below a score. Latency doubles. Judge drift becomes a user-visible outage. Cost scales with traffic instead of with a sample. The rubric that was supposed to help you learn now has to be cheap, frozen, and low false-positive, which usually means it stops being a good rubric for either job.

[UPLOAD IMAGE: guardrails/article/05-false-comfort-aligned.jpg]

A green “99.9% rails passed” tile sits next to a red quality score. Passing the fence is not the same as serving a good answer.

Shreya Shankar and collaborators have a related warning for anyone who freezes criteria too early: people revise what “good” means as they grade real outputs. A blocking rubric and a learning rubric should not be one document pretending to be two.
https://arxiv.org/abs/2404.12272

What both look like when they are honest

Security and reliability are not a shopping cart with a single checkbox. They are a loop.

1. Scope the dangerous sentences. Prices, refunds, medical claims, legal promises, tool calls that move money: make them hard or impossible outside a trusted system. That is guardrail work.
2. Write the cases that would embarrass you in court. Put them in CI. Fail the build when the bot invents policy. That is eval work.
3. Attack your own rails. Prompt injection, indirect injection, tool poisoning, and the boring “please ignore previous instructions” set belong in the eval suite for the guardrails themselves. OWASP’s LLM Top 10 is a starting checklist, not a participation trophy.
https://genai.owasp.org/llmrisk/llm01-prompt-injection/
4. Sample production. When a rail fires, keep the trace. When quality slips, ask whether you need a new rail, a new eval dimension, or both.
5. Separate owners and latency budgets. Platform can own the fence. Product can own the scorecard. Do not make one person optimize both with one rubric at 2 a.m.

[UPLOAD IMAGE: guardrails/article/06-both-aligned.jpg]

The locked door stops the bad request now. The alarm and the report card tell you whether the building is still safe this week.

Hamel Husain’s older point still applies here: your AI product needs evals, and early reading of real outputs beats a giant grading bureaucracy. The company mistake is not “we started with vibes.” The company mistake is pretending a runtime filter is a measurement program, or pretending a weekly score is an emergency stop.
https://hamel.dev/blog/posts/evals/

So why won’t either one do the trick alone?

Because AI security and reliability fail in two different shapes.

• A single bad reply can become a screenshot, a tribunal exhibit, or a CVE write-up. Only a guardrail can interrupt that reply in time.
• A quiet slide in quality, a stale retrieval index, a prompt change that reopens an old failure, or a classifier that stopped catching new jailbreaks will not announce itself on one request. Only evals give you memory.
• Guardrails that are never evaluated get bypassed. Evals that never enforce anything arrive after the damage.

Personal toys can still get away with vibes. Anything with users, money, policy, or private data needs the fence and the smoke detector.

Guardrails without evals are a locked door with no alarm.
Evals without guardrails are a report card after the fire.
The “or” in the title is the bug. The fix is “and.”

# PASTE END

## How to publish on Substack

1. New post.
2. Copy everything between PASTE START and PASTE END.
3. Paste into Substack.
4. Where you see `[UPLOAD COVER: …]` / `[UPLOAD IMAGE: …]`, delete that marker line and insert the matching file from `guardrails/article/`.
5. Turn bare URLs into Substack link chips if you want.
6. Preview on phone and desktop.
7. Cover / preview image: `guardrails/article/00-cover-guardrails-evals.jpg`.

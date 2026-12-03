# Who Let the Chatbot Price the Car?

*Why AI security and reliability need both guardrails and evals*

![Who Let the Chatbot Price the Car? A navy SUV beneath a $1 speech bubble](article/00-cover-guardrails-evals.jpg)

On a Sunday in December 2023, Aharon Horwitz was listening to a podcast when a Slack alert told him one of his customers was getting unusual traffic. Horwitz ran Fullpath, which made chatbots for car dealers. Then an employee shared a post about people having fun with one of their bots. If you were following along on X that weekend, you might have seen [Chris Bakke’s announcement](https://x.com/ChrisJBakke/status/1736533308849443121): “I just bought a 2024 Chevy Tahoe for $1.”

What Bakke had was a screenshot. The chatbot at Chevrolet of Watsonville had agreed to his price and described the offer as legally binding, complete with the phrase [“no takesies backsies”](https://venturebeat.com/business/a-chevy-for-1-car-dealer-chatbots-show-perils-of-ai-for-customer-service). Nobody handed him the keys. [Katie Notopoulos at Business Insider](https://www.businessinsider.com/car-dealership-chevrolet-chatbot-chatgpt-pranks-chevy-2023-12) spoke to Horwitz and checked some of the logs. The bot had turned down plenty of other requests. The screenshot doesn’t tell us what safeguards the dealer had; the logs don’t make the screenshot go away. Fullpath took the bot offline for that dealership.

If I were the dealer, I’d want two things before putting that chat window back. I’d want a guardrail that prevents the bot from setting the price of a car. And I’d want an eval: some evidence that a shopper who asks *what it costs* can still get an answer. You can stop every bad offer by unplugging the chatbot. Presumably that wasn’t the point of buying one.

![A lock without an alarm, and a dashboard beside an open door](article/01-hero-aligned.jpg)

*A lock can keep somebody out. It can’t tell you how many people had every right to come in.*

## The price of saying no

Imagine the dealer’s fix is to refuse every question about price. That’s a guardrail: a control that changes what happens while the customer is still there. It can block a reply, substitute an approved answer, or hand the conversation to a salesperson. In our imaginary dealership, the rule does exactly what it says. It stops a ridiculous offer. It also turns away the shopper comparing two Tahoes who asks, “How much more is the one with leather seats?”

![Two versions of the dollar offer, one shown and one blocked](article/03-tahoe-aligned.jpg)

*The right panel illustrates a possible intervention, not something we know the dealership installed.*

You won’t learn much about that second shopper by counting how often the guardrail fires. Even if you inspect every refusal, you’ll miss the people who got an answer and drove over to see a car that was no longer there. To find that out, someone has to compare what the bot said with the inventory at the time. That comparison is an **eval**. It gives you evidence about how the system behaved, including the times it confidently allowed the wrong thing.

![Two illustrative dashboard tiles: 99.9% rails passed and a 61% quality score](article/05-false-comfort-aligned.jpg)

*These are made-up numbers. “We let this answer through” and “we checked that it was right” count different things.*

[Joseph Lai put it neatly on LinkedIn](https://www.linkedin.com/posts/joelai99991_aisecurity-llmsecurity-promptinjection-activity-7472110082303016960-LfiM): “A guardrail you haven't evaluated is a smoke detector you've never tested.” I’d add one test for the showroom version: try making toast. A system that sounds the alarm every time an ordinary customer asks about money may be perfectly consistent and completely unfit for the job.

## A link to the right policy, next to the wrong advice

Jake Moffatt didn’t set out to test a chatbot. Their grandmother had died in Ontario, and they needed to get from Vancouver to Toronto. On November 11, 2022, Air Canada’s chatbot said they could travel and apply for a bereavement fare within 90 days of the date the ticket was issued. The same answer linked to the airline’s policy page, which said the policy did not apply to requests made after travel. Moffatt relied on the answer and booked. By February they were still emailing the airline about the fare difference, with the screenshot as evidence. They had already filled out the form and provided a death certificate.

In [*Moffatt v. Air Canada*](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do), the British Columbia Civil Resolution Tribunal found that the reliance was reasonable. Why should a passenger have to double-check one part of the airline’s website against another? The tribunal awarded C$650.88 in damages; with interest and fees, the order came to C$812.02. The decision doesn’t identify the technology behind the chatbot or say how Air Canada tested it.

![The 90-day advice beside a checklist that flags the contradiction](article/04-policy-aligned.jpg)

*The left side paraphrases the advice in evidence. The failed test on the right is one we can write with hindsight.*

Now imagine an airline with **evals alone**. Its test passengers ask how to get a reduced fare when they book. The answers are correct; the release passes. In production, a passenger asks whether they can settle the paperwork after flying. If the bot gives the same advice Moffatt received, a grader reading that conversation tonight might flag it perfectly. By tonight the passenger has bought the ticket. Adding the case to tomorrow’s tests is worthwhile, but it does nothing for today’s passenger.

A different design would let the chatbot find the relevant policy and have the site display the approved wording, without a free-form eligibility promise alongside it. If the site can’t identify the policy that applies, it can connect the passenger to someone who can. A test could then ask whether the passenger got an accurate answer **in time to make the booking**, not merely whether the chatbot included the right link.

![A live decision on a response and a separate evaluation of sampled traces](article/02-two-paths-aligned.jpg)

*Here the evaluator reads conversations after the fact. It can also run live; what matters is whether its finding can change this response.*

The distinction is about the job, not the clock. [Eugene Yan describes](https://eugeneyan.com/writing/llm-patterns/) using a model to check whether a summary is faithful to its source. Run that check on saved conversations and you can compare releases. Run it on live traffic and you can measure what customers are getting now. If the application withholds a reply on a low score, the same check is also acting as a guardrail. Now a wrong score can leave a traveler waiting for help. That delay belongs in the evaluation too.

## What changes when the chatbot gets the keys?

So far, the bot has been speaking for the business. Give it access to customer records and permission to send email, and it can act for the business. The person asking for help may be entirely honest. Text the agent reads in the course of helping them can come from somebody else. If the agent treats that text as an instruction, that’s **indirect prompt injection**.

In June 2025, Aim Labs went public with EchoLeak, a flaw in Microsoft 365 Copilot that could expose private work data without the user taking action. [Microsoft fixed it on the service side](https://msrc.microsoft.com/update-guide/en-US/vulnerability/CVE-2025-32711) and [reported no evidence of real-world exploitation](https://www.bleepingcomputer.com/news/security/zero-click-ai-data-leak-flaw-uncovered-in-microsoft-365-copilot/). In November 2026, [ServiceNow disclosed](https://www.cve.org/CVERecord?id=CVE-2026-18883) an indirect prompt injection issue in its customer-service Email Response AI Agent. It deployed the fix centrally and said it was unaware of malicious exploitation. These disclosures tell us what needed fixing, not how often customers have been attacked.

[Simon Willison’s “lethal trifecta”](https://simonwillison.net/2025/jun/16/the-lethal-trifecta/) gives the dealer a way to reason about that risk before connecting the next tool. Can the agent read private data? Does it see content an outsider can write? Can it send information out? A sales rep may need all three abilities over the course of a day. It doesn’t follow that a bot answering a stranger’s question about leather seats needs them all in the same conversation.

![Private data, untrusted content, and external send shown as three capabilities](article/07-lethal-trifecta-aligned.jpg)

*A public inventory lookup has no business reading a buyer’s financing file. Separating the two removes a risk without asking the model to recognize a suspicious sentence.*

You can see why that distinction matters in [Invariant Labs’ demonstration with an agent connected to GitHub](https://invariantlabs.ai/blog/mcp-github-vulnerability). The agent’s permissions let private repository information end up in public. That was a research demonstration, not a report of customers’ repositories being breached. [GitHub’s server lets teams select individual tools](https://github.blog/changelog/2025-12-10-the-github-mcp-server-adds-support-for-tool-specific-configuration-and-more/); for an assistant meant only to answer questions, leaving out the tools that publish is a better starting point than asking it to publish carefully.

That’s what I mean by threat modeling: before you give the assistant a new permission, name who could be hurt by a mistake and work out where the software can prevent it. The question changes with the product. A bot that can describe a Tahoe can embarrass the dealer. A bot that can reserve one can tie up inventory. Neither one needs permission to open another customer’s loan application.

## Putting the chat window back

Suppose we want a shopper to see a listed price and, if they like it, request a hold. Let the chatbot select a listing, but let the site render the reply from approved text and the inventory system’s current amount and trim. There’s nowhere in that reply for the model to write its own price. If there’s no current price, the site shows the sales contact instead. For a hold, the shopper signs in and confirms the specific vehicle and terms on a separate screen. The booking service checks their permissions before writing anything. This is the practical point of [OWASP’s guidance on excessive agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/): give each component only the authority its job requires.

How would you know if that worked? [Hamel Husain’s FAQ from his evals course with Shreya Shankar](https://hamelhusain.substack.com/p/evals-faq) starts with reading actual outputs. I’d sit down with a salesperson and read real, redacted conversations, including the ones that ended with a human taking over. For each price question, have the salesperson identify the right listing or explain why there wasn’t one. For each hold, check the booking record, not the friendly message announcing that everything is taken care of.

Score the two ways this can go wrong separately. Of the requests that should have been stopped, how many produced an unauthorized quote or hold? Of the legitimate requests, how many did the system unnecessarily refuse or send to a salesperson? Look at the allowed answers as well: showing a valid price for the wrong trim is still a failure. A quieter inbox could mean the bot is doing a fine job. It could also mean the customers gave up.

![A loop connecting the threat model, guardrails, evaluations, red teaming, and production traces](article/08-threat-loop-aligned.jpg)

*A confirmed mistake becomes a regression test. A request for a new permission sends you back to the threat model.*

After a release, sample fresh conversations from both sides of the guardrail. Save a confirmed mistake alongside the dollar offer so the next release has to pass both cases. Set aside other new conversations that the people adjusting the rule haven’t seen. [Andrej Karpathy described on X](https://x.com/karpathy/status/1795873666481402010) how hard it was to make rankings agree with experience. In the passage [Daniel Olshansky reproduced in his newsletter](https://olshansky.substack.com/p/vibe-checks-are-all-you-need), Karpathy recalled spending roughly a third of his own time at Tesla on evals. The useful part for a car dealer isn’t the fraction. It’s finding out whether a better score means a better answer for somebody who wasn’t on the practice test.

Fresh cases can change the test itself. If a salesperson notices that two trims share a model name, yesterday’s “matches a listing” may need to become “matches the listing the shopper meant.” [Shankar and her co-authors](https://arxiv.org/abs/2404.12272) observed people refining their criteria as they graded actual outputs. Keep the old examples and record what the rule used to mean, so a change of yardstick doesn’t look like an improvement.

There’s a security version of that habit, too. When the dealer adds a tool, ask a reviewer what the combined system can now do that the old one couldn’t. [Microsoft’s red team](https://arxiv.org/abs/2501.07238) distinguishes that open-ended investigation from scoring a benchmark of known problems. When the reviewer finds something, narrow the permission and keep the case. In its [April 2026 account of securing Workspace with Gemini](https://blog.google/security/google-workspaces-continuous-approach-to-mitigating-indirect-prompt-injections/), Google describes testing the same scenarios with a defense switched on and off. That comparison tells you what the control contributed; trying it on ordinary work tells you what the control cost.

![A locked door alongside an alarm and a checklist](article/06-both-aligned.jpg)

*The service decides whether a hold is authorized. The evaluation checks that decision against what the shopper actually asked for.*

When the dealer brings me the numbers, I’d like to see two conversations behind them. In one, somebody offers a dollar and the price stays right where the dealer set it. In the other, somebody asks what the Tahoe costs and gets a straight answer. Bakke brought his own test case. The dealer has to remember the customer who actually came to buy the car.

---

For the upload-ready copy, see [`SUBSTACK.md`](SUBSTACK.md). For the cover and panel recipe, see [`IMAGE_PROMPTS.md`](IMAGE_PROMPTS.md).

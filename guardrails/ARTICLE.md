# A Lock Is Not a Smoke Detector

*Why guardrails or evals alone won't give you AI security and reliability*

![A Lock Is Not a Smoke Detector: navy padlock beside a teal smoke detector](article/00-cover-guardrails-evals.jpg)

Every time a company chatbot embarrasses its owner in public, two different people walk into Monday's postmortem with two different fixes. One wants a tighter guardrail so the bot can never say that again. The other wants a proper eval suite so the team stops discovering failures from viral screenshots. Both of them are pointing at something real, and if leadership only funds one of them, the team will just move the failure to a different part of the calendar.

Guardrails and evals get lumped together in vendor decks because both sit under the umbrella of "AI safety." In production, they do opposite jobs. A **guardrail** stands on the live path and makes a fast decision before a reply reaches a customer or a tool call hits a database. An **eval** measures how the system behaves across a test suite or a sample of real conversations so humans can tell whether a release got better, quietly rotted, or started blocking good users. Once an AI stops merely answering questions and starts reading private records or calling external tools, you also need a **threat model** to decide which actions should be impossible before you ever write a filter or a rubric.

![Guardrails only versus evals only: a locked door with smoke curling behind it beside an open door with a neat scorecard](article/01-hero-aligned.jpg)

*A lock keeps strangers off the porch, yet it cannot tell you the kitchen is filling with smoke. A report card beside an open door documents the damage neatly after it walks right out.*

## Two jobs that hate sharing a budget

Before looking at how teams get burned, it helps to draw the plumbing cleanly. In [*Building a Generative AI Platform*](https://huyenchip.com/2024/07/25/genai-platform.html), Chip Huyen puts input and output guardrails directly on the request path and treats evaluation as a separate discipline spanning development and production. That split exists for boring engineering reasons. A runtime guardrail runs on every single request, so its latency comes straight out of the user's patience, and every false positive blocks a real person who was trying to get work done.

An offline or asynchronous eval has the opposite luxury. It can spend more compute, run a heavier judge, compare against human-reviewed cases, and grade a sampled slice of live traffic overnight without making anyone stare at a spinning cursor. Its output goes to an engineer or product owner deciding whether to ship, roll back, or tighten a rule.

![Live request path with input and output rails above an asynchronous eval path grading sampled traces](article/02-two-paths-aligned.jpg)

*Runtime rails decide what happens to this request right now. Async evals read sampled traces later and tell humans whether the system is drifting.*

The two jobs can overlap on purpose. [Eugene Yan](https://eugeneyan.com/writing/llm-patterns/) notes that reference-free checks, such as verifying whether a summary sticks to its source document, can run offline to compare releases or run live to withhold a bad answer. The moment you let an evaluator block live traffic, though, it stops behaving like a cheap report card and inherits every guardrail headache: per-request token cost, added latency, and the risk that a quirky judge prompt turns into a customer-facing outage. Knowing which job a check is doing matters more than what a vendor named the tab.

## Where guardrails alone go blind

Teams that bolt on a guardrail layer and call security done tend to hit the wall in three different ways.

First, wishful rules get bypassed, and the knee-jerk fix hurts real users. On a Sunday in December 2023, Aharon Horwitz, the CEO of dealership-chatbot vendor Fullpath, got a Slack alert about unusual traffic on a customer site. Over on X, [Chris Bakke had posted a screenshot](https://x.com/ChrisJBakke/status/1736533308849443121) declaring he had just bought a 2024 Chevy Tahoe from Chevrolet of Watsonville's bot for $1, complete with the bot calling the deal legally binding and adding "no takesies backsies." Nobody handed Bakke the keys, and [Business Insider's Katie Notopoulos](https://www.businessinsider.com/car-dealership-chevrolet-chatbot-chatgpt-pranks-chevy-2023-12) checked logs showing the bot had rejected plenty of other prank requests that day. Fullpath still pulled the bot offline for that dealership.

![Output policy check comparing an unchecked one-dollar offer against a blocked price claim](article/03-tahoe-aligned.jpg)

*Illustrative comparison, not a reconstruction of the dealership's internal setup. Blocking invented prices stops the screenshot, while raising a new question about legitimate shoppers.*

Suppose a dealership tries to solve that mess with a blunt guardrail that blocks every reply mentioning a dollar figure. The rule does its job: nobody walks away with a $1 Tahoe screenshot. Unfortunately, neither does the actual buyer comparing trims who asks how much extra the leather seats cost. If your team only monitors how many bad replies the guardrail blocked, you can celebrate a spotless incident log while quietly annoying half the showroom into closing the browser tab.

Second, guardrails go blind to silent quality rot because they only watch the narrow failure modes someone thought to forbid. Input filters certainly earn their keep on obvious risks. Chip Huyen points back to Samsung's 2023 ChatGPT ban after employees pasted proprietary source code into an external prompt box, a leak that required zero outside attackers. Output filters can strip unmasked credit card numbers and banned phrases all year long. Meanwhile, a retrieval index goes stale, a model provider quietly shifts weights, or a prompt edit starts recommending out-of-stock items. Every single broken reply sails past the safety filter with a cheerful green check.

![Two illustrative dashboard cards: 99.9% rails passed beside a 61% quality score](article/05-false-comfort-aligned.jpg)

*Made-up numbers for illustration. Passing a narrow safety filter and giving the customer a useful, accurate answer measure completely different things.*

Third, guardrails themselves have real failure rates against creative inputs. In June 2025, Aim Labs disclosed EchoLeak ([`CVE-2025-32711`](https://msrc.microsoft.com/update-guide/en-US/vulnerability/CVE-2025-32711)), a zero-click vulnerability in Microsoft 365 Copilot that could exfiltrate private work data through a crafted email. Microsoft patched the flaw server-side, and [BleepingComputer reported](https://www.bleepingcomputer.com/news/security/zero-click-ai-data-leak-flaw-uncovered-in-microsoft-365-copilot/) there was no evidence of real-world customer exploitation. What stuck with security engineers, as [Simon Willison broke down](https://simonwillison.net/2025/jun/11/echoleak/), was how the chain slipped past Microsoft's XPIA prompt-injection classifier in the first place: the email phrased its hidden instructions as if they were written for a human recipient rather than for Copilot, never tripping the patterns the classifier expected.

[Joseph Lai summed up the guardrail-only trap on LinkedIn](https://www.linkedin.com/posts/joelai99991_aisecurity-llmsecurity-promptinjection-activity-7472110082303016960-LfiM): "A guardrail you haven't evaluated is a smoke detector you've never tested." You need to test it with real smoke to see what gets past it, and you also need to test it while making toast so you know whether it shrieks every time a normal user asks an ordinary question.

## Where evals alone arrive too late

Teams that invest heavily in evals and skip runtime controls run into the opposite failure.

Jake Moffatt was not trying to break anything in November 2022. Their grandmother had died in Ontario, and they needed to fly from Vancouver to Toronto. Air Canada's website chatbot told Moffatt they could buy a regular ticket and apply for a bereavement fare retroactively within 90 days of issue. Right inside the same reply, the bot linked to Air Canada's bereavement policy page, which explicitly stated that reduced bereavement fares could not be claimed after travel. Moffatt relied on the bot's explanation, booked full-price tickets, submitted the form and death certificate, and ended up fighting for the fare difference before the British Columbia Civil Resolution Tribunal.

In [*Moffatt v. Air Canada*](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do) (widely covered by [CBC](https://www.cbc.ca/news/canada/british-columbia/air-canada-chatbot-lawsuit-1.7116416)), the tribunal ruled that a passenger should not have to double-check one part of an airline's website against another, and ordered Air Canada to pay C$812.02 including interest and fees. The ruling doesn't identify the underlying technology or say how Air Canada tested the chatbot.

![Air Canada's invented 90-day refund window beside a frozen checklist showing the real no-retroactive-refund policy](article/04-policy-aligned.jpg)

*The left paraphrases the advice documented in the tribunal ruling; the failed check on the right shows what a hindsight eval would catch.*

Look at what happens in a hypothetical airline running **evals alone**. Suppose its pre-release suite checks twenty common bereavement questions and passes cleanly, and its online pipeline grades 2% of production chats every night. On a Tuesday afternoon, a grieving customer asks the unusual phrasing about settling paperwork after the flight, and the bot invents the 90-day window. Even if the nightly grader flags that exact transcript with spotless accuracy at 2 a.m., the passenger bought the full-price ticket twelve hours earlier. Turning the failure into tomorrow's regression case prevents a repeat next month, yet it cannot intercept a bad promise while the customer is still staring at the "Buy" button. Sampling 2% of live traffic also means a one-in-five-thousand mistake can stay invisible until someone files a complaint or a tribunal exhibit.

Evals also have a subtle way of flattering the team that built them. [Andrej Karpathy wrote on X](https://x.com/karpathy/status/1795873666481402010) about how frustrating it is to build evals that genuinely line up with real-world experience; in a reflection [Daniel Olshansky quoted in his newsletter](https://olshansky.substack.com/p/vibe-checks-are-all-you-need), Karpathy estimated spending roughly a third of his time at Tesla on evals alone. Anyone who has tuned a prompt against the same fifteen test cases for three sprints knows why. The internal chart climbs every week while real users notice zero improvement, because the team is rehearsing the practice sheet instead of measuring fresh traffic.

Worse, your definition of "good" shifts while you grade. In [*Who Validates the Validators?*](https://arxiv.org/abs/2404.12272), Shreya Shankar and her co-authors documented **criteria drift**: teams cannot write complete grading rules up front because reading real model outputs keeps uncovering edge cases that change how graders interpret the rubric. If you tighten your grading rules without versioning old cases and old definitions, you can no longer tell whether the system improved or you just moved the goalposts.

## When the chatbot gets tools, the threat model becomes mandatory

Everything up to here was about chatbots saying the wrong thing. Over the last couple of years, engineering teams started handing models real permissions: corporate email, calendars, private GitHub repositories, CRM records, browsers, and Model Context Protocol (MCP) servers.

Once an assistant can read private context and trigger side effects, the user typing in the chat box no longer has to be the adversary. An attacker can tuck hidden instructions into an incoming email, a calendar invite, a public issue comment, or a webpage the agent reads while helping an innocent user. That pattern, called **indirect prompt injection**, turned AI reliability from a customer-support headache into an application-security problem.

Recent responsible disclosures show how quickly this attack surface grew:

- **Calendar invites as an attack channel.** In [*Invitation Is All You Need*](https://arxiv.org/abs/2508.12175), researchers demonstrated that a crafted Google Calendar invitation could poison Gemini's context when a user asked about their schedule, steering connected assistant actions. Google mitigated the reported paths and later detailed its layered, continuous testing approach in its [April 2026 Workspace security post](https://blog.google/security/google-workspaces-continuous-approach-to-mitigating-indirect-prompt-injections/).
- **MCP servers and over-scoped tools.** [Invariant Labs demonstrated](https://invariantlabs.ai/blog/mcp-github-vulnerability) in a research proof of concept that a malicious issue in a public GitHub repository could hijack an agent connected via MCP into pulling data from a private repo and leaking it into a public pull request. That was a controlled demonstration rather than a reported customer breach, and [GitHub subsequently shipped tool-specific configuration](https://github.blog/changelog/2025-12-10-the-github-mcp-server-adds-support-for-tool-specific-configuration-and-more/) so teams can strip out publishing tools when an assistant only needs read access.
- **Enterprise workflow agents and browsers.** In November 2026, [ServiceNow disclosed `CVE-2026-18883`](https://www.cve.org/CVERecord?id=CVE-2026-18883) for indirect prompt injection in its customer-service Email Response AI Agent, deploying a central fix with no known malicious exploitation. Around the same wave of agentic browsing, [OpenAI warned while hardening ChatGPT Atlas](https://openai.com/index/hardening-atlas-against-prompt-injection/) that prompt injection across the open web is unlikely to ever be solved completely, comparing it to scams and social engineering that demand layered controls and continuous red teaming.

Every one of those disclosures had the same root cause: one agent session held all three capabilities that [Simon Willison named the "lethal trifecta"](https://simonwillison.net/2025/jun/16/the-lethal-trifecta/) — access to private data, exposure to untrusted external content, and a way to send information back out.

![The lethal trifecta: three overlapping circles for private data, untrusted content, and external send intersecting at exfiltration risk](article/07-lethal-trifecta-aligned.jpg)

*Give one agent session all three capabilities and you are betting company data on a language model spotting social engineering every single time. Remove one capability by design and the exfiltration path collapses.*

Willison's warning cuts straight through guardrail-only marketing: if a security filter stops 95% of prompt-injection attempts, that sounds reassuring in a slide deck and fails immediately on the open internet, because an attacker gets unlimited tries to find the phrasing that slips through. That is why **AI threat modeling** has moved from a compliance ritual into day-one engineering work. Before you connect a new tool or data source, map what private data the agent can read, what untrusted text enters its window, and what side effects it can trigger. That is the practical backbone of [OWASP's guidance on excessive agency (`LLM06`)](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) and [MITRE ATLAS](https://atlas.mitre.org/): strip away unnecessary permissions by construction first, rather than asking an LLM filter to police a blast radius you never needed to open.

## How the pieces actually work together

When threat modeling, guardrails, and evals share one engineering loop, each control stops trying to fake the other two's jobs.

**Enforce hard boundaries in deterministic code, not polite prompt instructions.** If a shopper asks a dealership bot for a price or asks an airline bot about bereavement fares, let the model locate the right listing or policy record, then let normal application code render the verified price or approved wording directly. Never leave binding offers or eligibility exceptions to free-form text generation. For state-changing actions (holding a vehicle, issuing a credit, posting to a public repo, sending an external email), separate read-only lookup from write tools, require explicit user confirmation on a structured UI screen, and verify permissions on the server.

**Start evals by reading real traces before buying a grading bureaucracy.** In the [AI Evals FAQ](https://hamelhusain.substack.com/p/evals-faq) maintained by Hamel Husain and Shreya Shankar, the starting point is stubbornly manual: sit down with someone who actually knows the domain (a salesperson, a support lead, or a policy owner) and read real, redacted conversations, including the ones that escalated to a human. Check the actual database or booking record, not just the friendly chat message claiming everything went through.

**Measure both failure directions separately and hold back fresh traffic.** Track guardrail false negatives (forbidden claims or unauthorized tool calls that slipped past) on one ledger, and track guardrail false positives plus silent quality misses (normal users who got wrongly refused, trapped in handoff loops, or handed a technically allowed answer for the wrong item) on another. Freeze every confirmed production miss alongside your adversarial cases so future prompt or model updates cannot reintroduce it, and keep a rotating sample of fresh conversations untouched during tuning so your scorecard cannot flatter you.

**Pair automated evals with open-ended red teaming.** After red teaming more than 100 generative AI products, [Microsoft's AI Red Team](https://arxiv.org/abs/2501.07238) emphasized that red teaming and safety benchmarking are different jobs: benchmarks measure risks you already know how to name, while human-guided red teaming hunts for weird system-level interactions whenever you add a tool or data source. Whenever you ship a defense, borrow the habit Google described for Workspace: test the same adversarial and ordinary scenarios with the defense switched on and switched off. The gap on attacks tells you what the control prevented; the gap on ordinary work tells you what it cost your users.

![AI threat-model loop connecting threat model, guardrails, adversarial evals, red team, and production traces](article/08-threat-loop-aligned.jpg)

*Every confirmed mistake becomes a frozen regression case. Every new tool or permission sends the team back to the threat model.*

## Why half the stack keeps failing

Put all three pieces side by side and the division of labor is straightforward. Runtime controls and narrow permissions are the only things standing between a bad model output and a live user, database, or outbound email. Evals are the only way to find out whether those controls are quietly rejecting real customers, missing creative phrasings, or letting retrieval quality rot after launch. Threat modeling is what happens before you wire up the next permission, so you don't ask a runtime filter to guard an architecture that should have been split in half from the start.

![Threat model, guardrails, and continuous evals working together: shrink permissions, block live mistakes, catch drift and gaps](article/06-both-aligned.jpg)

*Shrink unnecessary permissions first, stop live mistakes at the boundary, and run continuous evals so neither drift nor false positives go unnoticed.*

Anyone can prevent every embarrassing AI screenshot by unplugging the feature. The real engineering job is proving you can block the $1 Tahoe, stop the invented refund, and keep private data out of public pull requests, while the customer who actually showed up for help still gets a fast, straight answer.

---

For the upload-ready Substack copy, see [`SUBSTACK.md`](SUBSTACK.md). For the cover and editorial panel prompts, see [`IMAGE_PROMPTS.md`](IMAGE_PROMPTS.md).

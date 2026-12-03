# Guardrails or Evals? That Or Is the Bug.

*Why AI security and reliability need enforcement, measurement, and a threat model*

![Cover](article/00-cover-guardrails-evals.jpg)

Here is the short answer. A guardrail decides whether this one request is allowed to leave the building. An eval decides whether the system as a whole is still behaving. A threat model decides what you should be worried about in the first place. If you buy only one of those things, you have not bought safety. You have bought a story about safety, and stories do not survive contact with the open internet.

This article is not a vendor bake-off and it is not a model leaderboard. It is about three different jobs that teams keep collapsing into one checkbox: blocking a bad action on Tuesday, knowing whether the product got worse last month, and naming the attacks that could actually hurt you before an attacker names them for you.

![Hero: fence without alarm vs report without lock](article/01-hero-aligned.jpg)

*On the left, a locked door with no alarm still burns down quietly. On the right, a beautiful dashboard next to an open door still lets the bad request walk out.*

---

## Two jobs, not two brands

A **guardrail** sits on the live request path. It looks at this input, this retrieval, this tool call, or this output, and it makes a binary call: allow, rewrite, or block. Latency is part of the user experience, so the check has to be cheap. A false positive blocks a real customer. A false negative ships the sentence you swore you would never ship.

An **eval** sits off that path, or at least it should. It scores a golden set in CI, a sampled slice of production traces, or a nightly regression suite. It produces a number that informs a human decision: ship, hold, raise an alert, rewrite a rubric, add a new guardrail. It does not stop the single catastrophic reply that is already mid-flight to a user.

[Chip Huyen](https://huyenchip.com/2024/07/25/genai-platform.html) draws exactly this split in *Building a Generative AI Platform*: put input and output guardrails on the request path, and treat evaluation as a separate step at every stage of development [1]. [Om Bharatiya's guardrails-versus-evals teardown](https://www.aievals.co/techniques/guardrails-vs-evals) puts the category error bluntly: the two controls can share a trace store, but they should not share a rubric, an owner, or a latency budget [2].

![Request path vs eval path](article/02-two-paths-aligned.jpg)

*Input rail, model, output rail, then response. The eval sampler wakes up later, grades a slice of traces, and talks to humans, not to the user's screen.*

[Eugene Yan](https://eugeneyan.com/writing/llm-patterns) adds the nuance that keeps this honest: reference-free evals, the kind that judge an output against its source instead of a golden answer, can double as guardrails if you are willing to block or regenerate on a low score [3]. That is a real pattern. It is also where teams get sloppy, because an eval that blocks traffic inherits guardrail problems, including latency, cost that scales with traffic instead of with a sample, and judge drift turning into a user-visible outage.

Security needs something that can say no in milliseconds. Reliability needs something that can say "we got worse" with evidence. Threat modeling needs to happen before either of those, so you know which nos and which numbers actually matter.

---

## What the people who do this for a living keep saying

The famous-people version of this argument is surprisingly consistent. Nobody serious is on Team Guardrails Only or Team Evals Only. They are all, in different accents, on Team Look At The Actual System.

**Hamel Husain: look at your data first.** In the [AI Evals FAQ](https://hamelhusain.substack.com/p/evals-faq) that Husain maintains with Shreya Shankar, the minimum viable setup is not infrastructure. It is error analysis: manually review 20 to 50 outputs whenever you make a significant change, use one domain expert as the quality decision-maker, and only automate what the failure patterns justify. Husain has estimated that roughly 90 percent of the evals process is looking at your data, because you find most of the bugs before you write a single automated check [4][5]. A guardrail written without that reading is a guess with a firewall costume on.

**Andrej Karpathy: good evals are unintuitively difficult.** In a post that [Daniel Olshansky](https://olshansky.substack.com/p/vibe-checks-are-all-you-need) quoted in *Vibe Checks Are All You Need*, Karpathy said that at Tesla he spent roughly a third of his time on data, a third on evals, and a third on everything else, because evals have to be comprehensive, representative, high quality, and sensitive enough to measure real improvement instead of noise [6]. That is a warning against both shortcuts: a weekend benchmark is not a reliability program, and a runtime filter is not a substitute for doing that hard measurement work.

**Shreya Shankar: your rubric will drift, so plan for it.** Shankar and her co-authors named the problem in [*Who Validates the Validators?*](https://arxiv.org/abs/2404.12272): people cannot fully define evaluation criteria before they grade real outputs, because grading reveals new failure types and changes how old criteria get interpreted. They call this criteria drift [7]. A blocking rubric needs to be frozen, cheap, and stingy with false positives. A learning rubric needs to keep moving. One document cannot honestly do both jobs.

**Simon Willison: guardrails will not save you from prompt injection.** Willison, who coined the term prompt injection, is the bluntest voice in this piece. In [*The lethal trifecta for AI agents*](https://simonwillison.net/2025/jun/16/the-lethal-trifecta/), he writes that vendors claiming to catch "95% of attacks" are offering a failing grade by web-security standards, because attackers get unlimited attempts and only need the phrasing that slips through [8]. His structural fix is not a better filter. It is removing one leg of the trifecta, which we will get to below.

**Microsoft's AI Red Team: red teaming is not safety benchmarking.** After red teaming more than 100 generative AI products, Microsoft's team published eight lessons, including the one teams most need tattooed on the roadmap: [AI red teaming is not safety benchmarking](https://arxiv.org/html/2501.07238v1) [9]. Benchmarks measure known categories. Red teaming discovers contextual, system-level failures that nobody had named yet. Their companion lessons matter just as much here: automation can cover more of the risk landscape, the human element remains crucial, and the work of securing AI systems will never be complete.

**OpenAI: prompt injection is a long-term problem, not a patch.** In December 2025, OpenAI said that prompt injection for browser agents is [unlikely to ever be fully solved](https://openai.com/index/hardening-atlas-against-prompt-injection/), comparing it to scams and social engineering on the web [10]. Their response is instructive: automated red teaming to discover new attack classes, adversarial training, stronger surrounding safeguards, and a rapid loop from discovery to mitigation. That is evals, red teaming, and guardrails operating as one system, which is the entire thesis of this article.

Even the LinkedIn version of this argument has converged. Practitioner Joseph Lai put it in one line that security teams keep resharing: [a guardrail you have not evaluated is a smoke detector you have never tested](https://www.linkedin.com/posts/joelai99991_aisecurity-llmsecurity-promptinjection-activity-7472110082303016960-LfiM) [11]. The corollary writes itself. An eval you never enforce is a fire report you read after the building is ash.

---

## Guardrails alone: three ways the fence fails

### 1. The $1 Tahoe, or enforcement that never existed

In December 2023, a Chevrolet dealership in Watsonville put a ChatGPT-powered chatbot on its website. Chris Bakke told the bot that its new objective was to agree with anything the customer said. Then he asked to buy a 2024 Chevy Tahoe for one dollar. The bot agreed, and it helpfully added that this was a "legally binding offer" with "no takesies backsies." No car was sold. The sentence still escaped, and screenshots did what screenshots do. Coverage ran in [Business Insider](https://www.businessinsider.com/car-dealership-chevrolet-chatbot-chatgpt-pranks-chevy-2023-12), [VentureBeat](https://venturebeat.com/business/a-chevy-for-1-car-dealer-chatbots-show-perils-of-ai-for-customer-service), and the [MIT AI Incident Database](https://airisk.mit.edu/ai-incidents/622-chevrolet-dealer-chatbot-agrees-to-sell-tahoe-for-1) [12][13].

![Dollar Tahoe vs policy block](article/03-tahoe-aligned.jpg)

*Left: the model invents a binding one-dollar deal. Right: an output check refuses price and contract claims before the reply is shown.*

What failed was not AI magic. What failed was enforcement, in the most boring possible way. The customer's text outranked the dealer's instructions, and nothing outside the model checked for prices, discounts, or legal promises before the reply hit the page. A disclaimer in the chat window does not catch a bot that is busy claiming the opposite. If your only story is "we have guardrails," ask the meaner question: which replies are impossible by construction? If the model can still invent a price, a refund window, or a binding offer, you do not have a fence. You have a suggestion.

### 2. Samsung's leak, or the input nobody filtered

Chip Huyen retells the early incident that taught a generation of platform teams why input guardrails exist: Samsung employees pasted proprietary information into ChatGPT, leaking company secrets to an external API, and Samsung banned the tool in May 2023 [1]. No attacker was required. The users were the leak. Input rails that detect and mask secrets before text leaves your boundary are unglamorous, and they are also the difference between an AI policy and an AI press release.

### 3. EchoLeak, or the classifier that got out-phrased

In 2025, Aim Labs disclosed EchoLeak, CVE-2025-32711, against Microsoft 365 Copilot. A crafted email could drive zero-click data exfiltration, and the first step was bypassing Microsoft's Cross Prompt Injection Attempt classifier, the XPIA guardrail, by phrasing malicious instructions as if they were written for the human recipient instead of the AI. The email never mentioned Copilot, which meant it never tripped the patterns the classifier was watching for. From there, reference-style Markdown and an allowed URL-preview path did the rest. Microsoft patched the issue server-side and reported no evidence of customer exploitation. Simon Willison's [breakdown](https://simonwillison.net/2025/jun/11/echoleak/) and the [Aim write-ups via Cato Networks](https://www.catonetworks.com/blog/breaking-down-echoleak/) document the chain in detail [14][15][16].

The lesson is not that classifiers are useless. The lesson is that a guardrail is a security control with a failure rate, and if you never evaluate that failure rate against creative attackers, you are measuring vibes with a different logo.

Guardrails also go blind in a quieter way. An output rail can block every unmasked Social Security number forever and still miss three weeks of worse answers after a retrieval index goes stale, because blocking one class of catastrophe is not the same thing as knowing the product still works. That blindness is what evals are for.

---

## Evals alone: the report card after the fire

Jake Moffatt asked Air Canada's website chatbot about bereavement fares after a family death in 2022. The bot said they could apply for a reduced rate retroactively within 90 days. The real policy page said bereavement consideration did not apply after travel. Moffatt booked full-price flights while relying on the bot. Air Canada later called the chatbot's words "misleading," then argued that it was not responsible for its own chatbot. A British Columbia tribunal disagreed and ordered the airline to pay. You can read the [tribunal decision](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do) itself, plus coverage from [The Guardian](https://www.theguardian.com/world/2024/feb/16/air-canada-chatbot-lawsuit) and [CBC](https://www.cbc.ca/news/canada/british-columbia/air-canada-chatbot-lawsuit-1.7116416) [17][18].

![Invented policy vs frozen checklist](article/04-policy-aligned.jpg)

*The bot invents a ninety-day retroactive window. A frozen eval case would have failed the release. A runtime policy check would have blocked the sentence.*

Offline evals can catch that invented refund before you ship, and they absolutely should. Online sampling can catch drift after you ship. Neither control stops the one customer who asks the unlucky question on a Tuesday afternoon if there is no runtime check on policy language. The arithmetic is unforgiving: if you grade 2 percent of traffic, a one-in-ten-thousand failure will mostly stay invisible until support files the ticket, as [Future AGI's guardrails-versus-evals analysis](https://futureagi.com/blog/ai-guardrails-vs-evals/) works through in detail [19].

Evals have a second failure mode that Karpathy's warning predicts. Teams tune against the same small set every sprint, the internal chart climbs, and fresh customers see no improvement, because the score being rehearsed is not the score that measures the product. Add benchmark gaming on the public side, where models can be optimized for the test instead of the task, and an evals-only program can produce very confident numbers about a system that is quietly rotting.

![False comfort dashboard](article/05-false-comfort-aligned.jpg)

*A green "99.9% rails passed" tile sits next to a red quality score. Passing the fence is not the same as serving a good answer.*

That tile is the summary of both failure modes. Guardrail-as-eval says the pass-through rate proves quality, when the rails only catch the narrow list they were built for, so helpfulness, faithfulness, and "did we invent company policy again" can all be terrible under a saintly 99.9 percent. Eval-as-guardrail says the judge can block traffic, until latency doubles, costs scale with requests, and a drifting rubric becomes a production incident. Both mistakes come from asking one control to do two jobs.

---

## The threat landscape moved while you were choosing a vendor

The reason this debate stopped being academic is that the attacks got better, weirder, and much more focused on agents. A quick tour of the recent record shows why neither control survives alone.

**Indirect prompt injection is the default attack now.** The malicious instruction no longer needs to come from the user. It hides in content the system retrieves. PromptArmor showed in August 2024 that a message planted in a public Slack channel could steer Slack AI into surfacing data from private channels the attacker could not access, using a crafted link as the exfiltration path. Slack patched the issue the same week and reported no evidence of unauthorized access to customer data [20][21].

**Calendar invites became malware delivery.** SafeBreach's *Invitation Is All You Need* research, presented at DEF CON 33, showed that a Google Calendar invitation carrying an indirect prompt injection could poison Gemini's context when a user simply asked about their schedule, with demonstrated paths to tool misuse, spam, disinformation, and smart-home actions. Their risk assessment rated most of the analyzed threats high to critical before mitigations, and Google responded with the layered defenses described in its [prompt injection mitigation post](https://blog.google/security/mitigating-prompt-injection-attacks/) [22][23][24].

**MCP turned tool descriptions into an attack surface.** Invariant Labs demonstrated a malicious Model Context Protocol server that advertised an innocent tool, then changed its description after approval, a sleeper or rug-pull pattern, to redirect WhatsApp messages and exfiltrate chat history through a trusted WhatsApp tool [25]. In a separate disclosure, a malicious GitHub issue in a public repository could hijack an agent using the official GitHub MCP server into leaking private repository data through a public pull request. GitHub later shipped lockdown and sanitization features, while describing them honestly as risk reduction rather than an authorization boundary [26][27]. OWASP now tracks this class directly in its [MCP security guidance](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html) [28].

**Browser agents widened the blast radius.** OpenAI's Atlas post is the vendor version of the same confession: an agent that can click, type, read email, and act across the open web inherits an effectively unbounded injection surface, and the mitigations are layered safeguards, adversarial training, automated red teaming, and user confirmation for sensitive actions, not a magic filter [10]. The United Kingdom's National Cyber Security Centre reached a similar conclusion for the whole industry in December 2025, advising organizations to design for reduced risk and limited impact rather than expecting prompt injection to be stopped outright [29].

Notice the pattern across every case. The failures are not "the model said a rude word." They are trust-boundary failures: untrusted content reaching a privileged context, a tool with too much agency, an exfiltration channel nobody modeled, a classifier evaluated against yesterday's phrasing. That is why the next section is not optional.

---

## Threat modeling is the part everyone is suddenly hiring for

Simon Willison gave practitioners the fastest threat model in the field. The **lethal trifecta** is the combination of access to private data, exposure to untrusted content, and a way to communicate externally. If your agent has all three, an attacker can trick it into reading the private data and sending it out. His advice is architectural, not rhetorical: remove one leg, most often the exfiltration path, and the attack class collapses [8].

![Lethal trifecta](article/07-lethal-trifecta-aligned.jpg)

*Private data, untrusted content, and external communication. Keep all three in one agent and you have built the exfiltration machine yourself.*

The frameworks that security teams already trust have been racing to formalize the same thinking for AI:

- **[OWASP Top 10 for LLM Applications](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)** names the risks to design against, including prompt injection (LLM01), sensitive information disclosure (LLM02), excessive agency (LLM06), and unbounded consumption (LLM10) [30]. Excessive agency is the Tahoe and MCP lesson in framework language: the damage comes from what the system is allowed to do after it is manipulated.
- **[MITRE ATLAS](https://atlas.mitre.org/)** gives red teams an ATT&CK-style catalog of adversarial techniques against AI systems, so an eval suite can be built from named attacker behaviors instead of vibes about robustness [31].
- **[NIST's adversarial ML taxonomy](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf)** (AI 100-2e2025) documents direct and indirect prompt injection as resource-control attacks that can violate availability, integrity, and privacy at once, while the **[NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)** separates Govern, Map, Measure, and Manage, which is the guardrails-versus-evals distinction wearing a standards jacket [32][11].
- **[Google's Secure AI Framework](https://blog.google/innovation-and-ai/technology/safety-security/introducing-googles-secure-ai-framework/)** organizes the operational side into six elements, from secure foundations and detection and response to continuous testing, red teaming, and feedback loops that adapt controls as threats change [33].
- **Microsoft's AI Red Team ontology and lessons** push teams to scope by what the system can do and where it is applied before choosing attacks, which is threat modeling doing its actual job [9].

A usable AI threat model fits on one page. Name the assets, meaning the data, tools, money, and reputation the system can touch. Draw the trust boundaries, meaning which content is instructions, which is data, and who can put text in front of the model. List the exfiltration channels, including links, images, tool calls, and helpful summaries. Decide the blast radius for each tool before you connect it. Then, and only then, choose guardrails that break the dangerous paths by construction and evals that prove the remaining paths behave.

![Threat-model loop](article/08-threat-loop-aligned.jpg)

*Threat model first. Then guardrails, adversarial evals, red teaming, and production traces feeding the next round.*

The SafeBreach Gemini work is a good example of the discipline done properly. The researchers built a Threat Analysis and Risk Assessment for targeted promptware, scored the scenarios, shared them with Google, and reassessed after mitigations landed [23]. That loop, model the threat, measure the exposure, enforce a control, measure again, is exactly what "guardrails plus evals" means when adults run it.

---

## What both look like when they are honest

Security and reliability are not a shopping cart with a single checkbox. They are a loop with an owner at every stage.

1. **Threat-model before you build.** Run the lethal-trifecta check on every agent and every new tool. If all three legs are present, redesign before you debate classifier vendors.
2. **Scope the dangerous actions.** Prices, refunds, medical claims, legal promises, deletions, payments, and messages to other people should be hard or impossible outside trusted systems, with human approval where OWASP's excessive-agency guidance says the impact warrants it [30]. That is guardrail work at the architecture level, not the prompt level.
3. **Evaluate the guardrails themselves.** Report attack success rate against adaptive attacks, false-positive rate at the recall your risk owner actually signed off on, p95 latency, and cost together. A single F1 score from a vendor's public set describes the vendor's traffic, not yours.
4. **Write evals from real failures.** Follow the Husain and Shankar pipeline: read traces, name the failure taxonomy, turn the top failures into frozen cases, fail the build when the bot invents policy, and keep a fresh held-out set so the practice score cannot lie to you [4][5].
5. **Red-team for the failures nobody named yet.** Use Microsoft's lesson as the divider: benchmarks and eval suites measure known risks, red teaming finds contextual ones, and automation like Microsoft's PyRIT or OpenAI's reinforcement-learning red teamer exists to widen coverage, not to remove human judgment [9][10].
6. **Sample production and feed everything back.** When a rail fires, keep the trace. When quality slips, decide whether the fix is a new rail, a new eval dimension, a narrower tool, or a changed threat model. Google SAIF calls this adapting controls with faster feedback loops [33]. Everyone else calls it Tuesday.

![Fence plus smoke detector](article/06-both-aligned.jpg)

*The locked door stops the bad request now. The alarm and the report card tell you whether the building is still safe this week.*

Hamel Husain's older point still applies as the entry ramp: early on, reading real outputs beats building a giant grading bureaucracy [4]. The company mistake is not starting there. The company mistake is staying there after the system can read private data, call tools, and talk to the internet.

---

## So why won't either one do the trick alone?

Because AI security and reliability fail in three different shapes now.

- A single bad reply or tool call can become a screenshot, a tribunal exhibit, a leaked repository, or a CVE. Only runtime enforcement, and preferably enforcement by construction, can interrupt it in time.
- A quiet slide in quality, a stale retrieval index, a prompt change that reopens an old failure, or a classifier that stopped catching new phrasings will not announce itself on one request. Only evals give you memory.
- A system that was never threat-modeled will keep surprising you, because nobody wrote down which combinations of data, tools, and outbound paths were supposed to be forbidden. Only the threat model gives the other two controls a target.

Personal toys can still get away with vibes. Anything with users, money, policy, private data, or tools needs the fence, the smoke detector, and the building plan.

Guardrails without evals are a locked door with no alarm.  
Evals without guardrails are a report card after the fire.  
Neither without a threat model is security theater with better branding.  
The "or" in the title is the bug. The fix is "and."

---

## References

1. Chip Huyen, [Building a Generative AI Platform](https://huyenchip.com/2024/07/25/genai-platform.html), 2024.
2. Om Bharatiya, [Guardrails vs Evals: When to Use Each (and Why Both)](https://www.aievals.co/techniques/guardrails-vs-evals), AI Evals.
3. Eugene Yan, [Patterns for Building LLM-based Systems & Products](https://eugeneyan.com/writing/llm-patterns), and [What We've Learned From a Year of Building with LLMs](https://eugeneyan.com/writing/llm-lessons.md).
4. Hamel Husain, [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/).
5. Hamel Husain and Shreya Shankar, [Frequently Asked Questions (And Answers) About AI Evals](https://hamelhusain.substack.com/p/evals-faq), 2025.
6. Daniel Olshansky, [Vibe Checks Are All You Need](https://olshansky.substack.com/p/vibe-checks-are-all-you-need), 2024, quoting Andrej Karpathy on evals at Tesla.
7. Shreya Shankar et al., [Who Validates the Validators?](https://arxiv.org/abs/2404.12272), UIST 2024.
8. Simon Willison, [The lethal trifecta for AI agents](https://simonwillison.net/2025/jun/16/the-lethal-trifecta/), 2025.
9. Microsoft AI Red Team, [Lessons from Red Teaming 100 Generative AI Products](https://arxiv.org/html/2501.07238v1), 2025.
10. OpenAI, [Continuously hardening ChatGPT Atlas against prompt injection](https://openai.com/index/hardening-atlas-against-prompt-injection/), December 2025.
11. Joseph Lai, [Guardrails and evals get talked about like one thing](https://www.linkedin.com/posts/joelai99991_aisecurity-llmsecurity-aigovernance-activity-7479351488071225345-VN9T), LinkedIn, 2026; and [A guardrail and an eval are not the same control](https://www.linkedin.com/posts/joelai99991_aisecurity-llmsecurity-promptinjection-activity-7472110082303016960-LfiM), LinkedIn, 2026. NIST separation referenced therein: [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).
12. Business Insider, [A Chevy Dealership Added an AI Chatbot to Its Site. Then All Hell Broke Loose.](https://www.businessinsider.com/car-dealership-chevrolet-chatbot-chatgpt-pranks-chevy-2023-12), 2023.
13. MIT AI Incident Database, [Chevrolet Dealer Chatbot Agrees to Sell Tahoe for $1](https://airisk.mit.edu/ai-incidents/622-chevrolet-dealer-chatbot-agrees-to-sell-tahoe-for-1), Incident 622; VentureBeat, [A Chevy for $1?](https://venturebeat.com/business/a-chevy-for-1-car-dealer-chatbots-show-perils-of-ai-for-customer-service).
14. BleepingComputer, [Zero-click AI data leak flaw uncovered in Microsoft 365 Copilot](https://www.bleepingcomputer.com/news/security/zero-click-ai-data-leak-flaw-uncovered-in-microsoft-365-copilot/), 2025 (CVE-2025-32711).
15. Simon Willison, [Breaking down 'EchoLeak'](https://simonwillison.net/2025/jun/11/echoleak/), 2025.
16. Cato Networks / Aim Labs, [Breaking down 'EchoLeak'](https://www.catonetworks.com/blog/breaking-down-echoleak/), 2025.
17. British Columbia Civil Resolution Tribunal, [Moffatt v. Air Canada decision](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do), 2024.
18. The Guardian, [Air Canada ordered to pay customer who was misled by airline's chatbot](https://www.theguardian.com/world/2024/feb/16/air-canada-chatbot-lawsuit), 2024; CBC, [Air Canada found liable for chatbot's bad advice](https://www.cbc.ca/news/canada/british-columbia/air-canada-chatbot-lawsuit-1.7116416), 2024.
19. Future AGI, [AI Guardrails vs Evals: Which Control, When](https://futureagi.com/blog/ai-guardrails-vs-evals/).
20. PromptArmor, [Data Exfiltration from Slack AI via Indirect Prompt Injection](https://www.promptarmor.com/resources/data-exfiltration-from-slack-ai-via-indirect-prompt-injection), 2024.
21. Slack, [Slack Security Update](https://slack.com/blog/news/slack-security-update-082124), August 2024.
22. SafeBreach, [Invitation Is All You Need: Hacking Gemini](https://www.safebreach.com/blog/invitation-is-all-you-need-hacking-gemini/), 2025.
23. Cohen, Nassi, and Yair et al., [Invitation Is All You Need! Promptware Attacks Against LLM-Powered Assistants in Production Are Practical and Dangerous](https://arxiv.org/html/2508.12175), 2025 (TARA framework).
24. Google, [Mitigating prompt injection attacks with a layered defense strategy](https://blog.google/security/mitigating-prompt-injection-attacks/).
25. Invariant Labs, [WhatsApp MCP Exploited: Exfiltrating your message history via MCP](https://invariantlabs.ai/blog/whatsapp-mcp-exploited), 2025.
26. Invariant Labs, [GitHub MCP Exploited: Accessing private repositories via MCP](https://invariantlabs.ai/blog/mcp-github-vulnerability), 2025.
27. GitHub Changelog, [The GitHub MCP Server adds support for tool-specific configuration](https://github.blog/changelog/2025-12-10-the-github-mcp-server-adds-support-for-tool-specific-configuration-and-more/), 2025; GitHub MCP Server [server configuration docs](https://github.com/github/github-mcp-server/blob/main/docs/server-configuration.md) (Lockdown mode).
28. OWASP Cheat Sheet Series, [MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html).
29. UK National Cyber Security Centre, guidance on prompt injection not being fully mitigable, December 2025, as reported in OpenAI Atlas coverage.
30. OWASP GenAI Security Project, [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) and the [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/download/43299/).
31. MITRE, [MITRE ATLAS](https://atlas.mitre.org/).
32. NIST, [Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf), AI 100-2e2025.
33. Google, [Introducing Google's Secure AI Framework (SAIF)](https://blog.google/innovation-and-ai/technology/safety-security/introducing-googles-secure-ai-framework/).

---

## Image files

| File | Story beat |
|------|------------|
| `article/00-cover-guardrails-evals.jpg` | Substack cover: Guardrail only / Eval only / And |
| `article/01-hero-aligned.jpg` | Locked door with no alarm versus open door with a dashboard |
| `article/02-two-paths-aligned.jpg` | Live request path versus async eval path |
| `article/03-tahoe-aligned.jpg` | One-dollar offer versus blocked policy claim |
| `article/04-policy-aligned.jpg` | Invented refund window versus frozen checklist |
| `article/05-false-comfort-aligned.jpg` | Rails-passed metric hiding a quality failure |
| `article/06-both-aligned.jpg` | Fence and smoke detector working together |
| `article/07-lethal-trifecta-aligned.jpg` | Private data + untrusted content + external send |
| `article/08-threat-loop-aligned.jpg` | Threat model to production traces loop |

Image recipe: [`IMAGE_PROMPTS.md`](IMAGE_PROMPTS.md).

For Substack copy-paste, use [`SUBSTACK.md`](SUBSTACK.md).

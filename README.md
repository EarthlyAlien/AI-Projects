# AI Projects

Substack-ready articles on AI product reliability and security.

## Taming the Stochastic Parrot

*Why You Need Threat Models, Evals, and Guardrails*

Guardrails sit on the live request path to stop bad replies and unauthorized tool calls in real time. Evals grade behavior across test suites and sampled production traces so you catch silent drift, bypassed filters, and over-blocking. Once agents get tools and private data, threat modeling anchors both controls. This essay walks through real-world incidents and security disclosures — from the $1 Chevy Tahoe and Air Canada's bereavement fare ruling to EchoLeak, Gemini calendar injections, GitHub MCP, and ServiceNow's Email Response agent — to show why half the stack fails on its own.

- **Article (repo):** [guardrails/ARTICLE.md](guardrails/ARTICLE.md)
- **Substack paste file:** [guardrails/SUBSTACK.md](guardrails/SUBSTACK.md) — copy the title, subtitle, and body into their respective fields; upload images where marked
- **Images:** [guardrails/article/](guardrails/article/) — cover plus eight 16:9 AI editorial panels
- **Image recipe:** [guardrails/IMAGE_PROMPTS.md](guardrails/IMAGE_PROMPTS.md)

| Image | Beat |
|-------|------|
| `00-cover-guardrails-evals.jpg` | Cover: `Taming the Stochastic Parrot` (padlock ≠ smoke detector) |
| `01-hero-aligned.jpg` | Guardrails only (locked door, no alarm) vs Evals only (open door, neat report) |
| `02-two-paths-aligned.jpg` | Live request path vs asynchronous eval path |
| `03-tahoe-aligned.jpg` | Output policy checks: unchecked $1 deal vs blocked price claim |
| `05-false-comfort-aligned.jpg` | Illustrative false comfort: 99.9% rails passed vs 61% quality score |
| `04-policy-aligned.jpg` | Invented 90-day refund window vs frozen real-policy checklist |
| `07-lethal-trifecta-aligned.jpg` | The lethal trifecta Venn diagram (private data, untrusted content, external send) |
| `08-threat-loop-aligned.jpg` | AI threat-model feedback loop |
| `06-both-aligned.jpg` | Threat model + guardrails + continuous evals working together |

## The Irony of Clinical Automation

*Tools take the easy cases off a clinician's day and write more of the medical record. Both changes arrive in the same shift.*

Rule-out tools and scribes take the routine cases. The hard ones stay, and more of the chart those decisions sit on is machine-written. Bainbridge's 1983 ironies of automation frame the pattern; the chest X-ray counts in the essay are made up and labeled as such.

- **Article (repo):** [healthcare/ARTICLE.md](healthcare/ARTICLE.md)
- **Substack paste file:** [healthcare/SUBSTACK.md](healthcare/SUBSTACK.md) — copy from PASTE START, upload images where marked
- **Images:** [healthcare/article/](healthcare/article/) — cover plus three 16:9 panels
- **Image recipe:** [healthcare/IMAGE_PROMPTS.md](healthcare/IMAGE_PROMPTS.md)

| Image | Beat |
|-------|------|
| `00-cover-clinical-irony.jpg` | Thin folder of hard cases, tall stack of machine-written pages |
| `01-puts-back-aligned.jpg` | Work taken off versus work put back |
| `02-the-pile-aligned.jpg` | 1,000 studies to 400: same real findings, larger share |
| `03-chart-layers-aligned.jpg` | A "possible" carried through summaries into training data |

## License

See [LICENSE](LICENSE).

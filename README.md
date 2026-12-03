# AI Projects

Substack-ready articles on AI product reliability and security.

## A Lock Is Not a Smoke Detector

*Why guardrails or evals alone won't give you AI security and reliability*

Guardrails sit on the live request path to stop bad replies and unauthorized tool calls in real time. Evals grade behavior across test suites and sampled production traces so you catch silent drift, bypassed filters, and over-blocking. Once agents get tools and private data, threat modeling anchors both controls. This essay walks through real-world incidents and security disclosures — from the $1 Chevy Tahoe and Air Canada's bereavement fare ruling to EchoLeak, Gemini calendar injections, GitHub MCP, and ServiceNow's Email Response agent — to show why half the stack fails on its own.

- **Article (repo):** [guardrails/ARTICLE.md](guardrails/ARTICLE.md)
- **Substack paste file:** [guardrails/SUBSTACK.md](guardrails/SUBSTACK.md) — copy the title, subtitle, and body into their respective fields; upload images where marked
- **Images:** [guardrails/article/](guardrails/article/) — cover plus eight 16:9 AI editorial panels
- **Image recipe:** [guardrails/IMAGE_PROMPTS.md](guardrails/IMAGE_PROMPTS.md)

| Image | Beat |
|-------|------|
| `00-cover-guardrails-evals.jpg` | Cover: `A Lock Is Not a Smoke Detector` (padlock ≠ smoke detector) |
| `01-hero-aligned.jpg` | Guardrails only (locked door, no alarm) vs Evals only (open door, neat report) |
| `02-two-paths-aligned.jpg` | Live request path vs asynchronous eval path |
| `03-tahoe-aligned.jpg` | Output policy checks: unchecked $1 deal vs blocked price claim |
| `05-false-comfort-aligned.jpg` | Illustrative false comfort: 99.9% rails passed vs 61% quality score |
| `04-policy-aligned.jpg` | Invented 90-day refund window vs frozen real-policy checklist |
| `07-lethal-trifecta-aligned.jpg` | The lethal trifecta Venn diagram (private data, untrusted content, external send) |
| `08-threat-loop-aligned.jpg` | AI threat-model feedback loop |
| `06-both-aligned.jpg` | Threat model + guardrails + continuous evals working together |

## License

See [LICENSE](LICENSE).

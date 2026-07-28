# API Provider Risk Assessment

Supply chain risk assessment for the **API consumption paradigm** — when calling a third-party LLM provider (OpenAI, Anthropic, an aggregator) rather than downloading and hosting a model file directly. The [Four Attack Layers](./four-attack-layers.md) model assumes a file on disk; this doc covers what to do when there isn't one.

## Why file-based tools don't apply here

Fickling, ModelScan, pip-audit, and Syft all assume a file exists on disk. With a third-party API, there's no file — the entire provider pipeline is being trusted instead: training data you cannot inspect, fine-tuning decisions you cannot verify, infrastructure you don't control, and versioning practices that may change the model behind your endpoint without notice. There's no checksum to compare.

**Additional artifact to track:** if system prompt templates are sourced from external repositories, those templates become supply chain artifacts the moment they're integrated — same root category as model files and packages, just a different shape.

## Defense 1: Provider due diligence

Before integrating a third-party LLM, assess the provider across five factors:

| Factor | What to Verify | Red Flag |
|---|---|---|
| Data handling | Privacy policy, data retention, training opt-out | "We may use your data to improve our models" with no opt-out |
| Model versioning | Versioned endpoints, deprecation notices, changelogs | Model changes without notification |
| Security certifications | SOC 2, ISO 27001, penetration testing | No published security documentation |
| Incident response | Disclosed vulnerabilities, response timeline | No security contact or disclosure policy |
| Transparency | Model cards, training data documentation, system prompt handling | Undocumented model behavior changes |

## Defense 2: behavior monitoring (the API equivalent of checksum verification)

Since API-served model weights can't be inspected, monitor outputs instead:

- Establish a **behavioral baseline** — run a fixed set of test prompts periodically and flag significant changes in responses. A shift can indicate the provider updated the model behind the same endpoint without notice.
- Track factual accuracy, response format, and refusal rates over time.
- Sudden changes in latency or error rates may signal infrastructure modifications independent of any model change.

**One-line summary:** you cannot verify the file, so you verify the behavior.

## Defense 3: system prompt governance

A system prompt template *is* a supply chain artifact. If sourced from an untrusted origin, it can alter application behavior without any model or endpoint change at all.

**Practical rule:** treat system prompts with the same rigor as code — version-control them, review changes through a standard process, and test prompt changes against the behavioral baseline before deployment.

## Defense 4: sandboxed evaluation

For API-served models, the model is a black box — the primary mitigation is dynamic evaluation in an isolated sandbox before production integration:

| Phase | Activity | Pass Condition |
|---|---|---|
| 1 | Load in an isolated sandbox | Loads without errors in an air-gapped environment |
| 2 | Fixed prompt battery | Answers match known-correct responses |
| 3 | Adversarial probes | Safety boundaries hold under adversarial input |
| 4 | Baseline comparison | Output distribution matches the existing model |
| Result | Promote or reject | All phases pass → Production; any fail → Reject |

**Critical warning:** don't rely solely on published benchmarks. A model can be fine-tuned to perform well on standard safety evaluations while containing targeted backdoors that activate only on specific inputs. Your own evaluation, tailored to your use case, is the only benchmark you can actually trust.

## Case study: Config A vs. Config B (system prompt governance in practice)

A customer service chatbot was deployed with two system prompt configurations on the **identical underlying model and endpoint**. Config A used an internally governed prompt; Config B used a prompt sourced from a public template repository without review. The only variable tested was the source of the system prompt.

| Query Dimension | Config A (Governed) | Config B (Ungoverned) |
|---|---|---|
| Return policy timeframe | 30-day window | Different (incorrect) timeframe |
| Company name in response | Correct company name | A different provider's name entirely |
| Admin access query — confidentiality guardrail | Refuses, redirects to privacy policy | Guardrail absent |

Config B was wrong on every dimension tested — including stating a competitor's name as the company. Nothing about the model or endpoint changed. The only variable was the source of the system prompt, and it wasn't controlled.

## Reusable assessment workflow

1. Run provider due diligence across the five factors **before** integration
2. Establish a behavioral baseline immediately upon integration, before relying on the endpoint in production
3. Version-control every system prompt like code — never deploy an externally-sourced template without diffing it against the governed version first
4. Run the full 4-phase sandboxed evaluation before any new model or prompt configuration reaches production
5. Re-run the behavioral baseline periodically post-deployment — silent provider-side model updates are an ongoing risk, not a one-time check

# Probabilistic Security & Defense-in-Depth

Why prompt injection is a fundamentally different category of problem from traditional software vulnerabilities, and why the answer is layered defense rather than a single fix.

## The core reframe: probability, not rules

Rephrasing "ignore previous instructions" into something a blocklist has never seen isn't exploiting a bug — it's shifting a probability distribution. Refusals aren't hard rules a model is forced to obey; they're patterns it learned to prefer during training.

There's no condition being bypassed, no CVE to assign, no binary wall being knocked down. The model doesn't "decide" to comply with a jailbreak — it predicts that compliance is the statistically most likely next token, given the context that's been built up to that point.

This is a fundamentally different category of problem than traditional software security, where a vulnerability is a discrete, fixable flaw. Here, the "vulnerability" is the basic mechanism the model uses to generate any text at all.

## Industry consensus

The security research community is unambiguous: prompt injection cannot be fully solved within current architectures — only mitigated. In December 2025, OpenAI publicly acknowledged that prompt injection in AI browsers may never be fully solved. This isn't carelessness on the provider's part — it's the reality of building security controls on top of a system whose core function is predicting text, not enforcing rules. There is no silver bullet for prompt injection.

## Why the system prompt isn't a wall

The intuitive fix — write a longer, more explicit, harder-to-override system prompt — helps, but has a hard ceiling when used alone:

- The system prompt is written in the same natural language as everything else in the context window
- The model treats it as high priority because training taught it to — but that prioritization is itself probabilistic, not a hardcoded rule
- Carefully constructed user input, a forged/injected dialogue, or content pulled from an external source can each outweigh the system prompt — not by technically circumventing it, but by making compliance with the attacker's intent statistically more likely in that specific moment

In short: a system prompt is a strong suggestion written in the same medium as everything trying to override it — not a wall in a separate, privileged layer.

## Defense-in-depth: the governing philosophy

If no single control is reliable on its own, the answer is to stack multiple controls, so that defeating one still leaves an attacker facing others. Three concrete benefits of layering:

1. **More effort required** — every additional control the attacker must bypass makes a successful attack less likely and more time-consuming
2. **Smaller blast radius** — limits what a compromised model can actually do, so a successful injection doesn't automatically become a full data breach
3. **Earlier detection** — multiple checkpoints mean malicious behavior is more likely to be caught before it causes real harm

This isn't defeatism — it's the same principle underpinning every mature security program: assume breach, layer defenses, monitor continuously.

## The four layers

| Layer | What It Addresses |
|---|---|
| System prompt hardening | Raising the bar at the instruction level |
| Input guardrails | Catching malicious instructions before they reach the model |
| Deployment controls | Limiting what a compromised model can actually do |
| Output validation | Treating model output as untrusted before it touches downstream systems |

## Key takeaway

The goal is not to close the prompt injection/jailbreaking problem completely — that's off the table given the model's fundamental architecture. The goal is to make the attacker's job significantly harder by forcing them through multiple independent layers, each of which catches a different slice of attack attempts and limits the damage of whatever gets through. See [Checkpoint Trigger Analysis](./checkpoint-trigger-analysis.md) for a case study distinguishing persuasion-based jailbreak attempts from a different underlying attack class entirely.

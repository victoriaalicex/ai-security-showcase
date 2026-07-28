# Layered Supply Chain Attack — When Vectors Combine

A case study applying the [Four Attack Layers](./four-attack-layers.md) model to a single realistic campaign, showing why layered defense — not any single control — is what actually stops a determined attacker.

## Core principle

Malicious serialization, dependency confusion, and repository manipulation rarely appear alone. In this case, all three were deployed simultaneously — not because the attacker needed all three to succeed, but for **redundancy**: if one vector is blocked, another is already in place, independently capable of achieving the same goal.

## Timeline

| Week | Event |
|---|---|
| Week 1 | Attacker registers a fake trusted-looking organization on Hugging Face and uploads a backdoored model with a pickle payload. Simultaneously publishes a lookalike package to PyPI to intercept the target's internal package name. |
| Week 2 | An engineer downloads the model as a replacement in a code review pipeline. `pickle.load()` fires silently on first load; a C2 beacon connects to an external domain. |
| Week 3 | A routine `pip install -r requirements.txt` pulls the attacker's PyPI package — a second foothold established independently of the model file. |
| Detection | SOC automated alert flags repeated outbound HTTPS connections to an unrecognized domain. |

## Three vectors, one goal

| Vector | Mechanism | Purpose | Maps to Layer |
|---|---|---|---|
| Pickle payload | `__reduce__` calling `os.system` | Primary entry: executes on model load | Model Layer |
| Dependency confusion | Lookalike package published to public index | Backup entry: executes on `pip install` | Dependency Layer |
| Repository manipulation | Fake trusted organization | Social engineering: builds trust for the download | Infrastructure Layer |

Even if one vector fails (e.g. the model loader blocks code execution), another may succeed (e.g. the dependency confusion package installs and executes regardless). The two technical vectors function as true redundancy, while repository manipulation isn't a separate code-execution path at all — it's the social-engineering layer that makes the victim willing to pull in the other two in the first place.

## Why this matters for defense

Supply chain attacks are effective because they offer attackers multiple independent paths to compromise. Defending against one vector is not enough:

- A team that **only scans model files for pickle exploits** (Model Layer) would have stopped the Week 2 beacon, but the Week 3 dependency confusion install would have succeeded regardless — independent of whether the model-layer defense worked.
- A team that **only audits `requirements.txt` files** (Dependency Layer) would have caught Week 3, but the Week 2 model-load compromise would have already happened first.
- **Repository manipulation** isn't stopped by either technical control — it's a trust/verification problem requiring organization verification and model card scrutiny, not a scanning tool.

## Key takeaway

The defining feature of a layered supply chain attack isn't sophistication in any single vector — each individual technique here was already well understood in isolation. The sophistication is in deploying them together, so that blocking any one doesn't actually stop the compromise. This is the supply-chain equivalent of defense-in-depth, viewed from the attacker's side: just as a defender stacks controls because no single one is reliable, a sophisticated attacker stacks vectors because no single one is guaranteed to land.

# AI System Reconnaissance — Attack Surface Mapping

Translating hands-on AI/ML recon activity into MITRE ATLAS's standardized technique vocabulary — the step that turns ad-hoc "I scanned this and found that" into language a SOC, IR team, or threat intel report would actually use.

## What is MITRE ATLAS?

ATLAS (Adversarial Threat Landscape for Artificial-Intelligence Systems) is MITRE's framework for cataloging real-world adversary behavior against AI/ML systems — structurally the same idea as MITRE ATT&CK (tactics → techniques → sub-techniques), purpose-built for AI/ML instead of traditional IT.

As of late 2025: 15 tactics, 66 techniques, 46 sub-techniques. A tactic is the *why* (e.g. Reconnaissance); a technique is the *how* (e.g. Active Scanning). This lets a defender say "this activity is AML.T0006" instead of describing raw behavior in prose every time.

## Attack surface → ATLAS mapping

| Recon Activity | ATLAS ID | Technique |
|---|---|---|
| Port scanning for AI services, probing endpoints | AML.T0006 | Active Scanning |
| Locating model registries and training artifacts via unsecured APIs | AML.T0007 | Discover ML Artifacts |
| Finding exposed HF tokens and poisoned dependencies | AML.T0010 | ML Supply Chain Compromise |
| Enumerating LLM configurations and API compatibility | AML.T0014 | Discover ML Model Family |
| All of the above, collectively | AML.TA0002 | Reconnaissance (tactic) |

## Why each mapping makes sense

**AML.T0006 — Active Scanning.** Covers port scanning and endpoint probing (nmap, `curl -v`, gRPC reflection) against AI infrastructure — MLflow, Triton, TorchServe ports. Structurally the same action as scanning any network service, just aimed at AI infrastructure instead of generic IT assets.

**AML.T0007 — Discover ML Artifacts.** Covers locating model registries and training artifacts through unsecured APIs. The distinction from T0006: scanning finds that a service *exists*; this technique covers pulling structured ML-specific data out of it once found.

**AML.T0010 — ML Supply Chain Compromise.** Covers dependency confusion and model-source poisoning — exposed Hugging Face tokens, typosquatted packages, compromised model download sources. Notably the one technique here that isn't pure reconnaissance in spirit: finding the exposure is recon, but ATLAS treats supply chain risk as a single end-to-end technique rather than splitting "find it" from "exploit it."

**AML.T0014 — Discover ML Model Family.** Covers using API response signatures and error messages to determine not just *that* a model exists, but *which* model family/serving framework is running — e.g. converging on NVIDIA Triton Inference Server through layered fingerprinting methods.

**AML.TA0002 — Reconnaissance.** The umbrella tactic tying T0006, T0007, T0010, and T0014 together — the first stage of the ATLAS kill chain, mirroring ATT&CK's own Reconnaissance tactic.

## Key takeaway

This reframing is what turns recon practice into something usable in real detection engineering work — a detection rule or alert can cite "suspected AML.T0006 activity against ML inference endpoints" rather than describing the raw behavior from scratch each time.

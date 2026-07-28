# AI Supply Chain — The Four Attack Layers

Attack surface model for the **download paradigm** — the four distinct layers where an attacker can strike when a model file crosses a trust boundary and runs on your own infrastructure. (API-specific attack vectors like silent model updates or provider key compromise are a separate surface, covered in [API Provider Assessment](./api-provider-assessment.md).)

**Key framing:** a sophisticated attacker does not need to own the entire chain — just one checkpoint. Every stop on the supply chain route is a potential interception point.

![Attack Vector Chart](../assets/attack_vector_chart.png)

## The four layers

| Layer | What It Covers | Attack Examples |
|---|---|---|
| **1. Model Layer** | The model file itself | Serialization-level (malicious pickle code executing on load), architecture-level (malicious logic embedded in layers, runs every prediction), weights-level (subtly altered learned values) |
| **2. Dependency Layer** | Packages/libraries the ML project relies on | Dependency confusion, typosquatting, malicious packages with professional-looking descriptions |
| **3. Data Layer** | Training data itself | Poisoning a small fraction of training data to introduce a reliable backdoor without affecting clean-data accuracy |
| **4. Infrastructure Layer** | Systems hosting/distributing/managing AI artifacts | Compromised repository accounts, malicious CI/CD pipeline injections, stolen maintainer credentials |

## Layer 1 deep dive: model layer attack taxonomy

The model layer is the most distinctive part of the AI attack surface — it has no direct equivalent in traditional software supply chain security. Three sub-levels exist, and each requires a different defense:

| Sub-Level | Where the Attack Lives | When It Triggers | Defense |
|---|---|---|---|
| Serialization-level | Code hidden in the file format itself | Executes at load() — one-time trigger | Eliminated by stripping executable code / using non-pickle formats (`.safetensors`) |
| Architecture-level | Malicious logic in the model's layers | Executes on every prediction — ongoing | NOT addressed by stripping serialization code — requires architecture inspection |
| Weights-level | Learned parameter values subtly altered | Misbehaves only on specific trigger inputs | NOT addressed by stripping serialization code — requires weight/behavioral analysis |

**Key insight:** stripping executable code from a model file eliminates serialization-level attacks but leaves architecture-level and weights-level attacks completely untouched. Effective defense requires inspection at every level, not just a pickle scan.

## Layer 2: the dependency layer

- **Dependency confusion** — an internal package name never registered publicly gets claimed by an attacker on the public package index
- **Typosquatting** — a malicious package published under a name visually similar to a legitimate, popular one
- **Malicious packages with professional-looking descriptions** — social-engineering the package listing itself to look trustworthy enough that a developer installs it without scrutiny

## Layer 3: the data layer

Poisoning training data is difficult to detect by design — a successfully poisoned model can still perform well on all normal evaluation metrics.

- Replacing as little as **0.1%** of a training dataset with crafted samples can introduce a reliable backdoor without measurably affecting accuracy on clean data
- For denial-of-service objectives specifically, the effective threshold drops as low as **0.001%**

## Layer 4: the infrastructure layer

- Gaining access to model or package repositories directly
- Injecting malicious steps into CI/CD build pipelines
- Stealing maintainer credentials to push malicious updates under a trusted, verified identity — arguably the most dangerous variant, since downstream users have no reason to distrust an update coming from an account they already trust

## The compounding effect

These layers don't exist in isolation — a sophisticated attacker can chain techniques across all four in a single campaign:

1. Compromise an account on Hugging Face (**Infrastructure**)
2. Upload a backdoored model with malicious pickle code (**Model**)
3. Include a `requirements.txt` referencing typosquatted packages (**Dependency**)
4. Distribute a poisoned dataset alongside the model (**Data**)

A single download can trigger compromises at every layer simultaneously — exactly why defending only one layer (e.g. just scanning for pickle exploits) leaves the other three completely open. See [Layered Attack Case Study](./layered-attack-case-study.md) for a worked example of this compounding effect.

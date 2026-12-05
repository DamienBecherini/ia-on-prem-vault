---
title: "🛡️ Confidential Inference: the Model in an Enclave"
description: "Some services run the model in a hardware enclave that the customer verifies before sending data: principle, European and non-European providers, look-alikes and known limits."
sidebar:
  order: 5
last_modified: "2026-12-05"
prices_valid_as_of: "2026-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees"
  - "00-lexique/confidential-computing"
---

> [!tip] In brief
> Some AI services run the model in a zone of the server that even their own staff cannot open. Before sending anything, your software checks that this zone is genuine and that it is running the announced program. You thus get a technical guarantee without buying a compute server. The choice is still narrow, especially in Europe, and the protection has known limits.

An ordinary AI API reads your request in the clear: the promise not to keep it ([[00-lexique/zero-data-retention|ZDR]] clause) is a commitment that you cannot verify. Confidential inference replaces that commitment with a verification.

---

## ⚙️ The principle

```mermaid
sequenceDiagram
    participant C as Your machine
    participant E as Provider's enclave
    C->>E: Prove who you are and what you run
    E-->>C: Report signed by the processor manufacturer
    C->>C: Compare with the published program
    C->>E: Request encrypted for this enclave only
    E-->>C: Encrypted response
```

Three building blocks, explained in the entry [[00-lexique/confidential-computing|Confidential computing]]:

1. **A hardware enclave.** The processor encrypts the virtual machine's memory with a key the host does not hold. The graphics card, which runs the model, operates in an equivalent mode.
2. **An attestation.** The enclave produces a report signed by the processor manufacturer, describing the loaded software.
3. **A client that verifies.** Your software compares this report with the program published by the provider, then encrypts the request for this enclave only.

The third block makes all the difference: without verification on your side, the enclave proves nothing to you.

### What the attestation proves, and what it does not

| It proves | It does not prove |
| :-- | :-- |
| The hardware is a genuine enclave | That the published program is free of flaws or backdoors |
| The loaded software is the one that was published | That the server's firmware is up to date with its patches |
| The encryption key belongs to this enclave | That nobody can intervene physically on the server |
| | The confidentiality of metadata: who calls, when, which model, what size |
| | The security of your own machine, which sees everything in the clear |

So you still trust someone: the processor and graphics card manufacturers, and those who review the published code.

---

## 🇪🇺 European providers

As of 4 December 2026, a single European service combines an enclave for the processor and for the graphics card, client-side verification, open code, public prices, sign-up without going through a salesperson and processing exclusively in Europe.

> [!warning] Prices and rates — validity
> Rates captured in **2026-12**. API prices change frequently.
> Check the official pricing pages before building a business case.

### Privatemode (Edgeless Systems, Germany)

| Criterion | Finding |
| :-- | :-- |
| Hosting | Declared sub-processors: Scaleway (France) and Lyceum Technology (Germany); processing exclusively in the European Union or the European Economic Area[^1] |
| Retention | "By design", the service does not durably store requests and responses[^1] |
| Verification | A proxy installed on your side checks the attestation and encrypts; the trust base code is published[^2] |
| Chat models | GLM-5.3 and GLM-5.3-Flash (one-million-token context), gpt-oss-120b (128,000 tokens)[^3] |
| Other models | Embeddings (Qwen3-Embedding 4B), transcription (Voxtral Mini 3B, Whisper large-v3), document reading in preview[^3] |
| Agents | All chat models support [[00-lexique/appel-outils\|tool calling]], structured outputs and streaming[^3] |
| API | Paths in OpenAI format (`/v1/chat/completions`) and Anthropic format (`/v1/messages`)[^3] |
| Price, excluding tax | GLM-5.3: €1.55 per million input tokens, €5.74 output. GLM-5.3-Flash and gpt-oss-120b: €0.20 and €0.65[^4] |
| Plans | Trial of 5 million tokens; pay-as-you-go with no commitment; Business plan from €250 per month[^4] |

Two reservations. The attestation is verified when the proxy and the servers start, not on every request[^2]. And both hosts keep physical access to the machines, which brings us back to the limits described below.

### The other European players

- **Prem AI (Switzerland)** offers an enclave API with client-side verification. Its documentation mentions hardware in Switzerland, but also hardware rented in Europe and the United States. It publishes its models and its prices: as of 5 December 2026, Qwen 3.8 27B at $0.30 per million input tokens and $2.40 output[^5]. The same platform also sells a "Zero Data Retention" mode without an enclave: choose the confidential mode explicitly.
- **European hosts** (OVHcloud, Scaleway, IONOS, Infomaniak, STACKIT) sell model APIs with a no-retention commitment, and some also sell confidential virtual machines to assemble yourself. None sells, at this date, a model API attested on the client side. Their commitments remain contractual: see [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|Contract, qualification, technical safeguards]].

---

## 🌐 Non-European providers

| Service | Country | Particularities |
| :-- | :-- | :-- |
| **Tinfoil** | United States | Attestation verified on every connection by its libraries; OpenAI-format API; tool calling; GLM-5.3 at $1.80 per million input tokens and $5.75 output, GPT-OSS at $0.15 and $0.60[^6] |
| **NEAR AI Cloud** | Not specified | Open models in an enclave; direct access ends on 18 December 2026, after which everything goes through the service's gateway; beware of the level at which proprietary models are called through that gateway: the model itself is not in an enclave[^7] |
| **Phala Cloud** | Not specified | Wide catalog of open models; standard libraries verify nothing by themselves, you must use the verifier or proxy provided[^8] |

An enclave limits what the provider can read, not the law that applies to it. A US provider remains subject to the Cloud Act: it cannot hand over the content of your requests if it cannot read it, but it can hand over metadata and billing data.

The major AI services do not offer this guarantee today: neither Claude, nor OpenAI's models, nor Mistral's are offered to everyone in an enclave the customer can verify. Two developments are worth following. OpenAI's chief executive announced on 25 November 2026 the testing of a "Private Inference" with a small group of customers, with no models, prices or date published[^12]. Cohere documents an encrypted mode of its Model Vault service, verified by a proxy installed at the customer's site, available only in the United States at this date[^13]. Choosing the best model on the market therefore still means accepting a contractual guarantee.

The dated list of offers, family by family, is in [[05-agents-et-assistants-on-prem/fondations-communes/confidential-ai-offers|AI offers with enhanced confidentiality]].

---

## 🎭 The look-alikes

The word "confidential" or "private" is not enough. Four questions set them apart:

1. **Does the model run in the enclave**, or only the gateway that receives your request?
2. **Who verifies the attestation?** If it is not software on your side, nobody verifies it for you.
3. **Is the attested code published**, so that someone can review it?
4. **Is the request encrypted from your machine all the way to the enclave**, or decrypted along the way?

A service that answers "no" to any of the four offers a contractual guarantee, whatever its vocabulary. This is the case for "sovereign" or "no-retention" APIs: useful, but of a different nature.

---

## 🧨 Known limits

Confidential computing is not unbreakable. Two families of attacks published in 2025 and 2026 show it.

| Attack | What the attacker needs | Manufacturers' response |
| :-- | :-- | :-- |
| Memory interposition (TEE.fail, October 2025) | Physical access to the server and an electronic rig costing under $1,000 plugged into a memory module | Intel classifies physical attacks outside the protection scope of its enclaves[^9][^10] |
| Malicious firmware (Fabricked, 2026, against AMD processors) | Control of the server's firmware, hence the host's position; no physical access | Tracked as CVE-2025-54510; patch distributed by server manufacturers[^11] |

What to take from this:

- **The threat changes shape, it does not disappear.** The enclave rules out the administrator who reads from their workstation. It does not rule out a team that would intervene physically on the server, nor a host that would leave vulnerable firmware in place.
- **The choice of the physical host still matters.** An enclave at an audited European host combines the technical guarantee and the legal guarantee.
- **Ask the provider** which patches are applied and how it verifies the firmware version in the attestation.

---

## ✅ When to use it

- You process data whose reading by a third party would be serious, and you have neither the budget nor the wish to operate a compute machine.
- An open model is enough for the task: measure it on your own documents before committing (see [[06-mise-en-oeuvre/evaluate-local-model|Evaluate a local model]]).
- You accept trusting processor manufacturers rather than the host's staff.

For the complete assembly, with the agent on your machine or on a rented server: [[05-agents-et-assistants-on-prem/fondations-communes/local-agent-remote-model|Local agent, remote model]].

---

## 🔗 See also

- [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|⚖️ Contract, qualification, technical safeguards]] — what each guarantee is worth
- [[05-agents-et-assistants-on-prem/fondations-communes/confidential-ai-offers|📇 AI offers with enhanced confidentiality]] — who sells what, with the date of verification
- [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|🔒 Sovereignty & Privacy]] — the three deployment tiers
- [[00-lexique/confidential-computing|Confidential computing]]
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]

[^1]: Edgeless Systems, *Privatemode — Data Processing Agreement*, updated 24 July 2026 (sections 9 to 11: sub-processors, place of processing, retention), read on 2026-12-04. <https://www.privatemode.ai/dpa>
[^2]: Edgeless Systems, *Privatemode documentation — Attestation overview* and the published code repository, read on 2026-12-04. <https://docs.privatemode.ai/security/attestation/overview/> · <https://github.com/edgelesssys/privatemode-public>
[^3]: Edgeless Systems, *Privatemode documentation — Models overview* ("All chat models support streaming, tool calling, and structured outputs"), read on 2026-12-04. <https://docs.privatemode.ai/models/overview>
[^4]: Edgeless Systems, *Privatemode — Pricing* (prices excluding VAT), recorded on 2026-12-04. <https://www.privatemode.ai/pricing>
[^5]: Prem AI, *Trust and compliance* and *Security model*, read on 2026-12-04; *Models and pricing*, recorded on 2026-12-05. <https://docs.prem.io/trust-and-compliance> · <https://docs.prem.io/basics/learn-more/security-model> · <https://docs.prem.io/models-and-pricing>
[^6]: Tinfoil, *Pricing* and *Attestation architecture*, recorded on 2026-12-04. <https://tinfoil.sh/pricing> · <https://docs.tinfoil.sh/verification/attestation-architecture>
[^7]: NEAR AI, *Private inference*, read on 2026-12-05. <https://docs.near.ai/cloud/private-inference/>
[^8]: Phala, *Confidential AI API*, read on 2026-12-04. <https://docs.phala.com/phala-cloud/confidential-ai/confidential-model/confidential-ai-api>
[^9]: BleepingComputer, *TEE.Fail attack breaks confidential computing on Intel, AMD, NVIDIA CPUs*, October 2025. <https://www.bleepingcomputer.com/news/security/teefail-attack-breaks-confidential-computing-on-intel-amd-nvidia-cpus/>
[^10]: Intel, *Security announcement 2025-10-28-001* (physical attacks by memory interposition). <https://intel.com/content/www/us/en/security-center/announcement/intel-security-announcement-2025-10-28-001.html>
[^11]: ETH Zurich research team, *XCA attacks — overview* (Fabricked, USENIX Security 2026). <https://xca-attacks.github.io/overview/>
[^12]: Channel Insider, *OpenAI Begins Alpha Testing Private Inference to Protect Data During AI Processing*, 26 November 2026. <https://www.channelinsider.com/enterprise/news-openai-private-inference-alpha-msp/>
[^13]: Cohere, *Model Vault Encrypted* documentation (overview and frequently asked questions), read on 2026-12-05. <https://docs.cohere.com/docs/model-vault/encrypted> · <https://docs.cohere.com/docs/model-vault/encrypted/faq>

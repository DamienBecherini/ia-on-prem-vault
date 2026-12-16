---
title: "🛡️ Confidential Inference: the Model in an Enclave"
description: "Some services run the model in a hardware enclave that the customer verifies before sending data: principle, European and non-European providers, look-alikes and known limits."
sidebar:
  order: 5
last_modified: "2026-12-16"
prices_valid_as_of: "2026-12"
freshness: volatile
prerequisites:
  - "07-confidentialite/contract-vs-technical-guarantees"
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
| Retention | "By design", the service does not durably store requests and responses[^1]. Metadata (IP address, time, API key, volume) is kept for up to 90 days[^14] |
| Verification | A proxy installed on your side checks the attestation and encrypts; the trust base code is published[^2] |
| Chat models | GLM-5.3 and GLM-5.3-Flash (one-million-token context), gpt-oss-120b (128,000 tokens)[^3] |
| Other models | Embeddings (Qwen3-Embedding 4B), transcription (Voxtral Mini 3B, Whisper large-v3), document reading in preview[^3] |
| Agents | All chat models support [[00-lexique/appel-outils\|tool calling]], structured outputs and streaming[^3] |
| API | Paths in OpenAI format (`/v1/chat/completions`) and Anthropic format (`/v1/messages`)[^3] |
| Plans | Prepaid credit, no commitment and no free credit; Business plan from €250 per month, converted into credit[^4] |

Hosts and prices per million tokens: [[07-confidentialite/confidential-ai-offers|offers table]].

Three reservations:

- **The mode with no installation ("proxyless") verifies nothing on your side.** Privatemode says so itself: you then rely on its no-retention policy, with no technical check[^15]. For sensitive data, use the proxy or the library (SDK).
- The attestation is verified when the proxy and the servers start, not on every request[^2].
- Both hosts keep physical access to the machines, which brings us back to the limits described below.

### The other European players

- **Prem AI (Switzerland)** offers an enclave API with client-side verification; locations, models and prices are in the [[07-confidentialite/confidential-ai-offers|offers table]]. The same platform also sells a "Zero Data Retention" mode without an enclave: choose the confidential mode explicitly[^5].
- **European hosts** (OVHcloud, Scaleway, IONOS, Infomaniak, STACKIT) sell model APIs with a no-retention commitment, and some also sell confidential virtual machines to assemble yourself. None sells, at this date, a model API attested on the client side. Their commitments remain contractual: see [[07-confidentialite/contract-vs-technical-guarantees|Contract, qualification, technical safeguards]].

---

## 🌐 Non-European providers

**Tinfoil** (United States) verifies the attestation on every connection through its libraries, with an OpenAI-format API and tool calling[^6]. **NEAR AI Cloud** and **Phala Cloud** serve open models in an enclave. At NEAR AI, a proprietary model called through the service's gateway is not itself in an enclave[^7]; at Phala, standard libraries verify nothing by themselves, you need the verifier or proxy provided[^8]. Locations, prices and verification dates: [[07-confidentialite/confidential-ai-offers|offers table]].

An enclave limits what the provider can read, not the law that applies to it. A US provider remains subject to the Cloud Act: it cannot hand over the content of your requests if it cannot read it, but it can hand over metadata and billing data.

One risk remains that the enclave does not remove, whatever the provider's country: a booby-trapped update, wanted by the provider or imposed by an authority. The attestation proves that the loaded software is the one that was published, not that it is honest. So look at how your software accepts a new version. Privatemode's proxy automatically adopts the one the vendor publishes and records the change in a log; you can also pin it to a version you have had reviewed, and it then refuses all the others[^16].

The major AI services do not offer this guarantee today: neither Claude, nor OpenAI's models, nor Mistral's are offered to everyone in an enclave the customer can verify. Two developments are worth following, detailed in the [[07-confidentialite/confidential-ai-offers|offers table]]: OpenAI has been testing a "Private Inference" with a small group of customers since 25 November 2026[^12], and Cohere documents an encrypted mode of its Model Vault service, verified by a proxy installed at the customer's site, in the United States only at this date[^13]. Choosing the best model on the market therefore still means accepting a contractual guarantee.

---

## 🎭 The look-alikes

The word "confidential" or "private" is not enough. Four questions set them apart:

1. **Does the model run in the enclave**, or only the gateway that receives your request?
2. **Who verifies the attestation?** If it is not software on your side, nobody verifies it for you.
3. **Is the attested code published**, so that someone can review it?
4. **Is the request encrypted from your machine all the way to the enclave**, or decrypted along the way?

A service that answers "no" to any of the four offers a contractual guarantee, whatever its vocabulary. This is the case for "sovereign" or "no-retention" APIs: useful, but of a different nature.

**An example: Lumo, Proton's assistant.** According to Proton, the request is encrypted from your device to the compute server, which forgets it after answering, and only you can decrypt the saved history. But that server decrypts the request to process it, and the two pages where Proton describes this protection mention neither an enclave nor an attestation[^17]. For that step, you take Proton at its word: the answer to question 2 is "nobody".

---

## 🧨 Known limits

Confidential computing is not unbreakable. Two families of attacks published in 2025 and 2026 show it.

| Family | Published attacks | What the attacker needs | Manufacturers' response |
| :-- | :-- | :-- | :-- |
| **An electronic rig plugged into the memory** | Battering RAM (2025, DDR4 memory), TEE.fail (October 2025, DDR5) and DDRop (September 2026, DDR5) | Physical access to the server, even brief, and control of its software. The hardware is cheap: under $50 for Battering RAM, $159 for DDRop, under $1,000 for TEE.fail[^9][^18][^19] | Intel and AMD classify physical attacks outside the protection scope of their enclaves[^10][^19]; AMD does not plan a fix against DDRop[^20] |
| **A malicious host, through software alone** (AMD processors) | Fabricked, BreakFAST, Staleus and Mior (2026)[^11] | Control of the server's software, hence the host's position; no physical access | Patches supplied by AMD to server manufacturers, who distribute them[^21]. For Mior, made public on 10 November 2026, part of the update was only planned for December 2026[^22] |

Several of these attacks forge the attestation itself: DDRop and TEE.fail on Intel processors, BreakFAST and Mior on AMD processors[^9][^11][^19]. A booby-trapped machine can then present itself as genuine, and your software accepts it. This is researchers' work, and it targets servers: your own computer is not affected[^19].

What to take from this:

- **The threat changes shape, it does not disappear.** The enclave rules out the administrator who reads from their workstation. It does not rule out a team that would intervene physically on the server, nor a host that would leave vulnerable firmware in place.
- **The choice of the physical host still matters.** An enclave at a qualified European host would combine the technical guarantee and the legal guarantee. As of 5 December 2026, no public offer combines both: see [[07-confidentialite/confidential-ai-offers|AI Offers with Enhanced Confidentiality]].
- **"Patched by AMD" does not mean "installed at your host".** The update goes through the server manufacturer, then through the host. And the attestation does not always show it: for Fabricked and BreakFAST, AMD's bulletins give no value to check there; for Mior, they give one[^21][^22].
- **Ask the provider** which patches are applied, how your software checks this, and what the provider does against physical attacks. Privatemode publishes this list, attack by attack: the four software attacks are marked as fixed there. Against physical attacks, its proxy accepts only machines checked when they were installed, which rules out a machine booby-trapped elsewhere, not an intervention on one of them[^16][^23]. Tinfoil acknowledges that these attacks are the most credible threat, and puts the firmware version in the attestation that its software checks[^24].

---

## ✅ When to use it

- You process data whose reading by a third party would be serious, and you have neither the budget nor the wish to operate a compute machine.
- An open model is enough for the task: measure it on your own documents before committing (see [[06-mise-en-oeuvre/evaluate-local-model|Evaluate a local model]]).
- You accept trusting processor manufacturers rather than the host's staff.

For the complete assembly, with the agent on your machine or on a rented server: [[07-confidentialite/local-agent-remote-model|Local agent, remote model]].

---

## 🔗 See also

- [[07-confidentialite/contract-vs-technical-guarantees|⚖️ Contract, qualification, technical safeguards]] — what each guarantee is worth
- [[07-confidentialite/confidential-ai-offers|📇 AI offers with enhanced confidentiality]] — who sells what, with the date of verification
- [[07-confidentialite/sovereignty-and-privacy|🔒 Sovereignty & Privacy]] — choosing the level of protection
- [[00-lexique/confidential-computing|Confidential computing]]
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]

[^1]: Edgeless Systems, *Privatemode — Data Processing Agreement*, updated 24 July 2026, read on 2026-12-15. <https://www.privatemode.ai/dpa>
[^2]: Edgeless Systems, *Privatemode documentation — Attestation overview*, read on 2026-12-15, and the published code repository, read on 2026-12-04. <https://docs.privatemode.ai/security/attestation/overview/> · <https://github.com/edgelesssys/privatemode-public>
[^3]: Edgeless Systems, *Privatemode documentation — Models overview*, read on 2026-12-15. <https://docs.privatemode.ai/models/overview>
[^4]: Edgeless Systems, *Privatemode — Pricing* (prices excluding VAT), recorded on 2026-12-15. <https://www.privatemode.ai/pricing>
[^5]: Prem AI, *Trust and compliance*, *Security model* and *Models and pricing*, read on 2026-12-15. <https://docs.prem.io/trust-and-compliance> · <https://docs.prem.io/basics/learn-more/security-model> · <https://docs.prem.io/models-and-pricing>
[^6]: Tinfoil, *Pricing* and *Attestation architecture*, recorded on 2026-12-15. <https://tinfoil.sh/pricing> · <https://docs.tinfoil.sh/verification/attestation-architecture>
[^7]: NEAR AI, *Private inference* and *Available Models*, read on 2026-12-15. <https://docs.near.ai/cloud/private-inference/> · <https://docs.near.ai/cloud/models>
[^8]: Phala, *Confidential AI API*, read on 2026-12-15. <https://docs.phala.com/phala-cloud/confidential-ai/confidential-model/confidential-ai-api>
[^9]: BleepingComputer, *TEE.Fail attack breaks confidential computing on Intel, AMD, NVIDIA CPUs*, October 2025, and *TEE.fail*, the authors' site (Georgia Tech, Purdue University), read on 2026-12-15. <https://www.bleepingcomputer.com/news/security/teefail-attack-breaks-confidential-computing-on-intel-amd-nvidia-cpus/> · <https://tee.fail/>
[^10]: Intel, *Security announcement 2025-10-28-001*. <https://intel.com/content/www/us/en/security-center/announcement/intel-security-announcement-2025-10-28-001.html>
[^11]: ETH Zurich, *Interconnect Corruption Attacks (XCA)*: pages *Fabricked*, *BreakFAST*, *Staleus* and *Mior*, read on 2026-12-15. <https://xca-attacks.github.io/>
[^12]: Channel Insider, *OpenAI Begins Alpha Testing Private Inference to Protect Data During AI Processing*, 26 November 2026. <https://www.channelinsider.com/enterprise/news-openai-private-inference-alpha-msp/>
[^13]: Cohere, *Model Vault Encrypted* documentation (overview and frequently asked questions), read on 2026-12-15. <https://docs.cohere.com/docs/model-vault/encrypted> · <https://docs.cohere.com/docs/model-vault/encrypted/faq>
[^14]: Edgeless Systems, *Privatemode documentation — Trust and compliance*, read on 2026-12-15. <https://docs.privatemode.ai/security/trust-and-compliance/>
[^15]: Edgeless Systems, *Privatemode documentation — Proxyless API*, read on 2026-12-15. <https://docs.privatemode.ai/api/proxyless-api/>
[^16]: Edgeless Systems, *Privatemode documentation — The manifest*, read on 2026-12-15. <https://docs.privatemode.ai/security/attestation/manifest/>
[^17]: Proton, *Lumo security model*, 4 August 2025, and *Lumo privacy*, read on 2026-12-15. <https://proton.me/blog/lumo-security-model> · <https://proton.me/support/lumo-privacy>
[^18]: KU Leuven, University of Birmingham and Durham University, *Battering RAM: Low-Cost Interposer Attacks on Confidential Computing*, read on 2026-12-15. <https://batteringram.eu/>
[^19]: KU Leuven, ETH Zurich, Durham University and Google, *DDRop: Active Memory Interposer Attacks on Confidential VMs by Dropping DDR5 Writes*, 14 September 2026, read on 2026-12-15. <https://ddropattack.eu/>
[^20]: AMD, *Physical Memory Fault Injection Attacks on DDR5* (AMD-SB-3048), 14 September 2026. <https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3048.html>
[^21]: AMD, bulletins AMD-SB-3034 (Fabricked), AMD-SB-3030 (BreakFAST) and AMD-SB-3039 (Staleus), read on 2026-12-15. <https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3034.html> · <https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3030.html> · <https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3039.html>
[^22]: AMD, *AMD Secure Encrypted Virtualization (SEV) Vulnerability* (AMD-SB-3059, Mior), 10 November 2026, read on 2026-12-15. <https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3059.html>
[^23]: Edgeless Systems, *Privatemode documentation — Hardware integrity status*, read on 2026-12-15. <https://docs.privatemode.ai/security/hw-integrity/>
[^24]: Tinfoil, *Security & Privacy FAQ*, read on 2026-12-15. <https://tinfoil.sh/security-and-privacy-faq>

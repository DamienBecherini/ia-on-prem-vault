---
title: "📇 AI Offers with Enhanced Confidentiality: What Exists"
description: "Dated list of online AI offers that go further than a promise: AI on SecNumCloud-qualified infrastructure, model APIs in an enclave the customer verifies, building blocks to assemble and ready-to-use assistants."
sidebar:
  order: 7
last_modified: "2026-12-15"
prices_valid_as_of: "2026-12"
freshness: volatile
prerequisites:
  - "07-confidentialite/contract-vs-technical-guarantees"
  - "07-confidentialite/confidential-inference"
---

> [!tip] In brief
> You are looking for an online AI to which you can entrust sensitive data, without buying a server. Two protections exist, and they are not of the same nature. The first: a host whose organization the French cybersecurity agency has audited, and which is sheltered from non-European laws. The second: a zone of the server that the host itself cannot open, and that your software verifies before sending anything. For now, no offer combines the two. This page lists what exists in each family, with the date on which each line was checked.

For now, no offer combines a SecNumCloud-qualified perimeter with an enclave that the customer verifies themselves. This is the state of the market on 5 December 2026, not a rule: the first pieces exist, they are not yet assembled.

The two neighboring pages explain what each protection is worth: [[07-confidentialite/contract-vs-technical-guarantees|Contract, qualification, technical safeguards]] and [[07-confidentialite/confidential-inference|Confidential inference]]. This one does not repeat the explanation: it says who sells what.

---

## 🧭 Two Protections, Not a Ladder

People often read "SecNumCloud or better". The phrase is misleading: the enclave is not a level above the qualification, it is a protection of a different nature.

| Protection | What it brings | What it does not bring |
| :-- | :-- | :-- |
| **SecNumCloud-qualified perimeter** | A European host sheltered from non-European laws, whose organization is checked by audit | The host keeps the physical ability to read what runs on its machines |
| **Enclave verified by the customer** | The host cannot read your requests by software, and your machine checks this | The law that applies to the host does not change; physical access to the server remains a known weakness |

ANSSI, the French cybersecurity agency, published its position on 17 October 2025. It writes that confidential computing does not, on its own, satisfy the requirements of chapter 19.6 of the SecNumCloud standard, and that it is not secure enough against a hostile administrator carrying out targeted, active attacks. It advises using it to reinforce security on dedicated hardware[^1].

Offers therefore fall along two axes:

| | Host without qualification | SecNumCloud-qualified perimeter |
| :-- | :-- | :-- |
| **Model read in the clear by the host** | "No-retention" API: contractual guarantee | First table of this page |
| **Model in an enclave verified by the customer** | Second table of this page | For now, no offer |

Two findings set the scope of the first family:

- **No qualification decision read for this page names a graphics card, a language model or an AI service.** Each decision qualifies an infrastructure service designated by its name. The AI offered on top of it rests on what the host states[^3].
- **No AI service appears on the public list of qualifications in progress** kept by ANSSI, which shows only the projects that providers agreed to make public[^4].

### How to Read the Tables

- Each line carries the date on which it was checked on the provider's page or in the official text.
- What a provider says about itself is written as such: "announces", "writes", "according to".
- Prices are those the provider displays, in its currency. Those in euros exclude tax; the pages for the offers in dollars do not say.

> [!warning] Prices and rates — validity
> Rates captured in **2026-12**. Cloud and API prices change frequently.
> Check the official pricing pages before building a business case.

---

## 🏛️ AI on SecNumCloud-Qualified Infrastructure

In this family, the model reads your requests in the clear. What you buy: a host sheltered from non-European laws and checked by audit. The qualification covers the infrastructure; what the AI service keeps of your requests remains to be written into the contract.

| Offer | What is qualified | AI offered | Public price, excluding tax | Access | Checked on |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **Cloud Temple**, language models as a service | The infrastructure: "IaaS - Secure Temple", decision no. 3389 of 31 July 2026, valid until 30 May 2028[^3]. The model service is not named in it; Cloud Temple writes that it runs on this infrastructure[^5] | 32 models announced, context up to one million tokens, compute in France[^5] | €1.80 per million input tokens, €8.00 output[^6] | Pay-as-you-go, no commitment[^6] | 2026-12-05 |
| **Cloud Temple**, dedicated servers with graphics cards | The word "Baremetal" appears in the title of decision no. 3389; the cards are not named in it[^3] | 2 × NVIDIA L40S 48 GB, or 2 × NVIDIA H100 80 GB; you install the model yourself[^6] | €3,147.60 per month; €6,141.60 per month[^6] | 12- or 24-month commitment[^6] | 2026-12-05 |
| **Outscale**, Mistral models on a dedicated instance | "IaaS Cloud on Demand", decision no. 4310 of 24 November 2026, valid for three years[^3]. The decision names no region | A Mistral model, a virtual machine and graphics cards reserved for a single customer: from Ministral 8B on one L40 card to Mistral Medium 3 on eight H200 cards[^7] | From €6,570 to €40,703 per month[^7] | Offered only in the "Public sector cloud" region, in France; your organization must be validated by Outscale[^7] | 2026-12-05 |
| **Outscale**, graphics cards by the hour | Same decision | NVIDIA L40, H100 and H200 cards; you install the model yourself[^7] | In the "Public sector cloud" region: €2.40, €4.80 and €6.24 per hour[^7] | Not specified | 2026-12-05 |
| **OVHcloud**, Bare Metal Pod | "Bare Metal Pod", qualified from 24 March 2025 to 24 March 2028 according to the ANSSI catalog[^2]. Text of the decision not found: the catalog link is broken | Servers with two or four NVIDIA L4 or L40S cards; no model API, you install the model yourself[^8] | Not public | Order through the sales team only[^8] | 2026-12-05 |
| **Orange Business**, Cloud Avenue SecNum Dynamic | "Cloud Avenue SecNum Dynamic", decision no. 4111 of 22 September 2026[^3] | Servers with graphics cards for training and inference, in two data centers in France (Val-de-Reuil and Chartres), according to Orange; card models not published[^9] | Not public | After a study with the Orange Business teams[^9] | 2026-12-05 |

For Outscale, have the provider confirm in writing that the region offered to you is within the scope of the decision.

### Announced, Not Yet Qualified

- **S3NS** (Google technology, operated by a Thales subsidiary). The infrastructure service is qualified. On its own offer page, S3NS marks its AI services "Qualification in progress": Gemini platform, model catalog, model registry, online inference[^10].
- **NumSpot**. The infrastructure is qualified (decision no. 3395 of 31 July 2026)[^3]. For the Mistral service managed by NumSpot, the trade press wrote on 16 September 2026 that qualification was still in progress[^11]. ANSSI lists NumSpot's platform services among the qualifications in progress[^4].

For the other qualified providers, no AI offer was found at this date. That does not prove that none exists.

---

## 🛡️ Model APIs in an Enclave Verified by the Customer

In this family, the model runs in an enclave and software installed on your side checks the attestation before sending the request. What you buy: a technical protection against reading by the host. None of these services runs in a SecNumCloud-qualified perimeter.

| Service | Company | Where the machines run | Models (examples) | Public price, per million tokens | Point of attention | Checked on |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **Privatemode** | Edgeless Systems, Germany | European Union, at Scaleway (France) and Lyceum Technology (Germany)[^12] | GLM-5.3, GLM-5.3-Flash, gpt-oss-120b[^12] | GLM-5.3: €1.55 input, €5.74 output; GLM-5.3-Flash and gpt-oss-120b: €0.20 and €0.65[^12] | Neither host is qualified; Scaleway is among the qualifications in progress[^4] | 2026-12-15 |
| **Prem**, confidential mode | Prem AI | Own hardware in Switzerland, hardware rented in Europe and the United States[^13] | Qwen 3.8 27B, DeepSeek V4.1 Flash[^13] | Qwen 3.8 27B: $0.30 and $2.40; DeepSeek V4.1 Flash: $0.35 and $1.40[^13] | The same platform sells a "Zero Data Retention" mode without an enclave or verification software: choose the confidential mode explicitly[^13] | 2026-12-15 |
| **Tinfoil** | Tinfoil, United States | Not specified | GLM-5.3, GPT-OSS, DeepSeek V4.1 Flash[^14] | GLM-5.3: $1.80 and $5.75; GPT-OSS: $0.15 and $0.60[^14] | US company, subject to the Cloud Act for what it can read: metadata and billing | 2026-12-15 |
| **Maple**, API through a proxy | Maple Privacy Labs Inc.; its terms refer to the courts of Delaware, United States[^29] | At Amazon Web Services, in Nitro enclaves[^29] | GLM 5.3, GPT-OSS 120B, DeepSeek V4.1 Flash[^29] | GLM 5.3: $2.61 and $9.66; GPT-OSS 120B: $0.23 and $0.90[^29] | Hosted at a US provider; your proxy verifies Maple's enclave, which in turn verifies the model's; API access requires a subscription, from $20 per month[^29] | 2026-12-15 |
| **Cohere**, Model Vault in encrypted mode | Cohere, Canada | United States; European Union and Canada announced[^15] | Cohere models and open models (Gemma, GPT-OSS, Phi, Qwen), each on one NVIDIA H100 card[^15] | Per card-hour, not per token: $9.00 for one H100 in encrypted mode, $4.25 as a promotion until 31 March 2027[^33] | No processing in Europe at this date; verification goes through a proxy to install on your side, whose code is published[^15] | 2026-12-15 |
| **NEAR AI Cloud** | Jasnah Inc., United States (Delaware)[^34] | Its own cards, location not specified[^16] | Qwen 3.8 27B, GLM 5.3 Flash, DeepSeek V4.1 Flash[^34] | Qwen 3.8 27B: $0.04 and $1.35; GLM 5.3 Flash: $0.08 and $0.50; DeepSeek V4.1 Flash: $0.30 and $1.20[^34] | Only the "Private TEE" tier puts the model in NEAR AI's enclave; in "Incognito", it runs at its publisher, without an enclave. Direct endpoints are no longer supported after 18 December 2026: use the gateway[^16][^34] | 2026-12-15 |
| **Phala Cloud** | Hashforest Technology LLC; terms under California law[^35] | Not specified | GLM 5.3, Qwen3.8 27B, GPT OSS 120B[^35] | GLM 5.3: $1.40 and $4.40; Qwen3.8 27B: $0.20 and $2.50; GPT OSS 120B: $0.15 and $0.60[^35] | Ordinary libraries verify nothing: you need the verifier or proxy provided[^17]. Some of the models run at another enclave provider (Tinfoil, NEAR AI, Chutes)[^35] | 2026-12-15 |
| **Venice**, `e2ee-` models | Venice; terms under Wyoming law, United States[^36] | Not specified | Text models only[^18], including GLM 5.3 and Qwen 3.8 27B[^36] | GLM 5.3: $1.75 and $5.50; Qwen 3.8 27B: $0.47 and $3.53[^36] | Only the end-to-end encrypted mode protects you from Venice; in "TEE" mode alone, the request reaches it in the clear[^18] | 2026-12-15 |

The details on Privatemode (verification, retention, plans) are in [[07-confidentialite/confidential-inference|Confidential inference]].

**Announced certifications.** They cover the provider's organization, not the enclave. Privatemode: ISO 27001; the vendor considers that it reaches the highest attestation level of the German C5:2026 standard, but writes that it has not been audited for C5[^37]. Tinfoil and Prem: SOC 2 Type II[^13][^38]. Phala: SOC 2 Type I[^35]. Maple: no audit to date[^29]. Not recorded for the others.

**Health data.** None of the pages read for these five services mentions HDS certification, mandatory in France to host health data, even encrypted: see [[07-confidentialite/sovereignty-and-privacy|Sovereignty & Privacy]]. Get the provider's answer in writing before you entrust it with patient data.

**On trial at a major provider.** OpenAI's chief executive announced on 25 November 2026 the testing of a "Private Inference" with a small group of customers. According to the trade press, neither the models concerned, nor the price, nor the opening date are published[^19]. As long as the way the customer verifies the enclave is not public, this offer cannot be placed in this table.

---

## 🧰 Building Blocks to Assemble Yourself

These offers do not sell a model ready to call. They provide a confidential virtual machine or a verification tool; installing the model and the verification are your responsibility.

| Building block | Company | What it provides | Status | Checked on |
| :-- | :-- | :-- | :-- | :-- |
| **OCCAM** | OVHcloud, France | A service that verifies that a confidential virtual machine (AMD SEV-SNP or Intel TDX), launched on a dedicated server, boots exactly the image you approved in a list signed by you[^20] | Alpha version of 18 November 2026, free, no service commitment. Servers with graphics cards are not yet open. The page does not mention SecNumCloud[^20] | 2026-12-05 |
| **Confidential G4** and request-encryption kit | Google Cloud, United States | Confidential virtual machines with an NVIDIA RTX PRO 6000 Blackwell card, and an open kit that encrypts the request all the way to the enclave[^21] | In preview, announced on 24 June 2026[^21] | 2026-12-05 |
| **Confidential VMs** | IONOS, Germany | Confidential virtual machines on AMD SEV-SNP processors; the press release mentions no graphics card[^22] | Announced on 18 September 2026[^22] | 2026-12-05 |
| **Confidential Server** and **Confidential Kubernetes** | STACKIT, Germany | Confidential servers and Kubernetes clusters[^23] | In the catalog | 2026-12-05 |
| **Buckypaper** and **Garnet** | enclaive, Germany | Software to launch confidential virtual machines (AMD SEV-SNP, Intel TDX) at the host of your choice, and an AI platform on NVIDIA cards in confidential mode; keys are released only after attestation[^30] | In the catalog. For external models, the platform masks sensitive data before sending: this is not an enclave[^30] | 2026-12-05 |
| **Confidential VM** | Eviden (Atos group) | A confidential virtual machine (AMD SEV-SNP, Intel TDX) whose integrity is checked by comparison with a reference state; Cosmian's site now points to this offer[^31] | In the catalog; support for confidential graphics cards is mentioned without detail[^31] | 2026-12-05 |
| **Confidential Computing** | T Cloud Public (Telekom), Germany | Servers with Intel SGX processors; applications must be prepared for SGX, and the page mentions no graphics card[^32] | In the catalog | 2026-12-05 |

**The combination ANSSI describes.** Its paper recommends confidential computing on dedicated hardware[^1]. On paper, that gives a dedicated server in a qualified perimeter, on which you launch your own confidential virtual machine and verify its attestation. No offer of this kind was found at this date. OCCAM is the closest piece, with no graphics card open to customers and, for now, outside OVHcloud's qualified offer.

---

## 🤝 Ready-to-Use Assistants

No assistant is named in a qualification decision read for this page[^3]. What their publishers say:

| Assistant | What the publisher or the press says | What remains to be established | Checked on |
| :-- | :-- | :-- | :-- |
| **AI Studio and Le Chat** from Mistral, at Outscale | Offered on eight H200 cards in the "Public sector cloud" region, price on request[^7] | The exact scope covered by Outscale's decision | 2026-12-05 |
| **Live Intelligence Trust**, Orange Business | According to the press, which describes the catalog of the hospital purchasing body Resah: a LightOn model, operated on Cloud Avenue in France[^24] | Whether it is the qualified Cloud Avenue SecNum offer or the ordinary one | 2026-12-05 |
| **Avocat+**, Conseil national des barreaux | Models operated on infrastructure hosted in France; uploaded documents are not used to train the models[^25] | No qualification is claimed: the guarantee is contractual | 2026-12-05 |
| **Wimi**, qualified collaborative suite | The AI was left outside the qualified perimeter and is expected to enter it at a later audit, according to the trade press of 25 May 2026[^26] | The date the AI enters the perimeter | 2026-12-05 |

When an assistant is presented as "sovereign" or "hosted on SecNumCloud", ask for the host's name, the number of the qualification decision and the name of the qualified service. If the assistant is not in the named service, it is the infrastructure that is qualified, not the assistant.

---

## 🎭 What Looks Like It Without Being It

- **"On a qualified infrastructure" does not mean "qualified service".** This is the case for every line of the first table.
- **"Qualification in progress" is not a qualification.** A project can be suspended, and it is then removed from ANSSI's list[^4].
- **"Confidential", "private" or "encrypted" does not mean "verified by you".** The four questions to ask are in [[07-confidentialite/confidential-inference|Confidential inference]], section "The look-alikes".
- **The "no-retention" APIs of European hosts** offer a contractual guarantee: see [[07-confidentialite/local-agent-remote-model|Local agent, remote model]].

---

## ✍️ Suggest or Correct an Offer

This list ages quickly. If an offer is missing, has changed or is wrongly described, open an issue on the [guide's GitHub repository](https://github.com/DamienBecherini/ia-on-prem-vault/issues) with:

1. the name of the offer and of the company;
2. the link to the evidence: the text of the qualification decision, or the documentation that explains how the customer verifies the enclave;
3. the date on which you read this evidence.

An offer enters a table when its evidence is public and could be re-read. An announcement without viewable evidence is flagged separately.

---

## 🔗 See also

- [[07-confidentialite/contract-vs-technical-guarantees|⚖️ Contract, qualification, technical safeguards]] — what each guarantee is worth, threat by threat
- [[07-confidentialite/confidential-inference|🛡️ Confidential inference]] — the principle of the enclave, its limits, the look-alikes
- [[07-confidentialite/local-agent-remote-model|🧭 Local agent, remote model]] — where to place the agent, the no-retention APIs
- Private Inference Observatory — an independent registry that compares, provider by provider, the attestation evidence of enclave services[^27]
- The ANSSI catalog — the official list of qualified services[^2]
- The DINUM overview — about 100 AI solutions selected for public administrations[^28]

[^1]: ANSSI, *Technical Position Paper on Confidential Computing*, version 1.0, published on 17 October 2025, read on 2026-12-05. <https://messervices.cyber.gouv.fr/guides/en-technical-position-paper-confidential-computing>
[^2]: ANSSI, *Catalogue des produits et services certifiés, qualifiés et agréés* (catalog of certified, qualified and approved products and services), December 2026 edition, updated 2026-12-03, read on 2026-12-05. <https://messervices.cyber.gouv.fr/visas/catalogue-produits-services-profils-de-protection-sites-certifies-qualifies-agrees-anssi.pdf>
[^3]: ANSSI, qualification decisions no. 3389 (Cloud Temple, 31 July 2026), no. 4310 (Outscale, 24 November 2026), no. 4111, no. 3395 (NumSpot, 31 July 2026), no. 3393 (OVH, SNC Cloud Platform, 31 July 2026) and no. 2057 (S3NS, 17 December 2025), read on 2026-12-05. <https://messervices.cyber.gouv.fr/visas/2026_3389_np.pdf> · <https://messervices.cyber.gouv.fr/visas/2026_4310_np.pdf> · <https://messervices.cyber.gouv.fr/visas/2026_4111_np.pdf> · <https://messervices.cyber.gouv.fr/visas/2026_3395_np.pdf> · <https://messervices.cyber.gouv.fr/visas/2026_3393_np.pdf> · <https://messervices.cyber.gouv.fr/visas/2025_2057_np.pdf>
[^4]: ANSSI, *Prestataires de services d'informatique en nuage (SecNumCloud)* (cloud computing service providers), list of providers undergoing qualification, read on 2026-12-05. <https://cyber.gouv.fr/secnumcloud>
[^5]: Cloud Temple, *Large Language Model as a Service (LLMaaS)* and *LLMaaS — Concepts* documentation, read on 2026-12-05. <https://www.cloud-temple.com/en/products/large-language-model-as-a-service-llmaas/> · <https://docs.cloud-temple.com/en/llmaas/concepts>
[^6]: Cloud Temple, *Our public rates* (prices excluding tax), recorded on 2026-12-05. <https://www.cloud-temple.com/en/our-public-rates/>
[^7]: Outscale, *Pricing* (prices excluding tax, column "Public sector cloud (cloudgouv-eu-west-1)") and *Subscribing to a Mistral LLM Service and Deploying it* documentation, recorded on 2026-12-05. <https://en.outscale.com/pricing/> · <https://docs.outscale.com/en/userguide/Subscribing-to-a-Mistral-LLM-Service-and-Deploying-it.html>
[^8]: OVHcloud, *Bare Metal SecNumCloud*, read on 2026-12-05. <https://www.ovhcloud.com/en/bare-metal/secnumcloud/>
[^9]: Orange, press release *New SecNumCloud qualification: Orange Business expands its trusted cloud portfolio for critical applications and AI*, 7 October 2026, and Orange Business, *Cloud Avenue & SecNumCloud*, read on 2026-12-05. <https://www.orange.com/en/press-release/new-secnumcloud-qualification-orange-business-expands-its-trusted-cloud-portfolio-for-critical-applications-and-ai-505984> · <https://www.orange-business.com/fr/solutions/cloud-avenue-secnumcloud>
[^10]: S3NS, *PREMI3NS, the Trusted Cloud by S3NS*, list of services, read on 2026-12-05. <https://www.s3ns.io/en/offers/premi3ns-trusted-cloud>
[^11]: Le Monde Informatique, *Mistral AI s'allie à NumSpot pour proposer une IA hébergée en France* (Mistral AI teams up with NumSpot to offer AI hosted in France), 16 September 2026. <https://www.lemondeinformatique.fr/actualites/lire-mistral-ai-s-allie-a-numspot-pour-proposer-une-ia-hebergee-en-france-100789.html>
[^12]: Edgeless Systems, *Privatemode — Pricing* (prices excluding VAT) and *Models overview*, recorded on 2026-12-15; *Data Processing Agreement*, updated 24 July 2026, read on 2026-12-15. <https://www.privatemode.ai/pricing> · <https://docs.privatemode.ai/models/overview> · <https://www.privatemode.ai/dpa>
[^13]: Prem AI, *Models and pricing* and *Trust and compliance*, recorded on 2026-12-15. <https://docs.prem.io/models-and-pricing> · <https://docs.prem.io/trust-and-compliance>
[^14]: Tinfoil, *Pricing*, recorded on 2026-12-15. <https://tinfoil.sh/pricing>
[^15]: Cohere, *Model Vault Encrypted* documentation, read on 2026-12-15. <https://docs.cohere.com/docs/model-vault/encrypted> · <https://docs.cohere.com/docs/model-vault/encrypted/supported-models> · <https://docs.cohere.com/docs/model-vault/encrypted/faq>
[^16]: NEAR AI, *Private inference*, *Available Models* and *Move from Direct to Gateway*, read on 2026-12-15. <https://docs.near.ai/cloud/private-inference/> · <https://docs.near.ai/cloud/models> · <https://docs.near.ai/cloud/guides/direct-to-gateway>
[^17]: Phala, *Confidential AI API*, read on 2026-12-15. <https://docs.phala.com/phala-cloud/confidential-ai/confidential-model/confidential-ai-api>
[^18]: Venice, *TEE and E2EE models*, read on 2026-12-15. <https://docs.venice.ai/guides/features/tee-e2ee-models>
[^19]: Channel Insider, *OpenAI Begins Alpha Testing Private Inference to Protect Data During AI Processing*, 26 November 2026. <https://www.channelinsider.com/enterprise/news-openai-private-inference-alpha-msp/>
[^20]: OVHcloud Labs, *Confidential computing — Attestation Service (OCCAM)*, read on 2026-12-05. <https://labs.ovhcloud.com/en/confidential-computing-occam/>
[^21]: Google Cloud, *Verifiable, private AI: Google Cloud expands Confidential Computing frontiers*, 24 June 2026. <https://cloud.google.com/blog/products/identity-security/verifiable-trust-in-the-ai-era-whats-new-in-confidential-computing>
[^22]: IONOS, press release *Zero Trust für sensible Workloads: IONOS Cloud startet Confidential Computing*, 18 September 2026. <https://www.ionos.de/newsroom/news/zero-trust-fuer-sensible-workloads-ionos-cloud-startet-confidential-computing/>
[^23]: STACKIT, *Confidential*, read on 2026-12-05. <https://stackit.com/en/products/confidential>
[^24]: ActuIA, *IA générative à l'hôpital : le Resah attribue deux marchés plafonnés à 100 millions d'euros* (generative AI in hospitals: Resah awards two contracts capped at 100 million euros), 17 September 2026. <https://www.actuia.com/actualite/ia-generative-a-lhopital-le-resah-attribue-deux-marches-plafonnes-a-100-millions-deuros/>
[^25]: Conseil national des barreaux, *Avocat+ : Votre exercice augmenté, en toute souveraineté* (Avocat+: your augmented practice, in full sovereignty), 23 October 2026. <https://cnb.avocat.fr/actualite/avocat-votre-exercice-augmente-en-toute-souverainete>
[^26]: Le Monde Informatique, *La plateforme Wimi qualifiée SecNumCloud* (the Wimi platform qualified SecNumCloud), updated 25 May 2026. <https://www.lemondeinformatique.fr/actualites/lire-la-plateforme-wimi-qualifiee-secnumcloud-maj-100240.html>
[^27]: *Private Inference Observatory*, repository `amiller/awesome-private-inference` (analyses under CC-BY 4.0 license), read on 2026-12-05. <https://amiller.github.io/awesome-private-inference/>
[^28]: DINUM, *Panorama des solutions IA sur étagère pour les administrations publiques* (overview of off-the-shelf AI solutions for public administrations), read on 2026-12-05. <https://ia.numerique.gouv.fr/ressources/panorama-des-solutions-ia-sur-etagere-pour-les-administrations-publiques/>
[^29]: Maple, *Proof*, *Maple Proxy*, *Pricing* and *Terms*, read on 2026-12-15. <https://maple.ai/proof> · <https://maple.ai/proxy-api> · <https://maple.ai/pricing> · <https://maple.ai/terms>
[^30]: enclaive, *Buckypaper* and *Garnet*, read on 2026-12-05. <https://www.enclaive.io/platform/buckypaper> · <https://www.enclaive.io/platform/garnet>
[^31]: Eviden, *Confidential VM*, read on 2026-12-05. <https://eviden.com/en/products/cybersecurity/data-protection/pet/confidential-vm>
[^32]: T Cloud Public, *Confidential Computing*, read on 2026-12-05. <https://www.t-cloud-public.com/en/data-security-gdpr-cloud/confidential-computing>
[^33]: Cohere, *Pricing*, *Model Vault* section, recorded on 2026-12-15. <https://cohere.com/pricing>
[^34]: NEAR AI, *Models* (prices and privacy tiers) and *Privacy Policy*, recorded on 2026-12-15. <https://near.ai/models> · <https://near.ai/privacy-policy>
[^35]: Phala, *Pricing*, API catalog (`providers` field), *Trust Center* and *Terms*, recorded on 2026-12-15. <https://phala.com/pricing> · <https://inference.phala.com/v1/models> · <https://phala.com/trust> · <https://phala.com/terms>
[^36]: Venice, *API Pricing* and *Terms of Service*, recorded on 2026-12-15. <https://docs.venice.ai/pricing> · <https://venice.ai/legal/tos>
[^37]: Edgeless Systems, *Privatemode — Security*, read on 2026-12-15. <https://www.privatemode.ai/security-and-encryption>
[^38]: Tinfoil, *Security & Privacy FAQ*, read on 2026-12-15. <https://tinfoil.sh/security-and-privacy-faq>

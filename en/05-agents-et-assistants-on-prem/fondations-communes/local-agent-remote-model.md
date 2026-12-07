---
title: "🧭 Local Agent, Remote Model: the Intermediate Solutions"
description: "When the budget does not allow a compute machine, the agent and the data stay with you and only the model is rented: API with no retention, API in an enclave, then the case of the rented server."
sidebar:
  order: 6
last_modified: "2026-12-07"
prices_valid_as_of: "2026-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
  - "05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees"
---

> [!tip] In brief
> Running a good model at home takes an expensive machine. There is an intermediate setup: the agent, the documents and the memory stay on a small machine of your own, and only the model is rented, called through an API. The protection then depends on the API chosen: a promise to keep nothing, or an enclave you can verify. If you do not want to manage any hardware, the agent goes to a host as well, and the trust question arises a second time.

This page extends the three tiers of [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Sovereignty & Privacy]]. It details what exists between "everything at home" and "everything in the cloud".

---

## 🪜 Three situations

```mermaid
flowchart TD
    A[Budget for a compute machine?] -- Yes --> B[1. Everything at home]
    A -- No --> C[Ready to manage a small machine?]
    C -- Yes --> D[2. Local agent, remote model]
    C -- No --> E[3. Agent on a rented server]
```

| Situation | Where the agent runs | Where the model runs | Whom you trust |
| :-- | :-- | :-- | :-- |
| **1. Everything at home** | Your machine | Your machine | Yourself |
| **2. Local agent, remote model** | Your machine | At a provider | The model provider |
| **3. Agent on a rented server** | At a host | At a provider, or at the same host | The host and the model provider |

Situation 1 is the core of this guide: see [[02-materiel/index|Hardware]] and the [[04-blueprints/scenario-a-dev-lab|Blueprints]]. Its entry cost comes from the graphics memory ([[00-lexique/vram|VRAM]]) that models capable of driving an agent require. Situations 2 and 3 are the subject of this page.

---

## 🏠 Situation 2: the agent at home, the model rented

### What stays, what leaves

An agent with no local model is content with a modest machine: a mini-PC or a small server is enough for the agent software, the documents, the memory and the logs.

| Stays with you | Goes to the model provider |
| :-- | :-- |
| The documents and databases | Each request, with the document excerpts the agent judged useful |
| The agent's memory and its history | The tool results that the agent sends back to the model |
| The credentials and access to your software | The instructions given to the agent |
| The logs | |

Make no mistake: everything the agent reads in order to work ends up passing through the model provider, piece by piece. This setup protects your data at rest and your access. The protection of what is in transit depends on the API.

### Three families of API

| Family | Guarantee | Models | For which data |
| :-- | :-- | :-- | :-- |
| **No-retention API** from a major vendor ([[00-lexique/zero-data-retention\|ZDR]] clause) | Contractual, under US law | The best on the market | Data whose reading by a third party would be awkward, not serious |
| **European API with no retention by default** | Contractual, under European or Swiss law | Open models | The same, when a foreign state's order is the risk to rule out |
| **Enclave API** ([[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference\|confidential inference]]) | Technical, verifiable | Open models, narrow choice | Data whose reading by a third party would be serious |

What each type of guarantee is worth is detailed in [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|Contract, qualification, technical safeguards]].

---

## 🔑 Claude with no retention, in practice

### A subscription is not API access

A Claude subscription improves use of the app; the API is a separate product, billed separately[^1]. The difference matters for confidentiality:

- consumer plans (Free, Pro, Max, Ultra) are **excluded** from the no-retention agreement, including when they are used to run Claude Code[^2];
- the API falls under the commercial terms: retained data is never used for training without your express authorization[^2].

For an agent that processes a customer's data, you therefore need an API account opened in the name of the organization concerned, not the subscription of the person installing it.

### Route 1: Anthropic's ZDR agreement

- **How to obtain it.** You must contact Anthropic's sales team. The agreement is enabled organization by organization. No spending threshold, lead time or price is published[^2].
- **What it covers.** Calls to the Messages API, token counting, prompt caching, tools executed on your side (terminal, file editor, memory), and Claude Code used with an API key of the organization[^2].
- **What it does not cover.** The console and its sandbox, batch processing, the files API, code execution at Anthropic, the MCP connector, agents managed by Anthropic[^2]. An agent that wants to remain covered does not enable these features.
- **Excluded models.** Claude Fable and Claude Mythos (versions 5, 5.1 and 5.2) impose 30-day retention; the agreement does not apply to them, except with express authorization. Opus 5.5, Sonnet 5.5 and Haiku 5.5 are not among them[^2].
- **Exceptions.** Even with the agreement, Anthropic may retain data when the law requires it, or for up to two years when its automated safety systems flag an exchange[^2].
- **Location.** The direct API offers only two settings, "global" and "us": processing cannot be forced to take place in the European Union. The "us" setting costs 10% more[^3].

### Route 2: Claude through Amazon Bedrock

On Amazon Bedrock, it is AWS, not Anthropic, that processes the data[^2]. Four practical points:

- **No sharing with Anthropic.** AWS states that model providers have access neither to the logs nor to customers' requests and responses, and that this content is not used to train any model[^4][^5].
- **A self-service "no retention" mode.** The account is set per region with an API call (`PUT /v1/data_retention`, mode `none`). In this mode, AWS writes no request or response to durable storage, and blocks any call to a model that requires retention. There is no screen for this setting in the console[^5].
- **European regions.** Paris, Frankfurt, Ireland, Stockholm, Milan, Spain and Zurich, with a profile that keeps processing within the zone. A regional endpoint costs 10% more than the global endpoint[^6].
- **Not all models are open to everyone.** Opus 4.8, Opus 4.7, Sonnet 5 and Haiku 4.5 are accessible to any customer; Opus 5.5, Sonnet 5.5 and Haiku 5.5 depend on access criteria to be checked in the AWS console. Fable models also impose 30-day retention there, at AWS[^5][^6].

Before committing, query the target model (`GET /v1/models/<identifier>`): the response lists the retention modes it accepts. AWS's documentation shows the `none` mode only for Opus 4.8[^5].

### Is it more expensive?

No surcharge is published for no-retention itself, neither at Anthropic nor at AWS. What you pay for is the processing location: 10% more in both cases[^3][^6].

> [!warning] The limit common to both routes
> Anthropic and AWS are US companies. No retention is a commitment you cannot verify, and US law applies to what transits. See [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|Contract, qualification, technical safeguards]].

---

## 🇪🇺 European APIs with no retention

Several European hosts serve open models and state that they keep nothing of the requests, with no special procedure.

| Provider | What it states | Location |
| :-- | :-- | :-- |
| **OVHcloud AI Endpoints** | Keeps only the data needed for billing; no training on your data[^7] | European Union |
| **IONOS AI Model Hub** | Requests and responses never logged nor written to durable storage, never consulted by its staff; only call metadata is kept[^8] | Germany |
| **Infomaniak AI Tools** | Requests neither recorded nor used for training[^9] | Switzerland |
| **Mistral** | No retention on reasoned request, granted at its discretion, for stateless calls of paid accounts[^10] | France |

"No retention" does not mean "no trace": the provider keeps billing data and call metadata[^7][^8], which in practice means who called, when and for what volume. The content of requests is not among it, but these traces exist.

These are statements from public pages. Before signing, read the contractual terms and the data processing agreement, and check that the proposed model handles your task (see [[06-mise-en-oeuvre/evaluate-local-model|Evaluate a local model]]).

For a technical rather than declarative guarantee, see [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|Confidential inference]].

---

## ✂️ Reducing what leaves

Whatever the API, three settings limit what leaves your premises.

- **Sort by sensitivity.** Not all documents have the same value. An agent can be configured never to open certain folders, or to process the most sensitive ones with a small local model and the rest with the API.
- **Mask before sending.** A filter placed between the agent and the API replaces names, addresses and numbers with markers, then restores them in the response. Presidio, a free tool under the MIT license, does this job. Its warning applies to all tools of this kind: since detection is automatic, nothing guarantees that it finds all sensitive information[^11]. Masking reduces exposure; it does not replace the choice of API.
- **Close the other exits.** An agent does not only talk to the model. Disable telemetry, keep logs local, and allow outbound traffic only to the address of the chosen API. A web search tool, for example, sends your questions to one more third party. The grid in [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Sovereignty & Privacy]] serves to check these points.

---

## ☁️ Situation 3: the agent on a rented server

Without a machine of your own, the agent, the documents and the memory go to a host. The host can then, materially, read the server's disk and memory. You trust twice: the agent's host and the model provider.

| Setup | Agent's host | Model provider | Weakest guarantee in the chain |
| :-- | :-- | :-- | :-- |
| **A.** Ordinary virtual server + no-retention API | Can read | Promises to keep nothing | Contractual |
| **B.** SecNumCloud-qualified host, model served within the same perimeter | Supervised and audited access, sheltered from non-European laws | The same | Legal and organizational |
| **C.** Confidential virtual machine + enclave API | Cannot read by software | Cannot read by software | Technical, with its limits |
| **D.** Confidential virtual machine with graphics card | Cannot read by software | Yourself, in the enclave | Technical, with its limits |
| **E.** Machine of your own (situations 1 and 2) | You | Depending on the API | That of the API, or no dependency |

What to know about each setup:

- **A** is the simplest and cheapest. It suits data whose reading by a third party would not be serious.
- **B** rules out a foreign state's order and negligence. It does not remove the host's ability to read. Check that the model service is within the qualified perimeter.
- **C** extends the technical guarantee to the whole chain. Both enclaves have the limits described in [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|Confidential inference]].
- **D** amounts to renting a protected compute machine and installing the model on it yourself. It is the most expensive and most technical setup: it requires the skills of situation 1, without the hardware.
- **E** remains the reference: the only setup where nobody but you has control of the machine.

---

## ✅ How to choose

Ask the question per piece of data, not per tool: what happens if this document is read by a third party without your knowing?

| Answer | Sufficient setup |
| :-- | :-- |
| "Nothing serious" | Agent at home or on a rented server, no-retention API |
| "It would be awkward, and we must rule out a foreign order" | Agent at home, European no-retention API; or setup B |
| "We would lose a contract or a lawsuit" | Agent at home, enclave API; or everything at home |
| "The law or the customer forbids any exit" | Everything at home (situation 1) |

The same organization often combines two setups: everyday work through an API, sensitive work locally.

---

## 🔗 See also

- [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|🔒 Sovereignty & Privacy]] — the three deployment tiers and the audit grid
- [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|⚖️ Contract, qualification, technical safeguards]] — what each guarantee is worth
- [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|🛡️ Confidential inference]] — providers, prices, limits
- [[05-agents-et-assistants-on-prem/fondations-communes/possible-architectures|🏗️ Possible Architectures]] — taxonomy of agents and sizing
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]

[^1]: Anthropic, *I have a paid Claude subscription. Why do I have to pay separately to use the Claude API and Console?* ("the Claude API is billed separately"), updated 30 October 2026, read on 2026-12-04. <https://support.claude.com/en/articles/9876003-i-have-a-paid-claude-subscription-pro-max-team-or-enterprise-plans-why-do-i-have-to-pay-separately-to-use-the-claude-api-and-console>
[^2]: Anthropic, *API and data retention* (request to the sales team, covered and excluded scope, models subject to 30-day retention, retention on flagging, role of the cloud provider on Amazon Bedrock), read on 2026-12-04. <https://platform.claude.com/docs/en/manage-claude/api-and-data-retention>
[^3]: Anthropic, *Data residency* (`inference_geo`: `global` or `us`; rate multiplied by 1.1 for `us`), read on 2026-12-04. <https://platform.claude.com/docs/en/manage-claude/data-residency>
[^4]: AWS, *Amazon Bedrock — Data protection* ("the model providers don't have access to those accounts") and *Amazon Bedrock FAQs* (inputs and outputs neither shared with model providers nor used for training), read on 2026-12-04. <https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html> · <https://aws.amazon.com/bedrock/faqs/>
[^5]: AWS, *Amazon Bedrock — Data retention* (modes `none`, `default`, `aws_review`; setting per account and per region; `allowed_modes` per model; Claude Fable models retained for up to 30 days), read on 2026-12-04. <https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html>
[^6]: Anthropic, *Claude in Amazon Bedrock* (models and access conditions, regions, "EU" inference profile, "Regional endpoints carry a 10 percent pricing premium over global endpoints"), read on 2026-12-04. <https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock>
[^7]: OVHcloud, *AI Endpoints* ("We keep only the data required for billing purposes"; service hosted in the European Union), commercial page read on 2026-12-04. <https://www.ovhcloud.com/en/public-cloud/ai-endpoints/>
[^8]: IONOS, *AI Model Hub — Data handling* (content "never logged", nor written "to persistent storage"; inference in data centers in Germany), read on 2026-12-04. <https://docs.ionos.com/cloud/ai/ai-model-hub/governance-and-compliance/data-handling.md>
[^9]: Infomaniak, *AI Services* ("Your queries are neither recorded nor used to train models"; data centers in Switzerland), commercial page read on 2026-12-04. <https://www.infomaniak.com/en/hosting/ai-services>
[^10]: Mistral AI, *Can I activate Zero Data Retention (ZDR)?* ("available only with pay-as-you-go and only for stateless API calls"; request reviewed "at our discretion"), read on 2026-12-04. <https://help.mistral.ai/en/articles/347612-can-i-activate-zero-data-retention-zdr>
[^11]: Presidio, project repository (MIT license; "there is no guarantee that Presidio will find all sensitive information"), read on 2026-12-04. <https://github.com/data-privacy-stack/presidio>

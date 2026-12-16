---
title: "🧭 Local Agent, Remote Model: the Intermediate Solutions"
description: "When the budget does not allow a compute machine, the agent and the data stay with you and only the model is rented: API with no retention, API in an enclave, then the case of the rented server."
sidebar:
  order: 6
last_modified: "2026-12-16"
prices_valid_as_of: "2026-12"
freshness: volatile
prerequisites:
  - "07-confidentialite/sovereignty-and-privacy"
  - "07-confidentialite/contract-vs-technical-guarantees"
last_verified: "2026-12-15"
verified_by: "Opus 5.5"
---

> [!tip] In brief
> Running a good model at home takes an expensive machine. There is an intermediate setup: the agent, the documents and the memory stay on a small machine of your own, and only the model is rented, called through an API. The protection then depends on the API chosen: a promise to keep nothing, or an enclave you can verify. If you do not want to manage any hardware, the agent goes to a host as well, and the trust question arises a second time.

This page extends the levels of protection of [[07-confidentialite/sovereignty-and-privacy|Sovereignty & Privacy]]. It details what exists between "everything at home" and "everything in the cloud".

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
| **Enclave API** ([[07-confidentialite/confidential-inference\|confidential inference]]) | Technical, verifiable | Open models, narrow choice | Data whose reading by a third party would be serious |

What each type of guarantee is worth is detailed in [[07-confidentialite/contract-vs-technical-guarantees|Contract, qualification, technical safeguards]].

---

## 🔑 Claude with no retention, in practice

### A subscription is not API access

A Claude subscription improves use of the app; the API is a separate product, billed separately[^1]. The difference matters for confidentiality:

- consumer plans (Free, Pro, Max, Ultra) are **excluded** from the no-retention agreement, including when they are used to run Claude Code[^2];
- team plans (Team and Enterprise) fall under the commercial terms, but their apps are **not covered** either: conversations stay there until you delete them, then are erased within 30 days. The only exception is Claude Code on Enterprise, which Anthropic must enable[^2][^12];
- the API falls under the commercial terms: retained data is never used for training without your express authorization[^2].

For an agent that processes a customer's data, you therefore need an API account opened in the name of the organization concerned, not the subscription of the person installing it. For a European customer, the contract is concluded with Anthropic's Irish subsidiary, under Irish law, and the data processing agreement (DPA) is part of it automatically[^13]. The parent company remains American.

### Without a special agreement: 30 days

With an ordinary API key, Anthropic undertakes to erase requests and responses within 30 days. An exchange that its automated systems flag as contrary to its rules can be kept for up to two years, and the scores of that classification for up to seven years[^12]. Its technical documentation states that content is not retained by default, but refers to this policy for the general rule[^2]: count on 30 days, not zero.

### Route 1: Anthropic's ZDR agreement

- **How to obtain it.** You must contact Anthropic's sales team. The agreement is enabled organization by organization. No spending threshold, lead time or price is published[^2].
- **What it covers.** Calls to the Messages API, token counting, prompt caching, tools executed on your side (terminal, file editor, memory), and Claude Code used with an API key of the organization[^2].
- **What it does not cover.** The console and its sandbox, batch processing, the files API, code execution at Anthropic, the MCP connector, agents managed by Anthropic[^2]. An agent that wants to remain covered does not enable these features, and does not count on the API to refuse them: the request goes through, and its data falls outside the agreement. Anthropic's web search, in its recent versions, is covered only with a setting (`allowed_callers` set to `direct`)[^2].
- **Excluded models.** Claude Fable and Claude Mythos (versions 5, 5.1 and 5.2) impose 30-day retention; the agreement does not apply to them, except with express authorization. Opus 5.5, Sonnet 5.5 and Haiku 5.5 are not among them[^2].
- **Exceptions.** Even with the agreement, Anthropic may retain data when the law requires it, or for up to two years when its automated safety systems flag an exchange[^2].
- **Location.** The direct API offers only two settings, "global" and "us": processing cannot be forced to take place in the European Union, and what is retained is retained in the United States. The "us" setting costs 10% more. The rule is the same for Claude Platform on AWS, which Anthropic itself operates and which must not be confused with Bedrock[^3].

### Route 2: Claude through Amazon Bedrock

On Amazon Bedrock, it is AWS, not Anthropic, that processes the data[^2]. Five practical points:

- **No sharing with Anthropic.** AWS states that model providers have access neither to the logs nor to customers' requests and responses, and that this content is not used to train any model[^4][^5].
- **A self-service "no retention" mode.** The account is set region by region, with an API call (mode `none`), with no screen in the console. Bedrock has two endpoints, `bedrock-mantle` and `bedrock-runtime`, whose settings are separate: if you use both, set both. In this mode, AWS writes no request or response to durable storage, and blocks any call to a model that requires retention[^5].
- **What AWS keeps anyway.** Even in `none` mode, an image that its filters take for child sexual abuse material can be retained and examined. Fable models, for their part, impose up to 30 days of retention of all exchanges, at AWS, whose staff can read those that the filter flags[^5][^14].
- **An "EU" zone, not a country.** Called from Paris, Frankfurt, Ireland, Stockholm, Milan or Spain, the "EU" profile spreads the computation across these six regions: starting from Paris does not ensure processing in France. Zurich and London are also offered, but a call starting from them can be processed there, outside the European Union[^15]. A regional endpoint costs 10% more than the global endpoint[^6].
- **Not all models are open to everyone.** Opus 4.8, Opus 4.7, Sonnet 5 and Haiku 4.5 are accessible to any customer; Opus 5.5, Sonnet 5.5 and Haiku 5.5 depend on access criteria to be checked in the AWS console[^6].

Before committing, query the target model (`GET /v1/models/<identifier>`): the response lists the retention modes it accepts. AWS's documentation gives Opus 4.8 as an example of a model that accepts `none`. It says nothing explicit for Opus 5.5, Sonnet 5.5 and Haiku 5.5, but they do not appear in its list of models that require retention[^5][^14].

### And OpenAI?

The starting rule is similar: 30 days of logs to monitor abuse, no training on API data without your agreement, and no-retention to be requested from the sales team[^16].

One difference matters for a European organization: OpenAI offers "Europe" projects (European Economic Area and Switzerland) where requests are stored and computed within the zone, which Anthropic's API does not allow. Access is requested from the sales team and costs 10% more for models released since 5 March 2026. Two limits: the processing of files and vector stores entrusted to OpenAI is not guaranteed within the zone, and account, usage and billing data are not covered[^17].

### Is it more expensive?

No surcharge is published for no-retention itself, neither at Anthropic, nor at AWS, nor at OpenAI. What you pay for is the processing location: 10% more in all three cases[^3][^6][^17].

> [!warning] The limit common to these routes
> Anthropic, AWS and OpenAI are US companies. No retention is a commitment you cannot verify, and US law applies to what transits. See [[07-confidentialite/contract-vs-technical-guarantees|Contract, qualification, technical safeguards]].

---

## 🇪🇺 European APIs with no retention

Several European hosts serve open models and state that they keep nothing of the requests, with no special procedure. Mistral, for its part, keeps them for 30 days by default.

| Provider | What it states | Location |
| :-- | :-- | :-- |
| **OVHcloud AI Endpoints** | Keeps only the data needed for billing; no training on your data; service advertised as HDS-certified (health data)[^7] | European Union |
| **Scaleway Generative APIs** | Requests neither retained nor read by default; no training. Written exception: the content of a request that causes an error or looks malicious can be kept and read, for up to two weeks, except on a dedicated deployment[^18] | France (Paris) |
| **IONOS AI Model Hub** | Requests and responses never logged nor written to durable storage, never consulted by its staff; only call metadata is kept[^8] | Germany |
| **Infomaniak AI Tools** | Requests neither recorded nor used for training[^9] | Switzerland |
| **Mistral** | 30 days of retention by default, to monitor abuse[^19]. No retention on reasoned request, granted at its discretion, for stateless calls of paid accounts[^10] | European Union by default; temporary transfers outside the Union possible depending on the feature[^20] |

**At Mistral, not retaining and not training are two separate settings.** In free mode, your requests and responses can be used to train its models. With a paid account, it is still up to you to opt out, in the administration console, and opting out for the Vibe assistant does not apply to the API[^21].

"No retention" does not mean "no trace": the provider keeps billing data and call metadata[^7][^8], which in practice means who called, when and for what volume. The content of requests is not among it, but these traces exist.

These are statements from public pages. Before signing, read the contractual terms and the data processing agreement, and check that the proposed model handles your task (see [[06-mise-en-oeuvre/evaluate-local-model|Evaluate a local model]]).

For a technical rather than declarative guarantee, see [[07-confidentialite/confidential-inference|Confidential inference]].

### Other open-model APIs, and routers

- **US providers serve the same models.** Fireworks, Together, Groq and DeepInfra also state that they do not keep requests by default, apart from a few features, incidents and older accounts[^22]. But US law applies again.
- **The default setting has to be checked each time.** Nebius keeps requests and responses, to speed up its computations, until you enable no-retention[^23].
- **What is kept can leak.** On 21 November 2026, Together announced that an unknown party had downloaded samples of requests from June and July 2026, set aside to test its software[^24].
- **A router adds an intermediary.** OpenRouter or Vercel AI Gateway give access to many models with a single key: one more company sees your requests in the clear. Routing only to no-retention providers is an option you have to enable, and Vercel specifies that it relies on each provider's own declaration. At OpenRouter, an ordinary account that enables it still accepts providers that keep requests to monitor abuse, until it selects "ZDR only"[^25].

---

## ✂️ Reducing what leaves

Whatever the API, three settings limit what leaves your premises.

- **Sort by sensitivity.** Not all documents have the same value. An agent can be configured never to open certain folders, or to process the most sensitive ones with a small local model and the rest with the API.
- **Mask before sending.** A filter placed between the agent and the API replaces names, addresses and numbers with markers, then restores them in the response. Presidio, a free tool under the MIT license, does this job. Its warning applies to all tools of this kind: since detection is automatic, nothing guarantees that it finds all sensitive information[^11]. Masking reduces exposure; it does not replace the choice of API.
- **Close the other exits.** An agent does not only talk to the model. Disable telemetry, keep logs local, and allow outbound traffic only to the address of the chosen API. A web search tool, for example, sends your questions to one more third party. The grid in [[07-confidentialite/sovereignty-and-privacy|Sovereignty & Privacy]] serves to check these points.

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
- **C** extends the technical guarantee to the whole chain. Both enclaves have the limits described in [[07-confidentialite/confidential-inference|Confidential inference]].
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

- [[07-confidentialite/sovereignty-and-privacy|🔒 Sovereignty & Privacy]] — the audit grid and choosing the level of protection
- [[07-confidentialite/contract-vs-technical-guarantees|⚖️ Contract, qualification, technical safeguards]] — what each guarantee is worth
- [[07-confidentialite/confidential-inference|🛡️ Confidential inference]] — providers, prices, limits
- [[05-agents-et-assistants-on-prem/fondations-communes/possible-architectures|🏗️ Possible Architectures]] — taxonomy of agents and sizing
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]

[^1]: Anthropic, *Why is Claude API usage billed separately from my paid Claude plan?*, 30 October 2026, read on 2026-12-15. <https://support.claude.com/en/articles/9876003-why-is-claude-api-usage-billed-separately-from-my-paid-claude-plan>
[^2]: Anthropic, *API and data retention*, read on 2026-12-15. <https://platform.claude.com/docs/en/manage-claude/api-and-data-retention>
[^3]: Anthropic, *Data residency*, read on 2026-12-15. <https://platform.claude.com/docs/en/manage-claude/data-residency>
[^4]: AWS, *Amazon Bedrock — Data protection* and *Amazon Bedrock FAQs*, read on 2026-12-15. <https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html> · <https://aws.amazon.com/bedrock/faqs/>
[^5]: AWS, *Amazon Bedrock — Data retention*, read on 2026-12-15. <https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html>
[^6]: Anthropic, *Claude in Amazon Bedrock*, read on 2026-12-15. <https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock>
[^7]: OVHcloud, *AI Endpoints*, commercial page read on 2026-12-15. <https://www.ovhcloud.com/en/public-cloud/ai-endpoints/>
[^8]: IONOS, *AI Model Hub — Data handling*, read on 2026-12-15. <https://docs.ionos.com/cloud/ai/ai-model-hub/governance-and-compliance/data-handling.md>
[^9]: Infomaniak, *AI Services*, commercial page read on 2026-12-15. <https://www.infomaniak.com/en/hosting/ai-services>
[^10]: Mistral AI, *Can I activate Zero Data Retention (ZDR)?*, read on 2026-12-15. <https://help.mistral.ai/en/articles/347612-can-i-activate-zero-data-retention-zdr>
[^11]: Presidio, project repository, read on 2026-12-15. <https://github.com/data-privacy-stack/presidio>
[^12]: Anthropic, *How long do you store my organization's data?*, 1 July 2026, read on 2026-12-15. <https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data>
[^13]: Anthropic, *Commercial Terms of Service*, in force on 17 June 2025 (preamble, articles C and M.7), read on 2026-12-15. <https://www.anthropic.com/legal/commercial-terms>
[^14]: AWS, *Amazon Bedrock abuse detection*, read on 2026-12-15. <https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html>
[^15]: AWS, *Claude Opus 5.5* model card ("Geo inference details"); same destinations on the Sonnet 5.5 and Haiku 5.5 cards; read on 2026-12-15. <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-5.html>
[^16]: OpenAI, *Data controls in the OpenAI platform*, read on 2026-12-15. <https://developers.openai.com/api/docs/guides/your-data>
[^17]: OpenAI, *Data residency*, read on 2026-12-15. <https://developers.openai.com/api/docs/guides/data-residency>
[^18]: Scaleway, *Understand the Generative APIs Privacy Policy*, revised on 3 October 2025, read on 2026-12-15. <https://www.scaleway.com/en/docs/generative-apis/security/data-privacy/>
[^19]: Mistral AI, *Privacy Policy*, section 5 ("thirty (30) rolling days to monitor abuse"), read on 2026-12-15. <https://legal.mistral.ai/terms/privacy-policy>
[^20]: Mistral AI, *Where do you store my data or my Organization's data?*, read on 2026-12-15. <https://help.mistral.ai/en/articles/347629-where-do-you-store-my-data-or-my-organization-s-data>
[^21]: Mistral AI, *Do you use my user data to train your Artificial Intelligence models?* and *Can I opt out of my input or output data being used for training?*, read on 2026-12-15. <https://help.mistral.ai/en/articles/347617-do-you-use-my-user-data-to-train-your-artificial-intelligence-models> · <https://help.mistral.ai/en/articles/455207-can-i-opt-out-of-my-input-or-output-data-being-used-for-training>
[^22]: Fireworks, *Zero Data Retention*; Together AI, *Zero data retention*; Groq, *Your Data in GroqCloud*; DeepInfra, *Data Privacy*; read on 2026-12-15. <https://docs.fireworks.ai/guides/security_compliance/data_handling> · <https://docs.together.ai/docs/administration/zero-data-retention> · <https://console.groq.com/docs/your-data> · <https://docs.deepinfra.com/account/data-privacy>
[^23]: Nebius, *Token Factory — Legal quick guide*, sections 3.3 and 4.1, read on 2026-12-15. <https://docs.tokenfactory.nebius.com/legal/legal-quick-guide>
[^24]: Together AI, *Security event: Prompt leakage for requests in June and July of 2026*, 21 November 2026. <https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026>
[^25]: OpenRouter, *Zero Data Retention*, read on 2026-12-15; Vercel, *AI Gateway Zero Data Retention (ZDR)*, 21 November 2026. <https://openrouter.ai/docs/guides/features/zdr> · <https://vercel.com/docs/ai-gateway/security-and-compliance/zdr>

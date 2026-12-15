---
title: "🔐 Zero Data Retention (ZDR)"
description: "Cloud LLM API contractual clause: no persistence, reuse or human review of prompts and responses for the covered models and endpoints."
aliases:
  - ZDR
  - Zero Retention Policy
  - Zero retention policy
tags:
  - lexique
  - compliance
sidebar:
  order: 71
last_modified: "2026-12-15"
last_verified: "2026-12-15"
verified_by: "Opus 5.5"
---

## 📝 Short definition

Contractual commitment (*Zero Data Retention*, "no data retention") of a model provider offering an API: for the covered models and features, it keeps neither your requests nor its responses once the response has been sent. It has to be requested or enabled, it has exceptions, and the customer has no way to verify it.

## 📖 Detailed definition

Under a ZDR clause, the content of exchanges is neither stored nor logged after the response. So nothing is left to be read, stolen or handed to a judge, apart from the exceptions below. The provider does keep billing data, however: who called, when, for what volume.

Two related things are not part of it:

- **Opting out of training.** A provider can promise not to train its models on your data, and still keep it for 30 days. OpenAI and Anthropic do not train on API data without your agreement, with or without ZDR; at Mistral, opting out is a separate setting[^1][^2][^3].
- **The data processing agreement** that the GDPR requires for personal data. A ZDR clause does not replace it.

### Without ZDR, what is kept

| Provider | Default rule | To obtain ZDR |
| :-- | :-- | :-- |
| **Anthropic** | Deletion within 30 days; up to 2 years for a flagged exchange[^4] | Request to the sales team, organization by organization[^2] |
| **OpenAI** | 30 days of logs, to monitor abuse[^1] | Prior approval, through the sales team[^1] |
| **Mistral** | 30 days, to monitor abuse[^5] | Reasoned request, paid accounts, at its discretion[^3] |
| **Amazon Bedrock** | Depends on the model: up to 30 days for Claude Fable, nothing for the Claude models released before Fable 5[^6] | `none` mode, self-service[^6] |
| **Microsoft Foundry** (OpenAI models on Azure) | A flagged exchange can be stored and reviewed by an employee[^7] | Form, under conditions; closes on 15 January 2027 for GPT-6.2 and later OpenAI models[^7] |

The procedure at Anthropic and Amazon, the case of OpenAI in Europe and the European hosts that keep nothing by default are in [[07-confidentialite/local-agent-remote-model|Local agent, remote model]].

## ⚠️ What ZDR does not cover (December 2026)

- **Anthropic's most powerful models.** Claude Fable and Mythos (versions 5, 5.1 and 5.2), called *Covered Models*, impose at least 30 days of retention on all platforms, except with express authorization. A variant in public beta, *Enterprise Frontier Safeguards*, places this data in storage the customer controls[^8].
- **Features that store by design**: files, batch processing, hosted agents, conversations. All three vendors exclude them[^1][^2][^3], and nothing guarantees that the API refuses them: at Anthropic, the request goes through and its data falls outside the agreement[^2].
- **Mistral's experimental models** (*Labs* and *Preview*), excluded from ZDR and from the training opt-out[^9].
- **Flagged content.** Anthropic can keep for up to two years an exchange that its systems flag[^2]; OpenAI keeps, for review by a person, an image that its filter takes for child sexual abuse material[^1].
- **The future.** Anthropic offered ZDR on its models, then released the most powerful ones without it from June 2026[^8]. OpenAI reserves the right to exclude a model for a given customer, after notifying them in writing[^1]. Check the list again with each new model.

## ⚠️ Not keeping is not the same as not seeing

ZDR governs what the provider **keeps**, not what it **sees**. Your data still leaves the organization, and the provider processes it in the clear while it answers.

| Requirement | ZDR | Enclave API | On-premise |
| :-- | :-- | :-- | :-- |
| Nothing is kept at the provider | ✅ promised, for what is covered | Depends on the offer | ✅ |
| The provider cannot read | ❌ | ✅ verifiable, with limits | ✅ |
| Nothing leaves your premises | ❌ | ❌ | ✅ |

For health data, no text says that ZDR exempts you from using an HDS-certified host: see [[07-confidentialite/sovereignty-and-privacy|Sovereignty & Privacy]].

## 💡 Why it matters

The retention period decides what a third party can still obtain. In 2025, a US court barred OpenAI from deleting conversations, including those of the API without a ZDR agreement (see [[07-confidentialite/what-happens-to-your-conversations|What Happens to Your Conversations with an Online AI]]). But ZDR remains a promise: for a technical guarantee, see [[00-lexique/confidential-computing|Confidential computing]]; for nothing to leave, an [[00-lexique/on-premise|on-premise]] model.

## 🔗 See also

- [[07-confidentialite/local-agent-remote-model|Local agent, remote model]]
- [[07-confidentialite/contract-vs-technical-guarantees|Contract, qualification, technical safeguards]]
- [[07-confidentialite/sovereignty-and-privacy|Sovereignty & Privacy]]
- [[00-lexique/confidential-computing|Confidential computing]]
- [[00-lexique/on-premise|On-Premise (AI)]]
- [[00-lexique/ai-glossary|📖 AI Glossary]]

[^1]: OpenAI, *Data controls in the OpenAI platform*, read on 2026-12-15. <https://developers.openai.com/api/docs/guides/your-data>
[^2]: Anthropic, *API and data retention*, read on 2026-12-15. <https://platform.claude.com/docs/en/manage-claude/api-and-data-retention>
[^3]: Mistral AI, *Can I activate Zero Data Retention (ZDR)?*, read on 2026-12-15. <https://help.mistral.ai/en/articles/347612-can-i-activate-zero-data-retention-zdr>
[^4]: Anthropic, *How long do you store my organization's data?*, 1 July 2026, read on 2026-12-15. <https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data>
[^5]: Mistral AI, *Privacy Policy*, section 5, read on 2026-12-15. <https://legal.mistral.ai/terms/privacy-policy>
[^6]: AWS, *Amazon Bedrock — Data retention* and *Amazon Bedrock abuse detection*, read on 2026-12-15. <https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html> · <https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html>
[^7]: Microsoft, *Data, privacy, and security for Foundry Models sold by Azure in Microsoft Foundry* and *Abuse monitoring* ("Modified abuse monitoring"), read on 2026-12-15. <https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy> · <https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/abuse-monitoring>
[^8]: Anthropic, *Covered Models*, read on 2026-12-15. <https://support.claude.com/en/articles/15425695-covered-models>
[^9]: Mistral AI, *Commercial Terms of Service*, in force on 25 September 2026, article 4.3, read on 2026-12-15. <https://legal.mistral.ai/terms/commercial-terms-of-service>

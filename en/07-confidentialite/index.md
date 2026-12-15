---
title: "🔐 Confidentiality: where your data goes"
description: >
  What an online AI service keeps of your conversations, what the law requires, what each guarantee
  is worth, and the solutions when you have no compute machine of your own.
sidebar:
  order: 1
last_modified: "2026-12-15"
---

Before choosing a tool or a machine, one question comes up: where does the data go, and who can read it?

This chapter answers it in the order the question arises: the risk first, then the law, the guarantees, and finally what is on sale. It explains legal texts and what they change for your data; it is no substitute for a lawyer's advice on your case.

---

## 📋 Pages in this chapter

- **[[07-confidentialite/what-happens-to-your-conversations|👁️ What Happens to Your Conversations with an Online AI]]**
  What consumer assistants keep, infer and monetize; what research has measured on profiling and influence on purchases; what a local model changes.

- **[[07-confidentialite/sovereignty-and-privacy|🔒 Sovereignty & Privacy]]**
  6-criterion grid (data, model, memory, telemetry, offline, verdict), 15-minute audit protocol, GDPR/AI Act/HDS context, practical checklist.

- **[[07-confidentialite/contract-vs-technical-guarantees|⚖️ Contract, qualification, technical safeguards: what a guarantee is worth]]**
  What a contract, a SecNumCloud qualification, a hardware enclave and a machine of your own really prevent, threat by threat.

- **[[07-confidentialite/confidential-inference|🛡️ Confidential inference]]**
  The model in an enclave the customer verifies: principle, European and non-European providers, look-alikes, known limits.

- **[[07-confidentialite/local-agent-remote-model|🧭 Local agent, remote model]]**
  Intermediate solutions when the budget does not allow a compute machine: API with no retention, API in an enclave, rented server.

- **[[07-confidentialite/confidential-ai-offers|📇 AI offers with enhanced confidentiality]]**
  Dated list: AI on SecNumCloud-qualified infrastructure, model APIs in an enclave the customer verifies, building blocks to assemble, ready-to-use assistants.

---

## 🗂️ Five levels of protection, and where to read next

From the online assistant to the model running on your own machine, solutions fall into five levels. Here is what protects your data at each one, and the page that details it.

| Level | What protects your data | What remains possible | To read |
| :-- | :-- | :-- | :-- |
| **1. Consumer assistant** | Settings and terms of use | Retention, review by people, training depending on settings | [[07-confidentialite/what-happens-to-your-conversations\|What Happens to Your Conversations with an Online AI]] |
| **2. API with no retention** | A written promise: keep nothing | The provider reads the request in clear while it answers, and you cannot verify the promise | [[07-confidentialite/local-agent-remote-model\|Local Agent, Remote Model: the Intermediate Solutions]] |
| **3. Qualified European host** (SecNumCloud) | European law and audits | The host is still physically able to read; a French judge can ask it for your data | [[07-confidentialite/contract-vs-technical-guarantees\|Contract, Qualification, Technical Safeguards: What a Guarantee Is Worth]] |
| **4. Verified enclave** | The hardware: the host cannot read by software, and your machine checks it | An attack on the server itself; who calls and when remains visible | [[07-confidentialite/confidential-inference\|Confidential Inference: the Model in an Enclave]] |
| **5. Model on your own machine** | Nothing leaves | Everything rests on you: network, access, theft of the machine | [[06-mise-en-oeuvre/local-inference-security\|Local inference security]] |

**Levels 3 and 4 do not rank one above the other.** Level 3 shields you from non-European laws; level 4 stops the host from reading, but does not change the law it is subject to. Depending on what you fear, one or the other suits better: see [[07-confidentialite/confidential-ai-offers|AI Offers with Enhanced Confidentiality: What Exists]].

The page [[07-confidentialite/sovereignty-and-privacy|Sovereignty & Privacy]] groups these solutions into three "tiers": roughly, Tier 1 matches level 2, Tier 2 level 3, Tier 3 level 5.

---

## 🔗 See also

- [[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] — what an agent can do with your data once it has access
- [[06-mise-en-oeuvre/local-inference-security|🔒 Local inference security]] — protecting the server that runs the model
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]] · [[00-lexique/confidential-computing|Confidential computing]] · [[00-lexique/on-premise|On-Premise (AI)]]

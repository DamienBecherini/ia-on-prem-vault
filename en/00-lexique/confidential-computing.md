---
title: "🛡️ Confidential Computing"
description: "Hardware technique that keeps data encrypted while it is processed, in an enclave the machine's host cannot open and the customer can verify remotely."
aliases:
  - Confidential Computing
  - Hardware enclave
  - TEE
  - Trusted Execution Environment
  - Remote attestation
tags:
  - lexique
  - compliance
last_modified: "2026-12-04"
---

## 📝 Short definition

Hardware technique (*confidential computing*) that keeps data encrypted while a server processes it, not only when it is stored or in transit. Processing takes place in an **enclave**: a zone of the machine that the host itself cannot read.

## 📖 Detailed definition

Classic encryption protects data in two states: at rest on a disk, and in transit over the network. To process it, the server must decrypt it in memory, where a host administrator can in principle read it. Confidential computing covers this third state.

It rests on three elements:

- **The enclave** (*Trusted Execution Environment*, TEE). The processor encrypts a virtual machine's memory with a key that it generates and keeps. Neither the host's system nor its staff have access to it. The two common server techniques are **SEV-SNP** at AMD and **TDX** at Intel. For AI, the graphics card must run in an equivalent mode, otherwise the data leaves the enclave at the moment of computation.
- **Remote attestation.** The enclave produces a report signed by the processor manufacturer. This report describes the hardware and the fingerprint of the loaded software.
- **Verification by the customer.** Before sending any data, the customer's software checks this report, compares it with the program the provider has published, then encrypts its data for this enclave only.

Without the third element, the first two prove nothing to the party sending the data.

## 💡 Why it matters

It is the only **technical** guarantee available when the computation runs on someone else's machine. A contract, a [[00-lexique/zero-data-retention|ZDR]] clause or a qualification commits the host not to read; a verified enclave prevents it by construction. It opens a path between the ordinary cloud API and the [[00-lexique/on-premise|on-premise]] server: renting computing power without handing over your data in the clear.

Applied to a language model, this is called **confidential inference**: see [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|Confidential inference]] for providers and prices.

## ⚠️ Common pitfalls

- **Believing an enclave makes the server impregnable.** It protects against access by software. Attacks published in 2025 and 2026 go through physical access to the machine or through its firmware.
- **Trusting the word "confidential".** If no software on your side verifies the attestation, the guarantee remains a promise from the provider.
- **Forgetting the graphics card.** An enclave limited to the processor does not protect a model that computes on an ordinary graphics card.
- **Thinking you no longer trust anyone.** Trust moves: from the host to the processor manufacturer, and to those who review the published code.
- **Forgetting metadata.** Who calls, when and for what volume remains visible to the provider.

## 📚 Going further

1. [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|Contract, qualification, technical safeguards]] *(what each type of guarantee is worth)*
2. [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|Confidential inference]] *(providers, prices, known limits)*
3. [[05-agents-et-assistants-on-prem/fondations-communes/local-agent-remote-model|Local agent, remote model]] *(how to put it together)*

## 🔗 See also

- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]
- [[00-lexique/on-premise|On-Premise (AI)]]
- [[00-lexique/ai-glossary|📖 AI Glossary]]

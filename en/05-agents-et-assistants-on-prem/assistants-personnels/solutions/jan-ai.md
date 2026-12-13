---
title: "Jan.ai"
description: Open desktop application (Apache-2.0) to chat with a local model, with no statistics unless you accept them; install v0.8.8 at least.
sidebar:
  order: 4
last_modified: "2026-12-12"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!tip] In brief
> Jan is a free and open application that installs like any software and runs an AI on your computer. It is the simplest way to get started: no account, nothing to configure, and no statistics sent without your consent. It suits one person on their workstation, not a team. Take the latest version: the previous ones have serious flaws.

> [!warning] Verdict: ✅ sovereign by default
> Pick it to discover local AI on your own workstation. For a team or to query many documents, take Open WebUI or AnythingLLM. **Install v0.8.8 at the minimum.** This verdict is about the data path, not about the application's security.
>
> **Local model**: built-in llama.cpp engine ([[00-lexique/gguf|GGUF]] models), on Windows, Linux and Apple Silicon Macs. **Not on Intel Macs**: local models no longer work there since v0.8.5, and staying on v0.8.4 leaves the flaws open; take another tool[^1].

## 📤 What leaves the machine by default

- **Nothing with a local model**, once it is downloaded. Statistics are offered at first launch and are only sent if you accept; they do not contain the conversations[^2].
- **Your conversations, if you add an online provider** (OpenAI, Anthropic, Mistral…): Jan offers it, nothing forces it[^3].

## ⚠️ Pitfalls

- **The local server has no key.** Jan can serve its model to other software on `127.0.0.1:1337`, without authentication as long as the API key is empty. To configure: a key, always before moving the listening to `0.0.0.0`[^4].
- **A web interface hosted elsewhere is refused** as long as its address is not in “Trusted Hosts”; the same goes for a browser extension, a domain name or a proxy. Scripts are not affected[^4][^5].

## 🛡️ Security advisories

Eleven advisories published on 29 October 2026, two of them critical, all fixed in 0.8.8 at the latest. The most serious: a click on a malicious link in a response ran code on the machine[^5]. No version has come out since 28 October, and the last commit dates from 18 November: a pace to watch[^6].

## 🔗 See also

[[06-mise-en-oeuvre/getting-started-with-ollama|🚀 Getting started with Ollama]] · [[04-blueprints/scenario-a-dev-lab|Scenario A]] · [[02-materiel/apu-and-unified-memory|APU & unified memory]]

## 📚 Sources

[^1]: janhq, *Jan v0.8.5*, “Migration” section, 2026-10-08. <https://github.com/janhq/jan/releases/tag/v0.8.5>
[^2]: Jan Docs, *Privacy* (“Zero data collection until you say so”), accessed 2026-12-12. <https://www.jan.ai/docs/desktop/privacy>
[^3]: janhq, *jan*, README (“Everything runs locally when you want it to”), accessed 2026-12-12. <https://github.com/janhq/jan>
[^4]: Jan Docs, *API Server*, accessed 2026-12-12. <https://www.jan.ai/docs/desktop/api-server>
[^5]: janhq, *Jan v0.8.8*, 2026-10-28, and security advisories, including GHSA-j6hv-vhmg-vpj6 (critical), accessed 2026-12-12. <https://github.com/janhq/jan/releases/tag/v0.8.8> · <https://github.com/janhq/jan/security/advisories>
[^6]: janhq, *jan*, releases and commit history, accessed 2026-12-12. <https://github.com/janhq/jan/releases> · <https://github.com/janhq/jan/commits>

---
title: "Jan.ai"
description: Open desktop application (Apache-2.0) to chat with a local model, with no statistics unless you accept them; install v0.8.8 at least.
sidebar:
  order: 4
last_modified: "2026-12-13"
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

## ✅ Strengths

- **The simplest way to get started**: a desktop application, without an account, without Docker or a server to configure.
- **The engine is provided**: llama.cpp is included in the installer and runs [[00-lexique/gguf|GGUF]] models on the graphics card, with CUDA for NVIDIA and Vulkan for the others, on Windows, Linux and Apple Silicon Macs[^1].
- **A local OpenAI-compatible API** on `127.0.0.1:1337`, to connect other software to your workstation's model[^2].
- **No statistics without your consent**, and never the content of the conversations[^3].

## ⚠️ Limits and risks

- **Not on Intel Macs.** Local models no longer work there since v0.8.5, and staying on v0.8.4 leaves the flaws open: take another tool[^1].
- **One person, one workstation.** No accounts or sharing: for a team, Open WebUI or AnythingLLM.
- **Not much made for documents**: it is not primarily a tool for searching a document base ([[00-lexique/rag|RAG]]).
- **The local server has no key.** Without an API key, it answers any software on the machine. To configure: a key, always before moving the listening to `0.0.0.0`[^2].
- **A web interface hosted elsewhere is refused** as long as its address is not in “Trusted Hosts”; the same goes for a browser extension, a domain name or a proxy. Scripts are not affected[^2][^4].
- **Security advisories.** Eleven advisories published on 29 October 2026, two of them critical, all fixed in 0.8.8 at the latest. The most serious: a click on a crafted link in a response ran code on the machine[^4]. No version has come out since 28 October, and the last commit dates from 18 November: a pace to watch[^5].

## 🔒 Sovereignty and privacy

- **Data**: with a local model, conversations and history stay on the machine; the vendor sees neither your conversations, nor your settings, nor your model choices[^3].
- **Model**: local through the built-in engine. Your conversations only leave if you add an online provider (OpenAI, Anthropic, Mistral…): Jan offers it, nothing forces it[^6].
- **Telemetry**: offered at first launch, it is only sent if you accept, to PostHog in Europe, tied to a random identifier[^3].
- **Offline**: yes, once the models are downloaded.

## 🔗 See also

[[06-mise-en-oeuvre/getting-started-with-ollama|🚀 Getting started with Ollama]] · [[04-blueprints/scenario-a-dev-lab|Scenario A]] · [[02-materiel/apu-and-unified-memory|APU & unified memory]]

## 📚 Sources

[^1]: janhq, *Jan v0.8.5*, “Migration” section (“The engine (llama.cpp 0.5.0, build b11146) is bundled in the installer”; CUDA 13 for NVIDIA, Vulkan for the other cards; Intel Macs without local models), 2026-10-08. <https://github.com/janhq/jan/releases/tag/v0.8.5>
[^2]: Jan Docs, *API Server* (“Jan provides a built-in, OpenAI-compatible API server that runs entirely on your computer”; `http://127.0.0.1:1337/v1`), accessed 2026-12-13. <https://www.jan.ai/docs/desktop/api-server>
[^3]: Jan Docs, *Privacy* (“Zero data collection until you say so”; “Jan will never peek at your chats, settings, or model choices”; “PostHog EU handles our analytics”; “Everything's tied to a random ID”), accessed 2026-12-13. <https://www.jan.ai/docs/desktop/privacy>
[^4]: janhq, *Jan v0.8.8*, 2026-10-28, and security advisories, including GHSA-j6hv-vhmg-vpj6 (critical), accessed 2026-12-12. <https://github.com/janhq/jan/releases/tag/v0.8.8> · <https://github.com/janhq/jan/security/advisories>
[^5]: janhq, *jan*, releases and commit history, accessed 2026-12-12. <https://github.com/janhq/jan/releases> · <https://github.com/janhq/jan/commits>
[^6]: janhq, *jan*, README (“Everything runs locally when you want it to”), accessed 2026-12-12. <https://github.com/janhq/jan>

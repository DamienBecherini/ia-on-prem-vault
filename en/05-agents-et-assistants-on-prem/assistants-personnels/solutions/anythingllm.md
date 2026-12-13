---
title: "AnythingLLM"
description: Open application (MIT) to query your documents with a local model, for a team or on a single workstation; statistics and online web search are on by default, and no password protects a new installation.
sidebar:
  order: 3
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
> AnythingLLM is a free and open application to ask questions of your own documents, alone or as a team, with an AI installed on your side. Everything is in a single piece of software: no assembly to do. But a new installation has no password, sends statistics to the vendor and does its web searches through an online service: three settings to change before putting documents in it.

> [!warning] Verdict: ⚠️ configurable
> Pick it when the need is documents first: separate workspaces per team or per client, without building the interface, the vector database and the file import yourself. Version 1.11.2 at least for the desktop application; the latest is better.

## ✅ Strengths

- **All in one.** Documents, workspaces, agents, several users, vector database and file import, with nothing else to install[^1].
- **A local model without a separate server.** [[00-lexique/ollama|Ollama]] serves the model and the [[00-lexique/embedding|embeddings]][^2]; the Docker image can also run the model itself, with a built-in engine based on llama.cpp, off by default (`ENABLE_BUILT_IN_LLM=true`)[^3].
- **Your data stays with you.** When self-hosted, the vendor neither hosts nor sees your documents, your conversations, your settings or your embeddings[^4].
- **Open**: MIT license. The Pro subscription only exists for the desktop application, and the vendor commits to keeping free what is free[^5].

## ⚠️ Limits and risks

- **No password at the start.** Without one, the server accepts all requests[^6], and the Docker command in the documentation opens port 3001 to the whole network[^2]. To configure before importing a document: `-p 127.0.0.1:3001:3001`, then a password or multi-user mode.
- **A single password gives everything.** In single-user mode, anyone who has it can change the settings and read all conversations: for a team, switch to multi-user mode[^7].
- **More to administer than a simple interface** for Ollama: that is the price of all-in-one.
- **Security advisories.** 23 advisories in 2026, one of them critical: in the desktop application, a malicious model response could run code on the workstation (fixed in 1.11.2)[^8]. **One high-severity advisory has no declared fix** as of 12 December 2026: the server accepts requests coming from any site, and its code still does[^9]. A malicious web page opened in your browser could therefore query your instance; the vendor judges the attack feasible with Firefox, not with Chrome or Edge. One more reason to set a password: requests without a login token are then refused[^6].

## 🔒 Sovereignty and privacy

- **Data**: documents, conversations and embeddings stay in the instance. They leave if you choose an online provider for the model, the embeddings or the vector database[^4].
- **Model**: local with Ollama or the built-in engine; online if an external provider is chosen.
- **Telemetry**: anonymous usage statistics, on by default. To configure: `DISABLE_TELEMETRY=true`, or in the settings[^1].
- **Web search**: sent to You.com without you having to configure anything. To configure: turn it off, or choose your own SearXNG instance[^10].
- **Other connections**: downloads of models (`cdn.anythingllm.com`) and of configuration files (GitHub), even with statistics turned off[^1].
- **Offline**: yes, with the model, the embeddings and the vector database local; the vendor describes operation without any network access[^4].

## 🔗 See also

[[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]] · [[04-blueprints/scenario-b-sme-appliance|Scenario B]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: Mintplex Labs, README (“built-in agents, multi-user support, vector databases, and document pipelines”; telemetry and “Other outbound connections” sections), accessed 2026-12-13. <https://github.com/Mintplex-Labs/anything-llm/blob/master/README.md>
[^2]: Mintplex Labs, *How to use Dockerized AnythingLLM* (Ollama for the model and the embeddings; `-p 3001:3001`), accessed 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/blob/master/docker/HOW_TO_USE_DOCKER.md>
[^3]: Mintplex Labs, *Release v1.19.0* (Lemonade engine on llama.cpp in the container; “The built-in LLM is off by default”), 2026-10-26. <https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.19.0>
[^4]: Mintplex Labs, *Self-Hosted Terms* (“Mintplex Labs Inc. does not host, store, or have access to any documents, chat histories, workspace settings, or embeddings”; “Air-Gap Capability”), accessed 2026-12-13. <https://github.com/Mintplex-Labs/anything-llm/blob/master/TERMS_SELF_HOSTED.md>
[^5]: Mintplex Labs, *AnythingLLM Pro overview* (“only available on AnythingLLM Desktop v1.15.0 and later”; “Whatever is free today stays free — forever”) and `LICENSE` (MIT), accessed 2026-12-13. <https://docs.anythingllm.com/pro/overview> · <https://github.com/Mintplex-Labs/anything-llm/blob/master/LICENSE>
[^6]: Mintplex Labs, `server/utils/middleware/validatedRequest.js` (“if the user simply did not set an Auth token or JWT Secret”), accessed 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/blob/master/server/utils/middleware/validatedRequest.js>
[^7]: AnythingLLM Docs, *Security & Access* (“Anyone with the password to the instance, if set, will be able to use the instance, change any configuration or settings, and view all chats”), accessed 2026-12-12. <https://docs.anythingllm.com/features/security-and-access>
[^8]: Mintplex Labs, security advisories, including GHSA-rrmw-2j6x-4mf2 (critical, 2026-03-13), count of 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/security/advisories>
[^9]: Mintplex Labs, advisory GHSA-24qj-pw4h-3jmm (2026-03-12) and `server/index.js` (`cors({ origin: true })`), accessed 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/security/advisories/GHSA-24qj-pw4h-3jmm> · <https://github.com/Mintplex-Labs/anything-llm/blob/master/server/index.js>
[^10]: Mintplex Labs, *AnythingLLM and You.com bring real-time web search to everyone* (“Web search is on from your first chat”), accessed 2026-12-12. <https://anythingllm.com/blog/you-com-search>

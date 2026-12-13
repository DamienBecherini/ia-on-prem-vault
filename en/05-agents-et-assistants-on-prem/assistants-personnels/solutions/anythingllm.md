---
title: "AnythingLLM"
description: Open application (MIT) to query your documents with a local model, for a team or on a single workstation; statistics and online web search are on by default, and no password protects a new installation.
sidebar:
  order: 3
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
> AnythingLLM is a free and open application to ask questions of your own documents, alone or as a team, with an AI installed on your side. Everything is in a single piece of software: no assembly to do. But a new installation has no password, sends statistics to the vendor and does its web searches through an online service: three settings to change before putting documents in it.

> [!warning] Verdict: ⚠️ configurable
> Pick it when the need is documents first: separate workspaces per team or per client, without building the interface, the vector database and the file import yourself. Version 1.11.2 at least for the desktop application; the latest is better. The license is MIT; the Pro subscription only exists for the desktop application, not for Docker[^1].
>
> **Local model**: [[00-lexique/ollama|Ollama]] for the model and for the [[00-lexique/embedding|embeddings]][^2], or the engine built into the Docker image, off by default (`ENABLE_BUILT_IN_LLM=true`)[^3].

## 📤 What leaves the machine by default

- **Anonymous usage statistics**: `DISABLE_TELEMETRY=true`, or in the settings[^4].
- **Web searches**, sent to You.com without you having to configure anything. To configure: turn them off, or choose your own SearXNG instance[^5].
- **Downloads** of models (`cdn.anythingllm.com`) and configuration files (GitHub), even with statistics turned off[^4].
- **Your documents, if you choose an online provider** for the model, the embeddings or the vector database. With all three local, the vendor describes operation as possible without any network access[^6].

## ⚠️ Pitfalls

- **No password at the start.** Without one, the server accepts all requests[^7], and the Docker command in the documentation opens port 3001 to the whole network[^2]. To configure before importing a document: `-p 127.0.0.1:3001:3001`, then a password or multi-user mode.
- **A single password gives everything.** In single-user mode, anyone who has it can change the settings and read all conversations: for a team, switch to multi-user mode[^8].

## 🛡️ Security advisories

23 advisories in 2026, one of them critical: in the desktop application, a malicious model response could run code on the workstation (fixed in 1.11.2)[^9].

**One high-severity advisory has no declared fix** as of 12 December 2026: the server accepts requests coming from any site, and its code still does[^10]. A malicious web page opened in your browser could therefore query your instance; the vendor judges the attack feasible with Firefox, not with Chrome or Edge. One more reason to set a password: requests without a login token are then refused[^7].

## 🔗 See also

[[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]] · [[04-blueprints/scenario-b-sme-appliance|Scenario B]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: Mintplex Labs, *AnythingLLM Pro overview* (“only available on AnythingLLM Desktop v1.15.0 and later”) and `LICENSE` (MIT), accessed 2026-12-12. <https://docs.anythingllm.com/pro/overview> · <https://github.com/Mintplex-Labs/anything-llm/blob/master/LICENSE>
[^2]: Mintplex Labs, *How to use Dockerized AnythingLLM* (`-p 3001:3001`), accessed 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/blob/master/docker/HOW_TO_USE_DOCKER.md>
[^3]: Mintplex Labs, *Release v1.19.0* (“The built-in LLM is off by default”), 2026-10-26. <https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.19.0>
[^4]: Mintplex Labs, README, telemetry and “Other outbound connections” sections, accessed 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/blob/master/README.md>
[^5]: Mintplex Labs, *AnythingLLM and You.com bring real-time web search to everyone* (“Web search is on from your first chat”), accessed 2026-12-12. <https://anythingllm.com/blog/you-com-search>
[^6]: Mintplex Labs, *Self-Hosted Terms*, accessed 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/blob/master/TERMS_SELF_HOSTED.md>
[^7]: Mintplex Labs, `server/utils/middleware/validatedRequest.js` (“if the user simply did not set an Auth token or JWT Secret”), accessed 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/blob/master/server/utils/middleware/validatedRequest.js>
[^8]: AnythingLLM Docs, *Security & Access* (“Anyone with the password to the instance, if set, will be able to use the instance, change any configuration or settings, and view all chats”), accessed 2026-12-12. <https://docs.anythingllm.com/features/security-and-access>
[^9]: Mintplex Labs, security advisories, including GHSA-rrmw-2j6x-4mf2 (critical, 2026-03-13), count of 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/security/advisories>
[^10]: Mintplex Labs, advisory GHSA-24qj-pw4h-3jmm (2026-03-12) and `server/index.js` (`cors({ origin: true })`), accessed 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/security/advisories/GHSA-24qj-pw4h-3jmm> · <https://github.com/Mintplex-Labs/anything-llm/blob/master/server/index.js>

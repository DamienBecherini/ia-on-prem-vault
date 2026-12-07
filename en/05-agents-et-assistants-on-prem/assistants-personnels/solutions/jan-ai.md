---
title: "Jan.ai"
description: Open-source ChatGPT alternative that runs models locally via llama.cpp, with a local OpenAI-compatible API server.
sidebar:
  order: 4
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 🔍 Quick overview

Jan.ai is an open-source desktop application that lets you download and run local models on your machine. The project emphasizes **100% offline** operation and a personal ChatGPT-like experience[^1][^2].

Jan also exposes a local OpenAI-compatible API server on `localhost:1337`, useful for connecting other tools to a local model without going through a cloud API[^3].

> [!tip] Sovereignty verdict
> **✅ Native sovereign** for desktop use with local models. Connections to cloud providers exist, but they are optional.

## 💡 Why this project interests us

Jan is probably the simplest entry point for an individual user who wants to try local AI without understanding Docker, vLLM, or web UI configuration.

It is less oriented toward "enterprise RAG" than Open WebUI or AnythingLLM, but excellent for the **sovereign personal workstation**: desktop install, GGUF models, llama.cpp engine bundled in the installer, Metal (Apple Silicon), CUDA 13 (NVIDIA Turing and newer), or Vulkan (AMD, Intel, and NVIDIA Pascal/GTX 10xx) acceleration, local API[^5].

## ✅ Strengths

- **Simple desktop**: macOS (Apple Silicon; on Intel Macs, local models are no longer supported since v0.8.5, and v0.8.4 remains exposed to the flaws fixed in 0.8.8 (including a one-click RCE): prefer another tool on these machines), Windows, Linux[^5].
- **Local models**: llama.cpp, GGUF, GPU offload per platform[^2].
- **Offline**: works without Internet after model download[^1][^2].
- **Local API**: OpenAI-compatible endpoint for local integrations[^3].
- **Opt-in telemetry**: the Privacy documentation states that no data is collected until the user accepts product analytics at first launch (PostHog EU, random identifier, never the content of conversations); with local models, nothing leaves the machine[^6].

## ⚠️ Limitations and risks

- **Limited document memory**: not primarily a RAG/knowledge base system.
- **Optional cloud features**: user can connect OpenAI/Anthropic/Mistral/Groq, which completely changes the sovereignty verdict[^4].
- **Local API to secure**: if listening moves from `127.0.0.1` to `0.0.0.0`, network, API key, and CORS must be managed. Jan rejects (403) requests whose host is not localhost, a private IP, or a "Trusted Hosts" entry: declare your DNS name or your reverse proxy there[^3][^5]. It also checks the origin of browser requests: a web application hosted on another machine (a chat interface that queries Jan from the browser, for example) or a browser extension must be listed in "Trusted Hosts". Requests without a browser origin (SDKs, scripts, curl) are not affected. The CORS switch is enforced and is found enabled after the update to v0.8.8[^7].
- **Not the best multi-user choice**: prefer Open WebUI or AnythingLLM for a team.

## 🔒 Sovereignty and privacy

- **Data:** local in desktop local use.
- **Model:** local via llama.cpp/GGUF; cloud only if external provider configured.
- **Memory:** local application history.
- **Telemetry:** opt-in (product analytics can be declined at first launch); nothing leaves the machine with local models[^6].
- **100% offline mode:** yes after model download.
- **Verdict:** ✅ native sovereign for local use; ⚠️ if cloud providers enabled. This verdict covers the data path, not the security of the application: see "Project maturity".

See the full grid: [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Sovereignty & Privacy]].

## 🔗 Possible integration in this vault

Jan is ideal as:

- a first tool to discover local models;
- a personal local runtime behind an OpenAI API-compatible tool;
- a simple desktop alternative to the Ollama + terminal duo.

## 📊 Project maturity

Popular project on GitHub (about 46,000 stars, v0.8.8 as of 2026-10-28), built on Tauri and llama.cpp. No release has come out since, as of 7 December 2026, and the last commit dates from 18 November: watch the pace[^8]. **Install at least v0.8.8**, a security update. Up to v0.8.7, a booby-trapped link in a model or MCP tool response allows one-click remote code execution (critical advisory). Eleven advisories were published on 29 October 2026, including two critical and five of high severity[^8]. The application is also exposed to CSRF on the local API, path traversal outside the data folder, and command injection via the Claude Code launch[^7]. The `jan` CLI (terminal agent) is installed separately and the executable is named `Jan-Desktop`: adapt your scripts[^5]. Distinguish Jan Desktop local from Jan Web / any cloud offerings in every client recommendation.

## 🔗 See also

- [[00-lexique/ollama|Ollama]] · [[06-mise-en-oeuvre/getting-started-with-ollama|🚀 Getting started with Ollama]]
- [[04-blueprints/scenario-a-dev-lab|Scenario A]] · [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/open-webui|Open WebUI]]
- [[02-materiel/apu-and-unified-memory|APU & unified memory]] — desktop workstation
- [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Sovereignty]]

## 📚 Sources

[^1]: Jan GitHub README ("Privacy First: Everything runs locally when you want it to"), read on 2026-10-09. <https://github.com/janhq/jan>
[^2]: Jan — documentation (llama.cpp / GGUF local models). <https://www.jan.ai/docs>
[^3]: Jan Docs, *API Server* — local OpenAI-compatible server on `localhost:1337`, Trusted Hosts, read on 2026-10-09. <https://www.jan.ai/docs/desktop/api-server>
[^4]: Jan GitHub README — local models and optional cloud integrations. <https://github.com/janhq/jan>
[^5]: janhq, *Jan v0.8.5* — release notes, Migration section (bundled llama.cpp, CUDA 13 / Vulkan, end of CUDA 11/12 backends, Intel Macs without local models, `Jan-Desktop` executable, separate `jan` CLI, Trusted Hosts GHSA-x6p8-7cp8-c3p6), 2026-10-08; v0.8.6 released on 2026-10-09. <https://github.com/janhq/jan/releases/tag/v0.8.5>
[^6]: Jan Docs, *Privacy* ("Zero data collection until you say so": opt-in analytics at first launch, PostHog EU, random identifier, never conversations, files, or prompts), read on 2026-10-09. <https://www.jan.ai/docs/desktop/privacy>
[^7]: janhq, *Jan v0.8.8* — release notes (security update: links opened in the system browser, browser request origin check, effective CORS switch, paths confined to the data folder, Claude Code shell profile written safely; llama.cpp 0.7.0), 2026-10-28; advisories published on 2026-10-29 and fixed in 0.8.8, including GHSA-j6hv-vhmg-vpj6 (one-click RCE, critical), GHSA-66pg-h682-8cmf (CSRF on the local API, high), GHSA-9qq3-j6jv-qmpv (path traversal via thread_id, high) and GHSA-959c-grmq-2738 (command injection at Claude Code launch, high). <https://github.com/janhq/jan/releases/tag/v0.8.8> · <https://github.com/janhq/jan/security/advisories>
[^8]: janhq, *jan*: *Security advisories* (11 advisories published on 2026-10-29: 2 critical, 5 high, 3 medium, 1 low; the second critical one, GHSA-p283-6wfr-f93j, has been fixed since 0.7.6), *Releases* (latest: v0.8.8 of 2026-10-28) and commit history (last on 2026-11-18), GitHub API count of 2026-12-07. <https://github.com/janhq/jan/security/advisories> · <https://github.com/janhq/jan/releases> · <https://github.com/janhq/jan/commits>

---
title: "🧑‍💼 On-Premise Personal Assistants"
description: >
  Comparison of local AI assistants: apps to chat with a local model, assistants with memory and actions,
  voice and meetings, evaluated on what leaves the machine by default and what they do without asking.
sidebar:
  order: 1
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
freshness: volatile
---

> [!tip] In brief
> A local personal assistant is an AI that knows your context (your notes, your documents, your conversations) without sending that data to an outside service. There are three kinds: apps to chat with an AI installed at your place, assistants that remember you and act on your behalf, and tools for voice and meetings. This page says which ones the guide recommends, what each one sends elsewhere without being asked, and which ones were dropped from the selection.

A local personal assistant lets you interact with an LLM **that knows your context** — your notes, your documents, your conversation history — without sending that data to a third-party service.

The challenge: many tools present a local interface while silently routing requests to a cloud model, or sending usage statistics by default. This page helps you tell the difference. State as of December 7, 2026: GitHub stars, versions and security advisories read that day, default settings read from each project's documentation.

---

## 🧭 What earns a page

The guide details only the tools it recommends: **living project**, **open code**, **works with a local model without an account at the vendor**. The others get a single line. One deliberate exception: Open WebUI, whose license adds a branding clause beyond 50 users (so it is not open in the OSI sense), keeps its page because it is the most widespread team portal[^5].

---

## 💬 Chatting with a local model

| Tool | License | For whom | What leaves by default |
| :-- | :-- | :-- | :-- |
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/open-webui\|Open WebUI]] | Open WebUI License (BSD-3 with branding clause) | Team, web portal | Nothing with the official Docker image (statistics off by default); to be turned off yourself with a pip install |
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/anythingllm\|AnythingLLM]] | MIT | Team or workstation, documents and workspaces | Anonymous statistics on, to be turned off (`DISABLE_TELEMETRY=true`); web search through You.com by default |
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/jan-ai\|Jan]] | Apache-2.0 | Workstation | Nothing without consent: statistics offered at first launch |

**In one line:**

| Tool | License | Why no page |
| :-- | :-- | :-- |
| LM Studio | Proprietary, free including at work | Closed; "can run entirely on-device and offline", no telemetry according to its policy, except the update check. Its Bionic agent (July 2026) adds an optional paid cloud path[^6][^2] |
| LibreChat | MIT | Self-hosted multi-user chat platform, Ollama documented; four critical security advisories in 2026[^7] |
| Onyx | MIT (community edition) | Enterprise search and chat; Ollama, vLLM; anonymous telemetry to be turned off (`DISABLE_TELEMETRY`); advanced features under an enterprise license[^8] |
| Cherry Studio | AGPL-3.0 | Desktop app, Ollama and LM Studio; usage statistics and error reports collected by default, to be turned off in the settings[^9] |
| LobeHub | "Community" license (Apache-2.0 plus conditions) | Not open in the OSI sense: a commercial license is required to distribute a derivative work, and the vendor can change the terms[^10] |
| Ollama app | MIT | Ollama's desktop interface; account only for cloud models, which can be disabled; limited usage metadata (version, request counts), updates downloaded automatically[^11] |
| Msty | Proprietary | Free only for personal non-commercial use; paid license for work[^12] |

---

## 🧠 Assistant with memory and actions

These assistants run continuously, remember you, and act: files, commands, messages. The CERT-FR writes that autonomous personal assistants « tels qu'OpenClaw ne doivent pas être déployés sur des postes de travail » (such as OpenClaw must not be deployed on workstations) until the product is proven, and limits their use to isolated test environments with no sensitive data[^1].

| Tool | License | Local model without account | What leaves by default | What it does without asking |
| :-- | :-- | :-- | :-- | :-- |
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/openclaw\|OpenClaw]] | MIT | Yes (managed llama.cpp, Ollama, LM Studio, vLLM) | Memory excerpts to OpenAI for search (embeddings), daily update check | Everything: commands on the host without approval, no sandbox |
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/hermes-agent\|Hermes Agent]] | MIT | Yes, built-in llama.cpp engine | Update check | Commands on the host; a model alone approves those it judges low-risk |
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/nod\|Nod]] | Apache-2.0 | Yes (Ollama, LM Studio, vLLM, llama.cpp) | Usage statistics to n8n, web search through Exa, apps through a hosted service | Reads and drafts; a verifier model judges the rest, and asks if in doubt |

**In one line:**

| Tool | License | Why no page |
| :-- | :-- | :-- |
| NanoClaw | MIT | Each agent in its own container, but on Claude by default through Anthropic's SDK (account required); local model only through an OpenCode module; one critical advisory in 2026[^13] |
| ZeroClaw | Apache-2.0 | Rust binary, Ollama possible, "supervised" autonomy by default; operating-system sandbox only if available and compiled in[^14] |
| Agent Zero | MIT | Agent in a Linux workspace in a Docker container, local model possible; no command-by-command approval described[^15] |
| Pipali | Apache-2.0 | From the Khoj team, still in beta; connects to its platform by default, anonymous mode and local models possible; commands in an operating-system sandbox (not on Windows)[^3] |

---

## 🎙️ Voice and meetings

No page for now; these building blocks run entirely locally.

| Tool | License | What it is |
| :-- | :-- | :-- |
| Home Assistant Assist | Apache-2.0 | Home Assistant's voice assistant: "your spoken commands never leave your home" with Whisper and Piper locally[^16] |
| whisper.cpp | MIT | Speech transcription (Whisper model) on the machine[^17] |
| Piper | GPL-3.0 | Local speech synthesis; the original `rhasspy/piper` repository is archived, the project continues under `OHF-Voice/piper1-gpl`[^17] |
| Meetily | MIT | Meeting transcription and summary on the machine, no bot in the meeting; statistics off by default[^18] |
| anarlog | MIT (community client) | Local meeting notepad; on-device transcription for compatible Macs, cloud sync off by default[^18] |

---

## 📋 Shared evaluation criteria

Each solution page in this section evaluates the project against the same 6 criteria:

1. **Data location** — do your files stay on your machine?
2. **Model routing** — does inference run locally (Ollama, llama.cpp) or through a cloud API?
3. **Persistent memory** — does the assistant remember your context between sessions? Where does it store it?
4. **Telemetry** — does the software send metrics, logs or prompts to its servers?
5. **Offline mode** — does it work without an Internet connection?
6. **Sovereignty verdict** — ✅ natively sovereign / ⚠️ configurable / ❌ incompatible with strict on-prem

The full grid and the audit protocol are detailed in [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Sovereignty & Privacy]].

> [!tip] Quick read
> If you want to start without accidental cloud use, begin with Jan (Apple Silicon, Windows or Linux; Intel Macs no longer load local models since v0.8.5)[^4]. If you want a team interface, look at Open WebUI — accepting its branding-clause license beyond 50 users and a stream of security fixes to follow closely[^5]. For an assistant that acts, Hermes Agent is the most cautious by default; OpenClaw is the most widespread, to be reserved for an isolated machine.

---

## 🚪 Dropped from the selection

| Tool | Removed on | Reason |
| :-- | :-- | :-- |
| Khoj | 2026-12-07 (page deleted) | No release since 2.0.0-beta.28 of 2026-03-26, last commit on 2026-08-02; the team is developing Pipali[^19] |
| OpenHuman | 2026-12-07 (page deleted) | Twelve security advisories in 2026, ten of them high or critical severity, no release since 2026-10-09, and memory hosted by the vendor by default[^20] |
| GPT4All | 2026-12-07 | Abandoned: last release v3.10.0 of 2025-02-25, last commit on 2025-05-27[^21] |

---

## 🔗 See also

- [[05-agents-et-assistants-on-prem/index|🤖 Overview: Agents & Assistants]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/index|🤖 Custodian Agents — the AI that acts for you]] · [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|🧰 Coding agents: comparison]]
- [[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents: The architecture of knowledge]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (Vulnerabilities and risks of agentic AI automation products on workstations; CERTFR-2026-ACT-016: « les assistants personnels autonomes tels qu'OpenClaw ne doivent pas être déployés sur des postes de travail et leur usage doit être proscrit, tant que le produit n'est pas stabilisé et éprouvé du point de vue de la sécurité » (autonomous personal assistants such as OpenClaw must not be deployed on workstations and their use must be prohibited, as long as the product is not stabilized and proven from a security standpoint)), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: LM Studio, *Introducing LM Studio Bionic* (agent for open models, local models through the LM Studio runtime, cloud models with account and billing, Zero Data Retention commitment), 2026-07-16. <https://lmstudio.ai/blog/introducing-lm-studio-bionic>
[^3]: khoj-ai, *pipali* (README: "Pipali (Beta)"; model access through the Pipali platform, or your own keys and local models through Ollama; commands in an OS sandbox, Seatbelt or Bubblewrap, not on Windows; Apache-2.0, release 0.12.0 of 2026-11-21), accessed 2026-12-07. <https://github.com/khoj-ai/pipali>
[^4]: janhq, *Jan v0.8.5* — release notes (Intel Macs without local models), 2026-10-08. <https://github.com/janhq/jan/releases/tag/v0.8.5>
[^5]: Open WebUI — *License* (branding clause beyond 50 users over 30 days, not OSI-approved) and *Security advisories* (88 advisories between 2026-06-11 and 2026-09-28; 160 over the year 2026 as of 2026-12-07), accessed 2026-10-10, advisories re-read on 2026-12-07. <https://docs.openwebui.com/license/> · <https://github.com/open-webui/open-webui/security/advisories>
[^6]: LM Studio, *Privacy Policy* ("can run entirely on-device and offline"; the app "does not include telemetry or user-specific tracking"; the update check transmits version, system and IP address), updated 2026-10-19, and *LM Studio is free for use at work*, accessed 2026-12-07. <https://lmstudio.ai/privacy> · <https://lmstudio.ai/blog/free-for-work>
[^7]: LibreChat, *Ollama* documentation ("point LibreChat at your own machine") and `LibreChat-AI/LibreChat` repository (MIT; 2026 security advisories: 4 critical, 21 high), accessed 2026-12-07. <https://www.librechat.ai/docs/configuration/librechat_yaml/ai_endpoints/ollama> · <https://github.com/LibreChat-AI/LibreChat/security/advisories>
[^8]: onyx-dot-app, *onyx* (README: "Onyx Community Edition (CE) is available freely under the MIT license"; Ollama, LiteLLM, vLLM) and *Configuration* documentation (`DISABLE_TELEMETRY`: "Disable anonymous usage telemetry"), accessed 2026-12-07. <https://github.com/onyx-dot-app/onyx> · <https://docs.onyx.app/deployment/configuration/configuration>
[^9]: CherryHQ, *cherry-studio* (README: AGPL-3.0, "Use local models through Ollama and LM Studio"; `PRIVACY.md`: usage information and error reports collected by default, can be disabled in Settings → Data Settings → Privacy), accessed 2026-12-07. <https://github.com/CherryHQ/cherry-studio/blob/main/PRIVACY.md>
[^10]: lobehub, *lobehub* — `LICENSE` ("LobeHub Community License, based on Apache License 2.0 with the following additional conditions"), accessed 2026-12-07. <https://github.com/lobehub/lobehub/blob/canary/LICENSE>
[^11]: Ollama, *FAQ* ("Ollama runs locally. We don't see your prompts or data when you run locally"; local-only mode through `"disable_ollama_cloud": true`; updates downloaded automatically) and *Privacy Policy* ("limited device and usage metadata (such as app version and request counts)"); app code in the `ollama/ollama` repository (MIT), accessed 2026-12-07. <https://docs.ollama.com/faq> · <https://ollama.com/privacy>
[^12]: Msty, *Terms* ("free for your own, private, non-commercial purposes"; Aurum licenses for commercial use), accessed 2026-12-07. <https://msty.ai/terms>
[^13]: nanocoai, *nanoclaw* (README: "By default each agent runs Claude through Anthropic's official Claude Agent SDK"; agents in Linux containers; MIT; 2026 advisories: 1 critical, 6 high), accessed 2026-12-07. <https://github.com/nanocoai/nanoclaw>
[^14]: zeroclaw-labs, *zeroclaw* (README: Anthropic, OpenAI, Ollama or compatible endpoint; "default autonomy is `supervised`"; *Sandboxing* documentation: Landlock and Bubblewrap outside the default features), accessed 2026-12-07. <https://github.com/zeroclaw-labs/zeroclaw>
[^15]: agent0ai, *agent-zero* (README: "an open-source AI agent with its own Linux workspace"; account, key or local server; Docker; `LICENSE`: MIT), accessed 2026-12-07. <https://github.com/agent0ai/agent-zero>
[^16]: Home Assistant, *Set up a fully local voice assistant* ("Assist can run entirely on your own hardware. Your spoken commands never leave your home"), accessed 2026-12-07. <https://www.home-assistant.io/voice_control/voice_remote_local_assistant/>
[^17]: ggml-org, *whisper.cpp* (MIT, v1.9.6 of 2026-11-23); OHF-Voice, *piper1-gpl* ("A fast and local neural text-to-speech engine", GPL-3.0); rhasspy, *piper* (archived, "Development has moved"), accessed 2026-12-07. <https://github.com/ggml-org/whisper.cpp> · <https://github.com/OHF-Voice/piper1-gpl> · <https://github.com/rhasspy/piper>
[^18]: Zackriya-Solutions, *meetily* (README: "Audio and transcription never leave your device"; `PRIVACY_POLICY.md`: "Usage analytics is optional and off by default"); fastrepl, *anarlog* (README: "MIT community client"; "On supported Macs, available built-in transcription models run on-device"; sync "Off by default, opt-in"), accessed 2026-12-07. <https://github.com/Zackriya-Solutions/meetily> · <https://github.com/fastrepl/anarlog>
[^19]: khoj-ai, *khoj* — Releases (latest version 2.0.0-beta.28 of 2026-03-26) and commit history (last commit on 2026-08-02), accessed 2026-12-07. <https://github.com/khoj-ai/khoj/releases> · <https://github.com/khoj-ai/khoj/commits/master>
[^20]: tinyhumansai, *openhuman* — security advisories published in 2026 (12, including 2 critical and 8 high) and releases (latest v0.64.15 of 2026-10-09), accessed 2026-12-07. <https://github.com/tinyhumansai/openhuman/security/advisories>
[^21]: nomic-ai, *gpt4all* (latest release v3.10.0 of 2025-02-25, last commit on `main` on 2025-05-27), accessed 2026-12-07. <https://github.com/nomic-ai/gpt4all>

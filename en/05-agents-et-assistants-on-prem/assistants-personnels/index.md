---
title: "🧑‍💼 On-Premise Personal Assistants"
description: >
  Comparison of local AI assistants: apps to chat with a local model, assistants with memory and actions,
  voice and meetings, evaluated on what leaves the machine by default and what they do without asking.
sidebar:
  order: 1
last_modified: "2026-12-15"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: true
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
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/open-webui\|Open WebUI]] | Open WebUI License (BSD-3 with branding clause) | Team, web portal | Update check and downloads from Hugging Face (`OFFLINE_MODE=true` turns them off); statistics off in the official Docker image, to be turned off yourself with a pip install |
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
| TextGen | AGPL-3.0 | New name of text-generation-webui (oobabooga) since April 2026, a desktop app since May. GGUF models through llama.cpp, and also ExLlamaV3 or Transformers; OpenAI- and Anthropic-compatible API, tool calling and MCP servers; "zero telemetry" according to its README. No page: no release since 4.9 of 2026-05-20, last code change on 2026-06-01. The `--share` and `--public-api` options publish the interface or the API on the Internet (Gradio link, Cloudflare tunnel): do not use them[^22] |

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
| Meetily | MIT | Meeting transcription (Whisper or Parakeet, your choice; for French, see [[01-fondations/multimodality-vram-impact\|Multimodality]]) and summary on the machine, no bot in the meeting; statistics off by default[^18] |
| anarlog | MIT (community client) | Local meeting notepad; on-device transcription for compatible Macs, cloud sync off by default[^18] |

---

## 📋 How to read a page

Each page starts with a verdict: when to choose the tool, and from which version. Then come its strengths, its limits and risks (what it does without asking, the setting that fixes each pitfall, its security advisories), then what it does with your data: where it stays, with which local model, and what leaves the machine by default. To evaluate a tool that has no page, the full 6-criteria grid and the audit protocol are in [[07-confidentialite/sovereignty-and-privacy|Sovereignty & Privacy]].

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
[^2]: LM Studio, *Introducing LM Studio Bionic*, 2026-07-16. <https://lmstudio.ai/blog/introducing-lm-studio-bionic>
[^3]: khoj-ai, *pipali*, accessed 2026-12-07. <https://github.com/khoj-ai/pipali>
[^4]: janhq, *Jan v0.8.5* — release notes (Intel Macs without local models), 2026-10-08. <https://github.com/janhq/jan/releases/tag/v0.8.5>
[^5]: Open WebUI — *License* and *Security advisories*, accessed 2026-10-10, advisories re-read on 2026-12-07. <https://docs.openwebui.com/license/> · <https://github.com/open-webui/open-webui/security/advisories>
[^6]: LM Studio, *Privacy Policy*, updated 2026-10-19, and *LM Studio is free for use at work*, accessed 2026-12-07. <https://lmstudio.ai/privacy> · <https://lmstudio.ai/blog/free-for-work>
[^7]: LibreChat, *Ollama* documentation and `LibreChat-AI/LibreChat` repository, accessed 2026-12-07. <https://www.librechat.ai/docs/configuration/librechat_yaml/ai_endpoints/ollama> · <https://github.com/LibreChat-AI/LibreChat/security/advisories>
[^8]: onyx-dot-app, *onyx* and *Configuration* documentation, accessed 2026-12-07. <https://github.com/onyx-dot-app/onyx> · <https://docs.onyx.app/deployment/configuration/configuration>
[^9]: CherryHQ, *cherry-studio*, accessed 2026-12-07. <https://github.com/CherryHQ/cherry-studio/blob/main/PRIVACY.md>
[^10]: lobehub, *lobehub* — `LICENSE`, accessed 2026-12-07. <https://github.com/lobehub/lobehub/blob/canary/LICENSE>
[^11]: Ollama, *FAQ* and *Privacy Policy*; app code in the `ollama/ollama` repository (MIT), accessed 2026-12-07. <https://docs.ollama.com/faq> · <https://ollama.com/privacy>
[^12]: Msty, *Terms*, accessed 2026-12-07. <https://msty.ai/terms>
[^13]: nanocoai, *nanoclaw*, accessed 2026-12-07. <https://github.com/nanocoai/nanoclaw>
[^14]: zeroclaw-labs, *zeroclaw*, accessed 2026-12-07. <https://github.com/zeroclaw-labs/zeroclaw>
[^15]: agent0ai, *agent-zero*, accessed 2026-12-07. <https://github.com/agent0ai/agent-zero>
[^16]: Home Assistant, *Set up a fully local voice assistant*, accessed 2026-12-07. <https://www.home-assistant.io/voice_control/voice_remote_local_assistant/>
[^17]: ggml-org, *whisper.cpp* (MIT, v1.9.6 of 2026-11-23); OHF-Voice, *piper1-gpl*; rhasspy, *piper*, accessed 2026-12-07. <https://github.com/ggml-org/whisper.cpp> · <https://github.com/OHF-Voice/piper1-gpl> · <https://github.com/rhasspy/piper>
[^18]: Zackriya-Solutions, *meetily* (README: "using Whisper or Parakeet models"), accessed 2026-12-15; fastrepl, *anarlog*, accessed 2026-12-07. <https://github.com/Zackriya-Solutions/meetily> · <https://github.com/fastrepl/anarlog>
[^19]: khoj-ai, *khoj* — Releases and commit history (last commit on 2026-08-02), accessed 2026-12-07. <https://github.com/khoj-ai/khoj/releases> · <https://github.com/khoj-ai/khoj/commits/master>
[^20]: tinyhumansai, *openhuman* — security advisories published in 2026 (12, including 2 critical and 8 high) and releases (latest v0.64.15 of 2026-10-09), accessed 2026-12-07. <https://github.com/tinyhumansai/openhuman/security/advisories>
[^21]: nomic-ai, *gpt4all*, accessed 2026-12-07. <https://github.com/nomic-ai/gpt4all>
[^22]: oobabooga, *textgen* (repository renamed on 2026-04-13, commit "Rename project from text-generation-webui to textgen"; AGPL-3.0 license; README: "A desktop app for local LLMs. Open source, no telemetry", "100% offline and private, with zero telemetry, external resources, or remote update requests", "OpenAI/Anthropic-compatible API: Chat, Completions, and Messages endpoints with tool-calling support", "MCP servers are also supported"; options `--share` "Create a public URL" and `--public-api` "Create a public URL for the API using Cloudflare"; release v4.7.3 of 2026-05-03: "Native desktop app"; latest release v4.9 of 2026-05-20; last code commit on 2026-06-01), accessed 2026-12-15. <https://github.com/oobabooga/textgen>

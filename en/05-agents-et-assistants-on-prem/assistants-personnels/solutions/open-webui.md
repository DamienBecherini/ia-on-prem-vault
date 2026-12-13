---
title: "Open WebUI"
description: Web portal to install on your own premises to share local models between several users; administrators can read all conversations by default, and security fixes must be followed closely.
sidebar:
  order: 2
last_modified: "2026-12-12"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!tip] In brief
> Open WebUI is a web page to install on your side to chat with your AIs, as you would with ChatGPT: everyone has their own account, history and documents. It is the usual choice of a team sharing a server. Two things to know before opening it to others: an administrator can read everyone's conversations, and the software receives security fixes several times a month that must be applied.

> [!warning] Verdict: ⚠️ configurable
> Pick it for a team that wants a shared portal in front of a model server, if someone follows the updates. Version 0.14.0 at least. The license is not open in the OSI sense: beyond 50 users over 30 days, removing the Open WebUI branding is forbidden without an enterprise license[^1].
>
> **Local model**: [[00-lexique/ollama|Ollama]], [[00-lexique/vllm|vLLM]] or any OpenAI-compatible server[^2]. Open WebUI does not run the model: the server is sized separately.

## 📤 What leaves the machine by default

- **The update check and the download of side models** (Hugging Face). To configure: `OFFLINE_MODE=true`, after downloading the [[00-lexique/embedding|embedding]] model[^3].
- **Statistics, outside the official Docker image.** The image turns them off; a pip installation or a rebuilt image does not: set `SCARF_NO_ANALYTICS=true`, `DO_NOT_TRACK=true` and `ANONYMIZED_TELEMETRY=false`[^4].
- **Conversations, as soon as an online provider is connected**: they follow the chosen model, and `OFFLINE_MODE` does not prevent it[^3].

## ⚠️ Pitfalls

- **Administrators read everyone's conversations.** To configure: `ENABLE_ADMIN_CHAT_ACCESS=false`. This only hides them in the interface: whoever has access to the database still reads them, and users must be told so[^3].
- **It listens on the whole network.** To configure: publish the port on `127.0.0.1` only, behind an HTTPS proxy, and replace `CORS_ALLOW_ORIGIN`, which accepts all sites by default, with your address[^3][^5].
- **Added tools and functions run code on the server**, with Open WebUI's rights, and can install Python packages. To configure: reserve their creation for trusted people, and `ENABLE_PIP_INSTALL_FRONTMATTER_REQUIREMENTS=false`[^3][^5].
- **An update can change the database**, like 0.14.0: back up first, and update all instances at the same time[^6].
- **Each user can no longer connect their own model.** “Direct Connections” disappeared in 0.13.4; the Tether desktop application replaces them, with an Enterprise license required in an organization[^7].

## 🛡️ Security advisories

160 advisories in 2026, one of them critical and 66 of high severity, all fixed as of 12 December[^8]. But the list lags behind the fixes: 0.14.0 (7 December) fixes flaws that the vendor will only describe once their numbers are assigned, and it recommends installing it as soon as possible[^6]. Never freeze a version, and apply the official hardening guide[^5].

## 🔗 See also

[[04-blueprints/scenario-b-sme-appliance|Scenario B: SME appliance]] · [[04-blueprints/scenario-d-datacenter|Scenario D]] · [[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: Open WebUI Docs, *License* (branding clause since v0.6.6), accessed 2026-12-12. <https://docs.openwebui.com/license/>
[^2]: Open WebUI, README, accessed 2026-12-12. <https://github.com/open-webui/open-webui>
[^3]: Open WebUI Docs, *Environment variable configuration*, entries `OFFLINE_MODE` (“External model APIs, OAuth and web search keep working”), `ENABLE_ADMIN_CHAT_ACCESS` (“It hides chats in the product only”), `CORS_ALLOW_ORIGIN` and `ENABLE_PIP_INSTALL_FRONTMATTER_REQUIREMENTS`, accessed 2026-12-12. <https://docs.openwebui.com/reference/env-configuration/>
[^4]: Open WebUI, `Dockerfile`, accessed 2026-12-12. <https://github.com/open-webui/open-webui/blob/main/Dockerfile>
[^5]: Open WebUI Docs, *Hardening* (“Open WebUI listens on every network interface (0.0.0.0) by default”; “Tools and Functions run arbitrary Python code on your server”), accessed 2026-12-12. <https://docs.openwebui.com/getting-started/advanced-topics/hardening>
[^6]: Open WebUI, *Release v0.14.0*, “Security Advisory” and “Database Migrations”, 2026-12-07. <https://github.com/open-webui/open-webui/releases/tag/v0.14.0>
[^7]: Open WebUI, *Open WebUI v0.13.4: AI that does the work, not just answers*, 2026-11-19. <https://openwebui.com/blog/v0-13-4-ai-that-does-the-work-not-just-answers>
[^8]: Open WebUI, security advisories, including GHSA-2r4p-jpmg-48f4 (critical, fixed in 0.9.0), count of 2026-12-12. <https://github.com/open-webui/open-webui/security/advisories>

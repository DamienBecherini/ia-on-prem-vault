---
title: "Open WebUI: web portal for local models"
description: Web portal to install on your own premises to share local models between several users; administrators can read all conversations by default, and security fixes must be followed closely.
sidebar:
  label: "Open WebUI"
  order: 2
last_modified: "2026-12-15"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "07-confidentialite/sovereignty-and-privacy"
---

> [!tip] In brief
> Open WebUI is a web page to install on your side to chat with your AIs, as you would with ChatGPT: everyone has their own account, history and documents. It is the usual choice of a team sharing a server. Two things to know before opening it to others: an administrator can read everyone's conversations, and the software receives security fixes several times a month that must be applied.

> [!warning] Verdict: ⚠️ configurable
> Pick it for a team that wants a shared portal in front of a model server, if someone follows the updates. Version 0.14.0 at least. The license is not open in the OSI sense: beyond 50 users over 30 days, removing the Open WebUI branding is forbidden without an enterprise license[^1].

## ✅ Strengths

- **The most common “internal ChatGPT” portal.** Accounts, history, documents, search in your documents ([[00-lexique/rag|RAG]]) and on the web, several models, extensions and tool calling[^2].
- **Independent of the engine**: [[00-lexique/ollama|Ollama]], [[00-lexique/vllm|vLLM]] or any OpenAI-compatible API, local or online[^3].
- **Simple to install on your own premises**: a Docker image, with Ollama or CUDA acceleration included if needed, or `pip install open-webui`[^3].
- **Team features**: shared folders with rights per user or per group, external knowledge bases, LDAP group synchronization, sub-agents (versions 0.10 and 0.11, summer 2026)[^4][^5].
- **Observable**: traces, metrics and logs exportable to your own tools through OpenTelemetry[^6].

## ⚠️ Limits and risks

- **Not an inference engine.** Open WebUI does not run the model: the server is sized separately.
- **Administrators read everyone's conversations.** To configure: `ENABLE_ADMIN_CHAT_ACCESS=false`. This only hides them in the interface: whoever has access to the database still reads them, and users must be told so[^6].
- **It listens on the whole network.** To configure: publish the port on `127.0.0.1` only, behind an HTTPS proxy, and replace `CORS_ALLOW_ORIGIN`, which accepts all sites by default, with your address[^6][^7].
- **Added tools and functions run code on the server**, with Open WebUI's rights, and can install Python packages. To configure: reserve their creation for trusted people, and `ENABLE_PIP_INSTALL_FRONTMATTER_REQUIREMENTS=false`[^6][^7].
- **An update can change the database**, like 0.14.0: back up first, and update all instances at the same time[^8].
- **Each user can no longer connect their own model.** “Direct Connections” disappeared in 0.13.4; the Tether desktop application replaces them, with an Enterprise license required in an organization[^9].
- **Document search tuned for English at the start.** The default [[00-lexique/embedding|embedding]] model, `all-MiniLM-L6-v2`, lists only English on its model card[^12]. To configure for documents in French: a multilingual model (`EMBEDDING_MODEL`, or *Settings > Documents*), then "Reindex Vectors", because documents already imported keep their old vectors. Exact-word search (`ENABLE_HYBRID_SEARCH`) and reranking of the passages found (`RERANKING_MODEL`) exist, but are off at the start[^6].
- **Security advisories.** 160 advisories in 2026, one of them critical and 66 of high severity, all fixed as of 12 December; they include account takeovers through OAuth, requests to internal services (SSRF) and tools run on behalf of another user[^10]. The list lags behind the fixes: 0.14.0 (7 December) fixes flaws that the vendor will only describe once their numbers are assigned, and it recommends installing it as soon as possible[^8]. Never freeze a version, and apply the official hardening guide[^7].

## 🔒 Sovereignty and privacy

- **Data**: history, documents and search index stay in the instance, where administrators have access to them (see above).
- **Model**: local through Ollama (`OLLAMA_BASE_URL`) or vLLM. As soon as an online provider is connected, conversations follow it, and `OFFLINE_MODE` does not prevent it[^6].
- **Telemetry**: off in the official Docker image. With pip or a rebuilt image, set `SCARF_NO_ANALYTICS=true`, `DO_NOT_TRACK=true` and `ANONYMIZED_TELEMETRY=false`[^11].
- **Offline**: yes, once the images, the models and the [[00-lexique/embedding|embedding]] model are downloaded. `OFFLINE_MODE=true` then turns off the update check and downloads from Hugging Face[^6].

## 🔗 See also

[[05-agents-et-assistants-on-prem/assistants-personnels/solutions/anythingllm|AnythingLLM]] · [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/jan-ai|Jan]] · [[04-blueprints/scenario-b-sme-appliance|Scenario B: SME appliance]] · [[04-blueprints/scenario-d-datacenter|Scenario D]] · [[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: Open WebUI Docs, *License* (branding clause since v0.6.6), accessed 2026-12-12. <https://docs.openwebui.com/license/>
[^2]: Open WebUI Docs, home, accessed 2026-12-13. <https://docs.openwebui.com/>
[^3]: Open WebUI, README, accessed 2026-12-13. <https://github.com/open-webui/open-webui>
[^4]: Open WebUI, *Release v0.10.0*, 2026-06-29. <https://github.com/open-webui/open-webui/releases/tag/v0.10.0>
[^5]: Open WebUI, *Release v0.11.0*, 2026-07-27. <https://github.com/open-webui/open-webui/releases/tag/v0.11.0>
[^6]: Open WebUI Docs, *Environment variable configuration*, entries `ENABLE_OTEL`, `ENABLE_ADMIN_CHAT_ACCESS`, `CORS_ALLOW_ORIGIN`, `ENABLE_PIP_INSTALL_FRONTMATTER_REQUIREMENTS`, `OLLAMA_BASE_URL` and `OFFLINE_MODE`, accessed 2026-12-13; `EMBEDDING_MODEL`, `ENABLE_HYBRID_SEARCH` and `RERANKING_MODEL`, on 2026-12-15. <https://docs.openwebui.com/reference/env-configuration/>
[^7]: Open WebUI Docs, *Hardening*, accessed 2026-12-12. <https://docs.openwebui.com/getting-started/advanced-topics/hardening>
[^8]: Open WebUI, *Release v0.14.0*, “Security Advisory” and “Database Migrations”, 2026-12-07. <https://github.com/open-webui/open-webui/releases/tag/v0.14.0>
[^9]: Open WebUI, *Open WebUI v0.13.4: AI that does the work, not just answers*, 2026-11-19. <https://openwebui.com/blog/v0-13-4-ai-that-does-the-work-not-just-answers>
[^10]: Open WebUI, security advisories, including GHSA-2r4p-jpmg-48f4 (critical, fixed in 0.9.0), count of 2026-12-12. <https://github.com/open-webui/open-webui/security/advisories>
[^11]: Open WebUI, `Dockerfile`, accessed 2026-12-12. <https://github.com/open-webui/open-webui/blob/main/Dockerfile>
[^12]: Sentence Transformers, `all-MiniLM-L6-v2` model card (`language: en`), accessed 2026-12-15. <https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2>

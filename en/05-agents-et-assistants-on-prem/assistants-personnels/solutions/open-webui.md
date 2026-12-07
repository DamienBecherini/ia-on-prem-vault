---
title: "Open WebUI"
description: Self-hosted web interface for Ollama and OpenAI-compatible backends, suited to local multi-user deployments.
sidebar:
  order: 2
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 🔍 Quick overview

Open WebUI is a self-hosted web platform for exposing local models via Ollama, vLLM, or any OpenAI-compatible API. The project presents itself as extensible, feature-rich, and capable of running entirely offline[^1][^2].

> [!tip] The right use case
> Open WebUI is often the best first choice for an SME or lab that wants to turn an Ollama server into a shared interface: user accounts, history, files, RAG, multiple models, and centralized administration. Mind the legal framework: since v0.6.6 (April 2025), the "Open WebUI License" (BSD-3 with a branding clause, not recognized by the OSI) forbids removing or hiding the Open WebUI branding beyond 50 users over 30 days, unless you hold an enterprise license[^5].

## 💡 Why this project interests us

Open WebUI occupies the "internal ChatGPT portal" place in an on-premise stack. It does not replace the inference engine: it orchestrates model access, interface, users, files, and plugins.

In this vault, it is the reference solution for the **simple multi-user** scenario: a local backend, a web interface, permissions, easy adoption.

## ✅ Strengths

- **Self-hosted**: Docker, Kubernetes, Python, images with Ollama or CUDA as needed[^1].
- **Provider-agnostic**: Ollama, OpenAI-compatible APIs, vLLM, and other backends[^2].
- **Mature user experience**: history, files, RAG, plugins, multiple models.
- **Credible local deployment**: can be linked to Ollama via `OLLAMA_BASE_URL`[^3].
- **Controllable observability**: OpenTelemetry available for your own traces/logs in production[^3].
- **Recent team features**: versions 0.10 (June 2026) and 0.11 (July 2026) add shared folders with per-group permissions, external knowledge bases, automatic context compaction, **sub-agents**, and LDAP group synchronization: features that bring Open WebUI closer to an enterprise portal, and just as many surfaces to administer[^6].

## ⚠️ Limitations and risks

- **Not an inference engine**: Ollama/vLLM must be sized separately.
- **Administration surface**: accounts, plugins, CORS, secrets, and network exposure must be hardened.
- **Cloud provider possible**: if connected to OpenAI/Anthropic, data follows the chosen provider.
- **Telemetry/analytics to verify**: the official Docker image sets `SCARF_NO_ANALYTICS=true`, `DO_NOT_TRACK=true`, and `ANONYMIZED_TELEMETRY=false` by default; for a pip install or a rebuilt image, set them explicitly and enable `OFFLINE_MODE=true` in a strict context[^3][^7].

## 🔒 Sovereignty and privacy

- **Data:** stored in the self-hosted instance.
- **Model:** local if `OLLAMA_BASE_URL` / local vLLM; cloud if external provider configured.
- **Memory:** history and RAG in the instance.
- **Telemetry:** disable recommended via environment variables[^3].
- **100% offline mode:** yes if images, models, and dependencies are preloaded; `OFFLINE_MODE=true` and `HF_HUB_OFFLINE=1` cut downloads and network checks[^3].
- **Verdict:** ⚠️ configurable — excellent on-prem if hardened, but multi-provider by nature.

See the full grid: [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Sovereignty & Privacy]].

## 🔗 Possible integration in this vault

Open WebUI is a good companion to the blueprints:

- [[04-blueprints/scenario-a-dev-lab|Scenario A]]: local personal UI in front of Ollama.
- [[04-blueprints/scenario-b-sme-appliance|Scenario B]]: SME portal for a few users.
- [[04-blueprints/scenario-d-datacenter|Scenario D]]: access front on vLLM/TensorRT-LLM behind proxy.

## 📊 Project maturity

Very widely used and actively maintained project (about 160,000 GitHub stars, v0.13.5 as of 2026-11-25), with a large GitHub community and plugin ecosystem. Product maturity is good, but the attack surface follows: 160 security advisories published in 2026 as of 7 December, including one critical (LDAP authentication bypass with an empty password, fixed in 0.9.0) and 66 of high severity. Of the 88 advisories published between June and September, about thirty are of high severity (account takeover via OAuth, SSRF toward internal services, cross-user tool execution) and three are exploitable without an account. Fixes ship only in current releases: an SME must follow the release train without ever staying below 0.13.1 (2026-11-08). Like 0.12.4 and 0.12.5, it ships security fixes whose advisories the vendor will only publish once CVEs are assigned. The vendor recommends going straight to 0.13.4 (2026-11-17), after a database backup: 0.13.1 changes the schema, which requires updating all instances at the same time. v0.13.5 (2026-11-25) brings more security fixes, whose advisories are also waiting for their CVEs: apply it[^9]. Few recent advisories therefore does not mean few flaws. 0.13.4 also removes Direct Connections, that is, the models and tool servers that each user added in their settings. They now go through the Tether desktop app, free for personal non-commercial use but subject to an Enterprise license in a business setting[^8]. It must not pin a version and must apply the official hardening guide[^4].

## 🔗 See also

- [[00-lexique/ollama|Ollama]] · [[00-lexique/vllm|vLLM]] — inference backends
- [[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]] · [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ Inference engines]]
- [[04-blueprints/scenario-b-sme-appliance|Scenario B]] · [[04-blueprints/scenario-d-datacenter|Scenario D]]
- [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/anythingllm|AnythingLLM]] · [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/jan-ai|Jan.ai]] — RAG/UI alternatives
- [[06-mise-en-oeuvre/local-inference-security|🔐 Inference security]] · [[06-mise-en-oeuvre/evaluate-local-model|🧪 Evaluate a model]]

## 📚 Sources

[^1]: Open WebUI GitHub — self-hosted offline platform, Ollama support, and Docker/Kubernetes images. <https://github.com/open-webui/open-webui>
[^2]: Open WebUI Docs — home, providers, and features. <https://docs.openwebui.com/>
[^3]: Open WebUI — *Environment Variable Configuration*: `OLLAMA_BASE_URL`, `OFFLINE_MODE`, `HF_HUB_OFFLINE`, `ENABLE_OTEL*`, `OTEL_EXPORTER_OTLP_ENDPOINT`, read on 2026-10-09. <https://docs.openwebui.com/reference/env-configuration/>
[^4]: Open WebUI — *Security advisories* (160 advisories published in 2026 as of 2026-12-07: 1 critical, 66 high, 86 medium, 7 low; the critical one is GHSA-2r4p-jpmg-48f4 / CVE-2026-44551 of 2026-05-05, versions ≤ 0.8.12, fixed in 0.9.0; 88 advisories between 2026-06-11 and 2026-09-28: 30 high, 53 medium, 5 low; GitHub API counts of 2026-10-10 and 2026-12-07) and *Hardening* guide. <https://github.com/open-webui/open-webui/security/advisories> · <https://docs.openwebui.com/getting-started/advanced-topics/hardening>
[^5]: Open WebUI — *License* (BSD-3 up to v0.6.5; branding clause since v0.6.6 of 2025-04-19, "50 users or fewer over 30 days" exemption, not OSI-approved), accessed 2026-10-10. <https://docs.openwebui.com/license/>
[^6]: Open WebUI — *Releases* v0.10.0 (2026-06-29: shared folders, external knowledge bases, context compaction) and v0.11.0 (2026-07-27: sub-agents, LDAP group synchronization). <https://github.com/open-webui/open-webui/releases/tag/v0.10.0> · <https://github.com/open-webui/open-webui/releases/tag/v0.11.0>
[^7]: Open WebUI — *Dockerfile* (`SCARF_NO_ANALYTICS=true`, `DO_NOT_TRACK=true`, `ANONYMIZED_TELEMETRY=false` by default), read on 2026-10-09. <https://github.com/open-webui/open-webui/blob/main/Dockerfile>
[^8]: Open WebUI, *Open WebUI v0.13.4: AI that does the work, not just answers* ("go straight to v0.13.4"; v0.13.1 includes security fixes whose advisories will be published once CVEs are assigned; schema change, no gradual update; Direct Connections replaced in v0.13.4 by Tether, free for personal non-commercial use, Enterprise license required in an organization), 2026-11-19 · *Open WebUI v0.12.4 and v0.12.5* (security fixes in both versions), 2026-11-04 · *Releases* (v0.13.1 of 2026-11-08, v0.13.4 of 2026-11-17). <https://openwebui.com/blog/v0-13-4-ai-that-does-the-work-not-just-answers> · <https://openwebui.com/blog/v0-12-4-and-v0-12-5-accessibility-and-shared-notes> · <https://github.com/open-webui/open-webui/releases>
[^9]: Open WebUI, *Release v0.13.5* ("Update Open WebUI deployments to 0.13.5 promptly to receive this release's security fixes"; details published in the security advisories once CVEs are assigned), 2026-11-25. <https://github.com/open-webui/open-webui/releases/tag/v0.13.5>

---
title: "🧱 Bricks around the agent: gateway, sandbox, web, guardrails"
description: "What you really need around an agent running on a local model: model gateway, sandbox, web search and reading, guardrails, observability. What the guide recommends, and the projects to stop choosing."
sidebar:
  order: 8
last_modified: "2026-12-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent"
---

> [!tip] In brief
> A coding agent with a local model needs only two extra bricks: a closed place where it works (a sandbox, with no network except what it needs) and, if it has to verify sources, a self-hosted web search with a tool that reads the pages. A model gateway, guardrails and an observability tool come after, if they answer a specific need. This page says which to choose for each brick, and which to stop choosing in 2026.

State as of 7 December 2026. GitHub stars, versions and security advisories were read that day; default settings come from each project's documentation, read at the source. None of these bricks was tried for this guide.

## 🧭 What you really need

| Brick | Needed? | Guide's choice |
| :-- | :-- | :-- |
| Sandbox | **Yes**, as soon as the agent runs commands | Rootless container with no network to start; virtual machine for an agent that touches sensitive data |
| Web search and reading | If the agent verifies sources | SearXNG to search; Crawl4AI or Jina Reader to read |
| Model gateway | No, for a single agent | Ollama is enough; llama-swap for several models on one GPU; [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/litellm\|LiteLLM]] to mix local and cloud |
| Guardrails | No, never instead of the rest | A guard model as a detection layer, in addition to the rules in [[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent\|🛡️ Securing an agent that acts]] |
| Observability | No, the run logs are enough at first | Langfuse, Phoenix or Opik, **telemetry switched off** |

The criterion for the pages is the same as for the [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|coding agents]]: living project, open licence, works with a local model without an account. The others get a single line.

## 🔀 Model gateway

A gateway sits between the agent and the model server: it groups several models behind a single address, switches from one to another, and counts consumption. For **one** agent and **one** local server, it adds nothing: [[00-lexique/ollama|Ollama]] already speaks the OpenAI format and the Anthropic one ("Ollama supports a subset of the Anthropic Messages API")[^1], so most agents plug into it directly. A gateway is one more layer to keep up to date: LiteLLM had four flaws listed in CISA's Known Exploited Vulnerabilities catalog in 2026 (see its page).

| Tool | Licence | For whom | Good to know |
| :-- | :-- | :-- | :-- |
| **Ollama alone** | MIT | One agent, one server | OpenAI- and Anthropic-compatible APIs, key ignored[^1] |
| **llama-swap** | MIT | Several models on a single GPU | Loads the requested model on demand (llama.cpp, vLLM…); "works with any OpenAI and Anthropic API compatible server"[^2]; v280 of 7 December 2026, no security advisory, about 6,400 stars |
| [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/litellm\|LiteLLM]] | MIT (separate enterprise folder) | Mixing local and cloud models, per-key budgets | The most complete; many flaws in 2026, monthly update mandatory (see the page) |
| Bifrost | Apache-2.0 | Alternative to LiteLLM | Ollama and vLLM providers; adaptive load balancing, clustering, guardrails and MCP gateway reserved for the enterprise offer; three advisories in 2026, including a critical code execution (September, fixed in 2.1.0)[^3] |
| Olla | Apache-2.0 | Spreading load across several local servers | Ollama, vLLM and llama.cpp; young (about 350 stars)[^4] |
| Agent Router (formerly Envoy AI Gateway), agentgateway, Kong | Apache-2.0 | Those who already have Kubernetes or an API gateway | Heavy for one agent; Envoy AI Gateway has become Agent Router, a project of the Agentic AI Foundation[^5] |

## 📦 Sandbox

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] explains why to isolate the whole agent and cut its network. What remains is choosing the tool. The Canadian guidelines give the order: "hardware-isolated VMs are recommended instead of containers (e.g., Docker) or user-space kernel sandboxes (e.g., gVisor), which only offer weaker isolation"[^6]. A container shares the machine's kernel; a kernel flaw is enough to get out of it.

From simplest to most isolated:

| Tool | Isolation | Licence | Good to know |
| :-- | :-- | :-- | :-- |
| **Rootless Podman** or Docker, `--network=none` | Container (shared kernel) | Apache-2.0 | The simplest; `none`: "the container has no network connectivity"[^7]; for a code repository without sensitive data |
| gVisor | User-space kernel | Apache-2.0 | Slips under Docker; "runs in userspace", is not a virtual machine; network can be cut (`--network=none`)[^8] |
| **microsandbox** | MicroVM (KVM) | Apache-2.0 | No daemon or account; Internet **open** by default (local network and host blocked), `--no-net` or a list of domains; "still beta software"[^9] |
| Self-hosted E2B (Embed) | Firecracker microVM | Apache-2.0 | The whole stack on one Linux machine with KVM, key generated on site, per-sandbox egress firewall; heavier, designed for a sandbox API[^10] |
| Kata Containers, Firecracker | Lightweight virtual machine | Apache-2.0 | Low-level bricks: network and policy are yours to build |
| Docker Sandboxes (`sbx`) | MicroVM | **Proprietary** | Free locally, including for commercial use; TCP egress blocked unless a rule allows it; but closed code and **Docker account required**[^11] |

For isolation without a container, at the process level, `sandbox-runtime` (Apache-2.0) denies all network by default (see the security page). bubblewrap, which it uses on Linux, is only a building block: "bubblewrap is not a complete, ready-made sandbox with a specific security policy"[^12].

## 🌐 Web search and reading

Searching is not enough: the agent must then read the page. The principle and the SSRF risk are in [[05-agents-et-assistants-on-prem/agents-custodiens/recherche-web-et-sources|🔍 Web Search & Sources]].

| Tool | Role | Licence | Good to know |
| :-- | :-- | :-- | :-- |
| **SearXNG** | Search (meta-search engine) | AGPL-3.0 | No account or API key, but queries still go out to the engines queried, from your instance: unusable on a cut-off network. Keep it behind access control. Ships with the `html` format only (add `json` for an agent) and a default secret key to replace (`SEARXNG_SECRET`); its bot limiter needs a Valkey database. No numbered releases: update regularly. No published security advisory[^13] |
| **Crawl4AI** | Reading (page → Markdown), model-based extraction | Apache-2.0 | Ollama possible; **36 security advisories in 2026**, including 5 critical, all on its Docker server (code execution, SSRF): version 0.9.6 at minimum, never exposed, inside the agent's sandbox; its web search exists only in the cloud[^14] |
| **Jina Reader** | Reading (page → Markdown) | Apache-2.0 | A Docker image (`ghcr.io/jina-ai/reader:oss`), no model; no published release or advisory; its search goes through third-party services[^15] |
| Playwright MCP | Browser driven by the agent | Apache-2.0 | For pages that need clicks; "Playwright MCP is **not** a security boundary", and `--allowed-origins` "does not serve as a security boundary and does not affect redirects": to be locked inside the sandbox[^16] |
| Firecrawl | Site reading and crawling | AGPL-3.0 | "The default API is unauthenticated"; agent, browser, screenshots and actions reserved for the cloud; a critical code execution in July 2026 (fixed in 2.11.31)[^17] |
| Browser Use | Browsing agent | MIT | Ollama possible, but by default the publisher's cloud model and browser, and statistics sent (`ANONYMIZED_TELEMETRY=false`)[^18] |

## 🧯 Guardrails

A guardrail reads what goes into or out of the model and flags an injection, dangerous content, a leak. It is a classifier: it makes mistakes, and its authors say so. Meta, for Prompt Guard 2: "adversaries may develop sophisticated attacks specifically to bypass detection"[^19]; for Llama Guard 4: it "may be susceptible to adversarial attacks or prompt injection attacks"[^20]. A guardrail adds a detection layer; it replaces neither the sandbox, nor the cut network, nor human approval.

| Tool | What it detects | Licence | Good to know |
| :-- | :-- | :-- | :-- |
| **Granite Guardian 4.1** (IBM) | Dangerous content, jailbreak, invented tool calls | Apache-2.0 | Official page in the Ollama library; "only trained and tested on English data"[^21] |
| **Qwen3Guard** (Alibaba) | Dangerous content, personal data, jailbreak | Apache-2.0 | Sizes 0.6B, 4B, 8B; "supports 119 languages and dialects", so French; vLLM or SGLang, no official Ollama page[^22] |
| Prompt Guard 2 (Meta) | Prompt injection, jailbreak | Llama 4 licence, access on request | Small classifier (86M or 22M), not a chat model[^19] |
| NeMo Guardrails (NVIDIA) | Framework to chain checks | Apache-2.0 | Ollama integrated; **usage statistics sent by default**, `NEMO_GUARDRAILS_NO_USAGE_STATS=1` to switch them off[^23] |
| Pipelock | Egress proxy: secret exfiltration, injection, SSRF, MCP tools | Apache-2.0 (enterprise part under ELv2) | Complements the cut network when the agent has to reach out; young, six advisories in 2026; its authors warn that data can still leave through an approved service[^24] |

Llama Guard 4 has no official Ollama page and its access is on request; Ollama offers only Llama Guard 3.

## 📈 Observability: switch off telemetry

The three common self-hosted observability tools send statistics to their publisher **by default**, even when installed at home. None sends traces or prompts, according to their documentation; but Langfuse, for example, sends up to 30 domains of its users' e-mail addresses, with their count[^25].

| Tool | Licence | Variable to switch off |
| :-- | :-- | :-- |
| Langfuse (ClickHouse since January 2026) | MIT, commercial `ee` folders | `TELEMETRY_ENABLED=false` on all containers[^25] |
| Arize Phoenix | Elastic License 2.0 (not free in the OSI sense) | `PHOENIX_TELEMETRY_ENABLED=false`[^26] |
| Opik | Apache-2.0 | `OPIK_USAGE_REPORT_ENABLED=false`[^27] |

Installation and dashboards are in [[06-mise-en-oeuvre/monitoring-inference-stack|📊 Monitoring the inference stack]].

## 🚫 Not to choose in 2026

| Project | Family | Reason | Observed on |
| :-- | :-- | :-- | :-- |
| TensorZero | Gateway | Repository archived in June 2026, last release on 4 June[^28] | 2026-12-07 |
| Helicone | Gateway, observability | Acquired by Mintlify on 3 March 2026, "maintenance mode"[^29] | 2026-12-07 |
| Portkey Gateway | Gateway | Acquisition by Palo Alto Networks announced on 30 April 2026; no release since 12 January 2026[^30] | 2026-12-07 |
| Daytona | Sandbox | Repository archived: "core development has moved to a private codebase"[^31] | 2026-12-07 |
| LLM Guard | Guardrails | Repository archived in July 2026, models no longer maintained[^32] | 2026-12-07 |

## 🔗 See also

- [[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|🧰 Coding agents: comparison]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/recherche-web-et-sources|🔍 Web Search & Sources]]
- [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: Ollama Docs, *Anthropic compatibility* ("Connect Anthropic clients and tools such as Claude Code to Ollama. Ollama supports a subset of the Anthropic Messages API") and *OpenAI compatibility*, accessed 2026-12-07. <https://docs.ollama.com/api/anthropic-compatibility> · <https://docs.ollama.com/api/openai-compatibility>
[^2]: mostlygeek, *llama-swap* (README: "On-demand model switching for many local AI servers"; MIT; v280 of 2026-12-07; no published advisory), accessed 2026-12-07. <https://github.com/mostlygeek/llama-swap>
[^3]: maximhq, *Bifrost* (README: "enterprise deployments unlock advanced capabilities including adaptive load balancing, clustering, guardrails, MCP gateway"; advisories GHSA-86gf-xh3g-rvxq critical and GHSA-2qp8-4xgm-fw6g high of 2026-09-23, GHSA-w98g-5w9p-p3rc high of 2026-07-21), accessed 2026-12-07. <https://github.com/maximhq/bifrost/security/advisories>
[^4]: thushan, *Olla* (Apache-2.0, v0.2.0 of 2026-11-24), accessed 2026-12-07. <https://github.com/thushan/olla>
[^5]: Agent Router, README ("Envoy AI Gateway is now Agent Router, an Agentic AI Foundation project"), accessed 2026-12-07. <https://github.com/theagentrouter/agent-router>
[^6]: Canadian AI Safety Institute (ISED), *Technical Guidelines for AI Agent Containment*, modified 2026-11-30, accessed 2026-12-07. <https://ised-isde.canada.ca/site/ised/en/technical-guidelines-ai-agent-containment>
[^7]: Podman, *--network* ("none: Create a network namespace for the container but do not configure network interfaces for it, thus the container has no network connectivity"), accessed 2026-12-07. <https://github.com/containers/podman/blob/main/docs/source/markdown/options/network.md>
[^8]: gVisor, README ("runs in userspace"; "not a VM") and *Networking* (`--network=none`), accessed 2026-12-07. <https://github.com/google/gvisor> · <https://gvisor.dev/docs/user_guide/networking/>
[^9]: superradcompany, *microsandbox* (README: "Microsandbox is still beta software"; *Networking*: "Sandboxes can reach the public internet by default"; v0.8.4 of 2026-11-30), accessed 2026-12-07. <https://github.com/superradcompany/microsandbox>
[^10]: E2B, *runtime* ("The runtime needs Linux with KVM") and *Embed* (whole stack "on a single machine"; "Nothing leaves the node"), accessed 2026-12-07. <https://github.com/e2b-dev/runtime>
[^11]: Docker Docs, *Docker Sandboxes* ("The sbx CLI and local sandbox compute are free to use, including for commercial work"), *FAQ* ("Why do I need to sign in?") and *Default security posture* ("All outbound TCP traffic […] is blocked unless an explicit rule allows the destination"); licence "Proprietary" (docker/sbx-releases repository), accessed 2026-12-07. <https://docs.docker.com/ai/sandboxes/> · <https://github.com/docker/sbx-releases>
[^12]: containers, *bubblewrap*, README, accessed 2026-12-07. <https://github.com/containers/bubblewrap>
[^13]: SearXNG, `searx/settings.yml` (`formats: - html`; `secret_key: "ultrasecretkey"`), *Limiter* (“The limiter requires a Valkey database”), *How to update* (“each commit to the master branch is a release”) and the repository's advisories, accessed 2026-12-12. <https://github.com/searxng/searxng/blob/master/searx/settings.yml> · <https://docs.searxng.org/admin/searx.limiter.html> · <https://docs.searxng.org/admin/update-searxng.html>
[^14]: unclecode, *Crawl4AI*, security advisories (36 published in 2026, including 5 critical; last batch fixed in 0.9.6 on 2026-11-20) and README (`/search`, `/serp`, `/answer` search in the cloud), accessed 2026-12-07. <https://github.com/unclecode/crawl4ai/security/advisories>
[^15]: Jina AI, *Reader*, README (image `ghcr.io/jina-ai/reader:oss`), accessed 2026-12-07. <https://github.com/jina-ai/reader>
[^16]: Microsoft, *Playwright MCP*, README, accessed 2026-12-07. <https://github.com/microsoft/playwright-mcp>
[^17]: Firecrawl, *SELF_HOST.md* ("The default API is unauthenticated") and *Self-hosting* ("Use Firecrawl Cloud" for Agent, Browser, interact); advisory GHSA-7843-ffpq-5f9p (critical, 2026-07-29, fixed in 2.11.31), accessed 2026-12-07. <https://github.com/firecrawl/firecrawl/blob/main/SELF_HOST.md> · <https://docs.firecrawl.dev/contributing/self-host>
[^18]: Browser Use, README (`bu-4.0` model and cloud browser by default; `ANONYMIZED_TELEMETRY=false`), accessed 2026-12-07. <https://github.com/browser-use/browser-use>
[^19]: Meta, *Llama Prompt Guard 2*, 86M model card, accessed 2026-12-07. <https://github.com/meta-llama/PurpleLlama/blob/main/Llama-Prompt-Guard-2/86M/MODEL_CARD.md>
[^20]: Meta, *Llama Guard 4*, model card, accessed 2026-12-07. <https://github.com/meta-llama/PurpleLlama/blob/main/Llama-Guard4/12B/MODEL_CARD.md>
[^21]: IBM, *granite-guardian-4.1-8b* (model card, Apache-2.0) and Ollama, *granite4.1-guardian*, accessed 2026-12-07. <https://huggingface.co/ibm-granite/granite-guardian-4.1-8b> · <https://ollama.com/library/granite4.1-guardian>
[^22]: Qwen, *Qwen3Guard-Gen-8B* (model card: "Qwen3Guard-Gen supports 119 languages and dialects"; `vllm>=0.9.0`), accessed 2026-12-07. <https://huggingface.co/Qwen/Qwen3Guard-Gen-8B>
[^23]: NVIDIA, *NeMo Guardrails*, README ("Set `NEMO_GUARDRAILS_NO_USAGE_STATS=1` to opt out. This does not disable configured model or guardrail service calls"), accessed 2026-12-07. <https://github.com/NVIDIA/NeMo-Guardrails>
[^24]: PipeLab, *Pipelock*, README ("data can still leave through an approved service"); six advisories published in 2026, accessed 2026-12-07. <https://github.com/pipelab-org/pipelock>
[^25]: Langfuse, *Telemetry* ("Up to 30 email domains from the local `users` table with user counts"; `TELEMETRY_ENABLED=false`) and *Langfuse joins ClickHouse* (2026-01-16), accessed 2026-12-07. <https://langfuse.com/self-hosting/telemetry> · <https://langfuse.com/blog/joining-clickhouse>
[^26]: Arize AI, *Phoenix*, README (Telemetry section, `PHOENIX_TELEMETRY_ENABLED=false`; Elastic License 2.0), accessed 2026-12-07. <https://github.com/Arize-ai/phoenix>
[^27]: Comet, *Opik: Anonymous usage statistics* ("enabled by default"; `OPIK_USAGE_REPORT_ENABLED`), accessed 2026-12-07. <https://www.comet.com/docs/opik/self-host/configure/anonymous_usage_statistics>
[^28]: TensorZero, GitHub repository (archived; last release 2026.6.0 of 2026-06-04), accessed 2026-12-07. <https://github.com/tensorzero/tensorzero>
[^29]: Mintlify, *Mintlify acquires Helicone* (2026-03-03: "Helicone will continue operating in maintenance mode"), accessed 2026-12-07. <https://mintlify.com/blog/mintlify-acquires-helicone>
[^30]: Palo Alto Networks, *Palo Alto Networks to Acquire Portkey* (2026-04-30); Portkey, last release v1.15.2 of 2026-01-12, accessed 2026-12-07. <https://www.paloaltonetworks.com/company/press/2026/palo-alto-networks-to-acquire-portkey-to-secure-the-rise-of-ai-agents> · <https://github.com/Portkey-AI/gateway/releases>
[^31]: Daytona, README ("As of June 2026, Daytona's core development has moved to a private codebase. This repository will receive no further updates, fixes, or releases."), accessed 2026-12-07. <https://github.com/daytonaio/daytona>
[^32]: Protect AI, *LLM Guard*, README ("This project and its associated models on Hugging Face are no longer under active development or maintained"), last commit 2026-07-08, accessed 2026-12-07. <https://github.com/protectai/llm-guard>

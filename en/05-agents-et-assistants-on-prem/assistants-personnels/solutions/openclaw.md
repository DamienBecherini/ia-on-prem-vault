---
title: "OpenClaw"
description: "The most widespread open personal assistant (MIT), reachable through messaging apps and able to act on the machine; the CERT-FR prohibits it on workstations: use it only on an isolated, hardened machine."
sidebar:
  order: 7
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!danger] CERT-FR advisory
> On April 13, 2026, the CERT-FR wrote: « En l'état, les assistants personnels autonomes tels qu'OpenClaw ne doivent pas être déployés sur des postes de travail et leur usage doit être proscrit, tant que le produit n'est pas stabilisé et éprouvé du point de vue de la sécurité. » (As it stands, autonomous personal assistants such as OpenClaw must not be deployed on workstations and their use must be prohibited, as long as the product is not stabilized and proven from a security standpoint.) The bulletin limits their use to isolated test environments with no sensitive data, and calls for human validation whenever a system command or an action with side effects is considered[^1]. This page exists because this is the tool many people will install: it says on which machine and with which settings.

> [!tip] In brief
> OpenClaw is an assistant you write to from your usual messaging app and that acts on the computer it runs on: it reads and writes files, runs commands, sends messages. It is free, open, and can work with an AI installed at your place. But as shipped, it runs commands without asking, and the French cybersecurity agency advises against installing it on a workstation. If you try it, do so on a separate machine, with no sensitive data.

## 🔍 Quick overview

OpenClaw is a persistent personal assistant under the MIT license, backed by the OpenClaw Foundation, a non-profit with no paid tier and no hosted service[^2]. A gateway runs continuously on the machine; you talk to it through WhatsApp, Telegram or other messaging apps, and the agent acts with tools: shell commands, files, browser, messages[^3]. Its memory is plain Markdown files in its workspace (`MEMORY.md`, one note per day)[^4]. It works with a local model: llama.cpp managed by OpenClaw, [[00-lexique/ollama|Ollama]], LM Studio, [[00-lexique/vllm|vLLM]] or SGLang, without an account[^5].

> [!warning] Sovereignty verdict
> **⚠️ Configurable, on an isolated machine only**: local model and local memory are possible, but memory embeddings go to OpenAI by default, commands run without approval and without a sandbox by default, and the project published more than 700 security advisories in 2026.

## 💡 Why this project interests us

It is by far the most followed open personal assistant (about 396,000 GitHub stars), the one readers of this guide will come across[^2]. Its Markdown-file memory is readable and versionable, and its security documentation is one of the most complete in the field: explicit trust model, hardened baseline, audit command[^6].

## ✅ Strengths

- MIT license, independent foundation, near-daily releases (v2026.12.4 of 2026-12-07)[^2].
- Local models without an account; OpenClaw can install and manage a llama.cpp server suited to the machine itself[^5].
- Markdown memory, local SQLite search index[^4].
- Documented safeguards: private messages from strangers get a pairing code and are ignored until approved; the gateway listens only on the local machine and requires a token; `openclaw security audit` flags deviations from the safe configuration[^6][^7].
- Anonymous usage statistics off by default[^8].

## ⚠️ Limits and risks

- **Execution without approval by default.** The documentation says so: for a single trusted operator, host commands are allowed without prompting (`security="full"`, `ask="off"`), and the sandbox is disabled by default[^9][^10].
- **Volume of security advisories.** 723 advisories published in 2026, 14 of them critical (mostly between February and March: privilege escalation leading to code execution, path traversal when installing a plugin, sandbox escape)[^11]. Releases must be followed very closely.
- **Third-party skills.** The public ClawHub registry distributes skills that the documentation asks you to treat as "untrusted code"; its own threat model notes that an installed skill is not isolated from the agent's privileges[^12]. The CERT-FR cites skills used to distribute malware[^1].
- **Small models and injection.** The documentation warns that local models lack the filters of online services, and that the risk of prompt injection is often too high with older or small models as soon as the agent has tools or reads outside content[^5][^13].
- **One gateway, one trust boundary.** OpenClaw is not designed to separate users who do not trust each other: one gateway per person, ideally per machine[^9].

## 🔒 Sovereignty and privacy

- **Data:** conversations sent to the configured model provider and messaging apps[^2].
- **Model:** local possible (llama.cpp, Ollama, LM Studio, vLLM, SGLang)[^5].
- **Memory:** local Markdown files; but "OpenClaw uses OpenAI embeddings by default": memory search sends excerpts to OpenAI until you choose a local provider (`memory.search.provider`: local GGUF, Ollama, LM Studio)[^4].
- **Telemetry:** anonymous statistics with consent only; but a daily update check goes out by default (version, system, architecture), turned off by `update.checkOnStart: false`[^8].
- **100% offline mode:** possible with a local model and local embeddings and the update check turned off; the messaging apps themselves remain online services.
- **Verdict:** ⚠️ configurable, and only on a dedicated machine.

## 🛠️ Minimal setup

A virtual machine or a dedicated computer, with no sensitive data or company secrets, as the CERT-FR asks. Then, in the configuration (inspired by the documentation's hardened baseline)[^6][^10][^8][^4]:

```json5
{
  gateway: { mode: "local", bind: "loopback", auth: { mode: "token", token: "<long random token>" } },
  update: { checkOnStart: false },
  agents: { defaults: { sandbox: { mode: "all" } } },
  memory: { search: { provider: "local" } },
  tools: {
    profile: "messaging",
    fs: { workspaceOnly: true },
    exec: { security: "deny", ask: "always" },
    elevated: { enabled: false },
  },
}
```

Keep private-message pairing and mandatory mentions in groups, do not install a skill without having read it, and run `openclaw security audit --deep` after every change[^6][^7].

## 📊 Project maturity

An extremely active project (MIT, about 396,000 stars), funded by donors including Amazon, OpenAI and Red Hat, with technical support from GitHub and NVIDIA; according to the README, none of them owns or directs it[^2]. The development speed has a downside: 723 security advisories in 2026[^11]. For the CERT-FR, the product is not yet "stabilisé et éprouvé" (stabilized and proven)[^1].

## 🔗 See also

- [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/hermes-agent|Hermes Agent]] — same family, approval by default and built-in local engine
- [[05-agents-et-assistants-on-prem/assistants-personnels/index|🧑‍💼 Personal assistants: comparison]]
- [[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]]
- [[00-lexique/prompt-injection|Prompt injection]] · [[00-lexique/excessive-agency|Excessive agency]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (Vulnerabilities and risks of agentic AI automation products on workstations; CERTFR-2026-ACT-016: « les assistants personnels autonomes tels qu'OpenClaw ne doivent pas être déployés sur des postes de travail » (autonomous personal assistants such as OpenClaw must not be deployed on workstations); use limited to isolated test environments with no sensitive data; « une validation humaine doit être obligatoire dès qu'une commande système ou une action à effet de bord est envisagée » (human validation must be mandatory whenever a system command or an action with side effects is considered); OpenClaw skills used to distribute malware, according to Trend Micro), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: openclaw, *openclaw* (README: "OpenClaw is stewarded by the OpenClaw Foundation, an independent 501(c)(3), and has no paid tier, hosted service, or token"; "OpenAI is a donor, not an owner"; donors including Amazon, OpenAI, Red Hat, technical support from GitHub and NVIDIA; "Your prompts go to the model provider and chat platforms you configure"; MIT license, about 396,000 stars, release v2026.12.4 of 2026-12-07), accessed 2026-12-07. <https://github.com/openclaw/openclaw>
[^3]: OpenClaw Docs, *Trust model* ("Your AI assistant can execute arbitrary shell commands, read/write files, access network services, and send messages to anyone (if given channel access)"), accessed 2026-12-07. <https://docs.openclaw.ai/gateway/security/trust-model>
[^4]: OpenClaw Docs, *Memory* ("OpenClaw remembers things by writing plain Markdown files in your agent's workspace"; "OpenClaw uses OpenAI embeddings by default. Set `memory.search.provider` explicitly to use […] local GGUF, Ollama, LM Studio […]") and *Builtin memory engine* (SQLite index; without an embeddings provider, keyword search only), accessed 2026-12-07. <https://docs.openclaw.ai/concepts/memory> · <https://docs.openclaw.ai/concepts/memory-builtin>
[^5]: OpenClaw Docs, *Local models* (managed llama.cpp server, Ollama, LM Studio, vLLM, SGLang, MLX; "Local models do not provide hosted providers' safety filters") and *Ollama* (local URL without token), accessed 2026-12-07. <https://docs.openclaw.ai/gateway/local-models> · <https://docs.openclaw.ai/providers/ollama>
[^6]: OpenClaw Docs, *Security* (`openclaw security audit`, `--deep`, `--fix`) and *Hardened baseline* (`exec: { security: "deny", ask: "always" }`, `elevated: { enabled: false }`, `fs: { workspaceOnly: true }`), accessed 2026-12-07. <https://docs.openclaw.ai/gateway/security> · <https://docs.openclaw.ai/gateway/security/hardened-baseline>
[^7]: OpenClaw Docs, *Access control* (`pairing` policy by default: "Unknown senders get a pairing code; bot ignores them until approved") and *Network exposure* (listens on `loopback` by default, authentication required), accessed 2026-12-07. <https://docs.openclaw.ai/gateway/security/access-control> · <https://docs.openclaw.ai/gateway/security/network-exposure>
[^8]: OpenClaw Docs, *Telemetry* ("Automatic update checks send a daily request by default"; anonymous statistics "off by default"; `update.checkOnStart: false` or `OPENCLAW_NO_AUTO_UPDATE=1`), accessed 2026-12-07. <https://docs.openclaw.ai/gateway/telemetry>
[^9]: OpenClaw Docs, *Trust model* ("Trusted single-operator default: host exec on gateway/node is allowed without approval prompts"; one gateway per trust boundary), accessed 2026-12-07. <https://docs.openclaw.ai/gateway/security/trust-model>
[^10]: OpenClaw Docs, *Sandboxing* ("Sandboxing is off by default"; modes `off`, `non-main`, `all`, Docker by default), accessed 2026-12-07. <https://docs.openclaw.ai/gateway/sandboxing>
[^11]: openclaw, security advisories published in 2026: 723 as of 2026-12-07 (14 critical, 250 high, 390 medium, 69 low), including GHSA-gv46-4xfq-jv58 (code execution through approval bypass), GHSA-qrq5-wjgg-rvqw (path traversal when installing a plugin) and GHSA-9p3r-hh9g-5cmg (sandbox escape). <https://github.com/openclaw/openclaw/security/advisories>
[^12]: OpenClaw Docs, *Skills* ("ClawHub is the public skills registry"; "Treat third-party skills as untrusted code") and the repository's threat model ("No runtime execution sandbox isolates a skill from the agent's own privileges once installed"), accessed 2026-12-07. <https://docs.openclaw.ai/tools/skills> · <https://github.com/openclaw/openclaw/blob/main/docs/security/THREAT-MODEL-ATLAS.md>
[^13]: OpenClaw Docs, *Prompt injection* ("For tool-enabled agents or agents that read untrusted content, prompt-injection risk with older/smaller models is often too high"), accessed 2026-12-07. <https://docs.openclaw.ai/gateway/security/prompt-injection>

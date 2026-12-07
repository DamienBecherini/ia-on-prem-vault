---
title: "Hermes Agent"
description: "Open personal assistant from Nous Research (MIT), reachable through messaging apps, with a built-in local engine that needs no account; asks before dangerous commands, but runs them on the host machine by default."
sidebar:
  order: 8
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!tip] In brief
> Hermes Agent is an assistant you write to from your messaging app or your terminal, that remembers you and acts on the computer. It can download and run an AI on your machine by itself, with no account or key. It filters dangerous commands before running them, but that filter is entrusted to an AI, and commands run by default directly on your computer. Its documentation says so itself: only isolation by the operating system truly protects you.

> [!warning] Same family as OpenClaw
> Bulletin CERTFR-2026-ACT-016 targets « les assistants personnels autonomes tels qu'OpenClaw » (autonomous personal assistants such as OpenClaw); its recommendations apply to Hermes Agent: isolated environment, no sensitive data, human validation of system commands[^1].

## 🔍 Quick overview

Hermes Agent is a persistent personal assistant from Nous Research, under the MIT license[^2]. It runs on the command line, as a desktop app, and behind a messaging gateway (Telegram, Discord, Slack…). It can install and manage a llama.cpp engine and a model suited to the machine by itself: "Nothing leaves your computer: no account, no API key, and no network access after a model is downloaded"[^3]. It also accepts any OpenAI-compatible server ([[00-lexique/vllm|vLLM]], SGLang, [[00-lexique/ollama|Ollama]]) and LM Studio, with a model of at least 64,000 tokens of context[^4].

> [!warning] Sovereignty verdict
> **✅ Sovereign once isolated**: local engine without an account, local memory, shared metrics off by default. But commands run on the host by default, and the approval filter is a model: run it in a container or a virtual machine (see "Minimal setup" below).

## 💡 Why this project interests us

It is the second most followed open personal assistant (about 269,000 GitHub stars), and the only one in the selection to embed its own local engine, with no server to install alongside[^2][^3]. Its default settings are more cautious than OpenClaw's: dangerous commands filtered, messaging users refused until you have authorized them[^5].

## ✅ Strengths

- MIT license, frequent releases (v0.23.6 of 2026-12-02)[^2].
- Built-in local engine, no account or key[^3].
- Local memory: `MEMORY.md` notes and `USER.md` profile in `~/.hermes/memories/`, sessions in a local SQLite database; external memory providers (Honcho, Mem0) are added only through a plugin[^6].
- Approval of dangerous commands by default, refused outright in scheduled tasks and in sessions with nobody to answer[^5].
- Messaging gateway closed by default: without an allowlist, "all users are denied"; pairing by code for private messages[^5].
- Six command execution environments, including Docker with reduced privileges (`--cap-drop ALL`, `no-new-privileges`)[^5].

## ⚠️ Limits and risks

- **Commands on the host by default.** The default execution environment is `local`: "The default runs commands directly on the host"[^7].
- **The filter is a model.** In `smart` mode (the default), an auxiliary model judges the risk: it alone approves what it deems low-risk, refuses what it judges dangerous, and asks the human only when in doubt[^5].
- **The agent does not isolate itself.** The project's security policy says: "The only security boundary against an adversarial LLM is the operating system"; the command execution environment does not isolate the code execution tool, MCP subprocesses or plugins. The supported stance for uncontrolled content (web, incoming email, shared channels) is to run the whole process in a container[^7].
- **Three security advisories in 2026**, two of them high severity: a user admitted on the messaging gateway could run commands on the host through `/goal gate add` (fixed in 0.21.1); an environment file could impose arbitrary variables (fixed in 0.23.2)[^8].
- **Hosted quick start.** The "Free, start now" mode uses a model hosted by Nous Research: explicitly choose the local engine or your own server[^4].
- No bug bounty program[^7].

## 🔒 Sovereignty and privacy

- **Data:** sent to the configured model provider; none if the local engine is used[^3].
- **Model:** built-in local engine, or OpenAI-compatible server[^3][^4].
- **Memory:** local Markdown files and SQLite[^6].
- **Telemetry:** shared metrics off by default, and nothing is sent without a second consent; the update check, however, is on by default (`updates.check`)[^9][^10].
- **100% offline mode:** yes with the local engine and the update check turned off.
- **Verdict:** ✅ sovereign once isolated in a container or a virtual machine.

## 🛠️ Minimal setup

In `~/.hermes/config.yaml`[^5][^10][^11]:

```yaml
terminal:
  backend: "docker"      # commands in a hardened container, not on the host
  docker_network: false  # container with no network (open by default)
approvals:
  mode: manual           # a human approves every dangerous command
updates:
  check: false
```

For an assistant reachable from outside (messaging, email, web), run the whole of Hermes in its Docker image, as its security policy recommends, and allow only named users (`TELEGRAM_ALLOWED_USERS`, `GATEWAY_ALLOWED_USERS`)[^5][^7].

## 📊 Project maturity

A very active project (MIT, about 269,000 stars), published by Nous Research, which also sells optional access to hosted models and tools (Nous Portal)[^2][^4]. Few security advisories published given its reach, but one of them, in December 2026, opened command execution to any admitted user[^8].

## 🔗 See also

- [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/openclaw|OpenClaw]] — same family, more widespread, more permissive by default
- [[05-agents-et-assistants-on-prem/assistants-personnels/index|🧑‍💼 Personal assistants: comparison]]
- [[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]]
- [[00-lexique/prompt-injection|Prompt injection]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (Vulnerabilities and risks of agentic AI automation products on workstations; CERTFR-2026-ACT-016), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: NousResearch, *hermes-agent* (GitHub repository: MIT license, about 269,000 stars, release v0.23.6 of 2026-12-02), accessed 2026-12-07. <https://github.com/NousResearch/hermes-agent>
[^3]: Hermes Agent Docs, *Local models* (llama.cpp engine downloaded and managed; "Nothing leaves your computer: no account, no API key, and no network access after a model is downloaded"), accessed 2026-12-07. <https://hermesagent.com/docs/user-guide/local-models>
[^4]: Hermes Agent Docs, *Quickstart* (custom endpoint: vLLM, SGLang, Ollama; LM Studio; "at least 64,000 tokens of context"; "Free, start now" mode on the hosted model `nous/welcome`; Nous Portal optional), accessed 2026-12-07. <https://hermesagent.com/docs/getting-started/quickstart>
[^5]: Hermes Agent Docs, *Security* (`approvals.mode`: `smart` by default, `manual`, `off`; `cron_mode`, `single_query_mode` and `unattended_mode` set to `deny`; execution environments and Docker hardening; "If no allowlists are configured and `GATEWAY_ALLOW_ALL_USERS` is not set, all users are denied"), accessed 2026-12-07. <https://hermesagent.com/docs/user-guide/security>
[^6]: Hermes Agent Docs, *Memory* (`MEMORY.md`, `USER.md` in `~/.hermes/memories/`; sessions in `~/.hermes/state.db`) and *Memory providers* (external providers through a plugin, one at a time), accessed 2026-12-07. <https://hermesagent.com/docs/user-guide/features/memory>
[^7]: NousResearch, *SECURITY.md* ("The only security boundary against an adversarial LLM is the operating system"; "The default runs commands directly on the host"; isolation of the whole process through the Hermes Docker image; no bug bounty), accessed 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/SECURITY.md>
[^8]: NousResearch, security advisories GHSA-8hwc-9vw4-p6q9 (high, 2026-12-02, CVE-2026-144411, `/goal gate add`, fixed in 0.21.1), GHSA-p22p-9ph6-gmrh (high, 2026-11-19, CVE-2026-130164, fixed in 0.23.2) and GHSA-rfch-f32v-386j (medium, 2026-12-07, fixed in 0.23.4), accessed 2026-12-07. <https://github.com/NousResearch/hermes-agent/security/advisories>
[^9]: NousResearch, *cli-config.yaml.example* ("Shared metrics are disabled by default"; sent only with `send: true`), accessed 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/cli-config.yaml.example>
[^10]: Hermes Agent Docs, *Updating* (`hermes config set updates.check false`; "The default is `true`"), accessed 2026-12-07. <https://hermesagent.com/docs/getting-started/updating>
[^11]: Hermes Agent Docs, *Configuration* (`terminal.docker_network`, "default `true`"; `false` starts the container with `--network=none`), accessed 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/configuration.md>

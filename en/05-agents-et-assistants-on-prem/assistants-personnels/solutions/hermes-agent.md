---
title: "Hermes Agent"
description: "Open personal assistant from Nous Research (MIT), reachable through messaging apps, with a built-in local engine and no account; asks before dangerous commands, but runs them on the host machine by default."
sidebar:
  order: 8
last_modified: "2026-12-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!tip] In brief
> Hermes Agent is an assistant you write to from your messaging app or your terminal, that remembers you and acts on the computer. It can download and run an AI by itself on your machine, without an account or a key. It filters dangerous commands before running them, but this filter is entrusted to an AI, and commands run by default directly on your computer. Its documentation says so itself: only isolation by the system really protects.

> [!warning] Verdict: ✅ sovereign once isolated
> Pick it for an assistant that acts: it is the most cautious one in the selection, provided you run it in a container or a virtual machine, in version 0.23.4 at least. Bulletin CERTFR-2026-ACT-016 targets “autonomous personal assistants such as OpenClaw”; its recommendations apply to it too: isolated environment, no sensitive data, human validation of system commands[^1].
>
> **Local model**: built-in llama.cpp engine, no account or network once the model is downloaded[^2], or your server ([[00-lexique/ollama|Ollama]], LM Studio, [[00-lexique/vllm|vLLM]], SGLang), with at least 64,000 tokens of [[00-lexique/context-window|context]][^3].

## 📤 What leaves the machine by default

- **Your requests, with the quick start.** “Free, start now” uses a model hosted by Nous Research: choose the local engine or your server[^3].
- **The update check**: `updates.check: false`. This setting does not apply to the desktop application, which has its own update system[^4].
- **Your exchanges**, if you go through an online messaging app.

Usage statistics are off, and ask for a second consent before anything is sent[^5]. The memory stays in local files.

## ⚠️ What it does without asking

- **Run on your machine the commands that a model judges low-risk.** This model refuses those it finds dangerous, and only consults you when in doubt. To configure: `approvals.mode: manual`[^6].
- **Act outside the container, even with Docker.** `terminal.backend: docker` isolates the commands and files, and `terminal.docker_network: false` cuts their network[^7]; but MCP servers and extensions stay on the machine, and its security policy adds the code execution tool to them[^8]. As soon as it reads content you do not control (web, e-mails, shared channels), run the whole of Hermes in its Docker image, as this policy asks.
- **Launch with the session**, on installations made since 1.0.0 (December 2026): refuse it at installation, or in Settings → System → Startup[^9].

One protection is in place from the start, which must not be removed: without a list of authorized users, nobody can write to it. Only put named people in it (`GATEWAY_ALLOWED_USERS`)[^6].

## 🛡️ Security advisories

No published advisory without a fix as of 12 December 2026. Three in 2026, two of them of high severity, fixed in 0.23.4 at the latest; one let any user admitted on the messaging app run commands on the machine[^10].

## 🔗 See also

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] · [[00-lexique/prompt-injection|Prompt injection]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: Hermes Agent Docs, *Local models* (“Nothing leaves your computer: no account, no API key, and no network access after a model is downloaded”), accessed 2026-12-12. <https://hermesagent.com/docs/user-guide/local-models>
[^3]: Hermes Agent Docs, *Quickstart* (“at least 64,000 tokens of context”), accessed 2026-12-12. <https://hermesagent.com/docs/getting-started/quickstart>
[^4]: Hermes Agent Docs, *Updating* (“this setting does not control the Desktop application's updater”), accessed 2026-12-12. <https://hermesagent.com/docs/getting-started/updating>
[^5]: NousResearch, `cli-config.yaml.example` (“Shared metrics are disabled by default”), accessed 2026-12-12. <https://github.com/NousResearch/hermes-agent/blob/main/cli-config.yaml.example>
[^6]: Hermes Agent Docs, *Security*, `approvals.mode` (`smart` by default) and user lists (“all users are denied”), accessed 2026-12-12. <https://hermesagent.com/docs/user-guide/security>
[^7]: Hermes Agent Docs, *Configuration*, `terminal.docker_network` (“default true”), accessed 2026-12-12. <https://hermesagent.com/docs/user-guide/configuration>
[^8]: NousResearch, `SECURITY.md`, § 2.2 (“The only security boundary against an adversarial LLM is the operating system”), accessed 2026-12-12. <https://github.com/NousResearch/hermes-agent/blob/main/SECURITY.md>
[^9]: NousResearch, *Release v1.0.0* (“New installs start Hermes at login”), 2026-12-08. <https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0>
[^10]: NousResearch, advisories GHSA-8hwc-9vw4-p6q9 (high, `/goal gate add`), GHSA-p22p-9ph6-gmrh (high) and GHSA-rfch-f32v-386j (medium), accessed 2026-12-12. <https://github.com/NousResearch/hermes-agent/security/advisories>

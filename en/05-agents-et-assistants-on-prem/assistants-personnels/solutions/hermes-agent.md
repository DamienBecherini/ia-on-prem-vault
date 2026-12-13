---
title: "Hermes Agent"
description: "Open personal assistant from Nous Research (MIT), reachable through messaging apps, with a built-in local engine and no account; asks before dangerous commands, but runs them on the host machine by default."
sidebar:
  order: 8
last_modified: "2026-12-13"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!tip] In brief
> Hermes Agent is an assistant you write to from your messaging app or your terminal, that remembers you and acts on the computer. It can download and run an AI by itself on your machine, without an account or a key. It filters dangerous commands before running them, but this filter is entrusted to an AI, and commands run by default directly on your computer. Its documentation says so itself: only isolation by the system really protects.

> [!warning] Verdict: ✅ sovereign once isolated
> Pick it for an assistant that acts: it is the most cautious one in the selection, provided you run it in a container or a virtual machine, in version 0.23.4 at least. Bulletin CERTFR-2026-ACT-016 targets “autonomous personal assistants such as OpenClaw”; its recommendations apply to it too: isolated environment, no sensitive data, human validation of system commands[^1].

## ✅ Strengths

- **Its own local engine**, the only one in the selection: it downloads and manages llama.cpp and picks the version suited to the machine, without an account, without a key and without network once the model is downloaded[^2].
- **More cautious settings than OpenClaw.** Commands judged dangerous go through an approval, and they are refused outright in scheduled tasks and in sessions where nobody can answer[^3].
- **A messaging app closed at the start, which must not be opened.** Without a list of authorized users, nobody can write to it; private messages go through pairing. Only put named people in it (`GATEWAY_ALLOWED_USERS`)[^3].
- **A local, readable memory**: its notes (`MEMORY.md`) and your profile (`USER.md`) are plain files, reread at every session[^4].

## ⚠️ Limits and risks

- **Commands run on the machine itself, by default**[^5].
- **The filter is a model.** It runs on its own the commands it judges low-risk, refuses those it finds dangerous, and only consults you when in doubt. To configure: `approvals.mode: manual`[^3].
- **It acts outside the container, even with Docker.** `terminal.backend: docker` isolates the commands and files, and `terminal.docker_network: false` cuts their network[^6]; but MCP servers and extensions stay on the machine, and its security policy adds the code execution tool to them[^5]. As soon as it reads content you do not control (web, e-mails, shared channels), run the whole of Hermes in its Docker image, as this policy asks.
- **It launches with the session**, on installations made since 1.0.0 (December 2026): refuse it at installation, or in Settings → System → Startup[^7].
- **No bug bounty**: the project does not pay researchers who report flaws to it[^5].
- **Security advisories.** No published advisory without a fix as of 12 December 2026. Three in 2026, two of them of high severity, fixed in 0.23.4 at the latest: one let any user admitted on the messaging app run commands on the machine, the other let an environment file impose variables[^8].

## 🔒 Sovereignty and privacy

- **Data**: nothing leaves with the local engine. The “Free, start now” quick start, however, sends your requests to a model hosted by Nous Research: choose the local engine or your server[^9]. Your exchanges also go through the messaging app you connect.
- **Model**: the built-in engine, or your server ([[00-lexique/ollama|Ollama]], LM Studio, [[00-lexique/vllm|vLLM]], SGLang), with at least 64,000 tokens of [[00-lexique/context-window|context]][^9].
- **Memory**: local files[^4].
- **Telemetry**: usage statistics are off, and ask for a second consent before anything is sent[^10]. The update check is on: `updates.check: false`, which does not apply to the desktop application, which has its own update system[^11].
- **Offline**: yes, with the local engine and the update check turned off.

## 🔗 See also

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] · [[00-lexique/prompt-injection|Prompt injection]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: Hermes Agent Docs, *Local models* (“It downloads and manages the inference engine (llama.cpp)”; “Nothing leaves your computer: no account, no API key, and no network access after a model is downloaded”), accessed 2026-12-13. <https://hermesagent.com/docs/user-guide/local-models>
[^3]: Hermes Agent Docs, *Security*, `approvals.mode` (`smart` by default), `cron_mode` and `unattended_mode` (`deny`), user lists (“all users are denied”) and private message pairing, accessed 2026-12-13. <https://hermesagent.com/docs/user-guide/security>
[^4]: Hermes Agent Docs, *Memory* (`MEMORY.md`, `USER.md`), accessed 2026-12-13. <https://hermesagent.com/docs/user-guide/features/memory>
[^5]: NousResearch, `SECURITY.md` (“The default runs commands directly on the host”; § 2.2: “The only security boundary against an adversarial LLM is the operating system”; “Hermes Agent does not operate a bug bounty program”), accessed 2026-12-13. <https://github.com/NousResearch/hermes-agent/blob/main/SECURITY.md>
[^6]: Hermes Agent Docs, *Configuration*, `terminal.docker_network` (“default true”), accessed 2026-12-12. <https://hermesagent.com/docs/user-guide/configuration>
[^7]: NousResearch, *Release v1.0.0* (“New installs start Hermes at login”), 2026-12-08. <https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0>
[^8]: NousResearch, advisories GHSA-8hwc-9vw4-p6q9 (high, `/goal gate add`), GHSA-p22p-9ph6-gmrh (high) and GHSA-rfch-f32v-386j (medium), accessed 2026-12-12. <https://github.com/NousResearch/hermes-agent/security/advisories>
[^9]: Hermes Agent Docs, *Quickstart* (“at least 64,000 tokens of context”), accessed 2026-12-12. <https://hermesagent.com/docs/getting-started/quickstart>
[^10]: NousResearch, `cli-config.yaml.example` (“Shared metrics are disabled by default”), accessed 2026-12-12. <https://github.com/NousResearch/hermes-agent/blob/main/cli-config.yaml.example>
[^11]: Hermes Agent Docs, *Updating* (“this setting does not control the Desktop application's updater”), accessed 2026-12-12. <https://hermesagent.com/docs/getting-started/updating>

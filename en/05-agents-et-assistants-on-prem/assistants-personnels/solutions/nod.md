---
title: "Nod"
description: "Open source personal agent from n8n Labs (Apache-2.0, preview): local data and models possible, but app connections go through a hosted service and telemetry is on by default."
sidebar:
  order: 6
last_modified: "2026-12-13"
last_verified: "2026-11-29"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!tip] In brief
> Nod is a free and open personal assistant, launched in November 2026 by the n8n team. It keeps your conversations on your machine and can use an AI installed on your side. But as soon as you link it to your applications (calendar, messaging…), exchanges go through online services, and it sends statistics to its publisher right away. It is still a trial version: to test, not to entrust to a client.

> [!warning] Verdict: ⚠️ configurable
> Pick it to try an assistant that acts, with a local model and your own MCP servers. To stay on your own premises, you have to give up its app catalog, which is a good part of its appeal.

## ✅ Strengths

- **Open**: Apache-2.0 license; only the phonemizer of the local speech synthesis is under GPL[^1].
- **Your data stays with you.** Conversations, tasks and credentials are in a PostgreSQL database, on a private virtual machine (macOS), a private WSL 2 distribution (Windows) or your server; credentials are encrypted with AES-256-GCM[^2][^3].
- **A memory you control.** Notes only come from your own messages; you see and edit them in Settings → Memory, and export them as Markdown[^4].
- **Your own connectors**: your MCP servers, an HTTP API or a command-line tool[^5].
- **Isolated actions.** Commands run as an unprivileged user in a container, the browser in another; provider keys stay in the server process[^6].

## ⚠️ Limits and risks

- **A preview** (“research preview”), which changes almost every day: audit it before any deployment[^7].
- **A demanding local model**: tool calling and at least 64,000 tokens of [[00-lexique/context-window|context]]. Nod's instructions take about 20,000 of them: a server left at 4,096 can cut them off without an error message[^8].
- **A model alone judges what can go through.** Reading and preparing drafts goes through without asking; for the rest, a “checker” model judges whether you really asked for the action, and Nod consults you if not[^9]. With a local model, it is that same model, set to the lowest level of its reasoning, and the documentation warns that small models decide less reliably[^8]. To configure: designate a stronger model as the checker.
- **It launches with the session**, once installed[^3].
- **Only two channels**, Telegram and WhatsApp. WhatsApp goes through an unofficial client, with a risk of your account being restricted, except through Meta's Cloud API, which only handles text[^10].
- **Security advisories.** No advisory published as of 12 December 2026[^7], which proves nothing for a project less than three months old.

## 🔒 Sovereignty and privacy

- **Data**: on your machine or your server, except what touches your applications. Requests and their results go through an n8n service, then through Composio, which holds the access tokens[^11] and can keep the content of the calls for up to a year[^12]. To configure: only use your own MCP servers, or another connection service (`NOD_COMPOSIO_PROXY_URL`)[^13].
- **Model**: the one you connect; locally, Ollama, LM Studio, vLLM or llama.cpp[^8].
- **Web search**: through Exa's public service[^12].
- **Memory**: a local document of at most 256 KiB[^14].
- **Telemetry**: on by default, to n8n, even for an independent installation: features used, types of tasks, answers to questionnaires. To configure: `NOD_ANALYTICS_ENABLED=false` and `NOD_FEEDBACK_ENABLED=false`[^15]. On a new workstation, the first opening can send data before the switch is reachable[^12].
- **Updates**: the desktop application checks for them at startup and then every six hours (IP address, version, system); the documentation does not say how to turn this check off[^12][^3].
- **Offline**: not documented; the installation downloads its runtime environment[^16].

## 🔗 See also

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] · [[00-lexique/autonomous-agent|Autonomous agent]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: n8n-io, *nod*, `LICENSE` (Apache License 2.0) and `NOTICE` (GPL-3.0-or-later for the phonemizer), accessed 2026-12-13. <https://github.com/n8n-io/nod/blob/main/LICENSE> · <https://github.com/n8n-io/nod/blob/main/NOTICE>
[^2]: Nod, *Security review* (PostgreSQL; “AES-256-GCM, bound to owner, record and purpose”), accessed 2026-12-13. <https://nod.n8n.io/docs/trust/security-review/>
[^3]: Nod, *Desktop app* (“A private WSL 2 distribution”; private Ubuntu virtual machine on macOS; “Nod checks for updates when it starts, every six hours while open”; “Nod tries to turn on Open at login”), accessed 2026-12-13. <https://nod.n8n.io/docs/deploy/desktop-app/>
[^4]: Nod, *Memory* (“Notes come only from your own messages”; “Select Export for a Markdown file”), accessed 2026-12-13. <https://nod.n8n.io/docs/use/memory/>
[^5]: Nod, *MCP, API and CLI*, accessed 2026-12-13. <https://nod.n8n.io/docs/connect/mcp-api-cli/>
[^6]: Nod, *Sandbox and browser* (“commands run as an unprivileged user in a workspace container”; “Provider keys and the owner access key stay in the server process”), accessed 2026-12-13. <https://nod.n8n.io/docs/how-it-works/sandbox-and-browser/>
[^7]: n8n-io, *nod*, README (“Nod is a research preview”), releases and security advisories, accessed 2026-12-12. <https://github.com/n8n-io/nod>
[^8]: Nod, *Local models* (“smaller models decide less reliably”; “some cut Nod's instructions off without an error”), accessed 2026-12-12. <https://nod.n8n.io/docs/connect/local-models/>
[^9]: Nod, *Approvals*, accessed 2026-12-12. <https://nod.n8n.io/docs/trust/approvals/>
[^10]: Nod, *Telegram and WhatsApp* (“It uses Baileys, an unofficial WhatsApp client”), accessed 2026-12-12. <https://nod.n8n.io/docs/use/channels/>
[^11]: Nod, *Connect apps*, accessed 2026-12-12. <https://nod.n8n.io/docs/connect/apps/>
[^12]: Nod, *Privacy* (“Composio can keep the content of their calls in its execution logs for up to a year”), accessed 2026-12-12. <https://nod.n8n.io/docs/trust/privacy/>
[^13]: Nod, *Configuration*, “Apps and Composio” section, accessed 2026-12-12. <https://nod.n8n.io/docs/deploy/configuration/>
[^14]: Nod, *How memory works* (“It holds up to 256 KiB”), accessed 2026-12-13. <https://nod.n8n.io/docs/how-it-works/memory/>
[^15]: Nod, *Analytics* (“including from independent source installations”), accessed 2026-12-12. <https://nod.n8n.io/docs/deploy/analytics/>
[^16]: Nod, *Install the desktop app* (“the app and its runtime are about 1.8 GB to download”), accessed 2026-12-13. <https://nod.n8n.io/docs/get-started/install-desktop/>

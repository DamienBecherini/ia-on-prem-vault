---
title: "Nod"
description: "Open source personal agent from n8n Labs (Apache-2.0, preview): local data and models possible, but app connections go through a hosted service and telemetry is on by default."
sidebar:
  order: 6
last_modified: "2026-12-12"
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
> Pick it to try an assistant that acts, with a local model and your own MCP servers. To stay on your own premises, you have to give up its app catalog, which is a good part of its appeal. A project in preview (“research preview”)[^1], which changes almost every day: audit it before any deployment.
>
> **Local model**: Ollama, LM Studio, vLLM or llama.cpp, with tool calling and at least 64,000 tokens of [[00-lexique/context-window|context]]. Its instructions take about 20,000 of them: a server left at 4,096 can cut them off without an error message[^2].

## 📤 What leaves the machine by default

- **Usage statistics to n8n**, even for an independent installation: features used, types of tasks, answers to questionnaires. To configure: `NOD_ANALYTICS_ENABLED=false` and `NOD_FEEDBACK_ENABLED=false`[^3]. On a new workstation, the first opening can send data before the switch is reachable[^4].
- **Everything that touches your applications.** Requests and their results go through an n8n service, then through Composio, which holds the access tokens[^5] and can keep the content of the calls for up to a year[^4]. To configure: only use your own MCP servers, or another connection service (`NOD_COMPOSIO_PROXY_URL`)[^6].
- **Web searches**, through Exa's public service[^4].
- **The update check** of the desktop application, at startup and then every six hours (IP address, version, system); the documentation does not say how to turn it off[^4][^7].

Fully offline operation is not documented.

## ⚠️ What it does without asking

- **Read and prepare drafts.** For the rest, a “checker” model judges whether you really asked for the action, and Nod consults you if not[^8].
- **Rely on a small model for this check.** With a local model, it is that same model, set to the lowest level of its reasoning, and the documentation warns that small models decide less reliably[^2]. To configure: designate a stronger model as the checker.
- **Launch with the session**, once installed[^7].

WhatsApp goes through an unofficial client, with a risk of your account being restricted, except through Meta's Cloud API, which only handles text[^9].

## 🛡️ Security advisories

No advisory published as of 12 December 2026[^1], which proves nothing for a project less than three months old.

## 🔗 See also

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] · [[00-lexique/autonomous-agent|Autonomous agent]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: n8n-io, *nod*, README (“Nod is a research preview”), releases and security advisories, accessed 2026-12-12. <https://github.com/n8n-io/nod>
[^2]: Nod, *Local models* (“smaller models decide less reliably”; “some cut Nod's instructions off without an error”), accessed 2026-12-12. <https://nod.n8n.io/docs/connect/local-models/>
[^3]: Nod, *Analytics* (“including from independent source installations”), accessed 2026-12-12. <https://nod.n8n.io/docs/deploy/analytics/>
[^4]: Nod, *Privacy* (“Composio can keep the content of their calls in its execution logs for up to a year”), accessed 2026-12-12. <https://nod.n8n.io/docs/trust/privacy/>
[^5]: Nod, *Connect apps*, accessed 2026-12-12. <https://nod.n8n.io/docs/connect/apps/>
[^6]: Nod, *Configuration*, “Apps and Composio” section, accessed 2026-12-12. <https://nod.n8n.io/docs/deploy/configuration/>
[^7]: Nod, *Desktop app* (“Nod checks for updates when it starts, every six hours while open”; “Nod tries to turn on Open at login”), accessed 2026-12-12. <https://nod.n8n.io/docs/deploy/desktop-app/>
[^8]: Nod, *Approvals*, accessed 2026-12-12. <https://nod.n8n.io/docs/trust/approvals/>
[^9]: Nod, *Telegram and WhatsApp* (“It uses Baileys, an unofficial WhatsApp client”), accessed 2026-12-12. <https://nod.n8n.io/docs/use/channels/>

---
title: "Nod"
description: "Open-source personal agent from n8n Labs (Apache-2.0, research preview): local data and local models possible, but app connections go through a hosted service and telemetry is on by default."
sidebar:
  order: 6
last_modified: "2026-12-07"
last_verified: "2026-11-29"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 🔍 Quick overview

Nod is a personal agent released by n8n Labs as a **research preview** on November 10, 2026, usable without an n8n account[^1]. It installs as a desktop app (macOS 14 or later, Windows 11 with WSL 2, Linux x64 as a preview Flatpak) or on a server, and you drive it from the app, Telegram or WhatsApp[^2][^3].

On paper, it ticks many on-premise boxes: Apache-2.0 code, data on your machine, local models possible. But the paths that are **on by default** leave the machine: the app catalog goes through a connection service hosted by n8n and then through Composio, and usage sharing starts switched on[^4][^5].

> [!warning] Sovereignty verdict
> **⚠️ Configurable** — a verifiable install is possible (install from source, local model, your own MCP servers, telemetry off), but it gives up the managed app catalog, and the desktop app's update checks still reach n8n.

## 💡 Why this project interests us

Nod comes from the team behind n8n, an automation tool widely self-hosted, and it is open source from day one. It is a good illustration of the trap described in the [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|sovereignty grid]]: "your data stays with you" is true for storage, not for everything that flows through integrations, web search and telemetry.

## ✅ Strengths

- **Open code**: Apache-2.0 license (copyright n8n GmbH); a single component under GPL-3.0-or-later, the phonemizer of the local speech synthesis[^6].
- **Local data**: conversations, tasks and credentials in PostgreSQL, on a private virtual machine (macOS) or a private WSL 2 distribution (Windows), or in the Docker volumes of a server you operate; credentials encrypted with AES-256-GCM, key kept outside the database[^7][^8].
- **Local models**: Ollama, LM Studio, vLLM or llama.cpp, provided the model supports tool calls and has at least 64,000 tokens of [[00-lexique/context-window|context window]]; no model hosted by n8n, your requests go to the provider you connect[^9].
- **Inspectable memory**: everything Nod remembers can be viewed, edited and erased in Settings → Memory, and exported as Markdown; notes come only from your own messages, never from web pages, emails or tool results[^10].
- **Connectors of your own**: your own MCP servers (local addresses accepted), an HTTP API or a command-line tool; community apps are added through a pull request[^11].
- **Isolation**: commands run as an unprivileged user in a container, the browser in a separate container, provider keys kept in the server process[^12].

## ⚠️ Limits and risks

- **App catalog through a hosted service**: by default, app requests and their results go through the connection service hosted by n8n and through Composio, which keeps the access tokens; a source or server install can point to another connection service[^5][^13].
- **Retention at Composio**: zero data retention is enabled on the default Composio project, but apps connected through Composio's "Managed OAuth" are not covered yet: Composio can keep the content of their calls for up to a year in its execution logs[^4].
- **Action check left to a model**: before an action, a checker model judges whether you asked for it; reads and drafts go through by default, otherwise Nod asks you. With a local model, this check uses your model at its lowest reasoning setting by default, and small models decide less reliably[^9][^14].
- **Only two channels**: Telegram (private chats) and WhatsApp, either through Baileys, an unofficial WhatsApp client ("a small risk of account restrictions"), or through Meta's Cloud API, text only; no documented way to add a channel (Matrix, for instance)[^3].
- **Research preview**: 34 releases in four weeks (v0.6.0 on November 9, 2026, v0.10.9 on December 6)[^2]; behavior and docs move fast.

## 🔒 Sovereignty and privacy

- **Data:** on your machine or your server (PostgreSQL, local volumes); you cannot yet clear only the chat history, "Remove all data" deletes everything[^4][^7].
- **Model:** the provider you connect; local models possible[^9]. Web search through Exa by default, via its public MCP service without an Exa key; Nod does not enable or verify zero data retention at Exa[^4].
- **Memory:** local, a single document of at most 256 KiB, viewable and erasable[^10].
- **Telemetry:** usage sharing **starts on** and goes to n8n's PostHog project in the EU, even on an independent install (feature use, task types, failures, survey answers; not your messages or memory). Turn it off in Settings → Privacy & data, or for everyone with `NOD_ANALYTICS_ENABLED=false`. On a fresh desktop profile, the first opening of the setup window can be sent before you reach the switch. Conversation traces start off (n8n's LangSmith in the EU, 14 days, pseudonymised)[^4][^15].
- **What still goes out:** the desktop app's update checks (IP address, version, platform), at startup then every six hours; the docs do not say how to turn them off[^4][^16].
- **100% offline mode:** not documented. Setup downloads its runtime, and with a local model, web search, websites, apps and chat channels keep using the Internet[^9][^17].
- **Verdict:** ⚠️ configurable.

See the full grid: [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Sovereignty & Privacy]].

## 🔗 Possible integration in this vault

The strictest on-premise configuration the docs allow:

1. Install from source or on your server, so you control the environment.
2. A local model (Ollama, vLLM…) that supports tool calls, large enough for the action check to stay reliable.
3. `NOD_ANALYTICS_ENABLED=false`, and no traces.
4. Only your own MCP servers, without apps from the Composio catalog, or a trusted connection service instead of n8n's.
5. A web search you control, or no web search.

Even then, keep in mind that the project is a research preview and that its defaults favor convenience.

## 📊 Project maturity

Public repository created on September 25, 2026, about 7,000 stars and some fifty contributors as of December 7, 2026, no security advisory published at that date[^2]. Released on November 10, 2026 as a "research preview"[^1]. To audit before a client deployment: terms of use of the connection service, retention at Composio for each app used, reliability of the action check with the chosen model.

## 🔗 See also

- [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Sovereignty]] — the "local-first ≠ sovereign" trap
- [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/openhuman|OpenHuman]] — another agent that goes through Composio and a managed backend by default
- [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/khoj|Khoj]] · [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/jan-ai|Jan.ai]]
- [[00-lexique/autonomous-agent|Autonomous agent]]

## 📚 Sources

[^1]: n8n, *Meet Nod* (research preview from n8n Labs, no n8n account needed), Ophir Prusak, 2026-11-10. <https://blog.n8n.io/meet-nod>
[^2]: n8n-io, *nod* — GitHub repository: README ("Nod is a research preview"), releases (v0.6.0 of 2026-11-09 to v0.10.9 of 2026-12-06; macOS 14+, Windows 11 with WSL 2, Linux x64 Flatpak preview), security advisories (none), consulted 2026-11-29; releases, stars, contributors and advisories re-read on 2026-12-07. <https://github.com/n8n-io/nod> · <https://github.com/n8n-io/nod/releases>
[^3]: Nod, *Telegram and WhatsApp*, consulted 2026-11-29. <https://nod.n8n.io/docs/use/channels/>
[^4]: Nod, *Privacy* (data, telemetry, traces, updates, Exa, Composio Managed OAuth), page dated 2026-11-27, consulted 2026-11-29. <https://nod.n8n.io/docs/trust/privacy/>
[^5]: Nod, *Connect apps* (connection service hosted by n8n, Composio, tokens), page dated 2026-11-26, consulted 2026-11-29. <https://nod.n8n.io/docs/connect/apps/>
[^6]: n8n-io, *nod* — `LICENSE` (Apache License 2.0, Copyright 2026 n8n GmbH) and `NOTICE` (Spellophone and eSpeak NG under GPL-3.0-or-later), consulted 2026-11-29. <https://github.com/n8n-io/nod/blob/main/LICENSE> · <https://github.com/n8n-io/nod/blob/main/NOTICE>
[^7]: Nod, *Security review* (what Nod stores: PostgreSQL, AES-256-GCM, local volumes), consulted 2026-11-29. <https://nod.n8n.io/docs/trust/security-review/>
[^8]: Nod, *Desktop app* (private Ubuntu virtual machine on macOS, private WSL 2 distribution on Windows) and *Vault* (AES-256-GCM encryption, key outside the database), consulted 2026-11-29. <https://nod.n8n.io/docs/deploy/desktop-app/> · <https://nod.n8n.io/docs/trust/vault/>
[^9]: Nod, *Local models* (Ollama, LM Studio, vLLM, llama.cpp; tool calls; 64,000 tokens of context; action check with the local model) and *Models* (connected providers), consulted 2026-11-29. <https://nod.n8n.io/docs/connect/local-models/> · <https://nod.n8n.io/docs/connect/models/>
[^10]: Nod, *Memory* (Settings → Memory, Markdown export, notes from your own messages only) and *How memory works* (document of at most 256 KiB), consulted 2026-11-29. <https://nod.n8n.io/docs/use/memory/> · <https://nod.n8n.io/docs/how-it-works/memory/>
[^11]: Nod, *MCP, API and CLI* and *Community apps*, consulted 2026-11-29. <https://nod.n8n.io/docs/connect/mcp-api-cli/> · <https://nod.n8n.io/docs/connect/community-apps/>
[^12]: Nod, *Sandbox and browser*, consulted 2026-11-29. <https://nod.n8n.io/docs/how-it-works/sandbox-and-browser/>
[^13]: Nod, *Configuration* — *Apps and Composio* section (`NOD_COMPOSIO_PROXY_URL`, default `https://composio.n8n.cloud`), consulted 2026-11-29. <https://nod.n8n.io/docs/deploy/configuration/>
[^14]: Nod, *Approvals* (action check by a checker model), consulted 2026-11-29. <https://nod.n8n.io/docs/trust/approvals/>
[^15]: Nod, *Analytics* (`NOD_ANALYTICS_ENABLED`, n8n's PostHog project even on an independent install), consulted 2026-11-29. <https://nod.n8n.io/docs/deploy/analytics/>
[^16]: Nod, *Desktop app* (update check at startup then every six hours), consulted 2026-11-29. <https://nod.n8n.io/docs/deploy/desktop-app/>
[^17]: Nod, *Install the desktop app* (runtime downloaded at first launch), consulted 2026-11-29. <https://nod.n8n.io/docs/get-started/install-desktop/>

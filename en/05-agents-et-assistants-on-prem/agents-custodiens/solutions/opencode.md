---
title: "OpenCode"
description: Command-line coding agent (MIT), the most followed in Q4 2026, which finds a local Ollama, LM Studio or vLLM model on its own, but allows all its actions by default.
sidebar:
  order: 1
last_modified: "2026-12-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] In brief
> OpenCode is an assistant that modifies a project's code from the terminal, free and open. It works with an AI installed on your own machine, without an account with anyone. But as shipped, it runs its commands and modifies your files without asking you anything: it must be configured before it is entrusted to anyone. This page says what to configure.

> [!warning] Verdict: ✅ sovereign once configured
> Pick it for a developer on their own workstation: it is the easiest agent to connect to a local model. Before any use on a real repository: restrict its permissions, and move to version 2.2.6 at least.
>
> **Local model**: it finds [[00-lexique/ollama|Ollama]], LM Studio and [[00-lexique/vllm|vLLM]] on their usual ports by itself, without an account; other OpenAI-compatible servers are declared by hand[^1].

## 📤 What leaves the machine by default

- **Your requests, if a hosted model takes the place of yours.** The vendor's free models are in the list from the start, and OpenCode picks “the newest available” model when the configured one is missing[^2]; some keep the data they receive to improve themselves[^3]. To configure: `model` set to the local model, and `OPENCODE_DISABLE_FREE_MODELS=1`.
- **The update check**, turned off by `"update": "disable"`[^4].
- **Usage statistics**: the documentation describes none. This is not proof: take a network capture before a sensitive deployment.

## ⚠️ What it does without asking

- **Almost everything, by default.** Modifying files, running commands, reading a web page, leaving the project folder: everything is allowed, only reading `.env` files asks for approval. To configure in `permissions`: `"ask"` for `shell`, `edit`, `webfetch` and `external_directory`[^5].
- **Without an interface, nobody to approve.** Only run `opencode run` unattended in a disposable container or virtual machine ([[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code#Ce que montre le tableau|rules common to these agents]]).
- **Access from the Internet is one command away.** `opencode pair --remote` publishes the machine's server through a third party's tunnel, `opentunnel.xyz`. It is off at the start and protected by a password, but the rule that lets a company forbid it only arrives with the next version: until then, block this domain on the network[^6].

## 🛡️ Security advisories

No published advisory without a fix as of 12 December 2026. Four advisories in 2026, one of them critical, all through the local server or its web interface. The latest dates from 12 December: a malicious web page could make the machine run commands, from 2.0.0 to 2.2.5[^7].

## 🔗 See also

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] · [[00-lexique/appel-outils|Tool calling]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: OpenCode Docs, *Providers* (Ollama: “without an account connection”; ports 11434, 1234 and 8000), accessed 2026-12-12. <https://opencode.ai/docs/providers/>
[^2]: OpenCode Docs, *Models* (“falls back to the newest available supported model”; with the setting, the free models “disappear from the catalog and defaults”), accessed 2026-12-12. <https://opencode.ai/docs/models/>
[^3]: OpenCode Docs, *Zen*, privacy section (“During its free period, collected data may be used to improve the model”), accessed 2026-12-12. <https://opencode.ai/docs/zen/>
[^4]: OpenCode Docs, *Config* (“When omitted, update defaults to "notify"”), accessed 2026-12-12. <https://opencode.ai/docs/config/>
[^5]: OpenCode Docs, *Permissions* (base policy: `{ "action": "*", "resource": "*", "effect": "allow" }`; “The default policy allows external_directory”), accessed 2026-12-12. <https://opencode.ai/docs/permissions/>
[^6]: OpenCode Docs, *Enterprise*, “Remote access” section (`experimental.server.pair`: “Next release”; “Block opentunnel.xyz and *.opentunnel.xyz”), accessed 2026-12-12. <https://opencode.ai/docs/enterprise/>
[^7]: anomalyco, advisory GHSA-6rrh-crf8-pfvx (high, 2026-12-12), GHSA-632h-h47v-g4x4, GHSA-c83v-7274-4vgp (critical) and GHSA-vxw4-wv6m-9hhh, accessed 2026-12-12. <https://github.com/anomalyco/opencode/security/advisories>

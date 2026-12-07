---
title: "OpenCode"
description: Command-line coding agent (MIT), the most followed in Q4 2026, which finds a local Ollama, LM Studio or vLLM model on its own, but allows all its actions by default.
sidebar:
  order: 1
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] In brief
> OpenCode is an assistant that modifies a project's code from the terminal, free and open. It works with an AI installed on your own machine, without an account with anyone. But as shipped, it runs its commands and modifies your files without asking you anything: it must be configured before it is entrusted to anyone. This page says what to configure.

## 🔍 Quick overview

OpenCode is a command-line coding agent, under the MIT license, published by the company Anomaly[^1][^2]. It reads a repository, modifies files, runs shell commands, and can also be used without an interface: `opencode run` sends an instruction and returns the answer in the terminal, for a script or a scheduled task[^3]. It finds a local [[00-lexique/ollama|Ollama]] server on its own, as well as LM Studio and [[00-lexique/vllm|vLLM]] on their usual ports; the documentation specifies that Ollama models appear “without an account connection”[^4].

> [!warning] Sovereignty verdict
> **✅ Sovereign once configured**: local model without an account, nothing documented that leaves for the vendor with a local model. But the default permissions allow everything, shell commands included: restrict them before any use on a real repository (see “Minimal setup” below).

## 💡 Why this project interests us

It is the most followed open coding agent in Q4 2026 (about 231,000 GitHub stars), and the only one in the selection that discovers common local servers by itself, without a configuration file[^1][^4]. For a [[00-lexique/agent-custodian|custodian agent]], `opencode run` is enough to hook up a scheduled task that works in a branch and leaves a human to merge.

## ✅ Strengths

- MIT license, very active project (v2.4.5 of 2026-12-04)[^1].
- Local models through Ollama, LM Studio and vLLM, discovered automatically; any other OpenAI-compatible server through a custom provider[^4].
- Fine-grained permissions, rule by rule: each action (read, write, shell command, reading a web page, access outside the project) can be allowed, denied or subject to confirmation, and the last rule that applies wins[^5].
- A built-in `plan` agent explores and proposes without modifying the project's files[^6].
- The background server only listens on the local machine and asks for a password that it generates on first start[^7].

## ⚠️ Limitations and risks

- **Everything is allowed by default.** The base policy starts with a rule that allows all actions on all resources; only reading `.env` files asks for confirmation, and access to folders outside the project is not asked either[^5].
- **Three security advisories in 2026**, one of them critical: a malicious web page could execute commands on the machine through a web interface flaw (fixed in 1.1.10); an unauthenticated HTTP server allowed command execution (fixed in 1.0.216); a request coming from another site could cause arbitrary npm packages to be installed (fixed in 1.18.22)[^8]. The built-in server is an attack surface: keep the tool up to date.
- **One-click remote access.** `opencode pair --remote` publishes OpenCode on the Internet through a tunnel of the third-party service OpenTunnel; the documentation specifies that no rule makes it possible to forbid it. In a company, block it at the network level[^7].
- Quality depends on the local model: a small model misses modifications or loops (see [[03-stack-logicielle/choose-your-model|Choose your model]]).

## 🔒 Sovereignty and privacy

- **Data:** sent only to the configured model provider.
- **Model:** local through Ollama, LM Studio, vLLM or any OpenAI-compatible server[^4].
- **Telemetry:** the documentation describes no collection of usage statistics; it only documents exporting logs and traces to an OpenTelemetry collector that you designate[^9]. Absence of documentation is not proof: verify with a network capture before a sensitive deployment.
- **Session sharing:** the service that hosted shared sessions was withdrawn on 2026-10-15[^10].
- **Updates:** OpenCode checks for new versions and reports them (`update` is `"notify"` by default); `"disable"` turns this check off[^11].
- **100% offline mode:** possible with an already downloaded local model and the update check turned off.
- **Verdict:** ✅ sovereign once permissions and updates are configured.

## 🛠️ Minimal setup

In `opencode.jsonc` (at the project root or in the user's configuration), ask before any shell command, any modification, any web read and any access outside the project, then turn off the update check[^5][^11]:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "update": "disable",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "edit", "resource": "*", "effect": "ask" },
    { "action": "webfetch", "resource": "*", "effect": "ask" },
    { "action": "external_directory", "resource": "*", "effect": "ask" }
  ]
}
```

For an unattended task, nobody answers the confirmation prompts: run the agent in a disposable container or virtual machine, without secrets or outbound network access beyond the model server, and leave the human review at merge time (see [[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|Workflow]]).

## 📊 Project maturity

Very active project (MIT, about 231,000 stars, several releases per week in Q4 2026), moved to version 2 in 2026: the online documentation describes version 2, and some version 1 options have been renamed[^1][^3]. Three security advisories in 2026, all fixed, two of them on the built-in server[^8].

## 🔗 See also

- [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|🧰 Coding agents: comparison]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose|Goose]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli|Codex CLI]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands|OpenHands]]
- [[00-lexique/appel-outils|Tool calling]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: anomalyco, *opencode* (GitHub repository: MIT license, about 231,000 stars, release v2.4.5 of 2026-12-04), accessed 2026-12-07. <https://github.com/anomalyco/opencode>
[^2]: OpenCode, home page (“A product of Anomaly”), accessed 2026-12-07. <https://opencode.ai/>
[^3]: OpenCode Docs, *CLI* (“Use opencode run to submit a prompt without opening the interactive interface”), accessed 2026-12-07. <https://opencode.ai/docs/cli/>
[^4]: OpenCode Docs, *Providers* (Ollama probed on `127.0.0.1:11434`, models added “without an account connection”; LM Studio and vLLM discovered on ports 1234 and 8000; custom provider for other OpenAI-compatible servers), accessed 2026-12-07. <https://opencode.ai/docs/providers/>
[^5]: OpenCode Docs, *Permissions* (base policy: `{ "action": "*", "resource": "*", "effect": "allow" }`, reading `.env` subject to confirmation; “The default policy allows external_directory”; “last matching rule wins”), accessed 2026-12-07. <https://opencode.ai/docs/permissions/>
[^6]: OpenCode Docs, *Agents* (`plan` agent: “Explores and plans without editing normal project files”), accessed 2026-12-07. <https://opencode.ai/docs/agents/>
[^7]: OpenCode Docs, *Enterprise* (“The background service listens on 127.0.0.1 and requires a password it generates on first start”; `opencode pair --remote` publishes OpenCode through an OpenTunnel address under `opentunnel.xyz`; “No policy turns remote access off”) and *Web* (“By default the server listens only on localhost”), accessed 2026-12-07. <https://opencode.ai/docs/enterprise/> · <https://opencode.ai/docs/cli/web/>
[^8]: anomalyco, security advisories GHSA-c83v-7274-4vgp (critical, 2026-01-12, web interface XSS leading to command execution, fixed in 1.1.10), GHSA-vxw4-wv6m-9hhh (high, 2026-01-12, unauthenticated HTTP server, fixed in 1.0.216) and GHSA-632h-h47v-g4x4 (high, 2026-09-24, npm package installation through a cross-site request, fixed in 1.18.22), accessed 2026-12-07. <https://github.com/anomalyco/opencode/security/advisories>
[^9]: OpenCode Docs, *Troubleshooting* (“OpenCode can send its logs and traces to an OpenTelemetry collector or an APM backend that accepts OTLP over HTTP”), accessed 2026-12-07. <https://opencode.ai/docs/troubleshooting/>
[^10]: anomalyco, commit 9e68770 “chore: retire session sharing backend (#55716)”, 2026-10-15. <https://github.com/anomalyco/opencode/commit/9e6877007419dd10b841d6ab600af69dcbba1019>
[^11]: OpenCode Docs, *Config* (“Set update to "disable" to skip them”; “When omitted, update defaults to "notify"”), accessed 2026-12-07. <https://opencode.ai/docs/config/>

---
title: "Codex CLI"
description: OpenAI's open coding agent (Apache-2.0), the only one in the selection that isolates its commands and cuts the network by default; works with Ollama or LM Studio without an account, but sends usage statistics to OpenAI by default.
sidebar:
  order: 3
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] In brief
> Codex CLI is OpenAI's coding assistant for the terminal, free and open. It also works with an AI installed on your machine, without an OpenAI account. It is the most cautious in the selection: its commands run in a closed space, without Internet access. However, it sends usage statistics to OpenAI by default and offers a web search hosted at OpenAI: two lines of configuration turn them off.

## 🔍 Quick overview

Codex CLI is a command-line coding agent published by OpenAI under the Apache-2.0 license[^1]. With the `--oss` option, it works with a model served by [[00-lexique/ollama|Ollama]] or LM Studio; any other OpenAI-compatible server ([[00-lexique/vllm|vLLM]], llama.cpp) is declared as a custom provider, without a key[^2]. The sign-in screen only appears for providers that require OpenAI authentication: the source code skips it for local providers[^3]. `codex exec` launches a task without an interface, for a script or a continuous integration pipeline[^4].

> [!warning] Sovereignty verdict
> **✅ Sovereign once configured**: local model without an account, commands isolated and network cut by default. But usage statistics go to OpenAI by default, and the web search tool queries an index maintained by OpenAI by default: turn off both (see “Minimal setup” below).

## 💡 Why this project interests us

It is the only agent in the selection whose default settings protect the machine: commands run in a sandbox provided by the operating system, without network access, and can only write in the working folder[^5]. For a [[00-lexique/agent-custodian|custodian agent]], it is the shortest path to an unattended execution that stays contained. It is also widely followed (about 137,000 GitHub stars)[^1].

## ✅ Strengths

- Apache-2.0 license, frequent releases (rust-v0.174.0 of 2026-12-04)[^1].
- **Sandbox by default**, specific to each system: Seatbelt on macOS, bubblewrap and seccomp on Linux and WSL2, native sandbox on Windows; “by default, no network access, and writing limited to the active workspace”[^5].
- Cautious permissions: in a git-tracked folder, “Auto” mode (writing in the workspace, approval requested to leave it); outside git, read-only[^5]. `codex exec` starts read-only[^4].
- A project's configuration files cannot change the model provider or the telemetry: a cloned repository cannot redirect your requests[^6].
- A single security advisory published on the repository, in 2025 (sandbox bypass through a path configuration error), none in 2026[^7].

## ⚠️ Limitations and risks

- **Usage statistics sent to OpenAI by default.** The documentation says so: “by default, Codex periodically sends a small amount of anonymous usage and health data back to OpenAI”. It does not say whether this is the case with a local provider; turn it off in all cases[^8].
- **Web search at OpenAI by default.** The web search tool is active by default in `"cached"` mode, which serves results from an index maintained by OpenAI; with full access (`--yolo`), it switches to live search[^6][^9].
- **US vendor.** The project is open and forkable, but its roadmap depends on OpenAI, whose main product remains the online service.
- **GitHub integration designed for the cloud.** The official GitHub action relies on an OpenAI API key; for a local model, you have to run `codex exec` yourself on an internal runner[^10].
- Quality depends on the local model (see [[03-stack-logicielle/choose-your-model|Choose your model]]).

## 🔒 Sovereignty and privacy

- **Data:** sent to the configured model provider; usage statistics to OpenAI unless configured otherwise[^8].
- **Model:** local through `--oss` (Ollama, LM Studio) or a custom provider[^2].
- **Telemetry:** usage statistics active by default (`[analytics] enabled = false` turns them off); OpenTelemetry export disabled by default; feedback sent through `/feedback` only on request (`[feedback] enabled = false` removes it)[^8][^6].
- **100% offline mode:** to be obtained through configuration (statistics, web search, update check); not measured in this guide with a network capture.
- **Verdict:** ✅ sovereign once configured, with the best default isolation in the selection.

## 🛠️ Minimal setup

In `~/.codex/config.toml` (simple keys before sections)[^2][^6][^8]:

```toml
oss_provider = "ollama"              # or "lmstudio"
web_search = "disabled"
check_for_update_on_startup = false

[analytics]
enabled = false

[feedback]
enabled = false
```

Then `codex --oss` interactively, or `codex exec --oss --sandbox workspace-write "<task>"` for a scheduled task, in a dedicated branch and with the human review at merge time (see [[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|Workflow]]). Never use `--dangerously-bypass-approvals-and-sandbox` outside a dedicated virtual machine[^4].

## 📊 Project maturity

Very active project (Apache-2.0, about 137,000 stars, several releases per week), rewritten in Rust; the documentation is split between developers.openai.com and learn.chatgpt.com, and some options change quickly (`--full-auto` was removed in favor of `--sandbox workspace-write`)[^1][^4].

## 🔗 See also

- [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|🧰 Coding agents: comparison]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode|OpenCode]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose|Goose]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands|OpenHands]]
- [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: openai, *codex* (GitHub repository: Apache-2.0 license, about 137,000 stars, release rust-v0.174.0 of 2026-12-04), accessed 2026-12-07. <https://github.com/openai/codex>
[^2]: OpenAI, *Codex: Advanced configuration*, “OSS mode (local providers)” section (“Codex can run against a local "open source" provider such as Ollama or LM Studio when you pass `--oss`”; `oss_provider`; custom providers through `model_providers`), accessed 2026-12-07. <https://developers.openai.com/codex/config-advanced>
[^3]: openai/codex, `codex-rs/tui/src/lib.rs`, `should_show_login_screen` function (“For OSS/other providers, skip login entirely”), `main` branch accessed 2026-12-07. <https://github.com/openai/codex/blob/main/codex-rs/tui/src/lib.rs>
[^4]: OpenAI, *Codex: Non-interactive mode* (“By default, `codex exec` runs in a read-only sandbox”; “`--full-auto` is no longer supported”) and *CLI reference* (`--dangerously-bypass-approvals-and-sandbox` to be avoided outside a dedicated virtual machine), accessed 2026-12-07. <https://developers.openai.com/codex/noninteractive> · <https://developers.openai.com/codex/cli/reference>
[^5]: OpenAI, *Agent approvals & security* (“By default, the agent runs with network access turned off”; “Defaults include no network access and write permissions limited to the active workspace”; git-tracked folders: `Auto`, others: `read-only`; Seatbelt on macOS, `bwrap` and `seccomp` on Linux), accessed 2026-12-07. <https://learn.chatgpt.com/docs/agent-approvals-security>
[^6]: OpenAI, *Codex: Configuration reference* (`web_search`: “default: "cached"; cached uses an OpenAI-maintained index”; `feedback.enabled`; `check_for_update_on_startup`; keys ignored in a project `.codex/config.toml`, including `model_provider` and `otel`), accessed 2026-12-07. <https://developers.openai.com/codex/config-reference>
[^7]: openai/codex, security advisory GHSA-w5fx-fh39-j5rw (CVE-2025-59532, high, 2025-09-19, “Sandbox bypass due to bug in path configuration logic”), the only advisory published on the repository as of 2026-12-07. <https://github.com/openai/codex/security/advisories>
[^8]: OpenAI, *Codex: Advanced configuration*, “Metrics” section (“By default, Codex periodically sends a small amount of anonymous usage and health data back to OpenAI”; `[analytics] enabled = false`) and “Feedback controls” section, accessed 2026-12-07. <https://developers.openai.com/codex/config-advanced>
[^9]: OpenAI, *Codex: Config basics* (“Codex enables web search by default for local chats and serves results from a web search cache”), accessed 2026-12-07. <https://developers.openai.com/codex/config-basic>
[^10]: OpenAI, *Codex GitHub Action* (`openai/codex-action@v1`; prerequisite: OpenAI key registered as a GitHub secret), accessed 2026-12-07. <https://learn.chatgpt.com/docs/github-action>

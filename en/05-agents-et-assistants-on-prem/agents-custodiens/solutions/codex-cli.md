---
title: "Codex CLI"
description: OpenAI's open coding agent (Apache-2.0), the only one in the selection that isolates its commands and cuts the network by default; works with Ollama or LM Studio without an account, but sends usage statistics to OpenAI by default.
sidebar:
  order: 3
last_modified: "2026-12-13"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] In brief
> Codex CLI is OpenAI's coding assistant for the terminal, free and open. It also works with an AI installed on your machine, without an OpenAI account. It is the most cautious one in the selection: its commands run in a closed space, without Internet access. On the other hand, it sends usage statistics to OpenAI by default and offers a web search hosted at OpenAI: two lines of configuration turn them off.

> [!warning] Verdict: ✅ sovereign once configured
> Pick it for a task that runs unattended: it is the only agent in the selection whose default settings protect the machine. Before use: turn off the sends to OpenAI.

## ✅ Strengths

- **Open**: Apache-2.0 license[^1].
- **A sandbox by default**, provided by the system: Seatbelt on macOS, bubblewrap and seccomp on Linux and WSL2, a Windows-specific sandbox. By default, no network, and writing limited to the working folder[^2].
- **Cautious permissions.** In a folder tracked by git, it writes in the working folder and asks before leaving it; elsewhere, it only reads[^2]. `codex exec`, without an interface, starts read-only[^3].
- **A cloned repository cannot redirect your requests**: Codex ignores the model provider and the telemetry written in a project's configuration[^4].

## ⚠️ Limits and risks

- **It writes and runs commands without asking** in the working folder, if it is tracked by git. It asks before leaving the folder or accessing the network[^2].
- **Without an interface, it only reads.** To let it modify, `codex exec --sandbox workspace-write`, in a dedicated branch and with a human review at merge time[^3].
- **One option removes all protections.** `--dangerously-bypass-approvals-and-sandbox` (`--yolo`): never outside a dedicated virtual machine[^5]. It also switches web search to live[^4].
- **The GitHub integration is designed for the cloud.** The official GitHub action requires an OpenAI key: with a local model, run `codex exec` on your own runner[^6].
- **An American vendor.** The project is open and can be taken over by others, but its roadmap depends on OpenAI, whose main product remains the online service.
- **Quality depends on the local model** (see [[03-stack-logicielle/choose-your-model|Choosing your model]]).
- **Security advisories.** No advisory published in 2026 (as of 12 December). The only one in the repository, a sandbox bypass, dates from September 2025 and has been fixed since 0.39.0[^7].

## 🔒 Sovereignty and privacy

- **Data**: sent to the model provider you chose, plus usage statistics to OpenAI. The documentation does not say whether they are also sent with a local model: turn them off in all cases, `[analytics] enabled = false`[^8].
- **Model**: `codex --oss` with [[00-lexique/ollama|Ollama]] or LM Studio[^8], with no login screen[^9]; another OpenAI-compatible server ([[00-lexique/vllm|vLLM]], llama.cpp) is declared as a custom provider[^8].
- **Web search**: on by default, and served by an index that OpenAI maintains. To configure: `web_search = "disabled"`[^10][^4].
- **Telemetry**: OpenTelemetry export is off by default[^8]. Feedback sent through `/feedback` only goes out on request; `[feedback] enabled = false` removes the command[^4].
- **Updates**: checked at startup, except with `check_for_update_on_startup = false`[^4].
- **Offline**: to be obtained through these settings. The guide has not verified these cut-offs with a network capture.

## 🔗 See also

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: openai, *codex*, Apache-2.0 license, accessed 2026-12-13. <https://github.com/openai/codex>
[^2]: OpenAI, *Agent approvals & security* (“Defaults include no network access and write permissions limited to the active workspace”; “Linux uses bwrap plus seccomp by default”; Seatbelt on macOS; Windows sandbox; “In Windows Subsystem for Linux 2 (WSL2), Codex uses the Linux sandbox implementation”; folders tracked by git: `Auto`, others: `read-only`), accessed 2026-12-13. <https://learn.chatgpt.com/docs/agent-approvals-security>
[^3]: OpenAI, *Codex: Non-interactive mode* (“By default, `codex exec` runs in a read-only sandbox”), accessed 2026-12-12. <https://developers.openai.com/codex/noninteractive>
[^4]: OpenAI, *Codex: Configuration reference* (`web_search`: “cached uses an OpenAI-maintained index”; “if you use --yolo […] it defaults to "live"”; `feedback.enabled`; `check_for_update_on_startup`; keys ignored in a project `.codex/config.toml`), accessed 2026-12-12. <https://developers.openai.com/codex/config-reference>
[^5]: OpenAI, *Codex: CLI reference*, `--dangerously-bypass-approvals-and-sandbox`, accessed 2026-12-07. <https://developers.openai.com/codex/cli/reference>
[^6]: OpenAI, *Codex GitHub Action*, prerequisites, accessed 2026-12-07. <https://learn.chatgpt.com/docs/github-action>
[^7]: openai/codex, advisory GHSA-w5fx-fh39-j5rw (high, 2025-09-19), accessed 2026-12-12. <https://github.com/openai/codex/security/advisories>
[^8]: OpenAI, *Codex: Advanced configuration*, “OSS mode (local providers)”, “Metrics” (“By default, Codex periodically sends a small amount of anonymous usage and health data back to OpenAI”) and OpenTelemetry (“Disabled by default; opt in via [otel]”) sections, accessed 2026-12-13. <https://developers.openai.com/codex/config-advanced>
[^9]: openai/codex, `codex-rs/tui/src/lib.rs`, function `should_show_login_screen` (“For OSS/other providers, skip login entirely”), accessed 2026-12-12. <https://github.com/openai/codex/blob/main/codex-rs/tui/src/lib.rs>
[^10]: OpenAI, *Codex: Config basics* (“Codex enables web search by default for local chats and serves results from a web search cache”), accessed 2026-12-13. <https://developers.openai.com/codex/config-basic>

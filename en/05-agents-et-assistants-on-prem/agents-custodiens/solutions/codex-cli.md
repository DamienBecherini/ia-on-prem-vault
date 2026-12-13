---
title: "Codex CLI"
description: OpenAI's open coding agent (Apache-2.0), the only one in the selection that isolates its commands and cuts the network by default; works with Ollama or LM Studio without an account, but sends usage statistics to OpenAI by default.
sidebar:
  order: 3
last_modified: "2026-12-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] In brief
> Codex CLI is OpenAI's coding assistant for the terminal, free and open. It also works with an AI installed on your machine, without an OpenAI account. It is the most cautious one in the selection: its commands run in a closed space, without Internet access. On the other hand, it sends usage statistics to OpenAI by default and offers a web search hosted at OpenAI: two lines of configuration turn them off.

> [!warning] Verdict: ✅ sovereign once configured
> Pick it for a task that runs unattended: it is the only agent in the selection whose default settings protect the machine. Its commands run in an operating system sandbox, without network, and only write in the working folder[^1]. Before use: turn off the sends to OpenAI.
>
> **Local model**: `codex --oss` with [[00-lexique/ollama|Ollama]] or LM Studio[^2], with no login screen[^3]; another OpenAI-compatible server ([[00-lexique/vllm|vLLM]], llama.cpp) is declared as a custom provider[^2]. The official GitHub action, however, requires an OpenAI key: with a local model, run `codex exec` on your own runner[^4].

## 📤 What leaves the machine by default

- **Usage statistics to OpenAI.** The documentation does not say whether they are also sent with a local model: turn them off in all cases, `[analytics] enabled = false`[^2].
- **Web searches**, served by an index that OpenAI maintains: `web_search = "disabled"`[^5].
- **The update check**: `check_for_update_on_startup = false`[^5]. Feedback sent through `/feedback` only goes out on request; `[feedback] enabled = false` removes the command[^5].

The guide has not verified these cut-offs with a network capture.

## ⚠️ What it does without asking

- **Write and run commands in the working folder**, if it is tracked by git; elsewhere, it only reads. It asks before leaving the folder or accessing the network[^1].
- **Without an interface, it only reads.** To let it modify, `codex exec --sandbox workspace-write`, in a dedicated branch and with a human review at merge time[^6].
- **One option removes all protections.** `--dangerously-bypass-approvals-and-sandbox` (`--yolo`): never outside a dedicated virtual machine[^7]. It also switches web search to live[^5].

A cloned repository cannot redirect your requests: Codex ignores the model provider and the telemetry written in a project's configuration[^5].

## 🛡️ Security advisories

No advisory published in 2026 (as of 12 December). The only one in the repository, a sandbox bypass, dates from September 2025 and has been fixed since 0.39.0[^8].

## 🔗 See also

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: OpenAI, *Agent approvals & security* (“Defaults include no network access and write permissions limited to the active workspace”; folders tracked by git: `Auto`, others: `read-only`), accessed 2026-12-12. <https://learn.chatgpt.com/docs/agent-approvals-security>
[^2]: OpenAI, *Codex: Advanced configuration*, “OSS mode (local providers)” and “Metrics” sections (“By default, Codex periodically sends a small amount of anonymous usage and health data back to OpenAI”), accessed 2026-12-12. <https://developers.openai.com/codex/config-advanced>
[^3]: openai/codex, `codex-rs/tui/src/lib.rs`, function `should_show_login_screen` (“For OSS/other providers, skip login entirely”), accessed 2026-12-12. <https://github.com/openai/codex/blob/main/codex-rs/tui/src/lib.rs>
[^4]: OpenAI, *Codex GitHub Action*, prerequisites, accessed 2026-12-07. <https://learn.chatgpt.com/docs/github-action>
[^5]: OpenAI, *Codex: Configuration reference* (`web_search`: “cached uses an OpenAI-maintained index”; “if you use --yolo […] it defaults to "live"”; `feedback.enabled`; keys ignored in a project `.codex/config.toml`), accessed 2026-12-12. <https://developers.openai.com/codex/config-reference>
[^6]: OpenAI, *Codex: Non-interactive mode* (“By default, `codex exec` runs in a read-only sandbox”), accessed 2026-12-12. <https://developers.openai.com/codex/noninteractive>
[^7]: OpenAI, *Codex: CLI reference*, `--dangerously-bypass-approvals-and-sandbox`, accessed 2026-12-07. <https://developers.openai.com/codex/cli/reference>
[^8]: openai/codex, advisory GHSA-w5fx-fh39-j5rw (high, 2025-09-19), accessed 2026-12-12. <https://github.com/openai/codex/security/advisories>

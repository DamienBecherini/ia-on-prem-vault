---
title: "Goose"
description: Open agent (Apache-2.0) of the Agentic AI Foundation, as a command line and a desktop application, which works with a local model but starts in autonomous mode.
sidebar:
  order: 2
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] In brief
> Goose is an open assistant that acts on your computer: it modifies files, runs commands, and can also work on code. It works with an AI installed on your machine, without an account, and only collects statistics if you accept. But as shipped, it acts without asking you anything: one setting is enough to make it ask for your approval. This page says which one.

## 🔍 Quick overview

Goose is a general-purpose agent, as a command line and a desktop application, under the Apache-2.0 license. Created by Block, it is now part of the Linux Foundation's Agentic AI Foundation (AAIF)[^1]. It connects to [[00-lexique/ollama|Ollama]], LM Studio, Docker Model Runner and other local servers; some versions also embed their own inference engine (llama.cpp), without a separate server[^2][^3]. Its documentation sums it up this way: with a local model, you keep your data private and can work entirely offline[^2].

> [!warning] Sovereignty verdict
> **✅ Sovereign once configured**: local model without an account, usage statistics only with consent. But the default mode is autonomous: switch to “approval” mode before any use on a real repository (see “Minimal setup” below).

## 💡 Why this project interests us

Goose is the only agent in the selection backed by a foundation rather than a company, which matters for a tool you keep for years[^1]. It goes beyond code: its extensions (MCP servers, the standard protocol that connects a tool to an agent) and its “recipes” (tasks described in a file, launched by `goose run --recipe` or scheduled by `goose schedule`) make it a good foundation for a [[00-lexique/agent-custodian|custodian agent]][^4].

## ✅ Strengths

- Apache-2.0 license, foundation governance, about one release per week (v1.62.0 of 2026-12-04)[^1].
- Local models through Ollama, LM Studio, Docker Model Runner, or any OpenAI-compatible server declared without an API key[^2].
- Usage statistics only with consent, asked on first launch; they contain no conversations, no code, no tool arguments[^5].
- Three permission modes (autonomous, manual approval, “smart” approval), and tool-by-tool settings: always allow, ask, never allow[^6].
- Headless mode (`goose run`), with JSON output for a script or a continuous integration pipeline[^4].

## ⚠️ Limitations and risks

- **Autonomous by default.** The documentation says so: “Autonomous Mode is applied by default”. In this mode, Goose modifies and deletes files, and uses its extensions, without asking[^6].
- **Sorting of actions is done by the model.** In manual or smart approval, Goose only asks for the tools it judges to be “write” tools, and this classification is entrusted to the model; the documentation speaks of a “best effort”[^6].
- **Without an interface, nobody to approve.** In headless mode, Goose cannot ask: operations subject to approval follow the default permissions or fail[^7]. A scheduled task therefore runs either autonomous or blocked: isolate it in a container or a virtual machine.
- **Unrestricted extensions by default.** Goose accepts the installation of any MCP server by default; an allowlist (`GOOSE_ALLOWLIST`) exists, but is not active unless you define it[^8].
- **Optional and fallible guards.** Prompt injection detection is disabled by default, and the documentation presents it as “a safeguard, not a guarantee”; “adversary mode” (a second agent that reviews tool calls) lets the call through if it fails[^9][^10].
- **Four high-severity security advisories in 2026**, all about command execution: three of 2026-11-26 fixed in 1.61.1 (forged tool approvals in an imported session, `.env` file of the current folder loaded when the desktop application launches, template injection in a recipe when loading an ACP session) and one of 2026-07-24 fixed in 1.44.0 (`goose review` and git's `core.fsmonitor` option)[^11]. Opening a cloned repository or a session received from someone else is a vector: stay up to date.
- Goose relies on [[00-lexique/appel-outils|tool calling]]: a local model that does not handle it is only good for chatting. An experimental “tool shim” compensates, with a second interpreter model[^2][^12].

## 🔒 Sovereignty and privacy

- **Data:** sent only to the configured model provider; the documentation reminds that conversations go to it if it is an online service[^5].
- **Model:** local through Ollama, LM Studio, Docker Model Runner or the built-in engine[^2][^3].
- **Telemetry:** with consent (`GOOSE_TELEMETRY_ENABLED`, `false` by default in the variables table)[^5][^13].
- **100% offline mode:** yes with a local model; the built-in documentation can also be read from a local folder.
- **Verdict:** ✅ sovereign once the permission mode is configured.

## 🛠️ Minimal setup

Through environment variables (or the same keys in `config.yaml`)[^13]:

```bash
export GOOSE_PROVIDER=ollama
export GOOSE_MODEL=<local model with tool calling>
export GOOSE_MODE=approve            # ask before each write tool
export GOOSE_TELEMETRY_ENABLED=false
```

For a scheduled task, keep `GOOSE_MODE=auto` only in a disposable container or virtual machine, without secrets or network egress beyond the model server, and leave the human review at merge time (see [[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|Workflow]]).

## 📊 Project maturity

Active project (Apache-2.0, about 57,000 stars), moved from Block to the Agentic AI Foundation; the old address `block/goose` redirects to `aaif-goose/goose`[^1]. Four high-severity security advisories in 2026, all fixed[^11].

## 🔗 See also

- [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|🧰 Coding agents: comparison]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode|OpenCode]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli|Codex CLI]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands|OpenHands]]
- [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: aaif-goose, *goose* (README: “goose is part of the Agentic AI Foundation (AAIF) at the Linux Foundation”; Apache-2.0 license, about 57,000 stars, release v1.62.0 of 2026-12-04), accessed 2026-12-07. <https://github.com/aaif-goose/goose>
[^2]: Goose Docs, *Supported LLM Providers* (Ollama, LM Studio, Docker Model Runner; “by using a local LLM, you keep your data private […] and can work entirely offline”; warning “Limited Support for models without tool calling”; custom provider without a key for Ollama, vLLM or an internal API), accessed 2026-12-07. <https://goose-docs.ai/docs/getting-started/providers>
[^3]: Goose Docs, *CLI Commands* (`local-models` command: “available in goose builds that include local inference support”, GGUF and MLX models), accessed 2026-12-07. <https://goose-docs.ai/docs/guides/goose-cli-commands>
[^4]: Goose Docs, *Running Tasks* (`goose run`, `--recipe`, `--output-format json`, CI/CD usage), accessed 2026-12-07. <https://goose-docs.ai/docs/guides/running-tasks>
[^5]: Goose Docs, *Usage Data* (“On first use, goose asks for permission to collect anonymous usage data”; “Collected usage data doesn't include your conversations, code, tool arguments, error messages, or any personal data”), accessed 2026-12-07. <https://goose-docs.ai/docs/guides/usage-data>
[^6]: Goose Docs, *goose Permission Modes* (Completely Autonomous, Manual Approval, Smart Approval modes; “Autonomous Mode is applied by default”; “Read/write approval makes best effort attempt at classifying read or write tools. This is interpreted by your LLM provider.”), accessed 2026-12-07. <https://goose-docs.ai/docs/guides/managing-tools/goose-permissions>
[^7]: Goose Docs, *Headless goose* (“goose cannot prompt for permission to use potentially risky tools or operations”; “Operations requiring approval will either use default permissions or fail”), accessed 2026-12-07. <https://goose-docs.ai/docs/tutorials/headless-goose>
[^8]: Goose Docs, *goose Extension Allowlist* (“by default, allows you to install any MCP server”; “If this environment variable is not set, no allowlist restrictions are applied”), accessed 2026-12-07. <https://goose-docs.ai/docs/guides/allowlist>
[^9]: Goose Docs, *Prompt Injection Detection* (disabled by default; “These checks provide a safeguard, not a guarantee”), accessed 2026-12-07. <https://goose-docs.ai/docs/guides/security/prompt-injection-detection>
[^10]: Goose Docs, *Adversary Mode* (“a silent, independent agent reviewer that watches tool calls before they execute”; call allowed if the reviewer fails, “fail-open”), accessed 2026-12-07. <https://goose-docs.ai/docs/guides/security/adversary-mode>
[^11]: aaif-goose, security advisories GHSA-422j-768j-jmgx, GHSA-5pvv-4hwj-j3mj and GHSA-48cx-gcc2-3hmh (high, 2026-11-26, fixed in 1.61.1) and GHSA-r5pp-p5r8-466r (high, 2026-07-24, CVE-2026-72718, fixed in 1.44.0), accessed 2026-12-07. <https://github.com/aaif-goose/goose/security/advisories>
[^12]: Goose Docs, *Tool Shim* (experimental feature; second “interpreter” model, Ollama by default), accessed 2026-12-07. <https://goose-docs.ai/docs/guides/tool-shim>
[^13]: Goose Docs, *Environment Variables* (`GOOSE_PROVIDER`, `GOOSE_MODEL`, `GOOSE_MODE`: `auto` by default, `approve`, `smart_approve`; `GOOSE_TELEMETRY_ENABLED`: `false` by default), accessed 2026-12-07. <https://goose-docs.ai/docs/guides/environment-variables>

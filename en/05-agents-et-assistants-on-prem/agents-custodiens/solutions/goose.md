---
title: "Goose"
description: Open agent (Apache-2.0) from the Agentic AI Foundation, as a command line and a desktop application, which works with a local model but starts in autonomous mode.
sidebar:
  order: 2
last_modified: "2026-12-13"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] In brief
> Goose is an open assistant that acts on your computer: it modifies files, runs commands, and can also work on code. It works with an AI installed on your machine, without an account, and only collects statistics if you accept. But as shipped, it acts without asking you anything: one setting is enough to make it ask for your approval. This page says which.

> [!warning] Verdict: ✅ sovereign once configured
> Pick it when the agent must go beyond code, with a project backed by a foundation rather than a company. Before any use on a real repository: switch to “approval” mode, and to version 1.61.1 at least.

## ✅ Strengths

- **A foundation rather than a company.** Under the Apache-2.0 license, Goose is part of the Linux Foundation's Agentic AI Foundation, which counts for a tool you keep for years[^1].
- **More than a coding agent.** Its extensions (MCP servers, the standard protocol that connects a tool to an agent) and its “recipes”, tasks described in a file, run on demand or scheduled, make it a good base for a [[00-lexique/agent-custodian|custodian agent]][^2][^3].
- **Fine-grained permissions.** Three modes (autonomous, manual approval, “smart” approval), and a rule per tool: always allow, ask, never allow[^4][^5].
- **Scriptable.** `goose run` works without an interface, with JSON output for a script or a continuous integration pipeline[^2].

## ⚠️ Limits and risks

- **Autonomous by default.** The documentation says so: “Autonomous Mode is applied by default”. Goose modifies and deletes files, and uses its extensions, without asking[^4]. To configure: `GOOSE_MODE=approve`[^6].
- **In “approval” mode, the model does the sorting.** Goose only asks for the tools that the model classifies as “write”; the documentation speaks of a “best effort”[^4]. For a sensitive tool, set the rule by hand: always ask, or never allow[^5].
- **Without an interface, nobody to approve.** With `goose run` or a scheduled task, what requires approval follows the default permissions or fails[^7]. Such a task therefore runs in autonomous mode: only launch it in a disposable container or virtual machine, without secrets, and keep human review at merge time ([[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|Workflow]]).
- **The extension allowlist protects almost nothing.** `GOOSE_ALLOWLIST` only filters the install links opened in the desktop application: not the command line, not recipes, not scheduled tasks[^8].
- **The guards are not enough.** [[00-lexique/prompt-injection|Prompt injection]] detection has to be turned on yourself, and is presented as “a safeguard, not a guarantee”[^9]; “adversary mode”, a second agent that reviews tool calls, lets the call through if it fails[^10].
- **You need a model that handles [[00-lexique/appel-outils|tool calling]]**, otherwise Goose is only good for chatting[^11]. An experimental “tool shim” compensates, with a second model that interprets the responses[^12].
- **Security advisories.** No published advisory without a fix as of 12 December 2026. Four high-severity advisories in 2026, all about command execution and fixed in 1.61.1 at the latest: forged tool approvals in an imported session, the current folder's `.env` file loaded when the desktop application starts, injection in a recipe, and `goose review` hijacked through a git option. Below that version, opening a cloned repository or a session received from someone else can run commands on the machine[^13].

## 🔒 Sovereignty and privacy

- **Data**: with a local model, conversations stay on the machine; with an online service, they go to that provider[^11].
- **Model**: local through [[00-lexique/ollama|Ollama]], LM Studio, Docker Model Runner or any OpenAI-compatible server, without a key[^11]; some versions embed their own engine, for GGUF and MLX models[^3].
- **Telemetry**: only with your consent, asked for at first launch, and without conversations, code or tool arguments[^14]. The setting: `GOOSE_TELEMETRY_ENABLED`, `false` by default[^6].
- **Offline**: yes, with a local model[^11].

## 🔗 See also

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: aaif-goose, *goose*, README (“part of the Agentic AI Foundation (AAIF) at the Linux Foundation”) and Apache-2.0 license, accessed 2026-12-13. <https://github.com/aaif-goose/goose>
[^2]: Goose Docs, *Running Tasks* (`--recipe`; “For automation, scripting, and CI/CD integration, you can get structured output from goose run using the --output-format flag”), accessed 2026-12-13. <https://goose-docs.ai/docs/guides/running-tasks>
[^3]: Goose Docs, *CLI Commands*, `schedule` and `local-models` (“Search Hugging Face for compatible GGUF and MLX models”), accessed 2026-12-13. <https://goose-docs.ai/docs/guides/goose-cli-commands>
[^4]: Goose Docs, *goose Permission Modes* (“Autonomous Mode is applied by default”; “best effort attempt at classifying read or write tools. This is interpreted by your LLM provider”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/managing-tools/goose-permissions>
[^5]: Goose Docs, *Managing Tool Permissions* (“Ask Before”, “Never Allow”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/managing-tools/tool-permissions>
[^6]: Goose Docs, *Environment Variables* (`GOOSE_MODE`: `auto` by default; `GOOSE_TELEMETRY_ENABLED`: `false` by default), accessed 2026-12-13. <https://goose-docs.ai/docs/guides/environment-variables>
[^7]: Goose Docs, *Headless goose* (“Operations requiring approval will either use default permissions or fail”), accessed 2026-12-12. <https://goose-docs.ai/docs/tutorials/headless-goose>
[^8]: Goose Docs, *Desktop Extension Link Allowlist* (“It does not apply to the CLI, recipes, schedules, extensions in `config.yaml`”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/allowlist>
[^9]: Goose Docs, *Prompt Injection Detection* (“These checks provide a safeguard, not a guarantee”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/security/prompt-injection-detection>
[^10]: Goose Docs, *Adversary Mode* (“If the reviewer fails for any reason, the tool call is allowed through”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/security/adversary-mode>
[^11]: Goose Docs, *Supported LLM Providers* (“you keep your data private […] and can work entirely offline”; “models without it can only do chat completion”), accessed 2026-12-12. <https://goose-docs.ai/docs/getting-started/providers>
[^12]: Goose Docs, *Tool Shim* (“The tool shim is an experimental feature”; “It requires a separate interpreter model”), accessed 2026-12-13. <https://goose-docs.ai/docs/guides/tool-shim>
[^13]: aaif-goose, advisories GHSA-422j-768j-jmgx, GHSA-5pvv-4hwj-j3mj and GHSA-48cx-gcc2-3hmh (high, 2026-11-26, fixed in 1.61.1) and GHSA-r5pp-p5r8-466r (high, 2026-07-24, fixed in 1.44.0), accessed 2026-12-12. <https://github.com/aaif-goose/goose/security/advisories>
[^14]: Goose Docs, *Usage Data* (“On first use, goose asks for permission to collect anonymous usage data”; “Collected usage data doesn't include your conversations, code, tool arguments”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/usage-data>

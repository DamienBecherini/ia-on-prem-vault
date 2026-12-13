---
title: "Goose"
description: Open agent (Apache-2.0) from the Agentic AI Foundation, as a command line and a desktop application, which works with a local model but starts in autonomous mode.
sidebar:
  order: 2
last_modified: "2026-12-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] In brief
> Goose is an open assistant that acts on your computer: it modifies files, runs commands, and can also work on code. It works with an AI installed on your machine, without an account, and only collects statistics if you accept. But as shipped, it acts without asking you anything: one setting is enough to make it ask for your approval. This page says which.

> [!warning] Verdict: ✅ sovereign once configured
> Pick it when the agent must go beyond code, through its extensions (MCP servers, the standard protocol that connects a tool to an agent) and its “recipes”, tasks described in a file[^1]. It is also the only agent in the selection backed by a foundation rather than a company[^2]. Before any use on a real repository: switch to “approval” mode, and to version 1.61.1 at least.
>
> **Local model**: through [[00-lexique/ollama|Ollama]], LM Studio, Docker Model Runner or any OpenAI-compatible server, without a key[^3]; some versions embed their own engine[^4]. The model must handle [[00-lexique/appel-outils|tool calling]], otherwise Goose is only good for chatting[^3].

## 📤 What leaves the machine by default

With a local model, conversations stay on the machine and Goose can work entirely offline[^3]; with an online service, they go to that provider. Usage statistics are only sent with your consent, asked for at first launch, and contain neither conversations, nor code, nor tool arguments[^5].

## ⚠️ What it does without asking

- **Everything, by default.** The starting mode is autonomous: Goose modifies and deletes files, and uses its extensions, without asking[^6]. To configure: `GOOSE_MODE=approve`[^7].
- **In “approval” mode, the model does the sorting.** Goose only asks for the tools that the model classifies as “write”; the documentation speaks of a “best effort”[^6]. For a sensitive tool, set the rule by hand: always ask, or never allow[^8].
- **Without an interface, nobody to approve.** With `goose run` or a scheduled task, what requires approval follows the default permissions or fails[^1]. Such a task therefore runs in autonomous mode: only launch it in a disposable container or virtual machine ([[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code#Ce que montre le tableau|rules common to these agents]]).
- **The extension allowlist protects almost nothing.** `GOOSE_ALLOWLIST` only filters the install links opened in the desktop application: not the command line, not recipes, not scheduled tasks[^9].
- **The guards are not enough.** [[00-lexique/prompt-injection|Prompt injection]] detection has to be turned on yourself, and is presented as “a safeguard, not a guarantee”[^10]; “adversary mode”, a second agent that reviews tool calls, lets the call through if it fails[^11].

## 🛡️ Security advisories

No published advisory without a fix as of 12 December 2026. Four high-severity security advisories in 2026, all about command execution and fixed in 1.61.1 at the latest: below that, opening a cloned repository or a session received from someone else can run commands on the machine[^12].

## 🔗 See also

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: Goose Docs, *Headless goose* (`goose run --recipe`; “Operations requiring approval will either use default permissions or fail”), accessed 2026-12-12. <https://goose-docs.ai/docs/tutorials/headless-goose>
[^2]: aaif-goose, *goose*, README (“part of the Agentic AI Foundation (AAIF) at the Linux Foundation”), accessed 2026-12-12. <https://github.com/aaif-goose/goose>
[^3]: Goose Docs, *Supported LLM Providers* (“you keep your data private […] and can work entirely offline”; “models without it can only do chat completion”), accessed 2026-12-12. <https://goose-docs.ai/docs/getting-started/providers>
[^4]: Goose Docs, *CLI Commands*, `local-models` (“available in goose builds that include local inference support”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/goose-cli-commands>
[^5]: Goose Docs, *Usage Data* (“On first use, goose asks for permission to collect anonymous usage data”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/usage-data>
[^6]: Goose Docs, *goose Permission Modes* (“Autonomous Mode is applied by default”; “best effort attempt at classifying read or write tools. This is interpreted by your LLM provider”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/managing-tools/goose-permissions>
[^7]: Goose Docs, *Environment Variables* (`GOOSE_MODE`: `auto` by default), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/environment-variables>
[^8]: Goose Docs, *Managing Tool Permissions* (“Ask Before”, “Never Allow”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/managing-tools/tool-permissions>
[^9]: Goose Docs, *Desktop Extension Link Allowlist* (“It does not apply to the CLI, recipes, schedules, extensions in `config.yaml`”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/allowlist>
[^10]: Goose Docs, *Prompt Injection Detection* (“These checks provide a safeguard, not a guarantee”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/security/prompt-injection-detection>
[^11]: Goose Docs, *Adversary Mode* (“If the reviewer fails for any reason, the tool call is allowed through”), accessed 2026-12-12. <https://goose-docs.ai/docs/guides/security/adversary-mode>
[^12]: aaif-goose, advisories GHSA-422j-768j-jmgx, GHSA-5pvv-4hwj-j3mj, GHSA-48cx-gcc2-3hmh and GHSA-r5pp-p5r8-466r, accessed 2026-12-12. <https://github.com/aaif-goose/goose/security/advisories>

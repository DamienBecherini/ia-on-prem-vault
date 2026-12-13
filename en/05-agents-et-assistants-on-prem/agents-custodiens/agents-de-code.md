---
title: "🧰 Coding agents: comparison"
description: "Which open coding agents work with a local model without an account, what each one sends off the machine by default, what it does without asking, and those that were dropped from the selection."
sidebar:
  order: 7
last_modified: "2026-12-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/vision-agent-custodian"
  - "03-stack-logicielle/choose-your-model"
---

> [!tip] In brief
> A coding agent is a program that modifies a project on your behalf: it reads the files, changes them, runs commands. Many of them work with an AI installed on your own machine, without an account. Two questions separate those that allow it: what do they send elsewhere without being asked, and what do they do without asking for your approval? This page answers for each one, and says which ones the guide recommends.

Status as of 7 December 2026. GitHub stars, versions, and security advisories were recorded that day; default settings come from each project's documentation, read at the source.

## What earns a dedicated page

The guide only details the agents it recommends. Four conditions, all required:

1. **Living project**: regular releases, security advisories handled.
2. **Open license** in the OSI sense (MIT, Apache-2.0…).
3. **Local model without an account**: works with a local server ([[00-lexique/ollama|Ollama]], [[00-lexique/vllm|vLLM]], LM Studio, llama.cpp) without signing in with the vendor.
4. **Usable without an interface**, for a scheduled task of a [[00-lexique/agent-custodian|custodian agent]].

The others get a single line in the table. None of the tools on this page was tried with a local model for this guide: the quality of the result depends mostly on the model (see [[03-stack-logicielle/choose-your-model|Choose your model]]).

## Recommended agents

| Agent | License | Local model without an account | What leaves by default (local model) | What it does without asking |
| :-- | :-- | :-- | :-- | :-- |
| [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode\|OpenCode]] | MIT | Yes, Ollama, LM Studio and vLLM detected automatically[^1] | Update check; no usage statistics documented[^1] | Everything: files, commands, access outside the project; only reading `.env` files is asked[^1] |
| [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose\|Goose]] | Apache-2.0 | Yes, Ollama, LM Studio, Docker Model Runner, built-in engine[^2] | Usage statistics only with consent, asked on first launch[^2] | Everything: autonomous mode is the default[^2] |
| [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli\|Codex CLI]] | Apache-2.0 | Yes, `--oss` for Ollama and LM Studio[^3] | Usage statistics to OpenAI; web search through an OpenAI index[^3] | Writes in the working folder, in a sandbox without network; asks before leaving it[^3] |
| [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands\|OpenHands]] | MIT | Yes, Ollama, LM Studio, vLLM, SGLang (sources in its page) | An install signal; other statistics with consent | Everything: confirmation off, and no sandbox if installed through npm; in a container with Docker |

OpenCode, Goose and Codex CLI require no account with the vendor when used with a local model. All can be used without an interface: `opencode run`, `goose run`, `codex exec`, Agent Canvas automations.

## The other agents, in one line

| Agent | License | Why no dedicated page |
| :-- | :-- | :-- |
| Cline (CLI) | Apache-2.0 | Local model without a key (Ollama, LM Studio), but telemetry active by default, and an instruction passed on the command line runs in "yolo" mode, with no approval at all. Three security advisories in 2026, one of them critical, and a booby-trapped version published on npm without authorization in February[^4] |
| Pi | MIT | Local model through a `models.json` file, statistics only with consent; but Pi does not ask for approval before its actions and has no sandbox (its documentation advises running it in a container or a virtual machine), and it contacts `pi.dev` at startup. Four advisories in 2026, one of them high severity[^5] |
| Qwen Code | Apache-2.0 | Local model through an OpenAI-compatible server, but usage statistics active by default, sent to Alibaba Cloud; default mode "Auto", where a model classifies actions and approves those it judges safe[^6] |
| Mistral Vibe | Apache-2.0 | Local model through any OpenAI-compatible server, and a documented offline setting; but telemetry to Mistral and daily update check active by default, and file modifications are approved automatically (shell commands are still asked)[^7] |
| Kilo Code (CLI) | MIT | Fork of OpenCode; local model through Ollama or LM Studio, but telemetry active by default in the CLI. Its documentation announces a prompt before each tool, which the code inherited from OpenCode does not confirm: check before use[^8] |
| mini-swe-agent | MIT | Very short, local model through LiteLLM, no telemetry found in the code, asks before each command by default; but no isolation (commands run directly on the machine), last release in July 2026 and last commit in September[^9] |
| Gemini CLI | Apache-2.0 | No documented local model: sign-in to Google required (account, Gemini API key or Vertex AI)[^10] |
| Crush | FSL-1.1-MIT | License that is not open in the OSI sense: each version only becomes MIT on its second anniversary[^11] |

## What the table shows

Only one agent, Codex CLI, protects the machine by default. The others execute commands without asking until they are configured, and almost all of them had a security advisory in 2026 that led to command execution. The practical rule applies to all of them:

- configure permissions before first use (each page says what to configure);
- cut whatever leaves the machine (usage statistics, web search, updates);
- for an unattended task, run the agent in a disposable container or virtual machine, without secrets, with network egress limited to the model server;
- keep the human decision at merge time (see [[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|Workflow]] and [[06-mise-en-oeuvre/local-inference-security|Local inference security]]).

## Which one to choose

| Situation | Choice |
| :-- | :-- |
| A developer, on their workstation, local model | [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode\|OpenCode]] (the easiest to connect) or [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli\|Codex CLI]] (the most cautious by default) |
| Unattended scheduled task | [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli\|Codex CLI]] in its sandbox, or any agent in a disposable container |
| Agent that goes beyond code (extensions, recipes, desktop application) | [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose\|Goose]] |
| Platform with an interface, automations and execution in Docker | [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands\|OpenHands]] |

## Dropped from the selection

| Tool | Removed on | Reason |
| :-- | :-- | :-- |
| Aider | 2026-12-07 (page deleted) | Development stopped: no commit since 2026-05-22, last release v0.86.0 of 2025-08-09.[^12] |
| Cursor CLI | 2026-12-07 (page deleted) | Online service: all requests go through Cursor's servers, even with your own API key, and no local model is possible; Cursor has belonged to SpaceX since August 2026[^13] |
| OpenHands CLI | 2026-12-07 | No longer maintained according to its documentation, which points to Agent Canvas; OpenHands keeps its page[^14] |

## 📚 Sources

[^1]: OpenCode Docs, *Providers*, *Permissions* and *Config*, accessed 2026-12-07; details and quotes in the [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode|OpenCode page]]. <https://opencode.ai/docs/providers/> · <https://opencode.ai/docs/permissions/> · <https://opencode.ai/docs/config/>
[^2]: Goose Docs, *Supported LLM Providers*, *Usage Data* and *goose Permission Modes* (“Autonomous Mode is applied by default”), accessed 2026-12-07; details in the [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose|Goose page]]. <https://goose-docs.ai/docs/getting-started/providers> · <https://goose-docs.ai/docs/guides/usage-data> · <https://goose-docs.ai/docs/guides/managing-tools/goose-permissions>
[^3]: OpenAI, *Codex: Advanced configuration* (OSS mode; “By default, Codex periodically sends a small amount of anonymous usage and health data back to OpenAI”), *Configuration reference* (`web_search` defaults to `"cached"`, index maintained by OpenAI) and *Agent approvals & security* (“Defaults include no network access and write permissions limited to the active workspace”), accessed 2026-12-07; details in the [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli|Codex CLI page]]. <https://developers.openai.com/codex/config-advanced> · <https://developers.openai.com/codex/config-reference> · <https://learn.chatgpt.com/docs/agent-approvals-security>
[^4]: Cline, documentation: *Telemetry* (“Telemetry is on by default in the VS Code and JetBrains extensions, Cline Desktop and the CLI, whether you sign in to a Cline account or use your own API keys”), *CLI reference* (“Runs in yolo mode by default”) and *Authorizing with Cline* (“Local runtime (Ollama/LM Studio): no key needed”); advisories GHSA-5c57-rqjx-35g2 (critical, 2026-05-08), GHSA-3cj3-hqcr-g934 (high, 2026-06-23) and GHSA-9ppg-jx86-fqw7 (2026-02-17, unauthorized publication of `cline@2.3.0` on npm); repository: Apache-2.0, CLI v3.0.76 of 2026-11-26. Accessed 2026-12-07. <https://github.com/cline/cline/blob/main/docs/enterprise-solutions/monitoring/telemetry.mdx> · <https://github.com/cline/cline/blob/main/docs/cli/cli-reference.mdx> · <https://github.com/cline/cline/security/advisories>
[^5]: earendil-works, *pi*, documentation: *Security* (“it does not ask for approval before every tool call”; “lack of a built-in sandbox”), *Models* (Ollama, LM Studio, vLLM, SGLang through a compatible endpoint), *Environment variables* (`PI_OFFLINE`: “Disable automatic startup network requests to `pi.dev`”); 2026 advisories including GHSA-jfgx-wxx8-mp94 (high, 2026-06-08); repository: MIT, about 126,000 stars, v1.8.0 of 2026-12-03. Accessed 2026-12-07. <https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md> · <https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/models.md> · <https://github.com/earendil-works/pi/security/advisories>
[^6]: QwenLM, *qwen-code*, documentation: *Model providers* (“Most local inference servers (vLLM, Ollama, LM Studio, etc.) provide an OpenAI-compatible API endpoint”), *Terms of Service and Privacy* (“Usage statistics are enabled by default for all authentication methods”; sent to an Alibaba Cloud RUM collection endpoint), *Approval mode* (“Auto Mode (default)”); repository: Apache-2.0, v0.29.5 of 2026-12-06. Accessed 2026-12-07. <https://github.com/QwenLM/qwen-code/blob/main/docs/users/support/tos-privacy.md> · <https://github.com/QwenLM/qwen-code/blob/main/docs/users/features/approval-mode.md>
[^7]: Mistral AI, *Vibe Code*: *Safety, approvals and permissions* (`accept-edits`: “Default. Auto-approves file edits. Still asks for shell commands and other sensitive tools.”), *Configuration* (`enable_telemetry` and `enable_update_checks` set to `true` by default) and *Offline models* (“supports any model served behind an OpenAI-compatible API”; setting where “the CLI does not contact `mistral.ai` or any other external service”); `mistralai/mistral-vibe` repository: Apache-2.0, v3.2.1 of 2026-12-03. Accessed 2026-12-07. <https://docs.mistral.ai/vibe/code/safety-approvals-permissions> · <https://docs.mistral.ai/vibe/code/cli/configuration> · <https://docs.mistral.ai/vibe/code/cli/offline-models>
[^8]: Kilo, documentation: *Product telemetry and crash reports* (“Product telemetry is enabled by default in the standalone CLI and Kilo Desktop”), *CLI*; README of the `Kilo-Org/kilocode` repository (“Kilo CLI is a fork of OpenCode”; MIT, v7.8.40 of 2026-11-27). Accessed 2026-12-07. <https://kilo.ai/docs/getting-started/settings/product-telemetry> · <https://kilo.ai/docs/cli> · <https://github.com/Kilo-Org/kilocode>
[^9]: SWE-agent, *mini-swe-agent*, documentation: *mini* (“`mini` starts in `confirm` mode by default”), *Environments* (`local` environment by default: “No isolation”), *Local models* (LiteLLM); repository: MIT, v2.4.6 of 2026-07-23, last commit on `main` on 2026-09-03. Accessed 2026-12-07. <https://github.com/SWE-agent/mini-swe-agent/blob/main/docs/usage/mini.md> · <https://github.com/SWE-agent/mini-swe-agent/blob/main/docs/advanced/environments.md>
[^10]: Google, *gemini-cli*, *Authentication* documentation (“To use Gemini CLI, you'll need to authenticate with Google.”) and *Configuration* (`privacy.usageStatisticsEnabled`: `true` by default); repository: Apache-2.0, v0.72.1 of 2026-12-07. Accessed 2026-12-07. <https://github.com/google-gemini/gemini-cli/blob/main/docs/get-started/authentication.mdx> · <https://github.com/google-gemini/gemini-cli/blob/main/docs/reference/configuration.md>
[^11]: Charmbracelet, *crush*, `LICENSE.md` (Functional Source License 1.1, MIT Future License: MIT “effective on the second anniversary” of each version), accessed 2026-12-07. <https://github.com/charmbracelet/crush/blob/main/LICENSE.md>
[^12]: Aider-AI, *aider* (GitHub repository: last push on 2026-05-22, last release v0.86.0 of 2025-08-09), accessed 2026-12-07. <https://github.com/Aider-AI/aider>
[^13]: Cursor Help, *API keys / BYOK* (“all requests are routed through Cursor's servers for final prompt building”), read on 2026-10-09; Cursor, *Cursor is now a part of SpaceX*, 2026-08-14. <https://cursor.com/help/models-and-usage/api-keys.md> · <https://cursor.com/blog/joining-spacex>
[^14]: OpenHands Docs, *CLI: Quick Start* (“The OpenHands CLI is no longer actively maintained”), accessed 2026-12-07. <https://docs.openhands.dev/openhands/usage/cli/quick-start>

---
title: "OpenHands"
description: Software development agent platform (Agent Canvas, SDK, Docker sandbox), powerful but heavier to operate than a simple CLI.
sidebar:
  order: 3
last_modified: "2026-12-13"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] In brief
> OpenHands is an open platform for handing development tasks to agents, from a web page or on a schedule. It installs on your side and can work with an AI installed on your machines. But its simplest installation gives the agent access to all your files, and it acts without asking: you have to choose the container installation. It also needs more upkeep than a simple command-line tool.

> [!warning] Verdict: ⚠️ configurable
> Pick it when a command-line agent is no longer enough; to maintain pages or a single repository, it is too much. Install it with Docker, in version 1.26.0 at least.

## ✅ Strengths

- **More than an agent: a control station.** A web interface (Agent Canvas) launches sessions and tasks scheduled or triggered by GitHub, Slack or Linear, on the machine, in Docker containers, virtual machines or a Kubernetes cluster[^1].
- **A single screen for several agents.** Through a common protocol, ACP, it also drives Claude Code, Codex or Gemini CLI: you can start with an online agent and move to a local model without changing the interface[^2].
- **A Docker sandbox**, with one container per conversation if you ask for it[^3].
- **Open**: MIT license[^1].

## ⚠️ Limits and risks

- **Heavy to set up**: Docker, volumes, images and model configuration, to be maintained.
- **You need a powerful local model.** The documentation recommends Qwen3.6-35B-A3B, with at least 24 GB of video memory in quantized form and 32,000 tokens of context[^4].
- **With the npm installation, it reads and modifies all your files.** It launches the agent directly on the machine, without a sandbox. To configure: the Docker installation, mounting only the project folder; `OH_CONVERSATION_RUNTIME=docker` gives each conversation its own container[^3].
- **It acts without asking.** Confirmation mode is off at the start: turn it on in the verification settings[^5].
- **It runs the code it writes.** ANSSI recommends prohibiting the automatic execution of AI-generated code in the development environment, and its automatic commit: keep OpenHands away from developer workstations and secrets, and review before any commit[^6].
- **It opens itself to the network, if you publish it.** The interface only listens on the local machine since 1.25.0; before that, its session key could be read from the network[^7]. For a team: the `--public` mode, which requires a key, behind an authenticated proxy[^8].
- **Security advisories.** No published advisory without a fix as of 12 December 2026. Only one in 2026, of high severity (command injection, March), fixed[^9]. The defects fixed in 1.25.0 and 1.26.0 were not the subject of an advisory: also follow the release notes.

## 🔒 Sovereignty and privacy

- **Data**: it stays with you if the instance and the model are local. Your sessions go to the vendor if you choose “OpenHands Cloud” among the execution machines: keep only internal machines (local, Docker, virtual machine)[^1].
- **Model**: local through LM Studio, [[00-lexique/ollama|Ollama]], [[00-lexique/vllm|vLLM]] or SGLang[^4]; an online provider remains possible.
- **Telemetry**: an install signal is sent at first launch, before any consent; the other statistics (PostHog) wait for your consent[^10]. To configure: `VITE_DO_NOT_TRACK=1`, which only really turns everything off since 1.26.0[^11]; to be safe, also block `z.openhands.dev` outbound.
- **Offline**: possible, with the images and models downloaded in advance.

## 🔗 See also

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] · [[05-agents-et-assistants-on-prem/agents-custodiens/recommandation-architecture-cible|Target architecture]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: OpenHands, *Introducing Agent Canvas* (“from a local setup to Docker containers, remote VMs, Kubernetes clusters”; “OpenHands is MIT licensed”), 2026-06-16, accessed 2026-12-13. <https://www.openhands.dev/blog/introducing-agent-canvas>
[^2]: OpenHands, *Use any coding agent in OpenHands with ACP* (“Claude Code, Codex, or the Gemini CLI”), 2026-06-18. <https://www.openhands.dev/blog/use-any-coding-agent-in-openhands-with-acp>
[^3]: OpenHands, README, “Option 1: Without a Sandbox” (“the agent will have full access to your filesystem!”), options 2 and 3, accessed 2026-12-12. <https://github.com/OpenHands/OpenHands>
[^4]: OpenHands Docs, *Local LLMs* (“A recent GPU with at least 24GB of VRAM for quantized variants”), accessed 2026-12-12. <https://docs.openhands.dev/openhands/usage/llms/local-llms>
[^5]: OpenHands, `src/services/settings.ts` (`confirmation_mode: false`), accessed 2026-12-12. <https://github.com/OpenHands/OpenHands/blob/main/src/services/settings.ts>
[^6]: ANSSI, *Recommandations de sécurité pour un système d'IA générative* (ANSSI-PA-102, R30), 2024-04-29. <https://messervices.cyber.gouv.fr/documents-guides/Recommandations_de_s%C3%A9curit%C3%A9_pour_un_syst%C3%A8me_d_IA_g%C3%A9n%C3%A9rative.pdf>
[^7]: OpenHands, *Release v1.25.0*, PR #17007 (“keep local session keys off externally reachable listeners”), 2026-10-06. <https://github.com/OpenHands/OpenHands/pull/17007>
[^8]: OpenHands, `docs/SELF_HOSTING.md` (`LOCAL_BACKEND_API_KEY`, `--public`), accessed 2026-12-12. <https://github.com/OpenHands/OpenHands/blob/main/docs/SELF_HOSTING.md>
[^9]: OpenHands, advisory GHSA-7h8w-hj9j-8rjw (2026-03-23), accessed 2026-12-12. <https://github.com/OpenHands/OpenHands/security/advisories>
[^10]: OpenHands, `src/services/telemetry.ts` (“Install event (canvas_install): Sent immediately on first use, regardless of consent”), accessed 2026-12-12. <https://github.com/OpenHands/OpenHands/blob/main/src/services/telemetry.ts>
[^11]: OpenHands, *Release v1.26.0*, PR #18086 (before, the interface contacted `z.openhands.dev` despite this setting), 2026-10-08. <https://github.com/OpenHands/OpenHands/pull/18086>

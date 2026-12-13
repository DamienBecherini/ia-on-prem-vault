---
title: "OpenClaw"
description: "The most widespread open personal assistant (MIT), reachable through messaging apps and able to act on the machine; the CERT-FR prohibits it on workstations: use it only on an isolated, hardened machine."
sidebar:
  order: 7
last_modified: "2026-12-13"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!danger] CERT-FR advisory
> On April 13, 2026, the CERT-FR wrote: « En l'état, les assistants personnels autonomes tels qu'OpenClaw ne doivent pas être déployés sur des postes de travail et leur usage doit être proscrit, tant que le produit n'est pas stabilisé et éprouvé du point de vue de la sécurité. » (As it stands, autonomous personal assistants such as OpenClaw must not be deployed on workstations and their use must be prohibited, as long as the product is not stabilized and proven from a security standpoint.) The bulletin limits their use to isolated test environments with no sensitive data, and calls for human validation whenever a system command or an action with side effects is considered[^1].

> [!tip] In brief
> OpenClaw is an assistant you write to from your usual messaging app and that acts on the computer it runs on: it reads and writes files, runs commands, sends messages. It is free, open, and can work with an AI installed at your place. But as shipped, it runs commands without asking, and the French cybersecurity agency advises against installing it on a workstation. If you try it, do so on a separate machine, with no sensitive data.

> [!warning] Verdict: ⚠️ configurable, on an isolated machine only
> This sheet exists because this is the most widespread open assistant, not because the guide recommends it: [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/hermes-agent|Hermes Agent]] does the same job with more cautious settings. If you insist: a virtual machine or a dedicated computer, version 2026.11.4 at least, and one gateway per person.

## ✅ Strengths

- **A foundation, with no paid offer.** MIT license; the project is run by the OpenClaw Foundation, a non-profit association, with no subscription or hosted service[^2].
- **A local model without an account.** OpenClaw can install and manage a llama.cpp server itself, tuned to the machine's memory and graphics card[^3].
- **A readable memory**: plain Markdown files in the agent's workspace, which you can reread and version[^4].
- **Some of the most complete security documentation**: an explicit trust model, a reference hardened configuration, and an audit command, `openclaw security audit`[^5].
- **Two protections in place from the start, which must not be removed**: the gateway only listens on the machine and requires a token; a stranger who writes receives a pairing code and stays ignored until you agree[^6].

## ⚠️ Limits and risks

- **It runs commands on the machine without asking.** No approval and no sandbox by default. To configure: `sandbox.mode: "all"`, `exec: { security: "deny", ask: "always" }`, `elevated.enabled: false` and `fs.workspaceOnly: true`[^7][^8][^9]. In a group, require that it be mentioned before it answers[^9]. After every change, run `openclaw security audit --deep`.
- **Each agent reads the others' conversations**, across the whole gateway. To configure: `tools.sessions.visibility: "agent"` and `tools.agentToAgent.enabled: false`[^10].
- **One gateway, one trust boundary.** It is not designed to separate users who do not trust each other: one gateway per person[^7].
- **Installed skills have its rights.** The public ClawHub registry distributes code that the documentation asks you to treat as “untrusted”[^11], and the CERT-FR cites skills that were used to distribute malware[^1]. Do not install any without having read it.
- **Small models expose it more.** A local model lacks the safety filters of online services[^3], and the documentation judges the [[00-lexique/prompt-injection|prompt injection]] risk “often too high” with small models as soon as the agent has tools or reads outside content[^12].
- **Security advisories.** 723 advisories in 2026, 14 of them critical, most of them in February and March: code execution by bypassing an approval, path traversal when installing a module, sandbox escape. This is by far the highest number in the selection. None is without a fix as of 12 December. The latest (19 November, high severity) allowed a restricted agent to bypass approval by delegating its task; it is fixed in 2026.11.4, and in 2026.10.33 on the old line[^13]. Releases come out almost every day: follow them closely.

## 🔒 Sovereignty and privacy

- **Data**: your exchanges go through the messaging app you connected, and go to the model provider you chose[^2].
- **Model**: local through llama.cpp, [[00-lexique/ollama|Ollama]], LM Studio, [[00-lexique/vllm|vLLM]] or SGLang, without an account[^3].
- **Memory**: local files, but searching in them goes through OpenAI [[00-lexique/embedding|embeddings]], even with a local model: extracts go to OpenAI. To configure: `memory.search.provider: "local"`[^4].
- **Telemetry**: usage statistics wait for your consent. A daily update check (version, system) is sent by default: `update.checkOnStart: false`[^14].
- **Offline**: possible with a local model and local embeddings, and the update check turned off; the messaging apps remain online services.

## 🔗 See also

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] · [[00-lexique/excessive-agency|Excessive agency]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: openclaw, *openclaw*, README (“an independent 501(c)(3), and has no paid tier, hosted service”; “Your prompts go to the model provider and chat platforms you configure”), accessed 2026-12-13. <https://github.com/openclaw/openclaw>
[^3]: OpenClaw Docs, *Local models* (“Managed llama.cpp setup checks available RAM, supported GPU memory, and disk space”; “Local models do not provide hosted providers' safety filters”), accessed 2026-12-13. <https://docs.openclaw.ai/gateway/local-models>
[^4]: OpenClaw Docs, *Memory* (“OpenClaw remembers things by writing plain Markdown files in your agent's workspace”; “OpenClaw uses OpenAI embeddings by default”), accessed 2026-12-13. <https://docs.openclaw.ai/concepts/memory>
[^5]: OpenClaw Docs, *Security* (trust model, hardened configuration, `openclaw security audit`), accessed 2026-12-13. <https://docs.openclaw.ai/gateway/security>
[^6]: OpenClaw Docs, *Access control* (“Unknown senders get a pairing code; bot ignores them until approved”) and *Network exposure*, accessed 2026-12-12. <https://docs.openclaw.ai/gateway/security/access-control> · <https://docs.openclaw.ai/gateway/security/network-exposure>
[^7]: OpenClaw Docs, *Trust model* (“host exec on gateway/node is allowed without approval prompts”; “one trust boundary per gateway”), accessed 2026-12-12. <https://docs.openclaw.ai/gateway/security/trust-model>
[^8]: OpenClaw Docs, *Sandboxing* (“Sandboxing is off by default”), accessed 2026-12-12. <https://docs.openclaw.ai/gateway/sandboxing>
[^9]: OpenClaw Docs, *Hardened baseline*, accessed 2026-12-12. <https://docs.openclaw.ai/gateway/security/hardened-baseline>
[^10]: OpenClaw Docs, *Cross-agent, session, and subagent tools* (“Cross-agent access is on by default”), accessed 2026-12-12. <https://docs.openclaw.ai/gateway/config-tools/sessions-and-subagents>
[^11]: OpenClaw Docs, *Skills* (“Treat third-party skills as untrusted code”), accessed 2026-12-12. <https://docs.openclaw.ai/tools/skills>
[^12]: OpenClaw Docs, *Prompt injection* (“prompt-injection risk with older/smaller models is often too high”), accessed 2026-12-12. <https://docs.openclaw.ai/gateway/security/prompt-injection>
[^13]: openclaw, security advisories, including GHSA-gv46-4xfq-jv58 (code execution by approval bypass), GHSA-qrq5-wjgg-rvqw (path traversal when installing a module), GHSA-9p3r-hh9g-5cmg (sandbox escape) and GHSA-pw3x-g8v8-fvj2 (high, 2026-11-19), count of 2026-12-12. <https://github.com/openclaw/openclaw/security/advisories>
[^14]: OpenClaw Docs, *Telemetry* (“Automatic update checks send a daily request by default”; “Anonymous feature statistics are off by default”), accessed 2026-12-13. <https://docs.openclaw.ai/gateway/telemetry>

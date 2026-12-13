---
title: "OpenClaw"
description: "The most widespread open personal assistant (MIT), reachable through messaging apps and able to act on the machine; the CERT-FR prohibits it on workstations: use it only on an isolated, hardened machine."
sidebar:
  order: 7
last_modified: "2026-12-12"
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
> This sheet exists because this is the most widespread open assistant, not because the guide recommends it: [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/hermes-agent|Hermes Agent]] does the same job with more cautious settings. If you insist: a virtual machine or a dedicated computer, version 2026.11.4 at least, and one gateway per person, because it is not designed to separate users who do not trust each other[^2].
>
> **Local model**: llama.cpp managed by OpenClaw, [[00-lexique/ollama|Ollama]], LM Studio, [[00-lexique/vllm|vLLM]] or SGLang, without an account[^3]. A local model lacks the safety filters of online services[^3]. Above all, avoid small ones: the documentation judges the [[00-lexique/prompt-injection|prompt injection]] risk “often too high” with them as soon as the agent has tools or reads outside content[^4].

## 📤 What leaves the machine by default

- **Extracts of its memory to OpenAI.** The memory is made of local files, but searching in it goes through OpenAI [[00-lexique/embedding|embeddings]], even with a local model. To configure: `memory.search.provider: "local"`[^5].
- **A daily update check** (version, system): `update.checkOnStart: false`. Usage statistics, for their part, wait for your consent[^6].
- **Your exchanges**, which go through the messaging app you connected.

## ⚠️ What it does without asking

- **Run commands on the machine.** No approval and no sandbox by default. To configure: `sandbox.mode: "all"`, `exec: { security: "deny", ask: "always" }`, `elevated.enabled: false` and `fs.workspaceOnly: true`[^2][^7][^8].
- **Read the conversations of all its agents.** Each agent sees the other agents' sessions, across the whole gateway. To configure: `tools.sessions.visibility: "agent"` and `tools.agentToAgent.enabled: false`[^9].
- **Give its rights to installed skills.** The public ClawHub registry distributes code that the documentation asks you to treat as “untrusted”[^10], and the CERT-FR cites skills that were used to distribute malware[^1]. Do not install any without having read it.

Two protections are in place from the start, which must not be removed: the gateway only listens on the machine and requires a token; a stranger who writes receives a pairing code and stays ignored until you agree[^11]. In a group, require that it be mentioned before it answers[^8]. After every change, run `openclaw security audit --deep`.

## 🛡️ Security advisories

723 advisories in 2026, 14 of them critical: by far the highest number in the selection. None is without a fix as of 12 December. The latest (19 November, high severity) allowed a restricted agent to bypass approval by delegating its task; it is fixed in 2026.11.4, and in 2026.10.33 on the old line[^12]. Releases come out almost every day: follow them closely.

## 🔗 See also

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]] · [[00-lexique/excessive-agency|Excessive agency]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: OpenClaw Docs, *Trust model* (“host exec on gateway/node is allowed without approval prompts”; “one trust boundary per gateway”), accessed 2026-12-12. <https://docs.openclaw.ai/gateway/security/trust-model>
[^3]: OpenClaw Docs, *Local models*, accessed 2026-12-12. <https://docs.openclaw.ai/gateway/local-models>
[^4]: OpenClaw Docs, *Prompt injection* (“prompt-injection risk with older/smaller models is often too high”), accessed 2026-12-12. <https://docs.openclaw.ai/gateway/security/prompt-injection>
[^5]: OpenClaw Docs, *Memory* (“OpenClaw uses OpenAI embeddings by default”), accessed 2026-12-12. <https://docs.openclaw.ai/concepts/memory>
[^6]: OpenClaw Docs, *Telemetry* (“Automatic update checks send a daily request by default”), accessed 2026-12-12. <https://docs.openclaw.ai/gateway/telemetry>
[^7]: OpenClaw Docs, *Sandboxing* (“Sandboxing is off by default”), accessed 2026-12-12. <https://docs.openclaw.ai/gateway/sandboxing>
[^8]: OpenClaw Docs, *Hardened baseline*, accessed 2026-12-12. <https://docs.openclaw.ai/gateway/security/hardened-baseline>
[^9]: OpenClaw Docs, *Cross-agent, session, and subagent tools* (“Cross-agent access is on by default”), accessed 2026-12-12. <https://docs.openclaw.ai/gateway/config-tools/sessions-and-subagents>
[^10]: OpenClaw Docs, *Skills* (“Treat third-party skills as untrusted code”), accessed 2026-12-12. <https://docs.openclaw.ai/tools/skills>
[^11]: OpenClaw Docs, *Access control* (“Unknown senders get a pairing code; bot ignores them until approved”) and *Network exposure*, accessed 2026-12-12. <https://docs.openclaw.ai/gateway/security/access-control> · <https://docs.openclaw.ai/gateway/security/network-exposure>
[^12]: openclaw, security advisories, including GHSA-pw3x-g8v8-fvj2 (high, 2026-11-19), count of 2026-12-12. <https://github.com/openclaw/openclaw/security/advisories>

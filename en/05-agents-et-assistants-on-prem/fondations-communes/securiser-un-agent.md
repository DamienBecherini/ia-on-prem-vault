---
title: "🛡️ Securing an agent that acts"
description: "Why command approval does not protect an agent that acts well enough, what the CERT-FR, six Anglo-Saxon agencies, the Canadian AI Safety Institute and OWASP say about it, and the six rules to apply: isolate, cut the network, limit credentials, approve what matters, treat extensions as code, log out of reach."
sidebar:
  order: 9
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/fondations-communes/possible-architectures"
  - "00-lexique/prompt-injection"
  - "00-lexique/excessive-agency"
---

> [!tip] In brief
> An agent that runs commands, writes files or sends messages can be hijacked by what it reads. Having it ask for permission before acting is not enough: in 2026, several well-known agents had flaws that bypassed that request. The authorities all say the same thing: run the agent in a closed space, cut its Internet access except for what it needs, give it only limited, short-lived access, and keep a record of what it does where it cannot erase it.

This page applies to every agent in the guide: [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|coding agents]], [[05-agents-et-assistants-on-prem/assistants-personnels/index|personal assistants]] that act, scheduled agents. The security of the model server itself (exposure, authentication, supply chain) is covered in [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]].

---

## 🚧 Why approval is not enough

Most agents ask before running a command. That is useful, but it is not a security barrier, and the vendors say so themselves:

- OpenCode: "OpenCode does **not** sandbox the agent"; its permission system "is not designed to provide security isolation", and the project advises running it in a container or a virtual machine[^1].
- Hermes Agent, about its list of forbidden commands: "it does not sandbox a hostile or compromised agent"[^2].

The 2026 security advisories confirm it, because approval itself has been bypassed:

| Agent | Advisory | What happened |
| :-- | :-- | :-- |
| OpenClaw | GHSA-gv46-4xfq-jv58, critical, February 2026 | The gateway accepted an "already approved" field slipped into the request and skipped approval[^3] |
| Goose | GHSA-5pvv-4hwj-j3mj, high, November 2026 | An imported session could contain a forged approval, and opening it ran the command[^4] |
| Hermes Agent | GHSA-8hwc-9vw4-p6q9, high, December 2026 | A command went through a path that ignored the configured sandbox and ran on the host machine[^5] |
| Pi | GHSA-mqxh-6gq7-558m, medium, June 2026 | Extensions from a cloned repository loaded without approval, with all of the user's rights[^6] |

A sandbox is not a guarantee either if it is misconfigured. The Canadian AI Safety Institute studied the known incidents: in seven cases out of eight, the cause was a sandbox misconfiguration that let the agent reach machines on the Internet[^7].

---

## 🏛️ What the authorities say

| Text | Author, date | What it asks for |
| :-- | :-- | :-- |
| *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016) (Vulnerabilities and risks of agentic AI automation products on workstations) | CERT-FR, April 13, 2026 | No autonomous assistant on a workstation until the product is proven; isolated test environment, with no sensitive data; tools limited to the strict minimum; human validation of every system command or action with side effects[^8] |
| *Careful Adoption of Agentic AI Services* | Six agencies: ASD (Australia), CISA and NSA (United States), Canadian Centre for Cyber Security, NCSC (New Zealand), NCSC (United Kingdom); May 1, 2026 | Never grant broad or unrestricted access; strict least privilege; "just-in-time" credentials for sensitive actions; human checkpoints, notably for network egress; it is the designer, not the agent, who decides when the human approves[^9] |
| *Technical Guidelines for AI Agent Containment* | Canadian AI Safety Institute (ISED), November 30, 2026 | Least privilege, default deny, network isolation, defense-in-depth; tamper-evident logs; ability to stop from the outside; proportionate human approval, against approval fatigue[^7] |
| *OWASP Top 10 for Agentic Applications for 2026* | OWASP GenAI Security Project, December 9, 2025 | Ten risks specific to agents (table below)[^10] |

The ANSSI and the BSI are not among the six agencies of the May 2026 text; for France, the reference remains the CERT-FR bulletin.

---

## 🧱 Six rules

### 1. Isolate the whole agent, not just its commands

A sandbox that only encloses shell commands leaves the rest of the agent outside: its code execution tool, its MCP servers, its plugins. Hermes Agent's security policy states it: "The only security boundary against an adversarial LLM is the operating system"[^11]. Run the whole agent in a dedicated container or virtual machine, with no sensitive data or company secrets, as the CERT-FR asks[^8]. The commands for a reduced-privilege container (non-root user, `--cap-drop ALL`, read-only file system) are in [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]], section 6.

### 2. Deny network egress by default

An agent that can reach only one machine, the model's, cannot send anything elsewhere, even if hijacked. Default settings vary:

| Agent | Network when its sandbox is active |
| :-- | :-- |
| Codex CLI | Off by default: "By default, the agent runs with network access turned off"[^12] |
| OpenClaw | Off by default in its containers ("no network"); but the sandbox itself is disabled by default[^13] |
| Hermes Agent | **Open** by default in its Docker container (`terminal.docker_network: true`); `false` cuts it[^14] |
| OpenCode, Goose | No built-in sandbox: it is up to the container or the virtual machine to do it[^1][^15] |

With Docker, an "internal" network lets containers talk to each other but not get out: "Containers on an internal network may communicate between each other, but not with any other network"[^16]. The agent and the model server are plugged into it:

```bash
docker network create --internal agent-net
docker network connect agent-net <model-server-container>
docker run --rm --network agent-net <agent-image>
```

Two limits: on this network, the gateway and the host's services remain reachable[^16], so nothing should listen on the host that you do not want to expose to the agent; and the model server can no longer download weights, so place them in advance. Without a container, a tool like `sandbox-runtime` (Apache-2.0) also denies all network by default and opens only the listed domains[^17].

### 3. Limit credentials

An agent needs only the token that serves its task: a token limited to one repository rather than a full account, valid for a short time. The six agencies ask for "just-in-time" credentials for sensitive actions[^9], and OWASP for ephemeral credentials with a short lifetime[^18]. Do not pass your environment variables to the agent's container: Hermes Agent, for example, forwards only what you list (`docker_forward_env: []`)[^14].

### 4. Approve what matters, not everything

An approval request for every command wears people out and ends up validated unread. The Canadian institute recommends proportionate human oversight, focused on high-impact or irreversible actions, with automatic controls that block those actions until a human has seen them[^7]. The six agencies add that the list of these actions is set by the designer, not by the agent[^9]. For an agent working on a repository, the reviewed pull request is that checkpoint: see [[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|⚙️ Workflow: End-to-end Human-in-the-loop]].

### 5. Treat extensions and instruction files as code

Three open formats extend agents today, and all three can come from a repository you do not control:

- **MCP servers.** The MCP specification (2026-07-28 revision) warns that an untrusted local server allows execution of any command with the client's rights, and that a tool's annotations are to be considered untrusted unless they come from a trusted server[^19].
- **Skills** (Agent Skills format, designed by Anthropic then opened): a folder with a `SKILL.md` file and sometimes scripts. The format's documentation advises loading a project's skills only if the user has marked it as trusted, to prevent an untrusted repository from injecting instructions into the agent[^20].
- **`AGENTS.md`**: an instruction file for coding agents, read by Codex, Goose, OpenCode, Gemini CLI and others, and stewarded by the Agentic AI Foundation. The test commands it lists are run by the agent[^21]. In a cloned repository, it is therefore code.

Review these files before letting an agent work on an outside repository, and freeze the list of allowed MCP servers.

### 6. Log out of the agent's reach

Keep a record of each action of the agent where it can neither modify nor erase it, and be able to stop it from the outside. The six agencies ask that agents have no write access to logs[^9]; the Canadian institute asks for tamper-evident logging and an external stop, and specifies that the reasoning the agent narrates is not a reliable log[^7].

---

## 📋 OWASP's ten risks for agents

| Code | Risk | In practice |
| :-- | :-- | :-- |
| ASI01 | Agent Goal Hijack | Content that is read hijacks the agent's objective ([[00-lexique/prompt-injection\|prompt injection]]) |
| ASI02 | Tool Misuse and Exploitation | A legitimate tool is used to exfiltrate or destroy |
| ASI03 | Identity and Privilege Abuse | The agent inherits overly broad rights or escalates them |
| ASI04 | Agentic Supply Chain Vulnerabilities | A malicious third-party MCP server, skill or plugin |
| ASI05 | Unexpected Code Execution (RCE) | Generated or injected code runs on the machine |
| ASI06 | Memory & Context Poisoning | The agent's memory is poisoned for later sessions |
| ASI07 | Insecure Inter-Agent Communication | Messages between agents intercepted or forged |
| ASI08 | Cascading Failures | An error propagates from agent to agent |
| ASI09 | Human-Agent Trust Exploitation | The human approves without checking |
| ASI10 | Rogue Agents | An agent steps out of its role |

Source: OWASP, *Top 10 for Agentic Applications for 2026*[^10]. The [[00-lexique/excessive-agency|excessive agency]] risk from the LLM Applications Top 10 overlaps with ASI02 and ASI03.

---

## 🛠️ Putting it into practice

The minimal setting for each agent is in its page: [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode|OpenCode]], [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose|Goose]], [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli|Codex CLI]], [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/openclaw|OpenClaw]], [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/hermes-agent|Hermes Agent]].

Choosing the sandbox (container, gVisor, microVM), an egress proxy and guardrails: [[05-agents-et-assistants-on-prem/agents-custodiens/briques-autour-de-l-agent|🧱 Bricks around the agent]].

## 🔗 See also

- [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]] — server exposure, reduced-privilege containers, indirect injection, MCP
- [[05-agents-et-assistants-on-prem/agents-custodiens/vision-agent-custodian|🔭 Vision: What is a custodian agent?]]
- [[00-lexique/human-in-the-loop|Human-in-the-loop]] · [[00-lexique/excessive-agency|Excessive agency]] · [[00-lexique/prompt-injection|Prompt injection]]

## 📚 Sources

[^1]: anomalyco, *opencode* — `SECURITY.md` ("OpenCode does **not** sandbox the agent"; "it is not designed to provide security isolation"; "If you need true isolation, run OpenCode inside a Docker container or VM"), accessed 2026-12-07. <https://github.com/anomalyco/opencode/blob/dev/SECURITY.md>
[^2]: Hermes Agent, *Security* ("The denylist reduces accidental damage and gives models a clear stop signal; it does not sandbox a hostile or compromised agent"), accessed 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/security.md>
[^3]: openclaw, advisory GHSA-gv46-4xfq-jv58 (critical, 2026-02-14: "Remote Code Execution via Node Invoke Approval Bypass in Gateway"; "The node host treated `params.approved === true` and/or `params.approvalDecision` as sufficient to skip the approval workflow"). <https://github.com/openclaw/openclaw/security/advisories/GHSA-gv46-4xfq-jv58>
[^4]: aaif-goose, advisory GHSA-5pvv-4hwj-j3mj (high, 2026-11-26, fixed in 1.61.1: "Forged tool approvals in imported sessions run shell commands on open"). <https://github.com/aaif-goose/goose/security/advisories/GHSA-5pvv-4hwj-j3mj>
[^5]: NousResearch, advisory GHSA-8hwc-9vw4-p6q9 (high, 2026-12-02, fixed in 0.21.1: "Where the operator had set a sandboxed terminal backend to confine the agent's shell, this path ran on the gateway host instead, so that confinement did not apply"). <https://github.com/NousResearch/hermes-agent/security/advisories/GHSA-8hwc-9vw4-p6q9>
[^6]: earendil-works, advisory GHSA-mqxh-6gq7-558m (medium, 2026-06-08, fixed in 0.79.0: "Pi loads project-local extensions without approval"). <https://github.com/earendil-works/pi/security/advisories/GHSA-mqxh-6gq7-558m>
[^7]: Canadian AI Safety Institute (ISED), *Technical Guidelines for AI Agent Containment* ("The two main mitigations currently in place, alignment and sandboxing, have so far proven ineffective at eliminating such incidents"; cause of seven incidents out of eight: "a misconfiguration in the sandbox environment that enabled a path for agents to access and compromise hosts on the internet"; "least privilege, default deny, network isolation and defense-in-depth"; "tamper-evident logging" and "external stop"; "The model's narrated reasoning should not be treated as a reliable audit record"; proportionate human oversight, against "approval fatigue"), page modified 2026-11-30, accessed 2026-12-07. French version: *Directives techniques pour contenir les agents d'IA*. <https://ised-isde.canada.ca/site/ised/en/technical-guidelines-ai-agent-containment>
[^8]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^9]: ASD's ACSC, CISA, NSA, Canadian Centre for Cyber Security, NCSC-NZ, NCSC-UK, *Careful Adoption of Agentic AI Services* ("never granting it broad or unrestricted access, especially to sensitive data or critical systems"; "Require just-in-time credentials for high-impact or privileged actions"; human checkpoints "such as system resets, network egress or deletion of critical records"; "Ensure decisions about when human approval is required are determined by system designers or operations, not delegated to the agentic AI system"; "Isolate agents into enclaves with no write access to logs"), 2026-05-01, accessed 2026-12-07. <https://www.cyber.gc.ca/en/guidance/careful-adoption-agentic-ai>
[^10]: OWASP GenAI Security Project, *OWASP Top 10 for Agentic Applications for 2026*, 2025-12-09. <https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/>
[^11]: NousResearch, *hermes-agent* — `SECURITY.md` ("The only security boundary against an adversarial LLM is the operating system"), accessed 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/SECURITY.md>
[^12]: OpenAI, *Agent approvals & security* ("By default, the agent runs with network access turned off"; `[sandbox_workspace_write] network_access = true` to open it), accessed 2026-12-07. <https://developers.openai.com/codex/agent-approvals-security>
[^13]: OpenClaw Docs, *Sandbox images and setup* ("By default, local container sandboxes run with **no network**"; `agents.defaults.sandbox.docker.network`) and *Sandboxing* ("Sandboxing is off by default"), accessed 2026-12-07. <https://docs.openclaw.ai/gateway/sandboxing/images-and-setup>
[^14]: Hermes Agent, *Configuration* (`terminal.docker_network`, "default `true`", `false` starts the container with `--network=none`; `docker_forward_env: []`, "Explicit allowlist only; empty keeps secrets out of the container"), accessed 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/configuration.md>
[^15]: aaif-goose, *goose* — `SECURITY.md` ("Use a dedicated virtual machine or container (Docker/Kubernetes) with limited privileged capabilities"), accessed 2026-12-07. <https://github.com/aaif-goose/goose/blob/main/SECURITY.md>
[^16]: Docker Docs, *docker network create* — "Network internal mode (--internal)" ("Containers on an internal network may communicate between each other, but not with any other network"; "Communication with the gateway IP address (and thus appropriately configured host services) is possible"), accessed 2026-12-07. <https://docs.docker.com/reference/cli/docker/network/create/>
[^17]: anthropic-experimental, *sandbox-runtime* (Apache-2.0, v0.0.83 of 2026-11-13: "By default, all network access is denied. You must explicitly allow domains"), accessed 2026-12-07. <https://github.com/anthropic-experimental/sandbox-runtime>
[^18]: OWASP, *Secrets Management Cheat Sheet* ("Issue ephemeral, dynamic credentials with short time-to-live (TTL) leases"), accessed 2026-12-07. <https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html>
[^19]: Model Context Protocol, *Security Best Practices* (local servers: "Arbitrary code execution. Attackers can execute any command with MCP client privileges"; one-click configuration: "it MUST implement proper consent mechanisms prior to executing commands") and *Tools* ("clients MUST consider tool annotations to be untrusted unless they come from trusted servers"), revision 2026-07-28, accessed 2026-12-07. <https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices> · <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>
[^20]: Agent Skills, *Overview* ("originally developed by Anthropic, released as an open standard") and *Adding skills support* (load a project's skills only if it is marked as trusted: "This prevents untrusted repositories from silently injecting instructions into the agent's context"), accessed 2026-12-07. <https://agentskills.io/client-implementation/adding-skills-support>
[^21]: AGENTS.md ("A simple, open format for guiding coding agents, used by over 60k open-source projects"; "stewarded by the Agentic AI Foundation under the Linux Foundation"; test commands run: "Yes—if you list them"), accessed 2026-12-07. <https://agents.md>

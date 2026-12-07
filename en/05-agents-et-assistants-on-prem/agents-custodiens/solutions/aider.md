---
title: "Aider"
description: Terminal-first, open-source, model-agnostic code agent capable of working directly with Ollama.
sidebar:
  order: 2
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 🔍 Quick overview

Aider is a command-line programming agent. It modifies local files, understands a repository via a repo map, uses Git, and can connect to many LLMs, including local models via Ollama[^1][^2].

> [!tip] Sovereignty verdict
> **✅ Sovereign, but frozen**: a strong candidate if Aider is configured with local Ollama/vLLM, analytics disabled, and a sufficiently capable code model — bearing in mind that the project has had no commit since May 2026 (see Maturity).

## 💡 Why this project interests us

Aider fits the minimal custodian agent well: terminal, Git, local files, configurable model, no heavy UI.

For a Markdown vault, it can reread pages, apply fixes, create commits on a branch, and leave validation to a human.

## ✅ Strengths

- Open-source, simple CLI.
- Works with cloud or local models.
- Documented Ollama support[^2].
- No Aider intermediary server: requests go to the configured provider[^3].
- Opt-in analytics (Aider asks a random subset of users for consent), permanently disableable with `aider --analytics-disable`, no code, prompts, or keys per the docs[^4].

## ⚠️ Limitations and risks

- Quality depends heavily on the local model: sovereign does not mean competent.
- Weak local models can break edit format, miss precise replacements, or loop on a fix.
- A 7B/8B generalist is too fragile to modify files: aim at least at a **coder** 14B class model, preferably 24–32B or more (sizing table in the [[05-agents-et-assistants-on-prem/agents-custodiens/recommandation-architecture-cible|target architecture]]).
- Ollama silently truncates beyond its window (as of Q4 2026, 4,096 tokens by default below 24 GiB of VRAM, 32k or 256k above); Aider sets `num_ctx` itself, but the docs recommend running `OLLAMA_CONTEXT_LENGTH=8192 ollama serve` or setting `num_ctx` in `.aider.model.settings.yml`[^2].
- If a cloud provider is used, code goes to that provider.
- Commands and allowed files must be controlled carefully.

## 🔒 Sovereignty and privacy

- **Data:** stays local except what is sent to the configured LLM.
- **Model:** local possible via Ollama.
- **Memory:** session context + local Git.
- **Telemetry:** analytics disableable; must not include code/prompts per docs.
- **100% offline mode:** yes with a pre-downloaded local model.
- **Verdict:** ✅ native sovereign if configured locally.

## 🔗 Possible integration in this vault

Aider remains the simplest candidate for a first sovereign trial, provided you accept a tool frozen since May 2026 (durable alternative: see Maturity):

- `aider --model ollama_chat/<recent coder model>` (model choice: [[05-agents-et-assistants-on-prem/agents-custodiens/recommandation-architecture-cible|target architecture]]); since Aider no longer knows the models released after May 2026, ignore its "model warnings" after manually checking the context window[^2];
- dedicated branch;
- vault plan/rules in context;
- final Markdown report.

## 📊 Project maturity

Mature project (Apache-2.0, about 50,000 GitHub stars) specialized in code editing, but **effectively frozen as of Q4 2026**: no commit since 2026-05-22, last release v0.86.0 (2025-08-09) and last PyPI publication 0.86.2 (2026-02-12), with no announcement from the maintainers[^1][^5]. It remains narrower than OpenHands and much simpler to operate, but new models are no longer referenced and no security fix is to be expected: use it knowingly, with a replacement plan.

For a durable target, prefer a maintained, model-agnostic agent such as [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands|OpenHands]] (SDK or Agent Canvas, MIT license; its CLI is no longer actively maintained), whose documentation covers local models via Ollama, vLLM or SGLang[^6]. If Aider does not resume, the other maintained model-agnostic candidates as of Q4 2026 are, to be evaluated, Goose (Apache-2.0, created by Block, now part of the Agentic AI Foundation of the Linux Foundation) and Cline (Apache-2.0, CLI 3.x), both on weekly releases. Goose's README says it loads local models without a separate server; neither has been tried with a local model in this vault[^7].

## 🔗 See also

- [[00-lexique/autonomous-agent|Autonomous agent]] · [[00-lexique/appel-outils|Tool calling]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands|OpenHands]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/cursor-cli|Cursor CLI]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|HITL Workflow]] · [[05-agents-et-assistants-on-prem/agents-custodiens/github-branches-pr-notifications|Branches & PR]]
- [[04-blueprints/scenario-a-dev-lab|Scenario A]]

## 📚 Sources

[^1]: Aider GitHub README. <https://github.com/Aider-AI/aider>
[^2]: Aider Docs, *Ollama* (`num_ctx` set by Aider, `OLLAMA_CONTEXT_LENGTH=8192` recommended), read on 2026-10-09. <https://aider.chat/docs/llms/ollama.html>
[^3]: Aider GitHub issue #3627 — clarifications on data/code and absence of Aider server. <https://github.com/Aider-AI/aider/issues/3627>
[^4]: Aider Docs, *Analytics* (opt-in offered to a random subset of users, `--analytics-disable` permanent), read on 2026-10-09. <https://aider.chat/docs/more/analytics.html>
[^5]: PyPI, *aider-chat* (last publication 0.86.2 on 2026-02-12), accessed 2026-10-09. <https://pypi.org/project/aider-chat/>
[^6]: OpenHands Docs, *Local LLMs* (LM Studio, Ollama, vLLM, SGLang), updated 2026-05-21. <https://docs.openhands.dev/openhands/usage/llms/local-llms>
[^7]: Goose, *README* ("goose is part of the Agentic AI Foundation (AAIF) at the Linux Foundation"; local models loaded without a separate inference server) and *Releases* (v1.62.0 of 2026-12-04, Apache-2.0; the old address `block/goose` redirects to `aaif-goose/goose`); Cline, *Releases* (CLI v3.0.76 and extension v4.1.28 of 2026-11-26, Apache-2.0), accessed 2026-12-07. <https://github.com/aaif-goose/goose> · <https://github.com/aaif-goose/goose/releases> · <https://github.com/cline/cline/releases>

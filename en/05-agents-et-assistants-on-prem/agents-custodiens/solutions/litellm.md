---
title: "LiteLLM"
description: OpenAI-compatible gateway to route agents and applications to Ollama, vLLM, cloud providers or internal models.
sidebar:
  order: 4
last_modified: "2026-12-13"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
prerequisites:
  - "00-lexique/litellm"
  - "05-agents-et-assistants-on-prem/agents-custodiens/briques-autour-de-l-agent"
---

> [!tip] In brief
> LiteLLM is a switch between your applications and your AIs: a single address, and you decide whether each request goes to a machine on your side or to an online service. It is useful to a team, pointless for a single tool linked to a single server. Because it holds all the keys, it attracts attacks: several of its flaws were exploited in 2026. Only install it if someone updates it every month.

> [!warning] Verdict: ✅ sovereign if everything stays local and up to date
> Pick it to mix local and online models, or to give each team its own key and budget; for one agent and one server, Ollama is enough. Version 1.112.2 at the minimum, or 1.108.25 if you stay on the 1.108 line without JWT login or SSO. The core is under the MIT license, the `enterprise/` folder under a commercial license[^1].

## ✅ Strengths

- **A single interface for all models.** The agent speaks OpenAI's format, and LiteLLM passes it on to more than 100 providers, local or online[^2]. You change model without rewriting the agent.
- **A ready-to-use team gateway**: virtual keys, spend tracking, guardrails, load balancing and an admin dashboard[^2].
- **A smooth migration.** You can keep an online service as a fallback and move to local model by model, without touching the applications.

## ⚠️ Limits and risks

- **One update a month, at the minimum.** Only the four most recent minor lines are maintained, at a rate of about one per week: a frozen version becomes vulnerable within a month[^3].
- **All the keys in one place.** Two flaws in autumn 2026 let anyone read the proxy's environment variables, including its master key; one of them without even logging in, on installations under an Enterprise license[^4]. To configure: load `LITELLM_MASTER_KEY` from a secrets manager rather than from the environment.
- **JWT or SSO login.** If your directory lets users choose their e-mail address, one of them can log in to another's account. Fixed only from 1.111.0; until then, only accept addresses assigned and verified by the administrator and, with JWT, remove `user_email_jwt_field`[^5].
- **The built-in MCP gateway.** Two of the exploited flaws went through it (CVE-2026-42271, CVE-2026-59822)[^6]. Do not expose these addresses if you do not use it.
- **The pip installation.** In March 2026, two malicious versions on PyPI (1.82.7 and 1.82.8) stole the machine's secrets; the official Docker image was not affected[^7]. Prefer that image, pinned, or dependencies pinned by hash; if one of these versions was installed, change all the secrets the proxy held.
- **Security advisories.** No published advisory without a fix as of 12 December 2026, but 31 advisories over the year, 5 of them critical, and four flaws in CISA's catalog of exploited flaws[^6]. The most recent (5 December, high severity) let anyone holding a key make the proxy query servers on the internal network, and read their responses. It is fixed in 1.108.25 and in 1.112.2; lines 1.109 to 1.111 have no fix. While waiting to update, block `/v1beta/agents` at the reverse proxy[^8].

## 🔒 Sovereignty and privacy

- **Data**: it passes through the proxy, and goes online as soon as a rule or a fallback leads there: LiteLLM is not a model. To configure: only register local models, and limit the proxy's outbound traffic to the intended addresses.
- **Model**: local with [[00-lexique/ollama|Ollama]] or [[00-lexique/vllm|vLLM]][^9], online with a cloud provider.
- **Memory**: none, apart from the logs.
- **Logs**: questions and answers go to an observability tool if one is connected. To configure: `turn_off_message_logging: True`[^10], and keep the content in encrypted local logs ([[06-mise-en-oeuvre/local-inference-security|Local inference security]]).
- **Offline**: yes, with local models.

## 🔗 See also

[[06-mise-en-oeuvre/monitoring-inference-stack|📊 Monitoring]] · [[04-blueprints/scenario-b-sme-appliance|Scenario B]] · [[04-blueprints/scenario-d-datacenter|Scenario D]]

## 📚 Sources

[^1]: BerriAI, *litellm*, `LICENSE`, accessed 2026-12-12. <https://github.com/BerriAI/litellm>
[^2]: BerriAI, *litellm*, README (“a single, unified interface to call 100+ LLM providers”; “virtual keys, spend tracking, guardrails, load balancing, and an admin dashboard”), accessed 2026-12-13. <https://github.com/BerriAI/litellm>
[^3]: LiteLLM, *Version support* (“LiteLLM will only actively support the four most recent stable minor lines”), 2026-06-20. <https://docs.litellm.ai/blog/version-support>
[^4]: BerriAI, advisories GHSA-w4c7-34wj-hqm8 (critical, CVSS 10.0, 2026-10-27, Enterprise license) and GHSA-2rwg-2wh4-7c4f (high, 2026-11-12, `azure/` models). <https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8> · <https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f>
[^5]: BerriAI, advisory GHSA-w5h5-479w-p5hx (high, CVE-2026-93355), 2026-11-24. <https://github.com/BerriAI/litellm/security/advisories/GHSA-w5h5-479w-p5hx>
[^6]: CISA, *Known Exploited Vulnerabilities Catalog* (CVE-2026-40217, CVE-2026-42208, CVE-2026-42271, CVE-2026-59822), catalog of 2026-12-11. <https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json>
[^7]: BerriAI, *Issue #24518*, 2026-03-24. <https://github.com/BerriAI/litellm/issues/24518>
[^8]: BerriAI, advisory GHSA-mr5r-2ffj-28wp (high, CVSS 8.8, 2026-12-05) and advisory list, accessed 2026-12-12. <https://github.com/BerriAI/litellm/security/advisories/GHSA-mr5r-2ffj-28wp> · <https://github.com/BerriAI/litellm/security/advisories>
[^9]: LiteLLM Docs, *Proxy server*, accessed 2026-12-12. <https://docs.litellm.ai/docs/proxy_server>
[^10]: LiteLLM Docs, *Logging*, “Redact Messages, Response Content” section, accessed 2026-12-12. <https://docs.litellm.ai/docs/proxy/logging>

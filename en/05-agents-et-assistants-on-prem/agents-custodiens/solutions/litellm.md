---
title: "LiteLLM"
description: OpenAI-compatible gateway to route agents and applications to Ollama, vLLM, cloud providers or internal models.
sidebar:
  order: 4
last_modified: "2026-12-12"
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
> Pick it to mix local and online models, or to give each team its own key and budget; for one agent and one server, Ollama is enough. The core is under the MIT license, the `enterprise/` folder under a commercial license[^1].
>
> **Local model**: [[00-lexique/ollama|Ollama]] and [[00-lexique/vllm|vLLM]][^2].
>
> **Version**: 1.112.2 at the minimum, or 1.108.25 if you stay on the 1.108 line without JWT login or SSO. Only the four most recent minor lines are maintained, at a rate of about one per week: a frozen version becomes vulnerable within a month[^3].

## 📤 What leaves the machine

- **What your rules send there.** LiteLLM is not a model: a request goes online as soon as a rule or a fallback leads there. To configure: only register local models, and limit the proxy's outbound traffic to the intended addresses.
- **Questions and answers, through the logs** sent to an observability tool. To configure: `turn_off_message_logging: True`[^4], and keep the content in encrypted local logs ([[06-mise-en-oeuvre/local-inference-security|Local inference security]]).

## ⚠️ Pitfalls

- **All the keys in one place.** Two flaws in autumn 2026 let anyone read the proxy's environment variables, including its master key; one of them without even logging in, on installations under an Enterprise license[^5]. Load `LITELLM_MASTER_KEY` from a secrets manager rather than from the environment.
- **JWT or SSO login.** If your directory lets users choose their e-mail address, one of them can log in to another's account. Fixed only from 1.111.0; until then, only accept addresses assigned and verified by the administrator and, with JWT, remove `user_email_jwt_field`[^6].
- **The built-in MCP gateway.** Two of the exploited flaws went through it (CVE-2026-42271, CVE-2026-59822)[^7]: do not expose these addresses if you do not use it.
- **The pip installation.** In March 2026, two malicious versions on PyPI (1.82.7 and 1.82.8) stole the machine's secrets; the official Docker image was not affected[^8]. Prefer that image, pinned, or dependencies pinned by hash; if one of these versions was installed, change all the secrets the proxy held.

## 🛡️ Security advisories

No published advisory without a fix as of 12 December 2026, but 31 advisories over the year, 5 of them critical, and four flaws in CISA's catalog of exploited flaws[^7]. The most recent (5 December, high severity) let anyone holding a key make the proxy query servers on the internal network, and read their responses. It is fixed in 1.108.25 and in 1.112.2; lines 1.109 to 1.111 have no fix. While waiting to update, block `/v1beta/agents` at the reverse proxy[^9].

## 🔗 See also

[[06-mise-en-oeuvre/monitoring-inference-stack|📊 Monitoring]] · [[04-blueprints/scenario-b-sme-appliance|Scenario B]] · [[04-blueprints/scenario-d-datacenter|Scenario D]]

## 📚 Sources

[^1]: BerriAI, *litellm*, `LICENSE`, accessed 2026-12-12. <https://github.com/BerriAI/litellm>
[^2]: LiteLLM Docs, *Proxy server*, accessed 2026-12-12. <https://docs.litellm.ai/docs/proxy_server>
[^3]: LiteLLM, *Version support* (“LiteLLM will only actively support the four most recent stable minor lines”), 2026-06-20. <https://docs.litellm.ai/blog/version-support>
[^4]: LiteLLM Docs, *Logging*, “Redact Messages, Response Content” section, accessed 2026-12-12. <https://docs.litellm.ai/docs/proxy/logging>
[^5]: BerriAI, advisories GHSA-w4c7-34wj-hqm8 (critical, CVSS 10.0, 2026-10-27, Enterprise license) and GHSA-2rwg-2wh4-7c4f (high, 2026-11-12, `azure/` models). <https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8> · <https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f>
[^6]: BerriAI, advisory GHSA-w5h5-479w-p5hx (high, CVE-2026-93355), 2026-11-24. <https://github.com/BerriAI/litellm/security/advisories/GHSA-w5h5-479w-p5hx>
[^7]: CISA, *Known Exploited Vulnerabilities Catalog* (CVE-2026-40217, CVE-2026-42208, CVE-2026-42271, CVE-2026-59822), catalog of 2026-12-11. <https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json>
[^8]: BerriAI, *Issue #24518*, 2026-03-24. <https://github.com/BerriAI/litellm/issues/24518>
[^9]: BerriAI, advisory GHSA-mr5r-2ffj-28wp (high, CVSS 8.8, 2026-12-05) and advisory list, accessed 2026-12-12. <https://github.com/BerriAI/litellm/security/advisories/GHSA-mr5r-2ffj-28wp> · <https://github.com/BerriAI/litellm/security/advisories>

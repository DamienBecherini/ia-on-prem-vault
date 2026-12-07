---
title: "LiteLLM"
description: OpenAI-compatible gateway to route agents and applications to Ollama, vLLM, cloud providers, or internal models.
sidebar:
  order: 4
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 🔍 Quick overview

LiteLLM is an open-source proxy/gateway (MIT-licensed core, `enterprise/` features under a commercial license) that exposes an OpenAI-compatible interface to 100+ providers in Q4 2026: Ollama, vLLM, OpenAI, Anthropic, Azure, Bedrock, Vertex AI, Hugging Face, and others[^1].

## 💡 Why this project interests us

For a custodian agent, LiteLLM serves as a **model abstraction layer**. The agent speaks OpenAI-compatible; the operator decides whether the request goes to local Ollama, vLLM, or a cloud provider.

This avoids rewriting the agent on every model change.

## ✅ Strengths

- Unified API for local and cloud models[^1].
- Documented Ollama/vLLM support[^1][^2].
- Central proxy with virtual keys, routing, costs, logs, and guardrails.
- Useful for gradual cloud → local migration.

## ⚠️ Limitations and risks

- Not a model: it routes to backends.
- Bad config = leak to cloud.
- Logging/observability can capture prompts/responses if enabled without care[^3].
- Adds a critical layer to secure: in 2026 LiteLLM suffered a series of exploited vulnerabilities, including four listed in CISA's KEV catalog (CVE-2026-40217, CVE-2026-42208, CVE-2026-42271, CVE-2026-59822, all fixed from 1.84.0 onwards) and a critical privilege escalation (GHSA-7hp6-4w63-5g45, CVSS 9.9, an `internal_user` becomes `proxy_admin` and then executes commands on the host; fixed in 1.100.4 / 1.101.3 / 1.102.2 / 1.103.1). As of Q4 2026, never deploy a version earlier than 1.84.0. Version 1.100.4 fixes the September escalation, but the critical advisory of 2026-10-27 only patches the 1.103 to 1.106 lines (1.103.10 / 1.104.8 / 1.105.6 / 1.106.5), and the advisory of 2026-11-12 (GHSA-2rwg-2wh4-7c4f, high severity, CVSS 7.7: on a proxy serving at least one `azure/` or `azure_ai/` model without `AZURE_API_KEY` or `AZURE_OPENAI_API_KEY` set, an authenticated user reads the proxy's environment variables, including `LITELLM_MASTER_KEY`) is only fixed in 1.106.9 / 1.108.6 / 1.109.1, with the 1.107 line having no fix; until you update, block its Entra ID parameters (tenant_id, client_id, client_secret, azure_username, azure_password, azure_scope) at the reverse proxy[^10]. As of Q4 2026, target at least 1.106.12 / 1.108.13 / 1.109.3 / 1.110.2 depending on the line (on the 1.106 line, three advisories of 2026-11-23 are only fixed from 1.108.0 onwards: enable general_settings.enforce_fallback_model_access: true and block GET /spend/tags and GET /global/activity/cache_hits at the reverse proxy, or move to 1.108.13)[^11], and 1.111.0 if the proxy authenticates via JWT or SSO against an IdP that lets users choose their email address (GHSA-w5h5-479w-p5hx, high severity, advisory of 2026-11-24: the email fallback links the sign-in to another user's account, with their role, keys, and teams; only 1.111.0 is fixed); until you update, only issue addresses assigned and verified by the administrator and, with JWT, remove the `user_email_jwt_field` mapping[^12]. This is imperative with an Enterprise license (GHSA-w4c7-34wj-hqm8, CVSS 10.0: an unauthenticated request makes the proxy read a local file, for example `/proc/self/environ`, and exposes `LITELLM_MASTER_KEY` and the providers' keys; open-source deployments without a license are not affected). In all cases, restrict the proxy's outbound network access to the providers' endpoints and load the master key from a secrets manager rather than from the process environment[^4][^5][^9].
- Version discipline: since 2026-06-29, only the four most recent stable minor lines receive patches (one minor per week, so roughly one month of coverage per line) — plan at least a monthly update; a frozen version is a vulnerable version[^6].
- Supply chain: in March 2026, two PyPI releases (1.82.7 and 1.82.8) published by an attacker stole the host machine's secrets; the official Docker image was not affected[^7]. Install from the pinned official image or with hash-pinned dependencies, and rotate every secret held by the proxy if a compromised version was installed.
- MCP surface: the proxy also embeds an MCP gateway; two of its vulnerabilities were exploited in 2026 (CVE-2026-42271, CVE-2026-59822). If the custodian agent does not use MCP through LiteLLM, do not expose these endpoints[^4].

## 🔒 Sovereignty and privacy

- **Data:** transit through the proxy; destination per backend.
- **Model:** local if local Ollama/vLLM backend; cloud if cloud provider.
- **Memory:** not application memory, except logs/observability.
- **Telemetry/logging:** configurable; disable message logging to third-party observability tools for sensitive data[^3], and keep request content in encrypted local logs with restricted access (see [[06-mise-en-oeuvre/local-inference-security|Local inference security]]).
- **100% offline mode:** yes with local backends.
- **Verdict:** ✅ sovereign if configured local-only; ⚠️ otherwise.

## 🔗 Possible integration in this vault

LiteLLM is the target layer between:

- OpenHands / Agent Canvas, or an open coding agent (see the [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|comparison]]);
- Ollama/vLLM;
- routing policies;
- local logs;
- optional cloud fallback.

## 📊 Project maturity

Very widely used as a gateway (over 60,000 GitHub stars as of Q4 2026[^1]), LiteLLM publishes one minor line per week (1.112.2 on 2026-12-04[^8]) and, since 2026-06-29, only patches the four most recent stable minor lines: each line receives roughly one month of fixes[^6]. Freezing a version is therefore not a viable strategy: plan at least a monthly update, follow the GitHub advisories feed, and version/audit configuration, secrets, logs, and routing rules.

## 🔗 See also

- [[05-agents-et-assistants-on-prem/agents-custodiens/briques-autour-de-l-agent|🧱 Bricks around the agent]]: when a gateway is unnecessary (Ollama alone), llama-swap, Bifrost
- [[00-lexique/litellm|LiteLLM]] · [[00-lexique/vllm|vLLM]] · [[00-lexique/ollama|Ollama]]
- [[06-mise-en-oeuvre/local-inference-security|🔐 Inference security]] · [[06-mise-en-oeuvre/monitoring-inference-stack|📊 Monitoring]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands|OpenHands]] — full agent orchestration
- [[04-blueprints/scenario-d-datacenter|Scenario D]]

## 📚 Sources

[^1]: LiteLLM GitHub README ("100+ LLM providers") and LICENSE (MIT, except `enterprise/` under `enterprise/LICENSE`), read on 2026-10-09. <https://github.com/BerriAI/litellm>
[^2]: LiteLLM Proxy docs — local proxy, Ollama, vLLM. <https://docs.litellm.ai/docs/proxy_server>
[^3]: LiteLLM Docs, *Logging* — callbacks, OpenTelemetry, `turn_off_message_logging`. <https://docs.litellm.ai/docs/proxy/logging>
[^4]: CISA, *Known Exploited Vulnerabilities Catalog* (JSON feed; LiteLLM entries CVE-2026-42208 added 2026-05-08, CVE-2026-42271 on 2026-06-08, CVE-2026-59822 on 2026-09-02, CVE-2026-40217 on 2026-11-18: sandbox escape in `/guardrails/test_custom_code`, advisory GHSA-wxxx-gvqv-xp7p, fixed in 1.83.10), catalog dated 2026-12-04. <https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json>
[^5]: BerriAI, *GHSA-7hp6-4w63-5g45* (LiteLLM advisory, `internal_user` → `proxy_admin` → command execution on the host, CVSS 9.9, versions 1.91.0 → < 1.100.4, fixed in 1.100.4 / 1.101.3 / 1.102.2 / 1.103.1), 2026-09-30. <https://github.com/BerriAI/litellm/security/advisories/GHSA-7hp6-4w63-5g45>
[^6]: LiteLLM, *Version Support Policy* (blog: from 2026-06-29, only the four most recent stable minor lines receive patches), 2026-06-20. <https://docs.litellm.ai/blog/version-support>
[^7]: BerriAI, *Issue #24518* (PyPI releases 1.82.7 and 1.82.8 published outside CI by an attacker, host secret theft; proxy Docker image not affected), 2026-03-24. <https://github.com/BerriAI/litellm/issues/24518>
[^8]: BerriAI, *LiteLLM Releases* (v1.112.2 published on 2026-12-04, cadence of one minor line per week), accessed 2026-12-07. <https://github.com/BerriAI/litellm/releases>
[^9]: BerriAI, *GHSA-w4c7-34wj-hqm8* (critical LiteLLM advisory, CVSS 10.0: unauthenticated file read on a proxy under an Enterprise license, exposing `LITELLM_MASTER_KEY` and the providers' keys; affected versions < 1.103.10 / < 1.104.8 / < 1.105.6 / < 1.106.5, fixed in 1.103.10 / 1.104.8 / 1.105.6 / 1.106.5; open source without a license not affected; recommendations: master key in a secrets manager, distinct `LITELLM_SALT_KEY`, outbound network access limited to the providers), 2026-10-27. <https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8>
[^10]: BerriAI, *GHSA-2rwg-2wh4-7c4f* (LiteLLM advisory, high severity: secret exfiltration by an authenticated user via the Entra ID parameters of an `azure/` or `azure_ai/` model, when `AZURE_API_KEY` and `AZURE_OPENAI_API_KEY` are not set; fixed in 1.106.9 / 1.108.6 / 1.109.1; workaround: block the six parameters at the reverse proxy), 2026-11-12. <https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f>
[^11]: BerriAI, *GHSA-4xm2-x5g5-wc8q* (fixed in 1.106.12 / 1.108.13 / 1.109.3 / 1.110.2), 2026-11-20 · *GHSA-wpm4-hgr2-xjwr* (fallbacks to unauthorized models, fixed in 1.108.0; 1.100.0 to 1.106.x protected only with `enforce_fallback_model_access: true`), *GHSA-fjxr-j47c-4x2x* (`/spend/tags`) and *GHSA-2364-6whj-g7vx* (`/global/activity/cache_hits`), fixed in 1.108.0, 2026-11-23. <https://github.com/BerriAI/litellm/security/advisories/GHSA-4xm2-x5g5-wc8q> · <https://github.com/BerriAI/litellm/security/advisories/GHSA-wpm4-hgr2-xjwr> · <https://github.com/BerriAI/litellm/security/advisories/GHSA-fjxr-j47c-4x2x> · <https://github.com/BerriAI/litellm/security/advisories/GHSA-2364-6whj-g7vx>
[^12]: BerriAI, *GHSA-w5h5-479w-p5hx* / CVE-2026-93355 (LiteLLM advisory, high severity: the email fallback for JWT and SSO sign-ins can link a sign-in to another user's account when the IdP lets users choose the address; versions < 1.111.0, fixed in 1.111.0; workaround: addresses assigned and verified by the administrator, removal of `user_email_jwt_field` with JWT; only set `LITELLM_EMAIL_FALLBACK_LINKS_ANY_USER=true` with such addresses), 2026-11-24. <https://github.com/BerriAI/litellm/security/advisories/GHSA-w5h5-479w-p5hx>

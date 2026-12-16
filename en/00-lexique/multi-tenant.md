---
title: "🏢 Multi-tenant"
description: "AI SaaS architecture where a single infrastructure serves multiple isolated organizations, with inter-tenant leakage risk in RAG."
aliases:
  - Multi-locataire
  - Multitenancy
tags:
  - lexique
  - architecture
  - security
sidebar:
  order: 39
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
---

## 📝 Short definition

In AI SaaS architecture, **multi-tenant** (*multi-locataire*) refers to deploying a single infrastructure — inference server, vector database, [[00-lexique/embedding|embedding]] pipeline — that simultaneously serves multiple independent organizations (*tenants*), with strict data isolation between them.

## 📖 Detailed definition

The central risk of a multi-tenant [[00-lexique/rag|RAG]] system: embeddings or documents from Tenant A are accidentally returned in response to a query from Tenant B. OWASP classifies this type of flaw under **LLM08:2025 Vector and Embedding Weaknesses**, now LLM09:2026, in the LLM Top 10[^1].

Isolation cannot rely solely on the application layer — a forgotten `tenant_id` filter in a query is enough to cause a leak.

## 💡 Mitigation patterns

Two common patterns, which do not protect in the same way. With PostgreSQL **Row-Level Security** and pgvector, the engine enforces the filter, even if the application forgets it[^2]. With Qdrant **payload partitioning**, in a shared collection, the application adds the filter to every search: a single omission exposes the data of all tenants[^3]. Mechanism, advantages and limits: [[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]], multi-tenant section.

## ⚠️ Common pitfalls

- Believing one vector collection per tenant is enough without controlling shared API keys.
- Forgetting to also isolate indexing pipelines: a worker that indexes the wrong corpus contaminates the entire database.
- Neglecting non-regression tests on isolation with every schema or query change.
- Forgetting that the shared inference engine is also a common point of failure: in 2026, several vLLM advisories showed that a single request from one tenant could bring the engine down for everyone, hence an up-to-date version (≥ 0.35.0 as of Q4 2026, see [[06-mise-en-oeuvre/local-inference-security|Local inference security]]) and per-tenant quotas at the gateway[^4].

## 📚 To go deeper

1. [[06-mise-en-oeuvre/local-inference-security|🔒 Local inference security]] — LLM08:2025 (LLM09:2026) OWASP

## 🔗 See also

- [[00-lexique/rag|RAG]]
- [[00-lexique/vectordb|Vector database]]
- [[00-lexique/embedding|Embedding]]
- [[00-lexique/ai-glossary|📖 AI Glossary]]

[^1]: OWASP GenAI Security Project, *LLM Top 10 for LLM Applications (2025)*. <https://genai.owasp.org/llm-top-10/>
[^2]: Crunchy Data, *Row Level Security for Tenants in Postgres*. <https://www.crunchydata.com/blog/row-level-security-for-tenants-in-postgres>
[^3]: Qdrant, *Multitenancy*. <https://qdrant.tech/documentation/manage-data/multitenancy/>
[^4]: vLLM, advisories *GHSA-rhcx-5729-88vg* and *GHSA-gx7p-2j49-hfq4*, 6–9 October 2026 · *GHSA-q9v9-qpjp-fc24*, 2 November 2026 · *GHSA-xgh8-qwjh-q853*, 18 November 2026 · *GHSA-6gwm-4grm-wq99*, 8 December 2026. <https://github.com/vllm-project/vllm/security/advisories/GHSA-6gwm-4grm-wq99> · <https://github.com/vllm-project/vllm/security/advisories/GHSA-rhcx-5729-88vg> · <https://github.com/vllm-project/vllm/security/advisories/GHSA-gx7p-2j49-hfq4> · <https://github.com/vllm-project/vllm/security/advisories/GHSA-q9v9-qpjp-fc24> · <https://github.com/vllm-project/vllm/security/advisories/GHSA-xgh8-qwjh-q853>

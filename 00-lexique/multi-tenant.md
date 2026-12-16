---
title: "🏢 Multi-tenant"
description: "Architecture SaaS IA où une même infrastructure sert plusieurs organisations isolées, avec risque de fuite inter-tenant en RAG."
aliases:
  - Multi-locataire
  - Multitenancy
tags:
  - lexique
  - architecture
  - sécurité
sidebar:
  order: 39
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
---

## 📝 Définition courte

En architecture SaaS IA, le **multi-tenant** (*multi-locataire*) désigne le déploiement d'une infrastructure unique — serveur d'inférence, base vectorielle, pipeline d'[[00-lexique/embedding|embedding]] — qui sert simultanément plusieurs organisations (*tenants*) indépendantes, avec isolation stricte des données entre elles.

## 📖 Définition détaillée

Le risque central d'un système [[00-lexique/rag|RAG]] multi-tenant : des embeddings ou documents du Tenant A sont accidentellement retournés en réponse à une requête du Tenant B. OWASP classe ce type de faille sous **LLM08:2025 Vector and Embedding Weaknesses**, devenu LLM09:2026, dans le LLM Top 10[^1].

L'isolation ne peut pas reposer uniquement sur la couche applicative — un filtre `tenant_id` oublié dans une requête suffit à provoquer une fuite.

## 💡 Patterns de mitigation

Deux patterns courants, qui ne protègent pas de la même façon. Avec la **Row-Level Security** de PostgreSQL et pgvector, c'est le moteur qui applique le filtre, même si l'application l'oublie[^2]. Avec le **partitionnement par payload** de Qdrant, dans une collection partagée, c'est l'application qui ajoute le filtre à chaque recherche : un seul oubli montre les données de tous les locataires[^3]. Mécanisme, avantages et limites : [[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]], section multi-locataire.

## ⚠️ Pièges fréquents

- Croire qu'une collection vectorielle par tenant suffit sans contrôler les clés d'API partagées.
- Oublier d'isoler aussi les pipelines d'indexation : un worker qui indexe le mauvais corpus contamine toute la base.
- Négliger les tests de non-régression sur l'isolation à chaque changement de schéma ou de requête.
- Oublier que le moteur d'inférence partagé est aussi un point de défaillance commun : en 2026, plusieurs avis vLLM ont montré qu'une seule requête d'un tenant pouvait faire tomber le moteur pour tous, d'où une version à jour (≥ 0.35.0 au T4 2026, voir [[06-mise-en-oeuvre/local-inference-security|Sécurité de l'inférence locale]]) et des quotas par tenant au gateway[^4].

## 📚 Pour comprendre en profondeur

1. [[06-mise-en-oeuvre/local-inference-security|🔒 Sécurité de l'inférence locale]] — LLM08:2025 (LLM09:2026) OWASP

## 🔗 Voir aussi

- [[00-lexique/rag|RAG]]
- [[00-lexique/vectordb|Base de données vectorielle]]
- [[00-lexique/embedding|Embedding]]
- [[00-lexique/ai-glossary|📖 Glossaire IA]]

[^1]: OWASP GenAI Security Project, *LLM Top 10 for LLM Applications (2025)*. <https://genai.owasp.org/llm-top-10/>
[^2]: Crunchy Data, *Row Level Security for Tenants in Postgres*. <https://www.crunchydata.com/blog/row-level-security-for-tenants-in-postgres>
[^3]: Qdrant, *Multitenancy*. <https://qdrant.tech/documentation/manage-data/multitenancy/>
[^4]: vLLM, advisories *GHSA-rhcx-5729-88vg* et *GHSA-gx7p-2j49-hfq4*, 6–9 octobre 2026 · *GHSA-q9v9-qpjp-fc24*, 2 novembre 2026 · *GHSA-xgh8-qwjh-q853*, 18 novembre 2026 · *GHSA-6gwm-4grm-wq99*, 8 décembre 2026. <https://github.com/vllm-project/vllm/security/advisories/GHSA-6gwm-4grm-wq99> · <https://github.com/vllm-project/vllm/security/advisories/GHSA-rhcx-5729-88vg> · <https://github.com/vllm-project/vllm/security/advisories/GHSA-gx7p-2j49-hfq4> · <https://github.com/vllm-project/vllm/security/advisories/GHSA-q9v9-qpjp-fc24> · <https://github.com/vllm-project/vllm/security/advisories/GHSA-xgh8-qwjh-q853>

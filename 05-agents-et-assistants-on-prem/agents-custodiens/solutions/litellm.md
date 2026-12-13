---
title: "LiteLLM"
description: Gateway OpenAI-compatible pour router agents et applications vers Ollama, vLLM, cloud providers ou modèles internes.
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

> [!tip] En bref
> LiteLLM est un aiguillage entre vos applications et vos IA : une seule adresse, et vous décidez si chaque demande va vers une machine chez vous ou vers un service en ligne. C'est utile à une équipe, inutile pour un seul outil relié à un seul serveur. Comme il garde toutes les clés, il attire les attaques : plusieurs de ses failles ont été exploitées en 2026. Ne l'installez que si quelqu'un le met à jour chaque mois.

> [!warning] Verdict : ✅ souverain si tout reste local et à jour
> À choisir pour mélanger modèles locaux et en ligne, ou pour donner à chaque équipe sa clé et son budget ; pour un agent et un serveur, Ollama suffit. Version 1.112.2 au minimum, ou 1.108.25 si vous restez sur la ligne 1.108 sans connexion JWT ni SSO. Le cœur est sous licence MIT, le dossier `enterprise/` sous licence commerciale[^1].

## ✅ Points forts

- **Une seule interface pour tous les modèles.** L'agent parle le format d'OpenAI, et LiteLLM le transmet à plus de 100 fournisseurs, locaux ou en ligne[^2] : on change de modèle sans réécrire l'agent.
- **Une passerelle d'équipe prête à l'emploi** : clés virtuelles, suivi des dépenses, garde-fous, répartition de la charge et tableau d'administration[^2].
- **Une migration en douceur.** On peut garder un service en ligne en secours et passer au local modèle par modèle, sans toucher aux applications.

## ⚠️ Limites et risques

- **Une mise à jour par mois, au minimum.** Seules les quatre lignes mineures les plus récentes sont maintenues, à raison d'une par semaine environ : une version figée devient vulnérable en un mois[^3].
- **Toutes les clés au même endroit.** Deux failles de l'automne 2026 laissaient lire les variables d'environnement du proxy, dont sa clé maître ; l'une sans même se connecter, sur les installations sous licence Enterprise[^4]. À régler : charger `LITELLM_MASTER_KEY` depuis un gestionnaire de secrets plutôt que depuis l'environnement.
- **La connexion JWT ou SSO.** Si votre annuaire laisse les utilisateurs choisir leur adresse e-mail, l'un d'eux peut se connecter au compte d'un autre. Corrigé seulement à partir de la 1.111.0 ; d'ici là, n'accepter que des adresses attribuées et vérifiées par l'administrateur et, en JWT, retirer `user_email_jwt_field`[^5].
- **La passerelle MCP intégrée.** Deux des failles exploitées passaient par elle (CVE-2026-42271, CVE-2026-59822)[^6] : ne pas exposer ces adresses si vous ne vous en servez pas.
- **L'installation par pip.** En mars 2026, deux versions piégées sur PyPI (1.82.7 et 1.82.8) volaient les secrets de la machine ; l'image Docker officielle n'était pas touchée[^7]. Préférer cette image, épinglée, ou des dépendances épinglées par hash ; si l'une de ces versions a été installée, changer tous les secrets que détenait le proxy.
- **Avis de sécurité.** Aucun avis publié sans correctif au 12 décembre 2026, mais 31 avis dans l'année, dont 5 critiques, et quatre failles au catalogue des failles exploitées de la CISA[^6]. Le plus récent (5 décembre, gravité haute) laissait tout porteur d'une clé faire interroger par le proxy des serveurs du réseau interne, et lire leurs réponses. Il est corrigé en 1.108.25 et en 1.112.2 ; les lignes 1.109 à 1.111 n'ont pas de correctif. En attendant de mettre à jour, bloquer `/v1beta/agents` au reverse proxy[^8].

## 🔒 Souveraineté et confidentialité

- **Données** : elles traversent le proxy, et partent en ligne dès qu'une règle ou un repli y mène : LiteLLM n'est pas un modèle. À régler : n'inscrire que des modèles locaux, et limiter les sorties réseau du proxy aux adresses prévues.
- **Modèle** : local avec [[00-lexique/ollama|Ollama]] ou [[00-lexique/vllm|vLLM]][^9], en ligne avec un fournisseur cloud.
- **Mémoire** : aucune, en dehors des journaux.
- **Journaux** : les questions et les réponses partent vers un outil d'observabilité s'il est branché. À régler : `turn_off_message_logging: True`[^10], et garder le contenu dans des journaux locaux chiffrés ([[06-mise-en-oeuvre/local-inference-security|Sécurité de l'inférence locale]]).
- **Hors ligne** : oui, avec des modèles locaux.

## 🔗 Voir aussi

[[06-mise-en-oeuvre/monitoring-inference-stack|📊 Monitoring]] · [[04-blueprints/scenario-b-sme-appliance|Scénario B]] · [[04-blueprints/scenario-d-datacenter|Scénario D]]

## 📚 Sources

[^1]: BerriAI, *litellm*, `LICENSE`, consulté le 2026-12-12. <https://github.com/BerriAI/litellm>
[^2]: BerriAI, *litellm*, README (« a single, unified interface to call 100+ LLM providers » ; « virtual keys, spend tracking, guardrails, load balancing, and an admin dashboard »), consulté le 2026-12-13. <https://github.com/BerriAI/litellm>
[^3]: LiteLLM, *Version support* (« LiteLLM will only actively support the four most recent stable minor lines »), 2026-06-20. <https://docs.litellm.ai/blog/version-support>
[^4]: BerriAI, avis GHSA-w4c7-34wj-hqm8 (critique, CVSS 10.0, 2026-10-27, licence Enterprise) et GHSA-2rwg-2wh4-7c4f (haute, 2026-11-12, modèles `azure/`). <https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8> · <https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f>
[^5]: BerriAI, avis GHSA-w5h5-479w-p5hx (haute, CVE-2026-93355), 2026-11-24. <https://github.com/BerriAI/litellm/security/advisories/GHSA-w5h5-479w-p5hx>
[^6]: CISA, *Known Exploited Vulnerabilities Catalog* (CVE-2026-40217, CVE-2026-42208, CVE-2026-42271, CVE-2026-59822), catalogue du 2026-12-11. <https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json>
[^7]: BerriAI, *Issue #24518*, 2026-03-24. <https://github.com/BerriAI/litellm/issues/24518>
[^8]: BerriAI, avis GHSA-mr5r-2ffj-28wp (haute, CVSS 8.8, 2026-12-05) et liste des avis, consultés le 2026-12-12. <https://github.com/BerriAI/litellm/security/advisories/GHSA-mr5r-2ffj-28wp> · <https://github.com/BerriAI/litellm/security/advisories>
[^9]: LiteLLM Docs, *Proxy server*, consulté le 2026-12-12. <https://docs.litellm.ai/docs/proxy_server>
[^10]: LiteLLM Docs, *Logging*, section « Redact Messages, Response Content », consulté le 2026-12-12. <https://docs.litellm.ai/docs/proxy/logging>

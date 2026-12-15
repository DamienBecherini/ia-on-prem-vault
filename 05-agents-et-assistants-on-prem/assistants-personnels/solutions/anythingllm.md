---
title: "AnythingLLM : interroger ses documents en local"
description: Application ouverte (MIT) pour interroger ses documents avec un modèle local, en équipe ou sur un poste ; statistiques et recherche web en ligne sont actives par défaut, et aucun mot de passe ne protège une installation neuve.
sidebar:
  label: "AnythingLLM"
  order: 3
last_modified: "2026-12-15"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: true
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "07-confidentialite/sovereignty-and-privacy"
---

> [!tip] En bref
> AnythingLLM est une application gratuite et ouverte pour poser des questions à ses propres documents, seul ou en équipe, avec une IA installée chez soi. Tout est dans un seul logiciel : pas d'assemblage à faire. Mais une installation neuve n'a pas de mot de passe, envoie des statistiques à l'éditeur et fait ses recherches web par un service en ligne : trois réglages à changer avant d'y mettre des documents.

> [!warning] Verdict : ⚠️ configurable
> À choisir quand le besoin est d'abord documentaire : des espaces de travail séparés par équipe ou par client, sans monter soi-même l'interface, la base vectorielle et l'import des fichiers. Version 1.11.2 au moins pour l'application de bureau ; mieux vaut la dernière.

## ✅ Points forts

- **Tout en un.** Documents, espaces de travail, agents, plusieurs utilisateurs, base vectorielle et import des fichiers, sans rien d'autre à installer[^1].
- **Un modèle local sans serveur à part.** [[00-lexique/ollama|Ollama]] sert le modèle et les [[00-lexique/embedding|embeddings]][^2] ; l'image Docker peut aussi faire tourner elle-même le modèle, avec un moteur intégré bâti sur llama.cpp, éteint par défaut (`ENABLE_BUILT_IN_LLM=true`)[^3].
- **Vos données restent chez vous.** En auto-hébergement, l'éditeur n'héberge ni ne voit vos documents, vos conversations, vos réglages ou vos embeddings[^4].
- **Ouvert** : licence MIT. L'abonnement Pro n'existe que pour l'application de bureau, et l'éditeur s'engage à garder gratuit ce qui l'est[^5].

## ⚠️ Limites et risques

- **Aucun mot de passe au départ.** Sans lui, le serveur accepte toutes les requêtes[^6], et la commande Docker de la documentation ouvre le port 3001 à tout le réseau[^2]. À régler avant d'importer un document : `-p 127.0.0.1:3001:3001`, puis un mot de passe ou le mode multi-utilisateur.
- **Un seul mot de passe donne tout.** En mode mono-utilisateur, quiconque l'a peut changer les réglages et lire toutes les conversations : pour une équipe, passer en mode multi-utilisateur[^7].
- **Plus de choses à administrer qu'une simple interface** pour Ollama : c'est le prix du tout-en-un.
- **Une recherche réglée pour l'anglais au départ.** Le modèle d'embedding intégré par défaut, `all-MiniLM-L6-v2`, n'annonce que l'anglais sur sa fiche. À régler avant d'importer des documents en français : `multilingual-e5-small`, proposé dans l'application (une centaine de langues), ou un modèle multilingue servi par Ollama ; en changer ensuite oblige à réindexer tous les documents[^11]. La recherche se fait par le sens seulement : la recherche par mots exacts (une référence, un nom propre) est demandée depuis août 2025, et la demande est toujours ouverte au 15 décembre 2026[^12]. Le reclassement des passages trouvés (mode « Accuracy Optimized ») existe, éteint au départ et réservé à la base LanceDB, celle d'origine[^13].
- **Avis de sécurité.** 23 avis en 2026, dont un critique : dans l'application de bureau, une réponse piégée du modèle pouvait exécuter du code sur le poste (corrigé en 1.11.2)[^8]. **Un avis de gravité haute n'a pas de correctif déclaré** au 12 décembre 2026 : le serveur accepte les requêtes venues de n'importe quel site, et son code le fait toujours[^9]. Une page web piégée, ouverte dans votre navigateur, pourrait donc interroger votre instance ; l'éditeur juge l'attaque praticable avec Firefox, pas avec Chrome ni Edge. Raison de plus pour mettre un mot de passe : les requêtes sans jeton de connexion sont alors refusées[^6].

## 🔒 Souveraineté et confidentialité

- **Données** : documents, conversations et embeddings restent dans l'instance. Ils partent si vous choisissez un fournisseur en ligne pour le modèle, les embeddings ou la base vectorielle[^4].
- **Modèle** : local avec Ollama ou le moteur intégré ; en ligne si un fournisseur externe est choisi.
- **Télémétrie** : des statistiques d'usage anonymes, actives par défaut. À régler : `DISABLE_TELEMETRY=true`, ou dans les réglages[^1].
- **Recherche web** : envoyée à You.com sans que vous ayez rien à configurer. À régler : la désactiver, ou choisir votre propre instance SearXNG[^10].
- **Autres connexions** : des téléchargements de modèles (`cdn.anythingllm.com`) et de fichiers de configuration (GitHub), même avec les statistiques coupées[^1].
- **Hors ligne** : oui, avec le modèle, les embeddings et la base vectorielle en local ; l'éditeur décrit un fonctionnement sans aucun accès au réseau[^4].

## 🔗 Voir aussi

[[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]] · [[04-blueprints/scenario-b-sme-appliance|Scénario B]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: Mintplex Labs, README, consulté le 2026-12-13. <https://github.com/Mintplex-Labs/anything-llm/blob/master/README.md>
[^2]: Mintplex Labs, *How to use Dockerized AnythingLLM* (Ollama pour le modèle et les embeddings ; `-p 3001:3001`), consulté le 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/blob/master/docker/HOW_TO_USE_DOCKER.md>
[^3]: Mintplex Labs, *Release v1.19.0*, 2026-10-26. <https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.19.0>
[^4]: Mintplex Labs, *Self-Hosted Terms*, consulté le 2026-12-13. <https://github.com/Mintplex-Labs/anything-llm/blob/master/TERMS_SELF_HOSTED.md>
[^5]: Mintplex Labs, *AnythingLLM Pro overview* et `LICENSE` (MIT), consultés le 2026-12-13. <https://docs.anythingllm.com/pro/overview> · <https://github.com/Mintplex-Labs/anything-llm/blob/master/LICENSE>
[^6]: Mintplex Labs, `server/utils/middleware/validatedRequest.js`, consulté le 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/blob/master/server/utils/middleware/validatedRequest.js>
[^7]: AnythingLLM Docs, *Security & Access*, consulté le 2026-12-12. <https://docs.anythingllm.com/features/security-and-access>
[^8]: Mintplex Labs, avis de sécurité, dont GHSA-rrmw-2j6x-4mf2 (critique, 2026-03-13), décompte du 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/security/advisories>
[^9]: Mintplex Labs, avis GHSA-24qj-pw4h-3jmm (2026-03-12) et `server/index.js` (`cors({ origin: true })`), consultés le 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/security/advisories/GHSA-24qj-pw4h-3jmm> · <https://github.com/Mintplex-Labs/anything-llm/blob/master/server/index.js>
[^10]: Mintplex Labs, *AnythingLLM and You.com bring real-time web search to everyone*, consulté le 2026-12-12. <https://anythingllm.com/blog/you-com-search>
[^11]: Mintplex Labs, `server/utils/EmbeddingEngines/native/constants.js`, v1.21.0 (`all-MiniLM-L6-v2` : « The default model for AnythingLLM », `lang: "English"` ; `multilingual-e5-small` : « 100+ languages ») ; Sentence Transformers, fiche `all-MiniLM-L6-v2` (`language: en`), consultés le 2026-12-15. <https://github.com/Mintplex-Labs/anything-llm/blob/v1.21.0/server/utils/EmbeddingEngines/native/constants.js> · <https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2>
[^12]: Mintplex Labs, issue 4338, « [FEAT]: RAG with Hybrid Search » (2025-08-29), consultée le 2026-12-15. <https://github.com/Mintplex-Labs/anything-llm/issues/4338>
[^13]: Mintplex Labs, `VectorSearchMode/index.jsx`, v1.21.0 (`supportedVectorDBs = ["lancedb"]`), et README (« LanceDB (default) »), consultés le 2026-12-15. <https://github.com/Mintplex-Labs/anything-llm/blob/v1.21.0/frontend/src/pages/WorkspaceSettings/VectorDatabase/VectorSearchMode/index.jsx>

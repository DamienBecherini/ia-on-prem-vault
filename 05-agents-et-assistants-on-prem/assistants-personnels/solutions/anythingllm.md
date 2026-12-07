---
title: "AnythingLLM"
description: Application local-first pour RAG, agents, documents et workflows, avec support Ollama et télémétrie désactivable.
sidebar:
  order: 3
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 🔍 Vue d'ensemble rapide

AnythingLLM est une application "all-in-one" pour construire un ChatGPT privé autour de vos documents : ingestion, workspaces, agents, vector database, utilisateurs et providers locaux ou cloud[^1].

La version self-hosted est conçue comme **local-first** : Mintplex Labs n'héberge pas vos documents, historiques, embeddings ou paramètres si vous opérez votre propre instance[^2].

## 💡 Pourquoi ce projet nous intéresse

AnythingLLM est intéressant quand le besoin dépasse le simple chat local : RAG documentaire, workspaces séparés, équipe, agents et pipelines intégrés. C'est un candidat naturel pour une PME qui veut une application prête à l'emploi, sans assembler manuellement UI + vector DB + ingestion + auth.

## ✅ Points forts

- **All-in-one** : documents, workspaces, agents, multi-utilisateur, vector DB et pipelines[^1].
- **Support Ollama** : LLM et embeddings peuvent passer par Ollama en Docker[^3] ; depuis la v1.19.0 (octobre 2026), l'image Docker peut aussi embarquer un moteur local intégré (Lemonade, sur llama.cpp, accéléré en CUDA, Vulkan ou CPU), désactivé par défaut et activable via `ENABLE_BUILT_IN_LLM=true`, ce qui évite d'exploiter un serveur Ollama séparé[^6].
- **Stockage on-prem** : en self-host, les données résident sur l'infrastructure opérée par l'utilisateur[^2].
- **Air-gap possible** : si LLM, embeddings et vector database sont locaux[^2].
- **Télémétrie documentée** : PostHog optionnel, désactivable via `DISABLE_TELEMETRY=true`[^1].

## ⚠️ Limites et risques

- **Télémétrie opt-out** : elle existe ; il faut la désactiver explicitement dans un contexte strict[^1].
- **Providers externes possibles** : OpenAI, Anthropic, Pinecone ou autres peuvent casser la souveraineté si configurés[^2].
- **Outbound connections utiles** : modèles, CDN, GitHub ou services externes selon configuration[^1] ; depuis septembre 2026, la recherche web (chat et agents) utilise You.com par défaut, sans clé API, sauf fournisseur déjà configuré ou recherche désactivée par l'administrateur : désactivez ou remplacez ce fournisseur (SearXNG local) avant tout usage en contexte strict[^5].
- **Complexité applicative** : plus simple qu'un assemblage maison, mais plus large qu'une UI Ollama minimaliste.
- **Avis de sécurité** : 23 avis publiés en 2026 (le dernier le 21 septembre), dont un critique et cinq de sévérité haute. Le critique touche l'application Desktop jusqu'à la v1.11.1 : une réponse de modèle piégée y exécute du code sur le poste, sans autre geste que de discuter (corrigé en 1.11.2). Gardez l'application et l'image Docker à jour[^7].

## 🔒 Souveraineté et confidentialité

- **Données :** locales en self-host ; pas d'accès Mintplex aux documents et historiques de l'instance[^2].
- **Modèle :** local avec Ollama/LocalAI ; cloud si provider externe configuré[^3].
- **Mémoire :** workspaces, documents et embeddings dans le stockage de l'instance.
- **Télémétrie :** optionnelle, anonyme, désactivable par UI ou `DISABLE_TELEMETRY=true`[^1].
- **Mode 100% offline :** oui si providers locaux et dépendances préchargées[^2].
- **Verdict :** ⚠️ configurable — très solide en self-host durci, pas souverain si branché à des providers cloud.

Voir la grille complète : [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Souveraineté & Confidentialité]].

## 🔗 Intégration possible dans ce vault

AnythingLLM est pertinent pour :

- un portail documentaire PME ;
- des espaces séparés par équipe ou client ;
- des workflows RAG où l'administrateur veut éviter de composer lui-même Open WebUI + vector DB + ingestion.

## 📊 Maturité du projet

Projet mature et très suivi côté GitHub (environ 69 000 étoiles, v1.20.0 au 2026-11-17). La licence est MIT pour l'édition self-hosted (Docker/serveur) ; depuis la v1.15.0 (juin 2026), l'application Desktop propose un abonnement payant **AnythingLLM Pro** qui lève les limites quotidiennes des fonctions « Magic » (dictée, actions sur texte surligné, autocomplétion à l'échelle du système) et retire les filigranes des documents générés — Mintplex s'engage à ce que « ce qui est gratuit aujourd'hui le reste », et Pro n'existe que sur Desktop v1.15.0+, pas côté Docker[^4]. La version self-hosted reste suffisamment documentée pour un pilote on-prem.

## 🔗 Voir aussi

- [[00-lexique/rag|RAG]] · [[00-lexique/vectordb|Base vectorielle]] · [[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]]
- [[00-lexique/ollama|Ollama]] · [[06-mise-en-oeuvre/getting-started-with-ollama|🚀 Démarrer avec Ollama]]
- [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/open-webui|Open WebUI]] · [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/jan-ai|Jan.ai]]
- [[04-blueprints/scenario-b-sme-appliance|Scénario B]] · [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Souveraineté]]

## 📚 Sources

[^1]: AnythingLLM README — fonctionnalités, providers, télémétrie et `DISABLE_TELEMETRY`. <https://github.com/Mintplex-Labs/anything-llm/blob/master/README.md>
[^2]: AnythingLLM Self-Hosted Terms — local-first, air-gap, stockage on-prem. <https://github.com/Mintplex-Labs/anything-llm/blob/master/TERMS_SELF_HOSTED.md>
[^3]: AnythingLLM Docker guide — Ollama comme LLM et embedding provider. <https://github.com/Mintplex-Labs/anything-llm/blob/master/docker/HOW_TO_USE_DOCKER.md>
[^4]: Mintplex Labs — *Release v1.15.0* (2026-06-25, « Pro removes the daily limits », « Pro is purely additive »), *AnythingLLM Pro overview* (« only available on AnythingLLM Desktop v1.15.0 and later », « Whatever is free today stays free — forever ») et *LICENSE* (MIT), consultés le 2026-10-10. <https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.15.0> · <https://docs.anythingllm.com/pro/overview> · <https://github.com/Mintplex-Labs/anything-llm/blob/master/LICENSE>
[^5]: Mintplex Labs, *AnythingLLM and You.com bring real-time web search to everyone* (« Web search is on from your first chat, with no API key and nothing to setup » ; You.com par défaut sauf fournisseur déjà configuré, repli DuckDuckGo), septembre 2026, lu le 2026-10-10. <https://anythingllm.com/blog/you-com-search>
[^6]: Mintplex Labs — *Release v1.19.0* (2026-10-26, « Built-in LLM for Docker », « The built-in LLM is off by default », `-e ENABLE_BUILT_IN_LLM=true`). <https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.19.0>
[^7]: Mintplex Labs, *Security advisories* (23 avis publiés en 2026 au 2026-12-07 : 1 critical, 5 high, 11 medium, 6 low, du 2026-01-02 au 2026-09-21 ; critique : GHSA-rrmw-2j6x-4mf2 / CVE-2026-32626, « Streaming Phase XSS to RCE via LLM Response Injection », CVSS 9.6, Desktop ≤ 1.11.1, corrigé en 1.11.2, 2026-03-13) et *Releases* (v1.20.0 du 2026-11-17), décompte API GitHub du 2026-12-07. <https://github.com/Mintplex-Labs/anything-llm/security/advisories> · <https://github.com/Mintplex-Labs/anything-llm/security/advisories/GHSA-rrmw-2j6x-4mf2> · <https://github.com/Mintplex-Labs/anything-llm/releases>

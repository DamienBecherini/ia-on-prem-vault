---
title: "🧑‍💼 Assistants Personnels On-Premise"
description: >
  Comparatif des assistants IA locaux : applications pour discuter avec un modèle local, assistants avec mémoire
  et actions, voix et réunions, évalués sur ce qui sort de la machine par défaut et ce qu'ils font sans demander.
sidebar:
  order: 1
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
freshness: volatile
---

> [!tip] En bref
> Un assistant personnel local, c'est une IA qui connaît votre contexte (vos notes, vos documents, vos échanges) sans envoyer ces données à un service extérieur. Il y en a de trois sortes : des applications pour discuter avec une IA installée chez vous, des assistants qui se souviennent de vous et agissent à votre place, et des outils pour la voix et les réunions. Cette page dit lesquels le guide recommande, ce que chacun envoie ailleurs sans qu'on le lui demande, et ceux qui sont sortis de la sélection.

Un assistant personnel local vous permet d'interagir avec un LLM **qui connaît votre contexte** — vos notes, vos documents, l'historique de vos échanges — sans envoyer ces données à un service tiers.

Le défi : beaucoup de logiciels présentent une interface locale tout en routant silencieusement les requêtes vers un modèle cloud, ou en envoyant des statistiques d'usage par défaut. Cette page vous aide à faire la différence. État au 7 décembre 2026 : étoiles GitHub, versions et avis de sécurité relevés ce jour-là, réglages par défaut lus dans la documentation de chaque projet.

---

## 🧭 Ce qui donne droit à une fiche

Le guide ne détaille que les outils qu'il recommande : **projet vivant**, **code ouvert**, **fonctionne avec un modèle local sans compte chez l'éditeur**. Les autres tiennent en une ligne. Une exception assumée : Open WebUI, dont la licence ajoute une clause de marque au-delà de 50 utilisateurs (elle n'est donc pas ouverte au sens de l'OSI), garde sa fiche parce que c'est le portail d'équipe le plus répandu[^5].

---

## 💬 Discuter avec un modèle local

| Outil | Licence | Pour qui | Ce qui sort par défaut |
| :-- | :-- | :-- | :-- |
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/open-webui\|Open WebUI]] | Open WebUI License (BSD-3 avec clause de marque) | Équipe, portail web | Rien avec l'image Docker officielle (statistiques coupées par défaut) ; à couper soi-même en installation pip |
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/anythingllm\|AnythingLLM]] | MIT | Équipe ou poste, documents et espaces de travail | Statistiques anonymes actives, à couper (`DISABLE_TELEMETRY=true`) ; recherche web par You.com par défaut |
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/jan-ai\|Jan]] | Apache-2.0 | Poste de travail | Rien sans accord : statistiques proposées au premier lancement |

**En une ligne :**

| Outil | Licence | Pourquoi pas de fiche |
| :-- | :-- | :-- |
| LM Studio | Propriétaire, gratuit y compris au travail | Fermé ; « peut fonctionner entièrement sur l'appareil et hors ligne », sans télémétrie selon sa politique, sauf la vérification des mises à jour. Son agent Bionic (juillet 2026) ajoute un chemin cloud payant, facultatif[^6][^2] |
| LibreChat | MIT | Plateforme de discussion multi-utilisateurs auto-hébergée, Ollama documenté ; quatre avis de sécurité critiques en 2026[^7] |
| Onyx | MIT (édition communautaire) | Recherche d'entreprise et discussion ; Ollama, vLLM ; télémétrie anonyme à couper (`DISABLE_TELEMETRY`) ; fonctions avancées sous licence entreprise[^8] |
| Cherry Studio | AGPL-3.0 | Application de bureau, Ollama et LM Studio ; statistiques d'usage et rapports d'erreurs collectés par défaut, à couper dans les réglages[^9] |
| LobeHub | Licence « Community » (Apache-2.0 et conditions) | Pas ouverte au sens de l'OSI : licence commerciale exigée pour distribuer une œuvre dérivée, et l'éditeur peut changer les termes[^10] |
| Application Ollama | MIT | Interface de bureau d'Ollama ; compte seulement pour les modèles cloud, que l'on peut désactiver ; métadonnées d'usage limitées (version, nombre de requêtes), mises à jour téléchargées automatiquement[^11] |
| Msty | Propriétaire | Gratuit seulement pour un usage personnel non commercial ; licence payante pour le travail[^12] |

---

## 🧠 Assistant avec mémoire et actions

Ces assistants tournent en continu, se souviennent de vous, et agissent : fichiers, commandes, messages. Le CERT-FR écrit que les assistants personnels autonomes « tels qu'OpenClaw ne doivent pas être déployés sur des postes de travail » tant que le produit n'est pas éprouvé, et limite leur usage à des environnements de test isolés, sans données sensibles[^1].

| Outil | Licence | Modèle local sans compte | Ce qui sort par défaut | Ce qu'il fait sans demander |
| :-- | :-- | :-- | :-- | :-- |
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/openclaw\|OpenClaw]] | MIT | Oui (llama.cpp géré, Ollama, LM Studio, vLLM) | Extraits de mémoire vers OpenAI pour la recherche (embeddings), vérification quotidienne des mises à jour | Tout : commandes sur l'hôte sans approbation, sans bac à sable |
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/hermes-agent\|Hermes Agent]] | MIT | Oui, moteur llama.cpp intégré | Vérification des mises à jour | Commandes sur l'hôte ; un modèle approuve seul celles qu'il juge peu risquées |
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/nod\|Nod]] | Apache-2.0 | Oui (Ollama, LM Studio, vLLM, llama.cpp) | Statistiques d'usage vers n8n, recherche web par Exa, applications par un service hébergé | Lectures et brouillons ; un modèle vérificateur juge le reste, et demande s'il doute |

**En une ligne :**

| Outil | Licence | Pourquoi pas de fiche |
| :-- | :-- | :-- |
| NanoClaw | MIT | Chaque agent dans son conteneur, mais par défaut sur Claude par le SDK d'Anthropic (compte requis) ; modèle local seulement par un module OpenCode ; un avis critique en 2026[^13] |
| ZeroClaw | Apache-2.0 | Binaire Rust, Ollama possible, autonomie « supervisée » par défaut ; bac à sable du système seulement s'il est disponible et compilé[^14] |
| Agent Zero | MIT | Agent dans un espace de travail Linux en conteneur Docker, modèle local possible ; pas d'approbation commande par commande décrite[^15] |
| Pipali | Apache-2.0 | De l'équipe de Khoj, encore en bêta ; connexion à sa plateforme par défaut, mode anonyme et modèles locaux possibles ; commandes dans un bac à sable du système (pas sous Windows)[^3] |

---

## 🎙️ Voix et réunions

Aucune fiche pour l'instant ; ces briques fonctionnent entièrement en local.

| Outil | Licence | Ce que c'est |
| :-- | :-- | :-- |
| Home Assistant Assist | Apache-2.0 | Assistant vocal de Home Assistant : « vos commandes vocales ne quittent jamais votre maison » avec Whisper et Piper en local[^16] |
| whisper.cpp | MIT | Transcription de la parole (modèle Whisper) sur la machine[^17] |
| Piper | GPL-3.0 | Synthèse vocale locale ; le dépôt d'origine `rhasspy/piper` est archivé, le projet continue sous `OHF-Voice/piper1-gpl`[^17] |
| Meetily | MIT | Transcription et résumé de réunions sur la machine, sans robot dans la réunion ; statistiques désactivées par défaut[^18] |
| anarlog | MIT (client communautaire) | Bloc-notes de réunion local ; transcription sur l'appareil pour les Mac compatibles, synchronisation cloud désactivée par défaut[^18] |

---

## 📋 Critères d'évaluation communs

Chaque fiche solution de cette section évalue le projet selon les mêmes 6 critères :

1. **Localisation des données** — vos fichiers restent-ils sur votre machine ?
2. **Routage du modèle** — l'inférence se fait-elle localement (Ollama, llama.cpp) ou via une API cloud ?
3. **Mémoire persistante** — l'assistant mémorise-t-il votre contexte entre les sessions ? Où stocke-t-il cela ?
4. **Télémétrie** — le logiciel envoie-t-il des métriques, logs ou prompts à ses serveurs ?
5. **Mode offline** — fonctionne-t-il sans connexion Internet ?
6. **Verdict souveraineté** — ✅ souverain natif / ⚠️ configurable / ❌ incompatible on-prem strict

La grille complète et le protocole d'audit sont détaillés dans [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Souveraineté & Confidentialité]].

> [!tip] Lecture rapide
> Si vous voulez démarrer sans risque de cloud involontaire, commencez par Jan (Apple Silicon, Windows ou Linux ; les Mac Intel ne chargent plus de modèles locaux depuis la v0.8.5)[^4]. Si vous voulez une interface d'équipe, regardez Open WebUI — en acceptant sa licence à clause de marque au-delà de 50 utilisateurs et un train de correctifs de sécurité à suivre de près[^5]. Pour un assistant qui agit, Hermes Agent est le plus prudent par défaut ; OpenClaw le plus répandu, à réserver à une machine isolée.

---

## 🚪 Sortis de la sélection

| Outil | Retiré le | Raison |
| :-- | :-- | :-- |
| Khoj | 2026-12-07 (fiche supprimée) | Plus de version depuis la 2.0.0-beta.28 du 2026-03-26, dernier commit le 2026-08-02 ; l'équipe développe Pipali[^19] |
| OpenHuman | 2026-12-07 (fiche supprimée) | Douze avis de sécurité en 2026, dont dix de gravité haute ou critique, aucune version depuis le 2026-10-09, et une mémoire hébergée chez l'éditeur par défaut[^20] |
| GPT4All | 2026-12-07 | Abandonné : dernière version v3.10.0 du 2025-02-25, dernier commit le 2025-05-27[^21] |

---

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/index|🤖 Vue d'ensemble : Agents & Assistants]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/index|🤖 Agents Custodiens — l'IA qui agit pour vous]] · [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|🧰 Agents de code : comparatif]]
- [[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents : L'architecture de la connaissance]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016 : « les assistants personnels autonomes tels qu'OpenClaw ne doivent pas être déployés sur des postes de travail et leur usage doit être proscrit, tant que le produit n'est pas stabilisé et éprouvé du point de vue de la sécurité »), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: LM Studio, *Introducing LM Studio Bionic* (agent pour modèles ouverts, modèles locaux via le runtime LM Studio, modèles cloud avec compte et facturation, engagement Zero Data Retention), 2026-07-16. <https://lmstudio.ai/blog/introducing-lm-studio-bionic>
[^3]: khoj-ai, *pipali* (README : « Pipali (Beta) » ; accès aux modèles par la plateforme Pipali, ou clés propres et modèles locaux par Ollama ; commandes dans un bac à sable de l'OS, Seatbelt ou Bubblewrap, pas sous Windows ; Apache-2.0, release 0.12.0 du 2026-11-21), consulté le 2026-12-07. <https://github.com/khoj-ai/pipali>
[^4]: janhq, *Jan v0.8.5* — notes de release (Mac Intel sans modèles locaux), 2026-10-08. <https://github.com/janhq/jan/releases/tag/v0.8.5>
[^5]: Open WebUI — *License* (clause de marque au-delà de 50 utilisateurs sur 30 jours, non approuvée OSI) et *Security advisories* (88 avis entre le 2026-06-11 et le 2026-09-28 ; 160 sur l'année 2026 au 2026-12-07), consultés le 2026-10-10, les avis relus le 2026-12-07. <https://docs.openwebui.com/license/> · <https://github.com/open-webui/open-webui/security/advisories>
[^6]: LM Studio, *Privacy Policy* (« can run entirely on-device and offline » ; l'application « does not include telemetry or user-specific tracking » ; la vérification des mises à jour transmet version, système et adresse IP), mise à jour le 2026-10-19, et *LM Studio is free for use at work*, consultés le 2026-12-07. <https://lmstudio.ai/privacy> · <https://lmstudio.ai/blog/free-for-work>
[^7]: LibreChat, documentation *Ollama* (« point LibreChat at your own machine ») et dépôt `LibreChat-AI/LibreChat` (MIT ; avis de sécurité 2026 : 4 critiques, 21 hauts), consultés le 2026-12-07. <https://www.librechat.ai/docs/configuration/librechat_yaml/ai_endpoints/ollama> · <https://github.com/LibreChat-AI/LibreChat/security/advisories>
[^8]: onyx-dot-app, *onyx* (README : « Onyx Community Edition (CE) is available freely under the MIT license » ; Ollama, LiteLLM, vLLM) et documentation *Configuration* (`DISABLE_TELEMETRY` : « Disable anonymous usage telemetry »), consultés le 2026-12-07. <https://github.com/onyx-dot-app/onyx> · <https://docs.onyx.app/deployment/configuration/configuration>
[^9]: CherryHQ, *cherry-studio* (README : AGPL-3.0, « Use local models through Ollama and LM Studio » ; `PRIVACY.md` : informations d'usage et rapports d'erreurs collectés par défaut, désactivables dans Réglages → Paramètres des données → Confidentialité), consulté le 2026-12-07. <https://github.com/CherryHQ/cherry-studio/blob/main/PRIVACY.md>
[^10]: lobehub, *lobehub* — `LICENSE` (« LobeHub Community License, based on Apache License 2.0 with the following additional conditions »), consulté le 2026-12-07. <https://github.com/lobehub/lobehub/blob/canary/LICENSE>
[^11]: Ollama, *FAQ* (« Ollama runs locally. We don't see your prompts or data when you run locally » ; mode local seul par `"disable_ollama_cloud": true` ; mises à jour téléchargées automatiquement) et *Privacy Policy* (« limited device and usage metadata (such as app version and request counts) ») ; code de l'application dans le dépôt `ollama/ollama` (MIT), consultés le 2026-12-07. <https://docs.ollama.com/faq> · <https://ollama.com/privacy>
[^12]: Msty, *Terms* (« free for your own, private, non-commercial purposes » ; licences Aurum pour l'usage commercial), consulté le 2026-12-07. <https://msty.ai/terms>
[^13]: nanocoai, *nanoclaw* (README : « By default each agent runs Claude through Anthropic's official Claude Agent SDK » ; agents dans des conteneurs Linux ; MIT ; avis 2026 : 1 critique, 6 hauts), consulté le 2026-12-07. <https://github.com/nanocoai/nanoclaw>
[^14]: zeroclaw-labs, *zeroclaw* (README : Anthropic, OpenAI, Ollama ou point d'accès compatible ; « default autonomy is `supervised` » ; documentation *Sandboxing* : Landlock et Bubblewrap hors des fonctionnalités par défaut), consulté le 2026-12-07. <https://github.com/zeroclaw-labs/zeroclaw>
[^15]: agent0ai, *agent-zero* (README : « an open-source AI agent with its own Linux workspace » ; compte, clé ou serveur local ; Docker ; `LICENSE` : MIT), consulté le 2026-12-07. <https://github.com/agent0ai/agent-zero>
[^16]: Home Assistant, *Set up a fully local voice assistant* (« Assist can run entirely on your own hardware. Your spoken commands never leave your home »), consulté le 2026-12-07. <https://www.home-assistant.io/voice_control/voice_remote_local_assistant/>
[^17]: ggml-org, *whisper.cpp* (MIT, v1.9.6 du 2026-11-23) ; OHF-Voice, *piper1-gpl* (« A fast and local neural text-to-speech engine », GPL-3.0) ; rhasspy, *piper* (archivé, « Development has moved »), consultés le 2026-12-07. <https://github.com/ggml-org/whisper.cpp> · <https://github.com/OHF-Voice/piper1-gpl> · <https://github.com/rhasspy/piper>
[^18]: Zackriya-Solutions, *meetily* (README : « Audio and transcription never leave your device » ; `PRIVACY_POLICY.md` : « Usage analytics is optional and off by default ») ; fastrepl, *anarlog* (README : « MIT community client » ; « On supported Macs, available built-in transcription models run on-device » ; synchronisation « Off by default, opt-in »), consultés le 2026-12-07. <https://github.com/Zackriya-Solutions/meetily> · <https://github.com/fastrepl/anarlog>
[^19]: khoj-ai, *khoj* — Releases (dernière version 2.0.0-beta.28 du 2026-03-26) et historique des commits (dernier commit le 2026-08-02), consultés le 2026-12-07. <https://github.com/khoj-ai/khoj/releases> · <https://github.com/khoj-ai/khoj/commits/master>
[^20]: tinyhumansai, *openhuman* — avis de sécurité publiés en 2026 (12, dont 2 critiques et 8 hauts) et releases (dernière v0.64.15 du 2026-10-09), consultés le 2026-12-07. <https://github.com/tinyhumansai/openhuman/security/advisories>
[^21]: nomic-ai, *gpt4all* (dernière release v3.10.0 du 2025-02-25, dernier commit sur `main` le 2025-05-27), consulté le 2026-12-07. <https://github.com/nomic-ai/gpt4all>

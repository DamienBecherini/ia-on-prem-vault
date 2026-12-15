---
title: "🧑‍💼 Assistants Personnels On-Premise"
description: >
  Comparatif des assistants IA locaux : applications pour discuter avec un modèle local, assistants avec mémoire
  et actions, voix et réunions, évalués sur ce qui sort de la machine par défaut et ce qu'ils font sans demander.
sidebar:
  order: 1
last_modified: "2026-12-15"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: true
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
| [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/open-webui\|Open WebUI]] | Open WebUI License (BSD-3 avec clause de marque) | Équipe, portail web | Vérification des mises à jour et téléchargements depuis Hugging Face (`OFFLINE_MODE=true` les coupe) ; statistiques coupées dans l'image Docker officielle, à couper soi-même en installation pip |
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
| TextGen | AGPL-3.0 | Nouveau nom de text-generation-webui (oobabooga) depuis avril 2026, application de bureau depuis mai. Modèles GGUF par llama.cpp, et aussi ExLlamaV3 ou Transformers ; API compatible OpenAI et Anthropic, appel d'outils et serveurs MCP ; « zero telemetry » selon son README. Pas de fiche : aucune version depuis la 4.9 du 2026-05-20, dernier changement de code le 2026-06-01. Les options `--share` et `--public-api` publient l'interface ou l'API sur Internet (lien Gradio, tunnel Cloudflare) : à ne pas utiliser[^22] |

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
| Meetily | MIT | Transcription (Whisper ou Parakeet, au choix ; pour le français, voir [[01-fondations/multimodality-vram-impact\|Multimodalité]]) et résumé de réunions sur la machine, sans robot dans la réunion ; statistiques désactivées par défaut[^18] |
| anarlog | MIT (client communautaire) | Bloc-notes de réunion local ; transcription sur l'appareil pour les Mac compatibles, synchronisation cloud désactivée par défaut[^18] |

---

## 📋 Comment lire une fiche

Chaque fiche donne d'abord un verdict : dans quel cas choisir l'outil, et à partir de quelle version. Viennent ensuite ses points forts, ses limites et risques (ce qu'il fait sans demander, le réglage qui corrige chaque piège, ses avis de sécurité), puis ce qu'il fait de vos données : où elles restent, avec quel modèle local, et ce qui sort de la machine par défaut. Pour évaluer un outil qui n'a pas de fiche, la grille complète en 6 critères et le protocole d'audit sont dans [[07-confidentialite/sovereignty-and-privacy|Souveraineté & Confidentialité]].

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
[^2]: LM Studio, *Introducing LM Studio Bionic*, 2026-07-16. <https://lmstudio.ai/blog/introducing-lm-studio-bionic>
[^3]: khoj-ai, *pipali*, consulté le 2026-12-07. <https://github.com/khoj-ai/pipali>
[^4]: janhq, *Jan v0.8.5* — notes de release (Mac Intel sans modèles locaux), 2026-10-08. <https://github.com/janhq/jan/releases/tag/v0.8.5>
[^5]: Open WebUI — *License* et *Security advisories*, consultés le 2026-10-10, les avis relus le 2026-12-07. <https://docs.openwebui.com/license/> · <https://github.com/open-webui/open-webui/security/advisories>
[^6]: LM Studio, *Privacy Policy*, mise à jour le 2026-10-19, et *LM Studio is free for use at work*, consultés le 2026-12-07. <https://lmstudio.ai/privacy> · <https://lmstudio.ai/blog/free-for-work>
[^7]: LibreChat, documentation *Ollama* et dépôt `LibreChat-AI/LibreChat`, consultés le 2026-12-07. <https://www.librechat.ai/docs/configuration/librechat_yaml/ai_endpoints/ollama> · <https://github.com/LibreChat-AI/LibreChat/security/advisories>
[^8]: onyx-dot-app, *onyx* et documentation *Configuration*, consultés le 2026-12-07. <https://github.com/onyx-dot-app/onyx> · <https://docs.onyx.app/deployment/configuration/configuration>
[^9]: CherryHQ, *cherry-studio*, consulté le 2026-12-07. <https://github.com/CherryHQ/cherry-studio/blob/main/PRIVACY.md>
[^10]: lobehub, *lobehub* — `LICENSE`, consulté le 2026-12-07. <https://github.com/lobehub/lobehub/blob/canary/LICENSE>
[^11]: Ollama, *FAQ* et *Privacy Policy* ; code de l'application dans le dépôt `ollama/ollama` (MIT), consultés le 2026-12-07. <https://docs.ollama.com/faq> · <https://ollama.com/privacy>
[^12]: Msty, *Terms*, consulté le 2026-12-07. <https://msty.ai/terms>
[^13]: nanocoai, *nanoclaw*, consulté le 2026-12-07. <https://github.com/nanocoai/nanoclaw>
[^14]: zeroclaw-labs, *zeroclaw*, consulté le 2026-12-07. <https://github.com/zeroclaw-labs/zeroclaw>
[^15]: agent0ai, *agent-zero*, consulté le 2026-12-07. <https://github.com/agent0ai/agent-zero>
[^16]: Home Assistant, *Set up a fully local voice assistant*, consulté le 2026-12-07. <https://www.home-assistant.io/voice_control/voice_remote_local_assistant/>
[^17]: ggml-org, *whisper.cpp* (MIT, v1.9.6 du 2026-11-23) ; OHF-Voice, *piper1-gpl* ; rhasspy, *piper*, consultés le 2026-12-07. <https://github.com/ggml-org/whisper.cpp> · <https://github.com/OHF-Voice/piper1-gpl> · <https://github.com/rhasspy/piper>
[^18]: Zackriya-Solutions, *meetily* (README : « using Whisper or Parakeet models »), consulté le 2026-12-15 ; fastrepl, *anarlog*, consulté le 2026-12-07. <https://github.com/Zackriya-Solutions/meetily> · <https://github.com/fastrepl/anarlog>
[^19]: khoj-ai, *khoj* — Releases et historique des commits (dernier commit le 2026-08-02), consultés le 2026-12-07. <https://github.com/khoj-ai/khoj/releases> · <https://github.com/khoj-ai/khoj/commits/master>
[^20]: tinyhumansai, *openhuman* — avis de sécurité publiés en 2026 (12, dont 2 critiques et 8 hauts) et releases (dernière v0.64.15 du 2026-10-09), consultés le 2026-12-07. <https://github.com/tinyhumansai/openhuman/security/advisories>
[^21]: nomic-ai, *gpt4all*, consulté le 2026-12-07. <https://github.com/nomic-ai/gpt4all>
[^22]: oobabooga, *textgen* (dépôt renommé le 2026-04-13, commit « Rename project from text-generation-webui to textgen » ; licence AGPL-3.0 ; README : « A desktop app for local LLMs. Open source, no telemetry », « 100% offline and private, with zero telemetry, external resources, or remote update requests », « OpenAI/Anthropic-compatible API: Chat, Completions, and Messages endpoints with tool-calling support », « MCP servers are also supported » ; options `--share` « Create a public URL » et `--public-api` « Create a public URL for the API using Cloudflare » ; release v4.7.3 du 2026-05-03 : « Native desktop app » ; dernière release v4.9 du 2026-05-20 ; dernier commit de code le 2026-06-01), consulté le 2026-12-15. <https://github.com/oobabooga/textgen>

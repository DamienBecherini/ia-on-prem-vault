---
title: "Jan.ai"
description: Alternative open-source à ChatGPT qui fait tourner des modèles localement via llama.cpp, avec serveur API local OpenAI-compatible.
sidebar:
  order: 4
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 🔍 Vue d'ensemble rapide

Jan.ai est une application desktop open-source qui permet de télécharger et exécuter des modèles locaux sur votre machine. Le projet met en avant un fonctionnement **100% offline** et une expérience ChatGPT-like personnelle[^1][^2].

Jan expose aussi un serveur API local OpenAI-compatible sur `localhost:1337`, utile pour brancher d'autres outils sur un modèle local sans passer par une API cloud[^3].

> [!tip] Verdict souveraineté
> **✅ Souverain natif** pour l'usage desktop avec modèles locaux. Les connexions à des providers cloud existent, mais elles sont optionnelles.

## 💡 Pourquoi ce projet nous intéresse

Jan est probablement l'entrée la plus simple pour un utilisateur individuel qui veut tester l'IA locale sans comprendre Docker, vLLM ou la configuration d'une UI web.

Il est moins orienté "RAG entreprise" qu'Open WebUI ou AnythingLLM, mais excellent pour le **poste personnel souverain** : installation desktop, modèles GGUF, moteur llama.cpp embarqué dans l'installateur, accélération Metal (Apple Silicon), CUDA 13 (NVIDIA Turing et plus récents) ou Vulkan (AMD, Intel, et NVIDIA Pascal/GTX 10xx), API locale[^5].

## ✅ Points forts

- **Desktop simple** : macOS (Apple Silicon ; sur Mac Intel, les modèles locaux ne sont plus pris en charge depuis la v0.8.5, et la v0.8.4 reste exposée aux failles corrigées en 0.8.8 (dont une RCE en un clic) : préférez un autre outil sur ces machines), Windows, Linux[^5].
- **Modèles locaux** : llama.cpp, GGUF, GPU offload selon plateforme[^2].
- **Offline** : fonctionnement sans Internet après téléchargement des modèles[^1][^2].
- **API locale** : endpoint OpenAI-compatible pour intégrations locales[^3].
- **Télémétrie opt-in** : la documentation Privacy indique qu'aucune donnée n'est collectée tant que l'utilisateur n'a pas accepté l'analytics produit au premier lancement (PostHog EU, identifiant aléatoire, jamais le contenu des conversations) ; avec des modèles locaux, rien ne quitte la machine[^6].

## ⚠️ Limites et risques

- **Mémoire documentaire limitée** : ce n'est pas d'abord un système RAG/knowledge base.
- **Fonctions cloud optionnelles** : l'utilisateur peut connecter OpenAI/Anthropic/Mistral/Groq, ce qui change complètement le verdict souveraineté[^4].
- **API locale à sécuriser** : si l'écoute passe de `127.0.0.1` à `0.0.0.0`, il faut gérer réseau, clé API et CORS. Jan rejette (403) les requêtes dont l'hôte n'est pas localhost, une IP privée ou une entrée de « Trusted Hosts » : déclarez-y votre nom DNS ou votre reverse proxy[^3][^5]. Il vérifie aussi l'origine des requêtes navigateur : une application web hébergée sur une autre machine (une interface de chat qui interroge Jan depuis le navigateur, par exemple) ou une extension de navigateur doit figurer dans « Trusted Hosts ». Les requêtes sans origine navigateur (SDK, scripts, curl) ne sont pas concernées. Le commutateur CORS est appliqué et se retrouve activé après la mise à jour vers la v0.8.8[^7].
- **Pas le meilleur choix multi-utilisateur** : préférer Open WebUI ou AnythingLLM pour une équipe.

## 🔒 Souveraineté et confidentialité

- **Données :** locales en usage desktop local.
- **Modèle :** local via llama.cpp/GGUF ; cloud uniquement si provider externe configuré.
- **Mémoire :** historique local de l'application.
- **Télémétrie :** opt-in (analytics produit refusables au premier lancement) ; rien ne quitte la machine avec des modèles locaux[^6].
- **Mode 100% offline :** oui après téléchargement des modèles.
- **Verdict :** ✅ souverain natif pour usage local ; ⚠️ si providers cloud activés. Ce verdict porte sur le trajet des données, pas sur la sécurité de l'application : voir « Maturité du projet ».

Voir la grille complète : [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Souveraineté & Confidentialité]].

## 🔗 Intégration possible dans ce vault

Jan est idéal comme :

- premier outil pour découvrir les modèles locaux ;
- runtime local personnel derrière un outil compatible OpenAI API ;
- alternative desktop simple au duo Ollama + terminal.

## 📊 Maturité du projet

Projet populaire côté GitHub (environ 46 000 étoiles, v0.8.8 au 2026-10-28), construit sur Tauri et llama.cpp. Aucune version n'est sortie depuis, au 7 décembre 2026, et le dernier commit date du 18 novembre : rythme à surveiller[^8]. **Installez au minimum la v0.8.8**, une mise à jour de sécurité. Jusqu'à la v0.8.7, un lien piégé dans une réponse de modèle ou d'outil MCP permet une exécution de code à distance en un clic (avis critique). Onze avis ont été publiés le 29 octobre 2026, dont deux critiques et cinq de sévérité haute[^8]. L'application est aussi exposée à une CSRF sur l'API locale, à une traversée de chemin hors du dossier de données et à une injection de commandes via le lancement de Claude Code[^7]. La CLI `jan` (agent en terminal) s'installe séparément et l'exécutable se nomme `Jan-Desktop` : adaptez vos scripts[^5]. Il faut distinguer Jan Desktop local de Jan Web / éventuelles offres cloud dans toute recommandation client.

## 🔗 Voir aussi

- [[00-lexique/ollama|Ollama]] · [[06-mise-en-oeuvre/getting-started-with-ollama|🚀 Démarrer avec Ollama]]
- [[04-blueprints/scenario-a-dev-lab|Scénario A]] · [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/open-webui|Open WebUI]]
- [[02-materiel/apu-and-unified-memory|APU & mémoire unifiée]] — poste desktop
- [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Souveraineté]]

## 📚 Sources

[^1]: Jan GitHub README (« Privacy First: Everything runs locally when you want it to »), lu le 2026-10-09. <https://github.com/janhq/jan>
[^2]: Jan — documentation (modèles locaux llama.cpp / GGUF). <https://www.jan.ai/docs>
[^3]: Jan Docs, *API Server* — serveur local OpenAI-compatible sur `localhost:1337`, Trusted Hosts, lu le 2026-10-09. <https://www.jan.ai/docs/desktop/api-server>
[^4]: Jan GitHub README — modèles locaux et intégrations cloud optionnelles. <https://github.com/janhq/jan>
[^5]: janhq, *Jan v0.8.5* — notes de release, section Migration (llama.cpp embarqué, CUDA 13 / Vulkan, fin des backends CUDA 11/12, Mac Intel sans modèles locaux, exécutable `Jan-Desktop`, CLI `jan` séparée, Trusted Hosts GHSA-x6p8-7cp8-c3p6), 2026-10-08 ; v0.8.6 publiée le 2026-10-09. <https://github.com/janhq/jan/releases/tag/v0.8.5>
[^6]: Jan Docs, *Privacy* (« Zero data collection until you say so » : analytics opt-in au premier lancement, PostHog EU, identifiant aléatoire, jamais les conversations, fichiers ni prompts), lu le 2026-10-09. <https://www.jan.ai/docs/desktop/privacy>
[^7]: janhq, *Jan v0.8.8* — notes de release (mise à jour de sécurité : liens ouverts dans le navigateur système, contrôle de l'origine des requêtes navigateur, commutateur CORS effectif, chemins confinés au dossier de données, profil shell Claude Code écrit de façon sûre ; llama.cpp 0.7.0), 2026-10-28 ; avis publiés le 2026-10-29 et corrigés en 0.8.8, dont GHSA-j6hv-vhmg-vpj6 (RCE en un clic, critique), GHSA-66pg-h682-8cmf (CSRF sur l'API locale, élevé), GHSA-9qq3-j6jv-qmpv (traversée de chemin via thread_id, élevé) et GHSA-959c-grmq-2738 (injection de commandes au lancement de Claude Code, élevé). <https://github.com/janhq/jan/releases/tag/v0.8.8> · <https://github.com/janhq/jan/security/advisories>
[^8]: janhq, *jan* : *Security advisories* (11 avis publiés le 2026-10-29 : 2 critical, 5 high, 3 medium, 1 low ; le second critique, GHSA-p283-6wfr-f93j, est corrigé depuis la 0.7.6), *Releases* (dernière : v0.8.8 du 2026-10-28) et historique des commits (dernier le 2026-11-18), décompte API GitHub du 2026-12-07. <https://github.com/janhq/jan/security/advisories> · <https://github.com/janhq/jan/releases> · <https://github.com/janhq/jan/commits>

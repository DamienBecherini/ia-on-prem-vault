---
title: "Hermes Agent"
description: "Assistant personnel ouvert de Nous Research (MIT), joignable par messagerie, avec un moteur local intégré sans compte ; demande avant les commandes dangereuses, mais les exécute sur la machine hôte par défaut."
sidebar:
  order: 8
last_modified: "2026-12-13"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!tip] En bref
> Hermes Agent est un assistant à qui l'on écrit depuis sa messagerie ou son terminal, qui se souvient de vous et qui agit sur l'ordinateur. Il sait télécharger et faire tourner lui-même une IA sur votre machine, sans compte ni clé. Il filtre les commandes dangereuses avant de les lancer, mais ce filtre est confié à une IA, et les commandes tournent par défaut directement sur votre ordinateur. Sa documentation le dit elle-même : seule une isolation par le système protège vraiment.

> [!warning] Verdict : ✅ souverain une fois isolé
> À choisir pour un assistant qui agit : c'est le plus prudent de la sélection, à condition de le faire tourner dans un conteneur ou une machine virtuelle, en version 0.23.4 au moins. Le bulletin CERTFR-2026-ACT-016 vise « les assistants personnels autonomes tels qu'OpenClaw » ; ses recommandations valent aussi pour lui : environnement isolé, sans données sensibles, validation humaine des commandes système[^1].

## ✅ Points forts

- **Son propre moteur local**, le seul de la sélection : il télécharge et gère llama.cpp et choisit la version adaptée à la machine, sans compte, sans clé et sans réseau une fois le modèle téléchargé[^2].
- **Des réglages plus prudents qu'OpenClaw.** Les commandes jugées dangereuses passent par une approbation, et elles sont refusées d'office dans les tâches planifiées et les sessions où personne ne peut répondre[^3].
- **Une messagerie fermée au départ, à ne pas ouvrir.** Sans liste d'utilisateurs autorisés, personne ne peut lui écrire ; les messages privés passent par un appairage. N'y inscrire que des personnes nommées (`GATEWAY_ALLOWED_USERS`)[^3].
- **Une mémoire locale et lisible** : ses notes (`MEMORY.md`) et votre profil (`USER.md`) sont de simples fichiers, relus à chaque session[^4].

## ⚠️ Limites et risques

- **Les commandes tournent sur la machine elle-même, par défaut**[^5].
- **Le filtre est un modèle.** Il lance seul les commandes qu'il juge peu risquées, refuse celles qu'il trouve dangereuses, et ne vous consulte que dans le doute. À régler : `approvals.mode: manual`[^3].
- **Il agit hors du conteneur, même avec Docker.** `terminal.backend: docker` isole les commandes et les fichiers, et `terminal.docker_network: false` leur coupe le réseau[^6] ; mais les serveurs MCP et les extensions restent sur la machine, et sa politique de sécurité y ajoute l'outil d'exécution de code[^5]. Dès qu'il lit du contenu que vous ne maîtrisez pas (web, courriels, canaux partagés), faire tourner Hermes tout entier dans son image Docker, comme cette politique le demande.
- **Il se lance avec la session**, sur les installations faites depuis la 1.0.0 (décembre 2026) : à refuser à l'installation, ou dans Settings → System → Startup[^7].
- **Pas de prime aux bogues** : le projet ne rémunère pas les chercheurs qui lui signalent des failles[^5].
- **Avis de sécurité.** Aucun avis publié sans correctif au 12 décembre 2026. Trois en 2026, dont deux de gravité haute, corrigés au plus tard en 0.23.4 : l'un laissait tout utilisateur admis sur la messagerie lancer des commandes sur la machine, l'autre laissait un fichier d'environnement imposer des variables[^8].

## 🔒 Souveraineté et confidentialité

- **Données** : rien ne sort avec le moteur local. Le démarrage rapide « Free, start now », lui, envoie vos demandes à un modèle hébergé par Nous Research : choisir le moteur local ou votre serveur[^9]. Vos échanges passent aussi par la messagerie que vous branchez.
- **Modèle** : le moteur intégré, ou votre serveur ([[00-lexique/ollama|Ollama]], LM Studio, [[00-lexique/vllm|vLLM]], SGLang), avec au moins 64 000 tokens de [[00-lexique/context-window|contexte]][^9].
- **Mémoire** : des fichiers locaux[^4].
- **Télémétrie** : les statistiques d'usage sont coupées, et demandent un second accord avant tout envoi[^10]. La vérification des mises à jour est active : `updates.check: false`, qui ne s'applique pas à l'application de bureau, dotée de son propre système de mise à jour[^11].
- **Hors ligne** : oui, avec le moteur local et la vérification des mises à jour coupée.

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] · [[00-lexique/prompt-injection|Injection de prompt]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: Hermes Agent Docs, *Local models* (« It downloads and manages the inference engine (llama.cpp) » ; « Nothing leaves your computer: no account, no API key, and no network access after a model is downloaded »), consulté le 2026-12-13. <https://hermesagent.com/docs/user-guide/local-models>
[^3]: Hermes Agent Docs, *Security*, `approvals.mode` (`smart` par défaut), `cron_mode` et `unattended_mode` (`deny`), listes d'utilisateurs (« all users are denied ») et appairage des messages privés, consulté le 2026-12-13. <https://hermesagent.com/docs/user-guide/security>
[^4]: Hermes Agent Docs, *Memory* (`MEMORY.md`, `USER.md`), consulté le 2026-12-13. <https://hermesagent.com/docs/user-guide/features/memory>
[^5]: NousResearch, `SECURITY.md` (« The default runs commands directly on the host » ; § 2.2 : « The only security boundary against an adversarial LLM is the operating system » ; « Hermes Agent does not operate a bug bounty program »), consulté le 2026-12-13. <https://github.com/NousResearch/hermes-agent/blob/main/SECURITY.md>
[^6]: Hermes Agent Docs, *Configuration*, `terminal.docker_network` (« default true »), consulté le 2026-12-12. <https://hermesagent.com/docs/user-guide/configuration>
[^7]: NousResearch, *Release v1.0.0* (« New installs start Hermes at login »), 2026-12-08. <https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0>
[^8]: NousResearch, avis GHSA-8hwc-9vw4-p6q9 (haute, `/goal gate add`), GHSA-p22p-9ph6-gmrh (haute) et GHSA-rfch-f32v-386j (moyenne), consultés le 2026-12-12. <https://github.com/NousResearch/hermes-agent/security/advisories>
[^9]: Hermes Agent Docs, *Quickstart* (« at least 64,000 tokens of context »), consulté le 2026-12-12. <https://hermesagent.com/docs/getting-started/quickstart>
[^10]: NousResearch, `cli-config.yaml.example` (« Shared metrics are disabled by default »), consulté le 2026-12-12. <https://github.com/NousResearch/hermes-agent/blob/main/cli-config.yaml.example>
[^11]: Hermes Agent Docs, *Updating* (« this setting does not control the Desktop application's updater »), consulté le 2026-12-12. <https://hermesagent.com/docs/getting-started/updating>

---
title: "Hermes Agent"
description: "Assistant personnel ouvert de Nous Research (MIT), joignable par messagerie, avec un moteur local intégré sans compte ; demande avant les commandes dangereuses, mais les exécute sur la machine hôte par défaut."
sidebar:
  order: 8
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!tip] En bref
> Hermes Agent est un assistant à qui l'on écrit depuis sa messagerie ou son terminal, qui se souvient de vous et qui agit sur l'ordinateur. Il sait télécharger et faire tourner lui-même une IA sur votre machine, sans compte ni clé. Il filtre les commandes dangereuses avant de les lancer, mais ce filtre est confié à une IA, et les commandes tournent par défaut directement sur votre ordinateur. Sa documentation le dit elle-même : seule une isolation par le système protège vraiment.

> [!warning] Même famille qu'OpenClaw
> Le bulletin CERTFR-2026-ACT-016 vise « les assistants personnels autonomes tels qu'OpenClaw » ; ses recommandations valent pour Hermes Agent : environnement isolé, sans données sensibles, validation humaine des commandes système[^1].

## 🔍 Vue d'ensemble rapide

Hermes Agent est un assistant personnel persistant de Nous Research, sous licence MIT[^2]. Il tourne en ligne de commande, en application de bureau et derrière une passerelle de messagerie (Telegram, Discord, Slack…). Il peut installer et gérer lui-même un moteur llama.cpp et un modèle adapté à la machine : « rien ne quitte votre ordinateur : ni compte, ni clé d'API, ni accès réseau une fois le modèle téléchargé »[^3]. Il accepte aussi tout serveur compatible OpenAI ([[00-lexique/vllm|vLLM]], SGLang, [[00-lexique/ollama|Ollama]]) et LM Studio, avec un modèle d'au moins 64 000 tokens de contexte[^4].

> [!warning] Verdict souveraineté
> **✅ Souverain une fois isolé** : moteur local sans compte, mémoire locale, métriques partagées désactivées par défaut. Mais les commandes s'exécutent sur l'hôte par défaut, et le filtre d'approbation est un modèle : le faire tourner dans un conteneur ou une machine virtuelle (voir « Réglage minimal » plus bas).

## 💡 Pourquoi ce projet nous intéresse

C'est le deuxième assistant personnel ouvert le plus suivi (environ 269 000 étoiles sur GitHub), et le seul de la sélection à embarquer son propre moteur local, sans serveur à installer à côté[^2][^3]. Ses réglages par défaut sont plus prudents que ceux d'OpenClaw : commandes dangereuses filtrées, utilisateurs de messagerie refusés tant qu'on ne les a pas autorisés[^5].

## ✅ Points forts

- Licence MIT, versions fréquentes (v0.23.6 du 2026-12-02)[^2].
- Moteur local intégré, sans compte ni clé[^3].
- Mémoire locale : notes `MEMORY.md` et profil `USER.md` dans `~/.hermes/memories/`, sessions dans une base SQLite locale ; les fournisseurs de mémoire externes (Honcho, Mem0) ne s'ajoutent que par plugin[^6].
- Approbation des commandes dangereuses par défaut, refusées d'office dans les tâches planifiées et les sessions sans personne pour répondre[^5].
- Passerelle de messagerie fermée par défaut : sans liste blanche, « tous les utilisateurs sont refusés » ; appairage par code pour les messages privés[^5].
- Six environnements d'exécution des commandes, dont Docker avec des droits réduits (`--cap-drop ALL`, `no-new-privileges`)[^5].

## ⚠️ Limites et risques

- **Commandes sur l'hôte par défaut.** L'environnement d'exécution par défaut est `local` : « The default runs commands directly on the host »[^7].
- **Le filtre est un modèle.** En mode `smart` (par défaut), un modèle auxiliaire juge le risque : il approuve seul ce qu'il estime peu risqué, refuse ce qu'il juge dangereux, et ne demande à l'humain que dans le doute[^5].
- **L'agent ne s'isole pas lui-même.** La politique de sécurité du projet l'écrit : « la seule frontière de sécurité face à un modèle hostile est le système d'exploitation » ; l'environnement d'exécution des commandes n'isole ni l'outil d'exécution de code, ni les sous-processus MCP, ni les plugins. La posture soutenue pour du contenu non maîtrisé (web, courriel entrant, canaux partagés) est de faire tourner tout le processus dans un conteneur[^7].
- **Trois avis de sécurité en 2026**, dont deux de gravité haute : un utilisateur admis sur la messagerie pouvait lancer des commandes sur l'hôte par `/goal gate add` (corrigé en 0.21.1) ; un fichier d'environnement pouvait imposer des variables arbitraires (corrigé en 0.23.2)[^8].
- **Démarrage rapide hébergé.** Le mode « Free, start now » utilise un modèle hébergé par Nous Research : choisir explicitement le moteur local ou son propre serveur[^4].
- Pas de programme de prime aux bogues[^7].

## 🔒 Souveraineté et confidentialité

- **Données :** envoyées au fournisseur de modèle configuré ; aucune si le moteur local est utilisé[^3].
- **Modèle :** moteur local intégré, ou serveur compatible OpenAI[^3][^4].
- **Mémoire :** fichiers Markdown et SQLite locaux[^6].
- **Télémétrie :** métriques partagées désactivées par défaut, et rien n'est envoyé sans un second accord ; la vérification des mises à jour, elle, est active par défaut (`updates.check`)[^9][^10].
- **Mode 100 % hors ligne :** oui avec le moteur local et la vérification des mises à jour coupée.
- **Verdict :** ✅ souverain une fois isolé dans un conteneur ou une machine virtuelle.

## 🛠️ Réglage minimal

Dans `~/.hermes/config.yaml`[^5][^10][^11] :

```yaml
terminal:
  backend: "docker"      # commandes dans un conteneur durci, pas sur l'hôte
  docker_network: false  # conteneur sans réseau (ouvert par défaut)
approvals:
  mode: manual           # un humain approuve chaque commande dangereuse
updates:
  check: false
```

Pour un assistant joignable depuis l'extérieur (messagerie, courriel, web), faire tourner tout Hermes dans son image Docker, comme le recommande sa politique de sécurité, et n'autoriser que des utilisateurs nommés (`TELEGRAM_ALLOWED_USERS`, `GATEWAY_ALLOWED_USERS`)[^5][^7].

## 📊 Maturité du projet

Projet très actif (MIT, environ 269 000 étoiles), publié par Nous Research, qui vend aussi un accès à des modèles et à des outils hébergés (Nous Portal), facultatif[^2][^4]. Peu d'avis de sécurité publiés au regard de sa diffusion, mais dont un, en décembre 2026, ouvrait l'exécution de commandes à tout utilisateur admis[^8].

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/openclaw|OpenClaw]] — même famille, plus répandu, plus permissif par défaut
- [[05-agents-et-assistants-on-prem/assistants-personnels/index|🧑‍💼 Assistants personnels : comparatif]]
- [[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]]
- [[00-lexique/prompt-injection|Injection de prompt]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: NousResearch, *hermes-agent* (dépôt GitHub : licence MIT, environ 269 000 étoiles, release v0.23.6 du 2026-12-02), consulté le 2026-12-07. <https://github.com/NousResearch/hermes-agent>
[^3]: Hermes Agent Docs, *Local models* (moteur llama.cpp téléchargé et géré ; « Nothing leaves your computer: no account, no API key, and no network access after a model is downloaded »), consulté le 2026-12-07. <https://hermesagent.com/docs/user-guide/local-models>
[^4]: Hermes Agent Docs, *Quickstart* (point d'accès personnalisé : vLLM, SGLang, Ollama ; LM Studio ; « at least 64,000 tokens of context » ; mode « Free, start now » sur le modèle hébergé `nous/welcome` ; Nous Portal facultatif), consulté le 2026-12-07. <https://hermesagent.com/docs/getting-started/quickstart>
[^5]: Hermes Agent Docs, *Security* (`approvals.mode` : `smart` par défaut, `manual`, `off` ; `cron_mode`, `single_query_mode` et `unattended_mode` à `deny` ; environnements d'exécution et durcissement Docker ; « If no allowlists are configured and `GATEWAY_ALLOW_ALL_USERS` is not set, all users are denied »), consulté le 2026-12-07. <https://hermesagent.com/docs/user-guide/security>
[^6]: Hermes Agent Docs, *Memory* (`MEMORY.md`, `USER.md` dans `~/.hermes/memories/` ; sessions dans `~/.hermes/state.db`) et *Memory providers* (fournisseurs externes par plugin, un seul à la fois), consultés le 2026-12-07. <https://hermesagent.com/docs/user-guide/features/memory>
[^7]: NousResearch, *SECURITY.md* (« The only security boundary against an adversarial LLM is the operating system » ; « The default runs commands directly on the host » ; isolation de tout le processus par l'image Docker de Hermes ; pas de bug bounty), consulté le 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/SECURITY.md>
[^8]: NousResearch, avis de sécurité GHSA-8hwc-9vw4-p6q9 (haute, 2026-12-02, CVE-2026-144411, `/goal gate add`, corrigé en 0.21.1), GHSA-p22p-9ph6-gmrh (haute, 2026-11-19, CVE-2026-130164, corrigé en 0.23.2) et GHSA-rfch-f32v-386j (moyenne, 2026-12-07, corrigé en 0.23.4), consultés le 2026-12-07. <https://github.com/NousResearch/hermes-agent/security/advisories>
[^9]: NousResearch, *cli-config.yaml.example* (« Shared metrics are disabled by default » ; envoi seulement avec `send: true`), consulté le 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/cli-config.yaml.example>
[^10]: Hermes Agent Docs, *Updating* (`hermes config set updates.check false` ; « The default is `true` »), consulté le 2026-12-07. <https://hermesagent.com/docs/getting-started/updating>
[^11]: Hermes Agent Docs, *Configuration* (`terminal.docker_network`, « default `true` » ; `false` lance le conteneur avec `--network=none`), consulté le 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/configuration.md>

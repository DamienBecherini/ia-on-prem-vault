---
title: "Nod"
description: "Agent personnel open source de n8n Labs (Apache-2.0, préversion) : données et modèles locaux possibles, mais connexions d'applications par un service hébergé et télémétrie activée par défaut."
sidebar:
  order: 6
last_modified: "2026-12-07"
last_verified: "2026-11-29"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 🔍 Vue d'ensemble rapide

Nod est un agent personnel publié par n8n Labs en **préversion de recherche** le 10 novembre 2026, utilisable sans compte n8n[^1]. Il s'installe en application de bureau (macOS 14 et plus, Windows 11 avec WSL 2, Linux x64 en Flatpak à l'état de préversion) ou sur un serveur, et se pilote depuis l'application, Telegram ou WhatsApp[^2][^3].

Sur le papier, il coche beaucoup de cases on-premise : code sous Apache-2.0, données sur votre machine, modèles locaux possibles. Mais les chemins **activés par défaut** sortent de la machine : le catalogue d'applications passe par un service de connexion hébergé par n8n puis par Composio, et le partage des données d'usage démarre activé[^4][^5].

> [!warning] Verdict souveraineté
> **⚠️ Configurable** — une installation vérifiable est possible (installation depuis les sources, modèle local, vos propres serveurs MCP, télémétrie coupée), mais elle renonce au catalogue d'applications managé, et les vérifications de mises à jour de l'application de bureau continuent de joindre n8n.

## 💡 Pourquoi ce projet nous intéresse

Nod vient de l'équipe de n8n, outil d'automatisation très répandu en auto-hébergement, et il est open source dès sa sortie. Il illustre bien le piège décrit dans la [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|grille de souveraineté]] : « vos données restent chez vous » est vrai pour le stockage, pas pour tout ce qui transite par les intégrations, la recherche web et la télémétrie.

## ✅ Points forts

- **Code ouvert** : licence Apache-2.0 (copyright n8n GmbH) ; un seul composant sous GPL-3.0-or-later, le phonémiseur de la synthèse vocale locale[^6].
- **Données locales** : conversations, tâches et identifiants dans PostgreSQL, sur une machine virtuelle privée (macOS) ou une distribution WSL 2 privée (Windows), ou dans les volumes Docker d'un serveur que vous opérez ; identifiants chiffrés en AES-256-GCM, clé gardée hors de la base[^7][^8].
- **Modèles locaux** : Ollama, LM Studio, vLLM ou llama.cpp, à condition d'avoir un modèle qui gère les appels d'outils et au moins 64 000 tokens de [[00-lexique/context-window|fenêtre de contexte]] ; pas de modèle hébergé par n8n, vos requêtes vont au fournisseur que vous connectez[^9].
- **Mémoire inspectable** : tout ce que Nod retient est visible, modifiable et effaçable dans Réglages → Mémoire, exportable en Markdown ; les notes ne viennent que de vos propres messages, jamais des pages web, e-mails ou résultats d'outils[^10].
- **Connecteurs à vous** : vos propres serveurs MCP (adresses locales acceptées), une API HTTP ou un outil en ligne de commande ; les applications de la communauté s'ajoutent par pull request[^11].
- **Isolation** : commandes exécutées par un utilisateur non privilégié dans un conteneur, navigateur dans un conteneur séparé, clés des fournisseurs gardées dans le processus serveur[^12].

## ⚠️ Limites et risques

- **Catalogue d'applications par un service hébergé** : par défaut, les requêtes aux applications et leurs résultats passent par le service de connexion hébergé par n8n et par Composio, qui garde les jetons d'accès ; une installation depuis les sources ou serveur peut désigner un autre service de connexion[^5][^13].
- **Rétention chez Composio** : la rétention nulle est activée sur le projet Composio par défaut, mais les applications connectées par le « Managed OAuth » de Composio n'en bénéficient pas encore : Composio peut garder le contenu de leurs appels jusqu'à un an dans ses journaux d'exécution[^4].
- **Contrôle des actions confié à un modèle** : avant une action, un modèle vérificateur juge si vous l'avez demandée ; lectures et brouillons passent par défaut, sinon Nod vous demande. Avec un modèle local, ce contrôle utilise par défaut votre modèle à son niveau de raisonnement le plus bas, et les petits modèles décident de façon moins fiable[^9][^14].
- **Deux canaux seulement** : Telegram (chats privés) et WhatsApp, soit par Baileys, un client WhatsApp non officiel (« petit risque de restriction du compte »), soit par l'API Cloud de Meta, en texte seulement ; aucun mécanisme documenté pour ajouter un canal (Matrix, par exemple)[^3].
- **Préversion** : 34 versions en quatre semaines (v0.6.0 le 9 novembre 2026, v0.10.9 le 6 décembre)[^2] ; le comportement et la documentation bougent vite.

## 🔒 Souveraineté et confidentialité

- **Données :** sur votre machine ou votre serveur (PostgreSQL, volumes locaux) ; on ne peut pas encore effacer le seul historique des conversations, « Remove all data » efface tout[^4][^7].
- **Modèle :** fournisseur que vous connectez ; modèles locaux possibles[^9]. Recherche web par Exa par défaut, via son service MCP public sans clé Exa ; Nod n'active ni ne vérifie la rétention nulle chez Exa[^4].
- **Mémoire :** locale, un document d'au plus 256 Kio, visible et effaçable[^10].
- **Télémétrie :** le partage des données d'usage **démarre activé** et part vers le projet PostHog de n8n dans l'UE, même sur une installation indépendante (usage des fonctions, types de tâches, échecs, réponses aux questionnaires ; pas vos messages ni la mémoire). Il se coupe dans Réglages → Privacy & data, ou pour tous avec `NOD_ANALYTICS_ENABLED=false`. Sur un profil de bureau neuf, la première ouverture de la fenêtre d'installation peut partir avant d'atteindre l'interrupteur. Les traces de conversation démarrent désactivées (LangSmith de n8n dans l'UE, 14 jours, pseudonymisées)[^4][^15].
- **Ce qui part quand même :** les vérifications de mises à jour de l'application de bureau (adresse IP, version, plateforme), au démarrage puis toutes les six heures ; la documentation ne décrit pas comment les couper[^4][^16].
- **Mode 100% offline :** non documenté. L'installation télécharge son environnement d'exécution, et avec un modèle local la recherche web, les sites, les applications et les canaux de discussion continuent d'utiliser Internet[^9][^17].
- **Verdict :** ⚠️ configurable.

Voir la grille complète : [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Souveraineté & Confidentialité]].

## 🔗 Intégration possible dans ce vault

Configuration on-premise la plus stricte que permet la documentation :

1. Installation depuis les sources ou sur votre serveur, pour régler l'environnement.
2. Modèle local (Ollama, vLLM…) capable d'appels d'outils, assez gros pour que le contrôle des actions reste fiable.
3. `NOD_ANALYTICS_ENABLED=false`, et pas de traces.
4. Uniquement vos propres serveurs MCP, sans applications du catalogue Composio, ou un service de connexion de confiance à la place de celui de n8n.
5. Une recherche web que vous maîtrisez, ou pas de recherche web.

Même ainsi, gardez en tête que le projet est en préversion et que ses réglages par défaut favorisent la commodité.

## 📊 Maturité du projet

Dépôt public créé le 25 septembre 2026, environ 7 000 étoiles et une cinquantaine de contributeurs au 7 décembre 2026, aucun avis de sécurité publié à cette date[^2]. Sorti le 10 novembre 2026 en « research preview »[^1]. À auditer avant un déploiement client : conditions d'utilisation du service de connexion, rétention chez Composio pour chaque application utilisée, fiabilité du contrôle des actions avec le modèle choisi.

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Souveraineté]] — piège « local-first ≠ souverain »
- [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/hermes-agent|Hermes Agent]] · [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/openclaw|OpenClaw]] — autres assistants qui agissent, joignables par messagerie
- [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/jan-ai|Jan.ai]]
- [[00-lexique/autonomous-agent|Agent autonome]]

## 📚 Sources

[^1]: n8n, *Meet Nod* (préversion de recherche de n8n Labs, sans compte n8n), Ophir Prusak, 2026-11-10. <https://blog.n8n.io/meet-nod>
[^2]: n8n-io, *nod* — dépôt GitHub : README (« Nod is a research preview »), releases (v0.6.0 du 2026-11-09 à v0.10.9 du 2026-12-06 ; macOS 14+, Windows 11 avec WSL 2, Flatpak Linux x64 en préversion), avis de sécurité (aucun), consultés le 2026-11-29 ; releases, étoiles, contributeurs et avis relus le 2026-12-07. <https://github.com/n8n-io/nod> · <https://github.com/n8n-io/nod/releases>
[^3]: Nod, *Telegram and WhatsApp*, consulté le 2026-11-29. <https://nod.n8n.io/docs/use/channels/>
[^4]: Nod, *Privacy* (données, télémétrie, traces, mises à jour, Exa, Composio Managed OAuth), page du 2026-11-27, consultée le 2026-11-29. <https://nod.n8n.io/docs/trust/privacy/>
[^5]: Nod, *Connect apps* (service de connexion hébergé par n8n, Composio, jetons), page du 2026-11-26, consultée le 2026-11-29. <https://nod.n8n.io/docs/connect/apps/>
[^6]: n8n-io, *nod* — `LICENSE` (Apache License 2.0, Copyright 2026 n8n GmbH) et `NOTICE` (Spellophone et eSpeak NG sous GPL-3.0-or-later), consultés le 2026-11-29. <https://github.com/n8n-io/nod/blob/main/LICENSE> · <https://github.com/n8n-io/nod/blob/main/NOTICE>
[^7]: Nod, *Security review* (ce que Nod stocke : PostgreSQL, AES-256-GCM, volumes locaux), consulté le 2026-11-29. <https://nod.n8n.io/docs/trust/security-review/>
[^8]: Nod, *Desktop app* (machine virtuelle Ubuntu privée sur macOS, distribution WSL 2 privée sur Windows) et *Vault* (chiffrement AES-256-GCM, clé hors de la base), consultés le 2026-11-29. <https://nod.n8n.io/docs/deploy/desktop-app/> · <https://nod.n8n.io/docs/trust/vault/>
[^9]: Nod, *Local models* (Ollama, LM Studio, vLLM, llama.cpp ; appels d'outils ; 64 000 tokens de contexte ; contrôle des actions avec le modèle local) et *Models* (fournisseurs connectés), consultés le 2026-11-29. <https://nod.n8n.io/docs/connect/local-models/> · <https://nod.n8n.io/docs/connect/models/>
[^10]: Nod, *Memory* (Réglages → Mémoire, export Markdown, notes issues de vos seuls messages) et *How memory works* (document d'au plus 256 Kio), consultés le 2026-11-29. <https://nod.n8n.io/docs/use/memory/> · <https://nod.n8n.io/docs/how-it-works/memory/>
[^11]: Nod, *MCP, API and CLI* et *Community apps*, consultés le 2026-11-29. <https://nod.n8n.io/docs/connect/mcp-api-cli/> · <https://nod.n8n.io/docs/connect/community-apps/>
[^12]: Nod, *Sandbox and browser*, consulté le 2026-11-29. <https://nod.n8n.io/docs/how-it-works/sandbox-and-browser/>
[^13]: Nod, *Configuration* — section *Apps and Composio* (`NOD_COMPOSIO_PROXY_URL`, défaut `https://composio.n8n.cloud`), consultée le 2026-11-29. <https://nod.n8n.io/docs/deploy/configuration/>
[^14]: Nod, *Approvals* (contrôle des actions par un modèle vérificateur), consulté le 2026-11-29. <https://nod.n8n.io/docs/trust/approvals/>
[^15]: Nod, *Analytics* (`NOD_ANALYTICS_ENABLED`, projet PostHog de n8n même sur une installation indépendante), consulté le 2026-11-29. <https://nod.n8n.io/docs/deploy/analytics/>
[^16]: Nod, *Desktop app* (vérification des mises à jour au démarrage puis toutes les six heures), consulté le 2026-11-29. <https://nod.n8n.io/docs/deploy/desktop-app/>
[^17]: Nod, *Install the desktop app* (téléchargement de l'environnement d'exécution au premier lancement), consulté le 2026-11-29. <https://nod.n8n.io/docs/get-started/install-desktop/>

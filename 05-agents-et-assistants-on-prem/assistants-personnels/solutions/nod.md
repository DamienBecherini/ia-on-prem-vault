---
title: "Nod"
description: "Agent personnel open source de n8n Labs (Apache-2.0, préversion) : données et modèles locaux possibles, mais connexions d'applications par un service hébergé et télémétrie activée par défaut."
sidebar:
  order: 6
last_modified: "2026-12-13"
last_verified: "2026-11-29"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!tip] En bref
> Nod est un assistant personnel gratuit et ouvert, lancé en novembre 2026 par l'équipe de n8n. Il garde vos conversations sur votre machine et peut utiliser une IA installée chez vous. Mais dès que vous le reliez à vos applications (agenda, messagerie…), les échanges passent par des services en ligne, et il envoie d'office des statistiques à son éditeur. C'est encore une version d'essai : à tester, pas à confier à un client.

> [!warning] Verdict : ⚠️ configurable
> À choisir pour essayer un assistant qui agit, avec un modèle local et vos propres serveurs MCP. Pour rester chez vous, il faut renoncer à son catalogue d'applications, qui fait une bonne part de son intérêt.

## ✅ Points forts

- **Ouvert** : licence Apache-2.0 ; seul le phonémiseur de la synthèse vocale locale est sous GPL[^1].
- **Vos données chez vous.** Conversations, tâches et identifiants sont dans une base PostgreSQL, sur une machine virtuelle privée (macOS), une distribution WSL 2 privée (Windows) ou votre serveur ; les identifiants sont chiffrés en AES-256-GCM[^2][^3].
- **Une mémoire que vous contrôlez.** Les notes ne viennent que de vos propres messages ; vous les voyez et les modifiez dans Réglages → Mémoire, et les exportez en Markdown[^4].
- **Vos propres connecteurs** : vos serveurs MCP, une API HTTP ou un outil en ligne de commande[^5].
- **Des actions isolées.** Les commandes tournent sous un utilisateur sans privilèges dans un conteneur, le navigateur dans un autre ; les clés des fournisseurs restent dans le processus serveur[^6].

## ⚠️ Limites et risques

- **Une préversion** (« research preview »), qui change presque chaque jour : à auditer avant tout déploiement[^7].
- **Un modèle local exigeant** : appels d'outils et au moins 64 000 tokens de [[00-lexique/context-window|contexte]]. Les instructions de Nod en prennent environ 20 000 : un serveur resté à 4 096 peut les couper sans message d'erreur[^8].
- **Un modèle juge seul ce qui peut passer.** Lire et préparer des brouillons passe sans demander ; pour le reste, un modèle « vérificateur » juge si vous avez bien demandé l'action, et Nod vous consulte sinon[^9]. Avec un modèle local, c'est ce même modèle, réglé au plus bas de son raisonnement, et la documentation prévient que les petits modèles décident moins bien[^8]. À régler : désigner un modèle plus solide comme vérificateur.
- **Il se lance avec la session**, une fois installé[^3].
- **Deux canaux seulement**, Telegram et WhatsApp. WhatsApp passe par un client non officiel, avec un risque de restriction de votre compte, sauf par l'API Cloud de Meta, qui ne gère que le texte[^10].
- **Avis de sécurité.** Aucun avis publié au 12 décembre 2026[^7], ce qui ne prouve rien pour un projet de moins de trois mois.

## 🔒 Souveraineté et confidentialité

- **Données** : sur votre machine ou votre serveur, sauf ce qui touche à vos applications. Les demandes et leurs résultats passent par un service de n8n, puis par Composio, qui détient les jetons d'accès[^11] et peut garder le contenu des appels jusqu'à un an[^12]. À régler : n'utiliser que vos propres serveurs MCP, ou un autre service de connexion (`NOD_COMPOSIO_PROXY_URL`)[^13].
- **Modèle** : celui que vous connectez ; en local, Ollama, LM Studio, vLLM ou llama.cpp[^8].
- **Recherche web** : par le service public d'Exa[^12].
- **Mémoire** : un document local d'au plus 256 Kio[^14].
- **Télémétrie** : active par défaut, vers n8n, même pour une installation indépendante : fonctions utilisées, types de tâches, réponses aux questionnaires. À régler : `NOD_ANALYTICS_ENABLED=false` et `NOD_FEEDBACK_ENABLED=false`[^15]. Sur un poste neuf, la première ouverture peut partir avant que l'interrupteur soit accessible[^12].
- **Mises à jour** : l'application de bureau les vérifie au démarrage puis toutes les six heures (adresse IP, version, système) ; la documentation ne dit pas comment couper cette vérification[^12][^3].
- **Hors ligne** : non documenté ; l'installation télécharge son environnement d'exécution[^16].

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] · [[00-lexique/autonomous-agent|Agent autonome]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: n8n-io, *nod*, `LICENSE` (Apache License 2.0) et `NOTICE` (GPL-3.0-or-later pour le phonémiseur), consultés le 2026-12-13. <https://github.com/n8n-io/nod/blob/main/LICENSE> · <https://github.com/n8n-io/nod/blob/main/NOTICE>
[^2]: Nod, *Security review* (PostgreSQL ; « AES-256-GCM, bound to owner, record and purpose »), consulté le 2026-12-13. <https://nod.n8n.io/docs/trust/security-review/>
[^3]: Nod, *Desktop app* (« A private WSL 2 distribution » ; machine virtuelle Ubuntu privée sur macOS ; « Nod checks for updates when it starts, every six hours while open » ; « Nod tries to turn on Open at login »), consulté le 2026-12-13. <https://nod.n8n.io/docs/deploy/desktop-app/>
[^4]: Nod, *Memory* (« Notes come only from your own messages » ; « Select Export for a Markdown file »), consulté le 2026-12-13. <https://nod.n8n.io/docs/use/memory/>
[^5]: Nod, *MCP, API and CLI*, consulté le 2026-12-13. <https://nod.n8n.io/docs/connect/mcp-api-cli/>
[^6]: Nod, *Sandbox and browser* (« commands run as an unprivileged user in a workspace container » ; « Provider keys and the owner access key stay in the server process »), consulté le 2026-12-13. <https://nod.n8n.io/docs/how-it-works/sandbox-and-browser/>
[^7]: n8n-io, *nod*, README (« Nod is a research preview »), versions et avis de sécurité, consultés le 2026-12-12. <https://github.com/n8n-io/nod>
[^8]: Nod, *Local models* (« smaller models decide less reliably » ; « some cut Nod's instructions off without an error »), consulté le 2026-12-12. <https://nod.n8n.io/docs/connect/local-models/>
[^9]: Nod, *Approvals*, consulté le 2026-12-12. <https://nod.n8n.io/docs/trust/approvals/>
[^10]: Nod, *Telegram and WhatsApp* (« It uses Baileys, an unofficial WhatsApp client »), consulté le 2026-12-12. <https://nod.n8n.io/docs/use/channels/>
[^11]: Nod, *Connect apps*, consulté le 2026-12-12. <https://nod.n8n.io/docs/connect/apps/>
[^12]: Nod, *Privacy* (« Composio can keep the content of their calls in its execution logs for up to a year »), consulté le 2026-12-12. <https://nod.n8n.io/docs/trust/privacy/>
[^13]: Nod, *Configuration*, section « Apps and Composio », consulté le 2026-12-12. <https://nod.n8n.io/docs/deploy/configuration/>
[^14]: Nod, *How memory works* (« It holds up to 256 KiB »), consulté le 2026-12-13. <https://nod.n8n.io/docs/how-it-works/memory/>
[^15]: Nod, *Analytics* (« including from independent source installations »), consulté le 2026-12-12. <https://nod.n8n.io/docs/deploy/analytics/>
[^16]: Nod, *Install the desktop app* (« the app and its runtime are about 1.8 GB to download »), consulté le 2026-12-13. <https://nod.n8n.io/docs/get-started/install-desktop/>

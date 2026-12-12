---
title: "Nod"
description: "Agent personnel open source de n8n Labs (Apache-2.0, préversion) : données et modèles locaux possibles, mais connexions d'applications par un service hébergé et télémétrie activée par défaut."
sidebar:
  order: 6
last_modified: "2026-12-12"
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
> À choisir pour essayer un assistant qui agit, avec un modèle local et vos propres serveurs MCP. Pour rester chez vous, il faut renoncer à son catalogue d'applications, qui fait une bonne part de son intérêt. Projet en préversion (« research preview »)[^1], qui change presque chaque jour : à auditer avant tout déploiement.
>
> **Modèle local** : Ollama, LM Studio, vLLM ou llama.cpp, avec appels d'outils et au moins 64 000 tokens de [[00-lexique/context-window|contexte]]. Ses instructions en prennent environ 20 000 : un serveur resté à 4 096 peut les couper sans message d'erreur[^2].

## 📤 Ce qui sort de la machine par défaut

- **Des statistiques d'usage vers n8n**, même pour une installation indépendante : fonctions utilisées, types de tâches, réponses aux questionnaires. À régler : `NOD_ANALYTICS_ENABLED=false` et `NOD_FEEDBACK_ENABLED=false`[^3]. Sur un poste neuf, la première ouverture peut partir avant que l'interrupteur soit accessible[^4].
- **Tout ce qui touche à vos applications.** Les demandes et leurs résultats passent par un service de n8n, puis par Composio, qui détient les jetons d'accès[^5] et peut garder le contenu des appels jusqu'à un an[^4]. À régler : n'utiliser que vos propres serveurs MCP, ou un autre service de connexion (`NOD_COMPOSIO_PROXY_URL`)[^6].
- **Les recherches web**, par le service public d'Exa[^4].
- **La vérification des mises à jour** de l'application de bureau, au démarrage puis toutes les six heures (adresse IP, version, système) ; la documentation ne dit pas comment la couper[^4][^7].

Un fonctionnement entièrement hors ligne n'est pas documenté.

## ⚠️ Ce qu'il fait sans demander

- **Lire et préparer des brouillons.** Pour le reste, un modèle « vérificateur » juge si vous avez bien demandé l'action, et Nod vous consulte sinon[^8].
- **Se fier à un petit modèle pour ce contrôle.** Avec un modèle local, c'est ce même modèle, réglé au plus bas de son raisonnement, et la documentation prévient que les petits modèles décident moins bien[^2]. À régler : désigner un modèle plus solide comme vérificateur.
- **Se lancer avec la session**, une fois installé[^7].

WhatsApp passe par un client non officiel, avec un risque de restriction de votre compte, sauf par l'API Cloud de Meta, qui ne gère que le texte[^9].

## 🛡️ Avis de sécurité

Aucun avis publié au 12 décembre 2026[^1], ce qui ne prouve rien pour un projet de moins de trois mois.

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] · [[00-lexique/autonomous-agent|Agent autonome]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: n8n-io, *nod*, README (« Nod is a research preview »), versions et avis de sécurité, consultés le 2026-12-12. <https://github.com/n8n-io/nod>
[^2]: Nod, *Local models* (« smaller models decide less reliably » ; « some cut Nod's instructions off without an error »), consulté le 2026-12-12. <https://nod.n8n.io/docs/connect/local-models/>
[^3]: Nod, *Analytics* (« including from independent source installations »), consulté le 2026-12-12. <https://nod.n8n.io/docs/deploy/analytics/>
[^4]: Nod, *Privacy* (« Composio can keep the content of their calls in its execution logs for up to a year »), consulté le 2026-12-12. <https://nod.n8n.io/docs/trust/privacy/>
[^5]: Nod, *Connect apps*, consulté le 2026-12-12. <https://nod.n8n.io/docs/connect/apps/>
[^6]: Nod, *Configuration*, section « Apps and Composio », consulté le 2026-12-12. <https://nod.n8n.io/docs/deploy/configuration/>
[^7]: Nod, *Desktop app* (« Nod checks for updates when it starts, every six hours while open » ; « Nod tries to turn on Open at login »), consulté le 2026-12-12. <https://nod.n8n.io/docs/deploy/desktop-app/>
[^8]: Nod, *Approvals*, consulté le 2026-12-12. <https://nod.n8n.io/docs/trust/approvals/>
[^9]: Nod, *Telegram and WhatsApp* (« It uses Baileys, an unofficial WhatsApp client »), consulté le 2026-12-12. <https://nod.n8n.io/docs/use/channels/>

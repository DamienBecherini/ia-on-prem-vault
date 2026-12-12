---
title: "AnythingLLM"
description: Application ouverte (MIT) pour interroger ses documents avec un modèle local, en équipe ou sur un poste ; statistiques et recherche web en ligne sont actives par défaut, et aucun mot de passe ne protège une installation neuve.
sidebar:
  order: 3
last_modified: "2026-12-12"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!tip] En bref
> AnythingLLM est une application gratuite et ouverte pour poser des questions à ses propres documents, seul ou en équipe, avec une IA installée chez soi. Tout est dans un seul logiciel : pas d'assemblage à faire. Mais une installation neuve n'a pas de mot de passe, envoie des statistiques à l'éditeur et fait ses recherches web par un service en ligne : trois réglages à changer avant d'y mettre des documents.

> [!warning] Verdict : ⚠️ configurable
> À choisir quand le besoin est d'abord documentaire : des espaces de travail séparés par équipe ou par client, sans monter soi-même l'interface, la base vectorielle et l'import des fichiers. Version 1.11.2 au moins pour l'application de bureau ; mieux vaut la dernière. La licence est MIT ; l'abonnement Pro n'existe que pour l'application de bureau, pas pour Docker[^1].
>
> **Modèle local** : [[00-lexique/ollama|Ollama]] pour le modèle et pour les [[00-lexique/embedding|embeddings]][^2], ou le moteur intégré à l'image Docker, éteint par défaut (`ENABLE_BUILT_IN_LLM=true`)[^3].

## 📤 Ce qui sort de la machine par défaut

- **Des statistiques d'usage anonymes** : `DISABLE_TELEMETRY=true`, ou dans les réglages[^4].
- **Les recherches web**, envoyées à You.com sans que vous ayez rien à configurer. À régler : les désactiver, ou choisir votre propre instance SearXNG[^5].
- **Des téléchargements** de modèles (`cdn.anythingllm.com`) et de fichiers de configuration (GitHub), même avec les statistiques coupées[^4].
- **Vos documents, si vous choisissez un fournisseur en ligne** pour le modèle, les embeddings ou la base vectorielle. Avec les trois en local, l'éditeur décrit un fonctionnement possible sans aucun accès au réseau[^6].

## ⚠️ Pièges

- **Aucun mot de passe au départ.** Sans lui, le serveur accepte toutes les requêtes[^7], et la commande Docker de la documentation ouvre le port 3001 à tout le réseau[^2]. À régler avant d'importer un document : `-p 127.0.0.1:3001:3001`, puis un mot de passe ou le mode multi-utilisateur.
- **Un seul mot de passe donne tout.** En mode mono-utilisateur, quiconque l'a peut changer les réglages et lire toutes les conversations : pour une équipe, passer en mode multi-utilisateur[^8].

## 🛡️ Avis de sécurité

23 avis en 2026, dont un critique : dans l'application de bureau, une réponse piégée du modèle pouvait exécuter du code sur le poste (corrigé en 1.11.2)[^9].

**Un avis de gravité haute n'a pas de correctif déclaré** au 12 décembre 2026 : le serveur accepte les requêtes venues de n'importe quel site, et son code le fait toujours[^10]. Une page web piégée, ouverte dans votre navigateur, pourrait donc interroger votre instance ; l'éditeur juge l'attaque praticable avec Firefox, pas avec Chrome ni Edge. Raison de plus pour mettre un mot de passe : les requêtes sans jeton de connexion sont alors refusées[^7].

## 🔗 Voir aussi

[[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]] · [[04-blueprints/scenario-b-sme-appliance|Scénario B]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: Mintplex Labs, *AnythingLLM Pro overview* (« only available on AnythingLLM Desktop v1.15.0 and later ») et `LICENSE` (MIT), consultés le 2026-12-12. <https://docs.anythingllm.com/pro/overview> · <https://github.com/Mintplex-Labs/anything-llm/blob/master/LICENSE>
[^2]: Mintplex Labs, *How to use Dockerized AnythingLLM* (`-p 3001:3001`), consulté le 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/blob/master/docker/HOW_TO_USE_DOCKER.md>
[^3]: Mintplex Labs, *Release v1.19.0* (« The built-in LLM is off by default »), 2026-10-26. <https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.19.0>
[^4]: Mintplex Labs, README, sections sur la télémétrie et « Other outbound connections », consulté le 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/blob/master/README.md>
[^5]: Mintplex Labs, *AnythingLLM and You.com bring real-time web search to everyone* (« Web search is on from your first chat »), consulté le 2026-12-12. <https://anythingllm.com/blog/you-com-search>
[^6]: Mintplex Labs, *Self-Hosted Terms*, consulté le 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/blob/master/TERMS_SELF_HOSTED.md>
[^7]: Mintplex Labs, `server/utils/middleware/validatedRequest.js` (« if the user simply did not set an Auth token or JWT Secret »), consulté le 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/blob/master/server/utils/middleware/validatedRequest.js>
[^8]: AnythingLLM Docs, *Security & Access* (« Anyone with the password to the instance, if set, will be able to use the instance, change any configuration or settings, and view all chats »), consulté le 2026-12-12. <https://docs.anythingllm.com/features/security-and-access>
[^9]: Mintplex Labs, avis de sécurité, dont GHSA-rrmw-2j6x-4mf2 (critique, 2026-03-13), décompte du 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/security/advisories>
[^10]: Mintplex Labs, avis GHSA-24qj-pw4h-3jmm (2026-03-12) et `server/index.js` (`cors({ origin: true })`), consultés le 2026-12-12. <https://github.com/Mintplex-Labs/anything-llm/security/advisories/GHSA-24qj-pw4h-3jmm> · <https://github.com/Mintplex-Labs/anything-llm/blob/master/server/index.js>

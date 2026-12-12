---
title: "OpenCode"
description: Agent de code en ligne de commande (MIT), le plus suivi au T4 2026, qui trouve tout seul un modèle local Ollama, LM Studio ou vLLM, mais autorise par défaut toutes ses actions.
sidebar:
  order: 1
last_modified: "2026-12-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] En bref
> OpenCode est un assistant qui modifie le code d'un projet depuis le terminal, gratuit et ouvert. Il fonctionne avec une IA installée sur votre propre machine, sans compte chez personne. Mais tel qu'il est livré, il exécute ses commandes et modifie vos fichiers sans rien vous demander : il faut le régler avant de le confier à quelqu'un. Cette page dit quoi régler.

> [!warning] Verdict : ✅ souverain une fois réglé
> À choisir pour un développeur sur son poste : c'est l'agent le plus simple à brancher sur un modèle local. Avant tout usage sur un dépôt réel : restreindre ses permissions, et passer en version 2.2.6 au moins.
>
> **Modèle local** : il trouve seul [[00-lexique/ollama|Ollama]], LM Studio et [[00-lexique/vllm|vLLM]] sur leurs ports habituels, sans compte ; les autres serveurs compatibles OpenAI se déclarent à la main[^1].

## 📤 Ce qui sort de la machine par défaut

- **Vos demandes, si un modèle hébergé prend la place du vôtre.** Les modèles gratuits de l'éditeur figurent d'office dans la liste, et OpenCode prend « le plus récent disponible » quand le modèle configuré manque[^2] ; certains gardent les données reçues pour s'améliorer[^3]. À régler : `model` sur le modèle local, et `OPENCODE_DISABLE_FREE_MODELS=1`.
- **La vérification des mises à jour**, coupée par `"update": "disable"`[^4].
- **Statistiques d'usage** : la documentation n'en décrit aucune. Ce n'est pas une preuve : faire une capture réseau avant un déploiement sensible.

## ⚠️ Ce qu'il fait sans demander

- **Presque tout, par défaut.** Modifier des fichiers, lancer des commandes, lire une page web, sortir du dossier du projet : tout est autorisé, seule la lecture des fichiers `.env` demande un accord. À régler dans `permissions` : `"ask"` pour `shell`, `edit`, `webfetch` et `external_directory`[^5].
- **Sans interface, personne pour approuver.** Ne lancer `opencode run` sans surveillance que dans un conteneur ou une machine virtuelle jetable ([[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code#Ce que montre le tableau|règles communes à ces agents]]).
- **L'accès depuis Internet est à une commande près.** `opencode pair --remote` publie le serveur de la machine par le tunnel d'un tiers, `opentunnel.xyz`. C'est coupé au départ et protégé par un mot de passe, mais la règle qui permet à une entreprise de l'interdire n'arrive qu'avec la prochaine version : d'ici là, bloquer ce domaine sur le réseau[^6].

## 🛡️ Avis de sécurité

Aucun avis publié sans correctif au 12 décembre 2026. Quatre avis en 2026, dont un critique, tous par le serveur local ou son interface web. Le dernier date du 12 décembre : une page web piégée pouvait faire exécuter des commandes sur la machine, de la 2.0.0 à la 2.2.5[^7].

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] · [[00-lexique/appel-outils|Appel d'outils]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: OpenCode Docs, *Providers* (Ollama : « without an account connection » ; ports 11434, 1234 et 8000), consulté le 2026-12-12. <https://opencode.ai/docs/providers/>
[^2]: OpenCode Docs, *Models* (« falls back to the newest available supported model » ; avec le réglage, les modèles gratuits « disappear from the catalog and defaults »), consulté le 2026-12-12. <https://opencode.ai/docs/models/>
[^3]: OpenCode Docs, *Zen*, section sur la confidentialité (« During its free period, collected data may be used to improve the model »), consulté le 2026-12-12. <https://opencode.ai/docs/zen/>
[^4]: OpenCode Docs, *Config* (« When omitted, update defaults to "notify" »), consulté le 2026-12-12. <https://opencode.ai/docs/config/>
[^5]: OpenCode Docs, *Permissions* (politique de base : `{ "action": "*", "resource": "*", "effect": "allow" }` ; « The default policy allows external_directory »), consulté le 2026-12-12. <https://opencode.ai/docs/permissions/>
[^6]: OpenCode Docs, *Enterprise*, section « Remote access » (`experimental.server.pair` : « Next release » ; « Block opentunnel.xyz and *.opentunnel.xyz »), consulté le 2026-12-12. <https://opencode.ai/docs/enterprise/>
[^7]: anomalyco, avis GHSA-6rrh-crf8-pfvx (haute, 2026-12-12), GHSA-632h-h47v-g4x4, GHSA-c83v-7274-4vgp (critique) et GHSA-vxw4-wv6m-9hhh, consultés le 2026-12-12. <https://github.com/anomalyco/opencode/security/advisories>

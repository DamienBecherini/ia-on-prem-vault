---
title: "Codex CLI"
description: Agent de code ouvert d'OpenAI (Apache-2.0), le seul de la sélection qui isole ses commandes et coupe le réseau par défaut ; fonctionne avec Ollama ou LM Studio sans compte, mais envoie par défaut des statistiques d'usage à OpenAI.
sidebar:
  order: 3
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] En bref
> Codex CLI est l'assistant de code d'OpenAI pour le terminal, gratuit et ouvert. Il fonctionne aussi avec une IA installée sur votre machine, sans compte OpenAI. C'est le plus prudent de la sélection : ses commandes tournent dans un espace fermé, sans accès à Internet. En revanche, il envoie par défaut des statistiques d'usage à OpenAI et propose une recherche web hébergée chez OpenAI : deux lignes de réglage les coupent.

## 🔍 Vue d'ensemble rapide

Codex CLI est un agent de code en ligne de commande publié par OpenAI sous licence Apache-2.0[^1]. Avec l'option `--oss`, il travaille avec un modèle servi par [[00-lexique/ollama|Ollama]] ou LM Studio ; tout autre serveur compatible OpenAI ([[00-lexique/vllm|vLLM]], llama.cpp) se déclare comme fournisseur personnalisé, sans clé[^2]. L'écran de connexion n'apparaît que pour les fournisseurs qui demandent une authentification OpenAI : le code source le saute pour les fournisseurs locaux[^3]. `codex exec` lance une tâche sans interface, pour un script ou une chaîne d'intégration continue[^4].

> [!warning] Verdict souveraineté
> **✅ Souverain une fois réglé** : modèle local sans compte, commandes isolées et réseau coupé par défaut. Mais des statistiques d'usage partent par défaut vers OpenAI, et l'outil de recherche web interroge par défaut un index tenu par OpenAI : couper les deux (voir « Réglage minimal » plus bas).

## 💡 Pourquoi ce projet nous intéresse

C'est le seul agent de la sélection dont les réglages par défaut protègent la machine : les commandes tournent dans un bac à sable fourni par le système d'exploitation, sans accès réseau, et ne peuvent écrire que dans le dossier de travail[^5]. Pour un [[00-lexique/agent-custodian|agent custodien]], c'est le plus court chemin vers une exécution sans surveillance qui reste contenue. Il est aussi très suivi (environ 137 000 étoiles sur GitHub)[^1].

## ✅ Points forts

- Licence Apache-2.0, versions fréquentes (rust-v0.174.0 du 2026-12-04)[^1].
- **Bac à sable par défaut**, propre à chaque système : Seatbelt sur macOS, bubblewrap et seccomp sur Linux et WSL2, bac à sable natif sous Windows ; « par défaut, pas d'accès réseau, et l'écriture limitée à l'espace de travail actif »[^5].
- Permissions prudentes : dans un dossier suivi par git, mode « Auto » (écriture dans l'espace de travail, demande d'accord pour en sortir) ; hors git, lecture seule[^5]. `codex exec` démarre en lecture seule[^4].
- Les fichiers de configuration d'un projet ne peuvent pas changer le fournisseur de modèle ni la télémétrie : un dépôt cloné ne peut pas rediriger vos requêtes[^6].
- Un seul avis de sécurité publié sur le dépôt, en 2025 (contournement du bac à sable par une erreur de configuration des chemins), aucun en 2026[^7].

## ⚠️ Limites et risques

- **Statistiques d'usage envoyées à OpenAI par défaut.** La documentation l'écrit : « par défaut, Codex renvoie périodiquement à OpenAI une petite quantité de données anonymes d'usage et de santé ». Elle ne dit pas si c'est le cas avec un fournisseur local ; à couper dans tous les cas[^8].
- **Recherche web chez OpenAI par défaut.** L'outil de recherche web est actif par défaut en mode `"cached"`, qui sert les résultats d'un index tenu par OpenAI ; en accès complet (`--yolo`), il passe en recherche en direct[^6][^9].
- **Éditeur américain.** Le projet est ouvert et forkable, mais sa feuille de route dépend d'OpenAI, dont le produit principal reste le service en ligne.
- **Intégration à GitHub pensée pour le cloud.** L'action GitHub officielle s'appuie sur une clé d'API OpenAI ; pour un modèle local, il faut lancer `codex exec` soi-même sur un exécuteur interne[^10].
- La qualité dépend du modèle local (voir [[03-stack-logicielle/choose-your-model|Choisir son modèle]]).

## 🔒 Souveraineté et confidentialité

- **Données :** envoyées au fournisseur de modèle configuré ; statistiques d'usage vers OpenAI sauf réglage contraire[^8].
- **Modèle :** local par `--oss` (Ollama, LM Studio) ou fournisseur personnalisé[^2].
- **Télémétrie :** statistiques d'usage actives par défaut (`[analytics] enabled = false` les coupe) ; export OpenTelemetry désactivé par défaut ; envoi d'un retour par `/feedback` seulement à la demande (`[feedback] enabled = false` le retire)[^8][^6].
- **Mode 100 % hors ligne :** à obtenir par réglage (statistiques, recherche web, vérification des mises à jour) ; non mesuré dans ce guide par une capture réseau.
- **Verdict :** ✅ souverain une fois réglé, avec la meilleure isolation par défaut de la sélection.

## 🛠️ Réglage minimal

Dans `~/.codex/config.toml` (les clés simples avant les sections)[^2][^6][^8] :

```toml
oss_provider = "ollama"              # ou "lmstudio"
web_search = "disabled"
check_for_update_on_startup = false

[analytics]
enabled = false

[feedback]
enabled = false
```

Puis `codex --oss` en interactif, ou `codex exec --oss --sandbox workspace-write "<tâche>"` pour une tâche planifiée, dans une branche dédiée et avec la revue humaine au moment de la fusion (voir [[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|Workflow]]). Ne jamais utiliser `--dangerously-bypass-approvals-and-sandbox` hors d'une machine virtuelle dédiée[^4].

## 📊 Maturité du projet

Projet très actif (Apache-2.0, environ 137 000 étoiles, plusieurs versions par semaine), réécrit en Rust ; la documentation est répartie entre developers.openai.com et learn.chatgpt.com, et certaines options changent vite (`--full-auto` a été retiré au profit de `--sandbox workspace-write`)[^1][^4].

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|🧰 Agents de code : comparatif]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode|OpenCode]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose|Goose]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands|OpenHands]]
- [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: openai, *codex* (dépôt GitHub : licence Apache-2.0, environ 137 000 étoiles, release rust-v0.174.0 du 2026-12-04), consulté le 2026-12-07. <https://github.com/openai/codex>
[^2]: OpenAI, *Codex : Advanced configuration*, section « OSS mode (local providers) » (« Codex can run against a local "open source" provider such as Ollama or LM Studio when you pass `--oss` » ; `oss_provider` ; fournisseurs personnalisés par `model_providers`), consulté le 2026-12-07. <https://developers.openai.com/codex/config-advanced>
[^3]: openai/codex, `codex-rs/tui/src/lib.rs`, fonction `should_show_login_screen` (« For OSS/other providers, skip login entirely »), branche `main` consultée le 2026-12-07. <https://github.com/openai/codex/blob/main/codex-rs/tui/src/lib.rs>
[^4]: OpenAI, *Codex : Non-interactive mode* (« By default, `codex exec` runs in a read-only sandbox » ; « `--full-auto` is no longer supported ») et *CLI reference* (`--dangerously-bypass-approvals-and-sandbox` à éviter hors d'une machine virtuelle dédiée), consultés le 2026-12-07. <https://developers.openai.com/codex/noninteractive> · <https://developers.openai.com/codex/cli/reference>
[^5]: OpenAI, *Agent approvals & security* (« By default, the agent runs with network access turned off » ; « Defaults include no network access and write permissions limited to the active workspace » ; dossiers suivis par git : `Auto`, autres : `read-only` ; Seatbelt sur macOS, `bwrap` et `seccomp` sur Linux), consulté le 2026-12-07. <https://learn.chatgpt.com/docs/agent-approvals-security>
[^6]: OpenAI, *Codex : Configuration reference* (`web_search` : « default: "cached"; cached uses an OpenAI-maintained index » ; `feedback.enabled` ; `check_for_update_on_startup` ; clés ignorées dans un `.codex/config.toml` de projet, dont `model_provider` et `otel`), consulté le 2026-12-07. <https://developers.openai.com/codex/config-reference>
[^7]: openai/codex, avis de sécurité GHSA-w5fx-fh39-j5rw (CVE-2025-59532, haute, 2025-09-19, « Sandbox bypass due to bug in path configuration logic »), seul avis publié sur le dépôt au 2026-12-07. <https://github.com/openai/codex/security/advisories>
[^8]: OpenAI, *Codex : Advanced configuration*, section « Metrics » (« By default, Codex periodically sends a small amount of anonymous usage and health data back to OpenAI » ; `[analytics] enabled = false`) et section « Feedback controls », consulté le 2026-12-07. <https://developers.openai.com/codex/config-advanced>
[^9]: OpenAI, *Codex : Config basics* (« Codex enables web search by default for local chats and serves results from a web search cache »), consulté le 2026-12-07. <https://developers.openai.com/codex/config-basic>
[^10]: OpenAI, *Codex GitHub Action* (`openai/codex-action@v1` ; prérequis : clé OpenAI enregistrée comme secret GitHub), consulté le 2026-12-07. <https://learn.chatgpt.com/docs/github-action>

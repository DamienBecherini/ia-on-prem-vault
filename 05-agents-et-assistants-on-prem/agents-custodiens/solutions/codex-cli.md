---
title: "Codex CLI"
description: Agent de code ouvert d'OpenAI (Apache-2.0), le seul de la sélection qui isole ses commandes et coupe le réseau par défaut ; fonctionne avec Ollama ou LM Studio sans compte, mais envoie par défaut des statistiques d'usage à OpenAI.
sidebar:
  order: 3
last_modified: "2026-12-13"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] En bref
> Codex CLI est l'assistant de code d'OpenAI pour le terminal, gratuit et ouvert. Il fonctionne aussi avec une IA installée sur votre machine, sans compte OpenAI. C'est le plus prudent de la sélection : ses commandes tournent dans un espace fermé, sans accès à Internet. En revanche, il envoie par défaut des statistiques d'usage à OpenAI et propose une recherche web hébergée chez OpenAI : deux lignes de réglage les coupent.

> [!warning] Verdict : ✅ souverain une fois réglé
> À choisir pour une tâche qui tourne sans surveillance : c'est le seul agent de la sélection dont les réglages par défaut protègent la machine. Avant usage : couper les envois vers OpenAI.

## ✅ Points forts

- **Ouvert** : licence Apache-2.0[^1].
- **Un bac à sable par défaut**, fourni par le système : Seatbelt sur macOS, bubblewrap et seccomp sur Linux et WSL2, un bac à sable propre à Windows. Par défaut, pas de réseau, et l'écriture limitée au dossier de travail[^2].
- **Des permissions prudentes.** Dans un dossier suivi par git, il écrit dans le dossier de travail et demande pour en sortir ; ailleurs, il ne fait que lire[^2]. `codex exec`, sans interface, démarre en lecture seule[^3].
- **Un dépôt cloné ne peut pas rediriger vos requêtes** : Codex ignore le fournisseur de modèle et la télémétrie écrits dans la configuration d'un projet[^4].

## ⚠️ Limites et risques

- **Il écrit et lance des commandes sans demander** dans le dossier de travail, s'il est suivi par git. Il demande pour sortir du dossier ou accéder au réseau[^2].
- **Sans interface, il ne fait que lire.** Pour le laisser modifier, `codex exec --sandbox workspace-write`, dans une branche dédiée et avec une revue humaine à la fusion[^3].
- **Une option retire toutes les protections.** `--dangerously-bypass-approvals-and-sandbox` (`--yolo`) : jamais hors d'une machine virtuelle dédiée[^5]. Elle fait aussi passer la recherche web en direct[^4].
- **L'intégration à GitHub est pensée pour le cloud.** L'action GitHub officielle demande une clé d'OpenAI : avec un modèle local, lancer `codex exec` sur son propre exécuteur[^6].
- **Un éditeur américain.** Le projet est ouvert et peut être repris par d'autres, mais sa feuille de route dépend d'OpenAI, dont le produit principal reste le service en ligne.
- **La qualité dépend du modèle local** (voir [[03-stack-logicielle/choose-your-model|Choisir son modèle]]).
- **Avis de sécurité.** Aucun avis publié en 2026 (relevé du 12 décembre). Le seul du dépôt, un contournement du bac à sable, date de septembre 2025 et est corrigé depuis la 0.39.0[^7].

## 🔒 Souveraineté et confidentialité

- **Données** : envoyées au fournisseur de modèle choisi, plus des statistiques d'usage vers OpenAI. La documentation ne dit pas si elles partent aussi avec un modèle local : les couper dans tous les cas, `[analytics] enabled = false`[^8].
- **Modèle** : `codex --oss` avec [[00-lexique/ollama|Ollama]] ou LM Studio[^8], sans écran de connexion[^9] ; un autre serveur compatible OpenAI ([[00-lexique/vllm|vLLM]], llama.cpp) se déclare comme fournisseur personnalisé[^8].
- **Recherche web** : active par défaut, et servie par un index que tient OpenAI. À régler : `web_search = "disabled"`[^10][^4].
- **Télémétrie** : l'export OpenTelemetry est coupé par défaut[^8]. Un retour envoyé par `/feedback` ne part qu'à la demande ; `[feedback] enabled = false` retire la commande[^4].
- **Mises à jour** : vérifiées au démarrage, sauf avec `check_for_update_on_startup = false`[^4].
- **Hors ligne** : à obtenir par ces réglages. Le guide n'a pas vérifié ces coupures par une capture réseau.

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: openai, *codex*, licence Apache-2.0, consulté le 2026-12-13. <https://github.com/openai/codex>
[^2]: OpenAI, *Agent approvals & security* (« Defaults include no network access and write permissions limited to the active workspace » ; « Linux uses bwrap plus seccomp by default » ; Seatbelt sur macOS ; bac à sable Windows ; « In Windows Subsystem for Linux 2 (WSL2), Codex uses the Linux sandbox implementation » ; dossiers suivis par git : `Auto`, autres : `read-only`), consulté le 2026-12-13. <https://learn.chatgpt.com/docs/agent-approvals-security>
[^3]: OpenAI, *Codex : Non-interactive mode* (« By default, `codex exec` runs in a read-only sandbox »), consulté le 2026-12-12. <https://developers.openai.com/codex/noninteractive>
[^4]: OpenAI, *Codex : Configuration reference* (`web_search` : « cached uses an OpenAI-maintained index » ; « if you use --yolo […] it defaults to "live" » ; `feedback.enabled` ; `check_for_update_on_startup` ; clés ignorées dans un `.codex/config.toml` de projet), consulté le 2026-12-12. <https://developers.openai.com/codex/config-reference>
[^5]: OpenAI, *Codex : CLI reference*, `--dangerously-bypass-approvals-and-sandbox`, consulté le 2026-12-07. <https://developers.openai.com/codex/cli/reference>
[^6]: OpenAI, *Codex GitHub Action*, prérequis, consulté le 2026-12-07. <https://learn.chatgpt.com/docs/github-action>
[^7]: openai/codex, avis GHSA-w5fx-fh39-j5rw (haute, 2025-09-19), consulté le 2026-12-12. <https://github.com/openai/codex/security/advisories>
[^8]: OpenAI, *Codex : Advanced configuration*, sections « OSS mode (local providers) », « Metrics » (« By default, Codex periodically sends a small amount of anonymous usage and health data back to OpenAI ») et OpenTelemetry (« Disabled by default; opt in via [otel] »), consulté le 2026-12-13. <https://developers.openai.com/codex/config-advanced>
[^9]: openai/codex, `codex-rs/tui/src/lib.rs`, fonction `should_show_login_screen` (« For OSS/other providers, skip login entirely »), consulté le 2026-12-12. <https://github.com/openai/codex/blob/main/codex-rs/tui/src/lib.rs>
[^10]: OpenAI, *Codex : Config basics* (« Codex enables web search by default for local chats and serves results from a web search cache »), consulté le 2026-12-13. <https://developers.openai.com/codex/config-basic>

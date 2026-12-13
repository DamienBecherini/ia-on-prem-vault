---
title: "🧰 Agents de code : comparatif"
description: "Quels agents de code ouverts fonctionnent avec un modèle local sans compte, ce que chacun envoie hors de la machine par défaut, ce qu'il fait sans demander, et ceux qui sont sortis de la sélection."
sidebar:
  order: 7
last_modified: "2026-12-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/vision-agent-custodian"
  - "03-stack-logicielle/choose-your-model"
---

> [!tip] En bref
> Un agent de code est un programme qui modifie un projet à votre place : il lit les fichiers, les change, lance des commandes. Beaucoup fonctionnent avec une IA installée chez vous, sans compte. Deux questions départagent ceux qui le permettent : qu'envoient-ils ailleurs sans qu'on le leur demande, et que font-ils sans vous demander votre accord ? Cette page répond pour chacun, et dit lesquels le guide recommande.

État au 7 décembre 2026. Les étoiles GitHub, les versions et les avis de sécurité sont relevés ce jour-là ; les réglages par défaut viennent de la documentation de chaque projet, lue à la source.

## Ce qui donne droit à une fiche

Le guide ne détaille que les agents qu'il recommande. Quatre conditions, toutes nécessaires :

1. **Projet vivant** : versions régulières, avis de sécurité traités.
2. **Licence ouverte** au sens de l'OSI (MIT, Apache-2.0…).
3. **Modèle local sans compte** : fonctionne avec un serveur local ([[00-lexique/ollama|Ollama]], [[00-lexique/vllm|vLLM]], LM Studio, llama.cpp) sans se connecter chez l'éditeur.
4. **Utilisable sans interface**, pour une tâche planifiée d'[[00-lexique/agent-custodian|agent custodien]].

Les autres tiennent en une ligne dans le tableau. Aucun outil de cette page n'a été essayé avec un modèle local pour ce guide : la qualité du résultat dépend surtout du modèle (voir [[03-stack-logicielle/choose-your-model|Choisir son modèle]]).

## Les agents recommandés

| Agent | Licence | Modèle local sans compte | Ce qui sort par défaut (modèle local) | Ce qu'il fait sans demander |
| :-- | :-- | :-- | :-- | :-- |
| [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode\|OpenCode]] | MIT | Oui, Ollama, LM Studio et vLLM détectés seuls[^1] | Vérification des mises à jour ; aucune statistique d'usage documentée[^1] | Tout : fichiers, commandes, accès hors du projet ; seule la lecture des `.env` est demandée[^1] |
| [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose\|Goose]] | Apache-2.0 | Oui, Ollama, LM Studio, Docker Model Runner, moteur intégré[^2] | Statistiques d'usage seulement sur accord, demandé au premier lancement[^2] | Tout : le mode autonome est celui par défaut[^2] |
| [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli\|Codex CLI]] | Apache-2.0 | Oui, `--oss` pour Ollama et LM Studio[^3] | Statistiques d'usage vers OpenAI ; recherche web par un index d'OpenAI[^3] | Écrit dans le dossier de travail, dans un bac à sable sans réseau ; demande pour en sortir[^3] |
| [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands\|OpenHands]] | MIT | Oui, Ollama, LM Studio, vLLM, SGLang (sources dans sa fiche) | Un signal d'installation ; les autres statistiques sur accord | Tout : confirmation désactivée, et aucun bac à sable si on l'installe par npm ; dans un conteneur avec Docker |

OpenCode, Goose et Codex CLI ne demandent aucun compte chez l'éditeur avec un modèle local. Tous s'emploient sans interface : `opencode run`, `goose run`, `codex exec`, automatisations d'Agent Canvas.

## Les autres agents, en une ligne

| Agent | Licence | Pourquoi pas de fiche |
| :-- | :-- | :-- |
| Cline (CLI) | Apache-2.0 | Modèle local sans clé (Ollama, LM Studio), mais télémétrie active par défaut, et une consigne passée en ligne de commande s'exécute en mode « yolo », sans aucune approbation. Trois avis de sécurité en 2026, dont un critique, et une version piégée publiée sur npm sans autorisation en février[^4] |
| Pi | MIT | Modèle local par un fichier `models.json`, statistiques seulement sur accord ; mais Pi ne demande pas d'accord avant ses actions et n'a pas de bac à sable (sa documentation conseille de le lancer dans un conteneur ou une machine virtuelle), et contacte `pi.dev` au démarrage. Quatre avis en 2026, dont un de gravité haute[^5] |
| Qwen Code | Apache-2.0 | Modèle local par un serveur compatible OpenAI, mais statistiques d'usage actives par défaut, envoyées à Alibaba Cloud ; mode par défaut « Auto », où un modèle classe les actions et approuve celles qu'il juge sûres[^6] |
| Mistral Vibe | Apache-2.0 | Modèle local par tout serveur compatible OpenAI, et un réglage hors ligne documenté ; mais télémétrie vers Mistral et vérification quotidienne des mises à jour actives par défaut, et les modifications de fichiers sont approuvées d'office (les commandes shell restent demandées)[^7] |
| Kilo Code (CLI) | MIT | Fork d'OpenCode ; modèle local par Ollama ou LM Studio, mais télémétrie active par défaut dans la CLI. Sa documentation annonce une demande avant chaque outil, ce que le code hérité d'OpenCode ne confirme pas : à vérifier avant usage[^8] |
| mini-swe-agent | MIT | Très court, modèle local par LiteLLM, aucune télémétrie trouvée dans le code, demande avant chaque commande par défaut ; mais aucune isolation (les commandes tournent directement sur la machine), dernière version en juillet 2026 et dernier commit en septembre[^9] |
| Gemini CLI | Apache-2.0 | Pas de modèle local documenté : connexion à Google obligatoire (compte, clé d'API Gemini ou Vertex AI)[^10] |
| Crush | FSL-1.1-MIT | Licence qui n'est pas ouverte au sens de l'OSI : chaque version ne passe sous MIT qu'à son deuxième anniversaire[^11] |

## Ce que montre le tableau

Un seul agent, Codex CLI, protège la machine par défaut. Les autres exécutent des commandes sans demander tant qu'on ne les a pas réglés, et presque tous ont eu en 2026 un avis de sécurité qui menait à l'exécution de commandes. La règle pratique vaut pour tous :

- régler les permissions avant le premier usage (chaque fiche dit quoi régler) ;
- couper ce qui sort de la machine (statistiques d'usage, recherche web, mises à jour) ;
- pour une tâche sans surveillance, lancer l'agent dans un conteneur ou une machine virtuelle jetable, sans secret, avec une sortie réseau limitée au serveur de modèle ;
- garder la décision humaine au moment de la fusion (voir [[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|Workflow]] et [[06-mise-en-oeuvre/local-inference-security|Sécurité de l'inférence locale]]).

## Lequel choisir

| Situation | Choix |
| :-- | :-- |
| Un développeur, sur son poste, modèle local | [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode\|OpenCode]] (le plus simple à brancher) ou [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli\|Codex CLI]] (le plus prudent par défaut) |
| Tâche planifiée sans surveillance | [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli\|Codex CLI]] dans son bac à sable, ou tout agent dans un conteneur jetable |
| Agent qui dépasse le code (extensions, recettes, application de bureau) | [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose\|Goose]] |
| Plateforme avec interface, automatisations et exécution dans Docker | [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands\|OpenHands]] |

## Sortis de la sélection

| Outil | Retiré le | Raison |
| :-- | :-- | :-- |
| Aider | 2026-12-07 (fiche supprimée) | Développement arrêté : aucun commit depuis le 2026-05-22, dernière version v0.86.0 du 2025-08-09.[^12] |
| Cursor CLI | 2026-12-07 (fiche supprimée) | Service en ligne : toutes les requêtes passent par les serveurs de Cursor, même avec sa propre clé d'API, et aucun modèle local n'est possible ; Cursor appartient à SpaceX depuis août 2026[^13] |
| CLI d'OpenHands | 2026-12-07 | N'est plus maintenue selon sa documentation, qui renvoie vers Agent Canvas ; OpenHands garde sa fiche[^14] |

## 📚 Sources

[^1]: OpenCode Docs, *Providers*, *Permissions* et *Config*, consultés le 2026-12-07 ; détail et citations dans la [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode|fiche OpenCode]]. <https://opencode.ai/docs/providers/> · <https://opencode.ai/docs/permissions/> · <https://opencode.ai/docs/config/>
[^2]: Goose Docs, *Supported LLM Providers*, *Usage Data* et *goose Permission Modes* (« Autonomous Mode is applied by default »), consultés le 2026-12-07 ; détail dans la [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose|fiche Goose]]. <https://goose-docs.ai/docs/getting-started/providers> · <https://goose-docs.ai/docs/guides/usage-data> · <https://goose-docs.ai/docs/guides/managing-tools/goose-permissions>
[^3]: OpenAI, *Codex : Advanced configuration* (mode OSS ; « By default, Codex periodically sends a small amount of anonymous usage and health data back to OpenAI »), *Configuration reference* (`web_search` par défaut `"cached"`, index tenu par OpenAI) et *Agent approvals & security* (« Defaults include no network access and write permissions limited to the active workspace »), consultés le 2026-12-07 ; détail dans la [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli|fiche Codex CLI]]. <https://developers.openai.com/codex/config-advanced> · <https://developers.openai.com/codex/config-reference> · <https://learn.chatgpt.com/docs/agent-approvals-security>
[^4]: Cline, documentation : *Telemetry* (« Telemetry is on by default in the VS Code and JetBrains extensions, Cline Desktop and the CLI, whether you sign in to a Cline account or use your own API keys »), *CLI reference* (« Runs in yolo mode by default ») et *Authorizing with Cline* (« Local runtime (Ollama/LM Studio): no key needed ») ; avis GHSA-5c57-rqjx-35g2 (critique, 2026-05-08), GHSA-3cj3-hqcr-g934 (haute, 2026-06-23) et GHSA-9ppg-jx86-fqw7 (2026-02-17, publication non autorisée de `cline@2.3.0` sur npm) ; dépôt : Apache-2.0, CLI v3.0.76 du 2026-11-26. Consultés le 2026-12-07. <https://github.com/cline/cline/blob/main/docs/enterprise-solutions/monitoring/telemetry.mdx> · <https://github.com/cline/cline/blob/main/docs/cli/cli-reference.mdx> · <https://github.com/cline/cline/security/advisories>
[^5]: earendil-works, *pi*, documentation : *Security* (« it does not ask for approval before every tool call » ; « lack of a built-in sandbox »), *Models* (Ollama, LM Studio, vLLM, SGLang par un point d'accès compatible), *Environment variables* (`PI_OFFLINE` : « Disable automatic startup network requests to `pi.dev` ») ; avis de 2026 dont GHSA-jfgx-wxx8-mp94 (haute, 2026-06-08) ; dépôt : MIT, environ 126 000 étoiles, v1.8.0 du 2026-12-03. Consultés le 2026-12-07. <https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md> · <https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/models.md> · <https://github.com/earendil-works/pi/security/advisories>
[^6]: QwenLM, *qwen-code*, documentation : *Model providers* (« Most local inference servers (vLLM, Ollama, LM Studio, etc.) provide an OpenAI-compatible API endpoint »), *Terms of Service and Privacy* (« Usage statistics are enabled by default for all authentication methods » ; envoi vers un point de collecte Alibaba Cloud RUM), *Approval mode* (« Auto Mode (default) ») ; dépôt : Apache-2.0, v0.29.5 du 2026-12-06. Consultés le 2026-12-07. <https://github.com/QwenLM/qwen-code/blob/main/docs/users/support/tos-privacy.md> · <https://github.com/QwenLM/qwen-code/blob/main/docs/users/features/approval-mode.md>
[^7]: Mistral AI, *Vibe Code* : *Safety, approvals and permissions* (`accept-edits` : « Default. Auto-approves file edits. Still asks for shell commands and other sensitive tools. »), *Configuration* (`enable_telemetry` et `enable_update_checks` à `true` par défaut) et *Offline models* (« supports any model served behind an OpenAI-compatible API » ; réglage où « the CLI does not contact `mistral.ai` or any other external service ») ; dépôt `mistralai/mistral-vibe` : Apache-2.0, v3.2.1 du 2026-12-03. Consultés le 2026-12-07. <https://docs.mistral.ai/vibe/code/safety-approvals-permissions> · <https://docs.mistral.ai/vibe/code/cli/configuration> · <https://docs.mistral.ai/vibe/code/cli/offline-models>
[^8]: Kilo, documentation : *Product telemetry and crash reports* (« Product telemetry is enabled by default in the standalone CLI and Kilo Desktop »), *CLI* ; README du dépôt `Kilo-Org/kilocode` (« Kilo CLI is a fork of OpenCode » ; MIT, v7.8.40 du 2026-11-27). Consultés le 2026-12-07. <https://kilo.ai/docs/getting-started/settings/product-telemetry> · <https://kilo.ai/docs/cli> · <https://github.com/Kilo-Org/kilocode>
[^9]: SWE-agent, *mini-swe-agent*, documentation : *mini* (« `mini` starts in `confirm` mode by default »), *Environments* (environnement `local` par défaut : « No isolation »), *Local models* (LiteLLM) ; dépôt : MIT, v2.4.6 du 2026-07-23, dernier commit sur `main` le 2026-09-03. Consultés le 2026-12-07. <https://github.com/SWE-agent/mini-swe-agent/blob/main/docs/usage/mini.md> · <https://github.com/SWE-agent/mini-swe-agent/blob/main/docs/advanced/environments.md>
[^10]: Google, *gemini-cli*, documentation *Authentication* (« To use Gemini CLI, you'll need to authenticate with Google. ») et *Configuration* (`privacy.usageStatisticsEnabled` : `true` par défaut) ; dépôt : Apache-2.0, v0.72.1 du 2026-12-07. Consultés le 2026-12-07. <https://github.com/google-gemini/gemini-cli/blob/main/docs/get-started/authentication.mdx> · <https://github.com/google-gemini/gemini-cli/blob/main/docs/reference/configuration.md>
[^11]: Charmbracelet, *crush*, `LICENSE.md` (Functional Source License 1.1, MIT Future License : MIT « effective on the second anniversary » de chaque version), consulté le 2026-12-07. <https://github.com/charmbracelet/crush/blob/main/LICENSE.md>
[^12]: Aider-AI, *aider* (dépôt GitHub : dernier push le 2026-05-22, dernière release v0.86.0 du 2025-08-09), consulté le 2026-12-07. <https://github.com/Aider-AI/aider>
[^13]: Cursor Help, *API keys / BYOK* (« all requests are routed through Cursor's servers for final prompt building »), lu le 2026-10-09 ; Cursor, *Cursor is now a part of SpaceX*, 2026-08-14. <https://cursor.com/help/models-and-usage/api-keys.md> · <https://cursor.com/blog/joining-spacex>
[^14]: OpenHands Docs, *CLI : Quick Start* (« The OpenHands CLI is no longer actively maintained »), consulté le 2026-12-07. <https://docs.openhands.dev/openhands/usage/cli/quick-start>

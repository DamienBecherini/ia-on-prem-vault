---
title: "Goose"
description: Agent ouvert (Apache-2.0) de l'Agentic AI Foundation, en ligne de commande et en application de bureau, qui fonctionne avec un modèle local, mais démarre en mode autonome.
sidebar:
  order: 2
last_modified: "2026-12-13"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] En bref
> Goose est un assistant ouvert qui agit sur votre ordinateur : il modifie des fichiers, lance des commandes, et sait aussi travailler sur du code. Il fonctionne avec une IA installée sur votre machine, sans compte, et ne collecte des statistiques que si vous l'acceptez. Mais tel qu'il est livré, il agit sans rien vous demander : un réglage suffit à lui faire demander votre accord. Cette page dit lequel.

> [!warning] Verdict : ✅ souverain une fois réglé
> À choisir quand l'agent doit dépasser le code, avec un projet porté par une fondation plutôt que par une entreprise. Avant tout usage sur un dépôt réel : passer en mode « approbation », et en version 1.61.1 au moins.

## ✅ Points forts

- **Une fondation plutôt qu'une entreprise.** Sous licence Apache-2.0, Goose fait partie de l'Agentic AI Foundation de la Linux Foundation, ce qui pèse pour un outil qu'on garde des années[^1].
- **Plus qu'un agent de code.** Ses extensions (serveurs MCP, le protocole standard qui branche un outil sur un agent) et ses « recettes », des tâches décrites dans un fichier, lancées à la demande ou planifiées, en font un bon socle d'[[00-lexique/agent-custodian|agent custodien]][^2][^3].
- **Des permissions fines.** Trois modes (autonome, approbation manuelle, approbation « intelligente »), et une règle par outil : toujours autoriser, demander, ne jamais autoriser[^4][^5].
- **Scriptable.** `goose run` fonctionne sans interface, avec une sortie JSON pour un script ou une chaîne d'intégration continue[^2].

## ⚠️ Limites et risques

- **Autonome par défaut.** La documentation l'écrit : « Autonomous Mode is applied by default ». Goose modifie et supprime des fichiers, et utilise ses extensions, sans demander[^4]. À régler : `GOOSE_MODE=approve`[^6].
- **En mode « approbation », c'est le modèle qui trie.** Goose ne demande que pour les outils que le modèle classe « en écriture » ; la documentation parle d'un « effort au mieux »[^4]. Pour un outil sensible, fixer la règle à la main : toujours demander, ou ne jamais autoriser[^5].
- **Sans interface, personne pour approuver.** Avec `goose run` ou une tâche planifiée, ce qui demande une approbation suit les permissions par défaut ou échoue[^7]. Une telle tâche tourne donc en mode autonome : ne la lancer que dans un conteneur ou une machine virtuelle jetable, sans secret, et garder la revue humaine au moment de la fusion ([[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|Workflow]]).
- **La liste blanche d'extensions ne protège presque rien.** `GOOSE_ALLOWLIST` ne filtre que les liens d'installation ouverts dans l'application de bureau : ni la ligne de commande, ni les recettes, ni les tâches planifiées[^8].
- **Les gardes ne suffisent pas.** La détection d'[[00-lexique/prompt-injection|injection de consigne]] est à activer soi-même, et présentée comme « un garde-fou, pas une garantie »[^9] ; le « mode adversaire », un second agent qui relit les appels d'outils, laisse passer l'appel s'il échoue[^10].
- **Il faut un modèle qui gère l'[[00-lexique/appel-outils|appel d'outils]]**, sinon Goose ne sert qu'à discuter[^11]. Un « tool shim » expérimental compense, avec un second modèle qui interprète les réponses[^12].
- **Avis de sécurité.** Aucun avis publié sans correctif au 12 décembre 2026. Quatre avis de gravité haute en 2026, tous sur l'exécution de commandes et corrigés au plus tard en 1.61.1 : approbations d'outils falsifiées dans une session importée, fichier `.env` du dossier courant chargé au lancement de l'application de bureau, injection dans une recette, et `goose review` détourné par une option de git. En dessous, ouvrir un dépôt cloné ou une session reçue de quelqu'un d'autre peut lancer des commandes sur la machine[^13].

## 🔒 Souveraineté et confidentialité

- **Données** : avec un modèle local, les conversations restent sur la machine ; avec un service en ligne, elles partent chez ce fournisseur[^11].
- **Modèle** : local par [[00-lexique/ollama|Ollama]], LM Studio, Docker Model Runner ou tout serveur compatible OpenAI, sans clé[^11] ; certaines versions embarquent leur propre moteur, pour des modèles GGUF et MLX[^3].
- **Télémétrie** : seulement sur accord, demandé au premier lancement, et sans conversations, ni code, ni arguments d'outils[^14]. Le réglage : `GOOSE_TELEMETRY_ENABLED`, `false` par défaut[^6].
- **Hors ligne** : oui, avec un modèle local[^11].

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: aaif-goose, *goose*, README (« part of the Agentic AI Foundation (AAIF) at the Linux Foundation ») et licence Apache-2.0, consulté le 2026-12-13. <https://github.com/aaif-goose/goose>
[^2]: Goose Docs, *Running Tasks* (`--recipe` ; « For automation, scripting, and CI/CD integration, you can get structured output from goose run using the --output-format flag »), consulté le 2026-12-13. <https://goose-docs.ai/docs/guides/running-tasks>
[^3]: Goose Docs, *CLI Commands*, `schedule` et `local-models` (« Search Hugging Face for compatible GGUF and MLX models »), consulté le 2026-12-13. <https://goose-docs.ai/docs/guides/goose-cli-commands>
[^4]: Goose Docs, *goose Permission Modes* (« Autonomous Mode is applied by default » ; « best effort attempt at classifying read or write tools. This is interpreted by your LLM provider »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/managing-tools/goose-permissions>
[^5]: Goose Docs, *Managing Tool Permissions* (« Ask Before », « Never Allow »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/managing-tools/tool-permissions>
[^6]: Goose Docs, *Environment Variables* (`GOOSE_MODE` : `auto` par défaut ; `GOOSE_TELEMETRY_ENABLED` : `false` par défaut), consulté le 2026-12-13. <https://goose-docs.ai/docs/guides/environment-variables>
[^7]: Goose Docs, *Headless goose* (« Operations requiring approval will either use default permissions or fail »), consulté le 2026-12-12. <https://goose-docs.ai/docs/tutorials/headless-goose>
[^8]: Goose Docs, *Desktop Extension Link Allowlist* (« It does not apply to the CLI, recipes, schedules, extensions in `config.yaml` »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/allowlist>
[^9]: Goose Docs, *Prompt Injection Detection* (« These checks provide a safeguard, not a guarantee »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/security/prompt-injection-detection>
[^10]: Goose Docs, *Adversary Mode* (« If the reviewer fails for any reason, the tool call is allowed through »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/security/adversary-mode>
[^11]: Goose Docs, *Supported LLM Providers* (« you keep your data private […] and can work entirely offline » ; « models without it can only do chat completion »), consulté le 2026-12-12. <https://goose-docs.ai/docs/getting-started/providers>
[^12]: Goose Docs, *Tool Shim* (« The tool shim is an experimental feature » ; « It requires a separate interpreter model »), consulté le 2026-12-13. <https://goose-docs.ai/docs/guides/tool-shim>
[^13]: aaif-goose, avis GHSA-422j-768j-jmgx, GHSA-5pvv-4hwj-j3mj et GHSA-48cx-gcc2-3hmh (haute, 2026-11-26, corrigés en 1.61.1) et GHSA-r5pp-p5r8-466r (haute, 2026-07-24, corrigé en 1.44.0), consultés le 2026-12-12. <https://github.com/aaif-goose/goose/security/advisories>
[^14]: Goose Docs, *Usage Data* (« On first use, goose asks for permission to collect anonymous usage data » ; « Collected usage data doesn't include your conversations, code, tool arguments »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/usage-data>

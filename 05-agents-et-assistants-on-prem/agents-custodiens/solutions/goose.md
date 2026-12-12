---
title: "Goose"
description: Agent ouvert (Apache-2.0) de l'Agentic AI Foundation, en ligne de commande et en application de bureau, qui fonctionne avec un modèle local, mais démarre en mode autonome.
sidebar:
  order: 2
last_modified: "2026-12-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] En bref
> Goose est un assistant ouvert qui agit sur votre ordinateur : il modifie des fichiers, lance des commandes, et sait aussi travailler sur du code. Il fonctionne avec une IA installée sur votre machine, sans compte, et ne collecte des statistiques que si vous l'acceptez. Mais tel qu'il est livré, il agit sans rien vous demander : un réglage suffit à lui faire demander votre accord. Cette page dit lequel.

> [!warning] Verdict : ✅ souverain une fois réglé
> À choisir quand l'agent doit dépasser le code, par ses extensions (serveurs MCP, le protocole standard qui branche un outil sur un agent) et ses « recettes », des tâches décrites dans un fichier[^1]. C'est aussi le seul agent de la sélection porté par une fondation plutôt que par une entreprise[^2]. Avant tout usage sur un dépôt réel : passer en mode « approbation », et en version 1.61.1 au moins.
>
> **Modèle local** : par [[00-lexique/ollama|Ollama]], LM Studio, Docker Model Runner ou tout serveur compatible OpenAI, sans clé[^3] ; certaines versions embarquent leur propre moteur[^4]. Le modèle doit gérer l'[[00-lexique/appel-outils|appel d'outils]], sinon Goose ne sert qu'à discuter[^3].

## 📤 Ce qui sort de la machine par défaut

Avec un modèle local, les conversations restent sur la machine et Goose peut travailler entièrement hors ligne[^3] ; avec un service en ligne, elles partent chez ce fournisseur. Les statistiques d'usage ne sont envoyées que sur accord, demandé au premier lancement, et ne contiennent ni conversations, ni code, ni arguments d'outils[^5].

## ⚠️ Ce qu'il fait sans demander

- **Tout, par défaut.** Le mode de départ est autonome : Goose modifie et supprime des fichiers, et utilise ses extensions, sans demander[^6]. À régler : `GOOSE_MODE=approve`[^7].
- **En mode « approbation », c'est le modèle qui trie.** Goose ne demande que pour les outils que le modèle classe « en écriture » ; la documentation parle d'un « effort au mieux »[^6]. Pour un outil sensible, fixer la règle à la main : toujours demander, ou ne jamais autoriser[^8].
- **Sans interface, personne pour approuver.** Avec `goose run` ou une tâche planifiée, ce qui demande une approbation suit les permissions par défaut ou échoue[^1]. Une telle tâche tourne donc en mode autonome : ne la lancer que dans un conteneur ou une machine virtuelle jetable ([[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code#Ce que montre le tableau|règles communes à ces agents]]).
- **La liste blanche d'extensions ne protège presque rien.** `GOOSE_ALLOWLIST` ne filtre que les liens d'installation ouverts dans l'application de bureau : ni la ligne de commande, ni les recettes, ni les tâches planifiées[^9].
- **Les gardes ne suffisent pas.** La détection d'[[00-lexique/prompt-injection|injection de consigne]] est à activer soi-même, et présentée comme « un garde-fou, pas une garantie »[^10] ; le « mode adversaire », un second agent qui relit les appels d'outils, laisse passer l'appel s'il échoue[^11].

## 🛡️ Avis de sécurité

Aucun avis publié sans correctif au 12 décembre 2026. Quatre avis de sécurité de gravité haute en 2026, tous sur l'exécution de commandes et corrigés au plus tard en 1.61.1 : en dessous, ouvrir un dépôt cloné ou une session reçue de quelqu'un d'autre peut lancer des commandes sur la machine[^12].

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: Goose Docs, *Headless goose* (`goose run --recipe` ; « Operations requiring approval will either use default permissions or fail »), consulté le 2026-12-12. <https://goose-docs.ai/docs/tutorials/headless-goose>
[^2]: aaif-goose, *goose*, README (« part of the Agentic AI Foundation (AAIF) at the Linux Foundation »), consulté le 2026-12-12. <https://github.com/aaif-goose/goose>
[^3]: Goose Docs, *Supported LLM Providers* (« you keep your data private […] and can work entirely offline » ; « models without it can only do chat completion »), consulté le 2026-12-12. <https://goose-docs.ai/docs/getting-started/providers>
[^4]: Goose Docs, *CLI Commands*, `local-models` (« available in goose builds that include local inference support »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/goose-cli-commands>
[^5]: Goose Docs, *Usage Data* (« On first use, goose asks for permission to collect anonymous usage data »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/usage-data>
[^6]: Goose Docs, *goose Permission Modes* (« Autonomous Mode is applied by default » ; « best effort attempt at classifying read or write tools. This is interpreted by your LLM provider »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/managing-tools/goose-permissions>
[^7]: Goose Docs, *Environment Variables* (`GOOSE_MODE` : `auto` par défaut), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/environment-variables>
[^8]: Goose Docs, *Managing Tool Permissions* (« Ask Before », « Never Allow »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/managing-tools/tool-permissions>
[^9]: Goose Docs, *Desktop Extension Link Allowlist* (« It does not apply to the CLI, recipes, schedules, extensions in `config.yaml` »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/allowlist>
[^10]: Goose Docs, *Prompt Injection Detection* (« These checks provide a safeguard, not a guarantee »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/security/prompt-injection-detection>
[^11]: Goose Docs, *Adversary Mode* (« If the reviewer fails for any reason, the tool call is allowed through »), consulté le 2026-12-12. <https://goose-docs.ai/docs/guides/security/adversary-mode>
[^12]: aaif-goose, avis GHSA-422j-768j-jmgx, GHSA-5pvv-4hwj-j3mj, GHSA-48cx-gcc2-3hmh et GHSA-r5pp-p5r8-466r, consultés le 2026-12-12. <https://github.com/aaif-goose/goose/security/advisories>

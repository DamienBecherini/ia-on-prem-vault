---
title: "Goose"
description: Agent ouvert (Apache-2.0) de l'Agentic AI Foundation, en ligne de commande et en application de bureau, qui fonctionne avec un modèle local, mais démarre en mode autonome.
sidebar:
  order: 2
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] En bref
> Goose est un assistant ouvert qui agit sur votre ordinateur : il modifie des fichiers, lance des commandes, et sait aussi travailler sur du code. Il fonctionne avec une IA installée sur votre machine, sans compte, et ne collecte des statistiques que si vous l'acceptez. Mais tel qu'il est livré, il agit sans rien vous demander : un réglage suffit à lui faire demander votre accord. Cette page dit lequel.

## 🔍 Vue d'ensemble rapide

Goose est un agent généraliste, en ligne de commande et en application de bureau, sous licence Apache-2.0. Créé par Block, il fait aujourd'hui partie de l'Agentic AI Foundation (AAIF) de la Linux Foundation[^1]. Il se branche sur [[00-lexique/ollama|Ollama]], LM Studio, Docker Model Runner et d'autres serveurs locaux ; certaines versions embarquent aussi leur propre moteur d'inférence (llama.cpp), sans serveur séparé[^2][^3]. Sa documentation le résume ainsi : avec un modèle local, on garde ses données privées et on peut travailler entièrement hors ligne[^2].

> [!warning] Verdict souveraineté
> **✅ Souverain une fois réglé** : modèle local sans compte, statistiques d'usage seulement sur accord. Mais le mode par défaut est autonome : passer en mode « approbation » avant tout usage sur un dépôt réel (voir « Réglage minimal » plus bas).

## 💡 Pourquoi ce projet nous intéresse

Goose est le seul agent de la sélection porté par une fondation plutôt que par une entreprise, ce qui pèse pour un outil qu'on garde des années[^1]. Il dépasse le code : ses extensions (serveurs MCP, le protocole standard qui branche un outil sur un agent) et ses « recettes » (tâches décrites dans un fichier, lancées par `goose run --recipe` ou planifiées par `goose schedule`) en font un bon socle d'[[00-lexique/agent-custodian|agent custodien]][^4].

## ✅ Points forts

- Licence Apache-2.0, gouvernance par une fondation, une version par semaine environ (v1.62.0 du 2026-12-04)[^1].
- Modèles locaux par Ollama, LM Studio, Docker Model Runner, ou tout serveur compatible OpenAI déclaré sans clé d'API[^2].
- Statistiques d'usage seulement sur accord, demandé au premier lancement ; elles ne contiennent ni conversations, ni code, ni arguments d'outils[^5].
- Trois modes de permission (autonome, approbation manuelle, approbation « intelligente »), et des réglages outil par outil : toujours autoriser, demander, ne jamais autoriser[^6].
- Mode sans interface (`goose run`), avec sortie JSON pour un script ou une chaîne d'intégration continue[^4].

## ⚠️ Limites et risques

- **Autonome par défaut.** La documentation l'écrit : « Autonomous Mode is applied by default ». Dans ce mode, Goose modifie et supprime des fichiers, et utilise ses extensions, sans demander[^6].
- **Le tri des actions est fait par le modèle.** En approbation manuelle ou intelligente, Goose ne demande que pour les outils qu'il juge « d'écriture », et ce classement est confié au modèle ; la documentation parle d'un « effort au mieux »[^6].
- **Sans interface, personne pour approuver.** En mode sans interface, Goose ne peut pas demander : les opérations soumises à approbation suivent les permissions par défaut ou échouent[^7]. Une tâche planifiée tourne donc soit en autonome, soit bloquée : l'isoler dans un conteneur ou une machine virtuelle.
- **Extensions sans limite par défaut.** Goose accepte par défaut l'installation de n'importe quel serveur MCP ; une liste blanche (`GOOSE_ALLOWLIST`) existe, mais n'est pas active si on ne la définit pas[^8].
- **Gardes optionnelles et faillibles.** La détection d'injection de consigne est désactivée par défaut, et la documentation la présente comme « un garde-fou, pas une garantie » ; le « mode adversaire » (un second agent qui relit les appels d'outils) laisse passer l'appel s'il échoue[^9][^10].
- **Quatre avis de sécurité de gravité haute en 2026**, tous sur l'exécution de commandes : trois du 2026-11-26 corrigés en 1.61.1 (approbations d'outils falsifiées dans une session importée, fichier `.env` du dossier courant chargé au lancement de l'application de bureau, injection de gabarit dans une recette au chargement d'une session ACP) et un du 2026-07-24 corrigé en 1.44.0 (`goose review` et l'option `core.fsmonitor` de git)[^11]. Ouvrir un dépôt cloné ou une session reçue de quelqu'un d'autre est un vecteur : rester à jour.
- Goose s'appuie sur l'[[00-lexique/appel-outils|appel d'outils]] : un modèle local qui ne le gère pas ne sert qu'à discuter. Un « tool shim » expérimental compense, avec un second modèle interprète[^2][^12].

## 🔒 Souveraineté et confidentialité

- **Données :** envoyées seulement au fournisseur de modèle configuré ; la documentation rappelle que les conversations partent chez lui si c'est un service en ligne[^5].
- **Modèle :** local par Ollama, LM Studio, Docker Model Runner ou le moteur intégré[^2][^3].
- **Télémétrie :** sur accord (`GOOSE_TELEMETRY_ENABLED`, `false` par défaut dans la table des variables)[^5][^13].
- **Mode 100 % hors ligne :** oui avec un modèle local ; la documentation intégrée peut aussi être lue depuis un dossier local.
- **Verdict :** ✅ souverain une fois le mode de permission réglé.

## 🛠️ Réglage minimal

Par variables d'environnement (ou les mêmes clés dans `config.yaml`)[^13] :

```bash
export GOOSE_PROVIDER=ollama
export GOOSE_MODEL=<modèle local avec appel d'outils>
export GOOSE_MODE=approve            # demander avant chaque outil d'écriture
export GOOSE_TELEMETRY_ENABLED=false
```

Pour une tâche planifiée, garder `GOOSE_MODE=auto` seulement dans un conteneur ou une machine virtuelle jetable, sans secret ni sortie réseau hors du serveur de modèle, et laisser la revue humaine au moment de la fusion (voir [[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|Workflow]]).

## 📊 Maturité du projet

Projet actif (Apache-2.0, environ 57 000 étoiles), passé de Block à l'Agentic AI Foundation ; l'ancienne adresse `block/goose` redirige vers `aaif-goose/goose`[^1]. Quatre avis de sécurité de gravité haute en 2026, tous corrigés[^11].

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|🧰 Agents de code : comparatif]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode|OpenCode]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli|Codex CLI]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands|OpenHands]]
- [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: aaif-goose, *goose* (README : « goose is part of the Agentic AI Foundation (AAIF) at the Linux Foundation » ; licence Apache-2.0, environ 57 000 étoiles, release v1.62.0 du 2026-12-04), consulté le 2026-12-07. <https://github.com/aaif-goose/goose>
[^2]: Goose Docs, *Supported LLM Providers* (Ollama, LM Studio, Docker Model Runner ; « by using a local LLM, you keep your data private […] and can work entirely offline » ; avertissement « Limited Support for models without tool calling » ; fournisseur personnalisé sans clé pour Ollama, vLLM ou une API interne), consulté le 2026-12-07. <https://goose-docs.ai/docs/getting-started/providers>
[^3]: Goose Docs, *CLI Commands* (commande `local-models` : « available in goose builds that include local inference support », modèles GGUF et MLX), consulté le 2026-12-07. <https://goose-docs.ai/docs/guides/goose-cli-commands>
[^4]: Goose Docs, *Running Tasks* (`goose run`, `--recipe`, `--output-format json`, usage en CI/CD), consulté le 2026-12-07. <https://goose-docs.ai/docs/guides/running-tasks>
[^5]: Goose Docs, *Usage Data* (« On first use, goose asks for permission to collect anonymous usage data » ; « Collected usage data doesn't include your conversations, code, tool arguments, error messages, or any personal data »), consulté le 2026-12-07. <https://goose-docs.ai/docs/guides/usage-data>
[^6]: Goose Docs, *goose Permission Modes* (modes Completely Autonomous, Manual Approval, Smart Approval ; « Autonomous Mode is applied by default » ; « Read/write approval makes best effort attempt at classifying read or write tools. This is interpreted by your LLM provider. »), consulté le 2026-12-07. <https://goose-docs.ai/docs/guides/managing-tools/goose-permissions>
[^7]: Goose Docs, *Headless goose* (« goose cannot prompt for permission to use potentially risky tools or operations » ; « Operations requiring approval will either use default permissions or fail »), consulté le 2026-12-07. <https://goose-docs.ai/docs/tutorials/headless-goose>
[^8]: Goose Docs, *goose Extension Allowlist* (« by default, allows you to install any MCP server » ; « If this environment variable is not set, no allowlist restrictions are applied »), consulté le 2026-12-07. <https://goose-docs.ai/docs/guides/allowlist>
[^9]: Goose Docs, *Prompt Injection Detection* (désactivée par défaut ; « These checks provide a safeguard, not a guarantee »), consulté le 2026-12-07. <https://goose-docs.ai/docs/guides/security/prompt-injection-detection>
[^10]: Goose Docs, *Adversary Mode* (« a silent, independent agent reviewer that watches tool calls before they execute » ; appel autorisé si le relecteur échoue, « fail-open »), consulté le 2026-12-07. <https://goose-docs.ai/docs/guides/security/adversary-mode>
[^11]: aaif-goose, avis de sécurité GHSA-422j-768j-jmgx, GHSA-5pvv-4hwj-j3mj et GHSA-48cx-gcc2-3hmh (haute, 2026-11-26, corrigés en 1.61.1) et GHSA-r5pp-p5r8-466r (haute, 2026-07-24, CVE-2026-72718, corrigé en 1.44.0), consultés le 2026-12-07. <https://github.com/aaif-goose/goose/security/advisories>
[^12]: Goose Docs, *Tool Shim* (fonction expérimentale ; second modèle « interpreter », Ollama par défaut), consulté le 2026-12-07. <https://goose-docs.ai/docs/guides/tool-shim>
[^13]: Goose Docs, *Environment Variables* (`GOOSE_PROVIDER`, `GOOSE_MODEL`, `GOOSE_MODE` : `auto` par défaut, `approve`, `smart_approve` ; `GOOSE_TELEMETRY_ENABLED` : `false` par défaut), consulté le 2026-12-07. <https://goose-docs.ai/docs/guides/environment-variables>

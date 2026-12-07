---
title: "🛡️ Sécuriser un agent qui agit"
description: "Pourquoi l'approbation des commandes ne protège pas assez un agent qui agit, ce qu'en disent le CERT-FR, six agences anglo-saxonnes, l'institut canadien de sûreté de l'IA et l'OWASP, et les six règles à appliquer : isoler, couper le réseau, limiter les identifiants, approuver ce qui compte, traiter les extensions comme du code, journaliser hors de portée."
sidebar:
  order: 9
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/fondations-communes/possible-architectures"
  - "00-lexique/prompt-injection"
  - "00-lexique/excessive-agency"
---

> [!tip] En bref
> Un agent qui lance des commandes, écrit des fichiers ou envoie des messages peut être détourné par ce qu'il lit. Lui faire demander la permission avant d'agir ne suffit pas : en 2026, plusieurs agents connus ont eu des failles qui contournaient cette demande. Les autorités disent toutes la même chose : faire tourner l'agent dans un espace fermé, lui couper Internet sauf ce dont il a besoin, ne lui donner que des accès limités et de courte durée, et garder une trace de ce qu'il fait là où il ne peut pas l'effacer.

Cette page vaut pour tous les agents du guide : [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|agents de code]], [[05-agents-et-assistants-on-prem/assistants-personnels/index|assistants personnels]] qui agissent, agents planifiés. La sécurité du serveur de modèle lui-même (exposition, authentification, chaîne d'approvisionnement) est traitée dans [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]].

---

## 🚧 Pourquoi l'approbation ne suffit pas

La plupart des agents demandent avant de lancer une commande. C'est utile, mais ce n'est pas une barrière de sécurité, et les éditeurs le disent eux-mêmes :

- OpenCode : « OpenCode does **not** sandbox the agent » ; son système de permissions « is not designed to provide security isolation », et le projet conseille de le lancer dans un conteneur ou une machine virtuelle[^1].
- Hermes Agent, à propos de sa liste de commandes interdites : « it does not sandbox a hostile or compromised agent »[^2].

Les avis de sécurité de 2026 le confirment, parce que l'approbation elle-même a été contournée :

| Agent | Avis | Ce qui s'est passé |
| :-- | :-- | :-- |
| OpenClaw | GHSA-gv46-4xfq-jv58, critique, février 2026 | La passerelle acceptait un champ « déjà approuvé » glissé dans la requête et sautait l'approbation[^3] |
| Goose | GHSA-5pvv-4hwj-j3mj, haute, novembre 2026 | Une session importée pouvait contenir une fausse approbation, et l'ouvrir lançait la commande[^4] |
| Hermes Agent | GHSA-8hwc-9vw4-p6q9, haute, décembre 2026 | Une commande passait par un chemin qui ignorait le bac à sable configuré et s'exécutait sur la machine hôte[^5] |
| Pi | GHSA-mqxh-6gq7-558m, moyenne, juin 2026 | Les extensions d'un dépôt cloné se chargeaient sans approbation, avec tous les droits de l'utilisateur[^6] |

Le bac à sable non plus n'est pas une garantie s'il est mal réglé. L'institut canadien de sûreté de l'IA a étudié les incidents connus : dans sept cas sur huit, la cause était une erreur de configuration du bac à sable qui laissait l'agent atteindre des machines sur Internet[^7].

---

## 🏛️ Ce que disent les autorités

| Texte | Auteur, date | Ce qu'il demande |
| :-- | :-- | :-- |
| *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016) | CERT-FR, 13 avril 2026 | Pas d'assistant autonome sur un poste de travail tant que le produit n'est pas éprouvé ; environnement de test isolé, sans données sensibles ; outils au strict nécessaire ; validation humaine de toute commande système ou action à effet de bord[^8] |
| *Careful Adoption of Agentic AI Services* | Six agences : ASD (Australie), CISA et NSA (États-Unis), Centre canadien pour la cybersécurité, NCSC (Nouvelle-Zélande), NCSC (Royaume-Uni) ; 1er mai 2026 | Ne jamais donner d'accès large ou illimité ; moindre privilège strict ; identifiants « juste à temps » pour les actions sensibles ; points de contrôle humain, notamment pour la sortie réseau ; c'est le concepteur, pas l'agent, qui décide quand l'humain approuve[^9] |
| *Technical Guidelines for AI Agent Containment* | Institut canadien de sûreté de l'IA (ISDE), 30 novembre 2026 | Moindre privilège, refus par défaut, isolement réseau, défense en profondeur ; journaux infalsifiables ; arrêt possible de l'extérieur ; approbation humaine proportionnée, contre la fatigue d'approbation[^7] |
| *OWASP Top 10 for Agentic Applications for 2026* | OWASP GenAI Security Project, 9 décembre 2025 | Dix risques propres aux agents (tableau plus bas)[^10] |

L'ANSSI et le BSI ne figurent pas parmi les six agences du texte de mai 2026 ; pour la France, la référence reste le bulletin du CERT-FR.

---

## 🧱 Six règles

### 1. Isoler l'agent entier, pas seulement ses commandes

Un bac à sable qui n'enferme que les commandes shell laisse dehors le reste de l'agent : son outil d'exécution de code, ses serveurs MCP, ses plugins. La politique de sécurité de Hermes Agent l'écrit : « la seule frontière de sécurité face à un modèle hostile est le système d'exploitation »[^11]. Faire tourner tout l'agent dans un conteneur ou une machine virtuelle dédiés, sans données sensibles ni secrets de l'entreprise, comme le demande le CERT-FR[^8]. Les commandes pour un conteneur aux droits réduits (utilisateur non root, `--cap-drop ALL`, système de fichiers en lecture seule) sont dans [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]], section 6.

### 2. Refuser la sortie réseau par défaut

Un agent qui ne peut joindre qu'une seule machine, celle du modèle, ne peut rien envoyer ailleurs, même détourné. Les réglages par défaut varient :

| Agent | Réseau quand son bac à sable est actif |
| :-- | :-- |
| Codex CLI | Coupé par défaut : « By default, the agent runs with network access turned off »[^12] |
| OpenClaw | Coupé par défaut dans ses conteneurs (« no network ») ; mais le bac à sable lui-même est désactivé par défaut[^13] |
| Hermes Agent | **Ouvert** par défaut dans son conteneur Docker (`terminal.docker_network: true`) ; `false` le coupe[^14] |
| OpenCode, Goose | Pas de bac à sable intégré : c'est au conteneur ou à la machine virtuelle de le faire[^1][^15] |

Avec Docker, un réseau « interne » laisse les conteneurs se parler entre eux mais pas sortir : « Containers on an internal network may communicate between each other, but not with any other network »[^16]. On y branche l'agent et le serveur de modèle :

```bash
docker network create --internal reseau-agent
docker network connect reseau-agent <conteneur-du-serveur-de-modèle>
docker run --rm --network reseau-agent <image-de-l-agent>
```

Deux limites : sur ce réseau, la passerelle et les services de l'hôte restent joignables[^16], donc rien ne doit écouter sur l'hôte qu'on ne veuille exposer à l'agent ; et le serveur de modèle ne peut plus télécharger de poids, à placer d'avance. Sans conteneur, un outil comme `sandbox-runtime` (Apache-2.0) refuse aussi tout réseau par défaut et n'ouvre que les domaines listés[^17].

### 3. Limiter les identifiants

Un agent n'a besoin que du jeton qui sert à sa tâche : un jeton limité à un dépôt plutôt qu'un compte complet, valable peu de temps. Les six agences demandent des identifiants « juste à temps » pour les actions sensibles[^9], et l'OWASP des identifiants éphémères à durée de vie courte[^18]. Ne pas passer ses variables d'environnement au conteneur de l'agent : Hermes Agent, par exemple, n'y transmet que ce qu'on liste (`docker_forward_env: []`)[^14].

### 4. Approuver ce qui compte, pas tout

Une demande d'approbation à chaque commande lasse et finit validée sans être lue. L'institut canadien recommande une surveillance humaine proportionnée, centrée sur les actions à fort impact ou irréversibles, avec des contrôles automatiques qui bloquent ces actions tant qu'un humain ne les a pas vues[^7]. Les six agences ajoutent que la liste de ces actions est fixée par le concepteur, pas par l'agent[^9]. Pour un agent qui travaille sur un dépôt, la pull request relue est ce point de contrôle : voir [[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|⚙️ Workflow : Human-in-the-loop de bout en bout]].

### 5. Traiter les extensions et les fichiers d'instructions comme du code

Trois formats ouverts étendent aujourd'hui les agents, et tous trois peuvent venir d'un dépôt qu'on ne maîtrise pas :

- **Serveurs MCP.** La spécification de MCP (révision du 2026-07-28) prévient qu'un serveur local non fiable permet l'exécution de n'importe quelle commande avec les droits du client, et que les annotations d'un outil sont à tenir pour non fiables sauf si elles viennent d'un serveur de confiance[^19].
- **Skills** (format Agent Skills, conçu par Anthropic puis ouvert) : un dossier avec un fichier `SKILL.md` et parfois des scripts. La documentation du format conseille de ne charger les skills d'un projet que si l'utilisateur l'a marqué de confiance, pour éviter qu'un dépôt non fiable injecte des instructions dans l'agent[^20].
- **`AGENTS.md`** : un fichier d'instructions pour agents de code, lu par Codex, Goose, OpenCode, Gemini CLI et d'autres, et géré par l'Agentic AI Foundation. Les commandes de test qu'il liste sont exécutées par l'agent[^21]. Dans un dépôt cloné, c'est donc du code.

Relire ces fichiers avant de laisser un agent travailler sur un dépôt extérieur, et figer la liste des serveurs MCP autorisés.

### 6. Journaliser hors de portée de l'agent

Garder la trace de chaque action de l'agent là où il ne peut ni la modifier ni l'effacer, et pouvoir l'arrêter de l'extérieur. Les six agences demandent que les agents n'aient aucun droit d'écriture sur les journaux[^9] ; l'institut canadien, une journalisation infalsifiable et un arrêt externe, et précise que le raisonnement que l'agent raconte n'est pas un journal fiable[^7].

---

## 📋 Les dix risques de l'OWASP pour les agents

| Code | Risque | En pratique |
| :-- | :-- | :-- |
| ASI01 | Agent Goal Hijack | Un contenu lu détourne l'objectif de l'agent ([[00-lexique/prompt-injection\|injection de prompt]]) |
| ASI02 | Tool Misuse and Exploitation | Un outil légitime sert à exfiltrer ou à détruire |
| ASI03 | Identity and Privilege Abuse | L'agent hérite de droits trop larges ou les escalade |
| ASI04 | Agentic Supply Chain Vulnerabilities | Un serveur MCP, une skill ou un plugin tiers malveillant |
| ASI05 | Unexpected Code Execution (RCE) | Du code généré ou injecté s'exécute sur la machine |
| ASI06 | Memory & Context Poisoning | La mémoire de l'agent est empoisonnée pour les sessions suivantes |
| ASI07 | Insecure Inter-Agent Communication | Des messages entre agents interceptés ou falsifiés |
| ASI08 | Cascading Failures | Une erreur se propage d'agent en agent |
| ASI09 | Human-Agent Trust Exploitation | L'humain approuve sans vérifier |
| ASI10 | Rogue Agents | Un agent sort de son rôle |

Source : OWASP, *Top 10 for Agentic Applications for 2026*[^10]. Le risque d'[[00-lexique/excessive-agency|agentivité excessive]] du Top 10 des applications LLM recoupe ASI02 et ASI03.

---

## 🛠️ Mettre en œuvre

Le réglage minimal de chaque agent est dans sa fiche : [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode|OpenCode]], [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose|Goose]], [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli|Codex CLI]], [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/openclaw|OpenClaw]], [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/hermes-agent|Hermes Agent]].

Le choix du bac à sable (conteneur, gVisor, microVM), d'un proxy de sortie et des garde-fous : [[05-agents-et-assistants-on-prem/agents-custodiens/briques-autour-de-l-agent|🧱 Briques autour de l'agent]].

## 🔗 Voir aussi

- [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]] — exposition du serveur, conteneurs aux droits réduits, injection indirecte, MCP
- [[05-agents-et-assistants-on-prem/agents-custodiens/vision-agent-custodian|🔭 Vision : Qu'est-ce qu'un agent custodien ?]]
- [[00-lexique/human-in-the-loop|Human-in-the-loop]] · [[00-lexique/excessive-agency|Excessive agency]] · [[00-lexique/prompt-injection|Injection de prompt]]

## 📚 Sources

[^1]: anomalyco, *opencode* — `SECURITY.md` (« OpenCode does **not** sandbox the agent » ; « it is not designed to provide security isolation » ; « If you need true isolation, run OpenCode inside a Docker container or VM »), consulté le 2026-12-07. <https://github.com/anomalyco/opencode/blob/dev/SECURITY.md>
[^2]: Hermes Agent, *Security* (« The denylist reduces accidental damage and gives models a clear stop signal; it does not sandbox a hostile or compromised agent »), consulté le 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/security.md>
[^3]: openclaw, avis GHSA-gv46-4xfq-jv58 (critique, 2026-02-14 : « Remote Code Execution via Node Invoke Approval Bypass in Gateway » ; « The node host treated `params.approved === true` and/or `params.approvalDecision` as sufficient to skip the approval workflow »). <https://github.com/openclaw/openclaw/security/advisories/GHSA-gv46-4xfq-jv58>
[^4]: aaif-goose, avis GHSA-5pvv-4hwj-j3mj (haute, 2026-11-26, corrigé en 1.61.1 : « Forged tool approvals in imported sessions run shell commands on open »). <https://github.com/aaif-goose/goose/security/advisories/GHSA-5pvv-4hwj-j3mj>
[^5]: NousResearch, avis GHSA-8hwc-9vw4-p6q9 (haute, 2026-12-02, corrigé en 0.21.1 : « Where the operator had set a sandboxed terminal backend to confine the agent's shell, this path ran on the gateway host instead, so that confinement did not apply »). <https://github.com/NousResearch/hermes-agent/security/advisories/GHSA-8hwc-9vw4-p6q9>
[^6]: earendil-works, avis GHSA-mqxh-6gq7-558m (moyenne, 2026-06-08, corrigé en 0.79.0 : « Pi loads project-local extensions without approval »). <https://github.com/earendil-works/pi/security/advisories/GHSA-mqxh-6gq7-558m>
[^7]: Institut canadien de sûreté de l'IA (ISDE), *Technical Guidelines for AI Agent Containment* (« The two main mitigations currently in place, alignment and sandboxing, have so far proven ineffective at eliminating such incidents » ; cause de sept incidents sur huit : « a misconfiguration in the sandbox environment that enabled a path for agents to access and compromise hosts on the internet » ; « least privilege, default deny, network isolation and defense-in-depth » ; « tamper-evident logging » et « external stop » ; « The model's narrated reasoning should not be treated as a reliable audit record » ; surveillance humaine proportionnée, contre la « approval fatigue »), page modifiée le 2026-11-30, consultée le 2026-12-07. Version française : *Directives techniques pour contenir les agents d'IA*. <https://ised-isde.canada.ca/site/ised/en/technical-guidelines-ai-agent-containment>
[^8]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^9]: ASD's ACSC, CISA, NSA, Centre canadien pour la cybersécurité, NCSC-NZ, NCSC-UK, *Careful Adoption of Agentic AI Services* (« never granting it broad or unrestricted access, especially to sensitive data or critical systems » ; « Require just-in-time credentials for high-impact or privileged actions » ; points de contrôle humain « such as system resets, network egress or deletion of critical records » ; « Ensure decisions about when human approval is required are determined by system designers or operations, not delegated to the agentic AI system » ; « Isolate agents into enclaves with no write access to logs »), 2026-05-01, consulté le 2026-12-07. <https://www.cyber.gc.ca/en/guidance/careful-adoption-agentic-ai>
[^10]: OWASP GenAI Security Project, *OWASP Top 10 for Agentic Applications for 2026*, 2025-12-09. <https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/>
[^11]: NousResearch, *hermes-agent* — `SECURITY.md` (« The only security boundary against an adversarial LLM is the operating system »), consulté le 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/SECURITY.md>
[^12]: OpenAI, *Agent approvals & security* (« By default, the agent runs with network access turned off » ; `[sandbox_workspace_write] network_access = true` pour l'ouvrir), consulté le 2026-12-07. <https://developers.openai.com/codex/agent-approvals-security>
[^13]: OpenClaw Docs, *Sandbox images and setup* (« By default, local container sandboxes run with **no network** » ; `agents.defaults.sandbox.docker.network`) et *Sandboxing* (« Sandboxing is off by default »), consultés le 2026-12-07. <https://docs.openclaw.ai/gateway/sandboxing/images-and-setup>
[^14]: Hermes Agent, *Configuration* (`terminal.docker_network`, « default `true` », `false` lance le conteneur avec `--network=none` ; `docker_forward_env: []`, « Explicit allowlist only; empty keeps secrets out of the container »), consulté le 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/configuration.md>
[^15]: aaif-goose, *goose* — `SECURITY.md` (« Use a dedicated virtual machine or container (Docker/Kubernetes) with limited privileged capabilities »), consulté le 2026-12-07. <https://github.com/aaif-goose/goose/blob/main/SECURITY.md>
[^16]: Docker Docs, *docker network create* — « Network internal mode (--internal) » (« Containers on an internal network may communicate between each other, but not with any other network » ; « Communication with the gateway IP address (and thus appropriately configured host services) is possible »), consulté le 2026-12-07. <https://docs.docker.com/reference/cli/docker/network/create/>
[^17]: anthropic-experimental, *sandbox-runtime* (Apache-2.0, v0.0.83 du 2026-11-13 : « By default, all network access is denied. You must explicitly allow domains »), consulté le 2026-12-07. <https://github.com/anthropic-experimental/sandbox-runtime>
[^18]: OWASP, *Secrets Management Cheat Sheet* (« Issue ephemeral, dynamic credentials with short time-to-live (TTL) leases »), consulté le 2026-12-07. <https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html>
[^19]: Model Context Protocol, *Security Best Practices* (serveurs locaux : « Arbitrary code execution. Attackers can execute any command with MCP client privileges » ; configuration en un clic : « it MUST implement proper consent mechanisms prior to executing commands ») et *Tools* (« clients MUST consider tool annotations to be untrusted unless they come from trusted servers »), révision 2026-07-28, consultés le 2026-12-07. <https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices> · <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>
[^20]: Agent Skills, *Overview* (« originally developed by Anthropic, released as an open standard ») et *Adding skills support* (charger les skills d'un projet seulement s'il est marqué de confiance : « This prevents untrusted repositories from silently injecting instructions into the agent's context »), consultés le 2026-12-07. <https://agentskills.io/client-implementation/adding-skills-support>
[^21]: AGENTS.md (« A simple, open format for guiding coding agents, used by over 60k open-source projects » ; « stewarded by the Agentic AI Foundation under the Linux Foundation » ; commandes de test exécutées : « Yes—if you list them »), consulté le 2026-12-07. <https://agents.md>

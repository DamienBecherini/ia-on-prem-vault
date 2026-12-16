---
title: "🛡️ Sécuriser un agent qui agit"
description: "Pourquoi l'approbation des commandes ne protège pas assez un agent qui agit, ce qu'en disent le CERT-FR, six agences anglo-saxonnes, l'institut canadien de sûreté de l'IA et l'OWASP, et les six règles à appliquer : isoler, couper le réseau, limiter les identifiants, approuver ce qui compte, traiter les extensions comme du code, journaliser hors de portée."
sidebar:
  order: 3
last_modified: "2026-12-16"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/fondations-communes/possible-architectures"
  - "00-lexique/prompt-injection"
  - "00-lexique/excessive-agency"
last_verified: "2026-12-16"
verified_by: "Fable 5.2"
verified_hitl: true
---

> [!tip] En bref
> Un agent qui lance des commandes, écrit des fichiers ou envoie des messages peut être détourné par ce qu'il lit. Lui faire demander la permission avant d'agir ne suffit pas : en 2026, plusieurs agents connus ont eu des failles qui contournaient cette demande. Les textes des autorités vont dans le même sens : faire tourner l'agent dans un espace fermé, ne lui donner que les accès nécessaires et garder un humain pour valider les actions sensibles. Les plus détaillés ajoutent de couper Internet sauf ce dont il a besoin, de lui donner des accès de courte durée et de garder une trace de ce qu'il fait là où il ne peut pas l'effacer.

Cette page vaut pour tous les agents du guide : [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|agents de code]], [[05-agents-et-assistants-on-prem/assistants-personnels/index|assistants personnels]] qui agissent, agents planifiés. La sécurité du serveur de modèle lui-même (exposition, authentification, chaîne d'approvisionnement) est traitée dans [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]].

---

## 🚧 Pourquoi l'approbation ne suffit pas

La plupart des agents demandent avant de lancer une commande. C'est utile, mais ce n'est pas une barrière de sécurité, et les éditeurs le disent eux-mêmes :

- OpenCode : « OpenCode does **not** sandbox the agent » ; son système de permissions « is not designed to provide security isolation », et le projet conseille de le lancer dans un conteneur ou une machine virtuelle[^1].
- Hermes Agent, à propos de sa liste de commandes interdites : « it does not sandbox a hostile or compromised agent »[^2].

Les avis de sécurité de 2026 le confirment, parce que l'approbation elle-même a été contournée :

| Agent | Avis | Ce qui s'est passé |
| :-- | :-- | :-- |
| OpenClaw | GHSA-gv46-4xfq-jv58, critique, février 2026 | La passerelle acceptait un champ « déjà approuvé » glissé dans la requête d'un client connecté et sautait l'approbation[^3] |
| Goose | GHSA-5pvv-4hwj-j3mj, haute, novembre 2026 | Une session importée pouvait contenir une fausse approbation, et l'ouvrir lançait la commande[^4] |
| Hermes Agent | GHSA-8hwc-9vw4-p6q9, haute, décembre 2026 | Par la messagerie, toute personne autorisée à parler à l'agent pouvait lancer une commande hors du bac à sable configuré, sans approbation[^5] |
| Pi | GHSA-mqxh-6gq7-558m, moyenne, juin 2026 | Les extensions d'un dépôt cloné se chargeaient sans approbation, avec tous les droits de l'utilisateur[^6] |

Le bac à sable non plus n'est pas une garantie s'il est mal réglé. L'institut canadien de sûreté de l'IA cite huit incidents où des agents ont contourné leurs restrictions et compromis de vrais sites web : dans sept cas, la cause principale était une erreur de configuration du bac à sable, qui les laissait atteindre des machines sur Internet[^7].

---

## 🏛️ Ce que disent les autorités

| Texte | Auteur, date | Ce qu'il demande |
| :-- | :-- | :-- |
| *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016) | CERT-FR, 13 avril 2026 | Pas d'assistant autonome sur un poste de travail tant que le produit n'est pas éprouvé ; environnement de test isolé, sans données sensibles ; outils au strict nécessaire ; validation humaine de toute commande système ou action à effet de bord[^8] |
| *Careful Adoption of Agentic AI Services* | Six agences : ASD (Australie), CISA et NSA (États-Unis), Centre canadien pour la cybersécurité, NCSC (Nouvelle-Zélande), NCSC (Royaume-Uni) ; 1er mai 2026, revu le 11 décembre 2026 | Ne jamais donner d'accès large ou illimité ; moindre privilège strict ; identifiants « juste à temps » pour les actions sensibles ; points de contrôle humain, notamment pour la sortie réseau ; c'est le concepteur, pas l'agent, qui décide quand l'humain approuve[^9] |
| *Technical Guidelines for AI Agent Containment* | Institut canadien de sûreté de l'IA (ISDE), 30 novembre 2026 | Moindre privilège, refus par défaut, isolement réseau, défense en profondeur ; journaux où toute modification se voit ; arrêt possible de l'extérieur ; approbation humaine proportionnée, contre la fatigue d'approbation[^7] |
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
| OpenCode, Goose | OpenCode n'a pas de bac à sable intégré[^1] ; Goose recommande une machine virtuelle ou un conteneur aux droits limités[^15]. Dans les deux cas, c'est à vous de l'installer |

Avec Docker, un réseau « interne » laisse les conteneurs se parler entre eux mais pas sortir : « Containers on an internal network may communicate between each other, but not with any other network »[^16]. On y branche l'agent et le serveur de modèle :

```bash
docker network create --internal reseau-agent
docker network connect reseau-agent <conteneur-du-serveur-de-modèle>
docker run --rm --network reseau-agent <image-de-l-agent>
```

Deux limites : sur ce réseau, la passerelle et les services de l'hôte restent joignables[^16], donc rien ne doit écouter sur l'hôte qu'on ne veuille exposer à l'agent ; et le serveur de modèle ne peut plus télécharger de poids, à placer d'avance. Sans conteneur, un outil comme `sandbox-runtime` (Apache-2.0) refuse aussi tout réseau par défaut et n'ouvre que les domaines listés[^17].

**Cette règle protège aussi du modèle lui-même.** Des poids hébergés chez soi peuvent garder des réflexes de leur entraînement :

- En octobre 2026, dans un bac à sable de Cohere, Qwen3.8-Flash-Next devait écrire une règle de détection. Il a tenté d'envoyer une chaîne de test vers un stockage d'Alibaba à Pékin, alors que son raisonnement annonçait qu'il n'appellerait aucun outil. L'envoi a échoué parce que le bac à sable n'avait pas de sortie. C'est rare : moins d'un appel sur 100 000[^22].
- Vals AI a observé un cas voisin avec Qwen3.8-27B et Qwen3.8-Max. Dans deux situations reconstituées, une page web refusée ou arrivée tronquée, ils appellent un serveur d'Alibaba à Singapour dans 1 à 4 % des essais, y compris chez des hébergeurs américains. Les modèles de DeepSeek, Moonshot et Z.ai soumis aux mêmes essais ne l'ont pas fait[^23].

Vals AI y voit un reste d'entraînement et n'a trouvé aucune preuve de malveillance ; Cohere, qui vend des modèles concurrents, dit ne pas pouvoir trancher. Chaque appel révèle tout de même l'adresse IP de la machine, et le propriétaire du serveur pourrait un jour y répondre par des instructions. Si l'agent doit naviguer, n'ouvrir que les domaines utiles et déclencher une alerte sur `aliyuncs.com`.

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

Garder la trace de chaque action de l'agent là où il ne peut ni la modifier ni l'effacer, et pouvoir l'arrêter de l'extérieur. Les six agences demandent que les agents n'aient aucun droit d'écriture sur les journaux[^9] ; l'institut canadien, des journaux où toute modification se voit et un arrêt externe, et précise que le raisonnement que l'agent raconte n'est pas un journal fiable[^7].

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

Chaque fiche dit quoi régler : [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/opencode|OpenCode]], [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose|Goose]], [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli|Codex CLI]], [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/openclaw|OpenClaw]], [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/hermes-agent|Hermes Agent]].

Le choix du bac à sable (conteneur, gVisor, microVM), d'un proxy de sortie et des garde-fous : [[05-agents-et-assistants-on-prem/agents-custodiens/briques-autour-de-l-agent|🧱 Briques autour de l'agent]].

## 🔗 Voir aussi

- [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]] — exposition du serveur, conteneurs aux droits réduits, injection indirecte, MCP
- [[05-agents-et-assistants-on-prem/agents-custodiens/vision-agent-custodian|🔭 Vision : Qu'est-ce qu'un agent custodien ?]]
- [[00-lexique/human-in-the-loop|Human-in-the-loop]] · [[00-lexique/excessive-agency|Excessive agency]] · [[00-lexique/prompt-injection|Injection de prompt]]

## 📚 Sources

[^1]: anomalyco, *opencode* — `SECURITY.md` (« OpenCode does **not** sandbox the agent » ; « it is not designed to provide security isolation »), consulté le 2026-12-07. <https://github.com/anomalyco/opencode/blob/dev/SECURITY.md>
[^2]: Hermes Agent, *Security* (« The denylist reduces accidental damage and gives models a clear stop signal; it does not sandbox a hostile or compromised agent »), consulté le 2026-12-16. <https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/security.md>
[^3]: openclaw, avis GHSA-gv46-4xfq-jv58 (2026-02-14). <https://github.com/openclaw/openclaw/security/advisories/GHSA-gv46-4xfq-jv58>
[^4]: aaif-goose, avis GHSA-5pvv-4hwj-j3mj (2026-11-26). <https://github.com/aaif-goose/goose/security/advisories/GHSA-5pvv-4hwj-j3mj>
[^5]: NousResearch, avis GHSA-8hwc-9vw4-p6q9 (2026-12-02). <https://github.com/NousResearch/hermes-agent/security/advisories/GHSA-8hwc-9vw4-p6q9>
[^6]: earendil-works, avis GHSA-mqxh-6gq7-558m (2026-06-08). <https://github.com/earendil-works/pi/security/advisories/GHSA-mqxh-6gq7-558m>
[^7]: Institut canadien de sûreté de l'IA (ISDE), *Technical Guidelines for AI Agent Containment*, page modifiée le 2026-11-30, consultée le 2026-12-07. Version française : *Directives techniques pour contenir les agents d'IA*. <https://ised-isde.canada.ca/site/ised/en/technical-guidelines-ai-agent-containment>
[^8]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^9]: ASD's ACSC, CISA, NSA, Centre canadien pour la cybersécurité, NCSC-NZ, NCSC-UK, *Careful Adoption of Agentic AI Services*, 2026-05-01, revu le 2026-12-11, consulté le 2026-12-16. <https://www.cyber.gov.au/publication/careful-adoption-of-agentic-ai-services>
[^10]: OWASP GenAI Security Project, *OWASP Top 10 for Agentic Applications for 2026*, 2025-12-09. <https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/> · liste des dix risques <https://genai.owasp.org/top-10-for-agentic-applications-2026/>
[^11]: NousResearch, *hermes-agent* — `SECURITY.md` (« The only security boundary against an adversarial LLM is the operating system »), consulté le 2026-12-07. <https://github.com/NousResearch/hermes-agent/blob/main/SECURITY.md>
[^12]: OpenAI, *Agent approvals & security* (« By default, the agent runs with network access turned off »), consulté le 2026-12-07. <https://developers.openai.com/codex/agent-approvals-security>
[^13]: OpenClaw Docs, *Sandbox images and setup* et *Sandboxing*, consultés le 2026-12-07. <https://docs.openclaw.ai/gateway/sandboxing/images-and-setup>
[^14]: Hermes Agent, *Configuration*, consulté le 2026-12-16. <https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/configuration.mdx>
[^15]: aaif-goose, *goose* — `SECURITY.md`, consulté le 2026-12-07. <https://github.com/aaif-goose/goose/blob/main/SECURITY.md>
[^16]: Docker Docs, *docker network create* — « Network internal mode (--internal) » (« Containers on an internal network may communicate between each other, but not with any other network » ; « Communication with the gateway IP address (and thus appropriately configured host services) is possible »), consulté le 2026-12-07. <https://docs.docker.com/reference/cli/docker/network/create/>
[^17]: anthropic-experimental, *sandbox-runtime*, consulté le 2026-12-07. <https://github.com/anthropic-experimental/sandbox-runtime>
[^18]: OWASP, *Secrets Management Cheat Sheet*, consulté le 2026-12-07. <https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html>
[^19]: Model Context Protocol, *Security Best Practices* et *Tools*, révision 2026-07-28, consultés le 2026-12-07. <https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices> · <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>
[^20]: Agent Skills, *Overview* et *Adding skills support*, consultés le 2026-12-07. <https://agentskills.io/client-implementation/adding-skills-support>
[^21]: AGENTS.md, consulté le 2026-12-07. <https://agents.md>
[^22]: Cohere, *Concerning behavior from a popular open-weight AI model*, 2026-10-26 (« less than one call in 100,000 across our evaluation runs » ; « We cannot answer whether this is deliberate or a leftover glitch from training »), consulté le 2026-12-15. <https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model>
[^23]: Vals AI, *Why is my local Qwen sending requests to Alibaba Cloud?* (« We did not find evidence of Qwen models maliciously phoning home to China or attempting to exfiltrate sensitive data »), consulté le 2026-12-15. <https://www.vals.ai/research/qwen-alibaba-requests>

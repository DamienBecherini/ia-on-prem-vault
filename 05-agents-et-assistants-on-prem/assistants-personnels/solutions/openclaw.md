---
title: "OpenClaw"
description: "L'assistant personnel ouvert le plus répandu (MIT), joignable par messagerie et capable d'agir sur la machine ; le CERT-FR le proscrit sur les postes de travail : à n'utiliser que sur une machine isolée, réglée."
sidebar:
  order: 7
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!danger] Avis du CERT-FR
> Le 13 avril 2026, le CERT-FR a écrit : « En l'état, les assistants personnels autonomes tels qu'OpenClaw ne doivent pas être déployés sur des postes de travail et leur usage doit être proscrit, tant que le produit n'est pas stabilisé et éprouvé du point de vue de la sécurité. » Le bulletin limite leur usage à des environnements de test isolés, sans données sensibles, et demande une validation humaine dès qu'une commande système ou une action à effet de bord est envisagée[^1]. Cette fiche existe parce que c'est l'outil que beaucoup installeront : elle dit sur quelle machine et avec quels réglages.

> [!tip] En bref
> OpenClaw est un assistant à qui l'on écrit depuis sa messagerie habituelle et qui agit sur l'ordinateur où il tourne : il lit et écrit des fichiers, lance des commandes, envoie des messages. Il est gratuit, ouvert, et peut fonctionner avec une IA installée chez vous. Mais tel qu'il est livré, il exécute les commandes sans demander, et l'agence française de cybersécurité déconseille de l'installer sur un poste de travail. Si vous l'essayez, faites-le sur une machine à part, sans données sensibles.

## 🔍 Vue d'ensemble rapide

OpenClaw est un assistant personnel persistant, sous licence MIT, porté par l'OpenClaw Foundation, une fondation sans but lucratif qui n'a ni offre payante ni service hébergé[^2]. Une passerelle tourne en continu sur la machine ; on lui parle par WhatsApp, Telegram ou d'autres messageries, et l'agent agit avec des outils : commandes shell, fichiers, navigateur, messages[^3]. Sa mémoire est faite de simples fichiers Markdown dans son espace de travail (`MEMORY.md`, une note par jour)[^4]. Il fonctionne avec un modèle local : llama.cpp géré par OpenClaw, [[00-lexique/ollama|Ollama]], LM Studio, [[00-lexique/vllm|vLLM]] ou SGLang, sans compte[^5].

> [!warning] Verdict souveraineté
> **⚠️ Configurable, sur machine isolée seulement** : modèle local et mémoire locale possibles, mais les embeddings de la mémoire partent par défaut chez OpenAI, les commandes s'exécutent sans approbation et sans bac à sable par défaut, et le projet a publié plus de 700 avis de sécurité en 2026.

## 💡 Pourquoi ce projet nous intéresse

C'est de loin l'assistant personnel ouvert le plus suivi (environ 396 000 étoiles sur GitHub), celui que les lecteurs de ce guide croiseront[^2]. Sa mémoire en fichiers Markdown est lisible et versionnable, et sa documentation de sécurité est l'une des plus complètes du domaine : modèle de confiance explicite, base durcie, commande d'audit[^6].

## ✅ Points forts

- Licence MIT, fondation indépendante, versions quasi quotidiennes (v2026.12.4 du 2026-12-07)[^2].
- Modèles locaux sans compte ; OpenClaw peut installer et gérer lui-même un serveur llama.cpp adapté à la machine[^5].
- Mémoire en Markdown, index de recherche local en SQLite[^4].
- Garde-fous documentés : les messages privés d'inconnus reçoivent un code d'appairage et sont ignorés jusqu'à approbation ; la passerelle n'écoute que sur la machine locale et exige un jeton ; `openclaw security audit` signale les écarts à la configuration sûre[^6][^7].
- Statistiques d'usage anonymes désactivées par défaut[^8].

## ⚠️ Limites et risques

- **Exécution sans approbation par défaut.** La documentation l'écrit : pour un opérateur unique de confiance, les commandes sur l'hôte sont autorisées sans demande (`security="full"`, `ask="off"`), et le bac à sable est désactivé par défaut[^9][^10].
- **Volume d'avis de sécurité.** 723 avis publiés en 2026, dont 14 critiques (pour la plupart entre février et mars : élévation de droits menant à l'exécution de code, traversée de chemin à l'installation d'un plugin, évasion du bac à sable)[^11]. Il faut suivre les versions de très près.
- **Compétences tierces.** Le registre public ClawHub distribue des compétences que la documentation demande de traiter comme du « code non fiable » ; son propre modèle de menace note qu'une compétence installée n'est pas isolée des droits de l'agent[^12]. Le CERT-FR cite des compétences utilisées pour distribuer un logiciel malveillant[^1].
- **Petits modèles et injection.** La documentation prévient que les modèles locaux n'ont pas les filtres des services en ligne, et que le risque d'injection de consigne est souvent trop élevé avec les modèles anciens ou petits dès que l'agent a des outils ou lit du contenu extérieur[^5][^13].
- **Une passerelle, une frontière de confiance.** OpenClaw n'est pas conçu pour séparer des utilisateurs qui ne se font pas confiance : une passerelle par personne, idéalement par machine[^9].

## 🔒 Souveraineté et confidentialité

- **Données :** conversations envoyées au fournisseur de modèle et aux messageries configurés[^2].
- **Modèle :** local possible (llama.cpp, Ollama, LM Studio, vLLM, SGLang)[^5].
- **Mémoire :** fichiers Markdown locaux ; mais « OpenClaw uses OpenAI embeddings by default » : la recherche dans la mémoire envoie des extraits à OpenAI tant qu'on n'a pas choisi un fournisseur local (`memory.search.provider` : GGUF local, Ollama, LM Studio)[^4].
- **Télémétrie :** statistiques anonymes sur accord seulement ; mais une vérification quotidienne des mises à jour part par défaut (version, système, architecture), coupée par `update.checkOnStart: false`[^8].
- **Mode 100 % hors ligne :** possible avec modèle et embeddings locaux et vérification des mises à jour coupée ; les messageries restent, elles, des services en ligne.
- **Verdict :** ⚠️ configurable, et seulement sur une machine dédiée.

## 🛠️ Réglage minimal

Machine virtuelle ou ordinateur dédié, sans données sensibles ni secrets de l'entreprise, comme le demande le CERT-FR. Puis, dans la configuration (inspirée de la base durcie de la documentation)[^6][^10][^8][^4] :

```json5
{
  gateway: { mode: "local", bind: "loopback", auth: { mode: "token", token: "<jeton long et aléatoire>" } },
  update: { checkOnStart: false },
  agents: { defaults: { sandbox: { mode: "all" } } },
  memory: { search: { provider: "local" } },
  tools: {
    profile: "messaging",
    fs: { workspaceOnly: true },
    exec: { security: "deny", ask: "always" },
    elevated: { enabled: false },
  },
}
```

Garder l'appairage des messages privés et la mention obligatoire dans les groupes, ne pas installer de compétence sans l'avoir lue, et lancer `openclaw security audit --deep` après chaque changement[^6][^7].

## 📊 Maturité du projet

Projet extrêmement actif (MIT, environ 396 000 étoiles), financé par des donateurs dont Amazon, OpenAI et Red Hat, avec le soutien technique de GitHub et NVIDIA ; selon le README, aucun n'en est propriétaire ni ne le dirige[^2]. La vitesse de développement a un revers : 723 avis de sécurité en 2026[^11]. Pour le CERT-FR, le produit n'est pas encore « stabilisé et éprouvé »[^1].

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/hermes-agent|Hermes Agent]] — même famille, approbation par défaut et moteur local intégré
- [[05-agents-et-assistants-on-prem/assistants-personnels/index|🧑‍💼 Assistants personnels : comparatif]]
- [[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]]
- [[00-lexique/prompt-injection|Injection de prompt]] · [[00-lexique/excessive-agency|Excessive agency]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016 : « les assistants personnels autonomes tels qu'OpenClaw ne doivent pas être déployés sur des postes de travail » ; usage limité à des environnements de test isolés sans données sensibles ; « une validation humaine doit être obligatoire dès qu'une commande système ou une action à effet de bord est envisagée » ; compétences OpenClaw utilisées pour distribuer un logiciel malveillant, d'après Trend Micro), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: openclaw, *openclaw* (README : « OpenClaw is stewarded by the OpenClaw Foundation, an independent 501(c)(3), and has no paid tier, hosted service, or token » ; « OpenAI is a donor, not an owner » ; donateurs dont Amazon, OpenAI, Red Hat, soutien technique de GitHub et NVIDIA ; « Your prompts go to the model provider and chat platforms you configure » ; licence MIT, environ 396 000 étoiles, release v2026.12.4 du 2026-12-07), consulté le 2026-12-07. <https://github.com/openclaw/openclaw>
[^3]: OpenClaw Docs, *Trust model* (« Your AI assistant can execute arbitrary shell commands, read/write files, access network services, and send messages to anyone (if given channel access) »), consulté le 2026-12-07. <https://docs.openclaw.ai/gateway/security/trust-model>
[^4]: OpenClaw Docs, *Memory* (« OpenClaw remembers things by writing plain Markdown files in your agent's workspace » ; « OpenClaw uses OpenAI embeddings by default. Set `memory.search.provider` explicitly to use […] local GGUF, Ollama, LM Studio […] ») et *Builtin memory engine* (index SQLite ; sans fournisseur d'embeddings, recherche par mots-clés seule), consultés le 2026-12-07. <https://docs.openclaw.ai/concepts/memory> · <https://docs.openclaw.ai/concepts/memory-builtin>
[^5]: OpenClaw Docs, *Local models* (serveur llama.cpp géré, Ollama, LM Studio, vLLM, SGLang, MLX ; « Local models do not provide hosted providers' safety filters ») et *Ollama* (URL locale sans jeton), consultés le 2026-12-07. <https://docs.openclaw.ai/gateway/local-models> · <https://docs.openclaw.ai/providers/ollama>
[^6]: OpenClaw Docs, *Security* (`openclaw security audit`, `--deep`, `--fix`) et *Hardened baseline* (`exec: { security: "deny", ask: "always" }`, `elevated: { enabled: false }`, `fs: { workspaceOnly: true }`), consultés le 2026-12-07. <https://docs.openclaw.ai/gateway/security> · <https://docs.openclaw.ai/gateway/security/hardened-baseline>
[^7]: OpenClaw Docs, *Access control* (politique `pairing` par défaut : « Unknown senders get a pairing code; bot ignores them until approved ») et *Network exposure* (écoute sur `loopback` par défaut, authentification exigée), consultés le 2026-12-07. <https://docs.openclaw.ai/gateway/security/access-control> · <https://docs.openclaw.ai/gateway/security/network-exposure>
[^8]: OpenClaw Docs, *Telemetry* (« Automatic update checks send a daily request by default » ; statistiques anonymes « off by default » ; `update.checkOnStart: false` ou `OPENCLAW_NO_AUTO_UPDATE=1`), consulté le 2026-12-07. <https://docs.openclaw.ai/gateway/telemetry>
[^9]: OpenClaw Docs, *Trust model* (« Trusted single-operator default: host exec on gateway/node is allowed without approval prompts » ; une passerelle par frontière de confiance), consulté le 2026-12-07. <https://docs.openclaw.ai/gateway/security/trust-model>
[^10]: OpenClaw Docs, *Sandboxing* (« Sandboxing is off by default » ; modes `off`, `non-main`, `all`, Docker par défaut), consulté le 2026-12-07. <https://docs.openclaw.ai/gateway/sandboxing>
[^11]: openclaw, avis de sécurité publiés en 2026 : 723 au 2026-12-07 (14 critiques, 250 hauts, 390 moyens, 69 bas), dont GHSA-gv46-4xfq-jv58 (exécution de code par contournement d'approbation), GHSA-qrq5-wjgg-rvqw (traversée de chemin à l'installation d'un plugin) et GHSA-9p3r-hh9g-5cmg (évasion du bac à sable). <https://github.com/openclaw/openclaw/security/advisories>
[^12]: OpenClaw Docs, *Skills* (« ClawHub is the public skills registry » ; « Treat third-party skills as untrusted code ») et modèle de menace du dépôt (« No runtime execution sandbox isolates a skill from the agent's own privileges once installed »), consultés le 2026-12-07. <https://docs.openclaw.ai/tools/skills> · <https://github.com/openclaw/openclaw/blob/main/docs/security/THREAT-MODEL-ATLAS.md>
[^13]: OpenClaw Docs, *Prompt injection* (« For tool-enabled agents or agents that read untrusted content, prompt-injection risk with older/smaller models is often too high »), consulté le 2026-12-07. <https://docs.openclaw.ai/gateway/security/prompt-injection>

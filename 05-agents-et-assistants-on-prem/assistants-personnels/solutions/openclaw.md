---
title: "OpenClaw"
description: "L'assistant personnel ouvert le plus répandu (MIT), joignable par messagerie et capable d'agir sur la machine ; le CERT-FR le proscrit sur les postes de travail : à n'utiliser que sur une machine isolée, réglée."
sidebar:
  order: 7
last_modified: "2026-12-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!danger] Avis du CERT-FR
> Le 13 avril 2026, le CERT-FR a écrit : « En l'état, les assistants personnels autonomes tels qu'OpenClaw ne doivent pas être déployés sur des postes de travail et leur usage doit être proscrit, tant que le produit n'est pas stabilisé et éprouvé du point de vue de la sécurité. » Le bulletin limite leur usage à des environnements de test isolés, sans données sensibles, et demande une validation humaine dès qu'une commande système ou une action à effet de bord est envisagée[^1].

> [!tip] En bref
> OpenClaw est un assistant à qui l'on écrit depuis sa messagerie habituelle et qui agit sur l'ordinateur où il tourne : il lit et écrit des fichiers, lance des commandes, envoie des messages. Il est gratuit, ouvert, et peut fonctionner avec une IA installée chez vous. Mais tel qu'il est livré, il exécute les commandes sans demander, et l'agence française de cybersécurité déconseille de l'installer sur un poste de travail. Si vous l'essayez, faites-le sur une machine à part, sans données sensibles.

> [!warning] Verdict : ⚠️ configurable, sur une machine isolée seulement
> Cette fiche existe parce que c'est l'assistant ouvert le plus répandu, pas parce que le guide le conseille : [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/hermes-agent|Hermes Agent]] rend le même service avec des réglages plus prudents. Si vous y tenez : une machine virtuelle ou un ordinateur dédié, la version 2026.11.4 au moins, et une passerelle par personne, car il n'est pas conçu pour séparer des utilisateurs qui ne se font pas confiance[^2].
>
> **Modèle local** : llama.cpp géré par OpenClaw, [[00-lexique/ollama|Ollama]], LM Studio, [[00-lexique/vllm|vLLM]] ou SGLang, sans compte[^3]. Un modèle local n'a pas les filtres de sécurité des services en ligne[^3]. Éviter surtout les petits : la documentation juge le risque d'[[00-lexique/prompt-injection|injection de prompt]] « souvent trop élevé » avec eux dès que l'agent a des outils ou lit du contenu extérieur[^4].

## 📤 Ce qui sort de la machine par défaut

- **Des extraits de sa mémoire vers OpenAI.** La mémoire est faite de fichiers locaux, mais la recherche dedans passe par les [[00-lexique/embedding|embeddings]] d'OpenAI, même avec un modèle local. À régler : `memory.search.provider: "local"`[^5].
- **Une vérification quotidienne des mises à jour** (version, système) : `update.checkOnStart: false`. Les statistiques d'usage, elles, attendent votre accord[^6].
- **Vos échanges**, qui passent par la messagerie que vous avez branchée.

## ⚠️ Ce qu'il fait sans demander

- **Lancer des commandes sur la machine.** Ni approbation ni bac à sable par défaut. À régler : `sandbox.mode: "all"`, `exec: { security: "deny", ask: "always" }`, `elevated.enabled: false` et `fs.workspaceOnly: true`[^2][^7][^8].
- **Lire les conversations de tous ses agents.** Chaque agent voit les sessions des autres, sur toute la passerelle. À régler : `tools.sessions.visibility: "agent"` et `tools.agentToAgent.enabled: false`[^9].
- **Donner ses droits aux compétences installées.** Le registre public ClawHub distribue du code que la documentation demande de traiter comme « non fiable »[^10], et le CERT-FR cite des compétences qui ont servi à diffuser un logiciel malveillant[^1]. N'en installer aucune sans l'avoir lue.

Deux protections sont en place dès le départ, à ne pas retirer : la passerelle n'écoute que sur la machine et exige un jeton ; un inconnu qui écrit reçoit un code d'appairage et reste ignoré jusqu'à votre accord[^11]. Dans un groupe, exiger qu'on le mentionne pour qu'il réponde[^8]. Après chaque changement, lancer `openclaw security audit --deep`.

## 🛡️ Avis de sécurité

723 avis en 2026, dont 14 critiques : c'est de loin le plus grand nombre de la sélection. Aucun n'est sans correctif au 12 décembre. Le dernier (19 novembre, gravité haute) permettait à un agent restreint de contourner l'approbation en déléguant sa tâche ; il est corrigé en 2026.11.4, et en 2026.10.33 sur l'ancienne ligne[^12]. Les versions sortent presque chaque jour : les suivre de près.

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] · [[00-lexique/excessive-agency|Excessive agency]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: OpenClaw Docs, *Trust model* (« host exec on gateway/node is allowed without approval prompts » ; « one trust boundary per gateway »), consulté le 2026-12-12. <https://docs.openclaw.ai/gateway/security/trust-model>
[^3]: OpenClaw Docs, *Local models*, consulté le 2026-12-12. <https://docs.openclaw.ai/gateway/local-models>
[^4]: OpenClaw Docs, *Prompt injection* (« prompt-injection risk with older/smaller models is often too high »), consulté le 2026-12-12. <https://docs.openclaw.ai/gateway/security/prompt-injection>
[^5]: OpenClaw Docs, *Memory* (« OpenClaw uses OpenAI embeddings by default »), consulté le 2026-12-12. <https://docs.openclaw.ai/concepts/memory>
[^6]: OpenClaw Docs, *Telemetry* (« Automatic update checks send a daily request by default »), consulté le 2026-12-12. <https://docs.openclaw.ai/gateway/telemetry>
[^7]: OpenClaw Docs, *Sandboxing* (« Sandboxing is off by default »), consulté le 2026-12-12. <https://docs.openclaw.ai/gateway/sandboxing>
[^8]: OpenClaw Docs, *Hardened baseline*, consulté le 2026-12-12. <https://docs.openclaw.ai/gateway/security/hardened-baseline>
[^9]: OpenClaw Docs, *Cross-agent, session, and subagent tools* (« Cross-agent access is on by default »), consulté le 2026-12-12. <https://docs.openclaw.ai/gateway/config-tools/sessions-and-subagents>
[^10]: OpenClaw Docs, *Skills* (« Treat third-party skills as untrusted code »), consulté le 2026-12-12. <https://docs.openclaw.ai/tools/skills>
[^11]: OpenClaw Docs, *Access control* (« Unknown senders get a pairing code; bot ignores them until approved ») et *Network exposure*, consultés le 2026-12-12. <https://docs.openclaw.ai/gateway/security/access-control> · <https://docs.openclaw.ai/gateway/security/network-exposure>
[^12]: openclaw, avis de sécurité, dont GHSA-pw3x-g8v8-fvj2 (haute, 2026-11-19), décompte du 2026-12-12. <https://github.com/openclaw/openclaw/security/advisories>

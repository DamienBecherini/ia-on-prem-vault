---
title: "OpenClaw : assistant personnel à isoler"
description: "L'assistant personnel ouvert le plus répandu (MIT), joignable par messagerie et capable d'agir sur la machine ; le CERT-FR le proscrit sur les postes de travail : à n'utiliser que sur une machine isolée, réglée."
sidebar:
  label: "OpenClaw"
  order: 7
last_modified: "2026-12-16"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "07-confidentialite/sovereignty-and-privacy"
last_verified: "2026-12-16"
verified_by: "Fable 5.2"
verified_hitl: true
---

> [!danger] Avis du CERT-FR
> Le 13 avril 2026, le CERT-FR a écrit : « En l'état, les assistants personnels autonomes tels qu'OpenClaw ne doivent pas être déployés sur des postes de travail et leur usage doit être proscrit, tant que le produit n'est pas stabilisé et éprouvé du point de vue de la sécurité. » Le bulletin limite leur usage à des environnements de test isolés, sans données sensibles, et demande une validation humaine dès qu'une commande système ou une action à effet de bord est envisagée[^1].

> [!tip] En bref
> OpenClaw est un assistant à qui l'on écrit depuis sa messagerie habituelle et qui agit sur l'ordinateur où il tourne : il lit et écrit des fichiers, lance des commandes, envoie des messages. Il est gratuit, ouvert, et peut fonctionner avec une IA installée chez vous. Mais tel qu'il est livré, il exécute les commandes sans demander, et l'agence française de cybersécurité demande de proscrire son usage sur un poste de travail. Si vous l'essayez, faites-le sur une machine à part, sans données sensibles.

> [!warning] Verdict : ⚠️ configurable, sur une machine isolée seulement
> Cette fiche existe parce que c'est l'assistant ouvert le plus répandu, pas parce que le guide le conseille : [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/hermes-agent|Hermes Agent]] rend le même service avec des réglages plus prudents. Si vous y tenez : une machine virtuelle ou un ordinateur dédié, la version 2026.11.4 au moins, et une passerelle par personne.

## ✅ Points forts

- **Une fondation, sans offre payante.** Licence MIT ; le projet est porté par l'OpenClaw Foundation, une association à but non lucratif, sans abonnement ni service hébergé[^2].
- **Un modèle local sans compte.** OpenClaw peut installer et gérer lui-même un serveur llama.cpp, réglé selon la mémoire et la carte graphique de la machine[^3].
- **Une mémoire lisible** : de simples fichiers Markdown dans l'espace de travail de l'agent, que l'on peut relire et versionner[^4].
- **Une documentation de sécurité parmi les plus complètes** : modèle de confiance explicite, configuration durcie de référence, et une commande d'audit, `openclaw security audit`[^5].
- **Deux protections en place dès le départ, à ne pas retirer** : la passerelle n'écoute que sur la machine et exige un jeton (dans un conteneur, elle écoute par défaut sur toutes les interfaces : fixer `gateway.bind: "loopback"`) ; un inconnu qui écrit reçoit un code d'appairage et reste ignoré jusqu'à votre accord[^6].

## ⚠️ Limites et risques

- **Il lance des commandes sur la machine sans demander.** Ni approbation ni bac à sable par défaut. À régler : `agents.defaults.sandbox.mode: "all"` et, sous `tools`, `exec: { security: "deny", ask: "always" }`, `elevated: { enabled: false }` et `fs: { workspaceOnly: true }`[^7][^8][^9]. Ne pas y ajouter la clé plus récente `tools.exec.mode` : les deux ne se mélangent pas[^15]. Dans un groupe, exiger qu'on le mentionne pour qu'il réponde[^9]. Après chaque changement, lancer `openclaw security audit --deep`.
- **Chaque agent lit les conversations des autres**, sur toute la passerelle. À régler : `tools.sessions.visibility: "agent"` et `tools.agentToAgent.enabled: false`[^10].
- **Une passerelle, une frontière de confiance.** Il n'est pas conçu pour séparer des utilisateurs qui ne se font pas confiance : une passerelle par personne[^7].
- **Les compétences installées ont ses droits.** Le registre public ClawHub distribue du code que la documentation demande de traiter comme « non fiable »[^11], et Trend Micro y a trouvé des centaines de compétences malveillantes, qui installaient un voleur de données sur macOS[^16]. N'en installer aucune sans l'avoir lue.
- **Les petits modèles l'exposent davantage.** Un modèle local n'a pas les filtres de sécurité des services en ligne[^3], et la documentation juge le risque d'[[00-lexique/prompt-injection|injection de prompt]] « souvent trop élevé » avec les petits modèles dès que l'agent a des outils ou lit du contenu extérieur[^12].
- **Avis de sécurité.** 723 avis en 2026, dont 14 critiques, pour la plupart en février et mars : exécution de code par contournement d'une approbation, traversée de chemin à l'installation d'un module, évasion du bac à sable. C'est de loin le plus grand nombre de la sélection. Aucun n'est sans correctif au 16 décembre. Le dernier (19 novembre, gravité haute) permettait à un agent restreint de contourner l'approbation en déléguant sa tâche ; il est corrigé en 2026.11.4, et en 2026.10.33 sur la ligne à support prolongé[^13]. Les versions sortent presque chaque jour : les suivre de près.

## 🔒 Souveraineté et confidentialité

- **Données** : vos échanges passent par la messagerie que vous avez branchée, et partent au fournisseur de modèle choisi[^2].
- **Modèle** : local par llama.cpp, [[00-lexique/ollama|Ollama]], LM Studio, [[00-lexique/vllm|vLLM]] ou SGLang, sans compte[^3].
- **Mémoire** : des fichiers locaux, mais la recherche dedans passe par les [[00-lexique/embedding|embeddings]] d'OpenAI, même avec un modèle local : des extraits partent chez OpenAI. À régler : `memory.search.provider: "local"`[^4].
- **Télémétrie** : les statistiques d'usage attendent votre accord. Une vérification quotidienne des mises à jour (version, système) part par défaut. `update.checkOnStart: false` la coupe, mais arrête aussi les mises à jour automatiques : il faut alors les suivre à la main[^14].
- **Hors ligne** : possible avec un modèle et des embeddings locaux, et la vérification des mises à jour coupée ; les messageries restent des services en ligne.

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] · [[00-lexique/excessive-agency|Excessive agency]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: CERT-FR, *Vulnérabilités et risques des produits d'automatisation par IA agentique sur les postes de travail* (CERTFR-2026-ACT-016), 2026-04-13. <https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016/>
[^2]: openclaw, *openclaw*, README, consulté le 2026-12-13. <https://github.com/openclaw/openclaw>
[^3]: OpenClaw Docs, *Local models*, consulté le 2026-12-13. <https://docs.openclaw.ai/gateway/local-models>
[^4]: OpenClaw Docs, *Memory*, consulté le 2026-12-13. <https://docs.openclaw.ai/concepts/memory>
[^5]: OpenClaw Docs, *Security*, consulté le 2026-12-13. <https://docs.openclaw.ai/gateway/security>
[^6]: OpenClaw Docs, *Access control* et *Network exposure*, consultés le 2026-12-16. <https://docs.openclaw.ai/gateway/security/access-control> · <https://docs.openclaw.ai/gateway/security/network-exposure>
[^7]: OpenClaw Docs, *Trust model*, consulté le 2026-12-12. <https://docs.openclaw.ai/gateway/security/trust-model>
[^8]: OpenClaw Docs, *Sandboxing*, consulté le 2026-12-12. <https://docs.openclaw.ai/gateway/sandboxing>
[^9]: OpenClaw Docs, *Hardened baseline*, consulté le 2026-12-16. <https://docs.openclaw.ai/gateway/security/hardened-baseline>
[^10]: OpenClaw Docs, *Cross-agent, session, and subagent tools*, consulté le 2026-12-12. <https://docs.openclaw.ai/gateway/config-tools/sessions-and-subagents>
[^11]: OpenClaw Docs, *Skills* (« Treat third-party skills as untrusted code »), consulté le 2026-12-12. <https://docs.openclaw.ai/tools/skills>
[^12]: OpenClaw Docs, *Prompt injection*, consulté le 2026-12-12. <https://docs.openclaw.ai/gateway/security/prompt-injection>
[^13]: openclaw, avis de sécurité, dont GHSA-gv46-4xfq-jv58, GHSA-qrq5-wjgg-rvqw, GHSA-9p3r-hh9g-5cmg (évasion du bac à sable) et GHSA-pw3x-g8v8-fvj2 (haute, 2026-11-19), décompte du 2026-12-16. <https://github.com/openclaw/openclaw/security/advisories>
[^14]: OpenClaw Docs, *Telemetry*, consulté le 2026-12-16. <https://docs.openclaw.ai/gateway/telemetry>
[^15]: OpenClaw Docs, *Exec approvals*, consulté le 2026-12-16. <https://docs.openclaw.ai/tools/exec-approvals>
[^16]: Trend Micro, *Malicious OpenClaw Skills Used to Distribute Atomic macOS Stealer*, février 2026, étude à laquelle renvoie le CERT-FR. <https://www.trendmicro.com/en_us/research/26/b/openclaw-skills-used-to-distribute-atomic-macos-stealer.html>

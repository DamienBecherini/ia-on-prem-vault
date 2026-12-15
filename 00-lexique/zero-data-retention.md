---
title: "🔐 Zero Data Retention (ZDR)"
description: "Clause contractuelle d'API cloud LLM : ni persistance, ni réutilisation, ni revue humaine des prompts et réponses pour les modèles et endpoints couverts."
aliases:
  - ZDR
  - Zero Retention Policy
  - Politique zéro rétention
tags:
  - lexique
  - conformité
sidebar:
  order: 71
last_modified: "2026-12-15"
last_verified: "2026-12-15"
verified_by: "Opus 5.5"
---

## 📝 Définition courte

Engagement contractuel (*Zero Data Retention*, « aucune conservation des données ») d'un fournisseur de modèles par API : pour les modèles et les fonctions couverts, il ne garde ni vos requêtes ni ses réponses une fois la réponse envoyée. Il se demande ou s'active, connaît des exceptions, et le client n'a aucun moyen de le vérifier.

## 📖 Définition détaillée

Sous une clause ZDR, le contenu des échanges n'est ni stocké ni journalisé après la réponse. Il ne reste donc rien à relire, à voler ou à remettre à un juge, hors exceptions ci-dessous. Le fournisseur garde en revanche des données de facturation : qui a appelé, quand, pour quel volume.

Deux choses voisines n'en font pas partie :

- **Le refus de l'entraînement.** Un fournisseur peut promettre de ne pas entraîner ses modèles sur vos données, et les garder quand même 30 jours. OpenAI et Anthropic n'entraînent pas sur les données de l'API sans votre accord, avec ou sans ZDR ; chez Mistral, le refus est un réglage séparé[^1][^2][^3].
- **L'accord de sous-traitance** qu'exige le RGPD pour des données personnelles. Une clause ZDR ne le remplace pas.

### Sans ZDR, ce qui est gardé

| Fournisseur | Règle de départ | Pour obtenir ZDR |
| :-- | :-- | :-- |
| **Anthropic** | Effacement sous 30 jours ; jusqu'à 2 ans pour un échange signalé[^4] | Demande à l'équipe commerciale, organisation par organisation[^2] |
| **OpenAI** | 30 jours de journaux, pour surveiller les abus[^1] | Accord préalable, par l'équipe commerciale[^1] |
| **Mistral** | 30 jours, pour surveiller les abus[^5] | Demande motivée, comptes payants, à sa discrétion[^3] |
| **Amazon Bedrock** | Selon le modèle : jusqu'à 30 jours pour les Claude Fable, rien pour les modèles Claude sortis avant Fable 5[^6] | Mode `none`, en libre-service[^6] |
| **Microsoft Foundry** (modèles d'OpenAI sur Azure) | Un échange signalé peut être stocké et relu par un employé[^7] | Formulaire, sous conditions ; fermé au 15 janvier 2027 pour GPT-6.2 et les modèles d'OpenAI suivants[^7] |

La marche à suivre chez Anthropic et Amazon, le cas d'OpenAI en Europe et les hébergeurs européens qui ne gardent rien par défaut sont dans [[07-confidentialite/local-agent-remote-model|Agent chez soi, modèle par API]].

## ⚠️ Ce que ZDR ne couvre pas (décembre 2026)

- **Les modèles les plus puissants d'Anthropic.** Claude Fable et Mythos (versions 5, 5.1 et 5.2), dits *Covered Models*, imposent au moins 30 jours de conservation sur toutes les plateformes, sauf autorisation expresse. Une variante en bêta publique, *Enterprise Frontier Safeguards*, place ces données dans un stockage que le client contrôle[^8].
- **Les fonctions qui stockent par construction** : fichiers, traitement par lots, agents hébergés, conversations. Les trois éditeurs les excluent[^1][^2][^3], et rien ne garantit que l'API les refuse : chez Anthropic, la requête passe et ses données sortent de l'accord[^2].
- **Les modèles expérimentaux de Mistral** (*Labs* et *Preview*), exclus de ZDR comme du refus d'entraînement[^9].
- **Les contenus signalés.** Anthropic peut garder jusqu'à deux ans un échange que ses systèmes signalent[^2] ; OpenAI garde, pour examen par une personne, une image que son filtre prend pour un contenu pédocriminel[^1].
- **L'avenir.** Anthropic proposait ZDR sur ses modèles, puis a sorti les plus puissants sans lui à partir de juin 2026[^8]. OpenAI se réserve le droit d'en exclure un modèle pour un client donné, après l'avoir prévenu par écrit[^1]. La liste se relit à chaque nouveau modèle.

## ⚠️ Ne pas garder n'est pas ne pas voir

ZDR règle ce que le fournisseur **garde**, pas ce qu'il **voit**. Vos données quittent toujours l'organisation, et le fournisseur les traite en clair le temps de répondre.

| Exigence | ZDR | API en enclave | Sur place |
| :-- | :-- | :-- | :-- |
| Rien n'est gardé chez le fournisseur | ✅ promis, pour ce qui est couvert | Selon l'offre | ✅ |
| Le fournisseur ne peut pas lire | ❌ | ✅ vérifiable, avec des limites | ✅ |
| Rien ne sort de chez vous | ❌ | ❌ | ✅ |

Pour des données de santé, aucun texte ne dit que ZDR dispense d'un hébergeur certifié HDS : voir [[07-confidentialite/sovereignty-and-privacy|Souveraineté & Confidentialité]].

## 💡 Pourquoi c'est important

La durée de conservation décide de ce qu'un tiers peut encore obtenir. En 2025, un tribunal américain a interdit à OpenAI d'effacer des conversations, y compris celles de l'API sans accord ZDR (voir [[07-confidentialite/what-happens-to-your-conversations|Ce que deviennent vos conversations]]). Mais ZDR reste une promesse : pour une garantie technique, voir [[00-lexique/confidential-computing|Calcul confidentiel]] ; pour que rien ne sorte, un modèle [[00-lexique/on-premise|on-premise]].

## 🔗 Voir aussi

- [[07-confidentialite/local-agent-remote-model|Agent chez soi, modèle par API]]
- [[07-confidentialite/contract-vs-technical-guarantees|Contrat, qualification, technique]]
- [[07-confidentialite/sovereignty-and-privacy|Souveraineté & Confidentialité]]
- [[00-lexique/confidential-computing|Calcul confidentiel]]
- [[00-lexique/on-premise|On-Premise (IA)]]
- [[00-lexique/ai-glossary|📖 Glossaire IA]]

[^1]: OpenAI, *Data controls in the OpenAI platform*, lu le 2026-12-15. <https://developers.openai.com/api/docs/guides/your-data>
[^2]: Anthropic, *API and data retention*, lu le 2026-12-15. <https://platform.claude.com/docs/en/manage-claude/api-and-data-retention>
[^3]: Mistral AI, *Can I activate Zero Data Retention (ZDR)?*, lu le 2026-12-15. <https://help.mistral.ai/en/articles/347612-can-i-activate-zero-data-retention-zdr>
[^4]: Anthropic, *How long do you store my organization's data?*, 1er juillet 2026, lu le 2026-12-15. <https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data>
[^5]: Mistral AI, *Privacy Policy*, section 5, lue le 2026-12-15. <https://legal.mistral.ai/terms/privacy-policy>
[^6]: AWS, *Amazon Bedrock — Data retention* et *Amazon Bedrock abuse detection*, lus le 2026-12-15. <https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html> · <https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html>
[^7]: Microsoft, *Data, privacy, and security for Foundry Models sold by Azure in Microsoft Foundry* et *Abuse monitoring* (« Modified abuse monitoring »), lus le 2026-12-15. <https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy> · <https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/abuse-monitoring>
[^8]: Anthropic, *Covered Models*, lu le 2026-12-15. <https://support.claude.com/en/articles/15425695-covered-models>
[^9]: Mistral AI, *Commercial Terms of Service*, en vigueur le 25 septembre 2026, article 4.3, lu le 2026-12-15. <https://legal.mistral.ai/terms/commercial-terms-of-service>

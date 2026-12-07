---
title: "🧭 Agent chez soi, modèle par API : les solutions intermédiaires"
description: "Quand le budget ne permet pas une machine de calcul, l'agent et les données restent chez vous et seul le modèle est loué : API sans conservation, API en enclave, puis le cas du serveur loué."
sidebar:
  order: 6
last_modified: "2026-12-07"
prices_valid_as_of: "2026-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
  - "05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees"
---

> [!tip] En bref
> Faire tourner un bon modèle chez soi demande une machine coûteuse. Il existe un montage intermédiaire : l'agent, les documents et la mémoire restent sur une petite machine à vous, et seul le modèle est loué, appelé par une API. La protection dépend alors de l'API choisie : une promesse de ne rien garder, ou une enclave que vous pouvez vérifier. Si vous ne voulez gérer aucun matériel, l'agent part lui aussi chez un hébergeur, et la question de confiance se pose une seconde fois.

Cette page prolonge les trois niveaux de [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Souveraineté & Confidentialité]]. Elle détaille ce qui existe entre « tout chez soi » et « tout dans le cloud ».

---

## 🪜 Trois situations

```mermaid
flowchart TD
    A[Budget pour une machine de calcul ?] -- Oui --> B[1. Tout chez vous]
    A -- Non --> C[Prêt à gérer une petite machine ?]
    C -- Oui --> D[2. Agent chez vous, modèle par API]
    C -- Non --> E[3. Agent sur un serveur loué]
```

| Situation | Où tourne l'agent | Où tourne le modèle | À qui vous faites confiance |
| :-- | :-- | :-- | :-- |
| **1. Tout chez vous** | Votre machine | Votre machine | À vous-même |
| **2. Agent chez vous, modèle par API** | Votre machine | Chez un fournisseur | Au fournisseur du modèle |
| **3. Agent sur un serveur loué** | Chez un hébergeur | Chez un fournisseur, ou chez le même hébergeur | À l'hébergeur et au fournisseur du modèle |

La situation 1 est le cœur de ce guide : voir [[02-materiel/index|Matériel]] et les [[04-blueprints/scenario-a-dev-lab|Blueprints]]. Son coût d'entrée tient à la mémoire graphique ([[00-lexique/vram|VRAM]]) qu'exigent les modèles capables de mener un agent. Les situations 2 et 3 sont l'objet de cette page.

---

## 🏠 Situation 2 : l'agent chez vous, le modèle loué

### Ce qui reste, ce qui part

Un agent sans modèle local se contente d'une machine modeste : un mini-PC ou un petit serveur suffit pour le logiciel d'agent, les documents, la mémoire et les journaux.

| Reste chez vous | Part chez le fournisseur du modèle |
| :-- | :-- |
| Les documents et les bases de données | Chaque requête, avec les extraits de documents que l'agent a jugés utiles |
| La mémoire de l'agent et son historique | Les résultats des outils que l'agent renvoie au modèle |
| Les identifiants et les accès à vos logiciels | Les consignes données à l'agent |
| Les journaux | |

Il ne faut pas s'y tromper : tout ce que l'agent lit pour travailler finit par passer chez le fournisseur du modèle, morceau par morceau. Ce montage protège vos données au repos et vos accès. La protection de ce qui transite dépend de l'API.

### Trois familles d'API

| Famille | Garantie | Modèles | Pour quelles données |
| :-- | :-- | :-- | :-- |
| **API sans conservation** d'un grand éditeur (clause [[00-lexique/zero-data-retention\|ZDR]]) | Contractuelle, sous droit américain | Les meilleurs du marché | Celles dont la lecture par un tiers serait gênante, pas grave |
| **API européenne sans conservation par défaut** | Contractuelle, sous droit européen ou suisse | Modèles ouverts | Les mêmes, quand l'ordre d'un État étranger est le risque à écarter |
| **API en enclave** ([[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference\|inférence confidentielle]]) | Technique, vérifiable | Modèles ouverts, choix étroit | Celles dont la lecture par un tiers serait grave |

Ce que vaut chaque type de garantie est détaillé dans [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|Contrat, qualification, technique]].

---

## 🔑 Claude sans conservation, en pratique

### Un abonnement n'est pas un accès API

Un abonnement Claude améliore l'usage de l'application ; l'API est un produit distinct, facturé à part[^1]. La différence compte pour la confidentialité :

- les offres grand public (Free, Pro, Max, Ultra) sont **exclues** de l'accord de non-conservation, y compris quand elles servent à faire tourner Claude Code[^2] ;
- l'API relève des conditions commerciales : les données conservées ne servent jamais à l'entraînement sans votre autorisation expresse[^2].

Pour un agent qui traite les données d'un client, il faut donc un compte API ouvert au nom de l'organisation concernée, pas l'abonnement de la personne qui l'installe.

### Voie 1 : l'accord ZDR d'Anthropic

- **Comment l'obtenir.** Il faut contacter l'équipe commerciale d'Anthropic. L'accord est activé organisation par organisation. Ni seuil de dépense, ni délai, ni prix ne sont publiés[^2].
- **Ce qu'il couvre.** Les appels à l'API Messages, le comptage de tokens, la mise en cache des requêtes, les outils exécutés chez vous (terminal, éditeur de fichiers, mémoire), et Claude Code utilisé avec une clé d'API de l'organisation[^2].
- **Ce qu'il ne couvre pas.** La console et son bac à sable, le traitement par lots, l'API de fichiers, l'exécution de code chez Anthropic, le connecteur MCP, les agents gérés par Anthropic[^2]. Un agent qui veut rester couvert n'active pas ces fonctions.
- **Les modèles exclus.** Claude Fable et Claude Mythos (versions 5, 5.1 et 5.2) imposent une conservation de 30 jours ; l'accord ne s'y applique pas, sauf autorisation expresse. Opus 5.5, Sonnet 5.5 et Haiku 5.5 n'en font pas partie[^2].
- **Les exceptions.** Même avec l'accord, Anthropic peut conserver des données quand la loi l'exige, ou jusqu'à deux ans quand ses systèmes automatiques de sécurité signalent un échange[^2].
- **Le lieu.** L'API directe ne propose que deux réglages, « global » et « us » : le traitement ne peut pas être imposé dans l'Union européenne. Le réglage « us » coûte 10 % de plus[^3].

### Voie 2 : Claude par Amazon Bedrock

Sur Amazon Bedrock, c'est AWS, et non Anthropic, qui traite les données[^2]. Quatre points pratiques :

- **Pas de partage avec Anthropic.** AWS indique que les fournisseurs de modèles n'ont accès ni aux journaux ni aux requêtes et réponses des clients, et que ces contenus ne servent à entraîner aucun modèle[^4][^5].
- **Un mode « aucune conservation » en libre-service.** Le compte se règle par région avec un appel d'API (`PUT /v1/data_retention`, mode `none`). Dans ce mode, AWS n'écrit aucune requête ni réponse sur un support durable, et bloque tout appel à un modèle qui exige une conservation. Il n'y a pas d'écran pour ce réglage dans la console[^5].
- **Des régions européennes.** Paris, Francfort, Irlande, Stockholm, Milan, Espagne et Zurich, avec un profil qui garde le traitement dans la zone. Un point d'accès régional coûte 10 % de plus que le point d'accès mondial[^6].
- **Tous les modèles ne sont pas ouverts à tous.** Opus 4.8, Opus 4.7, Sonnet 5 et Haiku 4.5 sont accessibles à tout client ; Opus 5.5, Sonnet 5.5 et Haiku 5.5 dépendent de critères d'accès à vérifier dans la console AWS. Les modèles Fable y imposent aussi 30 jours de conservation, chez AWS[^5][^6].

Avant de vous engager, interrogez le modèle visé (`GET /v1/models/<identifiant>`) : la réponse liste les modes de conservation qu'il accepte. La documentation d'AWS ne montre le mode `none` que pour Opus 4.8[^5].

### Est-ce plus cher ?

Aucun supplément n'est publié pour la non-conservation elle-même, ni chez Anthropic ni chez AWS. Ce qui se paie, c'est le lieu de traitement : 10 % de plus dans les deux cas[^3][^6].

> [!warning] La limite commune aux deux voies
> Anthropic et AWS sont des sociétés américaines. La non-conservation est un engagement que vous ne pouvez pas contrôler, et le droit américain s'applique à ce qui transite. Voir [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|Contrat, qualification, technique]].

---

## 🇪🇺 Les API européennes sans conservation

Plusieurs hébergeurs européens servent des modèles ouverts et annoncent ne rien garder des requêtes, sans démarche particulière.

| Fournisseur | Ce qu'il annonce | Lieu |
| :-- | :-- | :-- |
| **OVHcloud AI Endpoints** | Ne garde que les données nécessaires à la facturation ; pas d'entraînement sur vos données[^7] | Union européenne |
| **IONOS AI Model Hub** | Requêtes et réponses jamais journalisées ni écrites sur un stockage durable, jamais consultées par son personnel ; seules des métadonnées d'appel sont gardées[^8] | Allemagne |
| **Infomaniak AI Tools** | Requêtes ni enregistrées ni utilisées pour l'entraînement[^9] | Suisse |
| **Mistral** | Non-conservation sur demande motivée, accordée à sa discrétion, pour les appels sans état des comptes payants[^10] | France |

« Sans conservation » ne veut pas dire « sans trace » : le fournisseur garde des données de facturation et des métadonnées d'appel[^7][^8], c'est-à-dire, en pratique, qui a appelé, quand et pour quel volume. Le contenu des requêtes n'y figure pas, mais ces traces existent.

Ce sont des déclarations de pages publiques. Avant de signer, lisez les conditions contractuelles et l'accord de sous-traitance, et vérifiez que le modèle proposé tient votre tâche (voir [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]]).

Pour une garantie technique plutôt que déclarative, voir [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|Inférence confidentielle]].

---

## ✂️ Réduire ce qui part

Quelle que soit l'API, trois réglages limitent ce qui sort de chez vous.

- **Trier par sensibilité.** Tous les documents n'ont pas la même valeur. Un agent peut être configuré pour ne jamais ouvrir certains dossiers, ou pour traiter les plus sensibles avec un petit modèle local et le reste avec l'API.
- **Masquer avant d'envoyer.** Un filtre placé entre l'agent et l'API remplace les noms, adresses et numéros par des marqueurs, puis les rétablit dans la réponse. Presidio, un outil libre sous licence MIT, fait ce travail. Son avertissement vaut pour tous les outils du genre : la détection étant automatique, rien ne garantit qu'elle trouve toutes les informations sensibles[^11]. Le masquage réduit l'exposition, il ne remplace pas le choix de l'API.
- **Fermer les autres sorties.** Un agent ne parle pas qu'au modèle. Désactivez la télémétrie, gardez les journaux en local, et n'autorisez en sortie que l'adresse de l'API choisie. Un outil de recherche web, par exemple, envoie vos questions à un tiers de plus. La grille de [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Souveraineté & Confidentialité]] sert à contrôler ces points.

---

## ☁️ Situation 3 : l'agent sur un serveur loué

Sans machine à vous, l'agent, les documents et la mémoire partent chez un hébergeur. Celui-ci peut alors, matériellement, lire le disque et la mémoire du serveur. Vous faites confiance deux fois : à l'hébergeur de l'agent et au fournisseur du modèle.

| Montage | Hébergeur de l'agent | Fournisseur du modèle | Garantie la plus faible de la chaîne |
| :-- | :-- | :-- | :-- |
| **A.** Serveur virtuel ordinaire + API sans conservation | Peut lire | Promet de ne rien garder | Contractuelle |
| **B.** Hébergeur qualifié SecNumCloud, modèle servi dans le même périmètre | Accès encadré et audité, à l'abri des lois non européennes | Le même | Juridique et organisationnelle |
| **C.** Machine virtuelle confidentielle + API en enclave | Ne peut pas lire par logiciel | Ne peut pas lire par logiciel | Technique, avec ses limites |
| **D.** Machine virtuelle confidentielle avec carte graphique | Ne peut pas lire par logiciel | Vous-même, dans l'enclave | Technique, avec ses limites |
| **E.** Machine à vous (situations 1 et 2) | Vous | Selon l'API | Celle de l'API, ou aucune dépendance |

À savoir sur chaque montage :

- **A** est le plus simple et le moins cher. Il convient aux données dont la lecture par un tiers ne serait pas grave.
- **B** écarte l'ordre d'un État étranger et la négligence. Il ne retire pas à l'hébergeur la possibilité de lire. Vérifiez que le service de modèles figure dans le périmètre qualifié.
- **C** étend la garantie technique à toute la chaîne. Les deux enclaves ont les limites décrites dans [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|Inférence confidentielle]].
- **D** revient à louer une machine de calcul protégée et à y installer soi-même le modèle. C'est le montage le plus cher et le plus technique : il demande les compétences de la situation 1, sans le matériel.
- **E** reste la référence : le seul montage où personne d'autre que vous n'a la main sur la machine.

---

## ✅ Comment choisir

Posez la question par donnée, pas par outil : que se passe-t-il si ce document est lu par un tiers sans que vous le sachiez ?

| Réponse | Montage suffisant |
| :-- | :-- |
| « Rien de grave » | Agent chez vous ou sur un serveur loué, API sans conservation |
| « Ce serait gênant, et nous devons écarter un ordre étranger » | Agent chez vous, API européenne sans conservation ; ou montage B |
| « Nous perdrions un marché ou un procès » | Agent chez vous, API en enclave ; ou tout chez vous |
| « La loi ou le client interdit toute sortie » | Tout chez vous (situation 1) |

Une même organisation combine souvent deux montages : le courant par une API, le sensible en local.

---

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|🔒 Souveraineté & Confidentialité]] — les trois niveaux de déploiement et la grille d'audit
- [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|⚖️ Contrat, qualification, technique]] — ce que vaut chaque garantie
- [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|🛡️ Inférence confidentielle]] — fournisseurs, prix, limites
- [[05-agents-et-assistants-on-prem/fondations-communes/possible-architectures|🏗️ Architectures Possibles]] — taxonomie des agents et dimensionnement
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]

[^1]: Anthropic, *I have a paid Claude subscription. Why do I have to pay separately to use the Claude API and Console?* (« the Claude API is billed separately »), mise à jour du 30 octobre 2026, lu le 2026-12-04. <https://support.claude.com/en/articles/9876003-i-have-a-paid-claude-subscription-pro-max-team-or-enterprise-plans-why-do-i-have-to-pay-separately-to-use-the-claude-api-and-console>
[^2]: Anthropic, *API and data retention* (demande à l'équipe commerciale, périmètre couvert et exclu, modèles soumis à 30 jours de conservation, conservation en cas de signalement, rôle du fournisseur cloud sur Amazon Bedrock), lu le 2026-12-04. <https://platform.claude.com/docs/en/manage-claude/api-and-data-retention>
[^3]: Anthropic, *Data residency* (`inference_geo` : `global` ou `us` ; tarif multiplié par 1,1 pour `us`), lu le 2026-12-04. <https://platform.claude.com/docs/en/manage-claude/data-residency>
[^4]: AWS, *Amazon Bedrock — Data protection* (« the model providers don't have access to those accounts ») et *Amazon Bedrock FAQs* (entrées et sorties ni partagées avec les fournisseurs de modèles, ni utilisées pour l'entraînement), lus le 2026-12-04. <https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html> · <https://aws.amazon.com/bedrock/faqs/>
[^5]: AWS, *Amazon Bedrock — Data retention* (modes `none`, `default`, `aws_review` ; réglage par compte et par région ; `allowed_modes` par modèle ; modèles Claude Fable conservés jusqu'à 30 jours), lu le 2026-12-04. <https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html>
[^6]: Anthropic, *Claude in Amazon Bedrock* (modèles et conditions d'accès, régions, profil d'inférence « EU », « Regional endpoints carry a 10 percent pricing premium over global endpoints »), lu le 2026-12-04. <https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock>
[^7]: OVHcloud, *AI Endpoints* (« We keep only the data required for billing purposes » ; service hébergé dans l'Union européenne), page commerciale lue le 2026-12-04. <https://www.ovhcloud.com/en/public-cloud/ai-endpoints/>
[^8]: IONOS, *AI Model Hub — Data handling* (contenu « never logged », ni écrit « to persistent storage » ; inférence dans des centres de données en Allemagne), lu le 2026-12-04. <https://docs.ionos.com/cloud/ai/ai-model-hub/governance-and-compliance/data-handling.md>
[^9]: Infomaniak, *AI Services* (« Your queries are neither recorded nor used to train models » ; centres de données en Suisse), page commerciale lue le 2026-12-04. <https://www.infomaniak.com/en/hosting/ai-services>
[^10]: Mistral AI, *Can I activate Zero Data Retention (ZDR)?* (« available only with pay-as-you-go and only for stateless API calls » ; demande examinée « at our discretion »), lu le 2026-12-04. <https://help.mistral.ai/en/articles/347612-can-i-activate-zero-data-retention-zdr>
[^11]: Presidio, dépôt du projet (licence MIT ; « there is no guarantee that Presidio will find all sensitive information »), lu le 2026-12-04. <https://github.com/data-privacy-stack/presidio>

---
title: "🧭 Agent chez soi, modèle par API : les solutions intermédiaires"
description: "Quand le budget ne permet pas une machine de calcul, l'agent et les données restent chez vous et seul le modèle est loué : API sans conservation, API en enclave, puis le cas du serveur loué."
sidebar:
  order: 6
last_modified: "2026-12-16"
prices_valid_as_of: "2026-12"
freshness: volatile
prerequisites:
  - "07-confidentialite/sovereignty-and-privacy"
  - "07-confidentialite/contract-vs-technical-guarantees"
last_verified: "2026-12-15"
verified_by: "Opus 5.5"
---

> [!tip] En bref
> Faire tourner un bon modèle chez soi demande une machine coûteuse. Il existe un montage intermédiaire : l'agent, les documents et la mémoire restent sur une petite machine à vous, et seul le modèle est loué, appelé par une API. La protection dépend alors de l'API choisie : une promesse de ne rien garder, ou une enclave que vous pouvez vérifier. Si vous ne voulez gérer aucun matériel, l'agent part lui aussi chez un hébergeur, et la question de confiance se pose une seconde fois.

Cette page prolonge les niveaux de protection de [[07-confidentialite/sovereignty-and-privacy|Souveraineté & Confidentialité]]. Elle détaille ce qui existe entre « tout chez soi » et « tout dans le cloud ».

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
| **API en enclave** ([[07-confidentialite/confidential-inference\|inférence confidentielle]]) | Technique, vérifiable | Modèles ouverts, choix étroit | Celles dont la lecture par un tiers serait grave |

Ce que vaut chaque type de garantie est détaillé dans [[07-confidentialite/contract-vs-technical-guarantees|Contrat, qualification, technique]].

---

## 🔑 Claude sans conservation, en pratique

### Un abonnement n'est pas un accès API

Un abonnement Claude améliore l'usage de l'application ; l'API est un produit distinct, facturé à part[^1]. La différence compte pour la confidentialité :

- les offres grand public (Free, Pro, Max, Ultra) sont **exclues** de l'accord de non-conservation, y compris quand elles servent à faire tourner Claude Code[^2] ;
- les offres d'équipe (Team et Enterprise) relèvent des conditions commerciales, mais leurs applications ne sont **pas couvertes** non plus : les conversations y restent jusqu'à ce que vous les supprimiez, puis sont effacées sous 30 jours. Seule exception, Claude Code sur Enterprise, à faire activer par Anthropic[^2][^12] ;
- l'API relève des conditions commerciales : les données conservées ne servent jamais à l'entraînement sans votre autorisation expresse[^2].

Pour un agent qui traite les données d'un client, il faut donc un compte API ouvert au nom de l'organisation concernée, pas l'abonnement de la personne qui l'installe. Pour un client européen, le contrat se conclut avec la filiale irlandaise d'Anthropic, sous droit irlandais, et l'accord de sous-traitance (DPA) en fait partie d'office[^13]. La société mère reste américaine.

### Sans accord particulier : 30 jours

Avec une clé d'API ordinaire, Anthropic s'engage à effacer les requêtes et les réponses dans les 30 jours. Un échange que ses systèmes automatiques signalent comme contraire à ses règles peut être gardé jusqu'à deux ans, et les scores de ce classement jusqu'à sept ans[^12]. Sa documentation technique écrit que le contenu n'est pas conservé par défaut, mais renvoie à cette politique pour la règle générale[^2] : comptez 30 jours, pas zéro.

### Voie 1 : l'accord ZDR d'Anthropic

- **Comment l'obtenir.** Il faut contacter l'équipe commerciale d'Anthropic. L'accord est activé organisation par organisation. Ni seuil de dépense, ni délai, ni prix ne sont publiés[^2].
- **Ce qu'il couvre.** Les appels à l'API Messages, le comptage de tokens, la mise en cache des requêtes, les outils exécutés chez vous (terminal, éditeur de fichiers, mémoire), et Claude Code utilisé avec une clé d'API de l'organisation[^2].
- **Ce qu'il ne couvre pas.** La console et son bac à sable, le traitement par lots, l'API de fichiers, l'exécution de code chez Anthropic, le connecteur MCP, les agents gérés par Anthropic[^2]. Un agent qui veut rester couvert n'active pas ces fonctions, et ne compte pas sur l'API pour les refuser : la requête passe, et ses données sortent de l'accord. La recherche web d'Anthropic, dans ses versions récentes, n'est couverte qu'avec un réglage (`allowed_callers` sur `direct`)[^2].
- **Les modèles exclus.** Claude Fable et Claude Mythos (versions 5, 5.1 et 5.2) imposent une conservation de 30 jours ; l'accord ne s'y applique pas, sauf autorisation expresse. Opus 5.5, Sonnet 5.5 et Haiku 5.5 n'en font pas partie[^2].
- **Les exceptions.** Même avec l'accord, Anthropic peut conserver des données quand la loi l'exige, ou jusqu'à deux ans quand ses systèmes automatiques de sécurité signalent un échange[^2].
- **Le lieu.** L'API directe ne propose que deux réglages, « global » et « us » : le traitement ne peut pas être imposé dans l'Union européenne, et ce qui est conservé l'est aux États-Unis. Le réglage « us » coûte 10 % de plus. La règle est la même pour « Claude Platform on AWS », qu'Anthropic exploite elle-même et qu'il ne faut pas confondre avec Bedrock[^3].

### Voie 2 : Claude par Amazon Bedrock

Sur Amazon Bedrock, c'est AWS, et non Anthropic, qui traite les données[^2]. Cinq points pratiques :

- **Pas de partage avec Anthropic.** AWS indique que les fournisseurs de modèles n'ont accès ni aux journaux ni aux requêtes et réponses des clients, et que ces contenus ne servent à entraîner aucun modèle[^4][^5].
- **Un mode « aucune conservation » en libre-service.** Le compte se règle région par région, par un appel d'API (mode `none`), sans écran dans la console. Bedrock a deux points d'accès, `bedrock-mantle` et `bedrock-runtime`, dont les réglages sont séparés : si vous utilisez les deux, réglez les deux. Dans ce mode, AWS n'écrit aucune requête ni réponse sur un support durable, et bloque tout appel à un modèle qui exige une conservation[^5].
- **Ce qu'AWS garde quand même.** Même en mode `none`, une image que ses filtres prennent pour un contenu pédocriminel peut être conservée et examinée. Les modèles Fable, eux, imposent jusqu'à 30 jours de conservation de tous les échanges, chez AWS, dont le personnel peut relire ceux que le filtre signale[^5][^14].
- **Une zone « EU », pas un pays.** Appelé depuis Paris, Francfort, l'Irlande, Stockholm, Milan ou l'Espagne, le profil « EU » répartit le calcul entre ces six régions : partir de Paris n'assure pas un traitement en France. Zurich et Londres sont aussi proposées, mais un appel qui en part peut y être traité, hors de l'Union européenne[^15]. Un point d'accès régional coûte 10 % de plus que le point d'accès mondial[^6].
- **Tous les modèles ne sont pas ouverts à tous.** Opus 4.8, Opus 4.7, Sonnet 5 et Haiku 4.5 sont accessibles à tout client ; Opus 5.5, Sonnet 5.5 et Haiku 5.5 dépendent de critères d'accès à vérifier dans la console AWS[^6].

Avant de vous engager, interrogez le modèle visé (`GET /v1/models/<identifiant>`) : la réponse liste les modes de conservation qu'il accepte. La documentation d'AWS donne Opus 4.8 en exemple de modèle qui accepte `none`. Elle ne dit rien d'explicite pour Opus 5.5, Sonnet 5.5 et Haiku 5.5, mais ils ne figurent pas dans sa liste des modèles qui exigent une conservation[^5][^14].

### Et OpenAI ?

La règle de départ est voisine : 30 jours de journaux pour surveiller les abus, pas d'entraînement sur les données de l'API sans votre accord, et une non-conservation à demander à l'équipe commerciale[^16].

Une différence compte pour une organisation européenne : OpenAI propose des projets « Europe » (Espace économique européen et Suisse) où les requêtes sont stockées et calculées dans la zone, ce que l'API d'Anthropic ne permet pas. L'accès se demande à l'équipe commerciale et coûte 10 % de plus pour les modèles sortis depuis le 5 mars 2026. Deux limites : le traitement des fichiers et des bases vectorielles confiés à OpenAI n'est pas garanti dans la zone, et les données de compte, d'usage et de facturation n'entrent pas dans le dispositif[^17].

### Est-ce plus cher ?

Aucun supplément n'est publié pour la non-conservation elle-même, ni chez Anthropic, ni chez AWS, ni chez OpenAI. Ce qui se paie, c'est le lieu de traitement : 10 % de plus dans les trois cas[^3][^6][^17].

> [!warning] La limite commune à ces voies
> Anthropic, AWS et OpenAI sont des sociétés américaines. La non-conservation est un engagement que vous ne pouvez pas contrôler, et le droit américain s'applique à ce qui transite. Voir [[07-confidentialite/contract-vs-technical-guarantees|Contrat, qualification, technique]].

---

## 🇪🇺 Les API européennes sans conservation

Plusieurs hébergeurs européens servent des modèles ouverts et annoncent ne rien garder des requêtes, sans démarche particulière. Mistral, lui, les garde 30 jours par défaut.

| Fournisseur | Ce qu'il annonce | Lieu |
| :-- | :-- | :-- |
| **OVHcloud AI Endpoints** | Ne garde que les données nécessaires à la facturation ; pas d'entraînement sur vos données ; service annoncé certifié HDS (données de santé)[^7] | Union européenne |
| **Scaleway Generative APIs** | Requêtes ni conservées ni lues par défaut ; pas d'entraînement. Exception écrite : le contenu d'une requête qui provoque une erreur ou paraît malveillante peut être gardé et lu, jusqu'à deux semaines, sauf sur un déploiement dédié[^18] | France (Paris) |
| **IONOS AI Model Hub** | Requêtes et réponses jamais journalisées ni écrites sur un stockage durable, jamais consultées par son personnel ; seules des métadonnées d'appel sont gardées[^8] | Allemagne |
| **Infomaniak AI Tools** | Requêtes ni enregistrées ni utilisées pour l'entraînement[^9] | Suisse |
| **Mistral** | 30 jours de conservation par défaut, pour surveiller les abus[^19]. Non-conservation sur demande motivée, accordée à sa discrétion, pour les appels sans état des comptes payants[^10] | Union européenne par défaut ; transferts temporaires possibles hors de l'Union selon la fonction[^20] |

**Chez Mistral, ne pas conserver et ne pas entraîner sont deux réglages séparés.** En mode gratuit, vos requêtes et vos réponses peuvent servir à entraîner ses modèles. Avec un compte payant, c'est encore à vous de le refuser, dans la console d'administration, et le refus donné pour l'assistant Vibe ne vaut pas pour l'API[^21].

« Sans conservation » ne veut pas dire « sans trace » : le fournisseur garde des données de facturation et des métadonnées d'appel[^7][^8], c'est-à-dire, en pratique, qui a appelé, quand et pour quel volume. Le contenu des requêtes n'y figure pas, mais ces traces existent.

Ce sont des déclarations de pages publiques. Avant de signer, lisez les conditions contractuelles et l'accord de sous-traitance, et vérifiez que le modèle proposé tient votre tâche (voir [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]]).

Pour une garantie technique plutôt que déclarative, voir [[07-confidentialite/confidential-inference|Inférence confidentielle]].

### Les autres API de modèles ouverts, et les routeurs

- **Des fournisseurs américains servent les mêmes modèles.** Fireworks, Together, Groq et DeepInfra annoncent eux aussi ne pas garder les requêtes par défaut, à quelques fonctions, incidents et anciens comptes près[^22]. Mais le droit américain s'applique de nouveau.
- **Le réglage d'origine se vérifie à chaque fois.** Nebius garde les requêtes et les réponses, pour accélérer ses calculs, tant que vous n'activez pas la non-conservation[^23].
- **Ce qui est gardé peut fuir.** Le 21 novembre 2026, Together a annoncé qu'un inconnu avait téléchargé des échantillons de requêtes de juin et juillet 2026, mis de côté pour tester ses logiciels[^24].
- **Un routeur ajoute un intermédiaire.** OpenRouter ou Vercel AI Gateway donnent accès à de nombreux modèles avec une seule clé : une société de plus voit passer vos requêtes en clair. Ne passer que par des fournisseurs sans conservation y est une option à activer, et Vercel précise qu'elle repose sur la déclaration de chaque fournisseur. Chez OpenRouter, un compte ordinaire qui l'active accepte encore les fournisseurs qui gardent les requêtes pour surveiller les abus, tant qu'il ne choisit pas « ZDR only »[^25].

---

## ✂️ Réduire ce qui part

Quelle que soit l'API, trois réglages limitent ce qui sort de chez vous.

- **Trier par sensibilité.** Tous les documents n'ont pas la même valeur. Un agent peut être configuré pour ne jamais ouvrir certains dossiers, ou pour traiter les plus sensibles avec un petit modèle local et le reste avec l'API.
- **Masquer avant d'envoyer.** Un filtre placé entre l'agent et l'API remplace les noms, adresses et numéros par des marqueurs, puis les rétablit dans la réponse. Presidio, un outil libre sous licence MIT, fait ce travail. Son avertissement vaut pour tous les outils du genre : la détection étant automatique, rien ne garantit qu'elle trouve toutes les informations sensibles[^11]. Le masquage réduit l'exposition, il ne remplace pas le choix de l'API.
- **Fermer les autres sorties.** Un agent ne parle pas qu'au modèle. Désactivez la télémétrie, gardez les journaux en local, et n'autorisez en sortie que l'adresse de l'API choisie. Un outil de recherche web, par exemple, envoie vos questions à un tiers de plus. La grille de [[07-confidentialite/sovereignty-and-privacy|Souveraineté & Confidentialité]] sert à contrôler ces points.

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
- **C** étend la garantie technique à toute la chaîne. Les deux enclaves ont les limites décrites dans [[07-confidentialite/confidential-inference|Inférence confidentielle]].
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

- [[07-confidentialite/sovereignty-and-privacy|🔒 Souveraineté & Confidentialité]] — la grille d'audit et le choix du niveau de protection
- [[07-confidentialite/contract-vs-technical-guarantees|⚖️ Contrat, qualification, technique]] — ce que vaut chaque garantie
- [[07-confidentialite/confidential-inference|🛡️ Inférence confidentielle]] — fournisseurs, prix, limites
- [[05-agents-et-assistants-on-prem/fondations-communes/possible-architectures|🏗️ Architectures Possibles]] — taxonomie des agents et dimensionnement
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]

[^1]: Anthropic, *Why is Claude API usage billed separately from my paid Claude plan?*, 30 octobre 2026, lu le 2026-12-15. <https://support.claude.com/en/articles/9876003-why-is-claude-api-usage-billed-separately-from-my-paid-claude-plan>
[^2]: Anthropic, *API and data retention*, lu le 2026-12-15. <https://platform.claude.com/docs/en/manage-claude/api-and-data-retention>
[^3]: Anthropic, *Data residency*, lu le 2026-12-15. <https://platform.claude.com/docs/en/manage-claude/data-residency>
[^4]: AWS, *Amazon Bedrock — Data protection* et *Amazon Bedrock FAQs*, lus le 2026-12-15. <https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html> · <https://aws.amazon.com/bedrock/faqs/>
[^5]: AWS, *Amazon Bedrock — Data retention*, lu le 2026-12-15. <https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html>
[^6]: Anthropic, *Claude in Amazon Bedrock*, lu le 2026-12-15. <https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock>
[^7]: OVHcloud, *AI Endpoints*, page commerciale lue le 2026-12-15. <https://www.ovhcloud.com/en/public-cloud/ai-endpoints/>
[^8]: IONOS, *AI Model Hub — Data handling*, lu le 2026-12-15. <https://docs.ionos.com/cloud/ai/ai-model-hub/governance-and-compliance/data-handling.md>
[^9]: Infomaniak, *AI Services*, page commerciale lue le 2026-12-15. <https://www.infomaniak.com/en/hosting/ai-services>
[^10]: Mistral AI, *Can I activate Zero Data Retention (ZDR)?*, lu le 2026-12-15. <https://help.mistral.ai/en/articles/347612-can-i-activate-zero-data-retention-zdr>
[^11]: Presidio, dépôt du projet, lu le 2026-12-15. <https://github.com/data-privacy-stack/presidio>
[^12]: Anthropic, *How long do you store my organization's data?*, 1er juillet 2026, lu le 2026-12-15. <https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data>
[^13]: Anthropic, *Commercial Terms of Service*, en vigueur le 17 juin 2025 (préambule, articles C et M.7), lu le 2026-12-15. <https://www.anthropic.com/legal/commercial-terms>
[^14]: AWS, *Amazon Bedrock abuse detection*, lu le 2026-12-15. <https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html>
[^15]: AWS, fiche *Claude Opus 5.5* (« Geo inference details ») ; mêmes destinations sur les fiches de Sonnet 5.5 et Haiku 5.5 ; lues le 2026-12-15. <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-5.html>
[^16]: OpenAI, *Data controls in the OpenAI platform*, lu le 2026-12-15. <https://developers.openai.com/api/docs/guides/your-data>
[^17]: OpenAI, *Data residency*, lu le 2026-12-15. <https://developers.openai.com/api/docs/guides/data-residency>
[^18]: Scaleway, *Understand the Generative APIs Privacy Policy*, révisée le 3 octobre 2025, lue le 2026-12-15. <https://www.scaleway.com/en/docs/generative-apis/security/data-privacy/>
[^19]: Mistral AI, *Privacy Policy*, section 5 (« thirty (30) rolling days to monitor abuse »), lue le 2026-12-15. <https://legal.mistral.ai/terms/privacy-policy>
[^20]: Mistral AI, *Where do you store my data or my Organization's data?*, lu le 2026-12-15. <https://help.mistral.ai/en/articles/347629-where-do-you-store-my-data-or-my-organization-s-data>
[^21]: Mistral AI, *Do you use my user data to train your Artificial Intelligence models?* et *Can I opt out of my input or output data being used for training?*, lus le 2026-12-15. <https://help.mistral.ai/en/articles/347617-do-you-use-my-user-data-to-train-your-artificial-intelligence-models> · <https://help.mistral.ai/en/articles/455207-can-i-opt-out-of-my-input-or-output-data-being-used-for-training>
[^22]: Fireworks, *Zero Data Retention* ; Together AI, *Zero data retention* ; Groq, *Your Data in GroqCloud* ; DeepInfra, *Data Privacy* ; lus le 2026-12-15. <https://docs.fireworks.ai/guides/security_compliance/data_handling> · <https://docs.together.ai/docs/administration/zero-data-retention> · <https://console.groq.com/docs/your-data> · <https://docs.deepinfra.com/account/data-privacy>
[^23]: Nebius, *Token Factory — Legal quick guide*, sections 3.3 et 4.1, lu le 2026-12-15. <https://docs.tokenfactory.nebius.com/legal/legal-quick-guide>
[^24]: Together AI, *Security event: Prompt leakage for requests in June and July of 2026*, 21 novembre 2026. <https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026>
[^25]: OpenRouter, *Zero Data Retention*, lu le 2026-12-15 ; Vercel, *AI Gateway Zero Data Retention (ZDR)*, 21 novembre 2026. <https://openrouter.ai/docs/guides/features/zdr> · <https://vercel.com/docs/ai-gateway/security-and-compliance/zdr>

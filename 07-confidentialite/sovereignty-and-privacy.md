---
title: "🔒 Souveraineté & Confidentialité"
description: >
  Grille d'évaluation en 6 critères pour auditer tout outil d'IA locale, protocole de vérification
  concrète, contexte réglementaire RGPD/AI Act et checklist pratique.
sidebar:
  order: 3
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

Avant de choisir un assistant personnel ou un agent custodien, une question mérite une réponse honnête :

> [!warning] Question d'audit
> Ce logiciel fait-il vraiment tourner le modèle sur ma machine, ou envoie-t-il mes données quelque part sans que je m'en aperçoive ?

La réponse n'est pas toujours dans la page marketing. Elle est dans le code, le README et le trafic réseau.

---

## 🧪 La grille d'évaluation : 6 critères

Cinq questions, puis un verdict. Les fiches d'outil de ce chapitre y répondent dans leur section « Souveraineté et confidentialité ».

| Critère | La question | ✅ | ⚠️ | ❌ |
| :-- | :-- | :-- | :-- | :-- |
| 1. Localisation des données | Où finissent vos fichiers, conversations et documents indexés ? | Tout reste sur votre machine | Local par défaut, synchronisation cloud possible si on l'active | Envoyées au prestataire, même sans configuration |
| 2. Routage du modèle | L'inférence se fait-elle sur votre GPU/CPU, ou via une API cloud ? | Le modèle tourne sur votre machine (Ollama, llama.cpp, vLLM) | Sait utiliser Ollama, mais propose OpenAI par défaut à l'installation | API OpenAI, Anthropic ou autre, sans alternative locale évidente |
| 3. Mémoire persistante | L'outil garde-t-il un contexte entre les sessions, et où ? | SQLite local, fichiers Markdown, base vectorielle locale (Chroma, Qdrant self-hosted) | Base distante possible mais non obligatoire | Historique et embeddings dans un service cloud du prestataire |
| 4. Télémétrie | Le logiciel envoie-t-il des métriques, logs ou traces de prompts à ses développeurs ? | Absente, ou désactivée par défaut | Active par défaut, désactivable en configuration | Sans option de désactivation documentée |
| 5. Mode offline | L'outil fonctionne-t-il sans connexion Internet après installation ? | Aucun appel réseau une fois les modèles téléchargés | L'essentiel fonctionne ; mises à jour et web search demandent Internet | Connexion requise même pour les conversations de base |

**Critère 6, le verdict**, synthèse des cinq précédents :

| Verdict | Signification |
| :-- | :-- |
| ✅ Souverain par défaut | Les 5 critères sont au niveau ✅ sans configuration particulière. |
| ✅ Souverain une fois réglé (ou isolé) | Tout reste chez vous après quelques réglages, que la fiche nomme et qui se font avant le premier usage. |
| ⚠️ Configurable | Peut être rendu souverain en modifiant la configuration, mais ce n'est pas le comportement par défaut. Un utilisateur non technique utilisera l'outil en mode cloud sans le savoir. |
| ❌ Incompatible on-prem strict | Ne peut pas être rendu souverain. Incompatible avec les contraintes RGPD, HDS ou secret professionnel. |

Comment vérifier chaque critère : la checklist plus bas.

---

## Le piège "UI locale, cerveau cloud"

> [!warning] UI locale, cerveau cloud
> C'est le pattern le plus dangereux — et le plus fréquent.
>
> L'interface est installée sur votre machine. Le README dit "privacy-first". Et pourtant, chaque conversation est envoyée à `api.openai.com` (ou `api.anthropic.com`, ou les serveurs du prestataire) car le modèle qui répond n'est pas local.

**Exemples typiques :**
- Une application Electron qui "supporte" Ollama, mais dont le fichier de configuration par défaut pointe vers `gpt-4o`.
- Un assistant qui stocke vos fichiers localement mais envoie vos prompts à un modèle distant pour les encoder en embeddings.
- Un agent qui s'exécute sur votre machine mais qui utilise le service de web search du prestataire pour chaque requête.

---

## ⚖️ Contexte réglementaire

### RGPD (Règlement Général sur la Protection des Données)

Le RGPD n'autorise un traitement de données personnelles que s'il repose sur l'une des six bases de l'article 6. Le consentement en est une, au même titre que le contrat, l'obligation légale ou l'intérêt légitime. Les données de santé relèvent en plus de l'article 9, plus strict. Le prestataire qui traite des données pour vous doit être lié par un contrat (article 28), et les données doivent être protégées (article 32)[^32].

Envoyer des conversations qui contiennent des données personnelles vers un service situé hors de l'Union européenne demande aussi une décision d'adéquation ou des garanties appropriées (articles 45 et 46)[^32]. Sans elles, l'envoi peut constituer une violation, même si le prestataire est de bonne foi.

L'IA on-premise est l'une des rares architectures qui permet de traiter des données personnelles dans un LLM **sans les exporter hors du périmètre de contrôle de l'organisation**.

La CNIL et le Conseil de l'IA et du Numérique (CIANUM) ont publié le 20 juillet 2026 une note exploratoire sur l'IA agentique : changement d'échelle des flux de données personnelles entre services connectés, profils hyper-personnalisés construits par la mémoire persistante, responsabilité diluée entre acteurs, surface d'attaque étendue à chaque service connecté. Le RGPD et l'AI Act s'appliquent, mais leur mise en œuvre doit s'adapter — un argument de plus pour un agent dont la mémoire reste sur votre infrastructure[^11].

### AI Act (Règlement (UE) 2024/1689, applicable par étapes depuis le 2 février 2025)

L'AI Act distingue les systèmes à risque limité (assistants généraux) des systèmes à haut risque (employés dans la santé, la justice, l'éducation, les RH...). Pour ces derniers, la traçabilité, l'auditabilité et le contrôle humain deviendront obligatoires à partir du **2 décembre 2027** (annexe III) et du **2 août 2028** (annexe I), échéances fixées par le règlement (UE) 2026/1744 dit « Digital Omnibus on AI », qui a remplacé l'échéance initiale d'août 2026[^6]. Ce sont des exigences difficiles à satisfaire avec un modèle cloud "boîte noire" — autant les anticiper dans l'architecture.

### Maîtrise de l'IA (article 4) : l'obligation du premier jour

C'est l'obligation qui s'applique dès qu'une organisation met un outil d'IA entre les mains de son personnel, même un simple assistant interne sur Ollama : le règlement la pose pour les **déployeurs** comme pour les fournisseurs, sans seuil de taille. Elle s'applique depuis le 2 février 2025[^3].

Le règlement 2026/1744 l'a assouplie (en vigueur depuis le 27 juillet 2026)[^6] : le nouvel article 4 demande de prendre « des mesures pour favoriser le développement de la maîtrise de l'IA » du personnel et des autres personnes qui utilisent les systèmes pour le compte de l'organisation, et précise que « cette obligation ne contraint pas les fournisseurs ou les déployeurs à garantir un niveau spécifique de maîtrise de l'IA par un individu »[^29]. L'obligation reste à la charge de l'organisation. La Commission et les États doivent désormais aider les entreprises, « en particulier les PME », notamment par des exemples pratiques publiés par la Commission.

Ce que dit la foire aux questions de la Commission (mise à jour le 26 novembre 2026)[^30] :

- pas de certificat : « Organisations can keep an internal record of trainings and/or other guiding initiatives » ;
- pas d'obligation de mesurer les connaissances du personnel, pas de formation imposée, pas de responsable IA ni de comité obligatoire ;
- se contenter de faire lire la notice d'utilisation de l'outil « might be ineffective » ;
- la surveillance revient aux autorités nationales de surveillance du marché, depuis le 2 août 2026 ; les sanctions relèvent du droit national, selon une approche proportionnée, plus probables en cas d'incident dû à un manque de formation.

En pratique, pour un assistant interne : une courte session de prise en main (ce que l'outil fait bien, ses erreurs typiques, ce qu'on n'y colle pas, qui contacter), adaptée aux usages réels, et une trace écrite de qui l'a suivie. Les déployeurs de systèmes à haut risque gardent en plus l'obligation de former les personnes chargées du contrôle humain (article 26).

### EU AI Act — Obligations de transparence (Article 50)

Depuis le 2 août 2026, l'article 50 du Règlement (UE) 2024/1689 (EU AI Act) impose des obligations de transparence aux fournisseurs et déployeurs de systèmes d'IA qui interagissent avec des humains[^3][^4] :

1. **Marquage et étiquetage du contenu généré** : le *fournisseur* d'un système générateur de texte, image, audio ou vidéo doit marquer ses sorties de façon lisible par machine (art. 50(2)) ; le *déployeur* doit étiqueter les deepfakes et les textes générés publiés pour informer le public sur des sujets d'intérêt général sans revue humaine (art. 50(4)). Les lignes directrices de la Commission du 20 juillet 2026 excluent du marquage le code source et les chaînes courtes, et renvoient au code de bonne pratique du 10 juin 2026 comme moyen reconnu de conformité[^4][^7].

2. **Information sur l'interaction IA** : les systèmes qui interagissent avec les utilisateurs par texte ou voix (chatbots, assistants) doivent informer l'utilisateur qu'il interagit avec une IA, sauf si le contexte rend cette information évidente.

**Implication pratique pour les déploiements [[00-lexique/on-premise|on-premise]]** : toute interface conversationnelle doit annoncer qu'il s'agit d'une IA dès la première interaction ; pour les suggestions générées par LLM (résumés, classifications, traductions, champs pré-remplis), l'indicateur « suggéré par l'IA » n'est pas toujours une obligation légale, mais c'est la bonne pratique qui prépare l'audit et qui évite la publication par inadvertance d'un texte non revu. Les actions d'écriture automatisées doivent rester soumises à une validation [[00-lexique/human-in-the-loop|human-in-the-loop]] tant que la confiance n'atteint pas le seuil défini.

**Sanction en cas de non-conformité** : amendes pouvant atteindre 15 millions d'euros ou, pour une entreprise, 3 % du chiffre d'affaires annuel mondial, le montant le plus élevé étant retenu (article 99, § 4)[^17].

### Secteurs spécifiques

| Secteur | Contrainte | Implication |
| :-- | :-- | :-- |
| Santé | HDS (Hébergement Données de Santé), en France | L'hébergeur doit être certifié HDS, même si les données sont chiffrées. Les clouds non certifiés sont exclus. Détail sous ce tableau. |
| Juridique | Secret professionnel | L'avocat reste responsable des données, même traitées par un prestataire[^28]. Faire transiter des échanges avocat-client chez un tiers demande des garanties à vérifier avec son ordre. |
| Défense / Admin | Secret défense, IGI 1300 | Réseaux isolés obligatoires pour certains niveaux. |
| Finance | DORA, le règlement (UE) 2022/2554, applicable depuis le 17 janvier 2025 aux banques, aux assureurs, aux entreprises d'investissement et aux établissements de paiement[^33] ; DSP2 pour les paiements | Le contrat avec un prestataire informatique doit indiquer où le service est fourni et où les données sont traitées et stockées, et obliger le prestataire à prévenir avant d'en changer (article 30)[^33]. Une API d'IA en ligne est concernée. |
| Énergie, santé, transport, eau, administrations… | NIS2. La loi « Résilience », qui la transpose en France, a été adoptée définitivement par le Parlement le 15 décembre 2026[^19], après la saisine de la CJUE par la Commission le 8 juillet 2026[^8]. Il reste la promulgation et les décrets. | Des règles de cybersécurité pour les moyennes et grandes entreprises et les administrations de 18 secteurs[^34]. Les décrets diront qui est concerné et à quelle date : préparez-vous sans les attendre. |

#### Données de santé : HDS en France, d'autres règles ailleurs

Cinq points reviennent dès qu'un outil d'IA touche à des données de patients.

- **HDS est une obligation du droit français.** L'article L. 1111-8 du code de la santé publique impose un certificat à toute entité qui héberge des données de santé personnelles recueillies lors d'activités de prévention, de diagnostic, de soins ou de suivi social et médico-social, pour le compte du patient ou de ceux qui le prennent en charge[^22].
- **Chiffrer ne dispense pas.** L'Agence du numérique en santé (ANS) répond que « le chiffrement n'a pas d'impact sur l'obligation de certification »[^23]. Un hébergeur qui ne reçoit que des données chiffrées doit quand même être certifié.
- **« Traiter sans conserver » n'est pas une dispense écrite.** Le décret ne prévoit qu'une exclusion : se voir confier des données « pour une courte période » pour « un traitement de saisie, de mise en forme, de matérialisation ou de dématérialisation ». L'ANS précise qu'elle couvre uniquement ces activités[^24]. Ni le décret ni la FAQ de l'ANS ne disent si l'appel à un modèle d'IA qui ne garde rien (clause [[00-lexique/zero-data-retention|ZDR]], pour *Zero Data Retention*) entre dans cette exclusion. Tant qu'un juriste ou l'ANS n'a pas répondu pour votre cas, le choix prudent est un service certifié HDS ou une machine à vous.
- **La HAS et la CNIL le rappellent pour l'IA dans les soins.** Leur guide commun, publié le 27 novembre 2026 pour les professionnels et les organisations de santé, redit que le tiers qui héberge les données de santé traitées par un système d'IA, « par exemple, informatique en nuage », doit être certifié HDS. Il demande aussi une « vigilance particulière » quand un sous-traitant, même indirect, est soumis à un droit extra-européen : demandez au fournisseur la liste de ses sous-traitants et leur lieu d'établissement[^31].
- **Les autres pays ont leurs propres règles.** En Allemagne, le § 393 du code social (SGB V) impose aux prestataires de soins, aux caisses d'assurance maladie et dépendance et à leurs sous-traitants trois conditions pour traiter des données de santé dans le cloud : un traitement en Allemagne, dans l'Union européenne ou dans un pays reconnu adéquat par la Commission européenne ; un établissement en Allemagne ; une attestation C5 de type 2, ou d'un niveau comparable[^25] ; C5 est le catalogue de critères de sécurité du cloud de l'office fédéral allemand de la sécurité informatique (BSI)[^26]. S'y ajoute le secret professionnel : le § 203 du code pénal allemand impose au médecin, à l'avocat ou au conseiller fiscal qui confie un secret à un prestataire de veiller à ce que celui-ci y soit tenu[^27].

---

## ✅ Checklist pratique : auditer un nouvel outil en 15 minutes

Avant d'intégrer un outil dans votre stack on-premise :

- [ ] **README :** le mot "local" est-il accompagné d'un modèle local (Ollama, llama.cpp) ou d'une clé API ?
- [ ] **`.env.example` :** quelles variables sont pré-remplies ? `OPENAI_API_KEY=""` seul ne prouve rien, car beaucoup de moteurs locaux se branchent par la même variable. Cherchez si l'adresse du serveur se règle aussi (`OPENAI_BASE_URL` ou équivalent) : sans ce réglage, l'outil ne parle qu'au cloud.
- [ ] **`package.json` / `requirements.txt` :** présence de `posthog`, `segment`, `mixpanel`, `sentry`, `amplitude`, `openai`, `anthropic` ?
- [ ] **Trafic réseau (5 min) :** tcpdump ou proxy pendant une conversation normale — des appels sortants ?
- [ ] **Dernière release :** le projet est-il maintenu ? Une version vieille de 18+ mois est un risque de sécurité.
- [ ] **Issues GitHub :** chercher "privacy", "telemetry", "cloud" dans les issues fermées — les problèmes déjà signalés et résolus (ou ignorés) sont révélateurs.
- [ ] **Mode offline :** coupez Internet et testez. Tout s'arrête = dépendance cloud non documentée.

---

## 🏗️ Les trois niveaux de déploiement souverain (Privacy Tiers)

Le vault défend l'IA on-premise, mais toutes les organisations n'ont pas le même niveau de contrainte. Avant d'investir dans une infrastructure dédiée, il est utile de positionner votre cas d'usage sur une échelle de trois niveaux.

```mermaid
flowchart TD
    A[Vos données peuvent-elles\ntransiter vers un prestataire\nsous contrat ZDR ?] -- Oui --> B[Tier 1 — Cloud ZDR]
    A -- Non --> C[La donnée peut-elle quitter\nvos locaux mais rester\nsur infrastructure dédiée FR ?]
    C -- Oui --> D[Tier 2 — Souverain éditeur]
    C -- Non --> E[Tier 3 — On-Premise\n/ Air-Gapped]
```

### Tier 1 — Cloud LLM avec Zero Data Retention

**Pour qui :** organisations sans contrainte légale stricte de localisation ; PME, startups, équipes produit.

L'API d'un fournisseur cloud (Mistral, OpenAI, Anthropic) est utilisée sous clause **[[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]** : les requêtes et réponses ne sont ni conservées après la réponse ni utilisées pour l'entraînement. Au T4 2026, la clause se négocie modèle par modèle et endpoint par endpoint, et n'est plus acquise pour les modèles de frontière : détail par fournisseur dans la fiche [[00-lexique/zero-data-retention|ZDR]].

**Ce que ZDR garantit :** pas de persistance de vos données chez le prestataire, pour les modèles et endpoints explicitement couverts par votre contrat — vérifiez la liste à chaque nouveau modèle.  
**Ce que ZDR ne garantit pas :** vos données transitent quand même sur les serveurs du prestataire, qui les lit en clair le temps de répondre. Pour les organisations soumises à des contraintes strictes (secret professionnel, IGI 1300), ce transit peut suffire à exclure le Tier 1. Pour les données de santé, ni le décret ni l'ANS ne disent qu'un traitement sans conservation échappe à HDS : voir « Données de santé » plus haut.

**À exiger :** un contrat Enterprise avec DPA RGPD explicite.

**Et les API des éditeurs chinois ?** Elles exposent les mêmes interfaces OpenAI-compatibles, parfois à des tarifs très bas (relevé dans [[04-blueprints/tco-comparison|💰 Combien ça coûte]]). Mais « chinois » ne veut pas dire « bon marché » en général : Kimi K3 est à 3 $ / 15 $ par million de tokens (entrée / sortie) et GLM-5.3 à 1,40 $ / 4,40 $, soit le niveau des modèles propriétaires occidentaux[^13][^14]. Ces services sont opérés depuis la Chine (DeepSeek indique stocker les données personnelles en République populaire de Chine), pays sans décision d'adéquation de la Commission européenne : les données sortent de l'UE comme des États-Unis, et tout envoi de données personnelles relève des articles 44 à 49 du RGPD (garanties appropriées, analyse d'impact de transfert), avec en pratique les mêmes exclusions sectorielles que le reste du Tier 1[^15]. L'alternative existe : ces modèles sont publiés à poids ouverts (DeepSeek V4.1 Flash sous licence MIT ; Kimi K3 et GLM-5.3 sous licences propres, à vérifier avant usage commercial), donc exécutables chez soi en Tier 3 quand le matériel suit — ce sont des MoE de plusieurs centaines de milliards de paramètres, voir les [[04-blueprints/scenario-c-desktop-cluster|Blueprints C]] et [[04-blueprints/scenario-d-datacenter|D]][^16].

---

### Tier 2 — SaaS Souverain (hébergement éditeur sur infrastructure certifiée)

**Pour qui :** acteurs B2B adressant le secteur public, la santé, les collectivités, les grands comptes français.

Le prestataire IA n'est plus un cloud américain mais l'**éditeur lui-même**, hébergeant les GPU sur une infrastructure qualifiée **SecNumCloud** et/ou certifiée **HDS** en France. La qualification porte sur un service, pas sur un fournisseur : les services qualifiés qui portent de l'IA sont dans [[07-confidentialite/confidential-ai-offers|Offres d'IA à confidentialité renforcée]], ce que la qualification garantit dans [[07-confidentialite/contract-vs-technical-guarantees|Contrat, qualification, technique]].

| Aspect | Tier 1 | Tier 2 |
| :-- | :-- | :-- |
| Données transitent chez un tiers | Oui (prestataire LLM) | Oui (éditeur, sous-traitant RGPD) |
| Infrastructure en France | ❌ Variable | ✅ Oui (SecNumCloud / HDS) |
| Modèles open-weights | ⚠️ Possibles (Mistral, Llama, DeepSeek… via API) mais servis par un tiers | ✅ Mistral, Llama, etc., sur GPU dédié |
| Applicable aux marchés publics | ❌ Souvent non | ✅ Oui si qualification adéquate |
| Coût infrastructure | 0 € (usage/token) | Partagé (abonnement) |

Depuis l'arrêté du 12 août 2026 (JORF du 14 août), pris pour le décret n° 2026-272 du 14 avril 2026 en application de l'article 31 de la loi SREN, la version 3.2 du référentiel SecNumCloud est le référentiel officiel : les administrations de l'État, leurs opérateurs et les GIP doivent héberger leurs données « d'une sensibilité particulière » sur un cloud qualifié par l'ANSSI (ou certifié au niveau européen ou national équivalent). Pour un éditeur visant le secteur public, le Tier 2 n'est plus un avantage commercial mais une condition d'accès[^9]. Hors de ce périmètre réglementaire, l'ANSSI recommande déjà de privilégier un hébergement SecNumCloud pour un système d'IA générative déployé dans un cloud public dès que ses données sont sensibles, que son impact métier est critique ou que ses utilisateurs ne sont pas de confiance (R14 de son guide ANSSI-PA-102 du 29 avril 2024, toujours en vigueur au T4 2026)[^20].

Quels modèles servir : [[03-stack-logicielle/choose-your-model|🗺️ Choisir son modèle]] présente les modèles européens à poids ouverts et leurs limites de langue ; mesurez-les sur votre corpus avant de vous engager (voir [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]]). Un éditeur qui propose Mistral Large 4 en Tier 2 doit d'abord lire sa licence. Donner à des tiers un accès au modèle par API ou par endpoint, en les laissant maîtriser les entrées ou les paramètres, est un « Model as a Service » qui exige une licence commerciale séparée de Mistral. L'usage interne n'en exige pas, ni un produit où le modèle n'est intégré qu'à des fonctions précises[^21].

---

### Tier 3 — On-Premise / Air-Gapped (déploiement chez le client)

**Pour qui :** secteur Défense, R&D sensible, réseaux coupés d'Internet, données ultra-confidentielles.

Le modèle et toute la stack d'inférence tournent **chez le client final**, sur son propre matériel, sans aucun appel réseau sortant. C'est le cœur de ce vault : les [[04-blueprints/scenario-a-dev-lab|Blueprints A à D]] décrivent les architectures matérielles correspondantes.

**Contrainte principale :** le client doit fournir ou financer le matériel GPU. L'éditeur livre la stack sous forme de conteneurs (Docker/Kubernetes) avec configuration prête à l'emploi.

---

> [!tip] Quel tier choisir ?
> Commencez par identifier votre contrainte la plus forte : légale (HDS, IGI 1300), commerciale (appels d'offres publics), ou technique (réseau isolé). Cette contrainte dicte le tier minimum. Le coût et la complexité opérationnelle font le reste.

Entre ces trois niveaux, il existe des montages intermédiaires, et les garanties de chaque niveau ne sont pas de même nature :

- [[07-confidentialite/contract-vs-technical-guarantees|Contrat, qualification, technique]] détaille ce qu'un contrat ZDR ou une qualification SecNumCloud empêchent vraiment, et ce qu'ils ne font que dissuader ;
- [[07-confidentialite/confidential-inference|Inférence confidentielle]] présente les API qui font tourner le modèle dans une enclave matérielle vérifiable par le client ;
- [[07-confidentialite/local-agent-remote-model|Agent chez soi, modèle par API]] décrit le montage où l'agent et les données restent chez vous quand le budget ne permet pas une machine de calcul.

---

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/fondations-communes/possible-architectures|🏗️ Architectures Possibles]] — taxonomie et comparatif des patterns
- [[07-confidentialite/what-happens-to-your-conversations|👁️ Ce que deviennent vos conversations avec une IA en ligne]] — conservation, profilage, publicité : le cas des assistants grand public
- [[05-agents-et-assistants-on-prem/assistants-personnels/index|🧑‍💼 Assistants Personnels]] — fiches solution avec verdict souveraineté
- [[05-agents-et-assistants-on-prem/agents-custodiens/index|🤖 Agents Custodiens]] — fiches solution avec verdict souveraineté
- [[00-lexique/on-premise|On-Premise (IA)]] — définition et motivations
- [[00-lexique/rag|RAG]] — architecture mémoire courante dans les assistants locaux

[^3]: Règlement (UE) 2024/1689 — Artificial Intelligence Act. <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
[^4]: EU AI Act Service Desk, *Article 50 — Transparency obligations*. <https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50>
[^6]: Règlement (UE) 2026/1744 « Digital Omnibus on AI », lu le 2026-10-09. <https://eur-lex.europa.eu/eli/reg/2026/1744/oj>
[^7]: Commission européenne, *Guidelines on transparency obligations for providers and deployers of certain AI systems* (annonce du 2026-07-20) et *Code of practice on AI-generated content* (2026-06-10). <https://digital-strategy.ec.europa.eu/en/news/commission-publishes-guidelines-transparency-obligations-providers-and-deployers-certain-ai-systems> · <https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content>
[^8]: Commission européenne, *Commission refers Ireland, Spain, France and the Netherlands to the Court of Justice for failing to transpose rules* (NIS2, saisine du 2026-07-08). <https://digital-strategy.ec.europa.eu/en/news/commission-refers-ireland-spain-france-and-netherlands-court-justice-failing-transpose-rules>
[^9]: Arrêté du 12 août 2026 approuvant le référentiel SecNumCloud 3.2 (JORF du 2026-08-14, NOR PRMD2617964A). <https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000054678082>
[^11]: CNIL et CIANUM, *IA agentique : note exploratoire* (2026-07-20). <https://www.cnil.fr/fr/ia-agentique-cnil-cianum-note>
[^13]: Moonshot AI, *Model Inference Pricing*, relevé le 2026-12-13. <https://platform.kimi.ai/docs/pricing/chat>
[^14]: Z.ai, *Pricing*, relevé le 2026-12-13. <https://docs.z.ai/guides/overview/pricing>
[^15]: DeepSeek, *Privacy Policy* (mise à jour du 2026-02-10) ; Commission européenne, *Adequacy decisions*, lus le 2026-10-10. <https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html> · <https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en>
[^16]: Hugging Face, fiches modèles *deepseek-ai/DeepSeek-V4.1-Flash*, *moonshotai/Kimi-K3* et *zai-org/GLM-5.3*, lues le 2026-10-10. <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash> · <https://huggingface.co/moonshotai/Kimi-K3> · <https://huggingface.co/zai-org/GLM-5.3>
[^17]: EU AI Act Service Desk, *Article 99 — Penalties*, lu le 2026-10-09. <https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-99>
[^19]: Silicon, *Cybersécurité : le Parlement adopte la transposition de NIS 2*, 15 décembre 2026 · Sénat, dossier législatif du projet de loi relatif à la résilience des infrastructures critiques et au renforcement de la cybersécurité, lu le 2026-12-15. <https://www.silicon.fr/cybersecurite-1371/cybersecurite-le-parlement-adopte-la-transposition-de-nis-2-231163> · <https://www.senat.fr/dossier-legislatif/pjl24-033.html>
[^20]: ANSSI, *Recommandations de sécurité pour un système d'IA générative*, 29 avril 2024 ; aucune nouvelle version sur la page du guide, relue le 2026-11-22. <https://messervices.cyber.gouv.fr/guides/recommandations-de-securite-pour-un-systeme-dia-generative> · <https://messervices.cyber.gouv.fr/documents-guides/Recommandations_de_s%C3%A9curit%C3%A9_pour_un_syst%C3%A8me_d_IA_g%C3%A9n%C3%A9rative.pdf>
[^21]: Mistral AI, *Mistral Ecosystem Open-Weight License* (§ 2 : licence commerciale séparée pour une activité de « Model as a Service », définie comme l'accès d'un tiers au modèle pour l'inférence ou le post-entraînement « via API or hosted endpoints » avec une maîtrise réelle des entrées, paramètres ou données), lue le 2026-11-25. <https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/blob/main/LICENSE>
[^22]: Agence du numérique en santé, *Quel est le champ d'application de la législation relative à l'hébergement de données de santé à caractère personnel ?*, FAQ HDS mise à jour le 22 septembre 2026, lue le 2026-12-07. <https://esante.gouv.fr/faq/quel-est-le-champ-dapplication-de-la-legislation-relative-lhebergement-de-donnees-de-sante-caractere-personnel>
[^23]: Agence du numérique en santé, *Si j'héberge des données de santé chiffrées, suis-je soumis à l'obligation de certification HDS ?*, FAQ HDS mise à jour le 25 novembre 2026, lue le 2026-12-07. <https://esante.gouv.fr/faq/si-jheberge-des-donnees-de-sante-chiffrees-suis-je-soumis-lobligation-de-certification-hds>
[^24]: Code de la santé publique, article R. 1111-8-8, I, dernier alinéa (en vigueur depuis le 1er avril 2018), lu le 2026-12-07. <https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000036656709> · Agence du numérique en santé, FAQ HDS, *Quelles activités entrent dans l'exclusion prévue à l'article R.1111-8-8-I alinéa 4 ?*, mise à jour le 22 septembre 2026, lue le 2026-12-07. <https://esante.gouv.fr/faq/resultats?f%5B0%5D=filtrez_par_offre%3A4739>
[^25]: Allemagne, *Sozialgesetzbuch, Fünftes Buch (SGB V)*, § 393 « Cloud-Einsatz im Gesundheitswesen », lu le 2026-12-07. <https://www.gesetze-im-internet.de/sgb_5/__393.html>
[^26]: Bundesamt für Sicherheit in der Informationstechnik (BSI), *Cloud Computing Compliance Criteria Catalogue (C5)*, lu le 2026-12-07. <https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Empfehlungen-nach-Angriffszielen/Cloud-Computing/Kriterienkatalog-C5/kriterienkatalog-c5_node.html>
[^27]: Allemagne, *Strafgesetzbuch (StGB)*, § 203 « Verletzung von Privatgeheimnissen » (alinéas 3 et 4), lu le 2026-12-07. <https://www.gesetze-im-internet.de/stgb/__203.html>
[^28]: Ordre des avocats du Barreau de Paris, *Stratégie numérique de l'Ordre des avocats du Barreau de Paris — « Vers un barreau souverain »*, rapport du 7 mai 2026 présenté au Conseil de l'Ordre le 19 mai 2026, lu le 2026-12-04. <https://www.avocatparis.org/sites/bdp/files/2026-05/Rapport%20Vers%20un%20barreau%20souverain_Strat%C3%A9gie%20num%C3%A9rique%20du%20Barreau%20de%20Paris_2026.pdf>
[^29]: Règlement (UE) 2026/1744 du 8 juillet 2026, article 1er, point 5, JO L du 2026-07-24, lu sur EUR-Lex le 2026-12-07. <https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1744>
[^30]: Commission européenne, *AI Literacy - Questions & Answers*, mise à jour du 2026-11-26, lue le 2026-12-07. <https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers>
[^31]: HAS et CNIL, *IA en contexte de soins : accompagner le bon usage*, adopté le 18 novembre 2026, publié le 27 novembre 2026, p. 23 et 30. <https://www.cnil.fr/sites/default/files/2026-11/guide_ia_en_contexte_de_soin.pdf>
[^32]: CNIL, *Règlement européen sur la protection des données*, chapitres II (articles 6 et 9), IV (articles 28 et 32) et V (articles 45 et 46), lus le 2026-12-15. <https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre2> · <https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre4> · <https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre5>
[^33]: Règlement (UE) 2022/2554 sur la résilience opérationnelle numérique du secteur financier (DORA), articles 2, 30 et 64, lu le 2026-12-15. <https://eur-lex.europa.eu/eli/reg/2022/2554/oj> · EIOPA, *Digital Operational Resilience Act (DORA)*, lu le 2026-12-15. <https://www.eiopa.europa.eu/digital-operational-resilience-act-dora_en>
[^34]: ANSSI, *MonEspaceNIS2 — La directive*, lu le 2026-12-15. <https://monespacenis2.cyber.gouv.fr/directive>

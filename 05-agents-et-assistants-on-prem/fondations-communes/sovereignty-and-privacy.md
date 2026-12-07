---
title: "🔒 Souveraineté & Confidentialité"
description: >
  Grille d'évaluation en 6 critères pour auditer tout outil d'IA locale, protocole de vérification
  concrète, contexte réglementaire RGPD/AI Act et checklist pratique.
sidebar:
  order: 2
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

Avant de choisir un assistant personnel ou un agent custodien, une question mérite une réponse honnête :

> [!warning] Question d'audit
> Ce logiciel fait-il vraiment tourner le modèle sur ma machine, ou envoie-t-il mes données quelque part sans que je m'en aperçoive ?

La réponse n'est pas toujours dans la page marketing. Elle est dans le code, le README et le trafic réseau.

---

## 🧪 La grille d'évaluation : 6 critères

Pour chaque outil présenté dans cette section, le même protocole d'évaluation est appliqué.

### Critère 1 — Localisation des données

> *Où finissent vos fichiers, conversations et documents indexés ?*

| Niveau | Description |
| :-- | :-- |
| ✅ Local strict | Tout reste sur votre machine. Aucun fichier ne quitte le système. |
| ⚠️ Configurable | Local par défaut, mais sync cloud possible si activée explicitement. |
| ❌ Cloud par défaut | Les données sont envoyées sur les serveurs du prestataire, même sans configuration. |

**Comment vérifier :** cherchez dans `.env.example` les variables `SYNC_URL`, `CLOUD_STORAGE`, `UPLOAD_ENDPOINT`. Un `grep -r "fetch\|axios\|upload" src/` révèle les appels réseau sortants.

---

### Critère 2 — Routage du modèle

> *L'inférence se fait-elle sur votre GPU/CPU, ou via une API cloud ?*

| Niveau | Description |
| :-- | :-- |
| ✅ Local strict | Ollama, llama.cpp, vLLM — le LLM tourne sur votre machine. |
| ⚠️ Configurable | Supporte Ollama mais propose aussi OpenAI par défaut à l'installation. |
| ❌ Cloud par défaut | L'application utilise l'API OpenAI, Anthropic ou autre sans alternative locale évidente. |

**Comment vérifier :** regardez le fichier de configuration par défaut. Est-ce que `OPENAI_API_KEY` est dans les variables *recommandées* dès le tutoriel d'installation ? Si oui, le chemin cloud est le chemin de moindre résistance.

---

### Critère 3 — Mémoire persistante

> *L'outil garde-t-il un contexte entre les sessions ? Si oui, où est-il stocké ?*

| Niveau | Description |
| :-- | :-- |
| ✅ Local strict | SQLite local, fichiers Markdown sur disque, base vectorielle locale (Chroma, Qdrant self-hosted). |
| ⚠️ Configurable | Base distante possible mais non obligatoire. |
| ❌ Cloud par défaut | L'historique et les embeddings sont stockés dans un service cloud du prestataire. |

---

### Critère 4 — Télémétrie

> *Le logiciel envoie-t-il des métriques, logs ou traces de prompts à ses développeurs ?*

| Niveau | Description |
| :-- | :-- |
| ✅ Absente | Aucune télémétrie confirmée dans le code source ou explicitement désactivable à `false` par défaut. |
| ⚠️ Opt-out | Télémétrie active par défaut, désactivable en configuration. |
| ❌ Non désactivable | Télémétrie intégrée sans option de désactivation documentée. |

**Comment vérifier :** cherchez `posthog`, `segment`, `mixpanel`, `sentry`, `amplitude` dans `package.json` ou `requirements.txt`. Ces bibliothèques sont les vecteurs classiques de télémétrie dans les projets open-source.

---

### Critère 5 — Mode offline

> *L'outil fonctionne-t-il sans aucune connexion Internet après installation ?*

| Niveau | Description |
| :-- | :-- |
| ✅ Oui | Zéro appel réseau en fonctionnement normal une fois les modèles téléchargés. |
| ⚠️ Partiel | Fonctionne offline pour l'essentiel, mais certaines fonctionnalités (mises à jour, web search) nécessitent Internet. |
| ❌ Non | Une connexion Internet est requise même pour les conversations de base. |

---

### Critère 6 — Verdict souveraineté

Synthèse des 5 critères précédents :

| Verdict | Signification |
| :-- | :-- |
| ✅ Souverain natif | Les 5 critères sont au niveau ✅ sans configuration particulière. |
| ⚠️ Configurable | Peut être rendu souverain en modifiant la configuration, mais ce n'est pas le comportement par défaut. Un utilisateur non technique utilisera l'outil en mode cloud sans le savoir. |
| ❌ Incompatible on-prem strict | Ne peut pas être rendu souverain. Incompatible avec les contraintes RGPD, HDS ou secret professionnel. |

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

**Le test en 60 secondes :** lancez l'application normalement et surveillez le trafic réseau avec un proxy (Proxyman, Charles, ou simplement `sudo tcpdump -i any host api.openai.com`). Si vous voyez des requêtes vers des services cloud pendant une conversation "locale", vous avez votre réponse.

---

## ⚖️ Contexte réglementaire

### RGPD (Règlement Général sur la Protection des Données)

Le RGPD impose que les données personnelles des résidents européens soient traitées avec leur consentement explicite et protégées. Envoyer des conversations contenant des données personnelles vers un service cloud hors UE (article 46) sans garanties appropriées constitue une violation potentielle — même si le prestataire est "de bonne foi".

L'IA on-premise est l'une des rares architectures qui permet de traiter des données personnelles dans un LLM **sans les exporter hors du périmètre de contrôle de l'organisation**.

La CNIL et le Conseil de l'IA et du Numérique (CIANUM) ont publié le 20 juillet 2026 une note exploratoire sur l'IA agentique : changement d'échelle des flux de données personnelles entre services connectés, profils hyper-personnalisés construits par la mémoire persistante, responsabilité diluée entre acteurs, surface d'attaque étendue à chaque service connecté. Le RGPD et l'AI Act s'appliquent, mais leur mise en œuvre doit s'adapter — un argument de plus pour un agent dont la mémoire reste sur votre infrastructure[^11].

### AI Act (Règlement (UE) 2024/1689, applicable par étapes depuis le 2 février 2025)

L'AI Act distingue les systèmes à risque limité (assistants généraux) des systèmes à haut risque (employés dans la santé, la justice, l'éducation, les RH...). Pour ces derniers, la traçabilité, l'auditabilité et le contrôle humain deviendront obligatoires à partir du **2 décembre 2027** (annexe III) et du **2 août 2028** (annexe I), échéances fixées par le règlement (UE) 2026/1744 dit « Digital Omnibus on AI », qui a remplacé l'échéance initiale d'août 2026[^6]. Ce sont des exigences difficiles à satisfaire avec un modèle cloud "boîte noire" — autant les anticiper dans l'architecture.

### Maîtrise de l'IA (article 4) : l'obligation du premier jour

C'est l'obligation qui s'applique dès qu'une organisation met un outil d'IA entre les mains de son personnel, même un simple assistant interne sur Ollama : le règlement la pose pour les **déployeurs** comme pour les fournisseurs, sans seuil de taille. Elle s'applique depuis le 2 février 2025[^3].

Le règlement 2026/1744 l'a assouplie (en vigueur depuis le 27 juillet 2026)[^6]. Le texte initial demandait de « garantir, dans toute la mesure du possible, un niveau suffisant de maîtrise de l'IA » ; le nouvel article 4 demande de prendre « des mesures pour favoriser le développement de la maîtrise de l'IA » du personnel et des autres personnes qui utilisent les systèmes pour le compte de l'organisation, et précise que « cette obligation ne contraint pas les fournisseurs ou les déployeurs à garantir un niveau spécifique de maîtrise de l'IA par un individu »[^29]. L'obligation reste à la charge de l'organisation : la proposition de la Commission de novembre 2025, qui la transférait aux États membres, n'a pas été retenue. La Commission et les États doivent désormais aider les entreprises, « en particulier les PME », notamment par des exemples pratiques publiés par la Commission.

Ce que dit la foire aux questions de la Commission (mise à jour le 26 novembre 2026)[^30] :

- pas de certificat : « Organisations can keep an internal record of trainings and/or other guiding initiatives » ;
- pas d'obligation de mesurer les connaissances du personnel, pas de formation imposée, pas de responsable IA ni de comité obligatoire ;
- se contenter de faire lire la notice d'utilisation de l'outil « might be ineffective » ;
- la surveillance revient aux autorités nationales de surveillance du marché, depuis le 2 août 2026 ; les sanctions relèvent du droit national, selon une approche proportionnée, plus probables en cas d'incident dû à un manque de formation.

En pratique, pour un assistant interne : une courte session de prise en main (ce que l'outil fait bien, ses erreurs typiques, ce qu'on n'y colle pas, qui contacter), adaptée aux usages réels, et une trace écrite de qui l'a suivie. Les déployeurs de systèmes à haut risque gardent en plus l'obligation de former les personnes chargées du contrôle humain (article 26).

### EU AI Act — Obligations de transparence (Article 50)

Depuis le 2 août 2026, l'article 50 du Règlement (UE) 2024/1689 (EU AI Act) impose des obligations de transparence aux fournisseurs et déployeurs de systèmes d'IA qui interagissent avec des humains[^3][^4] ; les systèmes d'IA générative déjà sur le marché à cette date ont disposé jusqu'au 2 décembre 2026 pour le marquage lisible par machine de l'art. 50(2) ; depuis, ce marquage s'applique à tous[^6] :

1. **Marquage et étiquetage du contenu généré** : le *fournisseur* d'un système générateur de texte, image, audio ou vidéo doit marquer ses sorties de façon lisible par machine (art. 50(2)) ; le *déployeur* doit étiqueter les deepfakes et les textes générés publiés pour informer le public sur des sujets d'intérêt général sans revue humaine (art. 50(4)). Les lignes directrices de la Commission du 20 juillet 2026 excluent du marquage le code source et les chaînes courtes, et renvoient au code de bonne pratique du 10 juin 2026 comme moyen reconnu de conformité[^4][^7].

2. **Information sur l'interaction IA** : les systèmes qui interagissent avec les utilisateurs par texte ou voix (chatbots, assistants) doivent informer l'utilisateur qu'il interagit avec une IA, sauf si le contexte rend cette information évidente.

3. **Médias synthétiques** : les deepfakes et contenus audio/vidéo générés par IA doivent porter un marquage explicite, lisible par machine et par l'humain.

**Implication pratique pour les déploiements [[00-lexique/on-premise|on-premise]]** : toute interface conversationnelle doit annoncer qu'il s'agit d'une IA dès la première interaction ; pour les suggestions générées par LLM (résumés, classifications, traductions, champs pré-remplis), l'indicateur « suggéré par l'IA » n'est pas toujours une obligation légale, mais c'est la bonne pratique qui prépare l'audit et qui évite la publication par inadvertance d'un texte non revu. Les actions d'écriture automatisées doivent rester soumises à une validation [[00-lexique/human-in-the-loop|human-in-the-loop]] tant que la confiance n'atteint pas le seuil défini.

**Sanction en cas de non-conformité** : amendes pouvant atteindre 15 millions d'euros ou, pour une entreprise, 3 % du chiffre d'affaires annuel mondial, le montant le plus élevé étant retenu (article 99, § 4)[^17].

### Secteurs spécifiques

| Secteur | Contrainte | Implication |
| :-- | :-- | :-- |
| Santé | HDS (Hébergement Données de Santé), en France | L'hébergeur doit être certifié HDS, même si les données sont chiffrées. Les clouds non certifiés sont exclus. Détail sous ce tableau. |
| Juridique | Secret professionnel | L'avocat reste responsable des données, même traitées par un prestataire[^28]. Faire transiter des échanges avocat-client chez un tiers demande des garanties à vérifier avec son ordre. |
| Défense / Admin | Secret défense, IGI 1300 | Réseaux isolés obligatoires pour certains niveaux. |
| Finance | DSP2 ; NIS2 (non transposée en France au T4 2026 — la Commission a saisi la CJUE le 8 juillet 2026[^8] ; le projet de loi « Résilience », adopté par le Sénat le 12 mars 2025 puis, modifié, par l'Assemblée nationale le 17 novembre 2026, attend la commission mixte paritaire avant promulgation[^19]) | Exigences de localisation et d'auditabilité des systèmes critiques ; anticiper NIS2 sans attendre la promulgation de la loi et ses décrets d'application, désormais proches. |

#### Données de santé : HDS en France, d'autres règles ailleurs

Quatre points reviennent dès qu'un outil d'IA touche à des données de patients.

- **HDS est une obligation du droit français.** L'article L. 1111-8 du code de la santé publique impose un certificat à toute entité qui héberge des données de santé personnelles recueillies lors d'activités de prévention, de diagnostic, de soins ou de suivi social et médico-social, pour le compte du patient ou de ceux qui le prennent en charge[^22].
- **Chiffrer ne dispense pas.** L'Agence du numérique en santé (ANS) répond que « le chiffrement n'a pas d'impact sur l'obligation de certification »[^23]. Un hébergeur qui ne reçoit que des données chiffrées doit quand même être certifié.
- **« Traiter sans conserver » n'est pas une dispense écrite.** Le décret ne prévoit qu'une exclusion : se voir confier des données « pour une courte période » pour « un traitement de saisie, de mise en forme, de matérialisation ou de dématérialisation ». L'ANS précise qu'elle couvre uniquement ces activités[^24]. Ni le décret ni la FAQ de l'ANS ne disent si l'appel à un modèle d'IA qui ne garde rien (clause [[00-lexique/zero-data-retention|ZDR]], pour *Zero Data Retention*) entre dans cette exclusion. Tant qu'un juriste ou l'ANS n'a pas répondu pour votre cas, le choix prudent est un service certifié HDS ou une machine à vous.
- **Les autres pays ont leurs propres règles.** En Allemagne, le § 393 du code social (SGB V) vise les prestataires de soins, les caisses d'assurance maladie et dépendance, et leurs sous-traitants. Ils ne peuvent traiter des données de santé dans le cloud qu'à trois conditions : le traitement a lieu en Allemagne, dans l'Union européenne ou dans un pays reconnu adéquat par la Commission européenne ; celui qui traite a un établissement en Allemagne ; il présente une attestation C5 à jour, de type 2 depuis le 1er juillet 2025, ou une attestation d'un niveau comparable[^25]. C5 est le catalogue de critères de sécurité du cloud publié par l'office fédéral allemand de la sécurité informatique (BSI)[^26]. S'y ajoute le secret professionnel : le § 203 du code pénal allemand permet à un médecin, un avocat ou un conseiller fiscal de confier un secret à un prestataire dans la mesure nécessaire, et lui impose de veiller à ce que ce prestataire soit tenu au secret[^27].

---

## ✅ Checklist pratique : auditer un nouvel outil en 15 minutes

Avant d'intégrer un outil dans votre stack on-premise :

- [ ] **README :** le mot "local" est-il accompagné d'un modèle local (Ollama, llama.cpp) ou d'une clé API ?
- [ ] **`.env.example` :** quelles variables sont pré-remplies ? `OPENAI_API_KEY=""` présent = chemin cloud facilité.
- [ ] **`package.json` / `requirements.txt` :** présence de `posthog`, `segment`, `sentry`, `openai`, `anthropic` ?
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

**Modèles recommandés :** Mistral Large, Llama 3 via API hébergée européenne — contrats Enterprise avec DPA RGPD explicite.

**Et les API des éditeurs chinois ?** Elles exposent les mêmes interfaces OpenAI-compatibles, parfois à des tarifs très bas : au 2026-10-10, DeepSeek V4.1 Flash est facturé 0,30 $ / 1,20 $ par million de tokens (entrée / sortie) en heures pleines, moitié prix en heures creuses[^12]. Mais « chinois » ne veut pas dire « bon marché » en général : Kimi K3 est à 3 $ / 15 $ et GLM-5.3 à 1,40 $ / 4,40 $, soit le niveau des modèles propriétaires occidentaux[^13][^14]. Ces services sont opérés depuis la Chine (DeepSeek indique stocker les données personnelles en République populaire de Chine), pays sans décision d'adéquation de la Commission européenne : les données sortent de l'UE comme des États-Unis, et tout envoi de données personnelles relève des articles 44 à 49 du RGPD (garanties appropriées, analyse d'impact de transfert), avec en pratique les mêmes exclusions sectorielles que le reste du Tier 1[^15]. L'alternative existe : ces modèles sont publiés à poids ouverts (DeepSeek V4.1 Flash sous licence MIT ; Kimi K3 et GLM-5.3 sous licences propres, à vérifier avant usage commercial), donc exécutables chez soi en Tier 3 quand le matériel suit — ce sont des MoE de plusieurs centaines de milliards de paramètres, voir les [[04-blueprints/scenario-c-desktop-cluster|Blueprints C]] et [[04-blueprints/scenario-d-datacenter|D]][^16].

---

### Tier 2 — SaaS Souverain (hébergement éditeur sur infrastructure certifiée)

**Pour qui :** acteurs B2B adressant le secteur public, la santé, les collectivités, les grands comptes français.

Le prestataire IA n'est plus un cloud américain mais l'**éditeur lui-même**, hébergeant les GPU sur une infrastructure qualifiée **SecNumCloud** et/ou certifiée **HDS** en France — au T4 2026, par exemple OVHcloud, Outscale ou Cloud Temple pour SecNumCloud : quinze prestataires ont au moins un service qualifié au catalogue ANSSI du 3 décembre 2026, voir [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|Contrat, qualification, technique]] (vérifiez l'offre exacte sur le catalogue ANSSI : la qualification porte sur un service, pas sur un fournisseur) ; Scaleway est certifié HDS et en cours de qualification SecNumCloud[^9].

| Aspect | Tier 1 | Tier 2 |
| :-- | :-- | :-- |
| Données transitent chez un tiers | Oui (prestataire LLM) | Oui (éditeur, sous-traitant RGPD) |
| Infrastructure en France | ❌ Variable | ✅ Oui (SecNumCloud / HDS) |
| Modèles open-weights | ⚠️ Possibles (Mistral, Llama, DeepSeek… via API) mais servis par un tiers | ✅ Mistral, Llama, etc., sur GPU dédié |
| Applicable aux marchés publics | ❌ Souvent non | ✅ Oui si qualification adéquate |
| Coût infrastructure | 0 € (usage/token) | Partagé (abonnement) |

Depuis l'arrêté du 12 août 2026 (JORF du 14 août), pris pour le décret n° 2026-272 du 14 avril 2026 en application de l'article 31 de la loi SREN, la version 3.2 du référentiel SecNumCloud est le référentiel officiel : les administrations de l'État, leurs opérateurs et les GIP doivent héberger leurs données « d'une sensibilité particulière » sur un cloud qualifié par l'ANSSI (ou certifié au niveau européen ou national équivalent). Pour un éditeur visant le secteur public, le Tier 2 n'est plus un avantage commercial mais une condition d'accès[^9]. Hors de ce périmètre réglementaire, l'ANSSI recommande déjà de privilégier un hébergement SecNumCloud pour un système d'IA générative déployé dans un cloud public dès que ses données sont sensibles, que son impact métier est critique ou que ses utilisateurs ne sont pas de confiance (R14 de son guide ANSSI-PA-102 du 29 avril 2024, toujours en vigueur au T4 2026)[^20].

Les modèles open-weights européens (famille Mistral 3 de Mistral AI, Bienenelfe d'Aleph Alpha) servis sur GPU dédié couvrent l'essentiel des cas d'usage B2B courants (RAG, classification, traduction) tout en restant dans le périmètre juridique français ; mesurez-le sur votre corpus avant de vous engager (voir [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]])[^5]. Depuis le 3 octobre 2026, **Bienenelfe** d'Aleph Alpha (Allemagne, Apache 2.0, ~78 Go ; publié sous le nom Kolibri 1, version 1.1 le 23 novembre) s'ajoute à cette offre européenne à poids ouverts ; il ne vise toutefois que l'allemand et l'anglais, ce qui le réserve aux corpus anglophones ou bilingues dans une PME française[^18]. **Mistral Large 4** (poids publiés le 29 octobre 2026, servi par vLLM depuis la v0.34.0) demande au moins quatre GPU de dernière génération (GB300 ou MI350X) ou un nœud de 8 GPU (voir [[04-blueprints/scenario-d-datacenter|Scénario D]]). Un éditeur qui le propose en Tier 2 doit d'abord lire sa licence. Donner à des tiers un accès au modèle par API ou par endpoint, en les laissant maîtriser les entrées ou les paramètres, est un « Model as a Service » qui exige une licence commerciale séparée de Mistral. L'usage interne n'en exige pas, ni un produit où le modèle n'est intégré qu'à des fonctions précises[^21].

---

### Tier 3 — On-Premise / Air-Gapped (déploiement chez le client)

**Pour qui :** secteur Défense, R&D sensible, réseaux coupés d'Internet, données ultra-confidentielles.

Le modèle et toute la stack d'inférence tournent **chez le client final**, sur son propre matériel, sans aucun appel réseau sortant. C'est le cœur de ce vault : les [[04-blueprints/scenario-a-dev-lab|Blueprints A à D]] décrivent les architectures matérielles correspondantes.

**Contrainte principale :** le client doit fournir ou financer le matériel GPU. L'éditeur livre la stack sous forme de conteneurs (Docker/Kubernetes) avec configuration prête à l'emploi.

---

> [!tip] Quel tier choisir ?
> Commencez par identifier votre contrainte la plus forte : légale (HDS, IGI 1300), commerciale (appels d'offres publics), ou technique (réseau isolé). Cette contrainte dicte le tier minimum. Le coût et la complexité opérationnelle font le reste.

Entre ces trois niveaux, il existe des montages intermédiaires, et les garanties de chaque niveau ne sont pas de même nature :

- [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|Contrat, qualification, technique]] détaille ce qu'un contrat ZDR ou une qualification SecNumCloud empêchent vraiment, et ce qu'ils ne font que dissuader ;
- [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|Inférence confidentielle]] présente les API qui font tourner le modèle dans une enclave matérielle vérifiable par le client ;
- [[05-agents-et-assistants-on-prem/fondations-communes/local-agent-remote-model|Agent chez soi, modèle par API]] décrit le montage où l'agent et les données restent chez vous quand le budget ne permet pas une machine de calcul.

---

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/fondations-communes/possible-architectures|🏗️ Architectures Possibles]] — taxonomie et comparatif des patterns
- [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|⚖️ Contrat, qualification, technique]] — ce que vaut chaque garantie, menace par menace
- [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|🛡️ Inférence confidentielle]] — le modèle dans une enclave vérifiable
- [[05-agents-et-assistants-on-prem/fondations-communes/local-agent-remote-model|🧭 Agent chez soi, modèle par API]] — les solutions intermédiaires
- [[05-agents-et-assistants-on-prem/fondations-communes/what-happens-to-your-conversations|👁️ Ce que deviennent vos conversations avec une IA en ligne]] — conservation, profilage, publicité : le cas des assistants grand public
- [[05-agents-et-assistants-on-prem/assistants-personnels/index|🧑‍💼 Assistants Personnels]] — fiches solution avec verdict souveraineté
- [[05-agents-et-assistants-on-prem/agents-custodiens/index|🤖 Agents Custodiens]] — fiches solution avec verdict souveraineté
- [[00-lexique/on-premise|On-Premise (IA)]] — définition et motivations
- [[00-lexique/rag|RAG]] — architecture mémoire courante dans les assistants locaux

[^3]: Règlement (UE) 2024/1689 — Artificial Intelligence Act. <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
[^4]: EU AI Act Service Desk, *Article 50 — Transparency obligations*. <https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50>
[^5]: NVIDIA Developer Blog, *NVIDIA-Accelerated Mistral 3 Open Models Deliver Efficiency and Accuracy at Any Scale* (Mistral-Nemo-Minitron 8B, performance B2B). <https://developer.nvidia.com/blog/nvidia-accelerated-mistral-3-open-models-deliver-efficiency-accuracy-at-any-scale/>
[^6]: Règlement (UE) 2026/1744 « Digital Omnibus on AI » (JO du 2026-07-24, en vigueur le 2026-07-27 ; art. 113 c : haut risque annexe III au 2027-12-02, annexe I au 2028-08-02 ; art. 111(4) : délai au 2026-12-02 pour le marquage art. 50(2) des systèmes déjà sur le marché), lu le 2026-10-09. <https://eur-lex.europa.eu/eli/reg/2026/1744/oj>
[^7]: Commission européenne, *Guidelines on transparency obligations for providers and deployers of certain AI systems* (annonce du 2026-07-20) et *Code of practice on AI-generated content* (2026-06-10). <https://digital-strategy.ec.europa.eu/en/news/commission-publishes-guidelines-transparency-obligations-providers-and-deployers-certain-ai-systems> · <https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content>
[^8]: Commission européenne, *Commission refers Ireland, Spain, France and the Netherlands to the Court of Justice for failing to transpose rules* (NIS2, saisine du 2026-07-08). <https://digital-strategy.ec.europa.eu/en/news/commission-refers-ireland-spain-france-and-netherlands-court-justice-failing-transpose-rules>
[^9]: Scaleway, *SecNumCloud* (« undergoing SecNumCloud (ANSSI) qualification … not yet granted », certifié HDS), page vendeur lue le 2026-10-09 ; arrêté du 12 août 2026 approuvant le référentiel SecNumCloud 3.2 (JORF du 2026-08-14, NOR PRMD2617964A) ; ANSSI, *Cloud* (catalogue des prestataires qualifiés). <https://www.scaleway.com/en/security-and-compliance/secnumcloud/> · <https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000054678082> · <https://cyber.gouv.fr/enjeux-technologiques/cloud/>
[^11]: CNIL et CIANUM, *IA agentique : note exploratoire* (2026-07-20). <https://www.cnil.fr/fr/ia-agentique-cnil-cianum-note>
[^12]: DeepSeek, *Models & Pricing* (deepseek-flash = DeepSeek-V4.1-Flash : 0,30 $ entrée hors cache / 1,20 $ sortie par million de tokens en heures pleines, 0,15 $ / 0,60 $ en heures creuses ; heures pleines 01:00–04:00 et 06:00–10:00 UTC en semaine), relevé le 2026-10-10. <https://api-docs.deepseek.com/quick_start/pricing>
[^13]: Moonshot AI, *Kimi API pricing — chat* (kimi-k3 : 3,00 $ entrée / 15,00 $ sortie par million de tokens, 0,30 $ en cache hit ; l'URL platform.moonshot.ai redirige vers platform.kimi.ai), relevé le 2026-10-10. <https://platform.kimi.ai/docs/pricing/chat>
[^14]: Z.ai, *Pricing* (GLM-5.3 : 1,40 $ entrée / 4,40 $ sortie par million de tokens ; GLM-5.3-Flash : 0,15 $ / 0,50 $), relevé le 2026-10-10. <https://docs.z.ai/guides/overview/pricing>
[^15]: DeepSeek, *Privacy Policy* (« store your Personal Data in People's Republic of China », mise à jour du 2026-02-10) ; Commission européenne, *Adequacy decisions* (liste des pays reconnus : la Chine n'y figure pas), lus le 2026-10-10. <https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html> · <https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en>
[^16]: Hugging Face, fiches modèles *deepseek-ai/DeepSeek-V4.1-Flash* (licence MIT, 763 B paramètres en safetensors), *moonshotai/Kimi-K3* (licence « Kimi K3 », 2,8 T paramètres dont 104 B actifs) et *zai-org/GLM-5.3* (licence « glm-5.3 », 753 B paramètres), lues le 2026-10-10. <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash> · <https://huggingface.co/moonshotai/Kimi-K3> · <https://huggingface.co/zai-org/GLM-5.3>
[^17]: EU AI Act Service Desk, *Article 99 — Penalties* (§ 4 (g) : non-respect de l'art. 50, « whichever is higher »), lu le 2026-10-09. <https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-99>
[^18]: Aleph Alpha, *Bienenelfe* (publié sous le nom Kolibri-1 : MoE 78B, 3,46B actifs, Apache 2.0, allemand et anglais, poids FP8 ≈ 78 Go, signataire du code de bonne pratique GPAI de l'UE), 2026-10-03 ; *Bienenelfe 1.1* (75B, 3,44B actifs, ≈ 77,6 Go), 2026-11-23 ; lus le 2026-12-07. <https://huggingface.co/Aleph-Alpha/Bienenelfe-1> · <https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1>
[^19]: Assemblée nationale, dossier législatif *Projet de loi relatif à la résilience des infrastructures critiques et au renforcement de la cybersécurité* (texte modifié par l'Assemblée nationale le 2026-11-17, T.A. n° 366) et *Analyse du scrutin n° 9916* (première lecture, 464 pour, 64 contre, 16 abstentions), lus le 2026-11-20. <https://www.assemblee-nationale.fr/dyn/17/dossiers/DLR5L17N50731> · <https://www.assemblee-nationale.fr/dyn/17/scrutins/9916>
[^20]: ANSSI, *Recommandations de sécurité pour un système d'IA générative* (ANSSI-PA-102 ; R14 « Privilégier un hébergement SecNumCloud dans le cas d'un déploiement d'un système d'IA dans un Cloud public »), 29 avril 2024 ; aucune nouvelle version sur la page du guide, relue le 2026-11-22. <https://messervices.cyber.gouv.fr/guides/recommandations-de-securite-pour-un-systeme-dia-generative> · <https://messervices.cyber.gouv.fr/documents-guides/Recommandations_de_s%C3%A9curit%C3%A9_pour_un_syst%C3%A8me_d_IA_g%C3%A9n%C3%A9rative.pdf>
[^21]: Mistral AI, *Mistral Ecosystem Open-Weight License* (MIT modifiée ; § 2 : licence commerciale séparée pour une activité de « Model as a Service », définie comme l'accès d'un tiers au modèle pour l'inférence ou le post-entraînement « via API or hosted endpoints » avec une maîtrise réelle des entrées, paramètres ou données ; exclus : produits où le modèle est intégré à des fonctions précises ; § 3 : usage interne exempté), lue le 2026-11-25. <https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/blob/main/LICENSE> · vLLM Recipes, *mistralai/Mistral-Large-4-1T-A52B* (vLLM ≥ 0.34.0, matériel validé), consulté le 2026-11-25. <https://recipes.vllm.ai/mistralai/Mistral-Large-4-1T-A52B>
[^22]: Agence du numérique en santé, *Quel est le champ d'application de la législation relative à l'hébergement de données de santé à caractère personnel ?*, FAQ HDS mise à jour le 22 septembre 2026, lue le 2026-12-07. <https://esante.gouv.fr/faq/quel-est-le-champ-dapplication-de-la-legislation-relative-lhebergement-de-donnees-de-sante-caractere-personnel>
[^23]: Agence du numérique en santé, *Si j'héberge des données de santé chiffrées, suis-je soumis à l'obligation de certification HDS ?*, FAQ HDS mise à jour le 25 novembre 2026, lue le 2026-12-07. <https://esante.gouv.fr/faq/si-jheberge-des-donnees-de-sante-chiffrees-suis-je-soumis-lobligation-de-certification-hds>
[^24]: Code de la santé publique, article R. 1111-8-8, I, dernier alinéa (en vigueur depuis le 1er avril 2018), lu le 2026-12-07. <https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000036656709> · Agence du numérique en santé, FAQ HDS, *Quelles activités entrent dans l'exclusion prévue à l'article R.1111-8-8-I alinéa 4 ?* (« Cette exclusion couvre uniquement les activités suivantes citées dans le décret »), mise à jour le 22 septembre 2026, lue le 2026-12-07. <https://esante.gouv.fr/faq/resultats?f%5B0%5D=filtrez_par_offre%3A4739>
[^25]: Allemagne, *Sozialgesetzbuch, Fünftes Buch (SGB V)*, § 393 « Cloud-Einsatz im Gesundheitswesen » (alinéa 1 : personnes visées ; alinéa 2 : lieu du traitement et « Niederlassung im Inland » ; alinéas 3 et 4 : « C5-Typ2-Testat » depuis le 1er juillet 2025, ou standard d'un niveau comparable), lu le 2026-12-07. <https://www.gesetze-im-internet.de/sgb_5/__393.html>
[^26]: Bundesamt für Sicherheit in der Informationstechnik (BSI), *Cloud Computing Compliance Criteria Catalogue (C5)*, lu le 2026-12-07. <https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Empfehlungen-nach-Angriffszielen/Cloud-Computing/Kriterienkatalog-C5/kriterienkatalog-c5_node.html>
[^27]: Allemagne, *Strafgesetzbuch (StGB)*, § 203 « Verletzung von Privatgeheimnissen » (alinéas 3 et 4), lu le 2026-12-07. <https://www.gesetze-im-internet.de/stgb/__203.html>
[^28]: Ordre des avocats du Barreau de Paris, *Stratégie numérique de l'Ordre des avocats du Barreau de Paris — « Vers un barreau souverain »*, rapport du 7 mai 2026 présenté au Conseil de l'Ordre le 19 mai 2026 (« l'avocat demeure responsable des données, y compris lorsqu'elles sont traitées par des prestataires tiers »), lu le 2026-12-04. <https://www.avocatparis.org/sites/bdp/files/2026-05/Rapport%20Vers%20un%20barreau%20souverain_Strat%C3%A9gie%20num%C3%A9rique%20du%20Barreau%20de%20Paris_2026.pdf>
[^29]: Règlement (UE) 2026/1744 du 8 juillet 2026, article 1er, point 5 (remplace l'article 4 du règlement (UE) 2024/1689), JO L du 2026-07-24, lu sur EUR-Lex le 2026-12-07. <https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1744>
[^30]: Commission européenne, *AI Literacy - Questions & Answers* (« There is no need for a certificate » ; « does not entail an obligation to measure the knowledge of AI of employees » ; surveillance par les autorités nationales « as of 2 August 2026 »), mise à jour du 2026-11-26, lue le 2026-12-07. <https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers>

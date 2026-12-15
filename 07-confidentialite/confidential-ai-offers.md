---
title: "📇 Offres d'IA à confidentialité renforcée : ce qui existe"
description: "Liste datée des offres d'IA en ligne qui vont plus loin qu'une promesse : IA sur une infrastructure qualifiée SecNumCloud, API de modèles dans une enclave que le client vérifie, briques à assembler et assistants prêts à l'emploi."
sidebar:
  order: 7
last_modified: "2026-12-15"
prices_valid_as_of: "2026-12"
freshness: volatile
prerequisites:
  - "07-confidentialite/contract-vs-technical-guarantees"
  - "07-confidentialite/confidential-inference"
---

> [!tip] En bref
> Vous cherchez une IA en ligne à qui confier des données sensibles, sans acheter de serveur. Deux protections existent, et elles ne sont pas de même nature. La première : un hébergeur dont l'agence française de cybersécurité a contrôlé l'organisation, et qui est à l'abri des lois non européennes. La seconde : une zone du serveur que l'hébergeur lui-même ne peut pas ouvrir, et que votre logiciel vérifie avant d'envoyer quoi que ce soit. Pour le moment, aucune offre ne réunit les deux. Cette page liste ce qui existe dans chaque famille, avec la date à laquelle chaque ligne a été vérifiée.

Pour le moment, aucune offre ne réunit un périmètre qualifié SecNumCloud et une enclave que le client vérifie lui-même. C'est l'état du marché au 5 décembre 2026, pas une règle : les premières pièces existent, elles ne sont pas encore assemblées.

Les deux pages voisines expliquent ce que vaut chaque protection : [[07-confidentialite/contract-vs-technical-guarantees|Contrat, qualification, technique]] et [[07-confidentialite/confidential-inference|Inférence confidentielle]]. Celle-ci ne refait pas l'explication : elle dit qui vend quoi.

---

## 🧭 Deux protections, pas une échelle

On lit souvent « SecNumCloud ou mieux ». La formule est trompeuse : l'enclave n'est pas un niveau au-dessus de la qualification, c'est une protection d'une autre nature.

| Protection | Ce qu'elle apporte | Ce qu'elle n'apporte pas |
| :-- | :-- | :-- |
| **Périmètre qualifié SecNumCloud** | Un hébergeur européen à l'abri des lois non européennes, dont l'organisation est contrôlée par audit | L'hébergeur garde la possibilité matérielle de lire ce qui tourne sur ses machines |
| **Enclave vérifiée par le client** | L'hébergeur ne peut pas lire vos requêtes par logiciel, et votre machine le vérifie | Le droit qui s'applique à l'hébergeur ne change pas ; un accès physique au serveur reste une faiblesse connue |

L'ANSSI, l'agence française de cybersécurité, a publié sa position le 17 octobre 2025. Elle écrit que le calcul confidentiel ne suffit pas, à lui seul, à satisfaire les exigences du chapitre 19.6 du référentiel SecNumCloud, et qu'il n'est pas assez sûr face à un administrateur hostile qui mènerait des attaques ciblées et actives. Elle conseille de s'en servir pour renforcer la sécurité sur du matériel dédié[^1].

Les offres se rangent donc sur deux axes :

| | Hébergeur sans qualification | Périmètre qualifié SecNumCloud |
| :-- | :-- | :-- |
| **Modèle lu en clair par l'hébergeur** | API « sans conservation » : garantie contractuelle | Premier tableau de cette page |
| **Modèle dans une enclave vérifiée par le client** | Deuxième tableau de cette page | Pour le moment, aucune offre |

Deux constats fixent la portée de la première famille :

- **Aucune décision de qualification lue pour cette page ne nomme une carte graphique, un modèle de langage ou un service d'IA.** Chaque décision qualifie un service d'infrastructure désigné par son nom. L'IA proposée par-dessus relève de ce qu'affirme l'hébergeur[^3].
- **Aucun service d'IA ne figure sur la liste publique des qualifications en cours** tenue par l'ANSSI, qui ne montre que les projets que les prestataires ont accepté de rendre publics[^4].

### Comment lire les tableaux

- Chaque ligne porte la date à laquelle elle a été vérifiée sur la page du fournisseur ou dans le texte officiel.
- Ce qu'un fournisseur dit de lui-même est écrit comme tel : « annonce », « écrit », « d'après ».
- Les prix sont ceux qu'affiche le fournisseur, dans sa monnaie. Ceux en euros sont hors taxes ; les pages des offres en dollars ne le précisent pas.

> [!warning] Prix et tarifs — validité
> Tarifs capturés en **2026-12**. Les prix des offres cloud et des API varient fréquemment.
> Vérifiez les pages tarifaires officielles avant de construire un business case.

---

## 🏛️ IA sur une infrastructure qualifiée SecNumCloud

Dans cette famille, le modèle lit vos requêtes en clair. Ce que vous achetez : un hébergeur à l'abri des lois non européennes et contrôlé par audit. La qualification couvre l'infrastructure ; ce que le service d'IA garde de vos requêtes reste à écrire dans le contrat.

| Offre | Ce qui est qualifié | IA proposée | Prix public, hors taxes | Accès | Vérifié le |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **Cloud Temple**, modèles de langage en service | L'infrastructure : « IaaS - Secure Temple », décision n° 3389 du 31 juillet 2026, valable jusqu'au 30 mai 2028[^3]. Le service de modèles n'y est pas nommé ; Cloud Temple écrit qu'il tourne sur cette infrastructure[^5] | 32 modèles annoncés, contexte jusqu'à un million de tokens, calcul en France[^5] | 1,80 € par million de tokens en entrée, 8,00 € en sortie[^6] | À l'usage, sans engagement[^6] | 2026-12-05 |
| **Cloud Temple**, serveurs dédiés à cartes graphiques | Le mot « Baremetal » figure dans l'intitulé de la décision n° 3389 ; les cartes n'y sont pas nommées[^3] | 2 × NVIDIA L40S 48 Go, ou 2 × NVIDIA H100 80 Go ; le modèle est à installer vous-même[^6] | 3 147,60 € par mois ; 6 141,60 € par mois[^6] | Engagement de 12 ou 24 mois[^6] | 2026-12-05 |
| **Outscale**, modèles Mistral sur instance dédiée | « IaaS Cloud on Demand », décision n° 4310 du 24 novembre 2026, valable trois ans[^3]. La décision ne nomme aucune région | Un modèle Mistral, une machine virtuelle et des cartes graphiques réservés à un seul client : de Ministral 8B sur une carte L40 à Mistral Medium 3 sur huit cartes H200[^7] | De 6 570 € à 40 703 € par mois[^7] | Proposé dans la seule région « Cloud secteur public », en France ; votre organisation doit être validée par Outscale[^7] | 2026-12-05 |
| **Outscale**, cartes graphiques à l'heure | Même décision | Cartes NVIDIA L40, H100 et H200 ; le modèle est à installer vous-même[^7] | Dans la région « Cloud secteur public » : 2,40 €, 4,80 € et 6,24 € par heure[^7] | Non précisé | 2026-12-05 |
| **OVHcloud**, Bare Metal Pod | « Bare Metal Pod », qualifié du 24 mars 2025 au 24 mars 2028 d'après le catalogue de l'ANSSI[^2]. Texte de la décision introuvable : le lien du catalogue est cassé | Serveurs à deux ou quatre cartes NVIDIA L4 ou L40S ; pas d'API de modèles, le modèle est à installer vous-même[^8] | Non public | Commande auprès de l'équipe commerciale uniquement[^8] | 2026-12-05 |
| **Orange Business**, Cloud Avenue SecNum Dynamic | « Cloud Avenue SecNum Dynamic », décision n° 4111 du 22 septembre 2026[^3] | Des serveurs à cartes graphiques pour l'entraînement et l'inférence, dans deux centres de données en France (Val-de-Reuil et Chartres), d'après Orange ; modèles de cartes non publiés[^9] | Non public | Sur étude avec les équipes d'Orange Business[^9] | 2026-12-05 |

Pour Outscale, faites confirmer par écrit que la région qui vous est proposée est bien dans le périmètre de la décision.

### Annoncé, pas encore qualifié

- **S3NS** (technologie Google, exploitée par une filiale de Thales). Le service d'infrastructure est qualifié. Sur sa propre page d'offre, S3NS marque « Qualification in progress » ses services d'IA : plateforme Gemini, catalogue de modèles, registre de modèles, inférence en ligne[^10].
- **NumSpot**. L'infrastructure est qualifiée (décision n° 3395 du 31 juillet 2026)[^3]. Pour le service Mistral géré par NumSpot, la presse spécialisée écrivait le 16 septembre 2026 que la qualification était toujours en cours[^11]. L'ANSSI liste les services de plateforme de NumSpot parmi les qualifications en cours[^4].

Chez les autres prestataires qualifiés, aucune offre d'IA n'a été trouvée à cette date. Cela ne prouve pas qu'il n'en existe pas.

---

## 🛡️ API de modèles dans une enclave vérifiée par le client

Dans cette famille, le modèle tourne dans une enclave et un logiciel installé chez vous vérifie l'attestation avant d'envoyer la requête. Ce que vous achetez : une protection technique contre la lecture par l'hébergeur. Aucun de ces services ne tourne dans un périmètre qualifié SecNumCloud.

| Service | Société | Où tournent les machines | Modèles (exemples) | Prix public, par million de tokens | Point d'attention | Vérifié le |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **Privatemode** | Edgeless Systems, Allemagne | Union européenne, chez Scaleway (France) et Lyceum Technology (Allemagne)[^12] | GLM-5.3, GLM-5.3-Flash, gpt-oss-120b[^12] | GLM-5.3 : 1,55 € en entrée, 5,74 € en sortie ; GLM-5.3-Flash et gpt-oss-120b : 0,20 € et 0,65 €[^12] | Aucun des deux hébergeurs n'est qualifié ; Scaleway figure parmi les qualifications en cours[^4] | 2026-12-15 |
| **Prem**, mode confidentiel | Prem AI | Matériel en propre en Suisse, matériel loué en Europe et aux États-Unis[^13] | Qwen 3.8 27B, DeepSeek V4.1 Flash[^13] | Qwen 3.8 27B : 0,30 $ et 2,40 $ ; DeepSeek V4.1 Flash : 0,35 $ et 1,40 $[^13] | La même plateforme vend un mode « Zero Data Retention » sans enclave ni logiciel de vérification : choisissez le mode confidentiel explicitement[^13] | 2026-12-15 |
| **Tinfoil** | Tinfoil, États-Unis | Non précisé | GLM-5.3, GPT-OSS, DeepSeek V4.1 Flash[^14] | GLM-5.3 : 1,80 $ et 5,75 $ ; GPT-OSS : 0,15 $ et 0,60 $[^14] | Société américaine, soumise au Cloud Act pour ce qu'elle peut lire : métadonnées et facturation | 2026-12-15 |
| **Maple**, API par proxy | Maple Privacy Labs Inc. ; ses conditions renvoient aux tribunaux du Delaware, États-Unis[^29] | Chez Amazon Web Services, dans des enclaves Nitro[^29] | GLM 5.3, GPT-OSS 120B, DeepSeek V4.1 Flash[^29] | GLM 5.3 : 2,61 $ et 9,66 $ ; GPT-OSS 120B : 0,23 $ et 0,90 $[^29] | Hébergé chez un fournisseur américain ; votre proxy vérifie l'enclave de Maple, qui vérifie à son tour celle du modèle ; l'accès à l'API demande un abonnement, à partir de 20 $ par mois[^29] | 2026-12-15 |
| **Cohere**, Model Vault en mode chiffré | Cohere, Canada | États-Unis ; Union européenne et Canada annoncés[^15] | Modèles de Cohere et modèles ouverts (Gemma, GPT-OSS, Phi, Qwen), chacun sur une carte NVIDIA H100[^15] | À l'heure de carte, pas au token : 9,00 $ pour une H100 en mode chiffré, 4,25 $ en promotion jusqu'au 31 mars 2027[^33] | Pas de traitement en Europe à cette date ; la vérification passe par un proxy à installer chez vous, dont le code est publié[^15] | 2026-12-15 |
| **NEAR AI Cloud** | Jasnah Inc., États-Unis (Delaware)[^34] | Cartes en propre, lieu non précisé[^16] | Qwen 3.8 27B, GLM 5.3 Flash, DeepSeek V4.1 Flash[^34] | Qwen 3.8 27B : 0,04 $ et 1,35 $ ; GLM 5.3 Flash : 0,08 $ et 0,50 $ ; DeepSeek V4.1 Flash : 0,30 $ et 1,20 $[^34] | Seul le niveau « Private TEE » met le modèle dans l'enclave de NEAR AI ; en « Incognito », il tourne chez son éditeur, sans enclave. Les points d'accès directs ne sont plus pris en charge après le 18 décembre 2026 : passez par la passerelle[^16][^34] | 2026-12-15 |
| **Phala Cloud** | Hashforest Technology LLC ; conditions sous droit californien[^35] | Non précisé | GLM 5.3, Qwen3.8 27B, GPT OSS 120B[^35] | GLM 5.3 : 1,40 $ et 4,40 $ ; Qwen3.8 27B : 0,20 $ et 2,50 $ ; GPT OSS 120B : 0,15 $ et 0,60 $[^35] | Les bibliothèques ordinaires ne vérifient rien : il faut le vérificateur ou le proxy fournis[^17]. Une partie des modèles tourne chez un autre fournisseur d'enclaves (Tinfoil, NEAR AI, Chutes)[^35] | 2026-12-15 |
| **Venice**, modèles `e2ee-` | Venice ; conditions sous droit du Wyoming, États-Unis[^36] | Non précisé | Modèles de texte uniquement[^18], dont GLM 5.3 et Qwen 3.8 27B[^36] | GLM 5.3 : 1,75 $ et 5,50 $ ; Qwen 3.8 27B : 0,47 $ et 3,53 $[^36] | Seul le mode chiffré de bout en bout protège de Venice ; en mode « TEE » seul, la requête lui arrive en clair[^18] | 2026-12-15 |

Le détail de Privatemode (vérification, conservation, formules) est dans [[07-confidentialite/confidential-inference|Inférence confidentielle]].

**Les certifications annoncées.** Elles portent sur l'organisation du fournisseur, pas sur l'enclave. Privatemode : ISO 27001 ; l'éditeur estime atteindre le plus haut niveau d'attestation du référentiel allemand C5:2026, mais écrit ne pas avoir été audité pour C5[^37]. Tinfoil et Prem : SOC 2 Type II[^13][^38]. Phala : SOC 2 Type I[^35]. Maple : aucun audit à ce jour[^29]. Non relevé pour les autres.

**Données de santé.** Aucune des pages lues pour ces cinq services ne mentionne la certification HDS, obligatoire en France pour héberger des données de santé, même chiffrées : voir [[07-confidentialite/sovereignty-and-privacy|Souveraineté & Confidentialité]]. Faites répondre le fournisseur par écrit avant de lui confier des données de patients.

**À l'essai chez un grand fournisseur.** Le dirigeant d'OpenAI a annoncé le 25 novembre 2026 le test d'une « Private Inference » avec un petit groupe de clients. D'après la presse spécialisée, ni les modèles concernés, ni le prix, ni la date d'ouverture ne sont publiés[^19]. Tant que la façon dont le client vérifie l'enclave n'est pas publique, cette offre ne peut pas être rangée dans ce tableau.

---

## 🧰 Briques à assembler soi-même

Ces offres ne vendent pas un modèle prêt à appeler. Elles fournissent une machine virtuelle confidentielle ou un outil de vérification ; l'installation du modèle et la vérification sont à votre charge.

| Brique | Société | Ce qu'elle fournit | État | Vérifié le |
| :-- | :-- | :-- | :-- | :-- |
| **OCCAM** | OVHcloud, France | Un service qui vérifie qu'une machine virtuelle confidentielle (AMD SEV-SNP ou Intel TDX), lancée sur un serveur dédié, démarre exactement l'image que vous avez approuvée dans une liste signée par vous[^20] | Version alpha du 18 novembre 2026, gratuite, sans engagement de service. Les serveurs à cartes graphiques ne sont pas encore ouverts. La page ne mentionne pas SecNumCloud[^20] | 2026-12-05 |
| **Confidential G4** et kit de chiffrement des requêtes | Google Cloud, États-Unis | Machines virtuelles confidentielles avec carte NVIDIA RTX PRO 6000 Blackwell, et un kit ouvert qui chiffre la requête jusqu'à l'enclave[^21] | En préversion, annonce du 24 juin 2026[^21] | 2026-12-05 |
| **Confidential VMs** | IONOS, Allemagne | Machines virtuelles confidentielles sur processeurs AMD SEV-SNP ; le communiqué ne mentionne pas de carte graphique[^22] | Annoncé le 18 septembre 2026[^22] | 2026-12-05 |
| **Confidential Server** et **Confidential Kubernetes** | STACKIT, Allemagne | Serveurs et grappes Kubernetes confidentiels[^23] | Au catalogue | 2026-12-05 |
| **Buckypaper** et **Garnet** | enclaive, Allemagne | Un logiciel pour lancer des machines virtuelles confidentielles (AMD SEV-SNP, Intel TDX) chez l'hébergeur de votre choix, et une plateforme d'IA sur cartes NVIDIA en mode confidentiel ; les clés ne sont remises qu'après attestation[^30] | Au catalogue. Pour les modèles externes, la plateforme masque les données sensibles avant l'envoi : ce n'est pas une enclave[^30] | 2026-12-05 |
| **Confidential VM** | Eviden (groupe Atos) | Une machine virtuelle confidentielle (AMD SEV-SNP, Intel TDX) dont l'intégrité est contrôlée par comparaison à un état de référence ; le site de Cosmian renvoie désormais à cette offre[^31] | Au catalogue ; la prise en charge des cartes graphiques confidentielles est évoquée sans détail[^31] | 2026-12-05 |
| **Confidential Computing** | T Cloud Public (Telekom), Allemagne | Des serveurs à processeurs Intel SGX ; les applications doivent être préparées pour SGX, et la page ne mentionne pas de carte graphique[^32] | Au catalogue | 2026-12-05 |

**La combinaison que décrit l'ANSSI.** Sa note recommande le calcul confidentiel sur du matériel dédié[^1]. Sur le papier, cela donne un serveur dédié dans un périmètre qualifié, sur lequel vous lancez votre propre machine virtuelle confidentielle et vérifiez son attestation. Aucune offre de ce type n'a été trouvée à cette date. OCCAM en est la pièce la plus proche, sans carte graphique ouverte aux clients et hors de l'offre qualifiée d'OVHcloud pour l'instant.

---

## 🤝 Assistants prêts à l'emploi

Aucun assistant n'est nommé dans une décision de qualification lue pour cette page[^3]. Ce que disent leurs éditeurs :

| Assistant | Ce que dit l'éditeur ou la presse | Ce qui reste à établir | Vérifié le |
| :-- | :-- | :-- | :-- |
| **AI Studio et Le Chat** de Mistral, chez Outscale | Proposés sur huit cartes H200 dans la région « Cloud secteur public », prix sur demande[^7] | Le périmètre exact couvert par la décision d'Outscale | 2026-12-05 |
| **Live Intelligence Trust**, Orange Business | D'après la presse, qui décrit le catalogue de la centrale d'achat hospitalière Resah : un modèle de LightOn, opéré sur Cloud Avenue en France[^24] | S'il s'agit de l'offre qualifiée Cloud Avenue SecNum ou de l'offre ordinaire | 2026-12-05 |
| **Avocat+**, Conseil national des barreaux | Modèles opérés sur une infrastructure hébergée en France ; les documents déposés ne servent pas à entraîner les modèles[^25] | Aucune qualification n'est revendiquée : la garantie est contractuelle | 2026-12-05 |
| **Wimi**, suite collaborative qualifiée | L'IA a été laissée hors du périmètre qualifié et devrait y entrer lors d'un audit ultérieur, d'après la presse spécialisée du 25 mai 2026[^26] | La date d'entrée de l'IA dans le périmètre | 2026-12-05 |

Devant un assistant présenté comme « souverain » ou « hébergé sur SecNumCloud », demandez le nom de l'hébergeur, le numéro de la décision de qualification et le nom du service qualifié. Si l'assistant n'est pas dans le service nommé, c'est l'infrastructure qui est qualifiée, pas lui.

---

## 🎭 Ce qui y ressemble sans en être

- **« Sur une infrastructure qualifiée » ne veut pas dire « service qualifié ».** C'est le cas de toutes les lignes du premier tableau.
- **« En cours de qualification » ne vaut pas qualification.** Un projet peut être suspendu, et il est alors retiré de la liste de l'ANSSI[^4].
- **« Confidentiel », « privé » ou « chiffré » ne veut pas dire « vérifié par vous ».** Les quatre questions à poser sont dans [[07-confidentialite/confidential-inference|Inférence confidentielle]], section « Les faux amis ».
- **Les API « sans conservation » des hébergeurs européens** offrent une garantie contractuelle : voir [[07-confidentialite/local-agent-remote-model|Agent chez soi, modèle par API]].

---

## ✍️ Proposer ou corriger une offre

Cette liste vieillit vite. Si une offre manque, a changé ou est mal décrite, ouvrez un ticket sur le [dépôt GitHub du guide](https://github.com/DamienBecherini/ia-on-prem-vault/issues) avec :

1. le nom de l'offre et de la société ;
2. le lien vers la preuve : le texte de la décision de qualification, ou la documentation qui explique comment le client vérifie l'enclave ;
3. la date à laquelle vous avez lu cette preuve.

Une offre entre dans un tableau quand sa preuve est publique et a pu être relue. Une annonce sans preuve consultable est signalée à part.

---

## 🔗 Voir aussi

- [[07-confidentialite/contract-vs-technical-guarantees|⚖️ Contrat, qualification, technique]] — ce que vaut chaque garantie, menace par menace
- [[07-confidentialite/confidential-inference|🛡️ Inférence confidentielle]] — le principe de l'enclave, ses limites, les faux amis
- [[07-confidentialite/local-agent-remote-model|🧭 Agent chez soi, modèle par API]] — où placer l'agent, les API sans conservation
- Private Inference Observatory — un registre indépendant qui compare, fournisseur par fournisseur, les preuves d'attestation des services en enclave[^27]
- Le catalogue de l'ANSSI — la liste officielle des services qualifiés[^2]
- Le panorama de la DINUM — environ 100 solutions d'IA sélectionnées pour les administrations publiques[^28]

[^1]: ANSSI, *Technical Position Paper on Confidential Computing*, version 1.0, publié le 17 octobre 2025, lu le 2026-12-05. <https://messervices.cyber.gouv.fr/guides/en-technical-position-paper-confidential-computing>
[^2]: ANSSI, *Catalogue des produits et services certifiés, qualifiés et agréés*, édition de décembre 2026, mise à jour du 2026-12-03, lu le 2026-12-05. <https://messervices.cyber.gouv.fr/visas/catalogue-produits-services-profils-de-protection-sites-certifies-qualifies-agrees-anssi.pdf>
[^3]: ANSSI, décisions de qualification n° 3389 (Cloud Temple, 31 juillet 2026), n° 4310 (Outscale, 24 novembre 2026), n° 4111, n° 3395 (NumSpot, 31 juillet 2026), n° 3393 (OVH, SNC Cloud Platform, 31 juillet 2026) et n° 2057 (S3NS, 17 décembre 2025), lues le 2026-12-05. <https://messervices.cyber.gouv.fr/visas/2026_3389_np.pdf> · <https://messervices.cyber.gouv.fr/visas/2026_4310_np.pdf> · <https://messervices.cyber.gouv.fr/visas/2026_4111_np.pdf> · <https://messervices.cyber.gouv.fr/visas/2026_3395_np.pdf> · <https://messervices.cyber.gouv.fr/visas/2026_3393_np.pdf> · <https://messervices.cyber.gouv.fr/visas/2025_2057_np.pdf>
[^4]: ANSSI, *Prestataires de services d'informatique en nuage (SecNumCloud)*, liste des prestataires en cours de qualification, lue le 2026-12-05. <https://cyber.gouv.fr/secnumcloud>
[^5]: Cloud Temple, *Large Language Model as a Service (LLMaaS)* et documentation *LLMaaS — Concepts*, lus le 2026-12-05. <https://www.cloud-temple.com/en/products/large-language-model-as-a-service-llmaas/> · <https://docs.cloud-temple.com/en/llmaas/concepts>
[^6]: Cloud Temple, *Our public rates* (prix hors taxes), relevé le 2026-12-05. <https://www.cloud-temple.com/en/our-public-rates/>
[^7]: Outscale, *Pricing* (prix hors taxes, colonne « Cloud secteur public (cloudgouv-eu-west-1) ») et documentation *Subscribing to a Mistral LLM Service and Deploying it*, relevés le 2026-12-05. <https://en.outscale.com/pricing/> · <https://docs.outscale.com/en/userguide/Subscribing-to-a-Mistral-LLM-Service-and-Deploying-it.html>
[^8]: OVHcloud, *Bare Metal SecNumCloud*, lu le 2026-12-05. <https://www.ovhcloud.com/en/bare-metal/secnumcloud/>
[^9]: Orange, communiqué *New SecNumCloud qualification: Orange Business expands its trusted cloud portfolio for critical applications and AI*, 7 octobre 2026, et Orange Business, *Cloud Avenue & SecNumCloud*, lus le 2026-12-05. <https://www.orange.com/en/press-release/new-secnumcloud-qualification-orange-business-expands-its-trusted-cloud-portfolio-for-critical-applications-and-ai-505984> · <https://www.orange-business.com/fr/solutions/cloud-avenue-secnumcloud>
[^10]: S3NS, *PREMI3NS, the Trusted Cloud by S3NS*, liste des services, lue le 2026-12-05. <https://www.s3ns.io/en/offers/premi3ns-trusted-cloud>
[^11]: Le Monde Informatique, *Mistral AI s'allie à NumSpot pour proposer une IA hébergée en France*, 16 septembre 2026. <https://www.lemondeinformatique.fr/actualites/lire-mistral-ai-s-allie-a-numspot-pour-proposer-une-ia-hebergee-en-france-100789.html>
[^12]: Edgeless Systems, *Privatemode — Pricing* (prix hors TVA) et *Models overview*, relevés le 2026-12-15 ; *Data Processing Agreement*, mise à jour du 24 juillet 2026, lu le 2026-12-15. <https://www.privatemode.ai/pricing> · <https://docs.privatemode.ai/models/overview> · <https://www.privatemode.ai/dpa>
[^13]: Prem AI, *Models and pricing* et *Trust and compliance*, relevés le 2026-12-15. <https://docs.prem.io/models-and-pricing> · <https://docs.prem.io/trust-and-compliance>
[^14]: Tinfoil, *Pricing*, relevé le 2026-12-15. <https://tinfoil.sh/pricing>
[^15]: Cohere, documentation *Model Vault Encrypted*, lue le 2026-12-15. <https://docs.cohere.com/docs/model-vault/encrypted> · <https://docs.cohere.com/docs/model-vault/encrypted/supported-models> · <https://docs.cohere.com/docs/model-vault/encrypted/faq>
[^16]: NEAR AI, *Private inference*, *Available Models* et *Move from Direct to Gateway*, lus le 2026-12-15. <https://docs.near.ai/cloud/private-inference/> · <https://docs.near.ai/cloud/models> · <https://docs.near.ai/cloud/guides/direct-to-gateway>
[^17]: Phala, *Confidential AI API*, lu le 2026-12-15. <https://docs.phala.com/phala-cloud/confidential-ai/confidential-model/confidential-ai-api>
[^18]: Venice, *TEE and E2EE models*, lu le 2026-12-15. <https://docs.venice.ai/guides/features/tee-e2ee-models>
[^19]: Channel Insider, *OpenAI Begins Alpha Testing Private Inference to Protect Data During AI Processing*, 26 novembre 2026. <https://www.channelinsider.com/enterprise/news-openai-private-inference-alpha-msp/>
[^20]: OVHcloud Labs, *Confidential computing — Attestation Service (OCCAM)*, lu le 2026-12-05. <https://labs.ovhcloud.com/en/confidential-computing-occam/>
[^21]: Google Cloud, *Verifiable, private AI: Google Cloud expands Confidential Computing frontiers*, 24 juin 2026. <https://cloud.google.com/blog/products/identity-security/verifiable-trust-in-the-ai-era-whats-new-in-confidential-computing>
[^22]: IONOS, communiqué *Zero Trust für sensible Workloads: IONOS Cloud startet Confidential Computing*, 18 septembre 2026. <https://www.ionos.de/newsroom/news/zero-trust-fuer-sensible-workloads-ionos-cloud-startet-confidential-computing/>
[^23]: STACKIT, *Confidential*, lu le 2026-12-05. <https://stackit.com/en/products/confidential>
[^24]: ActuIA, *IA générative à l'hôpital : le Resah attribue deux marchés plafonnés à 100 millions d'euros*, 17 septembre 2026. <https://www.actuia.com/actualite/ia-generative-a-lhopital-le-resah-attribue-deux-marches-plafonnes-a-100-millions-deuros/>
[^25]: Conseil national des barreaux, *Avocat+ : Votre exercice augmenté, en toute souveraineté*, 23 octobre 2026. <https://cnb.avocat.fr/actualite/avocat-votre-exercice-augmente-en-toute-souverainete>
[^26]: Le Monde Informatique, *La plateforme Wimi qualifiée SecNumCloud*, mis à jour le 25 mai 2026. <https://www.lemondeinformatique.fr/actualites/lire-la-plateforme-wimi-qualifiee-secnumcloud-maj-100240.html>
[^27]: *Private Inference Observatory*, dépôt `amiller/awesome-private-inference` (analyses sous licence CC-BY 4.0), lu le 2026-12-05. <https://amiller.github.io/awesome-private-inference/>
[^28]: DINUM, *Panorama des solutions IA sur étagère pour les administrations publiques*, lu le 2026-12-05. <https://ia.numerique.gouv.fr/ressources/panorama-des-solutions-ia-sur-etagere-pour-les-administrations-publiques/>
[^29]: Maple, *Proof*, *Maple Proxy*, *Pricing* et *Terms*, lus le 2026-12-15. <https://maple.ai/proof> · <https://maple.ai/proxy-api> · <https://maple.ai/pricing> · <https://maple.ai/terms>
[^30]: enclaive, *Buckypaper* et *Garnet*, lus le 2026-12-05. <https://www.enclaive.io/platform/buckypaper> · <https://www.enclaive.io/platform/garnet>
[^31]: Eviden, *Confidential VM*, lu le 2026-12-05. <https://eviden.com/en/products/cybersecurity/data-protection/pet/confidential-vm>
[^32]: T Cloud Public, *Confidential Computing*, lu le 2026-12-05. <https://www.t-cloud-public.com/en/data-security-gdpr-cloud/confidential-computing>
[^33]: Cohere, *Pricing*, section *Model Vault*, relevé le 2026-12-15. <https://cohere.com/pricing>
[^34]: NEAR AI, *Models* (prix et niveaux de confidentialité) et *Privacy Policy*, relevés le 2026-12-15. <https://near.ai/models> · <https://near.ai/privacy-policy>
[^35]: Phala, *Pricing*, catalogue de l'API (champ `providers`), *Trust Center* et *Terms*, relevés le 2026-12-15. <https://phala.com/pricing> · <https://inference.phala.com/v1/models> · <https://phala.com/trust> · <https://phala.com/terms>
[^36]: Venice, *API Pricing* et *Terms of Service*, relevés le 2026-12-15. <https://docs.venice.ai/pricing> · <https://venice.ai/legal/tos>
[^37]: Edgeless Systems, *Privatemode — Security*, lu le 2026-12-15. <https://www.privatemode.ai/security-and-encryption>
[^38]: Tinfoil, *Security & Privacy FAQ*, lu le 2026-12-15. <https://tinfoil.sh/security-and-privacy-faq>

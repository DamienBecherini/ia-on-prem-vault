---
title: "⚖️ Contrat, qualification, technique : ce que vaut une garantie"
description: "Ce qu'un contrat, une qualification SecNumCloud, une enclave matérielle et une machine à soi empêchent vraiment, menace par menace, quand une entreprise confie des données sensibles à un hébergeur et à une IA."
sidebar:
  order: 4
last_modified: "2026-12-16"
prices_valid_as_of: "2026-12"
prerequisites:
  - "07-confidentialite/sovereignty-and-privacy"
  - "00-lexique/zero-data-retention"
last_verified: "2026-12-16"
verified_by: "Fable 5.2"
verified_hitl: true
---

> [!tip] En bref
> Quand un hébergeur dit que vos données sont protégées, il peut vouloir dire quatre choses très différentes : il promet de ne pas les lire, aucun État étranger ne peut le forcer à les donner, un organisme vérifie sa façon de travailler, ou le matériel et le chiffrement l'empêchent de les lire. Seule la dernière dresse un obstacle technique, et elle a ses propres limites quand la machine reste chez lui. Les trois autres rendent l'abus plus rare, plus risqué et plus coûteux pour lui, sans le rendre impossible. Cette page aide à choisir le niveau qui correspond à ce que vous avez à perdre.

La page [[07-confidentialite/sovereignty-and-privacy|Souveraineté & Confidentialité]] aide à choisir un niveau de protection. Celle-ci répond à la question qui vient juste après : que vaut la garantie de chaque niveau, et contre qui ?

---

## 🧱 Quatre garanties qui ne se valent pas

| Garantie | Ce que dit l'hébergeur | Ce qui la fait tenir | Exemples |
| :-- | :-- | :-- | :-- |
| **Contractuelle** | « Nous ne lirons pas vos données, nous ne les garderons pas. » | Sa responsabilité, si l'abus est découvert | Clause [[00-lexique/zero-data-retention\|ZDR]], accord de sous-traitance RGPD |
| **Juridique** | « Aucun État étranger ne peut nous obliger à les livrer. » | Le droit qui s'applique à la société et à ses actionnaires | Société européenne sans contrôle hors Union européenne |
| **Organisationnelle contrôlée** | « Un tiers vérifie nos procédures. » | Des audits, et la perte du label en cas de manquement | SecNumCloud, HDS (hébergement de données de santé), ISO 27001 |
| **Technique** | « Nous ne pouvons pas les lire. » | Le matériel et le chiffrement | [[00-lexique/confidential-computing\|Calcul confidentiel]], machine à soi |

Les trois premières se cumulent : une qualification SecNumCloud réunit un contrat encadré, une protection juridique et un contrôle par audit. Aucune des trois ne retire à l'hébergeur la possibilité matérielle de lire ce qui tourne sur ses machines.

---

## 🏛️ SecNumCloud : ce que la qualification contient

SecNumCloud est un référentiel de l'ANSSI, l'agence française de cybersécurité. La version en vigueur est la 3.2, du 8 mars 2022[^1]. Quatre points fixent sa portée :

- **Elle porte sur un service, pas sur une entreprise.** Un hébergeur qualifié pour une offre ne peut pas s'en prévaloir pour ses autres offres[^1]. Un serveur à carte graphique ou un modèle de langage vendu « en service » n'est couvert que s'il figure dans le périmètre de la décision.
- **Elle dure trois ans**, sous réserve du respect des engagements pris[^3]. Une décision peut être remplacée en cours de route sans que sa date de fin change : celle de Cloud Temple, prise le 30 mai 2025 et remplacée le 31 juillet 2026, reste valable jusqu'au 30 mai 2028[^17].
- **Elle est contrôlée chaque année** par un auditeur qualifié, sur un échantillon de l'infrastructure. C'est l'hébergeur qui inscrit cet audit à son propre programme d'audit (exigence 18.2.1)[^1].
- **Le client peut résilier sans pénalité** si la qualification est perdue (exigence 19.1.g)[^1].

### Ce que le référentiel exige

| Sujet | Exigence | Réf. |
| :-- | :-- | :-- |
| Accès de l'hébergeur aux données pour le support | Seulement après consentement explicite du client ; actions journalisées comme des actions d'administration ; accès retiré à la fin de l'intervention. Si le technicien est hors de l'Union, il passe par une passerelle sécurisée et il est supervisé en temps réel | 9.7.d |
| Personnel | Vérification des antécédents, renforcée pour les administrateurs capables d'agir sans laisser de traces techniques | 7.1 |
| Journaux | Conservés six mois au minimum ; fournis au client sur demande pour ce qui le concerne | 12.6 |
| Localisation | Données stockées et traitées dans l'Union européenne ; administration et supervision depuis l'Union. Le support aux clients peut en revanche être assuré depuis un pays hors de l'Union, pour une liste d'opérations documentée et contrôlée depuis l'Union | 19.2 |
| Usage des données | Le contrat interdit à l'hébergeur de disposer des données du client | 19.1.k |
| Chiffrement au repos | Empêche de récupérer les données sur un disque retiré ou une ressource réattribuée | 10.1 |

### La protection contre les lois non européennes

C'est l'apport propre de la version 3.2 (chapitre 19.6)[^1] :

- le siège, l'administration centrale et le principal établissement de l'hébergeur sont dans un État membre de l'Union européenne ;
- des entités dont le siège est hors de l'Union ne détiennent pas plus de **24 % du capital et des droits de vote chacune, ni plus de 39 % ensemble**, et ne peuvent ni disposer d'un droit de veto ni désigner la majorité des dirigeants ;
- un fournisseur ou sous-traitant non européen, ou contrôlé par une société non européenne, ne doit pas avoir la **possibilité technique** d'obtenir les données, journaux et identités d'administrateurs compris.

C'est ce qui permet à une offre bâtie sur une technologie américaine exploitée par une société française d'être qualifiée : la décision de l'ANSSI pour le « Cloud de confiance S3NS » (technologie Google Cloud, alliance avec Thales[^4]) atteste « une protection vis-à-vis du droit extra-européen »[^3]. Cette protection repose sur une organisation vérifiée par audit, pas sur une preuve technique.

### Ce que le référentiel dit lui-même ne pas garantir

Le chapitre 3.3.2 du référentiel l'écrit sans détour[^1] :

> « […] ce référentiel repose sur un objectif de protection des données du commanditaire, mais n'apporte pas de garanties techniques fortes contre un accès du prestataire aux données traitées sur le système d'information du service, uniquement des engagements contractuels. Les commanditaires souhaitant assurer la protection, sur le plan technique, de leurs données contre un accès par le prestataire, devront par conséquent mettre en œuvre des moyens complémentaires de chiffrement, sous leur maîtrise, de leurs données. »

Trois conséquences pratiques :

- le chiffrement exigé protège d'un disque volé, pas de l'hébergeur, qui gère la clé ;
- le référentiel n'impose aucun [[00-lexique/confidential-computing|calcul confidentiel]] ;
- il encadre l'infrastructure, pas ce qu'un service d'IA fait des requêtes (conservation, réutilisation) si ce service n'est pas dans le périmètre qualifié.

Le directeur général de l'ANSSI l'a redit sous serment à l'Assemblée nationale, le 30 avril 2026 : « SecNumCloud ne garantit pas la protection des données contre l'opérateur de cloud, mais par celui-ci contre des tiers, et impose qu'il soit européen. »[^15]

Le même chapitre du référentiel rappelle que la virtualisation « ne doit pas être considérée comme un mécanisme de cloisonnement équivalent à une séparation physique »[^1]. Une machine virtuelle peut partager son serveur avec celles d'autres clients. Si ce voisinage vous gêne, demandez un serveur dédié, et vérifiez qu'il est dans le périmètre qualifié.

### Les offres qualifiées utiles à l'IA

Au catalogue de l'ANSSI mis à jour le 14 décembre 2026, quinze prestataires ont au moins un service qualifié[^2]. Pour louer de l'infrastructure : OVHcloud (Bare Metal Pod, SNC Cloud Platform), Outscale, Cloud Temple, NumSpot, S3NS, Orange Business, Worldline, Free Pro, Cegedim, Ecritel et Magellan. Scaleway et Bleu (technologie Microsoft) n'y figurent pas à cette date : l'ANSSI les range parmi les qualifications en cours[^16]. « En cours » n'est pas « qualifié » : rien ne garantit l'issue ni la date.

Aucune ligne du catalogue ne nomme une carte graphique ou un modèle de langage : demandez à l'hébergeur le texte de sa décision de qualification et vérifiez que le service qui vous intéresse y est.

Les offres une par une, avec ce que chaque décision couvre, les prix publics (dont la grille de Cloud Temple) et la date de vérification, sont dans [[07-confidentialite/confidential-ai-offers|Offres d'IA à confidentialité renforcée]].

---

## 🌍 Les lois qui obligent un hébergeur à livrer des données

Le Cloud Act américain de 2018 oblige tout fournisseur soumis au droit des États-Unis à remettre les données qu'il a « en sa possession, sous sa garde ou sous son contrôle », qu'elles soient situées aux États-Unis ou ailleurs[^5]. Louer un serveur à Paris auprès d'une société américaine ne change donc pas le droit qui s'applique.

Le 10 juin 2025, devant une commission d'enquête du Sénat, le directeur des affaires publiques et juridiques de Microsoft France s'est vu demander s'il pouvait garantir, sous serment, que les données des citoyens français confiées à Microsoft par l'intermédiaire de l'Ugap, la centrale d'achat public, ne seraient jamais transmises sur injonction du gouvernement américain sans l'accord des autorités françaises. Sa réponse : « Non, je ne peux pas le garantir, mais, encore une fois, cela ne s'est encore jamais produit. »[^6]

Les chiffres publiés par Microsoft donnent la mesure du risque, dans les deux sens. Au second semestre 2025, 190 demandes de forces de l'ordre dans le monde ont visé des comptes d'entreprise ; 45 ont conduit à remettre du contenu, dont 31 pour des autorités américaines. Aucune n'a porté sur du contenu stocké dans Azure, le cloud de Microsoft. Trois de ces clients n'étaient pas américains et leurs données étaient stockées hors des États-Unis, dont un client situé dans l'Union européenne ou dans l'Association européenne de libre-échange[^7]. C'est rare, et ce n'est pas nul. Ces chiffres ne comptent pas les demandes faites au titre de la sécurité nationale.

Deux limites à garder en tête :

- **Un contrat ne lie pas un État.** Aucune clause ne dispense un hébergeur d'obéir à la loi dont il relève.
- **SecNumCloud ne vise que le droit non européen.** Une réquisition régulière d'un juge français s'impose à un hébergeur qualifié comme à vous.

### L'autre risque : la coupure du service

Une loi étrangère peut aussi forcer un fournisseur à **couper** son service, par exemple au titre du contrôle des exportations[^15]. Chiffrer n'y change rien : vos données restent secrètes, mais vous n'y avez plus accès. Le directeur général de l'ANSSI le dit ainsi : « le chiffrement ne protège pas du Cloud Act et encore moins d'un *kill switch* »[^15].

SecNumCloud réduit ce risque. Un fournisseur non européen qui participe au service doit laisser à l'hébergeur une « autonomie d'exploitation continue », sauf s'il est lui-même qualifié : l'hébergeur doit pouvoir maintenir le service par ses propres moyens, ou avec des prestations que proposent au moins deux autres sociétés (exigence 19.6.d)[^1]. Restent les mises à jour : en être privé longtemps poserait « un problème majeur, quel que soit le modèle de cloud », car la sécurité se dégrade vite[^15].

Chez vous, un modèle à poids ouverts déjà téléchargé continue de fonctionner sans l'accord de personne. Ses logiciels, eux, ont besoin de mises à jour comme les autres.

---

## 🕵️ « Et s'il lit sans que je le sache ? »

L'objection revient souvent : si le vol d'une information ne peut pas être prouvé, rien ne dit qu'elle n'a pas servi, au moment qui compte, à un concurrent ou à une opération de bourse. Elle est fondée, et le référentiel la confirme : contre un accès de l'hébergeur, il n'offre que des engagements.

Ce que ces engagements changent réellement :

1. **Qui peut exiger vos données en silence.** Un hébergeur européen qui n'est pas contrôlé hors de l'Union est bien moins exposé à l'ordre étranger que le représentant de Microsoft ne pouvait pas exclure. Le risque qui reste tient à ses fournisseurs non européens, et c'est ce que la qualification vérifie.
2. **Le nombre de personnes qui peuvent y accéder, et la trace qu'elles laissent.** Consentement préalable, administrateurs vérifiés, actions journalisées : la curiosité et la négligence, qui sont les cas courants, deviennent rares et visibles.
3. **Le prix de l'abus pour l'hébergeur.** Perte de la qualification, résiliation sans pénalité, responsabilité civile, poursuites pénales contre les personnes. Le risque existe : un ancien employé de Twitter a été condamné en décembre 2022 à 42 mois de prison pour avoir transmis des informations de comptes à un État étranger contre rémunération[^8].
4. **La preuve que vous pouvez montrer** à un client, à un acheteur public ou à un régulateur.

Ce qu'ils ne changent pas :

- **Les journaux sont produits par celui que vous voulez contrôler.** Le référentiel définit lui-même les administrateurs à privilèges élevés comme ceux qui peuvent agir sans traces techniques, ou les altérer (exigence 7.1.b)[^1]. Il y répond par des vérifications et des engagements : une réponse humaine à un angle mort technique.
- **Un hébergeur peut être piraté sans le savoir.** L'enquête officielle américaine sur l'intrusion de 2023 dans la messagerie en ligne de Microsoft conclut qu'elle était évitable, et que Microsoft ignorait encore comment la clé de signature avait été volée[^9].
- **La loi ne vous préviendra pas toujours.** L'obligation de notifier une fuite sous 72 heures ne vaut que pour les données personnelles (RGPD, article 33)[^10]. Pour un secret d'affaires, un dossier d'acquisition ou une stratégie de prix, seule une clause de votre contrat peut imposer à l'hébergeur de vous avertir.

Autrement dit, face à une exploitation délibérée par l'hébergeur ou par l'un de ses administrateurs, le contrat et la qualification **dissuadent, sans empêcher ni prouver**. Pour les données dont l'exploitation serait grave, la seule réponse solide est de ne pas les confier en clair à un tiers.

---

## 🎯 Menace par menace

| Menace | Contrat seul | SecNumCloud | Enclave matérielle | Machine à soi |
| :-- | :-- | :-- | :-- | :-- |
| Administrateur curieux ou négligent | Dissuade | **Réduit** (accès encadré et journalisé) | **Empêche** l'accès par logiciel | Sans objet : le risque devient interne |
| Ordre d'un État non européen | N'empêche rien ; peut prévoir que l'hébergeur vous prévienne, si la loi le lui permet | **Réduit fortement** | Réduit : l'hébergeur ne peut remettre que ce qu'il peut lire. Reste l'ordre adressé à celui qui détient la clé ou qui publie le logiciel de l'enclave | **Réduit** : c'est à vous que la demande serait adressée |
| Coupure du service imposée de l'étranger | N'empêche rien | **Réduit** (autonomie d'exploitation) | Aucun effet : l'enclave protège le secret, pas la disponibilité | **Réduit** : le modèle déjà installé continue de tourner |
| Réquisition française ou européenne | Aucun effet | Aucun effet | Limite ce que l'hébergeur peut remettre | Vous êtes saisi directement |
| Sous-traitant inconnu de vous | Interdit sans votre autorisation écrite (elle peut être générale), pour les données personnelles (RGPD, article 28)[^10] | **Réduit** : tiers identifiés dans le contrat (19.1.b) ; pas d'accès technique pour un tiers non européen (19.6.c)[^1] | Réduit : le sous-traitant ne lit pas par logiciel, mais peut avoir accès au matériel | Pas d'hébergeur ; reste le prestataire qui entretient votre machine |
| Piratage de l'hébergeur | Répare après coup | **Réduit** (durcissement, audits) | Réduit pour les données en cours de traitement | Toute la défense repose sur vous |
| Exploitation délibérée par l'hébergeur | Dissuade | Dissuade | **Réduit fortement** : bloque la lecture par logiciel ; ne suffit pas face à des attaques ciblées (accès physique, micrologiciel) | **Empêche** : il n'y a pas d'hébergeur |
| Conservation ou réutilisation par le service d'IA | À écrire dans le contrat | Non couvert hors périmètre | Réduit pendant le traitement | **Maîtrisé** : modèle et journaux locaux |

L'ANSSI a publié sa position sur le calcul confidentiel le 17 octobre 2025 : il n'est pas assez sûr face à un administrateur hostile qui mènerait des attaques ciblées et actives, et il ne suffit pas, à lui seul, à satisfaire les exigences du chapitre 19.6[^14]. L'enclave et la qualification se complètent donc ; aucune ne remplace l'autre. Les limites de l'enclave matérielle sont détaillées dans [[07-confidentialite/confidential-inference|Inférence confidentielle]].

---

## 🏢 À quoi sert une qualification pour une société privée

- **Accéder à certains marchés.** L'obligation légale vise l'État, ses opérateurs et certains groupements d'intérêt public (voir [[07-confidentialite/sovereignty-and-privacy|Souveraineté & Confidentialité]]). Une entreprise privée y vient par ses clients : acheteur public, donneur d'ordre, secteur de la santé.
- **Écarter le risque d'un ordre étranger.** C'est le seul des quatre apports qu'un contrat ordinaire ne peut pas donner.
- **Démontrer sa diligence.** Le RGPD demande de ne choisir que des sous-traitants qui présentent des garanties suffisantes (article 28)[^10] : un hébergeur audité aide à le montrer après un incident. Cela ne transfère pas la responsabilité : le Barreau de Paris rappelle que « l'avocat demeure responsable des données, y compris lorsqu'elles sont traitées par des prestataires tiers », et que le chiffrement ne fait pas obstacle aux obligations légales de communication qui pèsent sur un prestataire[^11].
- **Ne pas confondre avec HDS.** Les données de santé doivent être stockées dans l'Espace économique européen : c'est une exigence du référentiel HDS et, depuis septembre 2026, du code de la santé publique. L'hébergeur doit aussi indiquer dans le contrat les lois non européennes qui peuvent l'obliger à donner accès aux données[^18]. Rien ne lui impose d'y échapper : un hébergeur certifié HDS peut relever du Cloud Act, à condition de le déclarer[^12]. Il doit rendre publics ces risques d'accès et les transferts hors d'Europe[^18], et seule une activité qualifiée SecNumCloud 3.2 peut déclarer qu'il n'existe aucun risque d'accès imposé par la loi d'un pays tiers[^13].

---

## ✅ Que retenir

- Une qualification est une bonne réponse à quatre risques : l'ordre étranger, la coupure décidée à l'étranger, la négligence, la sous-traitance en cascade. Ce n'est pas une réponse à un hébergeur qui voudrait vous nuire.
- Posez la question par donnée, pas par outil : qu'arrive-t-il si ce document est lu par un tiers sans que vous le sachiez ? Si la réponse est « rien de grave », un engagement contractuel suffit. Si elle est « nous perdons le marché », il faut une garantie technique.
- Les garanties techniques existent sans acheter un serveur de calcul : voir [[07-confidentialite/local-agent-remote-model|Agent chez soi, modèle par API]].

---

[^1]: ANSSI, *Prestataires de services d'informatique en nuage (SecNumCloud) — référentiel d'exigences*, version 3.2 du 8 mars 2022, lu le 2026-12-04. <https://cyber.gouv.fr/sites/default/files/document/secnumcloud-referentiel-exigences-v3.2.pdf>
[^2]: ANSSI, *Catalogue des produits et services certifiés, qualifiés et agréés*, édition de décembre 2026, mise à jour du 2026-12-14, lu le 2026-12-15. <https://messervices.cyber.gouv.fr/visas/catalogue-produits-services-profils-de-protection-sites-certifies-qualifies-agrees-anssi.pdf>
[^3]: ANSSI, décision de qualification n° 2057/ANSSI/SDE/NP du 17 décembre 2025, *Cloud de confiance S3NS* (validité de trois ans, « protection vis-à-vis du droit extra-européen »). <https://messervices.cyber.gouv.fr/visas/2025_2057_np.pdf>
[^4]: S3NS, page d'accueil (« S3NS s'appuie sur les technologies IaaS, PaaS et CaaS de Google Cloud », « alliance unique entre Thales et Google Cloud »), lue le 2026-12-16. <https://www.s3ns.io/>
[^5]: États-Unis, 18 U.S.C. § 2713, ajouté par le *CLOUD Act* (Pub. L. 115-141, 23 mars 2018). <https://www.govinfo.gov/link/uscode/18/2713>
[^6]: Sénat, commission d'enquête sur les coûts et les modalités effectifs de la commande publique, audition de MM. Anton Carniaux et Pierre Lagarde (Microsoft France), compte rendu du 10 juin 2025. <https://senat.fr/compte-rendu-commissions/20250609/ce_commande_publique.html>
[^7]: Microsoft, *Enterprise Disclosures to Law Enforcement*, juillet-décembre 2025. <https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/Microsoft-Enterprise-Demands-H2-2025.pdf>
[^8]: U.S. Department of Justice, *Former Twitter Employee Sentenced to 42 Months in Federal Prison for Acting as a Foreign Agent*, décembre 2022. <https://www.justice.gov/usao-ndca/pr/former-twitter-employee-sentenced-42-months-federal-prison-acting-foreign-agent>
[^9]: Cyber Safety Review Board, *Review of the Summer 2023 Microsoft Exchange Online Intrusion*, 20 mars 2024 (copie archivée du PDF publié par la CISA). <https://web.archive.org/web/20241230123728/https://www.cisa.gov/sites/default/files/2024-04/CSRB_Review_of_the_Summer_2023_MEO_Intrusion_Final_508c.pdf>
[^10]: CNIL, *Règlement européen sur la protection des données*, chapitre IV (articles 28, 32, 33 et 34). <https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre4>
[^11]: Ordre des avocats du Barreau de Paris, *Stratégie numérique de l'Ordre des avocats du Barreau de Paris — « Vers un barreau souverain »*, rapport du 7 mai 2026 présenté au Conseil de l'Ordre le 19 mai 2026 (pages 6 et 8), lu le 2026-12-04. <https://www.avocatparis.org/sites/bdp/files/2026-05/Rapport%20Vers%20un%20barreau%20souverain_Strat%C3%A9gie%20num%C3%A9rique%20du%20Barreau%20de%20Paris_2026.pdf>
[^12]: Projet d'arrêté approuvant le référentiel de certification des hébergeurs de données de santé (version 2), notification 2023/0682/FR à la Commission européenne, formulaire de notification : stockage dans l'Espace économique européen, information du client sur « une éventuelle sujétion à une réglementation extra-communautaire », et choix « de ne pas s'aligner, à date, sur les exigences en termes d'immunité extra-territoriale » de SecNumCloud 3.2 ; lu le 2026-12-16. <https://technical-regulation-information-system.ec.europa.eu/fr/notification/25159>
[^13]: Agence du numérique en santé, *Référentiel de certification Hébergeur de données de santé (HDS) — Exigences*, document de travail de la version 2.1, qui montre les écarts avec la version 2.0 approuvée par l'arrêté du 26 avril 2024 : exigences 28 (stockage) et 31 (information du public) ; lu le 2026-12-04. Aucun arrêté approuvant la version 2.1 n'était publié au Journal officiel le 2026-12-16. <https://esante.gouv.fr/produits-services/cybersecurite/hds>
[^14]: ANSSI, *Technical Position Paper on Confidential Computing*, version 1.0, publié le 17 octobre 2025, lu le 2026-12-05. <https://messervices.cyber.gouv.fr/guides/en-technical-position-paper-confidential-computing>
[^15]: Assemblée nationale, commission d'enquête sur les dépendances structurelles et les vulnérabilités systémiques dans le secteur du numérique, audition de M. Vincent Strubel, directeur général de l'ANSSI, compte rendu n° 35 du 30 avril 2026 (pages 4 et 8), lu le 2026-12-15. <https://www.assemblee-nationale.fr/dyn/17/comptes-rendus/cenum/l17cenum2526035_compte-rendu.pdf>
[^16]: ANSSI, *Prestataires de services d'informatique en nuage (SecNumCloud)*, liste des prestataires en cours de qualification, lue le 2026-12-05. <https://cyber.gouv.fr/secnumcloud>
[^17]: ANSSI, décision de qualification n° 3389/ANSSI/SDE/NP du 31 juillet 2026 (articles 4 et 5), lue le 2026-12-15. <https://messervices.cyber.gouv.fr/visas/2026_3389_np.pdf>
[^18]: Décret n° 2026-209 du 24 mars 2026 relatif à l'hébergement de données de santé à caractère personnel, article 1er, 2° et 3° (articles R. 1111-9-1 et R. 1111-11 du code de la santé publique, en vigueur six mois après la publication du 26 mars 2026), lu le 2026-12-16. <https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000053717250>

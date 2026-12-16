---
title: "🛡️ Inférence confidentielle : le modèle dans une enclave"
description: "Des services font tourner le modèle dans une enclave matérielle que le client vérifie avant d'envoyer ses données : principe, fournisseurs européens et non européens, faux amis et limites connues."
sidebar:
  order: 5
last_modified: "2026-12-16"
prices_valid_as_of: "2026-12"
freshness: volatile
prerequisites:
  - "07-confidentialite/contract-vs-technical-guarantees"
  - "00-lexique/confidential-computing"
---

> [!tip] En bref
> Certains services d'IA font tourner le modèle dans une zone du serveur que même leur propre personnel ne peut pas ouvrir. Avant d'envoyer quoi que ce soit, votre logiciel vérifie que cette zone est authentique et qu'elle exécute bien le programme annoncé. Vous obtenez ainsi une garantie technique sans acheter de serveur de calcul. Le choix est encore étroit, surtout en Europe, et la protection a des limites connues.

Une API d'IA ordinaire lit votre requête en clair : la promesse de ne pas la garder (clause [[00-lexique/zero-data-retention|ZDR]]) est un engagement, que vous ne pouvez pas contrôler. L'inférence confidentielle remplace cet engagement par une vérification.

---

## ⚙️ Le principe

```mermaid
sequenceDiagram
    participant C as Votre machine
    participant E as Enclave du fournisseur
    C->>E: Prouve qui tu es et ce que tu exécutes
    E-->>C: Rapport signé par le fabricant du processeur
    C->>C: Compare au programme publié
    C->>E: Requête chiffrée pour cette enclave seulement
    E-->>C: Réponse chiffrée
```

Trois briques, expliquées dans l'entrée [[00-lexique/confidential-computing|Calcul confidentiel]] :

1. **Une enclave matérielle.** Le processeur chiffre la mémoire de la machine virtuelle avec une clé que l'hébergeur ne détient pas. La carte graphique, qui exécute le modèle, fonctionne dans un mode équivalent.
2. **Une attestation.** L'enclave produit un rapport signé par le fabricant du processeur, qui décrit le logiciel chargé.
3. **Un client qui vérifie.** Votre logiciel compare ce rapport au programme publié par le fournisseur, puis chiffre la requête pour cette enclave seulement.

La troisième brique fait toute la différence : sans vérification de votre côté, l'enclave ne vous prouve rien.

### Ce que l'attestation prouve, et ce qu'elle ne prouve pas

| Elle prouve | Elle ne prouve pas |
| :-- | :-- |
| Le matériel est une enclave authentique | Que le programme publié est sans défaut ni porte dérobée |
| Le logiciel chargé est celui qui a été publié | Que le micrologiciel du serveur est à jour de ses correctifs |
| La clé de chiffrement appartient à cette enclave | Que personne ne peut intervenir physiquement sur le serveur |
| | La confidentialité des métadonnées : qui appelle, quand, quel modèle, quelle taille |
| | La sécurité de votre propre machine, qui voit tout en clair |

Vous faites donc toujours confiance à quelqu'un : aux fabricants de processeurs et de cartes graphiques, et à ceux qui relisent le code publié.

---

## 🇪🇺 Fournisseurs européens

Au 4 décembre 2026, un seul service européen réunit une enclave pour le processeur et pour la carte graphique, une vérification côté client, un code ouvert, des prix publics, une inscription sans passer par un commercial et un traitement exclusivement en Europe.

> [!warning] Prix et tarifs — validité
> Tarifs capturés en **2026-12**. Les prix des API varient fréquemment.
> Vérifiez les pages tarifaires officielles avant de construire un business case.

### Privatemode (Edgeless Systems, Allemagne)

| Critère | Constat |
| :-- | :-- |
| Conservation | « By design », le service ne stocke pas durablement les requêtes et les réponses[^1]. Les métadonnées (adresse IP, heure, clé d'API, volume) sont gardées jusqu'à 90 jours[^14] |
| Vérification | Un proxy installé chez vous vérifie l'attestation et chiffre ; le code de la base de confiance est publié[^2] |
| Modèles de discussion | GLM-5.3 et GLM-5.3-Flash (contexte d'un million de tokens), gpt-oss-120b (128 000 tokens)[^3] |
| Autres modèles | Embeddings (Qwen3-Embedding 4B), transcription (Voxtral Mini 3B, Whisper large-v3), lecture de documents en préversion[^3] |
| Agents | Tous les modèles de discussion gèrent l'[[00-lexique/appel-outils\|appel d'outils]], les sorties structurées et le streaming[^3] |
| API | Chemins au format d'OpenAI (`/v1/chat/completions`) et d'Anthropic (`/v1/messages`)[^3] |
| Formules | Crédit prépayé, sans engagement ni crédit offert ; formule Business à partir de 250 € par mois, convertis en crédit[^4] |

Hébergeurs et prix au million de tokens : [[07-confidentialite/confidential-ai-offers|tableau des offres]].

Trois réserves :

- **Le mode sans installation (« proxyless ») ne vérifie rien chez vous.** Privatemode l'écrit lui-même : vous vous fiez alors à sa politique de non-conservation, sans contrôle technique[^15]. Pour des données sensibles, passez par le proxy ou par la bibliothèque (SDK).
- L'attestation est vérifiée au démarrage du proxy et des serveurs, pas à chaque requête[^2].
- Les deux hébergeurs gardent l'accès physique aux machines, ce qui renvoie aux limites décrites plus bas.

### Les autres acteurs européens

- **Prem AI (Suisse)** propose une API en enclave avec vérification côté client ; lieux, modèles et prix sont dans le [[07-confidentialite/confidential-ai-offers|tableau des offres]]. La même plateforme vend aussi un mode « Zero Data Retention » sans enclave : choisissez le mode confidentiel explicitement[^5].
- **Les hébergeurs européens** (OVHcloud, Scaleway, IONOS, Infomaniak, STACKIT) vendent des API de modèles avec un engagement de non-conservation, et pour certains des machines virtuelles confidentielles à assembler soi-même. Aucun ne vend, à cette date, une API de modèles attestée côté client. Leurs engagements restent contractuels : voir [[07-confidentialite/contract-vs-technical-guarantees|Contrat, qualification, technique]].

---

## 🌐 Fournisseurs non européens

**Tinfoil** (États-Unis) vérifie l'attestation à chaque connexion par ses bibliothèques, avec une API au format d'OpenAI et l'appel d'outils[^6]. **NEAR AI Cloud** et **Phala Cloud** servent des modèles ouverts en enclave. Chez NEAR AI, un modèle propriétaire appelé à travers la passerelle du service n'est pas, lui, en enclave[^7] ; chez Phala, les bibliothèques standard ne vérifient rien d'elles-mêmes, il faut le vérificateur ou le proxy fournis[^8]. Lieux, prix et dates de vérification : [[07-confidentialite/confidential-ai-offers|tableau des offres]].

Une enclave limite ce que le fournisseur peut lire, pas le droit qui s'applique à lui. Un fournisseur américain reste soumis au Cloud Act : il ne peut pas livrer le contenu de vos requêtes s'il ne peut pas le lire, mais il peut livrer les métadonnées et les données de facturation.

Reste un risque que l'enclave ne supprime pas, quel que soit le pays du fournisseur : une mise à jour piégée, voulue par lui ou imposée par une autorité. L'attestation prouve que le logiciel chargé est celui qui a été publié, pas qu'il est honnête. Regardez donc comment votre logiciel accepte une nouvelle version. Le proxy de Privatemode adopte d'office celle que l'éditeur publie et note le changement dans un journal ; vous pouvez aussi le fixer à une version que vous avez fait relire, et il refuse alors toutes les autres[^16].

Les grands services d'IA n'offrent pas cette garantie à ce jour : ni Claude, ni les modèles d'OpenAI, ni ceux de Mistral ne sont proposés à tous dans une enclave que le client peut vérifier. Deux mouvements sont à suivre, détaillés dans le [[07-confidentialite/confidential-ai-offers|tableau des offres]] : OpenAI teste depuis le 25 novembre 2026 une « Private Inference » avec un petit groupe de clients[^12], et Cohere documente un mode chiffré de son service Model Vault, vérifié par un proxy installé chez le client, aux États-Unis seulement à cette date[^13]. Choisir le meilleur modèle du marché, c'est donc encore accepter une garantie contractuelle.

---

## 🎭 Les faux amis

Le mot « confidentiel » ou « privé » ne suffit pas. Quatre questions départagent :

1. **Le modèle tourne-t-il dans l'enclave**, ou seulement la passerelle qui reçoit votre requête ?
2. **Qui vérifie l'attestation ?** Si ce n'est pas un logiciel chez vous, personne ne la vérifie pour vous.
3. **Le code attesté est-il publié**, pour que quelqu'un puisse le relire ?
4. **La requête est-elle chiffrée de votre machine jusqu'à l'enclave**, ou déchiffrée en chemin ?

Un service qui répond « non » à l'une des quatre offre une garantie contractuelle, quel que soit son vocabulaire. C'est le cas des API « souveraines » ou « sans conservation » : utiles, mais d'une autre nature.

**Un exemple : Lumo, l'assistant de Proton.** D'après Proton, la requête est chiffrée de votre appareil jusqu'au serveur de calcul, qui l'oublie après avoir répondu, et vous seul pouvez déchiffrer l'historique enregistré. Mais ce serveur déchiffre la requête pour la traiter, et les deux pages où Proton décrit cette protection ne parlent ni d'enclave ni d'attestation[^17]. Pour cette étape, vous croyez Proton sur parole : la réponse à la question 2 est « personne ».

---

## 🧨 Les limites connues

Le calcul confidentiel n'est pas inviolable. Deux familles d'attaques publiées en 2025 et 2026 le montrent.

| Famille | Attaques publiées | Ce qu'il faut à l'attaquant | Réponse des fabricants |
| :-- | :-- | :-- | :-- |
| **Un montage électronique branché sur la mémoire** | Battering RAM (2025, mémoire DDR4), TEE.fail (octobre 2025, DDR5) et DDRop (septembre 2026, DDR5) | Un accès physique au serveur, même bref, et la maîtrise de ses logiciels. Le matériel coûte peu : moins de 50 $ pour Battering RAM, 159 $ pour DDRop, moins de 1 000 $ pour TEE.fail[^9][^18][^19] | Intel et AMD classent les attaques physiques hors du périmètre de protection de leurs enclaves[^10][^19] ; AMD ne prévoit pas de correctif contre DDRop[^20] |
| **Un hébergeur malveillant, par logiciel seul** (processeurs AMD) | Fabricked, BreakFAST, Staleus et Mior (2026)[^11] | La maîtrise des logiciels du serveur, donc la place de l'hébergeur ; aucun accès physique | Correctifs remis par AMD aux fabricants de serveurs, qui les distribuent[^21]. Pour Mior, rendue publique le 10 novembre 2026, une partie de la mise à jour n'était annoncée que pour décembre 2026[^22] |

Plusieurs de ces attaques falsifient l'attestation elle-même : DDRop et TEE.fail sur les processeurs Intel, BreakFAST et Mior sur les processeurs AMD[^9][^11][^19]. Une machine piégée peut alors se présenter comme authentique, et votre logiciel l'accepte. Ce sont des travaux de chercheurs, et ils visent des serveurs : votre ordinateur n'est pas concerné[^19].

Ce qu'il faut en tirer :

- **La menace change de visage, elle ne disparaît pas.** L'enclave écarte l'administrateur qui lit depuis son poste. Elle n'écarte pas une équipe qui interviendrait physiquement sur le serveur, ni un hébergeur qui laisserait un micrologiciel vulnérable.
- **Le choix de l'hébergeur physique compte toujours.** Une enclave chez un hébergeur européen qualifié cumulerait la garantie technique et la garantie juridique. Au 5 décembre 2026, aucune offre publique ne réunit les deux : voir [[07-confidentialite/confidential-ai-offers|Offres d'IA à confidentialité renforcée]].
- **« Corrigé par AMD » ne veut pas dire « installé chez votre hébergeur ».** La mise à jour passe par le fabricant du serveur, puis par l'hébergeur. Et l'attestation ne le montre pas toujours : pour Fabricked et BreakFAST, les bulletins d'AMD ne donnent aucune valeur à y contrôler ; pour Mior, ils en donnent une[^21][^22].
- **Demandez au fournisseur** quels correctifs sont appliqués, comment votre logiciel le vérifie, et ce qu'il oppose aux attaques physiques. Privatemode publie cette liste, attaque par attaque : les quatre attaques par logiciel y sont marquées corrigées. Contre les attaques physiques, son proxy n'accepte que les machines contrôlées à leur installation, ce qui écarte une machine piégée ailleurs, pas une intervention sur l'une d'elles[^16][^23]. Tinfoil reconnaît que ces attaques sont la menace la plus crédible, et inscrit la version du micrologiciel dans l'attestation que son logiciel contrôle[^24].

---

## ✅ Quand l'utiliser

- Vous traitez des données dont la lecture par un tiers serait grave, et vous n'avez ni le budget ni l'envie d'exploiter une machine de calcul.
- Un modèle ouvert suffit à la tâche : mesurez-le sur vos propres documents avant de vous engager (voir [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]]).
- Vous acceptez de faire confiance aux fabricants de processeurs plutôt qu'au personnel de l'hébergeur.

Pour l'assemblage complet, avec l'agent sur votre machine ou sur un serveur loué : [[07-confidentialite/local-agent-remote-model|Agent chez soi, modèle par API]].

---

## 🔗 Voir aussi

- [[07-confidentialite/contract-vs-technical-guarantees|⚖️ Contrat, qualification, technique]] — ce que vaut chaque garantie
- [[07-confidentialite/confidential-ai-offers|📇 Offres d'IA à confidentialité renforcée]] — qui vend quoi, avec la date de vérification
- [[07-confidentialite/sovereignty-and-privacy|🔒 Souveraineté & Confidentialité]] — le choix du niveau de protection
- [[00-lexique/confidential-computing|Calcul confidentiel]]
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]

[^1]: Edgeless Systems, *Privatemode — Data Processing Agreement*, mise à jour du 24 juillet 2026, lu le 2026-12-15. <https://www.privatemode.ai/dpa>
[^2]: Edgeless Systems, *Privatemode documentation — Attestation overview*, lu le 2026-12-15, et dépôt du code publié, lu le 2026-12-04. <https://docs.privatemode.ai/security/attestation/overview/> · <https://github.com/edgelesssys/privatemode-public>
[^3]: Edgeless Systems, *Privatemode documentation — Models overview*, lu le 2026-12-15. <https://docs.privatemode.ai/models/overview>
[^4]: Edgeless Systems, *Privatemode — Pricing* (prix hors TVA), relevé le 2026-12-15. <https://www.privatemode.ai/pricing>
[^5]: Prem AI, *Trust and compliance*, *Security model* et *Models and pricing*, lus le 2026-12-15. <https://docs.prem.io/trust-and-compliance> · <https://docs.prem.io/basics/learn-more/security-model> · <https://docs.prem.io/models-and-pricing>
[^6]: Tinfoil, *Pricing* et *Attestation architecture*, relevés le 2026-12-15. <https://tinfoil.sh/pricing> · <https://docs.tinfoil.sh/verification/attestation-architecture>
[^7]: NEAR AI, *Private inference* et *Available Models*, lus le 2026-12-15. <https://docs.near.ai/cloud/private-inference/> · <https://docs.near.ai/cloud/models>
[^8]: Phala, *Confidential AI API*, lu le 2026-12-15. <https://docs.phala.com/phala-cloud/confidential-ai/confidential-model/confidential-ai-api>
[^9]: BleepingComputer, *TEE.Fail attack breaks confidential computing on Intel, AMD, NVIDIA CPUs*, octobre 2025, et *TEE.fail*, site des auteurs (Georgia Tech, Purdue University), lu le 2026-12-15. <https://www.bleepingcomputer.com/news/security/teefail-attack-breaks-confidential-computing-on-intel-amd-nvidia-cpus/> · <https://tee.fail/>
[^10]: Intel, *Security announcement 2025-10-28-001*. <https://intel.com/content/www/us/en/security-center/announcement/intel-security-announcement-2025-10-28-001.html>
[^11]: ETH Zurich, *Interconnect Corruption Attacks (XCA)* : pages *Fabricked*, *BreakFAST*, *Staleus* et *Mior*, lues le 2026-12-15. <https://xca-attacks.github.io/>
[^12]: Channel Insider, *OpenAI Begins Alpha Testing Private Inference to Protect Data During AI Processing*, 26 novembre 2026. <https://www.channelinsider.com/enterprise/news-openai-private-inference-alpha-msp/>
[^13]: Cohere, documentation *Model Vault Encrypted* (présentation et questions fréquentes), lue le 2026-12-15. <https://docs.cohere.com/docs/model-vault/encrypted> · <https://docs.cohere.com/docs/model-vault/encrypted/faq>
[^14]: Edgeless Systems, *Privatemode documentation — Trust and compliance*, lu le 2026-12-15. <https://docs.privatemode.ai/security/trust-and-compliance/>
[^15]: Edgeless Systems, *Privatemode documentation — Proxyless API*, lu le 2026-12-15. <https://docs.privatemode.ai/api/proxyless-api/>
[^16]: Edgeless Systems, *Privatemode documentation — The manifest*, lu le 2026-12-15. <https://docs.privatemode.ai/security/attestation/manifest/>
[^17]: Proton, *Lumo security model*, 4 août 2025, et *Lumo privacy*, lus le 2026-12-15. <https://proton.me/blog/lumo-security-model> · <https://proton.me/support/lumo-privacy>
[^18]: KU Leuven, University of Birmingham et Durham University, *Battering RAM: Low-Cost Interposer Attacks on Confidential Computing*, lu le 2026-12-15. <https://batteringram.eu/>
[^19]: KU Leuven, ETH Zurich, Durham University et Google, *DDRop: Active Memory Interposer Attacks on Confidential VMs by Dropping DDR5 Writes*, 14 septembre 2026, lu le 2026-12-15. <https://ddropattack.eu/>
[^20]: AMD, *Physical Memory Fault Injection Attacks on DDR5* (AMD-SB-3048), 14 septembre 2026. <https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3048.html>
[^21]: AMD, bulletins AMD-SB-3034 (Fabricked), AMD-SB-3030 (BreakFAST) et AMD-SB-3039 (Staleus), lus le 2026-12-15. <https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3034.html> · <https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3030.html> · <https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3039.html>
[^22]: AMD, *AMD Secure Encrypted Virtualization (SEV) Vulnerability* (AMD-SB-3059, Mior), 10 novembre 2026, lu le 2026-12-15. <https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3059.html>
[^23]: Edgeless Systems, *Privatemode documentation — Hardware integrity status*, lu le 2026-12-15. <https://docs.privatemode.ai/security/hw-integrity/>
[^24]: Tinfoil, *Security & Privacy FAQ*, lu le 2026-12-15. <https://tinfoil.sh/security-and-privacy-faq>

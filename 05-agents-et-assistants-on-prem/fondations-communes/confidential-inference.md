---
title: "🛡️ Inférence confidentielle : le modèle dans une enclave"
description: "Des services font tourner le modèle dans une enclave matérielle que le client vérifie avant d'envoyer ses données : principe, fournisseurs européens et non européens, faux amis et limites connues."
sidebar:
  order: 5
last_modified: "2026-12-04"
prices_valid_as_of: "2026-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees"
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

Au 4 décembre 2026, un seul service européen réunit une enclave pour le processeur et pour la carte graphique, une vérification côté client, un code ouvert, des prix publics et une inscription sans passer par un commercial.

> [!warning] Prix et tarifs — validité
> Tarifs capturés en **2026-12**. Les prix des API varient fréquemment.
> Vérifiez les pages tarifaires officielles avant de construire un business case.

### Privatemode (Edgeless Systems, Allemagne)

| Critère | Constat |
| :-- | :-- |
| Hébergement | Sous-traitants déclarés : Scaleway (France) et Lyceum Technology (Allemagne) ; traitement exclusivement dans l'Union européenne ou l'Espace économique européen[^1] |
| Conservation | « By design », le service ne stocke pas durablement les requêtes et les réponses[^1] |
| Vérification | Un proxy installé chez vous vérifie l'attestation et chiffre ; le code de la base de confiance est publié[^2] |
| Modèles de discussion | GLM-5.3 et GLM-5.3-Flash (contexte d'un million de tokens), gpt-oss-120b (128 000 tokens)[^3] |
| Autres modèles | Embeddings (Qwen3-Embedding 4B), transcription (Voxtral Mini 3B, Whisper large-v3), lecture de documents en préversion[^3] |
| Agents | Tous les modèles de discussion gèrent l'[[00-lexique/appel-outils\|appel d'outils]], les sorties structurées et le streaming[^3] |
| API | Chemins au format d'OpenAI (`/v1/chat/completions`) et d'Anthropic (`/v1/messages`)[^3] |
| Prix, hors taxes | GLM-5.3 : 1,55 € par million de tokens en entrée, 5,74 € en sortie. GLM-5.3-Flash et gpt-oss-120b : 0,20 € et 0,65 €[^4] |
| Formules | Essai de 5 millions de tokens ; paiement à l'usage sans engagement ; formule Business à partir de 250 € par mois[^4] |

Deux réserves. L'attestation est vérifiée au démarrage du proxy et des serveurs, pas à chaque requête[^2]. Et les deux hébergeurs gardent l'accès physique aux machines, ce qui renvoie aux limites décrites plus bas.

### Les autres acteurs européens

- **Prem AI (Suisse)** propose une API en enclave avec vérification côté client. Sa documentation mentionne du matériel en Suisse, mais aussi du matériel loué en Europe et aux États-Unis ; ni les prix ni la liste des modèles ne sont publics[^5]. À étudier sur devis.
- **Les hébergeurs européens** (OVHcloud, Scaleway, IONOS, Infomaniak, STACKIT) vendent des API de modèles avec un engagement de non-conservation, et pour certains des machines virtuelles confidentielles à assembler soi-même. Aucun ne vend, à cette date, une API de modèles attestée côté client. Leurs engagements restent contractuels : voir [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|Contrat, qualification, technique]].

---

## 🌐 Fournisseurs non européens

| Service | Pays | Particularités |
| :-- | :-- | :-- |
| **Tinfoil** | États-Unis | Vérification de l'attestation à chaque connexion par ses bibliothèques ; API au format d'OpenAI ; appel d'outils ; GLM-5.3 à 1,80 $ par million de tokens en entrée et 5,75 $ en sortie, GPT-OSS à 0,15 $ et 0,60 $[^6] |
| **NEAR AI Cloud** | Non précisé | Modèles ouverts en enclave ; attention au niveau où des modèles propriétaires sont appelés à travers une passerelle : le modèle, lui, n'est pas en enclave[^7] |
| **Phala Cloud** | Non précisé | Large catalogue de modèles ouverts ; les bibliothèques standard ne vérifient rien d'elles-mêmes, il faut utiliser le vérificateur ou le proxy fournis[^8] |

Une enclave limite ce que le fournisseur peut lire, pas le droit qui s'applique à lui. Un fournisseur américain reste soumis au Cloud Act : il ne peut pas livrer le contenu de vos requêtes s'il ne peut pas le lire, mais il peut livrer les métadonnées et les données de facturation.

Les grands services d'IA n'offrent pas cette garantie à ce jour : ni Claude, ni les modèles d'OpenAI, ni ceux de Mistral ne sont proposés dans une enclave que le client peut vérifier. Choisir le meilleur modèle du marché, c'est donc accepter une garantie contractuelle.

---

## 🎭 Les faux amis

Le mot « confidentiel » ou « privé » ne suffit pas. Quatre questions départagent :

1. **Le modèle tourne-t-il dans l'enclave**, ou seulement la passerelle qui reçoit votre requête ?
2. **Qui vérifie l'attestation ?** Si ce n'est pas un logiciel chez vous, personne ne la vérifie pour vous.
3. **Le code attesté est-il publié**, pour que quelqu'un puisse le relire ?
4. **La requête est-elle chiffrée de votre machine jusqu'à l'enclave**, ou déchiffrée en chemin ?

Un service qui répond « non » à l'une des quatre offre une garantie contractuelle, quel que soit son vocabulaire. C'est le cas des API « souveraines » ou « sans conservation » : utiles, mais d'une autre nature.

---

## 🧨 Les limites connues

Le calcul confidentiel n'est pas inviolable. Deux familles d'attaques publiées en 2025 et 2026 le montrent.

| Attaque | Ce qu'il faut à l'attaquant | Réponse des fabricants |
| :-- | :-- | :-- |
| Interposition sur la mémoire (TEE.fail, octobre 2025) | Un accès physique au serveur et un montage électronique de moins de 1 000 $ branché sur une barrette de mémoire | Intel classe les attaques physiques hors du périmètre de protection de ses enclaves[^9][^10] |
| Micrologiciel malveillant (Fabricked, 2026, contre les processeurs AMD) | Le contrôle du micrologiciel du serveur, donc la place de l'hébergeur ; aucun accès physique | Référencée CVE-2025-54510 ; correctif distribué par les fabricants de serveurs[^11] |

Ce qu'il faut en tirer :

- **La menace change de visage, elle ne disparaît pas.** L'enclave écarte l'administrateur qui lit depuis son poste. Elle n'écarte pas une équipe qui interviendrait physiquement sur le serveur, ni un hébergeur qui laisserait un micrologiciel vulnérable.
- **Le choix de l'hébergeur physique compte toujours.** Une enclave chez un hébergeur européen audité cumule la garantie technique et la garantie juridique.
- **Demandez au fournisseur** quels correctifs sont appliqués et comment il vérifie la version du micrologiciel dans l'attestation.

---

## ✅ Quand l'utiliser

- Vous traitez des données dont la lecture par un tiers serait grave, et vous n'avez ni le budget ni l'envie d'exploiter une machine de calcul.
- Un modèle ouvert suffit à la tâche : mesurez-le sur vos propres documents avant de vous engager (voir [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]]).
- Vous acceptez de faire confiance aux fabricants de processeurs plutôt qu'au personnel de l'hébergeur.

Pour l'assemblage complet, avec l'agent sur votre machine ou sur un serveur loué : [[05-agents-et-assistants-on-prem/fondations-communes/local-agent-remote-model|Agent chez soi, modèle par API]].

---

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|⚖️ Contrat, qualification, technique]] — ce que vaut chaque garantie
- [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|🔒 Souveraineté & Confidentialité]] — les trois niveaux de déploiement
- [[00-lexique/confidential-computing|Calcul confidentiel]]
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]

[^1]: Edgeless Systems, *Privatemode — Data Processing Agreement*, mise à jour du 24 juillet 2026 (sections 9 à 11 : sous-traitants, lieu du traitement, conservation), lu le 2026-12-04. <https://www.privatemode.ai/dpa>
[^2]: Edgeless Systems, *Privatemode documentation — Attestation overview* et dépôt du code publié, lus le 2026-12-04. <https://docs.privatemode.ai/security/attestation/overview/> · <https://github.com/edgelesssys/privatemode-public>
[^3]: Edgeless Systems, *Privatemode documentation — Models overview* (« All chat models support streaming, tool calling, and structured outputs »), lu le 2026-12-04. <https://docs.privatemode.ai/models/overview>
[^4]: Edgeless Systems, *Privatemode — Pricing* (prix hors TVA), relevé le 2026-12-04. <https://www.privatemode.ai/pricing>
[^5]: Prem AI, *Trust and compliance* et *Security model*, lus le 2026-12-04. <https://docs.prem.io/trust-and-compliance> · <https://docs.prem.io/basics/learn-more/security-model>
[^6]: Tinfoil, *Pricing* et *Attestation architecture*, relevés le 2026-12-04. <https://tinfoil.sh/pricing> · <https://docs.tinfoil.sh/verification/attestation-architecture>
[^7]: NEAR AI, *Private inference*, lu le 2026-12-04. <https://docs.near.ai/cloud/private-inference/>
[^8]: Phala, *Confidential AI API*, lu le 2026-12-04. <https://docs.phala.com/phala-cloud/confidential-ai/confidential-model/confidential-ai-api>
[^9]: BleepingComputer, *TEE.Fail attack breaks confidential computing on Intel, AMD, NVIDIA CPUs*, octobre 2025. <https://www.bleepingcomputer.com/news/security/teefail-attack-breaks-confidential-computing-on-intel-amd-nvidia-cpus/>
[^10]: Intel, *Security announcement 2025-10-28-001* (attaques physiques par interposition sur la mémoire). <https://intel.com/content/www/us/en/security-center/announcement/intel-security-announcement-2025-10-28-001.html>
[^11]: Équipe de recherche de l'ETH Zurich, *XCA attacks — overview* (Fabricked, USENIX Security 2026). <https://xca-attacks.github.io/overview/>

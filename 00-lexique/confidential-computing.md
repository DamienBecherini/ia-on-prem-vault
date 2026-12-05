---
title: "🛡️ Calcul confidentiel"
description: "Technique matérielle qui garde les données chiffrées pendant leur traitement, dans une enclave que l'hébergeur de la machine ne peut pas ouvrir et que le client peut vérifier à distance."
aliases:
  - Confidential Computing
  - Enclave matérielle
  - TEE
  - Trusted Execution Environment
  - Attestation à distance
tags:
  - lexique
  - conformité
last_modified: "2026-12-04"
---

## 📝 Définition courte

Technique matérielle (*confidential computing*) qui garde les données chiffrées pendant qu'un serveur les traite, et pas seulement quand elles sont stockées ou qu'elles circulent. Le traitement se fait dans une **enclave** : une zone de la machine que l'hébergeur lui-même ne peut pas lire.

## 📖 Définition détaillée

Le chiffrement classique protège une donnée dans deux états : au repos sur un disque, et en transit sur le réseau. Pour la traiter, le serveur doit la déchiffrer en mémoire, où un administrateur de l'hébergeur peut en principe la lire. Le calcul confidentiel couvre ce troisième état.

Il repose sur trois éléments :

- **L'enclave** (en anglais *Trusted Execution Environment*, TEE). Le processeur chiffre la mémoire d'une machine virtuelle avec une clé qu'il génère et qu'il garde. Ni le système de l'hébergeur ni son personnel n'y ont accès. Les deux techniques courantes sur serveur sont **SEV-SNP** chez AMD et **TDX** chez Intel. Pour l'IA, la carte graphique doit fonctionner dans un mode équivalent, sinon les données sortent de l'enclave au moment du calcul.
- **L'attestation à distance.** L'enclave produit un rapport signé par le fabricant du processeur. Ce rapport décrit le matériel et l'empreinte du logiciel chargé.
- **La vérification par le client.** Avant d'envoyer la moindre donnée, le logiciel du client contrôle ce rapport, le compare au programme que le fournisseur a publié, puis chiffre ses données pour cette enclave seulement.

Sans le troisième élément, les deux premiers ne prouvent rien à celui qui envoie les données.

## 💡 Pourquoi c'est important

C'est la seule garantie **technique** disponible quand le calcul se fait sur la machine d'un autre. Un contrat, une clause [[00-lexique/zero-data-retention|ZDR]] ou une qualification engagent l'hébergeur à ne pas lire ; une enclave vérifiée l'en empêche par construction. Elle ouvre une voie entre l'API cloud ordinaire et le serveur [[00-lexique/on-premise|on-premise]] : louer de la puissance de calcul sans confier ses données en clair.

Appliqué à un modèle de langage, on parle d'**inférence confidentielle** : voir [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|Inférence confidentielle]] pour les fournisseurs et les prix.

## ⚠️ Pièges fréquents

- **Croire qu'une enclave rend le serveur inviolable.** Elle protège d'un accès par logiciel. Des attaques publiées en 2025 et 2026 passent par un accès physique à la machine ou par son micrologiciel.
- **Se fier au mot « confidentiel ».** Si aucun logiciel chez vous ne vérifie l'attestation, la garantie reste une promesse du fournisseur.
- **Oublier la carte graphique.** Une enclave limitée au processeur ne protège pas un modèle qui calcule sur une carte graphique ordinaire.
- **Penser ne plus faire confiance à personne.** La confiance se déplace : de l'hébergeur vers le fabricant du processeur, et vers ceux qui relisent le code publié.
- **Oublier les métadonnées.** Qui appelle, quand et pour quel volume reste visible du fournisseur.

## 📚 Pour aller plus loin

1. [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|Contrat, qualification, technique]] *(ce que vaut chaque type de garantie)*
2. [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|Inférence confidentielle]] *(fournisseurs, prix, limites connues)*
3. [[05-agents-et-assistants-on-prem/fondations-communes/local-agent-remote-model|Agent chez soi, modèle par API]] *(comment l'assembler)*

## 🔗 Voir aussi

- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]
- [[00-lexique/on-premise|On-Premise (IA)]]
- [[00-lexique/ai-glossary|📖 Glossaire IA]]

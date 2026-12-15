---
title: "🔐 Confidentialité : où vont vos données"
description: >
  Ce qu'un service d'IA en ligne garde de vos conversations, ce que la loi impose, ce que vaut chaque
  garantie, et les solutions quand on n'a pas de machine de calcul à soi.
sidebar:
  order: 1
last_modified: "2026-12-15"
---

Avant de choisir un outil ou une machine, une question se pose : où vont les données, et qui peut les lire ?

Ce chapitre y répond dans l'ordre où la question se pose : le risque d'abord, puis la loi, les garanties, et enfin ce qui se vend. Il explique des textes de loi et ce qu'ils changent pour vos données ; il ne remplace pas l'avis d'un juriste sur votre cas.

---

## 📋 Pages de ce chapitre

- **[[07-confidentialite/what-happens-to-your-conversations|👁️ Ce que deviennent vos conversations avec une IA en ligne]]**
  Ce que les assistants grand public gardent, déduisent et monétisent ; ce que la recherche a mesuré sur le profilage et l'influence à l'achat ; ce qu'un modèle local change.

- **[[07-confidentialite/sovereignty-and-privacy|🔒 Souveraineté & Confidentialité]]**
  Grille 6 critères (données, modèle, mémoire, télémétrie, offline, verdict), protocole d'audit en 15 minutes, contexte RGPD/AI Act/HDS, checklist pratique.

- **[[07-confidentialite/contract-vs-technical-guarantees|⚖️ Contrat, qualification, technique : ce que vaut une garantie]]**
  Ce qu'un contrat, une qualification SecNumCloud, une enclave matérielle et une machine à soi empêchent vraiment, menace par menace.

- **[[07-confidentialite/confidential-inference|🛡️ Inférence confidentielle]]**
  Le modèle dans une enclave que le client vérifie : principe, fournisseurs européens et non européens, faux amis, limites connues.

- **[[07-confidentialite/local-agent-remote-model|🧭 Agent chez soi, modèle par API]]**
  Les solutions intermédiaires quand le budget ne permet pas une machine de calcul : API sans conservation, API en enclave, serveur loué.

- **[[07-confidentialite/confidential-ai-offers|📇 Offres d'IA à confidentialité renforcée]]**
  Liste datée : IA sur une infrastructure qualifiée SecNumCloud, API de modèles dans une enclave vérifiée par le client, briques à assembler, assistants prêts à l'emploi.

---

## 🗂️ Cinq niveaux de protection, et où lire la suite

De l'assistant en ligne au modèle installé chez soi, les solutions se rangent en cinq niveaux. Voici ce qui protège vos données à chacun, et la page qui le détaille.

| Niveau | Ce qui protège vos données | Ce qui reste possible | À lire |
| :-- | :-- | :-- | :-- |
| **1. Assistant grand public** | Les réglages et les conditions d'utilisation | Conservation, relecture par des personnes, entraînement selon les réglages | [[07-confidentialite/what-happens-to-your-conversations\|Ce que deviennent vos conversations]] |
| **2. API sans conservation** | Une promesse écrite : ne rien garder | Le fournisseur lit la demande en clair le temps de répondre, et vous ne pouvez pas vérifier la promesse | [[07-confidentialite/local-agent-remote-model\|Agent chez soi, modèle par API]] |
| **3. Hébergeur européen qualifié** (SecNumCloud) | Le droit européen et des audits | L'hébergeur garde la possibilité matérielle de lire ; un juge français peut lui demander vos données | [[07-confidentialite/contract-vs-technical-guarantees\|Ce que vaut une garantie]] |
| **4. Enclave vérifiée** | Le matériel : l'hébergeur ne peut pas lire par logiciel, et votre machine le contrôle | Une attaque sur le serveur lui-même ; qui appelle et quand reste visible | [[07-confidentialite/confidential-inference\|Inférence confidentielle]] |
| **5. Modèle chez soi** | Rien ne part | Tout repose sur vous : réseau, accès, vol de la machine | [[06-mise-en-oeuvre/local-inference-security\|Sécurité de l'inférence locale]] |

**Les niveaux 3 et 4 ne se classent pas l'un au-dessus de l'autre.** Le 3 vous met à l'abri des lois non européennes ; le 4 empêche l'hébergeur de lire, mais ne change pas le droit dont il relève. Selon ce que vous craignez, l'un ou l'autre convient mieux : voir [[07-confidentialite/confidential-ai-offers|Offres d'IA à confidentialité renforcée]].

La page [[07-confidentialite/sovereignty-and-privacy|Souveraineté & Confidentialité]] regroupe ces solutions en trois « tiers » : en gros, le Tier 1 correspond au niveau 2, le Tier 2 au niveau 3, le Tier 3 au niveau 5.

---

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] — ce qu'un agent peut faire de vos données une fois qu'il y a accès
- [[06-mise-en-oeuvre/local-inference-security|🔒 Sécurité de l'inférence locale]] — protéger le serveur qui fait tourner le modèle
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]] · [[00-lexique/confidential-computing|Calcul confidentiel]] · [[00-lexique/on-premise|On-Premise (IA)]]

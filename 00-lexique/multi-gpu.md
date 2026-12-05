---
title: Multi-GPU
description: "Architecture à plusieurs GPU dans une machine ou un cluster pour augmenter la mémoire et le débit ; les gains dépendent de l'interconnexion (PCIe, NVLink)."
aliases:
  - Multi GPU
tags:
  - lexique
  - materiel
last_modified: "2026-12-05"
last_verified: "2026-06-05"
verified_by: "Sonnet 4.6"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---


## 📝 Définition courte
Architecture utilisant plusieurs cartes GPU dans une même machine ou un cluster.

## 📖 Définition détaillée
Le multi-GPU sert à augmenter la capacité mémoire totale, le débit, ou les deux. Les gains dépendent directement de l'interconnexion entre GPU :

| Topologie | Bande passante inter-GPU | Usage typique |
| :-- | :-- | :-- |
| PCIe x16 | ~128 Go/s bidirectionnels (Gen5, ~64 Go/s par direction) | assemblages bureau |
| NVLink (H100) | 900 Go/s | nœuds pro/datacenter |
| NVLink 5 + NVSwitch (HGX B200) | 1 800 Go/s par GPU (~14,4 To/s agrégés sur 8 GPU) | nœuds HGX B200 |

Deux stratégies de parallélisme utilisent le multi-GPU : le [[00-lexique/tensor-parallelism|Tensor Parallelism]] (distribue les calculs dans une couche) et le [[00-lexique/pipeline-parallelism|Pipeline Parallelism]] (distribue les couches entre nœuds).

## 💡 Pourquoi c'est important en IA on-premise
Indispensable pour les modèles dépassant la VRAM d'un seul GPU (ex. Llama 3.1 405B en FP8 = ~405 Go de poids, à 1 octet par paramètre). La vitesse de l'interconnexion est souvent plus limitante que la puissance de calcul brute.

## ⚠️ Pièges fréquents
- La VRAM totale de plusieurs GPU n'est pas une pool unifiée sur PCIe : chaque GPU n'accède aux poids de l'autre qu'en passant par le bus, avec latence.
- Sur PCIe, le Tensor Parallelism est peu efficient : préférer le Pipeline Parallelism pour réduire la fréquence des échanges.

## 🔗 Voir aussi
- [[00-lexique/nvlink|NVLink]]
- [[00-lexique/nvswitch|NVSwitch]]
- [[00-lexique/pcie|PCIe]]
- [[00-lexique/tensor-parallelism|Tensor Parallelism]]
- [[00-lexique/pipeline-parallelism|Pipeline Parallelism]]
- [[00-lexique/rdma|RDMA]]

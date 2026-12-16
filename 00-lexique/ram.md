---
title: RAM
description: Mémoire vive système, second choix pour l'inférence LLM quand la VRAM est insuffisante.
aliases:
  - Random Access Memory
  - Mémoire vive
tags:
  - lexique
  - materiel
last_modified: "2026-12-16"
last_verified: "2026-06-05"
verified_by: "Sonnet 4.6"
verified_hitl: true
---

## 📝 Définition courte

Mémoire principale de la machine, utilisée par le CPU pour l'OS et les applications. En IA locale, elle sert de débordement quand la VRAM est insuffisante pour charger l'intégralité d'un modèle.

## 📖 Définition détaillée

Une barrette DDR5-5600 en dual-channel offre une bande passante d'environ **85–90 Go/s** en conditions idéales. C'est environ 15× moins qu'une VRAM GDDR6X (1 000+ Go/s) et 30× moins qu'une HBM3 de puce datacenter.

En inférence LLM, cette différence se traduit directement en débit de génération : un modèle 7B en Q4 entièrement en VRAM génère 76 tokens/s sur une RTX 3060 et 186 sur une RTX 4090[^1], contre 11 pour un 8B en Q4 calculé par un Ryzen 9 7950X sans carte graphique[^2] (relevé le 2026-12-15). Un modèle partagé entre les deux se situe entre ces extrêmes, car les couches restées en RAM sont calculées par le CPU au rythme de la DDR5 (~85–90 Go/s), seules les activations transitant par PCIe.

La RAM reste utile dans trois cas :

| Cas | Usage |
| :-- | :-- |
| **CPU offloading** (llama.cpp) | Partie du modèle en RAM, partie en VRAM — compromis capacité/débit |
| **Mémoire unifiée** (APU Apple/AMD) | La RAM *est* la VRAM — pas de copie PCIe |
| **Préchargement** | Le fichier GGUF est lu depuis le SSD et mis en page cache RAM avant d'être transféré au GPU |

## 💡 Pourquoi c'est important en IA on-premise

Le Scénario A (Labo Dev) repose explicitement sur l'offloading RAM pour faire tourner un modèle 70B sur une machine à moins de 3 500 € équipée d'un seul GPU 24 Go : les couches qui ne tiennent pas en VRAM sont calculées par le CPU en RAM. C'est le point d'entrée accessible pour un développeur solo.

## ⚠️ Pièges fréquents

- Croire que 128 Go de RAM remplace 128 Go de VRAM : le débit est 10–30× inférieur.
- Prendre le **page cache** pour une fuite : lire un gros GGUF remplit la RAM libre d'une copie du fichier, mais Linux reprend cette place dès qu'un programme en a besoin[^3]. Le manque de mémoire vient de ce qui ne se libère pas : poids copiés en RAM sans `mmap`, [[00-lexique/kv-cache|KV cache]], autres logiciels.
- Oublier que l'offloading est catastrophique en **concurrence** : chaque utilisateur supplémentaire multiplie les lectures des couches restées en RAM, déjà bornées par la bande passante DDR5.

## 📚 Pour comprendre en profondeur

- [[01-fondations/unified-memory-vs-ram-vs-vram|⚔️ Mémoire Unifiée vs RAM vs VRAM]]
- [[04-blueprints/scenario-a-dev-lab|🛠️ Scénario A : Le Labo Dev (CPU Offloading)]]

## 🔗 Voir aussi

- [[00-lexique/vram|VRAM]]
- [[00-lexique/offloading|Offloading]]
- [[00-lexique/pcie|PCIe]]

[^1]: ggml-org, *Performance of llama.cpp on Nvidia CUDA* (tableau « no FA », colonne tg128), version du 2026-09-06. <https://github.com/ggml-org/llama.cpp/discussions/15013>
[^2]: I. Kawrakow, *Latest CPU performance comparison with llama.cpp* (« 8B Q4_0 », tg128, colonne llama.cpp), 2024-12-24. <https://github.com/ikawrakow/ik_llama.cpp/discussions/164>
[^3]: *Concepts overview* (page cache, reclaim), documentation du noyau Linux, lue le 2026-12-16. <https://docs.kernel.org/admin-guide/mm/concepts.html>

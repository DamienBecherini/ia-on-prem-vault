---
title: VRAM
description: "Mémoire à haut débit attachée au GPU, qui stocke poids, KV Cache et buffers ; capacité et bande passante déterminent quels modèles tournent sans offloading."
aliases:
  - Video RAM
  - Mémoire vidéo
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
Mémoire à très haut débit attachée au GPU (ex: GDDR7).

## 📖 Définition détaillée
La VRAM sert à stocker poids, activations, [[00-lexique/kv-cache|KV Cache]] et buffers de modèles exécutés sur GPU. Elle offre un débit nettement supérieur à la RAM système :

| Mémoire | Type | Débit typique |
| :-- | :-- | :-- |
| DDR5 (RAM PC, dual-channel) | SDRAM | ~80–100 Go/s |
| GDDR7 (RTX 50xx) | GDDR | ~1 700 Go/s |
| HBM3 (H100 SXM) | HBM | ~3 350 Go/s |

Le débit VRAM est le facteur limitant du [[00-lexique/decoding|Decoding]] : c'est le principe du [[00-lexique/memory-wall|Memory Wall]].

## 💡 Pourquoi c'est important en IA on-premise
La disponibilité et le débit VRAM déterminent quels modèles peuvent tourner vite sans offloading massif. Pour estimer la VRAM nécessaire, additionnez la taille du modèle (Go) et celle du [[00-lexique/kv-cache|KV Cache]] pour le contexte visé, plus une marge pour les calculs. Une marge fixe en pourcentage ne suffit pas, car le cache dépend de l'architecture et de la longueur du contexte : à 64 000 tokens en 16 bits, il pèse environ 1,3 Go pour Qwen3.6-35B-A3B et 4,2 Go pour Qwen3.6-27B, deux modèles de taille voisine[^1]. Le calcul est détaillé dans [[01-fondations/kv-cache-and-context|💾 KV Cache & Contexte]].

## ⚠️ Pièges fréquents
- Ne regarder que la capacité VRAM et ignorer la bande passante mémoire.
- Croire qu'un modèle doit tenir en entier en VRAM : les experts d'un [[00-lexique/moe|MoE]] peuvent rester en RAM, avec un débit encore confortable (voir [[00-lexique/offloading|Offloading]]).
- Sur un setup multi-GPU sans NVLink, la VRAM de chaque GPU n'est **pas** une pool unifiée : chaque GPU ne voit directement que sa propre VRAM.

## 🔗 Voir aussi
- [[00-lexique/kv-cache|KV Cache]]
- [[00-lexique/memory-wall|Memory Wall]]
- [[00-lexique/hbm|HBM]]
- [[00-lexique/ram|RAM]]
- [[00-lexique/unified-memory|Mémoire unifiée]]
- [[01-fondations/unified-memory-vs-ram-vs-vram|⚔️ Mémoire Unifiée vs RAM vs VRAM]]

[^1]: Qwen, *Qwen3.6-35B-A3B*, `config.json` (40 couches dont 10 à attention classique, 2 têtes KV, dimension de tête 256, contexte 262 144). <https://huggingface.co/Qwen/Qwen3.6-35B-A3B/blob/main/config.json> ; Qwen, *Qwen3.6-27B*, `config.json` (64 couches dont 16 à attention classique, 4 têtes KV, dimension de tête 256). <https://huggingface.co/Qwen/Qwen3.6-27B/blob/main/config.json> ; consultés le 2026-12-05. Calcul : 2 × couches à attention classique × têtes KV × dimension de tête × 2 octets.

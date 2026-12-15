---
title: Offloading
description: Technique qui place une partie du modèle en RAM ou sur SSD quand la VRAM est insuffisante, au prix d'un débit réduit.
aliases:
  - CPU offloading
tags:
  - lexique
  - stack
last_modified: "2026-12-15"
last_verified: "2026-06-05"
verified_by: "Sonnet 4.6"
verified_hitl: true
---

## 📝 Définition courte

Technique qui déplace une partie des poids d'un modèle hors de la VRAM (en RAM système ou sur SSD) pour permettre de faire tourner un modèle trop grand pour tenir en VRAM, en acceptant un débit de génération réduit.

## 📖 Définition détaillée

Quand un modèle de 40 Go ne tient pas dans une VRAM de 24 Go, llama.cpp peut en charger une vingtaine de Go en VRAM et garder le reste en RAM. Lors de l'inférence, les couches "hors VRAM" sont calculées par le CPU directement en RAM (option `-ngl`) : seules les activations traversent le PCIe.

Le goulot d'étranglement est la **bande passante de la RAM système** (~80–100 Go/s en DDR5 dual-channel) ; le PCIe ne devient limitant que si des poids sont recopiés vers le GPU à chaque passe :

Les débits par génération sont dans [[00-lexique/pcie|PCIe]] (~64 Go/s par direction en PCIe 5.0 x16, moitié moins en 4.0) ; un GPU externe en Thunderbolt 4 (~4 Go/s, tunnel PCIe 32 Gb/s) est rédhibitoire si les poids sont recopiés à chaque passe, et ne ralentit sinon que le chargement initial.

Formule approchée du débit en offloading partiel (P_VRAM et P_RAM : Go de poids placés en VRAM et en RAM ; D : bande passante en Go/s) :

$$\text{tokens/s} \approx \frac{1}{\frac{P_{VRAM}}{D_{VRAM}} + \frac{P_{RAM}}{D_{RAM}}}$$

### Cas des MoE : déporter les experts, pas les couches

Dans un [[00-lexique/moe|MoE]], les experts font l'essentiel du poids du fichier, mais chaque token n'en utilise que quelques-uns. Au lieu de couper le modèle par couches, on peut donc garder sur la carte ce qui sert à chaque token (l'attention, les embeddings et le [[00-lexique/kv-cache|KV Cache]]) et placer les experts en RAM :

- **llama.cpp** : `--cpu-moe` garde tous les experts côté CPU, `--n-cpu-moe N` ceux des N premières couches. Depuis décembre 2025, l'option `--fit`, active par défaut, ajuste seule les réglages que vous n'avez pas fixés pour que le modèle tienne sur la carte. Elle choisit aussi le contexte, qui peut descendre jusqu'à 4 096 tokens : fixez-le avec `-c`[^3].
- **Quatre moteurs dédiés**[^4][^7] : **NInfer-all** (Apache-2.0) épingle les experts en RAM ou les lit dans le fichier (`--expert-residency host` ou `disk`), sur cartes NVIDIA seulement et dans un format de fichier propre (`.ninfer`), converti par exemple depuis un GGUF ; **Basalt** (MIT) place en RAM ce qui ne tient pas en VRAM, sur les cartes NVIDIA Blackwell (série RTX 50) ; **Colibri** (Apache-2.0), moteur en C qui répartit les experts entre la carte, la RAM et le SSD et tourne aussi sans GPU, se présente comme une plateforme de recherche ; **Strata** (MIT, depuis septembre 2026 ; cartes NVIDIA, AMD, Intel et Apple) garde dans la carte les experts les plus demandés, qu'il repère à l'usage, et fait calculer les autres par le processeur depuis la RAM. Il lui faut par défaut tous les experts en RAM, plus une dizaine de Go pour le système ; sinon il lit les experts manquants sur le SSD, bien plus lentement avec une petite carte.

Le dimensionnement ne se résume plus à « le modèle tient-il en VRAM ? » :

| Mémoire | Ce qu'elle doit contenir |
| :-- | :-- |
| VRAM | Les poids hors experts, le cache du contexte visé, puis autant d'experts qu'il reste de place |
| RAM | Les autres experts, en plus du système et des applications |

Le contexte passe avant les experts : chaque Go de cache de contexte en plus est un Go d'experts en moins sur la carte, donc un débit plus bas[^1]. Calculez d'abord le cache pour le contexte dont vous avez besoin (voir [[01-fondations/kv-cache-and-context|💾 KV Cache & Contexte]]).

Deux séries de mesures publiées donnent l'ordre de grandeur : sur un portable à RTX 3070 de 8 Go, Qwen3.6-35B-A3B génère 32,8 tokens/s avec les experts déportés, contre 4,0 sans[^5] (détail dans [[04-blueprints/scenario-a-dev-lab|Scénario A]]) ; sur une RTX 5060 de 8 Go, l'éditeur de NInfer-all mesure 33,1 tokens/s avec Inkling 2 Mini contre 14,7 pour llama.cpp, et 72,1 contre 45,6 sur une RTX 5060 Ti de 16 Go, qui garde plus d'experts dans la carte (autre machine hôte)[^6] (détail dans [[01-fondations/kv-cache-and-context|💾 KV Cache & Contexte]]).

## 💡 Pourquoi c'est important en IA on-premise

L'offloading est le cœur du **Scénario A (Labo Dev)** : une machine à moins de 3 500 € avec 16–24 Go de VRAM peut faire tourner un modèle 70B en Q4 (~40 Go) en offloadant les couches excédentaires en DDR5. Le débit plafonnera à environ 4–5 tokens/s (borne théorique ; le débit mesuré est inférieur, voir [[04-blueprints/scenario-a-dev-lab|Scénario A]]) plutôt que 15–40 tokens/s, mais c'est suffisant pour développer et tester.

## ⚠️ Pièges fréquents

- L'offloading et la **concurrence ne font pas bon ménage** : à 5 utilisateurs simultanés, chaque requête relit les couches restées en RAM, déjà bornées par la bande passante DDR5, ce qui effondre le débit global.
- Offloader sur SSD (au lieu de RAM) est possible mais 10× plus lent : pour un modèle dense, à réserver au chargement initial, pas à l'inférence en temps réel. Depuis le T4 2026, les MoE font exception : des moteurs dédiés comme InferSSD (Apache-2.0, première version le 30 octobre 2026) ne lisent sur le NVMe que les experts routés absents du cache VRAM/RAM, par blocs alignés de 4 Kio. Ils font ainsi tourner sur un poste unique un MoE plus gros que RAM + VRAM : selon le dépôt de l'éditeur, DeepSeek-V4.1-Flash génère ~7 tokens/s sur une RTX 5090 avec 32 Go de RAM[^1]. Le débit reste à un chiffre et les publications mesurent une requête à la fois. Le cache KV occupe la mémoire rapide au détriment du cache d'experts, et l'énergie par token peut être multipliée jusqu'à ~12×[^2]. C'est donc un banc d'essai, pas un serveur d'équipe ; si le modèle tient en RAM, restez sur llama.cpp.
- Mesurer un MoE à experts déportés à contexte vide : le débit baisse quand le contexte se remplit, et le contexte maximal est borné par la VRAM, pas par la RAM (mesures dans [[01-fondations/kv-cache-and-context|💾 KV Cache & Contexte]])[^6].
- Sous Windows, compter toute la RAM pour les experts : NInfer-all n'y épingle par défaut qu'environ la moitié de la RAM, moins 4 Gio ; les experts restants sont relus dans le fichier, comme des experts sur disque[^4].
- Croire que plus de RAM compense toujours : la capacité permet de charger le modèle, mais le débit reste borné par la bande passante de la RAM (~80–100 Go/s en DDR5 dual-channel), pas par sa taille.

## 📚 Pour comprendre en profondeur

- [[04-blueprints/scenario-a-dev-lab|🛠️ Scénario A : Le Labo Dev (CPU Offloading)]]
- [[01-fondations/unified-memory-vs-ram-vs-vram|⚔️ Mémoire Unifiée vs RAM vs VRAM]]

## 🔗 Voir aussi

- [[00-lexique/pcie|PCIe]]
- [[00-lexique/ram|RAM]]
- [[00-lexique/vram|VRAM]]
- [[00-lexique/memory-bandwidth|Bande passante mémoire]]

[^1]: WiCi, *InferSSD*, consulté le 2026-11-22. <https://github.com/wici-ai/inferssd> ; F. Liang et al., *SSD-LLaMA: SSD-Native Inference for Trillion-Parameter MoE at 1+ Token/s on a Consumer PC*, arXiv:2609.18110, 16 septembre 2026. <https://arxiv.org/abs/2609.18110> ; sybil-solutions, *dsv41-flash-offload*, consulté le 2026-11-22. <https://github.com/sybil-solutions/dsv41-flash-offload>
[^2]: K. Kyung, S. Yun, J. H. Ahn, *SSD Offloading for LLM Mixture-of-Experts Weights Considered Harmful in Energy Efficiency*, IEEE CAL, 2025. <https://arxiv.org/abs/2508.06978>
[^3]: ggml-org, *llama.cpp — llama-server README*, relu le 2026-12-05. <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md> ; ggml-org, *llama : add --n-cpu-moe option* (PR #15077, fusionnée le 2025-08-04). <https://github.com/ggml-org/llama.cpp/pull/15077> ; ggml-org, PR #16653 (fusionnée le 2025-12-15). <https://github.com/ggml-org/llama.cpp/pull/16653>
[^4]: iamwavecut, *NInfer-all — Command-line options*, consulté le 2026-12-05. <https://github.com/iamwavecut/ninfer-all/blob/HEAD/docs/cli.md> ; jesdga95, *Basalt*, consulté le 2026-12-05. <https://github.com/jesdga95/basalt> ; JustVugg, *colibri*, consulté le 2026-12-05. <https://github.com/JustVugg/colibri>
[^5]: A. Raj, *I changed one llama.cpp flag, and my 8GB laptop GPU now runs a 35B model faster than I can read*, XDA, 2026-10-22. <https://www.xda-developers.com/i-stopped-thinking-my-8gb-gpu-was-too-small-after-learning-to-offload-moe-llm-layers-to-ram/>
[^6]: iamwavecut, *NInfer-all — Inkling 2 Mini*, section « Experts in host memory », consulté le 2026-12-05. <https://github.com/iamwavecut/ninfer-all/blob/HEAD/docs/inkling2.md> ; Thinking Machines, *Inkling 2 Mini*, novembre 2026. <https://huggingface.co/thinkingmachines/Inkling-2-Mini>
[^7]: Niko1221, *Strata*, *How it works* et *Models* (licence MIT, première version le 2026-09-24), consultés le 2026-12-15. <https://github.com/Niko1221/Strata/blob/main/docs/HOW_IT_WORKS.md> · <https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md>

---
title: Offloading
description: Technique qui place une partie du modèle en RAM ou sur SSD quand la VRAM est insuffisante, au prix d'un débit réduit.
aliases:
  - CPU offloading
tags:
  - lexique
  - stack
last_modified: "2026-12-05"
last_verified: "2026-06-05"
verified_by: "Sonnet 4.6"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 📝 Définition courte

Technique qui déplace une partie des poids d'un modèle hors de la VRAM (en RAM système ou sur SSD) pour permettre de faire tourner un modèle trop grand pour tenir en VRAM, en acceptant un débit de génération réduit.

## 📖 Définition détaillée

Quand un modèle de 40 Go ne tient pas dans une VRAM de 24 Go, llama.cpp peut en charger une vingtaine de Go en VRAM et garder le reste en RAM. Lors de l'inférence, les couches "hors VRAM" sont calculées par le CPU directement en RAM (option `-ngl`) : seules les activations traversent le PCIe.

Le goulot d'étranglement est la **bande passante de la RAM système** (~80–100 Go/s en DDR5 dual-channel) ; le PCIe ne devient limitant que si des poids sont recopiés vers le GPU à chaque passe :

| Connexion | Bande passante réelle | Impact token/s |
| :-- | :-- | :-- |
| PCIe 5.0 x16 | ~64 Go/s par direction (~128 Go/s bidirectionnel) | Limitant si les poids sont recopiés à chaque passe |
| PCIe 4.0 x16 | ~32 Go/s par direction (~64 Go/s bidirectionnel) | Idem, deux fois plus lent |
| Thunderbolt 4 (GPU externe) | ~4 Go/s (tunnel PCIe 32 Gb/s) | Rédhibitoire si les poids sont recopiés à chaque passe ; sinon, ne ralentit que le chargement initial |

Formule approchée du débit en offloading partiel (P_VRAM et P_RAM : Go de poids placés en VRAM et en RAM ; D : bande passante en Go/s) :

$$\text{tokens/s} \approx \frac{1}{\frac{P_{VRAM}}{D_{VRAM}} + \frac{P_{RAM}}{D_{RAM}}}$$

### Cas des MoE : déporter les experts, pas les couches

Dans un [[00-lexique/moe|MoE]], les experts font l'essentiel du poids du fichier, mais chaque token n'en utilise que quelques-uns. Au lieu de couper le modèle par couches, on peut donc garder sur la carte ce qui sert à chaque token (l'attention, les embeddings et le [[00-lexique/kv-cache|KV Cache]]) et placer les experts en RAM :

- **llama.cpp** : `--cpu-moe` garde tous les experts côté CPU, `--n-cpu-moe N` ceux des N premières couches. Depuis décembre 2025, l'option `--fit`, active par défaut, ajuste seule les réglages que vous n'avez pas fixés pour que le modèle tienne sur la carte. Elle choisit aussi le contexte, qui peut descendre jusqu'à 4 096 tokens : fixez-le avec `-c`[^3].
- **NInfer-all** (Apache-2.0) : `--expert-residency host` épingle les experts en RAM, `disk` les lit dans le fichier. Cartes NVIDIA seulement, et un format de fichier propre au moteur (`.ninfer`), converti par exemple depuis un GGUF[^4].
- **Basalt** (MIT) : place en RAM ce qui ne tient pas en VRAM, sur les cartes NVIDIA Blackwell (série RTX 50)[^4].
- **Colibri** (Apache-2.0) : moteur en C qui répartit les experts entre la carte, la RAM et le SSD, et tourne aussi sans GPU. Son dépôt le présente comme une plateforme de recherche[^4].

Le dimensionnement ne se résume plus à « le modèle tient-il en VRAM ? » :

| Mémoire | Ce qu'elle doit contenir |
| :-- | :-- |
| VRAM | Les poids hors experts, le cache du contexte visé, puis autant d'experts qu'il reste de place |
| RAM | Les autres experts, en plus du système et des applications |

Le contexte passe avant les experts : chaque Go de cache de contexte en plus est un Go d'experts en moins sur la carte, donc un débit plus bas[^1]. Calculez d'abord le cache pour le contexte dont vous avez besoin (voir [[01-fondations/kv-cache-and-context|💾 KV Cache & Contexte]]).

Deux séries de mesures publiées donnent l'ordre de grandeur :

- **XDA, octobre 2026** (un portable à RTX 3070 de 8 Go, llama.cpp, prompt de 512 tokens) : Qwen3.6-35B-A3B en IQ4_XS génère 32,8 tokens/s avec `--n-cpu-moe 28`, contre 4,0 sans ; la lecture du prompt passe de 110 à 341 tokens/s[^5].
- **Dépôt de NInfer-all** (mesures de l'éditeur sur des machines louées, Inkling 2 Mini, experts en RAM) : sur une RTX 5060 de 8 Go, 33,1 tokens/s en génération contre 14,7 pour llama.cpp, puis 28,8 contre 14,4 après un prompt de 10 000 tokens ; sur une RTX 5060 Ti de 16 Go, 72,1 contre 45,6[^6].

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

[^1]: WiCi, *InferSSD* (Apache-2.0 ; tranches d'experts alignées sur 4 Kio, cache d'experts RAM et VRAM ; DeepSeek-V4.1-Flash-1017 Q8_0 sur RTX 5090 + 32 Go de RAM : 7,27 tokens/s en génération contre 0,87 pour llama.cpp, mesures de l'éditeur ; première version v0.1.0 du 2026-10-30), consulté le 2026-11-22. <https://github.com/wici-ai/inferssd> ; F. Liang et al., *SSD-LLaMA: SSD-Native Inference for Trillion-Parameter MoE at 1+ Token/s on a Consumer PC* (RTX 5090, 16–32 Go de RAM, NVMe 4 To ; Kimi-K2.7-Code à 1,03 token/s ; batch 1 uniquement), arXiv:2609.18110, 16 septembre 2026. <https://arxiv.org/abs/2609.18110> ; sybil-solutions, *dsv41-flash-offload* (« Every extra GiB of KV is a GiB less for the expert cache, which lowers decode speed »), consulté le 2026-11-22. <https://github.com/sybil-solutions/dsv41-flash-offload>
[^2]: K. Kyung, S. Yun, J. H. Ahn, *SSD Offloading for LLM Mixture-of-Experts Weights Considered Harmful in Energy Efficiency* (énergie par token jusqu'à ~12× la référence HBM), IEEE CAL, 2025. <https://arxiv.org/abs/2508.06978>
[^3]: ggml-org, *llama.cpp — llama-server README* (`--cpu-moe` : garde tous les poids des experts côté CPU ; `--n-cpu-moe N` : ceux des N premières couches ; `--fit` : ajuste les réglages non fixés pour tenir dans la mémoire de la carte, actif par défaut ; `--fit-ctx` : contexte minimal que `--fit` peut choisir, 4096 par défaut ; `--kv-offload` : cache KV placé sur la carte, actif par défaut), relu le 2026-12-05. <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md> ; ggml-org, *llama : add --n-cpu-moe option* (PR #15077, fusionnée le 2025-08-04). <https://github.com/ggml-org/llama.cpp/pull/15077> ; ggml-org, PR #16653 (ajustement automatique des réglages non fixés, fusionnée le 2025-12-15). <https://github.com/ggml-org/llama.cpp/pull/16653>
[^4]: iamwavecut, *NInfer-all — Command-line options* (Apache-2.0 ; cartes NVIDIA de Volta à Blackwell ; `--expert-residency device|host|disk` ; `--expert-host-mib` : par défaut, sous Windows et WSL2, le bloc épinglé se limite à ce que le segment de mémoire partagée de la carte peut verrouiller, environ la moitié de la mémoire de Windows, moins 4 Gio ; le reste est lu dans le fichier), consulté le 2026-12-05. <https://github.com/iamwavecut/ninfer-all/blob/HEAD/docs/cli.md> ; jesdga95, *Basalt* (MIT ; cartes NVIDIA Blackwell, Linux et Windows ; ce qui ne tient pas en VRAM, les experts d'un MoE, va en RAM), consulté le 2026-12-05. <https://github.com/jesdga95/basalt> ; JustVugg, *colibri* (Apache-2.0 ; écrit en C, GPU facultatif, CUDA et Vulkan ; la carte garde les experts les plus sollicités et les couches denses, les autres experts sont lus sur le disque ; « open research platform »), consulté le 2026-12-05. <https://github.com/JustVugg/colibri>
[^5]: A. Raj, *I changed one llama.cpp flag, and my 8GB laptop GPU now runs a 35B model faster than I can read*, XDA, 2026-10-22 (Lenovo Legion 5, RTX 3070 Mobile 8 Go, RAM non indiquée ; Qwen3.6-35B-A3B UD-IQ4_XS, 16,50 Gio ; `llama-bench -ngl 99 -ncmoe 0,28 -p 512 -n 128 -r 3`, cache KV en q8_0 ; avec `-ncmoe 28` : 341,4 tokens/s en lecture du prompt et 32,8 en génération ; sans : 109,7 et 4,0 ; Qwen3.6-27B dense IQ4_XS : 38,8 et 0,75). <https://www.xda-developers.com/i-stopped-thinking-my-8gb-gpu-was-too-small-after-learning-to-offload-moe-llm-layers-to-ram/>
[^6]: iamwavecut, *NInfer-all — Inkling 2 Mini*, section « Experts in host memory » (poids de 15,1 Gio ; mesures de l'éditeur sur des machines louées, PCIe 4.0 ; NInfer-all / llama.cpp en tokens/s : RTX 5060 8 Go, génération 33,1 / 14,7, puis 28,8 / 14,4 après un prompt de 10 000 tokens ; RTX 5060 Ti 16 Go, 72,1 / 45,6 puis 64,4 / 43,8), consulté le 2026-12-05. <https://github.com/iamwavecut/ninfer-all/blob/HEAD/docs/inkling2.md> ; Thinking Machines, *Inkling 2 Mini* (Apache 2.0 ; 26,4 B de paramètres dont 3,4 B actifs par token, 8 experts sur 128 par couche), novembre 2026. <https://huggingface.co/thinkingmachines/Inkling-2-Mini>

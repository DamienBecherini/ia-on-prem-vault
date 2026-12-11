---
title: 🏎️ La Bande Passante Mémoire & Le "Memory Wall"
description: Analyse mathématique et matérielle du véritable goulot d'étranglement de l'inférence locale.
sidebar:
  order: 1
last_modified: "2026-12-11"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

> [!tip] En bref
> La limite de l'inférence locale n'est pas la puissance de calcul, c'est la vitesse de transfert mémoire. Multiplier les TFLOPS ne sert à rien si les données n'arrivent pas assez vite — c'est le "Memory Wall".

> [!info] Prérequis conseillé
> Ce chapitre suppose que vous savez comment un token est généré. Si ce n'est pas le cas, commencez par [[01-fondations/journey-of-a-prompt|🧠 Le Voyage d'un Prompt]].

Vous avez peut-être déjà entendu : *"Pour faire tourner un LLM, il faut un GPU puissant."* C'est vrai, mais incomplet. En pratique, **la carte la plus rapide du marché peut saturer et devenir aussi lente qu'une carte d'entrée de gamme** — si la mémoire ne suit pas.

C'est le paradoxe que ce chapitre va expliquer. Comprendre la bande passante mémoire, c'est comprendre pourquoi votre config génère 4 tokens/s au lieu de 40 — et comment y remédier.

En architecture système appliquée à l'IA, une réalité revient en permanence : en [[00-lexique/inference|inférence LLM]], la limite est souvent la **mémoire** avant le calcul brut[^1].

Ce phénomène est classiquement appelé **"Memory Wall"**. Pendant la génération auto-régressive, le GPU/CPU alterne des phases de calcul très rapides et des phases d'attente de données depuis la mémoire. Le débit final est donc fortement corrélé à la **bande passante mémoire** (Go/s), pas seulement aux TFLOPS[^1].

---

## 🧠 La Physique de l'Inférence : Prefill vs Decoding

Pour comprendre le goulot d'étranglement, il faut séparer deux phases :

```mermaid
graph TD
    A[Saisie du Prompt] --> B(Phase 1: Prefill)
    B -->|Calcul parallèle lourd| C[Calculé en TFLOPS]
    C --> D(Phase 2: Decoding / Génération)
    D -->|Lecture séquentielle de la RAM| E[Bloqué par la Bande Passante]
```


### 1. La Phase de "Prefill" (Ingestion du Prompt)
Le modèle traite le prompt d'entrée en parallèle (matrices de grande taille).
*   **Comportement matériel :** meilleure utilisation des unités de calcul.
*   **Facteur dominant :** mix calcul + mémoire, souvent plus favorable au calcul qu'en [[00-lexique/decoding|decoding]].

### 2. La Phase de "Decoding" (Génération Mot à Mot)
Le modèle génère un token puis recommence le cycle pour le token suivant. Ce processus est séquentiel.
*   **Comportement matériel :** lecture répétée des poids + gestion du [[00-lexique/kv-cache|KV Cache]] ; l'intensité arithmétique est plus faible qu'en [[00-lexique/prefill|prefill]].
*   **Facteur dominant :** la **bande passante mémoire**, surtout à batch faible[^1].

---

## 📐 L'Équation Mathématique du Débit

Pour dimensionner rapidement une machine, on utilise une borne supérieure :

$$\text{Vitesse Max (tokens/s)} = \frac{\text{Bande Passante Mémoire (Go/s)}}{\text{Taille du Modèle en Mémoire (Go)}}$$

> [!note] Approximation
> Cette formule est une **approximation de premier ordre** : elle n'intègre pas tous les effets runtime (kernel, KV cache, scheduler, batch, fragmentation, etc.).

### Cas Pratique : Modèle dense 70B en [[00-lexique/quantification-q4|quantification 4-bit (Q4)]]
Un modèle dense de 70B quantifié en 4-bit occupe environ **40 Go** en mémoire de poids (ordre de grandeur).

> [!note] Note importante
> Il n'existe pas de "Llama 4 70B" officiel. Llama 4 est publié en variantes MoE (Scout/Maverick). Pour un exemple dense 70B, la famille Llama 3.x est plus adaptée[^2].

1.  **Sur un PC classique (RAM DDR5 Dual Channel) :**
    *   Bande passante réelle : $\sim 100 \text{ Go/s}$
    *   Calcul : $\frac{100 \text{ Go/s}}{40 \text{ Go}} = \mathbf{2,5 \text{ tokens/s}}$ (borne théorique).
2.  **Sur un système AMD Ryzen AI Max+ PRO 495 (Gorgon Halo, ex. Framework Desktop 192 Go)[^3][^11] :**
    *   Bande passante réelle : $\sim 273 \text{ Go/s}$
    *   Calcul : $\frac{273 \text{ Go/s}}{40 \text{ Go}} = \mathbf{6,8 \text{ tokens/s}}$ (borne théorique).
3.  **Sur un Mac Studio M5 Max (mémoire unifiée haut de gamme) :**
    *   Bande passante : $614 \text{ Go/s}$ (annoncée par Apple en août 2026)[^4]
    *   Calcul : $\frac{614 \text{ Go/s}}{40 \text{ Go}} = \mathbf{15,4 \text{ tokens/s}}$ (borne théorique) ; un M5 Ultra ($1\ 200 \text{ Go/s}$) double cette borne à $\mathbf{30 \text{ tokens/s}}$[^4].
4.  **Sur une carte Nvidia RTX 5090 (VRAM GDDR7 dédiée - Blackwell) :**
    *   Bande passante réelle : $1\ 792 \text{ Go/s}$
    *   Calcul : $\frac{1792 \text{ Go/s}}{40 \text{ Go}} = \mathbf{44,8 \text{ tokens/s}}$ (borne théorique).
    *   *Exemple de bande passante seulement : au T3 2026 la RTX 5090 se négocie ≥ 5 000 $ (voir [[02-materiel/stations-multi-gpu|Stations Multi-GPU]]) — la RTX PRO 6000 Blackwell offre la même bande passante (1 792 Go/s) avec 96 Go [^12].*

---

## 🚀 Dépasser la borne : le décodage spéculatif

Un petit modèle (ou des têtes de prédiction intégrées au modèle, dites MTP) propose plusieurs tokens d'avance ; le grand modèle les vérifie tous en une seule lecture de ses poids. Quand les propositions sont justes, on obtient plusieurs tokens pour le prix d'une lecture : c'est le seul moyen courant de dépasser la borne « bande passante ÷ taille du modèle ». Le résultat ne change pas : la méthode produit la même distribution que le grand modèle seul (« without changing the distribution »)[^14] ; vLLM la dit « theoretically lossless up to the precision limits of hardware numerics »[^15].

- **Le gain dépend de la part des propositions acceptées.** Exemple publié dans llama.cpp, sur un DGX Spark avec un modèle Qwen3.6 en Q8 et ses têtes MTP : de 7,0 à 21,6 tokens/s sur du code (91 % acceptées), de 7,3 à 16,3 sur une explication (66 %) ; le traitement du prompt, lui, ralentit[^16].
- **Surtout utile à faible charge** : vLLM le recommande « under medium-to-low QPS (queries per second), memory-bound workloads »[^15]. Avec beaucoup d'utilisateurs simultanés, le GPU est déjà occupé et le gain fond.
- **Où le trouver** : vLLM (EAGLE, MTP, modèle brouillon, n-gramme)[^15] ; llama.cpp (`--spec-type draft-mtp`, `draft-eagle3`, ou un modèle brouillon avec `-md`)[^17] ; Ollama documente un paramètre `draft_num_predict` (non testé par le guide)[^18]. Certains modèles livrent leurs têtes MTP : Qwen3.8-27B a une version `27b-mtp` sur Ollama, Qwen4-35B-A3B inclut un module MTP (voir [[03-stack-logicielle/choose-your-model|Choisir son modèle]]).

## 📊 Le Grand Comparatif des Technologies de Stockage

Valeurs ci-dessous : ordres de grandeur utiles pour l'architecture (les performances réelles varient selon le stack logiciel et la charge).

| Technologie | Bande passante (ordre de grandeur) | Source | Impact pour l'inférence |
| :-- | :-- | :-- | :-- |
| **Ethernet 10 GbE** | $\sim 1,25 \text{ Go/s}$ | conversion 10 Gbit/s | trop faible pour "étendre" un modèle en ligne sans forte pénalité |
| **SSD NVMe PCIe 5.0** | $\sim 9{,}7 \text{ Go/s}$ sur le banc de SSD-LLaMA (9 Gio/s en lecture séquentielle), jusqu'à $\sim 14{,}8 \text{ Go/s}$ pour les plus rapides | [^13] | utile seulement pour lire les experts MoE absents du cache VRAM/RAM : génération à quelques tokens/s, voir [[00-lexique/offloading\|Offloading]] |
| **PCIe 5.0 x16** | $\sim 64 \text{ Go/s}$ (par direction) | spécification bus | devient un goulot lors des transferts fréquents CPU↔GPU |
| **RAM DDR5 desktop** | $\sim 80$ à $100 \text{ Go/s}$ | plateformes dual-channel typiques | capacité élevée, débit limité pour grands LLM |
| **Mémoire unifiée AMD Ryzen AI Max PRO 400** | jusqu'à $\sim 273 \text{ Go/s}$ | [^3] | compromis capacité/débit intéressant en x86 |
| **Mémoire unifiée NVIDIA DGX Spark (LPDDR5x)** | $\sim 273 \text{ Go/s}$ | [^7] | même classe que l'APU AMD ; CUDA et FP4 natifs |
| **Mémoire unifiée Apple M5 Max / M5 Ultra** | $614$ à $1\ 200 \text{ Go/s}$ | [^4] | excellent débit local sans offload PCIe |
| **VRAM RTX 5090 (GDDR7)** | $\sim 1{,}79 \text{ To/s}$ | [^5][^6] | très haut débit pour decoding rapide |

Deux remarques datées (T4 2026). Intel prépare un GPU d'inférence « capacité d'abord » (Crescent Island, voir [[02-materiel/stations-multi-gpu|🧩 Stations Multi-GPU]]) dont la bande passante n'est pas publiée : la formule ci-dessus dit déjà qu'il sera limité en decode mono-requête et pertinent en batch. Et la RAM n'est plus l'option bon marché du tableau : la DRAM augmente encore chaque trimestre (voir [[04-blueprints/tco-comparison|💰 Combien ça coûte]]), si bien que l'arbitrage « capacité vs bande passante » se fait désormais aussi en euros par Go.

---

## Les Limites du Clustering Réseau

> [!warning] Point de rupture
> Dès qu'on cumule la mémoire de plusieurs machines, l'interconnexion devient le point de rupture :
>
> 1.  **Le câble peut dominer toute la chaîne :** une liaison 10 GbE plafonne autour de 1,25 Go/s, très loin des centaines de Go/s des mémoires locales.
> 2.  **[[00-lexique/rdma|RDMA]] est clé en environnement pro :** RoCE/InfiniBand réduit le coût CPU des transferts et améliore la latence inter-nœuds. Entre Mac, le RDMA est aussi disponible sur Thunderbolt 5 depuis macOS 26.2 (backend JACCL de MLX)[^10].

> [!tip] Conseil de l'Architecte
> Dans tout déploiement on-premise, la méthode [[03-stack-logicielle/rag-and-agents|RAG]] est une alliée clé de la bande passante. En n'injectant dans le contexte que les passages pertinents (plutôt que des documents entiers), on évite de saturer la mémoire avec des données inutiles et on maintient le [[00-lexique/ttft|TTFT]] sous contrôle.

---

## 📚 Sources et Références

[^1]: Amir Gholami et al., *AI and Memory Wall* (arXiv:2403.14123), 2024. <https://arxiv.org/abs/2403.14123>
[^2]: Meta, *Llama 4 Model Card* (Scout/Maverick, MoE, pas de variante "70B" dense), 2025. <https://raw.githubusercontent.com/meta-llama/llama-models/main/models/llama4/MODEL_CARD.md>
[^3]: ServeTheHome, *AMD Ups Ante With 192GB Ryzen AI Max PRO 400 Chips for AI Systems*, 2026. <https://www.servethehome.com/amd-reveals-ryzen-ai-max-pro-400-series-192gb-ram-for-ai-systems/>
[^4]: Apple, *Mac Studio — Technical Specifications* (M5 Max 614 Go/s, M5 Ultra 1,2 To/s ; la page décrit la génération M5 depuis le 2026-08-25, les valeurs M4 Max 546 Go/s / M3 Ultra 819 Go/s restent sur la fiche « Mac Studio (2025) »), relue le 2026-10-09. <https://www.apple.com/mac-studio/specs/> · Apple Support, *Mac Studio (2025) — Tech Specs*. <https://support.apple.com/en-us/122211>
[^5]: NVIDIA, *GeForce RTX 5090 product page* (32 GB GDDR7, bus 512-bit, TGP 575 W). <https://www.nvidia.com/fr-fr/geforce/graphics-cards/50-series/rtx-5090/>
[^6]: TechPowerUp, *NVIDIA GeForce RTX 5090 Specs* (bandwidth mémoire 1.79 TB/s), 2026. <https://www.techpowerup.com/gpu-specs/geforce-rtx-5090.c4216>
[^7]: NVIDIA, *DGX Spark* — page produit (Grace Blackwell GB10, 128 Go LPDDR5x, ~273 Go/s, FP4 natif), relue le 2026-10-09. <https://www.nvidia.com/en-us/products/workstations/dgx-spark/>
[^10]: Apple MLX, *Distributed Communication* (« Starting from macOS 26.2, RDMA over thunderbolt is available » ; backend JACCL), consulté le 2026-10-10. <https://ml-explore.github.io/mlx/build/html/usage/distributed.html>
[^11]: AMD, *AMD Ryzen AI Max+ PRO 495* — fiche produit (192 Go LPDDR5X-8533, bus 256-bit), consultée le 2026-10-09. <https://www.amd.com/en/products/processors/laptop/ryzen-pro/ai-max-pro-400-series/amd-ryzen-ai-max-plus-pro-495.html> · Framework, *The 192GB Framework Desktop is open for pre-order* (précommandes du 2026-09-30, livraisons novembre 2026), 30 septembre 2026. <https://frame.work/blog/192gb-framework-desktop-open-for-pre-order>
[^12]: Tom's Hardware, *Nvidia's RTX 5090 vanishes from online retail in the US — third-party sellers now demand as much as $9,500* (MSRP 1 999 $), 14 septembre 2026. <https://www.tomshardware.com/pc-components/gpus/nvidias-rtx-5090-vanishes-from-online-retail-in-the-us-third-party-sellers-now-demand-as-much-as-usd9-500-for-nvidias-fastest-gpu> · NVIDIA, *RTX PRO 6000 Blackwell Workstation Edition* (96 Go GDDR7 ECC, 1 792 Go/s). <https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/>
[^13]: F. Liang et al., *SSD-LLaMA: SSD-Native Inference for Trillion-Parameter MoE at 1+ Token/s on a Consumer PC* (banc : RTX 5090, 16–32 Go de RAM, NVMe 4 To jusqu'à 9 Gio/s en lecture séquentielle ; jusqu'à 14,8 Go/s pour les SSD PCIe 5.0 les plus rapides ; Kimi-K2.7-Code, 543,6 Gio, à 1,03 token/s en génération avec 32 Go de RAM), arXiv:2609.18110, 16 septembre 2026. <https://arxiv.org/abs/2609.18110>
[^14]: Leviathan, Kalman, Matias (Google), *Fast Inference from Transformers via Speculative Decoding* (« without changing the distribution » ; « 2X-3X acceleration » sur T5-XXL), 2022. <https://arxiv.org/abs/2211.17192>
[^15]: vLLM Docs, *Speculative Decoding* (EAGLE, MTP, modèle brouillon, n-gramme ; « to reduce inter-token latency under medium-to-low QPS (queries per second), memory-bound workloads » ; « theoretically lossless up to the precision limits of hardware numerics »), consulté le 2026-12-07. <https://docs.vllm.ai/en/latest/features/speculative_decoding/>
[^16]: llama.cpp, PR #22673 *llama + spec: MTP Support* (fusionnée le 2026-05-16 ; mesures sur DGX Spark ; « Prompt processing (PP) speed typically takes a negative hit when MTP is enabled »). <https://github.com/ggml-org/llama.cpp/pull/22673>
[^17]: llama.cpp, *Speculative decoding* (`--spec-type` : `draft-mtp`, `draft-eagle3`… ; modèle brouillon `-md`), consulté le 2026-12-07. <https://github.com/ggml-org/llama.cpp/blob/master/docs/speculative.md>
[^18]: Ollama, *Modelfile* (« draft_num_predict | Maximum number of speculative draft tokens to predict per step when a draft model is available »), consulté le 2026-12-07. <https://github.com/ollama/ollama/blob/main/docs/modelfile.mdx>

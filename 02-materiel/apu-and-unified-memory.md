---
title: 🧠 APU & Mémoire Unifiée
description: "Comparatif des puces Apple Silicon M5 Max / M5 Ultra, des APU AMD Ryzen AI Max PRO 400 et de NVIDIA Grace Blackwell (DGX Spark) pour l'inférence de grands LLM."
sidebar:
  order: 1
last_modified: "2026-12-16"
prerequisites:
  - "00-lexique/vram"
  - "01-fondations/memory-bandwidth"
  - "01-fondations/quantization-4bit-8bit"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

> [!tip] En bref
> Un ordinateur classique a deux mémoires séparées : celle du processeur et celle de la carte graphique, qui fait tourner l'IA et dont la taille limite les modèles utilisables. Certaines machines récentes (Mac Studio d'Apple, PC à puce AMD, NVIDIA DGX Spark) n'ont qu'une seule grande mémoire partagée, souvent 128 Go ou plus, soit quatre fois celle de la carte graphique grand public la plus puissante. Un poste de bureau silencieux peut donc faire tourner des modèles d'IA qui demandaient jusqu'ici un serveur. Le bon choix dépend surtout des logiciels que votre équipe utilise déjà, plus que de la quantité de mémoire.

Pour un déploiement souverain d'IA en entreprise, la **[[00-lexique/unified-memory|mémoire unifiée]]** (une seule mémoire partagée par tous les composants de la puce) est l'une des ruptures matérielles les plus importantes de la décennie.

Sur un PC classique, le modèle est d'abord chargé dans la [[00-lexique/ram|RAM]] (la mémoire du processeur), puis copié dans la [[00-lexique/vram|VRAM]] (la mémoire de la carte graphique) par le bus [[00-lexique/pcie|PCIe]], le « tuyau » qui relie les deux. Les machines à mémoire unifiée suppriment cette copie. Leur puce est un [[00-lexique/soc|SoC]] (*system on a chip* : presque tout un ordinateur sur une seule puce), qu'AMD appelle [[00-lexique/apu|APU]]. Le processeur central (CPU), le processeur graphique (GPU) qui calcule l'IA et un accélérateur IA ([[00-lexique/npu|NPU]]) y partagent la même mémoire, de type **[[00-lexique/lpddr5x|LPDDR5X]]** (mémoire basse consommation soudée près de la puce).

Cette mémoire monte jusqu'à **192 Go** sur les plateformes AMD Ryzen AI Max PRO 400, et jusqu'à **512 Go** sur le Mac Studio M5 Ultra [^1][^2][^4][^17]. Ce dernier atteint 1,2 To/s de [[00-lexique/memory-bandwidth|bande passante mémoire]], le débit entre la mémoire et la puce [^4][^17]. C'est une façon simple d'exécuter un modèle de 70 milliards de paramètres (« 70B ») ou plus sur une machine de bureau silencieuse, sans serveur GPU de datacenter. Il faut pour cela le [[00-lexique/quantification|quantifier]], c'est-à-dire le compresser en réduisant la précision de ses nombres : Llama 3.1 70B en [[00-lexique/quantification-q4|Q4_K_M]] pèse ainsi ~40 Go de poids [^3].

> [!note] Lien connexe
> Pour le dimensionnement mémoire (poids + KV cache), voir [[01-fondations/quantization-4bit-8bit|Quantification]] et [[01-fondations/kv-cache-and-context|KV Cache]].

---

## ⚔️ Le Paysage Matériel : Apple Silicon, AMD Gorgon Halo et NVIDIA DGX Spark

Trois écosystèmes se partagent la mémoire unifiée hautes performances au T4 2026 :

### 1. Apple Silicon (Mac Studio M5, août 2026)
Apple intègre CPU, GPU et NPU sur un même package et loge la mémoire unifiée dans le boîtier de la puce, une conception présentée dès la puce M1 [^29]. Le Mac Studio M5 a été annoncé le 2026-08-25 [^17].

*   **Deux puces :** M5 Max (jusqu'à **128 Go**, **614 Go/s**) et M5 Ultra (**96, 256 ou 512 Go**, **1,2 To/s**) ; l'option 512 Go, commandable depuis le 28 octobre 2026, coûte à partir de 25 079 € TTC en France [^4][^17][^33]. Détail et prix : tableau d'arbitrage ci-dessous.
*   **Forces :** bande passante très élevée, écosystèmes **MLX** (le framework d'IA d'Apple pour ses puces) et **Metal** (son interface de calcul GPU) matures, silence et faible consommation [^17].
*   **Limites :** macOS (système d'exploitation imposé), mémoire non évolutive (soudée), tarif élevé en configuration 128 Go+ [^4].

### 2. AMD Ryzen AI Max PRO 400 (« Gorgon Halo »)
Refresh professionnel de la plateforme **Strix Halo** (Zen 5 + RDNA 3.5) ; au T4 2026 le flagship Max+ PRO 495 est référencé chez AMD et proposé dans le Framework Desktop 192 Go, en précommande : au 2026-12-14, la boutique française de Framework affiche le lot 3 à partir de 7 659 € TTC, expédition en décembre [^1][^2][^18][^36].

*   **Architecture :** jusqu'à **16 cœurs Zen 5** et GPU intégré (iGPU) **Radeon 8065S** à 40 unités de calcul (CU) sur le modèle phare **Max+ PRO 495**, mémoire LPDDR5X-8533 sur bus **256-bit** : jusqu'à **192 Go** unifiés (128 Go sur la série 300), dont **160 Go** réservables comme VRAM, à **~273 Go/s** (~256 Go/s théoriques sur Strix Halo 128 Go) [^1][^2].
*   **Forces :** architecture x86 des PC, ouverte (Linux / Windows / Docker natif), rapport capacité/prix encore attractif mais en dégradation rapide : la plateforme de développement **Ryzen AI Halo** 128 Go s'est vendue 3 999 $ US (juillet 2026) et le Framework Desktop 128 Go est affiché 3 889 € TTC et en rupture au 2026-12-11 — la flambée de la LPDDR5X se répercute sur toutes les capacités [^18][^20][^25].
*   **Limites :** bande passante ~**2,2× inférieure** au M5 Max (614 Go/s) et ~4,4× au M5 Ultra (1,2 To/s) — le décodage des modèles denses 70B reste memory-bound, c'est-à-dire limité par la mémoire (~5 [[00-lexique/tokens-per-second|tok/s]] mesurés sur Strix Halo 395, profil similaire attendu sur PRO 400) [^2][^4][^6].

### 3. NVIDIA Grace Blackwell (DGX Spark)

Le **DGX Spark** est le premier produit NVIDIA combinant un SoC ARM (architecture de processeur issue des smartphones) et un GPU Blackwell sur un boîtier de bureau [^14].

*   **Architecture :** SoC **Grace Blackwell** (GB10) — CPU ARM 20 cœurs (Grace) + GPU Blackwell, co-développé avec MediaTek, gravé en 3 nm par TSMC (le fondeur taïwanais) [^14].
*   **Mémoire unifiée LPDDR5x :** **128 Go** sur le DGX Spark ; une déclinaison **64 Go** (même GB10, modèles jusqu'à ~100 B paramètres selon NVIDIA, ~200 B à deux unités reliées par leurs ports QSFP : un lien réseau haut débit), vendue exclusivement par les OEM (Acer, ASUS, Dell, Gigabyte, HP, MSI) depuis le 2026-10-23 [^14][^16][^28]. La DGX Station monte à **748 Go** pour des modèles > 400B [^14].
*   **Consommation :** alimentation 240 W, TDP (puissance à dissiper) du GB10 ~140 W (DGX Spark) — contre > 1 000 W pour une station bi-GPU discrète [^14].
*   **[[00-lexique/quantification|FP4]] natif (Blackwell) :** nombres codés sur 4 bits, un format de quantification. Contrairement à l'architecture Ada Lovelace (RTX 4090 — FP4 émulé), Blackwell implémente le FP4 dans le silicium — sans surcoût logiciel [^15].
*   **Scale-out ConnectX-7 200 Gbps :** ConnectX-7 est la carte réseau intégrée de NVIDIA ; deux ports QSFP permettent de relier jusqu'à **quatre** DGX Spark en anneau, sans switch externe (512 Go agrégés, modèles jusqu'à ~700B selon NVIDIA). Depuis le 22 octobre 2026, NVIDIA prend aussi officiellement en charge les clusters de **huit** nœuds reliés par un switch (1 To agrégé, de quoi charger GLM 5.3 complet, 753B) [^14][^34].
*   **Logiciel NVIDIA Sync :** environnement [[00-lexique/cuda|CUDA]] (la plateforme logicielle des GPU NVIDIA) complet pré-installé pour réduire la friction au démarrage.

NVIDIA et Microsoft commercialisent le **RTX Spark**, distinct du DGX Spark : GPU Blackwell RTX jusqu'à 6 144 cœurs, CPU Grace jusqu'à 20 cœurs, jusqu'à **128 Go** de mémoire unifiée, sous **Windows** avec CUDA complet, en portables et, depuis le 2026-11-18, en postes de bureau compacts [^26][^35]. Microsoft précise que le 1 [[00-lexique/tflops|PFLOPS]] FP4 annoncé suppose la sparsité et que le GPU n'adresse qu'une partie des 128 Go ; sa **Surface RTX Spark Dev Box** (128 Go) coûte 5 999 $, aux États-Unis uniquement [^27]. Le guide de portage de NVIDIA donne pour la mémoire une interface de 256 bits et une bande passante de 300 Go/s [^37].

---

## 🏎️ Pourquoi l'unifié supprime le « goulot PCIe » ?

La copie RAM → PCIe → VRAM d'un PC à GPU discret et sa suppression en mémoire unifiée sont détaillées, schémas à l'appui, dans [[01-fondations/unified-memory-vs-ram-vs-vram|⚔️ Mémoire Unifiée vs RAM vs VRAM]] ; le compromis : une bande passante **partagée** et **inférieure** à une VRAM GDDR7 dédiée, mais une **capacité** bien plus grande par machine [^11].

> [!note] Unifiée ne veut pas dire « plus proche »
> « Unifiée » signifie qu'il n'y a qu'**une seule réserve de mémoire**, partagée par le processeur et la partie graphique de la puce, pas que cette mémoire soit plus proche qu'ailleurs. Son emplacement varie. Apple la loge dans le boîtier même de la puce depuis la M1 [^29]. Chez AMD (Ryzen AI Max), elle est soudée sur la carte mère : Framework n'a pas trouvé de moyen d'obtenir un tel débit avec des barrettes amovibles [^30]. Rapprocher la mémoire aide donc à aller vite, mais ne suffit pas. La VRAM d'une carte graphique est, elle aussi, installée tout près de son GPU, et elle est bien plus rapide (1 792 Go/s sur une RTX PRO 6000 [^31], contre 273 à 1 200 Go/s pour les machines de cette page). La [[00-lexique/hbm|HBM]] des accélérateurs de centre de données va plus vite encore (4,8 To/s sur un NVIDIA H200 [^32]). L'atout décisif de la mémoire unifiée pour l'IA est la **capacité** offerte au GPU (128 Go et plus, contre 32 Go sur la meilleure carte grand public), tandis que la **bande passante** fixe la vitesse de génération en [[00-lexique/tokens-per-second|tokens par seconde]]. En pratique : la mémoire unifiée l'emporte quand le modèle est trop gros pour la carte graphique ; quand il y tient, la carte graphique reste plus rapide.

---

## 🛠️ Guide Pratique : Configurer l'allocation mémoire GPU

Les OS (systèmes d'exploitation) limitent par défaut la part de RAM unifiée utilisable par le GPU — il faut relever ce plafond pour les LLM lourds.

### 1. Côté AMD (Ryzen AI Max 300 / PRO 400)
Sur Strix Halo et Gorgon Halo, l'allocation se règle dans le **BIOS** (réglage *UMA Frame Buffer Size*, libellé variable selon l'OEM) : sur un système **192 Go**, AMD documente jusqu'à **160 Go** pour le GPU et **32 Go** pour l'OS [^1][^2].

> [!warning] Piège : trop peu de mémoire laissée au système
> Réserver 160 Go au GPU sur une machine de 192 Go ne laisse que 32 Go au système. Pendant qu'il lit un gros fichier [[00-lexique/gguf|GGUF]], Linux en garde une copie dans la mémoire libre, le **page cache** : la mémoire paraît pleine, mais le noyau reprend cette place dès qu'un programme en a besoin[^45]. Ce cache ne fait donc pas planter la machine. Ce qui provoque un OOM (*out of memory*, plantage faute de mémoire), ce sont les allocations qui ne se libèrent pas : poids copiés en RAM quand le moteur n'utilise pas `mmap`, cache des conversations, tampons de calcul, autres logiciels. Marge prudente : laisser **10 à 15 % de la RAM totale** hors allocation GPU, soit ~20–28 Go sur un système de 192 Go.

Les guides Strix Halo 395 restent la référence pratique pour llama.cpp/Vulkan/ROCm (la pile logicielle GPU d'AMD, équivalent de CUDA), et [[00-lexique/sglang|SGLang]] publie depuis la v0.5.20 une image ROCm pour `gfx1151` (Strix Halo) [^6][^18][^19].

### 2. Côté Apple Silicon (macOS)
Par défaut, macOS plafonne la **working set Metal** du GPU à environ **75 %** de la RAM unifiée (via `recommendedMaxWorkingSetSize`) — sur 128 Go, seuls ~96 Go sont exploitables sans tweak [^12][^13].

Pour relever la limite (ex. **~120 Go** sur une machine 128 Go), la commande documentée par la communauté llama.cpp/MLX est :

```bash
# Valeur en MÉGABYTES (ex. 120 Go → 120 × 1024 = 122880)
sudo sysctl iogpu.wired_limit_mb=122880
```

*   **Laisser 8–16 Go** au système pour éviter pression mémoire / swap [^12][^13].
*   La modification est **volatile** (perdue au reboot) ; pour la persistance, utiliser un LaunchDaemon ou équivalent — non supporté officiellement par Apple [^12][^13].

---

## 📊 Arbitrage Économique et Performance

*Comparaison de stations unifiées pour **Llama 3.1 70B Q4_K_M** (~40 Go de poids). Vitesses = **décodage** (génération), ordres de grandeur mesurés ou publiés — varient selon backend (MLX vs llama.cpp vs CUDA), contexte et build.*

| Critère | Mac Studio (M5 Max 128 Go) | Mac Studio (M5 Ultra 256–512 Go) | AMD Ryzen AI (Halo / PRO 400) | **NVIDIA DGX Spark (64 / 128 Go)** |
| :--- | :--- | :--- | :--- | :--- |
| **Puce (config LLM)** | M5 Max 18c/40c GPU [^4] | M5 Ultra 36c/80c GPU [^4] | Ryzen AI Max+ PRO 495 [^1][^2] | Grace Blackwell SoC (GB10) [^14] |
| **RAM unifiée max** | 128 Go [^4] | 512 Go (paliers 96 / 256 / 512 Go) [^4][^17] | 192 Go [^1][^2] | **64 ou 128 Go LPDDR5x** [^14][^16] |
| **VRAM GPU max allouable** | ~120 Go (`sysctl`, 128 Go machine) [^12] | ~75 % par défaut ; jusqu'à RAM − 8–16 Go via `sysctl` (~240 Go sur 256 Go, ~496 Go sur 512 Go) [^12][^13] | **160 Go** (BIOS max) — en pratique ~130–140 Go [^1][^2] | ~64 / ~128 Go (accès CUDA direct) [^14] |
| **Bande passante** | **614 Go/s** (460 Go/s avec le GPU 32 cœurs) [^4][^17] | **1,2 To/s** [^4][^17] | **~273 Go/s** [^1][^2] | **~273 Go/s** [^14] |
| **Débit 70B Q4 (decode)** | **≤ ~15 tok/s** (borne 614 Go/s ÷ 40 Go ; pas de mesure trouvée au 2026-12-15) [^4] | **≤ ~30 tok/s** (borne 1,2 To/s ÷ 40 Go ; pas de mesure trouvée au 2026-12-15) [^4] | **~5 tok/s** (Strix Halo 395) [^6][^40] | **4,7 tok/s** (Dell Pro Max GB10) [^40] |
| **Débit 7B Q4 (decode), même test, relevé le 2026-12-15** | **120 tok/s** (GPU 40 cœurs) [^41] | **179 tok/s** (GPU 80 cœurs) [^41] | **50 tok/s** (Strix Halo 395) [^42] | **57 tok/s** [^43] |
| **FP4 natif** | ❌ | ❌ | ❌ | ✅ Blackwell [^15] |
| **Scale-out** | ✅ [[00-lexique/thunderbolt\|Thunderbolt 5]] [[00-lexique/rdma\|RDMA]] (macOS 26.2+, jusqu'à 4 Mac Studio) [^17] | ✅ Thunderbolt 5 RDMA (macOS 26.2+, jusqu'à 4 Mac Studio) [^17] | ❌ | ✅ ConnectX-7 200 Gbps, jusqu'à 4 nœuds en anneau, 8 avec switch (depuis le 2026-10-22) [^14][^34] |
| **OS** | macOS | macOS | **Linux / Windows** [^1][^2] | Linux (CUDA) [^14] |
| **Tarif indicatif** | à partir de 2 499 $ US (base 36 Go) ; config 128 Go : 5 859 € TTC en France au 2026-12-14 [^17][^38] | à partir de 5 499 $ US (96 Go) ; 512 Go : à partir de 22 299 $ US (M5 Ultra 36c/80c obligatoire) ; 256 Go : 10 999 € TTC en France avec la puce de base (30c/64c), 12 429 € avec la 36c/80c, au 2026-12-14 [^17][^33][^38] | **~3 900 €** (128 Go, rupture au 2026-12) · **à partir de 7 659 € TTC** (192 Go, boutique française au 2026-12-14, lot 3 expédié en décembre ; 6 799 à 7 449 $ à l'ouverture des précommandes) [^18][^20][^23][^36] | **≈ 6 950 $** (128 Go, au 2026-10-02) · 4 999 $ (64 Go, OEM, dès le 2026-10-23) [^14][^16] |

> [!note] Lecture des chiffres
> En 70B, les débits des Mac sont des **bornes théoriques** (bande passante ÷ poids du modèle), pas des mesures. Au 2026-12-15, des mesures existent pour des modèles plus petits : la ligne 7B du tableau, et Qwen3.8-27B en 4 bits sur un M5 Ultra, à 55 tok/s avec MLX et 48 avec llama.cpp [^44]. Chaque mesure vient d'un seul poste. NVIDIA ne publie pas de débit officiel pour le DGX Spark, seulement un tableau de capacité (1 × 128 Go ≈ 200 B paramètres, 2 × ≈ 400 B, 4 × ≈ 700 B) [^14] : les débits donnés ici viennent de l'auteur de llama.cpp (7B) et de Jeff Geerling (70B). La méthode de calcul de la borne est détaillée dans [[01-fondations/unified-memory-vs-ram-vs-vram|Mémoire unifiée vs RAM vs VRAM]].

> [!note] Pour un agent, comptez aussi la lecture du contexte
> Ce tableau compare la génération. Or un agent lit sans cesse du texte nouveau : résultats d'outils, fichiers, pages. Artificial Analysis a rejoué des sessions d'agent réelles sur quatre machines (septembre 2026 : un seul agent, modèles en 4 bits, contexte jusqu'à ~56 000 tokens). Avec Qwen3.8-27B, cette lecture ([[00-lexique/prefill|prefill]]) prend 22 à 41 % du temps total ; quand un outil renvoie un gros fichier, l'agent attend jusqu'à 24 secondes sur un Ryzen AI Halo de 128 Go et 39 secondes sur un MacBook Pro M5 Pro de 64 Go, contre environ 2 secondes sur une RTX 5090. Sur la session entière, la RTX 5090 termine plus de 3,5 fois plus vite que les autres machines, dans la limite de ses 32 Go, et le DGX Spark 1,4 à 1,7 fois plus vite que le Halo sur trois modèles sur quatre. Un [[00-lexique/moe|MoE]] à 3B actifs (Qwen3.6-35B-A3B) est le plus rapide sur chaque machine, de l'ordre de 2 à 3 fois plus que le 27B dense[^39].

> [!warning] Prix mémoire en hausse (T4 2026)
> La DRAM (les puces de mémoire vive) renchérit encore chaque trimestre (voir [[04-blueprints/tco-comparison|💰 Combien ça coûte]]) et Framework prévient que « le prix de la mémoire pour toutes les capacités continuera d'augmenter sur les six prochains mois » [^18]. Les tarifs de ce tableau sont donc à relire à chaque achat ; la mémoire soudée se paie désormais au prix fort.

---

## 📋 Le Conseil de l'Architecte

Pour un déploiement souverain on-premise :

1.  **Souveraineté x86 + Docker (AMD Halo / PRO 400) :** si la stack repose sur **Linux, Docker et Python**, la plateforme AMD est la plus rationnelle : 160 Go VRAM allouables, écosystème ouvert, prix inférieur au Mac Studio équivalent en capacité [^1][^2][^7]. Acceptez un débit **~5 tok/s** sur un 70B dense — privilégiez les **MoE** (Qwen3.5-A3B, etc.) pour l'interactivité [^6].
2.  **Vitesse et confort (Mac Studio) :** pour le meilleur ressenti sur un **70B dense** (borne théorique de ~30 tok/s sur M5 Ultra, pas de mesure trouvée), le **Mac Studio M5 Ultra 256–512 Go** (1,2 To/s) reste la référence de bande passante unifiée au T4 2026 ; le **M5 Max 128 Go** (614 Go/s) est un excellent compromis si 128 Go suffisent [^4][^17]. Budget macOS et conteneurs à anticiper.
3.  **CUDA + FP4 + scale-out (NVIDIA DGX Spark) :** si votre équipe est déjà dans l'écosystème NVIDIA (CUDA, TensorRT, vLLM), le DGX Spark offre 128 Go LPDDR5x accessibles nativement via CUDA, le FP4 natif Blackwell, et la possibilité d'interconnecter jusqu'à quatre boîtiers en anneau via ConnectX-7 200 Gbps sans switch, et jusqu'à huit avec un switch depuis octobre 2026 [^14][^34]. Il n'est pas le meilleur choix pour l'inférence pure sur modèles ≤ 34B : une station à GPU discret (RTX 5090, RTX PRO 6000) reste plus rapide à ce cas d'usage — à un prix désormais comparable ou supérieur au T4 2026 (voir [[02-materiel/stations-multi-gpu|🧩 Stations Multi-GPU]]).
4.  **Dimensionnez dès l'achat :** la mémoire LPDDR5X est **soudée** — impossible d'upgrader après coup. Prévoyez marge pour **poids + KV cache + système** (voir chapitres fondations). Sur un système 192 Go AMD, allouer 160 Go au GPU laisse 32 Go système — suffisant pour une machine dédiée à l'IA, serré si d'autres logiciels y tournent.

---

## 📚 Sources et Références

[^1]: AMD, *AMD Ryzen AI Max+ PRO 495* — fiche produit, consultée le 2026-10-09 · AMD, *AAI 2026: AMD Delivers Full-Stack Compute for the Agentic AI Era*, 2026-07-23. <https://www.amd.com/en/products/processors/laptop/ryzen-pro/ai-max-pro-400-series/amd-ryzen-ai-max-plus-pro-495.html> · <https://ir.amd.com/news-events/press-releases/detail/1294/aai-2026-amd-delivers-full-stack-compute-for-the-agentic-ai-era>
[^2]: ServeTheHome, *AMD Ups Ante With 192GB Ryzen AI Max PRO 400 Chips for AI Systems*, mai 2026. <https://www.servethehome.com/amd-reveals-ryzen-ai-max-pro-400-series-192gb-ram-for-ai-systems/>
[^3]: Ollama, *llama3.1:70b* (Q4_K_M, 43 Go, soit 40 Gio), lu le 2026-12-15. <https://ollama.com/library/llama3.1:70b>
[^4]: Apple, *Mac Studio — Technical Specifications*, relu le 2026-10-09. <https://www.apple.com/mac-studio/specs/>
[^6]: ignasivt, *Strix Halo Guide*, 2026. <https://github.com/ignasivt/strix-halo-guide>
[^7]: TweakTown, *AMD launches Ryzen AI Max PRO 400 — up to 192GB unified memory*, mai 2026. <https://www.tweaktown.com/news/111752/amd-launches-the-ryzen-ai-max-pro-400-series-of-cpus-up-to-16-cores-with-192gb-of-unified-memory/index.html>
[^11]: NVIDIA Technical Blog, *Mastering LLM Techniques: Inference Optimization* (goulots mémoire, quantification), novembre 2023. <https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/>
[^12]: ggml-org/llama.cpp, *Issue #16646* (`iogpu.wired_limit_mb`), 2025. <https://github.com/ggml-org/llama.cpp/issues/16646>
[^13]: ivanopcode, *Override macOS Metal VRAM cap* (`iogpu.wired_limit_mb`, tableaux par RAM), 2025. <https://github.com/ivanopcode/devnote-override-macos-metal-vram-cap>
[^14]: NVIDIA, *DGX Spark* — page produit officielle, relue le 2026-10-09. <https://www.nvidia.com/en-us/products/workstations/dgx-spark/>
[^15]: NVIDIA, *NVIDIA Blackwell Architecture Technical Brief*. <https://resources.nvidia.com/en-us-blackwell-architecture>
[^16]: ServeTheHome, *NVIDIA DGX Spark 64GB Launched and Big 128GB GB10 Price Increases*, 3 octobre 2026. <https://www.servethehome.com/nvidia-dgx-spark-64gb-launched-and-big-128gb-gb10-price-increases/>
[^17]: Apple Newsroom, *Apple introduces new Mac Studio with M5 Max and M5 Ultra*, 25 août 2026. <https://www.apple.com/newsroom/2026/08/apple-introduces-new-mac-studio-with-m5-max-and-m5-ultra/>
[^18]: Framework, *The 192GB Framework Desktop is open for pre-order*, 30 septembre 2026. <https://frame.work/blog/192gb-framework-desktop-open-for-pre-order>
[^19]: SGLang Project, *Release v0.5.20*, 18 septembre 2026. <https://github.com/sgl-project/sglang/releases/tag/v0.5.20>
[^20]: Framework, *Framework Desktop — AMD Ryzen AI Max+ 395* (128 Go 3 889 € TTC, « En rupture de stock »), relevé le 2026-12-11. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax300>
[^23]: Phoronix, *Framework Desktop With AMD Ryzen AI Max+ PRO 495 "Gorgon Halo" Now Available For Pre-Order* (192 Go : 6 799 $ DIY / 7 449 $ monté), 30 septembre 2026. <https://www.phoronix.com/news/Framework-Desktop-Gorgon-Halo>
[^25]: Tom's Hardware, *AMD challenges Nvidia's DGX Spark with $3,999 Ryzen AI Halo*, juillet 2026. <https://www.tomshardware.com/desktops/mini-pcs/amd-challenges-nvidias-dgx-spark-with-usd3-999-ryzen-ai-halo-with-windows-11-support-strix-halo-desktop-undercuts-nvidia-by-usd700-packs-128gb-of-unified-memory>
[^26]: NVIDIA Blog, *NVIDIA, Microsoft Kick Off a New Beginning for Windows PCs With RTX Spark and AI Agents*, 7 octobre 2026. <https://blogs.nvidia.com/blog/local-ai-rtx-spark-microsoft-windows-event/>
[^27]: Microsoft Devices Blog, *Pre-order our most powerful Surface devices ever*, 7 octobre 2026. <https://blogs.windows.com/devices/2026/10/07/pre-order-our-most-powerful-surface-devices-ever/>
[^28]: NVIDIA Blog, *NVIDIA DGX Spark 64GB Gives Developers More Ways to Build and Scale Local AI*, 2 octobre 2026. <https://blogs.nvidia.com/blog/local-ai-dgx-spark-64gb-sync/>
[^29]: Apple Newsroom, *Apple unleashes M1*, 10 novembre 2020. <https://www.apple.com/newsroom/2020/11/apple-unleashes-m1/>
[^30]: Framework, *Introducing the Framework Desktop*, 25 février 2025. <https://frame.work/blog/introducing-the-framework-desktop>
[^31]: NVIDIA, *RTX PRO 6000 Blackwell Workstation Edition* — page produit (96 Go GDDR7 ECC, 1 792 Go/s), consultée le 2026-10-12. <https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/>
[^32]: NVIDIA, *H200 Tensor Core GPU* — page produit (141 Go HBM3e, 4,8 To/s), consultée le 2026-10-12. <https://www.nvidia.com/en-us/data-center/h200/>
[^33]: MacRumors, *Mac Studio With M5 Ultra Now Available With 512GB RAM for $22,299*, 28 octobre 2026 · MacGeneration, *Mac Studio M5 Ultra : l'option 512 Go de RAM coûte plus cher qu'un second Mac Studio*, 4 novembre 2026 · Apple Support, *Mac Studio (M5 Max or M5 Ultra) — Tech Specs*. <https://www.macrumors.com/2026/10/28/mac-studio-m5-ultra-512gb-ram/> · <https://www.macg.co/mac/2026/11/mac-studio-m5-ultra-loption-512-go-de-ram-coute-plus-cher-quun-second-mac-studio-312149> · <https://support.apple.com/en-us/128107>
[^34]: NVIDIA Technical Blog, *Running Frontier-Class AI Models Across 8 NVIDIA DGX Spark Nodes*, 22 octobre 2026. <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>
[^35]: NVIDIA Blog, *NVIDIA RTX Spark Compact Desktops Out Now*, 18 novembre 2026. <https://blogs.nvidia.com/blog/rtx-spark-desktop-local-ai-available-now/>
[^36]: Framework, *Framework Desktop DIY Edition — AMD Ryzen AI Max PRO 400 Series* (192 Go : à partir de 7 659 € TTC, précommande avec acompte, lot 3, expédition en décembre), boutique française, relevé le 2026-12-14. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax400/configuration/new>
[^37]: NVIDIA, *NVIDIA Windows on ARM Porting Guide* (RTX Spark, version 0.1.0), page *Overview*, consultée le 2026-12-14. <https://docs.nvidia.com/rtx-spark/rtx-spark-porting-guide/0.1.0/overview.html>
[^38]: Apple, *Mac Studio* — Apple Store France, configurateur relevé le 2026-12-14 (prix TTC ; M5 Max GPU 40 cœurs 128 Go : 5 859 € ; M5 Ultra 256 Go : 10 999 € en 30c/64c, 12 429 € en 36c/80c). <https://www.apple.com/fr/shop/buy-mac/mac-studio>
[^39]: Artificial Analysis, *AA-AgentPerf-Local*, 29 septembre 2026, consulté le 2026-12-15. <https://artificialanalysis.ai/articles/aa-agentperf-local>
[^40]: J. Geerling, *AI Benchmarks*, section « Llama 3.1:70b » (Q4_K_M, 39,59 Gio), version du 2026-09-22. <https://github.com/geerlingguy/ai-benchmarks>
[^41]: ggml-org, *Performance of llama.cpp on Apple Silicon M-series* (colonne « Q4_0 TG »), version du 2026-11-24. <https://github.com/ggml-org/llama.cpp/discussions/4167>
[^42]: ggml-org, *Performance of llama.cpp on AMD ROCm (HIP)* (tableau « no FA », colonne tg128), version du 2025-12-07. <https://github.com/ggml-org/llama.cpp/discussions/15021>
[^43]: ggml-org, *Performance of llama.cpp on Nvidia CUDA* (tableau « no FA », colonne tg128), version du 2026-09-06. <https://github.com/ggml-org/llama.cpp/discussions/15013>
[^44]: tristanbes, *m5-ultra-llm-bench* (Qwen3.8 27B, prompt de 512 tokens), mesures du 2026-10-23. <https://huggingface.co/datasets/tristanbes/m5-ultra-llm-bench>
[^45]: *Concepts overview* (page cache, reclaim), documentation du noyau Linux, lue le 2026-12-16. <https://docs.kernel.org/admin-guide/mm/concepts.html>

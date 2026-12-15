---
title: "🛠️ Scénario A : Le Labo Dev (PC GPU ou mémoire unifiée)"
description: Le blueprint pour s'initier à l'IA locale à moindre coût. PC RTX avec CPU offloading, ou laptop/station à mémoire unifiée pour un meilleur confort solo.
sidebar:
  order: 1
last_modified: "2026-12-15"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

Vous êtes un développeur seul, un passionné (*homelab*) ou une TPE qui souhaite tester des agents autonomes sans investir immédiatement 5 000 à 10 000 € dans une machine IA dédiée.

Ce premier blueprint couvre deux réalités du labo IA solo :

1. **Option A1 — PC classique avec GPU 24 Go :** excellent pour les modèles 8B-14B, mais pénalisé par le **[[00-lexique/offloading|CPU Offloading]]** dès qu'un modèle dépasse la VRAM.
2. **Option A2 — Laptop ou station à mémoire unifiée 64-128 Go :** souvent le meilleur confort pour un développeur IA solo en 2026, car les gros modèles quantifiés peuvent tenir dans une mémoire unique sans aller-retour PCIe permanent.

---

## 🏗️ L'Architecture Matérielle

### Option A1 — PC classique avec GPU 24 Go

*   **Machine :** Une tour PC standard.
*   **Processeur (CPU) :** Un processeur moderne (AMD Ryzen 9 ou Intel Core i9).
*   **Mémoire Système ([[00-lexique/ram|RAM]]) :** 64 Go de RAM DDR5 (indispensable pour l'offloading, la DDR4 étoufferait totalement les performances ; à acheter tôt : les prix DRAM augmentent chaque trimestre depuis début 2026 et une pénurie est anticipée pour 2027)[^4].
*   **Carte Graphique (GPU) :** Une seule carte NVIDIA grand public avec 24 Go de [[00-lexique/vram|VRAM]] ou plus (ex : une RTX 3090 ou 4090 d'occasion ; la RTX 5090 32 Go, vendue 5 000 $ et plus depuis septembre 2026 et affichée 9 300 € TTC en France en décembre (voir [[02-materiel/stations-multi-gpu|🧩 Stations Multi-GPU]]), sort de l'enveloppe d'un labo — l'offre GeForce 24 Go+ neuve est rare au T4 2026).

**Budget estimé (T4 2026) :** entre 1 500 € et 2 500 € avec une RTX 3090/4090 d'occasion ; au-delà de 10 000 € avec une RTX 5090 neuve au prix constaté en France en décembre 2026. Les 64 Go de DDR5 et le GPU 24 Go d'occasion sont les deux postes qui bougent : achetez-les tôt (prix datés, voir [[04-blueprints/tco-comparison|💰 Combien ça coûte]]).

### Option A2 — Laptop / station à mémoire unifiée 64-128 Go

*   **Machine :** MacBook Pro Max, Mac Studio d'entrée de gamme, ou mini-station APU à grande mémoire unifiée. Options nommées au T4 2026 : Mac mini M5 Pro 64 Go (307 Go/s, Thunderbolt 5) en entrée de gamme, Mac Studio M5 Max 64 Go (460 à 614 Go/s selon le GPU, 4 099 € TTC avec le GPU 40 cœurs), Framework Desktop 64 Go (2 209 € TTC, en rupture de stock) ou DGX Spark 64 Go (4 999 $ chez les OEM, CUDA natif ; voir [[02-materiel/apu-and-unified-memory|APU & Mémoire Unifiée]])[^8][^9].
*   **Mémoire :** 64 à 128 Go de [[00-lexique/unified-memory|mémoire unifiée]].
*   **Moteur :** MLX (moteur par défaut d'Ollama ≥ 0.40 sur Apple Silicon ; alternative expérimentale Splash pour Qwen3.8) / llama.cpp (port par défaut 9931 depuis octobre 2026) / Ollama selon la plateforme[^11].
*   **Cas idéal :** développeur solo qui veut tester des modèles 30B-70B quantifiés avec un confort interactif supérieur au CPU offloading DDR5.

**Budget estimé (T4 2026) :** entre 2 200 € (Framework Desktop 64 Go, en rupture de stock) et 4 100 € (Mac Studio M5 Max 64 Go, 4 099 € TTC) pour 64 Go ; de 3 900 € à 7 000 € pour 128 Go (Framework 128 Go à 3 889 €, Mac Studio M5 Max 128 Go à 5 859 €, DGX Spark 128 Go)[^8][^9]. Plus cher qu'un PC gamer d'occasion, mais beaucoup plus cohérent si votre objectif est de manipuler régulièrement de gros modèles en local. La mémoire soudée suit la hausse de la DRAM : prix relevés le 11 décembre 2026, à revérifier à l'achat (voir [[04-blueprints/tco-comparison|💰 Combien ça coûte]]).

---

## ⚙️ La Stack Logicielle

*   **Moteur d'inférence :** **Ollama** ou **llama.cpp** compilé avec le support CUDA.
*   **Format du modèle :** [[00-lexique/gguf|GGUF]] en [[00-lexique/quantification-q4|Quantification Q4_K_M]].

Sur cette machine, un modèle de la classe **8B à 30B** (ex : *Qwen3.8-27B* ≈ 18 Go en Q4, *Granite 4.2 8B*, ou un MoE léger comme *Nemotron 3.5 Lightning 30B-A3B* ≈ 19 Go en GGUF Q4_0 officiel ; son checkpoint NVFP4 (≈ 22 Go) ne profite du FP4 natif que sur certains GPU Blackwell) tiendra entièrement dans les 24 Go de VRAM de la carte graphique[^5][^6]. Ne vous fiez pas au nom de *Nemotron 3.5 Bolt 74B-A9B 24GB* (octobre 2026) : malgré ses experts en 2 bits, NVIDIA ne publie de recette qu'à partir d'un GPU de 32 Go ou d'un RTX/DGX Spark de 64 Go (recette à 28 Go, contexte 64K). Ni Ollama ni la fiche NVIDIA (Windows et Linux) ne prennent en charge Apple Silicon, ce qui exclut l'option A2 sur Mac[^14]. Qwen3.8-27B (Apache 2.0, 262k de contexte, vision et outils) est le modèle de référence 24 Go depuis août 2026 ; Meta publie *Muse Glimmer 30B* (Apache 2.0) avec des paliers VRAM explicites — 64 Go en pleine précision, 32 Go et 24 Go en K-Quant[^7]. Vous obtiendrez des performances élevées — typiquement **50 à 100 [[00-lexique/tokens-per-second|tokens/s]]** pour un 8B–14B, 30 à 60 t/s pour un 27B Q4 — davantage avec le décodage spéculatif (Meta annonce ≈ 230 t/s sur RTX 5090 pour Muse Glimmer 30B avec DFlash, chiffre constructeur)[^7].

Mais que se passe-t-il si vous voulez tester un modèle lourd de 70B dense (**Llama 3.3 70B**, encore très répandu) ou un MoE de 120B comme **gpt-oss-120b**[^12] ? 

---

## 🧠 Le Mécanisme : Le CPU Offloading

Un modèle 70B quantifié en Q4 pèse environ **40 Go**. Il est physiquement impossible de le faire rentrer dans une carte de 24 Go. C'est ici qu'intervient le **CPU Offloading** (déchargement vers le processeur).

Plutôt que d'abandonner en affichant une erreur *Out Of Memory (OOM)*, le moteur `llama.cpp` va découper le modèle :
1.  Il charge autant de couches du réseau de neurones que possible dans la **VRAM** ultra-rapide du GPU (environ 20 à 22 Go pour garder de la marge pour le contexte).
2.  Il place les couches restantes (environ 18 à 20 Go) dans la **RAM système** de votre carte mère.

### ⚠️ Le Mur de la Performance
Lors de la génération de la réponse ([[00-lexique/decoding|Decoding]]), les couches restées en RAM sont calculées par le processeur, au rythme de la RAM DDR5 ; seules les activations passent par le bus PCIe. 

Comme expliqué dans le chapitre sur [[01-fondations/unified-memory-vs-ram-vs-vram|la VRAM vs RAM]], la RAM classique est physiquement bridée à environ 80-100 Go/s. Le résultat est immédiat : la vitesse de génération s'effondre.
Sur une RTX 4090 couplée à 64 Go de DDR5, un modèle 70B Q4 en CPU Offloading génèrera **au plus 4 à 5 tokens par seconde** selon la part de couches déchargées et la RAM : borne théorique de ~4–5 t/s si la moitié des poids transite par la DDR5 (~100 Go/s, voir [[01-fondations/memory-bandwidth|la bande passante mémoire]] — la borne de ~2,5 t/s suppose que tout le modèle passe par la RAM), le débit mesuré restant inférieur ; le mécanisme (option `-ngl`, couches GPU vs CPU) est documenté par llama.cpp et Ollama[^1][^2]. C'est lisible (légèrement inférieur à la vitesse de lecture humaine), mais inadapté pour servir une application réactive ou plusieurs utilisateurs simultanés.

### Pourquoi l'option mémoire unifiée change l'expérience

Sur une machine à [[00-lexique/unified-memory|mémoire unifiée]], les poids du modèle ne sont pas coupés entre une VRAM rapide et une RAM lente reliées par PCIe. CPU, GPU et accélérateurs partagent le même pool mémoire. La bande passante reste inférieure à celle d'une grosse carte NVIDIA haut de gamme (RTX 5090 : 1,8 To/s ; Mac Studio M5 Max : 614 Go/s, M5 Ultra : 1,2 To/s)[^13], mais elle évite le pire piège du PC classique : calculer une partie du modèle au rythme lent de la RAM DDR5.

Pour un développeur seul, cela fait souvent la différence entre *"je peux tester un 70B quantifié pour raisonner tranquillement"* et *"je regarde les tokens arriver un par un"*.

### Et un MoE qui dépasse la VRAM mais tient en RAM ?

C'est le cas le plus favorable de l'offloading. Un [[00-lexique/moe|MoE]] à petite taille active, comme Qwen3.6-35B-A3B (16,5 Gio en IQ4_XS), n'utilise que quelques experts par token : llama.cpp peut garder ses experts en RAM (`--n-cpu-moe`) et le reste sur la carte. Dans un essai publié par XDA en octobre 2026, ce modèle génère environ 33 tokens/s sur un portable à RTX 3070 de 8 Go, contre 4 sans ce réglage et 0,75 pour le modèle dense Qwen3.6-27B sur la même machine (un seul poste, prompt de 512 tokens)[^16]. On est loin des 4 à 5 tokens/s d'un 70B dense. Une carte de 8 à 16 Go suffit donc pour un MoE de cette classe, à condition de réserver d'abord la place du contexte : la règle est dans [[00-lexique/offloading|Offloading]], et le calcul du cache dans [[01-fondations/kv-cache-and-context|💾 KV Cache & Contexte]].

### Et un MoE plus gros que RAM + VRAM ?

Depuis octobre 2026, une machine de cette classe peut aussi charger un MoE géant en lisant ses experts sur le SSD NVMe. InferSSD (Apache-2.0 ; Windows et Linux en CUDA, macOS en Metal) garde un cache d'experts en VRAM et en RAM et lit les autres sur le disque. Son dépôt annonce DeepSeek-V4.1-Flash en Q8_0 à 7,3 tokens/s en génération sur RTX 5090 + 32 Go de RAM, et 2,6 sur RTX 5060 Ti 16 Go + 8 Go de RAM. Sur MacBook Pro M5 Max 48 Go, il annonce 2,9 tokens/s : sous Metal, sans cache VRAM, les experts routés y sont calculés par le CPU pendant la génération. Ce sont des mesures de l'éditeur[^15]. L'auteur du guide a mesuré de son côté Qwen3.8 Flash Next en 4 bits (fichier de 105 Gio) sur un portable à RTX 5070 de 8 Go et 32 Go de RAM, sous Windows : 6,0 à 7,8 tokens/s sur des prompts courts, et un prompt de 5 800 tokens lu en 30 secondes (10 novembre 2026, un seul poste, non reproduit par un tiers). C'est un moyen d'évaluer un modèle des scénarios C ou D avant d'acheter, pas de servir une équipe : la génération reste à un chiffre, le contexte, d'abord limité par la mémoire rapide, peut depuis les versions de décembre 2026 déborder en RAM puis sur le SSD, au prix du débit[^17], et il faut un SSD NVMe rapide avec la place du modèle (~508 Go pour ce Q8_0 ; bancs de l'éditeur sur des SSD de 2 To). Son API n'a pas d'authentification : ne la lancez jamais avec `--host 0.0.0.0` hors d'un réseau isolé (voir [[06-mise-en-oeuvre/local-inference-security|Sécurité]]). Si le modèle tient en RAM, restez sur llama.cpp ou Ollama.

---

## 📋 Le Verdict de l'Architecte

### ✅ Quand utiliser ce Blueprint ?
*   Pour **apprendre** et prototyper des applications (RAG, Agents) sur de petits modèles (8B/14B) qui tiennent en VRAM à 100%.
*   Pour exécuter des **tâches de fond** (batch processing, résumé nocturne de longs documents) avec un modèle 70B, où l'utilisateur n'attend pas la réponse en direct devant son écran.
*   Pour un développeur solo équipé d'une machine à mémoire unifiée 64-128 Go qui veut tester des modèles plus gros sans construire une appliance serveur.

### ❌ Quand fuir ce Blueprint ?
*   Si vous avez besoin de déployer une API interne pour **plus de 2 collaborateurs simultanés**. Le CPU Offloading supporte très mal la concurrence : au-delà d'une requête à la fois, le temps de réponse s'écroule.
*   Si le confort d'utilisation de vos employés est une priorité absolue.

Pour un usage PME quotidien avec des modèles 70B sans subir cette lourde pénalité de transfert, il faut changer de paradigme matériel et passer d'un poste solo à une machine de service. C'est l'objet du prochain blueprint : **L'Appliance Unifiée** (Mémoire Unifiée APU/Mac).

---

## 📚 Sources et Références

[^1]: ggml-org, *llama.cpp — llama-server README*, relu le 2026-10-10. <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md>
[^2]: Ollama Documentation, *FAQ — GPU layer offloading and partial CPU inference*, 2026. <https://docs.ollama.com/faq>
[^4]: TrendForce, communiqué du 30 septembre 2026. <https://www.trendforce.com/presscenter/news/20260930-13258.html>
[^5]: Qwen, *Qwen3.8-27B*, août 2026. <https://huggingface.co/Qwen/Qwen3.8-27B> · Ollama, *qwen3.8*. <https://ollama.com/library/qwen3.8>
[^6]: NVIDIA, *Nemotron-3.5-Lightning-30B-A3B*, août 2026. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16> · NVIDIA, *NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4*, consulté le 2026-12-05. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4> · ggml-org, *NVIDIA-Nemotron-3.5-Lightning-30B-A3B-GGUF*, consulté le 2026-12-05. <https://huggingface.co/ggml-org/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-GGUF>
[^7]: Meta, *Muse Glimmer 30B*, août 2026, relu le 2026-10-10. <https://huggingface.co/meta-models/Muse-Glimmer-30B>
[^8]: Apple, *Mac Studio* — Apple Store France, configurateur du Mac Studio, relevé le 2026-12-11. <https://www.apple.com/fr/shop/buy-mac/mac-studio> · Apple Newsroom, *Apple unveils a more powerful Mac mini featuring the all-new M6 and M5 Pro*, août 2026. <https://www.apple.com/newsroom/2026/08/apple-unveils-a-more-powerful-mac-mini-featuring-the-all-new-m6-and-m5-pro/>
[^9]: Framework, *Framework Desktop — AMD Ryzen AI Max+ 395* (64 Go 2 209 € TTC, 128 Go 3 889 € TTC, sans SSD, « En rupture de stock »), relevé le 2026-12-11. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax300>
[^11]: Ollama, *Release v0.40.0* (MLX utilisé par défaut sur Apple Silicon), 25 septembre 2026. <https://github.com/ollama/ollama/releases/tag/v0.40.0> · ggml-org, *llama.cpp — Release b11521*, 9 octobre 2026. <https://github.com/ggml-org/llama.cpp/releases/tag/b11521> · incoai, *Splash*, 18 septembre 2026. <https://github.com/incoai/splash>
[^12]: OpenAI, *gpt-oss-120b*, août 2025, relu le 2026-10-09. <https://huggingface.co/openai/gpt-oss-120b>
[^13]: Apple Newsroom, *Apple introduces new Mac Studio with M5 Max and M5 Ultra* (M5 Max 614 Go/s, M5 Ultra 1,2 To/s), 25 août 2026. <https://www.apple.com/newsroom/2026/08/apple-introduces-new-mac-studio-with-m5-max-and-m5-ultra/> · NVIDIA, *GeForce RTX 5090* (32 Go GDDR7, bus 512-bit). <https://www.nvidia.com/fr-fr/geforce/graphics-cards/50-series/rtx-5090/>
[^14]: NVIDIA, *NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF*, publié le 2026-10-15, consulté le 2026-11-20 ; Ollama, *nemotron-3.5-bolt*, consulté le 2026-11-20. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF> · <https://ollama.com/library/nemotron-3.5-bolt>
[^15]: WiCi, *InferSSD*, consulté le 2026-11-22. <https://github.com/wici-ai/inferssd> · <https://github.com/wici-ai/inferssd/blob/main/docs/architecture.md>
[^16]: A. Raj, *I changed one llama.cpp flag, and my 8GB laptop GPU now runs a 35B model faster than I can read*, XDA, 2026-10-22. <https://www.xda-developers.com/i-stopped-thinking-my-8gb-gpu-was-too-small-after-learning-to-offload-moe-llm-layers-to-ram/>
[^17]: WiCi, *InferSSD*, notes des versions 261205.520 (2026-12-05) et 261207.551 (2026-12-07), consultées le 2026-12-15. <https://github.com/wici-ai/inferssd/releases>

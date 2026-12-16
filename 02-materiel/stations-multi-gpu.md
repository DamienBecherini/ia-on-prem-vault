---
title: "🧩 Stations Multi-GPU : NVIDIA, PCIe et VRAM"
description: "Comprendre quand plusieurs GPU discrets aident vraiment l'inférence IA on-premise, et pourquoi l'interconnexion décide souvent plus que le nombre de cartes."
sidebar:
  order: 2
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: true
---

> [!tip] En bref
> Plusieurs GPU multiplient la VRAM disponible, mais c'est l'interconnexion qui décide de l'efficacité. Sans NVLink (réservé aux gammes datacenter), les cartes partagent leurs données via PCIe — utile pour la capacité, pas pour le parallélisme de tenseurs.

Après la [[02-materiel/apu-and-unified-memory|mémoire unifiée]], l'autre grande famille de machines IA on-premise est la **station multi-GPU** : plusieurs cartes NVIDIA dans une même tour, ou plusieurs accélérateurs dans un serveur.

L'idée paraît simple : additionner la [[00-lexique/vram|VRAM]] de plusieurs cartes pour charger des modèles plus gros. En pratique, le **multi-GPU** n'est pas un simple “pool de mémoire”. Il faut choisir un mode de parallélisme, accepter des échanges entre cartes, et comprendre si ces échanges passent par [[00-lexique/pcie|PCIe]], [[00-lexique/nvlink|NVLink]] ou un fabric [[00-lexique/rdma|RDMA]] / [[00-lexique/roce|RoCE]].

> [!note] Lien connexe
> Pour le dimensionnement modèle + cache, voir [[01-fondations/quantization-4bit-8bit|Quantification]] et [[01-fondations/kv-cache-and-context|KV Cache]].

---

## 🎯 Pourquoi du multi-GPU ?

Une station multi-GPU répond à trois besoins différents :

1. **Capacité mémoire :** charger un modèle qui ne tient pas sur une seule carte.
2. **Débit :** servir plus de requêtes en parallèle, souvent en répliquant le modèle.
3. **Latence :** accélérer un gros modèle en répartissant ses calculs sur plusieurs GPU.

Ces trois objectifs ne demandent pas la même architecture. Une machine à deux cartes peut être excellente pour servir deux utilisateurs indépendants, mais décevante pour accélérer un seul modèle si les cartes ne communiquent que par PCIe.

---

## 🧱 Le paysage matériel : workstation vs serveur

### 1. GPU workstation PCIe

Les cartes professionnelles de workstation maximisent la flexibilité : elles entrent dans des stations x86 classiques, utilisent CUDA, et restent compatibles avec les moteurs d'inférence courants.

| Carte | Mémoire | Bande passante mémoire | Interface | Puissance |
| :--- | :--- | :--- | :--- | :--- |
| NVIDIA RTX 6000 Ada | 48 Go GDDR6 ECC | 960 Go/s (datasheet) | PCIe 4.0 x16 | 300 W |
| NVIDIA RTX PRO 5000 Blackwell | 48 ou 72 Go GDDR7 ECC | 1 344 Go/s | PCIe 5.0 | 300 W |
| NVIDIA RTX PRO 5500 Blackwell | 84 Go GDDR7 ECC | 1 398 Go/s | PCIe 5.0 | jusqu'à 600 W |
| NVIDIA RTX PRO 6000 Blackwell Workstation | 96 Go GDDR7 ECC | 1 792 Go/s | PCIe 5.0 | 600 W |

Sources : fiches techniques de la RTX 6000 Ada [^1] et de la RTX PRO 6000 Blackwell [^2].

Au T3 2026, NVIDIA affiche la RTX PRO 6000 Blackwell à **16 000 $ US** sur sa boutique, soit le double de son prix de précommande de 2025 (moins de 8 000 $) ; la RTX 5090 (32 Go, 1 792 Go/s, 575 W) a disparu du commerce de première main aux États-Unis en septembre 2026 ; elle est revenue chez Newegg à la mi-novembre, de 6 199 à 7 349 $ selon les modèles, pour un prix public de 1 999 $ [^10][^11]. Ces hausses suivent celle de la mémoire (voir [[04-blueprints/tco-comparison|💰 Combien ça coûte]]). Tout prix de ce chapitre est donc daté et à relire à chaque devis.

Ce sont des cartes très intéressantes pour l'on-premise car elles offrent de la **VRAM locale rapide** et un écosystème logiciel mature. Mais dans une station multi-GPU standard, les échanges entre cartes dépendent exclusivement du bus PCIe.

> [!warning] Piège fréquent — NVLink sur workstation
> Les cartes RTX workstation (RTX 6000 Ada, RTX PRO 6000 Blackwell) et grand public (RTX 40xx, RTX 50xx) **ne disposent plus de connecteur NVLink physique** depuis la génération Ada Lovelace. NVIDIA a supprimé les ponts NVLink externes de toutes ses gammes desktop et workstation.
> Il est donc **impossible d'acheter deux RTX PRO 6000 et de les relier via NVLink** : le connecteur n'existe tout simplement pas sur ces cartes [^1][^2].
> NVLink est aujourd'hui **réservé aux GPU de datacenter** : quelques cartes PCIe pour serveur reliées par un pont, comme la H200 NVL (2 ou 4 cartes)[^25], et surtout les modules SXM (A100, H100, H200, B200, B300) des systèmes HGX/DGX/NVL72 — y compris la génération Vera Rubin, en pleine production depuis août 2026 pour les grands clouds [^12] — une catégorie de machines entièrement différente : un nœud à 8 GPU NVLink coûte environ 280 000 € et plus (voir [[04-blueprints/scenario-d-datacenter|Scénario D]]).

vLLM 0.30 (septembre 2026) propose un all-reduce PCIe optimisé (FlashInfer, opt-in) pour les stations multi-GPU sans NVLink ; cela réduit la pénalité du TP sur PCIe sans l'annuler [^17].

#### Une seule carte de 32 à 96 Go : prix en France

Entre la carte grand public de 32 Go et la RTX PRO 6000 de 96 Go, il existe maintenant des cartes intermédiaires[^18][^19][^20]. Prix TTC relevés chez LDLC le 7 décembre 2026 : ils sont très au-dessus des prix publics américains, et changent d'une semaine à l'autre[^22]. Relues le 15 décembre, les cartes de 84 et 96 Go sont au même prix et affichées « en stock dans + de 15 jours ».

| Carte | Mémoire | Bande passante | Puissance | Prix LDLC (TTC) | Côté logiciel |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Intel Arc Pro B70 | 32 Go GDDR6 | 608 Go/s | 230 W | 2 399,95 € (ASRock) ; prix public 949 $[^21] | vLLM : prise en charge « basic » des cartes Intel Arc ; llama.cpp par SYCL ; Ollama par Vulkan seulement[^23] |
| AMD Radeon AI PRO R9700 | 32 Go GDDR6 | 640 Go/s | 300 W | 2 799,95 € (Gigabyte) | Ollama la nomme (ROCm 7 sous Linux) ; vLLM couvre les Radeon RX 9000, même puce[^23] |
| NVIDIA RTX 5090 | 32 Go GDDR7 | 1 792 Go/s | 575 W | 9 299,95 € (MSI) ; prix public 1 999 $[^11] | CUDA |
| NVIDIA RTX PRO 5000 Blackwell | 48 Go GDDR7 ECC | 1 344 Go/s | 300 W | 10 939,96 € (PNY) ; version 72 Go sans prix affiché | CUDA |
| NVIDIA RTX PRO 5500 Blackwell | 84 Go GDDR7 ECC | 1 398 Go/s | jusqu'à 600 W | 16 469,95 € (PNY ; 18 259,95 € en version OEM) | CUDA ; pensée pour des stations en rack |
| NVIDIA RTX PRO 6000 Blackwell | 96 Go GDDR7 ECC | 1 792 Go/s | 600 W | 19 369,94 € (PNY, version OEM) | CUDA |

À 32 Go, les cartes Intel et AMD coûtent trois à quatre fois moins qu'une RTX 5090 en France, pour environ un tiers de sa bande passante : sur un même modèle, comptez environ trois fois moins de tokens par seconde (voir [[01-fondations/memory-bandwidth|Bande passante mémoire]]). Leur pile logicielle est moins rodée que CUDA : vérifiez que votre moteur d'inférence les prend en charge avant d'acheter.

#### Jusqu'où va une station

Quand les données doivent rester chez vous, y compris sur un réseau isolé, des GPU de datacenter ne sont pas obligatoires : une station avec une ou deux RTX 6000 Ada (48 Go), ou une RTX PRO 6000 (96 Go), peut servir une équipe. Le nombre de personnes dépend du modèle, de la longueur des échanges et du nombre de requêtes simultanées : mesurez-le avec votre charge avant d'acheter une seconde machine.

Pour un service ouvert jour et nuit à de nombreux utilisateurs, la question devient celle du châssis, du refroidissement et du support : voir [[02-materiel/gpu-rack-servers|Serveurs rack GPU]], qui compare aussi le L40S et l'A100.

### 2. Serveurs NVLink / NVSwitch

Les serveurs datacenter NVIDIA changent de catégorie : dans un système HGX/DGX, les GPU peuvent communiquer via **NVLink** et **NVSwitch** plutôt que seulement via PCIe.

NVIDIA décrit les systèmes HGX H100/H200 à huit GPU comme des machines où chaque GPU Hopper peut communiquer à **900 Go/s** avec les autres via NVLink/NVSwitch, avec un fabric non bloquant dans le nœud [^3]. Pour Blackwell, NVIDIA indique que la cinquième génération de NVLink double la vitesse par GPU à **1 800 Go/s** dans les systèmes adaptés [^3].

Ce niveau d'interconnexion n'est pas un détail : il rend le **tensor parallelism** beaucoup plus viable, car les GPU doivent échanger des activations et résultats intermédiaires à chaque génération.

---

## 🛣️ PCIe : le goulot discret

PCIe est le bus généraliste qui relie CPU, GPU, SSD et cartes réseau. PCI-SIG indique que PCIe 5.0 monte à **32 GT/s par lane**, soit le double de PCIe 4.0 [^4].

Pour une carte GPU en **x16**, cela donne un ordre de grandeur théorique d'environ **64 Go/s par direction** en PCIe 5.0, avant de tenir compte des contraintes réelles de plateforme. C'est élevé pour de l'I/O généraliste, mais très faible comparé à la bande passante interne d'une carte GPU moderne : 960 Go/s sur RTX 6000 Ada, 1 792 Go/s sur RTX PRO 6000 Blackwell [^1][^2].

```mermaid
graph TD
    A[RAM système] -->|PCIe x16: dizaines de Go/s| B[GPU 0 - VRAM locale]
    A -->|PCIe x16: dizaines de Go/s| C[GPU 1 - VRAM locale]
    B -. echanges inter-GPU via PCIe .-> C
    B -->|GDDR/HBM: centaines a milliers de Go/s| D[Calcul GPU 0]
    C -->|GDDR/HBM: centaines a milliers de Go/s| E[Calcul GPU 1]
```

Conséquence : si un moteur d'inférence doit beaucoup synchroniser deux GPU via PCIe, l'accélération attendue peut disparaître. Le multi-GPU PCIe fonctionne mieux quand les communications sont rares, quand les requêtes sont indépendantes, ou quand le moteur sait choisir un parallélisme adapté.

### Les Switches PCIe (Broadcom PLX) — le P2P sans passer par le CPU

Dans une station standard, les échanges entre deux cartes passent par le CPU et la RAM système. Certaines cartes mères de stations (HEDT) et de serveurs d'entrée de gamme intègrent une puce **switch PCIe** (séries Broadcom PLX PEX), qui laisse deux cartes échanger directement, en *Peer-to-Peer* : le CPU est libéré et la latence baisse, mais le débit reste celui du PCIe.

> [!note] Limite du P2P PCIe
> Même avec un switch PLX, la bande passante reste ~64 Go/s par direction — soit 7 à 14 fois moins qu'un fabric NVLink/NVSwitch (450 Go/s par direction en Hopper, 900 Go/s en Blackwell). Le P2P PCIe est suffisant pour du *pipeline parallelism* à faible fréquence d'échanges, pas pour du *tensor parallelism* intensif qui requiert des échanges à chaque couche.

---

## 🧠 Les modes de parallélisme

### Data Parallel : plusieurs copies du modèle

Le **data parallel** réplique le modèle sur plusieurs GPU. Chaque carte sert des requêtes différentes.

* **Avantage :** très efficace pour augmenter le débit multi-utilisateur si le modèle tient sur une carte.
* **Limite :** la VRAM ne s'additionne pas pour un seul modèle, car chaque GPU garde sa propre copie.

TensorRT-LLM décrit ce mode comme adapté aux grands lots et scénarios de débit élevé [^5].

### Tensor Parallel : un modèle coupé dans chaque couche

Le **tensor parallelism** découpe les poids d'une même couche sur plusieurs GPU. C'est le mode intuitif quand un modèle est trop gros pour une seule carte.

vLLM recommande ce mode quand le modèle ne tient pas sur un GPU mais tient dans un nœud multi-GPU ; on configure par exemple `--tensor-parallel-size 4` pour quatre GPU [^6]. TensorRT-LLM décrit aussi le TP comme un sharding des poids à travers les GPU [^5].

* **Avantage :** peut réduire la pression VRAM par GPU et exploiter plusieurs bandes passantes mémoire.
* **Limite :** demande des communications fréquentes ; NVLink/NVSwitch aide beaucoup, PCIe peut devenir limitant.

### Pipeline Parallel : le modèle coupé par blocs de couches

Le **pipeline parallelism** distribue des groupes de couches sur plusieurs GPU. Les activations passent d'une carte à l'autre.

vLLM recommande de combiner tensor parallel et pipeline parallel quand le modèle dépasse un seul nœud, avec `tensor_parallel_size` pour les GPU par nœud et `pipeline_parallel_size` pour le nombre de nœuds [^6]. TensorRT-LLM liste aussi ce mode comme stratégie centrale [^5].

* **Avantage :** plus tolérant aux interconnexions lentes que le TP pur dans certains cas.
* **Limite :** peut créer des “bulles” où certains GPU attendent, surtout avec de petits lots.

---

## ⚖️ Choisir entre APU, mono-GPU, multi-GPU PCIe et serveur NVLink

| Besoin | Architecture souvent rationnelle | Pourquoi |
| :--- | :--- | :--- |
| LLM 70B quantifié, faible bruit, grande RAM | APU / mémoire unifiée | Simple, grande capacité, pas de copie RAM→VRAM |
| Modèle qui tient en 48–96 Go VRAM | Mono-GPU workstation | Simple, rapide, peu de synchronisation |
| Plusieurs utilisateurs / plusieurs modèles | Multi-GPU en réplication | Chaque GPU sert une charge indépendante |
| Service ouvert en continu à de nombreux utilisateurs | Serveur rack L40S ou H100, acheté ou loué | Conçu pour tourner jour et nuit ; détail dans [[02-materiel/gpu-rack-servers\|Serveurs rack GPU]] |
| Modèle trop gros pour une carte, même nœud | Multi-GPU avec TP/PP | Possible si le moteur supporte le sharding |
| Très gros modèles, faible latence, production | Serveur NVLink/NVSwitch | Fabric inter-GPU adapté aux communications fréquentes |

Le piège classique est d'acheter “2 × 48 Go” en pensant obtenir une carte virtuelle de 96 Go. C'est seulement vrai si le moteur sait répartir le modèle et si l'interconnexion ne détruit pas le gain.

Le raisonnement vaut à l'étage au-dessus. Deux RTX PRO 6000 de 96 Go coûtent près de 39 000 € TTC, cartes seules, aux prix relevés plus haut, et ne font pas une carte de 192 Go. Pour un modèle comme Qwen4-35B-A3B, qui tient en entier en Q4 dans une seule carte de 48 Go, la seconde carte n'apporte rien à la qualité des réponses : elle achète le nombre de personnes servies en même temps, ou la place d'un modèle bien plus gros, réparti sur les deux cartes avec les limites décrites ici.

---

## 📋 Le Conseil de l'Architecte

Pour un déploiement souverain on-premise :

1. **Commencer par le besoin de service, pas par le nombre de GPU.** Un seul utilisateur sur un gros modèle dense n'a pas les mêmes contraintes qu'un serveur multi-utilisateur.
2. **Privilégier le mono-GPU quand le modèle tient.** Une RTX PRO 6000 Blackwell 96 Go peut être plus simple qu'une station 2 × 48 Go pour un modèle qui tient dans 96 Go [^2].
3. **Utiliser le multi-GPU PCIe pour le débit.** Plusieurs cartes peuvent servir plusieurs répliques ou plusieurs modèles avec peu de communication entre elles.
4. **Pour un service multi-utilisateurs, comparer aussi la location.** Chez les hébergeurs français, le choix se fait au T4 2026 entre le L40S et le H100 : l'A100 n'est plus à leur catalogue public [^24]. Calculez le coût avec vos volumes : [[04-blueprints/tco-comparison|💰 Combien ça coûte]].
5. **Réserver le tensor parallel exigeant aux interconnexions rapides.** vLLM et TensorRT-LLM supportent le TP, mais les docs insistent sur l'importance du réseau/interconnect pour éviter que les communications dominent [^5][^6].
6. **Ne pas confondre station et datacenter.** NVLink/NVSwitch change radicalement le profil, mais il appartient surtout aux plateformes serveur NVIDIA compatibles [^3].

---

## 🔭 Accélérateurs non-NVIDIA : état au T4 2026

Au-delà de NVIDIA, plusieurs constructeurs positionnent des alternatives pour l'inférence et l'entraînement on-premise. L'état du marché au T4 2026 reste celui d'un écosystème en formation — intéressant à surveiller, pas encore recommandé pour des déploiements B2B stricts.

### Tenstorrent (Wormhole / Blackhole)

Tenstorrent (fondé par Jim Keller) commercialise les accélérateurs **Wormhole** (N150, N300) et, depuis 2026, la génération **Blackhole** (cartes p100a à 999 $ et p150a/p150b à 1 399 $, en stock sur la boutique Tenstorrent au 2026-10-10)[^15]. L'architecture est software-first, basée sur des cœurs **RISC-V** avec une SRAM locale massive et de la **GDDR6** externe, et une interconnexion **Ethernet** intégrée entre puces [^9].

**Limites réelles en 2026 :**

- **vLLM par un plugin tiers** : Tenstorrent a déclaré obsolète son fork `tenstorrent/vllm` ; la prise en charge passe par le plugin `vllm-tt-plugin`, installé à côté du vLLM standard avec la bibliothèque `ttnn` de `tt-metal`. Ce plugin est maintenu par Tenstorrent, pas par l'équipe vLLM principale [^9] — voir aussi la note dans [[03-stack-logicielle/inference-engines-vllm-ollama|Moteurs d'Inférence]].
- **Compatibilité modèles partielle** : le compilateur TT-Forge ne supporte pas encore tous les opérateurs des architectures récentes — une compatibilité « 90 % des modèles » est insuffisante pour des déploiements B2B qui doivent garantir le comportement de chaque modèle.
- **Écosystème logiciel jeune** : pas encore de support officiel HuggingFace, LangChain, ni des outils de monitoring courants (Prometheus metrics, OpenTelemetry).

### Intel Crescent Island (annoncé, sans date de disponibilité)

Intel a détaillé à Hot Chips (2026-08-24) **Crescent Island**, un GPU d'inférence PCIe de 350 W refroidi par air avec **160 Go de LPDDR5X** (jusqu'à 480 Go sur des cartes partenaires), conçu pour les tokens par watt et annoncé compatible avec vLLM et SGLang ; bande passante, prix et date de disponibilité ne sont pas publiés [^13]. C'est le premier GPU « capacité d'abord » à surveiller pour les gros modèles MoE servis à faible débit — rien à acheter au T4 2026.

> [!note] Conseil pour 2026–2027
> Tenstorrent est à **surveiller pour 2026–2027**, notamment si TT-Forge atteint une compatibilité vLLM standard et si l'écosystème logiciel mature. À ce stade, **non recommandé pour une PME sans équipe DevOps IA dédiée** : le gain de coût matériel est réel, mais le surcoût d'intégration et de maintenance efface souvent l'économie initiale.

---

## 📚 Sources et Références

[^1]: NVIDIA, *RTX 6000 Ada Generation Graphics Card* (48 Go GDDR6 ECC, PCIe Gen 4 x16, 300 W). <https://www.nvidia.com/en-us/products/workstations/rtx-6000/>
[^2]: NVIDIA, *RTX PRO 6000 Blackwell Workstation Edition*. <https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/>
[^3]: NVIDIA Technical Blog, *NVIDIA NVLink and NVIDIA NVSwitch Supercharge Large Language Model Inference*. <https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/>
[^4]: PCI-SIG, *PCI Express 5.0 FAQ* (32 GT/s par lane, double PCIe 4.0). <https://pcisig.com/faq?field_category_value%5B%5D=pci_express_5.0>
[^5]: NVIDIA TensorRT-LLM, *Parallelism in TensorRT LLM* (TP, PP, DP, EP, CP). <https://nvidia.github.io/TensorRT-LLM/features/parallel-strategy.html>
[^6]: vLLM, *Parallelism and Scaling*. <https://docs.vllm.ai/en/stable/serving/parallelism_scaling/>
[^9]: Tenstorrent, *vLLM TT Plugin* (README), consulté le 2026-12-14. <https://github.com/tenstorrent/vllm-tt-plugin> · Tenstorrent, dépôt `tenstorrent/vllm` (avis d'obsolescence en tête du README), consulté le 2026-12-14. <https://github.com/tenstorrent/vllm>
[^10]: Tom's Hardware, *Nvidia doubles RTX PRO 6000 Blackwell's MSRP to a staggering $16,000* (96 Go, précommandes sous 8 000 $ en 2025), août 2026. <https://www.tomshardware.com/pc-components/gpus/nvidia-doubles-rtx-pro-6000-blackwells-msrp-to-a-staggering-usd16-000-96gb-card-started-pre-orders-below-usd8-000-last-year>
[^11]: Tom's Hardware, *Nvidia's RTX 5090 vanishes from online retail in the US — third-party sellers now demand as much as $9,500* (MSRP 1 999 $), 14 septembre 2026. <https://www.tomshardware.com/pc-components/gpus/nvidias-rtx-5090-vanishes-from-online-retail-in-the-us-third-party-sellers-now-demand-as-much-as-usd9-500-for-nvidias-fastest-gpu> · TweakTown, *NVIDIA RTX 5090 returns to Newegg stock, but prices start at over 3x MSRP*, 15 novembre 2026. <https://www.tweaktown.com/news/114681/nvidia-rtx-5090-returns-to-newegg-stock-but-prices-start-at-over-3x-msrp/index.html> · NVIDIA, *GeForce RTX 5090* (32 Go GDDR7, bus 512-bit, 575 W). <https://www.nvidia.com/fr-fr/geforce/graphics-cards/50-series/rtx-5090/>
[^12]: NVIDIA Newsroom, *NVIDIA Announces Financial Results for Second Quarter Fiscal 2027*, 26 août 2026. <https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-second-quarter-fiscal-2027>
[^13]: ServeTheHome, *Intel Crescent Island 160GB to 480GB LPDDR5X AI GPU at Hot Chips 2026*, 24 août 2026. <https://www.servethehome.com/intel-crescent-island-160gb-to-480gb-lpddr5x-ai-gpu-at-hot-chips-2026/>
[^15]: Tenstorrent, *Blackhole* — page produit, relevée le 2026-10-10. <https://tenstorrent.com/hardware/blackhole>

[^17]: vLLM Project, *Release v0.30.0*, 22 septembre 2026. <https://github.com/vllm-project/vllm/releases/tag/v0.30.0>
[^18]: NVIDIA, *RTX PRO 5000 Blackwell*, consulté le 2026-12-07. <https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-5000/>
[^19]: NVIDIA, *RTX PRO 5500 Blackwell*, consulté le 2026-12-07. <https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-5500/>
[^20]: AMD, *Radeon AI PRO R9700*, consulté le 2026-12-07. <https://www.amd.com/en/products/graphics/workstations/radeon-ai-pro/ai-9000-series/amd-radeon-ai-pro-r9700.html>
[^21]: ServeTheHome, *Intel Announces Arc Pro B70 and B65*, mars 2026 ; la page d'Intel refuse la lecture automatique. <https://www.servethehome.com/intel-announces-arc-pro-b70-and-b65-video-cards-big-battlemage-brings-big-memory-for-ai-workstations/>
[^22]: LDLC, fiches produit (prix TTC relevés le 2026-12-07 ; cartes de 84 et 96 Go relues le 2026-12-15, mêmes prix, « en stock dans + de 15 jours ») : ASRock Arc Pro B70 Creator <https://www.ldlc.com/fiche/PB00751010.html> · Gigabyte Radeon AI PRO R9700 AI TOP <https://www.ldlc.com/fiche/PB00711272.html> · MSI RTX 5090 Ventus 3X OC <https://www.ldlc.com/fiche/PB00661910.html> · PNY RTX PRO 5000 48 Go <https://www.ldlc.com/fiche/PB00734913.html> · PNY RTX PRO 5500 84 Go <https://www.ldlc.com/fiche/PB00754753.html> (version OEM : <https://www.ldlc.com/fiche/PB00754752.html>) · PNY RTX PRO 6000 OEM <https://www.ldlc.com/fiche/PB00715553.html>
[^23]: Ollama, *Hardware support* ; vLLM, *GPU installation* ; llama.cpp, *SYCL backend*, consultés le 2026-12-07. <https://docs.ollama.com/gpu> · <https://docs.vllm.ai/en/latest/getting_started/installation/gpu/> · <https://github.com/ggml-org/llama.cpp/blob/master/docs/backend/SYCL.md>
[^24]: OVHcloud, *Cloud GPU* ; Scaleway, *GPU Instances* (tarifs) ; OUTSCALE, *VM Types*, catalogues consultés le 2026-12-14. <https://www.ovhcloud.com/en/public-cloud/gpu/> · <https://www.scaleway.com/en/pricing/gpu/> · <https://docs.outscale.com/en/userguide/VM-Types.html>
[^25]: NVIDIA, *H200 GPU* (H200 NVL : « 2- or 4-way NVIDIA NVLink bridge »), lu le 2026-12-16. <https://www.nvidia.com/en-us/data-center/h200/>

---
title: "🏭 Serveurs rack GPU"
description: Guide de choix des serveurs 1U/2U/4U et nœuds HGX pour l'inférence LLM on-premise — entre workstation et datacenter.
sidebar:
  order: 3
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: true
---

> [!tip] En bref
> Les serveurs rack comblent le fossé entre **station multi-GPU** (bureau) et **nœud HGX** (datacenter). Ils hébergent 1 à 8 GPU avec alimentation, refroidissement et [[00-lexique/pcie|PCIe]]/[[00-lexique/nvlink|NVLink]] adaptés à une charge [[00-lexique/vllm|vLLM]] 24/7.

Après les [[02-materiel/apu-and-unified-memory|APU mémoire unifiée]] (PME légère) et les [[02-materiel/stations-multi-gpu|stations bureau]], les **serveurs rack GPU** sont la brique standard des scénarios **B** (appliance rackable) et **D** (datacenter) — voir [[04-blueprints/scenario-b-sme-appliance|Scénario B]] et [[04-blueprints/scenario-d-datacenter|Scénario D]].

---

## 1. Formats et capacité GPU

| Format | GPU typiques | Usage inférence |
| :-- | :-- | :-- |
| **1U** | 1–2 GPU (souvent RTX/L40S) | PME, edge, modèles ≤ 30B quantifiés |
| **2U** | 2–4 GPU PCIe | Sweet spot PME / ETI — [[00-lexique/vllm\|vLLM]] multi-utilisateurs |
| **4U** | 4–8 GPU, parfois NVLink intra-nœud | Modèles 70B+, tensor parallelism |
| **HGX / OAM / NVL72** | 8× H100/H200/B200/**B300**, [[00-lexique/nvswitch\|NVSwitch]] ; Vera Rubin (NVL72) en pleine production depuis août 2026, d'abord pour les grands clouds[^5] | Datacenter, modèles 405B+, [[00-lexique/tensor-parallelism\|TP]] massif |

La contrainte n°1 reste la **[[00-lexique/vram|VRAM]] totale adressable** : un Llama 3 70B en FP16 demande ~140 Go de poids seuls, sans compter le [[00-lexique/kv-cache|KV Cache]] concurrent.

Hors NVIDIA, trois annonces de 2026 complètent le paysage rack sans le changer pour une PME. Côté AMD, le rack **Helios** (72 Instinct MI455X HBM4, 18 EPYC « Venice », réseau Pensando) est déclaré « en production » depuis le 2026-07-23, avec Bull, HPE, Lenovo et Supermicro comme intégrateurs, et AMD maintient la cible du second semestre 2026 malgré les rumeurs de retard : pour un datacenter souverain, c'est une alternative à qualifier en 2027, pas un achat 2026[^3][^10]. Le **Cerebras CS-4** (2026-08-18, trois Wafer Scale Engine 3 Turbo, SRAM on-chip, « jusqu'à 30× » le débit d'inférence d'un système GPU selon Cerebras) vise les neoclouds et hyperscalers, en vente directe sans prix public[^7]. Enfin Intel prépare **Crescent Island**, un GPU d'inférence à 160 Go de LPDDR5X sans date publiée (voir [[02-materiel/stations-multi-gpu|Stations multi-GPU]]).

---

## 2. RTX consumer vs GPU datacenter

| Critère | RTX 5090 / RTX PRO 6000 (workstation/rack 2U) | H100 / H200 / B200 / B300 (HGX) |
| :-- | :-- | :-- |
| **VRAM** | 32–96 Go GDDR7 | 80–288 Go [[00-lexique/hbm\|HBM]] |
| **Bande passante mémoire** | ~1,8 To/s[^6] | ~3–8 To/s |
| **NVLink multi-GPU** | Aucun (pas de NVLink depuis Ada ; PCIe seulement)[^6] | [[00-lexique/nvswitch\|NVSwitch]] full mesh |
| **Coût d'acquisition** | Nettement inférieur au HGX, mais l'écart se réduit avec la hausse 2026 des GPU GDDR7 (RTX PRO 6000 ~16 000 \$, RTX 5090 ≥ 5 000 \$, voir [[02-materiel/stations-multi-gpu\|Stations multi-GPU]]) ; un serveur 8× RTX PRO 6000 est listé ~266 k\$ par un OEM en juillet 2026[^3] | TCO datacenter, support enterprise ; pas de prix catalogue public pour HGX B300 / GB300 |
| **Meilleur pour** | Scénario B, labo charge modérée | Scénario D, SLA strict, gros modèles |

> [!warning] Ne pas extrapoler les benchmarks bureau
> Une RTX 5090 excellente en bench solo ne remplace pas un nœud HGX pour 50 requêtes concurrentes sur un 70B — le goulot devient KV Cache + [[00-lexique/memory-bandwidth|bande passante mémoire]], pas le pic TFLOPS.

Les générations précédentes restent des achats sûrs : NVIDIA AI Enterprise Infra 8.x (mai 2026) conserve A100, H100/H200, L40/L40S et RTX 6000 Ada parmi les GPU supportés ; seuls les V100, RTX 4000 SFF Ada, RTX A4000 et Quadro RTX ont été retirés (encore supportés sur la ligne 7.x LTSB)[^9].

---

## 3. Serveurs à cartes PCIe : L40S et A100

Entre la station de bureau et le nœud HGX, un serveur rack de deux à quatre cartes PCIe suffit souvent à une équipe, ou à un service en ligne de taille modeste.

| GPU | Mémoire | Bande passante | FP8 natif | Consommation | Chez les hébergeurs français, au 2026-12-14[^18] |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **NVIDIA L40S** | 48 Go GDDR6 | 864 Go/s | ✅ Oui | 350 W | OVHcloud et Scaleway |
| **NVIDIA A100** | 80 Go HBM2e (existe aussi en 40 Go) | 1 935 Go/s en PCIe, 2 039 Go/s en SXM | ❌ Non (INT8, FP16, BF16) | 300 W en PCIe, 400 W en SXM | Absente des catalogues d'OVHcloud, de Scaleway et d'Outscale |

Spécifications : fiches NVIDIA[^16][^17].

**Le L40S** est fait pour le serveur : refroidissement passif, par le flux d'air du châssis, et usage prévu jour et nuit[^16]. Il n'a ni NVLink ni mémoire HBM, et sa bande passante est la moitié de celle d'une RTX PRO 6000 (1 792 Go/s)[^6][^16] : à un seul utilisateur, la carte de station écrit plus vite. Deux L40S donnent 96 Go : un modèle 70B en FP8 (~70 Go de poids) y tient, et il reste une vingtaine de Go pour le cache des conversations.

**L'A100** n'a pas de FP8 natif, mais sa bande passante HBM2e la garde utile pour des modèles en FP16 ou BF16. Elle a de l'intérêt si vous en avez déjà, ou chez un hébergeur qui la loue encore.

**Le coût par token se calcule, il ne se lit pas.** Les résultats MLPerf Inference donnent des débits et, en option, une puissance, jamais un coût[^19]. Partez du prix d'achat ou de location du moment et d'un débit mesuré avec votre modèle : [[04-blueprints/tco-comparison|💰 Combien ça coûte]].

---

## 4. Dimensionnement rapide

**Étape 1 — Poids du modèle cible**  
Utilisez [[01-fondations/quantization-4bit-8bit|quantification 4/8-bit]] et [[03-stack-logicielle/choose-your-model|Choisir son modèle]] pour estimer la VRAM poids.

**Étape 2 — KV Cache concurrent**  
Référez-vous à [[01-fondations/kv-cache-and-context|KV Cache et contexte]] : chaque session active consomme de la VRAM proportionnelle à la longueur de contexte.

**Étape 3 — Moteur**  
[[00-lexique/ollama|Ollama]] sur 1 GPU RTX convient au test ; la production multi-user bascule vers [[00-lexique/vllm|vLLM]][^2] ou SGLang (CUDA 13 par défaut depuis l'été 2026) ; TensorRT-LLM[^1] est stable en 1.3.0 depuis le 20 novembre 2026 (la 1.4 est en release candidate ; télémétrie d'usage active par défaut, à désactiver sur un déploiement souverain)[^12] — [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ Moteurs d'inférence]].

**Étape 4 — Réseau multi-nœuds**  
Au-delà d'un nœud, le fabric [[02-materiel/network-roce-infiniband-thunderbolt|RoCE ou InfiniBand]] devient obligatoire pour le [[00-lexique/tensor-parallelism|tensor parallelism]] inter-serveurs.

---

## 5. Pièges d'achat

- **Sous-estimer le refroidissement et l'alimentation** : GPU datacenter en 1U = bruit et thermique extrêmes ; prévoir salle ou baie adaptée.
- **PCIe x16 partagé** : vérifier le découpage des lanes quand 4 GPU partagent le même CPU — voir [[02-materiel/stations-multi-gpu|Stations multi-GPU]] (mêmes principes).
- **Licences et support** : certains constructeurs restreignent l'usage « datacenter » des cartes gaming — lire les EULA avant déploiement prod.
- **Oublier le front applicatif** : le rack GPU sert [[00-lexique/vllm|vLLM]] ; l'UI utilisateur reste [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/open-webui|Open WebUI]] ou équivalent.
- **Sous-estimer la RAM système** : la DRAM augmente encore chaque trimestre (voir [[04-blueprints/tco-comparison|💰 Combien ça coûte]]) ; les nœuds qui déchargent du KV cache ou des poids en RAM se chiffrent désormais aussi en euros par Go.
- **Partager le serveur GPU avec d'autres applications** : l'ANSSI recommande de dédier les GPU au système d'IA et de ne les partager qu'entre modèles de même niveau de sensibilité. Sous virtualisation, elle demande de dédier les hyperviseurs qui accèdent aux GPU, ou au minimum de restreindre par un filtrage matériel IOMMU l'accès des VM à la mémoire des cartes (recommandation R16, guide ANSSI-PA-102 d'avril 2024)[^13]. Pour partager une carte entre plusieurs modèles cloisonnés, MIG la découpe en instances dont la mémoire, le cache et les pannes sont isolés. Au T4 2026, cela donne jusqu'à 7 instances sur A100, H100, H200, B200 et B300, et 4 sur RTX PRO 6000 Blackwell ; L40S, RTX 6000 Ada et RTX 5090 ne prennent pas MIG en charge[^14]. Pour réserver une carte entière à une VM (passthrough), il faut un CPU et une carte mère compatibles IOMMU (VT-d) et un groupe IOMMU propre à la carte : vérifiez-le avant l'achat[^15].

---

## 📋 Le conseil de l'architecte

Pour une **PME** qui veut un rack 2U × 2× L40S (48 Go, 350 W) ou RTX PRO 6000 (96 Go, ~16 000 $ au T3 2026) : dimensionnez pour un modèle 32B–70B quantifié + 10–20 utilisateurs concurrents, front Open WebUI, [[00-lexique/vllm|vLLM]] derrière reverse proxy — blueprint [[04-blueprints/scenario-b-sme-appliance|B]].

Pour un **datacenter** : commencez par le modèle cible (405B ? 70B dense ? MoE ?) et descendez vers le nombre de GPU HGX — blueprint [[04-blueprints/scenario-d-datacenter|D]].

---

## 📚 Sources

[^1]: NVIDIA, *TensorRT-LLM* et documentation GPU datacenter. <https://nvidia.github.io/TensorRT-LLM/>
[^2]: vLLM, *Parallelism and Scaling*. <https://docs.vllm.ai/en/stable/serving/parallelism_scaling/>
[^3]: AMD, *AAI 2026: AMD Delivers Full-Stack Compute for the Agentic AI Era*, 23 juillet 2026. <https://ir.amd.com/news-events/press-releases/detail/1294/aai-2026-amd-delivers-full-stack-compute-for-the-agentic-ai-era>
[^5]: NVIDIA Newsroom, *NVIDIA Announces Financial Results for Second Quarter Fiscal 2027*, 26 août 2026. <https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-second-quarter-fiscal-2027>
[^6]: NVIDIA, *RTX PRO 6000 Blackwell Workstation Edition*. <https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/> · NVIDIA, *GeForce RTX 5090* (32 Go GDDR7, bus 512-bit, 575 W). <https://www.nvidia.com/fr-fr/geforce/graphics-cards/50-series/rtx-5090/>
[^7]: Cerebras, *Introducing Cerebras CS-4*, 18 août 2026. <https://www.cerebras.ai/blog/introducing-cerebras-cs-4>
[^9]: NVIDIA, *NVIDIA AI Enterprise — End-of-Life Notices*, relu le 2026-10-10. <https://docs.nvidia.com/ai-enterprise/lifecycle/latest/eol-notices.html>
[^10]: Tom's Hardware, *AMD denies report of MI455X delays as Nvidia VR200 systems are rumored to arrive early — company says Helios systems on target for 2H 2026*, septembre 2026. <https://www.tomshardware.com/tech-industry/artificial-intelligence/amd-denies-report-of-mi455x-delays-as-nvidia-vr200-systems-are-rumored-to-arrive-early-company-says-helios-systems-on-target-for-2h-2026>
[^12]: PyPI, *tensorrt-llm*, relevé le 2026-11-20. <https://pypi.org/project/tensorrt-llm/> · vLLM Project, *Release v0.28.0* (CUDA 13 par défaut), août 2026. <https://github.com/vllm-project/vllm/releases/tag/v0.28.0> · SGLang Project, *Release v0.5.20* (CUDA 13 obligatoire), 18 septembre 2026. <https://github.com/sgl-project/sglang/releases/tag/v0.5.20>
[^13]: ANSSI, *Recommandations de sécurité pour un système d'IA générative*, 29 avril 2024. <https://messervices.cyber.gouv.fr/documents-guides/Recommandations_de_s%C3%A9curit%C3%A9_pour_un_syst%C3%A8me_d_IA_g%C3%A9n%C3%A9rative.pdf>
[^14]: NVIDIA, *MIG User Guide*, mis à jour le 2026-11-04, consulté le 2026-11-22. <https://docs.nvidia.com/datacenter/tesla/mig-user-guide/introduction.html> · <https://docs.nvidia.com/datacenter/tesla/mig-user-guide/supported-gpus.html>
[^15]: Proxmox, *PCI Passthrough*, modifiée le 2026-01-14. <https://pve.proxmox.com/wiki/PCI_Passthrough>
[^16]: NVIDIA, *L40S GPU*, relue le 2026-12-15. <https://www.nvidia.com/en-us/data-center/l40s/>
[^17]: NVIDIA, *A100 Tensor Core GPU*, lue le 2026-12-15. <https://www.nvidia.com/en-us/data-center/a100/>
[^18]: OVHcloud, *Cloud GPU* ; Scaleway, *GPU Instances* (tarifs) ; OUTSCALE, *VM Types*, catalogues consultés le 2026-12-14. <https://www.ovhcloud.com/en/public-cloud/gpu/> · <https://www.scaleway.com/en/pricing/gpu/> · <https://docs.outscale.com/en/userguide/VM-Types.html>
[^19]: MLCommons, *MLPerf Inference: Datacenter*, relu le 2026-10-10. <https://mlcommons.org/benchmarks/inference-datacenter/>

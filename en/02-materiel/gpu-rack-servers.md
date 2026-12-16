---
title: "🏭 GPU rack servers"
description: Guide to choosing 1U/2U/4U servers and HGX nodes for on-premise LLM inference — between workstation and datacenter.
sidebar:
  order: 3
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: true
---

> [!tip] In brief
> Rack servers bridge the gap between **multi-GPU workstations** (office) and **HGX nodes** (datacenter). They host 1 to 8 GPUs with power, cooling, and [[00-lexique/pcie|PCIe]]/[[00-lexique/nvlink|NVLink]] suited to 24/7 [[00-lexique/vllm|vLLM]] load.

After [[02-materiel/apu-and-unified-memory|unified-memory APUs]] (light SMB) and [[02-materiel/stations-multi-gpu|office workstations]], **GPU rack servers** are the standard building block for scenarios **B** (rackable appliance) and **D** (datacenter) — see [[04-blueprints/scenario-b-sme-appliance|Scenario B]] and [[04-blueprints/scenario-d-datacenter|Scenario D]].

---

## 1. Form factors and GPU capacity

| Format | Typical GPUs | Inference use |
| :-- | :-- | :-- |
| **1U** | 1–2 GPU (often RTX/L40S) | SMB, edge, models ≤ 30B quantized |
| **2U** | 2–4 PCIe GPUs | SMB / mid-market sweet spot — multi-user [[00-lexique/vllm\|vLLM]] |
| **4U** | 4–8 GPU, sometimes intra-node NVLink | 70B+ models, tensor parallelism |
| **HGX / OAM / NVL72** | 8× H100/H200/B200/**B300**, [[00-lexique/nvswitch\|NVSwitch]]; Vera Rubin (NVL72) in full production since August 2026, first for the large clouds[^5] | Datacenter, 405B+ models, massive [[00-lexique/tensor-parallelism\|TP]] |

Constraint #1 remains **total addressable [[00-lexique/vram|VRAM]]**: a Llama 3 70B in FP16 needs ~140 GB of weights alone, not counting concurrent [[00-lexique/kv-cache|KV Cache]].

Outside NVIDIA, three 2026 announcements complete the rack landscape without changing it for an SMB. On the AMD side, the **Helios** rack (72 Instinct MI455X HBM4, 18 EPYC "Venice", Pensando networking) has been declared "in production" since 2026-07-23, with Bull, HPE, Lenovo, and Supermicro as integrators, and AMD maintains its second-half 2026 target despite delay rumors: for a sovereign datacenter, it is an alternative to qualify in 2027, not a 2026 purchase[^3][^10]. The **Cerebras CS-4** (2026-08-18, three Wafer Scale Engine 3 Turbo, on-chip SRAM, "up to 30×" the inference throughput of a GPU system according to Cerebras) targets neoclouds and hyperscalers, sold direct with no public price[^7]. Finally, Intel is preparing **Crescent Island**, an inference GPU with 160 GB of LPDDR5X and no published date (see [[02-materiel/stations-multi-gpu|Multi-GPU workstations]]).

---

## 2. Consumer RTX vs datacenter GPU

| Criterion | RTX 5090 / RTX PRO 6000 (workstation/rack 2U) | H100 / H200 / B200 / B300 (HGX) |
| :-- | :-- | :-- |
| **VRAM** | 32–96 GB GDDR7 | 80–288 GB [[00-lexique/hbm\|HBM]] |
| **Memory bandwidth** | ~1.8 TB/s[^6] | ~3–8 TB/s |
| **Multi-GPU NVLink** | None (no NVLink since Ada; PCIe only)[^6] | [[00-lexique/nvswitch\|NVSwitch]] full mesh |
| **Acquisition cost** | Significantly lower than HGX, but the gap is narrowing with the 2026 rise in GDDR7 GPU prices (RTX PRO 6000 ~$16,000, RTX 5090 ≥ $5,000, see [[02-materiel/stations-multi-gpu\|Multi-GPU workstations]]); an 8× RTX PRO 6000 server is listed at ~$266k by an OEM in July 2026[^3] | Datacenter TCO, enterprise support; no public list price for HGX B300 / GB300 |
| **Best for** | Scenario B, moderate-load lab | Scenario D, strict SLA, large models |

> [!warning] Do not extrapolate office benchmarks
> An excellent solo RTX 5090 bench does not replace an HGX node for 50 concurrent requests on a 70B — the bottleneck becomes KV Cache + [[00-lexique/memory-bandwidth|memory bandwidth]], not peak TFLOPS.

Previous generations remain safe purchases: NVIDIA AI Enterprise Infra 8.x (May 2026) keeps A100, H100/H200, L40/L40S, and RTX 6000 Ada among supported GPUs; only V100, RTX 4000 SFF Ada, RTX A4000, and Quadro RTX have been retired (still supported on the 7.x LTSB line)[^9].

---

## 3. Servers with PCIe cards: L40S and A100

Between the workstation and the HGX node, a rack server with two to four PCIe cards is often enough for a team, or for a modest online service.

| GPU | Memory | Bandwidth | Native FP8 | Power draw | At French hosts, as of 2026-12-14[^18] |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **NVIDIA L40S** | 48 GB GDDR6 | 864 GB/s | ✅ Yes | 350 W | OVHcloud and Scaleway |
| **NVIDIA A100** | 80 GB HBM2e (also exists as 40 GB) | 1,935 GB/s in PCIe, 2,039 GB/s in SXM | ❌ No (INT8, FP16, BF16) | 300 W in PCIe, 400 W in SXM | Absent from the catalogues of OVHcloud, Scaleway and Outscale |

Specifications: NVIDIA data sheets[^16][^17].

**The L40S** is made for the server: passive cooling, by the chassis airflow, and designed for round-the-clock use[^16]. It has neither NVLink nor HBM memory, and its bandwidth is half that of an RTX PRO 6000 (1,792 GB/s)[^6][^16]: with a single user, the workstation card writes faster. Two L40S give 96 GB: a 70B model in FP8 (~70 GB of weights) fits, and about twenty GB remain for the conversation cache.

**The A100** has no native FP8, but its HBM2e bandwidth keeps it useful for models in FP16 or BF16. It is of interest if you already own some, or at a host that still rents it.

**The cost per token is computed, not read.** MLPerf Inference results give throughputs and, optionally, power, never a cost[^19]. Start from the current purchase or rental price and from a throughput measured with your model: [[04-blueprints/tco-comparison|💰 What it costs]].

---

## 4. Quick sizing

**Step 1 — Target model weight**  
Use [[01-fondations/quantization-4bit-8bit|4/8-bit quantization]] and [[03-stack-logicielle/choose-your-model|Choosing your model]] to estimate weight VRAM.

**Step 2 — Concurrent KV Cache**  
Refer to [[01-fondations/kv-cache-and-context|KV Cache and context]]: each active session consumes VRAM proportional to context length.

**Step 3 — Engine**  
[[00-lexique/ollama|Ollama]] on a single RTX GPU suits testing; multi-user production switches to [[00-lexique/vllm|vLLM]][^2] or SGLang (CUDA 13 by default since summer 2026); TensorRT-LLM[^1] has been stable at 1.3.0 since 20 November 2026 (1.4 is in release candidate; usage telemetry is enabled by default and should be disabled on a sovereign deployment)[^12] — [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ Inference engines]].

**Step 4 — Multi-node network**  
Beyond one node, the [[02-materiel/network-roce-infiniband-thunderbolt|RoCE or InfiniBand]] fabric becomes mandatory for inter-server [[00-lexique/tensor-parallelism|tensor parallelism]].

---

## 5. Purchase pitfalls

- **Underestimating cooling and power**: datacenter GPUs in 1U = extreme noise and thermals; plan for a suitable room or rack.
- **Shared PCIe x16**: check lane splitting when 4 GPUs share the same CPU — see [[02-materiel/stations-multi-gpu|Multi-GPU workstations]] (same principles).
- **Licenses and support**: some vendors restrict "datacenter" use of gaming cards — read EULAs before production deployment.
- **Forgetting the application front end**: the GPU rack serves [[00-lexique/vllm|vLLM]]; the user UI remains [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/open-webui|Open WebUI]] or equivalent.
- **Underestimating system RAM**: DRAM is still rising every quarter (see [[04-blueprints/tco-comparison|💰 What it costs]]); nodes that offload KV cache or weights to RAM are now also priced in euros per GB.
- **Sharing the GPU server with other applications**: ANSSI recommends dedicating GPUs to the AI system and sharing them only between models of the same sensitivity level. Under virtualization, it asks that the hypervisors accessing the GPUs be dedicated, or at the very least that VM access to the cards' memory be restricted through IOMMU hardware filtering (recommendation R16, ANSSI-PA-102 guide of April 2024)[^13]. To share one card between several partitioned models, MIG splits it into instances whose memory, cache, and faults are isolated. As of Q4 2026, this gives up to 7 instances on A100, H100, H200, B200, and B300, and 4 on RTX PRO 6000 Blackwell; L40S, RTX 6000 Ada, and RTX 5090 do not support MIG[^14]. To reserve a whole card for a VM (passthrough), you need an IOMMU-capable (VT-d) CPU and motherboard and a clean IOMMU group for the card: check this before buying[^15].

---

## 📋 The architect's advice

For an **SMB** wanting a 2U rack × 2× L40S (48 GB, 350 W) or RTX PRO 6000 (96 GB, ~$16,000 in Q3 2026): size for a 32B–70B quantized model + 10–20 concurrent users, Open WebUI front, [[00-lexique/vllm|vLLM]] behind a reverse proxy — blueprint [[04-blueprints/scenario-b-sme-appliance|B]].

For a **datacenter**: start with the target model (405B? 70B dense? MoE?) and work down to the number of HGX GPUs — blueprint [[04-blueprints/scenario-d-datacenter|D]].

---

## 📚 Sources

[^1]: NVIDIA, *TensorRT-LLM* and datacenter GPU documentation. <https://nvidia.github.io/TensorRT-LLM/>
[^2]: vLLM, *Parallelism and Scaling*. <https://docs.vllm.ai/en/stable/serving/parallelism_scaling/>
[^3]: AMD, *AAI 2026: AMD Delivers Full-Stack Compute for the Agentic AI Era*, 23 July 2026. <https://ir.amd.com/news-events/press-releases/detail/1294/aai-2026-amd-delivers-full-stack-compute-for-the-agentic-ai-era>
[^5]: NVIDIA Newsroom, *NVIDIA Announces Financial Results for Second Quarter Fiscal 2027*, 26 August 2026. <https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-second-quarter-fiscal-2027>
[^6]: NVIDIA, *RTX PRO 6000 Blackwell Workstation Edition*. <https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/> · NVIDIA, *GeForce RTX 5090* (32 GB GDDR7, 512-bit bus, 575 W). <https://www.nvidia.com/fr-fr/geforce/graphics-cards/50-series/rtx-5090/>
[^7]: Cerebras, *Introducing Cerebras CS-4*, 18 August 2026. <https://www.cerebras.ai/blog/introducing-cerebras-cs-4>
[^9]: NVIDIA, *NVIDIA AI Enterprise — End-of-Life Notices*, re-read on 2026-10-10. <https://docs.nvidia.com/ai-enterprise/lifecycle/latest/eol-notices.html>
[^10]: Tom's Hardware, *AMD denies report of MI455X delays as Nvidia VR200 systems are rumored to arrive early — company says Helios systems on target for 2H 2026*, September 2026. <https://www.tomshardware.com/tech-industry/artificial-intelligence/amd-denies-report-of-mi455x-delays-as-nvidia-vr200-systems-are-rumored-to-arrive-early-company-says-helios-systems-on-target-for-2h-2026>
[^12]: PyPI, *tensorrt-llm*, captured 2026-11-20. <https://pypi.org/project/tensorrt-llm/> · vLLM Project, *Release v0.28.0* (CUDA 13 by default), August 2026. <https://github.com/vllm-project/vllm/releases/tag/v0.28.0> · SGLang Project, *Release v0.5.20* (CUDA 13 required), 18 September 2026. <https://github.com/sgl-project/sglang/releases/tag/v0.5.20>
[^13]: ANSSI, *Recommandations de sécurité pour un système d'IA générative*, 29 April 2024. <https://messervices.cyber.gouv.fr/documents-guides/Recommandations_de_s%C3%A9curit%C3%A9_pour_un_syst%C3%A8me_d_IA_g%C3%A9n%C3%A9rative.pdf>
[^14]: NVIDIA, *MIG User Guide*, updated 2026-11-04, accessed 2026-11-22. <https://docs.nvidia.com/datacenter/tesla/mig-user-guide/introduction.html> · <https://docs.nvidia.com/datacenter/tesla/mig-user-guide/supported-gpus.html>
[^15]: Proxmox, *PCI Passthrough*, modified 2026-01-14. <https://pve.proxmox.com/wiki/PCI_Passthrough>
[^16]: NVIDIA, *L40S GPU*, re-read on 2026-12-15. <https://www.nvidia.com/en-us/data-center/l40s/>
[^17]: NVIDIA, *A100 Tensor Core GPU*, read on 2026-12-15. <https://www.nvidia.com/en-us/data-center/a100/>
[^18]: OVHcloud, *Cloud GPU*; Scaleway, *GPU Instances* (pricing); OUTSCALE, *VM Types*, catalogues accessed 2026-12-14. <https://www.ovhcloud.com/en/public-cloud/gpu/> · <https://www.scaleway.com/en/pricing/gpu/> · <https://docs.outscale.com/en/userguide/VM-Types.html>
[^19]: MLCommons, *MLPerf Inference: Datacenter*, re-read on 2026-10-10. <https://mlcommons.org/benchmarks/inference-datacenter/>

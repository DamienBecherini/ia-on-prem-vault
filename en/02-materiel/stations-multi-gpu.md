---
title: "🧩 Multi-GPU Workstations: NVIDIA, PCIe, and VRAM"
description: "Understand when multiple discrete GPUs truly help on-premise AI inference, and why interconnect often matters more than card count."
sidebar:
  order: 2
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: true
---

> [!tip] In brief
> Multiple GPUs multiply available VRAM, but interconnect decides efficiency. Without NVLink (reserved for datacenter lines), cards share data over PCIe — useful for capacity, not for tensor parallelism.

After [[02-materiel/apu-and-unified-memory|unified memory]], the other major family of on-premise AI machines is the **multi-GPU workstation**: several NVIDIA cards in one tower, or several accelerators in a server.

The idea looks simple: add the [[00-lexique/vram|VRAM]] of several cards to load larger models. In practice, **multi-GPU** is not a simple “memory pool”. You must choose a parallelism mode, accept inter-card traffic, and understand whether that traffic goes over [[00-lexique/pcie|PCIe]], [[00-lexique/nvlink|NVLink]], or an [[00-lexique/rdma|RDMA]] / [[00-lexique/roce|RoCE]] fabric.

> [!note] Related link
> For model + cache sizing, see [[01-fondations/quantization-4bit-8bit|Quantization]] and [[01-fondations/kv-cache-and-context|KV Cache]].

---

## 🎯 Why Multi-GPU?

A multi-GPU workstation addresses three different needs:

1. **Memory capacity:** load a model that does not fit on a single card.
2. **Throughput:** serve more requests in parallel, often by replicating the model.
3. **Latency:** speed up a large model by spreading its compute across several GPUs.

These three goals do not require the same architecture. A two-card machine can excel at serving two independent users but disappoint at accelerating a single model if the cards communicate only over PCIe.

---

## 🧱 The Hardware Landscape: Workstation vs Server

### 1. PCIe Workstation GPUs

Professional workstation cards maximize flexibility: they fit standard x86 towers, use CUDA, and stay compatible with common inference engines.

| Card | Memory | Memory Bandwidth | Interface | Power |
| :--- | :--- | :--- | :--- | :--- |
| NVIDIA RTX 6000 Ada | 48 GB GDDR6 ECC | 960 GB/s (datasheet) | PCIe 4.0 x16 | 300 W |
| NVIDIA RTX PRO 5000 Blackwell | 48 or 72 GB GDDR7 ECC | 1,344 GB/s | PCIe 5.0 | 300 W |
| NVIDIA RTX PRO 5500 Blackwell | 84 GB GDDR7 ECC | 1,398 GB/s | PCIe 5.0 | up to 600 W |
| NVIDIA RTX PRO 6000 Blackwell Workstation | 96 GB GDDR7 ECC | 1,792 GB/s | PCIe 5.0 | 600 W |

Sources: datasheets of the RTX 6000 Ada [^1] and of the RTX PRO 6000 Blackwell [^2].

In Q3 2026, NVIDIA lists the RTX PRO 6000 Blackwell at **US$16,000** on its store, double its 2025 pre-order price (under $8,000); the RTX 5090 (32 GB, 1,792 GB/s, 575 W) disappeared from first-hand retail in the US in September 2026; it came back at Newegg in mid-November, at $6,199 to $7,349 depending on the model, against a $1,999 MSRP [^10][^11]. These increases track memory prices (see [[04-blueprints/tco-comparison|💰 What it costs]]). Every price in this chapter is therefore dated and must be re-checked with each quote.

These cards are very attractive for on-premise because they offer **fast local VRAM** and a mature software ecosystem. But in a standard multi-GPU workstation, inter-card traffic depends entirely on the PCIe bus.

> [!warning] Common pitfall — NVLink on workstations
> RTX workstation cards (RTX 6000 Ada, RTX PRO 6000 Blackwell) and consumer lines (RTX 40xx, RTX 50xx) **no longer have a physical NVLink connector** since the Ada Lovelace generation. NVIDIA removed external NVLink bridges from all desktop and workstation lines.
> It is therefore **impossible to buy two RTX PRO 6000 cards and link them via NVLink**: the connector simply does not exist on these cards [^1][^2].
> NVLink today is **reserved for datacenter GPUs**: a few PCIe server cards linked by a bridge, such as the H200 NVL (2 or 4 cards)[^25], and above all the SXM modules (A100, H100, H200, B200, B300) of HGX/DGX/NVL72 systems — including the Vera Rubin generation, in full production since August 2026 for the large clouds [^12] — an entirely different machine category: an 8-GPU NVLink node costs about €280,000 and up (see [[04-blueprints/scenario-d-datacenter|Scenario D]]).

vLLM 0.30 (September 2026) offers an optimized PCIe all-reduce (FlashInfer, opt-in) for multi-GPU workstations without NVLink; this reduces the TP penalty over PCIe without eliminating it [^17].

#### A single 32 to 96 GB card: prices in France

Between the 32 GB consumer card and the 96 GB RTX PRO 6000, intermediate cards now exist[^18][^19][^20]. Prices incl. VAT noted at LDLC on 7 December 2026: they are far above US list prices, and change from one week to the next[^22]. Re-read on 15 December, the 84 GB and 96 GB cards are at the same price and shown as "en stock dans + de 15 jours" (in stock in more than 15 days).

| Card | Memory | Bandwidth | Power | LDLC price (incl. VAT) | Software side |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Intel Arc Pro B70 | 32 GB GDDR6 | 608 GB/s | 230 W | €2,399.95 (ASRock); list price $949[^21] | vLLM: "basic" support for Intel Arc cards; llama.cpp via SYCL; Ollama via Vulkan only[^23] |
| AMD Radeon AI PRO R9700 | 32 GB GDDR6 | 640 GB/s | 300 W | €2,799.95 (Gigabyte) | Ollama names it (ROCm 7 on Linux); vLLM covers the Radeon RX 9000, same chip[^23] |
| NVIDIA RTX 5090 | 32 GB GDDR7 | 1,792 GB/s | 575 W | €9,299.95 (MSI); list price $1,999[^11] | CUDA |
| NVIDIA RTX PRO 5000 Blackwell | 48 GB GDDR7 ECC | 1,344 GB/s | 300 W | €10,939.96 (PNY); 72 GB version with no price displayed | CUDA |
| NVIDIA RTX PRO 5500 Blackwell | 84 GB GDDR7 ECC | 1,398 GB/s | up to 600 W | €16,469.95 (PNY; €18,259.95 in the OEM version) | CUDA; designed for rack workstations |
| NVIDIA RTX PRO 6000 Blackwell | 96 GB GDDR7 ECC | 1,792 GB/s | 600 W | €19,369.94 (PNY, OEM version) | CUDA |

At 32 GB, the Intel and AMD cards cost three to four times less than an RTX 5090 in France, for about a third of its bandwidth: on the same model, expect roughly three times fewer tokens per second (see [[01-fondations/memory-bandwidth|Memory Bandwidth]]). Their software stack is less mature than CUDA: check that your inference engine supports them before buying.

#### How far a workstation goes

When the data must stay with you, including on an isolated network, datacenter GPUs are not mandatory: a workstation with one or two RTX 6000 Ada (48 GB), or one RTX PRO 6000 (96 GB), can serve a team. The number of people depends on the model, the length of the exchanges and the number of simultaneous requests: measure it with your own workload before buying a second machine.

For a service open day and night to many users, the question becomes one of chassis, cooling and support: see [[02-materiel/gpu-rack-servers|GPU rack servers]], which also compares the L40S and the A100.

### 2. NVLink / NVSwitch Servers

NVIDIA datacenter servers change category: in an HGX/DGX system, GPUs can communicate via **NVLink** and **NVSwitch** rather than PCIe alone.

NVIDIA describes eight-GPU HGX H100/H200 systems as machines where each Hopper GPU can communicate at **900 GB/s** with the others via NVLink/NVSwitch, with a non-blocking fabric within the node [^3]. For Blackwell, NVIDIA states that fifth-generation NVLink doubles per-GPU speed to **1,800 GB/s** in supported systems [^3].

This level of interconnect is not a detail: it makes **tensor parallelism** much more viable, because GPUs must exchange activations and intermediate results on every generation step.

---

## 🛣️ PCIe: The Discrete Bottleneck

PCIe is the general-purpose bus linking CPU, GPU, SSD, and network cards. PCI-SIG states that PCIe 5.0 reaches **32 GT/s per lane**, double PCIe 4.0 [^4].

For a GPU in **x16**, that gives a theoretical order of magnitude of about **64 GB/s per direction** on PCIe 5.0, before real platform constraints. That is high for general I/O but very low compared to internal bandwidth on a modern GPU: 960 GB/s on RTX 6000 Ada, 1,792 GB/s on RTX PRO 6000 Blackwell [^1][^2].

```mermaid
graph TD
    A[System RAM] -->|PCIe x16: tens of GB/s| B[GPU 0 - Local VRAM]
    A -->|PCIe x16: tens of GB/s| C[GPU 1 - Local VRAM]
    B -. inter-GPU exchange via PCIe .-> C
    B -->|GDDR/HBM: hundreds to thousands of GB/s| D[GPU 0 Compute]
    C -->|GDDR/HBM: hundreds to thousands of GB/s| E[GPU 1 Compute]
```

Consequence: if an inference engine must synchronize two GPUs heavily over PCIe, expected speedup can vanish. PCIe multi-GPU works better when communication is rare, requests are independent, or the engine picks a suitable parallelism mode.

### PCIe Switches (Broadcom PLX) — P2P Without the CPU

In a standard workstation, traffic between two cards goes through the CPU and system RAM. Some workstation motherboards (HEDT) and entry-level server boards include a **PCIe switch** chip (Broadcom PLX PEX series), which lets two cards exchange data directly, *Peer-to-Peer*: the CPU is freed and latency drops, but throughput stays that of PCIe.

> [!note] P2P PCIe limits
> Even with a PLX switch, bandwidth stays ~64 GB/s per direction — 7 to 14 times less than an NVLink/NVSwitch fabric (450 GB/s per direction on Hopper, 900 GB/s on Blackwell). P2P PCIe is enough for *pipeline parallelism* with low exchange frequency, not for intensive *tensor parallelism* that requires per-layer traffic.

---

## 🧠 Parallelism Modes

### Data Parallel: Multiple Model Copies

**Data parallel** replicates the model on several GPUs. Each card serves different requests.

* **Advantage:** very efficient for multi-user throughput when the model fits on one card.
* **Limit:** VRAM does not add up for a single model, because each GPU keeps its own copy.

TensorRT-LLM describes this mode as suited to large batches and high-throughput scenarios [^5].

### Tensor Parallel: One Model Split Per Layer

**Tensor parallelism** shards weights of the same layer across several GPUs. It is the intuitive mode when a model is too large for one card.

vLLM recommends this mode when the model does not fit on one GPU but fits in a multi-GPU node; configure e.g. `--tensor-parallel-size 4` for four GPUs [^6]. TensorRT-LLM also describes TP as weight sharding across GPUs [^5].

* **Advantage:** can reduce per-GPU VRAM pressure and use several memory bandwidths.
* **Limit:** requires frequent communication; NVLink/NVSwitch helps a lot; PCIe can become limiting.

### Pipeline Parallel: Model Split by Layer Blocks

**Pipeline parallelism** distributes groups of layers across GPUs. Activations pass from one card to the next.

vLLM recommends combining tensor and pipeline parallel when the model exceeds a single node, with `tensor_parallel_size` for GPUs per node and `pipeline_parallel_size` for node count [^6]. TensorRT-LLM lists this mode as a core strategy too [^5].

* **Advantage:** more tolerant of slow interconnects than pure TP in some cases.
* **Limit:** can create “bubbles” where some GPUs wait, especially with small batches.

---

## ⚖️ Choosing Among APU, Single GPU, PCIe Multi-GPU, and NVLink Server

| Need | Often rational architecture | Why |
| :--- | :--- | :--- |
| Quantized 70B LLM, low noise, large RAM | APU / unified memory | Simple, high capacity, no RAM→VRAM copy |
| Model fits in 48–96 GB VRAM | Single workstation GPU | Simple, fast, little synchronization |
| Several users / several models | Multi-GPU replication | Each GPU serves independent load |
| Service open around the clock to many users | L40S or H100 rack server, bought or rented | Designed to run day and night; details in [[02-materiel/gpu-rack-servers\|GPU rack servers]] |
| Model too large for one card, same node | Multi-GPU with TP/PP | Possible if the engine supports sharding |
| Very large models, low latency, production | NVLink/NVSwitch server | Inter-GPU fabric suited to frequent communication |

The classic trap is buying “2 × 48 GB” expecting a virtual 96 GB card. That only holds if the engine can shard the model and interconnect does not erase the gain.

The reasoning holds one level up. Two 96 GB RTX PRO 6000 cards cost nearly €39,000 incl. VAT, cards alone, at the prices noted above, and do not make a 192 GB card. For a model like Qwen4-35B-A3B, which fits entirely in Q4 in a single 48 GB card, the second card adds nothing to answer quality: it buys the number of people served at the same time, or room for a much bigger model, split across the two cards with the limits described here.

---

## 📋 Architect’s Takeaway

For sovereign on-premise deployment:

1. **Start from service needs, not GPU count.** A single user on a dense large model has different constraints than a multi-user server.
2. **Prefer single GPU when the model fits.** One RTX PRO 6000 Blackwell 96 GB can be simpler than a 2 × 48 GB station for a model that fits in 96 GB [^2].
3. **Use PCIe multi-GPU for throughput.** Several cards can serve multiple replicas or models with little inter-card communication.
4. **For a multi-user service, also compare renting.** At French hosts, the choice in Q4 2026 is between the L40S and the H100: the A100 is no longer in their public catalogue [^24]. Compute the cost with your volumes: [[04-blueprints/tco-comparison|💰 What it costs]].
5. **Reserve demanding tensor parallel for fast interconnect.** vLLM and TensorRT-LLM support TP, but docs stress network/interconnect to avoid communication dominating [^5][^6].
6. **Do not confuse workstation and datacenter.** NVLink/NVSwitch radically changes the profile but belongs mainly to compatible NVIDIA server platforms [^3].

---

## 🔭 Non-NVIDIA accelerators: status as of Q4 2026

Beyond NVIDIA, several vendors position alternatives for on-premise inference and training. Market status as of Q4 2026 remains that of a forming ecosystem — interesting to watch, not yet recommended for strict B2B deployments.

### Tenstorrent (Wormhole / Blackhole)

Tenstorrent (founded by Jim Keller) sells **Wormhole** accelerators (N150, N300) and, since 2026, the **Blackhole** generation (p100a cards at $999 and p150a/p150b at $1,399, in stock on the Tenstorrent store as of 2026-10-10)[^15]. The architecture is software-first, based on **RISC-V** cores with massive local SRAM and external **GDDR6**, and integrated **Ethernet** interconnection between chips [^9].

**Real limits in 2026:**

- **vLLM through a third-party plugin:** Tenstorrent has declared its `tenstorrent/vllm` fork obsolete; support goes through the `vllm-tt-plugin` plugin, installed alongside standard vLLM with the `ttnn` library from `tt-metal`. This plugin is maintained by Tenstorrent, not by the main vLLM team [^9] — see also the note in [[03-stack-logicielle/inference-engines-vllm-ollama|Inference Engines]].
- **Partial model compatibility:** the TT-Forge compiler does not yet support all operators in recent architectures — "90% model compatibility" is insufficient for B2B deployments that must guarantee every model's behavior.
- **Young software ecosystem:** no official HuggingFace, LangChain, or common monitoring tool support yet (Prometheus metrics, OpenTelemetry).

### Intel Crescent Island (announced, no availability date)

At Hot Chips (2026-08-24), Intel detailed **Crescent Island**, a 350 W air-cooled PCIe inference GPU with **160 GB of LPDDR5X** (up to 480 GB on partner cards), designed for tokens per watt and announced as compatible with vLLM and SGLang; bandwidth, price, and availability date are not published [^13]. It is the first "capacity-first" GPU to watch for large MoE models served at low throughput — nothing to buy in Q4 2026.

> [!note] Advice for 2026–2027
> Tenstorrent is **worth watching for 2026–2027**, especially if TT-Forge achieves standard vLLM compatibility and the software ecosystem matures. At this stage, **not recommended for an SMB without a dedicated AI DevOps team**: the hardware cost savings are real, but integration and maintenance overhead often erases the initial savings.

---

## 📚 Sources and References

[^1]: NVIDIA, *RTX 6000 Ada Generation Graphics Card* (48 GB GDDR6 ECC, PCIe Gen 4 x16, 300 W). <https://www.nvidia.com/en-us/products/workstations/rtx-6000/>
[^2]: NVIDIA, *RTX PRO 6000 Blackwell Workstation Edition*. <https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/>
[^3]: NVIDIA Technical Blog, *NVIDIA NVLink and NVIDIA NVSwitch Supercharge Large Language Model Inference*. <https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/>
[^4]: PCI-SIG, *PCI Express 5.0 FAQ* (32 GT/s per lane, double PCIe 4.0). <https://pcisig.com/faq?field_category_value%5B%5D=pci_express_5.0>
[^5]: NVIDIA TensorRT-LLM, *Parallelism in TensorRT LLM* (TP, PP, DP, EP, CP). <https://nvidia.github.io/TensorRT-LLM/features/parallel-strategy.html>
[^6]: vLLM, *Parallelism and Scaling*. <https://docs.vllm.ai/en/stable/serving/parallelism_scaling/>
[^9]: Tenstorrent, *vLLM TT Plugin* (README), accessed 2026-12-14. <https://github.com/tenstorrent/vllm-tt-plugin> · Tenstorrent, `tenstorrent/vllm` repository (deprecation notice at the top of the README), accessed 2026-12-14. <https://github.com/tenstorrent/vllm>
[^10]: Tom's Hardware, *Nvidia doubles RTX PRO 6000 Blackwell's MSRP to a staggering $16,000* (96 GB, pre-orders under $8,000 in 2025), August 2026. <https://www.tomshardware.com/pc-components/gpus/nvidia-doubles-rtx-pro-6000-blackwells-msrp-to-a-staggering-usd16-000-96gb-card-started-pre-orders-below-usd8-000-last-year>
[^11]: Tom's Hardware, *Nvidia's RTX 5090 vanishes from online retail in the US — third-party sellers now demand as much as $9,500* (MSRP $1,999), 14 September 2026. <https://www.tomshardware.com/pc-components/gpus/nvidias-rtx-5090-vanishes-from-online-retail-in-the-us-third-party-sellers-now-demand-as-much-as-usd9-500-for-nvidias-fastest-gpu> · TweakTown, *NVIDIA RTX 5090 returns to Newegg stock, but prices start at over 3x MSRP*, 15 November 2026. <https://www.tweaktown.com/news/114681/nvidia-rtx-5090-returns-to-newegg-stock-but-prices-start-at-over-3x-msrp/index.html> · NVIDIA, *GeForce RTX 5090* (32 GB GDDR7, 512-bit bus, 575 W). <https://www.nvidia.com/fr-fr/geforce/graphics-cards/50-series/rtx-5090/>
[^12]: NVIDIA Newsroom, *NVIDIA Announces Financial Results for Second Quarter Fiscal 2027*, 26 August 2026. <https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-second-quarter-fiscal-2027>
[^13]: ServeTheHome, *Intel Crescent Island 160GB to 480GB LPDDR5X AI GPU at Hot Chips 2026*, 24 August 2026. <https://www.servethehome.com/intel-crescent-island-160gb-to-480gb-lpddr5x-ai-gpu-at-hot-chips-2026/>
[^15]: Tenstorrent, *Blackhole* — product page, captured 2026-10-10. <https://tenstorrent.com/hardware/blackhole>
[^17]: vLLM Project, *Release v0.30.0*, 22 September 2026. <https://github.com/vllm-project/vllm/releases/tag/v0.30.0>
[^18]: NVIDIA, *RTX PRO 5000 Blackwell*, accessed 2026-12-07. <https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-5000/>
[^19]: NVIDIA, *RTX PRO 5500 Blackwell*, accessed 2026-12-07. <https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-5500/>
[^20]: AMD, *Radeon AI PRO R9700*, accessed 2026-12-07. <https://www.amd.com/en/products/graphics/workstations/radeon-ai-pro/ai-9000-series/amd-radeon-ai-pro-r9700.html>
[^21]: ServeTheHome, *Intel Announces Arc Pro B70 and B65*, March 2026; Intel's page refuses automated reading. <https://www.servethehome.com/intel-announces-arc-pro-b70-and-b65-video-cards-big-battlemage-brings-big-memory-for-ai-workstations/>
[^22]: LDLC, product pages (prices incl. VAT noted on 2026-12-07; 84 GB and 96 GB cards re-read on 2026-12-15, same prices, "en stock dans + de 15 jours"): ASRock Arc Pro B70 Creator <https://www.ldlc.com/fiche/PB00751010.html> · Gigabyte Radeon AI PRO R9700 AI TOP <https://www.ldlc.com/fiche/PB00711272.html> · MSI RTX 5090 Ventus 3X OC <https://www.ldlc.com/fiche/PB00661910.html> · PNY RTX PRO 5000 48 GB <https://www.ldlc.com/fiche/PB00734913.html> · PNY RTX PRO 5500 84 GB <https://www.ldlc.com/fiche/PB00754753.html> (OEM version: <https://www.ldlc.com/fiche/PB00754752.html>) · PNY RTX PRO 6000 OEM <https://www.ldlc.com/fiche/PB00715553.html>
[^23]: Ollama, *Hardware support*; vLLM, *GPU installation*; llama.cpp, *SYCL backend*, accessed 2026-12-07. <https://docs.ollama.com/gpu> · <https://docs.vllm.ai/en/latest/getting_started/installation/gpu/> · <https://github.com/ggml-org/llama.cpp/blob/master/docs/backend/SYCL.md>
[^24]: OVHcloud, *Cloud GPU*; Scaleway, *GPU Instances* (pricing); OUTSCALE, *VM Types*, catalogues accessed 2026-12-14. <https://www.ovhcloud.com/en/public-cloud/gpu/> · <https://www.scaleway.com/en/pricing/gpu/> · <https://docs.outscale.com/en/userguide/VM-Types.html>
[^25]: NVIDIA, *H200 GPU* (H200 NVL: "2- or 4-way NVIDIA NVLink bridge"), read on 2026-12-16. <https://www.nvidia.com/en-us/data-center/h200/>

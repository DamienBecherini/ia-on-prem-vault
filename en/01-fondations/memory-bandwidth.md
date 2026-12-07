---
title: 🏎️ Memory Bandwidth & The "Memory Wall"
description: Mathematical and hardware analysis of the real bottleneck in local LLM inference.
sidebar:
  order: 1
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

> [!tip] In brief
> The limit of local inference is not compute power — it's memory transfer speed. Adding TFLOPS does nothing if data cannot arrive fast enough — that's the "Memory Wall".

> [!info] Recommended prerequisite
> This chapter assumes you know how a token is generated. If not, start with [[01-fondations/journey-of-a-prompt|🧠 The Journey of a Prompt]].

You may have heard: *"To run an LLM, you need a powerful GPU."* That's true, but incomplete. In practice, **the fastest card on the market can saturate and become as slow as an entry-level card** — if memory cannot keep up.

That's the paradox this chapter explains. Understanding memory bandwidth means understanding why your setup generates 4 tokens/s instead of 40 — and how to fix it.

In system architecture applied to AI, one reality keeps coming back: for [[00-lexique/inference|LLM inference]], the limit is often **memory** before raw compute[^1].

This phenomenon is classically called the **"Memory Wall"**. During autoregressive generation, the GPU/CPU alternates very fast compute phases and phases waiting for data from memory. Final throughput is therefore strongly correlated with **memory bandwidth** (GB/s), not just TFLOPS[^1].

---

## 🧠 Inference physics: Prefill vs Decoding

To understand the bottleneck, separate two phases:

```mermaid
graph TD
    A[Prompt input] --> B(Phase 1: Prefill)
    B -->|Heavy parallel compute| C[Limited by TFLOPS]
    C --> D(Phase 2: Decoding / Generation)
    D -->|Sequential memory reads| E[Limited by bandwidth]
```


### 1. The "Prefill" phase (Context ingestion)
The model processes the input prompt in parallel (large matrices).
*   **Hardware behavior:** better use of compute units.
*   **Dominant factor:** compute + memory mix, often more favorable to compute than [[00-lexique/decoding|decoding]].

### 2. The "Decoding" phase (Word-by-word generation)
The model generates one token, then repeats for the next. This process is sequential.
*   **Hardware behavior:** repeated reads of weights + [[00-lexique/kv-cache|KV Cache]] management; arithmetic intensity is lower than in [[00-lexique/prefill|prefill]].
*   **Dominant factor:** **memory bandwidth**, especially at low batch size[^1].

---

## 📐 The throughput equation

For quick sizing, use an upper bound:

$$\text{Max speed (tokens/s)} = \frac{\text{Memory bandwidth (GB/s)}}{\text{Model size in memory (GB)}}$$

> [!note] Approximation
> This formula is a **first-order approximation**: it does not include all runtime effects (kernels, KV cache, scheduler, batch, fragmentation, etc.).

### Practical case: Dense 70B model in [[00-lexique/quantification-q4|4-bit quantization (Q4)]]
A dense 70B model quantized to 4-bit uses about **40 GB** of weight memory (order of magnitude).

> [!note] Important note
> There is no official "Llama 4 70B". Llama 4 is published as MoE variants (Scout/Maverick). For a dense 70B example, the Llama 3.x family is more appropriate[^2].

1.  **On a classic PC (DDR5 dual channel):**
    *   Real bandwidth: $\sim 100 \text{ GB/s}$
    *   Calculation: $\frac{100 \text{ GB/s}}{40 \text{ GB}} = \mathbf{2.5 \text{ tokens/s}}$ (theoretical bound).
2.  **On AMD Ryzen AI Max+ PRO 495 (Gorgon Halo, e.g. Framework Desktop 192 GB)[^3][^11]:**
    *   Real bandwidth: $\sim 273 \text{ GB/s}$
    *   Calculation: $\frac{273 \text{ GB/s}}{40 \text{ GB}} = \mathbf{6.8 \text{ tokens/s}}$ (theoretical bound).
3.  **On Mac Studio M5 Max (high-end unified memory):**
    *   Bandwidth: $614 \text{ GB/s}$ (announced by Apple in August 2026)[^4]
    *   Calculation: $\frac{614 \text{ GB/s}}{40 \text{ GB}} = \mathbf{15.4 \text{ tokens/s}}$ (theoretical bound); an M5 Ultra ($1{,}200 \text{ GB/s}$) doubles this bound to $\mathbf{30 \text{ tokens/s}}$[^4].
4.  **On Nvidia RTX 5090 (dedicated GDDR7 VRAM — Blackwell):**
    *   Real bandwidth: $1{,}792 \text{ GB/s}$
    *   Calculation: $\frac{1792 \text{ GB/s}}{40 \text{ GB}} = \mathbf{44.8 \text{ tokens/s}}$ (theoretical bound).
    *   *Bandwidth example only: in Q3 2026 the RTX 5090 sells for ≥ $5,000 (see [[02-materiel/stations-multi-gpu|Stations Multi-GPU]]) — the RTX PRO 6000 Blackwell offers the same bandwidth (1,792 GB/s) with 96 GB [^12].*

---

## 🚀 Going beyond the bound: speculative decoding

A small model (or prediction heads built into the model, called MTP) proposes several tokens ahead; the large model verifies them all in a single read of its weights. When the proposals are right, you get several tokens for the price of one read: it is the only common way to exceed the "bandwidth ÷ model size" bound. The result does not change: the method produces the same distribution as the large model alone ("without changing the distribution")[^14]; vLLM calls it "theoretically lossless up to the precision limits of hardware numerics"[^15].

- **The gain depends on the share of accepted proposals.** Example published in llama.cpp, on a DGX Spark with a Qwen3.6 model in Q8 and its MTP heads: from 7.0 to 21.6 tokens/s on code (91% accepted), from 7.3 to 16.3 on an explanation (66%); prompt processing, for its part, slows down[^16].
- **Mostly useful at low load**: vLLM recommends it "under medium-to-low QPS (queries per second), memory-bound workloads"[^15]. With many simultaneous users, the GPU is already busy and the gain melts away.
- **Where to find it**: vLLM (EAGLE, MTP, draft model, n-gram)[^15]; llama.cpp (`--spec-type draft-mtp`, `draft-eagle3`, or a draft model with `-md`)[^17]; Ollama documents a `draft_num_predict` parameter (not tested by the guide)[^18]. Some models ship their MTP heads: Qwen3.8-27B has a `27b-mtp` version on Ollama, Qwen4-35B-A3B includes an MTP module (see [[03-stack-logicielle/choose-your-model|Choosing your model]]).

## 📊 Storage technology comparison

Values below are order-of-magnitude guides for architecture (real performance varies by software stack and workload).

| Technology | Bandwidth (order of magnitude) | Source | Impact on inference |
| :-- | :-- | :-- | :-- |
| **10 GbE Ethernet** | $\sim 1.25 \text{ GB/s}$ | 10 Gbit/s conversion | too low to "extend" a model online without heavy penalty |
| **PCIe 5.0 NVMe SSD** | $\sim 9.7 \text{ GB/s}$ on the SSD-LLaMA test bench (9 GiB/s sequential read), up to $\sim 14.8 \text{ GB/s}$ for the fastest drives | [^13] | useful only for reading MoE experts missing from the VRAM/RAM cache: generation at a few tokens/s, see [[00-lexique/offloading\|Offloading]] |
| **PCIe 5.0 x16** | $\sim 64 \text{ GB/s}$ (per direction) | bus spec | becomes a bottleneck for frequent CPU↔GPU transfers |
| **DDR5 desktop RAM** | $\sim 80$ to $100 \text{ GB/s}$ | typical dual-channel platforms | high capacity, limited throughput for large LLMs |
| **AMD Ryzen AI Max PRO 400 unified memory** | up to $\sim 273 \text{ GB/s}$ | [^3] | interesting capacity/bandwidth trade-off on x86 |
| **NVIDIA DGX Spark unified memory (LPDDR5x)** | $\sim 273 \text{ GB/s}$ | [^7] | same class as the AMD APU; native CUDA and FP4 |
| **Apple M5 Max / M5 Ultra unified memory** | $614$ to $1{,}200 \text{ GB/s}$ | [^4] | excellent local throughput without PCIe offload |
| **RTX 5090 VRAM (GDDR7)** | $\sim 1.79 \text{ TB/s}$ | [^5][^6] | very high throughput for fast decoding |

Two dated remarks (Q4 2026). Intel is preparing a "capacity-first" inference GPU (Crescent Island, see [[02-materiel/stations-multi-gpu|🧩 Stations Multi-GPU]]) whose bandwidth is not published: the formula above already says it will be limited in single-request decode and relevant in batch. And RAM is no longer the cheap option in the table: DRAM is still rising every quarter (see [[04-blueprints/tco-comparison|💰 Comparaison TCO]]), so the "capacity vs bandwidth" trade-off is now also made in euros per GB.

---

## Network clustering limits

> [!warning] Breaking point
> As soon as you aggregate memory across machines, the interconnect becomes the breaking point:
>
> 1.  **The cable can dominate the chain:** a 10 GbE link caps around 1.25 GB/s, far below hundreds of GB/s of local memory.
> 2.  **[[00-lexique/rdma|RDMA]] is key in pro environments:** RoCE/InfiniBand reduces CPU cost of transfers and improves inter-node latency. Between Macs, RDMA is also available over Thunderbolt 5 since macOS 26.2 (MLX's JACCL backend)[^10].

> [!tip] Architect's advice
> In any on-premise deployment, [[03-stack-logicielle/rag-and-agents|RAG]] is a key ally for bandwidth. By injecting only relevant passages (rather than whole documents), you avoid saturating memory with useless data and keep [[00-lexique/ttft|TTFT]] under control.

---

## 📚 Sources and references

[^1]: Amir Gholami et al., *AI and Memory Wall* (arXiv:2403.14123), 2024. <https://arxiv.org/abs/2403.14123>
[^2]: Meta, *Llama 4 Model Card* (Scout/Maverick, MoE, no dense "70B" variant), 2025. <https://raw.githubusercontent.com/meta-llama/llama-models/main/models/llama4/MODEL_CARD.md>
[^3]: ServeTheHome, *AMD Ups Ante With 192GB Ryzen AI Max PRO 400 Chips for AI Systems*, 2026. <https://www.servethehome.com/amd-reveals-ryzen-ai-max-pro-400-series-192gb-ram-for-ai-systems/>
[^4]: Apple, *Mac Studio — Technical Specifications* (M5 Max 614 GB/s, M5 Ultra 1.2 TB/s; the page has described the M5 generation since 2026-08-25, the M4 Max 546 GB/s / M3 Ultra 819 GB/s values remain on the "Mac Studio (2025)" sheet), re-read on 2026-10-09. <https://www.apple.com/mac-studio/specs/> · Apple Support, *Mac Studio (2025) — Tech Specs*. <https://support.apple.com/en-us/122211>
[^5]: NVIDIA, *GeForce RTX 5090 product page* (32 GB GDDR7, 512-bit bus, TGP 575 W). <https://www.nvidia.com/fr-fr/geforce/graphics-cards/50-series/rtx-5090/>
[^6]: TechPowerUp, *NVIDIA GeForce RTX 5090 Specs* (memory bandwidth 1.79 TB/s), 2026. <https://www.techpowerup.com/gpu-specs/geforce-rtx-5090.c4216>
[^7]: NVIDIA, *DGX Spark* — product page (Grace Blackwell GB10, 128 GB LPDDR5x, ~273 GB/s, native FP4), re-read on 2026-10-09. <https://www.nvidia.com/en-us/products/workstations/dgx-spark/>
[^10]: Apple MLX, *Distributed Communication* ("Starting from macOS 26.2, RDMA over thunderbolt is available"; JACCL backend), consulted 2026-10-10. <https://ml-explore.github.io/mlx/build/html/usage/distributed.html>
[^11]: AMD, *AMD Ryzen AI Max+ PRO 495* — product page (192 GB LPDDR5X-8533, 256-bit bus), consulted 2026-10-09. <https://www.amd.com/en/products/processors/laptop/ryzen-pro/ai-max-pro-400-series/amd-ryzen-ai-max-plus-pro-495.html> · Framework, *The 192GB Framework Desktop is open for pre-order* (pre-orders from 2026-09-30, shipping November 2026), 30 September 2026. <https://frame.work/blog/192gb-framework-desktop-open-for-pre-order>
[^12]: Tom's Hardware, *Nvidia's RTX 5090 vanishes from online retail in the US — third-party sellers now demand as much as $9,500* (MSRP $1,999), 14 September 2026. <https://www.tomshardware.com/pc-components/gpus/nvidias-rtx-5090-vanishes-from-online-retail-in-the-us-third-party-sellers-now-demand-as-much-as-usd9-500-for-nvidias-fastest-gpu> · NVIDIA, *RTX PRO 6000 Blackwell Workstation Edition* (96 GB GDDR7 ECC, 1,792 GB/s). <https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/>
[^13]: F. Liang et al., *SSD-LLaMA: SSD-Native Inference for Trillion-Parameter MoE at 1+ Token/s on a Consumer PC* (test bench: RTX 5090, 16–32 GB of RAM, 4 TB NVMe up to 9 GiB/s sequential read; up to 14.8 GB/s for the fastest PCIe 5.0 SSDs; Kimi-K2.7-Code, 543.6 GiB, at 1.03 tokens/s in generation with 32 GB of RAM), arXiv:2609.18110, 16 September 2026. <https://arxiv.org/abs/2609.18110>
[^14]: Leviathan, Kalman, Matias (Google), *Fast Inference from Transformers via Speculative Decoding* ("without changing the distribution"; "2X-3X acceleration" on T5-XXL), 2022. <https://arxiv.org/abs/2211.17192>
[^15]: vLLM Docs, *Speculative Decoding* (EAGLE, MTP, draft model, n-gram; "to reduce inter-token latency under medium-to-low QPS (queries per second), memory-bound workloads"; "theoretically lossless up to the precision limits of hardware numerics"), accessed 2026-12-07. <https://docs.vllm.ai/en/latest/features/speculative_decoding/>
[^16]: llama.cpp, PR #22673 *llama + spec: MTP Support* (merged 2026-05-16; measurements on DGX Spark; "Prompt processing (PP) speed typically takes a negative hit when MTP is enabled"). <https://github.com/ggml-org/llama.cpp/pull/22673>
[^17]: llama.cpp, *Speculative decoding* (`--spec-type`: `draft-mtp`, `draft-eagle3`…; draft model `-md`), accessed 2026-12-07. <https://github.com/ggml-org/llama.cpp/blob/master/docs/speculative.md>
[^18]: Ollama, *Modelfile* ("draft_num_predict | Maximum number of speculative draft tokens to predict per step when a draft model is available"), accessed 2026-12-07. <https://github.com/ollama/ollama/blob/main/docs/modelfile.mdx>

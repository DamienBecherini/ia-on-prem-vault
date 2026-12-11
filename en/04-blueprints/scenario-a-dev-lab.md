---
title: "🛠️ Scenario A: Dev Lab (GPU PC or unified memory)"
description: Blueprint to get started with local AI at low cost. RTX PC with CPU offloading, or laptop/station with unified memory for better solo comfort.
sidebar:
  order: 1
last_modified: "2026-12-11"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

You are a solo developer, a hobbyist (*homelab*), or a very small business that wants to test autonomous agents without immediately investing €5,000 to €10,000 in a dedicated AI machine.

This first blueprint covers two solo AI lab realities:

1. **Option A1 — Standard PC with 24 GB GPU:** excellent for 8B–14B models, but penalized by **[[00-lexique/offloading|CPU Offloading]]** as soon as a model exceeds VRAM.
2. **Option A2 — Laptop or station with 64–128 GB unified memory:** often the best comfort for a solo AI developer in 2026, because large quantized models can fit in a single memory pool without constant PCIe round-trips.

---

## 🏗️ Hardware architecture

### Option A1 — Standard PC with 24 GB GPU

*   **Machine:** A standard tower PC.
*   **Processor (CPU):** A modern processor (AMD Ryzen 9 or Intel Core i9).
*   **System memory ([[00-lexique/ram|RAM]]):** 64 GB DDR5 RAM (essential for offloading — DDR4 would completely throttle performance; buy early: DRAM prices have risen every quarter since early 2026 and a shortage is expected for 2027)[^4].
*   **Graphics card (GPU):** A single consumer NVIDIA card with 24 GB [[00-lexique/vram|VRAM]] or more (e.g. a used RTX 3090 or 4090; the 32 GB RTX 5090, selling for $5,000 and up since September 2026 and listed at €9,300 incl. VAT in France in December (see [[02-materiel/stations-multi-gpu|🧩 Stations Multi-GPU]]), falls outside a lab's budget — new 24 GB+ GeForce supply is scarce in Q4 2026).

**Estimated budget (Q4 2026):** between €1,500 and €2,500 with a used RTX 3090/4090; over €10,000 with a new RTX 5090 at the price observed in France in December 2026. The 64 GB of DDR5 and the used 24 GB GPU are the two moving line items: buy them early (dated prices, see [[04-blueprints/tco-comparison|💰 What it costs]]).

### Option A2 — Laptop / station with 64–128 GB unified memory

*   **Machine:** MacBook Pro Max, entry-level Mac Studio, or mini-station APU with large unified memory. Named options in Q4 2026: Mac mini M5 Pro 64 GB (307 GB/s, Thunderbolt 5) at the entry level, Mac Studio M5 Max 64 GB (460 to 614 GB/s depending on GPU, €4,099 incl. VAT with the 40-core GPU), Framework Desktop 64 GB (€2,209 incl. VAT, out of stock), or DGX Spark 64 GB ($4,999 from OEMs, native CUDA; see [[02-materiel/apu-and-unified-memory|APU & Mémoire Unifiée]])[^8][^9].
*   **Memory:** 64 to 128 GB [[00-lexique/unified-memory|unified memory]].
*   **Engine:** MLX (Ollama ≥ 0.40's default engine on Apple Silicon; experimental Splash alternative for Qwen3.8) / llama.cpp (default port 9931 since October 2026) / Ollama depending on platform[^11].
*   **Ideal case:** solo developer who wants to test 30B–70B quantized models with better interactive comfort than DDR5 CPU offloading.

**Estimated budget (Q4 2026):** between €2,200 (Framework Desktop 64 GB, out of stock) and €4,100 (Mac Studio M5 Max 64 GB, €4,099 incl. VAT) for 64 GB; from €3,900 to €7,000 for 128 GB (Framework 128 GB at €3,889, Mac Studio M5 Max 128 GB at €5,859, DGX Spark 128 GB)[^8][^9]. More expensive than a used gaming PC, but much more coherent if your goal is to regularly work with large local models. Soldered memory follows the DRAM increase: prices captured on 11 December 2026, to be re-checked at purchase time (see [[04-blueprints/tco-comparison|💰 What it costs]]).

---

## ⚙️ Software stack

*   **Inference engine:** **Ollama** or **llama.cpp** compiled with CUDA support.
*   **Model format:** [[00-lexique/gguf|GGUF]] in [[00-lexique/quantification-q4|Q4_K_M quantization]].

On this machine, an **8B to 30B** class model (e.g. *Qwen3.8-27B* ≈ 18 GB in Q4, *Granite 4.2 8B*, or a light MoE such as *Nemotron 3.5 Lightning 30B-A3B* ≈ 19 GB in the official Q4_0 GGUF; its NVFP4 checkpoint (≈ 22 GB) only benefits from native FP4 on certain Blackwell GPUs) will fit entirely in the graphics card's 24 GB VRAM[^5][^6]. Do not rely on the name of *Nemotron 3.5 Bolt 74B-A9B 24GB* (October 2026): despite its 2-bit experts, NVIDIA only publishes a recipe starting from a 32 GB GPU or a 64 GB RTX/DGX Spark (28 GB recipe, 64K context). Neither Ollama nor the NVIDIA model card (Windows and Linux) supports Apple Silicon, which rules out option A2 on Mac[^14]. Qwen3.8-27B (Apache 2.0, 262k context, vision and tools) has been the reference 24 GB model since August 2026; Meta publishes *Muse Glimmer 30B* (Apache 2.0) with explicit VRAM tiers — 64 GB at full precision, 32 GB and 24 GB in K-Quant[^7]. You will get high performance — typically **50 to 100 [[00-lexique/tokens-per-second|tokens/s]]** for an 8B–14B, 30 to 60 t/s for a 27B Q4 — more with speculative decoding (Meta announces ≈ 230 t/s on RTX 5090 for Muse Glimmer 30B with DFlash, vendor figure)[^7].

But what happens if you want to test a heavy 70B dense model (**Llama 3.3 70B**, still very widespread) or a 120B MoE such as **gpt-oss-120b**[^12]?

---

## 🧠 The mechanism: CPU Offloading

A 70B model quantized in Q4 weighs about **40 GB**. It is physically impossible to fit it into a 24 GB card. This is where **CPU Offloading** comes in.

Rather than giving up with an *Out Of Memory (OOM)* error, the `llama.cpp` engine splits the model:
1.  It loads as many neural network layers as possible into the GPU's ultra-fast **VRAM** (about 20 to 22 GB to leave headroom for context).
2.  It places the remaining layers (about 18 to 20 GB) in the motherboard's **system RAM**.

### ⚠️ The performance wall
During response generation ([[00-lexique/decoding|Decoding]]), the layers left in RAM are computed by the processor, at the speed of DDR5 RAM; only the activations travel over the PCIe bus.

As explained in the chapter on [[01-fondations/unified-memory-vs-ram-vs-vram|VRAM vs RAM]], classic RAM is physically capped at about 80–100 GB/s. The result is immediate: generation speed collapses.
On an RTX 4090 paired with 64 GB DDR5, a 70B Q4 model in CPU Offloading will generate **at most 4 to 5 tokens per second** depending on the share of offloaded layers and the RAM: theoretical bound of ~4–5 t/s if half the weights travel through DDR5 (~100 GB/s, see [[01-fondations/memory-bandwidth|memory bandwidth]] — the ~2.5 t/s bound assumes the whole model goes through RAM), the measured throughput remaining lower; the mechanism (`-ngl` option, GPU vs CPU layers) is documented by llama.cpp and Ollama[^1][^2]. It is readable (slightly below human reading speed), but unsuitable for serving a reactive application or several concurrent users.

### Why unified memory changes the experience

On a [[00-lexique/unified-memory|unified memory]] machine, model weights are not split between fast VRAM and slow RAM connected by PCIe. CPU, GPU, and accelerators share the same memory pool. Bandwidth remains lower than a high-end NVIDIA card (RTX 5090: 1.8 TB/s; Mac Studio M5 Max: 614 GB/s, M5 Ultra: 1.2 TB/s)[^13], but it avoids the worst trap of the standard PC: computing part of the model at the slow speed of DDR5 RAM.

For a solo developer, this often makes the difference between *"I can test a quantized 70B and reason comfortably"* and *"I watch tokens arrive one by one"*.

### What about a MoE that exceeds VRAM but fits in RAM?

This is the most favorable case of offloading. A [[00-lexique/moe|MoE]] with a small active size, such as Qwen3.6-35B-A3B (16.5 GiB in IQ4_XS), uses only a few experts per token: llama.cpp can keep its experts in RAM (`--n-cpu-moe`) and the rest on the card. In a test published by XDA in October 2026, this model generates about 33 tokens/s on a laptop with an 8 GB RTX 3070, versus 4 without this setting and 0.75 for the dense Qwen3.6-27B model on the same machine (a single machine, 512-token prompt)[^16]. This is far from the 4 to 5 tokens/s of a dense 70B. An 8 to 16 GB card is therefore enough for a MoE of this class, provided you first reserve room for the context: the rule is in [[00-lexique/offloading|Offloading]], and the cache calculation in [[01-fondations/kv-cache-and-context|💾 KV Cache & context]].

### What about a MoE larger than RAM + VRAM?

Since October 2026, a machine of this class can also load a giant MoE by reading its experts from the NVMe SSD. InferSSD (Apache-2.0; Windows and Linux on CUDA, macOS on Metal) keeps an expert cache in VRAM and RAM and reads the others from disk. Its repository reports DeepSeek-V4.1-Flash in Q8_0 at 7.3 tokens/s in generation on an RTX 5090 + 32 GB of RAM, and 2.6 on an RTX 5060 Ti 16 GB + 8 GB of RAM. On a MacBook Pro M5 Max 48 GB, it reports 2.9 tokens/s: under Metal, without a VRAM cache, the routed experts are computed by the CPU during generation. These are the publisher's measurements[^15]. It is a way to evaluate a model from scenarios C or D before buying, not to serve a team: generation stays in single digits, context is limited by the fast memory, and you need a fast NVMe SSD with room for the model (~508 GB for this Q8_0; publisher benchmarks on 2 TB SSDs). Its API has no authentication: never launch it with `--host 0.0.0.0` outside an isolated network (see [[06-mise-en-oeuvre/local-inference-security|Sécurité]]). If the model fits in RAM, stay on llama.cpp or Ollama.

---

## 📋 The architect's verdict

### ✅ When to use this blueprint?
*   To **learn** and prototype applications (RAG, agents) on small models (8B/14B) that fit 100% in VRAM.
*   To run **background tasks** (batch processing, overnight summarization of long documents) with a 70B model, where the user is not waiting for the response live on screen.
*   For a solo developer with a 64–128 GB unified memory machine who wants to test larger models without building a server appliance.

### ❌ When to avoid this blueprint?
*   If you need to deploy an internal API for **more than 2 concurrent collaborators**. CPU Offloading handles concurrency very poorly: beyond one request at a time, response time collapses.
*   If employee usability comfort is an absolute priority.

For daily SME use with 70B models without suffering this heavy transfer penalty, you need to change the hardware paradigm and move from a solo workstation to a service machine. That is the subject of the next blueprint: **The Unified Appliance** (APU/Mac Unified Memory).

---

## 📚 Sources and references

[^1]: ggml-org, *llama.cpp — llama-server README* (`-ngl` / `--n-gpu-layers` option: number of layers placed in VRAM, the rest computed on CPU), re-read on 2026-10-10. <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md>
[^2]: Ollama Documentation, *FAQ — GPU layer offloading and partial CPU inference* (Performance penalty during RAM offloading), 2026. <https://docs.ollama.com/faq>
[^4]: TrendForce, press release of 30 September 2026 (contract DRAM prices up 10–15% in Q4 2026). <https://www.trendforce.com/presscenter/news/20260930-13258.html>
[^5]: Qwen, *Qwen3.8-27B* (dense, Apache 2.0, 262k context, vision and tools; BF16 ≈ 56 GB, Q4 via Ollama ≈ 18 GB), August 2026. <https://huggingface.co/Qwen/Qwen3.8-27B> · Ollama, *qwen3.8*. <https://ollama.com/library/qwen3.8>
[^6]: NVIDIA, *Nemotron-3.5-Lightning-30B-A3B* (BF16 / NVFP4 ≈ 22 GB / GGUF, OpenMDW 1.1 license), August 2026. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16> · NVIDIA, *NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4* (native FP4 path on Blackwell GB200; W4A16 on DGX Spark, Hopper and Ampere), accessed 2026-12-05. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4> · ggml-org, *NVIDIA-Nemotron-3.5-Lightning-30B-A3B-GGUF* (official GGUF: Q4_0 18.9 GB, NVFP4 19.8 GB, Q8_0 33.6 GB), accessed 2026-12-05. <https://huggingface.co/ggml-org/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-GGUF>
[^7]: Meta, *Muse Glimmer 30B* (Apache 2.0, 29.6B including vision encoder; tiers 64 GB full precision, 32 GB K-Quant-Dynamic, 24 GB K-Quant-17GB; 74.9 tok/s without speculation and 233.4 tok/s with DFlash on RTX 5090, vendor figures), August 2026, re-read on 2026-10-10. <https://huggingface.co/meta-models/Muse-Glimmer-30B>
[^8]: Apple, *Mac Studio* — Apple Store France, Mac Studio configurator (M5 Max 18-core CPU, 40-core GPU, 512 GB SSD: 48 GB €3,659, 64 GB €4,099, 128 GB €5,859 incl. VAT), captured 2026-12-11. <https://www.apple.com/fr/shop/buy-mac/mac-studio> · Apple Newsroom, *Apple unveils a more powerful Mac mini featuring the all-new M6 and M5 Pro* (Mac mini M5 Pro: up to 64 GB, 307 GB/s, Thunderbolt 5), August 2026. <https://www.apple.com/newsroom/2026/08/apple-unveils-a-more-powerful-mac-mini-featuring-the-all-new-m6-and-m5-pro/>
[^9]: Framework, *Framework Desktop — AMD Ryzen AI Max+ 395* (64 GB €2,209 incl. VAT, 128 GB €3,889 incl. VAT, without SSD, "Out of stock"), captured 2026-12-11. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax300>
[^11]: Ollama, *Release v0.40.0* (MLX used by default on Apple Silicon), October 2026. <https://github.com/ollama/ollama/releases/tag/v0.40.0> · ggml-org, *llama.cpp — Release b11521* (`llama-server` default port changed from 8080 to 9931), 9 October 2026. <https://github.com/ggml-org/llama.cpp/releases/tag/b11521> · incoai, *Splash* (experimental Metal engine, M3+ and ≥ 36 GB, Qwen3.8; throughput announced by the publisher, not independently verified), 18 September 2026. <https://github.com/incoai/splash>
[^12]: OpenAI, *gpt-oss-120b* (117B MoE, 5.1B active, MXFP4, Apache 2.0; ≈ 60–70 GB), August 2025, re-read on 2026-10-09. <https://huggingface.co/openai/gpt-oss-120b>
[^13]: Apple Newsroom, *Apple introduces new Mac Studio with M5 Max and M5 Ultra* (M5 Max 614 GB/s, M5 Ultra 1.2 TB/s), 25 August 2026. <https://www.apple.com/newsroom/2026/08/apple-introduces-new-mac-studio-with-m5-max-and-m5-ultra/> · NVIDIA, *GeForce RTX 5090* (32 GB GDDR7, 512-bit bus). <https://www.nvidia.com/fr-fr/geforce/graphics-cards/50-series/rtx-5090/>
[^14]: NVIDIA, *NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF* (GGUF 22 GB + mmproj 1.73 GB; llama.cpp "28GB" recipe for a 64 GB RTX/DGX Spark or 32 GB+ GPU, context 65,536 tokens, q8_0 KV cache; "32GB" recipe for a 128 GB Spark or 48 GB+ GPU; supported systems: Windows, Linux), published 2026-10-15, accessed 2026-11-20; Ollama, *nemotron-3.5-bolt* ("Apple Silicon / Metal is not currently supported" for 74B-A9B), accessed 2026-11-20. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF> · <https://ollama.com/library/nemotron-3.5-bolt>
[^15]: WiCi, *InferSSD* (Apache-2.0; DeepSeek-V4.1-Flash-1017 Q8_0, file ≈ 508 GB, generation: 7.27 tokens/s on RTX 5090 + 32 GB RAM, 2.55 on RTX 5060 Ti 16 GB + 8 GB RAM, 2.87 on MacBook Pro M5 Max 48 GB, versus 0.87 / 0.24 / 0.87 for llama.cpp; test machines with 2 TB SSDs; publisher measurements; "the API has no authentication"; under Metal, routed experts computed on CPU during generation; first release v0.1.0 of 2026-10-30), accessed 2026-11-22. <https://github.com/wici-ai/inferssd> · <https://github.com/wici-ai/inferssd/blob/main/docs/architecture.md>
[^16]: A. Raj, *I changed one llama.cpp flag, and my 8GB laptop GPU now runs a 35B model faster than I can read*, XDA, 2026-10-22 (Lenovo Legion 5, RTX 3070 Mobile 8 GB, RAM not stated; Qwen3.6-35B-A3B UD-IQ4_XS, 16.50 GiB; `llama-bench -ngl 99 -ncmoe 0,28 -p 512 -n 128 -r 3`, KV cache in q8_0; with `-ncmoe 28`: 341.4 tokens/s in prompt reading and 32.8 in generation; without: 109.7 and 4.0; Qwen3.6-27B dense IQ4_XS: 38.8 and 0.75). <https://www.xda-developers.com/i-stopped-thinking-my-8gb-gpu-was-too-small-after-learning-to-offload-moe-llm-layers-to-ram/>

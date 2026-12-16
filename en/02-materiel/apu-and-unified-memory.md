---
title: 🧠 APU & Unified Memory
description: "Comparison of Apple Silicon M5 Max / M5 Ultra chips, AMD Ryzen AI Max PRO 400 APUs and NVIDIA Grace Blackwell (DGX Spark) for large LLM inference."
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

> [!tip] In brief
> A conventional computer has two separate memories: the processor's and the graphics card's, which runs the AI and whose size limits the models you can use. Some recent machines (Apple's Mac Studio, PCs with an AMD chip, NVIDIA DGX Spark) have a single large shared memory, often 128 GB or more, four times that of the most powerful consumer graphics card. A quiet desktop machine can therefore run AI models that used to require a server. The right choice depends mostly on the software your team already uses, more than on the amount of memory.

For sovereign enterprise AI deployment, **[[00-lexique/unified-memory|unified memory]]** (a single memory shared by every component of the chip) is one of the most important hardware shifts of the decade.

On a conventional PC, the model is first loaded into [[00-lexique/ram|RAM]] (the processor's memory), then copied into [[00-lexique/vram|VRAM]] (the graphics card's memory) over the [[00-lexique/pcie|PCIe]] bus, the "pipe" that connects the two. Unified-memory machines eliminate this copy. Their chip is a [[00-lexique/soc|SoC]] (*system on a chip*: nearly a whole computer on a single chip), which AMD calls an [[00-lexique/apu|APU]]. The central processor (CPU), the graphics processor (GPU) that computes the AI and an AI accelerator ([[00-lexique/npu|NPU]]) share the same memory, of the **[[00-lexique/lpddr5x|LPDDR5X]]** type (low-power memory soldered next to the chip).

This memory goes up to **192 GB** on AMD Ryzen AI Max PRO 400 platforms, and up to **512 GB** on the Mac Studio M5 Ultra [^1][^2][^4][^17]. The latter reaches 1.2 TB/s of [[00-lexique/memory-bandwidth|memory bandwidth]], the data rate between the memory and the chip [^4][^17]. This is a simple way to run a model with 70 billion parameters ("70B") or more on a quiet desktop machine, without a datacenter GPU server. This requires [[00-lexique/quantification|quantizing]] it, that is, compressing it by reducing the precision of its numbers: Llama 3.1 70B in [[00-lexique/quantification-q4|Q4_K_M]] thus weighs ~40 GB of weights [^3].

> [!note] Related link
> For memory sizing (weights + KV cache), see [[01-fondations/quantization-4bit-8bit|Quantization]] and [[01-fondations/kv-cache-and-context|KV Cache]].

---

## ⚔️ The Hardware Landscape: Apple Silicon, AMD Gorgon Halo, and NVIDIA DGX Spark

Three ecosystems share the high-performance unified memory market as of Q4 2026:

### 1. Apple Silicon (Mac Studio M5, August 2026)
Apple integrates CPU, GPU, and NPU on a single package and houses the unified memory inside the chip's package, a design introduced with the M1 chip [^29]. The Mac Studio M5 was announced on 2026-08-25 [^17].

*   **Two chips:** M5 Max (up to **128 GB**, **614 GB/s**) and M5 Ultra (**96, 256, or 512 GB**, **1.2 TB/s**); the 512 GB option, orderable since 28 October 2026, costs from €25,079 incl. VAT in France [^4][^17][^33]. Details and prices: trade-off table below.
*   **Strengths:** very high bandwidth, mature **MLX** (Apple's AI framework for its chips) and **Metal** (its GPU compute interface) ecosystems, silence and low power draw [^17].
*   **Limits:** macOS (operating system imposed), non-upgradable soldered memory, high price at 128 GB+ configurations [^4].

### 2. AMD Ryzen AI Max PRO 400 (“Gorgon Halo”)
Professional refresh of the **Strix Halo** platform (Zen 5 + RDNA 3.5); as of Q4 2026 the flagship Max+ PRO 495 is listed by AMD and offered in the 192 GB Framework Desktop, on pre-order: as of 2026-12-14, Framework's French store lists batch 3 from €7,659 incl. VAT, shipping in December [^1][^2][^18][^36].

*   **Architecture:** up to **16 Zen 5 cores** and **Radeon 8065S** integrated GPU (iGPU) with 40 compute units (CUs) on the flagship model **Max+ PRO 495**, LPDDR5X-8533 memory on a **256-bit** bus: up to **192 GB** unified (128 GB on the 300 series), of which **160 GB** reservable as VRAM, at **~273 GB/s** (~256 GB/s theoretical on Strix Halo 128 GB) [^1][^2].
*   **Strengths:** open x86 PC architecture (native Linux / Windows / Docker), capacity/price ratio still attractive but deteriorating fast: the 128 GB **Ryzen AI Halo** development platform sold for US$3,999 (July 2026) and the 128 GB Framework Desktop is listed at €3,889 incl. VAT and out of stock as of 2026-12-11 — the LPDDR5X price surge is hitting every capacity tier [^18][^20][^25].
*   **Limits:** bandwidth roughly **2.2× lower** than the M5 Max (614 GB/s) and ~4.4× lower than the M5 Ultra (1.2 TB/s) — decoding dense 70B models stays memory-bound, that is, limited by memory (~5 [[00-lexique/tokens-per-second|tok/s]] measured on Strix Halo 395, similar profile expected on PRO 400) [^2][^4][^6].

### 3. NVIDIA Grace Blackwell (DGX Spark)

The **DGX Spark** is NVIDIA's first product combining an ARM SoC (a processor architecture that comes from smartphones) and a Blackwell GPU in a desktop form factor [^14].

*   **Architecture:** **Grace Blackwell** SoC (GB10) — 20-core ARM CPU (Grace) + Blackwell GPU, co-developed with MediaTek, manufactured in 3 nm by TSMC (the Taiwanese foundry) [^14].
*   **Unified LPDDR5x memory:** **128 GB** on DGX Spark; a **64 GB** variant (same GB10, models up to ~100B parameters according to NVIDIA, ~200B with two units linked through their QSFP ports: a high-speed network link), sold exclusively by OEMs (Acer, ASUS, Dell, Gigabyte, HP, MSI) since 2026-10-23 [^14][^16][^28]. DGX Station scales to **748 GB** for models > 400B [^14].
*   **Power draw:** 240 W power supply, GB10 TDP (power to dissipate) ~140 W (DGX Spark) — versus > 1,000 W for a dual discrete-GPU workstation [^14].
*   **Native [[00-lexique/quantification|FP4]] (Blackwell):** numbers encoded on 4 bits, a quantization format. Unlike the Ada Lovelace architecture (RTX 4090 — emulated FP4), Blackwell implements FP4 in silicon — without software overhead [^15].
*   **ConnectX-7 200 Gbps scale-out:** ConnectX-7 is NVIDIA's built-in network card; two QSFP ports link up to **four** DGX Spark units in a ring, without an external switch (512 GB aggregated, models up to ~700B according to NVIDIA). Since 22 October 2026, NVIDIA also officially supports clusters of **eight** nodes connected through a switch (1 TB aggregated, enough to load the full GLM 5.3, 753B) [^14][^34].
*   **NVIDIA Sync software:** full [[00-lexique/cuda|CUDA]] (the software platform of NVIDIA GPUs) environment pre-installed to reduce startup friction.

NVIDIA and Microsoft are marketing the **RTX Spark**, distinct from the DGX Spark: Blackwell RTX GPU with up to 6,144 cores, Grace CPU with up to 20 cores, up to **128 GB** of unified memory, running **Windows** with full CUDA, in laptops and, since 2026-11-18, in compact desktops [^26][^35]. Microsoft specifies that the announced 1 [[00-lexique/tflops|PFLOPS]] FP4 assumes sparsity and that the GPU addresses only part of the 128 GB; its **Surface RTX Spark Dev Box** (128 GB) costs $5,999, in the United States only [^27]. NVIDIA's porting guide gives the memory a 256-bit interface and a bandwidth of 300 GB/s [^37].

---

## 🏎️ Why Unified Memory Removes the “PCIe Bottleneck”

The RAM → PCIe → VRAM copy on a PC with a discrete GPU, and its elimination with unified memory, are detailed, with diagrams, in [[01-fondations/unified-memory-vs-ram-vs-vram|⚔️ Unified Memory vs RAM vs VRAM]]; the trade-off: a **shared** bandwidth **lower** than dedicated GDDR7 VRAM, but a much larger **capacity** per machine [^11].

> [!note] Unified does not mean "closer"
> "Unified" means there is **a single memory pool**, shared by the processor and the graphics part of the chip, not that this memory sits closer than elsewhere. Its placement varies. Apple has housed it inside the chip's own package since the M1 [^29]. With AMD (Ryzen AI Max), it is soldered onto the motherboard: Framework found no way to reach that data rate with removable memory modules [^30]. Bringing memory closer therefore helps speed, but is not enough. A graphics card's VRAM also sits right next to its GPU, and it is much faster (1,792 GB/s on an RTX PRO 6000 [^31], versus 273 to 1,200 GB/s for the machines on this page). The [[00-lexique/hbm|HBM]] of datacenter accelerators is faster still (4.8 TB/s on an NVIDIA H200 [^32]). The decisive advantage of unified memory for AI is the **capacity** available to the GPU (128 GB or more, versus 32 GB on the best consumer card), while **bandwidth** sets the generation speed in [[00-lexique/tokens-per-second|tokens per second]]. In practice: unified memory wins when the model is too big for the graphics card; when it fits, the graphics card stays faster.

---

## 🛠️ Practical Guide: Configuring GPU Memory Allocation

Operating systems (OS) cap the share of unified RAM usable by the GPU by default — you must raise this ceiling for heavy LLMs.

### 1. AMD Side (Ryzen AI Max 300 / PRO 400)
On Strix Halo and Gorgon Halo, allocation is set in the **BIOS** (*UMA Frame Buffer Size* setting, label varies by OEM): on a **192 GB** system, AMD documents up to **160 GB** for the GPU and **32 GB** for the OS [^1][^2].

> [!warning] Pitfall: too little memory left to the system
> Reserving 160 GB for the GPU on a 192 GB machine leaves only 32 GB to the system. While it reads a large [[00-lexique/gguf|GGUF]] file, Linux keeps a copy of it in free memory, the **page cache**: memory looks full, but the kernel reclaims that space as soon as a program needs it[^45]. This cache therefore does not crash the machine. What causes an OOM (*out of memory*, a crash for lack of memory) is allocations that are not released: weights copied into RAM when the engine does not use `mmap`, conversation cache, compute buffers, other software. Prudent margin: leave **10 to 15% of total RAM** outside GPU allocation, i.e. ~20–28 GB on a 192 GB system.

Strix Halo 395 guides remain the practical reference for llama.cpp/Vulkan/ROCm (AMD's GPU software stack, the equivalent of CUDA), and [[00-lexique/sglang|SGLang]] has published a ROCm image for `gfx1151` (Strix Halo) since v0.5.20 [^6][^18][^19].

### 2. Apple Silicon Side (macOS)
By default, macOS caps the GPU **Metal working set** at about **75%** of unified RAM (via `recommendedMaxWorkingSetSize`) — on 128 GB, only ~96 GB is usable without tweaks [^12][^13].

To raise the limit (e.g. **~120 GB** on a 128 GB machine), the community-documented llama.cpp/MLX command is:

```bash
# Value in MEGABYTES (e.g. 120 GB → 120 × 1024 = 122880)
sudo sysctl iogpu.wired_limit_mb=122880
```

*   **Leave 8–16 GB** for the system to avoid memory pressure / swap [^12][^13].
*   The change is **volatile** (lost on reboot); for persistence, use a LaunchDaemon or equivalent — not officially supported by Apple [^12][^13].

---

## 📊 Economic and Performance Trade-offs

*Comparison of unified workstations for **Llama 3.1 70B Q4_K_M** (~40 GB of weights). Speeds = **decode** (generation), order-of-magnitude measured or published — vary by backend (MLX vs llama.cpp), context, and build.*

| Criterion | Mac Studio (M5 Max 128 GB) | Mac Studio (M5 Ultra 256–512 GB) | AMD Ryzen AI (Halo / PRO 400) | **NVIDIA DGX Spark (64 / 128 GB)** |
| :--- | :--- | :--- | :--- | :--- |
| **Chip (LLM config)** | M5 Max 18c/40c GPU [^4] | M5 Ultra 36c/80c GPU [^4] | Ryzen AI Max+ PRO 495 [^1][^2] | Grace Blackwell SoC (GB10) [^14] |
| **Max unified RAM** | 128 GB [^4] | 512 GB (96 / 256 / 512 GB tiers) [^4][^17] | 192 GB [^1][^2] | **64 or 128 GB LPDDR5x** [^14][^16] |
| **Max allocatable GPU VRAM** | ~120 GB (`sysctl`, 128 GB machine) [^12] | ~75% by default; up to RAM − 8–16 GB via `sysctl` (~240 GB on 256 GB, ~496 GB on 512 GB) [^12][^13] | **160 GB** (BIOS max) — in practice ~130–140 GB [^1][^2] | ~64 / ~128 GB (direct CUDA access) [^14] |
| **Bandwidth** | **614 GB/s** (460 GB/s with the 32-core GPU) [^4][^17] | **1.2 TB/s** [^4][^17] | **~273 GB/s** [^1][^2] | **~273 GB/s** [^14] |
| **70B Q4 throughput (decode)** | **≤ ~15 tok/s** (ceiling 614 GB/s ÷ 40 GB; no measurement found as of 2026-12-15) [^4] | **≤ ~30 tok/s** (ceiling 1.2 TB/s ÷ 40 GB; no measurement found as of 2026-12-15) [^4] | **~5 tok/s** (Strix Halo 395) [^6][^40] | **4.7 tok/s** (Dell Pro Max GB10) [^40] |
| **7B Q4 throughput (decode), same test, read on 2026-12-15** | **120 tok/s** (40-core GPU) [^41] | **179 tok/s** (80-core GPU) [^41] | **50 tok/s** (Strix Halo 395) [^42] | **57 tok/s** [^43] |
| **Native FP4** | ❌ | ❌ | ❌ | ✅ Blackwell [^15] |
| **Scale-out** | ✅ [[00-lexique/thunderbolt\|Thunderbolt 5]] [[00-lexique/rdma\|RDMA]] (macOS 26.2+, up to 4 Mac Studios) [^17] | ✅ Thunderbolt 5 RDMA (macOS 26.2+, up to 4 Mac Studios) [^17] | ❌ | ✅ ConnectX-7 200 Gbps, up to 4 nodes in a ring, 8 with a switch (since 2026-10-22) [^14][^34] |
| **OS** | macOS | macOS | **Linux / Windows** [^1][^2] | Linux (CUDA) [^14] |
| **Indicative price** | from US$2,499 (36 GB base); 128 GB config: €5,859 incl. VAT in France as of 2026-12-14 [^17][^38] | from US$5,499 (96 GB); 512 GB: from US$22,299 (M5 Ultra 36c/80c required); 256 GB: €10,999 incl. VAT in France with the base chip (30c/64c), €12,429 with the 36c/80c, as of 2026-12-14 [^17][^33][^38] | **~€3,900** (128 GB, out of stock as of 2026-12) · **from €7,659 incl. VAT** (192 GB, French store as of 2026-12-14, batch 3 shipping in December; $6,799 to $7,449 when pre-orders opened) [^18][^20][^23][^36] | **≈ $6,950** (128 GB, as of 2026-10-02) · $4,999 (64 GB, OEM, from 2026-10-23) [^14][^16] |

> [!note] Reading the numbers
> For 70B, Mac throughputs are **theoretical ceilings** (bandwidth ÷ model weight), not measurements. As of 2026-12-15, measurements exist for smaller models: the 7B row of the table, and Qwen3.8-27B in 4-bit on an M5 Ultra, at 55 tok/s with MLX and 48 with llama.cpp [^44]. Each measurement comes from a single machine. NVIDIA publishes no official throughput for the DGX Spark, only a capacity table (1 × 128 GB ≈ 200B parameters, 2 × ≈ 400B, 4 × ≈ 700B) [^14]: the throughputs given here come from the author of llama.cpp (7B) and Jeff Geerling (70B). The method for computing the ceiling is detailed in [[01-fondations/unified-memory-vs-ram-vs-vram|Unified memory vs RAM vs VRAM]].

> [!note] For an agent, count context reading too
> This table compares generation. But an agent constantly reads new text: tool results, files, pages. Artificial Analysis replayed real agent sessions on four machines (September 2026: a single agent, 4-bit models, context up to ~56,000 tokens). With Qwen3.8-27B, this reading ([[00-lexique/prefill|prefill]]) takes 22 to 41% of the total time; when a tool returns a large file, the agent waits up to 24 seconds on a 128 GB Ryzen AI Halo and 39 seconds on a 64 GB MacBook Pro M5 Pro, versus about 2 seconds on an RTX 5090. Over the whole session, the RTX 5090 finishes more than 3.5 times faster than the other machines, within the limit of its 32 GB, and the DGX Spark 1.4 to 1.7 times faster than the Halo on three models out of four. A [[00-lexique/moe|MoE]] with 3B active (Qwen3.6-35B-A3B) is the fastest on every machine, roughly 2 to 3 times faster than the dense 27B[^39].

> [!warning] Memory prices rising (Q4 2026)
> DRAM (memory chips) is still getting more expensive every quarter (see [[04-blueprints/tco-comparison|💰 What it costs]]) and Framework warns that "memory pricing for all capacities will continue to increase over the next six months" [^18]. The prices in this table must therefore be re-checked at every purchase; soldered memory now comes at a premium.

---

## 📋 Architect’s Takeaway

For sovereign on-premise deployment:

1.  **x86 sovereignty + Docker (AMD Halo / PRO 400):** if your stack relies on **Linux, Docker, and Python**, the AMD platform is the most rational: 160 GB allocatable VRAM, open ecosystem, lower price than an equivalent-capacity Mac Studio [^1][^2][^7]. Accept **~5 tok/s** on a dense 70B — favor **MoE** models (Qwen3.5-A3B, etc.) for interactivity [^6].
2.  **Speed and comfort (Mac Studio):** for the best feel on a **dense 70B** (theoretical ceiling of ~30 tok/s on M5 Ultra, no measurement found), the **Mac Studio M5 Ultra 256–512 GB** (1.2 TB/s) remains the unified-bandwidth reference as of Q4 2026; the **M5 Max 128 GB** (614 GB/s) is an excellent compromise if 128 GB is enough [^4][^17]. Budget for macOS and containers.
3.  **CUDA + FP4 + scale-out (NVIDIA DGX Spark):** if your team is already in the NVIDIA ecosystem (CUDA, TensorRT, vLLM), DGX Spark offers 128 GB LPDDR5x natively accessible via CUDA, native Blackwell FP4, and the ability to interconnect up to four enclosures in a ring via ConnectX-7 200 Gbps without a switch, and up to eight with a switch since October 2026 [^14][^34]. It is not the best choice for pure inference on models ≤ 34B: a discrete-GPU workstation (RTX 5090, RTX PRO 6000) remains faster for that use case — at a price now comparable or higher as of Q4 2026 (see [[02-materiel/stations-multi-gpu|🧩 Multi-GPU Workstations]]).
4.  **Size at purchase time:** LPDDR5X is **soldered** — no post-purchase upgrade. Plan margin for **weights + KV cache + system** (see foundation chapters). On a 192 GB AMD system, allocating 160 GB to the GPU leaves 32 GB for the system — sufficient for a machine dedicated to AI, tight if other software runs on it.

---

## 📚 Sources and References

[^1]: AMD, *AMD Ryzen AI Max+ PRO 495* — product sheet, accessed 2026-10-09 · AMD, *AAI 2026: AMD Delivers Full-Stack Compute for the Agentic AI Era*, 2026-07-23. <https://www.amd.com/en/products/processors/laptop/ryzen-pro/ai-max-pro-400-series/amd-ryzen-ai-max-plus-pro-495.html> · <https://ir.amd.com/news-events/press-releases/detail/1294/aai-2026-amd-delivers-full-stack-compute-for-the-agentic-ai-era>
[^2]: ServeTheHome, *AMD Ups Ante With 192GB Ryzen AI Max PRO 400 Chips for AI Systems*, May 2026. <https://www.servethehome.com/amd-reveals-ryzen-ai-max-pro-400-series-192gb-ram-for-ai-systems/>
[^3]: Ollama, *llama3.1:70b* (Q4_K_M, 43 GB, i.e. 40 GiB), read on 2026-12-15. <https://ollama.com/library/llama3.1:70b>
[^4]: Apple, *Mac Studio — Technical Specifications*, re-read on 2026-10-09. <https://www.apple.com/mac-studio/specs/>
[^6]: ignasivt, *Strix Halo Guide*, 2026. <https://github.com/ignasivt/strix-halo-guide>
[^7]: TweakTown, *AMD launches Ryzen AI Max PRO 400 — up to 192GB unified memory*, May 2026. <https://www.tweaktown.com/news/111752/amd-launches-the-ryzen-ai-max-pro-400-series-of-cpus-up-to-16-cores-with-192gb-of-unified-memory/index.html>
[^11]: NVIDIA Technical Blog, *Mastering LLM Techniques: Inference Optimization* (memory bottlenecks, quantization), November 2023. <https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/>
[^12]: ggml-org/llama.cpp, *Issue #16646* (`iogpu.wired_limit_mb`), 2025. <https://github.com/ggml-org/llama.cpp/issues/16646>
[^13]: ivanopcode, *Override macOS Metal VRAM cap* (`iogpu.wired_limit_mb`, tables by RAM), 2025. <https://github.com/ivanopcode/devnote-override-macos-metal-vram-cap>
[^14]: NVIDIA, *DGX Spark* — official product page, re-read on 2026-10-09. <https://www.nvidia.com/en-us/products/workstations/dgx-spark/>
[^15]: NVIDIA, *NVIDIA Blackwell Architecture Technical Brief*. <https://resources.nvidia.com/en-us-blackwell-architecture>
[^16]: ServeTheHome, *NVIDIA DGX Spark 64GB Launched and Big 128GB GB10 Price Increases*, October 3, 2026. <https://www.servethehome.com/nvidia-dgx-spark-64gb-launched-and-big-128gb-gb10-price-increases/>
[^17]: Apple Newsroom, *Apple introduces new Mac Studio with M5 Max and M5 Ultra*, August 25, 2026. <https://www.apple.com/newsroom/2026/08/apple-introduces-new-mac-studio-with-m5-max-and-m5-ultra/>
[^18]: Framework, *The 192GB Framework Desktop is open for pre-order*, September 30, 2026. <https://frame.work/blog/192gb-framework-desktop-open-for-pre-order>
[^19]: SGLang Project, *Release v0.5.20*, September 18, 2026. <https://github.com/sgl-project/sglang/releases/tag/v0.5.20>
[^20]: Framework, *Framework Desktop — AMD Ryzen AI Max+ 395* (128 GB €3,889 incl. VAT, "Out of stock"), captured 2026-12-11. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax300>
[^23]: Phoronix, *Framework Desktop With AMD Ryzen AI Max+ PRO 495 "Gorgon Halo" Now Available For Pre-Order* (192 GB: $6,799 DIY / $7,449 assembled), September 30, 2026. <https://www.phoronix.com/news/Framework-Desktop-Gorgon-Halo>
[^25]: Tom's Hardware, *AMD challenges Nvidia's DGX Spark with $3,999 Ryzen AI Halo*, July 2026. <https://www.tomshardware.com/desktops/mini-pcs/amd-challenges-nvidias-dgx-spark-with-usd3-999-ryzen-ai-halo-with-windows-11-support-strix-halo-desktop-undercuts-nvidia-by-usd700-packs-128gb-of-unified-memory>
[^26]: NVIDIA Blog, *NVIDIA, Microsoft Kick Off a New Beginning for Windows PCs With RTX Spark and AI Agents*, 7 October 2026. <https://blogs.nvidia.com/blog/local-ai-rtx-spark-microsoft-windows-event/>
[^27]: Microsoft Devices Blog, *Pre-order our most powerful Surface devices ever*, 7 October 2026. <https://blogs.windows.com/devices/2026/10/07/pre-order-our-most-powerful-surface-devices-ever/>
[^28]: NVIDIA Blog, *NVIDIA DGX Spark 64GB Gives Developers More Ways to Build and Scale Local AI*, 2 October 2026. <https://blogs.nvidia.com/blog/local-ai-dgx-spark-64gb-sync/>
[^29]: Apple Newsroom, *Apple unleashes M1*, 10 November 2020. <https://www.apple.com/newsroom/2020/11/apple-unleashes-m1/>
[^30]: Framework, *Introducing the Framework Desktop*, 25 February 2025. <https://frame.work/blog/introducing-the-framework-desktop>
[^31]: NVIDIA, *RTX PRO 6000 Blackwell Workstation Edition* — product page (96 GB GDDR7 ECC, 1,792 GB/s), accessed 2026-10-12. <https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/>
[^32]: NVIDIA, *H200 Tensor Core GPU* — product page (141 GB HBM3e, 4.8 TB/s), accessed 2026-10-12. <https://www.nvidia.com/en-us/data-center/h200/>
[^33]: MacRumors, *Mac Studio With M5 Ultra Now Available With 512GB RAM for $22,299*, 28 October 2026 · MacGeneration, *Mac Studio M5 Ultra : l'option 512 Go de RAM coûte plus cher qu'un second Mac Studio*, 4 November 2026 · Apple Support, *Mac Studio (M5 Max or M5 Ultra) — Tech Specs*. <https://www.macrumors.com/2026/10/28/mac-studio-m5-ultra-512gb-ram/> · <https://www.macg.co/mac/2026/11/mac-studio-m5-ultra-loption-512-go-de-ram-coute-plus-cher-quun-second-mac-studio-312149> · <https://support.apple.com/en-us/128107>
[^34]: NVIDIA Technical Blog, *Running Frontier-Class AI Models Across 8 NVIDIA DGX Spark Nodes*, 22 October 2026. <https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/>
[^35]: NVIDIA Blog, *NVIDIA RTX Spark Compact Desktops Out Now*, 18 November 2026. <https://blogs.nvidia.com/blog/rtx-spark-desktop-local-ai-available-now/>
[^36]: Framework, *Framework Desktop DIY Edition — AMD Ryzen AI Max PRO 400 Series* (192 GB: from €7,659 incl. VAT, pre-order with deposit, batch 3, shipping in December), French store, captured 2026-12-14. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax400/configuration/new>
[^37]: NVIDIA, *NVIDIA Windows on ARM Porting Guide* (RTX Spark, version 0.1.0), *Overview* page, accessed 2026-12-14. <https://docs.nvidia.com/rtx-spark/rtx-spark-porting-guide/0.1.0/overview.html>
[^38]: Apple, *Mac Studio* — Apple Store France, configurator captured 2026-12-14 (prices incl. VAT; M5 Max 40-core GPU 128 GB: €5,859; M5 Ultra 256 GB: €10,999 in 30c/64c, €12,429 in 36c/80c). <https://www.apple.com/fr/shop/buy-mac/mac-studio>
[^39]: Artificial Analysis, *AA-AgentPerf-Local*, 29 September 2026, accessed 2026-12-15. <https://artificialanalysis.ai/articles/aa-agentperf-local>
[^40]: J. Geerling, *AI Benchmarks*, section "Llama 3.1:70b" (Q4_K_M, 39.59 GiB), version of 2026-09-22. <https://github.com/geerlingguy/ai-benchmarks>
[^41]: ggml-org, *Performance of llama.cpp on Apple Silicon M-series* ("Q4_0 TG" column), version of 2026-11-24. <https://github.com/ggml-org/llama.cpp/discussions/4167>
[^42]: ggml-org, *Performance of llama.cpp on AMD ROCm (HIP)* ("no FA" table, tg128 column), version of 2025-12-07. <https://github.com/ggml-org/llama.cpp/discussions/15021>
[^43]: ggml-org, *Performance of llama.cpp on Nvidia CUDA* ("no FA" table, tg128 column), version of 2026-09-06. <https://github.com/ggml-org/llama.cpp/discussions/15013>
[^44]: tristanbes, *m5-ultra-llm-bench* (Qwen3.8 27B, 512-token prompt), measured on 2026-10-23. <https://huggingface.co/datasets/tristanbes/m5-ultra-llm-bench>
[^45]: *Concepts overview* (page cache, reclaim), Linux kernel documentation, read on 2026-12-16. <https://docs.kernel.org/admin-guide/mm/concepts.html>

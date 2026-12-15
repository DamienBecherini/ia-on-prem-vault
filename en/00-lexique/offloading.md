---
title: Offloading
description: Technique that places part of the model in RAM or on SSD when VRAM is insufficient, at the cost of reduced throughput.
aliases:
  - CPU offloading
tags:
  - lexique
  - stack
last_modified: "2026-12-15"
last_verified: "2026-06-05"
verified_by: "Sonnet 4.6"
verified_hitl: true
---

## 📝 Short definition

Technique that moves part of a model's weights out of VRAM (into system RAM or on SSD) so a model too large for VRAM can still run, accepting reduced generation throughput.

## 📖 Detailed definition

When a 40 GB model does not fit in 24 GB of VRAM, llama.cpp can load about twenty GB into VRAM and keep the rest in RAM. During inference, the "off VRAM" layers are computed by the CPU directly in RAM (`-ngl` option): only the activations cross PCIe.

The bottleneck is **system RAM bandwidth** (~80–100 GB/s with dual-channel DDR5); PCIe only becomes limiting if weights are copied to the GPU on every pass:

Rates by generation are in [[00-lexique/pcie|PCIe]] (~64 GB/s per direction in PCIe 5.0 x16, half that in 4.0); an external GPU over Thunderbolt 4 (~4 GB/s, 32 Gb/s PCIe tunnel) is prohibitive if weights are copied on every pass, and otherwise only slows the initial load.

Approximate throughput formula for partial offloading (P_VRAM and P_RAM: GB of weights placed in VRAM and in RAM; D: bandwidth in GB/s):

$$\text{tokens/s} \approx \frac{1}{\frac{P_{VRAM}}{D_{VRAM}} + \frac{P_{RAM}}{D_{RAM}}}$$

### The MoE case: offload the experts, not the layers

In an [[00-lexique/moe|MoE]], the experts make up most of the file's weight, but each token uses only a few of them. Instead of splitting the model by layers, you can therefore keep on the card what is used for every token (attention, embeddings and the [[00-lexique/kv-cache|KV Cache]]) and place the experts in RAM:

- **llama.cpp**: `--cpu-moe` keeps all experts on the CPU side, `--n-cpu-moe N` those of the first N layers. Since December 2025, the `--fit` option, on by default, automatically adjusts the settings you have not fixed so that the model fits on the card. It also chooses the context, which can drop to 4,096 tokens: fix it with `-c`[^3].
- **Four dedicated engines**[^4][^7]: **NInfer-all** (Apache-2.0) pins the experts in RAM or reads them from the file (`--expert-residency host` or `disk`), on NVIDIA cards only and in an engine-specific file format (`.ninfer`), converted for example from a GGUF; **Basalt** (MIT) places in RAM whatever does not fit in VRAM, on NVIDIA Blackwell cards (RTX 50 series); **Colibri** (Apache-2.0), a C engine that spreads the experts across the card, RAM and SSD and also runs without a GPU, presents itself as a research platform; **Strata** (MIT, since September 2026; NVIDIA, AMD, Intel and Apple cards) keeps the most requested experts in the card, which it spots as it is used, and has the processor compute the others from RAM. By default it needs all the experts in RAM, plus about ten GB for the system; otherwise it reads the missing experts from the SSD, much more slowly with a small card.

Sizing is no longer just "does the model fit in VRAM?":

| Memory | What it must hold |
| :-- | :-- |
| VRAM | The non-expert weights, the cache for the target context, then as many experts as there is room left for |
| RAM | The other experts, on top of the system and applications |

Context comes before experts: each extra GB of context cache is one GB fewer of experts on the card, hence lower throughput[^1]. First compute the cache for the context you need (see [[01-fondations/kv-cache-and-context|💾 KV Cache & context]]).

Two sets of published measurements give the order of magnitude: on a laptop with an 8 GB RTX 3070, Qwen3.6-35B-A3B generates 32.8 tokens/s with the experts offloaded, versus 4.0 without[^5] (details in [[04-blueprints/scenario-a-dev-lab|Scenario A]]); on an 8 GB RTX 5060, the NInfer-all vendor measures 33.1 tokens/s with Inkling 2 Mini versus 14.7 for llama.cpp, and 72.1 versus 45.6 on a 16 GB RTX 5060 Ti, which keeps more experts in the card (a different host machine)[^6] (details in [[01-fondations/kv-cache-and-context|💾 KV Cache & Context]]).

## 💡 Why it matters for on-prem AI

Offloading is at the heart of **Scenario A (Dev Lab)**: a machine under €3,500 with 16–24 GB VRAM can run a 70B model in Q4 (~40 GB) by offloading excess layers to DDR5. Throughput will cap at about 4–5 tokens/s (theoretical bound; measured throughput is lower, see [[04-blueprints/scenario-a-dev-lab|Scenario A]]) rather than 15–40 tokens/s, but that is enough for development and testing.

## ⚠️ Common pitfalls

- Offloading and **concurrency do not mix well**: with 5 simultaneous users, each request rereads the layers left in RAM, which are already bounded by DDR5 bandwidth, collapsing global throughput.
- Offloading to SSD (instead of RAM) is possible but ~10× slower: for a dense model, reserve it for initial loading, not real-time inference. Since Q4 2026, MoEs are an exception: dedicated engines such as InferSSD (Apache-2.0, first release on 30 October 2026) read from NVMe only the routed experts missing from the VRAM/RAM cache, in aligned 4 KiB blocks. This lets a single workstation run an MoE larger than RAM + VRAM: according to the vendor's repository, DeepSeek-V4.1-Flash generates ~7 tokens/s on an RTX 5090 with 32 GB of RAM[^1]. Throughput stays in the single digits and publications measure one request at a time. The KV cache takes fast memory away from the expert cache, and energy per token can increase by up to ~12×[^2]. It is therefore a test bench, not a team server; if the model fits in RAM, stay on llama.cpp.
- Measuring an MoE with offloaded experts at empty context: throughput drops as the context fills, and the maximum context is bounded by VRAM, not by RAM (measurements in [[01-fondations/kv-cache-and-context|💾 KV Cache & context]])[^6].
- On Windows, counting all of the RAM for the experts: NInfer-all pins by default only about half of the RAM, minus 4 GiB; the remaining experts are re-read from the file, like experts on disk[^4].
- Assuming more RAM always compensates: capacity lets you load the model, but throughput remains bounded by RAM bandwidth (~80–100 GB/s with dual-channel DDR5), not by its size.

## 📚 Go deeper

- [[04-blueprints/scenario-a-dev-lab|🛠️ Scenario A: Dev Lab (CPU Offloading)]]
- [[01-fondations/unified-memory-vs-ram-vs-vram|⚔️ Unified Memory vs RAM vs VRAM]]

## 🔗 See also

- [[00-lexique/pcie|PCIe]]
- [[00-lexique/ram|RAM]]
- [[00-lexique/vram|VRAM]]
- [[00-lexique/memory-bandwidth|Memory bandwidth]]

[^1]: WiCi, *InferSSD*, accessed 2026-11-22. <https://github.com/wici-ai/inferssd>; F. Liang et al., *SSD-LLaMA: SSD-Native Inference for Trillion-Parameter MoE at 1+ Token/s on a Consumer PC*, arXiv:2609.18110, 16 September 2026. <https://arxiv.org/abs/2609.18110>; sybil-solutions, *dsv41-flash-offload*, accessed 2026-11-22. <https://github.com/sybil-solutions/dsv41-flash-offload>
[^2]: K. Kyung, S. Yun, J. H. Ahn, *SSD Offloading for LLM Mixture-of-Experts Weights Considered Harmful in Energy Efficiency*, IEEE CAL, 2025. <https://arxiv.org/abs/2508.06978>
[^3]: ggml-org, *llama.cpp — llama-server README*, re-read on 2026-12-05. <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md> ; ggml-org, *llama : add --n-cpu-moe option* (PR #15077, merged on 2025-08-04). <https://github.com/ggml-org/llama.cpp/pull/15077> ; ggml-org, PR #16653 (merged on 2025-12-15). <https://github.com/ggml-org/llama.cpp/pull/16653>
[^4]: iamwavecut, *NInfer-all — Command-line options*, accessed 2026-12-05. <https://github.com/iamwavecut/ninfer-all/blob/HEAD/docs/cli.md> ; jesdga95, *Basalt*, accessed 2026-12-05. <https://github.com/jesdga95/basalt> ; JustVugg, *colibri*, accessed 2026-12-05. <https://github.com/JustVugg/colibri>
[^5]: A. Raj, *I changed one llama.cpp flag, and my 8GB laptop GPU now runs a 35B model faster than I can read*, XDA, 2026-10-22. <https://www.xda-developers.com/i-stopped-thinking-my-8gb-gpu-was-too-small-after-learning-to-offload-moe-llm-layers-to-ram/>
[^6]: iamwavecut, *NInfer-all — Inkling 2 Mini*, section "Experts in host memory", accessed 2026-12-05. <https://github.com/iamwavecut/ninfer-all/blob/HEAD/docs/inkling2.md> ; Thinking Machines, *Inkling 2 Mini*, November 2026. <https://huggingface.co/thinkingmachines/Inkling-2-Mini>
[^7]: Niko1221, *Strata*, *How it works* and *Models* (MIT license, first release on 2026-09-24), accessed 2026-12-15. <https://github.com/Niko1221/Strata/blob/main/docs/HOW_IT_WORKS.md> · <https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md>

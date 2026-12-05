---
title: Offloading
description: Technique that places part of the model in RAM or on SSD when VRAM is insufficient, at the cost of reduced throughput.
aliases:
  - CPU offloading
tags:
  - lexique
  - stack
last_modified: "2026-12-05"
last_verified: "2026-06-05"
verified_by: "Sonnet 4.6"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 📝 Short definition

Technique that moves part of a model's weights out of VRAM (into system RAM or on SSD) so a model too large for VRAM can still run, accepting reduced generation throughput.

## 📖 Detailed definition

When a 40 GB model does not fit in 24 GB of VRAM, llama.cpp can load about twenty GB into VRAM and keep the rest in RAM. During inference, the "off VRAM" layers are computed by the CPU directly in RAM (`-ngl` option): only the activations cross PCIe.

The bottleneck is **system RAM bandwidth** (~80–100 GB/s with dual-channel DDR5); PCIe only becomes limiting if weights are copied to the GPU on every pass:

| Connection | Effective bandwidth | Impact on tokens/s |
| :-- | :-- | :-- |
| PCIe 5.0 x16 | ~64 GB/s per direction (~128 GB/s bidirectional) | Limiting if weights are copied on every pass |
| PCIe 4.0 x16 | ~32 GB/s per direction (~64 GB/s bidirectional) | Same, twice as slow |
| Thunderbolt 4 (external GPU) | ~4 GB/s (32 Gb/s PCIe tunnel) | Prohibitive if weights are copied on every pass; otherwise, only slows down initial loading |

Approximate throughput formula for partial offloading (P_VRAM and P_RAM: GB of weights placed in VRAM and in RAM; D: bandwidth in GB/s):

$$\text{tokens/s} \approx \frac{1}{\frac{P_{VRAM}}{D_{VRAM}} + \frac{P_{RAM}}{D_{RAM}}}$$

### The MoE case: offload the experts, not the layers

In an [[00-lexique/moe|MoE]], the experts make up most of the file's weight, but each token uses only a few of them. Instead of splitting the model by layers, you can therefore keep on the card what is used for every token (attention, embeddings and the [[00-lexique/kv-cache|KV Cache]]) and place the experts in RAM:

- **llama.cpp**: `--cpu-moe` keeps all experts on the CPU side, `--n-cpu-moe N` those of the first N layers. Since December 2025, the `--fit` option, on by default, automatically adjusts the settings you have not fixed so that the model fits on the card. It also chooses the context, which can drop to 4,096 tokens: fix it with `-c`[^3].
- **NInfer-all** (Apache-2.0): `--expert-residency host` pins the experts in RAM, `disk` reads them from the file. NVIDIA cards only, and an engine-specific file format (`.ninfer`), converted for example from a GGUF[^4].
- **Basalt** (MIT): places in RAM whatever does not fit in VRAM, on NVIDIA Blackwell cards (RTX 50 series)[^4].
- **Colibri** (Apache-2.0): a C engine that spreads the experts across the card, RAM and SSD, and also runs without a GPU. Its repository presents it as a research platform[^4].

Sizing is no longer just "does the model fit in VRAM?":

| Memory | What it must hold |
| :-- | :-- |
| VRAM | The non-expert weights, the cache for the target context, then as many experts as there is room left for |
| RAM | The other experts, on top of the system and applications |

Context comes before experts: each extra GB of context cache is one GB fewer of experts on the card, hence lower throughput[^1]. First compute the cache for the context you need (see [[01-fondations/kv-cache-and-context|💾 KV Cache & context]]).

Two sets of published measurements give the order of magnitude:

- **XDA, October 2026** (a laptop with an 8 GB RTX 3070, llama.cpp, 512-token prompt): Qwen3.6-35B-A3B in IQ4_XS generates 32.8 tokens/s with `--n-cpu-moe 28`, versus 4.0 without; prompt reading goes from 110 to 341 tokens/s[^5].
- **NInfer-all repository** (vendor measurements on rented machines, Inkling 2 Mini, experts in RAM): on an 8 GB RTX 5060, 33.1 tokens/s in generation versus 14.7 for llama.cpp, then 28.8 versus 14.4 after a 10,000-token prompt; on a 16 GB RTX 5060 Ti, 72.1 versus 45.6[^6].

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

[^1]: WiCi, *InferSSD* (Apache-2.0; expert slices aligned on 4 KiB, RAM and VRAM expert cache; DeepSeek-V4.1-Flash-1017 Q8_0 on RTX 5090 + 32 GB of RAM: 7.27 tokens/s in generation versus 0.87 for llama.cpp, vendor measurements; first release v0.1.0 of 2026-10-30), accessed 2026-11-22. <https://github.com/wici-ai/inferssd>; F. Liang et al., *SSD-LLaMA: SSD-Native Inference for Trillion-Parameter MoE at 1+ Token/s on a Consumer PC* (RTX 5090, 16–32 GB of RAM, 4 TB NVMe; Kimi-K2.7-Code at 1.03 tokens/s; batch 1 only), arXiv:2609.18110, 16 September 2026. <https://arxiv.org/abs/2609.18110>; sybil-solutions, *dsv41-flash-offload* ("Every extra GiB of KV is a GiB less for the expert cache, which lowers decode speed"), accessed 2026-11-22. <https://github.com/sybil-solutions/dsv41-flash-offload>
[^2]: K. Kyung, S. Yun, J. H. Ahn, *SSD Offloading for LLM Mixture-of-Experts Weights Considered Harmful in Energy Efficiency* (energy per token up to ~12× the HBM baseline), IEEE CAL, 2025. <https://arxiv.org/abs/2508.06978>
[^3]: ggml-org, *llama.cpp — llama-server README* (`--cpu-moe`: keeps all expert weights on the CPU side; `--n-cpu-moe N`: those of the first N layers; `--fit`: adjusts unset settings to fit in the card's memory, on by default; `--fit-ctx`: minimum context that `--fit` may choose, 4096 by default; `--kv-offload`: KV cache placed on the card, on by default), re-read on 2026-12-05. <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md> ; ggml-org, *llama : add --n-cpu-moe option* (PR #15077, merged on 2025-08-04). <https://github.com/ggml-org/llama.cpp/pull/15077> ; ggml-org, PR #16653 (automatic adjustment of unset settings, merged on 2025-12-15). <https://github.com/ggml-org/llama.cpp/pull/16653>
[^4]: iamwavecut, *NInfer-all — Command-line options* (Apache-2.0; NVIDIA cards from Volta to Blackwell; `--expert-residency device|host|disk`; `--expert-host-mib`: by default, on Windows and WSL2, the pinned block is limited to what the card's shared memory segment can lock, about half of Windows memory, minus 4 GiB; the rest is read from the file), accessed 2026-12-05. <https://github.com/iamwavecut/ninfer-all/blob/HEAD/docs/cli.md> ; jesdga95, *Basalt* (MIT; NVIDIA Blackwell cards, Linux and Windows; whatever does not fit in VRAM, the experts of an MoE, goes to RAM), accessed 2026-12-05. <https://github.com/jesdga95/basalt> ; JustVugg, *colibri* (Apache-2.0; written in C, GPU optional, CUDA and Vulkan; the card keeps the most-used experts and the dense layers, the other experts are read from disk; "open research platform"), accessed 2026-12-05. <https://github.com/JustVugg/colibri>
[^5]: A. Raj, *I changed one llama.cpp flag, and my 8GB laptop GPU now runs a 35B model faster than I can read*, XDA, 2026-10-22 (Lenovo Legion 5, RTX 3070 Mobile 8 GB, RAM not stated; Qwen3.6-35B-A3B UD-IQ4_XS, 16.50 GiB; `llama-bench -ngl 99 -ncmoe 0,28 -p 512 -n 128 -r 3`, KV cache in q8_0; with `-ncmoe 28`: 341.4 tokens/s in prompt reading and 32.8 in generation; without: 109.7 and 4.0; Qwen3.6-27B dense IQ4_XS: 38.8 and 0.75). <https://www.xda-developers.com/i-stopped-thinking-my-8gb-gpu-was-too-small-after-learning-to-offload-moe-llm-layers-to-ram/>
[^6]: iamwavecut, *NInfer-all — Inkling 2 Mini*, section "Experts in host memory" (15.1 GiB of weights; vendor measurements on rented machines, PCIe 4.0; NInfer-all / llama.cpp in tokens/s: RTX 5060 8 GB, generation 33.1 / 14.7, then 28.8 / 14.4 after a 10,000-token prompt; RTX 5060 Ti 16 GB, 72.1 / 45.6 then 64.4 / 43.8), accessed 2026-12-05. <https://github.com/iamwavecut/ninfer-all/blob/HEAD/docs/inkling2.md> ; Thinking Machines, *Inkling 2 Mini* (Apache 2.0; 26.4 B parameters of which 3.4 B active per token, 8 experts of 128 per layer), November 2026. <https://huggingface.co/thinkingmachines/Inkling-2-Mini>

---
title: RAM
description: System main memory, second choice for LLM inference when VRAM is insufficient.
aliases:
  - Random Access Memory
tags:
  - lexique
  - materiel
last_modified: "2026-12-16"
last_verified: "2026-06-05"
verified_by: "Sonnet 4.6"
verified_hitl: true
---

## 📝 Short definition

The machine's primary memory, used by the CPU for the OS and applications. In local AI, it serves as overflow when VRAM is insufficient to load an entire model.

## 📖 Detailed definition

A DDR5-5600 stick in dual-channel offers about **85–90 GB/s** bandwidth under ideal conditions. That is roughly 15× less than GDDR6X VRAM (1,000+ GB/s) and 30× less than datacenter HBM3.

In LLM inference, this difference translates directly into generation throughput: a 7B model in Q4 entirely in VRAM generates 76 tokens/s on an RTX 3060 and 186 on an RTX 4090[^1], against 11 for an 8B in Q4 computed by a Ryzen 9 7950X with no graphics card[^2] (read on 2026-12-15). A model split between the two falls between these extremes, because the layers left in RAM are computed by the CPU at DDR5 speed (~85–90 GB/s), with only the activations crossing PCIe.

RAM remains useful in three cases:

| Case | Usage |
| :-- | :-- |
| **CPU offloading** (llama.cpp) | Part of the model in RAM, part in VRAM — capacity/throughput trade-off |
| **Unified memory** (Apple/AMD APU) | RAM *is* VRAM — no PCIe copy |
| **Preloading** | The GGUF file is read from SSD and paged into RAM cache before transfer to GPU |

## 💡 Why it matters for on-prem AI

Scenario A (Dev Lab) explicitly relies on RAM offloading to run a 70B model on a machine costing under €3,500 equipped with a single 24 GB GPU: the layers that do not fit in VRAM are computed by the CPU in RAM. It is the accessible entry point for a solo developer.

## ⚠️ Common pitfalls

- Believing 128 GB of RAM replaces 128 GB of VRAM: throughput is 10–30× lower.
- Mistaking the **page cache** for a leak: reading a large GGUF fills free RAM with a copy of the file, but Linux reclaims that space as soon as a program needs it[^3]. The memory shortage comes from what is not released: weights copied into RAM without `mmap`, the [[00-lexique/kv-cache|KV cache]], other software.
- Forgetting that offloading is catastrophic under **concurrency**: each extra user multiplies the reads of the layers left in RAM, which are already bounded by DDR5 bandwidth.

## 📚 Go deeper

- [[01-fondations/unified-memory-vs-ram-vs-vram|⚔️ Unified Memory vs RAM vs VRAM]]
- [[04-blueprints/scenario-a-dev-lab|🛠️ Scenario A: Dev Lab (CPU Offloading)]]

## 🔗 See also

- [[00-lexique/vram|VRAM]]
- [[00-lexique/offloading|Offloading]]
- [[00-lexique/pcie|PCIe]]

[^1]: ggml-org, *Performance of llama.cpp on Nvidia CUDA* ("no FA" table, tg128 column), version of 2026-09-06. <https://github.com/ggml-org/llama.cpp/discussions/15013>
[^2]: I. Kawrakow, *Latest CPU performance comparison with llama.cpp* ("8B Q4_0", tg128, llama.cpp column), 2024-12-24. <https://github.com/ikawrakow/ik_llama.cpp/discussions/164>
[^3]: *Concepts overview* (page cache, reclaim), Linux kernel documentation, accessed 2026-12-16. <https://docs.kernel.org/admin-guide/mm/concepts.html>

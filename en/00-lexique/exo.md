---
title: Exo
description: Open-source P2P orchestrator to merge memory across machines into a local AI cluster.
aliases:
  - Exo Labs
  - Exo cluster
tags:
  - lexique
  - fondations
last_modified: "2026-12-07"
last_verified: "2026-06-05"
verified_by: "Sonnet 4.6"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 📝 Short definition

Open-source software that links several Apple Silicon Macs into a P2P AI cluster able to run very large models; as of Q4 2026, Exo relies solely on MLX (Linux on CPU only, Windows not supported).

## 📖 Detailed definition

Exo (by *Exo Labs*) uses automatic discovery on the local network: each machine runs `uv run exo`, they detect each other and merge available memory. The model is distributed either as layer slices ([[00-lexique/pipeline-parallelism|Pipeline Parallelism]]: machine A runs early layers, passes activations to machine B, and so on), or via [[00-lexique/tensor-parallelism|Tensor Parallelism]] over Thunderbolt 5 RDMA; Exo chooses automatically based on the bandwidth measured between nodes.

Macs are preferably linked by [[00-lexique/thunderbolt|Thunderbolt 5]] cables (RDMA on macOS 26.2+), the only desktop link fast enough to offset inter-machine latency.

## 💡 Why it matters for on-prem AI

Lets you exceed a single machine’s limits without datacenter investment. A cluster of 2 to 4 Macs linked via Thunderbolt 5 RDMA (full mesh), or more Mac Minis in pipeline over IP, like the 8 Mac Minis in the 2024 Exo test, can host 200B–600B+ models inaccessible on one box.

## ⚠️ Common pitfalls

- Wi-Fi or 1 Gbps Ethernet destroys performance: the network becomes the bottleneck.
- TTFT explodes on long prompts (prefill moves a lot of data between nodes).
- Poor support for high concurrency: not suited to 50 simultaneous users.
- No release since v1.0.71 (April 2026), although the repository picked up again in October 2026; for a new Mac cluster, compare with distributed MLX (`mlx.launch`), maintained by Apple.

## 📚 Go deeper

1. [[03-stack-logicielle/clustering-exo-and-ray|🌐 AI clustering: Exo and Ray]] *(full chapter with benchmarks and use cases)*
2. [[04-blueprints/scenario-c-desktop-cluster|🖥️ Scenario C: desktop cluster]] *(Exo + Thunderbolt blueprint)*
3. [[00-lexique/pipeline-parallelism|Pipeline Parallelism]] *(splitting strategy used)*

## 🔗 See also

- [[00-lexique/ray|Ray]]
- [[00-lexique/thunderbolt|Thunderbolt]]
- [[00-lexique/pipeline-parallelism|Pipeline Parallelism]]
- [[00-lexique/ai-glossary|📖 AI Glossary]]

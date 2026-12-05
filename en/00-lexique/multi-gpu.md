---
title: Multi-GPU
description: "Architecture using several GPUs in one machine or a cluster to increase memory and throughput; the gains depend on the interconnect (PCIe, NVLink)."
aliases:
  - Multi GPU
tags:
  - lexique
  - materiel
last_modified: "2026-12-05"
last_verified: "2026-06-05"
verified_by: "Sonnet 4.6"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 📝 Short definition

Architecture using several GPU cards in one machine or cluster.

## 📖 Detailed definition

Multi-GPU increases total memory capacity, throughput, or both. Gains depend directly on inter-GPU links:

| Topology | Inter-GPU bandwidth | Typical use |
| :-- | :-- | :-- |
| PCIe x16 | ~128 GB/s bidirectional (Gen5, ~64 GB/s per direction) | desktop builds |
| NVLink (H100) | 900 GB/s | pro/datacenter nodes |
| NVLink 5 + NVSwitch (HGX B200) | 1,800 GB/s per GPU (~14.4 TB/s aggregate across 8 GPUs) | HGX B200 nodes |

Two parallelism strategies use multi-GPU: [[00-lexique/tensor-parallelism|Tensor Parallelism]] (splits work within a layer) and [[00-lexique/pipeline-parallelism|Pipeline Parallelism]] (splits layers across nodes).

## 💡 Why it matters for on-prem AI

Required for models exceeding one GPU’s VRAM (e.g. Llama 3.1 405B in FP8 = ~405 GB of weights, at 1 byte per parameter). Interconnect speed is often more limiting than raw compute.

## ⚠️ Common pitfalls

- Several GPUs’ VRAM is not one unified pool on PCIe: each GPU reaches another’s weights over the bus with latency.
- On PCIe, Tensor Parallelism is inefficient: prefer Pipeline Parallelism to reduce exchange frequency.

## 🔗 See also

- [[00-lexique/nvlink|NVLink]]
- [[00-lexique/nvswitch|NVSwitch]]
- [[00-lexique/pcie|PCIe]]
- [[00-lexique/tensor-parallelism|Tensor Parallelism]]
- [[00-lexique/pipeline-parallelism|Pipeline Parallelism]]
- [[00-lexique/rdma|RDMA]]

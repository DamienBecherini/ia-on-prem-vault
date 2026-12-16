---
title: Tensor Parallelism
description: Strategy for distributing an LLM by splitting weight matrices across multiple GPUs on the same node.
aliases:
  - Parallélisme de tenseurs
  - TP
tags:
  - lexique
  - fondations
last_modified: "2026-12-16"
last_verified: "2026-06-05"
verified_by: "Sonnet 4.6"
verified_hitl: true
---


## 📝 Short definition
Matrix operations for a single layer are split and computed in parallel across several GPUs—they act as one giant GPU.

## 📖 Detailed definition
Unlike [[00-lexique/pipeline-parallelism|Pipeline Parallelism]] (splitting *between* layers), the split here is *within* a single layer: each GPU computes part of the matrix, then GPUs synchronize partial results over the interconnect.

That synchronization happens very often (every layer), so it needs an extremely fast interconnect: [[00-lexique/nvlink|NVLink]] or NVSwitch on HGX nodes. On PCIe alone, insufficient bandwidth wipes out the benefit.

Used natively by vLLM and TensorRT-LLM. Setting `tp=8` on an 8-GPU HGX node spreads the model across all eight chips.

## 💡 Why it matters for on-prem AI
Reduces generation latency in datacenter production: each GPU only reads 1/N of the weights, but the per-layer synchronizations (all-reduce via [[00-lexique/nccl|NCCL]]) make the gain sub-linear. It stays below ×N, and all the more so when the interconnect is slow. Key to Scenario D: lets the eight GPUs on an HGX node act as one accelerator.

## ⚠️ Common pitfalls
- Inefficient on PCIe alone (bus too slow for inter-GPU sync).
- Requires the number of attention heads to be divisible by TP.
- Extending it to several nodes without a suitable network. The usual practice is Tensor Parallelism within each node and [[00-lexique/pipeline-parallelism|Pipeline Parallelism]] between nodes; vLLM also accepts a split across all the GPUs of the cluster (`--tensor-parallel-size 16` for two nodes of 8)[^1], but the per-layer exchanges then require a fast [[00-lexique/rdma|RDMA]] network (InfiniBand or well-tuned RoCE).

## 📚 Go deeper
1. [[04-blueprints/scenario-d-datacenter|🏢 Scenario D: Datacenter]] *(Tensor Parallelism + NVLink + Ray in practice)*
2. [[03-stack-logicielle/clustering-exo-and-ray|🌐 AI Clustering: Exo and Ray]] *(comparison with Pipeline Parallelism)*
3. [[02-materiel/stations-multi-gpu|🧩 Multi-GPU Workstations]] *(why TP plateaus on PCIe and is only efficient with the NVLink / NVSwitch of SXM servers)*

## 🔗 See also
- [[00-lexique/pipeline-parallelism|Pipeline Parallelism]]
- [[00-lexique/nvlink|NVLink]]
- [[00-lexique/ray|Ray]]
- [[00-lexique/multi-gpu|Multi-GPU]]
- [[00-lexique/ai-glossary|📖 AI Glossary]]

[^1]: vLLM, *Parallelism and Scaling* ("Multi-node deployment"), accessed 2026-12-16. <https://docs.vllm.ai/en/stable/serving/parallelism_scaling/>

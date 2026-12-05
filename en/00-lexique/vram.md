---
title: VRAM
description: "Very high-bandwidth memory attached to the GPU, storing weights, KV Cache and buffers; its capacity and bandwidth determine which models run without offloading."
aliases:
  - Video RAM
  - Mémoire vidéo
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
Very high-bandwidth memory attached to the GPU (e.g. GDDR7).

## 📖 Detailed definition
VRAM holds weights, activations, [[00-lexique/kv-cache|KV Cache]], and buffers for models running on the GPU. It delivers far higher throughput than system RAM:

| Memory | Type | Typical throughput |
| :-- | :-- | :-- |
| DDR5 (PC RAM, dual-channel) | SDRAM | ~80–100 GB/s |
| GDDR7 (RTX 50xx) | GDDR | ~1,700 GB/s |
| HBM3 (H100 SXM) | HBM | ~3,350 GB/s |

VRAM bandwidth is the limiting factor for [[00-lexique/decoding|Decoding]]—the principle behind the [[00-lexique/memory-wall|Memory Wall]].

## 💡 Why it matters for on-prem AI
VRAM capacity and bandwidth determine which models can run fast without heavy offloading. To estimate the VRAM needed, add the model size (GB) and the size of the [[00-lexique/kv-cache|KV Cache]] for the target context, plus a margin for computation. A fixed percentage margin is not enough, because the cache depends on the architecture and the context length: at 64,000 tokens in 16-bit, it weighs about 1.3 GB for Qwen3.6-35B-A3B and 4.2 GB for Qwen3.6-27B, two models of similar size[^1]. The calculation is detailed in [[01-fondations/kv-cache-and-context|💾 KV Cache & context]].

## ⚠️ Common pitfalls
- Looking only at VRAM capacity and ignoring memory bandwidth.
- Believing a model must fit entirely in VRAM: the experts of an [[00-lexique/moe|MoE]] can stay in RAM, with throughput still comfortable (see [[00-lexique/offloading|Offloading]]).
- On multi-GPU setups without NVLink, VRAM on each GPU is **not** one unified pool: each GPU only sees its own VRAM directly.

## 🔗 See also
- [[00-lexique/kv-cache|KV Cache]]
- [[00-lexique/memory-wall|Memory Wall]]
- [[00-lexique/hbm|HBM]]
- [[00-lexique/ram|RAM]]
- [[00-lexique/unified-memory|Unified memory]]
- [[01-fondations/unified-memory-vs-ram-vs-vram|⚔️ Unified Memory vs RAM vs VRAM]]

[^1]: Qwen, *Qwen3.6-35B-A3B*, `config.json` (40 layers of which 10 with classic attention, 2 KV heads, head dimension 256, context 262,144). <https://huggingface.co/Qwen/Qwen3.6-35B-A3B/blob/main/config.json> ; Qwen, *Qwen3.6-27B*, `config.json` (64 layers of which 16 with classic attention, 4 KV heads, head dimension 256). <https://huggingface.co/Qwen/Qwen3.6-27B/blob/main/config.json> ; accessed 2026-12-05. Calculation: 2 × classic-attention layers × KV heads × head dimension × 2 bytes.

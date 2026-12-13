---
title: MoE
description: Mixture of Experts — architecture activating only some sub-networks per token, enabling huge models with controlled inference cost.
aliases:
  - Mixture of Experts
tags:
  - lexique
  - fondations
last_modified: "2026-12-13"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 📝 Short definition

Neural network architecture splitting the model into specialized “experts.” Per token, routing activates only a small subset — lowering compute cost versus a dense model of the same total size.

## 📖 Detailed definition

In a classic dense model (Llama, Mistral…), **all parameters** activate for every token. In MoE, only **top-k experts** (from 2 of 8 for Mixtral to 16 of 896 for Kimi K3[^2]) participate per step.

Three orders of magnitude (current models are in [[03-stack-logicielle/choose-your-model|🗺️ Choose your model]]):

| Model | Total parameters | Active parameters/token | VRAM required (Q4) |
| :-- | :-- | :-- | :-- |
| Llama 3.1 70B (dense) | 70 B | 70 B | ~40 GB |
| Qwen3-30B-A3B (MoE, Apache 2.0) | ~30 B | ~3 B active (8 of 128 experts) | ~18 GB in Q4[^3] |
| DeepSeek-V4.1-Flash (MoE, MIT) | 552 B + 196 B of Engram memory | 8 B (prefill) / 16 B (decode), 6 experts of 384 | ~510 GB as a native checkpoint (MXFP4 experts, the rest in FP8)[^1] |

MoE offers **large-model quality** with **smaller-model compute cost** — but **all experts must stay in memory**, even when most are inactive: in VRAM for maximum throughput, or in RAM with an engine that can keep them there (see the pitfalls below).

## 💡 Why it matters for on-prem AI

Small active-parameter MoEs, such as Qwen3-30B-A3B[^3] or gpt-oss-20b (21 B total, 3.6 B active, fits in 16 GB)[^6], suit APUs well: good answer quality, acceptable VRAM, good generation throughput.

These same MoEs do not need to fit entirely in a PC's VRAM: llama.cpp can keep the experts in RAM and the rest of the model on the card (`--n-cpu-moe` option)[^11]. The card must then hold the non-expert weights and the cache for the target context: the sizing rule is in [[00-lexique/offloading|Offloading]], a measured test in [[04-blueprints/scenario-a-dev-lab|Scenario A]].

Giant MoEs, on the other hand, need a datacenter GPU node (4 to 8 GPUs) or a multi-node cluster, that is Scenarios C or D: DeepSeek-V4.1-Flash weighs ~510 GB as a native checkpoint[^1]. A single workstation can at most try them by reading the experts from SSD (see the pitfalls below).

Watch the licenses: several open frontier MoEs of 2026 ship under a license specific to their publisher, like Kimi K3[^2], to read before any commercial use. And on Ollama, a `:cloud` tag designates a **hosted** model, not downloadable weights (see [[03-stack-logicielle/choose-your-model|🗺️ Choose your model]]).

## ⚠️ Common pitfalls

- Comparing a “671B” MoE to a “70B” dense assuming dense is always faster: throughput depends on **active** parameters, not total.
- Partial MoE loading without telling the engine what to keep on the card: if the weights that do not fit in fast memory are left to swap (mmap, OS paging) or spill out of VRAM, throughput collapses, because missing experts are invoked unpredictably[^13]. The right setting offloads the experts to RAM, not whole layers: `--n-cpu-moe` in llama.cpp[^11]. Reading the experts from SSD with a dedicated engine remains a test bench for a single workstation, not a team server (limits in [[00-lexique/offloading|Offloading]]).
- Underestimating the memory required: all weights must be loaded, in VRAM or in RAM, even if only 2/64 experts activate per token. And VRAM must hold, in addition to the weights that stay there, the cache for the target context (see [[01-fondations/kv-cache-and-context|💾 KV Cache & context]]).

## 📚 Go deeper

- [[01-fondations/quantization-4bit-8bit|🗜️ Quantization]]
- [[01-fondations/kv-cache-and-context|💾 KV Cache & context]]

## 🔗 See also

- [[00-lexique/llm|LLM]]
- [[00-lexique/quantification|Quantization]]
- [[00-lexique/tokens-per-second|Tokens per second]]
- [[00-lexique/vram|VRAM]]

[^1]: DeepSeek AI, *DeepSeek-V4.1-Flash*, 2026-09-09. <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>
[^2]: Moonshot AI, *Kimi K3*, July 2026. <https://huggingface.co/moonshotai/Kimi-K3>
[^3]: Qwen, *Qwen3-30B-A3B*, 2025. <https://huggingface.co/Qwen/Qwen3-30B-A3B>
[^6]: OpenAI, *gpt-oss-20b*, August 2025, re-read on 2026-12-13. <https://huggingface.co/openai/gpt-oss-20b>
[^11]: ggml-org, *llama.cpp — llama-server README*, re-read on 2026-12-05. <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md>
[^13]: A. Raj, *I changed one llama.cpp flag, and my 8GB laptop GPU now runs a 35B model faster than I can read*, XDA, 2026-10-22. <https://www.xda-developers.com/i-stopped-thinking-my-8gb-gpu-was-too-small-after-learning-to-offload-moe-llm-layers-to-ram/>

---
title: Speculative Decoding
description: "Inference acceleration technique where a small fast model, or prediction heads built into the model, proposes tokens that the large model verifies in a single pass."
aliases:
  - Speculative Decoding
  - speculative sampling
tags:
  - lexique
  - fondations
  - inférence
last_modified: "2026-12-13"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 📝 Short definition

Inference acceleration technique where a **small fast model** ("draft model") generates candidate tokens ahead of time, then a **large model** ("target model") verifies and corrects the batch in a single parallel pass.

## 📖 Detailed definition

The bottleneck in LLM generation is its **autoregressive** nature: each token must wait for the previous one before being computed. Speculative decoding works around this constraint in two phases:

1. **Draft phase:** a lightweight model (e.g. a 1B or 7B) generates γ candidate tokens in γ fast passes.
2. **Verification phase:** the large target model evaluates the γ candidates **in a single parallel forward pass** — as fast as generating 1 token. It accepts valid tokens and rejects incorrect ones from the first mismatch.

If the draft model correctly predicts k tokens out of γ, you get k+1 tokens at the cost of a single call to the large model.

### Efficiency condition

Real gains depend on the **acceptance rate** of candidate tokens. When the draft model correctly predicts 70 to 90% of tokens (strong distribution correlation with the target model), acceleration is significant. If the acceptance rate is low (< 50%), frequent verifications cancel the benefit.

> [!warning] Memory prerequisite — critical point on-premise
> Speculative decoding requires loading **two models simultaneously** in memory: the draft model and the target model. On a machine with 24 GB of VRAM (e.g. RTX 4090), this is often impractical for 70B models. The technique becomes relevant on systems with **128 GB+ unified memory** (e.g. [[02-materiel/apu-and-unified-memory|Mac Studio M5 Max / M5 Ultra, AMD Gorgon Halo, NVIDIA DGX Spark]]) or on **multi-GPU servers** with enough cumulative VRAM.

## ⚙️ Support in vLLM

[[03-stack-logicielle/inference-engines-vllm-ollama|vLLM]] enables it at server startup with `--speculative-config`, a JSON object that names the method, the draft model and the number of tokens proposed at each step (γ); the former `--speculative-model` flag no longer appears in the documentation as of 2026-10-10 [^1].

> [!note] Without a second model: MTP and EAGLE heads
> The draft does not always come from a second model. Prediction heads (MTP, EAGLE) built into the model or shipped alongside it propose the next tokens without loading a second full model (the `27b-mtp` tag of Qwen3.8 on Ollama, `--spec-type draft-mtp` in llama.cpp). Measurements and settings: [[01-fondations/memory-bandwidth#🚀 Going beyond the bound: speculative decoding|Going beyond the bound: speculative decoding]].

## 💡 Why it matters for on-prem AI

For a sovereign stack with a single 70B model in service, speculative decoding can reduce the generation time perceived by users (inter-token latency) without changing hardware — provided you have the memory capacity for the second model. It does not improve [[00-lexique/ttft|TTFT]], which depends on prefill, and may even lengthen it slightly.

## ⚠️ Common pitfalls

- **Do not load the same model twice.** With a draft model, it must be a *different*, smaller model aligned with the target (MTP or EAGLE heads do not have this constraint).
- **Does not improve total throughput (multi-user).** The gain is on **per-request latency**. Under heavy concurrent load, [[00-lexique/pagedattention|PagedAttention]] and continuous batching remain priorities.
- **Incompatible with some quantization modes.** Very aggressive quantizations (Q2) can degrade acceptance rate and cancel the benefit.
- **Gain figures: highly variable.** Do not cite a speed multiplier without specifying the model, draft model, measured acceptance rate, and batch size.

## 📚 To understand in depth

1. [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ Inference Engines — vLLM]] *( `--speculative-config` parameter, configuration)*
2. [[02-materiel/apu-and-unified-memory|🧠 APU & Unified Memory]] *(hardware prerequisite: 128 GB+)*
3. [[01-fondations/kv-cache-and-context|💾 KV Cache & Context]] *(understanding why autoregressivity is the bottleneck)*

## 🔗 See also

- [[00-lexique/inference|Inference]]
- [[00-lexique/tokens-per-second|Tokens per second]]
- [[00-lexique/ttft|TTFT]]
- [[00-lexique/pagedattention|PagedAttention]]
- [[00-lexique/ai-glossary|📖 AI Glossary]]

## 📚 Sources

[^1]: vLLM Project, *Speculative Decoding* — official documentation, accessed 2026-10-10. <https://docs.vllm.ai/en/stable/features/speculative_decoding/>

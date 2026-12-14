---
title: "vLLM"
description: "Open-source high-throughput LLM inference engine for NVIDIA/AMD GPUs, multi-user production standard."
aliases:
  - Virtual Large Language Model
tags:
  - lexique
  - stack
sidebar:
  order: 63
last_modified: "2026-12-14"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
---

## 📝 Short definition

Open-source inference engine (Python/C++) designed to serve [[00-lexique/llm|LLMs]] at **high throughput** on dedicated GPUs, with advanced [[00-lexique/kv-cache|KV Cache]] management and concurrent requests[^1].

## 📖 Detailed definition

[vLLM](https://github.com/vllm-project/vllm) has become the on-premise reference for **multi-user** inference on servers with NVIDIA (CUDA) or AMD (ROCm) GPUs. Unlike workstation-oriented tools, vLLM targets **production**: OpenAI-compatible API, continuous batching, tensor parallelism, and FP8 (`fp8_per_tensor` shortcut since 0.31) / AWQ / GPTQ quantization for recent architectures[^5].

Its signature mechanism is the **paged** KV Cache management popularized by [[00-lexique/pagedattention|PagedAttention]]: the cache is split into reusable, hashed blocks (prefix caching enabled by default), reducing memory fragmentation and enabling many simultaneous requests without saturating [[00-lexique/vram|VRAM]][^2][^3].

## 💡 Why it matters for on-prem AI

- **Scenario D** in this vault (multi-GPU datacenter), and Scenario B in its NVIDIA GPU rack server variant (see [[02-materiel/gpu-rack-servers|GPU rack servers]]); the Mac / APU appliances of Scenario B (MLX, llama.cpp, SGLang ROCm) and the Mac cluster of Scenario C (MLX / Exo) do not rely on vLLM.
- Natural alternative to a cloud API when internal request volume justifies hardware amortization.
- Anchor point for [[06-mise-en-oeuvre/configure-vllm-multi-gpu|configuring vLLM multi-GPU]] and [[06-mise-en-oeuvre/migrate-ollama-to-vllm|migrating from Ollama]].

## ⚠️ Common pitfalls

- Deploying vLLM on a machine without a dedicated GPU or with massive RAM offloading: that is **not** its use case (prefer [[00-lexique/ollama|Ollama]] / llama.cpp).
- Comparing vLLM and [[00-lexique/ollama|Ollama]] on a single sequential request: vLLM's advantage appears under **concurrency**.
- Forgetting VRAM sizing: model + concurrent KV Cache must fit in available GPU memory.
- Believing vLLM does not reuse prefixes: Automatic Prefix Caching is **enabled by default**[^3]; on **agentic** workloads with highly shared prefixes, still evaluate [[00-lexique/sglang|SGLang]] in parallel (RadixAttention, finer-grained sharing).
- Exposing the server with `--api-key` alone: it does not cover all routes — a reverse proxy is mandatory (see [[06-mise-en-oeuvre/local-inference-security|Local inference security]]).
- Staying on a version earlier than 0.35.0 (8 December 2026): several remote code executions and denials of service were fixed between 0.28 and 0.35 (details: [[06-mise-en-oeuvre/local-inference-security|Local inference security]]); the wheels only target CUDA 13 since 0.33 (CUDA 13.2 by default since 0.35, December 2026), 0.34 removes Model Runner V1 (`VLLM_USE_V2_MODEL_RUNNER=0` makes startup fail) and ROCm builds move to ROCm 10.1 with 0.35: read the "Before you upgrade" section of the release notes before migrating[^5].

## 📚 To go deeper

1. [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ Inference engines]] — vLLM, Ollama, TensorRT-LLM, SGLang comparison
2. [[00-lexique/pagedattention|PagedAttention]] — vLLM's key memory optimization
3. [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]] — hardening API in production

## 🔗 See also

- [[00-lexique/ollama|Ollama]]
- [[00-lexique/pagedattention|PagedAttention]]
- [[00-lexique/tensor-parallelism|Tensor Parallelism]]
- [[00-lexique/sglang|SGLang]]
- [[00-lexique/ai-glossary|📖 AI Glossary]]

[^1]: vLLM Project, official repository. <https://github.com/vllm-project/vllm>
[^2]: Kwon et al., *Efficient Memory Management for Large Language Model Serving with PagedAttention* (SOSP 2023). <https://arxiv.org/abs/2309.06180>
[^3]: vLLM Project, *Automatic Prefix Caching*, accessed 2026-10-10. <https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/>
[^5]: vLLM Project, *Release v0.31.0*, 5 October 2026 · *Release v0.28.0*, 26 August 2026 · *Release v0.33.0*, 2 November 2026 · *Release v0.34.0* ("Before you upgrade": Model Runner V1 removed), 16 November 2026 · advisory *GHSA-xgh8-qwjh-q853*, 18 November 2026 · *Release v0.35.0* (CUDA 13.2.1 by default, ROCm 10.1; fixes about ten security advisories published the same day, including *GHSA-6gwm-4grm-wq99*), 8 December 2026. <https://github.com/vllm-project/vllm/releases/tag/v0.31.0> · <https://github.com/vllm-project/vllm/releases/tag/v0.28.0> · <https://github.com/vllm-project/vllm/releases/tag/v0.33.0rc3> · <https://github.com/vllm-project/vllm/releases/tag/v0.34.0> · <https://github.com/vllm-project/vllm/security/advisories/GHSA-xgh8-qwjh-q853> · <https://github.com/vllm-project/vllm/releases/tag/v0.35.0> · <https://github.com/vllm-project/vllm/security/advisories/GHSA-6gwm-4grm-wq99>

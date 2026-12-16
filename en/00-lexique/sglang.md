---
title: "⚡ SGLang"
description: "Open-source LLM inference and serving framework, an alternative to vLLM for agentic workloads and structured outputs."
aliases:
  - Structured Generation Language
tags:
  - lexique
  - stack
sidebar:
  order: 62
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
---

## 📝 Short definition

Open-source LLM inference and serving framework, originating at UC Berkeley and hosted by LMSYS (a non-profit open-source organization), released in December 2023[^1]. In 2026, it is a credible alternative to vLLM for agentic workloads and applications requiring reliable structured outputs.

## 📖 Detailed definition

SGLang (*Structured Generation Language*) is an inference engine designed for workloads where the LLM calls tools in a loop, shares a long common context across requests, or must produce valid JSON at full speed. Two mechanisms distinguish it from throughput-oriented engines.

### RadixAttention

[[00-lexique/radixattention|RadixAttention]] organizes the [[00-lexique/kv-cache|KV Cache]] as a prefix tree: a long prefix shared by several requests (system prompt, RAG context, tool schema) is computed only once, which reduces [[00-lexique/ttft|TTFT]] in agentic loops[^2].

### Structured JSON generation

SGLang can constrain the model to produce JSON conforming to a given schema, at full generation speed, without the quality or throughput degradation typical of naive *constrained decoding* (token-by-token rejection, backtracking). This is an asset for backend APIs and integrations where the downstream parser requires a strict format. vLLM offers the same kind of constrained decoding (xgrammar / guidance backends); the difference lies in the integration with the prefix cache and in SGLang's frontend language, not in the existence of the feature[^4].

## 💡 When to prefer SGLang over vLLM

| Context | Recommended choice |
| :-- | :-- |
| Agentic workloads with many tool calls and shared prefixes | **SGLang** |
| Applications requiring reliable JSON outputs (APIs, backend integrations) | **SGLang or vLLM**: both constrain the output to the schema[^4] |
| Pure throughput benchmarks under heavy concurrency | **vLLM** |
| Older NVIDIA drivers (CUDA 12) | Neither in an up-to-date version: vLLM is CUDA 13 only since 0.33 (November 2026), SGLang since 0.5.20 (September 2026)[^3] |

vLLM remains the reference for maximum throughput (CUDA 13 only since 0.33, like SGLang); SGLang now officially covers NVIDIA (B200 → A100, RTX 30/40/50), AMD Instinct (MI300X → MI355X), Google TPU, Intel and Apple Silicon (Metal/MLX), with maturity varying by platform[^3]. SGLang excels where first-response latency and structured output reliability matter more than raw throughput.

## ⚠️ Common pitfalls

- Comparing SGLang and vLLM only on tokens/s benchmarks ignores RadixAttention's advantage in agentic loops.
- Assuming constrained JSON generation eliminates the need to validate the schema on the application side — a downstream validator remains recommended.
- Deploying SGLang without measuring actual [[00-lexique/ttft|TTFT]] on your business prefixes: the gain depends heavily on context sharing rate.
- Staying on a version earlier than 0.5.21: up to 0.5.20, two routes that receive weights allow code execution on the server (CVE-2026-15969, critical, advisory of 14 December 2026)[^5]. Details: [[06-mise-en-oeuvre/local-inference-security|Local inference security]].

## 📚 Go deeper

1. [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ Inference Engines]] — vLLM, Ollama and alternatives comparison
2. [[00-lexique/radixattention|RadixAttention]] — prefix cache mechanism
3. [[00-lexique/pagedattention|PagedAttention]] — complementary memory optimization (vLLM)

## 🔗 See also

- [[00-lexique/radixattention|RadixAttention]]
- [[00-lexique/pagedattention|PagedAttention]]
- [[00-lexique/kv-cache|KV Cache]]
- [[00-lexique/ttft|TTFT]]
- [[00-lexique/ai-glossary|📖 AI Glossary]]

[^1]: SGLang — official GitHub repository. <https://github.com/sgl-project/sglang> ; L. Zheng et al., *SGLang: Efficient Execution of Structured Language Model Programs* (arXiv:2312.07104; dated 12 December 2023). <https://arxiv.org/abs/2312.07104>
[^2]: LMSys, *Fast and Expressive LLM Inference with RadixAttention*, January 2024. <https://lmsys.org/blog/2024-01-17-sglang/>
[^3]: SGLang Project, README, accessed 2026-10-10 · *Release v0.5.20*, 18 September 2026 · vLLM Project, *Release v0.33.0* (CUDA 13.0 only wheels and images), 2 November 2026. <https://github.com/sgl-project/sglang> · <https://github.com/sgl-project/sglang/releases/tag/v0.5.20> · <https://github.com/vllm-project/vllm/releases/tag/v0.33.0rc3>
[^4]: vLLM Project, *Structured Outputs*, accessed 2026-10-10. <https://docs.vllm.ai/en/stable/features/structured_outputs/>
[^5]: SGLang Project, advisory *GHSA-fpcf-r8v9-57v9* / CVE-2026-15969, 2026-12-14. <https://github.com/sgl-project/sglang/security/advisories/GHSA-fpcf-r8v9-57v9>

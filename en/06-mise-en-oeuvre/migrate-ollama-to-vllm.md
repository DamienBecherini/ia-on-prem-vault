---
title: "🔄 Migrate from Ollama to vLLM"
description: When and how to move from Ollama to vLLM without breaking existing clients — API compatibility, model conversion, cutover strategy, and rollback plan.
sidebar:
  order: 7
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: true
---

> [!tip] In brief
> Migrating from Ollama to vLLM usually does not require changing clients — both expose an OpenAI-compatible API. The real effort is converting GGUF models to native HuggingFace formats and re-qualifying performance.

---

## When to migrate?

Ollama remains the best choice for solo development and small teams. Migration to vLLM is justified when:

| Signal | Indicative threshold |
| :-- | :-- |
| Simultaneous users | several concurrent requests on the same model (Ollama handles only one at a time by default, `OLLAMA_NUM_PARALLEL=1`, except for models served by MLX on Mac)[^7] |
| p95 latency | > 10 s for an 8B model |
| Target throughput | > 50 tok/s aggregate |
| Concurrent requests | > 20/min at peak |
| Defined SLA | TTFT < 2 s guaranteed |

> [!note] Simple rule
> If responses slow down markedly when several people work at the same time, that is the signal. Measure it by response times, on your reverse proxy, and by 503 errors: Ollama returns them when its queue is full (512 requests by default)[^7]. `ollama ps` only shows the loaded models, not the queue. vLLM handles concurrency via **Continuous Batching** (PagedAttention)[^1], which Ollama does not do natively.

---

## API compatibility — what changes, what does not

Both services expose an OpenAI-compatible API on `/v1/`. In most cases, **only the base URL changes**.

### What stays the same

The code of a client written with the OpenAI SDK: only its base URL and its key change, the key being ignored by Ollama and checked by vLLM.

### What changes

| Feature | Ollama | vLLM |
| :-- | :-- | :-- |
| Default port | 11434 | 8000 |
| Authentication | None (key ignored) | `--api-key` (does not cover all routes: reverse proxy mandatory, see [[06-mise-en-oeuvre/local-inference-security\|Security]]) |
| Model format | GGUF (native) | HuggingFace safetensors, AWQ, GPTQ |
| Pull model endpoint | `POST /api/pull` | Not supported (pre-load) |
| Generate endpoint (legacy) | `POST /api/generate` | Not supported (use `/v1/`) |
| Stream | Supported (OpenAI wire format since 0.32.6)[^15] | Supported |
| Embeddings | `POST /api/embed` (native, `input` field)[^14] or `POST /v1/embeddings` | `POST /v1/embeddings` |
| Responses API | `POST /v1/responses` (since 0.13.3, stateless variant) | `POST /v1/responses` |

If your clients were written before August 2026 against Ollama's streaming, revalidate them in phase 2: 0.32.6 (August 4, 2026) aligned the chunk format with OpenAI (`role` on the first chunk only, `finish_reason` on its own chunk, usage via `stream_options.include_usage`) and truncated responses now return `finish_reason: "length"`[^15].

> [!warning] Clients using `/api/generate` or `/api/pull`
> If your scripts call native Ollama endpoints (`/api/generate`, `/api/pull`, `/api/tags`), they must be adapted. Endpoints `/v1/chat/completions`, `/v1/completions`, and `/v1/embeddings` are compatible without changes[^2].

---

## Model names

Ollama uses its own names (`llama3.2`, `qwen2.5:14b`). vLLM uses HuggingFace identifiers (`meta-llama/Llama-3.2-3B-Instruct`), but you can set an alias with `--served-model-name` to keep compatibility: the client still sends `llama3.1`.

---

## Converting GGUF models

vLLM can load a GGUF (`vllm-gguf-plugin` plugin), but as of Q4 2026 the project describes this support as "highly experimental and under-optimized": it is suitable for validating a model, not for production[^5]. Three options, in order of preference:

### Option A — Download native HuggingFace weights (recommended)

Most Ollama models have an official Hugging Face equivalent, under their publisher's name (`qwen2.5:14b` → `Qwen/Qwen2.5-14B-Instruct`). The generation that Ollama ≥ 0.32 (July 2026) flags as "legacy" at `ollama launch` (CodeLlama, Qwen2.5, Llama 3.x, Mistral, base DeepSeek-R1) is found this way, as is the current library as of Q4 2026 (`qwen3.5` / `qwen3.6`, `gemma4`, `qwen3-coder`)[^9]. The download goes through the `hf` command, which replaces `huggingface-cli`, with a Hugging Face token for gated models[^10].

Target **safetensors** repositories exclusively: never accept `.bin` / pickle weights, even "scanned" ones — malicious pickle loads evade model scanners (ShadowPickle, July 2026)[^11].

### Option B — Use a pre-quantized AWQ version

For heavy models (70B+), AWQ versions are lighter and natively handled by vLLM[^3].

### Option C — Convert GGUF to safetensors (advanced)

If you have a custom GGUF model (fine-tuned, merged), conversion is possible via the Transformers GGUF loader (`llama.cpp` only does the reverse direction, HF → GGUF, with `convert_hf_to_gguf.py`)[^6].

The loader dequantizes Llama, Mistral, Qwen2, Phi3, etc.; check the list of supported architectures in the Transformers documentation[^6].

> [!warning] Quantization loss
> GGUF → safetensors conversion dequantizes the model (back to bf16). To re-quantize to AWQ, use [llm-compressor](https://github.com/vllm-project/llm-compressor) — the vLLM project took over AutoAWQ, archived in May 2025[^3]. This process needs VRAM and time (several hours on a 70B).

---

## Zero-downtime cutover strategy

1. **Parallel deployment.** Run vLLM on another port, alongside Ollama. Do not touch clients yet.
2. **Qualification.** Compare results on your real prompts[^4]; `vllm bench serve` additionally measures throughput and TTFT under load.
3. **Cutover via reverse proxy.** Change only the backend in the reverse proxy configuration (Caddy or Nginx), hot-reloaded, not the clients.
4. **Stop Ollama**, after 48 hours with no reported issues. Stop it without uninstalling it: the GGUF files remain on disk.

---

## Rollback plan

Restart Ollama, point the reverse proxy back to it, check `/v1/models`. Full rollback takes < 2 minutes if Ollama was only stopped (not uninstalled).

> [!note] Ollama ≥ 0.40
> If you updated Ollama during the migration, its models may have been rewritten to the new format on first launch (Ollama 0.40.2, October 2026; backups kept on disk); rolling back to a version < 0.40 forces you to re-pull the models[^12]. Pin the Ollama version during the cutover window.

---

## Before the cutover

Four conditions: vLLM ≥ 0.35.0 with `trust_remote_code` disabled, token authentication tested on the clients, [[06-mise-en-oeuvre/monitoring-inference-stack|monitoring]] active, and the rollback tried once. The minimum version is not a detail: vLLM fixed several remote code executions and denials of service in 2026; full hardening is described in [[06-mise-en-oeuvre/configure-vllm-multi-gpu|Configure vLLM multi-GPU]] and [[06-mise-en-oeuvre/local-inference-security|Local inference security]].

---

## See also

- [[06-mise-en-oeuvre/getting-started-with-ollama|🚀 Getting started with Ollama]] — if you roll back or test in parallel

---

## Sources and references

[^1]: vLLM Project, *vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention*, 20 June 2023, verified 2026-10-10. <https://vllm.ai/blog/2023-06-20-vllm>
[^2]: vLLM Project, *Online Serving — OpenAI-Compatible Server*, accessed 2026-10-10 · Ollama, *OpenAI compatibility*, accessed 2026-10-10. <https://docs.vllm.ai/en/stable/serving/online_serving/> · <https://docs.ollama.com/api/openai-compatibility>
[^3]: vLLM Project, *Quantization — AWQ*, accessed 2026-10-10 · casper-hansen, *AutoAWQ* (2025-05-11). <https://docs.vllm.ai/en/stable/features/quantization/auto_awq/> · <https://github.com/casper-hansen/AutoAWQ>
[^4]: vLLM Project, *Benchmarking*, accessed 2026-10-10. <https://docs.vllm.ai/en/stable/benchmarking/>
[^5]: vLLM Project, *Quantization — GGUF*, accessed 2026-10-09. <https://docs.vllm.ai/en/stable/features/quantization/gguf/>
[^6]: Hugging Face, *Transformers — GGUF*, accessed 2026-10-09. <https://huggingface.co/docs/transformers/gguf>
[^7]: Ollama, *FAQ — How does Ollama handle concurrent requests?*, accessed 2026-12-05. <https://docs.ollama.com/faq>
[^9]: Ollama, *Release v0.32.0*, 11 July 2026 · Ollama, *Library*, accessed 2026-10-10. <https://github.com/ollama/ollama/releases/tag/v0.32.0> · <https://ollama.com/library>
[^10]: Hugging Face, *Command Line Interface (CLI)*, accessed 2026-10-10. <https://huggingface.co/docs/huggingface_hub/guides/cli>
[^11]: *ShadowPickle: Evading Machine Learning Model Scanners via Stealthy Pickle Deserialization Attacks* (arXiv:2607.17503), July 2026. <https://arxiv.org/abs/2607.17503>
[^12]: Ollama, *Release v0.40.2*, 8 October 2026. <https://github.com/ollama/ollama/releases/tag/v0.40.2>
[^14]: Ollama, *API — Generate embeddings*, accessed 2026-10-10. <https://docs.ollama.com/api/embed>
[^15]: Ollama, *Release v0.32.6*, August 4, 2026. <https://github.com/ollama/ollama/releases/tag/v0.32.6>

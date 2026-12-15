---
title: "🚀 Getting started with Ollama"
description: What you need to know to get started with Ollama — prerequisites, model sizes, API, context and concurrency settings, network exposure.
sidebar:
  order: 3
last_modified: "2026-12-15"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

> [!tip] In brief
> Ollama is the fastest way to run an LLM locally. This page covers the prerequisites, your first model, the OpenAI-compatible API, and the settings that matter. Allow 15 minutes to have an 8B model answering your first requests.

---

## Prerequisites

- **macOS** (Apple Silicon recommended — since Ollama 0.40, October 2026, compatible architectures run on Apple's MLX engine by default[^3]) or **Linux** (NVIDIA or AMD GPU, or CPU only)
- Windows: supported via WSL2 or native installer — GPU performance requires CUDA or ROCm drivers
- At least 8 GB RAM (16+ recommended for a comfortable 7B/8B)
- Disk space: 5–50 GB depending on the downloaded model

> [!note] Which hardware for which model?
> See [[03-stack-logicielle/choose-your-model|🗺️ Choose your model]] and [[01-fondations/quantization-4bit-8bit|Quantization]] to estimate VRAM/RAM footprint before downloading.

---

## Installation

A script on macOS and Linux, an installer on Windows ([ollama.com/download](https://ollama.com/download)): in both cases, Ollama installs as a service that starts with the machine.

> [!note] `ollama` with no argument
> Since version 0.32 (July 2026), simply typing `ollama` launches an interactive coding agent that defaults to a *cloud* model (`glm-5.2:cloud`); since 0.34.2 (September 2026), a first-run screen offers to sign in or "continue locally". Choose **continue locally**: local inference requires no account, and `ollama run <model>` remains the command to use in this guide. The same version 0.32 shows a "legacy model" warning when launching CodeLlama, Qwen2.5, Llama 3.x, Mistral or base DeepSeek-R1[^4].

---

## First model

`ollama run <model>` downloads the model on first run from [ollama.com/library](https://ollama.com/library), then uses the local cache. Sizes read from the registry on 2026-10-09[^1]:

| Model | Size |
| :-- | :-- |
| `llama3.2` (3B, very light) | ~2 GB |
| `phi4-mini` (quick test) | ~2.5 GB |
| `qwen3.5:9b` (small recent model) | ~6.5 GB (Q4_K_M) |
| `qwen3-coder:30b` (code) | ~18.6 GB |
| `qwen3.6:35b` | ~22.6 GB |

`qwen2.5-coder:14b` (~9 GB) is still available but is flagged as legacy by Ollama ≥ 0.32.

Per-platform log locations are described in Ollama's troubleshooting page (there is no `ollama logs` subcommand)[^2].

Since Ollama 0.40.2 (October 2026), models downloaded with an earlier version are rewritten in the background on first launch (originals kept as backups); rolling back to a version < 0.40 forces you to re-pull the models — on an appliance, pin the Ollama version[^5].

---

## OpenAI-compatible API

Ollama exposes a REST API on `http://localhost:11434` compatible with the OpenAI format. Any library that uses the OpenAI API works without changes by switching the base URL.

Two families of endpoints: the native API (`/api/generate`) and the OpenAI format (`/v1/chat/completions`). Ollama does not check the API key: the OpenAI SDK requires one, any value will do.

---

## Useful settings

### Longer context

By default, Ollama (server included) picks the window based on VRAM: 4,096 tokens under 24 GiB, 32k between 24 and 48 GiB, 256k from 48 GiB upwards; `OLLAMA_CONTEXT_LENGTH` sets a different value for the whole server, and Ollama recommends at least 64,000 tokens for agents and coding tools[^6]. The window can also be set per request (`num_ctx` option) or, persistently for a model, in a Modelfile (`PARAMETER num_ctx`).

> [!warning] VRAM and context
> Doubling the context window can double the footprint of the [[00-lexique/kv-cache|KV Cache]]. Check that your VRAM/RAM can handle it before extending to 32K or 128K. See [[01-fondations/kv-cache-and-context|KV Cache & Context]].

### Concurrent requests

By default, each model handles only one request at a time (`OLLAMA_NUM_PARALLEL=1`): the second one waits in the queue. On Mac, for models served by MLX, Ollama itself picks a conservative value based on available memory. Raising this value multiplies the memory reserved for context (parallelism × `OLLAMA_CONTEXT_LENGTH`); `OLLAMA_MAX_LOADED_MODELS` (3 × number of GPUs by default) caps the number of models loaded simultaneously[^6]. For several regular users, see [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ Inference engines]].

### Temperature and generation parameters

`temperature` sets how much randomness the model uses (0 = deterministic answers, 1 = more creative) and `num_predict` the maximum number of tokens generated; both are passed in the `options` field of the request.

### Expose Ollama on the local network

By default, Ollama listens only on `localhost`. The `OLLAMA_HOST=0.0.0.0` variable makes it reachable from other machines.

> [!warning] Network security
> Without authentication, anyone on your network can query the model. In production, place a reverse proxy (nginx, Caddy) with basic auth or a token in front of Ollama, or use [[00-lexique/litellm|LiteLLM]] as a gateway.

> [!warning] Updates
> Ollama fixes vulnerabilities without always detailing them in its release notes: keep it up to date (≥ 0.34.2 at a minimum as of Q4 2026). 0.31.2 closes CVE-2026-102697 (execution of additional commands via agent mode through prompt injection, CVSS 7.8)[^7]; the redirect validation that answers CVE-2026-85180 (SSRF on `ollama pull`, from 0.30.0 to 0.33.2, CVSS 8.7) arrives with 0.34.2[^8]; minimum versions and details of the advisories: [[06-mise-en-oeuvre/local-inference-security|🔒 Local inference security]].

---

## Check performance

Published generation throughputs, **read on 15 December 2026**. Each figure comes from a single machine, with one request at a time:

| Hardware | Small model (7B in Q4, 3.8 GB) | Large model (70B in Q4, 42.5 GB) |
| :-- | :-- | :-- |
| RTX 5090 (32 GB) | 290 tok/s[^9] | Does not fit on the card |
| RTX 4090 (24 GB) | 186 tok/s[^9] | Does not fit on the card |
| RTX 3060 (12 GB) | 76 tok/s[^9] | Does not fit on the card |
| Mac M5 Ultra (80-core GPU) | 179 tok/s[^10] | No measurement found |
| Mac M5 Max (40-core GPU) | 120 tok/s[^10] | No measurement found |
| Mac M3 Ultra (80-core GPU) | 92 tok/s[^10] | 14 tok/s[^12] |
| Mac M4 Pro (20-core GPU) | 51 tok/s[^10] | Does not fit in 48 GB (~36 GB allocatable to the GPU by default) |
| NVIDIA DGX Spark (128 GB) | 57 tok/s[^9] | 4.7 tok/s[^12] |
| AMD Ryzen AI Max+ 395 (128 GB) | 50 tok/s[^11] | 5.0 tok/s[^12] |
| CPU only (Ryzen 9 7950X) | 11 tok/s[^13] | No measurement found |

A small model answers quickly on all these machines, except on the CPU alone. The dense 70B stays slow everywhere it was measured, apart from the Mac Ultra; a recent [[00-lexique/moe|MoE]] is often a better choice ([[03-stack-logicielle/choose-your-model|🗺️ Choose your local model]]).

- **The test.** `llama-bench`, llama.cpp's measurement tool, has Llama 2 7B (Llama 3.1 8B for the CPU only) and Llama 3.1 70B generate 128 tokens. The models are old, but the same from one machine to the next: these figures compare machines, they do not predict the throughput of your model.
- **The Mac M3 and M4** were measured with a November 2023 version of llama.cpp, imposed by the protocol of the time: a current version may give a different result.
- **Ollama on Mac** uses MLX by default since 0.40. On an M5 Ultra, Qwen3.8-27B in 4-bit generates 55 tok/s with MLX, against 48 with llama.cpp[^14].

For your own machine, compute the throughput from the `eval_count` and `eval_duration` fields of the responses, and follow the protocol in [[06-mise-en-oeuvre/evaluate-local-model|🧪 Evaluate a local model]]. The link between throughput and memory is explained in [[01-fondations/memory-bandwidth|🏎️ Memory Bandwidth]].
---

## Next steps

- **Choose the right model for your task** → [[03-stack-logicielle/choose-your-model|🗺️ Choose your local model]]
- **Move to multi-user production** → [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ vLLM in production]]
- **Evaluate quality** → [[06-mise-en-oeuvre/evaluate-local-model|🧪 Evaluate a local model]]
- **Connect an agent or RAG** → [[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]]

---

## Sources and references

[^1]: Ollama, *Library* and `registry.ollama.ai` registry, accessed 2026-10-09. <https://ollama.com/library>
[^2]: Ollama, *Troubleshooting*, accessed 2026-10-09 · `ollama/ollama` repository, `cmd/cmd.go` (subcommand list, no `logs`). <https://docs.ollama.com/troubleshooting> · <https://github.com/ollama/ollama>
[^3]: Ollama, *Release v0.40.0*, October 2026. <https://github.com/ollama/ollama/releases/tag/v0.40.0>
[^4]: Ollama, *Release v0.32.0*, 11 July 2026 · Ollama, *Release v0.34.2*, 15 September 2026. <https://github.com/ollama/ollama/releases/tag/v0.32.0> · <https://github.com/ollama/ollama/releases/tag/v0.34.2>
[^5]: Ollama, *Release v0.40.2*, 8 October 2026. <https://github.com/ollama/ollama/releases/tag/v0.40.2>
[^6]: Ollama, *Context length* and source code `envconfig/config.go`; *FAQ*, accessed 2026-12-05. <https://docs.ollama.com/context-length> · <https://github.com/ollama/ollama/blob/main/envconfig/config.go> · <https://docs.ollama.com/faq>
[^7]: MITRE, *CVE-2026-102697*, published 2026-09-29 · Ollama, *Release v0.31.2*, 6 July 2026. <https://cveawg.mitre.org/api/cve/CVE-2026-102697> · <https://github.com/ollama/ollama/releases/tag/v0.31.2>
[^8]: VulnCheck, *Ollama 0.30.0 through 0.33.2 SSRF via Cross-Host Tensor Blob Redirect* (CVE-2026-85180), 2026-09-03 · Ollama, *PR #18512 "x/transfer, server: tighten redirect handling for registry requests"* (commit of 2026-09-17). <https://www.vulncheck.com/advisories/ollama-0.30.0-through-0.33.2-ssrf-via-cross-host-tensor-blob-redirect> · <https://github.com/ollama/ollama/pull/18512>
[^9]: ggml-org, *Performance of llama.cpp on Nvidia CUDA* ("no FA" table, tg128 column), version of 2026-09-06. <https://github.com/ggml-org/llama.cpp/discussions/15013>
[^10]: ggml-org, *Performance of llama.cpp on Apple Silicon M-series* ("Q4_0 TG" column), version of 2026-11-24. <https://github.com/ggml-org/llama.cpp/discussions/4167>
[^11]: ggml-org, *Performance of llama.cpp on AMD ROCm (HIP)* ("no FA" table, tg128 column), version of 2025-12-07. <https://github.com/ggml-org/llama.cpp/discussions/15021>
[^12]: J. Geerling, *AI Benchmarks*, section "Llama 3.1:70b" (Q4_K_M, 39.59 GiB), version of 2026-09-22. <https://github.com/geerlingguy/ai-benchmarks>
[^13]: I. Kawrakow, *Latest CPU performance comparison with llama.cpp* ("8B Q4_0", tg128, llama.cpp column), 2024-12-24. <https://github.com/ikawrakow/ik_llama.cpp/discussions/164>
[^14]: tristanbes, *m5-ultra-llm-bench* (Qwen3.8 27B, 512-token prompt), measured on 2026-10-23. <https://huggingface.co/datasets/tristanbes/m5-ultra-llm-bench>

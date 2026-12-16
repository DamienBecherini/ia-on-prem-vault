---
title: "⚙️ Configure vLLM for multi-GPU production"
description: Tensor parallelism, multi-node deployment with Ray and critical production parameters for vLLM on NVIDIA GPUs.
sidebar:
  order: 5
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

> [!tip] In brief
> vLLM turns a GPU server into a high-performance inference API. This page covers single- and multi-GPU configuration choices, multi-node deployment via Ray and critical production parameters.

> [!info] Prerequisites
> This guide assumes NVIDIA GPUs (compute capability ≥ 7.5) with a **CUDA 13.2**-compatible driver — the default target of vLLM wheels and images since 0.35 (December 2026); since 0.33 (November 2026), vLLM no longer publishes CUDA 12.9 variants — and **Python 3.11 to 3.14**[^1][^9]. For Apple Silicon or AMD ROCm, installation steps differ — see the [official vLLM documentation](https://docs.vllm.ai/en/stable/getting_started/installation/gpu/).

---

## 1. Installation

vLLM is installed with `pip` (Python 3.11 to 3.14; the default wheel targets CUDA 13.2 since vLLM 0.35, with no CUDA 12 variant since 0.33) or with Docker, recommended in production: the official `vllm/vllm-openai` image (Python 3.14 by default since 0.35) avoids CUDA dependency conflicts[^1][^9].

---

## 2. Single-GPU configuration

### Essential parameters

Four parameters decide the behavior of a single-GPU server:

- `--max-model-len`: maximum context window, which bounds the KV Cache;
- `--max-num-seqs`: requests processed at the same time (continuous batching);
- `--gpu-memory-utilization`: fraction of VRAM allocated to vLLM (1.0 by default since 0.34, see below);
- `--served-model-name`: model alias in the API, which avoids exposing the Hugging Face path.

**Critical parameter — `gpu-memory-utilization`:**
vLLM reserves the indicated fraction of VRAM for the whole engine (weights, activations and KV Cache). Since 0.34, the extensible KV cache is enabled by default: vLLM measures free memory after CUDA graph capture, and `gpu-memory-utilization` defaults to 1.0 (previously 0.92). On a dedicated GPU, no longer set a value: an explicit value such as 0.92 now yields a smaller cache. The trade-off announced in the 0.34 release notes: under high concurrency, this larger cache increases throughput and reduces TTFT, but per-output-token latency (TPOT) can rise by 6 to 18% on some models (H200, concurrency 128). If your SLA covers generation speed, compare `vllm:inter_token_latency_seconds` before and after the upgrade. If the increase is confirmed, go back to `--gpu-memory-utilization 0.9` or pass `--no-enable-extensible-kv-cache`[^16]. Set a value (0.85-0.9) only if other processes share the GPU or memory (DGX Spark); `--no-enable-extensible-kv-cache` restores the previous sizing[^2][^16].

> [!warning] Exceeding `max-model-len` → HTTP 400, not silent truncation
> If a client sends a prompt + history that exceeds `--max-model-len`, vLLM **rejects the request** with `HTTP 400 Bad Request: prompt is too long (X tokens > Y max)`. It does **not** truncate text automatically.
>
> **Solutions:**
> - **LiteLLM gateway**: with `enable_pre_call_checks: true` and `context_window_fallbacks`, a request that is too long goes to a model with a larger context. To shorten the history, `trim_messages` is a function of LiteLLM's Python library, to be called in your application: it is not a proxy setting[^17].
> - **Client side**: count tokens before send (`tiktoken` or `transformers.AutoTokenizer`) and show an explicit business message ("Document too long — limit: ~6,000 words").
> - **Response length**: set `max_tokens` in each request, so that long replies do not gradually fill the history. Written in the system prompt, it is only an instruction.

### Quantized models (AWQ / GPTQ / FP8)

vLLM serves checkpoints already quantized in AWQ or GPTQ. Without a pre-quantized checkpoint, `--quantization fp8_per_tensor` quantizes to FP8 at load time (Ada Lovelace, Hopper, Blackwell); since vLLM 0.31, the former name `fp8` redirects to it[^13].

> [!warning] GGUF: experimental only
> vLLM can load a GGUF via the `vllm-gguf-plugin` plugin, but the project describes this support as "highly experimental and under-optimized"[^10]. In production, use native HuggingFace weights (safetensors) or AWQ/GPTQ/FP8 quantization. To convert a model, see [[06-mise-en-oeuvre/migrate-ollama-to-vllm|Ollama → vLLM migration]].

---

## 3. Multi-GPU configuration (Tensor Parallelism)

**Tensor Parallelism** splits weights of the same layer across several GPUs on one server via NVLink or PCIe. It is the recommended mode for models that do not fit on a single card (option `--tensor-parallel-size`)[^3].

**Sizing rule:**
- `tensor-parallel-size` must divide the model's number of attention heads (in practice 1, 2, 4 or 8 for common models)[^3]
- Each GPU needs `model_size / tensor_parallel_size` VRAM
- Interconnect drives efficiency: NVLink >> PCIe (see [[02-materiel/stations-multi-gpu|Multi-GPU stations]])

```mermaid
graph LR
    A[API Request] --> B[vLLM Scheduler]
    B --> C[GPU 0 — 1/4 of the weights of each layer 0-79]
    B --> D[GPU 1 — 1/4 of the weights of each layer 0-79]
    B --> E[GPU 2 — 1/4 of the weights of each layer 0-79]
    B --> F[GPU 3 — 1/4 of the weights of each layer 0-79]
    C & D & E & F -->|all-reduce at each layer (NVLink or PCIe)| G[Response]
```

---

## 4. Multi-node deployment with Ray

To go beyond one server's capacity, vLLM uses **Ray** to distribute the model across machines[^4].

### Network prerequisites

Nodes must see each other on a low-latency network. Ideally RoCE/InfiniBand: the vLLM docs recommend enabling InfiniBand and checking that NCCL does go through it (`NET/IB/GDRDMA`) and not through sockets (`NET/Socket`)[^4]. 25 Gb Ethernet remains usable for Pipeline Parallelism (less bandwidth-demanding than Tensor Parallelism), at the cost of a higher TTFT — the vLLM docs give no numeric threshold, measure on your workload.

### vLLM on the cluster

`vllm serve` is launched on the head node with `--distributed-executor-backend ray`; Tensor Parallelism applies within each node (`--tensor-parallel-size`), Pipeline Parallelism between nodes (`--pipeline-parallel-size`): with 4 GPUs per node and 2 nodes, the first 4 GPUs run early layers, the next 4 run the rest[^4]. The official docs provide a script that starts the cluster in the `vllm/vllm-openai` image (`examples/ray_serving/run_cluster.sh`), and vLLM can also deploy across several nodes without Ray (`--nnodes`, `--node-rank`)[^4]. Since Ray 2.61, a token is required on every node and every client of the cluster: see [[00-lexique/ray|Ray]].

### Prefill / Decode disaggregation

Advanced (experimental) architecture that isolates nodes dedicated to **Prefill** (prompt read, compute-bound) and others to **Decode** (generation, memory-bandwidth-bound)[^5]. The TTFT gain depends on the KV connector and prompt length — the vLLM docs publish no figure: measure it with `vllm bench serve`[^5].

The connectors available as of Q4 2026 are `NixlConnector`, `LMCacheConnectorV1`, `MooncakeConnector`, `OffloadingConnector` (CPU offload) and `MultiConnector`; the feature is documented as "experimental and subject to change"[^5].

> [!note] Stability
> Prefill/Decode disaggregation is available but still actively evolving in 2026. Test in staging before any production deployment. On the security side, use vLLM ≥ 0.35.0 with a KV connector (see [[06-mise-en-oeuvre/local-inference-security|Sécurité de l'inférence locale]]).

---

## 5. Production configuration — advanced parameters

### API authentication

The token is given with the `--api-key` option or the `VLLM_API_KEY` environment variable. Prefer the variable to the option: a command-line option is readable by every user on the machine (`ps`). To keep the token out of the systemd unit as well, see [[06-mise-en-oeuvre/local-inference-security#Where to store tokens|where to store tokens]]. Clients must send `Authorization: Bearer YOUR-TOKEN-TO-REPLACE`. Caution: `--api-key` does not cover all routes: in production, put an authenticating reverse proxy in front of *all* paths (see [[06-mise-en-oeuvre/local-inference-security|Security]]). Since vLLM 0.32.0 (18 October 2026), `--allowed-origins` defaults to `[]` instead of `["*"]` (CVE-2026-115917). A web interface that calls vLLM directly from the browser must declare its origin (`--allowed-origins '["https://chat.interne.example"]'`). Server-side clients (SDKs, curl, LiteLLM) are not affected[^15].

### Limits and timeouts

Request logs are disabled by default (`--enable-log-requests` for debugging)[^8]. `--max-num-seqs` bounds the number of sequences processed per iteration, not the queue (unbounded by default): it is `--max-num-queued-reqs` (vLLM 0.29) that produces the 503, to be sized around `data_parallel_size × max_num_seqs` plus the desired queue depth[^2][^8]. vLLM has no per-request timeout on the engine side: set it in the reverse proxy or on the client side[^8].

### KV Cache optimization — FP8 quantization

On NVIDIA GPUs (CUDA 11.8+) and AMD ROCm, FP8 KV Cache quantization halves its footprint compared to BF16; without calibration, all scales are 1.0 — the docs recommend calibrating with `llm-compressor` and excluding sliding-window layers (`--kv-cache-dtype-skip-layers sliding_window`)[^6]. The option: `--kv-cache-dtype fp8`.

The KV Cache size actually allocated is written in the startup logs ("GPU KV cache size: … tokens"); there is no dedicated flag to display it[^8].

### Automatic Prefix Caching (APC) — essential for RAG and agents

In multi-user or multi-agent setups, several requests often share the same **System Prompt** (500–2000 tokens) or the same RAG document in context. Without APC, vLLM computes and stores that prefix KV Cache **N times** — once per request — wasting VRAM and compute. Since the V1 architecture, APC is enabled by default: there is nothing to do to benefit from it[^7].

To turn it off: `--no-enable-prefix-caching`. For faster hashing: `--prefix-caching-hash-algo xxhash` (`sha256` by default).

**How it works:** vLLM hashes each KV Cache block (size `--block-size`, 64 tokens by default since 0.34 instead of 16; only full blocks are reused, so a short shared prefix may no longer benefit from the cache: compare with `--block-size 16`)[^2]. If a new request starts with the same block sequence as a prior request still in GPU cache, Key/Value vectors are reused directly — without recomputing Prefill[^7].

> [!note] Compatibility
> Check the compatibility matrix of the chosen KV connector (NIXL, LMCache) before combining APC with Prefill/Decode disaggregation (`--kv-transfer-config`); the vLLM documentation states no general incompatibility[^5]. APC is compatible with Tensor Parallelism and FP8 KV Cache quantization[^7].

### System service (Linux)

Run vLLM under a dedicated user, listening on the machine only (`--host 127.0.0.1`), behind the reverse proxy. Two deprecations to know when writing the systemd unit: `python -m vllm.entrypoints.openai.api_server` since vLLM 0.29 (call `vllm serve`)[^8], and, on ROCm, `CUDA_VISIBLE_DEVICES` since vLLM 0.24 (the engine no longer sets this variable itself; use the `device_ids` argument). Nothing changes for NVIDIA[^12].

---

## Next steps

- **Monitoring** → [[06-mise-en-oeuvre/monitoring-inference-stack|📊 Prometheus + Grafana monitoring]]
- **Migration from Ollama** → [[06-mise-en-oeuvre/migrate-ollama-to-vllm|🔄 Migrate from Ollama to vLLM]]
- **Hardening security** → [[06-mise-en-oeuvre/local-inference-security|🔒 Local inference security]]

---

## Sources and references

[^1]: vLLM Project, *Installation — GPU*, accessed 2026-10-09. <https://docs.vllm.ai/en/stable/getting_started/installation/gpu/>
[^2]: vLLM Project, *Engine Arguments*, accessed 2026-10-09. <https://docs.vllm.ai/en/stable/configuration/engine_args/>
[^3]: vLLM Project, *Parallelism and Scaling — Tensor Parallelism*. <https://docs.vllm.ai/en/stable/serving/parallelism_scaling/>
[^4]: vLLM Project, *Parallelism and Scaling — Multi-node deployment*, accessed 2026-10-09. <https://docs.vllm.ai/en/stable/serving/parallelism_scaling/>
[^5]: vLLM Project, *Disaggregated Prefill and Decode*, accessed 2026-10-09. <https://docs.vllm.ai/en/stable/features/disagg_prefill/>
[^6]: vLLM Project, *Quantized KV Cache*, accessed 2026-10-09. <https://docs.vllm.ai/en/stable/features/quantization/quantized_kvcache/>
[^7]: vLLM Project, *Automatic Prefix Caching*, accessed 2026-10-10. <https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/>
[^8]: vLLM Project, *CLI Reference — `vllm serve`*, accessed 2026-10-09 · vLLM Project, *Release v0.29.0* (addition of `--max-num-queued-reqs`), 2026-09-09. <https://docs.vllm.ai/en/stable/cli/serve/> · <https://github.com/vllm-project/vllm/releases/tag/v0.29.0>
[^9]: vLLM Project, *Release v0.28.0*, 2026-08-26 · *Release v0.33.0*, 2026-11-02 · *Release v0.35.0* (CUDA 13.2.1 by default, Docker images on Python 3.14), 2026-12-08. <https://github.com/vllm-project/vllm/releases/tag/v0.28.0> · <https://github.com/vllm-project/vllm/releases/tag/v0.33.0rc3> · <https://github.com/vllm-project/vllm/releases/tag/v0.35.0>
[^10]: vLLM Project, *GGUF*, accessed 2026-10-09. <https://docs.vllm.ai/en/stable/features/quantization/gguf/>
[^12]: vLLM Project, *Release v0.24.0*, 2026-06-29. <https://github.com/vllm-project/vllm/releases/tag/v0.24.0>
[^13]: vLLM Project, *Release v0.31.0*, 2026-10-05. <https://github.com/vllm-project/vllm/releases/tag/v0.31.0>
[^15]: vLLM Project, *Release v0.32.0* (fixes CVE-2026-115917, vLLM ≤ 0.31.x), 18 October 2026. <https://github.com/vllm-project/vllm/releases/tag/v0.32.0> · <https://github.com/vllm-project/vllm/pull/61009>
[^16]: vLLM Project, *Release v0.34.0*, 16 November 2026 · PR #56492 *[Core] Extensible KV cache*. <https://github.com/vllm-project/vllm/releases/tag/v0.34.0> · <https://github.com/vllm-project/vllm/pull/56492>
[^17]: LiteLLM, *Trimming Input Messages*, *Proxy — All settings* and *Fallbacks*, accessed 2026-12-15. <https://docs.litellm.ai/docs/completion/message_trimming> · <https://docs.litellm.ai/docs/proxy/config_settings> · <https://docs.litellm.ai/docs/proxy/reliability>

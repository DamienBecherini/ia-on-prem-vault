---
title: "📊 Monitoring the inference stack"
description: What to monitor on a vLLM or Ollama stack with Prometheus and Grafana — GPU metrics, KV Cache, throughput, alerts and traces.
sidebar:
  order: 6
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: true
---

> [!tip] In brief
> Without monitoring, throughput degradation or GPU OOM goes unnoticed until a user complains. This page says which components to use to monitor a vLLM or Ollama stack, which vLLM and GPU metrics to watch, at which thresholds to alert, and what traces add.

---

## Monitoring architecture

```mermaid
flowchart TD
    subgraph Sources["Metric sources"]
        A["vLLM /metrics"]
        B["nvidia-smi"] --> C["nvidia-dcgm-exporter"]
        D["OS"] --> E["node-exporter"]
    end
    Sources --> P["Prometheus\n(scrape + store)"]
    P --> G["Grafana\n(dashboards + alerts)"]
```

---

## 1. The components

Four containers are enough: **Prometheus** collects and keeps the measurements, **Grafana** displays them and alerts, NVIDIA's **DCGM exporter** publishes those of the graphics cards, **node-exporter** those of the system.

> [!warning] What to lock down
> - **Ports bound to `127.0.0.1`**: Prometheus and the exporters answer without authentication. To open Grafana from another machine, go through an SSH tunnel or through the authenticated reverse proxy described on the [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]] page.
> - **Grafana password kept out of the Compose file**, in a `.env` file, and free sign-up switched off (`GF_USERS_ALLOW_SIGN_UP=false`).
> - **Pinned versions**: a `:latest` image changes without notice, and the `grafana/grafana-oss` one has not moved since June 2026 (13.0.2); the `grafana/grafana` repository carries the current versions (checked on 7 December 2026)[^15].

---

## 2. What Prometheus queries

Four sources: vLLM, the GPU exporter, the system exporter and, for Ollama, the reverse proxy placed in front of it.

vLLM's `/metrics` endpoint is not protected by `--api-key`: expose it only to the Prometheus network. Minimum version: vLLM ≥ 0.35.0 (see [[06-mise-en-oeuvre/local-inference-security|Sécurité de l'inférence locale]]).

> [!note] Ollama vs vLLM
> vLLM natively exposes a Prometheus-compatible `/metrics` endpoint[^1]. Ollama exposes no documented Prometheus `/metrics` as of Q4 2026[^10]: instrument at the reverse proxy level (Caddy natively exposes Prometheus metrics on its admin endpoint; Nginx via `nginx-prometheus-exporter`) or use the `eval_count`, `eval_duration` and `prompt_eval_duration` fields (in nanoseconds) of `/api/generate` and `/api/chat` responses: `eval_count` divided by `eval_duration` gives the throughput. `ollama ps` shows the loaded models and the VRAM used, and generation durations can be read in the service logs; there is no `ollama logs` subcommand[^9]. The community exporters cited in earlier versions of this guide are no longer available (repositories deleted as of 2026-10-09).

---

## 3. vLLM metrics — essentials

vLLM exposes metrics on `GET /metrics`[^1]. Priority metrics to watch:

### Throughput and queues

| Metric | Description | Alert threshold |
| :-- | :-- | :-- |
| `vllm:num_requests_running` | Requests in progress | > 80% of `--max-num-seqs` |
| `vllm:num_requests_waiting` | Queued requests | > 0 for 1 min |
| `rate(vllm:generation_tokens_total[1m])` | Generation throughput in tokens/s (derived from the counter; the V0 gauge `avg_generation_throughput_toks_per_s` is gone)[^1] | < threshold defined by use case |
| `vllm:prompt_tokens_total` | Prompt tokens processed (cumulative) | — (trend) |
| `vllm:generation_tokens_total` | Generated tokens (cumulative) | — (trend) |
| `vllm:request_success_total` | Completed requests | — |

The vLLM documentation names counters without a suffix (`vllm:generation_tokens`, `vllm:num_preemptions`); the Prometheus exposition adds `_total` to them, hence `vllm:generation_tokens_total` in the queries above[^1].

### KV Cache

| Metric | Description | Alert threshold |
| :-- | :-- | :-- |
| `vllm:kv_cache_usage_perc` | Fraction of KV Cache used (1 = 100%) | > 0.90 |
| `vllm:num_preemptions_total` | Preempted requests (KV Cache full) | > 0 regularly |

> [!note] Renamed metric
> `vllm:gpu_cache_usage_perc` and `vllm:cpu_cache_usage_perc` (V0 engine) have disappeared from the reference: the current gauge is `vllm:kv_cache_usage_perc`. Deprecated metrics are hidden one version later and removed two versions later (`--show-hidden-metrics-for-version=X.Y` to show them again temporarily)[^1].

> [!warning] Preemptions
> When the KV Cache is full, the V1 engine no longer swaps to RAM: it **preempts** requests and recomputes their prefix. A steadily growing `vllm:num_preemptions_total` means VRAM is insufficient for the load: reduce `--max-model-len` or `--max-num-seqs`[^2], or add explicit CPU offload (`--kv-transfer-config '{"kv_connector":"OffloadingConnector",…}'`, `vllm:simple_kv_offload_*` metrics)[^1][^8].

### Latencies

| Metric | Description |
| :-- | :-- |
| `vllm:time_to_first_token_seconds` | TTFT distribution per request |
| `vllm:inter_token_latency_seconds` | Latency between two generated tokens (histogram)[^1] |
| `vllm:request_time_per_output_token_seconds` | Average time per output token, per request (replaces `vllm:time_per_output_token_seconds`)[^1] |
| `vllm:e2e_request_latency_seconds` | End-to-end latency |

---

## 4. GPU metrics (DCGM Exporter)

NVIDIA DCGM Exporter exposes detailed GPU metrics[^3]:

| DCGM metric | Description | Alert threshold |
| :-- | :-- | :-- |
| `DCGM_FI_DEV_GPU_UTIL` | GPU utilization (%) | < 10% for > 5 min (waste) |
| `DCGM_FI_DEV_MEM_COPY_UTIL` | Memory bus utilization (%) | > 90% sustained |
| `DCGM_FI_DEV_FB_USED` | VRAM used (MiB) | > 95% of total VRAM (except GPUs served by vLLM ≥ 0.34, which deliberately occupies almost all VRAM: monitor `vllm:kv_cache_usage_perc` instead) |
| `DCGM_FI_DEV_GPU_TEMP` | GPU temperature (°C) | > 83°C (likely throttling) |
| `DCGM_FI_DEV_POWER_USAGE` | Power draw (W) | > declared TDP |
| `DCGM_FI_DEV_NVLINK_BANDWIDTH_TOTAL` | Aggregate NVLink throughput (MB/s) | — (trend on clusters) |

`DCGM_FI_DEV_FB_TOTAL` is not exported by default: add it to the exporter's counters file or use `DCGM_FI_DEV_FB_FREE` in the `VRAMAlmostFull` alert[^3].

---

## 5. Recommended Grafana dashboards

Two dashboards published on Grafana.com are imported by their number: *NVIDIA DCGM Exporter* (**12239**) for the GPUs[^4] and *Node Exporter Full* (**1860**) for the system[^5]. There is no vLLM dashboard published on Grafana.com (as of 2026-10-10), but the project provides an official *Prometheus and Grafana* example in its repository (`examples/observability/`)[^14]: start from its `grafana.json` rather than from scratch.

---

## 6. Prometheus alerts

| Alert | Condition | For | Severity |
| :-- | :-- | :-- | :-- |
| `VLLMKVCacheHigh` | `vllm:kv_cache_usage_perc > 0.90` | 2 min | warning: risk of preemption |
| `VLLMRequestQueueBacklog` | `vllm:num_requests_waiting > 0` | 1 min | warning |
| `GPUTemperatureHigh` | `DCGM_FI_DEV_GPU_TEMP > 83` | 5 min | critical: likely throttling |
| `VRAMAlmostFull` | `(DCGM_FI_DEV_FB_USED / DCGM_FI_DEV_FB_TOTAL) > 0.95` | 2 min | critical |

Prometheus evaluates these rules; to be notified, you need to add Alertmanager to it.

Two precautions for `VRAMAlmostFull`: exclude GPUs served by vLLM ≥ 0.34, which deliberately reserves almost all VRAM (monitor `vllm:kv_cache_usage_perc` instead), and as long as `DCGM_FI_DEV_FB_TOTAL` is not exported (section 4), divide by `DCGM_FI_DEV_FB_USED + DCGM_FI_DEV_FB_FREE`.

---

## 7. Traces vs. metrics — OpenTelemetry for agent stacks

Prometheus and Grafana answer *"Is the server healthy?"*. They do not answer *"Why did this request take 30 seconds?"*.

### The agent problem

In a RAG or multi-agent pipeline, one request crosses several services before producing an answer. If a user complains about 30s latency, Grafana may show the GPU at 70% utilization — not enough to diagnose the cause. You need the **full request trace**:

```
User request (30s total)
├── VectorDB Qdrant     — 4s  (semantic search)
├── Agent routing       — 2s  (tool selection)
├── SearXNG web search  — 20s (network timeout ⚠️)
└── LLM generation      — 4s  (200 tokens @ 50 tok/s)
```

Without traces, engineers search logs in each service separately. With OpenTelemetry traces, the full request appears as one waterfall in a dedicated tool.

### OpenTelemetry (OTEL) — native vLLM and LiteLLM integration

LiteLLM and vLLM support OpenTelemetry natively[^11]: each exports its traces to a collector, and vLLM can add detailed traces, which are costly (`--collect-detailed-traces`).

### GenAI semantic conventions: names that are still changing

So that tools understand each other, OpenTelemetry defines common names for calls to models: `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`… These conventions still have "Development" status. They have left OpenTelemetry's main repository for a separate one, whose first release (v0.1.0, 21 November 2026) still renames metrics: the `gen_ai.client.token.usage` histogram, for example, is replaced there[^16].

What this changes in practice:

- **Tools do not all emit the same names.** vLLM 0.34 still writes `gen_ai.usage.prompt_tokens` and `gen_ai.usage.completion_tokens` in its traces. LiteLLM has a mode that follows the recent conventions, enabled with `OTEL_SEMCONV_STABILITY_OPT_IN=gen_ai_latest_experimental`[^17].
- **Pin versions.** A dashboard or an alert built on these attributes can break when a component is updated. Pin the versions of vLLM, LiteLLM and the collector, and read the release notes before upgrading.
- **Prompt content.** The specification captures neither prompt nor response by default (`OTEL_INSTRUMENTATION_GENAI_CAPTURE_CONTENT`, value `NO_CONTENT`). But each tool has its own setting, and LiteLLM still documents the old variable name (`OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`). Check what yours actually sends before plugging in a tracing tool: a prompt can contain personal data[^16][^17].

### Recommended LLM observability stack

For a sovereign on-prem infrastructure, three options:

| Tool | Type | Strengths | Deployment |
| :-- | :-- | :-- | :-- |
| **Langfuse** (self-hosted, v4) | Traces + LLM eval | LLM-focused UI, cost per token, quality evaluation | Official Docker Compose (local use and testing); Helm in production[^6] |
| **Jaeger** | Distributed traces | CNCF standard, lightweight, Kubernetes-ready | Docker `jaegertracing/all-in-one` |
| **Arize Phoenix** | Traces + agent debug | Specialized for agents/RAG, free; Elastic License 2.0 (*source-available*, not OSI, forbids offering it as a managed service) | `pip install arize-phoenix`[^7][^12] |

> [!warning] Telemetry enabled by default
> Langfuse and Phoenix send usage statistics to their publisher even when self-hosted (no traces or prompts, according to their documentation). To switch off: `TELEMETRY_ENABLED=false` on all Langfuse containers, `PHOENIX_TELEMETRY_ENABLED=false` for Phoenix. Opik (Apache-2.0) does the same (`OPIK_USAGE_REPORT_ENABLED=false`). Details and sources: [[05-agents-et-assistants-on-prem/agents-custodiens/briques-autour-de-l-agent|🧱 Bricks around the agent]].

**Phoenix with several accounts:** use 23.0.0 (11 December 2026) or later. Before it, an ordinary member could have the model providers' API keys stored by the administrator, which members are not allowed to read, sent to a server of their choice[^18].

**Minimal stack for a custodian agent:** Langfuse and an OpenTelemetry collector. Langfuse v4 is no longer a single container: it needs PostgreSQL, ClickHouse, Redis or Valkey and S3 storage (MinIO locally)[^6]. The collector receives traces on two ports (4317 and 4318), to be published on `127.0.0.1` only.

> [!note] Metrics ≠ traces: both are complementary
> - **Prometheus/Grafana** → automatic alerting, health dashboards, SLOs
> - **OTEL/Langfuse** → per-request debugging, latency pattern analysis, agentic response quality evaluation
>
> In agent production, you need both. Metrics detect that there is a problem; traces explain why.

---

## Application state backup (DRP)

Monitoring detects failures — but without backups, recovery after an incident can take hours or lose data. Here is the state to protect in a local inference stack.

### What to back up

| Component | Critical data | Recommended method |
| :-- | :-- | :-- |
| **Qdrant** (vector DB) | Collections + index snapshots | `POST /collections/{name}/snapshots` → local snapshot; copy to external storage |
| **Milvus** (vector DB) | Collections, segments, metadata | Milvus Backup CLI (`milvus-backup create`) to local S3 or NAS |
| **SQLite** (Memory Tree, histories) | `.db` file | Daily `cp` with rotation or hot `sqlite3 .backup` |
| **vLLM / Ollama config** | `config.yaml`, startup scripts | Versioned in Git — already covered |
| **Models and adapters** | GGUF weights, fine-tuned LoRA | Base weights = immutable (re-download); fine-tuned adapters = back up to NAS |

Suggested frequencies: a Qdrant snapshot and a Milvus backup every night, kept 7 days; SQLite hourly if written to often, otherwise daily; LoRA adapters after each training session. A Qdrant snapshot stays on the machine (`/qdrant/snapshots/<collection>/`) until it is copied elsewhere.

### Recovery procedure

1. **Restart the container** vLLM or Ollama → the weights reload from the SSD, in a few seconds to several minutes depending on model size and disk (durations in [[04-blueprints/scenario-d-datacenter|Scenario D]])
2. **Restore Qdrant** from latest snapshot → `PUT /collections/{name}/snapshots/recover`
3. **Restore SQLite** → copy backup `.db` over the corrupted file
4. **Verify** health endpoint (`/health` or `/v1/models`)

The target recovery time depends on the scenario: see [[04-blueprints/scenario-b-sme-appliance|Scenario B]] and [[04-blueprints/scenario-d-datacenter|Scenario D]].

---

## See also

- [[06-mise-en-oeuvre/configure-vllm-multi-gpu|⚙️ Configure vLLM multi-GPU]] — `/metrics` endpoint and parameters
- [[04-blueprints/scenario-c-desktop-cluster|🖥️ Scenario C]] — Exo/Thunderbolt monitoring

---

## Sources and references

[^1]: vLLM Project, *Metrics*, accessed 2026-10-09. <https://docs.vllm.ai/en/stable/usage/metrics/>
[^2]: vLLM Project, *Engine Arguments*, accessed 2026-10-09. <https://docs.vllm.ai/en/stable/configuration/engine_args/>
[^3]: NVIDIA, *DCGM Exporter*, accessed 2026-10-09. <https://github.com/NVIDIA/dcgm-exporter>
[^4]: Grafana Labs, *NVIDIA DCGM Exporter Dashboard* (ID 12239, GPU metrics visualization). <https://grafana.com/grafana/dashboards/12239-nvidia-dcgm-exporter-dashboard/>
[^5]: Grafana Labs, *Node Exporter Full Dashboard*. <https://grafana.com/grafana/dashboards/1860-node-exporter-full/>
[^6]: Langfuse, *Self-Hosting*, accessed 2026-10-09. <https://langfuse.com/self-hosting>
[^7]: Arize AI, *Arize Phoenix — LLM Observability*, accessed 2026-10-09. <https://arize.com/docs/phoenix>
[^8]: vLLM Project, *Disaggregated Prefill and Decode*, accessed 2026-10-09. <https://docs.vllm.ai/en/stable/features/disagg_prefill/>
[^9]: Ollama, *Troubleshooting*, accessed 2026-10-09 · `ollama/ollama` repository, `cmd/cmd.go` (subcommand list, no `logs`). <https://docs.ollama.com/troubleshooting> · <https://github.com/ollama/ollama>
[^10]: Ollama, *API Reference*, accessed 2026-10-09. <https://docs.ollama.com/api>
[^11]: LiteLLM, *OpenTelemetry Integration*, accessed 2026-10-09 · vLLM Project, *CLI Reference — `vllm serve`*, accessed 2026-10-09. <https://docs.litellm.ai/docs/observability/opentelemetry_integration> · <https://docs.vllm.ai/en/stable/cli/serve/>
[^12]: Arize AI, `Arize-ai/phoenix` repository, `LICENSE` file (Elastic License 2.0) and *Release arize-phoenix-v20.0.0*, 2026-08-11. <https://github.com/Arize-ai/phoenix/blob/main/LICENSE> · <https://github.com/Arize-ai/phoenix/releases/tag/arize-phoenix-v20.0.0>
[^14]: vLLM Project, `vllm-project/vllm` repository, `examples/observability/prometheus_grafana/` and `examples/observability/dashboards/grafana/`, `main` tree accessed 2026-10-10. <https://github.com/vllm-project/vllm/tree/main/examples/observability/prometheus_grafana>
[^15]: Docker Hub, `grafana/grafana-oss` repositories (latest version: 13.0.2, 2026-06-02) and `grafana/grafana` (13.3.2), checked on 2026-12-07. <https://hub.docker.com/r/grafana/grafana-oss/tags>
[^16]: OpenTelemetry, *Semantic conventions for generative AI systems* and `open-telemetry/semantic-conventions-genai` repository (README: "Status: Development"), accessed 2026-12-08. <https://opentelemetry.io/docs/specs/semconv/gen-ai/> · <https://github.com/open-telemetry/semantic-conventions-genai>
[^17]: vLLM Project, `vllm/tracing/utils.py` at v0.34.0 · LiteLLM, *OpenTelemetry Integration*, accessed 2026-12-08. <https://github.com/vllm-project/vllm/blob/v0.34.0/vllm/tracing/utils.py> · <https://docs.litellm.ai/docs/observability/opentelemetry_integration>
[^18]: Arize AI, *GHSA-xffh-vgvr-5fpf*, 2026-12-14 (medium severity, versions < 23.0.0) · *Release arize-phoenix-v23.0.0*, 2026-12-11. <https://github.com/Arize-ai/phoenix/security/advisories/GHSA-xffh-vgvr-5fpf> · <https://github.com/Arize-ai/phoenix/releases/tag/arize-phoenix-v23.0.0>

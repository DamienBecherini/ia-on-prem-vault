---
title: "📊 Monitoring the inference stack"
description: Setting up Prometheus + Grafana monitoring for a vLLM or Ollama stack — GPU metrics, KV Cache, throughput, and operational alerts.
sidebar:
  order: 6
last_modified: "2026-12-08"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

> [!tip] In brief
> Without monitoring, throughput degradation or GPU OOM goes unnoticed until a user complains. This guide installs a Prometheus + Grafana stack in 15 minutes, covers key vLLM and GPU metrics, and provides minimal alerts for calm production operations.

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

## 1. Full Docker Compose stack

```yaml
# docker-compose.monitoring.yml
services:

  prometheus:
    image: prom/prometheus:v3.16.0
    container_name: prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=30d'
    ports:
      - "127.0.0.1:9090:9090"
    restart: unless-stopped

  grafana:
    image: grafana/grafana:13.3.2
    container_name: grafana
    volumes:
      - grafana_data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD:?variable missing from the .env file}
      - GF_USERS_ALLOW_SIGN_UP=false
    ports:
      - "127.0.0.1:3001:3000"   # 3000 is often taken by Open WebUI
    restart: unless-stopped
    depends_on:
      - prometheus

  nvidia-dcgm-exporter:
    image: nvcr.io/nvidia/k8s/dcgm-exporter:4.10.0
    container_name: dcgm-exporter
    runtime: nvidia
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
    ports:
      - "127.0.0.1:9400:9400"
    restart: unless-stopped
    cap_add:
      - SYS_ADMIN

  node-exporter:
    image: prom/node-exporter:v1.13.1
    container_name: node-exporter
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
    ports:
      - "127.0.0.1:9100:9100"
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
```

```bash
docker compose -f docker-compose.monitoring.yml up -d
```

> [!warning] What this file locks down
> - **Ports bound to `127.0.0.1`**: Prometheus and the exporters answer without authentication. To open Grafana from another machine, go through an SSH tunnel or through the authenticated reverse proxy described on the [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]] page.
> - **Password kept out of the file**: next to the Compose file, create a `.env` file containing `GRAFANA_ADMIN_PASSWORD=<your password>`. Without this variable, Compose refuses to start.
> - **Grafana on port 3001**: Open WebUI often takes 3000.
> - **Pinned versions** (checked on 7 December 2026): a `:latest` image changes without notice, and the `grafana/grafana-oss` one has not moved since June 2026 (13.0.2). Check these numbers at each update[^15].

---

## 2. Prometheus configuration

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:

  - job_name: 'vllm'
    static_configs:
      - targets: ['host.docker.internal:8000']  # adjust if vLLM on another machine
    metrics_path: '/metrics'

  - job_name: 'nvidia-gpu'
    static_configs:
      - targets: ['dcgm-exporter:9400']

  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  # If Ollama: no native /metrics — scrape the metrics of the reverse proxy placed in front of
  # Ollama (Caddy: admin endpoint :2019/metrics; Nginx: nginx-prometheus-exporter)
  - job_name: 'ollama-proxy'
    static_configs:
      - targets: ['host.docker.internal:2019']  # reverse proxy /metrics endpoint
```

vLLM's `/metrics` endpoint is not protected by `--api-key`: expose it only to the Prometheus network. Minimum version: vLLM ≥ 0.34.0 (see [[06-mise-en-oeuvre/local-inference-security|Sécurité de l'inférence locale]]).

> [!note] Ollama vs vLLM
> vLLM natively exposes a Prometheus-compatible `/metrics` endpoint[^1]. Ollama exposes no documented Prometheus `/metrics` as of Q4 2026[^10]: instrument at the reverse proxy level (Caddy natively exposes Prometheus metrics on its admin endpoint `:2019/metrics`; Nginx via `nginx-prometheus-exporter`) or use the `eval_count`, `eval_duration` and `prompt_eval_duration` fields of `/api/generate` and `/api/chat` responses (section 7). The community exporters cited in earlier versions of this guide are no longer available (repositories deleted as of 2026-10-09).

---

## 3. vLLM metrics — essentials

vLLM exposes metrics on `GET /metrics`[^1]. Priority metrics to watch:

### Throughput and queues

| Metric | Description | Alert threshold |
| :-- | :-- | :-- |
| `vllm:num_requests_running` | Requests in progress | > 80% of `--max-num-seqs` |
| `vllm:num_requests_waiting` | Queued requests | > 0 for > 30 s |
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

`DCGM_FI_DEV_FB_TOTAL` is not exported by default: add `DCGM_FI_DEV_FB_TOTAL, gauge, Framebuffer total (MiB)` to the counters file (`etc/default-counters.csv`, mounted in the container) or use `DCGM_FI_DEV_FB_FREE` in the `VRAMAlmostFull` alert[^3].

### Prometheus query — VRAM used per GPU

```text
DCGM_FI_DEV_FB_USED{gpu=~".*"}
```

---

## 5. Recommended Grafana dashboards

### Import from Grafana.com

1. Open Grafana → **Dashboards → Import**
2. Enter dashboard ID:

| Dashboard | Grafana ID | Usage |
| :-- | :-- | :-- |
| NVIDIA DCGM Exporter | **12239** | GPU utilization, memory, temperature[^4] |
| Node Exporter Full | **1860** | Host CPU, RAM, network, disk[^5] |

> [!note] vLLM dashboard
> There is no vLLM dashboard published on Grafana.com (as of 2026-10-10), but the project provides an official *Prometheus and Grafana* example in its repository (`examples/observability/prometheus_grafana/`: `docker-compose.yaml`, `prometheus.yaml`, `grafana.json`) and two complementary dashboards (`examples/observability/dashboards/grafana/`)[^14]: import that `grafana.json` rather than starting from scratch, then complete it with the panels from section 3.

### Essential panels to build manually

**Panel "Throughput tokens/s":**
```text
rate(vllm:generation_tokens_total[1m])
```

**Panel "KV Cache %":**
```text
vllm:kv_cache_usage_perc * 100
```

**Panel "Queue":**
```text
vllm:num_requests_waiting
```

**Panel "TTFT P95" (95th percentile):**
```text
histogram_quantile(0.95, rate(vllm:time_to_first_token_seconds_bucket[5m]))
```

---

## 6. Prometheus alerts

```yaml
# alerts.yml — reference in prometheus.yml under rule_files:
groups:
  - name: inference-alerts
    rules:

      - alert: VLLMKVCacheHigh
        expr: vllm:kv_cache_usage_perc > 0.90
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "vLLM KV Cache > 90%"
          description: "KV Cache is at {{ $value | humanizePercentage }}. Risk of preemption."

      - alert: VLLMRequestQueueBacklog
        expr: vllm:num_requests_waiting > 0
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "vLLM queue not empty"
          description: "{{ $value }} requests waiting for more than 1 minute."

      - alert: GPUTemperatureHigh
        expr: DCGM_FI_DEV_GPU_TEMP > 83
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "GPU {{ $labels.gpu }} overheating"
          description: "GPU temperature at {{ $value }}°C — likely throttling."

      - alert: VRAMAlmostFull
        # On GPUs served by vLLM ≥ 0.34, which deliberately reserves almost all VRAM, this alert would fire permanently: exclude those GPUs and monitor vllm:kv_cache_usage_perc instead (VLLMKVCacheHigh alert)
        # DCGM_FI_DEV_FB_TOTAL must be added to the counters file (section 4);
        # otherwise: DCGM_FI_DEV_FB_USED / (DCGM_FI_DEV_FB_USED + DCGM_FI_DEV_FB_FREE)
        expr: (DCGM_FI_DEV_FB_USED / DCGM_FI_DEV_FB_TOTAL) > 0.95
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "GPU {{ $labels.gpu }} VRAM critical"
          description: "{{ $value | humanizePercentage }} VRAM used."
```

To enable alerts in Prometheus:

```yaml
# prometheus.yml — add
rule_files:
  - "alerts.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']  # if Alertmanager deployed
```

---

## 7. Monitoring Ollama (without native Prometheus)

If you use Ollama, a few immediate monitoring commands[^9]:

```bash
# Loaded models and VRAM used
ollama ps

# Real-time logs (include generation durations) — there is no `ollama logs` subcommand
# Linux (systemd)
journalctl -u ollama --no-pager --follow --pager-end
# macOS: cat ~/.ollama/logs/server.log — Docker: docker logs <container>

# Metrics in API response (durations in nanoseconds)
curl -s http://localhost:11434/api/generate \
  -d '{"model":"llama3.2","prompt":"test","stream":false}' \
  | python3 -c "
import sys, json
r = json.load(sys.stdin)
print(f'TTFT: {r[\"prompt_eval_duration\"]/1e9:.2f}s')
print(f'Generation: {r[\"eval_duration\"]/1e9:.2f}s')
print(f'Throughput: {r[\"eval_count\"]/(r[\"eval_duration\"]/1e9):.1f} tok/s')
"
```

---

## 8. Traces vs. metrics — OpenTelemetry for agent stacks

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

LiteLLM and vLLM support OpenTelemetry natively[^11]:

```bash
# vLLM — enable OTEL (export to local collector)
vllm serve meta-llama/Llama-3.1-70B-Instruct \
  --otlp-traces-endpoint http://localhost:4317
# --collect-detailed-traces model for detailed traces (costly; all|model|worker)[^11]

# LiteLLM — litellm_config.yaml
litellm_settings:
  callbacks: ["otel"]
# and in the LiteLLM proxy environment:
# OTEL_EXPORTER=otlp_grpc
# OTEL_ENDPOINT=http://localhost:4317   # OTLP gRPC
```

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

**Minimal recommended stack for a custodian agent:**

```yaml
# docker-compose.yml — add to existing stack
# Langfuse (v4) is no longer a single container: it needs PostgreSQL, ClickHouse,
# Redis/Valkey and S3 storage (MinIO locally). Start from the official docker-compose.yml
# in the Langfuse repository (positioned as "local use and testing"); for
# production, the Helm chart. See note [^6].
#   git clone https://github.com/langfuse/langfuse && cd langfuse && docker compose up -d

otel-collector:
  image: otel/opentelemetry-collector-contrib:0.166.0
  volumes:
    - ./otel-config.yaml:/etc/otel-config.yaml
  command: ["--config=/etc/otel-config.yaml"]
  ports:
    - "127.0.0.1:4317:4317"   # OTLP gRPC
    - "127.0.0.1:4318:4318"   # OTLP HTTP
```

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

### Suggested frequencies

```
Qdrant snapshot        → daily (cron 02:00), 7-day retention
Milvus backup          → daily (cron 03:00), 7-day retention
SQLite Memory Tree     → hourly (if frequent writes), otherwise daily
LoRA adapters          → after each training session
```

### Qdrant snapshot example (curl)

```bash
# Create a snapshot
curl -X POST http://localhost:6333/collections/my_collection/snapshots

# List available snapshots
curl http://localhost:6333/collections/my_collection/snapshots

# Copy to external storage (mounted NAS example)
cp /qdrant/snapshots/my_collection/*.snapshot /mnt/backup/qdrant/
```

### Recovery procedure (indicative RTO)

1. **Restart the container** vLLM or Ollama → reload weights from SSD (~15–120 s depending on model)
2. **Restore Qdrant** from latest snapshot → `PUT /collections/{name}/snapshots/recover`
3. **Restore SQLite** → copy backup `.db` over the corrupted file
4. **Verify** health endpoint (`/health` or `/v1/models`)

> [!note] Indicative RTO / RPO by blueprint
>
> | Blueprint | Target RTO | Target RPO | Strategy |
> | :-- | :-- | :-- | :-- |
> | A — Dev Lab | < 30 min | 24 h | Daily backup sufficient |
> | B — SME Appliance | < 15 min | 1 h | Hourly snapshots + spare machine |
> | D — Datacenter | < 2 min | < 15 min | Double instance + rolling restart (see Scenario D) |

---

## See also

- [[06-mise-en-oeuvre/configure-vllm-multi-gpu|⚙️ Configure vLLM multi-GPU]] — `/metrics` endpoint and parameters
- [[04-blueprints/scenario-c-desktop-cluster|🖥️ Scenario C]] — Exo/Thunderbolt monitoring
- [[04-blueprints/scenario-d-datacenter|🏭 Scenario D]] — datacenter RoCE monitoring
- [[05-agents-et-assistants-on-prem/agents-custodiens/briques-autour-de-l-agent|🧱 Bricks around the agent]] — telemetry of the observability tools

---

## Sources and references

[^1]: vLLM Project, *Metrics* (`/metrics` endpoint, full list of exposed Prometheus metrics — `vllm:kv_cache_usage_perc`, `vllm:num_preemptions`, `vllm:simple_kv_offload_*` — metric deprecation policy), accessed 2026-10-09. <https://docs.vllm.ai/en/stable/usage/metrics/>
[^2]: vLLM Project, *Engine Arguments* (`--gpu-memory-utilization`, `--max-model-len`, `--max-num-seqs`), accessed 2026-10-09. <https://docs.vllm.ai/en/stable/configuration/engine_args/>
[^3]: NVIDIA, *DCGM Exporter* (`etc/default-counters.csv`: GPU_UTIL, MEM_COPY_UTIL, FB_USED, FB_FREE, GPU_TEMP, POWER_USAGE, NVLINK_BANDWIDTH_TOTAL in MB/s; FB_TOTAL absent from default counters), accessed 2026-10-09. <https://github.com/NVIDIA/dcgm-exporter>
[^4]: Grafana Labs, *NVIDIA DCGM Exporter Dashboard* (ID 12239, GPU metrics visualization). <https://grafana.com/grafana/dashboards/12239-nvidia-dcgm-exporter-dashboard/>
[^5]: Grafana Labs, *Node Exporter Full Dashboard* (ID 1860, system metrics — CPU, memory, disk, network). <https://grafana.com/grafana/dashboards/1860-node-exporter-full/>
[^6]: Langfuse, *Self-Hosting* (v4: PostgreSQL + ClickHouse + Redis/Valkey + S3 storage; Docker Compose for local use, Helm for production), accessed 2026-10-09. <https://langfuse.com/self-hosting>
[^7]: Arize AI, *Arize Phoenix — LLM Observability* (agent traces, RAG debugging, OTEL-compatible), accessed 2026-10-09. <https://arize.com/docs/phoenix>
[^8]: vLLM Project, *Disaggregated Prefill and Decode* (`--kv-transfer-config`, `OffloadingConnector` for KV Cache CPU offload), accessed 2026-10-09. <https://docs.vllm.ai/en/stable/features/disagg_prefill/>
[^9]: Ollama, *Troubleshooting* (log locations: `journalctl -u ollama`, `~/.ollama/logs/server.log`, `docker logs`), accessed 2026-10-09 · `ollama/ollama` repository, `cmd/cmd.go` (subcommand list, no `logs`). <https://docs.ollama.com/troubleshooting> · <https://github.com/ollama/ollama>
[^10]: Ollama, *API Reference* (`/api/generate`, `/api/chat` endpoints and `eval_count` / `eval_duration` / `prompt_eval_duration` fields; no `/metrics` endpoint), accessed 2026-10-09. <https://docs.ollama.com/api>
[^11]: LiteLLM, *OpenTelemetry Integration* (`litellm_settings.callbacks: ["otel"]`, `OTEL_EXPORTER` / `OTEL_ENDPOINT` variables), accessed 2026-10-09 · vLLM Project, *CLI Reference — `vllm serve`* (`--otlp-traces-endpoint`, `--collect-detailed-traces all|model|worker`), accessed 2026-10-09. <https://docs.litellm.ai/docs/observability/opentelemetry_integration> · <https://docs.vllm.ai/en/stable/cli/serve/>
[^12]: Arize AI, `Arize-ai/phoenix` repository, `LICENSE` file (Elastic License 2.0) and *Release arize-phoenix-v20.0.0*, 2026-08-11. <https://github.com/Arize-ai/phoenix/blob/main/LICENSE> · <https://github.com/Arize-ai/phoenix/releases/tag/arize-phoenix-v20.0.0>
[^14]: vLLM Project, `vllm-project/vllm` repository, `examples/observability/prometheus_grafana/` (README, `docker-compose.yaml`, `prometheus.yaml`, `grafana.json`) and `examples/observability/dashboards/grafana/` (`performance_statistics.json`, `query_statistics.json`), `main` tree accessed 2026-10-10. <https://github.com/vllm-project/vllm/tree/main/examples/observability/prometheus_grafana>
[^15]: Versions checked on 2026-12-07 through the GitHub API: Prometheus v3.16.0 (2026-11-05), Grafana v13.3.2 (2026-11-24), DCGM Exporter 4.10.0 (2026-11-30), Node Exporter v1.13.1 (2026-11-19), OpenTelemetry Collector v0.166.0 (2026-11-24). On Docker Hub, the `grafana/grafana-oss` repository stops at 13.0.2 (2026-06-02); `grafana/grafana` carries 13.3.2. <https://github.com/prometheus/prometheus/releases> · <https://github.com/grafana/grafana/releases> · <https://github.com/NVIDIA/dcgm-exporter/releases> · <https://github.com/prometheus/node_exporter/releases> · <https://github.com/open-telemetry/opentelemetry-collector-releases/releases> · <https://hub.docker.com/r/grafana/grafana-oss/tags>
[^16]: OpenTelemetry, *Semantic conventions for generative AI systems* ("GenAI semantic conventions have moved to the OpenTelemetry GenAI semantic conventions repository") and `open-telemetry/semantic-conventions-genai` repository (README: "Status: Development"; v0.1.0 CHANGELOG of 2026-11-21, "First standalone release of the GenAI semantic conventions", "Replace the `gen_ai.client.token.usage` histogram"; `gen-ai-spans.md`: `OTEL_INSTRUMENTATION_GENAI_CAPTURE_CONTENT`, `NO_CONTENT` "Do not capture content on spans or events. (Default)"), accessed 2026-12-08. <https://opentelemetry.io/docs/specs/semconv/gen-ai/> · <https://github.com/open-telemetry/semantic-conventions-genai>
[^17]: vLLM Project, `vllm/tracing/utils.py` at v0.34.0 (attributes `gen_ai.usage.prompt_tokens` and `gen_ai.usage.completion_tokens`) · LiteLLM, *OpenTelemetry Integration* ("semconv mode (`OTEL_SEMCONV_STABILITY_OPT_IN=gen_ai_latest_experimental`)"; variable `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`), accessed 2026-12-08. <https://github.com/vllm-project/vllm/blob/v0.34.0/vllm/tracing/utils.py> · <https://docs.litellm.ai/docs/observability/opentelemetry_integration>

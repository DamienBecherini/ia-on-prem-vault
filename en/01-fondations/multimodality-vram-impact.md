---
title: "🖼️ Multimodality: Hardware Impact (VRAM & KV Cache)"
description: "What images, scanned documents and audio change for your infrastructure: vision encoders, VRAM cost, interaction with the KV Cache and the affected blueprints."
sidebar:
  order: 6
last_modified: "2026-12-15"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

> [!tip] In brief
> Adding vision to an LLM adds a **visual encoder** that consumes 0.6 to 1.4 GB of VRAM in FP16 and converts each image into hundreds to thousands of tokens — the equivalent of a long document in terms of KV Cache usage. A 1024×1024 image produces from 256 visual tokens (Gemma 3) to ~4,160 (Pixtral 12B) depending on the model: it can occupy as much context space as a 200 to 3,200-word text.

---

## Why multimodality changes the hardware equation

A pure LLM processes text: each token is a numerical vector from a vocabulary. Memory complexity is predictable and well-documented.

A **VLM (Vision Language Model)** adds an upstream component: a **visual encoder** that transforms image pixels into a sequence of vectors the LLM can "read". This additional path has direct consequences for [[00-lexique/vram|VRAM]], the [[00-lexique/kv-cache|KV Cache]], and latency.

---

## The visual encoder: anatomy and VRAM footprint

### How it works

```mermaid
flowchart TD
    A["🖼️ Image (pixels)"] --> B["Visual encoder\n(e.g. CLIP-ViT-L/14, SigLIP)\nsplits into 14×14 px patches\nencodes each patch as a vector"]
    B --> C["Visual token sequence\n(256 to a few thousand tokens depending on the model and resolution)"]
    C --> D["Projector (MLP bridge)"]
    D --> E["LLM backbone\n(Qwen, Mistral, LLaMA…)"]
```

The encoder and projector are additional weights loaded **on top of** the LLM backbone.

### Approximate VRAM footprint by model family

| VLM model | LLM backbone | Visual encoder | Total VRAM (FP16) | Visual tokens / image |
| :-- | :-- | :-- | :-- | :-- |
| LLaVA 1.6 (Mistral 7B) | 7B | CLIP-ViT-L/14, 304M (~0.6 GB) | ~15 GB | 576 (base 336×336 view) to ~2,880 (AnyRes: 4 tiles + global view) |
| Qwen2-VL 7B | 7B | ViT 675M (~1.35 GB) | ~16 GB | 4–16,384 (dynamic; ~1,369 for a 1024×1024 image) |
| Qwen2-VL 72B | 72B | ViT 675M (~1.35 GB) | ~144 GB | 4–16,384 (dynamic; ~1,369 for a 1024×1024 image) |
| Pixtral 12B (Mistral) | 12B | Vision encoder 400M (~0.8 GB) | ~26 GB | up to ~4,160 (4,096 16×16 patches for a 1024×1024 image, + 64 end-of-row tokens) |
| Gemma 3 27B Vision | 27B | SigLIP 400M (~0.8 GB) | ~54 GB | 256 per 896×896 image (+ 256 per crop with Pan & Scan) |

*Sources: LLaVA [^1] · Qwen2-VL [^2]*

> [!note] Order of magnitude
> The visual encoder itself typically weighs **0.6 to 1.4 GB** of VRAM in FP16 — negligible compared to the backbone. The dominant memory impact comes from **visual tokens injected into the KV Cache**, not from the encoder itself.

---

## Impact on the KV Cache

The KV Cache stores intermediate states for each token in the context. Visual tokens behave **exactly like text tokens**: they occupy the same amount of space per token.

### Reference formula

For an FP16 model:

```
KV Cache per token = 2 (K+V) × num_layers × KV_heads × head_dim × 2 bytes
```

For a typical 7B LLM with GQA (Mistral 7B, the LLaVA 1.6 backbone: 32 layers, 8 KV heads, 128 head dim):

```
≈ 2 × 32 × 8 × 128 × 2 = 131,072 bytes ≈ 128 KiB (~0.13 MB) per token — 512 KiB with full MHA (32 KV heads, e.g. Llama 2 7B)
```

### Text vs image comparison

| Input | Typical tokens | Estimated KV Cache (7B GQA, ~0.13 MB/token) |
| :-- | :-- | :-- |
| 500-word text document | ~650 tokens | ~85 MB |
| 336×336 image (LLaVA 1.5, or LLaVA 1.6 base view) | ~576 tokens | ~75 MB |
| 1024×1024 image (LLaVA 1.6 AnyRes: 4 tiles + global view) | ~2,880 tokens | ~377 MB |
| 1024×1024 image (Qwen2-VL dynamic) | ~1,369 tokens | ~179 MB (~79 MB on the Qwen2-VL 7B backbone: 28 layers, 4 KV heads) |
| 10-page PDF converted to images | ~5,000–40,000 tokens (≈ 500 to 4,000 per page depending on the model and resolution, the top of the range with Pixtral 12B) | ~0.65–5.2 GB |

*Source: vLLM metrics [^4]*

> [!warning] Cumulative effect in a batch
> In production with multiple concurrent requests (vLLM continuous batching), each image in the batch occupies its KV Cache slot. Ten simultaneous 1024×1024 images on a Qwen2-VL 7B: ~785 MB of KV Cache for images alone (10 × 1,369 tokens × 56 KiB), before any text context.

---

## Audio: Whisper as pre-processing

Audio transcription (meetings, dictation, client calls) is often mentioned alongside vision, but its architecture is fundamentally different.

**Whisper is not a VLM.** It is an independent sequence-to-sequence model:

```mermaid
flowchart TD
    A["🎵 Audio (WAV/MP3)"] --> B["Whisper\n(separate model — 39 MB to 1.5 GB)\ntranscribes to text"]
    B --> C["Text (normal tokens)"]
    C --> D["LLM backbone\n(if transcript analysis is needed)"]
```

### Whisper VRAM footprint

| Whisper model | Parameters | VRAM |
| :-- | :-- | :-- |
| tiny | 39 M | ~80 MB |
| base | 74 M | ~145 MB |
| small | 244 M | ~480 MB |
| medium | 769 M | ~1.5 GB |
| large-v3 | 1.5 B | ~3 GB |

*Source: OpenAI Whisper [^3]*

> [!tip] Whisper can run on CPU
> For non-real-time transcription (batch), Whisper works well on CPU with `whisper.cpp`. GPU VRAM is only mobilised if you force GPU transcription for real-time latency.

**In French, Whisper is not the most accurate.** On read French speech, the ASR Leaderboard, hosted by Hugging Face, measures a word error rate (WER) of 6.36% for Whisper large-v3, 5.42% for Parakeet TDT 0.6B v3 and 4.83% for Canary 1B v2, two NVIDIA models under the CC BY 4.0 license. The best open models in the table are Cohere Transcribe (4.05%) and Voxtral Small 24B (4.13%), under Apache 2.0[^6]. On the benchmark's datacenter card, Parakeet is also about fifteen times faster than Whisper large-v3. The accuracy gap remains small, and it comes from read texts (audiobooks, Wikipedia): nothing there is measured on real meetings in French. Compare them on your own recordings; Meetily offers Whisper and Parakeet (see [[05-agents-et-assistants-on-prem/assistants-personnels/index|Personal assistants]]).

**Real time: an alternative to Whisper.** To caption a live meeting, Mistral has published **Voxtral Mini 4B Realtime** (Apache 2.0) since February 2026: a natively streaming transcription model with an adjustable delay from 80 ms to 2.4 s, 13 languages including French (6.4% WER in French at a 480 ms delay according to the publisher), served by vLLM[^5]. Unlike Whisper, it does not sit on a CPU: the publisher indicates a GPU of at least 16 GB (BF16 weights, ~4.4B parameters), to plan on top of the LLM. Whisper on CPU remains the right choice for batch; Voxtral is justified when latency matters. Mistral releases per-language variants (Arabic dialects in October 2026).

**Architectural consequence:** Whisper can coexist with a VLM on the same machine without significant VRAM competition, provided they are not run simultaneously on the GPU. In an asynchronous pipeline (transcription → LLM summary), a sequential approach works perfectly on Blueprint B.

---

## Blueprint map

| Blueprint | VLM feasible? | Recommended model | Main constraint |
| :-- | :-- | :-- | :-- |
| A — Dev Lab (RTX 4090, 24 GB) | ✅ Yes | LLaVA 1.6 7B, Qwen2-VL 7B | HD images limited in simultaneous batch |
| A — Dev Lab (64 GB unified memory) | ✅ Yes | Qwen2-VL 7B or Pixtral 12B | Unified memory bandwidth is the limiting factor |
| B — SME Appliance (128 GB unified memory) | ✅ Yes | Qwen2-VL 7B or 72B Q4 | 70B with vision is slow but functional |
| C — Desktop Cluster (4× 64 GB unified) | ✅ Yes | Pixtral 12B, Qwen2-VL 72B distributed | Exo required to distribute a 72B vision model |
| D — Datacenter (8× 80 GB GPU) | ✅ Yes | Qwen2-VL 72B, Pixtral Large | High-concurrency production use case |

> [!note] VRAM budgeting
> To add vision to your blueprint, estimate: **backbone VRAM + 0.6–1.4 GB (encoder in FP16) + 20–30% additional KV Cache margin** for visual requests in batch.

---

## Production watchpoints

1. **Context length surprises**: a "simple" request (image + short question) can consume up to ~4,200 tokens (Pixtral 12B, 1024×1024 image), where the equivalent text-only question used only 50. Adjust `max_model_len` in vLLM accordingly.

2. **Asymmetric prefill**: prefilling an image (passing all visual tokens through the transformer) is computationally denser than an equivalent text prefill in tokens. Time-to-first-token (TTFT) is higher.

3. **Resolution and tiling**: modern VLMs (LLaVA 1.6 HD, Qwen2-VL) dynamically adapt the number of visual tokens to image resolution. Sending unresized images can multiply cost by 4–8×.

4. **Partial quantisation**: visual encoders handle aggressive quantisation poorly (Q4 or Q2). If you quantise the backbone to save VRAM, keep the visual encoder in FP16 or Q8.

---

## See also

- [[00-lexique/kv-cache|KV Cache]] — detailed attention cache mechanics
- [[00-lexique/vram|VRAM]] — model memory footprint
- [[01-fondations/quantization-4bit-8bit|🗜️ Quantisation 4-bit & 8-bit]] — reducing VRAM footprint
- [[01-fondations/kv-cache-and-context|🧠 KV Cache and context window]]
- [[01-fondations/unified-memory-vs-ram-vs-vram|💾 Unified memory vs RAM vs VRAM]]
- [[04-blueprints/scenario-b-sme-appliance|🏢 Scenario B — SME Appliance]]

---

## Sources and references

[^1]: Liu et al., *Visual Instruction Tuning (LLaVA)*. <https://arxiv.org/abs/2304.08485>
[^2]: Alibaba Cloud, *Qwen2-VL model documentation* (accessed 2026-11-19); P. Wang et al., *Qwen2-VL* (arXiv:2409.12191). <https://huggingface.co/Qwen/Qwen2-VL-7B-Instruct>
[^3]: OpenAI, *Whisper model card*. <https://github.com/openai/whisper>
[^4]: vLLM Project, *Production Metrics — KV cache usage*. <https://docs.vllm.ai/en/stable/usage/metrics/>
[^5]: Mistral AI, *Voxtral Mini 4B Realtime 2602*, Hugging Face, February 2026; *Voxtral Mini 4B Realtime Arabic*, 2026-10-08. <https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602> · <https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-Arabic>
[^6]: V. Srivastav et al., *ASR Leaderboard: Towards Reproducible and Transparent Multilingual and Long-Form Speech Recognition Evaluation*, arXiv:2510.06961v4, 2026-03-30 (table 4, FR and RTFx columns: 1,720 for Parakeet, 111 for Whisper; CoVoST-2, FLEURS and MLS datasets; measured on an NVIDIA A100 80 GB); licenses: Hugging Face model cards `nvidia/canary-1b-v2`, `nvidia/parakeet-tdt-0.6b-v3`, `CohereLabs/cohere-transcribe-03-2026` and `mistralai/Voxtral-Small-24B-2507`, noted on 2026-12-15. <https://arxiv.org/abs/2510.06961v4>

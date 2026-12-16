---
title: "🖼️ Multimodality: Hardware Impact (VRAM & KV Cache)"
description: "What images, scanned documents and audio change for your infrastructure: vision encoders, VRAM cost, interaction with the KV Cache and the affected blueprints."
sidebar:
  order: 6
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

> [!tip] In brief
> Adding vision to an LLM adds a **visual encoder**, which takes 0.3 to 1.2 GB of VRAM, and converts each image into hundreds or thousands of tokens: the equivalent of a long text in the KV Cache. A 1024×1024 image produces 280 visual tokens with Gemma 4, at its default setting, and 1,024 with Qwen3.8-27B: as much context as a text of roughly 200 to 800 words.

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

| Model | Visual encoder | Weight memory | Visual tokens per image |
| :-- | :-- | :-- | :-- |
| Qwen3.8-27B (dense)[^1] | 461M (~0.9 GB) | ~56 GB in BF16, ~18 GB in Q4 | 1 per 32×32-pixel square: 1,024 for a 1024×1024 image, from 64 to 16,384 depending on size |
| Qwen4-35B-A3B (MoE)[^2] | 447M (~0.9 GB) | 21 to 25 GB in Q4 | same rule as Qwen3.8-27B |
| Gemma 4 31B (dense)[^7] | 576M (~1.2 GB) | ~63 GB in BF16, ~19 GB in Q4 | 280 by default, whatever the image size |
| Gemma 4 E4B (small)[^7] | 169M (~0.3 GB) | ~16 GB in BF16, ~6.6 GB in Q4 | 280 by default |

*Calculated from the published weights and configuration files; Q4 sizes: [[03-stack-logicielle/choose-your-model|Choose your model]].*

> [!note] Order of magnitude
> The visual encoder itself typically weighs **0.3 to 1.2 GB** of VRAM in BF16 — negligible compared to the backbone. The dominant memory impact comes from **visual tokens injected into the KV Cache**, not from the encoder itself.

---

## Impact on the KV Cache

The KV Cache stores intermediate states for each token in the context. Visual tokens behave **exactly like text tokens**: they occupy the same amount of space per token.

### Reference formula

For a 16-bit cache:

```
KV Cache per token = 2 (K+V) × num_classic_attention_layers × KV_heads × head_dim × 2 bytes
```

For Qwen3.8-27B, 16 of its 64 layers use classic attention (4 KV heads of dimension 256)[^1]; the others keep a fixed-size state (see [[01-fondations/kv-cache-and-context|KV Cache & context]]):

```
2 × 16 × 4 × 256 × 2 = 65,536 bytes = 64 KiB per token
```

### Text vs image comparison

| Input | Tokens | KV Cache (Qwen3.8-27B, 64 KiB per token) |
| :-- | :-- | :-- |
| 500-word text document | ~650 | ~43 MB |
| 1024×1024 image | 1,024 | ~67 MB |
| A4 page scanned at 150 dots per inch | ~2,150 | ~140 MB |
| 10-page PDF converted to images | ~21,500 | ~1.4 GB |

*A calculation, not a measurement: the engine adds its own buffers. Actual usage can be read in vLLM's metrics[^4].*

> [!warning] Cumulative effect in a batch
> In production with multiple concurrent requests (vLLM continuous batching), each image in the batch occupies its KV Cache slot. Ten simultaneous 1024×1024 images on Qwen3.8-27B: ~670 MB of KV Cache for images alone (10 × 1,024 tokens × 64 KiB), before any text context.

---

## Audio: Whisper as pre-processing

Audio transcription (meetings, dictation, client calls) is often mentioned alongside vision, but its architecture is fundamentally different.

**Whisper is not a VLM.** It is an independent sequence-to-sequence model:

```mermaid
flowchart TD
    A["🎵 Audio (WAV/MP3)"] --> B["Whisper\n(separate model — ~80 MB to ~3 GB)\ntranscribes to text"]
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
| A — Dev Lab (24 GB GPU) | ✅ Yes | Qwen3.8-27B in Q4 (~18 GB) | Little room for context: a few images at a time |
| A — Dev Lab (64 GB unified memory) | ✅ Yes | Qwen3.8-27B, or Qwen4-35B-A3B for throughput | Memory bandwidth limits speed |
| B — SME Appliance (128 GB unified memory) | ✅ Yes | Qwen3.8-27B or Muse Glimmer 30B | Room for several users, but each one writes more slowly than on a GPU |
| C — Desktop Cluster (4× 64 GB unified) | ✅ Yes | Qwen3.8-27B on a single node | The cluster adds nothing for vision alone |
| D — Datacenter (8× 80 GB GPU) | ✅ Yes | MiMo-V2.6-Flash or Mistral Large 4 (hardware in [[03-stack-logicielle/choose-your-model\|Choose your model]]) | Production, high concurrency |

> [!note] VRAM budgeting
> To add vision to your blueprint, estimate: **backbone VRAM + 0.3–1.2 GB (encoder in BF16) + 20–30% additional KV Cache margin** for visual requests in batch.

---

## Production watchpoints

1. **Context length surprises**: a "simple" request (image + short question) can consume 1,000 to 2,000 tokens, and up to 16,384 for a very large image with Qwen3.8-27B, where the equivalent text-only question used only 50. Adjust `max_model_len` in vLLM accordingly.

2. **Asymmetric prefill**: prefilling an image (passing all visual tokens through the transformer) is computationally denser than an equivalent text prefill in tokens. Time-to-first-token (TTFT) is higher.

3. **Resolution and tiling**: models such as Qwen3.8-27B adapt the number of visual tokens to the image size: doubling the width and height multiplies the cost by four. Resize images before sending them.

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

[^1]: Qwen, *Qwen3.8-27B* (`config.json`, `preprocessor_config.json` and weight headers), read on 2026-12-16. <https://huggingface.co/Qwen/Qwen3.8-27B>
[^2]: Qwen, *Qwen4-35B-A3B* (same files), read on 2026-12-16. <https://huggingface.co/Qwen/Qwen4-35B-A3B>
[^3]: OpenAI, *Whisper model card*. <https://github.com/openai/whisper>
[^4]: vLLM Project, *Production Metrics — KV cache usage*. <https://docs.vllm.ai/en/stable/usage/metrics/>
[^5]: Mistral AI, *Voxtral Mini 4B Realtime 2602*, Hugging Face, February 2026; *Voxtral Mini 4B Realtime Arabic*, 2026-10-08. <https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602> · <https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-Arabic>
[^6]: V. Srivastav et al., *ASR Leaderboard: Towards Reproducible and Transparent Multilingual and Long-Form Speech Recognition Evaluation*, arXiv:2510.06961v4, 2026-03-30 (table 4, FR and RTFx columns: 1,720 for Parakeet, 111 for Whisper; CoVoST-2, FLEURS and MLS datasets; measured on an NVIDIA A100 80 GB); licenses: Hugging Face model cards `nvidia/canary-1b-v2`, `nvidia/parakeet-tdt-0.6b-v3`, `CohereLabs/cohere-transcribe-03-2026` and `mistralai/Voxtral-Small-24B-2507`, noted on 2026-12-15. <https://arxiv.org/abs/2510.06961v4>
[^7]: Google, *Gemma 4 31B IT* and *Gemma 4 E4B IT* (`config.json` and weight headers), read on 2026-12-16. <https://huggingface.co/google/gemma-4-31B-it> · <https://huggingface.co/google/gemma-4-E4B-it>

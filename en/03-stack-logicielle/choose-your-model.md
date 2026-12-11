---
title: "🗺️ Choosing your local model"
description: Practical guide to navigating the open-weights LLM landscape — families, sizes, specializations, and on-premise scenario mapping.
sidebar:
  order: 4
last_modified: "2026-12-11"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

> [!tip] In brief
> There is no "best model." There is the model that fits in your VRAM, responds fast enough for your users, and passes your tests on your data. This chapter gives you the keys to narrow the list to three candidates — and [[06-mise-en-oeuvre/evaluate-local-model|the evaluation chapter]] tells you how to choose among them.

---

## Three questions before choosing

Before looking at a leaderboard, answer these three questions in order:

**1. What is your primary task?**

| Task | Recommended model profile |
| :-- | :-- |
| Chat / general assistant | Generalist instruction-tuned model |
| Document RAG (in French) | Strong instruction-following model, good long context |
| Custodian agent / code editing | 27–30B agentic generalist (Qwen3.8-27B, Muse Glimmer 30B, Granite 4.2) — see "Specializations" below |
| Summarization, extraction, classification | Compact fast model, 7–8B often sufficient |
| Reasoning / complex calculation | "Thinking" model (built-in chain-of-thought) |

**2. How much memory do you have, and for what budget?**

See [[01-fondations/quantization-4bit-8bit|Quantization]] to calculate exact footprint. Reference points noted on 7 December 2026, in Q4 unless stated: weights only, without the [[00-lexique/kv-cache|KV cache]], which grows with context. Approximate rule and method[^1]. The "Budget" column gives the price of an example, on the date it was captured: a standalone card comes on top of the price of the PC that hosts it, while a unified-memory machine is complete. These prices change from one week to the next; the page linked on each row details them:

| Available memory | Candidates (weight size) | Budget (incl. VAT prices in France, unless stated) |
| :-- | :-- | :-- |
| 8–12 GB | Qwen3.5-9B (6.6 GB)[^24] or Gemma 4 E4B (6.6 GB)[^30]; Ternary-Bonsai-2.5-27B fits in 5.99 GB, but only with Prism ML's modified llama.cpp (its Q2_0 version, 7.67 GB, runs on llama.cpp b11556 or newer, with no room for context on 8 GB)[^25] | No price captured by the guide: often a PC or laptop already in place |
| 16 GB | MiniCPM5-15B-A2.5B (9.1 GB, llama.cpp b12847 or newer; not yet in the Ollama library)[^26] or Gemma 4 12B (8.0 GB)[^30] | No price captured by the guide |
| 24 GB | Qwen3.8-27B (18 GB)[^31], Inkling 2 Mini (19 GB; the publisher recommends 32 GB)[^27] or Gemma 4 31B (19 GB)[^30]; Qwen4-35B-A3B in Q4, with no headroom (21 to 25 GB of memory, its n-gram table staying on the SSD)[^32]; despite its name, Nemotron 3.5 Bolt 74B-A9B "24GB" has no NVIDIA recipe for a 24 GB card (the lightest: 28 GB, for a GPU with 32 GB or more)[^21] | No new 24 GB card captured. New standalone 32 GB card: from €2,399.95 (Intel Arc Pro B70) to €9,299.95 (RTX 5090), on 7 December 2026[^34] → [[02-materiel/stations-multi-gpu\|🧩 Multi-GPU Workstations]] |
| 48 GB | Qwen4-35B-A3B in Q4 with headroom for the context, or in Q8 (41 GB of memory)[^32]; Qwen3.8-27B in Q8 (30 GB)[^31]; Inkling 2 Mini in Q8 (27.8 GB)[^27] | 48 GB standalone card: €10,939.96 (RTX PRO 5000), on 7 December 2026[^34] → [[02-materiel/stations-multi-gpu\|🧩 Multi-GPU Workstations]]. Or a 64 GB unified-memory machine, of which the system keeps a share: from €2,209 (Framework Desktop kit, without SSD, out of stock) to €4,099 (Mac Studio M5 Max), on 11 December 2026[^35][^36] → [[04-blueprints/scenario-a-dev-lab\|🛠️ A — Dev Lab]] |
| 80 GB (H100) | 70B in FP8/Q8 (~70 GB, short context) or up to ~120B in Q4 (≈ 0.55–0.6 byte/parameter, short context)[^7] | Rental: €2.80 excl. VAT per hour for the H100 at OVHcloud, on 7 December 2026[^37] → [[04-blueprints/tco-comparison\|💰 What it costs]]. Purchase: 84 GB standalone card, €16,469.95 (RTX PRO 5500), on 7 December 2026[^34] → [[02-materiel/stations-multi-gpu\|🧩 Multi-GPU Workstations]] |
| 96 GB | Qwen4-35B-A3B in official FP8 (60 GB)[^28] or gpt-oss-120b (65 GB)[^29]; Qwen3.5-122B-A10B (81 GB) leaves little room for the cache[^24] | 96 GB standalone card: €19,369.94 (RTX PRO 6000), on 7 December 2026[^34] → [[02-materiel/stations-multi-gpu\|🧩 Multi-GPU Workstations]] |
| 128–160 GB (APU) | 70B Q8 or ~150–230B in Q4 depending on the memory allocatable to the GPU and the KV headroom | Complete 128 GB machine: from €3,889 (Framework Desktop kit, without SSD, out of stock) to €5,859 (Mac Studio M5 Max), on 11 December 2026[^35][^36] → [[04-blueprints/scenario-b-sme-appliance\|🏢 B — SME Appliance]] |

**3. How many concurrent users?**

The more users, the smaller the model must be to leave VRAM for concurrent [[00-lexique/kv-cache|KV Cache]]. A 70B model that responds perfectly to one user can collapse at five.

> [!note] Direct link
> For the right inference engine by user count, see [[03-stack-logicielle/inference-engines-vllm-ollama|Inference engines]]. For the right hardware, see [[04-blueprints/scenario-a-dev-lab|Blueprints A–D]].

---

## The open-weights landscape (Q4 2026)

The market has stabilized around a few dominant families. Here is how to read them.

### Llama 3.x (Meta)

The generalist reference of previous generations. Llama 3.1/3.3 models are available in 8B, 70B, and 405B. Well documented, supported by all engines (Ollama, vLLM, TensorRT-LLM), with a permissive commercial license.

- **Llama 3.3 70B**: long the best quality/size ratio for SME use cases; in Q4 2026, it remains a safe and very well-supported choice, but it is outperformed at equal size by 27–30B generalists (Qwen3.8-27B, Muse Glimmer 30B). Strong instruction following, reasoning, and multilingual (including French).
- **Llama 3.1 8B**: good for constrained workstations or simple tasks. Visible limits on complex reasoning tasks.
- **Llama 3.1 405B**: requires a multi-GPU cluster (Scenario D). Performance close to frontier models on general tasks.

### Llama 4 (Meta) — Scenario D only

Natively multimodal (text + image), MoE architecture, released in April 2025[^2]. There is still no Llama 4 usable on a desktop machine, and Meta has not released any Llama since: its open line is now called **Muse Glimmer 30B** (Apache 2.0, text + image, ~24 GB in 4-bit)[^8].

- **Llama 4 Scout (109B total / 17B active, 16 experts)**: 10M token context. Fits on a single H100 with int4 quantization. Relevant only for Scenario D (datacenter).
- **Llama 4 Maverick (400B total / 17B active, 128 experts)**: 1M token context. Requires a full DGX host in FP8 or BF16. Performance comparable to frontier models on STEM benchmarks.

### Qwen3.8 / Qwen3 (Alibaba)

The most versatile family in the open-weights landscape, with excellent multilingual coverage (including French). As of Q4 2026:

- **Qwen3.8-27B** (dense, Apache 2.0, vision + video, 262k tokens): ~18 GB in Q4 via Ollama, the default choice for a 24 GB GPU and for code agents (SWE-bench Pro 61.7)[^7].
- **Qwen4-35B-A3B** (3 December 2026, Apache 2.0, text + image + video, context of 1,048,576 tokens): 35B parameters with 3B active, **plus 20B of "n-gram embeddings"**, hence a 33 to 37 GB file in Q4[^28]. This n-gram table (11.5 GB in Q4) does not need to be in memory: it is read from the SSD, on demand. Unsloth thus counts 21 to 25 GB of RAM + VRAM, or unified memory, in 4-bit (17 to 19 GB in 3-bit) and advises 4-bit from a 24 GB card or Mac[^32]. On a 24 GB card, whatever does not fit goes to RAM, which a [[00-lexique/moe|MoE]] with 3B active handles well (see [[00-lexique/offloading|Offloading]]). Published throughputs, one machine each: with llama.cpp, 91 tokens/s on a 128 GB Mac M5 Max and 169 to 175 on an RTX 5090 (Unsloth measurements)[^32]; 112 to 116 tokens/s on a 24 GB AMD card with 32 GB of RAM and the Strata engine, according to a user report[^33]. Ollama, llama.cpp, vLLM and SGLang have supported it since release[^28]. A **candidate** to try, not yet the default choice: it was released in early December 2026 and the guide has not tested it.
- **Qwen3-30B-A3B** (MoE, Apache 2.0): 3B active, ~18 GB in Q4, excellent throughput on APUs; same class as **Nemotron 3.5 Lightning 30B-A3B** (NVIDIA, official NVFP4 ≈ 22 GB, commercial OpenMDW 1.1 license)[^13].
- **Qwen3.8-Flash-Next** and **Qwen3.8-2.4T-A95B** ("Qwen3.8-Max"): flagships under **custom** licenses (qwen-community-1.0, qwen3.8-max), to be read before any commercial use; datacenter size.

### DeepSeek (DeepSeek AI)

- **DeepSeek V4 / V4.1 (MIT)**: the current generation. **V4-Flash** (284B with 13B active for the preview, 304B for the 0731 revision, 1M tokens) and **V4.1-Flash** (552B + 196B of conditional memory, 8 to 16B active, FP4 KV cache) replace V3 and R1; reasoning is built in (adjustable effort), no more separate "R" model. Serving V4.1-Flash (≈ 510 GB as a native checkpoint, MXFP4 experts) takes at least 4 H200 or 2 B200, with its Engram tables (≈ 183 GiB) offloaded to host RAM, and V4-Pro (≈ 865 GB, FP4 experts and the rest in FP8) takes an 8× H200 or 8× B300 node: both remain datacenter size (a single workstation can at most try V4.1-Flash by reading its experts from SSD, see [[04-blueprints/scenario-a-dev-lab|Scenario A]]); V4-Flash (~300 GB in FP8, ~150–170 GB in 4-bit) also fits on a 256–384 GB desktop cluster (Scenario C)[^10].
- **DeepSeek-R1 / V3 (2025)**: still available and well supported, but outclassed at equal cost.

> [!warning] MoE: do not confuse total and active
> A 671B MoE model requires **keeping all experts in memory** (in VRAM for serving; on a single workstation, a small MoE can leave its experts in RAM, see [[00-lexique/offloading|Offloading]]) even if only 8 experts out of 256 are active per token. DeepSeek V3 in Q4_K_M weighs ~404 GB of weights[^3]. See [[00-lexique/moe|MoE]] for details.

### Mistral / Mixtral (Mistral AI)

- **Mistral Small 4 (119B)** and **Mistral Medium 3.5 (128B)**: the current open line, with official NVFP4 checkpoints for Small 4[^11]. Mistral 7B and Mixtral 8x7B remain usable but date from 2023-2024.
- **Mistral Large 4** (~1T MoE, 52B active, multimodal, 1M context): presented on 6 October 2026 in API preview, weights published on 29 October 2026 on Hugging Face (`mistralai/Mistral-Large-4-1T-A52B`) under the *Mistral Ecosystem Open-Weight license*, a modified MIT. Use, modification, fine-tuning and commercial use are free, but a company that resells it as Model-as-a-Service must obtain a separate commercial license from Mistral. Datacenter size[^12]: vLLM has served it since v0.34.0 (16 November 2026). The FP8 checkpoint weighs ~1.06 TB and the official NVFP4 one ~610 GB, designed for Blackwell and with no regression according to Mistral. The vLLM recipe has validated it in NVFP4 on 8× B200 or 4× GB300, and in FP8 on 8× B300 or on two 8× H200 nodes (TP16): a single H200 node is not enough. On AMD MI350X, its experts are requantized to MXFP4 at load time: it then fits on 4 GPUs, i.e. two replicas per 8-GPU node. Context is validated up to 256k, not up to the announced 1M[^22].

### Bienenelfe, formerly Kolibri (Aleph Alpha)

- **Bienenelfe 1.1** (Aleph Alpha, Germany, 23 November 2026): a 75B-parameter reasoning MoE with 3.44B active per token, under Apache 2.0, with tool calling and a native context of 262k tokens (up to 1M, the vendor advising to stay under 262k for complex tasks). The first version, released on 3 October 2026 as Kolibri 1 (78B), was renamed Bienenelfe; 1.1 adds sparse attention that lightens long contexts. The model takes about 77.6 GB in memory: the vendor states a minimum of two H100, two H200, one B200 or one B300, hence a [[04-blueprints/scenario-d-datacenter|Scenario D]]-type server; with so few active parameters, throughput remains that of a small model[^19].
- Two limits to weigh before choosing it: it targets **German and English only** (French is not a target language), and it is served through a vendor vLLM plugin (`aleph-alpha-inference`) or, since 1.1, through official GGUF files for llama.cpp, the published scores applying only to the unquantized version served by vLLM. Its main appeal is provenance: a European vendor, signatory of the EU GPAI code of practice; the published scores are the vendor's own, to be confirmed on your corpus (see [[06-mise-en-oeuvre/evaluate-local-model|Evaluate a local model]])[^19].

### Inkling 2 Mini (Thinking Machines Lab)

- **Inkling 2 Mini** (20 November 2026, Apache 2.0, text + image, one-million-token context): a 26.4B-parameter MoE with 3.4B active, whose middle layers are run three times (5.4B effective active). A single checkpoint of about 20 GB (NVFP4 and MXFP8); the publisher targets a DGX Spark, a Mac with 32 GB or more, or a card with 32 GB or more. GGUF versions for llama.cpp, and 19 GB on Ollama[^27]. A **candidate**, not tested by the guide.

### Nemotron 3.5 (NVIDIA)

- **Nemotron 3.5 Bolt 74B-A9B 24GB** (15 October 2026, OpenMDW 1.1 license, commercial use allowed): a hybrid Mamba-2/Transformer MoE with 74B parameters, 9B of them active, with vision and 256K context. NVIDIA compressed it from Nemotron 3.5 Super VL and ships it with 2-bit experts (IQ2_XXS) trained by distillation (QAD). The "24GB" refers to the memory footprint targeted on RTX/DGX Spark, not a 24 GB card: the GGUF weighs 22 GB plus 1.7 GB of vision encoder. NVIDIA's llama.cpp recipes call for 28 GB (64K context, q8_0 KV cache, a GPU with 32 GB or more, or a 64 GB RTX/DGX Spark) or 32 GB (256K context, a GPU with 48 GB or more, or a 128 GB Spark)[^21].
- Appeal for a single workstation: on RTX Spark, with its drafter, NVIDIA measures it at 84 tokens/s, versus 28 for Qwen3.8-27B in Q4 but 97 for Qwen3.6-35B-A3B and 101 for Gemma 4 26B-A4B. NVIDIA rates it ahead of these two MoEs on many agent benchmarks (vendor figures). Limits as of Q4 2026: no Apple Silicon support in Ollama, and vLLM only through a nightly image. Validate it on your golden dataset before preferring it to a 27–30B in Q4[^21].

### Phi-4 / Phi-3 (Microsoft)

Compact models (3.8B–14B) with high reasoning quality for their size. Interesting for desktop use with little VRAM.

- **Phi-4 14B**: performance close to some 70B models on reasoning and code tasks, for ~9 GB of weights in Q4_K_M (9.1 GB on Ollama), plus the context cache[^23].

---

## Model → on-premise scenario mapping

| Scenario | Typical hardware | Recommended model | Use case |
| :-- | :-- | :-- | :-- |
| [[04-blueprints/scenario-a-dev-lab\|A — Dev Lab]] | PC with 24 GB GPU (+ offloading beyond) or 64 GB unified memory | Qwen3.8-27B Q4 (~18 GB)[^7], Granite 4.2 8B[^9] or Gemma 4 E4B[^16] | Solo dev, testing, prototyping |
| [[04-blueprints/scenario-b-sme-appliance\|B — SME Appliance]] | APU 128 GB unified memory | Qwen3.8-27B[^7] or Muse Glimmer 30B[^8] (Q8 possible); Nemotron 3.5 Lightning 30B-A3B NVFP4 (~22 GB, 256k) for throughput[^13] | Team assistant, document RAG |
| [[04-blueprints/scenario-c-desktop-cluster\|C — Desktop Cluster]] | 2–4 Thunderbolt machines | GLM-5.3-Flash (320B / 18B active, MIT)[^14] or DeepSeek V4-Flash (MIT)[^10] | Advanced SME, highly capable model |
| [[04-blueprints/scenario-d-datacenter\|D — Datacenter]] | Multi-H100 / MI300X | DeepSeek V4.1-Flash / V4-Pro (MIT)[^10], MiMo-V2.6-Pro (1.02T / 42B active) and MiMo-V2.6-Flash (309B / 15B active), MIT, text + image + video + audio, since September 2026[^20], Mistral Large 4 (European, modified MIT, 4 to 8 Blackwell or MI350X GPUs, or two 8× H200 nodes)[^22], GLM-5.3 (custom license)[^14], Kimi K3 (native MXFP4, custom license)[^15], Qwen3.8-2.4T-A95B (custom license); Llama 4 Scout / Maverick remain valid[^2] | Production 50+ users, SLA, multimodal |

---

## Specializations: when to choose a coder model?

Generalist models (Llama, general Qwen) can write code, but they are not built to **reliably modify an existing repository**. A custodian agent that must perform precise search-and-replace in Markdown or code needs a model trained for agentic code editing.

Since 2026, 27–30B generalist models trained for agentic use (Qwen3.8-27B, Muse Glimmer 30B, Granite 4.2) have replaced the dedicated "Coder" variants: they outperform the 2024 Coder models on SWE-bench, and the coder / generalist distinction has blurred.

Practical rule (Q4 2026):

| Use | Minimum model | Recommended model |
| :-- | :-- | :-- |
| Code completion in an IDE | Granite 4.2 8B[^9] | Qwen3.8-27B[^7] |
| Custodian agent (controlled corrections) | Qwen3.8-27B[^7] | Muse Glimmer 30B[^8] |
| Autonomous agent (regular maintenance) | Qwen3.8-27B (Apache 2.0, 262k)[^7] | Muse Glimmer 30B (Apache 2.0, SWE-bench Verified 76.0)[^8] or Granite 4.2 30B (Apache 2.0)[^9] |

> [!warning] The 7B generalist trap for agents
> A 7B/8B generalist can answer a code question, but it often misses search-and-replace, corrupts YAML frontmatter, or loops on partial corrections. Infrastructure sovereignty does not compensate for a model too weak for the task. See [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|Coding agents]] and [[05-agents-et-assistants-on-prem/agents-custodiens/recommandation-architecture-cible|Target architecture]].

---

## Reasoning models: when do you need them?

"Thinking" models (Qwen3.8[^7], Granite 4.2[^9], DeepSeek V4.1[^10] — all with a switchable reasoning mode or an adjustable effort level) generate internal reasoning before the response. They are useful for:

- mathematical or logical problems;
- multi-step analyses (due diligence, audit);
- tasks where a reasoning error is costly.

In exchange:
- TTFT is longer (the model "thinks" before answering);
- reasoning tokens consume context and VRAM;
- they are oversized for simple tasks (extraction, classification, chat).

> [!note] Tip
> Use a reasoning model only if your task requires it. For a conversational RAG assistant, a good 70B generalist is faster and equally accurate.

---

## How to read a leaderboard without getting it wrong

Public rankings (Arena, Artificial Analysis, SWE-bench Pro, HELM) are useful for **initial orientation**, but do not replace your own tests.

> [!warning] Benchmark contamination
> Large static benchmarks (MMLU, HumanEval, MATH) and, since summer 2026, SWE-bench Verified[^6] are saturated — their test data has partially leaked into training corpora. A high MMLU score does not predict performance on your internal documents. See [[06-mise-en-oeuvre/evaluate-local-model|Evaluating a local model]] for the full protocol.

What leaderboards still tell you usefully:

- **Hugging Face**: the Open LLM Leaderboard has been archived since 2025; use the Hub to check license, file sizes, and available quantizations, and Artificial Analysis (checking the index version) for a composite view[^5].
- **SWE-bench Pro V2 (Scale)**[^6]: the most representative for code agents (real GitHub issues, protocol frozen since September 2026).

**Where do open weights stand against closed models (October 2026)?** On Artificial Analysis' Intelligence Index v4.3, Claude Opus 5.5 scores 58, Claude Fable 5.1 and GPT-6 Astra 53; the best open-weights models follow at 46 (MiMo-V2.6-Pro, MIT), 45 (GLM-5.3) and 44 (Kimi K3)[^17]. On arena.ai, no open model appears in the top 15 as of 2026-10-08; the first, kimi-k3-max, ranks 16th[^4]. The gap is real, but it closes within a few quarters with each new open generation. For an on-premise reader, the question is therefore not the podium but the **level sufficient for the task**, measured on your own data: a Qwen3.8-27B that passes your golden dataset is worth more than a frontier model you can neither host nor audit.

---

## Selection checklist

Before downloading a model:

- [ ] Does the license allow your use? Apache 2.0 / MIT / OpenMDW 1.1: yes. Llama Community, Kimi K3 License, glm-5.3, qwen3.8-max, qwen-community-1.0: read the thresholds (MAU, MaaS revenue) before deploying[^14][^15].
- [ ] Are the weights actually downloadable? An Ollama `:cloud` tag (Kimi K3, GLM-5.3) means hosted inference, not on-premise[^18].
- [ ] Does the model fit in your VRAM with the target quantization + KV Cache headroom?
- [ ] Does the target inference engine support it? (GGUF for Ollama, safetensors for vLLM)
- [ ] Do community evaluations exist for your language? (French is less covered than English)
- [ ] Do you have a golden dataset to test on your real data?
- [ ] For an agent: do you have a 27–30B agentic model (Qwen3.8-27B, Muse Glimmer 30B, Granite 4.2 30B), not a 7B generalist?

---

## See also

- [[06-mise-en-oeuvre/evaluate-local-model|🧪 Evaluating a local model]] — test protocol, KPIs, golden dataset
- [[03-stack-logicielle/local-fine-tuning|🎯 Local fine-tuning]] — adapt a model to a tone, a format or a task, and when RAG is enough
- [[01-fondations/quantization-4bit-8bit|🗜️ Quantization]] — calculate VRAM footprint
- [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ Inference engines]] — choose the right engine by use case
- [[00-lexique/moe|MoE]] — understand Mixture of Experts architectures
- [[00-lexique/benchmark-llm|LLM benchmark]]

---

## 📚 Sources and references

[^1]: U. Kurt, *Which Quantization Should I Use? A Unified Evaluation of llama.cpp Quantization on Llama-3.1-8B-Instruct* (Q4_K_M size reduction ≈ 69%, i.e. ≈ 0.6 byte/parameter + KV Cache headroom), arXiv:2601.14277, January 2026. <https://arxiv.org/abs/2601.14277>
[^2]: Meta AI, *The Llama 4 herd: natively multimodal AI innovation* (Scout 109B/17B active, Maverick 400B/17B active, MoE architecture), April 2025. <https://ai.meta.com/blog/llama-4-multimodal-intelligence/>
[^3]: DeepSeek AI, *DeepSeek-V3* (671B, 37B active, native FP8 weights). <https://huggingface.co/deepseek-ai/DeepSeek-V3>; unsloth, *DeepSeek-V3-GGUF* (Q4_K_M: 9 files, ≈ 404 GB — all experts resident in VRAM), January 2025. <https://huggingface.co/unsloth/DeepSeek-V3-GGUF>
[^4]: Arena, *Text Leaderboard* (multi-turn human preference ranking; snapshot of 2026-10-08: no open-weights model in the top 15, kimi-k3-max at rank 16). <https://arena.ai/leaderboard/text>
[^5]: Hugging Face, *Open LLM Leaderboard — archive*. <https://huggingface.co/docs/leaderboards/en/open_llm_leaderboard/archive>; Artificial Analysis, *Intelligence Index v4.3* (2026-09-07). <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3>
[^6]: Scale AI, *SWE-Bench Pro V2* (642 tasks, 11 repositories, 2026-09-22). <https://labs.scale.com/leaderboard/swe_bench_pro_public_v2>; Vals AI, *SWE-bench Verified* (runs stopped on 2026-09-01, top > 96%). <https://www.vals.ai/benchmarks/swebench>
[^7]: Qwen, *Qwen3.8-27B* (dense, Apache 2.0, 262k context; BF16 ≈ 56 GB, Q4 via Ollama ≈ 18 GB — i.e. ~2 bytes/parameter in BF16 and ~0.6 in Q4), August 2026. <https://huggingface.co/Qwen/Qwen3.8-27B>
[^8]: Meta, *Muse Glimmer 30B* (Apache 2.0, text + image, SWE-bench Verified 76.0), August 2026. <https://huggingface.co/meta-models/Muse-Glimmer-30B>
[^9]: IBM, *Granite 4.2 30B* (Apache 2.0, OpenAI-format tool calling), 2026-08-25. <https://huggingface.co/ibm-granite/granite-4.2-30b>
[^10]: DeepSeek AI, *DeepSeek-V4.1-Flash* (MIT, 552B + 196B of Engram conditional memory, 8–16B active, FP4 KV cache 890 bytes/token; checkpoint of 510,286,023,000 bytes, FP4 experts, the rest in FP8), September 2026. <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>; vLLM, *DeepSeek-V4.1-Flash — serving recipe* (TP4 on H200, TP2 on B200/B300 with Engram tables in host RAM; minimum 614 GB with headroom), accessed 2026-11-25. <https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash.md>; vLLM, *DeepSeek-V4-Pro — serving recipe* (mixed FP4/FP8 checkpoint ≈ 865 GB, ≈ 893 GB for the 0813 version; recommended deployments on 8× H200 or 8× B300; does not fit on a 4-GPU GB200 NVL4 tray), accessed 2026-11-25. <https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4-Pro.md>; DeepSeek AI, *DeepSeek-V4-Flash-0731* (MIT, ~304B, 1M tokens), 2026-07-31. <https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731>
[^11]: Mistral AI, Hugging Face repositories (Mistral-Small-4-119B-2603 and its NVFP4 variant, Mistral-Medium-3.5-128B), captured 2026-10-09. <https://huggingface.co/mistralai>
[^12]: Mistral AI, *Mistral Large 4* (API preview), 2026-10-06. <https://mistral.ai/news/mistral-large-4> · Mistral AI, announcement of the weights release (Hugging Face `mistralai/Mistral-Large-4-1T-A52B`, Mistral Ecosystem Open-Weight license: modified MIT, separate commercial license for Model-as-a-Service offerings), 2026-10-29. <https://mistral.ai/news/mistral-large-4-oss/> · <https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/blob/main/LICENSE>
[^13]: NVIDIA, *Nemotron-3.5-Lightning-30B-A3B* (BF16 / NVFP4 ≈ 22 GB / GGUF, OpenMDW 1.1 license, 256k context on an 80 GB GPU), August 2026. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16>
[^14]: Z.ai, *GLM-5.3-Flash* (320B MoE, 18B active, MIT), 2026-08-26. <https://huggingface.co/zai-org/GLM-5.3-Flash>; Z.ai, *GLM-5.3* (`glm-5.3` license). <https://huggingface.co/zai-org/GLM-5.3>
[^15]: Moonshot AI, *Kimi K3* (native MXFP4; Kimi K3 License: separate agreement above $20M of MaaS revenue over 12 months). <https://huggingface.co/moonshotai/Kimi-K3>
[^16]: Google, *Gemma 4 31B IT* (Apache 2.0; E2B / E4B / 26B-A4B / 31B family), April 2026. <https://huggingface.co/google/gemma-4-31b-it>
[^17]: Artificial Analysis, *Intelligence Index — model ranking* (Claude Opus 5.5 58, Claude Fable 5.1 53, GPT-6 Astra 53, MiMo-V2.6-Pro 46, GLM-5.3 45, Kimi K3 44; index v4.3 or revision 4.3.x), captured 2026-10-10. <https://artificialanalysis.ai/leaderboards/models>; Artificial Analysis, *Claude Opus 5.5* (58, "the highest score we have measured by several points"), 2026-09-22. <https://artificialanalysis.ai/articles/claude-opus-5-5>
[^18]: Ollama, *Library — kimi-k3* (only tag `kimi-k3:cloud`, 2.81T parameters: hosted inference) and *glm-5.3* (`:cloud` tag), accessed 2026-10-10. <https://ollama.com/library/kimi-k3> · <https://ollama.com/library/glm-5.3>
[^19]: Aleph Alpha, *Bienenelfe 1.1* (75B MoE, 3.44B active, Apache 2.0, German and English, native context 262,144 tokens, up to 1,048,576; memory footprint ≈ 77.6 GB; minimum 2× H100 SXM5, 2× H200, 1× B200 or 1× B300; vLLM plugin `aleph-alpha-inference` or official GGUF files for llama.cpp), 2026-11-23, read on 2026-12-07. <https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1> ; *Bienenelfe* (first version: 78B, 3.46B active, 2026-10-03; published under the name Kolibri-1, whose address now redirects here). <https://huggingface.co/Aleph-Alpha/Bienenelfe-1> ; Aleph Alpha, announcement post of 2026-10-03 (the old "kolibri-has-landed" address redirects). <https://aleph-alpha.com/en/blog/bienenelfe-has-landed-a-sovereign-open-weight-model/>
[^20]: Xiaomi, *MiMo-V2.6-Pro-MOPD* and *MiMo-V2.6-Flash-MOPD* (1.02T / 42B-active and 309B / 15B-active MoEs, 1M context, omni, MIT license; the publisher's vLLM recipes at TP 8 for Pro and TP 4 for Flash, SGLang recipe for Pro on two nodes; MOPD update of 2026-09-27 against repeated tool calls), Hugging Face. <https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Pro-MOPD> · <https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Flash-MOPD>
[^21]: NVIDIA, *NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF* (74B / 9B active, IQ2_XXS experts via QAD, 256K context, OpenMDW 1.1; GGUF 22 GB + mmproj 1.73 GB; llama.cpp recipes at 28 GB for a 64 GB RTX/DGX Spark or a 32 GB+ GPU and at 32 GB for a 128 GB Spark or a 48 GB+ GPU), published 2026-10-15, accessed 2026-11-20; NVIDIA, *NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB* (safetensors checkpoint, vLLM via a `vllm/vllm-openai:nightly` image); NVIDIA Research, *NVIDIA Nemotron 3.5 Bolt 74B-A9B 24GB* (AIPerf SPEED-Bench-Coding on a 128 GB RTX Spark: 83.99 tok/s versus 96.63 for Qwen3.6 35B-A3B, 100.56 for Gemma 4 26B-A4B and 28.26 for Qwen3.8 27B, all in UD-Q4_K_M), 2026-10-15; Ollama, *nemotron-3.5-bolt* (25 GB, Apple Silicon / Metal not supported for 74B-A9B), accessed 2026-11-20. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF> · <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB> · <https://research.nvidia.com/labs/nemotron/Nemotron-3.5-Bolt-24GB/> · <https://ollama.com/library/nemotron-3.5-bolt>
[^22]: vLLM Project, *Release v0.34.0* (Mistral Large 4: 1T / 52B active, FP8 and NVFP4, NVIDIA Blackwell/Hopper and AMD MI350, #64534), 2026-11-16. <https://github.com/vllm-project/vllm/releases/tag/v0.34.0> · vLLM Recipes, *mistralai/Mistral-Large-4-1T-A52B* (NVFP4 ≈ 610 GB validated on GB300 and 8× B200; FP8 ≈ 1.06 TB validated on GB300, 8× B300 and 2 × 8 H200 in TP16 or PP2 × TP8; MI350X: MXFP4 experts at load time, two TP4 replicas per 8-GPU node, NVFP4 not supported on ROCm; context validated up to 256k), accessed 2026-11-25. <https://recipes.vllm.ai/mistralai/Mistral-Large-4-1T-A52B> · Mistral AI, *Mistral-Large-4-1T-A52B-NVFP4* (“No accuracy regressions” versus FP8, targets B200 / B300 / GB200 / GB300). <https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B-NVFP4>
[^23]: Ollama, *phi4* (default tag `phi4:14b`, quantized in Q4_K_M: 9.1 GB, 16K-token context), accessed 2026-12-05. <https://ollama.com/library/phi4>
[^24]: Ollama, *qwen3.5* (`9b-q4_K_M` 6.6 GB; `122b` 81 GB), accessed 2026-12-07. <https://ollama.com/library/qwen3.5/tags>
[^25]: Prism ML, *Ternary-Bonsai-2.5-27B-GGUF* (Apache 2.0, 2026-11-24; "1.76 bits per weight and 5.93 GB"; PTQ1_0 5.99 GB reserved for PrismML's llama.cpp; "Q2_0 runs on stock llama.cpp from release b11556 onward"), accessed 2026-12-07. <https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF>
[^26]: OpenBMB, *MiniCPM5-15B-A2.5B* (Apache 2.0, 2026-11-18, 15B with 2.5B active, context 524,288; GGUF Q4_K_M 9.12 GB, llama.cpp b12847 or newer), accessed 2026-12-07. <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B> · <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF>
[^27]: Thinking Machines Lab, *Inkling-2-Mini* (Apache 2.0; "26.4B, 3.4B active"; "single checkpoint of about 20GB, in mixed NVFP4 and MXFP8 precisions"; "32GB or more of VRAM recommended"); ggml-org, *Inkling-2-Mini-GGUF* (Q8_0 27.8 GB); Ollama, *inkling-2-mini* (19 GB), accessed 2026-12-07. <https://huggingface.co/thinkingmachines/Inkling-2-Mini> · <https://huggingface.co/ggml-org/Inkling-2-Mini-GGUF> · <https://ollama.com/library/inkling-2-mini/tags>
[^28]: Qwen, *Qwen4-35B-A3B* (Apache 2.0, 2026-12-03; "35B with 3B activated, plus 20B n-gram embedding and 2B MTP"; context "1,048,576 natively"; official FP8 60.2 GB); ggml-org, *Qwen4-35B-A3B-GGUF* (Q4_K_M 32.9 GB); Ollama, *qwen4* (37 GB), accessed 2026-12-07. <https://huggingface.co/Qwen/Qwen4-35B-A3B> · <https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF> · <https://ollama.com/library/qwen4/tags>
[^29]: Ollama, *gpt-oss* (`120b` 65 GB), accessed 2026-12-07. <https://ollama.com/library/gpt-oss/tags>
[^30]: Ollama, *gemma4* (`e4b-it-q4_K_M` 6.6 GB; `12b-it-q4_K_M` 8.0 GB; `31b-it-qat` 19 GB), accessed 2026-12-07. <https://ollama.com/library/gemma4/tags>
[^31]: Ollama, *qwen3.8* (`27b-q4_K_M` 18 GB; `27b-q8_0` 30 GB; `27b-mtp-q4_K_M` with MTP heads), accessed 2026-12-07. <https://ollama.com/library/qwen3.8/tags>
[^32]: Unsloth, *Qwen4-35B-A3B: How to Run Locally* ("Qwen4 stores the n-gram embedding table (engram) on SSD"; RAM + VRAM or unified memory requirements: 3-bit 17-19 GB, 4-bit 21-25 GB, 8-bit 41 GB; "Start with 4-bit UD-IQ4_XS on a Mac with 24 GB of unified memory or a 24 GB GPU"; `UD-Q4_K_XL`, llama.cpp, without MTP draft: RTX 5090 174.9 / 168.6 tokens/s on code / prose, 128 GB Mac M5 Max 91.2; publisher's measurements), updated 2026-12-08, accessed 2026-12-11. <https://unsloth.ai/docs/models/qwen4> · Unsloth, *Qwen4-35B-A3B-GGUF* (each 1- to 4-bit quantization in two files, including the 11.52 GB n-gram table; `UD-Q4_K_M`: 23.66 + 11.52 GB), accessed 2026-12-11. <https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF>
[^33]: Niko1221, *Strata* (MIT; first release in September 2026; engine that keeps the most requested experts on the card and the others in RAM; NVIDIA, AMD and Intel Arc cards, Apple Silicon chips), user report of 2026-12-06 published in the repository (Radeon RX 7900 XTX 24 GB, 32 GB of RAM, Windows 11, `UD-Q4_K_XL`, context of 262,144 tokens: generation 116.3 / 112.2 tokens/s with MTP, reading a 61,000-token prompt at 3,766 tokens/s after tuning the reserved memory; a single machine, not reproduced by the guide), accessed 2026-12-11. <https://github.com/Niko1221/Strata/blob/main/docs/bench-results/2026-12-06-community-rx-7900-xtx-32gb-ram-qwen4-ud-q4-k-xl/README.md>
[^34]: LDLC, product pages (incl. VAT prices captured 2026-12-07): ASRock Arc Pro B70 Creator <https://www.ldlc.com/fiche/PB00751010.html> · MSI RTX 5090 Ventus 3X OC <https://www.ldlc.com/fiche/PB00661910.html> · PNY RTX PRO 5000 48 GB <https://www.ldlc.com/fiche/PB00734913.html> · PNY RTX PRO 5500 84 GB <https://www.ldlc.com/fiche/PB00754753.html> · PNY RTX PRO 6000 OEM <https://www.ldlc.com/fiche/PB00715553.html>
[^35]: Framework, *Framework Desktop DIY Edition (AMD Ryzen AI Max 300)* (Max+ 395 64 GB €2,209, 128 GB €3,889, VAT included; storage, fan and power cable extra; "Out of stock"), accessed 2026-12-11. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax300>
[^36]: Apple, *Buy Mac Studio* — Apple Store France (M5 Max 18-core CPU, 40-core GPU, 512 GB SSD: 48 GB €3,659, 64 GB €4,099, 128 GB €5,859 incl. VAT; delivery announced 15 to 22 January for 64 GB, 5 to 12 February for 128 GB), accessed 2026-12-11. <https://www.apple.com/fr/shop/buy-mac/mac-studio>
[^37]: OVHcloud, public price catalog (API, `ovhSubsidiary=FR`, EUR excluding tax; `h100-380` €2.80/h), accessed 2026-12-07. <https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=FR>

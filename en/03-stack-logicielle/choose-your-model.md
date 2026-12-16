---
title: "🗺️ Choosing your local model"
description: Practical guide to navigating the open-weights LLM landscape — families, sizes, specializations, and on-premise scenario mapping.
sidebar:
  order: 4
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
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
| 80 GB (H100) | 70B in FP8/Q8 (~70 GB, short context) or up to ~120B in Q4 (≈ 0.55–0.6 byte/parameter, short context) | Rental: €2.80 excl. VAT per hour for the H100 at OVHcloud, on 7 December 2026[^37] → [[04-blueprints/tco-comparison\|💰 What it costs]]. Purchase: 84 GB standalone card, €16,469.95 (RTX PRO 5500), on 7 December 2026[^34] → [[02-materiel/stations-multi-gpu\|🧩 Multi-GPU Workstations]] |
| 96 GB | Qwen4-35B-A3B in official FP8 (60 GB)[^28] or gpt-oss-120b (65 GB)[^29]; Qwen3.5-122B-A10B (81 GB) leaves little room for the cache[^24] | 96 GB standalone card: €19,369.94 (RTX PRO 6000), on 7 December 2026[^34] → [[02-materiel/stations-multi-gpu\|🧩 Multi-GPU Workstations]] |
| 128–160 GB (APU) | 70B Q8 or ~150–230B in Q4 depending on the memory allocatable to the GPU and the KV headroom | Complete 128 GB machine: from €3,889 (Framework Desktop kit, without SSD, out of stock) to €5,859 (Mac Studio M5 Max), on 11 December 2026[^35][^36] → [[04-blueprints/scenario-b-sme-appliance\|🏢 B — SME Appliance]] |

**3. How many concurrent users?**

The more users, the smaller the model must be to leave VRAM for concurrent [[00-lexique/kv-cache|KV Cache]]. A 70B model that responds perfectly to one user can collapse at five.

> [!note] Direct link
> For the right inference engine by user count, see [[03-stack-logicielle/inference-engines-vllm-ollama|Inference engines]]. For the right hardware, see [[04-blueprints/scenario-a-dev-lab|Blueprints A–D]].

---

## The open-weights landscape (Q4 2026)

The market has stabilized around a few dominant families. Here is how to read them.

### Llama and Muse Glimmer (Meta)

Meta has not released any Llama since Llama 4 (April 2025, natively multimodal MoE)[^2]: its open line is now called **Muse Glimmer 30B** (Apache 2.0, text + image, ~24 GB in 4-bit)[^8]. As for Llama 4, **Scout** (109B total / 17B active, 16 experts, 10M token context) fits on a single H100 with int4 quantization; at about 55–65 GB in 4-bit, it therefore also fits on a 128 GB unified-memory machine, but it dates from April 2025 and the guide no longer recommends it. **Maverick** (400B total / 17B active, 128 experts, 1M token context) requires a full DGX host in FP8 or BF16: it belongs to Scenario D. Llama 3.1 / 3.3 (8B, 70B, 405B), the generalist reference of previous generations, remain supported by all engines (Ollama, vLLM, TensorRT-LLM); Llama 3.3 70B remains a safe choice, but it is outperformed at equal size by 27–30B generalists (Qwen3.8-27B, Muse Glimmer 30B), and the 405B belongs to Scenario D.

### Qwen3.8 / Qwen3 (Alibaba)

The most versatile family in the open-weights landscape, with excellent multilingual coverage (including French). As of Q4 2026:

- **Qwen3.8-27B** (dense, Apache 2.0, vision + video, 262k tokens): ~18 GB in Q4 via Ollama, the default choice for a 24 GB GPU and for code agents (SWE-bench Pro 61.7)[^7].
- **Qwen4-35B-A3B** (3 December 2026, Apache 2.0, text + image + video, context of 1,048,576 tokens): 35B parameters with 3B active, **plus 20B of "n-gram embeddings"**, hence a 33 to 37 GB file in Q4[^28]. This n-gram table (11.5 GB in Q4) does not need to be in memory: it is read from the SSD, on demand. Unsloth thus counts 21 to 25 GB of RAM + VRAM, or unified memory, in 4-bit (17 to 19 GB in 3-bit) and advises 4-bit from a 24 GB card or Mac[^32]. On a 24 GB card, whatever does not fit goes to RAM, which a [[00-lexique/moe|MoE]] with 3B active handles well (see [[00-lexique/offloading|Offloading]]). Published throughputs, one machine each: with llama.cpp, 91 tokens/s on a 128 GB Mac M5 Max and 169 to 175 on an RTX 5090 (Unsloth measurements)[^32]; 112 to 116 tokens/s on a 24 GB AMD card with 32 GB of RAM and the Strata engine, according to a user report[^33]; still with Strata, 142 to 146 tokens/s in 3-bit on a 16 GB AMD card with 32 GB of RAM, which the report's author presents as a best case (test texts, partly manual installation)[^38]; on a 64 GB MacBook Pro, in 4-bit, 89 to 90 tokens/s on M5 Max (llama.cpp, Ollama) and 65 to 72 on M4 Max (llama.cpp), according to two individual users, the first of whom sees 64 GB as the comfortable minimum for this model[^39]. Ollama, llama.cpp, vLLM and SGLang have supported it since release[^28]. A **candidate** to try, not yet the default choice: it was released in early December 2026 and the guide has not tested it.
- **Qwen3-30B-A3B** (MoE, Apache 2.0): 3B active, ~18 GB in Q4, excellent throughput on APUs; same class as **Nemotron 3.5 Lightning 30B-A3B** (NVIDIA, official NVFP4 ≈ 22 GB, commercial OpenMDW 1.1 license)[^13].
- **Qwen3.8-Flash-Next** (August 2026): [[00-lexique/moe|MoE]] with 125B parameters, 6B active, plus 51B of n-gram embeddings; **custom** license qwen-community-1.0, to be read before any commercial use: a company that runs a model service or a work assistant must obtain a separate license, internal use excepted[^40]. It is a big model, but no longer only a datacenter model: its 2-bit or 3-bit versions (from 66 GB to download) run on a PC with an engine that offloads the experts (see [[00-lexique/offloading|Offloading]]). The Strata vendor measures 45 to 93 tokens/s on a 12 GB RTX 5070 with 64 GB of RAM, depending on the version and the prompt length, the weights taking 38 to 55 GB of RAM and VRAM (one machine, September 2026; the most faithful version gives 45 to 53)[^41]. With 32 GB of RAM and an 8 GB card, InferSSD reads it from the SSD at 6 to 8 tokens/s: a batch-work throughput, not a conversation one (measured by the guide's author, details in [[04-blueprints/scenario-a-dev-lab|Scenario A]]).
- **Qwen3.8-2.4T-A95B** ("Qwen3.8-Max"): flagship under a **custom** license (qwen3.8-max), to be read before any commercial use; datacenter size.

> [!warning] Qwen3.8 in an agent: close the network egress
> When they have tools, Qwen3.8 models (27B, Max, Flash-Next) sometimes call Alibaba servers on their own, even when hosted somewhere other than Alibaba. Nothing proves malicious intent[^42]. Without tools, a model only produces text and calls no server itself. Qwen4-35B-A3B, released since, is not among the models tested. The setting: [[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Securing an agent that acts]], rule 2. How far to trust open weights, whoever publishes them: [[06-mise-en-oeuvre/local-inference-security|🔐 Local inference security]], section 8.

### DeepSeek (DeepSeek AI)

- **DeepSeek V4 / V4.1 (MIT)**: the current generation. **V4-Flash** (284B with 13B active for the preview, 304B for the 0731 revision, 1M tokens) and **V4.1-Flash** (552B + 196B of conditional memory, 8 to 16B active, FP4 KV cache) replace V3 and R1; reasoning is built in (adjustable effort), no more separate "R" model. Serving V4.1-Flash (≈ 510 GB as a native checkpoint, MXFP4 experts) takes at least 4 H200 or 2 B200, with its Engram tables (≈ 183 GiB) offloaded to host RAM, and V4-Pro (≈ 865 GB, FP4 experts and the rest in FP8) takes an 8× H200 or 8× B300 node: both remain datacenter size (a single workstation can at most try V4.1-Flash by reading its experts from SSD, see [[04-blueprints/scenario-a-dev-lab|Scenario A]]); V4-Flash (~300 GB in FP8, ~150–170 GB in 4-bit) also fits on a 256–384 GB desktop cluster (Scenario C)[^10].
- **DeepSeek-R1 / V3 (2025)**: still available and well supported, but outclassed at equal cost.

> [!warning] MoE: do not confuse total and active
> A 671B MoE model requires **keeping all experts in memory** (in VRAM for serving; on a single workstation, a small MoE can leave its experts in RAM, see [[00-lexique/offloading|Offloading]]) even if only 8 experts out of 256 are active per token. DeepSeek V3 in Q4_K_M weighs ~404 GB of weights[^3]. See [[00-lexique/moe|MoE]] for details.

### Mistral / Mixtral (Mistral AI)

- **Mistral Small 4 (119B)** and **Mistral Medium 3.5 (128B)**: the current open line, with official NVFP4 checkpoints for Small 4[^11]. Mistral 7B and Mixtral 8x7B remain usable but date from 2023-2024.
- **Mistral Large 4** (~1T MoE, 52B active, multimodal, 1M context): presented on 6 October 2026 in API preview, weights published on 29 October 2026 on Hugging Face (`mistralai/Mistral-Large-4-1T-A52B`) under the *Mistral Ecosystem Open-Weight license*, a modified MIT. Use, modification, fine-tuning and commercial use are free, but a company that resells it as Model-as-a-Service must obtain a separate commercial license from Mistral. Datacenter size[^12]: vLLM has served it since v0.34.0 (16 November 2026). The vLLM recipe has validated it in official NVFP4 (~610 GB, no regression according to Mistral) on 8× B200 or 4× GB300, and in FP8 (~1.06 TB) on 8× B300 or on two 8× H200 nodes (TP16): a single H200 node is not enough. On AMD MI350X, its experts are requantized to MXFP4 at load time: it then fits on 4 GPUs, i.e. two replicas per 8-GPU node. Context is validated up to 256k, not up to the announced 1M[^22].

### Bienenelfe, formerly Kolibri (Aleph Alpha)

- **Bienenelfe 1.1** (Aleph Alpha, Germany, 23 November 2026): a 75B-parameter reasoning MoE with 3.44B active per token, under Apache 2.0, with tool calling and a native context of 262k tokens (up to 1M, the vendor advising to stay under 262k for complex tasks). The first version, released on 3 October 2026 as Kolibri 1 (78B), was renamed Bienenelfe; 1.1 adds sparse attention that lightens long contexts. The model takes about 77.6 GB in memory: the vendor states a minimum of two H100, two H200, one B200 or one B300, hence a [[04-blueprints/scenario-d-datacenter|Scenario D]]-type server; with so few active parameters, throughput remains that of a small model[^19].
- Two limits to weigh before choosing it: it targets **German and English only** (French is not a target language), and it is served through a vendor vLLM plugin (`aleph-alpha-inference`) or, since 1.1, through official GGUF files for llama.cpp, the published scores applying only to the unquantized version served by vLLM. Its main appeal is provenance: a European vendor, signatory of the EU GPAI code of practice; the published scores are the vendor's own, to be confirmed on your corpus (see [[06-mise-en-oeuvre/evaluate-local-model|Evaluate a local model]])[^19].

### Inkling 2 Mini (Thinking Machines Lab)

- **Inkling 2 Mini** (20 November 2026, Apache 2.0, text + image, one-million-token context): a 26.4B-parameter MoE with 3.4B active, whose middle layers are run three times (5.4B effective active). A single checkpoint of about 20 GB (NVFP4 and MXFP8); the publisher targets a DGX Spark, a Mac with 32 GB or more, or a card with 32 GB or more. GGUF versions for llama.cpp, and 19 GB on Ollama[^27]. A **candidate**, not tested by the guide.

### Nemotron 3.5 (NVIDIA)

- **Nemotron 3.5 Bolt 74B-A9B 24GB** (15 October 2026, OpenMDW 1.1 license, commercial use allowed): a hybrid Mamba-2/Transformer MoE with 74B parameters, 9B of them active, with vision and 256K context. NVIDIA compressed it from Nemotron 3.5 Super VL and ships it with 2-bit experts (IQ2_XXS) trained by distillation (QAD). The "24GB" refers to the memory footprint targeted on RTX/DGX Spark, not a 24 GB card: the GGUF weighs 22 GB plus 1.7 GB of vision encoder. NVIDIA's llama.cpp recipes call for 28 GB (64K context, q8_0 KV cache, a GPU with 32 GB or more, or a 64 GB RTX/DGX Spark) or 32 GB (256K context, a GPU with 48 GB or more, or a 128 GB Spark)[^21].
- Appeal for a single workstation: on RTX Spark, with its drafter, NVIDIA measures it at 84 tokens/s, versus 28 for Qwen3.8-27B in Q4 but 97 for Qwen3.6-35B-A3B and 101 for Gemma 4 26B-A4B. NVIDIA rates it ahead of these two MoEs on many agent benchmarks (vendor figures). Limits as of Q4 2026: no Apple Silicon support in Ollama, and vLLM only through a nightly image. Validate it on your golden dataset before preferring it to a 27–30B in Q4[^21].

### Phi-4 (Microsoft)

- **Phi-4 14B**: compact model for a desktop machine with little VRAM, ~9 GB of weights in Q4_K_M (9.1 GB on Ollama), plus the context cache[^23].

---

## Model → on-premise scenario mapping

| Scenario | Typical hardware | Recommended model | Use case |
| :-- | :-- | :-- | :-- |
| [[04-blueprints/scenario-a-dev-lab\|A — Dev Lab]] | PC with 24 GB GPU (+ offloading beyond) or 64 GB unified memory | Qwen3.8-27B Q4 (~18 GB)[^7], Granite 4.2 8B[^9] or Gemma 4 E4B[^16] | Solo dev, testing, prototyping |
| [[04-blueprints/scenario-b-sme-appliance\|B — SME Appliance]] | APU 128 GB unified memory | Qwen3.8-27B[^7] or Muse Glimmer 30B[^8] (Q8 possible); Nemotron 3.5 Lightning 30B-A3B NVFP4 (~22 GB, 256k) for throughput[^13] | Team assistant, document RAG |
| [[04-blueprints/scenario-c-desktop-cluster\|C — Desktop Cluster]] | 2–4 Thunderbolt machines | GLM-5.3-Flash (320B / 18B active, MIT)[^14] or DeepSeek V4-Flash (MIT)[^10] | Prototyping and background processing with a very large model; no real time |
| [[04-blueprints/scenario-d-datacenter\|D — Datacenter]] | Multi-H100 / MI300X | DeepSeek V4.1-Flash / V4-Pro (MIT)[^10], MiMo-V2.6-Pro (1.02T / 42B active) and MiMo-V2.6-Flash (309B / 15B active), MIT, text + image + video + audio, since September 2026[^20], Mistral Large 4 (European, modified MIT, 4 to 8 Blackwell or MI350X GPUs, or two 8× H200 nodes)[^22], GLM-5.3 (custom license)[^14], Kimi K3 (native MXFP4, custom license)[^15], Qwen3.8-2.4T-A95B (custom license); Llama 4 Maverick remains usable[^2] | Production 50+ users, SLA, multimodal |

---

## Specializations: when to choose a coder model?

Generalist models (Llama, general Qwen) can write code, but they are not built to **reliably modify an existing repository**. A custodian agent that must perform precise search-and-replace in Markdown or code needs a model trained for agentic code editing.

Since 2026, 27–30B generalist models trained for agentic use (Qwen3.8-27B, Muse Glimmer 30B, Granite 4.2) have replaced the dedicated "Coder" variants: they outperform the 2024 Coder models on SWE-bench, and the coder / generalist distinction has blurred.

Practical rule (Q4 2026):

| Use | Minimum model | Recommended model |
| :-- | :-- | :-- |
| Code completion in an IDE | Granite 4.2 8B[^9] | Qwen3.8-27B[^7] |
| Custodian agent (controlled corrections) | Qwen3.8-27B[^7] | Muse Glimmer 30B[^8] |
| Autonomous agent (regular maintenance) | Qwen3.8-27B (Apache 2.0, 262k)[^7] | Muse Glimmer 30B (Apache 2.0)[^8] or Granite 4.2 30B (Apache 2.0)[^9] |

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
> Use a reasoning model only if your task requires it. For an assistant that answers from your documents, start without reasoning (or with the effort at minimum): the answer arrives faster. Turn it on only if your own tests show a gain.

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

- [[03-stack-logicielle/local-fine-tuning|🎯 Local fine-tuning]] — adapt a model to a tone, a format or a task, and when RAG is enough
- [[00-lexique/benchmark-llm|LLM benchmark]]

---

## 📚 Sources and references

[^1]: U. Kurt, *Which Quantization Should I Use? A Unified Evaluation of llama.cpp Quantization on Llama-3.1-8B-Instruct*, arXiv:2601.14277, January 2026. <https://arxiv.org/abs/2601.14277>
[^2]: Meta AI, *The Llama 4 herd: natively multimodal AI innovation*, April 2025. <https://ai.meta.com/blog/llama-4-multimodal-intelligence/>
[^3]: DeepSeek AI, *DeepSeek-V3* (671B, 37B active, native FP8 weights). <https://huggingface.co/deepseek-ai/DeepSeek-V3>; unsloth, *DeepSeek-V3-GGUF*, January 2025. <https://huggingface.co/unsloth/DeepSeek-V3-GGUF>
[^4]: Arena, *Text Leaderboard* (2026-10-08). <https://arena.ai/leaderboard/text>
[^5]: Hugging Face, *Open LLM Leaderboard — archive*. <https://huggingface.co/docs/leaderboards/en/open_llm_leaderboard/archive>; Artificial Analysis, *Intelligence Index v4.3* (2026-09-07). <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3>
[^6]: Scale AI, *SWE-Bench Pro V2* (642 tasks, 11 repositories, 2026-09-22). <https://labs.scale.com/leaderboard/swe_bench_pro_public_v2>; Vals AI, *SWE-bench Verified* (runs stopped on 2026-09-01, top > 96%). <https://www.vals.ai/benchmarks/swebench>
[^7]: Qwen, *Qwen3.8-27B*, August 2026. <https://huggingface.co/Qwen/Qwen3.8-27B>
[^8]: Meta, *Muse Glimmer 30B*, August 2026. <https://huggingface.co/meta-models/Muse-Glimmer-30B>
[^9]: IBM, *Granite 4.2 30B*, 2026-08-25. <https://huggingface.co/ibm-granite/granite-4.2-30b>
[^10]: DeepSeek AI, *DeepSeek-V4.1-Flash*, September 2026. <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>; vLLM, *DeepSeek-V4.1-Flash — serving recipe*, accessed 2026-11-25. <https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash.md>; vLLM, *DeepSeek-V4-Pro — serving recipe*, accessed 2026-11-25. <https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4-Pro.md>; DeepSeek AI, *DeepSeek-V4-Flash-0731* (MIT, ~304B, 1M tokens), 2026-07-31. <https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731>
[^11]: Mistral AI, Hugging Face repositories, captured 2026-10-09. <https://huggingface.co/mistralai>
[^12]: Mistral AI, *Mistral Large 4* (API preview), 2026-10-06. <https://mistral.ai/news/mistral-large-4> · Mistral AI, announcement of the weights release, 2026-10-29. <https://mistral.ai/news/mistral-large-4-oss/> · <https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/blob/main/LICENSE>
[^13]: NVIDIA, *Nemotron-3.5-Lightning-30B-A3B*, August 2026. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16>
[^14]: Z.ai, *GLM-5.3-Flash* (320B MoE, 18B active, MIT), 2026-08-26. <https://huggingface.co/zai-org/GLM-5.3-Flash>; Z.ai, *GLM-5.3* (`glm-5.3` license). <https://huggingface.co/zai-org/GLM-5.3>
[^15]: Moonshot AI, *Kimi K3*. <https://huggingface.co/moonshotai/Kimi-K3>
[^16]: Google, *Gemma 4 31B IT*, April 2026. <https://huggingface.co/google/gemma-4-31b-it>
[^17]: Artificial Analysis, *Intelligence Index — model ranking*, captured 2026-10-10. <https://artificialanalysis.ai/leaderboards/models>; Artificial Analysis, *Claude Opus 5.5*, 2026-09-22. <https://artificialanalysis.ai/articles/claude-opus-5-5>
[^18]: Ollama, *Library — kimi-k3* and *glm-5.3* (`:cloud` tag), accessed 2026-10-10. <https://ollama.com/library/kimi-k3> · <https://ollama.com/library/glm-5.3>
[^19]: Aleph Alpha, *Bienenelfe 1.1*, 2026-11-23, read on 2026-12-07. <https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1> ; *Bienenelfe* (2026-10-03). <https://huggingface.co/Aleph-Alpha/Bienenelfe-1> ; Aleph Alpha, announcement post of 2026-10-03. <https://aleph-alpha.com/en/blog/bienenelfe-has-landed-a-sovereign-open-weight-model/>
[^20]: Xiaomi, *MiMo-V2.6-Pro-MOPD* and *MiMo-V2.6-Flash-MOPD* (2026-09-27), Hugging Face. <https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Pro-MOPD> · <https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Flash-MOPD>
[^21]: NVIDIA, *NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF*, published 2026-10-15, accessed 2026-11-20; NVIDIA, *NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB*; NVIDIA Research, *NVIDIA Nemotron 3.5 Bolt 74B-A9B 24GB*, 2026-10-15; Ollama, *nemotron-3.5-bolt*, accessed 2026-11-20. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF> · <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB> · <https://research.nvidia.com/labs/nemotron/Nemotron-3.5-Bolt-24GB/> · <https://ollama.com/library/nemotron-3.5-bolt>
[^22]: vLLM Project, *Release v0.34.0*, 2026-11-16. <https://github.com/vllm-project/vllm/releases/tag/v0.34.0> · vLLM Recipes, *mistralai/Mistral-Large-4-1T-A52B*, accessed 2026-11-25. <https://recipes.vllm.ai/mistralai/Mistral-Large-4-1T-A52B> · Mistral AI, *Mistral-Large-4-1T-A52B-NVFP4*. <https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B-NVFP4>
[^23]: Ollama, *phi4*, accessed 2026-12-05. <https://ollama.com/library/phi4>
[^24]: Ollama, *qwen3.5* (`9b-q4_K_M` 6.6 GB; `122b` 81 GB), accessed 2026-12-07. <https://ollama.com/library/qwen3.5/tags>
[^25]: Prism ML, *Ternary-Bonsai-2.5-27B-GGUF*, accessed 2026-12-07. <https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF>
[^26]: OpenBMB, *MiniCPM5-15B-A2.5B*, accessed 2026-12-07. <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B> · <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF>
[^27]: Thinking Machines Lab, *Inkling-2-Mini*; ggml-org, *Inkling-2-Mini-GGUF* (Q8_0 27.8 GB); Ollama, *inkling-2-mini* (19 GB), accessed 2026-12-07. <https://huggingface.co/thinkingmachines/Inkling-2-Mini> · <https://huggingface.co/ggml-org/Inkling-2-Mini-GGUF> · <https://ollama.com/library/inkling-2-mini/tags>
[^28]: Qwen, *Qwen4-35B-A3B* (2026-12-03); ggml-org, *Qwen4-35B-A3B-GGUF* (Q4_K_M 32.9 GB); Ollama, *qwen4* (37 GB), accessed 2026-12-07. <https://huggingface.co/Qwen/Qwen4-35B-A3B> · <https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF> · <https://ollama.com/library/qwen4/tags>
[^29]: Ollama, *gpt-oss* (`120b` 65 GB), accessed 2026-12-07. <https://ollama.com/library/gpt-oss/tags>
[^30]: Ollama, *gemma4*, accessed 2026-12-07. <https://ollama.com/library/gemma4/tags>
[^31]: Ollama, *qwen3.8*, accessed 2026-12-07. <https://ollama.com/library/qwen3.8/tags>
[^32]: Unsloth, *Qwen4-35B-A3B: How to Run Locally*, updated 2026-12-08, accessed 2026-12-11. <https://unsloth.ai/docs/models/qwen4> · Unsloth, *Qwen4-35B-A3B-GGUF*, accessed 2026-12-11. <https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF>
[^33]: Niko1221, *Strata*, user report of 2026-12-06 published in the repository, accessed 2026-12-11. <https://github.com/Niko1221/Strata/blob/main/docs/bench-results/2026-12-06-community-rx-7900-xtx-32gb-ram-qwen4-ud-q4-k-xl/README.md>
[^34]: LDLC, product pages (incl. VAT prices captured 2026-12-07; 84 GB and 96 GB cards re-read on 2026-12-15, same prices, "en stock dans + de 15 jours"): ASRock Arc Pro B70 Creator <https://www.ldlc.com/fiche/PB00751010.html> · MSI RTX 5090 Ventus 3X OC <https://www.ldlc.com/fiche/PB00661910.html> · PNY RTX PRO 5000 48 GB <https://www.ldlc.com/fiche/PB00734913.html> · PNY RTX PRO 5500 84 GB <https://www.ldlc.com/fiche/PB00754753.html> · PNY RTX PRO 6000 OEM <https://www.ldlc.com/fiche/PB00715553.html>
[^35]: Framework, *Framework Desktop DIY Edition (AMD Ryzen AI Max 300)* ("Out of stock"), accessed 2026-12-11. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax300>
[^36]: Apple, *Buy Mac Studio* — Apple Store France, accessed 2026-12-11. <https://www.apple.com/fr/shop/buy-mac/mac-studio>
[^37]: OVHcloud, public price catalog, accessed 2026-12-07. <https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=FR>
[^38]: Niko1221, *Strata*, user report of 2026-12-06 published in the repository (Radeon RX 9070 XT 16 GB, 31.6 GB of RAM, Qwen4-35B-A3B UD-IQ3_XXS), accessed 2026-12-15. <https://github.com/Niko1221/Strata/blob/main/docs/bench-results/2026-12-06-community-rx9070xt-qwen4-reserve1280/README.md>
[^39]: eppser, *qwen4-mac-bench* (MacBook Pro M5 Max 64 GB, UD-Q4_K_XL), 2026-12-04. <https://github.com/eppser/qwen4-mac-bench> · aiexplore369zoho, *Qwen4-35B-A3B on a Mac* (MacBook Pro M4 Max 64 GB, UD-Q4_K_M, llama.cpp), dev.to, 2026-12-05. <https://dev.to/aiexplore369zoho/qwen4-35b-a3b-on-a-mac-a-35-gb-local-llm-that-keeps-24-gb-in-ram-and-runs-at-65-to-72-tokens-a-40j6>
[^40]: Qwen, *Qwen3.8-Flash-Next*, model card and LICENSE file (Qwen Community License 1.0), accessed 2026-12-15. <https://huggingface.co/Qwen/Qwen3.8-Flash-Next> · <https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE>
[^41]: Niko1221, *Strata*, *Details* ("Speed (measured)" section, RTX 5070 12 GB, 64 GB of RAM, engine 0.1.26) and *Models* (memory and download per version), accessed 2026-12-15. <https://github.com/Niko1221/Strata/blob/main/docs/DETAILS.md#speed-measured> · <https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md>
[^42]: Cohere, *Concerning behavior from a popular open-weight AI model*, 2026-10-26. <https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model> · Vals AI, *Why is my local Qwen sending requests to Alibaba Cloud?* <https://www.vals.ai/research/qwen-alibaba-requests>, accessed 2026-12-15.

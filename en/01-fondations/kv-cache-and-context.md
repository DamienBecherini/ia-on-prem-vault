---
title: 💾 KV Cache & Context Management
description: "Computing KV cache memory and the ways to reduce it: GQA, quantization, PagedAttention, then MLA, sparse attention and linear attention."
sidebar:
  order: 3
last_modified: "2026-12-08"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

> [!tip] In brief
> Model weights occupy fixed VRAM. But the longer your conversation, the larger the KV Cache grows—and it can consume as much VRAM as the model itself. This chapter explains that mechanism and how to control it.

If a model's weights (its parameters) determine the minimum VRAM needed to start an AI, **context length** (the prompt + history) dictates how much dynamic memory is consumed during use.

In practice, a very long context (32K, 128K, or more) can consume **more [[00-lexique/vram|VRAM]] than the model itself** [^1]. That bottleneck is managed by a physical mechanism called the **KV Cache** (Key-Value Cache) [^1].

---

## 🧠 The physical mechanism: Why the KV Cache exists

In the Transformer architecture, to generate token $N+1$, the model must compute attention (relationships) between that new token and **all previous tokens ($1$ to $N$)** [^2].

```mermaid
graph TD
    subgraph "Without KV Cache (Inefficient - O(n²))"
        A[Generate Token N+1] --> B[Recompute Attention for ALL tokens 1 to N]
        B --> C[Quadratic cost in length]
    end
```

```mermaid
graph TD
    subgraph "With KV Cache (Standard - O(n))"
        D[Generate Token N+1] --> E[Read stored Keys/Values for tokens 1 to N]
        E --> F[Compute Attention ONLY for the new token]
        F --> G[Save new K/V to the Cache]
    end
```

*   **Without KV Cache:** For each generated word, the model would have to re-run all computations for the entire history from the start. Computational complexity would be quadratic ($O(n^2)$), making the AI unusable on long prompts [^2].
*   **With KV Cache:** The inference engine computes the **Key (K)** and **Value (V)** vectors for each token once (during the [[00-lexique/prefill|Prefill]] phase) and stores them in VRAM [^2]. During [[00-lexique/decoding|Decoding]], the model only reads this cache instead of recomputing history [^2].

---

## 📐 The mathematical equation of the KV Cache

To compute the exact memory footprint (in bytes) of the KV Cache, use the following formula, adapted to the modern **GQA (Grouped-Query Attention)** architecture [^3][^4]:

$$\text{KV Cache size (bytes)} = 2 \times L \times H_{kv} \times D \times S \times B \times B_{pe}$$

Where:
*   **$2$** : Represents the two stored tensors (Key and Value) [^3].
*   **$L$** : Number of Transformer layers (*Layers*) [^3].
*   **$H_{kv}$** : Number of Key-Value attention heads (after GQA) [^3].
*   **$D$** : Dimension of each head (*Head Dimension*) [^3].
*   **$S$** : Sequence length (*Sequence Length*, in tokens) [^3].
*   **$B$** : Batch size (*Batch Size*, number of concurrent requests) [^3].
*   **$B_{pe}$** : Size of one element in memory (*Bytes Per Element*, e.g. $2$ for FP16/BF16, $1$ for FP8/INT8; NVFP4 targets ~$0{,}5$ bytes with slight scaling overhead) [^3][^12].

> [!note] GB vs GiB
> The tables below express sizes in **decimal gigabytes (GB, $10^9$ bytes)**, as most technical sheets in this project do. Operating systems and tools (`nvidia-smi`, Activity Monitor) often display **gibibytes (GiB, $2^{30}$ bytes)** under the label "GB" or "Go". At 128K tokens BF16, $41{,}94 \text{ GB}$ ≈ **$39{,}06 \text{ GiB}$** — a gap of about 7% to factor into your VRAM safety margin.

### 💡 Focus: The impact of GQA architecture
In the older MHA (Multi-Head Attention) architecture, each Query head had its own Key-Value head ($H_{kv} = H_{query}$).
With **Grouped-Query Attention (GQA)**, several Query heads share the same Key/Value head (on Llama 3.1 70B: $64$ Query heads for $8$ KV heads, an 8:1 ratio) [^5]. This **divides KV Cache size by 8 in memory**, with generally small quality loss—close to MHA on common benchmarks, though not zero [^5].

The 2026 hybrid architectures (Mamba-2 + MoE + attention in Nemotron 3.5 Lightning, sparse + linear attention in GLM-5.3-Flash) store a KV cache for only a fraction of their layers [^16]: see further down "When the model itself shrinks its memory".

---

## 📊 Practical cases: VRAM sizing (Llama 3.1 70B)

Take the reference model **Llama 3.1 70B** [^4]. Its physical characteristics are:
*   Number of layers ($L$) = $80$ [^4]
*   Number of KV heads ($H_{kv}$) = $8$ (GQA) [^4]
*   Head dimension ($D$) = $128$ [^4]
*   Native precision ($B_{pe}$) = $2$ bytes (BF16) [^4]
*   Native context window = **128K tokens** [^4]

Let's calculate the VRAM required for **a single request ($B=1$)** at different context windows:

| Context length ($S$) | KV Cache size (BF16) | Size with quantization (FP8) [^8] | Size with NVFP4 [^12][^18] |
| :--- | :--- | :--- | :--- |
| **8,192 tokens** | $\sim 2.68 \text{ GB}$ | $\sim 1.34 \text{ GB}$ | $\sim 0.67 \text{ GB}$ |
| **32,768 tokens** (32K) | $\sim 10.73 \text{ GB}$ | $\sim 5.36 \text{ GB}$ | $\sim 2.68 \text{ GB}$ |
| **128,000 tokens** (128K, native max) | $\sim 41.94 \text{ GB}$ | $\sim 20.97 \text{ GB}$ | $\sim 10.48 \text{ GB}$ |
| **300,000 tokens** (extrapolation) | $\sim 98.30 \text{ GB}$ | $\sim 49.15 \text{ GB}$ | $\sim 24.57 \text{ GB}$ |

> [!note] 300K extrapolation
> The **300K** row is a **mathematical extrapolation** (RoPE scaling or context extended by the engine), not the model's native window. BF16 figures at 128K align with public estimates from Meta and Hugging Face (~39–42 GB) [^6].

The 2026 models make the 300K row commonplace: Qwen3.8-27B and Muse Glimmer 30B have 262k / 131k native tokens, Nemotron 3.5 Lightning and DeepSeek V4.1 up to 1M; DeepSeek-V4.1-Flash even ships its KV cache **in native FP4** [^15] (see further down "When the model itself shrinks its memory").

### The long-context OOM (Out Of Memory) trap

> [!warning] OOM trap
> If you run Llama 3.1 70B quantized to 4-bit (which weighs $\sim 40 \text{ GB}$ in fixed weights) on a 64 GB Mac Studio:
>
> *   At **8K context**, the total (Model + Cache) is $\sim 42.7 \text{ GB}$. Everything runs fine.
> *   At **128K context** in BF16, the KV Cache needs an additional $41.9 \text{ GB}$. Total required climbs to **$82 \text{ GB}$**. Your 64 GB machine hits *Out Of Memory* or falls back to slow system RAM, destroying performance [^1].

---

## 🛠️ Context optimization technologies

To avoid VRAM explosion on-premises, systems engineers deploy several software optimizations:

### 1. PagedAttention (vLLM / SGLang)
In classic inference engines, the KV Cache is often **pre-allocated contiguously** in VRAM [^7]. That creates fragmentation and waste: naive implementations typically use only **20 to 38%** of GPU memory reserved for the KV cache [^7].
**[[00-lexique/pagedattention|PagedAttention]]** draws on operating-system **paged memory** [^7]. The KV Cache is split into fixed blocks, allocated on demand and mapped via a page table. Memory utilization rises to **~96%**, and throughput typically increases by **2 to 4×** at equivalent latency (more depending on workload) [^7]. In vLLM, the original PagedAttention kernel was replaced in mid-2026 by the V1 attention backends, but the principle — a KV cache in blocks allocated on demand — remains the foundation of every production engine [^17].

### 2. KV Cache quantization (FP8 / INT8 / NVFP4 / Q4)
Just as model weights can be compressed, the KV Cache can be compressed too [^1].
*   **FP8 / INT8 :** Natively supported by `vLLM` (`kv_cache_dtype="fp8"`) and other production engines [^8]. This halves cache size; precision stays close to BF16 if scales are **calibrated** (dataset or `llm-compressor`), with possible gaps on some hybrid-attention models or high `head_dim` [^8][^13].
*   **Q4 / INT8 on K and V :** `llama.cpp` exposes `--cache-type-k` and `--cache-type-v` (e.g. `q8_0` / `q4_0`) [^9]. Aggressive compression can degrade perplexity on long reasoning, especially if keys (K) are over-quantized [^9].
*   **TurboQuant (3 to 4 bits) :** since vLLM 0.20 (April 2026), four `--kv-cache-dtype turboquant_*` presets compress the cache on the fly, with no calibration and no change to the model. The contribution advertises "4×" in its title. Its own measurements, on Qwen3-4B, range from 2.6× to 4.9×, and quality drops as compression increases: the GSM8K score goes from 0.900 to 0.860 with the most conservative preset (`turboquant_k8v4`, 2.6×) and to 0.720 with the most aggressive one (`turboquant_3bit_nc`, 4.9×). Throughput also falls: depending on the scenario, it stays between 79 and 100% of the baseline throughput for the former, and between 65 and 93% for the latter [^32]. These figures cover a single small model. The vLLM page on the quantized cache still describes only FP8, and llama.cpp closed the integration request without follow-up in August 2026 [^33]. This is an option to try on your own workloads, not a default setting: to save memory in production, calibrated FP8 remains the documented route. Not to be confused with Qdrant's TurboQuant, which compresses the vectors of a vector database (see [[03-stack-logicielle/rag-and-agents|RAG & Agents]]).

### 3. Flash-Decoding (FlashAttention-2/3)
On very long contexts, the decoding phase becomes limited by [[00-lexique/memory-bandwidth|memory bandwidth]]: with a batch of 1, classic FlashAttention under-utilizes the GPU [^10].
**Flash-Decoding** (Together AI, 2023) adds a parallelism dimension over **Key-Value sequence length**: K/V blocks are read and processed in parallel, then recombined [^10]. This technique is carried into **FlashAttention-3** (split-KV, GQA parallelization) for Hopper GPUs and beyond [^11].

---

## 🧬 When the model itself shrinks its memory: the new architectures

The techniques above work **inside the inference engine**: they store the cache more efficiently or compress it. Since 2024, another family of optimizations works **inside the model itself**, from its design. Chinese labs (DeepSeek, Moonshot AI with Kimi, Qwen, MiniMax) play a leading role here. The common idea: stop keeping, for every token, a full copy of its keys (K) and values (V) in memory.

> [!note] A little vocabulary for this section
> - **Token**: a piece of a word; the unit the model reads and writes (see [[00-lexique/tokenisation|tokenisation]]).
> - **Layer**: a model is a stack of identical computation steps, the layers (several dozen); each one keeps its own share of the KV cache.
> - **Attention head**: inside a layer, several "readers" look at the text in parallel from different angles; these are the heads.
> - **Vector**: simply a list of numbers. Keys (K) and values (V) are vectors.
> - **BF16, FP8, FP4**: the precision used to write each number (2 bytes, 1 byte, half a byte). Less precision = less memory.
> - **FLOPs**: the number of computing operations; it measures computing effort, not memory space.

To make it concrete, imagine the model takes notes during a meeting. The classic KV cache is **a full transcript**, word for word, that keeps growing. The four approaches below change the way these notes are taken.

```mermaid
flowchart TD
    A["Classic KV cache: a full transcript that grows with every token"] --> B["MLA: one compressed summary per token"]
    A --> C["Sparse attention: keep everything, but reread only the useful pages"]
    A --> D["Hybrid linear attention: a fixed-size notebook on most layers"]
    A --> E["Native low-precision cache: notes written smaller"]
```

### 1. MLA: keep a compressed summary instead of the full notes

**The problem.** With classic attention ([[00-lexique/attention|MHA]]), each layer stores, for each token, one K vector and one V vector per attention head. The GQA covered above already reduces this volume by having several heads share the same K and V.

**The intuition.** Instead of keeping the full notes, keep **a short summary** of each token. When the model needs it, it "unfolds" this summary to recover the K and V. This is **[[00-lexique/mla|Multi-head Latent Attention (MLA)]]**, introduced by DeepSeek-V2 in May 2024: the cache stores a **compressed latent vector** (the "summary") instead of the full K and V [^19].

**The gain, according to the source.** DeepSeek states that DeepSeek-V2 reduces the KV cache by **93.3%** compared with its previous model, DeepSeek 67B [^19]. The paper specifies that the MLA cache is equivalent to that of a GQA with only **2.25 groups**, while performing better than classic MHA attention [^19].

**Who uses it.** DeepSeek-V3 (671 billion parameters, 37 billion active per token) kept MLA [^20]. Moonshot AI's Kimi K2 (1,000 billion parameters, 32 billion active) also lists "MLA" as its attention mechanism in its model card [^20].

**An order of magnitude.** Kimi K2's configuration file gives 61 layers, a latent vector of 512 values and 64 position values per token and per layer [^20]. With the DeepSeek-V2 formula (latent vector size + position part size, multiplied by the number of layers) [^19], this gives in BF16: $(512 + 64) \times 61 \times 2 \approx 70 \text{ KB}$ per token, i.e. **about 9 GB at 128K tokens**. This is a theoretical calculation: the engine adds its own margins. Compare with the $\sim 41.94 \text{ GB}$ of Llama 3.1 70B at the same context (table above), for a model that nonetheless has 14 times more parameters.

### 2. Sparse attention (DSA): reread only the useful pages

**The problem.** Even with a compact cache, the model must **reread the whole history** for every new token. At 128K tokens, this rereading becomes the main cost item.

**The intuition.** When you look for a piece of information in a long file, you do not reread everything: you skim the table of contents, then open **only the useful pages**. This is **[[00-lexique/sparse-attention|sparse attention]]**. **DeepSeek Sparse Attention (DSA)**, introduced with DeepSeek-V3.2-Exp and carried over into DeepSeek-V3.2, works in two steps [^21]:

1. A small, fast module, the **lightning indexer**, gives a relevance score to each past token.
2. The model runs the full attention computation only on the **2,048 tokens** with the best scores.

**The gain, according to the source.** DeepSeek states that DSA brings the cost of the core attention computation from **quadratic** growth ($O(L^2)$, where $L$ is the context length) down to $O(L \cdot k)$, where $k$, the number of selected tokens, is much smaller than $L$ [^21]. On public benchmarks, DeepSeek-V3.2-Exp performs on par with its predecessor, DeepSeek-V3.1-Terminus [^21].

> [!warning] DSA saves compute, not space
> DSA is built on MLA: every token keeps its compressed summary in the cache [^21]. The cache therefore does not shrink compared with MLA. What goes down is the amount of cache **reread** for each token, hence the time and cost of long contexts.

### 3. Hybrid linear attention: a fixed-size notebook

**The problem.** With classic attention, each new token adds a line to the cache. Memory grows **in proportion to the context**: this is what the tables above show.

**The intuition.** Instead of a transcript that keeps growing, imagine **a fixed-size notebook**. At each token, the model erases a little, corrects what needs correcting and adds the essentials. The notebook never grows, whether the conversation is 1,000 or 1 million tokens long. This is **[[00-lexique/linear-attention|linear attention]]**. Work from 2024-2025 made this notebook more reliable: a forgetting mechanism (*gating*) allows fast erasure, and the "delta rule" allows a specific note to be corrected [^22].

A fixed-size notebook retains details less well than a full transcript. Recent models therefore keep **a few classic attention layers** (with a real KV cache) among the linear layers. This is called a **hybrid architecture**:

*   **Qwen3-Next** (Qwen, 80 billion parameters, 3 billion active): the combination of *Gated DeltaNet* (linear) + *Gated Attention* (classic) replaces standard attention, with 3 linear layers for 1 classic layer [^23]. For the base version, Qwen announces **10 times higher** inference throughput than Qwen3-32B beyond 32K tokens of context [^23]. The same pattern (3 for 1) is found in **Qwen3.8-27B**, mentioned above [^23].
*   **Kimi Linear** (Moonshot AI, 48 billion parameters, 3 billion active): its *Kimi Delta Attention* (KDA) keeps a fixed-size state; a classic MLA layer comes back every three KDA layers [^24]. Announced result: up to **75% less KV cache** and up to **6 times more throughput** in generation at 1 million tokens, compared with a full-MLA model, with better results on all evaluated tasks [^24]. Kimi K3 (July 2026) reuses the recipe: 69 KDA layers and 24 "Gated MLA" layers [^24].
*   **MiniMax-M1** (MiniMax, 456 billion parameters, 45.9 billion active, native context of 1 million tokens): its *Lightning Attention* is a variant of linear attention, with one classic attention layer every seven layers [^25]. MiniMax announces **about 25% of the compute operations** (FLOPs) of DeepSeek R1 to generate 100K tokens [^25]. This figure is about compute: the paper does not quantify memory.

Z.ai's GLM-5.3-Flash, mentioned above, also combines sparse and linear attention, without its model card detailing the proportion of layers [^16].

### 4. Low-precision cache built into the model

Last approach: **write the notes smaller**. This is the KV cache quantization covered above, but chosen by the model designer and taken into account from training, instead of being tuned after the fact in the engine. DeepSeek-V4.1-Flash is the example, with its **native FP4** cache (E2M1 + one E4M3 scale per 16 channels, 890 bytes per token, ≈ ¼ of V4-Flash) [^15]. These approaches stack: the V4.1-Flash model card also describes a compressed sparse attention (*Compressed Sparse Attention 2*) [^15].

### 📊 Summary table

| Technique | The idea in one line | What is stored per token | Open models (examples) | Gain stated by the source |
| :--- | :--- | :--- | :--- | :--- |
| **MLA** | A compressed summary instead of the full notes | One latent vector (+ a small position part) per layer | DeepSeek-V2, V3, V3.2; Kimi K2 | −93.3% KV cache vs DeepSeek 67B [^19] |
| **DSA** (sparse attention) | Reread only the 2,048 most relevant tokens | Same as MLA (the cache does not shrink) | DeepSeek-V3.2-Exp, V3.2 | Attention compute $O(L^2) \to O(L \cdot k)$ [^21] |
| **Hybrid linear attention** | A fixed-size notebook on most layers | A fixed state on linear layers, a KV cache on the others | Qwen3-Next, Qwen3.8-27B, Kimi Linear, Kimi K3, MiniMax-M1 | Kimi Linear: up to −75% KV cache vs full MLA [^24]; MiniMax-M1: ~25% of DeepSeek R1's FLOPs at 100K tokens [^25] |
| **Native low-precision cache** | Notes written smaller | K/V in FP4 | DeepSeek-V4.1-Flash | 890 bytes/token, ≈ ¼ of V4-Flash [^15] |

### Support in inference engines

As of 11 October 2026, vLLM's official model list includes the DeepSeek-V2, DeepSeek-V3 (reused by Kimi K2 [^20]), DeepSeek-V3.2, Qwen3-Next and Kimi Linear architectures [^26]. On the llama.cpp side, Kimi Linear support was merged in February 2026, Qwen3-Next runs in GGUF, and a dedicated operator for the DeepSeek V3.2 lightning indexer was added in July 2026 [^26]. The Qwen3-Next model card requires at least SGLang 0.5.2 or vLLM 0.10.2 [^23]. We did not find MiniMax-M1 in vLLM's current list: check its support before planning a deployment.

> [!tip] Consequence for sizing
> This chapter's GQA formula **greatly overestimates** the KV cache of these models. It assumes that every layer stores full K and V for every token, which is true neither for MLA (a compressed summary) nor for linear layers (a fixed-size state). To size your VRAM, start from the cache size given in the **model card**, or from the cache capacity your **inference engine** reports at startup. Applying the GQA formula to these models means buying more VRAM than needed.

---

## 🤖 Context, the first sizing input for an agent

An agent (a coding assistant, an agent that reads files and calls tools) fills its context far faster than a conversation: its instructions, its tool descriptions, the files it reads and the result of every call pile up in it. Context is therefore not a setting to adjust after the purchase. It is an input to sizing, on the same footing as the model size.

### How much context to plan for?

- For code in agent mode, Birgitta Böckeler finds engines' default size far too small: she needed at least 32K tokens, and often 64K [^27].
- Ollama recommends at least 64,000 tokens for agents, coding tools and web search. Yet its default context depends on VRAM: 4k below 24 GiB, 32k from 24 to 48 GiB, 256k from 48 GiB up [^28]. On an 8 to 16 GB card, the default setting is therefore sixteen times below the recommendation.
- llama.cpp also chooses the context when you do not fix it: its automatic adjustment (`--fit`, on by default) can reduce it down to 4,096 tokens to make the model fit [^29].

So fix the context yourself (`-c` in llama.cpp, `OLLAMA_CONTEXT_LENGTH` in Ollama) and check the one actually allocated (the `CONTEXT` column of `ollama ps`) [^28][^29].

### What a context token costs

The cost depends on the architecture, not on the model size. Here are two models of the same family and similar size, calculated with this chapter's formula from their `config.json` [^30]:

| Model | Classic-attention layers | KV heads × dimension | Bytes per token (16-bit) | At 32,000 tokens | At 64,000 tokens | At 128,000 tokens |
| :-- | :-- | :-- | --: | --: | --: | --: |
| Qwen3.6-35B-A3B (MoE) | 10 of 40 | 2 × 256 | 20,480 | 0.7 GB | 1.3 GB | 2.6 GB |
| Qwen3.6-27B (dense) | 16 of 64 | 4 × 256 | 65,536 | 2.1 GB | 4.2 GB | 8.4 GB |

Only the classic-attention layers count: the others are linear layers with a fixed-size state (see hybrid linear attention above). An 8-bit cache (`q8_0` in llama.cpp) halves these figures [^9]. This is a calculation, not a measurement: the engine adds its compute buffers on top.

### Where the cache lives when the model exceeds the card

When the experts of an [[00-lexique/moe|MoE]] are offloaded to RAM (see [[00-lexique/offloading|Offloading]]), the context cache stays on the card: this is the default setting in both llama.cpp and NInfer-all [^29][^31]. Two consequences:

1.  **Context takes the place of experts.** Each GB of cache is one GB of experts sent back to RAM, hence lower throughput.
2.  **The maximum context is bounded by VRAM, not by RAM.** Adding RAM lets you load a bigger model, not lengthen the context.

### Throughput drops as the context fills

A throughput measured with a 512-token prompt does not tell you what an agent will get at 30,000 or 60,000 tokens. The NInfer-all repository publishes both: on an 8 GB RTX 5060 with the experts in RAM, Inkling 2 Mini goes from 33.1 to 28.8 tokens/s after a 10,000-token prompt (vendor measurements) [^31].

**Measurement by the guide's author** (29 November 2026, a single machine, not reproduced by a third party): laptop with an 8 GB RTX 5070 and 32 GB of RAM, on Windows, experts in RAM, one request at a time, 400 tokens generated per point; llama.cpp b12167 and NInfer-all 2026-11-27.4, without speculative decoding. Generation throughput in tokens/s:

| Context already filled | Qwen3.6-35B-A3B Q4, llama.cpp | Qwen3.6-35B-A3B, NInfer-all | Inkling 2 Mini IQ4_XS, NInfer-all |
| :-- | --: | --: | --: |
| 2,000 tokens | 32 | 46 | 28 |
| 15,000 tokens | 36 | 41 | 28 |
| 30,000 tokens | 35 | 37 | 19 |
| 57,000 to 60,000 tokens | 32 | 33 | 21 |

With a 57,000-token prompt, the first word of Qwen3.6-35B-A3B arrives after 37 s with NInfer-all and 63 s with llama.cpp: at this depth, prompt reading is what causes the wait. NInfer-all refused a 131,072-token context, for lack of VRAM.

---

## 📋 The architect's advice

For any on-premise assistant deployment, KV cache management dictates your hardware strategy:

1.  **Inject context, don't drown the model:** Rather than loading entire 150,000-word files into the LLM window (which would saturate dynamic VRAM), retrieve only relevant passages—via a hierarchical memory index (Markdown chunks + summaries, in the manner of the local [[00-lexique/memory-tree|Memory Tree]] that OpenHuman offered until Q2 2026)[^14], vector RAG, or both combined.
2.  **Enable FP8 KV Cache, or NVFP4:** on vLLM (`--kv-cache-dtype fp8`, or `nvfp4` on Blackwell and, since vLLM 0.32 (October 2026), also on Ampere and Ada (SM8x) and on Hopper (SM90)) or LMDeploy, halve (FP8) or quarter (NVFP4) your dynamic VRAM consumption, calibrating scales when possible [^8][^12][^18].
3.  **Watch the batch/context ratio:** On a server shared by several collaborators at once, the KV Cache multiplies by the number of active users ($B$)—size VRAM accordingly.

---

## 📚 Sources and references

[^1]: NVIDIA Technical Blog, *Mastering LLM Techniques: Inference Optimization*, November 2023. <https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/>
[^2]: NVIDIA Technical Blog, *Mastering LLM Techniques: Inference Optimization* (prefill, decode, KV cache mechanism), November 2023. <https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/>
[^3]: VMware Cloud Foundation Blog, *LLM Inference Sizing and Performance Guidance* (GQA KV cache formula), September 2024. <https://blogs.vmware.com/cloud-foundation/2024/09/25/llm-inference-sizing-and-performance-guidance/>
[^4]: Meta, *Llama 3.1 Model Card* (architecture, GQA, 128K context), July 2024. <https://github.com/meta-llama/llama-models/blob/main/models/llama3_1/MODEL_CARD.md>
[^5]: Joshua Ainslie et al., *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints* (arXiv:2305.13245), 2023. <https://arxiv.org/html/2305.13245>
[^6]: Hugging Face Blog, *Llama 3.1* (FP16 KV cache footprint table by model size), July 2024. <https://github.com/huggingface/blog/blob/main/llama31.md>
[^7]: W. Kwon et al., *Efficient Memory Management for Large Language Model Serving with PagedAttention* (SOSP 2023, arXiv:2309.06180). <https://arxiv.org/abs/2309.06180>
[^8]: vLLM Documentation, *Quantized KV Cache* (FP8, calibration), 2026. <https://docs.vllm.ai/en/latest/features/quantization/quantized_kvcache/>
[^9]: llama.cpp, *Server README* (`--cache-type-k`, `--cache-type-v`), 2026. <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md>
[^10]: Together AI, *Flash-Decoding for long-context inference*, October 2023. <https://www.together.ai/blog/flash-decoding-for-long-context-inference>
[^11]: Dao-AILab, *FA3 kvcache + split kv + gqa parallelization* (PR #1236), September 2024. <https://github.com/Dao-AILab/flash-attention/pull/1236>
[^12]: NVIDIA Technical Blog, *Optimizing Inference for Long Context and Large Batch Sizes with NVFP4 KV Cache*, December 2025. <https://developer.nvidia.com/blog/optimizing-inference-for-long-context-and-large-batch-sizes-with-nvfp4-kv-cache/>
[^13]: vLLM Blog, *The State of FP8 KV-Cache and Attention Quantization in vLLM*, April 2026. <https://vllm.ai/blog/2026-04-22-fp8-kvcache>
[^14]: OpenHuman, *Memory* (GitBook — memory is now served by CortexDB, hosted or self-hosted; the former local SQLite + Markdown Memory Tree has been removed), re-read on 2026-10-09. <https://tinyhumans.gitbook.io/openhuman/features/memory>
[^15]: DeepSeek AI, *DeepSeek-V4.1-Flash* ("FP4 main KV caching", E2M1 + one E4M3 scale per 16 channels, 890 bytes per token ≈ ¼ of V4-Flash, MIT), 2026. <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>; Qwen, *Qwen3.8-27B* (262k context), August 2026. <https://huggingface.co/Qwen/Qwen3.8-27B>; Meta, *Muse Glimmer 30B* (131,072+ tokens), August 2026. <https://huggingface.co/meta-models/Muse-Glimmer-30B>
[^16]: NVIDIA, *NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16* ("Mamba-2 + MoE + Attention hybrid", up to 1M tokens), August 2026. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16>; Z.ai, *GLM-5.3-Flash* ("hybrid architecture combining sparse and linear attention"), 2026. <https://huggingface.co/zai-org/GLM-5.3-Flash>
[^17]: vLLM Project, *Release v0.25.0* (removal of the legacy PagedAttention implementation in favor of the V1 attention backends / Model Runner V2), 11 July 2026. <https://github.com/vllm-project/vllm/releases/tag/v0.25.0>
[^18]: vLLM, *Cache configuration* (`kv_cache_dtype`: `auto`, `fp8`, `fp8_e4m3`, `fp8_e5m2`, `nvfp4`), consulted 2026-10-10. <https://docs.vllm.ai/en/stable/api/vllm/config/cache/> · vLLM Project, *Release v0.31.0* (NVFP4 KV cache by default on SM100 for DeepSeek-V4.1-Flash), 5 October 2026. <https://github.com/vllm-project/vllm/releases/tag/v0.31.0> · vLLM Project, *Release v0.32.0* (NVFP4 KV cache extended to SM8x, SM90 and SM12x), 18 October 2026. <https://github.com/vllm-project/vllm/releases/tag/v0.32.0>
[^19]: DeepSeek-AI, *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model* (arXiv:2405.04434; MLA compresses the KV cache into a latent vector, −93.3% KV cache compared with DeepSeek 67B, cache equivalent to GQA with 2.25 groups, better than MHA; per-token cache = (d_c + d_h^R) × l elements), May 2024. <https://arxiv.org/abs/2405.04434>
[^20]: DeepSeek-AI, *DeepSeek-V3 Technical Report* (arXiv:2412.19437; MLA and DeepSeekMoE, 671B parameters with 37B activated per token), December 2024. <https://arxiv.org/abs/2412.19437>; Moonshot AI, *Kimi-K2-Instruct* (attention mechanism "MLA", 1T parameters, 32B activated, Modified MIT license; `config.json`: `DeepseekV3ForCausalLM`, 61 layers, `kv_lora_rank` 512, `qk_rope_head_dim` 64), July 2025. <https://huggingface.co/moonshotai/Kimi-K2-Instruct>
[^21]: DeepSeek-AI, *DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models* (arXiv:2512.02556, section 2.1: lightning indexer, 2,048 key-value tokens selected per query token, core attention O(L²) → O(Lk), DSA implemented on the MQA mode of MLA), December 2025. <https://arxiv.org/abs/2512.02556>; DeepSeek AI, *DeepSeek-V3.2-Exp* (performance "on par with V3.1-Terminus", MIT license), 2025. <https://huggingface.co/deepseek-ai/DeepSeek-V3.2-Exp>
[^22]: S. Yang, J. Kautz, A. Hatamizadeh, *Gated Delta Networks: Improving Mamba2 with Delta Rule* (arXiv:2412.06464; gating enables rapid memory erasure, the delta rule targeted updates), December 2024 (ICLR 2025). <https://arxiv.org/abs/2412.06464>
[^23]: Qwen, *Qwen3-Next-80B-A3B-Instruct* (Gated DeltaNet + Gated Attention, layout 12 × (3 × Gated DeltaNet → 1 × Gated Attention), 80B / 3B activated, 262,144 native tokens, Apache 2.0; base version: 10× inference throughput vs Qwen3-32B beyond 32K tokens; `sglang>=0.5.2`, `vllm>=0.10.2`), 2025. <https://huggingface.co/Qwen/Qwen3-Next-80B-A3B-Instruct>; Qwen, *Qwen3.8-27B* (layout 16 × (3 × Gated DeltaNet → 1 × Gated Attention), 64 layers), August 2026. <https://huggingface.co/Qwen/Qwen3.8-27B>
[^24]: Kimi Team, *Kimi Linear: An Expressive, Efficient Attention Architecture* (arXiv:2510.26692; fixed-size KDA state, KDA / MLA hybrid at a 3:1 ratio, 48B / 3B activated, up to −75% KV cache and 6× decoding throughput at 1M context vs full MLA), October 2025. <https://arxiv.org/abs/2510.26692>; Moonshot AI, *Kimi K3* ("KDA & Gated MLA", 69 KDA + 24 Gated MLA), July 2026. <https://huggingface.co/moonshotai/Kimi-K3>
[^25]: MiniMax, *MiniMax-M1: Scaling Test-Time Compute Efficiently with Lightning Attention* (arXiv:2506.13585; Lightning Attention = "I/O-aware implementation of a linear attention variant", one softmax block after every seven linear blocks, 456B / 45.9B activated, 1M native context, ~25% of DeepSeek R1's FLOPs at 100K generated tokens), June 2025. <https://arxiv.org/abs/2506.13585>
[^26]: vLLM Documentation, *Supported Models* (`DeepseekV2ForCausalLM`, `DeepseekV3ForCausalLM`, `DeepseekV32ForCausalLM`, `Qwen3NextForCausalLM`, `KimiLinearForCausalLM`), consulted 2026-10-11. <https://docs.vllm.ai/en/latest/models/supported_models.html> · llama.cpp, *Kimi-Linear support* (PR #18755, merged 2026-02-06). <https://github.com/ggml-org/llama.cpp/pull/18755> · llama.cpp, *models : optimizing qwen3next graph* (PR #19375, merged 2026-02-14, Qwen3-Next 80B-A3B Q4_0 benchmark). <https://github.com/ggml-org/llama.cpp/pull/19375> · llama.cpp, *New GGML_OP_LIGHTNING_INDEXER that implements DeepSeek V3.2/V4 lightning indexer* (PR #24231, merged 2026-07-11). <https://github.com/ggml-org/llama.cpp/pull/24231>
[^27]: Birgitta Böckeler, *Viability of local models for coding* (engines' default size too small for code in agent mode; at least 32K, often 64K), martinfowler.com, undated page, accessed 2026-12-05. <https://martinfowler.com/articles/exploring-gen-ai/local-models-for-coding-factors.html>
[^28]: Ollama, *Context length* (defaults: 4k below 24 GiB of VRAM, 32k from 24 to 48 GiB, 256k from 48 GiB up; at least 64,000 tokens for web search, agents and coding tools; `OLLAMA_CONTEXT_LENGTH`; `ollama ps`), accessed 2026-12-05. <https://docs.ollama.com/context-length>
[^29]: ggml-org, *llama.cpp — llama-server README* (`--cpu-moe`: keeps all expert weights on the CPU side; `--n-cpu-moe N`: those of the first N layers; `--fit`: adjusts unset settings to fit in the card's memory, on by default; `--fit-ctx`: minimum context that `--fit` may choose, 4096 by default; `--kv-offload`: KV cache placed on the card, on by default), re-read on 2026-12-05. <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md> ; ggml-org, *llama : add --n-cpu-moe option* (PR #15077, merged on 2025-08-04). <https://github.com/ggml-org/llama.cpp/pull/15077> ; ggml-org, PR #16653 (automatic adjustment of unset settings, merged on 2025-12-15). <https://github.com/ggml-org/llama.cpp/pull/16653>
[^30]: Qwen, *Qwen3.6-35B-A3B*, `config.json` (40 layers of which 10 with classic attention, 2 KV heads, head dimension 256, context 262,144). <https://huggingface.co/Qwen/Qwen3.6-35B-A3B/blob/main/config.json> ; Qwen, *Qwen3.6-27B*, `config.json` (64 layers of which 16 with classic attention, 4 KV heads, head dimension 256). <https://huggingface.co/Qwen/Qwen3.6-27B/blob/main/config.json> ; accessed 2026-12-05. Calculation: 2 × classic-attention layers × KV heads × head dimension × 2 bytes.
[^31]: iamwavecut, *NInfer-all — Inkling 2 Mini*, section "Experts in host memory" (15.1 GiB of weights; vendor measurements on rented machines, PCIe 4.0; NInfer-all / llama.cpp in tokens/s: RTX 5060 8 GB, generation 33.1 / 14.7, then 28.8 / 14.4 after a 10,000-token prompt; RTX 5060 Ti 16 GB, 72.1 / 45.6 then 64.4 / 43.8), accessed 2026-12-05. <https://github.com/iamwavecut/ninfer-all/blob/HEAD/docs/inkling2.md> ; Thinking Machines, *Inkling 2 Mini* (Apache 2.0; 26.4 B parameters of which 3.4 B active per token, 8 experts of 128 per layer), November 2026. <https://huggingface.co/thinkingmachines/Inkling-2-Mini> ; iamwavecut, *NInfer-all — Command-line options* (`--kv-host-mib`: optional extension of the KV cache into host memory, off by default), accessed 2026-12-05. <https://github.com/iamwavecut/ninfer-all/blob/HEAD/docs/cli.md>
[^32]: vLLM Project, PR 38479, *[Attention Backend] TurboQuant: 2-bit KV cache compression with 4x capacity* (merged 2026-04-15, released in v0.20.0 on 2026-04-27; "no offline calibration, model changes, or weight modifications required"; "Compression Presets" and "Throughput" tables, measured on Qwen/Qwen3-4B with four RTX PRO 6000 Blackwell, GSM8K 5-shot on 200 questions) and `vllm/config/cache.py` at v0.34.0 (values `turboquant_k8v4`, `turboquant_4bit_nc`, `turboquant_k3v4_nc`, `turboquant_3bit_nc`), accessed 2026-12-08. <https://github.com/vllm-project/vllm/pull/38479> · <https://github.com/vllm-project/vllm/blob/v0.34.0/vllm/config/cache.py> · Original method: A. Zandieh et al., *TurboQuant: Online Vector Quantization with Near-optimal Distortion Rate*, arXiv:2504.19874. <https://arxiv.org/abs/2504.19874>
[^33]: vLLM Project, *Quantized KV Cache*, page source at v0.34.0 (no mention of TurboQuant) · ggml-org, *llama.cpp*, issue 20977 "Feature Request: TurboQuant support" (closed "not planned" on 2026-08-20), accessed 2026-12-08. <https://github.com/vllm-project/vllm/blob/v0.34.0/docs/features/quantization/quantized_kvcache.md> · <https://github.com/ggml-org/llama.cpp/issues/20977>

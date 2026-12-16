---
title: "💰 What it costs: local AI or online API"
description: "What a local AI costs (purchase, electricity, upkeep) compared with an online API paid per use, and after how many months the machine pays for itself, for the guide's four scenarios."
sidebar:
  order: 5
prices_valid_as_of: "2026-12"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
last_modified: "2026-12-16"
---

> [!tip] In brief
> Cloud AI costs little at startup but a lot at scale. On-premise requires a high initial investment but marginal cost tends toward zero. At December 2026 prices, the break-even point of an SME appliance (Blueprint B) used by about fifteen people is about 9 months against Claude Fable 5.2 or GPT-6.3 Astra, 13 months against GPT-5.5, 19 months against Claude Opus 5.5, and is never reached against the budget tiers billed under $1 per million tokens — including Chinese APIs such as DeepSeek: in 2026, sovereignty, not cost, is the decisive argument for on-premise in an SME.

---

## TCO calculation parameters

Before comparing, align the units. LLM usage is measured in **millions of tokens processed per month** — that is the cloud billing unit, and it is also the right denominator for calculating on-premise cost.

**Cloud side:** providers bill per token (input + output separately). Reference rates captured in October 2026, from budget model to frontier model:

> [!warning] Prices — validity
> Prices captured from **October to December 2026** (snapshot of 2026-10-09; Claude Fable 5.2 and Mistral Large 4 re-checked on 2026-11-20; OpenAI, Groq and Together AI re-checked on 2026-12-14; USD excluding tax; indicative conversion $1 ≈ €0.92). Cloud API prices change frequently: OpenAI launched GPT-5.5 in April 2026 at twice the price of GPT-5.4[^1][^19], Google has scheduled a doubling of Gemini Flash prices on 1 January 2027[^19], Groq withdrew the public price of Llama 3.3 70B[^4].
> Verify official pricing pages before building a business case:
> [OpenAI](https://developers.openai.com/api/docs/pricing) · [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) · [Mistral](https://mistral.ai/pricing) · [Google Gemini](https://ai.google.dev/gemini-api/docs/pricing) · [Groq](https://console.groq.com/docs/models) · [Together AI](https://www.together.ai/pricing)

| API (prices captured 2026-10-09; OpenAI, Groq and Together AI on 2026-12-14; USD excluding tax) | Input rate | Output rate | Model |
| :-- | :-- | :-- | :-- |
| OpenAI GPT-6.3 Astra[^1] | $8.00/M tok | $40.00/M tok | Proprietary, frontier |
| OpenAI GPT-5.5[^1] | $5.00/M tok | $30.00/M tok | Proprietary, high-end (GPT-5 generation) |
| OpenAI GPT-5.6 Sol[^1] | $5.00/M tok | $30.00/M tok | Proprietary, high-end (GPT-5 generation) |
| OpenAI GPT-6.2 Sol[^1] | $2.00/M tok | $10.00/M tok | Proprietary, mid-range |
| OpenAI GPT-6 Luna[^1] | $0.10/M tok | $0.50/M tok | Proprietary, budget |
| Anthropic Claude Fable 5.2 / Mythos 5.2 (since 2026-11-09)[^2] | $8.00/M tok | $40.00/M tok | Proprietary, frontier + (Mythos 5.2 on request, via Anthropic's cyber and life-sciences verification programs) |
| Anthropic Claude Opus 5.5[^2] | $4.00/M tok | $20.00/M tok | Proprietary, high-end |
| Anthropic Claude Sonnet 5.5[^2] | $2.00/M tok | $10.00/M tok | Proprietary, mid-range |
| Anthropic Claude Haiku 5.5 (prompt ≤ 100k)[^2] | $0.10/M tok | $0.50/M tok | Proprietary, budget |
| Mistral Large 4 (API, price since the weights release on 2026-10-29)[^3] | $0.70/M tok ($0.07 cached) | $2.10/M tok | Open weights (Mistral Ecosystem Open-Weight license, modified MIT) |
| Groq (openai/gpt-oss-120b)[^4] | $0.33/M tok | $0.71/M tok | Open weights, cloud (Llama 3.3 70B: quote-based pricing since 2026) |
| Together AI (Muse Glimmer 30B)[^5] | $0.35/M tok | $1.50/M tok | Open weights (Apache 2.0), cloud — one of the models recommended for the Blueprint B appliance |
| Together AI (GLM-5.3)[^5] | $1.26/M tok | $3.96/M tok | Open weights (`glm-5.3` license), cloud |
| DeepSeek V4.1 Flash (DeepSeek API, `deepseek-flash` model, peak hours; captured 2026-10-10)[^11] | $0.30/M tok | $1.20/M tok | Open weights, Chinese cloud — half price off-peak; **data processed in China, outside the EU and the United States** (see [[07-confidentialite/sovereignty-and-privacy\|Sovereignty & Privacy]]) |
| Open-weights cloud API (from GLM-5.3-Flash to GLM-5.3)[^4][^5] | ~$0.15–1.26/M tok | ~$0.50–3.96/M tok | Together AI / Groq range, December 2026 (Kimi K3: $3.00 / $15.00) |

**On-premise side:** cost is fixed (hardware amortization) + variable (electricity, maintenance). No per-token billing.

---

## Reference scenario for comparison

To make the comparison concrete, use a typical SME case:

- **Usage:** 15 active users, ~50 requests/day/user, 30 days per month
- **Average exchange size:** ~1,000 input tokens + ~500 output tokens
- **Monthly volume:** ~22,500 exchanges × 1,500 tokens = **~33.75 M tokens/month**
- **Target model:** Quantized 70B (Q4_K_M) — quality sufficient for most business cases

---

## Blueprint A — Dev Lab (used 24 GB GPU or 64 GB unified memory)

**Suitable usage:** solo developer or team of 2–3 people, 8B to 30B models.

| Item | Amount |
| :-- | :-- |
| Hardware (used RTX 3090/4090 PC, or Mac Studio M5 Max 64 GB at €4,099 incl. VAT, or Framework Desktop 64 GB at €2,209 incl. VAT — French prices captured 2026-12-11)[^7][^8] | €1,500 – €4,100 (4-year amortization) |
| Monthly amortization | ~€30 – €85/month |
| Electricity (150 W × 8 h/day × 30 days × €0.20/kWh, regulated tariff August 2026)[^12] | ~€7/month |
| **Total monthly cost** | **~€40 – €90/month** |

**Cloud equivalent (5 M input tokens + 2.5 M output tokens per month, October 2026 prices; Fable 5.2 captured 2026-11-20, OpenAI on 2026-12-14):**
- Haiku 5.5 or GPT-6 Luna ($0.10 / $0.50): 0.5 + 1.25 = **~$1.75/month (~€2)**
- Sonnet 5.5 or GPT-6.2 Sol ($2 / $10): 10 + 25 = **$35/month (~€32)**
- GPT-5.5 ($5 / $30): 25 + 75 = **$100/month (~€92)**
- Claude Fable 5.2 or GPT-6.3 Astra ($8 / $40): 40 + 100 = **$140/month (~€129)**

> [!note] Break-even point A
> At low volume (< 5 M tokens/month), cloud is often cheaper than a dedicated workstation — except against the most expensive frontier models (Fable 5.2 or GPT-6.3 Astra: ~€129/month versus €40 to €90 on-premise) or if **data sovereignty** is non-negotiable. On-premise is justified from the first token if your data cannot leave your premises.

---

## Blueprint B — SME Appliance (Mac Studio / 128 GB APU)

**Suitable usage:** 10 to 50 users, 70B model, maximum confidentiality.

| Item | Amount |
| :-- | :-- |
| 128 GB appliance (Framework Desktop 128 GB at €3,889 incl. VAT, out of stock, and Mac Studio M5 Max 128 GB at €5,859 incl. VAT, captured 2026-12-11 · DGX Spark 128 GB ≈ $6,950 ≈ €6,400, captured 2026-10-09)[^7][^8][^9] | €3,900 – €6,400, €4,500 retained (4-year amortization) |
| Monthly amortization | ~€95/month |
| Electricity (100 W × 12 h/day × 30 days × €0.20/kWh, regulated tariff August 2026)[^12] | ~€7/month |
| Maintenance, backup, support | ~€50/month |
| **Total monthly cost** | **~€155/month** |

**Cloud equivalent (22.5 M input tokens + 11.25 M output tokens per month, prices of 2026-10-09; DeepSeek captured 2026-10-10, Fable 5.2 and Mistral Large 4 on 2026-11-20, OpenAI and Together AI on 2026-12-14):**
| API choice (capture dates above, $1 ≈ €0.92) | Cloud cost/month | Break-even |
| :-- | :-- | :-- |
| Budget: Haiku 5.5, GPT-6 Luna, Mistral Large 4 ($0.10–0.70 / $0.50–2.10)[^1][^2][^3] | ~€7 – 36/month (Haiku 5.5 or GPT-6 Luna: 2.25 + 5.6 = ~$8) | ❌ Never amortized on cost alone |
| Chinese budget: DeepSeek V4.1 Flash, DeepSeek API ($0.30 / $1.20 at peak hours, half off-peak)[^11] | ~€9 – 19/month (peak hours: 6.75 + 13.5 = ~$20) | ❌ Never amortized on cost alone |
| Open-weights cloud (Together AI Muse Glimmer 30B, $0.35 / $1.50)[^5] | ~€23/month (7.9 + 16.9 = ~$25) | ❌ Never amortized on cost alone |
| Mid-range: Sonnet 5.5, GPT-6.2 Sol ($2 / $10)[^1][^2] | ~€145/month (45 + 112.5 = ~$158) | ~51 months (beyond the amortization period) |
| High-end: Opus 5.5 ($4 / $20)[^2] | ~€290/month | ~19 months |
| OpenAI high-end (GPT-5 generation): GPT-5.5, GPT-5.6 Sol ($5 / $30)[^1] | ~€414/month (112.5 + 337.5 = ~$450) | **~13 months** |
| Frontier: Claude Fable 5.2, GPT-6.3 Astra ($8 / $40)[^1][^2] | ~€580/month (180 + 450 = ~$630) | **~9 months** |

*Break-even = €4,500 of capital / (monthly cloud cost − €57/month of on-premise running cost excluding amortization), formula from the "Calculate your own TCO" section: 4,500 / (580 − 57) ≈ 8.6 months against Fable 5.2; 4,500 / (414 − 57) ≈ 12.6 months against GPT-5.5.*

**Volume changes everything.** With 10 users instead of 15 (22.5 M tokens per month), the same calculation gives about 14 months against Fable 5.2, 21 months against GPT-5.5 and 33 months against Opus 5.5. Redo it with your own usage before buying.

> [!tip] Sovereignty changes the calculation
> For an SME subject to GDPR processing client data, "open-weights cloud is cheaper" is not enough — a third-party host remains a recipient under GDPR. Against budget and open-weights APIs (Haiku 5.5, Mistral Large 4, DeepSeek, Muse Glimmer 30B at Together AI), the on-premise premium is in the range of €120 to €150/month; against high-end and frontier models (GPT-5.5, Opus 5.5, Fable 5.2, GPT-6.3 Astra), on-premise is already cheaper. In the first case, that premium can avoid much higher legal fees.

---

## Blueprint C — Desktop Cluster (Exo / Thunderbolt)

**Suitable usage:** prototyping models > 100B, asynchronous batch processing.

| Item | Amount |
| :-- | :-- |
| 4× Mac mini M5 Pro 64 GB (base 24 GB at €1,999 incl. VAT, 64 GB option on Apple's configurator) or 4× Mac Studio M5 Max 64 GB at €4,099 incl. VAT — French prices captured 2026-10-09 (Mac mini) and 2026-12-11 (Mac Studio)[^7] | ~€9,000 – €16,400 (4-year amortization) |
| Thunderbolt hub + cables | ~€300 |
| Monthly amortization | ~€195 – €350/month |
| Electricity (4 × 30 W × 16 h/day × 30 days × €0.20/kWh, regulated tariff August 2026)[^12] | ~€12/month |
| Maintenance and administration | ~€80/month |
| **Total monthly cost** | **~€285 – €440/month** |

**Cloud equivalent for models > 100B:**

A 256 GB cluster stops at models of about 300 billion parameters in 4-bit, such as GLM-5.3-Flash or DeepSeek V4-Flash (see [[03-stack-logicielle/choose-your-model|Choose your model]]). Online, these models and larger ones that the cluster cannot load (DeepSeek V4.1 Flash, GLM-5.3, Kimi K3) are available via OpenAI-compatible APIs from specialized hosts such as Together AI (Groq does not serve them as of 14 December 2026) at rates often lower than proprietary models — but hosted outside your premises[^4][^5]:

| Service (Together AI captured 2026-12-14; Lambda GPU cloud of 2026-11-19; USD excluding tax) | 100B+ rate | Cost for 33.75 M tok/month (2/3 input) |
| :-- | :-- | :-- |
| Together AI (GLM-5.3-Flash, which also fits on the cluster)[^5] | $0.15 / $0.50/M tok | ~$9 ≈ €8/month |
| Together AI (GLM-5.3)[^5] | $1.26 / $3.96/M tok | ~$73 ≈ €67/month |
| Together AI (Kimi K3)[^5] | $3.00 / $15.00/M tok | ~$236 ≈ €217/month |
| Together AI (DeepSeek V4.1 Flash)[^5] | $0.30 / $1.20/M tok | ~$20 ≈ €18/month |
| On-demand GPU cloud (4× A100 80 GB at $3.19/h, per-GPU price of the 8-GPU instance, or 4× H100 instance at $4.69/h, 24/7)[^6] | ~$9,310 – 13,690/month | ~€8,600 – €12,600/month (≈ €2,900 – €4,200 at 8 h/day) |

> [!note] Break-even point C
> Against 24/7 GPU cloud rental (€8,600 to €12,600/month), the desktop cluster is amortized in one to two months. Against serverless APIs for open-weights models (from GLM-5.3-Flash to Kimi K3 at Together AI: €8 to €217/month for 33.75 M tokens), it is not amortized over its 4 years on cost alone: its advantage is confidentiality, permanent access, and the absence of quotas.

*Calculation: €9,300 to €16,700 of capital / (€8,600/month of GPU cloud − €92/month of cluster running cost excluding amortization) ≈ 1.1 to 2.0 months.*

---

## Blueprint D — Datacenter (HGX 8-GPU)

**Suitable usage:** high-concurrency production, 50+ simultaneous users, strict SLA.

| Item | Amount |
| :-- | :-- |
| 8-GPU NVLink node (HGX H200 or B300 node: on quote, ≈ $300–420k; an 8× RTX PRO 6000 server, $266k OEM list price, costs less but links its GPUs over PCIe, without NVLink)[^13] | ~€280,000 – €390,000 ($1 ≈ €0.92); €400,000 used out of caution, above the range (5-year amortization) |
| Infrastructure (network, cooling) + electricity (~10 kW × 8,760 h × €0.15–0.20/kWh ≈ €13,000 – €17,500/year)[^12] | ~€30,000 – €40,000/year, €35,000 used |
| Monthly hardware amortization | ~€6,700/month |
| Infrastructure + ops | ~€2,900/month |
| Dedicated infrastructure engineer (0.5 FTE) | ~€4,000/month |
| **Total monthly cost** | **~€13,600/month** |

**Cloud equivalent for SaaS production 50+ users:**

| Service | Estimated cost | Comment |
| :-- | :-- | :-- |
| Cloud API (500 M tok/month, 2/3 input, prices of 2026-10-09; Fable 5.2 of 2026-11-20, OpenAI of 2026-12-14)[^1][^2] | ~$120 (Haiku 5.5) to ~$6,700/month (GPT-5.5); ~$9,300 (Fable 5.2, GPT-6.3 Astra) | No custom SLA guarantee; the HGX node only becomes cheaper beyond ~1 G tokens/month against GPT-5.5 (~0.8 G against Fable 5.2 or GPT-6.3 Astra) |
| Dedicated GPU cloud (8× A100 80 GB on-demand, $3.19/GPU-h)[^6] | ~$18,600/month (8× H100 at $4.59/GPU-h: ~$26,800) | Strong SLA, but high cost |
| Reserved GPU cloud (H100, Lambda 1-Click Clusters, 2 weeks to 1 year, 16 GPUs min.)[^6] | ~$32,000 – 36,000/month scaled down to 8 GPUs ($5.54 – 6.16/GPU-h, unchanged as of 2026-11-19) | Commitment; above on-demand pricing at Lambda: request a quote |

> [!note] Break-even point D
> The HGX node becomes competitive after 22 to 39 months versus on-demand dedicated GPU cloud (Lambda prices captured 2026-11-19)[^6], and only beyond about 0.8 to 1 billion tokens per month against a high-end or frontier API (GPT-5.5, Fable 5.2, GPT-6.3 Astra). Its real value is not purely economic: **full control** (data, models, SLA, model evolution), **5-year cost control**, and maximum regulatory compliance.

*Calculation: €400,000 / (€17,100/month of 8× A100 on-demand − €6,900/month of ops and infrastructure) ≈ 39 months; €400,000 / (€24,700/month of 8× H100 on-demand − €6,900) ≈ 22 months. API threshold: €13,600 ≈ $14,800/month ÷ $13.3/M weighted (GPT-5.5) ≈ 1.1 G tokens/month.*

---

## What about a French GPU cloud?

The comparisons above use a US provider (Lambda). Two French hosts publish their hourly prices, noted on 7 December 2026:

| Offer | 1 H100 80 GB GPU | 4 or 8 GPUs | Continuous (730 h/month) | SecNumCloud |
| :-- | :-- | :-- | :-- | :-- |
| OVHcloud Public Cloud (prices excl. VAT)[^16] | €2.80/h (`h100-380` instance) | 4 H100: €11.20/h; 8 H200: €42.00/h | 4 H100: ≈ €8,200/month | These instances are not in the ANSSI catalogue; OVHcloud's qualified offers (SNC Cloud Platform, Bare Metal Pod) are quote-only[^18] |
| Scaleway (the page does not say whether the price is excl. VAT)[^17] | €2.87/h (H100 PCIe) | 8 H100 SXM: €25.33/h | 8 H100 SXM: ≈ €18,500/month | No: Scaleway is absent from the ANSSI catalogue[^18] |

For blueprint C, four H100s at OVHcloud running continuously (≈ €8,200 per month) sit slightly below the range of the US provider cited above (€8,600 to €12,600). The break-even calculation therefore barely changes. What changes is the applicable law: a French host is not subject to US law, but only a SecNumCloud-qualified offer provides the guarantees detailed in [[07-confidentialite/confidential-ai-offers|Confidential AI offers]], and its prices are not public.

## Summary — When to choose what?

```
Monthly token volume          Sovereignty constraint   → Recommended blueprint
─────────────────────────────────────────────────────────────────────────────
< 5 M tokens/month            Low                      → Cloud API (cost < on-prem)
< 5 M tokens/month            Strong (GDPR, trade secret) → Blueprint A or B
5–50 M tokens/month           Moderate                 → Blueprint B if the comparator is a high-end or frontier model (GPT-5.5, Opus 5.5, Fable 5.2, GPT-6.3 Astra); otherwise API
5–50 M tokens/month           Strong                   → Blueprint B mandatory
> 50 M tokens/month           Any                      → Blueprint B or D
100B+ models                  Any                      → Blueprint C (prototyping) or D (prod)
50+ simultaneous users        Strong                   → Blueprint D
```

### 3-year TCO — visual recap

| Blueprint | Cost/month | 3-year total | Equivalent cloud API 3 years (October to December 2026 prices, Lambda GPU cloud of November 2026, $1 ≈ €0.92) |
| :-- | :-- | :-- | :-- |
| A (dev lab, 5 M in + 2.5 M out/month) | ~€40 – €90 | ~€1,400 – €3,200 | ~€60 (Haiku 5.5) / ~€1,160 (Sonnet 5.5, GPT-6.2 Sol) / ~€3,300 (GPT-5.5) / ~€4,600 (Fable 5.2, GPT-6.3 Astra) |
| B (SME, 34 M tok/month) | ~€155 | ~€5,580 | ~€260 (Haiku 5.5) / ~€670 (DeepSeek V4.1 Flash) / ~€820 (Muse Glimmer 30B, Together AI) / ~€5,200 (Sonnet 5.5) / ~€10,400 (Opus 5.5) / ~€14,900 (GPT-5.5) / ~€20,900 (Fable 5.2, GPT-6.3 Astra) |
| C (cluster, 34 M tok/month, 100B+ models) | ~€285 – €440 | ~€10,300 – €15,800 | ~€670 (DeepSeek V4.1 Flash) / ~€2,410 (GLM-5.3, Together AI) / ~€7,800 (Kimi K3, Together AI) / ~€309,000 (4× A100 on-demand 24/7) |
| D (datacenter, 500 M tok/month) | ~€13,600 | ~€489,600 | ~€77,000 (Sonnet 5.5) / ~€221,000 (GPT-5.5) / ~€309,000 (Fable 5.2, GPT-6.3 Astra) / ~€617,000 (8× A100 on-demand) / ~€888,000 (8× H100 on-demand) / ~€1.07M (8× H100 at Lambda 1-Click reserved rate, $5.54/GPU-h) |

*Calculation: monthly cloud cost from sections A to D × 36 months (DeepSeek captured 2026-10-10, Fable 5.2 on 2026-11-20, OpenAI and Together AI on 2026-12-14); GPU cloud: 8× A100 on-demand ≈ $18,630/month at $3.19/GPU-h, 8× H100 on-demand ≈ $26,810/month at $4.59/GPU-h and 8× H100 at the 1-Click reserved rate ≈ $32,350/month at $5.54/GPU-h (Lambda, captured 2026-11-19)[^6].*

> [!warning] Hidden costs not to forget
> - **Training and onboarding** of the team on the on-premise stack
> - **Administration time** (updates, monitoring, backups) — often underestimated
> - **Hardware obsolescence:** 2024–2025 GPUs may not optimally support 2027 models
> - **Memory prices:** contract DRAM +10–15% per quarter in Q4 2026; according to TrendForce (27 November 2026), increases slow through 2027, with a possible plateau in the second half and a decline expected in 2028 (as early as Q4 2027 in its pessimistic scenario)[^15]; DGX Spark 128 GB went from $3,999 to ≈ $6,950, RTX PRO 6000 doubled to $16,000 in one year (see [[02-materiel/stations-multi-gpu|🧩 Stations Multi-GPU]]). A hardware quote is only valid for a few weeks[^9][^14].
> - **Cooling and space costs** for blueprints C and D

---

## Software FinOps: reduce cost per request before hardware

Before investing in more GPUs, two software optimizations reduce the cost per request: sending the LLM only the few most relevant chunks (RAG pre-filtering, reranking), and offloading embeddings and voice transcription to the CPU, which leaves the VRAM for generation. These two levers apply to all blueprints, but their impact is strongest on Blueprints B and D where multi-user concurrency is the sizing factor: see [[03-stack-logicielle/rag-and-agents|RAG & Agents — FinOps section]].

---

## Calculate your own TCO

To build your business case, collect this data:

1. **Token volume/month:** estimate from number of users × requests/day × tokens per exchange
2. **Reference cloud rate:** identify the API matching your required quality level
3. **Hardware amortization:** hardware price / amortization period (36–60 months)
4. **Electricity cost:** power in kW × hours/day × 30 × local kWh rate
5. **Ops cost:** administrator time × daily rate
6. **Break-even point:** `(Hardware cost) / (Monthly cloud cost - Monthly on-prem cost)`

---

## Choosing hardware by phase

The TCO comparison above focuses mainly on **inference** (frozen model, text generation). The required hardware profile changes significantly depending on the model lifecycle phase.

Fine-tuning a model takes more memory than serving it: a GPU fast at inference (RTX 5090, 32 GB of VRAM) cannot fine-tune a 70B model, it takes about 41 GB with 4-bit QLoRA and 164 GB with 16-bit LoRA (minimums published by Unsloth, see [[03-stack-logicielle/local-fine-tuning|Local fine-tuning]]). Conversely, a high-capacity but slow-bandwidth system (e.g. AMD Gorgon Halo at ~273 GB/s) is suboptimal for serving 50 simultaneous users on a 7B model. Full model training remains beyond SMB on-prem scope.

### The "tokens/s per k€" KPI for comparing inference options

To arbitrate between two inference hardware options, the ratio **tokens per second per thousand euros invested** (tokens/s/k€) is more meaningful than raw speed alone.

Direct comparison only makes sense for the **same model and same quantization**.

> [!warning] Limits of the tokens/s/k€ ratio
> This ratio depends strongly on **model**, **quantization**, and **batch size**:
> - **A single user (batch of 1):** memory bandwidth decides generation speed, whatever the type of memory. For a model that fits on all three machines, an RTX 5090 (1,792 GB/s) comes out ahead of a Mac Studio M5 Ultra (1.2 TB/s), itself far ahead of a DGX Spark (273 GB/s): see [[01-fondations/memory-bandwidth|Memory Bandwidth]].
> - **Several users (10 to 50 simultaneous requests):** compute power and room for the [[00-lexique/kv-cache|KV caches]] count more. The advantage goes to dedicated GPUs served by an engine that groups requests (vLLM).
> - **The model must fit in memory on both machines.** A 70B in Q4 (about 40 GB of weights) does not fit on an RTX 5090 (32 GB); it fits on an RTX PRO 6000 (96 GB) or a 128 GB DGX Spark. The DGX Spark 64 GB, available from OEMs since 23 October 2026 starting at $4,999, remains tight for a 70B Q4 with context[^9].

---

## See also

- [[04-blueprints/scenario-a-dev-lab|🛠️ Scenario A — Dev Lab]]
- [[04-blueprints/scenario-b-sme-appliance|🏢 Scenario B — SME Appliance]]
- [[04-blueprints/scenario-c-desktop-cluster|🖥️ Scenario C — Desktop Cluster]]
- [[04-blueprints/scenario-d-datacenter|🏭 Scenario D — Datacenter]]
- [[07-confidentialite/sovereignty-and-privacy|🔒 Sovereignty & Privacy]]
- [[06-mise-en-oeuvre/evaluate-local-model|🧪 Evaluate a local model]]

---

## 📚 Sources and References

[^1]: OpenAI, *API pricing* (GPT-6.3 Astra, GPT-6.2 Sol, GPT-6 Luna) and the *GPT-5.5* and *GPT-5.6 Sol* model pages, re-checked on 2026-12-14. <https://developers.openai.com/api/docs/pricing> · <https://developers.openai.com/api/docs/models/gpt-5.5> · <https://developers.openai.com/api/docs/models/gpt-5.6-sol>
[^2]: Anthropic, *Pricing* (2026-10-09); Anthropic, *Claude Fable 5.2 and Mythos 5.2*, 2026-11-09. <https://platform.claude.com/docs/en/about-claude/pricing> · <https://www.anthropic.com/claude-fable-and-mythos-5-2>
[^3]: Mistral AI, *Pricing*, captured 2026-10-09; Mistral AI, *Mistral Large 3*, accessed 2026-11-20. <https://mistral.ai/pricing> · <https://docs.mistral.ai/models/mistral-large-3-25-12> · Mistral AI, announcement of the Mistral Large 4 weights release, 2026-10-29. <https://mistral.ai/news/mistral-large-4-oss/> · <https://docs.mistral.ai/models/mistral-large-4-0>
[^4]: Groq, *GroqCloud — Models*, captured 2026-12-14. <https://console.groq.com/docs/models>
[^5]: Together AI, *Pricing* and *Deprecations*, captured 2026-12-14. <https://www.together.ai/pricing> · <https://docs.together.ai/docs/deprecations>
[^6]: Lambda, *GPU Cloud Pricing*, captured 2026-11-19. <https://lambda.com/pricing>
[^7]: Apple, *Mac Studio* and *Mac mini* — Apple Store France: Mac Studio configurator, captured 2026-12-11; *Mac mini*, captured 2026-10-09. <https://www.apple.com/fr/shop/buy-mac/mac-studio> · <https://www.apple.com/fr/shop/buy-mac/mac-mini>
[^8]: Framework, *Framework Desktop — AMD Ryzen AI Max+ 395*, captured 2026-12-11. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax300>
[^9]: ServeTheHome, *NVIDIA DGX Spark 64GB Launched and Big 128GB GB10 Price Increases*, 2026-10-03. <https://www.servethehome.com/nvidia-dgx-spark-64gb-launched-and-big-128gb-gb10-price-increases/> · NVIDIA Blog, *NVIDIA DGX Spark 64GB Gives Developers More Ways to Build and Scale Local AI*, 2 October 2026. <https://blogs.nvidia.com/blog/local-ai-dgx-spark-64gb-sync/>
[^11]: DeepSeek, *Models & Pricing*, captured 2026-10-10. <https://api-docs.deepseek.com/quick_start/pricing> · DeepSeek, *Privacy Policy*, 2026-02-10. <https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html>
[^12]: EDF, *Tarif Bleu — offre d'électricité au tarif réglementé*, captured 2026-10-09. <https://particulier.edf.fr/fr/accueil/electricite-gaz/offres-electricite/tarif-bleu.html>
[^13]: AMD, *AAI 2026: AMD Delivers Full-Stack Compute for the Agentic AI Era*, 23 July 2026. <https://ir.amd.com/news-events/press-releases/detail/1294/aai-2026-amd-delivers-full-stack-compute-for-the-agentic-ai-era>
[^14]: TrendForce, press release of 30 September 2026. <https://www.trendforce.com/presscenter/news/20260930-13258.html>
[^15]: TrendForce, press release of 27 November 2026. <https://www.trendforce.com/presscenter/news/20261127-13327.html>
[^16]: OVHcloud, public price catalogue, accessed 2026-12-07. <https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=FR>
[^17]: Scaleway, *GPU Instances pricing*, accessed 2026-12-07. <https://www.scaleway.com/en/pricing/gpu/?zone=fr-par-2>
[^18]: ANSSI, *Catalogue of qualified products and services* (updated 03/12/2026: OVH "SNC Cloud Platform" and "Bare Metal Pod", Outscale "IaaS Cloud on Demand"). <https://messervices.cyber.gouv.fr/visas/catalogue-produits-services-profils-de-protection-sites-certifies-qualifies-agrees-anssi.pdf>
[^19]: OpenAI, *GPT-5.4* model page ($2.50 / $15); Google, *Gemini API — Pricing*, accessed 2026-12-15. <https://developers.openai.com/api/docs/models/gpt-5.4> · <https://ai.google.dev/gemini-api/docs/pricing>

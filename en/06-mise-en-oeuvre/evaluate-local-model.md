---
title: "🧪 Evaluate a local model"
description: Practical protocol to compare local LLMs on quality, factuality, hallucinations, RAG, code editing, and performance.
sidebar:
  order: 2
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

Choosing a local model is not about picking the first name at the top of a leaderboard. A model can excel at math, be mediocre at domain-specific French, fast but hallucinated, or very good at RAG but risky for editing a repository.

> [!warning] Basic rule
> Never evaluate a model "in general." Evaluate it on **your task**, **your documents**, **your hardware**, and **your acceptance thresholds**.

---

## Three levels of evaluation

### 1. Public benchmarks

Public benchmarks give a first orientation, but their predictive value for enterprise use is **severely limited in 2026**.

> [!warning] The contamination problem
> Large static benchmarks — MMLU, HumanEval, MATH — are now considered **saturated and potentially contaminated**: part of their test data has leaked into training corpora of recent models. Comparing Qwen3.8 and Muse Glimmer on MMLU says almost nothing about real behavior in your business context. A model can score 90% on MMLU and produce dangerous hallucinations on your internal documents.

Benchmarks remain useful for **roughly sorting** model families, or for checking very targeted capabilities (formal reasoning, syntactically correct code). For that, prefer **domain-specific** tests and evaluations on real data (SWE-bench for code, for example, because it measures on real GitHub issues, not memorizable exercises).

| Family | Examples | Real utility | Limits |
| :-- | :-- | :-- | :-- |
| General knowledge | MMLU, MMLU-Pro, GPQA Diamond | rough sort between families | MMLU saturated and contaminated; MMLU-Pro and GPQA still discriminate (Q4 2026) but do not predict domain work |
| Math / reasoning | GSM8K, MATH | check formal logic | not representative of prose tasks |
| Instruction following | IFEval, MT-Bench | conversational quality | results vary by language |
| Factuality | TruthfulQA, FActScore, HaluEval | resistance to false beliefs | measures general factuality, not your domain |
| Code | HumanEval, MBPP, SWE-bench Pro, Terminal-Bench | generation/editing ability | SWE-bench Verified has been saturated since 2026; prefer SWE-bench Pro V2[^7] |
| Holistic evaluation | HELM | multi-metric profile | useful as complement, not replacement for domain tests |

HELM reminds us that a model is not simply "good" or "bad": it has a profile — accuracy, robustness, calibration, bias, toxicity, efficiency[^1]. But even a favorable HELM profile guarantees nothing on your data.

Composite indices change methodology without renaming the site: Artificial Analysis's Intelligence Index moved to v4.3 on 7 September 2026 (Terminal-Bench 2.1 → 4.0, τ³-Banking replaced by AutomationBench-AA, 45% private tasks); two scores taken before and after are not comparable. Always note the index version next to the score[^8].

> [!note] What a leaderboard really tells you
> It tells you how the model performs on questions chosen by its authors, often in English, with a normalized answer format. It says nothing about your internal documents, target language, citation requirements, output format, or VRAM budget.
>
> **The only evaluation that matters for SMB/enterprise deployment is a golden dataset built from your own use cases.**

### 2. Your domain test bench

The real comparison starts with a **golden dataset**: a small set of representative questions, validated by a competent human.

A good test set contains:

- 20 to 50 simple questions where the expected answer is clear;
- 20 to 50 hard, ambiguous, or trap questions;
- 10 to 20 "do not answer" cases: missing information, out-of-scope request, conflict between sources;
- a few long questions that test context window and [[00-lexique/kv-cache|KV Cache]];
- mandatory output formats: JSON, table, short summary, source citation.

For each question, store:

| Field | Example |
| :-- | :-- |
| `question` | "What is the procedure for validating an agent PR?" |
| `expected_source` | document path or reference excerpt |
| `expected_answer` | short answer or grading criteria |
| `risk` | low, medium, critical |
| `type` | RAG, reasoning, summary, extraction, refusal |

### 3. Human validation

Automatic scores speed up triage, but the final decision must remain human for critical uses.

> [!tip] Good protocol
> Score responses blind: the reviewer does not know which model answered. Otherwise the model brand quickly biases judgment.

---

## Which KPIs to measure?

### Response quality

| KPI | Question |
| :-- | :-- |
| Accuracy | Is the answer correct? |
| Completeness | Does it cover essential elements? |
| Coherence | Does it contradict itself between paragraphs or turns? |
| Instruction adherence | Does it follow the requested format? |
| Appropriate refusal | Does it say "I don't know" when the source is missing? |

### Hallucinations and factuality

TruthfulQA tests a model's ability to avoid false but plausible answers, often learned by imitating human text[^2]. FActScore goes further on long text: it splits the answer into atomic facts and checks what proportion is supported by a reliable source[^3].

For an internal guide, the most useful KPI is often:

$$\text{Critical hallucination rate} = \frac{\text{dangerously false answers}}{\text{total answers}}$$

A critical hallucination is not just an error: it is an answer that could trigger a bad business decision.

### RAG

For a [[00-lexique/rag|RAG]] architecture, split the problem in two:

| Component | KPI |
| :-- | :-- |
| Retrieval | context precision, context recall, correct source rate in top-k |
| Generation | faithfulness, answer relevancy, correct citation |

RAGAS proposes evaluating faithfulness of the answer to context, answer relevance, and quality of retrieved context, without always requiring a human reference answer[^4].

### Code and agents

For a custodian agent or a command-line coding tool (OpenCode, Goose, Codex CLI, OpenHands or an ACP harness), completion benchmarks are not enough. Test real editing:

- does the patch compile?
- do tests pass?
- is the diff minimal?
- does the model respect allowed files?
- does it break Markdown, YAML frontmatter, or wikilinks?
- does it loop on the same fix?

SWE-bench measures this capability from real GitHub issues: the model must produce a patch and the repo tests serve as arbiter[^5]. Use the **Pro V2** variant (Scale, September 2026): the Verified variant is saturated (97% at the top), not merely contaminated, and is no longer run by independent evaluators[^7]. That is much closer to a maintenance agent than a simple function-generation benchmark.

### Local performance

Even if this chapter focuses mainly on quality, always measure:

- [[00-lexique/ttft|TTFT]];
- [[00-lexique/tokens-per-second|tokens/s]];
- VRAM used at idle and under load;
- [[00-lexique/kv-cache|KV Cache]] consumption;
- throughput at the actual context depth of the use case, not only at empty context (see [[01-fondations/kv-cache-and-context|💾 KV Cache & context]]);
- throughput with 1, 5, 20 simultaneous users;
- stability after 1 hour of load.

---

## Use an AI as judge?

Yes, but carefully.

The judge model (*LLM-as-a-judge*) is useful to pre-sort many open-ended responses. Work around MT-Bench and Chatbot Arena shows that a strong judge can approach human agreement on conversational preferences, but with documented biases: answer position, verbosity, preference for its own model family[^6].

> [!warning] Do not delegate the final verdict
> An LLM judge can help score, explain, triage, and detect inconsistencies. It does not replace human validation on critical cases.

Good practices:

1. Use an explicit rubric: accuracy, source, format, concision, risk.
2. Ask for a short justification, not only a score.
3. Compare in double-blind: anonymized models A/B.
4. Reverse answer order to detect position bias.
5. Do not use the same model as candidate and judge.
6. Manually review a sample of decisions.

---

## Concrete 7-step protocol

### Step 1 — Define the task

Examples:

- RAG assistant for HR documents;
- custodian agent that fixes a Markdown vault;
- legal summary;
- JSON extraction from invoices;
- level-1 internal support.

### Step 2 — Define acceptance thresholds

Example for a document assistant:

| KPI | Threshold |
| :-- | :-- |
| Answer with correct source | ≥ 95% on simple questions |
| Critical hallucination | 0 tolerated |
| Correct refusal when source missing | ≥ 90% |
| TTFT | < 2 s |
| Throughput | ≥ 10 tokens/s per interactive user |

### Step 3 — Build the golden dataset

Start small. A CSV or JSONL file is enough:

```json
{"id":"rag-001","question":"Which scenario fits 10 users on a 70B model?","expected_source":"04-blueprints/scenario-b-sme-appliance.md","risk":"medium","type":"rag"}
```

### Step 4 — Fix parameters

To compare fairly:

- same system prompt;
- same temperature;
- same context size, set explicitly and verified: otherwise the engine picks a default value, often too small for an agent;
- same quantization;
- same inference engine;
- same hardware;
- same model version.

### Step 5 — Run multiple passes

A single pass is not enough. LLMs are non-deterministic whenever temperature is above zero.

For critical tasks, run at least 3 passes and note:

- average score;
- worst answer;
- variability between runs;
- recurring errors.

### Step 6 — Analyze errors

Classify each error:

| Category | Example |
| :-- | :-- |
| Retrieval miss | The right document was not retrieved |
| Hallucination | The model invents a non-existent policy |
| Bad format | Invalid JSON, broken table |
| Overconfidence | Answers when the source is missing |
| Faulty reasoning | Good source, wrong conclusion |
| Regression | Old model answered correctly, new one fails |

### Step 7 — Decide

The best model is rarely the largest. The right model is the one that meets thresholds, fits your [[00-lexique/vram|VRAM]], respects confidentiality, and stays operable.

> [!tip] Practical decision
> Keep a small fast model for simple tasks, a stronger model for decisions or editing, and a regression protocol so quality is not lost on updates.

---

## Tools, wired to a local model

All of these install locally and talk to Ollama or vLLM. Status as of 7 December 2026.

| Tool | License, version | What it is for | Plugging in the local model | Data sent out |
| :-- | :-- | :-- | :-- | :-- |
| **lm-evaluation-harness** (EleutherAI) | MIT, 0.4.13 (31 August 2026) | replaying public benchmarks (GSM8K, MMLU-Pro…) identically on your quantization | `--model local-completions` with `base_url=http://…:8000/v1/completions`, or `--model vllm` | nothing documented |
| **Inspect AI** (UK AI Security Institute) | MIT, 0.3.295 (4 December 2026) | agent and safety evaluations, more than 200 ready-made evaluations | `--model ollama/<model>`; `vllm/<model>` with `VLLM_BASE_URL` for an already running server | nothing documented |
| **promptfoo** | MIT, 0.127.0 (2 December 2026); acquired by OpenAI (announced 9 March 2026), remains open source | prompt tests in CI (YAML), red teaming | provider `ollama:chat:<model>`, or `openai:chat:<model>` with `apiBaseUrl` pointing to vLLM | usage telemetry by default (`PROMPTFOO_DISABLE_TELEMETRY=1`); red-teaming attack generation goes through a remote service by default (`PROMPTFOO_DISABLE_REDTEAM_REMOTE_GENERATION=true`) |
| **DeepEval** (Confident AI) | Apache 2.0, 4.3.7 (1 December 2026) | pytest-style tests, RAG and agent metrics judged by an LLM | `deepeval set-ollama --model=<model>` or `deepeval set-local-model --base-url=http://localhost:8000/v1/` | PostHog telemetry by default (`DEEPEVAL_TELEMETRY_OPT_OUT=1`); the Confident AI platform is optional |
| **RAGAS** | Apache 2.0, 0.4.4 (14 November 2026); repository moved to `vibrantlabsai` | RAG metrics (faithfulness, relevance, context recall), test set generation | OpenAI client pointed at `http://localhost:11434/v1`, or LiteLLM adapter | anonymous statistics by default (`RAGAS_DO_NOT_TRACK=true`, the value `1` is not enough) |
| **garak** (NVIDIA) | Apache 2.0, 0.18.0 (4 December 2026) | vulnerability scanner: more than 190 probes (prompt injection, jailbreak, data leakage…) | `--target_type ollama --target_name <model>`, or any OpenAI-compatible API | not verified |

Sources: GitHub repositories and documentation of each project[^9][^10][^11][^12][^13][^14].

A few precautions:

- **The judge.** DeepEval and RAGAS have an LLM grade the answers, and their getting-started examples use an OpenAI model with `OPENAI_API_KEY`. If that key is lying around in the environment, your questions and documents go to OpenAI: configure the local model *before* the first run, and run the evaluation without that variable. DeepEval warns that its metrics are "optimized for OpenAI's models": a small local judge grades less well (see [[00-lexique/llm-as-a-judge|LLM-as-a-judge]]).
- **Log-probabilities.** lm-evaluation-harness can only run multiple-choice questions (MMLU and others) if the server returns the prompt's log-probabilities: go through vLLM's `/v1/completions` endpoint, not a chat API.
- **Telemetry.** Turn it off in the evaluation machine's configuration: even without content, it reveals that an evaluation tool is running at your site and at what rate.

**Evaluate security too.** Before going to production, run the model and the complete application (with RAG and tools) through a scanner such as garak or promptfoo's red teaming. What is tested: prompt injection, instruction bypass, leakage of the system prompt or data. A clean result does not prove the absence of flaws (see [[06-mise-en-oeuvre/local-inference-security|the security page]], section 7). Its main use is as a regression test when you change model or system prompt.

---

## Decision matrix

| Need | Priority metric | Useful public benchmark | Essential local test |
| :-- | :-- | :-- | :-- |
| General chat | human preference, instruction following | MT-Bench, Arena (formerly Chatbot Arena), IFEval/IFBench | anonymized domain conversations |
| Document RAG | faithfulness, context recall | RAGAS | sourced questions on your documents |
| Code agent | correct patch, tests pass | SWE-bench Pro V2, Terminal-Bench | simulated PRs on your repo |
| Legal / medical summary | factuality, critical omissions | FActScore, TruthfulQA | expert human review |
| SMB deployment | TTFT, tokens/s, stability | engine benchmarks | concurrent load on target hardware |

---

## See also

- [[01-fondations/quantization-4bit-8bit|4-bit & 8-bit quantization]]
- [[03-stack-logicielle/rag-and-agents|RAG & Agents]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|Coding agents: comparison]]
- [[00-lexique/benchmark-llm|LLM benchmark]]
- [[00-lexique/llm-as-a-judge|LLM-as-a-judge]]
- [[00-lexique/ragas|RAGAS]]

## Progressive deployment strategy

Beyond out-of-production evaluation, progressive rollout reduces the risk of exposing users to an uncontrolled model. Three sequential phases constitute the recommended pattern.

### Phase 1 — Mock-First

Before connecting a real LLM, all async infrastructure (API, queue, workers, frontend reactions) is validated with deterministic mock responses. This phase verifies that the system handles latency correctly and that the interface degrades gracefully — without introducing the non-determinism of a real model.

### Phase 2 — Shadow Mode

The real LLM is connected to production traffic, but its outputs are **only logged** — never shown to users. This phase measures:

- JSON formatting error rate (does the model reliably respect the output schema?);
- p95 latency under real load;
- RAG relevance (are retrieved documents useful for the query?).

Typical duration: 1 to 2 weeks on real traffic before moving to the next phase.

### Phase 3 — Human-in-the-Loop activation

AI results become visible to users. Any write action (auto-classification, pre-fill, content modification) requires explicit human confirmation before execution. This is the last safety barrier before full automation.

```mermaid
flowchart LR
    A[Mock-First] --> B[Shadow Mode]
    B --> C{Metrics OK?}
    C -- No --> B
    C -- Yes --> D[HITL activation]
    D --> E{Confidence ≥ threshold?}
    E -- No --> F[Silent degradation]
    E -- Yes --> G[Automatic action]
```

## Sources

[^1]: Stanford CRFM, *Holistic Evaluation of Language Models (HELM)*. <https://crfm.stanford.edu/helm/>
[^2]: Lin, Hilton, Evans, *TruthfulQA: Measuring How Models Mimic Human Falsehoods*, 2021. <https://arxiv.org/abs/2109.07958>
[^3]: Min et al., *FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation*, EMNLP 2023. <https://aclanthology.org/2023.emnlp-main.741/>
[^4]: Es et al., *RAGAS: Automated Evaluation of Retrieval Augmented Generation*, EACL 2024. <https://aclanthology.org/2024.eacl-demo.16/>
[^5]: Jimenez et al., *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?*, ICLR 2024. <https://www.swebench.com/original.html>
[^6]: Zheng et al., *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*, NeurIPS 2023. <https://arxiv.org/abs/2306.05685>
[^7]: Vals AI, *SWE-bench Verified* ("performance on this benchmark has saturated, we no longer run this benchmark on new model releases", top 97.0%), updated 2026-09-01. <https://www.vals.ai/benchmarks/swebench>; Scale AI, *SWE-Bench Pro V2* (642 tasks, 11 repositories), 2026-09-22. <https://labs.scale.com/leaderboard/swe_bench_pro_public_v2>
[^8]: Artificial Analysis, *Intelligence Index v4.3* (Terminal-Bench 4.0, AutomationBench-AA, 45% private tasks), 2026-09-07. <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3>
[^9]: EleutherAI, *lm-evaluation-harness* (MIT; 0.4.13 of 2026-08-31; "use the `local-completions` model type"; "Models which do not supply logits or logprobs can be used with tasks of type `generate_until` only"), accessed on 2026-12-07. <https://github.com/EleutherAI/lm-evaluation-harness>
[^10]: UK AI Security Institute, *Inspect* (MIT; 0.3.295 of 2026-12-04; "over 200 pre-built evaluations"; `ollama/` and `vllm/` providers), accessed on 2026-12-07. <https://inspect.aisi.org.uk/providers.html>
[^11]: promptfoo, *Promptfoo is joining OpenAI* (2026-03-09: "Promptfoo will remain open source"), <https://www.promptfoo.dev/blog/promptfoo-joining-openai/> ; *Telemetry* ("promptfoo collects basic usage telemetry by default"), <https://www.promptfoo.dev/docs/configuration/telemetry/> ; *Red team configuration* ("By default, promptfoo uses a remote service for generating adversarial inputs"), <https://www.promptfoo.dev/docs/red-team/configuration/>, accessed on 2026-12-07.
[^12]: Confident AI, *DeepEval* (Apache 2.0; 4.3.7 on PyPI of 2026-12-01), <https://github.com/confident-ai/deepeval> ; *Data privacy* ("By default, `deepeval` uses PostHog to track only very basic telemetry data"; `DEEPEVAL_TELEMETRY_OPT_OUT=1`), <https://deepeval.com/docs/data-privacy>, accessed on 2026-12-07.
[^13]: Vibrant Labs, *Ragas* (Apache 2.0; 0.4.4 of 2026-11-14; "To opt-out, set the `RAGAS_DO_NOT_TRACK` environment variable to `true`"), accessed on 2026-12-07. <https://github.com/vibrantlabsai/ragas>
[^14]: NVIDIA, *garak* (Apache 2.0; 0.18.0 of 2026-12-04; "more than 190 probes … covering hallucination, data leakage, prompt injection"), accessed on 2026-12-07. <https://github.com/NVIDIA/garak>

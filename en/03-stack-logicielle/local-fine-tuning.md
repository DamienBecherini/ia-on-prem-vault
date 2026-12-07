---
title: "🎯 Local fine-tuning: when it is worth it, and when RAG is enough"
description: "Fine-tuning an open model on a single card with LoRA or QLoRA: what it is for (tone, format, vocabulary, repetitive tasks) and what it is not for (teaching it your documents), memory and data needed, tools, deployment, licenses, the AI Act and GDPR."
sidebar:
  order: 5
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "03-stack-logicielle/rag-and-agents"
  - "03-stack-logicielle/choose-your-model"
---

> [!tip] In brief
> Fine-tuning changes the way a model answers: its tone, the format of its outputs, its business vocabulary, or its accuracy on a narrow, repetitive task. It is not meant to teach it the content of your documents: for that, [[00-lexique/rag|RAG]] does better, at lower cost, and stays up to date. Try a good prompt with a few examples first, then RAG. If that is not enough, a [[00-lexique/lora|LoRA]] fine-tune fits on a single graphics card, with a few hundred to a few thousand carefully prepared examples.

State as of 7 December 2026. Versions, settings and memory requirements come from each project's documentation, read at the source that day. No fine-tuning run was carried out for this guide.

## 🧭 Fine-tuning or RAG?

| What you want | The right answer |
| :-- | :-- |
| The model answers from your documents, procedures, price lists | **RAG**: documents stay up to date, each answer can cite its source |
| It knows new facts (products, customers, recent decisions) | **RAG**; fine-tuning learns new facts poorly |
| A consistent house tone or style | System prompt first; **fine-tuning** if the prompt does not hold over time |
| A strict output format (JSON, minutes template) | The engine's structured output first; **fine-tuning** if errors persist |
| A business vocabulary or jargon that is poorly understood | **Fine-tuning**, often with RAG for the facts |
| A narrow, repetitive task (classifying emails, extracting fields) | **Fine-tuning** of a small model, which can then replace a large one |

Two studies explain the first row. Ovadia et al. compare the two approaches for getting a model to acquire knowledge: "RAG consistently outperforms it", whether the facts were already seen in training or are entirely new[^1]. Gekhman et al. show that examples carrying new facts are learned slowly and, once learned, increase the model's tendency to hallucinate: a model acquires its knowledge mostly during pre-training, and fine-tuning teaches it how to use it[^2]. The first study covers unsupervised fine-tuning (raw text), the second question-answer pairs: the practical conclusion is the same.

## ⚙️ LoRA and QLoRA in brief

Full fine-tuning rewrites all of the model's weights: out of reach for a small business beyond a few billion parameters. **LoRA** freezes the original weights and trains only small matrices added to each layer; on GPT-3 175B, its authors cut the number of trained parameters by 10,000 times and GPU memory by 3 times, with no additional inference latency once the adapter is merged[^3]. The result is an **adapter** of about 100 MB, to be applied on top of the base model[^7].

**QLoRA** does the same on a base model loaded in 4 bits: its authors fine-tune a 65B model on a single 48 GB card, "while preserving full 16-bit finetuning task performance"[^4].

The trade-off: LoRA learns less than full fine-tuning on a new domain (code, mathematics), but forgets less of what the model already knew how to do[^5]. For giving a tone or a format, that is rather an advantage.

## 💾 How much memory

Minimums published by Unsloth, which warn that some models need more[^7]:

| Model size | QLoRA (4-bit) | LoRA (16-bit) |
| :-- | --: | --: |
| 8B | 6 GB | 22 GB |
| 14B | 8.5 GB | 33 GB |
| 27B | 22 GB | 64 GB |
| 32B | 26 GB | 76 GB |
| 70B | 41 GB | 164 GB |

LLaMA-Factory gives similar estimates for 4-bit QLoRA (6 GB for 7B, 24 GB for 30B, 48 GB for 70B)[^8]. In practice, a 24 GB card fine-tunes a model up to about 27B with QLoRA; a 48 GB card goes up to 70B (see [[02-materiel/stations-multi-gpu|multi-GPU workstations]] for cards and their prices). On a Mac, MLX-LM fine-tunes with LoRA or QLoRA in unified memory[^12].

## 📚 How much data

- Unsloth recommends "a bare minimum of at least 100 rows", and more than 1,000 rows for good results[^7].
- LIMA obtained a quality conversational model with 1,000 carefully chosen examples: pre-training provides the knowledge, and a few examples are enough to fix the shape of the answers[^6].
- Quality matters more than quantity: examples that have been reviewed, are consistent with each other and are representative of real cases. Keep a share of the examples aside that will never be used for training, to measure the result.

Evaluate the base model and the fine-tuned model on the same test set, using the method in [[06-mise-en-oeuvre/evaluate-local-model|Evaluate a local model]]: a fine-tune can improve the target task and degrade everything else.

## 🛠️ The tools

| Tool | License, version | Interface | Hardware | To Ollama or llama.cpp | Data sent out |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **Unsloth** | Apache 2.0 for the core, AGPL-3.0 for the Studio interface; 2026.12.4 on PyPI | desktop app, web interface (Studio) or Python code | NVIDIA since 2018, AMD, Intel, Mac | `save_pretrained_gguf` directly produces a GGUF | environment statistics by default (`UNSLOTH_DISABLE_STATISTICS`) |
| **LLaMA-Factory** | Apache 2.0; 0.9.5 (30 May 2026) | web interface (LlamaBoard) or YAML file | NVIDIA, AMD (ROCm), Ascend | merge (`llamafactory-cli export`), then llama.cpp conversion | nothing documented |
| **Axolotl** | Apache 2.0; 0.21.1 (27 October 2026) | YAML file, command line | NVIDIA (Ampere or newer), AMD | `axolotl merge-lora` then `axolotl export` (GGUF) | **telemetry enabled by default** (`AXOLOTL_DO_NOT_TRACK=1`) |
| **PEFT + TRL** (Hugging Face) | Apache 2.0; PEFT 0.22.0, TRL 1.19.0 (November 2026) | Python libraries, TRL command line | depends on PyTorch | merge, then llama.cpp conversion | Hugging Face libraries telemetry (`HF_HUB_DISABLE_TELEMETRY=1`) |
| **MLX-LM** | MIT; 0.32.2 (16 October 2026) | command line (`mlx_lm.lora`) | Apple Silicon Mac | GGUF export limited to Llama- and Mistral-style architectures | nothing documented |

Sources: repositories and documentation of each project[^7][^8][^9][^10][^12].

For a first try on an NVIDIA machine, **Unsloth** is the most direct: graphical interface, published memory requirements, recent models supported (Qwen4, Qwen3.8, Gemma 4, gpt-oss), and built-in GGUF export. Prefer **LLaMA-Factory** for a web interface without depending on a single vendor, and **Axolotl** for reproducible YAML configurations (with its telemetry turned off). If you expose Unsloth's Studio interface on the network, its documentation warns that its server-side tools are active by default: add `--disable-tools`[^7].

> [!warning] No longer a choice: torchtune
> PyTorch's library is no longer developed: "Torchtune is no longer actively maintained". Last release: 0.6.1, April 2025[^11].

> [!note] Turn off telemetry before training
> Several of these tools report their environment or usage by default. On a machine that sees your data, set `UNSLOTH_DISABLE_STATISTICS=1`, `AXOLOTL_DO_NOT_TRACK=1` and `HF_HUB_DISABLE_TELEMETRY=1` (or `HF_HUB_OFFLINE=1` once the models are downloaded)[^7][^10].

## 🚀 Serving the fine-tuned model

Two ways: keep the adapter separate and load it alongside the base model, or **merge** it into the weights to get a complete model.

- **vLLM** loads one or more adapters on a single base model; each appears as a separate model in the API:

```bash
vllm serve Qwen/Qwen3.8-27B \
  --enable-lora \
  --lora-modules meeting-minutes=/srv/adapters/meeting-minutes \
  --max-lora-rank 64
```

  Hot-loading of adapters (`VLLM_ALLOW_RUNTIME_LORA_UPDATING`) should be avoided in production: the vLLM documentation warns that it "comes with security risks"[^13].
- **llama.cpp** loads an adapter in GGUF format with `--lora`, after conversion by `convert_lora_to_gguf.py`; `llama-export-lora` merges it into the base model[^14].
- **Ollama no longer loads adapters.** The `ADAPTER` instruction disappeared from the Modelfile documentation in September 2026, and the code of version 0.40.21 (4 December 2026) refuses creation: "LoRA adapters are no longer supported"[^15]. Merge the adapter (Unsloth's GGUF export, `llamafactory-cli export`, `axolotl merge-lora`), then import the complete model. Tutorials that show `ADAPTER ./adapter.gguf` are out of date.

Store adapters together with their training set, the base model version and the evaluation results: an adapter only works with the exact base model it was trained on.

## ⚖️ Licenses, the AI Act and GDPR

**Licenses.** A fine-tuned model is a derivative of the base model, and its license follows:

- Apache 2.0 (Qwen, Inkling, Bienenelfe…): derivatives allowed with no naming condition; keep the license and the original notices[^16].
- Llama: a fine-tuned model "which is distributed or made available" must have a name beginning with "Llama"[^17].
- Gemma: a fine-tuned model is a "Model Derivative"; if it is distributed, including as a service through an API, Google's usage restrictions must be passed on[^18].

For strictly internal use, these distribution conditions do not apply, but the base model's usage license still does.

**AI Act.** According to the Commission's guidelines on general-purpose AI models, whoever fine-tunes a model becomes the provider of the modified model only if the modification significantly changes its capabilities. The indicative criterion: fine-tuning compute greater than a third of the original model's training compute. The Commission notes that "currently few modifications may meet the criterion", and the obligations of such a provider are then limited to the modification[^19]. A LoRA fine-tune of a few hours on one card stays very far below it. The organization that uses the fine-tuned model remains a deployer, with the obligation of [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy#AI literacy (Article 4): the day-one obligation|AI literacy]] (Article 4).

**GDPR.** If the training examples contain personal data (emails, minutes, exchanges with customers), this is a processing operation in its own right, with its own legal basis. The CNIL points out that fine-tuning, like training, « peut conduire à la mémorisation des données d'apprentissage » (in French; "can lead to the memorization of training data"), and therefore to the model reproducing them[^20]. It gives the example of a platform wanting to fine-tune a model on its users' exchanges: they do not expect it, so their consent is required[^21]. The simplest course is still to pseudonymize or exclude the personal data from the examples: to learn a tone or a format, they are rarely useful.

## See also

- [[03-stack-logicielle/rag-and-agents|RAG & Agents]]
- [[03-stack-logicielle/choose-your-model|Choosing your model]]
- [[06-mise-en-oeuvre/evaluate-local-model|Evaluate a local model]]
- [[00-lexique/lora|LoRA]]
- [[01-fondations/quantization-4bit-8bit|Quantization 4-bit & 8-bit]]

## Sources

[^1]: Ovadia et al., *Fine-Tuning or Retrieval? Comparing Knowledge Injection in LLMs*, arXiv 2312.05934 ("while unsupervised fine-tuning offers some improvement, RAG consistently outperforms it, both for existing knowledge encountered during training and entirely new knowledge"), accessed 2026-12-07. <https://arxiv.org/abs/2312.05934>
[^2]: Gekhman et al., *Does Fine-Tuning LLMs on New Knowledge Encourage Hallucinations?*, arXiv 2405.05904 ("as the examples with new knowledge are eventually learned, they linearly increase the model's tendency to hallucinate"), accessed 2026-12-07. <https://arxiv.org/abs/2405.05904>
[^3]: Hu et al., *LoRA: Low-Rank Adaptation of Large Language Models*, arXiv 2106.09685 ("LoRA can reduce the number of trainable parameters by 10,000 times and the GPU memory requirement by 3 times"; "no additional inference latency"), accessed 2026-12-07. <https://arxiv.org/abs/2106.09685>
[^4]: Dettmers et al., *QLoRA: Efficient Finetuning of Quantized LLMs*, arXiv 2305.14314 ("finetune a 65B parameter model on a single 48GB GPU while preserving full 16-bit finetuning task performance"), accessed 2026-12-07. <https://arxiv.org/abs/2305.14314>
[^5]: Biderman et al., *LoRA Learns Less and Forgets Less*, arXiv 2405.09673 ("LoRA substantially underperforms full finetuning. Nevertheless, LoRA better maintains the base model's performance on tasks outside the target domain"), accessed 2026-12-07. <https://arxiv.org/abs/2405.09673>
[^6]: Zhou et al., *LIMA: Less Is More for Alignment*, arXiv 2305.11206 ("only limited instruction tuning data is necessary to teach models to produce high quality output"), accessed 2026-12-07. <https://arxiv.org/abs/2305.11206>
[^7]: Unsloth, repository `unslothai/unsloth` (dual Apache 2.0 and AGPL-3.0 license; statistics can be disabled with `UNSLOTH_DISABLE_STATISTICS`; `--disable-tools`), <https://github.com/unslothai/unsloth>; *Unsloth Requirements* (memory table, "absolute minimums"), <https://unsloth.ai/docs/get-started/fine-tuning-for-beginners/unsloth-requirements>; *Datasets Guide* ("a bare minimum of at least 100 rows of data"), <https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/datasets-guide>; *Saving to GGUF*, <https://unsloth.ai/docs/basics/inference-and-deployment/saving-to-gguf>, accessed 2026-12-07.
[^8]: LLaMA-Factory, repository `hiyouga/LLaMA-Factory` (Apache 2.0; 0.9.5 of 2026-05-30; "Hardware Requirement" table, estimates), accessed 2026-12-07. <https://github.com/hiyouga/LLaMA-Factory>
[^9]: Axolotl, repository `axolotl-ai-cloud/axolotl` (Apache 2.0; 0.21.1 of 2026-10-27; "Telemetry is enabled by default. To disable it, set AXOLOTL_DO_NOT_TRACK=1"), <https://github.com/axolotl-ai-cloud/axolotl>; *Export*, <https://docs.axolotl.ai/docs/export.html>, accessed 2026-12-07.
[^10]: Hugging Face, repositories `huggingface/peft` (0.22.0 of 2026-11-19) and `huggingface/trl` (1.19.0 of 2026-11-25), <https://github.com/huggingface/peft>; *huggingface_hub, Environment variables* (`HF_HUB_DISABLE_TELEMETRY`, `HF_HUB_OFFLINE`), <https://huggingface.co/docs/huggingface_hub/package_reference/environment_variables>, accessed 2026-12-07.
[^11]: PyTorch, repository `pytorch/torchtune` ("Torchtune is no longer actively maintained: torchtune development wound down in 2025"; 0.6.1 of 2025-04-07), accessed 2026-12-07. <https://github.com/pytorch/torchtune>
[^12]: Apple, repository `ml-explore/mlx-lm` (MIT; 0.32.2 of 2026-10-16), *LORA.md* ("If --model points to a quantized model, then the training will use QLoRA"; GGUF export "limited to Mistral, Mixtral, and Llama style models in fp16 precision"), accessed 2026-12-07. <https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/LORA.md>
[^13]: vLLM, *LoRA Adapters* (`--enable-lora`, `--lora-modules {name}={path}`, `--max-lora-rank`; hot-loading: "This feature comes with security risks"), accessed 2026-12-07. <https://docs.vllm.ai/en/latest/features/lora/>
[^14]: llama.cpp, *llama-server* (`--lora FNAME`), <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md>; `convert_lora_to_gguf.py` ("Convert a Hugging Face PEFT LoRA adapter to a GGUF file") and *export-lora*, <https://github.com/ggml-org/llama.cpp/tree/master/tools/export-lora>, accessed 2026-12-07.
[^15]: Ollama, `server/create.go` at version 0.40.21 (`errAdaptersUnsupported = errors.New("LoRA adapters are no longer supported")`), <https://github.com/ollama/ollama/blob/v0.40.21/server/create.go>; `ADAPTER` instruction removed from *docs/modelfile.mdx* by the commit "create: add server-side MLX imports and drop GGUF conversion (#14969)" of 2026-09-15, accessed 2026-12-07.
[^16]: Qwen, *Qwen3-8B*, `LICENSE` file (Apache 2.0, section 2: "prepare Derivative Works of … and distribute the Work and such Derivative Works"), accessed 2026-12-07. <https://huggingface.co/Qwen/Qwen3-8B/blob/main/LICENSE>
[^17]: Meta, *Llama 3.1 Community License* and *Llama 4 Community License* ("If you use the Llama Materials … to create, train, fine tune, or otherwise improve an AI model, which is distributed or made available, you shall also include "Llama" at the beginning of any such AI model name"), accessed 2026-12-07. <https://www.llama.com/llama3_1/license/>
[^18]: Google, *Gemma Terms of Use* (last modified 2026-04-01; "Model Derivatives": "all (i) modifications to Gemma, (ii) works based on Gemma…"; distribution includes making available "as a hosted service via API"), accessed 2026-12-07. <https://ai.google.dev/gemma/terms>
[^19]: European Commission, *Guidelines on the scope of the obligations for providers of general-purpose AI models established by Regulation (EU) 2024/1689* (adopted 2025-07-18; version served on 2026-12-07: C(2025) 7719 of 2025-11-19), points 59 to 65 ("the training compute used for the modification is greater than a third of the training compute of the original model"; "currently few modifications may meet the criterion"), accessed 2026-12-07. <https://digital-strategy.ec.europa.eu/en/library/guidelines-scope-obligations-providers-general-purpose-ai-models-under-ai-act>
[^20]: CNIL, *IA : analyser le statut d'un modèle d'IA au regard du RGPD* (in French: « L'utilisation de données personnelles lors de l'ajustement du modèle, ou fine-tuning […] peut conduire à la mémorisation des données d'apprentissage » ["The use of personal data when adjusting the model, or fine-tuning […] can lead to the memorization of training data"]), accessed 2026-12-07. <https://www.cnil.fr/fr/ia-analyser-le-statut-dun-modele-dia-au-regard-du-rgpd>
[^21]: CNIL, *IA : Mobiliser la base légale de l'intérêt légitime pour développer un système d'IA* (2025-06-19; example of fine-tuning on a platform's users' exchanges; in French: « Il faudra alors recueillir le consentement des personnes » ["Consent will then have to be collected from the individuals"]), accessed 2026-12-07. <https://www.cnil.fr/fr/base-legale-interet-legitime-developpement-systeme>

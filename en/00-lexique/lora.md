---
title: LoRA
description: "Fine-tuning method that freezes a model's weights and trains only small added matrices: the resulting adapter weighs a few hundred MB and the tuning fits on a single graphics card."
aliases:
  - Low-Rank Adaptation
  - QLoRA
  - LoRA adapter
tags:
  - lexique
  - stack-logicielle
  - ajustement-fin
last_modified: "2026-12-07"
---

## 📝 Short definition

**LoRA** (*Low-Rank Adaptation*) fine-tunes a language model without touching its weights: it trains small matrices added to each layer, gathered into an **adapter** that is applied to the base model or merged into it.

## 📖 Detailed definition

Full fine-tuning changes every parameter of the model and needs several times its size in memory. LoRA freezes the original weights and learns only a low-rank correction. On GPT-3 175B, its authors cut the number of trained parameters by 10,000 times and GPU memory by 3 times, with no additional inference latency once the adapter is merged[^1].

**QLoRA** applies the same method to a base model loaded in 4 bits (NF4 format): its authors fine-tune a 65B model on a single 48 GB card[^2].

LoRA learns less than full fine-tuning on a new domain, but forgets less of what the model already knew how to do[^3].

## 💡 Why it matters for on-premise AI

LoRA makes fine-tuning accessible to a small business: a 27B model can be fine-tuned with QLoRA on a 24 GB card, and several adapters can share the same base model in vLLM. It is used to give a tone, a format or a vocabulary, not to make the model aware of documents (that is the job of [[00-lexique/rag|RAG]]). Method, tools and rules: [[03-stack-logicielle/local-fine-tuning|Local fine-tuning]].

## ⚠️ Common pitfalls

- Believing that an adapter learns the facts of a corpus: it mostly learns a way of answering.
- Applying an adapter to a base model other than the one it was trained on: the result is unpredictable.
- Looking for the `ADAPTER` instruction in Ollama: it is no longer supported, so the adapter must be merged before import.

## 🔗 See also

- [[03-stack-logicielle/local-fine-tuning|Local fine-tuning]]
- [[00-lexique/quantification|Quantization]]
- [[00-lexique/rag|RAG]]

[^1]: Hu et al., *LoRA: Low-Rank Adaptation of Large Language Models*, arXiv 2106.09685, accessed 2026-12-07. <https://arxiv.org/abs/2106.09685>
[^2]: Dettmers et al., *QLoRA: Efficient Finetuning of Quantized LLMs*, arXiv 2305.14314, accessed 2026-12-07. <https://arxiv.org/abs/2305.14314>
[^3]: Biderman et al., *LoRA Learns Less and Forgets Less*, arXiv 2405.09673, accessed 2026-12-07. <https://arxiv.org/abs/2405.09673>

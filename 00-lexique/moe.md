---
title: MoE
description: Mixture of Experts — architecture où seuls certains sous-réseaux sont activés par token, permettant des modèles énormes avec un coût d'inférence maîtrisé.
aliases:
  - Mixture of Experts
tags:
  - lexique
  - fondations
last_modified: "2026-12-13"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 📝 Définition courte

Architecture de réseau de neurones où le modèle est divisé en plusieurs "experts" spécialisés. Pour chaque token, un mécanisme de routage n'active qu'un petit sous-ensemble d'experts — ce qui réduit le coût de calcul par rapport à un modèle dense de même taille.

## 📖 Définition détaillée

Dans un modèle dense classique (Llama, Mistral…), **tous les paramètres** sont activés pour chaque token. Dans un MoE, seuls les **top-k experts** (de 2 sur 8 pour Mixtral à 16 sur 896 pour Kimi K3[^2]) participent à chaque calcul.

Trois ordres de grandeur (les modèles du moment sont dans [[03-stack-logicielle/choose-your-model|🗺️ Choisir son modèle]]) :

| Modèle | Paramètres totaux | Paramètres actifs/token | VRAM requise (Q4) |
| :-- | :-- | :-- | :-- |
| Llama 3.1 70B (dense) | 70 B | 70 B | ~40 Go |
| Qwen3-30B-A3B (MoE, Apache 2.0) | ~30 B | ~3 B actifs (8 experts sur 128) | ~18 Go en Q4[^3] |
| DeepSeek-V4.1-Flash (MoE, MIT) | 552 B + 196 B de mémoire Engram | 8 B (prefill) / 16 B (decode), 6 experts sur 384 | ~510 Go en checkpoint natif (experts MXFP4, reste en FP8)[^1] |

Le MoE offre donc la **qualité d'un grand modèle** avec le **coût de calcul d'un modèle plus petit** — mais **tous les experts doivent rester en mémoire**, même si la plupart sont inactifs : en VRAM pour le débit maximal, ou en RAM avec un moteur qui sait les y garder (voir les pièges ci-dessous).

## 💡 Pourquoi c'est important en IA on-premise

Les MoE de petite taille active, comme Qwen3-30B-A3B[^3] ou gpt-oss-20b (21 B au total, 3,6 B actifs, tient dans 16 Go)[^6], sont particulièrement intéressants sur les APU : ils offrent une bonne qualité de réponse avec des besoins VRAM acceptables et un bon débit de génération.

Ces mêmes MoE n'ont pas besoin de tenir en entier dans la VRAM d'un PC : llama.cpp sait garder les experts en RAM et le reste du modèle sur la carte (option `--n-cpu-moe`)[^11]. La carte doit alors loger les poids hors experts et le cache du contexte visé : la règle de dimensionnement est dans [[00-lexique/offloading|Offloading]], un essai chiffré dans le [[04-blueprints/scenario-a-dev-lab|Scénario A]].

Les MoE géants, eux, demandent un nœud GPU datacenter (4 à 8 GPU) ou un cluster multi-nœuds, c'est-à-dire les scénarios C ou D : DeepSeek-V4.1-Flash pèse ~510 Go en checkpoint natif[^1]. Un poste unique peut tout au plus les essayer en lisant les experts sur SSD (voir les pièges ci-dessous).

Attention aux licences : plusieurs MoE frontière ouverts de 2026 sortent sous une licence propre à leur éditeur, comme Kimi K3[^2], à lire avant tout usage commercial. Et sur Ollama, un tag `:cloud` désigne un modèle **hébergé**, pas des poids téléchargeables (voir [[03-stack-logicielle/choose-your-model|🗺️ Choisir son modèle]]).

## ⚠️ Pièges fréquents

- Comparer un MoE "671B" à un dense "70B" en croyant que le dense est forcément plus rapide : le débit dépend des paramètres **actifs**, pas totaux.
- Charger partiellement un MoE sans dire au moteur quoi garder sur la carte : si les poids qui ne tiennent pas en mémoire rapide sont laissés au swap (mmap, pagination de l'OS) ou débordent de la VRAM, le débit s'effondre, car les experts absents sont convoqués de façon non-prévisible[^13]. Le bon réglage déporte les experts en RAM, pas des couches entières : `--n-cpu-moe` dans llama.cpp[^11]. Lire les experts sur SSD avec un moteur dédié reste un banc d'essai pour un poste unique, pas un serveur d'équipe (limites dans [[00-lexique/offloading|Offloading]]).
- Sous-estimer la mémoire requise : tous les poids doivent être chargés, en VRAM ou en RAM, même si seuls 2/64 experts sont activés par token. Et la VRAM doit loger, en plus des poids qui y restent, le cache du contexte visé (voir [[01-fondations/kv-cache-and-context|💾 KV Cache & Contexte]]).

## 📚 Pour comprendre en profondeur

- [[01-fondations/quantization-4bit-8bit|🗜️ La Quantification]]
- [[01-fondations/kv-cache-and-context|💾 KV Cache & Contexte]]

## 🔗 Voir aussi

- [[00-lexique/llm|LLM]]
- [[00-lexique/quantification|Quantification]]
- [[00-lexique/tokens-per-second|Tokens par seconde]]
- [[00-lexique/vram|VRAM]]

[^1]: DeepSeek AI, *DeepSeek-V4.1-Flash*, 2026-09-09. <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>
[^2]: Moonshot AI, *Kimi K3*, juillet 2026. <https://huggingface.co/moonshotai/Kimi-K3>
[^3]: Qwen, *Qwen3-30B-A3B*, 2025. <https://huggingface.co/Qwen/Qwen3-30B-A3B>
[^6]: OpenAI, *gpt-oss-20b*, août 2025, relu le 2026-12-13. <https://huggingface.co/openai/gpt-oss-20b>
[^11]: ggml-org, *llama.cpp — llama-server README*, relu le 2026-12-05. <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md>
[^13]: A. Raj, *I changed one llama.cpp flag, and my 8GB laptop GPU now runs a 35B model faster than I can read*, XDA, 2026-10-22. <https://www.xda-developers.com/i-stopped-thinking-my-8gb-gpu-was-too-small-after-learning-to-offload-moe-llm-layers-to-ram/>

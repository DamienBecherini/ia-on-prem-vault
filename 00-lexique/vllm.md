---
title: "vLLM"
description: "Moteur open-source d'inférence LLM haut débit pour GPU NVIDIA/AMD, standard de production multi-utilisateurs."
aliases:
  - Virtual Large Language Model
tags:
  - lexique
  - stack
sidebar:
  order: 63
last_modified: "2026-12-14"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
---

## 📝 Définition courte

Moteur d'inférence open-source (Python/C++) conçu pour servir des [[00-lexique/llm|LLM]] à **haut débit** sur GPU dédiés, avec gestion avancée du [[00-lexique/kv-cache|KV Cache]] et requêtes concurrentes[^1].

## 📖 Définition détaillée

[vLLM](https://github.com/vllm-project/vllm) est devenu la référence on-premise pour l'inférence **multi-utilisateurs** sur serveurs équipés de GPU NVIDIA (CUDA) ou AMD (ROCm). Contrairement aux outils orientés poste de travail, vLLM vise la **production** : API OpenAI-compatible, batching continu, parallélisme tensoriel et quantification FP8 (raccourci `fp8_per_tensor` depuis la 0.31) / AWQ / GPTQ pour architectures récentes[^5].

Son mécanisme emblématique est la gestion **paginée** du KV Cache popularisée par [[00-lexique/pagedattention|PagedAttention]] : le cache est découpé en blocs réutilisables et hachés (cache de préfixes activé par défaut), ce qui réduit la fragmentation mémoire et permet de regrouper de nombreuses requêtes simultanées sans saturer la [[00-lexique/vram|VRAM]][^2][^3].

## 💡 Pourquoi c'est important en IA on-premise

- **Scénario D** du vault (datacenter multi-GPU), et Scénario B dans sa variante serveur rack GPU NVIDIA (voir [[02-materiel/gpu-rack-servers|Serveurs rack GPU]]) ; les appliances Mac / APU du scénario B (MLX, llama.cpp, SGLang ROCm) et le cluster Mac du scénario C (MLX / Exo) ne reposent pas sur vLLM.
- Alternative naturelle à une API cloud quand le volume de requêtes internes justifie l'amortissement matériel.
- Point d'ancrage pour [[06-mise-en-oeuvre/configure-vllm-multi-gpu|configurer vLLM multi-GPU]] et [[06-mise-en-oeuvre/migrate-ollama-to-vllm|migrer depuis Ollama]].

## ⚠️ Pièges fréquents

- Déployer vLLM sur poste sans GPU dédié ou avec offloading RAM massif : ce n'est **pas** son cas d'usage (préférer [[00-lexique/ollama|Ollama]] / llama.cpp).
- Comparer vLLM et [[00-lexique/ollama|Ollama]] sur une seule requête séquentielle : l'avantage vLLM apparaît sous **concurrence**.
- Oublier le dimensionnement VRAM : le modèle + KV Cache concurrent doivent tenir dans la mémoire GPU disponible.
- Croire que vLLM ne réutilise pas les préfixes : l'Automatic Prefix Caching est **actif par défaut**[^3] ; sur charges **agentiques** à préfixes très partagés, évaluer tout de même [[00-lexique/sglang|SGLang]] en parallèle (RadixAttention, partage plus fin).
- Exposer le serveur avec le seul `--api-key` : il ne couvre pas toutes les routes — reverse proxy obligatoire (voir [[06-mise-en-oeuvre/local-inference-security|Sécurité de l'inférence locale]]).
- Rester sur une version antérieure à 0.35.0 (8 décembre 2026) : plusieurs exécutions de code à distance et dénis de service ont été corrigés entre la 0.28 et la 0.35 (détail : [[06-mise-en-oeuvre/local-inference-security|Sécurité de l'inférence locale]]) ; les roues ne ciblent plus que CUDA 13 depuis la 0.33 (CUDA 13.2 par défaut depuis la 0.35, décembre 2026), la 0.34 retire le Model Runner V1 (`VLLM_USE_V2_MODEL_RUNNER=0` fait échouer le démarrage) et les builds ROCm passent à ROCm 10.1 avec la 0.35 : lisez la section « Before you upgrade » des notes de version avant de migrer[^5].

## 📚 Pour comprendre en profondeur

1. [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ Moteurs d'inférence]] — comparatif vLLM, Ollama, TensorRT-LLM, SGLang
2. [[00-lexique/pagedattention|PagedAttention]] — optimisation mémoire clé de vLLM
3. [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]] — durcissement API en production

## 🔗 Voir aussi

- [[00-lexique/ollama|Ollama]]
- [[00-lexique/pagedattention|PagedAttention]]
- [[00-lexique/tensor-parallelism|Tensor Parallelism]]
- [[00-lexique/sglang|SGLang]]
- [[00-lexique/ai-glossary|📖 Glossaire IA]]

[^1]: vLLM Project, dépôt officiel. <https://github.com/vllm-project/vllm>
[^2]: Kwon et al., *Efficient Memory Management for Large Language Model Serving with PagedAttention* (SOSP 2023). <https://arxiv.org/abs/2309.06180>
[^3]: vLLM Project, *Automatic Prefix Caching*, consulté le 2026-10-10. <https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/>
[^5]: vLLM Project, *Release v0.31.0*, 5 octobre 2026 · *Release v0.28.0*, 26 août 2026 · *Release v0.33.0*, 2 novembre 2026 · *Release v0.34.0* (« Before you upgrade » : Model Runner V1 retiré), 16 novembre 2026 · advisory *GHSA-xgh8-qwjh-q853*, 18 novembre 2026 · *Release v0.35.0* (CUDA 13.2.1 par défaut, ROCm 10.1 ; corrige une dizaine d'avis de sécurité publiés le même jour, dont *GHSA-6gwm-4grm-wq99*), 8 décembre 2026. <https://github.com/vllm-project/vllm/releases/tag/v0.31.0> · <https://github.com/vllm-project/vllm/releases/tag/v0.28.0> · <https://github.com/vllm-project/vllm/releases/tag/v0.33.0rc3> · <https://github.com/vllm-project/vllm/releases/tag/v0.34.0> · <https://github.com/vllm-project/vllm/security/advisories/GHSA-xgh8-qwjh-q853> · <https://github.com/vllm-project/vllm/releases/tag/v0.35.0> · <https://github.com/vllm-project/vllm/security/advisories/GHSA-6gwm-4grm-wq99>

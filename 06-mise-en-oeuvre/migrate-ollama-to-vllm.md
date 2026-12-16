---
title: "🔄 Migrer d'Ollama vers vLLM"
description: Quand et comment passer d'Ollama à vLLM sans casser les clients existants — compatibilité API, conversion de modèles, stratégie de bascule et plan de rollback.
sidebar:
  order: 7
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: true
---

> [!tip] En bref
> La migration d'Ollama vers vLLM ne nécessite généralement pas de modifier les clients — les deux exposent une API compatible OpenAI. Le vrai effort est la conversion des modèles GGUF en formats natifs HuggingFace et la re-qualification des performances.

---

## Quand migrer ?

Ollama reste le meilleur choix pour le développement solo et les petites équipes. La migration vers vLLM se justifie quand :

| Signal | Seuil indicatif |
| :-- | :-- |
| Utilisateurs simultanés | plusieurs requêtes concurrentes sur le même modèle (Ollama n'en traite qu'une à la fois par défaut, `OLLAMA_NUM_PARALLEL=1`, sauf pour les modèles servis par MLX sur Mac)[^7] |
| Latence p95 | > 10 s pour un modèle 8B |
| Débit cible | > 50 tok/s agrégés |
| Requêtes concurrentes | > 20/min en pointe |
| SLA défini | TTFT < 2 s garanti |

> [!note] Règle simple
> Si les réponses ralentissent nettement quand plusieurs personnes travaillent en même temps, c'est le signal. Mesurez-le à la durée des réponses, sur votre reverse proxy, et aux erreurs 503 : Ollama en renvoie quand sa file d'attente est pleine (512 requêtes par défaut)[^7]. `ollama ps` ne montre que les modèles chargés, pas la file. vLLM gère la concurrence via **Continuous Batching** (PagedAttention)[^1], ce qu'Ollama ne fait pas nativement.

---

## Compatibilité API — ce qui change, ce qui ne change pas

Les deux services exposent une API compatible OpenAI sur `/v1/`. Dans la majorité des cas, **seule l'URL de base change**.

### Ce qui ne change pas

Le code d'un client écrit avec le SDK OpenAI : il ne change que son URL de base et sa clé, ignorée par Ollama, vérifiée par vLLM.

### Ce qui change

| Fonctionnalité | Ollama | vLLM |
| :-- | :-- | :-- |
| Port par défaut | 11434 | 8000 |
| Authentification | Aucune (clé ignorée) | `--api-key` (ne couvre pas toutes les routes : reverse proxy obligatoire, voir [[06-mise-en-oeuvre/local-inference-security\|Sécurité]]) |
| Format modèle | GGUF (natif) | HuggingFace safetensors, AWQ, GPTQ |
| Endpoint pull modèle | `POST /api/pull` | Non supporté (pré-chargement) |
| Endpoint generate (legacy) | `POST /api/generate` | Non supporté (utiliser `/v1/`) |
| Stream | Supporté (format de fil OpenAI depuis 0.32.6)[^15] | Supporté |
| Embeddings | `POST /api/embed` (natif, champ `input`)[^14] ou `POST /v1/embeddings` | `POST /v1/embeddings` |
| API Responses | `POST /v1/responses` (depuis 0.13.3, variante sans état) | `POST /v1/responses` |

Si vos clients ont été écrits avant août 2026 contre le streaming d'Ollama, revalidez-les en phase 2 : la 0.32.6 (4 août 2026) a aligné le format des chunks sur OpenAI (`role` sur le premier chunk seulement, `finish_reason` sur son propre chunk, usage via `stream_options.include_usage`) et les réponses tronquées renvoient désormais `finish_reason: "length"`[^15].

> [!warning] Clients qui utilisent `/api/generate` ou `/api/pull`
> Si vos scripts appellent les endpoints natifs Ollama (`/api/generate`, `/api/pull`, `/api/tags`), ils devront être adaptés. Les endpoints `/v1/chat/completions`, `/v1/completions` et `/v1/embeddings` sont compatibles sans changement[^2].

---

## Noms de modèles

Ollama utilise ses propres noms (`llama3.2`, `qwen2.5:14b`). vLLM utilise les identifiants HuggingFace (`meta-llama/Llama-3.2-3B-Instruct`), mais vous pouvez définir un alias avec `--served-model-name` pour conserver la compatibilité : le client envoie toujours `llama3.1`.

---

## Conversion des modèles GGUF

vLLM peut charger un GGUF (plugin `vllm-gguf-plugin`), mais ce support est qualifié de « hautement expérimental et peu optimisé » par le projet au T4 2026 : il convient pour valider un modèle, pas pour la production[^5]. Trois options, par ordre de préférence :

### Option A — Télécharger les poids HuggingFace natifs (recommandé)

La plupart des modèles Ollama ont un équivalent Hugging Face officiel, sous le nom de son éditeur (`qwen2.5:14b` → `Qwen/Qwen2.5-14B-Instruct`). La génération qu'Ollama ≥ 0.32 (juillet 2026) signale comme « ancienne » au `ollama launch` (CodeLlama, Qwen2.5, Llama 3.x, Mistral, DeepSeek-R1 de base) se trouve ainsi, comme la bibliothèque courante au T4 2026 (`qwen3.5` / `qwen3.6`, `gemma4`, `qwen3-coder`)[^9]. Le téléchargement passe par la commande `hf`, qui remplace `huggingface-cli`, avec un jeton Hugging Face pour les modèles protégés[^10].

Visez exclusivement des dépôts en **safetensors** : n'acceptez jamais de poids `.bin` / pickle, même « scannés » — des chargements pickle malveillants échappent aux scanners de modèles (ShadowPickle, juillet 2026)[^11].

### Option B — Utiliser une version AWQ pré-quantifiée

Pour les modèles lourds (70B+), les versions AWQ sont plus légères et gérées nativement par vLLM[^3].

### Option C — Convertir un GGUF vers safetensors (avancé)

Si vous avez un modèle GGUF custom (fine-tuné, merged), la conversion est possible via le chargeur GGUF de Transformers (`llama.cpp` ne fait que le sens inverse, HF → GGUF, avec `convert_hf_to_gguf.py`)[^6].

Le chargeur déquantifie Llama, Mistral, Qwen2, Phi3, etc. ; vérifiez la liste des architectures prises en charge dans la documentation Transformers[^6].

> [!warning] Perte de quantification
> La conversion GGUF → safetensors dequantifie le modèle (retour à bf16). Pour re-quantifier en AWQ, utilisez [llm-compressor](https://github.com/vllm-project/llm-compressor) — le projet vLLM a repris AutoAWQ, archivé en mai 2025[^3]. Ce processus demande de la VRAM et du temps (plusieurs heures sur un 70B).

---

## Stratégie de bascule sans interruption

1. **Déploiement parallèle.** Lancez vLLM sur un autre port, à côté d'Ollama. Ne touchez pas encore aux clients.
2. **Qualification.** Comparez les résultats sur vos prompts réels[^4] ; `vllm bench serve` mesure en complément le débit et le TTFT sous charge.
3. **Bascule par le reverse proxy.** Changez uniquement le backend dans la configuration du reverse proxy (Caddy ou Nginx), rechargée à chaud, pas les clients.
4. **Arrêt d'Ollama**, après 48 h sans problème signalé. Arrêtez-le sans le désinstaller : les fichiers GGUF restent sur disque.

---

## Plan de rollback

Redémarrez Ollama, rebranchez le reverse proxy sur lui, vérifiez `/v1/models`. Le rollback complet prend < 2 minutes si Ollama était simplement arrêté (pas désinstallé).

> [!note] Ollama ≥ 0.40
> Si vous avez mis Ollama à jour pendant la migration, ses modèles ont pu être réécrits au nouveau format au premier lancement (Ollama 0.40.2, octobre 2026 ; sauvegardes conservées sur disque) ; un retour à une version < 0.40 oblige à re-tirer les modèles[^12]. Épinglez la version d'Ollama pendant la fenêtre de bascule.

---

## Avant la bascule

Quatre conditions : vLLM ≥ 0.35.0 avec `trust_remote_code` désactivé, l'authentification par jeton testée côté clients, la [[06-mise-en-oeuvre/monitoring-inference-stack|supervision]] active, et le rollback essayé une fois. La version minimale n'est pas un détail : vLLM a corrigé plusieurs exécutions de code à distance et dénis de service en 2026 ; le durcissement complet est décrit dans [[06-mise-en-oeuvre/configure-vllm-multi-gpu|Configurer vLLM multi-GPU]] et [[06-mise-en-oeuvre/local-inference-security|Sécurité de l'inférence locale]].

---

## Voir aussi

- [[06-mise-en-oeuvre/getting-started-with-ollama|🚀 Démarrer avec Ollama]] — si vous revenez en arrière ou testez en parallèle

---

## Sources et Références

[^1]: vLLM Project, *vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention*, 20 juin 2023, vérifié le 2026-10-10. <https://vllm.ai/blog/2023-06-20-vllm>
[^2]: vLLM Project, *Online Serving — OpenAI-Compatible Server*, consulté le 2026-10-10 · Ollama, *OpenAI compatibility*, consulté le 2026-10-10. <https://docs.vllm.ai/en/stable/serving/online_serving/> · <https://docs.ollama.com/api/openai-compatibility>
[^3]: vLLM Project, *Quantization — AWQ*, consulté le 2026-10-10 · casper-hansen, *AutoAWQ* (2025-05-11). <https://docs.vllm.ai/en/stable/features/quantization/auto_awq/> · <https://github.com/casper-hansen/AutoAWQ>
[^4]: vLLM Project, *Benchmarking*, consulté le 2026-10-10. <https://docs.vllm.ai/en/stable/benchmarking/>
[^5]: vLLM Project, *Quantization — GGUF*, consulté le 2026-10-09. <https://docs.vllm.ai/en/stable/features/quantization/gguf/>
[^6]: Hugging Face, *Transformers — GGUF*, consulté le 2026-10-09. <https://huggingface.co/docs/transformers/gguf>
[^7]: Ollama, *FAQ — How does Ollama handle concurrent requests?*, consultée le 2026-12-05. <https://docs.ollama.com/faq>
[^9]: Ollama, *Release v0.32.0*, 11 juillet 2026 · Ollama, *Library*, consultée le 2026-10-10. <https://github.com/ollama/ollama/releases/tag/v0.32.0> · <https://ollama.com/library>
[^10]: Hugging Face, *Command Line Interface (CLI)*, consulté le 2026-10-10. <https://huggingface.co/docs/huggingface_hub/guides/cli>
[^11]: *ShadowPickle: Evading Machine Learning Model Scanners via Stealthy Pickle Deserialization Attacks* (arXiv:2607.17503), juillet 2026. <https://arxiv.org/abs/2607.17503>
[^12]: Ollama, *Release v0.40.2*, 8 octobre 2026. <https://github.com/ollama/ollama/releases/tag/v0.40.2>
[^14]: Ollama, *API — Generate embeddings*, consulté le 2026-10-10. <https://docs.ollama.com/api/embed>
[^15]: Ollama, *Release v0.32.6*, 4 août 2026. <https://github.com/ollama/ollama/releases/tag/v0.32.6>

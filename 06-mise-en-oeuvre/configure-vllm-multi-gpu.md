---
title: "⚙️ Configurer vLLM en production multi-GPU"
description: Tensor parallelism, déploiement multi-nœuds avec Ray et paramètres critiques de production pour vLLM sur GPU NVIDIA.
sidebar:
  order: 5
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

> [!tip] En bref
> vLLM transforme un serveur GPU en API d'inférence haute performance. Cette page couvre les choix de configuration mono et multi-GPU, le déploiement multi-nœuds via Ray et les paramètres critiques pour la production.

> [!info] Prérequis
> Ce guide suppose des GPU NVIDIA (capacité de calcul ≥ 7.5) avec un pilote compatible **CUDA 13.2** — la cible par défaut des roues et images vLLM depuis la 0.35 (décembre 2026) ; depuis la 0.33 (novembre 2026), vLLM ne publie plus de variantes CUDA 12.9 — et **Python 3.11 à 3.14**[^1][^9]. Pour Apple Silicon ou AMD ROCm, les instructions d'installation diffèrent — voir la [documentation officielle vLLM](https://docs.vllm.ai/en/stable/getting_started/installation/gpu/).

---

## 1. Installation

vLLM s'installe par `pip` (Python 3.11 à 3.14 ; la roue par défaut vise CUDA 13.2 depuis vLLM 0.35, sans variante CUDA 12 depuis la 0.33) ou par Docker, recommandé en production : l'image officielle `vllm/vllm-openai` (Python 3.14 par défaut depuis la 0.35) évite les conflits de dépendances CUDA[^1][^9].

---

## 2. Configuration mono-GPU

### Paramètres essentiels

Quatre paramètres décident du comportement d'un serveur mono-GPU :

- `--max-model-len` : fenêtre de contexte maximale, qui borne le KV Cache ;
- `--max-num-seqs` : requêtes traitées en même temps (continuous batching) ;
- `--gpu-memory-utilization` : fraction de VRAM allouée à vLLM (1.0 par défaut depuis la 0.34, voir ci-dessous) ;
- `--served-model-name` : alias du modèle dans l'API, qui évite d'exposer le chemin Hugging Face.

**Paramètre critique — `gpu-memory-utilization` :**
vLLM réserve la fraction indiquée de VRAM pour l'ensemble du moteur (poids, activations et KV Cache). Depuis la 0.34, le cache KV extensible est actif par défaut : vLLM mesure la mémoire libre après la capture des graphes CUDA, et `gpu-memory-utilization` vaut 1.0 par défaut (0.92 auparavant). Sur un GPU dédié, ne fixez plus de valeur : une valeur explicite comme 0.92 donne désormais un cache plus petit. Contrepartie annoncée par les notes de version de la 0.34 : sous forte concurrence, ce cache plus grand augmente le débit et réduit le TTFT, mais la latence par token généré (TPOT) peut monter de 6 à 18 % sur certains modèles (H200, concurrence 128). Si votre SLA porte sur la vitesse de génération, comparez `vllm:inter_token_latency_seconds` avant et après la mise à jour. Si la hausse se confirme, revenez à `--gpu-memory-utilization 0.9` ou passez `--no-enable-extensible-kv-cache`[^16]. Fixez une valeur (0.85-0.9) seulement si d'autres processus partagent le GPU ou la mémoire (DGX Spark) ; `--no-enable-extensible-kv-cache` rétablit l'ancien dimensionnement[^2][^16].

> [!warning] Dépassement de `max-model-len` → HTTP 400, pas de troncature silencieuse
> Si un client envoie un prompt + historique qui dépasse `--max-model-len`, vLLM **rejette la requête** avec `HTTP 400 Bad Request: prompt is too long (X tokens > Y max)`. Il ne tronque **pas** le texte automatiquement.
>
> **Solutions :**
> - **Gateway LiteLLM** : avec `enable_pre_call_checks: true` et `context_window_fallbacks`, une requête trop longue part vers un modèle au contexte plus grand. Pour raccourcir l'historique, `trim_messages` est une fonction de la bibliothèque Python de LiteLLM, à appeler dans votre application : ce n'est pas un réglage du proxy[^17].
> - **Côté client** : compter les tokens avant envoi (`tiktoken` ou `transformers.AutoTokenizer`) et afficher un message métier explicite ("Document trop long — limite : ~6 000 mots").
> - **Longueur des réponses** : fixer `max_tokens` dans chaque requête, pour que de longues réponses ne remplissent pas peu à peu l'historique. Écrit dans le system prompt, ce n'est qu'une consigne.

### Modèles quantifiés (AWQ / GPTQ / FP8)

vLLM sert les checkpoints déjà quantifiés en AWQ ou en GPTQ. Sans checkpoint pré-quantifié, `--quantization fp8_per_tensor` quantifie en FP8 au chargement (Ada Lovelace, Hopper, Blackwell) ; depuis vLLM 0.31, l'ancien nom `fp8` est redirigé vers elle[^13].

> [!warning] GGUF : expérimental seulement
> vLLM peut charger un GGUF via le plugin `vllm-gguf-plugin`, mais le projet qualifie ce support de « hautement expérimental et peu optimisé »[^10]. En production, utilisez des poids HuggingFace natifs (safetensors) ou des quantifications AWQ/GPTQ/FP8. Pour convertir un modèle, voir [[06-mise-en-oeuvre/migrate-ollama-to-vllm|Migration Ollama → vLLM]].

---

## 3. Configuration multi-GPU (Tensor Parallelism)

Le **Tensor Parallelism** répartit les poids d'une même couche sur plusieurs GPU du même serveur via NVLink ou PCIe. C'est le mode recommandé pour les modèles qui ne tiennent pas dans une seule carte (option `--tensor-parallel-size`)[^3].

**Règle de dimensionnement :**
- `tensor-parallel-size` doit diviser le nombre de têtes d'attention du modèle (en pratique 1, 2, 4 ou 8 pour les modèles courants)[^3]
- Chaque GPU doit avoir accès à `taille_modèle / tensor_parallel_size` de VRAM
- L'interconnexion décide de l'efficacité : NVLink >> PCIe (voir [[02-materiel/stations-multi-gpu|Stations Multi-GPU]])

```mermaid
graph LR
    A[Requête API] --> B[vLLM Scheduler]
    B --> C[GPU 0 — 1/4 des poids de chaque couche 0-79]
    B --> D[GPU 1 — 1/4 des poids de chaque couche 0-79]
    B --> E[GPU 2 — 1/4 des poids de chaque couche 0-79]
    B --> F[GPU 3 — 1/4 des poids de chaque couche 0-79]
    C & D & E & F -->|all-reduce à chaque couche (NVLink ou PCIe)| G[Réponse]
```

---

## 4. Déploiement multi-nœuds avec Ray

Pour dépasser la capacité d'un seul serveur, vLLM s'appuie sur **Ray** pour distribuer le modèle entre plusieurs machines[^4].

### Prérequis réseau

Les nœuds doivent se voir sur un réseau à faible latence. Idéalement RoCE/InfiniBand : la doc vLLM recommande d'activer InfiniBand et de vérifier que NCCL passe bien par lui (`NET/IB/GDRDMA`) et non par des sockets (`NET/Socket`)[^4]. Un Ethernet 25 Gb reste exploitable pour du Pipeline Parallelism (moins exigeant en bande passante que le Tensor Parallelism), au prix d'un TTFT plus élevé — la doc vLLM ne donne pas de seuil chiffré, mesurez sur votre charge.

### vLLM sur le cluster

`vllm serve` se lance sur le nœud de tête avec `--distributed-executor-backend ray` ; le Tensor Parallelism s'applique dans chaque nœud (`--tensor-parallel-size`), le Pipeline Parallelism entre les nœuds (`--pipeline-parallel-size`) : avec 4 GPU par nœud et 2 nœuds, les 4 premiers GPU traitent les premières couches, les 4 suivants les suivantes[^4]. La doc officielle fournit un script qui démarre le cluster dans l'image `vllm/vllm-openai` (`examples/ray_serving/run_cluster.sh`), et vLLM sait aussi se déployer sur plusieurs nœuds sans Ray (`--nnodes`, `--node-rank`)[^4]. Depuis Ray 2.61, un jeton est exigé sur chaque nœud et chaque client du cluster : voir [[00-lexique/ray|Ray]].

### Désagrégation Prefill / Decode

Architecture avancée (expérimentale) qui isole des nœuds dédiés au **Prefill** (lecture du prompt, compute-bound) et d'autres au **Decode** (génération, memory-bandwidth-bound)[^5]. Le gain de TTFT dépend du connecteur KV et de la longueur des prompts — la doc vLLM ne publie pas de chiffre : mesurez-le avec `vllm bench serve`[^5].

Les connecteurs disponibles au T4 2026 sont `NixlConnector`, `LMCacheConnectorV1`, `MooncakeConnector`, `OffloadingConnector` (déport CPU) et `MultiConnector` ; la fonctionnalité est documentée comme « expérimentale et susceptible de changer »[^5].

> [!note] Stabilité
> La désagrégation Prefill/Decode est disponible mais encore en évolution active en 2026. À tester en staging avant tout déploiement production. Côté sécurité, utilisez vLLM ≥ 0.35.0 avec un connecteur KV (voir [[06-mise-en-oeuvre/local-inference-security|Sécurité de l'inférence locale]]).

---

## 5. Configuration production — paramètres avancés

### Authentification API

Le jeton se donne par l'option `--api-key` ou par la variable d'environnement `VLLM_API_KEY`. Préférez la variable à l'option : une option de commande est lisible par tous les utilisateurs de la machine (`ps`). Pour ne pas écrire le jeton dans l'unité systemd non plus, voir [[06-mise-en-oeuvre/local-inference-security#Où ranger les jetons|où ranger les jetons]]. Les clients doivent envoyer `Authorization: Bearer VOTRE-TOKEN-A-REMPLACER`. Attention : `--api-key` ne couvre pas toutes les routes : en production, placez un reverse proxy authentifiant devant *tous* les chemins (voir [[06-mise-en-oeuvre/local-inference-security|Sécurité]]). Depuis vLLM 0.32.0 (18 octobre 2026), `--allowed-origins` vaut `[]` par défaut au lieu de `["*"]` (CVE-2026-115917). Une interface web qui appelle vLLM directement depuis le navigateur doit déclarer son origine (`--allowed-origins '["https://chat.interne.example"]'`). Les clients côté serveur (SDK, curl, LiteLLM) ne sont pas concernés[^15].

### Limites et timeouts

Les journaux de requêtes sont désactivés par défaut (`--enable-log-requests` pour déboguer)[^8]. `--max-num-seqs` borne le nombre de séquences traitées par itération, pas la file d'attente (illimitée par défaut) : c'est `--max-num-queued-reqs` (vLLM 0.29) qui produit le 503, à dimensionner autour de `data_parallel_size × max_num_seqs` plus la profondeur de file souhaitée[^2][^8]. vLLM n'a pas de timeout par requête côté moteur : fixez-le dans le reverse proxy ou côté client[^8].

### Optimisation KV Cache — quantification FP8

Sur GPU NVIDIA (CUDA 11.8+) et AMD ROCm, la quantification du KV Cache en FP8 divise par deux son empreinte par rapport au BF16 ; sans calibration, toutes les échelles valent 1.0 — la doc recommande de calibrer avec `llm-compressor` et d'exclure les couches à fenêtre glissante (`--kv-cache-dtype-skip-layers sliding_window`)[^6]. L'option : `--kv-cache-dtype fp8`.

La taille du KV Cache effectivement allouée est écrite dans les logs de démarrage (« GPU KV cache size: … tokens ») ; il n'existe pas de flag dédié pour l'afficher[^8].

### Automatic Prefix Caching (APC) — indispensable pour RAG et agents

En environnement multi-utilisateurs ou multi-agents, plusieurs requêtes partagent souvent le même **System Prompt** (500-2000 tokens) ou le même document RAG en contexte. Sans APC, vLLM calcule et stocke le KV Cache de ce préfixe **N fois** — une fois par requête — gaspillant VRAM et temps de calcul. Depuis l'architecture V1, l'APC est activé par défaut : il n'y a rien à faire pour en bénéficier[^7].

Pour le couper : `--no-enable-prefix-caching`. Pour un hachage plus rapide : `--prefix-caching-hash-algo xxhash` (`sha256` par défaut).

**Fonctionnement :** vLLM hache chaque bloc de KV Cache (taille `--block-size`, 64 tokens par défaut depuis la 0.34 au lieu de 16 ; seuls les blocs complets sont réutilisés, donc un préfixe partagé court peut ne plus profiter du cache : comparez avec `--block-size 16`)[^2]. Si une nouvelle requête commence par la même séquence de blocs qu'une requête précédente encore en cache GPU, les vecteurs Key/Value sont réutilisés directement — sans recalcul du Prefill[^7].

> [!note] Compatibilité
> Vérifiez la matrice de compatibilité du connecteur KV choisi (NIXL, LMCache) avant de combiner APC et désagrégation Prefill/Decode (`--kv-transfer-config`) ; la documentation vLLM ne pose pas d'incompatibilité générale[^5]. L'APC est compatible avec le Tensor Parallelism et la quantification FP8 du KV Cache[^7].

### Service système (Linux)

Faites tourner vLLM sous un utilisateur dédié, à l'écoute sur la machine seulement (`--host 127.0.0.1`), derrière le reverse proxy. Deux dépréciations à connaître en écrivant l'unité systemd : `python -m vllm.entrypoints.openai.api_server` depuis vLLM 0.29 (appelez `vllm serve`)[^8], et, sur ROCm, `CUDA_VISIBLE_DEVICES` depuis vLLM 0.24 (le moteur ne positionne plus lui-même cette variable ; utilisez l'argument `device_ids`). Rien ne change pour NVIDIA[^12].

---

## Prochaines étapes

- **Monitoring** → [[06-mise-en-oeuvre/monitoring-inference-stack|📊 Monitoring Prometheus + Grafana]]
- **Migration depuis Ollama** → [[06-mise-en-oeuvre/migrate-ollama-to-vllm|🔄 Migrer d'Ollama vers vLLM]]
- **Sécurisation** → [[06-mise-en-oeuvre/local-inference-security|🔒 Sécurité de l'inférence locale]]

---

## Sources et Références

[^1]: vLLM Project, *Installation — GPU*, consulté le 2026-10-09. <https://docs.vllm.ai/en/stable/getting_started/installation/gpu/>
[^2]: vLLM Project, *Engine Arguments*, consulté le 2026-10-09. <https://docs.vllm.ai/en/stable/configuration/engine_args/>
[^3]: vLLM Project, *Parallelism and Scaling — Tensor Parallelism*. <https://docs.vllm.ai/en/stable/serving/parallelism_scaling/>
[^4]: vLLM Project, *Parallelism and Scaling — Multi-node deployment*, consulté le 2026-10-09. <https://docs.vllm.ai/en/stable/serving/parallelism_scaling/>
[^5]: vLLM Project, *Disaggregated Prefill and Decode*, consulté le 2026-10-09. <https://docs.vllm.ai/en/stable/features/disagg_prefill/>
[^6]: vLLM Project, *Quantized KV Cache*, consulté le 2026-10-09. <https://docs.vllm.ai/en/stable/features/quantization/quantized_kvcache/>
[^7]: vLLM Project, *Automatic Prefix Caching*, consulté le 2026-10-10. <https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/>
[^8]: vLLM Project, *CLI Reference — `vllm serve`*, consulté le 2026-10-09 · vLLM Project, *Release v0.29.0* (ajout de `--max-num-queued-reqs`), 2026-09-09. <https://docs.vllm.ai/en/stable/cli/serve/> · <https://github.com/vllm-project/vllm/releases/tag/v0.29.0>
[^9]: vLLM Project, *Release v0.28.0*, 2026-08-26 · *Release v0.33.0*, 2026-11-02 · *Release v0.35.0* (CUDA 13.2.1 par défaut, images Docker en Python 3.14), 2026-12-08. <https://github.com/vllm-project/vllm/releases/tag/v0.28.0> · <https://github.com/vllm-project/vllm/releases/tag/v0.33.0rc3> · <https://github.com/vllm-project/vllm/releases/tag/v0.35.0>
[^10]: vLLM Project, *GGUF*, consulté le 2026-10-09. <https://docs.vllm.ai/en/stable/features/quantization/gguf/>
[^12]: vLLM Project, *Release v0.24.0*, 2026-06-29. <https://github.com/vllm-project/vllm/releases/tag/v0.24.0>
[^13]: vLLM Project, *Release v0.31.0*, 2026-10-05. <https://github.com/vllm-project/vllm/releases/tag/v0.31.0>
[^15]: vLLM Project, *Release v0.32.0* (corrige CVE-2026-115917, vLLM ≤ 0.31.x), 18 octobre 2026. <https://github.com/vllm-project/vllm/releases/tag/v0.32.0> · <https://github.com/vllm-project/vllm/pull/61009>
[^16]: vLLM Project, *Release v0.34.0*, 16 novembre 2026 · PR #56492 *[Core] Extensible KV cache*. <https://github.com/vllm-project/vllm/releases/tag/v0.34.0> · <https://github.com/vllm-project/vllm/pull/56492>
[^17]: LiteLLM, *Trimming Input Messages*, *Proxy — All settings* et *Fallbacks*, lus le 2026-12-15. <https://docs.litellm.ai/docs/completion/message_trimming> · <https://docs.litellm.ai/docs/proxy/config_settings> · <https://docs.litellm.ai/docs/proxy/reliability>

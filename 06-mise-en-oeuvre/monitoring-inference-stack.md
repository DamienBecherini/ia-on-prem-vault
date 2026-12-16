---
title: "📊 Monitoring de la stack d'inférence"
description: Quoi surveiller sur une stack vLLM ou Ollama avec Prometheus et Grafana — métriques GPU, KV Cache, débit, alertes et traces.
sidebar:
  order: 6
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: true
---

> [!tip] En bref
> Sans monitoring, une dégradation de débit ou un OOM GPU passe inaperçu jusqu'à ce qu'un utilisateur se plaigne. Cette page dit avec quels composants surveiller une stack vLLM ou Ollama, quelles métriques de vLLM et du GPU regarder, à quels seuils alerter, et ce que les traces ajoutent.

---

## Architecture de monitoring

```mermaid
flowchart TD
    subgraph Sources["Sources de métriques"]
        A["vLLM /metrics"]
        B["nvidia-smi"] --> C["nvidia-dcgm-exporter"]
        D["OS"] --> E["node-exporter"]
    end
    Sources --> P["Prometheus\n(scrape + store)"]
    P --> G["Grafana\n(dashboards + alertes)"]
```

---

## 1. Les composants

Quatre conteneurs suffisent : **Prometheus** relève et garde les mesures, **Grafana** les affiche et alerte, l'**exporteur DCGM** de NVIDIA publie celles des cartes graphiques, **node-exporter** celles du système.

> [!warning] Ce qu'il faut verrouiller
> - **Ports liés à `127.0.0.1`** : Prometheus et les exporteurs répondent sans authentification. Pour ouvrir Grafana depuis un autre poste, passez par un tunnel SSH ou par le reverse proxy authentifié de la page [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité]].
> - **Mot de passe de Grafana hors du fichier Compose**, dans un fichier `.env`, et inscription libre coupée (`GF_USERS_ALLOW_SIGN_UP=false`).
> - **Versions figées** : une image `:latest` change sans prévenir, et celle de `grafana/grafana-oss` n'a plus bougé depuis juin 2026 (13.0.2) ; le dépôt `grafana/grafana` porte les versions courantes (relevé du 7 décembre 2026)[^15].

---

## 2. Ce que Prometheus interroge

Quatre sources : vLLM, l'exporteur des cartes, l'exporteur du système et, pour Ollama, le reverse proxy placé devant lui.

Le endpoint `/metrics` de vLLM n'est pas protégé par `--api-key` : ne l'exposez qu'au réseau de Prometheus. Version minimale : vLLM ≥ 0.35.0 (voir [[06-mise-en-oeuvre/local-inference-security|Sécurité de l'inférence locale]]).

> [!note] Ollama vs vLLM
> vLLM expose nativement un endpoint `/metrics` compatible Prometheus[^1]. Ollama n'expose pas de `/metrics` Prometheus documenté au T4 2026[^10] : instrumentez au niveau du reverse proxy (Caddy expose nativement des métriques Prometheus sur son endpoint d'administration ; Nginx via `nginx-prometheus-exporter`) ou exploitez les champs `eval_count`, `eval_duration` et `prompt_eval_duration` (en nanosecondes) des réponses `/api/generate` et `/api/chat` : `eval_count` divisé par `eval_duration` donne le débit. `ollama ps` montre les modèles chargés et la VRAM occupée, et les durées de génération se lisent dans les journaux du service ; il n'existe pas de sous-commande `ollama logs`[^9]. Les exporters communautaires cités dans les anciennes versions de ce guide ne sont plus disponibles (dépôts supprimés au 2026-10-09).

---

## 3. Métriques vLLM — les essentielles

vLLM expose ses métriques sur `GET /metrics`[^1]. Voici celles à surveiller en priorité :

### Débit et files d'attente

| Métrique | Description | Seuil d'alerte |
| :-- | :-- | :-- |
| `vllm:num_requests_running` | Requêtes en cours de traitement | > 80% de `--max-num-seqs` |
| `vllm:num_requests_waiting` | Requêtes en file d'attente | > 0 pendant 1 min |
| `rate(vllm:generation_tokens_total[1m])` | Débit de génération en tokens/s (dérivé du compteur ; la jauge V0 `avg_generation_throughput_toks_per_s` a disparu)[^1] | < seuil défini par usage |
| `vllm:prompt_tokens_total` | Tokens de prompt traités (cumulé) | — (trend) |
| `vllm:generation_tokens_total` | Tokens générés (cumulé) | — (trend) |
| `vllm:request_success_total` | Requêtes terminées | — |

La documentation vLLM nomme les compteurs sans suffixe (`vllm:generation_tokens`, `vllm:num_preemptions`) ; l'exposition Prometheus leur ajoute `_total`, d'où `vllm:generation_tokens_total` dans les requêtes ci-dessus[^1].

### KV Cache

| Métrique | Description | Seuil d'alerte |
| :-- | :-- | :-- |
| `vllm:kv_cache_usage_perc` | Fraction du KV Cache occupée (1 = 100 %) | > 0.90 |
| `vllm:num_preemptions_total` | Requêtes préemptées (KV Cache plein) | > 0 régulier |

> [!note] Métrique renommée
> `vllm:gpu_cache_usage_perc` et `vllm:cpu_cache_usage_perc` (moteur V0) ont disparu de la référence : la jauge courante est `vllm:kv_cache_usage_perc`. Les métriques dépréciées sont masquées une version après et supprimées deux versions après (`--show-hidden-metrics-for-version=X.Y` pour les réafficher temporairement)[^1].

> [!warning] Préemptions
> Quand le KV Cache est plein, le moteur V1 ne swappe plus vers la RAM : il **préempte** des requêtes et recalcule leur préfixe. Un `vllm:num_preemptions_total` qui croît régulièrement signifie que la VRAM est insuffisante pour la charge : réduire `--max-model-len` ou `--max-num-seqs`[^2], ou ajouter un déport CPU explicite (`--kv-transfer-config '{"kv_connector":"OffloadingConnector",…}'`, métriques `vllm:simple_kv_offload_*`)[^1][^8].

### Latences

| Métrique | Description |
| :-- | :-- |
| `vllm:time_to_first_token_seconds` | Distribution TTFT par requête |
| `vllm:inter_token_latency_seconds` | Latence entre deux tokens générés (histogramme)[^1] |
| `vllm:request_time_per_output_token_seconds` | Temps moyen par token de sortie, par requête (remplace `vllm:time_per_output_token_seconds`)[^1] |
| `vllm:e2e_request_latency_seconds` | Latence end-to-end |

---

## 4. Métriques GPU (DCGM Exporter)

NVIDIA DCGM Exporter expose des métriques GPU détaillées[^3] :

| Métrique DCGM | Description | Seuil d'alerte |
| :-- | :-- | :-- |
| `DCGM_FI_DEV_GPU_UTIL` | Utilisation GPU (%) | < 10% pendant > 5 min (gaspillage) |
| `DCGM_FI_DEV_MEM_COPY_UTIL` | Utilisation bus mémoire (%) | > 90% soutenu |
| `DCGM_FI_DEV_FB_USED` | VRAM utilisée (MiB) | > 95% de la VRAM totale (sauf GPU servis par vLLM ≥ 0.34, qui occupe volontairement presque toute la VRAM : surveiller plutôt `vllm:kv_cache_usage_perc`) |
| `DCGM_FI_DEV_GPU_TEMP` | Température GPU (°C) | > 83°C (throttling probable) |
| `DCGM_FI_DEV_POWER_USAGE` | Consommation (W) | > TDP déclaré |
| `DCGM_FI_DEV_NVLINK_BANDWIDTH_TOTAL` | Débit NVLink agrégé (Mo/s) | — (trend sur clusters) |

`DCGM_FI_DEV_FB_TOTAL` n'est pas exporté par défaut : ajoutez-le au fichier de compteurs de l'exporteur ou utilisez `DCGM_FI_DEV_FB_FREE` dans l'alerte `VRAMAlmostFull`[^3].

---

## 5. Dashboards Grafana recommandés

Deux tableaux de bord publiés sur Grafana.com s'importent par leur numéro : *NVIDIA DCGM Exporter* (**12239**) pour les cartes[^4] et *Node Exporter Full* (**1860**) pour le système[^5]. Il n'existe pas de dashboard vLLM publié sur Grafana.com (état au 2026-10-10), mais le projet fournit un exemple officiel *Prometheus and Grafana* dans son dépôt (`examples/observability/`)[^14] : partez de son `grafana.json` plutôt que de zéro.

---

## 6. Alertes Prometheus

| Alerte | Condition | Pendant | Gravité |
| :-- | :-- | :-- | :-- |
| `VLLMKVCacheHigh` | `vllm:kv_cache_usage_perc > 0.90` | 2 min | avertissement : risque de préemption |
| `VLLMRequestQueueBacklog` | `vllm:num_requests_waiting > 0` | 1 min | avertissement |
| `GPUTemperatureHigh` | `DCGM_FI_DEV_GPU_TEMP > 83` | 5 min | critique : bridage probable |
| `VRAMAlmostFull` | `(DCGM_FI_DEV_FB_USED / DCGM_FI_DEV_FB_TOTAL) > 0.95` | 2 min | critique |

Prometheus évalue ces règles ; pour être prévenu, il faut lui ajouter Alertmanager.

Deux précautions pour `VRAMAlmostFull` : excluez les GPU servis par vLLM ≥ 0.34, qui réserve volontairement presque toute la VRAM (surveillez plutôt `vllm:kv_cache_usage_perc`), et tant que `DCGM_FI_DEV_FB_TOTAL` n'est pas exporté (section 4), divisez par `DCGM_FI_DEV_FB_USED + DCGM_FI_DEV_FB_FREE`.

---

## 7. Traces vs. Métriques — OpenTelemetry pour les stacks agentiques

Prometheus et Grafana répondent à la question *"Le serveur va-t-il bien ?"*. Ils ne répondent pas à *"Pourquoi cette requête a-t-elle pris 30 secondes ?"*.

### Le problème agentique

Dans un pipeline RAG ou multi-agents, une requête traverse plusieurs services avant de produire une réponse. Si un utilisateur se plaint d'une latence de 30s, Grafana vous dira que le GPU était à 70% d'utilisation — ce qui ne suffit pas à diagnostiquer la cause. Ce qu'il faut, c'est la **trace** de la requête complète :

```
Requête utilisateur (30s total)
├── VectorDB Qdrant     — 4s  (recherche sémantique)
├── Agent routing       — 2s  (choix de l'outil)
├── SearXNG web search  — 20s (timeout réseau ⚠️)
└── LLM generation      — 4s  (200 tokens @ 50 tok/s)
```

Sans traces, l'ingénieur cherche dans les logs de chaque service séparément. Avec des traces OpenTelemetry, la requête complète est visualisée en un seul waterfall dans un outil dédié.

### OpenTelemetry (OTEL) — intégration native vLLM et LiteLLM

LiteLLM et vLLM supportent OpenTelemetry nativement[^11] : chacun exporte ses traces vers un collecteur, et vLLM peut y ajouter des traces détaillées, coûteuses (`--collect-detailed-traces`).

### Conventions sémantiques GenAI : des noms qui changent encore

Pour que les outils se comprennent, OpenTelemetry définit des noms communs pour les appels aux modèles : `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`… Ces conventions sont toujours au statut « Development ». Elles ont quitté le dépôt principal d'OpenTelemetry pour un dépôt à part, dont la première version (v0.1.0, 21 novembre 2026) renomme encore des métriques : l'histogramme `gen_ai.client.token.usage`, par exemple, y est remplacé[^16].

Ce que cela change en pratique :

- **Les outils n'émettent pas tous les mêmes noms.** vLLM 0.34 écrit encore `gen_ai.usage.prompt_tokens` et `gen_ai.usage.completion_tokens` dans ses traces. LiteLLM a un mode qui suit les conventions récentes, à activer avec `OTEL_SEMCONV_STABILITY_OPT_IN=gen_ai_latest_experimental`[^17].
- **Figez les versions.** Un tableau de bord ou une alerte bâtis sur ces attributs peuvent casser à la mise à jour d'un composant. Épinglez les versions de vLLM, de LiteLLM et du collecteur, et relisez les notes de version avant de monter.
- **Le contenu des prompts.** La spécification ne capture ni prompt ni réponse par défaut (`OTEL_INSTRUMENTATION_GENAI_CAPTURE_CONTENT`, valeur `NO_CONTENT`). Mais chaque outil a son propre réglage, et LiteLLM documente encore l'ancien nom de la variable (`OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`). Vérifiez ce que le vôtre envoie réellement avant de brancher un outil de traces : un prompt peut contenir des données personnelles[^16][^17].

### Stack d'observabilité LLM recommandée

Pour une infrastructure on-premise souveraine, trois options :

| Outil | Type | Points forts | Déploiement |
| :-- | :-- | :-- | :-- |
| **Langfuse** (self-hosted, v4) | Traces + éval LLM | Interface dédiée LLM, coûts par token, évaluation qualité | Docker Compose officiel (usage local et tests) ; Helm en production[^6] |
| **Jaeger** | Traces distribuées | Standard CNCF, léger, intégré Kubernetes | Docker `jaegertracing/all-in-one` |
| **Arize Phoenix** | Traces + debug agent | Spécialisé agents/RAG, gratuit ; licence Elastic 2.0 (*source-available*, non OSI, interdit de le proposer en service managé) | `pip install arize-phoenix`[^7][^12] |

> [!warning] Télémétrie activée par défaut
> Langfuse et Phoenix envoient des statistiques d'usage à leur éditeur même auto-hébergés (sans traces ni prompts, d'après leur documentation). À couper : `TELEMETRY_ENABLED=false` sur tous les conteneurs Langfuse, `PHOENIX_TELEMETRY_ENABLED=false` pour Phoenix. Opik (Apache-2.0) fait de même (`OPIK_USAGE_REPORT_ENABLED=false`). Détail et sources : [[05-agents-et-assistants-on-prem/agents-custodiens/briques-autour-de-l-agent|🧱 Briques autour de l'agent]].

**Phoenix à plusieurs comptes :** prenez au moins la 23.0.0 (11 décembre 2026). Avant elle, un simple membre pouvait faire envoyer à un serveur de son choix les clés d'API des fournisseurs de modèles enregistrées par l'administrateur, qu'il n'a pas le droit de lire[^18].

**Stack minimale pour un agent custodien :** Langfuse et un collecteur OpenTelemetry. Langfuse v4 n'est plus un conteneur unique : il lui faut PostgreSQL, ClickHouse, Redis ou Valkey et un stockage S3 (MinIO en local)[^6]. Le collecteur reçoit les traces sur deux ports (4317 et 4318), à publier sur `127.0.0.1` seulement.

> [!note] Métriques ≠ Traces : les deux sont complémentaires
> - **Prometheus/Grafana** → alerting automatique, dashboards de santé, SLOs
> - **OTEL/Langfuse** → débogage par requête, analyse des patterns de latence, évaluation qualité des réponses agentiques
>
> En production d'agents, les deux sont nécessaires. Les métriques détectent qu'il y a un problème, les traces expliquent pourquoi.

---

## Sauvegarde de l'état applicatif (DRP)

Le monitoring détecte les pannes — mais sans sauvegarde, le redémarrage après incident peut prendre des heures ou perdre des données. Voici les états à protéger dans une stack d'inférence locale.

### Ce qu'il faut sauvegarder

| Composant | Données critiques | Méthode recommandée |
| :-- | :-- | :-- |
| **Qdrant** (base vectorielle) | Collections + snapshots d'index | `POST /collections/{name}/snapshots` → snapshot local ; copier vers stockage externe |
| **Milvus** (base vectorielle) | Collections, segments, métadonnées | Milvus Backup CLI (`milvus-backup create`) vers S3 local ou NAS |
| **SQLite** (Memory Tree, historiques) | Fichier `.db` | `cp` avec rotation quotidienne ou `sqlite3 .backup` en chaud |
| **Configuration vLLM / Ollama** | `config.yaml`, scripts de démarrage | Versionné dans Git — déjà couvert |
| **Modèles et adaptateurs** | Poids GGUF, LoRA fine-tunés | Poids de base = immuables (retélécharger) ; adaptateurs fine-tunés = sauvegarder sur NAS |

Fréquences suggérées : un snapshot de Qdrant et une sauvegarde de Milvus chaque nuit, gardés 7 jours ; SQLite toutes les heures si l'on y écrit souvent, sinon chaque jour ; les adaptateurs LoRA à chaque fin d'entraînement. Un snapshot Qdrant reste sur la machine (`/qdrant/snapshots/<collection>/`) tant qu'il n'est pas copié ailleurs.

### Procédure de reprise

1. **Redémarrer le conteneur** vLLM ou Ollama → les poids se rechargent depuis le SSD, en quelques secondes ou plusieurs minutes selon la taille du modèle et le disque (durées dans le [[04-blueprints/scenario-d-datacenter|Scénario D]])
2. **Restaurer Qdrant** depuis le dernier snapshot → `PUT /collections/{name}/snapshots/recover`
3. **Restaurer SQLite** → copier le fichier `.db` de sauvegarde à la place du fichier corrompu
4. **Vérifier** l'endpoint de santé (`/health` ou `/v1/models`)

Le délai de reprise visé dépend du scénario : voir [[04-blueprints/scenario-b-sme-appliance|Scénario B]] et [[04-blueprints/scenario-d-datacenter|Scénario D]].

---

## Voir aussi

- [[06-mise-en-oeuvre/configure-vllm-multi-gpu|⚙️ Configurer vLLM multi-GPU]] — endpoint `/metrics` et paramètres
- [[04-blueprints/scenario-c-desktop-cluster|🖥️ Scénario C]] — monitoring Exo/Thunderbolt

---

## Sources et Références

[^1]: vLLM Project, *Metrics*, consulté le 2026-10-09. <https://docs.vllm.ai/en/stable/usage/metrics/>
[^2]: vLLM Project, *Engine Arguments*, consulté le 2026-10-09. <https://docs.vllm.ai/en/stable/configuration/engine_args/>
[^3]: NVIDIA, *DCGM Exporter*, consulté le 2026-10-09. <https://github.com/NVIDIA/dcgm-exporter>
[^4]: Grafana Labs, *NVIDIA DCGM Exporter Dashboard* (ID 12239, GPU metrics visualization). <https://grafana.com/grafana/dashboards/12239-nvidia-dcgm-exporter-dashboard/>
[^5]: Grafana Labs, *Node Exporter Full Dashboard*. <https://grafana.com/grafana/dashboards/1860-node-exporter-full/>
[^6]: Langfuse, *Self-Hosting*, consulté le 2026-10-09. <https://langfuse.com/self-hosting>
[^7]: Arize AI, *Arize Phoenix — LLM Observability*, consulté le 2026-10-09. <https://arize.com/docs/phoenix>
[^8]: vLLM Project, *Disaggregated Prefill and Decode*, consulté le 2026-10-09. <https://docs.vllm.ai/en/stable/features/disagg_prefill/>
[^9]: Ollama, *Troubleshooting*, consulté le 2026-10-09 · dépôt `ollama/ollama`, `cmd/cmd.go` (liste des sous-commandes, sans `logs`). <https://docs.ollama.com/troubleshooting> · <https://github.com/ollama/ollama>
[^10]: Ollama, *API Reference*, consulté le 2026-10-09. <https://docs.ollama.com/api>
[^11]: LiteLLM, *OpenTelemetry Integration*, consulté le 2026-10-09 · vLLM Project, *CLI Reference — `vllm serve`*, consulté le 2026-10-09. <https://docs.litellm.ai/docs/observability/opentelemetry_integration> · <https://docs.vllm.ai/en/stable/cli/serve/>
[^12]: Arize AI, dépôt `Arize-ai/phoenix`, fichier `LICENSE` (Elastic License 2.0) et *Release arize-phoenix-v20.0.0*, 2026-08-11. <https://github.com/Arize-ai/phoenix/blob/main/LICENSE> · <https://github.com/Arize-ai/phoenix/releases/tag/arize-phoenix-v20.0.0>
[^14]: vLLM Project, dépôt `vllm-project/vllm`, `examples/observability/prometheus_grafana/` et `examples/observability/dashboards/grafana/`, arborescence `main` consultée le 2026-10-10. <https://github.com/vllm-project/vllm/tree/main/examples/observability/prometheus_grafana>
[^15]: Docker Hub, dépôts `grafana/grafana-oss` (dernière version : 13.0.2, 2026-06-02) et `grafana/grafana` (13.3.2), relevés le 2026-12-07. <https://hub.docker.com/r/grafana/grafana-oss/tags>
[^16]: OpenTelemetry, *Semantic conventions for generative AI systems* et dépôt `open-telemetry/semantic-conventions-genai` (README : « Status: Development »), consultés le 2026-12-08. <https://opentelemetry.io/docs/specs/semconv/gen-ai/> · <https://github.com/open-telemetry/semantic-conventions-genai>
[^17]: vLLM Project, `vllm/tracing/utils.py` à la v0.34.0 · LiteLLM, *OpenTelemetry Integration*, consultés le 2026-12-08. <https://github.com/vllm-project/vllm/blob/v0.34.0/vllm/tracing/utils.py> · <https://docs.litellm.ai/docs/observability/opentelemetry_integration>
[^18]: Arize AI, *GHSA-xffh-vgvr-5fpf*, 2026-12-14 (gravité moyenne, versions < 23.0.0) · *Release arize-phoenix-v23.0.0*, 2026-12-11. <https://github.com/Arize-ai/phoenix/security/advisories/GHSA-xffh-vgvr-5fpf> · <https://github.com/Arize-ai/phoenix/releases/tag/arize-phoenix-v23.0.0>

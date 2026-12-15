---
title: "🚀 Démarrer avec Ollama"
description: Ce qu'il faut savoir pour démarrer avec Ollama — prérequis, taille des modèles, API, réglages de contexte et de concurrence, exposition au réseau.
sidebar:
  order: 3
last_modified: "2026-12-15"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

> [!tip] En bref
> Ollama est le moyen le plus rapide de faire tourner un LLM en local. Cette page couvre les prérequis, le premier modèle, l'API compatible OpenAI et les réglages qui comptent. Comptez 15 minutes pour avoir un modèle 8B qui répond à vos premières requêtes.

---

## Prérequis

- **macOS** (Apple Silicon recommandé — depuis Ollama 0.40, octobre 2026, les architectures compatibles tournent par défaut sur le moteur MLX d'Apple[^3]) ou **Linux** (GPU NVIDIA ou AMD, ou CPU seul)
- Windows : supporté via WSL2 ou installeur natif — les performances GPU nécessitent les pilotes CUDA ou ROCm
- Au moins 8 Go de RAM (16+ recommandé pour un 7B/8B confortable)
- Espace disque : 5–50 Go selon le modèle téléchargé

> [!note] Quel matériel pour quel modèle ?
> Voir [[03-stack-logicielle/choose-your-model|🗺️ Choisir son modèle]] et [[01-fondations/quantization-4bit-8bit|Quantification]] pour calculer l'empreinte VRAM/RAM avant de télécharger.

---

## Installation

Un script sur macOS et Linux, un installeur sous Windows ([ollama.com/download](https://ollama.com/download)) : dans les deux cas, Ollama s'installe comme un service qui démarre avec la machine.

> [!note] `ollama` sans argument
> Depuis la version 0.32 (juillet 2026), taper simplement `ollama` lance un agent de codage interactif qui propose par défaut un modèle *cloud* (`glm-5.2:cloud`) ; depuis la 0.34.2 (septembre 2026), un écran de première exécution propose de se connecter ou de « continuer en local ». Choisissez **continuer en local** : l'inférence locale ne requiert aucun compte, et `ollama run <modèle>` reste la commande à utiliser dans ce guide. La même version 0.32 affiche un avertissement « modèle ancien » au lancement de CodeLlama, Qwen2.5, Llama 3.x, Mistral ou DeepSeek-R1 de base[^4].

---

## Premier modèle

`ollama run <modèle>` télécharge le modèle à la première exécution depuis [ollama.com/library](https://ollama.com/library), puis utilise le cache local. Tailles relevées sur le registre au 2026-10-09[^1] :

| Modèle | Taille |
| :-- | :-- |
| `llama3.2` (3B, très léger) | ~2 Go |
| `phi4-mini` (essai rapide) | ~2,5 Go |
| `qwen3.5:9b` (petit modèle récent) | ~6,5 Go (Q4_K_M) |
| `qwen3-coder:30b` (code) | ~18,6 Go |
| `qwen3.6:35b` | ~22,6 Go |

`qwen2.5-coder:14b` (~9 Go) reste disponible mais est signalé comme ancien par Ollama ≥ 0.32.

Les emplacements des logs par plateforme sont décrits dans la page de dépannage d'Ollama (il n'existe pas de sous-commande `ollama logs`)[^2].

Depuis Ollama 0.40.2 (octobre 2026), les modèles téléchargés avec une version antérieure sont réécrits en arrière-plan au premier lancement (originaux conservés comme sauvegardes) ; revenir à une version < 0.40 oblige à re-tirer les modèles — sur une appliance, épinglez la version d'Ollama[^5].

---

## L'API compatible OpenAI

Ollama expose une API REST sur `http://localhost:11434` compatible avec le format OpenAI. Toutes les bibliothèques qui utilisent l'API OpenAI fonctionnent sans modification en changeant l'URL de base.

Deux familles d'endpoints : l'API native (`/api/generate`) et le format OpenAI (`/v1/chat/completions`). Ollama ne vérifie pas la clé d'API : le SDK OpenAI en exige une, n'importe quelle valeur passe.

---

## Réglages utiles

### Contexte plus long

Par défaut, Ollama (serveur compris) choisit la fenêtre selon la VRAM : 4 096 tokens sous 24 Gio, 32k entre 24 et 48 Gio, 256k à partir de 48 Gio ; `OLLAMA_CONTEXT_LENGTH` fixe une autre valeur pour tout le serveur, et Ollama conseille au moins 64 000 tokens pour les agents et les outils de code[^6]. La fenêtre se règle aussi par requête (option `num_ctx`) ou, de façon persistante pour un modèle, dans un Modelfile (`PARAMETER num_ctx`).

> [!warning] VRAM et contexte
> Doubler la fenêtre de contexte peut doubler l'empreinte du [[00-lexique/kv-cache|KV Cache]]. Vérifiez que votre VRAM/RAM tient avant d'étendre à 32K ou 128K. Voir [[01-fondations/kv-cache-and-context|KV Cache & Contexte]].

### Requêtes concurrentes

Par défaut, chaque modèle ne traite qu'une requête à la fois (`OLLAMA_NUM_PARALLEL=1`) : la deuxième attend en file. Sur Mac, pour les modèles servis par MLX, Ollama choisit lui-même une valeur prudente selon la mémoire disponible. Relever cette valeur multiplie la mémoire réservée au contexte (parallélisme × `OLLAMA_CONTEXT_LENGTH`) ; `OLLAMA_MAX_LOADED_MODELS` (3 × nombre de GPU par défaut) borne le nombre de modèles chargés simultanément[^6]. Pour plusieurs utilisateurs réguliers, voir [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ Moteurs d'inférence]].

### Température et paramètres de génération

`temperature` règle la part de hasard (0 = réponses déterministes, 1 = plus créatives) et `num_predict` le nombre maximal de tokens générés ; tous deux se passent dans le champ `options` de la requête.

### Exposer Ollama sur le réseau local

Par défaut, Ollama n'écoute que sur `localhost`. La variable `OLLAMA_HOST=0.0.0.0` le rend accessible aux autres machines.

> [!warning] Sécurité réseau
> Sans authentification, n'importe qui sur votre réseau peut interroger le modèle. En production, placez un reverse proxy (nginx, Caddy) avec authentification basique ou token devant Ollama, ou utilisez [[00-lexique/litellm|LiteLLM]] comme gateway.

> [!warning] Mises à jour
> Ollama corrige des vulnérabilités sans toujours les détailler dans ses notes de version : gardez-le à jour (≥ 0.34.2 au minimum au T4 2026). La 0.31.2 ferme CVE-2026-102697 (exécution de commandes supplémentaires via le mode agent par injection de prompt, CVSS 7.8)[^7] ; la validation des redirections qui répond à CVE-2026-85180 (SSRF au `ollama pull`, de la 0.30.0 à la 0.33.2, CVSS 8.7) arrive avec la 0.34.2[^8] ; versions minimales et détail des avis : [[06-mise-en-oeuvre/local-inference-security|🔒 Sécurité de l'inférence locale]].

---

## Vérifier les performances

Débits de génération publiés, **relevés le 15 décembre 2026**. Chaque chiffre vient d'un seul poste, avec une requête à la fois :

| Matériel | Petit modèle (7B en Q4, 3,8 Go) | Grand modèle (70B en Q4, 42,5 Go) |
| :-- | :-- | :-- |
| RTX 5090 (32 Go) | 290 tok/s[^9] | Ne tient pas dans la carte |
| RTX 4090 (24 Go) | 186 tok/s[^9] | Ne tient pas dans la carte |
| RTX 3060 (12 Go) | 76 tok/s[^9] | Ne tient pas dans la carte |
| Mac M5 Ultra (GPU 80 cœurs) | 179 tok/s[^10] | Pas de mesure trouvée |
| Mac M5 Max (GPU 40 cœurs) | 120 tok/s[^10] | Pas de mesure trouvée |
| Mac M3 Ultra (GPU 80 cœurs) | 92 tok/s[^10] | 14 tok/s[^12] |
| Mac M4 Pro (GPU 20 cœurs) | 51 tok/s[^10] | Ne tient pas dans 48 Go (~36 Go allouables au GPU par défaut) |
| NVIDIA DGX Spark (128 Go) | 57 tok/s[^9] | 4,7 tok/s[^12] |
| AMD Ryzen AI Max+ 395 (128 Go) | 50 tok/s[^11] | 5,0 tok/s[^12] |
| Processeur seul (Ryzen 9 7950X) | 11 tok/s[^13] | Pas de mesure trouvée |

Un petit modèle répond vite sur toutes ces machines, sauf sur le processeur seul. Le 70B dense reste lent partout où il a été mesuré, Mac Ultra mis à part ; un [[00-lexique/moe|MoE]] récent est souvent un meilleur choix ([[03-stack-logicielle/choose-your-model|🗺️ Choisir son modèle local]]).

- **Le test.** `llama-bench`, l'outil de mesure de llama.cpp, fait générer 128 tokens à Llama 2 7B (Llama 3.1 8B pour le processeur seul) et à Llama 3.1 70B. Les modèles sont anciens, mais les mêmes d'une machine à l'autre : ces chiffres comparent des machines, ils n'annoncent pas le débit de votre modèle.
- **Les Mac M3 et M4** ont été mesurés avec une version de llama.cpp de novembre 2023, imposée par le protocole de l'époque : une version actuelle peut donner un autre résultat.
- **Ollama sur Mac** utilise MLX par défaut depuis la 0.40. Sur un M5 Ultra, Qwen3.8-27B en 4 bits génère 55 tok/s avec MLX, contre 48 avec llama.cpp[^14].

Pour votre machine, calculez le débit avec les champs `eval_count` et `eval_duration` des réponses, et suivez le protocole de [[06-mise-en-oeuvre/evaluate-local-model|🧪 Évaluer un modèle local]]. Le lien entre débit et mémoire est expliqué dans [[01-fondations/memory-bandwidth|🏎️ La Bande Passante Mémoire]].

---

## Prochaines étapes

- **Choisir le bon modèle pour votre tâche** → [[03-stack-logicielle/choose-your-model|🗺️ Choisir son modèle local]]
- **Passer à la production multi-utilisateurs** → [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ vLLM en production]]
- **Évaluer la qualité** → [[06-mise-en-oeuvre/evaluate-local-model|🧪 Évaluer un modèle local]]
- **Connecter un agent ou un RAG** → [[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]]

---

## Sources et Références

[^1]: Ollama, *Library* et registre `registry.ollama.ai`, consultés le 2026-10-09. <https://ollama.com/library>
[^2]: Ollama, *Troubleshooting*, consulté le 2026-10-09 · dépôt `ollama/ollama`, `cmd/cmd.go` (liste des sous-commandes, sans `logs`). <https://docs.ollama.com/troubleshooting> · <https://github.com/ollama/ollama>
[^3]: Ollama, *Release v0.40.0*, octobre 2026. <https://github.com/ollama/ollama/releases/tag/v0.40.0>
[^4]: Ollama, *Release v0.32.0*, 11 juillet 2026 · Ollama, *Release v0.34.2*, 15 septembre 2026. <https://github.com/ollama/ollama/releases/tag/v0.32.0> · <https://github.com/ollama/ollama/releases/tag/v0.34.2>
[^5]: Ollama, *Release v0.40.2*, 8 octobre 2026. <https://github.com/ollama/ollama/releases/tag/v0.40.2>
[^6]: Ollama, *Context length* et code source `envconfig/config.go` ; *FAQ*, consultés le 2026-12-05. <https://docs.ollama.com/context-length> · <https://github.com/ollama/ollama/blob/main/envconfig/config.go> · <https://docs.ollama.com/faq>
[^7]: MITRE, *CVE-2026-102697*, publiée le 2026-09-29 · Ollama, *Release v0.31.2*, 6 juillet 2026. <https://cveawg.mitre.org/api/cve/CVE-2026-102697> · <https://github.com/ollama/ollama/releases/tag/v0.31.2>
[^8]: VulnCheck, *Ollama 0.30.0 through 0.33.2 SSRF via Cross-Host Tensor Blob Redirect* (CVE-2026-85180), 2026-09-03 · Ollama, *PR #18512 « x/transfer, server: tighten redirect handling for registry requests »* (commit du 2026-09-17). <https://www.vulncheck.com/advisories/ollama-0.30.0-through-0.33.2-ssrf-via-cross-host-tensor-blob-redirect> · <https://github.com/ollama/ollama/pull/18512>
[^9]: ggml-org, *Performance of llama.cpp on Nvidia CUDA* (tableau « no FA », colonne tg128), version du 2026-09-06. <https://github.com/ggml-org/llama.cpp/discussions/15013>
[^10]: ggml-org, *Performance of llama.cpp on Apple Silicon M-series* (colonne « Q4_0 TG »), version du 2026-11-24. <https://github.com/ggml-org/llama.cpp/discussions/4167>
[^11]: ggml-org, *Performance of llama.cpp on AMD ROCm (HIP)* (tableau « no FA », colonne tg128), version du 2025-12-07. <https://github.com/ggml-org/llama.cpp/discussions/15021>
[^12]: J. Geerling, *AI Benchmarks*, section « Llama 3.1:70b » (Q4_K_M, 39,59 Gio), version du 2026-09-22. <https://github.com/geerlingguy/ai-benchmarks>
[^13]: I. Kawrakow, *Latest CPU performance comparison with llama.cpp* (« 8B Q4_0 », tg128, colonne llama.cpp), 2024-12-24. <https://github.com/ikawrakow/ik_llama.cpp/discussions/164>
[^14]: tristanbes, *m5-ultra-llm-bench* (Qwen3.8 27B, prompt de 512 tokens), mesures du 2026-10-23. <https://huggingface.co/datasets/tristanbes/m5-ultra-llm-bench>

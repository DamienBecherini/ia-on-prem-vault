---
title: "🚀 Démarrer avec Ollama"
description: Ce qu'il faut savoir pour démarrer avec Ollama — prérequis, taille des modèles, API, réglages de contexte et de concurrence, exposition au réseau.
sidebar:
  order: 3
last_modified: "2026-12-13"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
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

Ordres de grandeur indicatifs (mesures communautaires sur llama.cpp, mi-2026, non sourcées individuellement ; sur Apple Silicon, Ollama ≥ 0.40 utilise MLX par défaut et les débits peuvent différer — mesurez avec les champs `eval_count` et `eval_duration` des réponses et le protocole de [[06-mise-en-oeuvre/evaluate-local-model|🧪 Évaluer un modèle local]]). Les lignes Apple portent sur la génération précédente, faute de mesure publiée pour le Mac Studio M5 (bornes théoriques dans [[01-fondations/memory-bandwidth|🏎️ La Bande Passante Mémoire]]) :

| Matériel | Modèle 8B Q4 | Modèle 70B Q4 |
| :-- | :-- | :-- |
| MacBook Pro M4 Pro 48 Go (génération 2024, 273 Go/s) | ~30–50 tok/s | ✗ (~40 Go de poids > ~36 Go allouables au GPU par défaut ; borne ≤ 6,8 tok/s même après `sysctl`) |
| Mac Studio M3 Ultra 256 Go (génération 2025, 819 Go/s) | ~50–70 tok/s | ~12–18 tok/s |
| AMD Ryzen AI Max PRO (192 Go, 273 Go/s) | ~25–35 tok/s | ~4–6 tok/s |
| RTX 4090 (24 Go VRAM) | ~50–80 tok/s | Partiel offloading |
| CPU seul (pas de GPU) | ~3–8 tok/s | < 2 tok/s |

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

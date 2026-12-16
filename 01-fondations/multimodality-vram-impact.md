---
title: "🖼️ Multimodalité : Impact Matériel (VRAM & KV Cache)"
description: "Ce que changent images, documents scannés et audio pour l'infrastructure : encodeurs visuels, coût en VRAM, lien avec le KV Cache et blueprints concernés."
sidebar:
  order: 6
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

> [!tip] En bref
> Ajouter de la vision à un LLM ajoute un **encodeur visuel**, qui occupe 0,3 à 1,2 Go de VRAM, et transforme chaque image en centaines ou en milliers de tokens : l'équivalent d'un long texte dans le KV Cache. Une image 1024×1024 produit 280 visual tokens avec Gemma 4, réglage par défaut, et 1 024 avec Qwen3.8-27B : autant de contexte qu'un texte d'environ 200 à 800 mots.

---

## Pourquoi la multimodalité change le calcul matériel

Un LLM pur traite du texte : chaque token est un vecteur numérique issu d'un vocabulaire. La complexité mémoire est prévisible et bien documentée.

Un **VLM (Vision Language Model)** ajoute un composant amont : un **encodeur visuel** qui transforme les pixels d'une image en une séquence de vecteurs que le LLM peut "lire". Ce chemin supplémentaire a des conséquences directes sur la [[00-lexique/vram|VRAM]], le [[00-lexique/kv-cache|KV Cache]] et la latence.

---

## L'encodeur visuel : anatomie et empreinte VRAM

### Comment ça fonctionne

```mermaid
flowchart TD
    A["🖼️ Image (pixels)"] --> B["Encodeur visuel\n(ex. CLIP-ViT-L/14, SigLIP)\ndécoupe en patches 14×14 px\nencode chaque patch en vecteur"]
    B --> C["Séquence de visual tokens\n(256 à quelques milliers de tokens selon le modèle et la résolution)"]
    C --> D["Projecteur (MLP de connexion)"]
    D --> E["LLM backbone\n(Qwen, Mistral, LLaMA…)"]
```

L'encodeur et le projecteur sont des poids supplémentaires chargés **en plus** du LLM backbone.

### Empreinte VRAM approximative par famille

| Modèle | Encodeur visuel | Mémoire des poids | Visual tokens par image |
| :-- | :-- | :-- | :-- |
| Qwen3.8-27B (dense)[^1] | 461M (~0,9 Go) | ~56 Go en BF16, ~18 Go en Q4 | 1 par carré de 32×32 pixels : 1 024 pour une image 1024×1024, de 64 à 16 384 selon la taille |
| Qwen4-35B-A3B (MoE)[^2] | 447M (~0,9 Go) | 21 à 25 Go en Q4 | même règle que Qwen3.8-27B |
| Gemma 4 31B (dense)[^7] | 576M (~1,2 Go) | ~63 Go en BF16, ~19 Go en Q4 | 280 par défaut, quelle que soit la taille de l'image |
| Gemma 4 E4B (petit)[^7] | 169M (~0,3 Go) | ~16 Go en BF16, ~6,6 Go en Q4 | 280 par défaut |

*Calculs à partir des poids et des fichiers de configuration publiés ; tailles en Q4 : [[03-stack-logicielle/choose-your-model|Choisir son modèle]].*

> [!note] Ordres de grandeur
> L'encodeur visuel lui-même pèse généralement **0,3 à 1,2 Go** de VRAM en BF16 — négligeable comparé au backbone. L'impact mémoire dominant vient des **visual tokens injectés dans le KV Cache**, pas de l'encodeur.

---

## L'impact sur le KV Cache

Le KV Cache stocke les états intermédiaires de chaque token du contexte. Les visual tokens s'y comportent **exactement comme des tokens texte** : ils occupent la même quantité d'espace par token.

### Formule de référence

Pour un cache en 16 bits :

```
KV Cache par token = 2 (K+V) × nombre_de_couches_à_attention_classique × têtes_KV × dimension_tête × 2 octets
```

Pour Qwen3.8-27B, 16 de ses 64 couches sont à attention classique (4 têtes KV de dimension 256)[^1] ; les autres gardent un état de taille fixe (voir [[01-fondations/kv-cache-and-context|KV Cache et contexte]]) :

```
2 × 16 × 4 × 256 × 2 = 65 536 octets = 64 Kio par token
```

### Comparaison texte vs image

| Entrée | Tokens | KV Cache (Qwen3.8-27B, 64 Kio par token) |
| :-- | :-- | :-- |
| Document texte de 500 mots | ~650 | ~43 Mo |
| Image 1024×1024 | 1 024 | ~67 Mo |
| Page A4 numérisée à 150 points par pouce | ~2 150 | ~140 Mo |
| PDF de 10 pages converti en images | ~21 500 | ~1,4 Go |

*Calcul, pas mesure : le moteur y ajoute ses tampons. Son occupation réelle se lit dans les métriques de vLLM[^4].*

> [!warning] L'effet cumulatif dans un batch
> En production avec plusieurs requêtes concurrentes (vLLM continuous batching), chaque image dans le batch occupe son slot KV Cache. Dix images 1024×1024 simultanées sur Qwen3.8-27B : ~670 Mo de KV Cache pour les images seules (10 × 1 024 tokens × 64 Kio), avant tout contexte texte.

---

## Audio : Whisper comme pré-traitement

La transcription audio (réunions, dictées, appels clients) est souvent mentionnée avec la vision, mais son architecture est fondamentalement différente.

**Whisper n'est pas un VLM.** C'est un modèle sequence-to-sequence indépendant :

```mermaid
flowchart TD
    A["🎵 Audio (WAV/MP3)"] --> B["Whisper\n(modèle distinct — ~80 Mo à ~3 Go)\ntranscrit en texte"]
    B --> C["Texte (tokens normaux)"]
    C --> D["LLM backbone\n(si analyse du transcript souhaitée)"]
```

### Empreinte VRAM Whisper

| Modèle Whisper | Paramètres | VRAM |
| :-- | :-- | :-- |
| tiny | 39 M | ~80 Mo |
| base | 74 M | ~145 Mo |
| small | 244 M | ~480 Mo |
| medium | 769 M | ~1,5 Go |
| large-v3 | 1,5 B | ~3 Go |

*Source : OpenAI Whisper [^3]*

> [!tip] Whisper peut tourner en CPU
> Pour la transcription non-temps-réel (batch), Whisper fonctionne correctement sur CPU avec `whisper.cpp`. La VRAM GPU n'est mobilisée que si vous forcez la transcription GPU pour la latence temps réel.

**En français, Whisper n'est pas le plus précis.** Sur du français lu à voix haute, le classement ASR Leaderboard, hébergé par Hugging Face, mesure 6,36 % de mots erronés (WER) pour Whisper large-v3, 5,42 % pour Parakeet TDT 0.6B v3 et 4,83 % pour Canary 1B v2, deux modèles de NVIDIA sous licence CC BY 4.0. Les meilleurs modèles ouverts du tableau sont Cohere Transcribe (4,05 %) et Voxtral Small 24B (4,13 %), sous Apache 2.0[^6]. Sur la carte de datacenter du banc d'essai, Parakeet est aussi une quinzaine de fois plus rapide que Whisper large-v3. L'écart de précision reste faible, et il vient de textes lus (livres audio, Wikipédia) : rien n'y est mesuré sur de vraies réunions en français. Comparez-les sur vos propres enregistrements ; Meetily propose Whisper et Parakeet (voir [[05-agents-et-assistants-on-prem/assistants-personnels/index|Assistants personnels]]).

**Temps réel : une alternative à Whisper.** Pour sous-titrer une réunion en direct, Mistral publie depuis février 2026 **Voxtral Mini 4B Realtime** (Apache 2.0) : un modèle de transcription nativement en streaming, avec un délai réglable de 80 ms à 2,4 s, 13 langues dont le français (WER de 6,4 % en français à 480 ms de délai selon l'éditeur), servi par vLLM[^5]. Contrairement à Whisper, il ne se pose pas sur CPU : l'éditeur indique un GPU d'au moins 16 Go (poids BF16, ~4,4B paramètres), à prévoir en plus du LLM. Whisper sur CPU reste le bon choix pour le batch ; Voxtral se justifie quand la latence compte. Mistral en décline des variantes par langue (dialectes arabes en octobre 2026).

**Conséquence architecturale :** Whisper peut coexister avec un VLM sur la même machine sans compétition VRAM significative, à condition de ne pas les exécuter simultanément sur GPU. En pipeline asynchrone (transcription → résumé LLM), une séquence est parfaitement viable sur un Blueprint B.

---

## Carte des blueprints

| Blueprint | VLM faisable ? | Modèle recommandé | Contrainte principale |
| :-- | :-- | :-- | :-- |
| A — Labo Dev (GPU 24 Go) | ✅ Oui | Qwen3.8-27B en Q4 (~18 Go) | Peu de place pour le contexte : quelques images à la fois |
| A — Labo Dev (mémoire unifiée 64 Go) | ✅ Oui | Qwen3.8-27B, ou Qwen4-35B-A3B pour le débit | La bande passante mémoire limite la vitesse |
| B — Appliance PME (128 Go mémoire unifiée) | ✅ Oui | Qwen3.8-27B ou Muse Glimmer 30B | De la place pour plusieurs utilisateurs, mais chacun écrit plus lentement que sur un GPU |
| C — Cluster Bureau (4× 64 Go unifiés) | ✅ Oui | Qwen3.8-27B sur un seul nœud | Le cluster n'apporte rien pour la vision seule |
| D — Datacenter (8× GPU 80 Go) | ✅ Oui | MiMo-V2.6-Flash ou Mistral Large 4 (matériel dans [[03-stack-logicielle/choose-your-model\|Choisir son modèle]]) | Production, haute concurrence |

> [!note] Budgétisation VRAM
> Pour ajouter de la vision à votre blueprint, comptez : **VRAM backbone + 0,3–1,2 Go (encodeur en BF16) + 20–30 % de marge KV Cache supplémentaire** pour les requêtes visuelles en batch.

---

## Points de vigilance en production

1. **Context length surprises** : une requête "simple" (image + question courte) peut consommer 1 000 à 2 000 tokens, et jusqu'à 16 384 pour une très grande image avec Qwen3.8-27B, là où la question texte équivalente n'en utilisait que 50. Adapter `max_model_len` dans vLLM en conséquence.

2. **Prefill asymétrique** : le prefill d'une image (passage de tous les visual tokens dans le transformeur) est computationnellement plus dense qu'un prefill texte équivalent en tokens. La latence du premier token (TTFT) est plus élevée.

3. **Résolution et découpe** : des modèles comme Qwen3.8-27B adaptent le nombre de visual tokens à la taille de l'image : doubler la largeur et la hauteur multiplie le coût par quatre. Redimensionnez les images avant l'envoi.

4. **Quantification partielle** : les encodeurs visuels supportent mal la quantification agressive (Q4 ou Q2). Si vous quantifiez le backbone pour économiser de la VRAM, gardez l'encodeur visuel en FP16 ou Q8.

---

## Voir aussi

- [[00-lexique/kv-cache|KV Cache]] — mécanique détaillée du cache d'attention
- [[00-lexique/vram|VRAM]] — empreinte mémoire des modèles
- [[01-fondations/quantization-4bit-8bit|🗜️ Quantification 4-bit & 8-bit]] — réduire l'empreinte VRAM
- [[01-fondations/kv-cache-and-context|🧠 KV Cache et fenêtre de contexte]]
- [[01-fondations/unified-memory-vs-ram-vs-vram|💾 Mémoire unifiée vs RAM vs VRAM]]
- [[04-blueprints/scenario-b-sme-appliance|🏢 Scénario B — Appliance PME]]

---

## Sources et Références

[^1]: Qwen, *Qwen3.8-27B* (`config.json`, `preprocessor_config.json` et en-têtes des poids), lus le 2026-12-16. <https://huggingface.co/Qwen/Qwen3.8-27B>
[^2]: Qwen, *Qwen4-35B-A3B* (mêmes fichiers), lus le 2026-12-16. <https://huggingface.co/Qwen/Qwen4-35B-A3B>
[^3]: OpenAI, *Whisper model card*. <https://github.com/openai/whisper>
[^4]: vLLM Project, *Production Metrics — KV cache usage*. <https://docs.vllm.ai/en/stable/usage/metrics/>
[^5]: Mistral AI, *Voxtral Mini 4B Realtime 2602*, Hugging Face, février 2026 ; *Voxtral Mini 4B Realtime Arabic*, 2026-10-08. <https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602> · <https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-Arabic>
[^6]: V. Srivastav et al., *ASR Leaderboard: Towards Reproducible and Transparent Multilingual and Long-Form Speech Recognition Evaluation*, arXiv:2510.06961v4, 2026-03-30 (tableau 4, colonnes FR et RTFx : 1 720 pour Parakeet, 111 pour Whisper ; jeux CoVoST-2, FLEURS et MLS ; mesures sur une NVIDIA A100 80 Go) ; licences : fiches Hugging Face `nvidia/canary-1b-v2`, `nvidia/parakeet-tdt-0.6b-v3`, `CohereLabs/cohere-transcribe-03-2026` et `mistralai/Voxtral-Small-24B-2507`, relevées le 2026-12-15. <https://arxiv.org/abs/2510.06961v4>
[^7]: Google, *Gemma 4 31B IT* et *Gemma 4 E4B IT* (`config.json` et en-têtes des poids), lus le 2026-12-16. <https://huggingface.co/google/gemma-4-31B-it> · <https://huggingface.co/google/gemma-4-E4B-it>

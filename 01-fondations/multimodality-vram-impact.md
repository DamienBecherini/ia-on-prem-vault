---
title: "🖼️ Multimodalité : Impact Matériel (VRAM & KV Cache)"
description: "Ce que changent images, documents scannés et audio pour l'infrastructure : encodeurs visuels, coût en VRAM, lien avec le KV Cache et blueprints concernés."
sidebar:
  order: 6
last_modified: "2026-12-15"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

> [!tip] En bref
> Ajouter de la vision à un LLM ajoute un **encodeur visuel** qui consomme 0,6 à 1,4 Go de VRAM en FP16 et transforme chaque image en centaines à milliers de tokens — l'équivalent d'un long texte en termes de KV Cache. Une image 1024×1024 produit de 256 visual tokens (Gemma 3) à ~4 160 (Pixtral 12B) selon le modèle : elle peut occuper autant d'espace de contexte qu'un texte de 200 à 3 200 mots.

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

| Modèle VLM | LLM backbone | Encodeur visuel | VRAM totale (FP16) | Visual tokens / image |
| :-- | :-- | :-- | :-- | :-- |
| LLaVA 1.6 (Mistral 7B) | 7B | CLIP-ViT-L/14, 304M (~0,6 Go) | ~15 Go | 576 (vue de base 336×336) à ~2 880 (AnyRes : 4 tuiles + vue globale) |
| Qwen2-VL 7B | 7B | ViT 675M (~1,35 Go) | ~16 Go | 4–16 384 (dynamique ; ~1 369 pour une image 1024×1024) |
| Qwen2-VL 72B | 72B | ViT 675M (~1,35 Go) | ~144 Go | 4–16 384 (dynamique ; ~1 369 pour une image 1024×1024) |
| Pixtral 12B (Mistral) | 12B | Vision encoder 400M (~0,8 Go) | ~26 Go | jusqu'à ~4 160 (4 096 patches 16×16 pour une image 1024×1024, + 64 jetons de fin de rangée) |
| Gemma 3 27B Vision | 27B | SigLIP 400M (~0,8 Go) | ~54 Go | 256 par image 896×896 (+ 256 par recadrage avec Pan & Scan) |

*Sources : LLaVA [^1] · Qwen2-VL [^2]*

> [!note] Ordres de grandeur
> L'encodeur visuel lui-même pèse généralement **0,6 à 1,4 Go** de VRAM en FP16 — négligeable comparé au backbone. L'impact mémoire dominant vient des **visual tokens injectés dans le KV Cache**, pas de l'encodeur.

---

## L'impact sur le KV Cache

Le KV Cache stocke les états intermédiaires de chaque token du contexte. Les visual tokens s'y comportent **exactement comme des tokens texte** : ils occupent la même quantité d'espace par token.

### Formule de référence

Pour un modèle à précision FP16 :

```
KV Cache par token = 2 (K+V) × nombre_de_couches × têtes_KV × dimension_tête × 2 octets
```

Pour un LLM 7B typique en GQA (Mistral 7B, backbone de LLaVA 1.6 : 32 couches, 8 têtes KV, 128 dim de tête) :

```
≈ 2 × 32 × 8 × 128 × 2 = 131 072 octets ≈ 128 Kio (~0,13 Mo) par token — 512 Kio en MHA complet (32 têtes KV, ex. Llama 2 7B)
```

### Comparaison texte vs image

| Input | Tokens typiques | KV Cache estimé (7B GQA, ~0,13 Mo/token) |
| :-- | :-- | :-- |
| Document texte 500 mots | ~650 tokens | ~85 Mo |
| Image 336×336 (LLaVA 1.5, ou vue de base de LLaVA 1.6) | ~576 tokens | ~75 Mo |
| Image 1024×1024 (LLaVA 1.6 AnyRes : 4 tuiles + vue globale) | ~2 880 tokens | ~377 Mo |
| Image 1024×1024 (Qwen2-VL dynamique) | ~1 369 tokens | ~179 Mo (~79 Mo sur le backbone Qwen2-VL 7B : 28 couches, 4 têtes KV) |
| PDF 10 pages converti en images | ~5 000–40 000 tokens (≈ 500 à 4 000 par page selon le modèle et la résolution, le haut de la fourchette avec Pixtral 12B) | ~0,65–5,2 Go |

*Source : vLLM metrics [^4]*

> [!warning] L'effet cumulatif dans un batch
> En production avec plusieurs requêtes concurrentes (vLLM continuous batching), chaque image dans le batch occupe son slot KV Cache. Dix images 1024×1024 simultanées sur un Qwen2-VL 7B : ~785 Mo de KV Cache pour les images seules (10 × 1 369 tokens × 56 Kio), avant tout contexte texte.

---

## Audio : Whisper comme pré-traitement

La transcription audio (réunions, dictées, appels clients) est souvent mentionnée avec la vision, mais son architecture est fondamentalement différente.

**Whisper n'est pas un VLM.** C'est un modèle sequence-to-sequence indépendant :

```mermaid
flowchart TD
    A["🎵 Audio (WAV/MP3)"] --> B["Whisper\n(modèle distinct — 39 Mo à 1,5 Go)\ntranscrit en texte"]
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
| A — Labo Dev (RTX 4090, 24 Go) | ✅ Oui | LLaVA 1.6 7B, Qwen2-VL 7B | Images HD limitées en batch simultané |
| A — Labo Dev (mémoire unifiée 64 Go) | ✅ Oui | Qwen2-VL 7B ou Pixtral 12B | Bande passante mémoire unifée = facteur limitant |
| B — Appliance PME (128 Go mémoire unifiée) | ✅ Oui | Qwen2-VL 7B ou 72B Q4 | 70B en vision = lent, mais fonctionnel |
| C — Cluster Bureau (4× 64 Go unifiés) | ✅ Oui | Pixtral 12B, Qwen2-VL 72B distribué | Exo requis pour distribuer un 72B vision |
| D — Datacenter (8× GPU 80 Go) | ✅ Oui | Qwen2-VL 72B, Pixtral Large | Cas d'usage production haute concurrence |

> [!note] Budgétisation VRAM
> Pour ajouter de la vision à votre blueprint, comptez : **VRAM backbone + 0,6–1,4 Go (encodeur en FP16) + 20–30 % de marge KV Cache supplémentaire** pour les requêtes visuelles en batch.

---

## Points de vigilance en production

1. **Context length surprises** : une requête "simple" (image + question courte) peut consommer jusqu'à ~4 200 tokens (Pixtral 12B, image 1024×1024), là où la question texte équivalente n'en utilisait que 50. Adapter `max_model_len` dans vLLM en conséquence.

2. **Prefill asymétrique** : le prefill d'une image (passage de tous les visual tokens dans le transformeur) est computationnellement plus dense qu'un prefill texte équivalent en tokens. La latence du premier token (TTFT) est plus élevée.

3. **Résolution et découpe** : les VLMs modernes (LLaVA 1.6 HD, Qwen2-VL) adaptent dynamiquement le nombre de visual tokens à la résolution de l'image. Envoyer des images non redimensionnées peut multiplier le coût par 4–8×.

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

[^1]: Liu et al., *Visual Instruction Tuning (LLaVA)*. <https://arxiv.org/abs/2304.08485>
[^2]: Alibaba Cloud, *Qwen2-VL model documentation* (consulté le 2026-11-19) ; P. Wang et al., *Qwen2-VL* (arXiv:2409.12191). <https://huggingface.co/Qwen/Qwen2-VL-7B-Instruct>
[^3]: OpenAI, *Whisper model card*. <https://github.com/openai/whisper>
[^4]: vLLM Project, *Production Metrics — KV cache usage*. <https://docs.vllm.ai/en/stable/usage/metrics/>
[^5]: Mistral AI, *Voxtral Mini 4B Realtime 2602*, Hugging Face, février 2026 ; *Voxtral Mini 4B Realtime Arabic*, 2026-10-08. <https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602> · <https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-Arabic>
[^6]: V. Srivastav et al., *ASR Leaderboard: Towards Reproducible and Transparent Multilingual and Long-Form Speech Recognition Evaluation*, arXiv:2510.06961v4, 2026-03-30 (tableau 4, colonnes FR et RTFx : 1 720 pour Parakeet, 111 pour Whisper ; jeux CoVoST-2, FLEURS et MLS ; mesures sur une NVIDIA A100 80 Go) ; licences : fiches Hugging Face `nvidia/canary-1b-v2`, `nvidia/parakeet-tdt-0.6b-v3`, `CohereLabs/cohere-transcribe-03-2026` et `mistralai/Voxtral-Small-24B-2507`, relevées le 2026-12-15. <https://arxiv.org/abs/2510.06961v4>

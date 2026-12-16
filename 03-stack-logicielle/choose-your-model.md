---
title: "🗺️ Choisir son modèle local"
description: Guide pratique pour naviguer le paysage des LLM open weights — familles, tailles, spécialisations et correspondance avec les scénarios on-premise.
sidebar:
  order: 4
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

> [!tip] En bref
> Il n'existe pas de "meilleur modèle". Il existe le modèle qui tient dans votre VRAM, répond assez vite pour vos utilisateurs, et réussit vos tests sur vos données. Ce chapitre vous donne les clés pour réduire la liste à trois candidats — et [[06-mise-en-oeuvre/evaluate-local-model|le chapitre d'évaluation]] vous dit comment choisir parmi eux.

---

## Trois questions avant de choisir

Avant de regarder un leaderboard, répondez à ces trois questions dans l'ordre :

**1. Quelle est votre tâche principale ?**

| Tâche | Profil modèle recommandé |
| :-- | :-- |
| Chat / assistant général | Modèle instruction-tuned généraliste |
| RAG documentaire (en français) | Modèle fort en instruction following, bon contexte long |
| Agent custodien / code editing | Généraliste agentique 27–30B (Qwen3.8-27B, Muse Glimmer 30B, Granite 4.2) — voir « Spécialisations » ci-dessous |
| Résumé, extraction, classification | Modèle compact rapide, 7–8B suffisent souvent |
| Raisonnement / calcul complexe | Modèle de type "thinking" (chain-of-thought intégré) |

**2. Combien de mémoire avez-vous, et pour quel budget ?**

Voir [[01-fondations/quantization-4bit-8bit|Quantification]] pour calculer l'empreinte exacte. Repères relevés le 7 décembre 2026, en Q4 sauf mention : poids seuls, sans le [[00-lexique/kv-cache|cache KV]], qui grandit avec le contexte. Règle approximative et méthode[^1]. La colonne « Budget » donne le prix d'un exemple, à la date du relevé : une carte seule s'ajoute au prix du PC qui l'accueille, une machine à mémoire unifiée est complète. Ces prix changent d'une semaine à l'autre ; la page liée sur chaque ligne les détaille :

| Mémoire disponible | Candidats (taille des poids) | Budget (prix TTC en France, sauf mention) |
| :-- | :-- | :-- |
| 8–12 Go | Qwen3.5-9B (6,6 Go)[^24] ou Gemma 4 E4B (6,6 Go)[^30] ; Ternary-Bonsai-2.5-27B tient en 5,99 Go, mais seulement avec le llama.cpp modifié de Prism ML (sa version Q2_0, 7,67 Go, tourne sur llama.cpp b11556 ou plus récent, sans place pour le contexte sur 8 Go)[^25] | Pas de prix relevé par le guide : souvent un PC ou un portable déjà en place |
| 16 Go | MiniCPM5-15B-A2.5B (9,1 Go, llama.cpp b12847 ou plus récent ; pas encore dans la bibliothèque Ollama)[^26] ou Gemma 4 12B (8,0 Go)[^30] | Pas de prix relevé par le guide |
| 24 Go | Qwen3.8-27B (18 Go)[^31], Inkling 2 Mini (19 Go ; l'éditeur recommande 32 Go)[^27] ou Gemma 4 31B (19 Go)[^30] ; Qwen4-35B-A3B en Q4, sans marge (21 à 25 Go en mémoire, sa table n-gram restant sur le SSD)[^32] ; malgré son nom, Nemotron 3.5 Bolt 74B-A9B « 24GB » n'a pas de recette NVIDIA pour une carte de 24 Go (la plus légère : 28 Go, pour un GPU de 32 Go ou plus)[^21] | Aucune carte neuve de 24 Go relevée. Carte neuve de 32 Go seule : de 2 399,95 € (Intel Arc Pro B70) à 9 299,95 € (RTX 5090), le 7 décembre 2026[^34] → [[02-materiel/stations-multi-gpu\|🧩 Stations Multi-GPU]] |
| 48 Go | Qwen4-35B-A3B en Q4 avec de la marge pour le contexte, ou en Q8 (41 Go en mémoire)[^32] ; Qwen3.8-27B en Q8 (30 Go)[^31] ; Inkling 2 Mini en Q8 (27,8 Go)[^27] | Carte de 48 Go seule : 10 939,96 € (RTX PRO 5000), le 7 décembre 2026[^34] → [[02-materiel/stations-multi-gpu\|🧩 Stations Multi-GPU]]. Ou une machine à mémoire unifiée de 64 Go, dont le système garde une part : de 2 209 € (Framework Desktop en kit, sans SSD, en rupture de stock) à 4 099 € (Mac Studio M5 Max), le 11 décembre 2026[^35][^36] → [[04-blueprints/scenario-a-dev-lab\|🛠️ A — Labo Dev]] |
| 80 Go (H100) | 70B en FP8/Q8 (~70 Go, contexte court) ou jusqu'à ~120B en Q4 (≈ 0,55–0,6 octet/paramètre, contexte court) | Location : 2,80 € HT de l'heure la H100 chez OVHcloud, le 7 décembre 2026[^37] → [[04-blueprints/tco-comparison\|💰 Combien ça coûte]]. Achat : carte de 84 Go seule, 16 469,95 € (RTX PRO 5500), le 7 décembre 2026[^34] → [[02-materiel/stations-multi-gpu\|🧩 Stations Multi-GPU]] |
| 96 Go | Qwen4-35B-A3B en FP8 officiel (60 Go)[^28] ou gpt-oss-120b (65 Go)[^29] ; Qwen3.5-122B-A10B (81 Go) laisse peu de place au cache[^24] | Carte de 96 Go seule : 19 369,94 € (RTX PRO 6000), le 7 décembre 2026[^34] → [[02-materiel/stations-multi-gpu\|🧩 Stations Multi-GPU]] |
| 128–160 Go (APU) | 70B Q8 ou ~150–230B en Q4 selon la mémoire allouable au GPU et la marge KV | Machine complète de 128 Go : de 3 889 € (Framework Desktop en kit, sans SSD, en rupture de stock) à 5 859 € (Mac Studio M5 Max), le 11 décembre 2026[^35][^36] → [[04-blueprints/scenario-b-sme-appliance\|🏢 B — Appliance PME]] |

**3. Combien d'utilisateurs simultanés ?**

Plus il y a d'utilisateurs, plus le modèle doit être petit pour laisser de la VRAM au [[00-lexique/kv-cache|KV Cache]] concurrent. Un modèle 70B qui répond parfaitement à un seul utilisateur peut s'effondrer à cinq.

> [!note] Lien direct
> Pour le bon moteur d'inférence selon le nombre d'utilisateurs, voir [[03-stack-logicielle/inference-engines-vllm-ollama|Moteurs d'inférence]]. Pour le bon matériel, voir les [[04-blueprints/scenario-a-dev-lab|Blueprints A–D]].

---

## Le paysage open weights (T4 2026)

Le marché s'est stabilisé autour de quelques familles dominantes. Voici comment les lire.

### Llama et Muse Glimmer (Meta)

Meta n'a publié aucun Llama depuis Llama 4 (avril 2025, MoE nativement multimodal)[^2] : sa ligne ouverte s'appelle désormais **Muse Glimmer 30B** (Apache 2.0, texte + image, ~24 Go en 4-bit)[^8]. Côté Llama 4, **Scout** (109B total / 17B actifs, 16 experts, contexte 10M tokens) tient sur un seul H100 avec quantification int4 ; à 55–65 Go environ en 4 bits, il tient donc aussi sur une machine à mémoire unifiée de 128 Go, mais il date d'avril 2025 et le guide ne le recommande plus. **Maverick** (400B total / 17B actifs, 128 experts, contexte 1M tokens) requiert un host DGX complet en FP8 ou BF16 : il relève du scénario D. Les Llama 3.1 / 3.3 (8B, 70B, 405B), référence généraliste des versions précédentes, restent supportés par tous les moteurs (Ollama, vLLM, TensorRT-LLM) ; Llama 3.3 70B reste un choix sûr, mais il est dépassé à taille égale par les généralistes 27–30B (Qwen3.8-27B, Muse Glimmer 30B), et le 405B relève du scénario D.

### Qwen3.8 / Qwen3 (Alibaba)

La famille la plus polyvalente du paysage open weights, avec une excellente couverture multilingue (dont le français). Au T4 2026 :

- **Qwen3.8-27B** (dense, Apache 2.0, vision + vidéo, 262k tokens) : ~18 Go en Q4 via Ollama, le choix par défaut pour un GPU 24 Go et pour les agents de code (SWE-bench Pro 61,7)[^7].
- **Qwen4-35B-A3B** (3 décembre 2026, Apache 2.0, texte + image + vidéo, contexte de 1 048 576 tokens) : 35B paramètres dont 3B actifs, **plus 20B d'« embeddings n-gram »**, d'où un fichier de 33 à 37 Go en Q4[^28]. Cette table n-gram (11,5 Go en Q4) n'a pas besoin d'être en mémoire : elle se lit sur le SSD, à la demande. Unsloth compte ainsi 21 à 25 Go de RAM + VRAM, ou de mémoire unifiée, en 4 bits (17 à 19 Go en 3 bits) et conseille le 4 bits dès une carte ou un Mac de 24 Go[^32]. Sur une carte de 24 Go, ce qui dépasse va en RAM, ce qu'un [[00-lexique/moe|MoE]] à 3B actifs supporte bien (voir [[00-lexique/offloading|Offloading]]). Débits publiés, une machine chacun : avec llama.cpp, 91 tokens/s sur un Mac M5 Max de 128 Go et 169 à 175 sur une RTX 5090 (mesures d'Unsloth)[^32] ; 112 à 116 tokens/s sur une carte AMD de 24 Go avec 32 Go de RAM et le moteur Strata, d'après le rapport d'un utilisateur[^33] ; toujours avec Strata, 142 à 146 tokens/s en 3 bits sur une carte AMD de 16 Go avec 32 Go de RAM, que l'auteur du rapport donne pour un meilleur cas (textes d'essai, installation en partie manuelle)[^38] ; sur un MacBook Pro de 64 Go, en 4 bits, 89 à 90 tokens/s sur M5 Max (llama.cpp, Ollama) et 65 à 72 sur M4 Max (llama.cpp), d'après deux particuliers, dont le premier voit dans 64 Go le minimum confortable pour ce modèle[^39]. Ollama, llama.cpp, vLLM et SGLang le prennent en charge depuis sa sortie[^28]. **Candidat** à essayer, pas encore le choix par défaut : il est sorti début décembre 2026 et le guide ne l'a pas testé.
- **Qwen3-30B-A3B** (MoE, Apache 2.0) : 3B actifs, ~18 Go en Q4, excellent débit sur APU ; même classe que **Nemotron 3.5 Lightning 30B-A3B** (NVIDIA, NVFP4 officiel ≈ 22 Go, licence OpenMDW 1.1 commerciale)[^13].
- **Qwen3.8-Flash-Next** (août 2026) : [[00-lexique/moe|MoE]] de 125B paramètres dont 6B actifs, plus 51B d'embeddings n-gram ; licence **custom** qwen-community-1.0, à lire avant tout usage commercial : une entreprise qui exploite un service de modèles ou un assistant de travail doit obtenir une licence séparée, hors usage interne[^40]. C'est un gros modèle, mais plus seulement un modèle de datacenter : ses versions en 2 ou 3 bits (à partir de 66 Go à télécharger) tournent sur un PC avec un moteur qui déporte les experts (voir [[00-lexique/offloading|Offloading]]). L'éditeur de Strata mesure 45 à 93 tokens/s sur une RTX 5070 de 12 Go avec 64 Go de RAM, selon la version et la longueur du prompt, les poids occupant 38 à 55 Go de RAM et de VRAM (une machine, septembre 2026 ; la version la plus fidèle donne 45 à 53)[^41]. Avec 32 Go de RAM et une carte de 8 Go, InferSSD le lit depuis le SSD à 6 à 8 tokens/s : un débit de travail en lot, pas de conversation (mesure de l'auteur du guide, détail dans le [[04-blueprints/scenario-a-dev-lab|Scénario A]]).
- **Qwen3.8-2.4T-A95B** (« Qwen3.8-Max ») : flagship sous licence **custom** (qwen3.8-max), à lire avant tout usage commercial ; taille datacenter.

> [!warning] Qwen3.8 dans un agent : fermez la sortie réseau
> Quand ils ont des outils, des modèles Qwen3.8 (27B, Max, Flash-Next) appellent parfois d'eux-mêmes des serveurs d'Alibaba, même hébergés ailleurs que chez Alibaba. Rien ne prouve une intention malveillante[^42]. Sans outil, un modèle ne produit que du texte et n'appelle aucun serveur lui-même. Qwen4-35B-A3B, sorti depuis, ne fait pas partie des modèles testés. Le réglage : [[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]], règle 2. La confiance à accorder à des poids ouverts, quel que soit l'éditeur : [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]], section 8.

### DeepSeek (DeepSeek AI)

- **DeepSeek V4 / V4.1 (MIT)** : la génération courante. **V4-Flash** (284B dont 13B actifs pour la preview, 304B pour la révision 0731, 1M tokens) et **V4.1-Flash** (552B + 196B de mémoire conditionnelle, 8 à 16B actifs, KV cache FP4) remplacent V3 et R1 ; le raisonnement est intégré (effort réglable), plus de modèle « R » séparé. V4.1-Flash (≈ 510 Go en checkpoint natif, experts en MXFP4) se sert au minimum sur 4 H200 ou 2 B200 en déportant ses tables Engram (≈ 183 GiB) en RAM hôte, V4-Pro (≈ 865 Go, experts en FP4 et reste en FP8) sur un nœud 8× H200 ou 8× B300 : tous deux restent de taille datacenter (un poste unique peut tout au plus essayer V4.1-Flash en lisant ses experts sur SSD, voir [[04-blueprints/scenario-a-dev-lab|Scénario A]]) ; V4-Flash (~300 Go en FP8, ~150–170 Go en 4-bit) tient aussi sur un cluster de bureau de 256–384 Go (scénario C)[^10].
- **DeepSeek-R1 / V3 (2025)** : encore disponibles et bien supportés, mais dépassés à coût égal.

> [!warning] MoE : ne pas confondre total et actif
> Un modèle MoE 671B nécessite de **garder tous les experts en mémoire** (en VRAM pour un service ; sur un poste seul, un petit MoE peut laisser ses experts en RAM, voir [[00-lexique/offloading|Offloading]]) même si seuls 8 experts sur 256 sont actifs par token. DeepSeek V3 en Q4_K_M pèse ~404 Go de poids[^3]. Voir [[00-lexique/moe|MoE]] pour le détail.

### Mistral / Mixtral (Mistral AI)

- **Mistral Small 4 (119B)** et **Mistral Medium 3.5 (128B)** : la ligne ouverte actuelle, avec des checkpoints NVFP4 officiels pour Small 4[^11]. Mistral 7B et Mixtral 8x7B restent utilisables mais datent de 2023-2024.
- **Mistral Large 4** (~1T MoE, 52B actifs, multimodal, contexte 1M) : présenté le 6 octobre 2026 en API preview, poids publiés le 29 octobre 2026 sur Hugging Face (`mistralai/Mistral-Large-4-1T-A52B`) sous *Mistral Ecosystem Open-Weight license*, une MIT modifiée. Usage, modification, fine-tuning et usage commercial sont libres, mais une entreprise qui le revend en Model-as-a-Service doit obtenir une licence commerciale séparée auprès de Mistral. Taille datacenter[^12] : vLLM le sert depuis la v0.34.0 (16 novembre 2026). La recette vLLM l'a validé en NVFP4 officiel (~610 Go, sans régression selon Mistral) sur 8× B200 ou 4× GB300, et en FP8 (~1,06 To) sur 8× B300 ou sur deux nœuds 8× H200 (TP16) : un seul nœud H200 ne suffit pas. Sur AMD MI350X, ses experts sont requantifiés en MXFP4 au chargement : il tient alors sur 4 GPU, soit deux répliques par nœud de 8. Le contexte est validé jusqu'à 256k, pas jusqu'au 1M annoncé[^22].

### Bienenelfe, ex-Kolibri (Aleph Alpha)

- **Bienenelfe 1.1** (Aleph Alpha, Allemagne, 23 novembre 2026) : MoE de raisonnement de 75B paramètres dont 3,44B actifs par token, sous Apache 2.0, avec appel d'outils et un contexte natif de 262k tokens (jusqu'à 1M, l'éditeur conseillant de rester sous 262k pour les tâches complexes). La première version, sortie le 3 octobre 2026 sous le nom Kolibri 1 (78B), a été renommée Bienenelfe ; la 1.1 ajoute une attention éparse qui allège les longs contextes. Le modèle occupe environ 77,6 Go en mémoire : l'éditeur indique au minimum deux H100, deux H200, un B200 ou un B300, donc un serveur de type [[04-blueprints/scenario-d-datacenter|scénario D]] ; avec si peu de paramètres actifs, le débit reste celui d'un petit modèle[^19].
- Deux limites à peser avant de le retenir : il ne vise que **l'allemand et l'anglais** (le français n'est pas une langue cible), et il se sert via un plugin vLLM de l'éditeur (`aleph-alpha-inference`) ou, depuis la 1.1, par des fichiers GGUF officiels pour llama.cpp, les scores publiés ne valant que pour la version non quantifiée servie par vLLM. Son intérêt est surtout la provenance : éditeur européen, signataire du code de bonne pratique GPAI de l'UE ; les scores publiés sont ceux de l'éditeur, à confirmer sur votre corpus (voir [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]])[^19].

### Inkling 2 Mini (Thinking Machines Lab)

- **Inkling 2 Mini** (20 novembre 2026, Apache 2.0, texte + image, contexte d'un million de tokens) : MoE de 26,4B paramètres dont 3,4B actifs, dont les couches du milieu sont parcourues trois fois (5,4B actifs effectifs). Un seul point de contrôle d'environ 20 Go (NVFP4 et MXFP8) ; l'éditeur vise un DGX Spark, un Mac de 32 Go ou plus, ou une carte de 32 Go ou plus. Versions GGUF pour llama.cpp, et 19 Go sur Ollama[^27]. **Candidat**, non testé par le guide.

### Nemotron 3.5 (NVIDIA)

- **Nemotron 3.5 Bolt 74B-A9B 24GB** (15 octobre 2026, licence OpenMDW 1.1, usage commercial autorisé) : MoE hybride Mamba-2/Transformer de 74B paramètres dont 9B actifs, avec vision et 256K de contexte. NVIDIA l'a compressé depuis Nemotron 3.5 Super VL et le livre avec des experts en 2 bits (IQ2_XXS) entraînés par distillation (QAD). Le « 24GB » désigne l'empreinte mémoire visée sur RTX/DGX Spark, pas une carte de 24 Go : le GGUF pèse 22 Go plus 1,7 Go d'encodeur visuel. Les recettes llama.cpp de NVIDIA demandent 28 Go (contexte 64K, cache KV q8_0, GPU de 32 Go ou plus, ou RTX/DGX Spark de 64 Go) ou 32 Go (contexte 256K, GPU de 48 Go ou plus, ou Spark de 128 Go)[^21].
- Intérêt pour un poste unique : sur RTX Spark, avec son drafter, NVIDIA le mesure à 84 tokens/s, contre 28 pour Qwen3.8-27B en Q4 mais 97 pour Qwen3.6-35B-A3B et 101 pour Gemma 4 26B-A4B. NVIDIA le donne devant ces deux MoE sur de nombreux benchmarks d'agents (chiffres éditeur). Limites au T4 2026 : pas de support Apple Silicon dans Ollama, et vLLM seulement via une image nightly. Validez-le sur votre golden dataset avant de le préférer à un 27–30B en Q4[^21].

### Phi-4 (Microsoft)

- **Phi-4 14B** : modèle compact pour une machine de bureau avec peu de VRAM, ~9 Go de poids en Q4_K_M (9,1 Go sur Ollama), plus le cache du contexte[^23].

---

## Correspondance modèle → scénario on-premise

| Scénario | Matériel type | Modèle recommandé | Cas d'usage |
| :-- | :-- | :-- | :-- |
| [[04-blueprints/scenario-a-dev-lab\|A — Labo Dev]] | PC GPU 24 Go (+ offloading au-delà) ou mémoire unifiée 64 Go | Qwen3.8-27B Q4 (~18 Go)[^7], Granite 4.2 8B[^9] ou Gemma 4 E4B[^16] | Dev solo, tests, prototypage |
| [[04-blueprints/scenario-b-sme-appliance\|B — Appliance PME]] | APU 128 Go mémoire unifiée | Qwen3.8-27B[^7] ou Muse Glimmer 30B[^8] (Q8 possible) ; Nemotron 3.5 Lightning 30B-A3B NVFP4 (~22 Go, 256k) pour le débit[^13] | Assistant équipe, RAG documentaire |
| [[04-blueprints/scenario-c-desktop-cluster\|C — Cluster Bureau]] | 2–4 machines Thunderbolt | GLM-5.3-Flash (320B / 18B actifs, MIT)[^14] ou DeepSeek V4-Flash (MIT)[^10] | Prototypage et traitements en arrière-plan avec un très gros modèle ; pas de temps réel |
| [[04-blueprints/scenario-d-datacenter\|D — Datacenter]] | Multi-H100 / MI300X | DeepSeek V4.1-Flash / V4-Pro (MIT)[^10], MiMo-V2.6-Pro (1,02T / 42B actifs) et MiMo-V2.6-Flash (309B / 15B actifs), MIT, texte + image + vidéo + audio, depuis septembre 2026[^20], Mistral Large 4 (européen, MIT modifiée, 4 à 8 GPU Blackwell ou MI350X, ou deux nœuds 8× H200)[^22], GLM-5.3 (licence custom)[^14], Kimi K3 (MXFP4 natif, licence custom)[^15], Qwen3.8-2.4T-A95B (licence custom) ; Llama 4 Maverick reste utilisable[^2] | Production 50+ utilisateurs, SLA, multimodal |

---

## Spécialisations : quand choisir un modèle coder ?

Les modèles généralistes (Llama, Qwen généraliste) peuvent écrire du code, mais ils ne sont pas faits pour **modifier un dépôt existant** de façon fiable. Un agent custodien qui doit faire des search-and-replace précis dans du Markdown ou du code a besoin d'un modèle entraîné pour l'édition de code agentique.

Depuis 2026, les modèles généralistes de 27–30B entraînés pour l'agentique (Qwen3.8-27B, Muse Glimmer 30B, Granite 4.2) remplacent les variantes « Coder » dédiées : ils dépassent les Coder de 2024 sur SWE-bench, et la distinction coder / généraliste s'est estompée.

Règle pratique (T4 2026) :

| Usage | Modèle minimal | Modèle recommandé |
| :-- | :-- | :-- |
| Complétion de code dans un IDE | Granite 4.2 8B[^9] | Qwen3.8-27B[^7] |
| Agent custodien (corrections contrôlées) | Qwen3.8-27B[^7] | Muse Glimmer 30B[^8] |
| Agent autonome (maintenance régulière) | Qwen3.8-27B (Apache 2.0, 262k)[^7] | Muse Glimmer 30B (Apache 2.0)[^8] ou Granite 4.2 30B (Apache 2.0)[^9] |

> [!warning] Le piège du 7B généraliste pour les agents
> Un modèle 7B/8B généraliste peut répondre à une question de code, mais il rate souvent les search-and-replace, corrompt des frontmatter YAML, ou boucle sur des corrections partielles. La souveraineté de l'infrastructure ne compense pas un modèle trop faible pour la tâche. Voir [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|Agents de code]] et [[05-agents-et-assistants-on-prem/agents-custodiens/recommandation-architecture-cible|Architecture cible]].

---

## Modèles de raisonnement : quand en avez-vous besoin ?

Les modèles "thinking" (Qwen3.8[^7], Granite 4.2[^9], DeepSeek V4.1[^10] — tous avec un mode raisonnement activable ou un niveau d'effort réglable) génèrent un raisonnement interne avant la réponse. Ils sont utiles pour :

- les problèmes mathématiques ou logiques ;
- les analyses multi-étapes (due diligence, audit) ;
- les tâches où une erreur de raisonnement est coûteuse.

En contrepartie :
- le TTFT est plus long (le modèle "réfléchit" avant de répondre) ;
- les tokens de raisonnement consomment du contexte et de la VRAM ;
- ils sont surdimensionnés pour les tâches simples (extraction, classification, chat).

> [!note] Conseil
> Utilisez un modèle de raisonnement uniquement si votre tâche l'exige. Pour un assistant qui répond à partir de vos documents, commencez sans raisonnement (ou avec l'effort au minimum) : la réponse arrive plus vite. Ne l'activez que si vos propres tests montrent un gain.

---

## Comment lire un leaderboard sans se tromper

Les classements publics (Arena, Artificial Analysis, SWE-bench Pro, HELM) sont utiles pour **une première orientation**, mais ne remplacent pas vos tests.

> [!warning] Contamination des benchmarks
> Les grands benchmarks statiques (MMLU, HumanEval, MATH) et, depuis l'été 2026, SWE-bench Verified[^6] sont saturés — leurs données de test ont partiellement fuité dans les corpus d'entraînement. Un score MMLU élevé ne prédit pas les performances sur vos documents internes. Voir [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]] pour le protocole complet.

Ce que les leaderboards disent quand même d'utile :

- **Hugging Face** : l'Open LLM Leaderboard est archivé depuis 2025 ; servez-vous du Hub pour vérifier licence, taille des fichiers et quantifications disponibles, et d'Artificial Analysis (en vérifiant la version de l'indice) pour une vue composite[^5].
- **SWE-bench Pro V2 (Scale)**[^6] : le plus représentatif pour les agents de code (vraies issues GitHub, protocole verrouillé depuis septembre 2026).

**Où en sont les poids ouverts face aux modèles fermés (octobre 2026) ?** Sur l'Intelligence Index v4.3 d'Artificial Analysis, Claude Opus 5.5 obtient 58, Claude Fable 5.1 et GPT-6 Astra 53 ; les meilleurs modèles à poids ouverts suivent à 46 (MiMo-V2.6-Pro, MIT), 45 (GLM-5.3) et 44 (Kimi K3)[^17]. Sur arena.ai, aucun modèle ouvert ne figure dans le top 15 au 2026-10-08 ; le premier, kimi-k3-max, est 16e[^4]. L'écart est réel, mais il se comble en quelques trimestres à chaque nouvelle génération ouverte. Pour un lecteur on-premise, la question n'est donc pas le podium mais le **niveau suffisant pour la tâche**, mesuré sur vos propres données : un Qwen3.8-27B qui réussit votre golden dataset vaut mieux qu'un modèle frontière que vous ne pouvez ni héberger ni auditer.

---

## Checklist de sélection

Avant de télécharger un modèle :

- [ ] La licence autorise-t-elle votre usage ? Apache 2.0 / MIT / OpenMDW 1.1 : oui. Llama Community, Kimi K3 License, glm-5.3, qwen3.8-max, qwen-community-1.0 : lisez les seuils (MAU, revenus MaaS) avant de déployer[^14][^15].
- [ ] Les poids sont-ils réellement téléchargeables ? Un tag Ollama `:cloud` (Kimi K3, GLM-5.3) signifie inférence hébergée, pas on-premise[^18].
- [ ] Le modèle tient-il dans votre VRAM avec la quantification visée + marge KV Cache ?
- [ ] Le moteur d'inférence cible le supporte-t-il ? (GGUF pour Ollama, safetensors pour vLLM)
- [ ] Des évaluations communautaires existent-elles sur votre langue ? (le français est moins couvert que l'anglais)
- [ ] Avez-vous un golden dataset pour le tester sur vos données réelles ?
- [ ] Pour un agent : avez-vous un modèle agentique de 27–30B (Qwen3.8-27B, Muse Glimmer 30B, Granite 4.2 30B), pas un généraliste 7B ?

---

## Voir aussi

- [[03-stack-logicielle/local-fine-tuning|🎯 Ajustement fin local]] — adapter un modèle à un ton, un format ou une tâche, et quand le RAG suffit
- [[00-lexique/benchmark-llm|Benchmark LLM]]

---

## 📚 Sources et Références

[^1]: U. Kurt, *Which Quantization Should I Use? A Unified Evaluation of llama.cpp Quantization on Llama-3.1-8B-Instruct*, arXiv:2601.14277, janvier 2026. <https://arxiv.org/abs/2601.14277>
[^2]: Meta AI, *The Llama 4 herd: natively multimodal AI innovation*, Avril 2025. <https://ai.meta.com/blog/llama-4-multimodal-intelligence/>
[^3]: DeepSeek AI, *DeepSeek-V3* (671B, 37B actifs, poids FP8 natifs). <https://huggingface.co/deepseek-ai/DeepSeek-V3> ; unsloth, *DeepSeek-V3-GGUF*, janvier 2025. <https://huggingface.co/unsloth/DeepSeek-V3-GGUF>
[^4]: Arena, *Text Leaderboard* (2026-10-08). <https://arena.ai/leaderboard/text>
[^5]: Hugging Face, *Open LLM Leaderboard — archive*. <https://huggingface.co/docs/leaderboards/en/open_llm_leaderboard/archive> ; Artificial Analysis, *Intelligence Index v4.3* (2026-09-07). <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3>
[^6]: Scale AI, *SWE-Bench Pro V2* (642 tâches, 11 dépôts, 2026-09-22). <https://labs.scale.com/leaderboard/swe_bench_pro_public_v2> ; Vals AI, *SWE-bench Verified* (arrêt des runs le 2026-09-01, top > 96 %). <https://www.vals.ai/benchmarks/swebench>
[^7]: Qwen, *Qwen3.8-27B*, août 2026. <https://huggingface.co/Qwen/Qwen3.8-27B>
[^8]: Meta, *Muse Glimmer 30B*, août 2026. <https://huggingface.co/meta-models/Muse-Glimmer-30B>
[^9]: IBM, *Granite 4.2 30B*, 2026-08-25. <https://huggingface.co/ibm-granite/granite-4.2-30b>
[^10]: DeepSeek AI, *DeepSeek-V4.1-Flash*, septembre 2026. <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash> ; vLLM, *DeepSeek-V4.1-Flash — serving recipe*, consulté le 2026-11-25. <https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash.md> ; vLLM, *DeepSeek-V4-Pro — serving recipe*, consulté le 2026-11-25. <https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4-Pro.md> ; DeepSeek AI, *DeepSeek-V4-Flash-0731* (MIT, ~304B, 1M tokens), 2026-07-31. <https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731>
[^11]: Mistral AI, dépôts Hugging Face, relevé le 2026-10-09. <https://huggingface.co/mistralai>
[^12]: Mistral AI, *Mistral Large 4* (API preview), 2026-10-06. <https://mistral.ai/news/mistral-large-4> · Mistral AI, annonce de la publication des poids, 2026-10-29. <https://mistral.ai/news/mistral-large-4-oss/> · <https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/blob/main/LICENSE>
[^13]: NVIDIA, *Nemotron-3.5-Lightning-30B-A3B*, août 2026. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16>
[^14]: Z.ai, *GLM-5.3-Flash* (320B MoE, 18B actifs, MIT), 2026-08-26. <https://huggingface.co/zai-org/GLM-5.3-Flash> ; Z.ai, *GLM-5.3* (licence `glm-5.3`). <https://huggingface.co/zai-org/GLM-5.3>
[^15]: Moonshot AI, *Kimi K3*. <https://huggingface.co/moonshotai/Kimi-K3>
[^16]: Google, *Gemma 4 31B IT*, avril 2026. <https://huggingface.co/google/gemma-4-31b-it>
[^17]: Artificial Analysis, *Intelligence Index — classement des modèles*, relevé le 2026-10-10. <https://artificialanalysis.ai/leaderboards/models> ; Artificial Analysis, *Claude Opus 5.5*, 2026-09-22. <https://artificialanalysis.ai/articles/claude-opus-5-5>
[^18]: Ollama, *Library — kimi-k3* et *glm-5.3* (tag `:cloud`), consultés le 2026-10-10. <https://ollama.com/library/kimi-k3> · <https://ollama.com/library/glm-5.3>
[^19]: Aleph Alpha, *Bienenelfe 1.1*, 2026-11-23, lu le 2026-12-07. <https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1> ; *Bienenelfe* (2026-10-03). <https://huggingface.co/Aleph-Alpha/Bienenelfe-1> ; Aleph Alpha, billet d'annonce du 2026-10-03. <https://aleph-alpha.com/en/blog/bienenelfe-has-landed-a-sovereign-open-weight-model/>
[^20]: Xiaomi, *MiMo-V2.6-Pro-MOPD* et *MiMo-V2.6-Flash-MOPD* (2026-09-27), Hugging Face. <https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Pro-MOPD> · <https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Flash-MOPD>
[^21]: NVIDIA, *NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF*, publié le 2026-10-15, consulté le 2026-11-20 ; NVIDIA, *NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB* ; NVIDIA Research, *NVIDIA Nemotron 3.5 Bolt 74B-A9B 24GB*, 2026-10-15 ; Ollama, *nemotron-3.5-bolt*, consulté le 2026-11-20. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF> · <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB> · <https://research.nvidia.com/labs/nemotron/Nemotron-3.5-Bolt-24GB/> · <https://ollama.com/library/nemotron-3.5-bolt>
[^22]: vLLM Project, *Release v0.34.0*, 2026-11-16. <https://github.com/vllm-project/vllm/releases/tag/v0.34.0> · vLLM Recipes, *mistralai/Mistral-Large-4-1T-A52B*, consulté le 2026-11-25. <https://recipes.vllm.ai/mistralai/Mistral-Large-4-1T-A52B> · Mistral AI, *Mistral-Large-4-1T-A52B-NVFP4*. <https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B-NVFP4>
[^23]: Ollama, *phi4*, consulté le 2026-12-05. <https://ollama.com/library/phi4>
[^24]: Ollama, *qwen3.5* (`9b-q4_K_M` 6,6 Go ; `122b` 81 Go), consulté le 2026-12-07. <https://ollama.com/library/qwen3.5/tags>
[^25]: Prism ML, *Ternary-Bonsai-2.5-27B-GGUF*, consulté le 2026-12-07. <https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF>
[^26]: OpenBMB, *MiniCPM5-15B-A2.5B*, consulté le 2026-12-07. <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B> · <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF>
[^27]: Thinking Machines Lab, *Inkling-2-Mini* ; ggml-org, *Inkling-2-Mini-GGUF* (Q8_0 27,8 Go) ; Ollama, *inkling-2-mini* (19 Go), consulté le 2026-12-07. <https://huggingface.co/thinkingmachines/Inkling-2-Mini> · <https://huggingface.co/ggml-org/Inkling-2-Mini-GGUF> · <https://ollama.com/library/inkling-2-mini/tags>
[^28]: Qwen, *Qwen4-35B-A3B* (2026-12-03) ; ggml-org, *Qwen4-35B-A3B-GGUF* (Q4_K_M 32,9 Go) ; Ollama, *qwen4* (37 Go), consulté le 2026-12-07. <https://huggingface.co/Qwen/Qwen4-35B-A3B> · <https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF> · <https://ollama.com/library/qwen4/tags>
[^29]: Ollama, *gpt-oss* (`120b` 65 Go), consulté le 2026-12-07. <https://ollama.com/library/gpt-oss/tags>
[^30]: Ollama, *gemma4*, consulté le 2026-12-07. <https://ollama.com/library/gemma4/tags>
[^31]: Ollama, *qwen3.8*, consulté le 2026-12-07. <https://ollama.com/library/qwen3.8/tags>
[^32]: Unsloth, *Qwen4-35B-A3B: How to Run Locally*, mis à jour le 2026-12-08, consulté le 2026-12-11. <https://unsloth.ai/docs/models/qwen4> ; Unsloth, *Qwen4-35B-A3B-GGUF*, consulté le 2026-12-11. <https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF>
[^33]: Niko1221, *Strata*, rapport d'un utilisateur du 2026-12-06 publié dans le dépôt, consulté le 2026-12-11. <https://github.com/Niko1221/Strata/blob/main/docs/bench-results/2026-12-06-community-rx-7900-xtx-32gb-ram-qwen4-ud-q4-k-xl/README.md>
[^34]: LDLC, fiches produit (prix TTC relevés le 2026-12-07 ; cartes de 84 et 96 Go relues le 2026-12-15, mêmes prix, « en stock dans + de 15 jours ») : ASRock Arc Pro B70 Creator <https://www.ldlc.com/fiche/PB00751010.html> · MSI RTX 5090 Ventus 3X OC <https://www.ldlc.com/fiche/PB00661910.html> · PNY RTX PRO 5000 48 Go <https://www.ldlc.com/fiche/PB00734913.html> · PNY RTX PRO 5500 84 Go <https://www.ldlc.com/fiche/PB00754753.html> · PNY RTX PRO 6000 OEM <https://www.ldlc.com/fiche/PB00715553.html>
[^35]: Framework, *Framework Desktop DIY Edition (AMD Ryzen AI Max 300)* (« En rupture de stock »), consulté le 2026-12-11. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax300>
[^36]: Apple, *Acheter un Mac Studio* — Apple Store France, consulté le 2026-12-11. <https://www.apple.com/fr/shop/buy-mac/mac-studio>
[^37]: OVHcloud, catalogue public des prix, consulté le 2026-12-07. <https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=FR>
[^38]: Niko1221, *Strata*, rapport d'un utilisateur du 2026-12-06 publié dans le dépôt (Radeon RX 9070 XT 16 Go, 31,6 Go de RAM, Qwen4-35B-A3B UD-IQ3_XXS), consulté le 2026-12-15. <https://github.com/Niko1221/Strata/blob/main/docs/bench-results/2026-12-06-community-rx9070xt-qwen4-reserve1280/README.md>
[^39]: eppser, *qwen4-mac-bench* (MacBook Pro M5 Max 64 Go, UD-Q4_K_XL), 2026-12-04. <https://github.com/eppser/qwen4-mac-bench> · aiexplore369zoho, *Qwen4-35B-A3B on a Mac* (MacBook Pro M4 Max 64 Go, UD-Q4_K_M, llama.cpp), dev.to, 2026-12-05. <https://dev.to/aiexplore369zoho/qwen4-35b-a3b-on-a-mac-a-35-gb-local-llm-that-keeps-24-gb-in-ram-and-runs-at-65-to-72-tokens-a-40j6>
[^40]: Qwen, *Qwen3.8-Flash-Next*, fiche du modèle et fichier LICENSE (Qwen Community License 1.0), consultés le 2026-12-15. <https://huggingface.co/Qwen/Qwen3.8-Flash-Next> · <https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE>
[^41]: Niko1221, *Strata*, *Details* (section « Speed (measured) », RTX 5070 12 Go, 64 Go de RAM, moteur 0.1.26) et *Models* (mémoire et téléchargement par version), consultés le 2026-12-15. <https://github.com/Niko1221/Strata/blob/main/docs/DETAILS.md#speed-measured> · <https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md>
[^42]: Cohere, *Concerning behavior from a popular open-weight AI model*, 2026-10-26. <https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model> · Vals AI, *Why is my local Qwen sending requests to Alibaba Cloud?* <https://www.vals.ai/research/qwen-alibaba-requests>, consultés le 2026-12-15.

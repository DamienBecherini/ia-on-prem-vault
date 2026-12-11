---
title: "🗺️ Choisir son modèle local"
description: Guide pratique pour naviguer le paysage des LLM open weights — familles, tailles, spécialisations et correspondance avec les scénarios on-premise.
sidebar:
  order: 4
last_modified: "2026-12-11"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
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
| 80 Go (H100) | 70B en FP8/Q8 (~70 Go, contexte court) ou jusqu'à ~120B en Q4 (≈ 0,55–0,6 octet/paramètre, contexte court)[^7] | Location : 2,80 € HT de l'heure la H100 chez OVHcloud, le 7 décembre 2026[^37] → [[04-blueprints/tco-comparison\|💰 Combien ça coûte]]. Achat : carte de 84 Go seule, 16 469,95 € (RTX PRO 5500), le 7 décembre 2026[^34] → [[02-materiel/stations-multi-gpu\|🧩 Stations Multi-GPU]] |
| 96 Go | Qwen4-35B-A3B en FP8 officiel (60 Go)[^28] ou gpt-oss-120b (65 Go)[^29] ; Qwen3.5-122B-A10B (81 Go) laisse peu de place au cache[^24] | Carte de 96 Go seule : 19 369,94 € (RTX PRO 6000), le 7 décembre 2026[^34] → [[02-materiel/stations-multi-gpu\|🧩 Stations Multi-GPU]] |
| 128–160 Go (APU) | 70B Q8 ou ~150–230B en Q4 selon la mémoire allouable au GPU et la marge KV | Machine complète de 128 Go : de 3 889 € (Framework Desktop en kit, sans SSD, en rupture de stock) à 5 859 € (Mac Studio M5 Max), le 11 décembre 2026[^35][^36] → [[04-blueprints/scenario-b-sme-appliance\|🏢 B — Appliance PME]] |

**3. Combien d'utilisateurs simultanés ?**

Plus il y a d'utilisateurs, plus le modèle doit être petit pour laisser de la VRAM au [[00-lexique/kv-cache|KV Cache]] concurrent. Un modèle 70B qui répond parfaitement à un seul utilisateur peut s'effondrer à cinq.

> [!note] Lien direct
> Pour le bon moteur d'inférence selon le nombre d'utilisateurs, voir [[03-stack-logicielle/inference-engines-vllm-ollama|Moteurs d'inférence]]. Pour le bon matériel, voir les [[04-blueprints/scenario-a-dev-lab|Blueprints A–D]].

---

## Le paysage open weights (T4 2026)

Le marché s'est stabilisé autour de quelques familles dominantes. Voici comment les lire.

### Llama 3.x (Meta)

La référence généraliste des versions précédentes. Les modèles Llama 3.1/3.3 sont disponibles en 8B, 70B et 405B. Bien documentés, supportés par tous les moteurs (Ollama, vLLM, TensorRT-LLM), avec une licence commerciale permissive.

- **Llama 3.3 70B** : longtemps le meilleur rapport qualité/taille pour les usages PME ; au T4 2026, il reste un choix sûr et très bien supporté, mais il est dépassé à taille égale par les généralistes 27–30B (Qwen3.8-27B, Muse Glimmer 30B). Fort en instruction following, raisonnement et multilingual (dont le français).
- **Llama 3.1 8B** : bon pour les postes contraints ou les tâches simples. Limite visible sur des tâches de raisonnement complexes.
- **Llama 3.1 405B** : nécessite un cluster multi-GPU (scénario D). Performances proches des modèles frontière sur les tâches générales.

### Llama 4 (Meta) — scénario D uniquement

Nativement multimodaux (texte + image), architecture MoE, sortis en avril 2025[^2]. Il n'existe toujours pas de Llama 4 utilisable sur une machine de bureau, et Meta n'a publié aucun Llama depuis : sa ligne ouverte s'appelle désormais **Muse Glimmer 30B** (Apache 2.0, texte + image, ~24 Go en 4-bit)[^8].

- **Llama 4 Scout (109B total / 17B actifs, 16 experts)** : contexte 10M tokens. Tient sur un seul H100 avec quantification int4. Pertinent uniquement pour le scénario D (datacenter).
- **Llama 4 Maverick (400B total / 17B actifs, 128 experts)** : contexte 1M tokens. Requiert un host DGX complet en FP8 ou BF16. Performances comparables aux modèles frontière sur les benchmarks STEM.

### Qwen3.8 / Qwen3 (Alibaba)

La famille la plus polyvalente du paysage open weights, avec une excellente couverture multilingue (dont le français). Au T4 2026 :

- **Qwen3.8-27B** (dense, Apache 2.0, vision + vidéo, 262k tokens) : ~18 Go en Q4 via Ollama, le choix par défaut pour un GPU 24 Go et pour les agents de code (SWE-bench Pro 61,7)[^7].
- **Qwen4-35B-A3B** (3 décembre 2026, Apache 2.0, texte + image + vidéo, contexte de 1 048 576 tokens) : 35B paramètres dont 3B actifs, **plus 20B d'« embeddings n-gram »**, d'où un fichier de 33 à 37 Go en Q4[^28]. Cette table n-gram (11,5 Go en Q4) n'a pas besoin d'être en mémoire : elle se lit sur le SSD, à la demande. Unsloth compte ainsi 21 à 25 Go de RAM + VRAM, ou de mémoire unifiée, en 4 bits (17 à 19 Go en 3 bits) et conseille le 4 bits dès une carte ou un Mac de 24 Go[^32]. Sur une carte de 24 Go, ce qui dépasse va en RAM, ce qu'un [[00-lexique/moe|MoE]] à 3B actifs supporte bien (voir [[00-lexique/offloading|Offloading]]). Débits publiés, une machine chacun : avec llama.cpp, 91 tokens/s sur un Mac M5 Max de 128 Go et 169 à 175 sur une RTX 5090 (mesures d'Unsloth)[^32] ; 112 à 116 tokens/s sur une carte AMD de 24 Go avec 32 Go de RAM et le moteur Strata, d'après le rapport d'un utilisateur[^33]. Ollama, llama.cpp, vLLM et SGLang le prennent en charge depuis sa sortie[^28]. **Candidat** à essayer, pas encore le choix par défaut : il est sorti début décembre 2026 et le guide ne l'a pas testé.
- **Qwen3-30B-A3B** (MoE, Apache 2.0) : 3B actifs, ~18 Go en Q4, excellent débit sur APU ; même classe que **Nemotron 3.5 Lightning 30B-A3B** (NVIDIA, NVFP4 officiel ≈ 22 Go, licence OpenMDW 1.1 commerciale)[^13].
- **Qwen3.8-Flash-Next** et **Qwen3.8-2.4T-A95B** (« Qwen3.8-Max ») : flagships sous licences **custom** (qwen-community-1.0, qwen3.8-max), à lire avant tout usage commercial ; taille datacenter.

### DeepSeek (DeepSeek AI)

- **DeepSeek V4 / V4.1 (MIT)** : la génération courante. **V4-Flash** (284B dont 13B actifs pour la preview, 304B pour la révision 0731, 1M tokens) et **V4.1-Flash** (552B + 196B de mémoire conditionnelle, 8 à 16B actifs, KV cache FP4) remplacent V3 et R1 ; le raisonnement est intégré (effort réglable), plus de modèle « R » séparé. V4.1-Flash (≈ 510 Go en checkpoint natif, experts en MXFP4) se sert au minimum sur 4 H200 ou 2 B200 en déportant ses tables Engram (≈ 183 GiB) en RAM hôte, V4-Pro (≈ 865 Go, experts en FP4 et reste en FP8) sur un nœud 8× H200 ou 8× B300 : tous deux restent de taille datacenter (un poste unique peut tout au plus essayer V4.1-Flash en lisant ses experts sur SSD, voir [[04-blueprints/scenario-a-dev-lab|Scénario A]]) ; V4-Flash (~300 Go en FP8, ~150–170 Go en 4-bit) tient aussi sur un cluster de bureau de 256–384 Go (scénario C)[^10].
- **DeepSeek-R1 / V3 (2025)** : encore disponibles et bien supportés, mais dépassés à coût égal.

> [!warning] MoE : ne pas confondre total et actif
> Un modèle MoE 671B nécessite de **garder tous les experts en mémoire** (en VRAM pour un service ; sur un poste seul, un petit MoE peut laisser ses experts en RAM, voir [[00-lexique/offloading|Offloading]]) même si seuls 8 experts sur 256 sont actifs par token. DeepSeek V3 en Q4_K_M pèse ~404 Go de poids[^3]. Voir [[00-lexique/moe|MoE]] pour le détail.

### Mistral / Mixtral (Mistral AI)

- **Mistral Small 4 (119B)** et **Mistral Medium 3.5 (128B)** : la ligne ouverte actuelle, avec des checkpoints NVFP4 officiels pour Small 4[^11]. Mistral 7B et Mixtral 8x7B restent utilisables mais datent de 2023-2024.
- **Mistral Large 4** (~1T MoE, 52B actifs, multimodal, contexte 1M) : présenté le 6 octobre 2026 en API preview, poids publiés le 29 octobre 2026 sur Hugging Face (`mistralai/Mistral-Large-4-1T-A52B`) sous *Mistral Ecosystem Open-Weight license*, une MIT modifiée. Usage, modification, fine-tuning et usage commercial sont libres, mais une entreprise qui le revend en Model-as-a-Service doit obtenir une licence commerciale séparée auprès de Mistral. Taille datacenter[^12] : vLLM le sert depuis la v0.34.0 (16 novembre 2026). Le checkpoint FP8 pèse ~1,06 To et le NVFP4 officiel ~610 Go, conçu pour Blackwell et sans régression selon Mistral. La recette vLLM l'a validé en NVFP4 sur 8× B200 ou 4× GB300, et en FP8 sur 8× B300 ou sur deux nœuds 8× H200 (TP16) : un seul nœud H200 ne suffit pas. Sur AMD MI350X, ses experts sont requantifiés en MXFP4 au chargement : il tient alors sur 4 GPU, soit deux répliques par nœud de 8. Le contexte est validé jusqu'à 256k, pas jusqu'au 1M annoncé[^22].

### Bienenelfe, ex-Kolibri (Aleph Alpha)

- **Bienenelfe 1.1** (Aleph Alpha, Allemagne, 23 novembre 2026) : MoE de raisonnement de 75B paramètres dont 3,44B actifs par token, sous Apache 2.0, avec appel d'outils et un contexte natif de 262k tokens (jusqu'à 1M, l'éditeur conseillant de rester sous 262k pour les tâches complexes). La première version, sortie le 3 octobre 2026 sous le nom Kolibri 1 (78B), a été renommée Bienenelfe ; la 1.1 ajoute une attention éparse qui allège les longs contextes. Le modèle occupe environ 77,6 Go en mémoire : l'éditeur indique au minimum deux H100, deux H200, un B200 ou un B300, donc un serveur de type [[04-blueprints/scenario-d-datacenter|scénario D]] ; avec si peu de paramètres actifs, le débit reste celui d'un petit modèle[^19].
- Deux limites à peser avant de le retenir : il ne vise que **l'allemand et l'anglais** (le français n'est pas une langue cible), et il se sert via un plugin vLLM de l'éditeur (`aleph-alpha-inference`) ou, depuis la 1.1, par des fichiers GGUF officiels pour llama.cpp, les scores publiés ne valant que pour la version non quantifiée servie par vLLM. Son intérêt est surtout la provenance : éditeur européen, signataire du code de bonne pratique GPAI de l'UE ; les scores publiés sont ceux de l'éditeur, à confirmer sur votre corpus (voir [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]])[^19].

### Inkling 2 Mini (Thinking Machines Lab)

- **Inkling 2 Mini** (20 novembre 2026, Apache 2.0, texte + image, contexte d'un million de tokens) : MoE de 26,4B paramètres dont 3,4B actifs, dont les couches du milieu sont parcourues trois fois (5,4B actifs effectifs). Un seul point de contrôle d'environ 20 Go (NVFP4 et MXFP8) ; l'éditeur vise un DGX Spark, un Mac de 32 Go ou plus, ou une carte de 32 Go ou plus. Versions GGUF pour llama.cpp, et 19 Go sur Ollama[^27]. **Candidat**, non testé par le guide.

### Nemotron 3.5 (NVIDIA)

- **Nemotron 3.5 Bolt 74B-A9B 24GB** (15 octobre 2026, licence OpenMDW 1.1, usage commercial autorisé) : MoE hybride Mamba-2/Transformer de 74B paramètres dont 9B actifs, avec vision et 256K de contexte. NVIDIA l'a compressé depuis Nemotron 3.5 Super VL et le livre avec des experts en 2 bits (IQ2_XXS) entraînés par distillation (QAD). Le « 24GB » désigne l'empreinte mémoire visée sur RTX/DGX Spark, pas une carte de 24 Go : le GGUF pèse 22 Go plus 1,7 Go d'encodeur visuel. Les recettes llama.cpp de NVIDIA demandent 28 Go (contexte 64K, cache KV q8_0, GPU de 32 Go ou plus, ou RTX/DGX Spark de 64 Go) ou 32 Go (contexte 256K, GPU de 48 Go ou plus, ou Spark de 128 Go)[^21].
- Intérêt pour un poste unique : sur RTX Spark, avec son drafter, NVIDIA le mesure à 84 tokens/s, contre 28 pour Qwen3.8-27B en Q4 mais 97 pour Qwen3.6-35B-A3B et 101 pour Gemma 4 26B-A4B. NVIDIA le donne devant ces deux MoE sur de nombreux benchmarks d'agents (chiffres éditeur). Limites au T4 2026 : pas de support Apple Silicon dans Ollama, et vLLM seulement via une image nightly. Validez-le sur votre golden dataset avant de le préférer à un 27–30B en Q4[^21].

### Phi-4 / Phi-3 (Microsoft)

Modèles compacts (3.8B–14B) avec une qualité de raisonnement élevée pour leur taille. Intéressants pour les usages sur machine de bureau avec peu de VRAM.

- **Phi-4 14B** : performances proches de certains 70B sur les tâches de raisonnement et de code, pour ~9 Go de poids en Q4_K_M (9,1 Go sur Ollama), plus le cache du contexte[^23].

---

## Correspondance modèle → scénario on-premise

| Scénario | Matériel type | Modèle recommandé | Cas d'usage |
| :-- | :-- | :-- | :-- |
| [[04-blueprints/scenario-a-dev-lab\|A — Labo Dev]] | PC GPU 24 Go (+ offloading au-delà) ou mémoire unifiée 64 Go | Qwen3.8-27B Q4 (~18 Go)[^7], Granite 4.2 8B[^9] ou Gemma 4 E4B[^16] | Dev solo, tests, prototypage |
| [[04-blueprints/scenario-b-sme-appliance\|B — Appliance PME]] | APU 128 Go mémoire unifiée | Qwen3.8-27B[^7] ou Muse Glimmer 30B[^8] (Q8 possible) ; Nemotron 3.5 Lightning 30B-A3B NVFP4 (~22 Go, 256k) pour le débit[^13] | Assistant équipe, RAG documentaire |
| [[04-blueprints/scenario-c-desktop-cluster\|C — Cluster Bureau]] | 2–4 machines Thunderbolt | GLM-5.3-Flash (320B / 18B actifs, MIT)[^14] ou DeepSeek V4-Flash (MIT)[^10] | PME avancée, modèle très capable |
| [[04-blueprints/scenario-d-datacenter\|D — Datacenter]] | Multi-H100 / MI300X | DeepSeek V4.1-Flash / V4-Pro (MIT)[^10], MiMo-V2.6-Pro (1,02T / 42B actifs) et MiMo-V2.6-Flash (309B / 15B actifs), MIT, texte + image + vidéo + audio, depuis septembre 2026[^20], Mistral Large 4 (européen, MIT modifiée, 4 à 8 GPU Blackwell ou MI350X, ou deux nœuds 8× H200)[^22], GLM-5.3 (licence custom)[^14], Kimi K3 (MXFP4 natif, licence custom)[^15], Qwen3.8-2.4T-A95B (licence custom) ; Llama 4 Scout / Maverick restent valables[^2] | Production 50+ utilisateurs, SLA, multimodal |

---

## Spécialisations : quand choisir un modèle coder ?

Les modèles généralistes (Llama, Qwen généraliste) peuvent écrire du code, mais ils ne sont pas faits pour **modifier un dépôt existant** de façon fiable. Un agent custodien qui doit faire des search-and-replace précis dans du Markdown ou du code a besoin d'un modèle entraîné pour l'édition de code agentique.

Depuis 2026, les modèles généralistes de 27–30B entraînés pour l'agentique (Qwen3.8-27B, Muse Glimmer 30B, Granite 4.2) remplacent les variantes « Coder » dédiées : ils dépassent les Coder de 2024 sur SWE-bench, et la distinction coder / généraliste s'est estompée.

Règle pratique (T4 2026) :

| Usage | Modèle minimal | Modèle recommandé |
| :-- | :-- | :-- |
| Complétion de code dans un IDE | Granite 4.2 8B[^9] | Qwen3.8-27B[^7] |
| Agent custodien (corrections contrôlées) | Qwen3.8-27B[^7] | Muse Glimmer 30B[^8] |
| Agent autonome (maintenance régulière) | Qwen3.8-27B (Apache 2.0, 262k)[^7] | Muse Glimmer 30B (Apache 2.0, SWE-bench Verified 76,0)[^8] ou Granite 4.2 30B (Apache 2.0)[^9] |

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
> Utilisez un modèle de raisonnement uniquement si votre tâche l'exige. Pour un assistant RAG conversationnel, un bon 70B généraliste est plus rapide et tout aussi précis.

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

- [[06-mise-en-oeuvre/evaluate-local-model|🧪 Évaluer un modèle local]] — protocole de test, KPI, golden dataset
- [[03-stack-logicielle/local-fine-tuning|🎯 Ajustement fin local]] — adapter un modèle à un ton, un format ou une tâche, et quand le RAG suffit
- [[01-fondations/quantization-4bit-8bit|🗜️ La Quantification]] — calculer l'empreinte VRAM
- [[03-stack-logicielle/inference-engines-vllm-ollama|⚙️ Moteurs d'inférence]] — choisir le bon moteur selon l'usage
- [[00-lexique/moe|MoE]] — comprendre les architectures Mixture of Experts
- [[00-lexique/benchmark-llm|Benchmark LLM]]

---

## 📚 Sources et Références

[^1]: U. Kurt, *Which Quantization Should I Use? A Unified Evaluation of llama.cpp Quantization on Llama-3.1-8B-Instruct* (réduction de taille Q4_K_M ≈ 69 %, soit ≈ 0,6 octet/paramètre + marge KV Cache), arXiv:2601.14277, janvier 2026. <https://arxiv.org/abs/2601.14277>
[^2]: Meta AI, *The Llama 4 herd: natively multimodal AI innovation* (Scout 109B/17B actifs, Maverick 400B/17B actifs, architecture MoE), Avril 2025. <https://ai.meta.com/blog/llama-4-multimodal-intelligence/>
[^3]: DeepSeek AI, *DeepSeek-V3* (671B, 37B actifs, poids FP8 natifs). <https://huggingface.co/deepseek-ai/DeepSeek-V3> ; unsloth, *DeepSeek-V3-GGUF* (Q4_K_M : 9 fichiers, ≈ 404 Go — tous les experts résidents en VRAM), janvier 2025. <https://huggingface.co/unsloth/DeepSeek-V3-GGUF>
[^4]: Arena, *Text Leaderboard* (classement par préférence humaine multi-tour ; snapshot du 2026-10-08 : aucun modèle open weights dans le top 15, kimi-k3-max au rang 16). <https://arena.ai/leaderboard/text>
[^5]: Hugging Face, *Open LLM Leaderboard — archive*. <https://huggingface.co/docs/leaderboards/en/open_llm_leaderboard/archive> ; Artificial Analysis, *Intelligence Index v4.3* (2026-09-07). <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3>
[^6]: Scale AI, *SWE-Bench Pro V2* (642 tâches, 11 dépôts, 2026-09-22). <https://labs.scale.com/leaderboard/swe_bench_pro_public_v2> ; Vals AI, *SWE-bench Verified* (arrêt des runs le 2026-09-01, top > 96 %). <https://www.vals.ai/benchmarks/swebench>
[^7]: Qwen, *Qwen3.8-27B* (dense, Apache 2.0, contexte 262k ; BF16 ≈ 56 Go, Q4 via Ollama ≈ 18 Go — soit ~2 octets/paramètre en BF16 et ~0,6 en Q4), août 2026. <https://huggingface.co/Qwen/Qwen3.8-27B>
[^8]: Meta, *Muse Glimmer 30B* (Apache 2.0, texte + image, SWE-bench Verified 76,0), août 2026. <https://huggingface.co/meta-models/Muse-Glimmer-30B>
[^9]: IBM, *Granite 4.2 30B* (Apache 2.0, tool calling au format OpenAI), 2026-08-25. <https://huggingface.co/ibm-granite/granite-4.2-30b>
[^10]: DeepSeek AI, *DeepSeek-V4.1-Flash* (MIT, 552B + 196B de mémoire conditionnelle Engram, 8–16B actifs, KV cache FP4 890 octets/token ; checkpoint de 510 286 023 000 octets, experts en FP4, reste en FP8), septembre 2026. <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash> ; vLLM, *DeepSeek-V4.1-Flash — serving recipe* (TP4 sur H200, TP2 sur B200/B300 avec tables Engram en RAM hôte ; minimum 614 Go avec marge), consulté le 2026-11-25. <https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash.md> ; vLLM, *DeepSeek-V4-Pro — serving recipe* (checkpoint mixte FP4/FP8 ≈ 865 Go, ≈ 893 Go pour la version 0813 ; déploiements recommandés sur 8× H200 ou 8× B300 ; ne tient pas sur un plateau GB200 NVL4 de 4 GPU), consulté le 2026-11-25. <https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4-Pro.md> ; DeepSeek AI, *DeepSeek-V4-Flash-0731* (MIT, ~304B, 1M tokens), 2026-07-31. <https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731>
[^11]: Mistral AI, dépôts Hugging Face (Mistral-Small-4-119B-2603 et sa variante NVFP4, Mistral-Medium-3.5-128B), relevé le 2026-10-09. <https://huggingface.co/mistralai>
[^12]: Mistral AI, *Mistral Large 4* (API preview), 2026-10-06. <https://mistral.ai/news/mistral-large-4> · Mistral AI, annonce de la publication des poids (Hugging Face `mistralai/Mistral-Large-4-1T-A52B`, Mistral Ecosystem Open-Weight license : MIT modifiée, licence commerciale séparée pour les offres Model-as-a-Service), 2026-10-29. <https://mistral.ai/news/mistral-large-4-oss/> · <https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/blob/main/LICENSE>
[^13]: NVIDIA, *Nemotron-3.5-Lightning-30B-A3B* (BF16 / NVFP4 ≈ 22 Go / GGUF, licence OpenMDW 1.1, 256k de contexte sur un GPU 80 Go), août 2026. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16>
[^14]: Z.ai, *GLM-5.3-Flash* (320B MoE, 18B actifs, MIT), 2026-08-26. <https://huggingface.co/zai-org/GLM-5.3-Flash> ; Z.ai, *GLM-5.3* (licence `glm-5.3`). <https://huggingface.co/zai-org/GLM-5.3>
[^15]: Moonshot AI, *Kimi K3* (MXFP4 natif ; Kimi K3 License : accord séparé au-delà de 20 M$ de revenus MaaS sur 12 mois). <https://huggingface.co/moonshotai/Kimi-K3>
[^16]: Google, *Gemma 4 31B IT* (Apache 2.0 ; famille E2B / E4B / 26B-A4B / 31B), avril 2026. <https://huggingface.co/google/gemma-4-31b-it>
[^17]: Artificial Analysis, *Intelligence Index — classement des modèles* (Claude Opus 5.5 58, Claude Fable 5.1 53, GPT-6 Astra 53, MiMo-V2.6-Pro 46, GLM-5.3 45, Kimi K3 44 ; indice v4.3 ou révision 4.3.x), relevé le 2026-10-10. <https://artificialanalysis.ai/leaderboards/models> ; Artificial Analysis, *Claude Opus 5.5* (58, « the highest score we have measured by several points »), 2026-09-22. <https://artificialanalysis.ai/articles/claude-opus-5-5>
[^18]: Ollama, *Library — kimi-k3* (seul tag `kimi-k3:cloud`, 2,81T paramètres : inférence hébergée) et *glm-5.3* (tag `:cloud`), consultés le 2026-10-10. <https://ollama.com/library/kimi-k3> · <https://ollama.com/library/glm-5.3>
[^19]: Aleph Alpha, *Bienenelfe 1.1* (MoE 75B, 3,44B actifs, Apache 2.0, allemand et anglais, contexte natif 262 144 tokens, jusqu'à 1 048 576 ; empreinte mémoire ≈ 77,6 Go ; minimum 2× H100 SXM5, 2× H200, 1× B200 ou 1× B300 ; plugin vLLM `aleph-alpha-inference` ou GGUF officiels pour llama.cpp), 2026-11-23, lu le 2026-12-07. <https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1> ; *Bienenelfe* (première version : 78B, 3,46B actifs, 2026-10-03 ; publiée sous le nom Kolibri-1, dont l'adresse redirige désormais ici). <https://huggingface.co/Aleph-Alpha/Bienenelfe-1> ; Aleph Alpha, billet d'annonce du 2026-10-03 (l'ancienne adresse « kolibri-has-landed » redirige). <https://aleph-alpha.com/en/blog/bienenelfe-has-landed-a-sovereign-open-weight-model/>
[^20]: Xiaomi, *MiMo-V2.6-Pro-MOPD* et *MiMo-V2.6-Flash-MOPD* (MoE 1,02T / 42B actifs et 309B / 15B actifs, contexte 1M, omni, licence MIT ; recettes vLLM de l'éditeur en TP 8 pour Pro et TP 4 pour Flash, recette SGLang de Pro sur deux nœuds ; mise à jour MOPD du 2026-09-27 contre la répétition d'appels d'outils), Hugging Face. <https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Pro-MOPD> · <https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Flash-MOPD>
[^21]: NVIDIA, *NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF* (74B / 9B actifs, experts IQ2_XXS par QAD, contexte 256K, OpenMDW 1.1 ; GGUF 22 Go + mmproj 1,73 Go ; recettes llama.cpp à 28 Go pour RTX/DGX Spark 64 Go ou GPU 32 Go+ et à 32 Go pour Spark 128 Go ou GPU 48 Go+), publié le 2026-10-15, consulté le 2026-11-20 ; NVIDIA, *NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB* (checkpoint safetensors, vLLM via une image `vllm/vllm-openai:nightly`) ; NVIDIA Research, *NVIDIA Nemotron 3.5 Bolt 74B-A9B 24GB* (AIPerf SPEED-Bench-Coding sur RTX Spark 128 Go : 83,99 tok/s contre 96,63 pour Qwen3.6 35B-A3B, 100,56 pour Gemma 4 26B-A4B et 28,26 pour Qwen3.8 27B, tous en UD-Q4_K_M), 2026-10-15 ; Ollama, *nemotron-3.5-bolt* (25 Go, Apple Silicon / Metal non pris en charge pour 74B-A9B), consulté le 2026-11-20. <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF> · <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB> · <https://research.nvidia.com/labs/nemotron/Nemotron-3.5-Bolt-24GB/> · <https://ollama.com/library/nemotron-3.5-bolt>
[^22]: vLLM Project, *Release v0.34.0* (Mistral Large 4 : 1T / 52B actifs, FP8 et NVFP4, NVIDIA Blackwell/Hopper et AMD MI350, #64534), 2026-11-16. <https://github.com/vllm-project/vllm/releases/tag/v0.34.0> · vLLM Recipes, *mistralai/Mistral-Large-4-1T-A52B* (NVFP4 ≈ 610 Go validé sur GB300 et 8× B200 ; FP8 ≈ 1,06 To validé sur GB300, 8× B300 et 2 × 8 H200 en TP16 ou PP2 × TP8 ; MI350X : experts MXFP4 au chargement, deux répliques TP4 par nœud de 8 GPU, NVFP4 non pris en charge sur ROCm ; contexte validé jusqu'à 256k), consulté le 2026-11-25. <https://recipes.vllm.ai/mistralai/Mistral-Large-4-1T-A52B> · Mistral AI, *Mistral-Large-4-1T-A52B-NVFP4* (« No accuracy regressions » face au FP8, cible B200 / B300 / GB200 / GB300). <https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B-NVFP4>
[^23]: Ollama, *phi4* (tag par défaut `phi4:14b`, quantifié en Q4_K_M : 9,1 Go, contexte de 16K tokens), consulté le 2026-12-05. <https://ollama.com/library/phi4>
[^24]: Ollama, *qwen3.5* (`9b-q4_K_M` 6,6 Go ; `122b` 81 Go), consulté le 2026-12-07. <https://ollama.com/library/qwen3.5/tags>
[^25]: Prism ML, *Ternary-Bonsai-2.5-27B-GGUF* (Apache 2.0, 2026-11-24 ; « 1.76 bits per weight and 5.93 GB » ; PTQ1_0 5,99 Go réservé au llama.cpp de PrismML ; « Q2_0 runs on stock llama.cpp from release b11556 onward »), consulté le 2026-12-07. <https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF>
[^26]: OpenBMB, *MiniCPM5-15B-A2.5B* (Apache 2.0, 2026-11-18, 15B dont 2,5B actifs, contexte 524 288 ; GGUF Q4_K_M 9,12 Go, llama.cpp b12847 ou plus récent), consulté le 2026-12-07. <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B> · <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF>
[^27]: Thinking Machines Lab, *Inkling-2-Mini* (Apache 2.0 ; « 26.4B, 3.4B active » ; « single checkpoint of about 20GB, in mixed NVFP4 and MXFP8 precisions » ; « 32GB or more of VRAM recommended ») ; ggml-org, *Inkling-2-Mini-GGUF* (Q8_0 27,8 Go) ; Ollama, *inkling-2-mini* (19 Go), consulté le 2026-12-07. <https://huggingface.co/thinkingmachines/Inkling-2-Mini> · <https://huggingface.co/ggml-org/Inkling-2-Mini-GGUF> · <https://ollama.com/library/inkling-2-mini/tags>
[^28]: Qwen, *Qwen4-35B-A3B* (Apache 2.0, 2026-12-03 ; « 35B with 3B activated, plus 20B n-gram embedding and 2B MTP » ; contexte « 1,048,576 natively » ; FP8 officiel 60,2 Go) ; ggml-org, *Qwen4-35B-A3B-GGUF* (Q4_K_M 32,9 Go) ; Ollama, *qwen4* (37 Go), consulté le 2026-12-07. <https://huggingface.co/Qwen/Qwen4-35B-A3B> · <https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF> · <https://ollama.com/library/qwen4/tags>
[^29]: Ollama, *gpt-oss* (`120b` 65 Go), consulté le 2026-12-07. <https://ollama.com/library/gpt-oss/tags>
[^30]: Ollama, *gemma4* (`e4b-it-q4_K_M` 6,6 Go ; `12b-it-q4_K_M` 8,0 Go ; `31b-it-qat` 19 Go), consulté le 2026-12-07. <https://ollama.com/library/gemma4/tags>
[^31]: Ollama, *qwen3.8* (`27b-q4_K_M` 18 Go ; `27b-q8_0` 30 Go ; `27b-mtp-q4_K_M` avec têtes MTP), consulté le 2026-12-07. <https://ollama.com/library/qwen3.8/tags>
[^32]: Unsloth, *Qwen4-35B-A3B: How to Run Locally* (« Qwen4 stores the n-gram embedding table (engram) on SSD » ; besoins en RAM + VRAM ou mémoire unifiée : 3 bits 17-19 GB, 4 bits 21-25 GB, 8 bits 41 GB ; « Start with 4-bit UD-IQ4_XS on a Mac with 24 GB of unified memory or a 24 GB GPU » ; `UD-Q4_K_XL`, llama.cpp, sans brouillon MTP : RTX 5090 174,9 / 168,6 tokens/s en code / prose, Mac M5 Max 128 Go 91,2 ; mesures de l'éditeur), mis à jour le 2026-12-08, consulté le 2026-12-11. <https://unsloth.ai/docs/models/qwen4> ; Unsloth, *Qwen4-35B-A3B-GGUF* (chaque quantification de 1 à 4 bits en deux fichiers, dont la table n-gram de 11,52 Go ; `UD-Q4_K_M` : 23,66 + 11,52 Go), consulté le 2026-12-11. <https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF>
[^33]: Niko1221, *Strata* (MIT ; première version en septembre 2026 ; moteur qui garde sur la carte les experts les plus demandés et les autres en RAM ; cartes NVIDIA, AMD et Intel Arc, puces Apple Silicon), rapport d'un utilisateur du 2026-12-06 publié dans le dépôt (Radeon RX 7900 XTX 24 Go, 32 Go de RAM, Windows 11, `UD-Q4_K_XL`, contexte de 262 144 tokens : génération 116,3 / 112,2 tokens/s avec MTP, lecture d'un prompt de 61 000 tokens à 3 766 tokens/s après un réglage de la mémoire réservée ; une seule machine, non reproduit par le guide), consulté le 2026-12-11. <https://github.com/Niko1221/Strata/blob/main/docs/bench-results/2026-12-06-community-rx-7900-xtx-32gb-ram-qwen4-ud-q4-k-xl/README.md>
[^34]: LDLC, fiches produit (prix TTC relevés le 2026-12-07) : ASRock Arc Pro B70 Creator <https://www.ldlc.com/fiche/PB00751010.html> · MSI RTX 5090 Ventus 3X OC <https://www.ldlc.com/fiche/PB00661910.html> · PNY RTX PRO 5000 48 Go <https://www.ldlc.com/fiche/PB00734913.html> · PNY RTX PRO 5500 84 Go <https://www.ldlc.com/fiche/PB00754753.html> · PNY RTX PRO 6000 OEM <https://www.ldlc.com/fiche/PB00715553.html>
[^35]: Framework, *Framework Desktop DIY Edition (AMD Ryzen AI Max 300)* (Max+ 395 64 Go 2 209 €, 128 Go 3 889 €, TVA incluse ; stockage, ventilateur et câble d'alimentation en plus ; « En rupture de stock »), consulté le 2026-12-11. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax300>
[^36]: Apple, *Acheter un Mac Studio* — Apple Store France (M5 Max CPU 18 cœurs, GPU 40 cœurs, SSD 512 Go : 48 Go 3 659 €, 64 Go 4 099 €, 128 Go 5 859 € TTC ; livraison annoncée du 15 au 22 janvier en 64 Go, du 5 au 12 février en 128 Go), consulté le 2026-12-11. <https://www.apple.com/fr/shop/buy-mac/mac-studio>
[^37]: OVHcloud, catalogue public des prix (API, `ovhSubsidiary=FR`, EUR hors taxes ; `h100-380` 2,80 €/h), consulté le 2026-12-07. <https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=FR>

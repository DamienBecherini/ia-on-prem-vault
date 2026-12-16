---
title: "💰 Combien ça coûte : IA locale ou API en ligne"
description: "Ce que coûte une IA locale (achat, électricité, entretien) face à une API en ligne payée à l'usage, et au bout de combien de mois la machine est remboursée, pour les quatre scénarios du guide."
sidebar:
  order: 5
prices_valid_as_of: "2026-12"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
last_modified: "2026-12-16"
---

> [!tip] En bref
> Le cloud IA coûte peu au démarrage mais beaucoup à l'échelle. L'on-premise demande un investissement initial élevé mais son coût marginal tend vers zéro. Aux prix de décembre 2026, le point de rentabilité d'une appliance PME (blueprint B) utilisée par une quinzaine de personnes est d'environ 9 mois face à Claude Fable 5.2 ou GPT-6.3 Astra, 13 mois face à GPT-5.5, 19 mois face à Claude Opus 5.5, et n'est jamais atteint face aux offres économiques facturées sous 1 $ le million de tokens — y compris les API chinoises comme DeepSeek : en 2026, la souveraineté, pas le coût, est l'argument décisif de l'on-premise pour une PME.

---

## Les paramètres du calcul TCO

Avant de comparer, il faut aligner les unités. L'usage d'un LLM se mesure en **millions de tokens traités par mois** — c'est l'unité de facturation du cloud, et c'est aussi le bon dénominateur pour calculer le coût on-premise.

**Côté cloud :** les fournisseurs facturent au token (input + output séparément). Les tarifs de référence relevés en octobre 2026, du modèle économique au modèle frontière :

> [!warning] Prix et tarifs — validité
> Tarifs capturés d'**octobre à décembre 2026** (relevé du 2026-10-09 ; Claude Fable 5.2 et Mistral Large 4 relus le 2026-11-20 ; OpenAI, Groq et Together AI relus le 2026-12-14 ; USD hors taxes ; conversion indicative 1 $ ≈ 0,92 €). Les prix des API cloud varient fréquemment : OpenAI a lancé GPT-5.5 en avril 2026 à deux fois le prix de GPT-5.4[^1][^19], Google a programmé un doublement des Gemini Flash au 1er janvier 2027[^19], Groq a retiré le prix public de Llama 3.3 70B[^4].
> Vérifiez les pages tarifaires officielles avant de construire un business case :
> [OpenAI](https://developers.openai.com/api/docs/pricing) · [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) · [Mistral](https://mistral.ai/pricing) · [Google Gemini](https://ai.google.dev/gemini-api/docs/pricing) · [Groq](https://console.groq.com/docs/models) · [Together AI](https://www.together.ai/pricing)

| API (tarifs relevés le 2026-10-09 ; OpenAI, Groq et Together AI le 2026-12-14 ; USD hors taxes) | Tarif input | Tarif output | Modèle |
| :-- | :-- | :-- | :-- |
| OpenAI GPT-6.3 Astra[^1] | 8,00 $/M tok | 40,00 $/M tok | Propriétaire, frontière |
| OpenAI GPT-5.5[^1] | 5,00 $/M tok | 30,00 $/M tok | Propriétaire, haut de gamme (génération GPT-5) |
| OpenAI GPT-5.6 Sol[^1] | 5,00 $/M tok | 30,00 $/M tok | Propriétaire, haut de gamme (génération GPT-5) |
| OpenAI GPT-6.2 Sol[^1] | 2,00 $/M tok | 10,00 $/M tok | Propriétaire, milieu de gamme |
| OpenAI GPT-6 Luna[^1] | 0,10 $/M tok | 0,50 $/M tok | Propriétaire, économique |
| Anthropic Claude Fable 5.2 / Mythos 5.2 (depuis le 2026-11-09)[^2] | 8,00 $/M tok | 40,00 $/M tok | Propriétaire, frontière + (Mythos 5.2 sur demande, via les programmes de vérification cyber et sciences de la vie d'Anthropic) |
| Anthropic Claude Opus 5.5[^2] | 4,00 $/M tok | 20,00 $/M tok | Propriétaire, haut de gamme |
| Anthropic Claude Sonnet 5.5[^2] | 2,00 $/M tok | 10,00 $/M tok | Propriétaire, milieu de gamme |
| Anthropic Claude Haiku 5.5 (prompt ≤ 100k)[^2] | 0,10 $/M tok | 0,50 $/M tok | Propriétaire, économique |
| Mistral Large 4 (API, tarif depuis la publication des poids le 2026-10-29)[^3] | 0,70 $/M tok (0,07 $ en cache) | 2,10 $/M tok | Poids ouverts (Mistral Ecosystem Open-Weight license, MIT modifiée) |
| Groq (openai/gpt-oss-120b)[^4] | 0,33 $/M tok | 0,71 $/M tok | Open weights, cloud (Llama 3.3 70B : tarif sur devis depuis 2026) |
| Together AI (Muse Glimmer 30B)[^5] | 0,35 $/M tok | 1,50 $/M tok | Open weights (Apache 2.0), cloud — un des modèles recommandés pour l'appliance du blueprint B |
| Together AI (GLM-5.3)[^5] | 1,26 $/M tok | 3,96 $/M tok | Open weights (licence `glm-5.3`), cloud |
| DeepSeek V4.1 Flash (API DeepSeek, modèle `deepseek-flash`, heures pleines ; relevé du 2026-10-10)[^11] | 0,30 $/M tok | 1,20 $/M tok | Open weights, cloud chinois — moitié prix en heures creuses ; **données traitées en Chine, hors UE et hors États-Unis** (voir [[07-confidentialite/sovereignty-and-privacy\|Souveraineté & Confidentialité]]) |
| API cloud open-weights (de GLM-5.3-Flash à GLM-5.3)[^4][^5] | ~0,15–1,26 $/M tok | ~0,50–3,96 $/M tok | Fourchette Together AI / Groq, décembre 2026 (Kimi K3 : 3,00 / 15,00 $) |

**Côté on-premise :** le coût est fixe (amortissement matériel) + variable (électricité, maintenance). Pas de facturation au token.

---

## Scénario de référence pour la comparaison

Pour rendre la comparaison concrète, utilisons un cas typique de PME :

- **Usage :** 15 utilisateurs actifs, ~50 requêtes/jour/utilisateur, 30 jours par mois
- **Taille moyenne des échanges :** ~1 000 tokens input + ~500 tokens output
- **Volume mensuel :** ~22 500 échanges × 1 500 tokens = **~33,75 M tokens/mois**
- **Modèle cible :** 70B quantifié (Q4_K_M) — qualité suffisante pour la majorité des cas métier

---

## Blueprint A — Labo Dev (GPU 24 Go d'occasion ou mémoire unifiée 64 Go)

**Usage adapté :** développeur solo ou équipe de 2-3 personnes, modèles de 8B à 30B.

| Poste | Montant |
| :-- | :-- |
| Matériel (PC RTX 3090/4090 d'occasion, ou Mac Studio M5 Max 64 Go à 4 099 € TTC, ou Framework Desktop 64 Go à 2 209 € TTC — prix France relevés le 2026-12-11)[^7][^8] | 1 500 – 4 100 € (amorti 4 ans) |
| Amortissement mensuel | ~30 – 85 €/mois |
| Électricité (150 W × 8 h/j × 30 j × 0,20 €/kWh, tarif réglementé août 2026)[^12] | ~7 €/mois |
| **Coût mensuel total** | **~40 – 90 €/mois** |

**Équivalent cloud (5 M tokens d'entrée + 2,5 M de sortie par mois, tarifs d'octobre 2026 ; Fable 5.2 relevé le 2026-11-20, OpenAI le 2026-12-14) :**
- Haiku 5.5 ou GPT-6 Luna (0,10 / 0,50 $) : 0,5 + 1,25 = **~1,75 $/mois (~2 €)**
- Sonnet 5.5 ou GPT-6.2 Sol (2 / 10 $) : 10 + 25 = **35 $/mois (~32 €)**
- GPT-5.5 (5 / 30 $) : 25 + 75 = **100 $/mois (~92 €)**
- Claude Fable 5.2 ou GPT-6.3 Astra (8 / 40 $) : 40 + 100 = **140 $/mois (~129 €)**

> [!note] Point de rentabilité A
> À faible volume (< 5 M tokens/mois), le cloud est souvent moins cher qu'un poste de travail dédié — sauf face aux modèles frontière les plus chers (Fable 5.2 ou GPT-6.3 Astra : ~129 €/mois contre 40 à 90 € on-premise) ou si la **souveraineté des données** est non négociable. L'on-premise se justifie dès le premier token si vos données ne peuvent pas sortir de vos locaux.

---

## Blueprint B — Appliance PME (Mac Studio / APU 128 Go)

**Usage adapté :** 10 à 50 utilisateurs, modèle 70B, confidentialité maximale.

| Poste | Montant |
| :-- | :-- |
| Appliance 128 Go (Framework Desktop 128 Go à 3 889 € TTC, en rupture, et Mac Studio M5 Max 128 Go à 5 859 € TTC, relevés le 2026-12-11 · DGX Spark 128 Go ≈ 6 950 $ ≈ 6 400 €, relevé le 2026-10-09)[^7][^8][^9] | 3 900 – 6 400 €, 4 500 € retenu (amorti 4 ans) |
| Amortissement mensuel | ~95 €/mois |
| Électricité (100 W × 12 h/j × 30 j × 0,20 €/kWh, tarif réglementé août 2026)[^12] | ~7 €/mois |
| Maintenance, sauvegarde, support | ~50 €/mois |
| **Coût mensuel total** | **~155 €/mois** |

**Équivalent cloud (22,5 M tokens d'entrée + 11,25 M de sortie par mois, tarifs du 2026-10-09 ; DeepSeek relevé le 2026-10-10, Fable 5.2 et Mistral Large 4 le 2026-11-20, OpenAI et Together AI le 2026-12-14) :**

| API choisie (dates de relevé ci-dessus, 1 $ ≈ 0,92 €) | Coût cloud/mois | Point de rentabilité |
| :-- | :-- | :-- |
| Économique : Haiku 5.5, GPT-6 Luna, Mistral Large 4 (0,10–0,70 $ / 0,50–2,10 $)[^1][^2][^3] | ~7 – 36 €/mois (Haiku 5.5 ou GPT-6 Luna : 2,25 + 5,6 = ~8 $) | ❌ Jamais amorti uniquement sur le coût |
| Économique chinois : DeepSeek V4.1 Flash, API DeepSeek (0,30 / 1,20 $ en heures pleines, moitié en heures creuses)[^11] | ~9 – 19 €/mois (heures pleines : 6,75 + 13,5 = ~20 $) | ❌ Jamais amorti uniquement sur le coût |
| Cloud open-weights (Together AI Muse Glimmer 30B, 0,35 / 1,50 $)[^5] | ~23 €/mois (7,9 + 16,9 = ~25 $) | ❌ Jamais amorti uniquement sur le coût |
| Milieu de gamme : Sonnet 5.5, GPT-6.2 Sol (2 / 10 $)[^1][^2] | ~145 €/mois (45 + 112,5 = ~158 $) | ~51 mois (au-delà de l'amortissement) |
| Haut de gamme : Opus 5.5 (4 / 20 $)[^2] | ~290 €/mois | ~19 mois |
| Haut de gamme OpenAI (génération GPT-5) : GPT-5.5, GPT-5.6 Sol (5 / 30 $)[^1] | ~414 €/mois (112,5 + 337,5 = ~450 $) | **~13 mois** |
| Frontière : Claude Fable 5.2, GPT-6.3 Astra (8 / 40 $)[^1][^2] | ~580 €/mois (180 + 450 = ~630 $) | **~9 mois** |

*Point de rentabilité = 4 500 € de capital / (coût cloud mensuel − 57 €/mois de fonctionnement on-premise hors amortissement), formule de la section « Calculer votre propre TCO » : 4 500 / (580 − 57) ≈ 8,6 mois face à Fable 5.2 ; 4 500 / (414 − 57) ≈ 12,6 mois face à GPT-5.5.*

**Le volume change tout.** Avec 10 utilisateurs au lieu de 15 (22,5 M tokens par mois), le même calcul donne environ 14 mois face à Fable 5.2, 21 mois face à GPT-5.5 et 33 mois face à Opus 5.5. Refaites-le avec votre propre usage avant d'acheter.

> [!tip] La souveraineté change le calcul
> Pour une PME soumise au RGPD traitant des données clients, "le cloud open-weights est moins cher" ne suffit pas — un hébergeur tiers reste un destinataire au sens RGPD. Face aux API économiques et open-weights (Haiku 5.5, Mistral Large 4, DeepSeek, Muse Glimmer 30B chez Together AI), le surcoût on-premise est de l'ordre de 120 à 150 €/mois ; face aux modèles haut de gamme et frontière (GPT-5.5, Opus 5.5, Fable 5.2, GPT-6.3 Astra), l'on-premise est déjà moins cher. Dans le premier cas, ce surcoût peut éviter des honoraires d'avocat bien plus élevés.

---

## Blueprint C — Cluster Bureau (Exo / Thunderbolt)

**Usage adapté :** prototypage de modèles > 100B, traitement batch asynchrone.

| Poste | Montant |
| :-- | :-- |
| 4× Mac mini M5 Pro 64 Go (base 24 Go à 1 999 € TTC, option 64 Go sur configurateur Apple) ou 4× Mac Studio M5 Max 64 Go à 4 099 € TTC — prix France relevés le 2026-10-09 (Mac mini) et le 2026-12-11 (Mac Studio)[^7] | ~9 000 – 16 400 € (amorti 4 ans) |
| Hub Thunderbolt + câbles | ~300 € |
| Amortissement mensuel | ~195 – 350 €/mois |
| Électricité (4 × 30 W × 16 h/j × 30 j × 0,20 €/kWh, tarif réglementé août 2026)[^12] | ~12 €/mois |
| Maintenance et administration | ~80 €/mois |
| **Coût mensuel total** | **~285 – 440 €/mois** |

**Équivalent cloud pour modèles > 100B :**

Un cluster de 256 Go s'arrête aux modèles d'environ 300 milliards de paramètres en 4 bits, comme GLM-5.3-Flash ou DeepSeek V4-Flash (voir [[03-stack-logicielle/choose-your-model|Choisir son modèle]]). En ligne, ces modèles et de plus gros, que le cluster ne peut pas charger (DeepSeek V4.1 Flash, GLM-5.3, Kimi K3), sont disponibles via des API OpenAI-compatibles chez des hébergeurs spécialisés comme Together AI (Groq ne les sert pas au 14 décembre 2026) à des tarifs souvent inférieurs aux modèles propriétaires — mais hébergés hors de vos locaux[^4][^5] :

| Service (Together AI relevé le 2026-12-14 ; GPU cloud Lambda du 2026-11-19 ; USD hors taxes) | Tarif 100B+ | Coût pour 33,75 M tok/mois (2/3 en entrée) |
| :-- | :-- | :-- |
| Together AI (GLM-5.3-Flash, qui tient aussi sur le cluster)[^5] | 0,15 / 0,50 $/M tok | ~9 $ ≈ 8 €/mois |
| Together AI (GLM-5.3)[^5] | 1,26 / 3,96 $/M tok | ~73 $ ≈ 67 €/mois |
| Together AI (Kimi K3)[^5] | 3,00 / 15,00 $/M tok | ~236 $ ≈ 217 €/mois |
| Together AI (DeepSeek V4.1 Flash)[^5] | 0,30 / 1,20 $/M tok | ~20 $ ≈ 18 €/mois |
| GPU cloud on-demand (4× A100 80 Go à 3,19 $/h, prix par GPU de l'instance 8 GPU, ou instance 4× H100 à 4,69 $/h, 24 h/24)[^6] | ~9 310 – 13 690 $/mois | ~8 600 – 12 600 €/mois (≈ 2 900 – 4 200 € à 8 h/jour) |

> [!note] Point de rentabilité C
> Face à la location de GPU cloud 24 h/24 (8 600 à 12 600 €/mois), le cluster bureau est amorti en un à deux mois. Face aux API serverless de modèles open-weights (de GLM-5.3-Flash à Kimi K3 chez Together AI : 8 à 217 €/mois pour 33,75 M tokens), il n'est pas amorti sur ses 4 ans sur le seul coût : son avantage est la confidentialité, l'accès permanent et l'absence de quota.

*Calcul : 9 300 à 16 700 € de capital / (8 600 €/mois de GPU cloud − 92 €/mois de fonctionnement du cluster hors amortissement) ≈ 1,1 à 2,0 mois.*

---

## Blueprint D — Datacenter (HGX 8-GPU)

**Usage adapté :** production haute concurrence, 50+ utilisateurs simultanés, SLA strict.

| Poste | Montant |
| :-- | :-- |
| Nœud 8 GPU NVLink (HGX H200 ou nœud B300 : sur devis, ≈ 300–420 k$ ; un serveur 8× RTX PRO 6000, 266 k$ prix public OEM, coûte moins cher mais relie ses GPU en PCIe, sans NVLink)[^13] | ~280 000 – 390 000 € (1 $ ≈ 0,92 €) ; 400 000 € retenu par prudence, au-dessus de la fourchette (amorti 5 ans) |
| Infrastructure (réseau, refroidissement) + électricité (~10 kW × 8 760 h × 0,15–0,20 €/kWh ≈ 13 000 – 17 500 €/an)[^12] | ~30 000 – 40 000 €/an, 35 000 € retenu |
| Amortissement mensuel matériel | ~6 700 €/mois |
| Infrastructure + ops | ~2 900 €/mois |
| Ingénieur infrastructure dédié (0,5 ETP) | ~4 000 €/mois |
| **Coût mensuel total** | **~13 600 €/mois** |

**Équivalent cloud pour production SaaS 50+ utilisateurs :**

| Service | Coût estimé | Commentaire |
| :-- | :-- | :-- |
| API cloud (500 M tok/mois, 2/3 en entrée, tarifs du 2026-10-09 ; Fable 5.2 du 2026-11-20, OpenAI du 2026-12-14)[^1][^2] | ~120 $ (Haiku 5.5) à ~6 700 $/mois (GPT-5.5) ; ~9 300 $ (Fable 5.2, GPT-6.3 Astra) | Pas de garantie SLA custom ; le nœud HGX ne devient moins cher qu'au-delà de ~1 G tokens/mois face à GPT-5.5 (~0,8 G face à Fable 5.2 ou GPT-6.3 Astra) |
| GPU dédié cloud (8× A100 80 Go on-demand, 3,19 $/GPU-h)[^6] | ~18 600 $/mois (8× H100 à 4,59 $/GPU-h : ~26 800 $) | SLA fort, mais coût élevé |
| GPU réservé cloud (H100, Lambda 1-Click Clusters, 2 semaines à 1 an, 16 GPU min.)[^6] | ~32 000 – 36 000 $/mois ramenés à 8 GPU (5,54 – 6,16 $/GPU-h, inchangés au 2026-11-19) | Engagement ; au-dessus de l'on-demand chez Lambda : demander un devis |

> [!note] Point de rentabilité D
> Le nœud HGX devient compétitif au bout de 22 à 39 mois face au GPU dédié cloud on-demand (tarifs Lambda relevés le 2026-11-19)[^6], et seulement au-delà d'environ 0,8 à 1 milliard de tokens par mois face à une API haut de gamme ou frontière (GPT-5.5, Fable 5.2, GPT-6.3 Astra). Sa vraie valeur n'est pas uniquement économique : c'est la **maîtrise totale** (données, modèles, SLA, évolution du modèle), le **contrôle des coûts sur 5 ans**, et la conformité réglementaire maximale.

*Calcul : 400 000 € / (17 100 €/mois de 8× A100 on-demand − 6 900 €/mois d'ops et d'infrastructure) ≈ 39 mois ; 400 000 € / (24 700 €/mois de 8× H100 on-demand − 6 900 €) ≈ 22 mois. Seuil API : 13 600 € ≈ 14 800 $/mois ÷ 13,3 $/M pondéré (GPT-5.5) ≈ 1,1 G tokens/mois.*

---

## Et un cloud GPU français ?

Les comparaisons ci-dessus prennent un loueur américain (Lambda). Deux hébergeurs français publient leurs prix à l'heure, relevés le 7 décembre 2026 :

| Offre | 1 GPU H100 80 Go | 4 ou 8 GPU | En continu (730 h/mois) | SecNumCloud |
| :-- | :-- | :-- | :-- | :-- |
| OVHcloud Public Cloud (prix HT)[^16] | 2,80 €/h (instance `h100-380`) | 4 H100 : 11,20 €/h ; 8 H200 : 42,00 €/h | 4 H100 : ≈ 8 200 €/mois | Ces instances ne figurent pas au catalogue de l'ANSSI ; les offres qualifiées d'OVHcloud (SNC Cloud Platform, Bare Metal Pod) sont sur devis[^18] |
| Scaleway (la page ne dit pas si le prix est HT)[^17] | 2,87 €/h (H100 PCIe) | 8 H100 SXM : 25,33 €/h | 8 H100 SXM : ≈ 18 500 €/mois | Non : Scaleway est absent du catalogue de l'ANSSI[^18] |

Pour le blueprint C, quatre H100 chez OVHcloud en continu (≈ 8 200 € par mois) se situent un peu sous la fourchette du loueur américain cité plus haut (8 600 à 12 600 €). Le calcul de rentabilité ne change donc presque pas. Ce qui change, c'est la loi applicable : un hébergeur français n'est pas soumis au droit américain, mais seule une offre qualifiée SecNumCloud apporte les garanties détaillées dans [[07-confidentialite/confidential-ai-offers|Offres d'IA confidentielle]], et ses prix ne sont pas publics.

## Synthèse — Quand choisir quoi ?

```
Volume mensuel tokens          Contrainte souveraineté   → Blueprint recommandé
─────────────────────────────────────────────────────────────────────────────
< 5 M tokens/mois              Faible                    → API cloud (coût < on-prem)
< 5 M tokens/mois              Forte (RGPD, secret pro)  → Blueprint A ou B
5–50 M tokens/mois             Modérée                   → Blueprint B si le comparateur est un modèle haut de gamme ou frontière (GPT-5.5, Opus 5.5, Fable 5.2, GPT-6.3 Astra) ; sinon API
5–50 M tokens/mois             Forte                     → Blueprint B impératif
> 50 M tokens/mois             Quelconque                → Blueprint B ou D
Modèles 100B+                  Quelconque                → Blueprint C (prototypage) ou D (prod)
50+ utilisateurs simultanés    Forte                     → Blueprint D
```

### TCO à 3 ans — récapitulatif visuel

| Blueprint | Coût/mois | Total 3 ans | Équivalent API cloud 3 ans (tarifs d'octobre à décembre 2026, GPU cloud Lambda de novembre 2026, 1 $ ≈ 0,92 €) |
| :-- | :-- | :-- | :-- |
| A (labo dev, 5 M in + 2,5 M out/mois) | ~40 – 90 € | ~1 400 – 3 200 € | ~60 € (Haiku 5.5) / ~1 160 € (Sonnet 5.5, GPT-6.2 Sol) / ~3 300 € (GPT-5.5) / ~4 600 € (Fable 5.2, GPT-6.3 Astra) |
| B (PME, 34 M tok/mois) | ~155 € | ~5 580 € | ~260 € (Haiku 5.5) / ~670 € (DeepSeek V4.1 Flash) / ~820 € (Muse Glimmer 30B, Together AI) / ~5 200 € (Sonnet 5.5) / ~10 400 € (Opus 5.5) / ~14 900 € (GPT-5.5) / ~20 900 € (Fable 5.2, GPT-6.3 Astra) |
| C (cluster, 34 M tok/mois, modèles 100B+) | ~285 – 440 € | ~10 300 – 15 800 € | ~670 € (DeepSeek V4.1 Flash) / ~2 410 € (GLM-5.3, Together AI) / ~7 800 € (Kimi K3, Together AI) / ~309 000 € (4× A100 on-demand 24 h/24) |
| D (datacenter, 500 M tok/mois) | ~13 600 € | ~489 600 € | ~77 000 € (Sonnet 5.5) / ~221 000 € (GPT-5.5) / ~309 000 € (Fable 5.2, GPT-6.3 Astra) / ~617 000 € (8× A100 on-demand) / ~888 000 € (8× H100 on-demand) / ~1,07 M€ (8× H100 au tarif réservé 1-Click Lambda, 5,54 $/GPU-h) |

*Calcul : coût cloud mensuel des sections A à D × 36 mois (DeepSeek relevé le 2026-10-10, Fable 5.2 le 2026-11-20, OpenAI et Together AI le 2026-12-14) ; GPU cloud : 8× A100 on-demand ≈ 18 630 $/mois à 3,19 $/GPU-h, 8× H100 on-demand ≈ 26 810 $/mois à 4,59 $/GPU-h et 8× H100 au tarif réservé 1-Click ≈ 32 350 $/mois à 5,54 $/GPU-h (Lambda, relevé le 2026-11-19)[^6].*

> [!warning] Coûts cachés à ne pas oublier
> - **Formation et onboarding** de l'équipe sur la stack on-premise
> - **Temps d'administration** (mises à jour, monitoring, backups) — souvent sous-estimé
> - **Obsolescence matérielle** : les GPU de 2024-2025 peuvent ne pas supporter les modèles de 2027 optimalement
> - **Prix de la mémoire** : DRAM contractuelle +10–15 % par trimestre au T4 2026 ; selon TrendForce (27 novembre 2026), les hausses ralentissent au fil de 2027, avec un plateau possible au second semestre et une baisse attendue en 2028 (dès le T4 2027 dans son scénario pessimiste)[^15] ; DGX Spark 128 Go passé de 3 999 $ à ≈ 6 950 $, RTX PRO 6000 doublée à 16 000 $ en un an (voir [[02-materiel/stations-multi-gpu|🧩 Stations Multi-GPU]]). Un devis matériel ne vaut que quelques semaines[^9][^14].
> - **Coûts de refroidissement et d'espace** pour les blueprints C et D

---

## FinOps logicielle : réduire le coût par requête avant le matériel

Avant d'investir dans plus de GPU, deux optimisations logicielles réduisent le coût par requête : n'envoyer au LLM que les quelques blocs les plus pertinents (pré-filtrage RAG, reranking), et décharger les embeddings et la transcription vocale sur le CPU, ce qui laisse la VRAM à la génération. Ces deux leviers s'appliquent à tous les blueprints, mais leur impact est le plus fort sur les Blueprints B et D où la concurrence multi-utilisateurs est dimensionnante : voir [[03-stack-logicielle/rag-and-agents|RAG & Agents — section FinOps]].

---

## Calculer votre propre TCO

Pour construire votre business case, collectez ces données :

1. **Volume de tokens/mois :** estimer à partir du nombre d'utilisateurs × requêtes/jour × tokens par échange
2. **Tarif cloud de référence :** identifier l'API correspondante à votre niveau de qualité requis
3. **Amortissement matériel :** prix du matériel / durée d'amortissement (36-60 mois)
4. **Coût électricité :** puissance en kW × heures/jour × 30 × tarif kWh local
5. **Coût ops :** temps administrateur × taux journalier
6. **Point de rentabilité :** `(Coût matériel) / (Coût cloud mensuel - Coût on-prem mensuel)`

---

## Choisir le matériel selon la phase

La comparaison TCO ci-dessus raisonne principalement sur l'**inférence** (modèle gelé, génération de texte). Le profil matériel requis change significativement selon la phase du cycle de vie du modèle.

Ajuster un modèle demande plus de mémoire que le servir : un GPU rapide en inférence (RTX 5090, 32 Go de VRAM) ne peut pas ajuster un modèle 70B, il faut environ 41 Go en QLoRA 4 bits et 164 Go en LoRA 16 bits (minimums publiés par Unsloth, voir [[03-stack-logicielle/local-fine-tuning|Ajustement fin local]]). À l'inverse, un système haute capacité mais lente bande passante (ex. AMD Gorgon Halo à ~273 Go/s) est sous-optimal pour servir 50 utilisateurs simultanés sur un modèle 7B. L'entraînement complet d'un modèle reste hors de portée on-prem PME.

### Le KPI « tokens/s par k€ » pour comparer les options d'inférence

Pour arbitrer entre deux options matérielles d'inférence, le ratio **tokens par seconde par millier d'euros investi** (tokens/s/k€) est plus parlant que la vitesse brute seule.

La comparaison directe n'a de sens que pour le **même modèle et la même quantification**.

> [!warning] Limites du ratio tokens/s/k€
> Ce ratio dépend fortement du **modèle**, de la **quantification**, et du **batch size** :
> - **Un seul utilisateur (batch de 1)** : la bande passante de la mémoire décide de la vitesse de génération, quel que soit le type de mémoire. Pour un modèle qui tient sur les trois machines, une RTX 5090 (1 792 Go/s) passe devant un Mac Studio M5 Ultra (1,2 To/s), lui-même loin devant un DGX Spark (273 Go/s) : voir [[01-fondations/memory-bandwidth|Bande passante mémoire]].
> - **Plusieurs utilisateurs (10 à 50 requêtes simultanées)** : la puissance de calcul et la place pour les [[00-lexique/kv-cache|KV caches]] comptent davantage. L'avantage va aux GPU dédiés servis par un moteur qui regroupe les requêtes (vLLM).
> - **Le modèle doit tenir en mémoire sur les deux machines.** Un 70B en Q4 (environ 40 Go de poids) ne tient pas sur une RTX 5090 (32 Go) ; il tient sur une RTX PRO 6000 (96 Go) ou un DGX Spark de 128 Go. Le DGX Spark 64 Go, disponible depuis le 23 octobre 2026 chez les OEM à partir de 4 999 $, reste juste pour un 70B Q4 avec contexte[^9].

---

## Voir aussi

- [[04-blueprints/scenario-a-dev-lab|🛠️ Scénario A — Labo Dev]]
- [[04-blueprints/scenario-b-sme-appliance|🏢 Scénario B — Appliance PME]]
- [[04-blueprints/scenario-c-desktop-cluster|🖥️ Scénario C — Cluster Bureau]]
- [[04-blueprints/scenario-d-datacenter|🏭 Scénario D — Datacenter]]
- [[07-confidentialite/sovereignty-and-privacy|🔒 Souveraineté & Confidentialité]]
- [[06-mise-en-oeuvre/evaluate-local-model|🧪 Évaluer un modèle local]]

---

## 📚 Sources et Références

[^1]: OpenAI, *API pricing* (GPT-6.3 Astra, GPT-6.2 Sol, GPT-6 Luna) et fiches *GPT-5.5* et *GPT-5.6 Sol*, relus le 2026-12-14. <https://developers.openai.com/api/docs/pricing> · <https://developers.openai.com/api/docs/models/gpt-5.5> · <https://developers.openai.com/api/docs/models/gpt-5.6-sol>
[^2]: Anthropic, *Pricing* (relevé le 2026-10-09) ; Anthropic, *Claude Fable 5.2 and Mythos 5.2*, 2026-11-09. <https://platform.claude.com/docs/en/about-claude/pricing> · <https://www.anthropic.com/claude-fable-and-mythos-5-2>
[^3]: Mistral AI, *Pricing*, relevé le 2026-10-09 ; Mistral AI, *Mistral Large 3*, consulté le 2026-11-20. <https://mistral.ai/pricing> · <https://docs.mistral.ai/models/mistral-large-3-25-12> · Mistral AI, annonce de la publication des poids de Mistral Large 4, 2026-10-29. <https://mistral.ai/news/mistral-large-4-oss/> · <https://docs.mistral.ai/models/mistral-large-4-0>
[^4]: Groq, *GroqCloud — Models*, relevé le 2026-12-14. <https://console.groq.com/docs/models>
[^5]: Together AI, *Pricing* et *Deprecations*, relevés le 2026-12-14. <https://www.together.ai/pricing> · <https://docs.together.ai/docs/deprecations>
[^6]: Lambda, *GPU Cloud Pricing*, relevé le 2026-11-19. <https://lambda.com/pricing>
[^7]: Apple, *Mac Studio* et *Mac mini* — Apple Store France : configurateur du Mac Studio, relevé le 2026-12-11 ; *Mac mini*, relevé le 2026-10-09. <https://www.apple.com/fr/shop/buy-mac/mac-studio> · <https://www.apple.com/fr/shop/buy-mac/mac-mini>
[^8]: Framework, *Framework Desktop — AMD Ryzen AI Max+ 395*, relevé le 2026-12-11. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax300>
[^9]: ServeTheHome, *NVIDIA DGX Spark 64GB Launched and Big 128GB GB10 Price Increases*, 2026-10-03. <https://www.servethehome.com/nvidia-dgx-spark-64gb-launched-and-big-128gb-gb10-price-increases/> · NVIDIA Blog, *NVIDIA DGX Spark 64GB Gives Developers More Ways to Build and Scale Local AI*, 2 octobre 2026. <https://blogs.nvidia.com/blog/local-ai-dgx-spark-64gb-sync/>
[^11]: DeepSeek, *Models & Pricing*, relevé le 2026-10-10. <https://api-docs.deepseek.com/quick_start/pricing> · DeepSeek, *Privacy Policy*, 2026-02-10. <https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html>
[^12]: EDF, *Tarif Bleu — offre d'électricité au tarif réglementé*, relevé le 2026-10-09. <https://particulier.edf.fr/fr/accueil/electricite-gaz/offres-electricite/tarif-bleu.html>
[^13]: AMD, *AAI 2026: AMD Delivers Full-Stack Compute for the Agentic AI Era*, 23 juillet 2026. <https://ir.amd.com/news-events/press-releases/detail/1294/aai-2026-amd-delivers-full-stack-compute-for-the-agentic-ai-era>
[^14]: TrendForce, communiqué du 30 septembre 2026. <https://www.trendforce.com/presscenter/news/20260930-13258.html>
[^15]: TrendForce, communiqué du 27 novembre 2026. <https://www.trendforce.com/presscenter/news/20261127-13327.html>
[^16]: OVHcloud, catalogue public des prix, consulté le 2026-12-07. <https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=FR>
[^17]: Scaleway, *GPU Instances pricing*, consulté le 2026-12-07. <https://www.scaleway.com/en/pricing/gpu/?zone=fr-par-2>
[^18]: ANSSI, *Catalogue des produits et services qualifiés* (mis à jour le 03/12/2026 : OVH « SNC Cloud Platform » et « Bare Metal Pod », Outscale « IaaS Cloud on Demand »). <https://messervices.cyber.gouv.fr/visas/catalogue-produits-services-profils-de-protection-sites-certifies-qualifies-agrees-anssi.pdf>
[^19]: OpenAI, fiche *GPT-5.4* (2,50 / 15 $) ; Google, *Gemini API — Pricing*, lus le 2026-12-15. <https://developers.openai.com/api/docs/models/gpt-5.4> · <https://ai.google.dev/gemini-api/docs/pricing>

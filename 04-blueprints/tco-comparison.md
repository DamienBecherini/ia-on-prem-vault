---
title: "💰 Combien ça coûte : IA locale ou API en ligne"
description: "Ce que coûte une IA locale (achat, électricité, entretien) face à une API en ligne payée à l'usage, et au bout de combien de mois la machine est remboursée, pour les quatre scénarios du guide."
sidebar:
  order: 5
prices_valid_as_of: "2026-10"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
last_modified: "2026-12-11"
verified_hitl_url: "https://damien.becherini.fr"
---

> [!tip] En bref
> Le cloud IA coûte peu au démarrage mais beaucoup à l'échelle. L'on-premise demande un investissement initial élevé mais son coût marginal tend vers zéro. Aux prix de novembre 2026, le point de rentabilité d'une appliance PME (blueprint B) est d'environ 9 mois face à Claude Fable 5.2, 13 mois face à GPT-5.5, 19 mois face à Claude Opus 5.5, et n'est jamais atteint face aux offres économiques facturées sous 1 $ le million de tokens — y compris les API chinoises comme DeepSeek : en 2026, la souveraineté, pas le coût, est l'argument décisif de l'on-premise pour une PME.

---

## Les paramètres du calcul TCO

Avant de comparer, il faut aligner les unités. L'usage d'un LLM se mesure en **millions de tokens traités par mois** — c'est l'unité de facturation du cloud, et c'est aussi le bon dénominateur pour calculer le coût on-premise.

**Côté cloud :** les fournisseurs facturent au token (input + output séparément). Les tarifs de référence relevés en octobre 2026, du modèle économique au modèle frontière :

> [!warning] Prix et tarifs — validité
> Tarifs capturés en **octobre 2026** (relevé du 2026-10-09 ; Claude Fable 5.2 et Mistral Large 4 relus le 2026-11-20, GPT-5.6 Sol le 2026-12-05 ; USD hors taxes ; conversion indicative 1 $ ≈ 0,92 €). Les prix des API cloud varient fréquemment : OpenAI a doublé GPT-5.5 en avril 2026, Google a programmé un doublement des Gemini Flash au 1er janvier 2027, Groq a retiré le prix public de Llama 3.3 70B.
> Vérifiez les pages tarifaires officielles avant de construire un business case :
> [OpenAI](https://developers.openai.com/api/docs/pricing) · [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) · [Mistral](https://mistral.ai/pricing) · [Google Gemini](https://ai.google.dev/gemini-api/docs/pricing) · [Groq](https://console.groq.com/docs/models) · [Together AI](https://www.together.ai/pricing)

| API (tarifs relevés le 2026-10-09, USD hors taxes) | Tarif input | Tarif output | Modèle |
| :-- | :-- | :-- | :-- |
| OpenAI GPT-5.5[^1] | 5,00 $/M tok | 30,00 $/M tok | Propriétaire, frontière |
| OpenAI GPT-5.6 Sol[^1] | 5,00 $/M tok | 30,00 $/M tok | Propriétaire, frontière |
| OpenAI GPT-6 Sol[^1] | 2,00 $/M tok | 10,00 $/M tok | Propriétaire, milieu de gamme |
| OpenAI GPT-6 Luna[^1] | 0,10 $/M tok | 0,50 $/M tok | Propriétaire, économique |
| OpenAI GPT-4o (legacy)[^1] | 2,50 $/M tok | 10,00 $/M tok | Propriétaire, ancienne génération |
| Anthropic Claude Fable 5.2 / Mythos 5.2 (depuis le 2026-11-09)[^2] | 8,00 $/M tok | 40,00 $/M tok | Propriétaire, frontière + (Mythos 5.2 sur demande, via les programmes de vérification cyber et sciences de la vie d'Anthropic) |
| Anthropic Claude Opus 5.5[^2] | 4,00 $/M tok | 20,00 $/M tok | Propriétaire, haut de gamme |
| Anthropic Claude Sonnet 5.5[^2] | 2,00 $/M tok | 10,00 $/M tok | Propriétaire, milieu de gamme |
| Anthropic Claude Haiku 5.5 (prompt ≤ 100k)[^2] | 0,10 $/M tok | 0,50 $/M tok | Propriétaire, économique |
| Mistral Large 3 (dépréciée depuis le 2026-10-31, remplacée par Mistral Large 4)[^3] | 0,50 $/M tok | 1,50 $/M tok | Propriétaire (poids ouverts) |
| Mistral Large 4 (API, tarif depuis la publication des poids le 2026-10-29)[^3] | 0,70 $/M tok (0,07 $ en cache) | 2,10 $/M tok | Poids ouverts (Mistral Ecosystem Open-Weight license, MIT modifiée) |
| Groq (openai/gpt-oss-120b)[^4] | 0,15 $/M tok | 0,60 $/M tok | Open weights, cloud (Llama 3.3 70B : tarif sur devis depuis 2026) |
| Together AI (Llama 3.3 70B)[^5] | 1,04 $/M tok | 1,04 $/M tok | Open weights, cloud |
| DeepSeek V4.1 Flash (API DeepSeek, modèle `deepseek-flash`, heures pleines ; relevé du 2026-10-10)[^11] | 0,30 $/M tok | 1,20 $/M tok | Open weights, cloud chinois — moitié prix en heures creuses ; **données traitées en Chine, hors UE et hors États-Unis** (voir [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy\|Souveraineté & Confidentialité]]) |
| API cloud open-weights (70B–300B MoE)[^4][^5] | ~0,15–1,40 $/M tok | ~0,30–4,40 $/M tok | Fourchette Together AI / Groq, octobre 2026 |

*Note : les prix varient fréquemment. Vérifiez les tarifs actuels avant de construire un business case.*

**Côté on-premise :** le coût est fixe (amortissement matériel) + variable (électricité, maintenance). Pas de facturation au token.

---

## Scénario de référence pour la comparaison

Pour rendre la comparaison concrète, utilisons un cas typique de PME :

- **Usage :** 10 utilisateurs actifs, ~50 requêtes/jour/utilisateur
- **Taille moyenne des échanges :** ~1 000 tokens input + ~500 tokens output
- **Volume mensuel :** ~22 500 échanges × 1 500 tokens = **~33,75 M tokens/mois**
- **Modèle cible :** 70B quantifié (Q4_K_M) — qualité suffisante pour la majorité des cas métier

---

## Blueprint A — Labo Dev (GPU 24 Go d'occasion ou mémoire unifiée 64 Go)

**Usage adapté :** développeur solo ou équipe de 2-3 personnes, modèles 8B-14B.

| Poste | Montant |
| :-- | :-- |
| Matériel (PC RTX 3090/4090 d'occasion, ou Mac Studio M5 Max 64 Go à 4 099 € TTC, ou Framework Desktop 64 Go à 2 209 € TTC — prix France relevés le 2026-12-11)[^7][^8] | 1 500 – 4 100 € (amorti 4 ans) |
| Amortissement mensuel | ~30 – 85 €/mois |
| Électricité (150 W × 8 h/j × 30 j × 0,20 €/kWh, tarif réglementé août 2026)[^12] | ~7 €/mois |
| **Coût mensuel total** | **~40 – 90 €/mois** |

**Équivalent cloud (5 M tokens d'entrée + 2,5 M de sortie par mois, tarifs d'octobre 2026 ; Fable 5.2 relevé le 2026-11-20) :**
- Haiku 5.5 ou GPT-6 Luna (0,10 / 0,50 $) : 0,5 + 1,25 = **~1,75 $/mois (~2 €)**
- Sonnet 5.5 ou GPT-6 Sol (2 / 10 $) : 10 + 25 = **35 $/mois (~32 €)**
- GPT-5.5 (5 / 30 $) : 25 + 75 = **100 $/mois (~92 €)**
- Claude Fable 5.2 (8 / 40 $) : 40 + 100 = **140 $/mois (~129 €)**

> [!note] Point de rentabilité A
> À faible volume (< 5 M tokens/mois), le cloud est souvent moins cher qu'un poste de travail dédié — sauf face aux modèles frontière les plus chers (Fable 5.2 : ~129 €/mois contre 40 à 90 € on-premise) ou si la **souveraineté des données** est non négociable. L'on-premise se justifie dès le premier token si vos données ne peuvent pas sortir de vos locaux.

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

**Équivalent cloud (22,5 M tokens d'entrée + 11,25 M de sortie par mois, tarifs du 2026-10-09 ; DeepSeek relevé le 2026-10-10, Fable 5.2 et Mistral Large 4 le 2026-11-20) :**

| API choisie (tarifs du 2026-10-09, 1 $ ≈ 0,92 €) | Coût cloud/mois | Point de rentabilité |
| :-- | :-- | :-- |
| Économique : Haiku 5.5, GPT-6 Luna, Mistral Large 4 (0,10–0,70 $ / 0,50–2,10 $)[^1][^2][^3] | ~7 – 36 €/mois (Haiku 5.5 ou GPT-6 Luna : 2,25 + 5,6 = ~8 $) | ❌ Jamais amorti uniquement sur le coût |
| Économique chinois : DeepSeek V4.1 Flash, API DeepSeek (0,30 / 1,20 $ en heures pleines, moitié en heures creuses)[^11] | ~9 – 19 €/mois (heures pleines : 6,75 + 13,5 = ~20 $) | ❌ Jamais amorti uniquement sur le coût |
| Cloud open-weights (Together AI Llama 3.3 70B, 1,04 $/M)[^5] | ~32 €/mois | ❌ Jamais amorti uniquement sur le coût |
| Milieu de gamme : Sonnet 5.5, GPT-6 Sol (2 / 10 $)[^1][^2] | ~145 €/mois (45 + 112,5 = ~158 $) | ~51 mois (au-delà de l'amortissement) |
| Haut de gamme : Opus 5.5 (4 / 20 $)[^2] | ~290 €/mois | ~19 mois |
| Frontière : GPT-5.5, GPT-5.6 Sol (5 / 30 $)[^1] | ~414 €/mois (112,5 + 337,5 = ~450 $) | **~13 mois** |
| Frontière + : Claude Fable 5.2 (8 / 40 $)[^2] | ~580 €/mois (180 + 450 = ~630 $) | **~9 mois** |

*Point de rentabilité = 4 500 € de capital / (coût cloud mensuel − 57 €/mois de fonctionnement on-premise hors amortissement), formule de la section « Calculer votre propre TCO » : 4 500 / (580 − 57) ≈ 8,6 mois face à Fable 5.2 ; 4 500 / (414 − 57) ≈ 12,6 mois face à GPT-5.5.*

> [!tip] La souveraineté change le calcul
> Pour une PME soumise au RGPD traitant des données clients, "le cloud open-weights est moins cher" ne suffit pas — un hébergeur tiers reste un destinataire au sens RGPD. Face aux API économiques (Haiku 5.5, Mistral Large 4, DeepSeek, cloud open-weights), le surcoût on-premise est de l'ordre de 120 à 150 €/mois ; face aux modèles frontière (GPT-5.5, Opus 5.5, Fable 5.2), l'on-premise est déjà moins cher. Dans le premier cas, ce surcoût peut éviter des honoraires d'avocat bien plus élevés.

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

Les modèles open-weights de cette classe (DeepSeek V4, GLM-5.3, Kimi K3) sont disponibles via des API OpenAI-compatibles chez des hébergeurs spécialisés (Together AI, Groq) à des tarifs souvent inférieurs aux modèles propriétaires — mais hébergés hors de vos locaux[^5] :

| Service (tarifs du 2026-10-09 ; GPU cloud Lambda du 2026-11-19 ; USD hors taxes) | Tarif 100B+ | Coût pour 33,75 M tok/mois (2/3 en entrée) |
| :-- | :-- | :-- |
| Together AI (DeepSeek V4 Pro)[^5] | 1,32 / 3,96 $/M tok | ~74 $ ≈ 68 €/mois |
| Together AI (DeepSeek V4.1 Flash)[^5] | 0,30 / 1,20 $/M tok | ~20 $ ≈ 18 €/mois |
| GPU cloud on-demand (4× A100 80 Go à 3,19 $/h, prix par GPU de l'instance 8 GPU, ou instance 4× H100 à 4,69 $/h, 24 h/24)[^6] | ~9 310 – 13 690 $/mois | ~8 600 – 12 600 €/mois (≈ 2 900 – 4 200 € à 8 h/jour) |

> [!note] Point de rentabilité C
> Face à la location de GPU cloud 24 h/24 (8 600 à 12 600 €/mois), le cluster bureau est amorti en un à deux mois. Face aux API serverless qui servent les mêmes modèles open-weights (DeepSeek V4 chez Together AI : 18 à 68 €/mois pour 33,75 M tokens), il n'est jamais amorti sur le seul coût : son avantage est la confidentialité, l'accès permanent et l'absence de quota.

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
| API cloud (500 M tok/mois, 2/3 en entrée, tarifs du 2026-10-09 ; Fable 5.2 du 2026-11-20)[^1][^2] | ~120 $ (Haiku 5.5) à ~6 700 $/mois (GPT-5.5) ; ~9 300 $ (Fable 5.2) | Pas de garantie SLA custom ; le nœud HGX ne devient moins cher qu'au-delà de ~1 G tokens/mois face à GPT-5.5 (~0,8 G face à Fable 5.2) |
| GPU dédié cloud (8× A100 80 Go on-demand, 3,19 $/GPU-h)[^6] | ~18 600 $/mois (8× H100 à 4,59 $/GPU-h : ~26 800 $) | SLA fort, mais coût élevé |
| GPU réservé cloud (H100, Lambda 1-Click Clusters, 2 semaines à 1 an, 16 GPU min.)[^6] | ~32 000 – 36 000 $/mois ramenés à 8 GPU (5,54 – 6,16 $/GPU-h, inchangés au 2026-11-19) | Engagement ; au-dessus de l'on-demand chez Lambda : demander un devis |

> [!note] Point de rentabilité D
> Le nœud HGX devient compétitif au bout de 22 à 39 mois face au GPU dédié cloud on-demand (tarifs Lambda relevés le 2026-11-19)[^6], et seulement au-delà d'environ 1 milliard de tokens par mois face à une API frontière. Sa vraie valeur n'est pas uniquement économique : c'est la **maîtrise totale** (données, modèles, SLA, évolution du modèle), le **contrôle des coûts sur 5 ans**, et la conformité réglementaire maximale.

*Calcul : 400 000 € / (17 100 €/mois de 8× A100 on-demand − 6 900 €/mois d'ops et d'infrastructure) ≈ 39 mois ; 400 000 € / (24 700 €/mois de 8× H100 on-demand − 6 900 €) ≈ 22 mois. Seuil API : 13 600 € ≈ 14 800 $/mois ÷ 13,3 $/M pondéré (GPT-5.5) ≈ 1,1 G tokens/mois.*

---

## Et un cloud GPU français ?

Les comparaisons ci-dessus prennent un loueur américain (Lambda). Deux hébergeurs français publient leurs prix à l'heure, relevés le 7 décembre 2026 :

| Offre | 1 GPU H100 80 Go | 4 ou 8 GPU | En continu (730 h/mois) | SecNumCloud |
| :-- | :-- | :-- | :-- | :-- |
| OVHcloud Public Cloud (prix HT)[^16] | 2,80 €/h (instance `h100-380`) | 4 H100 : 11,20 €/h ; 8 H200 : 42,00 €/h | 4 H100 : ≈ 8 200 €/mois | Ces instances ne figurent pas au catalogue de l'ANSSI ; les offres qualifiées d'OVHcloud (SNC Cloud Platform, Bare Metal Pod) sont sur devis[^18] |
| Scaleway (la page ne dit pas si le prix est HT)[^17] | 2,87 €/h (H100 PCIe) | 8 H100 SXM : 25,33 €/h | 8 H100 SXM : ≈ 18 500 €/mois | Non : Scaleway est absent du catalogue de l'ANSSI[^18] |

Pour le blueprint C, quatre H100 chez OVHcloud en continu (≈ 8 200 € par mois) se situent un peu sous la fourchette du loueur américain cité plus haut (8 600 à 12 600 €). Le calcul de rentabilité ne change donc presque pas. Ce qui change, c'est la loi applicable : un hébergeur français n'est pas soumis au droit américain, mais seule une offre qualifiée SecNumCloud apporte les garanties détaillées dans [[05-agents-et-assistants-on-prem/fondations-communes/confidential-ai-offers|Offres d'IA confidentielle]], et ses prix ne sont pas publics.

## Synthèse — Quand choisir quoi ?

```
Volume mensuel tokens          Contrainte souveraineté   → Blueprint recommandé
─────────────────────────────────────────────────────────────────────────────
< 5 M tokens/mois              Faible                    → API cloud (coût < on-prem)
< 5 M tokens/mois              Forte (RGPD, secret pro)  → Blueprint A ou B
5–50 M tokens/mois             Modérée                   → Blueprint B si le comparateur est un modèle frontière (GPT-5.5, Opus 5.5, Fable 5.2) ; sinon API
5–50 M tokens/mois             Forte                     → Blueprint B impératif
> 50 M tokens/mois             Quelconque                → Blueprint B ou D
Modèles 100B+                  Quelconque                → Blueprint C (prototypage) ou D (prod)
50+ utilisateurs simultanés    Forte                     → Blueprint D
```

### TCO à 3 ans — récapitulatif visuel

| Blueprint | Coût/mois | Total 3 ans | Équivalent API cloud 3 ans (tarifs d'octobre 2026, GPU cloud Lambda de novembre 2026, 1 $ ≈ 0,92 €) |
| :-- | :-- | :-- | :-- |
| A (labo dev, 5 M in + 2,5 M out/mois) | ~40 – 90 € | ~1 400 – 3 200 € | ~60 € (Haiku 5.5) / ~1 160 € (Sonnet 5.5, GPT-6 Sol) / ~3 300 € (GPT-5.5) / ~4 600 € (Fable 5.2) |
| B (PME, 34 M tok/mois) | ~155 € | ~5 580 € | ~260 € (Haiku 5.5) / ~670 € (DeepSeek V4.1 Flash) / ~1 160 € (Together AI Llama 3.3 70B) / ~5 200 € (Sonnet 5.5) / ~10 400 € (Opus 5.5) / ~14 900 € (GPT-5.5) / ~20 900 € (Fable 5.2) |
| C (cluster, 34 M tok/mois, modèles 100B+) | ~285 – 440 € | ~10 300 – 15 800 € | ~670 € (DeepSeek V4.1 Flash) / ~2 460 € (DeepSeek V4 Pro, Together AI) / ~309 000 € (4× A100 on-demand 24 h/24) |
| D (datacenter, 500 M tok/mois) | ~13 600 € | ~489 600 € | ~77 000 € (Sonnet 5.5) / ~221 000 € (GPT-5.5) / ~309 000 € (Fable 5.2) / ~617 000 € (8× A100 on-demand) / ~888 000 € (8× H100 on-demand) / ~1,07 M€ (8× H100 au tarif réservé 1-Click Lambda, 5,54 $/GPU-h) |

*Calcul : coût cloud mensuel des sections A à D × 36 mois (DeepSeek relevé le 2026-10-10, Fable 5.2 le 2026-11-20) ; GPU cloud : 8× A100 on-demand ≈ 18 630 $/mois à 3,19 $/GPU-h, 8× H100 on-demand ≈ 26 810 $/mois à 4,59 $/GPU-h et 8× H100 au tarif réservé 1-Click ≈ 32 350 $/mois à 5,54 $/GPU-h (Lambda, relevé le 2026-11-19)[^6].*

> [!warning] Coûts cachés à ne pas oublier
> - **Formation et onboarding** de l'équipe sur la stack on-premise
> - **Temps d'administration** (mises à jour, monitoring, backups) — souvent sous-estimé
> - **Obsolescence matérielle** : les GPU de 2024-2025 peuvent ne pas supporter les modèles de 2027 optimalement
> - **Prix de la mémoire** : DRAM contractuelle +10–15 % par trimestre au T4 2026 ; selon TrendForce (27 novembre 2026), les hausses ralentissent au fil de 2027, avec un plateau possible au second semestre et une baisse attendue en 2028 (dès le T4 2027 dans son scénario pessimiste)[^15] ; DGX Spark 128 Go passé de 3 999 $ à ≈ 6 950 $, RTX PRO 6000 doublée à 16 000 $ en un an (voir [[02-materiel/stations-multi-gpu|🧩 Stations Multi-GPU]]). Un devis matériel ne vaut que quelques semaines[^9][^14].
> - **Coûts de refroidissement et d'espace** pour les blueprints C et D

---

## FinOps logicielle : réduire le coût par requête avant le matériel

Avant d'investir dans plus de GPU, deux optimisations logicielles peuvent diviser le coût réel par token d'un facteur important :

**1. Pré-filtrage RAG :** en limitant le contexte envoyé au LLM aux K meilleurs résultats (Top-3 au lieu de Top-20), on réduit les tokens d'entrée d'un facteur 5 à 10 sans dégradation de qualité perceptible. Sur un API cloud facturant à l'input token, l'économie est directe. Sur un modèle local, c'est autant de VRAM et de temps de calcul libérés. Voir [[03-stack-logicielle/rag-and-agents|RAG & Agents — section FinOps]].

**2. Routage CPU/GPU :** décharger les embeddings et la transcription vocale (Whisper) sur CPU libère la totalité de la VRAM GPU pour la génération. Sur un serveur 2× L40S, ce routage libère quelques Go de VRAM pour le KV Cache, donc quelques utilisateurs simultanés de plus, sans changer de matériel : le gain réel dépend de la charge et se mesure.

Ces deux leviers s'appliquent à tous les blueprints, mais leur impact est le plus fort sur les Blueprints B et D où la concurrence multi-utilisateurs est dimensionnante.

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

| Phase | Besoin mémoire | Profil matériel adapté | Exemple |
| :-- | :-- | :-- | :-- |
| **Inférence** (modèle gelé, génération) | Poids + KV cache | GPU rapide avec VRAM suffisante | RTX 5090 (32 Go), L40S (48 Go), APU 128 Go |
| **Fine-tuning QLoRA** (adaptateur, modèle de base en 4 bits) | Proche de l'inférence en Q4, un peu plus : environ 22 Go pour un 27B, 41 Go pour un 70B | Une seule carte de 24 à 48 Go | RTX 3090/4090 (24 Go), RTX PRO 5000 (48 Go) ; voir [[03-stack-logicielle/local-fine-tuning\|Ajustement fin local]] |
| **Fine-tuning LoRA en 16 bits** (adaptateur, modèle de base non quantifié) | Bien plus : environ 64 Go pour un 27B, 164 Go pour un 70B | Mémoire unifiée haute capacité ou multi-GPU | Mac Studio M5 Ultra 256–512 Go, AMD Gorgon Halo 192 Go, DGX Spark 128 Go |
| **Fine-tuning full (SFT complet)** | Très élevé — souvent 2–4× les poids bruts en FP16 | Serveur multi-GPU ou datacenter | 2–4× A100 80 Go, ou DGX Station |
| **Entraînement complet (pre-training)** | Plusieurs centaines de Go à plusieurs To | Clusters datacenter — hors portée on-prem PME | H100, systèmes HGX/DGX |

> [!warning] Ne pas confondre les profils
> Un GPU rapide en inférence (RTX 5090, 32 Go de VRAM) ne peut pas ajuster un modèle 70B : il faut environ 41 Go en QLoRA 4 bits et 164 Go en LoRA 16 bits (minimums publiés par Unsloth, voir [[03-stack-logicielle/local-fine-tuning|Ajustement fin local]]). À l'inverse, un système haute capacité mais lente bande passante (ex. AMD Gorgon Halo à ~273 Go/s) est sous-optimal pour servir 50 utilisateurs simultanés sur un modèle 7B.

### Le KPI « tokens/s par k€ » pour comparer les options d'inférence

Pour arbitrer entre deux options matérielles d'inférence, le ratio **tokens par seconde par millier d'euros investi** (tokens/s/k€) est plus parlant que la vitesse brute seule.

Exemple de lecture :
- RTX 5090 (32 Go, MSRP 1 999 $, mais ≥ 5 000 $ ≈ 4 600 € en magasin en septembre 2026)[^10] : à ~60 tok/s sur un modèle 8B → **~13 tok/s/k€** au prix constaté, ~30 au MSRP — le ratio dépend désormais autant de la pénurie que du silicium. En France, la carte est affichée 9 300 € TTC le 7 décembre 2026 (voir [[02-materiel/stations-multi-gpu|Stations multi-GPU]]) : le ratio tombe à ~6,5 tok/s/k€
- Mac Studio M5 Max 128 Go (5 859 € TTC le 11 décembre 2026, 614 Go/s) : si elle délivre ~12–15 tok/s sur un 70B Q4 → **~2–2,5 tok/s/k€**[^7]

Ces deux chiffres sont cohérents : le Mac Studio sert des modèles beaucoup plus gros que la RTX 5090 (32 Go), donc la comparaison directe n'a de sens que pour le **même modèle et la même quantification**.

> [!warning] Limites du ratio tokens/s/k€
> Ce ratio dépend fortement du **modèle**, de la **quantification**, et du **batch size** :
> - **Batch size = 1 (un seul utilisateur)** : favorise les GPU à haute bande passante GDDR (RTX 5090, L40S) — le décodage autorégressif est memory-bound, et la GDDR est plus rapide que la LPDDR5x.
> - **Batch size élevé (10–50 requêtes simultanées)** : favorise les systèmes haute capacité mémoire et les moteurs optimisant le batching (vLLM avec PagedAttention) — la bande passante est moins limitante, la capacité prime.
> - **Modèles > 70B** : seuls les systèmes avec 128 Go+ de mémoire peuvent s'exprimer — la comparaison RTX 5090 vs DGX Spark sur un 70B n'est pas possible sur la RTX 5090 (32 Go) ; le DGX Spark 64 Go, disponible depuis le 23 octobre 2026 chez les OEM à partir de 4 999 $, ne change pas cette règle : 64 Go restent justes pour un 70B Q4 avec contexte[^9].

---

## Voir aussi

- [[04-blueprints/scenario-a-dev-lab|🛠️ Scénario A — Labo Dev]]
- [[04-blueprints/scenario-b-sme-appliance|🏢 Scénario B — Appliance PME]]
- [[04-blueprints/scenario-c-desktop-cluster|🖥️ Scénario C — Cluster Bureau]]
- [[04-blueprints/scenario-d-datacenter|🏭 Scénario D — Datacenter]]
- [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|🔒 Souveraineté & Confidentialité]]
- [[06-mise-en-oeuvre/evaluate-local-model|🧪 Évaluer un modèle local]]

---

## 📚 Sources et Références

[^1]: OpenAI, *API pricing* (GPT-5.5 5 / 30 $, GPT-5.6 Sol 5 / 30 $, GPT-6 Sol 2 / 10 $, GPT-6 Luna 0,10 / 0,50 $, GPT-4o legacy 2,50 / 10 $ par million de tokens), relevé le 2026-10-09 ; GPT-5.6 Sol relu le 2026-12-05. <https://developers.openai.com/api/docs/pricing>
[^2]: Anthropic, *Pricing* (Claude Opus 5.5 4 / 20 $, Sonnet 5.5 2 / 10 $, Haiku 5.5 0,10 / 0,50 $ par million de tokens, relevé le 2026-10-09 ; Claude Fable 5.2 8 / 40 $, relevé le 2026-11-20 ; Claude 3.5 Sonnet retiré de la page) ; Anthropic, *Claude Fable 5.2 and Mythos 5.2* (8 / 40 $ par million de tokens, contre 10 / 50 $ pour Fable 5.1 et Mythos 5.1 ; Mythos 5.2 accessible via les programmes de vérification cyber et sciences de la vie), 2026-11-09. <https://platform.claude.com/docs/en/about-claude/pricing> · <https://www.anthropic.com/claude-fable-and-mythos-5-2>
[^3]: Mistral AI, *Pricing* (Mistral Large 3 : 0,50 / 1,50 $ par million de tokens), relevé le 2026-10-09 ; Mistral AI, *Mistral Large 3* (modèle déprécié le 2026-10-31, remplacé par Mistral Large 4), consulté le 2026-11-20. <https://mistral.ai/pricing> · <https://docs.mistral.ai/models/mistral-large-3-25-12> · Mistral AI, annonce de la publication des poids de Mistral Large 4 (0,70 $ en entrée, 0,07 $ en entrée en cache, 2,10 $ en sortie par million de tokens, contre 1,36 / 4,18 $ pendant la preview du 2026-10-06), 2026-10-29. <https://mistral.ai/news/mistral-large-4-oss/> · <https://docs.mistral.ai/models/mistral-large-4-0>
[^4]: Groq, *GroqCloud — Models* (openai/gpt-oss-120b 0,15 / 0,60 $ par million de tokens ; Llama 3.3 70B et Llama 3.1 8B passés « Enterprise / Contact sales », sans prix public), relevé le 2026-10-09. <https://console.groq.com/docs/models>
[^5]: Together AI, *Pricing* (Llama 3.3 70B 1,04 / 1,04 $ ; DeepSeek V4 Pro 1,32 / 3,96 $, DeepSeek V4.1 Flash 0,30 / 1,20 $, GLM-5.3 1,40 / 4,40 $ et Kimi K3 3 / 15 $ en API OpenAI-compatible), relevé le 2026-10-09. <https://www.together.ai/pricing>
[^6]: Lambda, *GPU Cloud Pricing* (on-demand, prix par GPU-heure : H100 SXM 4,59 $ en instance 8 GPU et 4,69 $ en instance 4 GPU, HGX A100 80 Go 3,19 $ en instance 8 GPU ; H100 réservé 1-Click Clusters 2 semaines à 1 an : 5,54 – 6,16 $), relevé le 2026-11-19. <https://lambda.com/pricing>
[^7]: Apple, *Mac Studio* et *Mac mini* — Apple Store France : configurateur du Mac Studio (M5 Max CPU 18 cœurs, GPU 40 cœurs, SSD 512 Go : 48 Go 3 659 €, 64 Go 4 099 €, 128 Go 5 859 € TTC), relevé le 2026-12-11 ; *Mac mini* (M5 Pro 24 Go 1 999 € TTC, option 64 Go sur configurateur uniquement), relevé le 2026-10-09. <https://www.apple.com/fr/shop/buy-mac/mac-studio> · <https://www.apple.com/fr/shop/buy-mac/mac-mini>
[^8]: Framework, *Framework Desktop — AMD Ryzen AI Max+ 395* (64 Go 2 209 € TTC, 128 Go 3 889 € TTC, sans SSD, « En rupture de stock »), relevé le 2026-12-11. <https://frame.work/fr/fr/products/desktop-diy-amd-aimax300>
[^9]: ServeTheHome, *NVIDIA DGX Spark 64GB Launched and Big 128GB GB10 Price Increases* (DGX Spark 128 Go ≈ 6 950 $, lancé à 3 999 $ ; version 64 Go à 4 999 $ via OEM), 2026-10-03. <https://www.servethehome.com/nvidia-dgx-spark-64gb-launched-and-big-128gb-gb10-price-increases/> · NVIDIA Blog, *NVIDIA DGX Spark 64GB Gives Developers More Ways to Build and Scale Local AI* (même GB10, à partir de 4 999 $, modèles jusqu'à 100 B paramètres, OEM Acer, ASUS, Dell, Gigabyte, HP, MSI à partir du vendredi 23 octobre ; deux unités reliées en QSFP = 128 Go, modèles jusqu'à 200 B), 2 octobre 2026. <https://blogs.nvidia.com/blog/local-ai-dgx-spark-64gb-sync/>
[^10]: Tom's Hardware, *Nvidia's RTX 5090 vanishes from online retail in the US* (jusqu'à 9 500 $ chez les revendeurs tiers pour un MSRP de 1 999 $), 2026-09-14. <https://www.tomshardware.com/pc-components/gpus/nvidias-rtx-5090-vanishes-from-online-retail-in-the-us-third-party-sellers-now-demand-as-much-as-usd9-500-for-nvidias-fastest-gpu>
[^11]: DeepSeek, *Models & Pricing* (`deepseek-flash`, servi par DeepSeek-V4.1-Flash : 0,30 / 1,20 $ par million de tokens en heures pleines — 01h–04h et 06h–10h UTC du lundi au vendredi hors jours fériés chinois — et moitié prix le reste du temps ; `deepseek-v4-pro` 1,32 / 3,96 $), relevé le 2026-10-10. <https://api-docs.deepseek.com/quick_start/pricing> · DeepSeek, *Privacy Policy* (« we directly collect, process and store your Personal Data in People's Republic of China »), 2026-02-10. <https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html>
[^12]: EDF, *Tarif Bleu — offre d'électricité au tarif réglementé* (option Base : 0,2001 € TTC/kWh depuis le 2026-08-01), relevé le 2026-10-09. <https://particulier.edf.fr/fr/accueil/electricite-gaz/offres-electricite/tarif-bleu.html>
[^13]: AMD, *AAI 2026: AMD Delivers Full-Stack Compute for the Agentic AI Era* (note 8 : serveur 8× RTX PRO 6000 au prix public OEM de 265 928 $ au 2026-07-16 ; serveur MI350P estimé 327 238 $), 23 juillet 2026. <https://ir.amd.com/news-events/press-releases/detail/1294/aai-2026-amd-delivers-full-stack-compute-for-the-agentic-ai-era>
[^14]: TrendForce, communiqué du 30 septembre 2026 (prix contractuels DRAM en hausse de 10–15 % au T4 2026, hausses attendues sur les trimestres suivants). <https://www.trendforce.com/presscenter/news/20260930-13258.html>
[^15]: TrendForce, communiqué du 27 novembre 2026 (« Under the base case, conventional DRAM contract price increases are expected to narrow progressively throughout 2027, with prices potentially leveling off in the second half of the year before declining in 2028 » ; scénario pessimiste : baisse « in 4Q27 »). <https://www.trendforce.com/presscenter/news/20261127-13327.html>
[^16]: OVHcloud, catalogue public des prix (API, `ovhSubsidiary=FR`, EUR hors taxes, TVA indiquée à part ; `h100-380` 2,80 €/h, `h100-1520` 11,20 €/h, `h200-1920` 42,00 €/h ; facturation à la seconde), consulté le 2026-12-07. <https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=FR>
[^17]: Scaleway, *GPU Instances pricing* (zone fr-par-2, prix par instance : H100-1-80G 2,87 €/h ; H100-SXM-8-80G 25,33 €/h, « ~€18,491.48 /month »), consulté le 2026-12-07. <https://www.scaleway.com/en/pricing/gpu/?zone=fr-par-2>
[^18]: ANSSI, *Catalogue des produits et services qualifiés* (mis à jour le 03/12/2026 : OVH « SNC Cloud Platform » et « Bare Metal Pod », Outscale « IaaS Cloud on Demand » ; Scaleway absent). <https://messervices.cyber.gouv.fr/visas/catalogue-produits-services-profils-de-protection-sites-certifies-qualifies-agrees-anssi.pdf>

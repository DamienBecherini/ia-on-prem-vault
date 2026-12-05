---
title: Ray
description: Framework de calcul distribué pour l'orchestration multi-nœuds de LLM en production.
aliases:
  - Ray Serve
  - Ray distributed
tags:
  - lexique
  - fondations
last_modified: "2026-12-05"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---


## 📝 Définition courte
Orchestrateur Python open-source pour déployer et scaler des applications IA sur plusieurs serveurs, souvent couplé à vLLM.

## 📖 Définition détaillée
Ray repose sur une architecture Maître/Travailleur sur des fermes de serveurs. Couplé à vLLM, il orchestre le [[00-lexique/tensor-parallelism|Tensor Parallelism]] (découpage des matrices au sein d'un nœud) et le [[00-lexique/pipeline-parallelism|Pipeline Parallelism]] (découpage entre nœuds). Il permet aussi la **désagrégation Prefill/Decode** : un serveur dédié au calcul du prompt ([[00-lexique/prefill|Prefill]]), un autre dédié à la génération ([[00-lexique/decoding|Decoding]]).

Contraste avec [[00-lexique/exo|Exo]] : Ray vise la production d'entreprise (monitoring, tolérance aux pannes, routage intelligent) ; Exo vise le bureau/homelab.

## 💡 Pourquoi c'est important en IA on-premise
Standard de facto pour les datacenters souverains. La seule architecture qui garantit SLA, concurrence élevée et tolérance aux pannes sur un cluster GPU multi-nœuds.

## ⚠️ Pièges fréquents
- Complexe à administrer : nécessite réseau IA configuré (RoCE/InfiniBand), stockage partagé, compétences HPC.
- Laisser un cluster multi-nœuds sans authentification : depuis Ray 2.59 (2 octobre 2026), l'authentification par jeton n'est active par défaut que sur les clusters locaux ; jusqu'à Ray 2.60 incluse, un cluster distant ou multi-nœuds reste ouvert sauf si `RAY_AUTH_MODE=token` est posé sur chaque nœud[^1]. Depuis Ray 2.61.0 (5 décembre 2026), le même jeton est exigé sur chaque nœud et chaque client de tout cluster (`RAY_AUTH_MODE=disabled` le coupe, à éviter) : générez-le (`ray get-auth-token --generate`) et distribuez-le avant la mise à jour, sinon les nœuds et les clients ne pourront plus se connecter au cluster[^1].
- Inutile et surdimensionné pour les scénarios bureau ou PME.

## 📚 Pour comprendre en profondeur
1. [[03-stack-logicielle/clustering-exo-and-ray|🌐 Clustering IA : Exo et Ray]] *(le chapitre complet)*
2. [[04-blueprints/scenario-d-datacenter|🏢 Scénario D : Datacenter]] *(blueprint Ray + vLLM + RoCE)*
3. [[00-lexique/tensor-parallelism|Tensor Parallelism]] *(la stratégie intra-nœud exploitée par Ray)*

## 🔗 Voir aussi
- [[00-lexique/exo|Exo]]
- [[00-lexique/tensor-parallelism|Tensor Parallelism]]
- [[00-lexique/rdma|RDMA]]
- [[00-lexique/roce|RoCE]]
- [[00-lexique/ai-glossary|📖 Glossaire IA]]

[^1]: Ray Project, *Release ray-2.59.0* (« token authentication by default for local clusters … Remote and multi-node clusters are unchanged »), 2026-10-02 · Ray Docs, *Token authentication* (« Ray 2.61 extends the default to all clusters »), consulté le 2026-10-10 · *Release ray-2.61.0* (authentification par jeton active par défaut sur tous les clusters, `RAY_AUTH_MODE=disabled` pour la couper), 2026-12-05. <https://github.com/ray-project/ray/releases/tag/ray-2.59.0> · <https://docs.ray.io/en/latest/ray-security/token-auth.html> · <https://github.com/ray-project/ray/releases/tag/ray-2.61.0>

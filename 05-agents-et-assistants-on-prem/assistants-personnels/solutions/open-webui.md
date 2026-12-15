---
title: "Open WebUI : portail web pour modèles locaux"
description: Portail web à installer chez soi pour partager des modèles locaux entre plusieurs utilisateurs ; les administrateurs y lisent toutes les conversations par défaut, et les correctifs de sécurité sont à suivre de près.
sidebar:
  label: "Open WebUI"
  order: 2
last_modified: "2026-12-15"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "07-confidentialite/sovereignty-and-privacy"
---

> [!tip] En bref
> Open WebUI est une page web à installer chez vous pour discuter avec vos IA, comme avec ChatGPT : chacun a son compte, son historique et ses documents. C'est le choix habituel d'une équipe qui partage un serveur. Deux choses à savoir avant de l'ouvrir aux autres : un administrateur peut lire les conversations de tout le monde, et le logiciel reçoit plusieurs fois par mois des correctifs de sécurité qu'il faut appliquer.

> [!warning] Verdict : ⚠️ configurable
> À choisir pour une équipe qui veut un portail commun devant un serveur de modèles, si quelqu'un suit les mises à jour. Version 0.14.0 au moins. La licence n'est pas ouverte au sens de l'OSI : au-delà de 50 utilisateurs sur 30 jours, il est interdit de retirer la marque Open WebUI sans licence entreprise[^1].

## ✅ Points forts

- **Le portail « ChatGPT interne » le plus courant.** Comptes, historique, documents, recherche dans vos documents ([[00-lexique/rag|RAG]]) et sur le web, plusieurs modèles, extensions et appel d'outils[^2].
- **Indépendant du moteur** : [[00-lexique/ollama|Ollama]], [[00-lexique/vllm|vLLM]] ou toute API compatible OpenAI, locale ou en ligne[^3].
- **Simple à installer chez soi** : une image Docker, avec Ollama ou l'accélération CUDA incluse si besoin, ou `pip install open-webui`[^3].
- **Des fonctions d'équipe** : dossiers partagés avec des droits par utilisateur ou par groupe, bases de connaissances externes, synchronisation des groupes LDAP, sous-agents (versions 0.10 et 0.11, été 2026)[^4][^5].
- **Observable** : traces, métriques et journaux exportables vers vos propres outils par OpenTelemetry[^6].

## ⚠️ Limites et risques

- **Pas un moteur d'inférence.** Open WebUI ne fait pas tourner le modèle : le serveur se dimensionne à part.
- **Les administrateurs lisent les conversations de tous.** À régler : `ENABLE_ADMIN_CHAT_ACCESS=false`. Cela ne les cache que dans l'interface : qui a accès à la base les lit toujours, et les utilisateurs doivent le savoir[^6].
- **Il écoute sur tout le réseau.** À régler : publier le port sur `127.0.0.1` seulement, derrière un proxy HTTPS, et remplacer `CORS_ALLOW_ORIGIN`, qui accepte tous les sites par défaut, par votre adresse[^6][^7].
- **Les outils et fonctions ajoutés exécutent du code sur le serveur**, avec les droits d'Open WebUI, et peuvent installer des paquets Python. À régler : réserver leur création aux personnes de confiance, et `ENABLE_PIP_INSTALL_FRONTMATTER_REQUIREMENTS=false`[^6][^7].
- **Une mise à jour peut changer la base de données**, comme la 0.14.0 : sauvegarder avant, et mettre à jour toutes les instances en même temps[^8].
- **Chaque utilisateur ne peut plus brancher son propre modèle.** Les « Direct Connections » ont disparu en 0.13.4 ; l'application de bureau Tether les remplace, avec une licence Enterprise exigée en organisation[^9].
- **Une recherche dans les documents réglée pour l'anglais au départ.** Le modèle d'[[00-lexique/embedding|embedding]] par défaut, `all-MiniLM-L6-v2`, n'annonce que l'anglais sur sa fiche[^12]. À régler pour des documents en français : un modèle multilingue (`EMBEDDING_MODEL`, ou *Settings > Documents*), puis « Reindex Vectors », car les documents déjà importés gardent leurs anciens vecteurs. La recherche par mots exacts (`ENABLE_HYBRID_SEARCH`) et le reclassement des passages trouvés (`RERANKING_MODEL`) existent, mais sont éteints au départ[^6].
- **Avis de sécurité.** 160 avis en 2026, dont un critique et 66 de gravité haute, tous corrigés au 12 décembre ; on y trouve des prises de contrôle de compte par OAuth, des requêtes vers les services internes (SSRF) et des outils lancés au nom d'un autre utilisateur[^10]. La liste a du retard sur les correctifs : la 0.14.0 (7 décembre) corrige des failles que l'éditeur ne décrira qu'une fois leurs numéros attribués, et il recommande de l'installer au plus vite[^8]. Ne jamais figer une version, et appliquer le guide de durcissement officiel[^7].

## 🔒 Souveraineté et confidentialité

- **Données** : historique, documents et index de recherche restent dans l'instance, où les administrateurs y ont accès (voir plus haut).
- **Modèle** : local par Ollama (`OLLAMA_BASE_URL`) ou vLLM. Dès qu'un fournisseur en ligne est connecté, les conversations le suivent, et `OFFLINE_MODE` ne l'empêche pas[^6].
- **Télémétrie** : coupée dans l'image Docker officielle. Avec pip ou une image reconstruite, fixer `SCARF_NO_ANALYTICS=true`, `DO_NOT_TRACK=true` et `ANONYMIZED_TELEMETRY=false`[^11].
- **Hors ligne** : oui, une fois les images, les modèles et le modèle d'[[00-lexique/embedding|embedding]] téléchargés. `OFFLINE_MODE=true` coupe alors la vérification des mises à jour et les téléchargements depuis Hugging Face[^6].

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/assistants-personnels/solutions/anythingllm|AnythingLLM]] · [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/jan-ai|Jan]] · [[04-blueprints/scenario-b-sme-appliance|Scénario B : appliance PME]] · [[04-blueprints/scenario-d-datacenter|Scénario D]] · [[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: Open WebUI Docs, *License* (clause de marque depuis la v0.6.6), consulté le 2026-12-12. <https://docs.openwebui.com/license/>
[^2]: Open WebUI Docs, accueil, consulté le 2026-12-13. <https://docs.openwebui.com/>
[^3]: Open WebUI, README, consulté le 2026-12-13. <https://github.com/open-webui/open-webui>
[^4]: Open WebUI, *Release v0.10.0*, 2026-06-29. <https://github.com/open-webui/open-webui/releases/tag/v0.10.0>
[^5]: Open WebUI, *Release v0.11.0*, 2026-07-27. <https://github.com/open-webui/open-webui/releases/tag/v0.11.0>
[^6]: Open WebUI Docs, *Environment variable configuration*, entrées `ENABLE_OTEL`, `ENABLE_ADMIN_CHAT_ACCESS`, `CORS_ALLOW_ORIGIN`, `ENABLE_PIP_INSTALL_FRONTMATTER_REQUIREMENTS`, `OLLAMA_BASE_URL` et `OFFLINE_MODE`, consulté le 2026-12-13 ; `EMBEDDING_MODEL`, `ENABLE_HYBRID_SEARCH` et `RERANKING_MODEL`, le 2026-12-15. <https://docs.openwebui.com/reference/env-configuration/>
[^7]: Open WebUI Docs, *Hardening*, consulté le 2026-12-12. <https://docs.openwebui.com/getting-started/advanced-topics/hardening>
[^8]: Open WebUI, *Release v0.14.0*, « Security Advisory » et « Database Migrations », 2026-12-07. <https://github.com/open-webui/open-webui/releases/tag/v0.14.0>
[^9]: Open WebUI, *Open WebUI v0.13.4: AI that does the work, not just answers*, 2026-11-19. <https://openwebui.com/blog/v0-13-4-ai-that-does-the-work-not-just-answers>
[^10]: Open WebUI, avis de sécurité, dont GHSA-2r4p-jpmg-48f4 (critique, corrigé en 0.9.0), décompte du 2026-12-12. <https://github.com/open-webui/open-webui/security/advisories>
[^11]: Open WebUI, `Dockerfile`, consulté le 2026-12-12. <https://github.com/open-webui/open-webui/blob/main/Dockerfile>
[^12]: Sentence Transformers, fiche `all-MiniLM-L6-v2` (`language: en`), consultée le 2026-12-15. <https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2>

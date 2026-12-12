---
title: "Open WebUI"
description: Portail web à installer chez soi pour partager des modèles locaux entre plusieurs utilisateurs ; les administrateurs y lisent toutes les conversations par défaut, et les correctifs de sécurité sont à suivre de près.
sidebar:
  order: 2
last_modified: "2026-12-12"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!tip] En bref
> Open WebUI est une page web à installer chez vous pour discuter avec vos IA, comme avec ChatGPT : chacun a son compte, son historique et ses documents. C'est le choix habituel d'une équipe qui partage un serveur. Deux choses à savoir avant de l'ouvrir aux autres : un administrateur peut lire les conversations de tout le monde, et le logiciel reçoit plusieurs fois par mois des correctifs de sécurité qu'il faut appliquer.

> [!warning] Verdict : ⚠️ configurable
> À choisir pour une équipe qui veut un portail commun devant un serveur de modèles, si quelqu'un suit les mises à jour. Version 0.14.0 au moins. La licence n'est pas ouverte au sens de l'OSI : au-delà de 50 utilisateurs sur 30 jours, il est interdit de retirer la marque Open WebUI sans licence entreprise[^1].
>
> **Modèle local** : [[00-lexique/ollama|Ollama]], [[00-lexique/vllm|vLLM]] ou tout serveur compatible OpenAI[^2]. Open WebUI ne fait pas tourner le modèle : le serveur se dimensionne à part.

## 📤 Ce qui sort de la machine par défaut

- **La vérification des mises à jour et le téléchargement de modèles annexes** (Hugging Face). À régler : `OFFLINE_MODE=true`, après avoir téléchargé le modèle d'[[00-lexique/embedding|embedding]][^3].
- **Des statistiques, hors de l'image Docker officielle.** L'image les coupe ; une installation par pip ou une image reconstruite, non : fixer `SCARF_NO_ANALYTICS=true`, `DO_NOT_TRACK=true` et `ANONYMIZED_TELEMETRY=false`[^4].
- **Les conversations, dès qu'un fournisseur en ligne est connecté** : elles suivent le modèle choisi, et `OFFLINE_MODE` ne l'empêche pas[^3].

## ⚠️ Pièges

- **Les administrateurs lisent les conversations de tous.** À régler : `ENABLE_ADMIN_CHAT_ACCESS=false`. Cela ne les cache que dans l'interface : qui a accès à la base les lit toujours, et les utilisateurs doivent le savoir[^3].
- **Il écoute sur tout le réseau.** À régler : publier le port sur `127.0.0.1` seulement, derrière un proxy HTTPS, et remplacer `CORS_ALLOW_ORIGIN`, qui accepte tous les sites par défaut, par votre adresse[^3][^5].
- **Les outils et fonctions ajoutés exécutent du code sur le serveur**, avec les droits d'Open WebUI, et peuvent installer des paquets Python. À régler : réserver leur création aux personnes de confiance, et `ENABLE_PIP_INSTALL_FRONTMATTER_REQUIREMENTS=false`[^3][^5].
- **Une mise à jour peut changer la base de données**, comme la 0.14.0 : sauvegarder avant, et mettre à jour toutes les instances en même temps[^6].
- **Chaque utilisateur ne peut plus brancher son propre modèle.** Les « Direct Connections » ont disparu en 0.13.4 ; l'application de bureau Tether les remplace, avec une licence Enterprise exigée en organisation[^7].

## 🛡️ Avis de sécurité

160 avis en 2026, dont un critique et 66 de gravité haute, tous corrigés au 12 décembre[^8]. Mais la liste a du retard sur les correctifs : la 0.14.0 (7 décembre) corrige des failles que l'éditeur ne décrira qu'une fois leurs numéros attribués, et il recommande de l'installer au plus vite[^6]. Ne jamais figer une version, et appliquer le guide de durcissement officiel[^5].

## 🔗 Voir aussi

[[04-blueprints/scenario-b-sme-appliance|Scénario B : appliance PME]] · [[04-blueprints/scenario-d-datacenter|Scénario D]] · [[03-stack-logicielle/rag-and-agents|🧩 RAG & Agents]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: Open WebUI Docs, *License* (clause de marque depuis la v0.6.6), consulté le 2026-12-12. <https://docs.openwebui.com/license/>
[^2]: Open WebUI, README, consulté le 2026-12-12. <https://github.com/open-webui/open-webui>
[^3]: Open WebUI Docs, *Environment variable configuration*, entrées `OFFLINE_MODE` (« External model APIs, OAuth and web search keep working »), `ENABLE_ADMIN_CHAT_ACCESS` (« It hides chats in the product only »), `CORS_ALLOW_ORIGIN` et `ENABLE_PIP_INSTALL_FRONTMATTER_REQUIREMENTS`, consulté le 2026-12-12. <https://docs.openwebui.com/reference/env-configuration/>
[^4]: Open WebUI, `Dockerfile`, consulté le 2026-12-12. <https://github.com/open-webui/open-webui/blob/main/Dockerfile>
[^5]: Open WebUI Docs, *Hardening* (« Open WebUI listens on every network interface (0.0.0.0) by default » ; « Tools and Functions run arbitrary Python code on your server »), consulté le 2026-12-12. <https://docs.openwebui.com/getting-started/advanced-topics/hardening>
[^6]: Open WebUI, *Release v0.14.0*, « Security Advisory » et « Database Migrations », 2026-12-07. <https://github.com/open-webui/open-webui/releases/tag/v0.14.0>
[^7]: Open WebUI, *Open WebUI v0.13.4: AI that does the work, not just answers*, 2026-11-19. <https://openwebui.com/blog/v0-13-4-ai-that-does-the-work-not-just-answers>
[^8]: Open WebUI, avis de sécurité, dont GHSA-2r4p-jpmg-48f4 (critique, corrigé en 0.9.0), décompte du 2026-12-12. <https://github.com/open-webui/open-webui/security/advisories>

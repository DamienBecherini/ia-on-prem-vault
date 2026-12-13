---
title: "Jan.ai"
description: Application de bureau ouverte (Apache-2.0) pour discuter avec un modèle local, sans statistiques tant qu'on ne les accepte pas ; à installer en v0.8.8 au moins.
sidebar:
  order: 4
last_modified: "2026-12-13"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
prerequisites:
  - "05-agents-et-assistants-on-prem/assistants-personnels/index"
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
---

> [!tip] En bref
> Jan est une application gratuite et ouverte qui s'installe comme n'importe quel logiciel et fait tourner une IA sur votre ordinateur. C'est le moyen le plus simple de commencer : pas de compte, rien à configurer, et aucune statistique envoyée sans votre accord. Elle convient à une personne sur son poste, pas à une équipe. Prenez la dernière version : les précédentes ont des failles graves.

> [!warning] Verdict : ✅ souverain par défaut
> À choisir pour découvrir l'IA locale sur son propre poste. Pour une équipe ou pour interroger beaucoup de documents, prendre Open WebUI ou AnythingLLM. **Installez au minimum la v0.8.8.** Ce verdict porte sur le trajet des données, pas sur la sécurité de l'application.

## ✅ Points forts

- **Le plus simple pour commencer** : une application de bureau, sans compte, sans Docker ni serveur à configurer.
- **Le moteur est fourni** : llama.cpp est inclus dans l'installateur et fait tourner les modèles [[00-lexique/gguf|GGUF]] sur la carte graphique, avec CUDA pour NVIDIA et Vulkan pour les autres, sur Windows, Linux et Mac Apple Silicon[^1].
- **Une API locale compatible OpenAI** sur `127.0.0.1:1337`, pour brancher d'autres logiciels sur le modèle de votre poste[^2].
- **Aucune statistique sans votre accord**, et jamais le contenu des conversations[^3].

## ⚠️ Limites et risques

- **Pas sur Mac Intel.** Les modèles locaux n'y marchent plus depuis la v0.8.5, et rester en v0.8.4 laisse les failles ouvertes : prendre un autre outil[^1].
- **Une personne, un poste.** Ni comptes ni partage : pour une équipe, Open WebUI ou AnythingLLM.
- **Peu fait pour les documents** : ce n'est pas d'abord un outil de recherche dans une base documentaire ([[00-lexique/rag|RAG]]).
- **Le serveur local n'a pas de clé.** Sans clé d'API, il répond à tout logiciel de la machine. À régler : une clé, toujours avant de passer l'écoute à `0.0.0.0`[^2].
- **Une interface web hébergée ailleurs est refusée** tant que son adresse ne figure pas dans « Trusted Hosts » ; même chose pour une extension de navigateur, un nom de domaine ou un proxy. Les scripts ne sont pas concernés[^2][^4].
- **Avis de sécurité.** Onze avis publiés le 29 octobre 2026, dont deux critiques, tous corrigés au plus tard en 0.8.8. Le plus grave : un clic sur un lien piégé dans une réponse exécutait du code sur la machine[^4]. Aucune version n'est sortie depuis le 28 octobre, et le dernier commit date du 18 novembre : rythme à surveiller[^5].

## 🔒 Souveraineté et confidentialité

- **Données** : avec un modèle local, conversations et historique restent sur la machine ; l'éditeur ne voit ni vos conversations, ni vos réglages, ni vos choix de modèle[^3].
- **Modèle** : local par le moteur intégré. Vos conversations ne partent que si vous ajoutez un fournisseur en ligne (OpenAI, Anthropic, Mistral…) : Jan le propose, rien ne l'impose[^6].
- **Télémétrie** : proposée au premier lancement, elle ne part que si vous acceptez, vers PostHog en Europe, liée à un identifiant aléatoire[^3].
- **Hors ligne** : oui, une fois les modèles téléchargés.

## 🔗 Voir aussi

[[06-mise-en-oeuvre/getting-started-with-ollama|🚀 Démarrer avec Ollama]] · [[04-blueprints/scenario-a-dev-lab|Scénario A]] · [[02-materiel/apu-and-unified-memory|APU & mémoire unifiée]]

## 📚 Sources

[^1]: janhq, *Jan v0.8.5*, section « Migration » (« The engine (llama.cpp 0.5.0, build b11146) is bundled in the installer » ; CUDA 13 pour NVIDIA, Vulkan pour les autres cartes ; Mac Intel sans modèles locaux), 2026-10-08. <https://github.com/janhq/jan/releases/tag/v0.8.5>
[^2]: Jan Docs, *API Server* (« Jan provides a built-in, OpenAI-compatible API server that runs entirely on your computer » ; `http://127.0.0.1:1337/v1`), consulté le 2026-12-13. <https://www.jan.ai/docs/desktop/api-server>
[^3]: Jan Docs, *Privacy* (« Zero data collection until you say so » ; « Jan will never peek at your chats, settings, or model choices » ; « PostHog EU handles our analytics » ; « Everything's tied to a random ID »), consulté le 2026-12-13. <https://www.jan.ai/docs/desktop/privacy>
[^4]: janhq, *Jan v0.8.8*, 2026-10-28, et avis de sécurité, dont GHSA-j6hv-vhmg-vpj6 (critique), consultés le 2026-12-12. <https://github.com/janhq/jan/releases/tag/v0.8.8> · <https://github.com/janhq/jan/security/advisories>
[^5]: janhq, *jan*, versions et historique des commits, consultés le 2026-12-12. <https://github.com/janhq/jan/releases> · <https://github.com/janhq/jan/commits>
[^6]: janhq, *jan*, README (« Everything runs locally when you want it to »), consulté le 2026-12-12. <https://github.com/janhq/jan>

---
title: "Jan.ai"
description: Application de bureau ouverte (Apache-2.0) pour discuter avec un modèle local, sans statistiques tant qu'on ne les accepte pas ; à installer en v0.8.8 au moins.
sidebar:
  order: 4
last_modified: "2026-12-12"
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
>
> **Modèle local** : moteur llama.cpp intégré (modèles [[00-lexique/gguf|GGUF]]), sur Windows, Linux et Mac Apple Silicon. **Pas sur Mac Intel** : les modèles locaux n'y marchent plus depuis la v0.8.5, et rester en v0.8.4 laisse les failles ouvertes ; prendre un autre outil[^1].

## 📤 Ce qui sort de la machine par défaut

- **Rien avec un modèle local**, une fois celui-ci téléchargé. Les statistiques sont proposées au premier lancement et ne partent que si vous acceptez ; elles ne contiennent pas les conversations[^2].
- **Vos conversations, si vous ajoutez un fournisseur en ligne** (OpenAI, Anthropic, Mistral…) : Jan le propose, rien ne l'impose[^3].

## ⚠️ Pièges

- **Le serveur local n'a pas de clé.** Jan peut servir son modèle à d'autres logiciels sur `127.0.0.1:1337`, sans authentification tant que la clé d'API est vide. À régler : une clé, toujours avant de passer l'écoute à `0.0.0.0`[^4].
- **Une interface web hébergée ailleurs est refusée** tant que son adresse ne figure pas dans « Trusted Hosts » ; même chose pour une extension de navigateur, un nom de domaine ou un proxy. Les scripts ne sont pas concernés[^4][^5].

## 🛡️ Avis de sécurité

Onze avis publiés le 29 octobre 2026, dont deux critiques, tous corrigés au plus tard en 0.8.8. Le plus grave : un clic sur un lien piégé dans une réponse exécutait du code sur la machine[^5]. Aucune version n'est sortie depuis le 28 octobre, et le dernier commit date du 18 novembre : rythme à surveiller[^6].

## 🔗 Voir aussi

[[06-mise-en-oeuvre/getting-started-with-ollama|🚀 Démarrer avec Ollama]] · [[04-blueprints/scenario-a-dev-lab|Scénario A]] · [[02-materiel/apu-and-unified-memory|APU & mémoire unifiée]]

## 📚 Sources

[^1]: janhq, *Jan v0.8.5*, section « Migration », 2026-10-08. <https://github.com/janhq/jan/releases/tag/v0.8.5>
[^2]: Jan Docs, *Privacy* (« Zero data collection until you say so »), consulté le 2026-12-12. <https://www.jan.ai/docs/desktop/privacy>
[^3]: janhq, *jan*, README (« Everything runs locally when you want it to »), consulté le 2026-12-12. <https://github.com/janhq/jan>
[^4]: Jan Docs, *API Server*, consulté le 2026-12-12. <https://www.jan.ai/docs/desktop/api-server>
[^5]: janhq, *Jan v0.8.8*, 2026-10-28, et avis de sécurité, dont GHSA-j6hv-vhmg-vpj6 (critique), consultés le 2026-12-12. <https://github.com/janhq/jan/releases/tag/v0.8.8> · <https://github.com/janhq/jan/security/advisories>
[^6]: janhq, *jan*, versions et historique des commits, consultés le 2026-12-12. <https://github.com/janhq/jan/releases> · <https://github.com/janhq/jan/commits>

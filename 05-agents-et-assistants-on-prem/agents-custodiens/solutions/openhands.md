---
title: "OpenHands"
description: Plateforme d'agents de développement logiciel (Agent Canvas, SDK, sandbox Docker), puissante mais plus lourde à opérer qu'un CLI simple.
sidebar:
  order: 3
last_modified: "2026-12-13"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] En bref
> OpenHands est une plateforme ouverte pour confier des tâches de développement à des agents, depuis une page web ou selon un calendrier. Elle s'installe chez vous et peut fonctionner avec une IA installée sur vos machines. Mais son installation la plus simple donne à l'agent l'accès à tous vos fichiers, et il agit sans demander : il faut choisir l'installation en conteneur. Elle demande aussi plus d'entretien qu'un simple outil en ligne de commande.

> [!warning] Verdict : ⚠️ configurable
> À choisir quand un agent en ligne de commande ne suffit plus ; pour entretenir des pages ou un seul dépôt, c'est trop. À installer avec Docker, en version 1.26.0 au moins.

## ✅ Points forts

- **Plus qu'un agent : un poste de pilotage.** Une interface web (Agent Canvas) lance des sessions et des tâches planifiées ou déclenchées par GitHub, Slack ou Linear, sur la machine, dans des conteneurs Docker, des machines virtuelles ou un cluster Kubernetes[^1].
- **Un seul écran pour plusieurs agents.** Par un protocole commun, ACP, il pilote aussi Claude Code, Codex ou Gemini CLI : on peut commencer avec un agent en ligne et passer à un modèle local sans changer d'interface[^2].
- **Un bac à sable Docker**, avec un conteneur par conversation si on le demande[^3].
- **Ouvert** : licence MIT[^1].

## ⚠️ Limites et risques

- **Lourd à mettre en place** : Docker, volumes, images et configuration du modèle, à entretenir.
- **Il faut un modèle local puissant.** La documentation recommande Qwen3.6-35B-A3B, avec au moins 24 Go de mémoire vidéo en version quantifiée et 32 000 tokens de contexte[^4].
- **Avec l'installation par npm, il lit et modifie tous vos fichiers.** Elle lance l'agent directement sur la machine, sans bac à sable. À régler : l'installation avec Docker, en ne montant que le dossier du projet ; `OH_CONVERSATION_RUNTIME=docker` donne un conteneur à chaque conversation[^3].
- **Il agit sans demander.** Le mode de confirmation est désactivé au départ : à activer dans les réglages de vérification[^5].
- **Il exécute le code qu'il écrit.** L'ANSSI recommande de proscrire l'exécution automatique de code généré par IA dans l'environnement de développement, et son commit automatique : tenir OpenHands à l'écart des postes de développement et des secrets, et relire avant tout commit[^6].
- **Il s'ouvre au réseau, si on le publie.** L'interface n'écoute que sur la machine locale depuis la 1.25.0 ; avant, sa clé de session était lisible depuis le réseau[^7]. Pour une équipe : le mode `--public`, qui exige une clé, derrière un proxy authentifié[^8].
- **Avis de sécurité.** Aucun avis publié sans correctif au 12 décembre 2026. Un seul en 2026, de gravité haute (injection de commande, mars), corrigé[^9]. Les défauts corrigés en 1.25.0 et 1.26.0 n'ont pas fait l'objet d'un avis : suivre aussi les notes de version.

## 🔒 Souveraineté et confidentialité

- **Données** : elles restent chez vous si l'instance et le modèle sont locaux. Vos sessions partent chez l'éditeur si vous choisissez « OpenHands Cloud » parmi les machines d'exécution : ne garder que des machines internes (locale, Docker, machine virtuelle)[^1].
- **Modèle** : local par LM Studio, [[00-lexique/ollama|Ollama]], [[00-lexique/vllm|vLLM]] ou SGLang[^4] ; un fournisseur en ligne reste possible.
- **Télémétrie** : un signal d'installation part au premier lancement, avant tout accord ; les autres statistiques (PostHog) attendent votre accord[^10]. À régler : `VITE_DO_NOT_TRACK=1`, qui ne coupe vraiment tout que depuis la 1.26.0[^11] ; par prudence, bloquer aussi `z.openhands.dev` en sortie.
- **Hors ligne** : possible, avec les images et les modèles téléchargés à l'avance.

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] · [[05-agents-et-assistants-on-prem/agents-custodiens/recommandation-architecture-cible|Architecture cible]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: OpenHands, *Introducing Agent Canvas* (« from a local setup to Docker containers, remote VMs, Kubernetes clusters » ; « OpenHands is MIT licensed »), 2026-06-16, consulté le 2026-12-13. <https://www.openhands.dev/blog/introducing-agent-canvas>
[^2]: OpenHands, *Use any coding agent in OpenHands with ACP* (« Claude Code, Codex, or the Gemini CLI »), 2026-06-18. <https://www.openhands.dev/blog/use-any-coding-agent-in-openhands-with-acp>
[^3]: OpenHands, README, « Option 1: Without a Sandbox » (« the agent will have full access to your filesystem! »), options 2 et 3, consulté le 2026-12-12. <https://github.com/OpenHands/OpenHands>
[^4]: OpenHands Docs, *Local LLMs* (« A recent GPU with at least 24GB of VRAM for quantized variants »), consulté le 2026-12-12. <https://docs.openhands.dev/openhands/usage/llms/local-llms>
[^5]: OpenHands, `src/services/settings.ts` (`confirmation_mode: false`), consulté le 2026-12-12. <https://github.com/OpenHands/OpenHands/blob/main/src/services/settings.ts>
[^6]: ANSSI, *Recommandations de sécurité pour un système d'IA générative* (ANSSI-PA-102, R30), 2024-04-29. <https://messervices.cyber.gouv.fr/documents-guides/Recommandations_de_s%C3%A9curit%C3%A9_pour_un_syst%C3%A8me_d_IA_g%C3%A9n%C3%A9rative.pdf>
[^7]: OpenHands, *Release v1.25.0*, PR #17007 (« keep local session keys off externally reachable listeners »), 2026-10-06. <https://github.com/OpenHands/OpenHands/pull/17007>
[^8]: OpenHands, `docs/SELF_HOSTING.md` (`LOCAL_BACKEND_API_KEY`, `--public`), consulté le 2026-12-12. <https://github.com/OpenHands/OpenHands/blob/main/docs/SELF_HOSTING.md>
[^9]: OpenHands, avis GHSA-7h8w-hj9j-8rjw (2026-03-23), consulté le 2026-12-12. <https://github.com/OpenHands/OpenHands/security/advisories>
[^10]: OpenHands, `src/services/telemetry.ts` (« Install event (canvas_install): Sent immediately on first use, regardless of consent »), consulté le 2026-12-12. <https://github.com/OpenHands/OpenHands/blob/main/src/services/telemetry.ts>
[^11]: OpenHands, *Release v1.26.0*, PR #18086 (avant, l'interface contactait `z.openhands.dev` malgré ce réglage), 2026-10-08. <https://github.com/OpenHands/OpenHands/pull/18086>

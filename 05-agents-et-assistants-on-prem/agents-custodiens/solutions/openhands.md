---
title: "OpenHands"
description: Plateforme d'agents de développement logiciel (Agent Canvas, SDK, sandbox Docker), puissante mais plus lourde à opérer qu'un CLI simple.
sidebar:
  order: 3
last_modified: "2026-12-12"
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
> À choisir quand un agent en ligne de commande ne suffit plus : une interface web (Agent Canvas), des tâches planifiées ou déclenchées par GitHub, Slack ou Linear[^1], et d'autres agents (Claude Code, Codex…) pilotés par un protocole commun, ACP, ce qui permet de passer d'un agent en ligne à un modèle local sans changer d'interface[^2]. Pour entretenir des pages ou un seul dépôt, c'est trop. À installer avec Docker, en version 1.26.0 au moins.
>
> **Modèle local** : LM Studio, [[00-lexique/ollama|Ollama]], [[00-lexique/vllm|vLLM]] ou SGLang. La documentation recommande Qwen3.6-35B-A3B, avec au moins 24 Go de mémoire vidéo en version quantifiée et 32 000 tokens de contexte[^3].

## 📤 Ce qui sort de la machine par défaut

- **Un signal d'installation, avant tout accord.** Il part au premier lancement ; les autres statistiques (PostHog) attendent votre accord[^4]. À régler : `VITE_DO_NOT_TRACK=1`, qui ne coupe vraiment tout que depuis la 1.26.0[^5] ; par prudence, bloquer aussi `z.openhands.dev` en sortie.
- **Vos sessions, si vous choisissez « OpenHands Cloud »** parmi les machines d'exécution : ne garder que des machines internes (locale, Docker, machine virtuelle)[^1].

## ⚠️ Ce qu'il fait sans demander

- **Lire et modifier tous vos fichiers, avec l'installation par npm.** Elle lance l'agent directement sur la machine, sans bac à sable. À régler : l'installation avec Docker, en ne montant que le dossier du projet ; `OH_CONVERSATION_RUNTIME=docker` donne un conteneur à chaque conversation[^6].
- **Tout le reste aussi.** Le mode de confirmation est désactivé au départ : à activer dans les réglages de vérification[^7].
- **Exécuter le code qu'il écrit.** L'ANSSI recommande de proscrire l'exécution automatique de code généré par IA dans l'environnement de développement, et son commit automatique : tenir OpenHands à l'écart des postes de développement et des secrets, et relire avant tout commit[^8].
- **S'ouvrir au réseau, si on le publie.** L'interface n'écoute que sur la machine locale depuis la 1.25.0 ; avant, sa clé de session était lisible depuis le réseau[^9]. Pour une équipe : le mode `--public`, qui exige une clé, derrière un proxy authentifié[^10].

## 🛡️ Avis de sécurité

Aucun avis publié sans correctif au 12 décembre 2026. Un seul en 2026, de gravité haute (injection de commande, mars), corrigé[^11]. Les défauts corrigés en 1.25.0 et 1.26.0 n'ont pas fait l'objet d'un avis : suivre aussi les notes de version.

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] · [[05-agents-et-assistants-on-prem/agents-custodiens/recommandation-architecture-cible|Architecture cible]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: OpenHands, *Introducing Agent Canvas*, 2026-06-16. <https://www.openhands.dev/blog/introducing-agent-canvas>
[^2]: OpenHands, *Use any coding agent in OpenHands with ACP*, 2026-06-18. <https://www.openhands.dev/blog/use-any-coding-agent-in-openhands-with-acp>
[^3]: OpenHands Docs, *Local LLMs* (« A recent GPU with at least 24GB of VRAM for quantized variants »), consulté le 2026-12-12. <https://docs.openhands.dev/openhands/usage/llms/local-llms>
[^4]: OpenHands, `src/services/telemetry.ts` (« Install event (canvas_install): Sent immediately on first use, regardless of consent »), consulté le 2026-12-12. <https://github.com/OpenHands/OpenHands/blob/main/src/services/telemetry.ts>
[^5]: OpenHands, *Release v1.26.0*, PR #18086 (avant, l'interface contactait `z.openhands.dev` malgré ce réglage), 2026-10-08. <https://github.com/OpenHands/OpenHands/pull/18086>
[^6]: OpenHands, README, « Option 1: Without a Sandbox » (« the agent will have full access to your filesystem! »), options 2 et 3, consulté le 2026-12-12. <https://github.com/OpenHands/OpenHands>
[^7]: OpenHands, `src/services/settings.ts` (`confirmation_mode: false`), consulté le 2026-12-12. <https://github.com/OpenHands/OpenHands/blob/main/src/services/settings.ts>
[^8]: ANSSI, *Recommandations de sécurité pour un système d'IA générative* (ANSSI-PA-102, R30), 2024-04-29. <https://messervices.cyber.gouv.fr/documents-guides/Recommandations_de_s%C3%A9curit%C3%A9_pour_un_syst%C3%A8me_d_IA_g%C3%A9n%C3%A9rative.pdf>
[^9]: OpenHands, *Release v1.25.0*, PR #17007 (« keep local session keys off externally reachable listeners »), 2026-10-06. <https://github.com/OpenHands/OpenHands/pull/17007>
[^10]: OpenHands, `docs/SELF_HOSTING.md` (`LOCAL_BACKEND_API_KEY`, `--public`), consulté le 2026-12-12. <https://github.com/OpenHands/OpenHands/blob/main/docs/SELF_HOSTING.md>
[^11]: OpenHands, avis GHSA-7h8w-hj9j-8rjw (2026-03-23), consulté le 2026-12-12. <https://github.com/OpenHands/OpenHands/security/advisories>

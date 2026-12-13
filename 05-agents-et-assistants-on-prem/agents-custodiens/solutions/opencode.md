---
title: "OpenCode"
description: Agent de code en ligne de commande (MIT), le plus suivi au T4 2026, qui trouve tout seul un modèle local Ollama, LM Studio ou vLLM, mais autorise par défaut toutes ses actions.
sidebar:
  order: 1
last_modified: "2026-12-13"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] En bref
> OpenCode est un assistant qui modifie le code d'un projet depuis le terminal, gratuit et ouvert. Il fonctionne avec une IA installée sur votre propre machine, sans compte chez personne. Mais tel qu'il est livré, il exécute ses commandes et modifie vos fichiers sans rien vous demander : il faut le régler avant de le confier à quelqu'un. Cette page dit quoi régler.

> [!warning] Verdict : ✅ souverain une fois réglé
> À choisir pour un développeur sur son poste : c'est l'agent le plus simple à brancher sur un modèle local. Avant tout usage sur un dépôt réel : restreindre ses permissions, et passer en version 2.2.6 au moins.

## ✅ Points forts

- **Ouvert** : licence MIT, publié par la société Anomaly[^1].
- **Branché tout seul sur un modèle local.** Il trouve [[00-lexique/ollama|Ollama]], LM Studio et [[00-lexique/vllm|vLLM]] sur leurs ports habituels, sans compte ; les autres serveurs compatibles OpenAI se déclarent comme fournisseur personnalisé[^2].
- **Des permissions fines.** Chaque action (lecture, écriture, commande, lecture d'une page web, sortie du dossier du projet) peut être autorisée, refusée ou soumise à confirmation ; la dernière règle qui s'applique l'emporte[^3].
- **Un agent `plan`** qui explore le projet et propose, sans modifier ses fichiers[^4].
- **Scriptable** : `opencode run` envoie une consigne sans ouvrir l'interface, pour un script ou une tâche planifiée[^5].
- **Un serveur fermé par défaut** : le service d'arrière-plan n'écoute que sur la machine et demande un mot de passe qu'il génère au premier démarrage[^6].

## ⚠️ Limites et risques

- **Presque tout est permis, par défaut.** Modifier des fichiers, lancer des commandes, lire une page web, sortir du dossier du projet : tout est autorisé, seule la lecture des fichiers `.env` demande un accord. À régler dans `permissions` : `"ask"` pour `shell`, `edit`, `webfetch` et `external_directory`[^3].
- **Sans interface, personne pour approuver.** Ne lancer `opencode run` sans surveillance que dans un conteneur ou une machine virtuelle jetable ([[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code#Ce que montre le tableau|règles communes à ces agents]]).
- **L'accès depuis Internet est à une commande près.** `opencode pair --remote` publie le serveur de la machine par le tunnel d'un tiers, `opentunnel.xyz`. C'est coupé au départ et protégé par un mot de passe, mais la règle qui permet à une entreprise de l'interdire n'arrive qu'avec la prochaine version : d'ici là, bloquer ce domaine sur le réseau[^6].
- **La qualité dépend du modèle local** : un petit modèle rate des modifications ou tourne en boucle (voir [[03-stack-logicielle/choose-your-model|Choisir son modèle]]).
- **Avis de sécurité.** Aucun avis publié sans correctif au 12 décembre 2026. Quatre avis en 2026, dont un critique, tous par le serveur local ou son interface web : le serveur intégré est la surface d'attaque à surveiller. Le dernier date du 12 décembre : une page web piégée pouvait faire exécuter des commandes sur la machine, de la 2.0.0 à la 2.2.5[^7].

## 🔒 Souveraineté et confidentialité

- **Données** : envoyées seulement au fournisseur de modèle choisi. Mais les modèles gratuits de l'éditeur figurent d'office dans la liste, et OpenCode prend « le plus récent disponible » quand le modèle configuré manque[^8] ; certains gardent les données reçues pour s'améliorer[^9]. À régler : `model` sur le modèle local, et `OPENCODE_DISABLE_FREE_MODELS=1`.
- **Modèle** : local par Ollama, LM Studio, vLLM ou tout serveur compatible OpenAI[^2].
- **Télémétrie** : la documentation ne décrit aucune statistique d'usage, seulement l'envoi des journaux et des traces vers un collecteur OpenTelemetry que vous désignez[^10]. Ce n'est pas une preuve : faire une capture réseau avant un déploiement sensible.
- **Mises à jour** : OpenCode vérifie les nouvelles versions par défaut ; `"update": "disable"` coupe cette vérification[^11].
- **Partage de sessions** : le service de l'éditeur qui hébergeait les sessions partagées a été retiré le 15 octobre 2026[^12].
- **Hors ligne** : possible avec un modèle local déjà téléchargé et la vérification des mises à jour coupée.

## 🔗 Voir aussi

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] · [[00-lexique/appel-outils|Appel d'outils]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: OpenCode, page d'accueil (« Built in the open by Anomaly ») et dépôt `anomalyco/opencode` (licence MIT), consultés le 2026-12-13. <https://opencode.ai/> · <https://github.com/anomalyco/opencode>
[^2]: OpenCode Docs, *Providers* (Ollama : « without an account connection » ; ports 11434, 1234 et 8000 ; fournisseur personnalisé), consulté le 2026-12-12. <https://opencode.ai/docs/providers/>
[^3]: OpenCode Docs, *Permissions* (politique de base : `{ "action": "*", "resource": "*", "effect": "allow" }` ; « The default policy allows external_directory » ; « last matching rule wins »), consulté le 2026-12-13. <https://opencode.ai/docs/permissions/>
[^4]: OpenCode Docs, *Agents* (`plan` : « Explores and plans without editing normal project files »), consulté le 2026-12-13. <https://opencode.ai/docs/agents/>
[^5]: OpenCode Docs, *CLI* (« Use opencode run to submit a prompt without opening the interactive interface »), consulté le 2026-12-13. <https://opencode.ai/docs/cli/>
[^6]: OpenCode Docs, *Enterprise* (« The background service listens on 127.0.0.1 and requires a password it generates on first start » ; section « Remote access » : `experimental.server.pair` « Next release » ; « Block opentunnel.xyz and *.opentunnel.xyz »), consulté le 2026-12-13. <https://opencode.ai/docs/enterprise/>
[^7]: anomalyco, avis GHSA-6rrh-crf8-pfvx (haute, 2026-12-12), GHSA-632h-h47v-g4x4, GHSA-c83v-7274-4vgp (critique) et GHSA-vxw4-wv6m-9hhh, consultés le 2026-12-12. <https://github.com/anomalyco/opencode/security/advisories>
[^8]: OpenCode Docs, *Models* (« falls back to the newest available supported model » ; avec le réglage, les modèles gratuits « disappear from the catalog and defaults »), consulté le 2026-12-12. <https://opencode.ai/docs/models/>
[^9]: OpenCode Docs, *Zen*, section sur la confidentialité (« During its free period, collected data may be used to improve the model »), consulté le 2026-12-12. <https://opencode.ai/docs/zen/>
[^10]: OpenCode Docs, *Troubleshooting* (« OpenCode can send its logs and traces to an OpenTelemetry collector »), consulté le 2026-12-13. <https://opencode.ai/docs/troubleshooting/>
[^11]: OpenCode Docs, *Config* (« When omitted, update defaults to "notify" »), consulté le 2026-12-12. <https://opencode.ai/docs/config/>
[^12]: anomalyco, commit 9e68770 « chore: retire session sharing backend (#55716) », 2026-10-15. <https://github.com/anomalyco/opencode/commit/9e6877007419dd10b841d6ab600af69dcbba1019>
